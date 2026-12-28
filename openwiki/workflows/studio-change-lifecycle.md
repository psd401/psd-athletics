---
type: workflow
title: "Studio change lifecycle: permission, write, audit and undo"
description: "End-to-end flow of a content change made from a Studio server action or an assistant's MCP tool call: session or connection resolution, the can() permission gate, the write, recordChange snapshots, the 30-minute undo window, and the public read path."
tags: [studio, workflow, permissions, audit, undo, mcp, publishing]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-8bc120c44945d6522e7daaf5
    resource: repo://app/%5Bschool%5D/stories/%5Bslug%5D/page.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-b0a5d1877f5f67302d2d527a
    resource: repo://app/studio/activity/page.tsx
  - id: openwiki-source-e663425dcf4ede2222b5f308
    resource: repo://app/studio/photos/%5Bid%5D/upload/route.ts
  - id: openwiki-source-3e14f1d617a4c0246a8363cc
    resource: repo://app/studio/photos/actions.ts
  - id: openwiki-source-06a3c4897a2326cebf573a9e
    resource: repo://app/studio/post/actions.ts
  - id: openwiki-source-c10907c5f69bf34b2cc19255
    resource: repo://app/studio/stories/actions.ts
  - id: openwiki-source-c0e7cf79de4c0c509e28f667
    resource: repo://app/studio/teams/%5Bid%5D/actions.ts
  - id: openwiki-source-e0b995a2fb963cdbcd619db5
    resource: repo://lib/audit/audit.test.ts
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-595e6ce758179fbd4489df4a
    resource: repo://lib/feed/posts.ts
  - id: openwiki-source-5005d5d2e34e42d2dd99e2af
    resource: repo://lib/mcp/connection.test.ts
  - id: openwiki-source-0c6b6df664d3539b473dceab
    resource: repo://lib/mcp/connection.ts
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
  - id: openwiki-source-eba5cebb576e20e03fda59de
    resource: repo://lib/photos/albums.ts
  - id: openwiki-source-ecab154eac6d77ed3c900fa0
    resource: repo://lib/studio/activity.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
  - id: openwiki-source-cc8d90c3c4a7bd751fa834ce
    resource: repo://lib/studio/errors.ts
  - id: openwiki-source-e956602b374be746c587ecf6
    resource: repo://lib/studio/people.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
  - id: openwiki-source-473f90618eb7a29163e2c2d5
    resource: repo://lib/studio/team-content.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Studio change lifecycle: permission, write, audit and undo

A content change in this app has one of two entry paths, but both end in the same shared library code. A signed-in staff member acts through a Studio server action. An AI assistant acts through an MCP tool call, as the staff member who connected it. Both paths reach the same domain functions, the same `can()` gate, and the same `recordChange` audit write. This page traces that path from entry to the public read path, and covers the undo window.

For the permission rules themselves, see [Roles, permissions and privacy](../domain/roles-permissions-privacy.md). For the MCP endpoint and OAuth details, see [Studio agents and MCP server](../integrations/mcp-server-and-agents.md).

## The two entry paths

| Entry | Who identifies the actor | Actor built by | Audit row carries |
|---|---|---|---|
| Studio server action (for example `app/studio/stories/actions.ts`, `app/studio/teams/[id]/actions.ts`, `app/studio/photos/actions.ts`, `app/studio/people/actions.ts`) | The browser session, read by `requireStudio` | `loadActor(db, userId, today)`, with no connection id | `agentConnectionId` is `null` |
| MCP tool call (`POST /mcp`, seven `psd_athletics_*` tools) | The verified bearer token, resolved by `resolveConnection` to an `agent_connection` row | `loadActor(db, personId, today, connectionId)` in `serveMcp` | The assistant's connection id |

A third, narrower entry is the photo upload route handler (`app/studio/photos/[id]/upload/route.ts`). It checks the Origin header and the session, builds an actor with `loadActor`, and calls `addPhotos`. It is not a server action, so it accepts large bodies, but it uses the same library functions and the same audit write.

