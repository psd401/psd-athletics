---
type: Domain Rules
title: Roles, permissions and privacy rules
description: How the single permission module (can() over role grants, school and team scope, the assistant-publish rule) decides access for the Studio, the MCP server and photo routes, how agents inherit the connecting person's grants, and the student privacy rules for photos, roster data and MCP output.
tags: [permissions, roles, privacy, audit, mcp, photos]
openwiki:
  roles: [domain]
  change_kinds: [permissions, privacy]
  source_paths: [docs/SPEC.md, CLAUDE.md, lib/permissions/index.ts, lib/permissions/permissions.test.ts, lib/permissions/load-actor.test.ts, lib/audit/index.ts, lib/mcp/tools.ts, lib/photos/ingest.ts]
  invariants: [Permissions live on the server in one module shared by the Studio, public routes and the MCP server., Agents never exceed the person who connected them., Every change is audited with an undo window., Never expose student contact, medical or eligibility data., No student records in repo, fixtures, tests or logs.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-e0b995a2fb963cdbcd619db5
    resource: repo://lib/audit/audit.test.ts
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-63c211953c469363822ce34c
    resource: repo://lib/db/schema.test.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-745ccbaad60e172f51298ea9
    resource: repo://lib/mcp/server.test.ts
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
  - id: openwiki-source-0672eb0de9a9ef4b5560dfa9
    resource: repo://lib/photos/albums.test.ts
  - id: openwiki-source-eba5cebb576e20e03fda59de
    resource: repo://lib/photos/albums.ts
  - id: openwiki-source-6c048e4f7c89780e17cd2617
    resource: repo://lib/photos/ingest.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
  - id: openwiki-source-e956602b374be746c587ecf6
    resource: repo://lib/studio/people.ts
  - id: openwiki-source-473f90618eb7a29163e2c2d5
    resource: repo://lib/studio/team-content.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Roles, permissions and privacy rules

**Consult this page** before writing any publish, edit, takedown or upload path, any roster or photo handling, or any MCP tool. The access rules live in `lib/permissions/index.ts`; the privacy rules are enforced in the photo pipeline, the roster schema and the MCP tool layer. The non-negotiables come from `AGENTS.md` (also `CLAUDE.md`) and `docs/SPEC.md` §2, §7 and §8.

## The permission module

`lib/permissions/index.ts` is the only place that decides access. Every Studio page, MCP tool and photo route builds an `Actor` with `loadActor` and asks `can(actor, action, scope)`. Domain functions repeat the check on the write path (for example `lib/studio/stories.ts`, `lib/studio/team-content.ts`, `lib/photos/albums.ts` and `lib/feed/posts.ts`), so a page that hides a button is never the only gate.

- **Actions** are named for what a person does: `story.publish`, `roster.edit`, `photo.upload`, `album.publish`, `content.takedown`, `people.manage`, `social.share` and so on. The full list is the `Action` type.
- **Scope** is a school plus an optional team. School-level things (school pages, people, rules) carry a null team.
- **Grants** are role assignments. `can` returns true when any current grant allows the action on that scope. The district AD grant allows every action at any scope; `social.share` is allowed for the district AD only.
- **Team grants** (head coach, assistant coach, photographer) match only when both the grant's team and school equal the scope's. A grant never leaks to the school level or to a same-id team at another school.
- **Assistant publishing** is an extra rule. An assistant coach gains `story.publish` and `album.publish` on a team only when that team's head coach has a `publish` rule with `assistantsMayPublish: true`. `loadActor` puts those team ids into `assistantsMayPublish`.
- **Current grants only.** `loadActor(db, personId, today, agentConnectionId?)` reads role assignments that have started (`startsOn` on or before today) and have not ended (`endsOn` null or on or after today). Team grants take their school from the team row. Access ends on the day the assignment ends, with no separate revocation step.
- **Assignment rules.** `canAssign(actor, role, schoolId)` decides who may give a role: nobody assigns the district AD role in the Studio; only the district AD names a school AD; school ADs and secretaries (with `people.manage`) add secretaries, coaches and photographers at their school; `people.invite` also lets secretaries invite coaches and photographers. The Studio also refuses to let anyone end their own access (`lib/studio/people.ts`).

```mermaid
flowchart TD
    S["Studio page or server action"] --> L["loadActor: assignments active today"]
    T["MCP tool call"] --> C["resolve agent connection, then loadActor with its id"]
    C --> L
    L --> K{"can: any current grant allows action on scope"}
    K -- "yes" --> D["Domain function makes the change"]
    K -- "no" --> E["PermissionError with the next step"]
    D --> A["recordChange writes AuditLog with undo_until"]
```

The flowchart shows the shared path. Read-only pages may query tables directly, but writes go through the domain functions so the check and the audit entry both happen (see [layers and boundaries](../architecture/layers-and-boundaries.md)).

### Role matrix

The table below is checked against the `schoolActions`, `teamActions` and `assistantPublishActions` maps in `lib/permissions/index.ts`.

| Role | Scope | Publishes | Photos | Also |
|---|---|---|---|---|
| District athletic director | Both schools (every action) | Any page at either school | Takes down anything | Only role allowed `social.share` (official school social accounts) |
| School AD | One school | Any page at their school | Uploads; takes down at their school | Sets rules (`rules.manage`), manages people at their school |
| Athletic secretary | One school, school-level only | School pages and forms (`school.edit`) | Uploads to school albums, not team albums | Invites coaches and photographers (`people.invite`) |
| Head coach | Assigned team | Team page, stories, feed posts, albums, roster | Uploads; publishes own team's albums | Edits and publishes roster; confirms schedule changes |
| Assistant coach | Assigned team | Feed posts go live; drafts stories | Uploads, held for review unless allowed | Publishes stories and albums only when the head coach's rule allows |
| Photographer | Assigned team | Nothing | Uploads, held for the coach | No roster access, no drafts |
| AI agent | The connecting person's grants | Whatever that person may publish | Whatever that person may upload | Audited with its connection id; see below |

Notes on the table:

- A head coach cannot take down content (`content.takedown` is not in the head coach map), but the feed removal path also lets anyone with `team.edit` on the team remove a post (`lib/feed/posts.ts`).
- Photo "held" status is decided by `album.publish`, not by the role name: an upload by someone without `album.publish` is held (`lib/photos/albums.ts`).
- The Studio's people screen describes the same roles in its own text (`lib/studio/people.ts`); the permission check itself always comes from `can`, not from that text.

## Rules that must hold

1. **One server-side permission module**, used by the Studio, the public media route, the upload and post routes and the MCP server. Any action not covered by a role should be shown as a permission request to someone who holds the right. The request flow is specified in `docs/SPEC.md` §8, but no request queue exists in the code yet; a denial today is a `PermissionError` whose message names the next step.
2. **Every change is audited.** Each write records an `AuditLog` row with the actor person, the agent connection id when an agent acted, the verb, the object, the school and team scope, `before` and `after` snapshots, and `undo_until` (default 30 minutes, `UNDO_MINUTES` in `lib/audit/index.ts`).
3. **Undo is limited.** `undoChange` restores the `before` snapshot (deleting a created row, re-inserting a deleted one, or updating fields) only while the window is open and only once. The person who made the change may undo it; so may anyone with `content.takedown` on that scope, which in practice means the school or district AD. The undo itself is logged with verb `undo`. Only the object types in the `tables` map can be undone.
4. **Agents act as the connecting person.** `loadActor` with an `agentConnectionId` returns the same grants as the person without it. The audit row then carries the connection id. An assistant therefore cannot publish, edit or remove anything its person could not.
5. **Agents may publish when the person may.** This supersedes the older "agents propose; people publish" rule in `docs/DECISIONS.md` entry 112 (owner decision, 2026-10-09). `psd_athletics_content_publish` calls the same publish functions the Studio uses, so an assistant with `story.publish` publishes and one without it gets a `PermissionError`. A person can turn an assistant off, which revokes its tokens; the connection module refuses tokens issued before that revocation (see [MCP server and agents](../integrations/mcp-server-and-agents.md)).
6. **Some actions are never offered over MCP.** The server exposes seven tools (`lib/mcp/server.ts`). There is no schedule-update tool (the Arbiter is the source of truth and is never written), no media upload tool and no social-share tool. `social.share` is granted only to the district AD, and no Studio screen or MCP tool in this repo calls it yet.
7. **Arbiter is read-only** for this app, and unknown schedule values are shown as unknown rather than invented (`AGENTS.md`; see [schedule sync](../integrations/schedule-sync-and-alerts.md)).

## Student privacy

- **Location and camera metadata never persist.** `processPhoto` in `lib/photos/ingest.ts` reads the capture time, then re-encodes every stored size with `sharp`, which drops EXIF, XMP and IPTC data, including GPS. The private `original` variant is also a metadata-free JPEG, not the camera's file (DECISIONS 86). Only the capture time and pixel dimensions are stored. The media route (`app/media/[photo]/[size]/route.ts`) serves only the `thumb`, `card` and `full` sizes; the original is never served.
- **Photos are held until released.** An upload by someone without `album.publish` gets a `heldReason` ("Waiting for the coach to review") and stays out of public views until a head coach or AD releases it. Publishing an album skips held and removed photos and refuses to publish when a photo has no image description (`publishAlbum` in `lib/photos/albums.ts`; the database check `photo_published_has_alt` backs this up).
- **Family reports hide a photo at once.** A public report sets the photo's `hiddenReason` and creates a report row; the coach or AD can keep it hidden or restore it, and both decisions are audited (`lib/photos/albums.ts`). The media route checks visibility before it serves any file.
- **Jersey-number photo holds are not built.** `roster_entry.photo_release_opt_out` exists in `lib/db/schema.ts`, but no code reads it to hold photos and no Studio control sets it. Until the Phase 7 matching exists, the photo hub must not claim opt-out checks (DECISIONS 97). Face recognition is excluded by the non-negotiables and is not implemented anywhere.
- **Roster data is directory information only.** The roster schema has display name, jersey number, position, grade and the opt-out flag, with no contact, medical or eligibility columns. `rosterFields` in `lib/studio/team-content.ts` requires names in the form "first name, last initial" (`Alex R.`), jersey numbers of one to three digits, and grades 9 to 12. New entries stay off public pages until the roster is published (`published_at`).
- **MCP output carries no student contact, medical or eligibility data.** The tool layer in `lib/mcp/tools.ts` returns only team, game, story, roster-count and post fields; roster writes accept only the directory fields. Feed photos are never handled over MCP. The MCP story guidance asks for first name and last initial, but that is advice to the assistant, not a check in the code.
- **Staff contacts stay off public pages.** The athletics office and coaches' contact details are not rendered on public pages (DECISIONS 60, 65); messages are meant to relay through the site, which is not built yet.
- **No student records in the repo.** Fixtures, tests and logs use made-up people. The one exception is the student photos already in the repo, which the CIO accepted (DECISIONS 12).

## Test coverage

| Behavior | Where it is asserted |
|---|---|
| Each role's allowed and denied actions, including the district-only `social.share` | `lib/permissions/permissions.test.ts` (`can`) |
| School and team scope: grants do not leak across levels or schools | `lib/permissions/permissions.test.ts` |
| Who may assign which role | `lib/permissions/permissions.test.ts` (`canAssign`) and `lib/studio/people.test.ts` (no self-ending) |
| Ended assignments give no access | `lib/permissions/load-actor.test.ts` |
| Assistant publishing only after the head coach's rule | `lib/permissions/load-actor.test.ts` |
| Agent connection id carried without changing grants | `lib/permissions/load-actor.test.ts` |
| Audit row with `undo_until`; undo works in the window, fails after it, once only; school AD may undo | `lib/audit/audit.test.ts` |
| Photographer upload is held; only a coach can release it | `lib/photos/albums.test.ts` |
| MCP tool list and the one destructive tool | `lib/mcp/server.test.ts` |

Gaps to keep in mind: no test covers a jersey-number photo hold (not built), and no permission-request queue exists to test.

## Change checklist

- Add or change a grant only in `schoolActions`, `teamActions` or `assistantPublishActions`, then update `permissions.test.ts` in the same change.
- Every new write path calls `can` on the server and `recordChange` with before and after snapshots.
- A new MCP tool must call a domain function that already checks `can`; it must not introduce its own rule and must never return contact, medical or eligibility fields.
- Photo or roster changes must keep the metadata stripping, the first-name-last-initial rule and the hold and publish gates above.
