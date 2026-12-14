---
type: Integration
title: MCP server and AI assistant connections
description: "How the /mcp endpoint serves seven PSD athletics tools to OAuth-connected AI assistants, acting with exactly the connecting person's grants, audited per connection, with revocation that refuses tokens issued before it."
tags: [mcp, agents, oauth, audit, studio, permissions]
openwiki:
  roles: [integration, domain]
  change_kinds: [mcp-tools, public-api, permissions]
  source_paths: [app/mcp/route.ts, lib/mcp/server.ts, lib/mcp/tools.ts, lib/mcp/connection.ts, lib/auth/server.ts, lib/audit/index.ts, lib/permissions/index.ts, server.json, docs/MCP.md]
  invariants: [An assistant acts with exactly the connecting person's grants and never more., Every change an assistant makes is recorded in the audit log with the connection id., Read tools are not audited., A token issued before the latest revocation of the same person and client stays refused even after reconnecting., Tools never return student contact, medical or eligibility data., No update_schedule, share_to_social or upload_media tool is offered.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-2bebf081ade4d8a6a508e327
    resource: repo://app/connect/page.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-352a9b8e739bbacdf21aa4e2
    resource: repo://app/studio/assistants/actions.ts
  - id: openwiki-source-b88f05a67b8a24b17755e715
    resource: repo://docs/MCP.md
  - id: openwiki-source-3ece8b375c02eb41cadf64c6
    resource: repo://e2e/mcp.spec.ts
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-595e6ce758179fbd4489df4a
    resource: repo://lib/feed/posts.ts
  - id: openwiki-source-5005d5d2e34e42d2dd99e2af
    resource: repo://lib/mcp/connection.test.ts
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
  - id: openwiki-source-ecab154eac6d77ed3c900fa0
    resource: repo://lib/studio/activity.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
  - id: openwiki-source-473f90618eb7a29163e2c2d5
    resource: repo://lib/studio/team-content.ts
  - id: openwiki-source-1dc440f1c32e4b1aa3404861
    resource: repo://server.json
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# MCP server and AI assistant connections

**Consult this page** when changing the `/mcp` endpoint, an MCP tool, the assistant connection lifecycle, or the Studio's Assistants screen. The server is implemented: `app/mcp/route.ts` serves it, and `lib/mcp/` holds the tools and connection logic. `docs/MCP.md` and `server.json` are the public inventory and registry entry; they must match the tool list here.

## Responsibilities

The MCP layer is a thin adapter over the same library the Studio uses. It does three things:

- authenticates the bearer token and resolves it to one person and one OAuth client, creating or reusing an `agent_connection` row;
- builds an actor for that person with the connection id attached, so every permission check and audit row carries the assistant's identity;
- exposes seven tools whose bodies call the shared Studio and feed functions. The MCP layer never implements its own authorization.

## Entrypoints

| File | Role |
|---|---|
| `app/mcp/route.ts` | `POST` runs `requireMcpAuth`, then `serveMcp`. `GET` and `DELETE` return 405 with `Allow: POST`. |
| `lib/mcp/server.ts` | `buildServer` registers the seven tools; `serveMcp` resolves the connection, loads the actor and hands the request to a stateless streamable HTTP handler. |
| `lib/mcp/tools.ts` | Seven exported tool functions: `teamsList`, `scheduleGet`, `draftsList`, `storyDraft`, `rosterUpdate`, `feedPost`, `contentPublish`. |
| `lib/mcp/connection.ts` | `resolveConnection`, `revokeConnection`, `listConnections`. |
| `lib/auth/server.ts` | Better Auth configuration: `jwt()` and `mcp()` plugins, dynamic client registration, the `/connect` consent page and the `/mcp` resource. |
| `app/studio/assistants/actions.ts` | The "turn off" action on the Studio Assistants screen; calls `revokeConnection` with the person's id. |

## Request flow

```mermaid
sequenceDiagram
  participant AI as AI assistant
  participant Route as app mcp route
  participant Auth as requireMcpAuth
  participant Srv as serveMcp
  participant Conn as resolveConnection
  participant Perm as loadActor
  participant Tool as Tool function
  participant Audit as recordChange
  AI->>Route: POST with bearer token
  Route->>Auth: verify signature issuer audience expiry
  Auth-->>AI: 401 challenge when missing or invalid
  Auth->>Srv: verified claims
  Srv->>Conn: person from sub and client from azp
  Conn-->>Srv: connection id or refusal 403
  Srv->>Perm: actor with grants and connection id
  Srv->>Tool: call as that actor
  Tool->>Audit: record change when the tool writes
  Tool-->>AI: JSON text result or tool error
```

Caption: how an assistant request is authenticated, resolved to a connection and run as the signed-in person.

Token verification happens before `serveMcp`. The route comment and `requireMcpAuth` check signature, issuer, audience (the `/mcp` resource) and expiry. There is no token passthrough: the server never forwards the token to another service.

## Connections

Each person and OAuth client pair has one live `agent_connection` row.

- `resolveConnection` reads `sub` as the person and `azp` or `client_id` as the client. A token without both is refused.
- It reuses the newest row for that pair if it is not revoked, updating `lastUsedAt` and `expiresAt` from the token. If there is no such row, or the newest is revoked, it inserts a new row named after the OAuth client (up to 80 characters, or "AI assistant").
- `listConnections` shows the person's own connections, newest first, with revoked ones marked. The Studio Assistants screen uses it.

```mermaid
stateDiagram-v2
  [*] --> Active: first verified call creates row
  Active --> Revoked: person turns it off in Studio
  Revoked --> Active: connect again creates a new row
```

Caption: an assistant connection is created on first use, becomes revoked when the person turns it off, and reconnecting creates a new row rather than reviving the old one.

## Revocation

`revokeConnection` is limited to the person's own active connection. In one transaction it sets `revokedAt` on the row and deletes that person's OAuth access tokens, refresh tokens and consent for the same client. It returns false for another person's id or an already-revoked row.

Revocation is enforced on tokens that still exist as signed JWTs:

- `resolveConnection` finds the latest `revokedAt` across all of the person's connections to that client.
- Any token whose `iat` is at or before that time is refused with the message "This assistant was turned off in the Studio. Connect it again to use it."
- Connecting again issues a new token with a later `iat`, which is accepted and gets a new connection row. A token issued before the revocation stays refused after the reconnect.

`serveMcp` returns this refusal as a JSON-RPC error with HTTP 403. Missing or invalid tokens get the 401 challenge from `requireMcpAuth` instead, so clients know to sign in.

## Acting as the person

`serveMcp` calls `loadActor` for the person, with today's date (Pacific) and the connection id. The actor has the person's current role grants, which are active role assignments whose start date has passed and whose end date has not. `loadActor` also reads the `publish` rule, so an assistant coach may publish only where the head coach allowed it.

The connection id changes nothing about permissions: `lib/permissions/index.ts` says grants are unchanged for an agent. Every tool checks `can` through the Studio functions it calls. Two consequences follow:

- A tool returns "can't" errors for the same reason the Studio would refuse the action.
- `teamsList` tells the assistant which of its person's teams allow writing stories, publishing stories, editing the roster and posting to the feed.

There are no preview or confirmation steps. The assistant performs the change immediately if the person's role allows it. Safety comes from the audit trail, the undo window and the revocation control.

## Tool set

The server registers exactly the seven exported functions of `lib/mcp/tools.ts`. Tool names follow `psd_athletics_<resource>_<verb>`.

| Tool | Kind | Behavior | Who can use it |
|---|---|---|---|
| `psd_athletics_teams_list` | Read | The person's teams (those where they may write stories or upload photos), with team ids, a team page link and what the assistant may do for each. | Anyone signed in with a relevant grant |
| `psd_athletics_schedule_get` | Read | Games with date, start time, opponent, home or away, venue, status and result. Defaults to the person's teams; an explicit `team_id` may name any team. Paged by cursor, at most 50 per page. Unknown values are null. | Anyone signed in |
| `psd_athletics_drafts_list` | Read | Draft stories and draft feed posts on the person's teams (at most 50 each, newest first), and unpublished roster entry counts per team. | Holders of a team grant |
| `psd_athletics_story_draft` | Write | Creates a draft story for a team, or edits an existing one by `story_id`. Editing a published story needs publish rights. Story rows record `drafted_by_agent`. | `story.draft` holders |
| `psd_athletics_roster_update` | Write, destructive hint | Adds roster entries and removes entries by id. | `roster.edit` holders |
| `psd_athletics_feed_post` | Write | Posts a `note` or `score` to a team feed; live at once. A `score` needs a `game_id`. | `feed.post` holders |
| `psd_athletics_content_publish` | Write, idempotent | Publishes a story (`id`), a team's unpublished roster entries (`team_id`), or a draft feed post (`id`). | Whoever the permission module allows |

Every tool has `readOnlyHint` and `destructiveHint` annotations. Only `psd_athletics_roster_update` is destructive, because it can remove roster entries.

**Not offered:** `update_schedule` (Arbiter is the source of truth), `share_to_social` (no official-account integration), and `upload_media` (photos come through the Studio, where image descriptions and holds apply). `docs/MCP.md` records these exclusions.

### Input and output rules

- Story text is plain text: title up to 120 characters, summary up to 240, body up to 8,000. Story bodies are limited, and the tool description asks the assistant to use first name and last initial and not to invent facts.
- Roster names must match the district rule of first name and last initial, such as "Alex R.". Jersey numbers are 1 to 3 digits, positions are up to 30 characters, and grades are 9 to 12. New roster entries stay unpublished until `psd_athletics_content_publish` with kind `roster`.
- Feed posts are up to 500 characters. Score updates are words only and never change a game's recorded score. Photos never come through MCP, so `feedPost` passes an in-memory photo storage and no photos.
- A result larger than 20,000 characters is cut and ends with a note asking the caller to narrow the request.
- `ValidationError` and `PermissionError` from the Studio become tool results with `isError` and the plain-language message, so the assistant can act on them. Other errors propagate.

### Data that tools never return

Tool outputs contain only the fields above: team names and ids, games, story and post titles and bodies, roster display names, jersey numbers, positions and grades, and links into the Studio or public site. No tool returns student contact details, medical or eligibility records, Final Forms data, family alert contacts or photo-report contacts. The consent screen tells the person the same thing.

## Audit and undo

Every change an assistant makes goes through the same library functions as the Studio, and each of them calls `recordChange`. That writes an `audit_log` row with the actor, the verb, the object, its school and team, before and after snapshots, and `agent_connection_id` set to the connection. The Studio Activity page marks such rows as made through an AI agent.

- Read tools write no audit rows.
- Each change has an undo window of 30 minutes (`UNDO_MINUTES`). Undo happens in the Studio Activity list, not through MCP. The person who made the change can undo it, as can anyone with `content.takedown` for the school or team.
- Undoing a change writes its own `undo` row, which is not undoable.

## Consent and onboarding

The assistant registers itself through dynamic client registration, which grants nothing. The person must sign in with a verified psd401.net Google account and allow the assistant on `/connect`. That screen lists what the assistant can do for the person's teams and what it cannot do, including reading student contact, medical or eligibility information. Consent is always requested because `serveMcp` acts only for tokens that already passed the OAuth flow.

## Configuration and operations

- Endpoint: `${baseUrl()}/mcp`, where the base URL comes from `BETTER_AUTH_URL` (default `http://localhost:3000`). Access tokens are audience-bound to that resource.
- `server.json` describes the remote as `https://athletics.psd401.net/mcp`, with the risk tier MCP-3 and OAuth 2.1 auth. The registry metadata lists the data touched and points to `docs/MCP.md`.
- Google sign-in needs `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`. Password sign-in is only for development people.
- Before production (`docs/MCP.md`): gateway placement, MCP scanning and an eval suite in CI, turning on the repository's `mcp-server` property, and whether Technology Services prefers client ID metadata documents over dynamic registration.

## Change recipe: add or change a tool

1. Add the function to `lib/mcp/tools.ts`. Call the existing Studio or feed functions so permissions, validation and audit come from the shared library.
2. If it writes, ensure the underlying function calls `recordChange` with the actor and the scope, so the connection id is recorded and the change can be undone.
3. Register it in `buildServer` in `lib/mcp/server.ts` with a `psd_athletics_<resource>_<verb>` name, a plain-language description, a zod input schema and correct `ToolAnnotations`.
4. Update `docs/MCP.md`, `server.json` if the data touched changes, and this page's tool table.
5. Add tests: role denial, the expected output shape and no contact data in the output. Escalate to Technology Services if the tool writes rosters or posts publicly beyond the tier-3 controls.

## Tests that matter

- `lib/mcp/connection.test.ts` covers connection creation and reuse, revocation of tokens, refusal of pre-revocation tokens after reconnecting, and the person-only scope of listings.
- `lib/mcp/server.test.ts` covers the seven-tool list with its annotations, tools running as the signed-in person, plain-language errors, and the 403 refusal after revocation.
- `lib/mcp/tools.test.ts` covers each tool against seeded data: paged schedules with unknown values as null, drafts that record the connection, publication limits, roster name rules and the feed scope.
- `e2e/mcp.spec.ts` runs the whole flow against the dev server: discovery, the 401 challenge, dynamic registration, PKCE authorization, consent, a token, seven tools, drafting and publishing a story, and turning the assistant off.