## Sequence

The diagram shows one change from each entry path. Both paths pass through `can()` inside the domain function, then write the row and call `recordChange`.

```mermaid
sequenceDiagram
    participant Studio as Studio server action
    participant Assistant as AI assistant over MCP
    participant Mcp as serveMcp
    participant Conn as resolveConnection
    participant Ctx as requireStudio
    participant Domain as Shared domain function
    participant Perm as can
    participant Audit as recordChange
    participant DB as Database

    Studio->>Ctx: requireStudio with return path
    Ctx->>DB: loadActor grants with no connection id
    Ctx-->>Studio: StudioContext with actor
    Studio->>Domain: change with ctx and input
    Assistant->>Mcp: tool call with verified token claims
    Mcp->>Conn: resolveConnection with claims and clock
    Conn->>DB: find or create agent connection row
    Conn-->>Mcp: connection id and person id
    Mcp->>DB: loadActor grants with connection id
    Mcp->>Domain: tool function with ToolContext
    Domain->>Perm: can actor action scope
    Perm-->>Domain: allowed or PermissionError
    Domain->>DB: insert update or delete the row
    Domain->>Audit: recordChange with before and after
    Audit->>DB: insert audit log row
    Domain-->>Studio: saved row
    Domain-->>Mcp: tool result
```

The diagram is the single flow for both paths. Two points are easy to miss from the diagram alone:

- Both paths call `loadActor` with the same grant rules. Only the connection id differs. The assistant gets no extra grants.
- The write and the `recordChange` insert are two separate database statements, not one transaction. Among the change paths on this page, only `undoChange` wraps its work and its audit rows in a transaction.

## 1. Identify the actor

**Studio path.** `requireStudio` in [lib/studio/context.ts](../../lib/studio/context.ts) reads the Better Auth session from the request headers. A signed-out visitor is redirected to `/sign-in` with the return path. For a signed-in person, it loads the actor for today's date, the school and team lists, and a `can` helper bound to that actor. It also computes `myTeams`, the teams where the person can draft a story or upload a photo.

**MCP path.** `app/mcp/route.ts` wraps `serveMcp` with `requireMcpAuth`, which checks the bearer token before the handler runs. Inside `serveMcp` in [lib/mcp/server.ts](../../lib/mcp/server.ts), `resolveConnection` runs first. If it refuses, the request gets a 403 and no tool runs. If it accepts, `serveMcp` loads the actor with the connection id and builds the `ToolContext` that every tool receives.

`resolveConnection` in [lib/mcp/connection.ts](../../lib/mcp/connection.ts) works like this:

- It needs a token whose subject (`sub`) names a person and whose `azp` or `client_id` names an OAuth client. Otherwise it refuses.
- It refuses any token issued at or before the latest revocation of that person's connection to that client. The message tells the person to connect the assistant again.
- If the latest connection row is not revoked, it reuses that row and updates `lastUsedAt` and `expiresAt`.
- If there is no usable row, it creates one, named after the OAuth client name (or "AI assistant").

## 2. Permission gate

`can(actor, action, scope)` in [lib/permissions/index.ts](../../lib/permissions/index.ts) is the single rule function. It returns true when any of the actor's grants allows the action on the scope. The district athletic director is allowed everything, except `social.share`, which only the district athletic director holds. School-level roles match on school. Team-level roles match on both the team and its school. An assistant coach also gains the publishing actions (`story.publish`, `album.publish`) when the team's rules allow assistants to publish.

`loadActor` only includes role assignments that have started and have not ended by today's date. For an MCP call, the connection id is attached to the actor, and the grants are unchanged. The actor therefore holds exactly the grants of the person who connected the assistant.

Domain functions call `can()` through small helpers. The helper's name and error text vary by module:

