---
type: "Reference"
title: "Workflow: coach drafts and publishes a story"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-8bc120c44945d6522e7daaf5
    resource: repo://app/%5Bschool%5D/stories/%5Bslug%5D/page.tsx
  - id: openwiki-source-b657ef7337422d8dec8e649e
    resource: repo://app/%5Bschool%5D/teams/%5Bsport%5D/page.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-b0a5d1877f5f67302d2d527a
    resource: repo://app/studio/activity/page.tsx
  - id: openwiki-source-c10907c5f69bf34b2cc19255
    resource: repo://app/studio/stories/actions.ts
  - id: openwiki-source-e0b995a2fb963cdbcd619db5
    resource: repo://lib/audit/audit.test.ts
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-859bdb44208ce88fbb63e426
    resource: repo://lib/data/queries.ts
  - id: openwiki-source-0c6b6df664d3539b473dceab
    resource: repo://lib/mcp/connection.ts
  - id: openwiki-source-745ccbaad60e172f51298ea9
    resource: repo://lib/mcp/server.test.ts
  - id: openwiki-source-bf759e5fd850d1e61da29c3b
    resource: repo://lib/mcp/server.ts
  - id: openwiki-source-25b0b556e52aec2fbc34a651
    resource: repo://lib/mcp/tools.test.ts
  - id: openwiki-source-729730dfdc4b20a97e407f3e
    resource: repo://lib/mcp/tools.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-20d9ca084456506265518609
    resource: repo://lib/permissions/load-actor.test.ts
  - id: openwiki-source-04e314f8ce9e5b83dbf358f0
    resource: repo://lib/permissions/permissions.test.ts
  - id: openwiki-source-ecab154eac6d77ed3c900fa0
    resource: repo://lib/studio/activity.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
  - id: openwiki-source-cc8d90c3c4a7bd751fa834ce
    resource: repo://lib/studio/errors.ts
  - id: openwiki-source-ce7f5ce93baeb63ef30d2f8e
    resource: repo://lib/studio/stories.test.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---


# Workflow: coach drafts and publishes a story

This workflow follows one story from the first save to a public page. A coach can do it in the Studio, or an AI assistant can do it over MCP acting for that coach. Both paths call the same functions in `lib/studio/stories.ts`, so the permission rules, validation, audit entry and undo window are identical. The paths differ only in how the actor is resolved and how failures are reported.

The business rules behind these steps are described in [Stories, team feed and roster content](../domain/stories-and-feed.md) and [Roles, permissions and privacy](../domain/roles-permissions-privacy.md). The MCP transport is described in [MCP server and AI assistant connections](../integrations/mcp-server-and-agents.md). This page shows how those pieces connect for one story.

## Participants

| Participant | Where it lives | Role in the flow |
| --- | --- | --- |
| Studio action | `app/studio/stories/actions.ts` | Server actions `createStoryAction`, `saveStoryAction`, `publishStoryAction`, `unpublishStoryAction`. They call `requireStudio`, then the library, and turn errors into redirects. |
| Studio context | `lib/studio/context.ts` | `requireStudio` resolves the signed-in person to an actor for the Studio. |
| MCP endpoint | `app/mcp/route.ts`, `lib/mcp/server.ts` | Verifies the bearer token, resolves the assistant connection, and runs the tool. |
| MCP tools | `lib/mcp/tools.ts` | `storyDraft` and `contentPublish` wrap the same library calls as the Studio. |
| Permission module | `lib/permissions/index.ts` | `loadActor` builds the actor from role assignments; `can` answers each action and scope. |
| Story library | `lib/studio/stories.ts` | `createStory`, `updateStory`, `publishStory`, `unpublishStory`, `listPublishedStories`, `getPublishedStory`. |
| Audit library | `lib/audit/index.ts` | `recordChange` writes the audit row; `undoChange` reverses a change inside its window. |
| Public pages | `app/[school]/page.tsx`, `app/[school]/stories/[slug]/page.tsx`, `app/[school]/teams/[sport]/page.tsx` | Read published rows only. |

## End-to-end sequence

```mermaid
sequenceDiagram
  participant Coach as Coach in Studio
  participant AI as AI assistant
  participant Edge as Studio action or MCP tool
  participant Perm as Permission module
  participant Stories as Story library
  participant DB as Database
  participant Audit as Audit log
  participant Public as Public pages
  Coach->>Edge: save draft or publish form
  AI->>Edge: bearer token then story draft or publish tool
  Edge->>Perm: loadActor for the person with optional connection id
  Edge->>Stories: createStory or publishStory with the actor
  Stories->>DB: look up the team or the story
  Stories->>Perm: can story.draft or story.publish
  alt denied
    Stories-->>Edge: PermissionError
  else allowed
    Stories->>DB: insert or update the story row
    Stories->>Audit: recordChange with before after and undo time
  end
  Edge-->>Coach: redirect with message or tool result
  Public->>DB: next request reads published rows only
```

