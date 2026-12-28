---
type: Integration
title: MCP server and AI assistant access
description: "The live MCP endpoint at /mcp: bearer-token checks, connection resolution per person and OAuth client, revocation that keeps old tokens refused, the seven registered psd_athletics_* tools, and the rule that assistants never exceed their person's grants."
tags: [mcp, agents, oauth, audit, studio, permissions]
openwiki:
  roles: [integration, domain]
  change_kinds: [mcp-tools, public-api, permissions]
  source_paths: [app/mcp/route.ts, lib/mcp/server.ts, lib/mcp/tools.ts, lib/mcp/connection.ts, lib/auth/server.ts, lib/permissions/index.ts, lib/audit/index.ts, app/studio/assistants/actions.ts, docs/MCP.md, server.json, docs/SPEC.md, docs/DECISIONS.md]
  invariants: [Assistants act as the signed-in person through that person's grants and never exceed them., Every change an assistant makes is written to AuditLog with its agent connection id; read tools write no audit row., Turning an assistant off revokes its connection, and tokens issued before the revocation stay refused., The MCP server registers exactly seven tools, all named psd_athletics_*; there is no update_schedule, social-share or media-upload tool., Tool outputs never include student contact, medical, eligibility, Final Forms, family alert or photo-report contact data.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-2bebf081ade4d8a6a508e327
    resource: repo://app/connect/page.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-352a9b8e739bbacdf21aa4e2
    resource: repo://app/studio/assistants/actions.ts
  - id: openwiki-source-eedcd97e461041d0dc2226b1
    resource: repo://app/studio/assistants/page.tsx
  - id: openwiki-source-b88f05a67b8a24b17755e715
    resource: repo://docs/MCP.md
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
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
  - id: openwiki-source-04e314f8ce9e5b83dbf358f0
    resource: repo://lib/permissions/permissions.test.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
  - id: openwiki-source-473f90618eb7a29163e2c2d5
    resource: repo://lib/studio/team-content.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# MCP server and AI assistant access

**Consult this page** when changing the `/mcp` endpoint, how an AI assistant is connected or turned off, or any `psd_athletics_*` tool. The server is built and running in the repository. Its behavior is defined in code; the planning intent lives in `docs/SPEC.md` §8 and `docs/DECISIONS.md` (decision 112, 2026-10-09: an assistant has its person's full access, gated by OAuth alone).

## What exists

- **Endpoint.** `POST /mcp` in [app/mcp/route.ts](../../app/mcp/route.ts). `GET` and `DELETE` return 405 with `Allow: POST`. The server is stateless streamable HTTP and builds a fresh MCP server per request.
- **Tool surface.** Seven tools, registered in `buildServer` in [lib/mcp/server.ts](../../lib/mcp/server.ts) and implemented as plain functions in [lib/mcp/tools.ts](../../lib/mcp/tools.ts). See [the tool inventory](#tool-inventory).
- **Connections.** One `agent_connection` row per person and OAuth client, resolved in [lib/mcp/connection.ts](../../lib/mcp/connection.ts).
- **Consent and discovery.** The OAuth 2.1 provider is the Better Auth `mcp` plugin configured in [lib/auth/server.ts](../../lib/auth/server.ts). Consent is asked on the `/connect` page. The Studio's Assistants page (`/studio/assistants`) lists connections and turns them off.
- **Public manifest.** [server.json](../../server.json) and [docs/MCP.md](../../docs/MCP.md) describe the endpoint, auth, risk tier and tool inventory.

## Request path

Every request passes three gates before a tool runs: token verification, connection resolution, and the per-tool permission check inside the shared library. The sequence below shows one change tool call. Read tools follow the same path without the `can()` write check or the audit row.

```mermaid
sequenceDiagram
    participant Client as AI assistant
    participant Route as POST /mcp
    participant Auth as requireMcpAuth
    participant Conn as resolveConnection
    participant Tool as tool function (lib/mcp/tools.ts)
    participant Can as can()
    participant Rec as recordChange

    Client->>Route: JSON-RPC tools/call with Bearer token
    Route->>Auth: verify signature, issuer, audience (/mcp), expiry
    alt no valid token
        Auth-->>Client: 401 with RFC 9728 challenge
    else token verified
        Auth->>Route: claims (sub = person, azp = OAuth client)
        Route->>Conn: resolveConnection(db, claims, now)
        alt issued before the connection was turned off
            Conn-->>Route: refused with reason
            Route-->>Client: 403 "turned off in the Studio"
        else connection usable
            Conn-->>Route: connectionId, personId
            Route->>Tool: run with actor = loadActor(person, connectionId)
            Tool->>Can: can(actor, action, scope)
            alt grant missing
                Can-->>Tool: false
                Tool-->>Client: tool error (isError) saying what to do
            else grant present
                Can-->>Tool: true
                Tool->>Rec: recordChange(actor, verb, before, after)
                Rec-->>Tool: AuditLog row with agentConnectionId and undo_until
                Tool-->>Client: result text (truncated at 20,000 characters)
            end
        end
    end
```

## Authentication

`app/mcp/route.ts` wraps the handler in `requireMcpAuth` from `@better-auth/mcp`, bound to the resource `${baseUrl()}/mcp`. The check covers the bearer token's signature, issuer, audience (this resource) and expiry. A request without a valid token gets the RFC 9728 challenge so the client can start sign-in. A forged or malformed token gets 401. The server never forwards the token to another service (no token passthrough).

Assistants register themselves dynamically (RFC 7591) through the auth plugin. Registration grants nothing: a psd401.net person still signs in, and the `/connect` consent screen must be allowed. Consent is always asked. The consent screen is only shown for a signed OAuth query (`verifiedOAuthQuery`); an unsigned or forged query returns 404.

## Connection resolution

`resolveConnection` maps the verified claims to a connection:

1. The token must name a person (`sub`) and a client (`azp`, falling back to `client_id`). Otherwise the call is refused with a plain-language reason.
2. Token issue and expiry times come from `iat` and `exp`. Missing values fall back to the server clock and a one-hour expiry.
3. If the person has a revoked connection to this client and the token was issued at or before the latest revocation, the call is refused (see below).
4. The newest connection row for the person and client is reused when it is not revoked. Its `lastUsedAt` and `expiresAt` are updated on each call.
5. Otherwise a new row is inserted. Its `clientName` comes from the registered OAuth client name, truncated to 80 characters, or "AI assistant" when none exists.

So each person and OAuth client pair has one live connection at a time. The connection id is carried on the actor and written to every audit row the call produces, which is how Activity shows that a change was made through an assistant.

## Revocation

A person turns an assistant off on `/studio/assistants`. The `turnOffAction` server action calls `revokeConnection`, which only works on the person's own, not-yet-revoked connection. In one transaction it:

- sets `revokedAt` on the connection row;
- deletes the OAuth access tokens, refresh tokens and consent that belong to that person and OAuth client.

Revoked tokens stay refused. Because the deleted rows cannot be used and `resolveConnection` compares each token's issue time with the latest `revokedAt`, a token issued before the revocation keeps failing with 403 ("This assistant was turned off in the Studio. Connect it again to use it.") even after the person connects the assistant again. A reconnect issues a new token and creates a new, unrevoked connection row, and only tokens issued after the revocation are accepted.

## Actor and permissions

`serveMcp` loads the actor for the connection's person on the current Pacific date, with `loadActor(db, personId, today, connectionId)`. Only role assignments that have started and not ended count. The actor's grants are the person's grants unchanged; the connection id is added only for attribution.

Every tool that changes content checks the shared `can()` function from [lib/permissions/index.ts](../../lib/permissions/index.ts) (or the Studio function that calls it), so an assistant cannot do anything its person cannot do in the Studio. The MCP layer does not re-implement permissions. In practice:

- A head coach's assistant can draft and publish stories, edit the roster and post to the feed for that team.
- An assistant coach can draft stories and post to the feed. Publishing needs the head coach's `assistantsMayPublish` rule for the team.
- A school athletic director's grants reach every team at that school; the district AD's reach everything.
- `teamsList` tells the assistant, per team, which actions it can take.

Read tools use the same actor. `scheduleGet` can read any team's games, because schedules are public, but `teamOf` only checks the team exists; the other tools check `can()` for the team.

## Tool inventory

The server registers these seven tools (the e2e and unit tests both assert the list):

| Tool | Access | Annotations | What it does | Permission |
|---|---|---|---|---|
| `psd_athletics_teams_list` | Read | readOnly | Lists the person's teams and what the assistant may do on each | Any team where the person can draft a story or upload a photo |
| `psd_athletics_schedule_get` | Read | readOnly | Games with date, time, opponent, venue, status and result; paged with `cursor`, `limit` up to 50 | Schedules are public; defaults to the person's teams |
| `psd_athletics_drafts_list` | Read | readOnly | Unpublished stories, unpublished roster entry counts and draft feed posts on the person's teams | Person's teams |
| `psd_athletics_story_draft` | Change | write | Creates a story as a draft (`team_id`) or edits one (`story_id`) | `story.draft`; editing a published story also needs publish rights |
| `psd_athletics_roster_update` | Change | write, destructive | Adds roster entries (first name and last initial, jersey, position, grade) and removes entries | `roster.edit` on the team |
| `psd_athletics_feed_post` | Change | write | Posts a `note` or `score` update to a team feed, live at once | `feed.post`; score updates are words and never change the recorded game score |
| `psd_athletics_content_publish` | Change | write, idempotent | Publishes a story, a team's unpublished roster entries, or a draft feed post | `story.publish` or takedown rights, `roster.edit`, `feed.post` respectively |

Only `psd_athletics_roster_update` carries `destructiveHint: true`. All tools set `openWorldHint: false`, and all carry `readOnlyHint` and `destructiveHint` booleans.

### Not registered

- **Named in the earlier spec or inventory but absent from code:** `psd_athletics_media_upload`, `psd_athletics_social_share`. Photos come through the Studio, where image-description and hold rules apply; `social.share` exists only as a permission action that the district AD holds.
- **Not offered by design:** `update_schedule`. Arbiter is the source of truth for schedule changes ([schedule sync](schedule-sync-and-alerts.md)). `docs/MCP.md` also rules out `share_to_social` and a base64 upload tool.

The tool names in the earlier version of this page (`list_teams`, `get_schedule`, `draft_story`, `update_roster`, `post_update`, `publish`) are the short names used in design documents. Clients see only the `psd_athletics_*` names.

## Behavior that every tool shares

- **Errors.** `ValidationError` and `PermissionError` come back as tool errors (`isError: true`) with the message, which says what to do next (for example, "Call psd_athletics_teams_list for ids."). Any other error is rethrown.
- **Output size.** Each result is serialized as JSON and cut at 20,000 characters, with a note to narrow the request (`team_id`, `from`/`to`, `limit`).
- **Privacy.** Outputs contain team, game, story, roster directory and feed data only. Student contact, medical, eligibility, Final Forms, family alert and photo-report contact data are never returned. Roster input is limited to directory information.
- **Photos.** Feed posts from MCP never carry photos: `feedPost` passes an in-memory photo storage and no upload path is exposed.

## Auditing and undo

Every change goes through a Studio function that calls `recordChange` in [lib/audit/index.ts](../../lib/audit/index.ts) with `before` and `after` snapshots. For an assistant call, the row carries the connection id in `agentConnectionId`. The default undo window is 30 minutes (`UNDO_MINUTES`), stored as `undoUntil`.

Read tools do not write audit rows. The invariant "every tool call is audited" does not hold: only changes are. Undo runs through `undoChange`, which the acting person or anyone with `content.takedown` for the scope can use inside the window. Undo restores the before snapshot, marks the original audit row as undone, and writes an `undo` row attributed to the person who undid it.

## Built-in agents

`docs/SPEC.md` §8 names planned built-in agents (Studio, Sync and Comms). None of them exists in the code. The only agent surface that runs today is the external AI assistant reached through `/mcp`. Treat the planned agents as design intent, not as a source of behavior.

## Operations and configuration

- **Risk tier.** `docs/MCP.md` and `server.json` record risk tier MCP-3 until Technology Services decides otherwise. The tier requires gateway access, per-user authentication, full audit and code-owner review.
- **Open items.** `docs/MCP.md` lists gateway placement, `mcp-scan` and an eval suite in CI (these need the organization's reusable workflow), turning the repository's `mcp-server` property on, and whether to use Client ID Metadata Documents instead of dynamic registration.
- **Base URL.** `BETTER_AUTH_URL` sets the origin; the resource is `${BETTER_AUTH_URL}/mcp`. Tokens are audience-bound to that resource.
- **Manifest.** `server.json` describes the `streamable-http` remote at `https://athletics.psd401.net/mcp`.
- **Discovery.** The e2e flow fetches `/.well-known/oauth-protected-resource/mcp` and expects `resource` and `authorization_servers`. No route file for that path is in the repository (`app/.well-known` is empty), so it is expected to come from the auth plugin; verify it there before relying on it.

## Tests that matter

- `lib/mcp/server.test.ts` asserts the seven-tool list, read-only and destructive hints, that tools run as the person, error text, and the 403 after revocation.
- `lib/mcp/connection.test.ts` covers one connection per person and client, refusal of pre-revocation tokens after reconnect, and that a missing person or client is refused.
- `lib/mcp/tools.test.ts` covers scope limits (no writes to other teams, publish denied to assistant coaches by default), audit rows carrying the connection id, roster directory-only input, and feed posts.
- `lib/permissions/permissions.test.ts` and `load-actor.test.ts` cover the grants that `can()` applies to assistants.
- `e2e/mcp.spec.ts` runs the whole flow: discovery, registration, sign-in, consent, token, tool calls, the public page, and turning the assistant off.

## Change recipe: add a tool

1. Implement the function in [lib/mcp/tools.ts](../../lib/mcp/tools.ts). Check permission with `can()` or call the Studio function that does. Do not re-implement grants.
2. Route writes through the Studio layer so they call `recordChange` with before and after snapshots and the actor's connection id.
3. Register it in `buildServer` in [lib/mcp/server.ts](../../lib/mcp/server.ts) with a `psd_athletics_<resource>_<verb>` name, the right annotations, and `run()` so errors come back as tool errors.
4. Update [docs/MCP.md](../../docs/MCP.md), [server.json](../../server.json) and the tool table on this page; update the tool-count assertions in `lib/mcp/server.test.ts` and `e2e/mcp.spec.ts`.
5. Add tests for role denial, the audit row, and that output carries no student contact data.

Escalate to Technology Services before adding a tool that writes rosters or posts publicly beyond the MCP-3 controls.

## Related pages

- [Roles, permissions and privacy](../domain/roles-permissions-privacy.md): the `can()` grants and privacy rules that every tool inherits.
- [Identity and sign-in](identity-and-sign-in.md): the Google and development sign-in that precedes consent.
- [Schedule sync and alerts](schedule-sync-and-alerts.md): why schedule changes are not offered through MCP.
- [Data model](../domain/data-model.md): `agent_connection`, `audit_log` and related tables.
- [Runtime and data access](../architecture/runtime-and-data-access.md): how the app database and request context are built.
- [Test strategy](../testing/test-strategy.md): how the MCP unit and end-to-end tests fit the suite.