- `require` in `lib/studio/stories.ts` throws a `PermissionError`. For `story.publish`, the message says the person can draft the story but publishing needs the head coach or an athletic director.
- `authorize` in `lib/studio/team-content.ts` checks the team scope and tells the person to ask the head coach or athletic director.
- `need` in `lib/photos/albums.ts` checks any of a list of actions.
- `createPost` and `publishPost` in `lib/feed/posts.ts` check `feed.post` directly.
- `canAssign` in `lib/permissions/index.ts` wraps `can()` for role assignment. `assignRole` and `endRole` in `lib/studio/people.ts` use it.

Because the MCP tools call these same domain functions, an assistant's write is refused by the same check as the Studio form. The tool layer adds one extra check of its own: `rosterUpdate` in `lib/mcp/tools.ts` tests `roster.edit` before it adds or removes entries. The domain function still runs its own check.

## 3. Write and record

After the gate passes, the domain function performs the write, then calls `recordChange`. Examples:

- `createStory` inserts the story, then records a `create` with `before: null` and the new row as `after`.
- `updateStory` loads the current row as `before`, updates it, then records `update` with both snapshots. Editing a published story also requires `story.publish`.
- `publishStory` and `unpublishStory` record `publish` and `unpublish` with the row before and after.
- `addRosterEntry`, `removeRosterEntry`, `publishRoster`, `addDocument`, `removeDocument`, `addSponsor` and `removeSponsor` in `lib/studio/team-content.ts` follow the same pattern.
- `createAlbum`, `addPhotos`, `describePhoto`, `releasePhoto`, `removePhoto`, `publishAlbum`, `unpublishAlbum` and `decideReport` in `lib/photos/albums.ts` record their own verbs.
- `createPost`, `removePost` and `publishPost` in `lib/feed/posts.ts` record `post`, `remove` and `publish`.
- `assignRole` and `endRole` in `lib/studio/people.ts` record `assign`, `remove` or `end`. `endRole` removes the row when the role has not started yet, and ends it yesterday when it has.

`recordChange` in [lib/audit/index.ts](../../lib/audit/index.ts) inserts one `audit_log` row. The row stores:

- the actor's person id and the agent connection id (or `null`),
- the verb, the object type and the object id,
- the school and team from the scope,
- the `before` and `after` snapshots,
- `undoUntil`, which is `createdAt` plus `undoMinutes` (default `UNDO_MINUTES`, 30). If `undoMinutes` is 0 or less, `undoUntil` is `null`.

The nine object types that can be recorded (`coach_note`, `story`, `roster_entry`, `document`, `sponsor`, `role_assignment`, `album`, `photo`, `feed_post`) are the same nine keys in the `tables` map that `undoChange` uses. Every `recordChange` call site in the library uses one of these types.

## Assistant attribution

When an assistant makes the change, the actor carries its connection id, and every row it writes is attributed to that connection:

- `recordChange` copies `actor.agentConnectionId` into the audit row.
- `createStory` sets `draftedByAgent` on the new story when the actor has a connection id. The MCP `psd_athletics_drafts_list` tool reports this as `drafted_by_assistant`.
- The Studio activity list marks a change as `viaAgent` when the audit row has a connection id.

The assistant's changes therefore show in the audit log under the staff member's identity and the assistant's connection id. The person who connected the assistant can turn it off, which revokes the connection and its OAuth tokens (see the MCP page linked above).

Read tools do not write audit rows. `psd_athletics_teams_list`, `psd_athletics_schedule_get` and `psd_athletics_drafts_list` in `lib/mcp/tools.ts` only read. Only changes are audited.

## Undo window

Every recorded change can be undone for 30 minutes by default. `undoChange` in `lib/audit/index.ts` applies these checks, in order:

1. The audit row must exist.
2. It must not already be undone (`undoneAt` is null).
3. `undoUntil` must be set and not earlier than the current time. Otherwise the reason is "The undo window has closed."
4. The actor must be the person who made the change, or hold `content.takedown` for the change's school and team. The school athletic director and the district athletic director hold that action.
5. The object type must be one of the nine restorable types.

When the checks pass, `undoChange` runs one transaction that restores the earlier state:

