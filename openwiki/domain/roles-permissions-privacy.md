---
type: Domain Rules
title: Roles, permissions, audit and undo
description: The role grant maps, the single can() permission module shared by the Studio and MCP, publish and takedown rules, the audit log with its 30-minute undo window, and the student privacy constraints, as implemented in lib/permissions, lib/audit and the Studio and MCP callers.
tags: [permissions, roles, privacy, audit, undo, mcp]
openwiki:
  roles: [domain]
  change_kinds: [permissions, privacy, audit]
  source_paths: [lib/permissions/index.ts, lib/audit/index.ts, lib/studio/context.ts, lib/mcp/tools.ts, lib/mcp/server.ts, lib/mcp/connection.ts, docs/DECISIONS.md, docs/SPEC.md]
  invariants: [Permissions live on the server in one can() function shared by the Studio and the MCP server., An agent carries exactly the grants of the person who connected it and never more., Every Studio and MCP change writes an AuditLog row with an undo window of 30 minutes by default., Only the author or a content.takedown holder can undo a change, and only inside its window., Never expose student contact, medical or eligibility data; no student records in the repo, fixtures, tests or logs.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-e0b995a2fb963cdbcd619db5
    resource: repo://lib/audit/audit.test.ts
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-431974dd71e3febe1360cc08
    resource: repo://lib/auth/domain.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-595e6ce758179fbd4489df4a
    resource: repo://lib/feed/posts.ts
  - id: openwiki-source-0c6b6df664d3539b473dceab
    resource: repo://lib/mcp/connection.ts
  - id: openwiki-source-bf759e5fd850d1e61da29c3b
    resource: repo://lib/mcp/server.ts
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
  - id: openwiki-source-5fe78929564491442c23e340
    resource: repo://lib/photos/ingest.test.ts
  - id: openwiki-source-6c048e4f7c89780e17cd2617
    resource: repo://lib/photos/ingest.ts
  - id: openwiki-source-ecab154eac6d77ed3c900fa0
    resource: repo://lib/studio/activity.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
  - id: openwiki-source-473f90618eb7a29163e2c2d5
    resource: repo://lib/studio/team-content.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Roles, permissions, audit and undo

**Consult this page** before adding any publish, edit, takedown, roster, photo or people path, or any MCP tool. Permission decisions are made in one place, `can()` in `lib/permissions/index.ts`; nothing else should re-derive them. This page describes the behavior the code has today and calls out where the code and the older specification differ.

## The model in one picture

```mermaid
flowchart LR
  A["Signed-in request or agent token"] --> B["loadActor: assignments active on the Pacific day"]
  B --> C{"can(actor, action, scope)"}
  C -->|"some grant allows"| D["Studio action or MCP tool runs"]
  C -->|"no grant allows"| E["PermissionError, or the content is not shown"]
  D --> F["recordChange writes AuditLog with undo_until"]
```

A **grant** is a role assignment resolved to a role, a school and optionally a team. A **scope** is a school plus an optional team. `can()` returns true when any of the actor's grants allows the action on that scope.

## Role grants

The grant maps are `schoolActions` (school ADs and secretaries), `teamActions` (head coaches, assistant coaches, photographers) and `assistantPublishActions`, all in `lib/permissions/index.ts`. The district AD is special-cased: `grantAllows` returns true for every action, and `social.share` is granted only to the district AD.

| Action | District AD | School AD | Secretary | Head coach | Assistant coach | Photographer |
|---|---|---|---|---|---|---|
| `team.edit` | yes | yes | no | yes | no | no |
| `roster.view` | yes | yes | no | yes | yes | no |
| `roster.edit` | yes | yes | no | yes | no | no |
| `story.draft` | yes | yes | no | yes | yes | no |
| `story.publish` | yes | yes | no | yes | only if the head coach allows | no |
| `feed.post` | yes | yes | no | yes | yes | no |
| `photo.upload` | yes | yes | yes, school scope only | yes | yes | yes |
| `album.publish` | yes | yes | no | yes | only if the head coach allows | no |
| `schedule.confirm` | yes | yes | no | yes | no | no |
| `content.takedown` | yes | yes | no | no | no | no |
| `school.edit` | yes | yes | yes | no | no | no |
| `people.invite` | yes | yes | yes | no | no | no |
| `people.manage` | yes | yes | no | no | no | no |
| `rules.manage` | yes | yes | no | no | no | no |
| `social.share` | yes | no | no | no | no | no |

Scope rules that apply on top of the table:

- **District AD**: no school or team on the grant; allowed at both schools.
- **School AD**: only at the grant's school; team actions at any team of that school.
- **Secretary**: only at the grant's school, and only at school level (a scope with a `teamId` is refused). Album operations in the Studio always pass a team scope, so in the current code a secretary's `photo.upload` grant does not let them add photos to an album. See [Known gaps](#known-gaps).
- **Head coach, assistant coach, photographer**: only the grant's team, and the team's school must match the grant's school. A grant for one school's team does not apply to a same-id team at another school.
- **Assistant coach publishing**: `story.publish` and `album.publish` are added only when the team's `rule` row of kind `publish` has `assistantsMayPublish: true`. `loadActor` reads that rule for each assistant grant.
- **Photographer**: upload only. Uploads are held for the coach (see [Photos](#photos-and-the-held-queue)).

The Studio's role summary in `lib/studio/people.ts` (`roleSummaries`) is display text and should be kept consistent with this table, not treated as the source of truth.

## Loading the actor

`loadActor(db, personId, today, agentConnectionId?)` reads the person's `role_assignment` rows where `starts_on <= today` and `ends_on` is null or on or after `today`. Each team grant takes its school from the team row. Access therefore ends on the assignment's end date without any clean-up job, and a new assignment takes effect on the day it starts. The Studio, the MCP server, the media route and the connect page all call `loadActor` on each request; nothing caches the grants between requests.

The schema enforces the shape of a grant: a district AD row has no school or team, school AD and secretary rows have a school and no team, and coach and photographer rows have a team. The source of each assignment is recorded (`source`); the authoritative assignment list is still an open question (see the [data model](data-model.md)).

## Who can assign whom

`canAssign(actor, role, schoolId)` in the same module governs the People screen:

- Only the district AD can give the school AD role. Nobody assigns the district AD role in the Studio.
- School ADs can give the secretary role, and head coach, assistant coach or photographer roles at their own school.
- Secretaries can invite head coaches, assistant coaches and photographers at their school, but cannot add secretaries (that requires `people.manage`).
- Coaches and photographers cannot hand out access.

Ending an assignment is a `role_assignment` change and is audited like any other change.

## Sign-in and identity

Access starts from a Google sign-in restricted to the district domain `psd401.net` (`lib/auth/domain.ts`, `lib/auth/server.ts`). The sign-in details are covered on the [identity page](../integrations/identity-and-sign-in.md). A signed-in person with no current assignment has no grants, so `can()` returns false for every action.

## Publish and takedown rules

- **Drafting is separate from publishing.** `createStory` needs `story.draft`. `publishStory` needs `story.publish`. Editing a story that is already published needs `story.publish` as well, because editing a published story publishes new words (`lib/studio/stories.ts`).
- **Unpublishing** a story is allowed to anyone with `story.publish` or `content.takedown` at the story's scope. Because head coaches hold `story.publish`, they can unpublish their own team's stories even though they cannot take content down.
- **Feed posts go live at once.** `createPost` sets `publishedAt` to now for note and score posts, so an assistant's sideline post is public as soon as it is written. Publishing an existing draft post needs `feed.post`. Removing a post (it becomes a draft, which is undoable) is allowed to the author with `feed.post`, to anyone with `team.edit` (the head coach) and to `content.takedown` holders.
- **Takedown** of a photo is `album.publish` or `content.takedown` (or the uploader's own unpublished draft).
- **Official social accounts.** Only the district AD holds `social.share`. No code in this repository posts to a school social account, so the grant is present but not yet used.
- **Schedule.** `schedule.confirm` lets a head coach or school AD confirm a held Arbiter change. No action lets an agent change the schedule: the MCP server registers no schedule-update tool.

## Audit log and undo window

Every Studio and MCP change is recorded through `recordChange` (`lib/audit/index.ts`). Callers make the change first, then record it with `before` and `after` snapshots. Each row stores:

- the acting person (`actorPersonId`) and, when an agent acted, its `agentConnectionId`;
- the verb (create, update, publish, remove, upload, and so on), the object type and id;
- the school and team scope;
- `before` and `after` snapshots;
- `undoUntil`.

**The undo window is 30 minutes by default** (`UNDO_MINUTES = 30`). `undoUntil` is the record time plus the window. A caller can pass a different `undoMinutes`; zero or less stores no window, so that change cannot be undone.

`undoChange` restores the earlier state inside one transaction. It refuses with a plain reason when:

- the audit row does not exist;
- the change was already undone;
- there is no window or the window has closed (the check is against the `now` passed in, which the Studio sets to the current time);
- the caller is not the change's author and does not hold `content.takedown` at the change's school and team;
- the object type is not one of the undoable tables (coach note, story, roster entry, document, sponsor, role assignment, album, photo, feed post).

Undo semantics follow the snapshot: a `create` (before is null) deletes the row, a `delete` (after is null) re-inserts it, and an `update` writes the `before` fields back. The original row is marked with `undoneBy` and `undoneAt`, and a new `undo` audit row is written with the snapshots swapped and no window of its own. The author check compares person ids; it does not re-check the author's current grants.

The Studio's activity list (`lib/studio/activity.ts`) shows an actor their own changes, plus every change at a school where they hold `content.takedown` (the school and district ADs). `canUndo` is true only when the window is open, the change is not already undone, it is not itself an undo, and the actor passes the same author-or-takedown check.

```mermaid
sequenceDiagram
  participant Caller as Studio action or MCP tool
  participant Perm as can()
  participant DB as Database
  participant Audit as recordChange / undoChange
  Caller->>Perm: can(actor, action, scope)
  Perm-->>Caller: allowed or PermissionError
  Caller->>DB: write the change
  Caller->>Audit: recordChange(before, after, undoMinutes = 30)
  Audit->>DB: insert AuditLog with undo_until
  Note over Audit,DB: Later, within undo_until, undoChange checks author or content.takedown
```

## MCP agents

An AI assistant acts as the person who connected it. The rules are:

- **Same function.** The MCP tools in `lib/mcp/tools.ts` call the same Studio library functions as the web app (`createStory`, `updateStory`, `publishStory`, `addRosterEntry`, `publishRoster`, `createPost`, `publishPost`) and check the same `can()` actions (`story.draft`, `roster.edit`, `feed.post`, and so on). Permissions, validation and the audit log are not duplicated for MCP.
- **Same grants.** `serveMcp` (`lib/mcp/server.ts`) calls `loadActor` with the person id and the connection id. The connection id is recorded on the actor, and `loadActor` leaves the grants unchanged. A connected assistant therefore cannot publish beyond what its person could publish, and when the person's assignment ends, the assistant loses access with it.
- **Audited as the assistant.** Changes made through an assistant carry its `agentConnectionId`, so the audit trail shows the assistant, not only the person.
- **No separate proposal gate.** The tools do not have a dry-run or approval step in this code. If the person holds `story.publish`, `psd_athletics_content_publish` publishes directly. The guardrails are the grants, the 30-minute undo window and the audit trail. The older specification's "agents propose, people publish" model is not what the code implements.
- **Seven tools, no schedule write.** The server registers `psd_athletics_teams_list`, `psd_athletics_schedule_get`, `psd_athletics_drafts_list`, `psd_athletics_story_draft`, `psd_athletics_roster_update`, `psd_athletics_feed_post` and `psd_athletics_content_publish`. None writes the schedule.
- **Photos do not come through MCP.** `feedPost` passes an in-memory storage and no photos, so MCP never stores image files.

Connections are managed in `lib/mcp/connection.ts`. `resolveConnection` maps the token's person and OAuth client to an `agent_connection` row, creating one if needed, and refuses any token issued at or before the connection's most recent revocation. `revokeConnection` lets a person turn off only their own connection. It marks the row revoked and deletes that client's access tokens, refresh tokens and consent for that person.

## Photos and the held queue

The photo rules are enforced in `lib/photos/albums.ts` and `app/media/[photo]/[size]/route.ts`:

- **Held uploads.** `addPhotos` marks a photo `heldReason = "Waiting for the coach to review"` unless the uploader holds `album.publish`. Photographers and assistant coaches therefore upload into a queue that the head coach or school AD must release (`releasePhoto`, which needs `album.publish`).
- **Publishing needs descriptions.** `publishAlbum` requires `album.publish`, publishes only photos that are not held or removed, and refuses if any photo lacks an image description. Feed photo posts enforce the same rule and a 300-character limit.
- **Removal is reversible.** `removePhoto` sets `hiddenReason` and keeps the files, so the change can be undone.
- **Serving.** Published photos are public with a short cache. Held and draft photos are served only to a signed-in person who holds `photo.upload` or `content.takedown` at the photo's scope; otherwise the route returns 404. The route serves only the thumbnail, card and full sizes, never the private original.
- **Metadata.** `processPhoto` reads the capture time from EXIF, then writes every stored variant with metadata dropped, so the public renditions carry no EXIF or location data. The uploaded original is stored in the photo storage but is not reachable through the media route.

## Student privacy

These are the rules the code currently follows and the ones it does not yet enforce.

- **Directory information only.** `roster_entry` has display name, jersey number, position, grade and the release flag. It has no contact, medical or eligibility columns, and the schema comment says so deliberately. Roster names must be a first name and a last initial (`ROSTER_NAME` in `lib/studio/team-content.ts`).
- **No student data in MCP responses.** The MCP tools return roster information as counts of unpublished entries, not as names. The story tool description asks the assistant to use first name and last initial, but the story text is not checked by code.
- **Photo release.** The `photo_release_opt_out` column exists, but no code path reads it to hold photos, and jersey-number matching against the roster is not implemented. See [Known gaps](#known-gaps).
- **Location.** Metadata is stripped from public renditions as described above.
- **Secrets and records.** No student records belong in the repository, fixtures, tests or logs. Secrets are kept outside the repository.

## Known gaps

Verified against the current code. Each one changes what a reader can safely assume.

1. **Photo release is not enforced.** `photo_release_opt_out` is stored but not read by the photo or publishing code, and no jersey-number hold exists. Until it does, a release decision has to be handled by a person before publishing.
2. **Secretary photo upload cannot reach albums.** The grant applies only at school scope, and album operations always carry a team scope. The grant is in the table, but the path is not usable as written.
3. **Official social posting is not built.** Only the district AD holds `social.share`, and no posting integration exists.
4. **No MCP approval gate.** An assistant that holds publish rights publishes directly. Undo and audit are the only backstops.
5. **Assignment source is unconfirmed.** The `source` field and the authoritative assignment feed are an open question in the data model.

## Tests that cover this

| File | What it pins down |
|---|---|
| `lib/permissions/permissions.test.ts` | The `can()` table for every role and scope, the team-scope and same-id-team cases, the district-only `social.share`, and the `canAssign` rules. |
| `lib/permissions/load-actor.test.ts` | Assignments that have ended grant nothing, the assistant's publish rule, and that an agent connection keeps the person's grants. |
| `lib/audit/audit.test.ts` | The 30-minute `undo_until`, undo of edits, creates and deletes, refusal after the window, twice, or for a person without takedown rights, and the audit row written for the undo. |
| `lib/mcp/*.test.ts` | MCP tool behavior and connection handling, including revocation. |

## Related pages

- [Data model](data-model.md) for the role, roster, photo and audit tables.
- [Photos](photos.md) for ingest, storage and the held queue in more detail.
- [Runtime and data access](../architecture/runtime-and-data-access.md) for how `loadActor` is called on each request.
- [Identity and sign-in](../integrations/identity-and-sign-in.md) for the district sign-in.
- [MCP server and agents](../integrations/mcp-server-and-agents.md) for the tool surface and connection lifecycle.
- [Studio change lifecycle](../workflows/studio-change-lifecycle.md) for the path from a Studio form to the audit row.