Caption: one story write, from the Studio form or an assistant tool call, through the shared permission check and audit entry to the next public page request.

## 1. Actor resolution

The actor is the single input every permission check uses. The two entry points build it differently.

**Studio.** `requireStudio` reads the Better Auth session. A signed-out visitor is redirected to `/sign-in` with a `next` parameter. For a signed-in person it calls `loadActor` with today's Pacific date. `loadActor` returns the person's role assignments whose start date has passed and whose end date has not, plus the set of teams whose head coach allows assistants to publish. The Studio actor has no `agentConnectionId`, so drafts it creates are not marked as agent drafts.

**MCP.** `POST /mcp` runs `requireMcpAuth` first. It checks the bearer token's signature, issuer, audience and expiry, and answers a missing or invalid token with the 401 challenge. `serveMcp` then calls `resolveConnection`. It takes the person from `sub` and the OAuth client from `azp` or `client_id`, reuses the newest non-revoked `agent_connection` row for that pair or creates one, and refuses any token issued at or before the latest revocation of that connection with HTTP 403. The resulting actor is built with the same `loadActor` call, with `agentConnectionId` set.

The connection id changes no grant. The permission module says agents act with exactly the grants of the person who connected them, so the rules below apply the same way to both paths.

## 2. Permission check

Each library function checks permission in a fixed order: first that the target exists, then the action.

- **Create** (`createStory`): `teamScope` looks up the team and throws a `ValidationError` ("That team doesn't exist.") if it is missing. Then `require(ctx, "story.draft", scope, "write stories")` runs. A denial throws a `PermissionError` ("You can't write stories for this team.").
- **Edit** (`updateStory`): the story must exist and have a team, or a `ValidationError` ("That story doesn't exist.") is thrown. It requires `story.draft`. If the story is already published, it also requires `story.publish`, because the edit changes words that are already public.
- **Publish** (`publishStory`): requires `story.publish`. A denial for an assistant who has the draft right but not publish rights gets the message "You can draft this story, but publishing needs the head coach or an athletic director."
- **Unpublish** (`unpublishStory`): accepts either `story.publish` or `content.takedown`. A denial throws a `PermissionError` ("Only the head coach or an athletic director can unpublish this story.").

Who holds each action is decided in `lib/permissions/index.ts`:

- Head coaches hold `story.draft` and `story.publish` on their own team.
- Assistant coaches hold `story.draft` on their team. They get `story.publish` only when the team's publish rule sets `assistantsMayPublish`.
- School ADs hold both at every team in their school. Secretaries hold neither.
- `content.takedown` belongs to school and district ADs, so only they can unpublish a coach's story that the coach can no longer take down themselves.

The Studio story page mirrors these checks. It shows the Publish button only when the viewer has `story.publish`, and otherwise shows "The head coach or an athletic director publishes this story." The server action checks again, so a hidden button is not the only guard.

## 3. Draft

`createStory` validates the input with `text`: title is required and up to 120 characters; summary is optional and up to 240; body is required and up to 8,000. A blank required field throws a `ValidationError`, and the body message is "The story can't be empty." An optional game must belong to the same team (`checkGame`), otherwise the message is "Pick one of this team's games, or none."

The row is inserted with `status` defaulting to `draft`, `authorId` set to the person, `draftedByAgent` set to true only when the actor carries a connection id, and a slug from `uniqueSlug`. The slug is the title slugified, with `-2`, `-3` and so on added on collision within the school. After 99 collisions the call throws "Too many stories with that title."

The Studio then redirects to the editor with "Draft saved. Only people in the Studio can see it." The MCP `storyDraft` returns the story id, its status and a Studio link, and tells the assistant to publish with `psd_athletics_content_publish`.

## 4. Publish

`publishStory` loads the story, checks `story.publish`, and sets `status` to `published`. It sets `publishedAt` to the current time only if the story has none, so re-publishing keeps the first publish time. It then records the change.

Two details matter for readers of the public site:

- Editing a published title changes the public URL. `updateStory` keeps the slug when the title is unchanged, but otherwise generates a new unique slug from the new title. The old `/[school]/stories/[slug]` address then no longer matches a published story.
- `unpublishStory` sets `status` back to `draft` and clears `publishedAt`. It does not delete the row.

The Studio success message is "Published to the team page and school home." MCP `contentPublish` returns the public story URL.

## 5. Audit entry and undo window

Every write in this flow ends in `recordChange`, which inserts an `audit_log` row with:

- `actorPersonId` and `agentConnectionId` (null for Studio actions), so an assistant's change is attributable to the person and to the connection;
- `verb` (`create`, `update`, `publish`, `unpublish`), `objectType` `story` and `objectId`;
- `schoolId` and `teamId` from the scope;
- `before` and `after` snapshots of the whole story row, including the title, summary and body text;
- `undoUntil`, which is the change time plus `UNDO_MINUTES` (30) when that value is positive, and `createdAt`.

The undo window is enforced in two places. `undoChange` refuses a change whose window has passed, a change that is already undone, and any actor other than the person who made the change unless they hold `content.takedown` on the scope. The Studio Activity list offers an Undo button only when the window is still open, the change is not undone, it is not itself an undo row, and the viewer is allowed to undo it. Note the boundary: `undoChange` accepts a change whose `undoUntil` equals the current time, while the Activity list requires it to be strictly later. Both reject anything after the window.

Undo restores the earlier version. A created story is deleted, a deleted row is re-inserted, and an edit or publish is replaced by the `before` snapshot. The original audit row is marked with `undoneBy` and `undoneAt`, and an `undo` row is written with `before` and `after` swapped and no undo window. Undo rows cannot be undone.

## 6. Public rendering

Once published, the story appears in three places, all reading published rows only:

- **School home.** `listPublishedStories` loads the four most recent published stories for the school, and the first is the feature.
- **Story page.** `/[school]/stories/[slug]` calls `getPublishedStory`, which takes the newest 200 published stories for the school and finds the matching slug. A draft, an unpublished story, or a story outside that window returns not found.
- **Team page.** `getTeamContent` returns stories where `status` is `published`, ordered by publish time.

Freshness depends on where the change came from. The Studio server actions call `revalidatePath("/[school]", "layout")` after a successful save, publish or unpublish. The MCP `contentPublish` path does not call `revalidatePath`. This is safe because the school, story and team pages call `connection()` before they load data, so they render per request rather than from a cached copy. A reader changing those pages should keep that dependency in mind.

## Failure paths

| Failure | Where raised | What the caller sees |
| --- | --- | --- |
| Signed out | `requireStudio` | Redirect to `/sign-in?next=...`. Not an application error. |
| Team does not exist | `teamScope` in `createStory` | `ValidationError`: "That team doesn't exist." |
| Story does not exist or has no team | `load` in `stories.ts`, MCP `storyDraft` and `contentPublish` | `ValidationError`: "That story doesn't exist." or "No story with that id..." |
| Draft not permitted | `require` for `story.draft` | `PermissionError`: "You can't write stories for this team." |
| Publish not permitted | `require` for `story.publish` | `PermissionError` with the publishing message, or the unpublish message for `unpublishStory`. |
| Empty or over-length field | `text` | `ValidationError` with the field name and limit. |
| Game from another team | `checkGame` | `ValidationError`: "Pick one of this team's games, or none." |
| Undo refused | `undoChange` | A result object with a reason, not an exception. The Studio action throws the reason. |
| Revoked assistant token | `resolveConnection` | HTTP 403 with "This assistant was turned off in the Studio. Connect it again to use it." |
| Invalid or missing token | `requireMcpAuth` | 401 challenge. |

In the Studio, `fail()` in `app/studio/stories/actions.ts` catches only `ValidationError` and `PermissionError`. It redirects back to the page with the message in an `error` query parameter, and the page shows it in an alert banner. Any other error is rethrown. On success, the action redirects with a `saved` message instead.

Over MCP, `run()` in `lib/mcp/server.ts` turns the same two error classes into tool results with `isError` set and the plain message, so the assistant can correct its input. Other errors propagate. Tool results are capped at 20,000 characters.

## Tests that pin this flow

- `lib/studio/stories.test.ts`: drafts stay private until publish, publish is audited, assistants can draft but not publish unless allowed, other teams and empty bodies are refused, an edit and unpublish are both undoable, and a game must belong to the same team.
- `lib/audit/audit.test.ts`: the audit row carries the actor, object, school, team, undo window and agent connection; undo restores edits, removes creations and restores deletions; the window, repeat undo and unauthorized undo are refused; the undo itself is logged.
- `lib/permissions/permissions.test.ts` and `lib/permissions/load-actor.test.ts`: publish rights per role, assistant publishing with and without the rule, school and district scope, and grants that start or end by date.
- `lib/mcp/tools.test.ts`: an assistant's draft is audited with its connection id, publishing returns the public URL, and an assistant without publish rights is refused.
- `lib/mcp/server.test.ts`: tools run as the signed-in person, tool errors say what to do next, and a revoked connection gets 403.

For how these suites fit the wider strategy, see [Test strategy](../testing/test-strategy.md). For the layer rules that keep the Studio, MCP and public pages on one library, see [Layers and boundaries](../architecture/layers-and-boundaries.md).