- If `before` is `null` (the change was a creation), the row is deleted.
- If `after` is `null` (the change was a deletion), the `before` snapshot is inserted again. Timestamp fields are revived from strings to dates.
- Otherwise the row is updated with the `before` fields.

The same transaction marks the original audit row with `undoneBy` and `undoneAt`, then writes a new `undo` audit row. The `undo` row swaps the snapshots, copies the connection id of the actor who performed the undo, and has `undoUntil` set to `null`. An `undo` row cannot be undone itself.

The undo control lives in the Studio. The activity page at `app/studio/activity/page.tsx` calls `undoChange` from a server action. The `canUndo` flag in `lib/studio/activity.ts` is true only when the window is open, the change is not already undone, the row is not an `undo` row, and the viewer is allowed to undo it. The seven MCP tools have no undo tool. The `psd_athletics_content_publish` description points the assistant's user to the Studio's Activity page.

## Public read path

Published content reaches the public through queries that filter on publication, not through the write path.

- Stories: `listPublishedStories` in `lib/studio/stories.ts` returns only rows where `status` is `published` and `publishedAt` is set. The school home page (`app/[school]/page.tsx`) uses it. `getPublishedStory` finds one story by school and slug for `app/[school]/stories/[slug]/page.tsx`. A draft or unpublished story never reaches either page.
- Photos: `photoForServing` in `lib/photos/albums.ts` marks a photo public only when its album is `published`, the photo has `publishedAt` set, and neither `hiddenReason` nor `heldReason` is set. `app/media/[photo]/[size]/route.ts` serves public photos with a five-minute public cache. Any other photo is served only to a signed-in person who holds `photo.upload` or `content.takedown` for that team. The full-size private copy is never served by this route.

After a successful change, the Studio server actions refresh the public site. The story, photo, post and album actions call `revalidatePath("/[school]", "layout")`. The team-page actions in `app/studio/teams/[id]/actions.ts` revalidate only the Studio team path, `/studio/teams/[id]`. Team-page content is therefore refreshed by normal rendering, not by that call.

## Failure behavior

- `ValidationError` and `PermissionError` are expected failures. The Studio server actions catch them and redirect back to the form with the message in an `error` parameter. Other errors are re-thrown.
- The MCP `run` wrapper in `lib/mcp/server.ts` turns the same two errors into tool results with `isError: true` and the plain-language message, so the assistant can correct its request. Other errors are re-thrown.
- `resolveConnection` refusals reach the MCP client as HTTP 403 with a JSON-RPC error, before any tool runs.
- Because the write and the audit insert are separate statements, a failure between them leaves the write without an audit row. The ordinary change paths do not wrap the write and its audit row in one transaction. `undoChange` does.

## Tests that matter

- `lib/audit/audit.test.ts` covers recording the window and the snapshots, recording an agent connection id, restoring an edit, removing a created row, restoring a deleted row, the window closing, the non-author refusal, the school athletic director's undo, the already-undone refusal, and logging the undo itself.
- `lib/mcp/tools.test.ts` covers the assistant's story write being audited with its connection id, publishing refused for an assistant without publish rights, roster changes staying unpublished until the roster is published, and tools refusing teams outside the person's grants.
- `lib/mcp/connection.test.ts` covers connection reuse, refusal of tokens issued before a revocation, and refusal of a token without a subject and client.
- `lib/permissions/permissions.test.ts` and `lib/permissions/load-actor.test.ts` cover the permission matrix and the effect of role start and end dates.

## Related pages

- [Runtime and data access](../architecture/runtime-and-data-access.md)
- [Photos](../domain/photos.md)
- [Roles, permissions and privacy](../domain/roles-permissions-privacy.md)
<!-- openwiki: broken internal link [../domain/team-content-and-feed.md] file "../domain/team-content-and-feed.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Team content and feed](../domain/team-content-and-feed.md)
- [Studio agents and MCP server](../integrations/mcp-server-and-agents.md)
- [Quickstart](../quickstart.md)
