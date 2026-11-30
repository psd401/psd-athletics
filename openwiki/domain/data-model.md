---
type: Data Model
title: Planned data model
description: The planned entity model from SPEC §5 for PSD Athletics (schools, teams, people and roles, games and schedule changes, stories, photos, roster, followers and alerts, agent connections, audit log, rules). Nothing is implemented; the repo has no ORM, schema or migrations yet.
tags: [data-model, schema, database, planning]
openwiki:
  roles: [domain, architecture]
  change_kinds: [schema, persistence]
  source_paths: [docs/SPEC.md, docs/KICKOFF.md, docs/DECISIONS.md, AGENTS.md]
  invariants: [Game rows carry an arbiter_id; Arbiter is the source of truth and is never written to, and Phases 1-2 seed from fixtures instead of Arbiter., Photo.alt_text is required before publishing., RosterEntry stores directory-information name fields and photo_release_opt_out only, with no contact or medical fields.]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:18:57.389Z
sources:
  - id: openwiki-source-e119253b3c3737247dc63f2a
    resource: repo://.openwikiignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-b2b98f6757449fa9689309ea
    resource: repo://docs/KICKOFF.md
  - id: openwiki-source-b27e9feed0debf4beca71a80
    resource: repo://docs/QUESTIONS.md
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:18:57.389Z" }
---

# Planned data model

**Consult this page** when writing migrations, the seed script or any query. It is the starting shape from `docs/SPEC.md` §5 ("starting point"), not an implemented schema.

**Status: planned, not built.** The repository has no database layer yet:

- `package.json` has no ORM or database dependency, and there are no schema or migration files.
- `docs/PLAN.md` does not exist. It will record the database and ORM choice: AGENTS.md lists "Postgres with a typed ORM (migrations committed)" as something still to choose and record there.
- Migrations must be committed once the ORM is chosen.
- The Phase 1 deliverable is a typed-ORM schema with committed migrations and a seed script that loads `fixtures/fall-2026-snapshot.json` ([SPEC §11](../../docs/SPEC.md), [roadmap](../planning/roadmap-and-decisions.md)).

`fixtures/fall-2026-snapshot.json` is seed data. `.openwikiignore` excludes it from the wiki, so this page does not describe its contents.

## Entity relationships

```mermaid
erDiagram
  School ||--o{ Team : has
  Season ||--o{ Team : in
  Sport ||--o{ Team : of
  Person ||--o{ RoleAssignment : holds
  Team ||--o{ Game : plays
  Game ||--o{ ScheduleChange : "diffs from sync"
  Team ||--o{ Story : has
  Game |o--o{ Story : "optionally covers"
  Team ||--o{ Album : has
  Game |o--o{ Album : "optionally covers"
  Album ||--o{ Photo : contains
  Photo ||--o{ PhotoReport : "reported via"
  Team ||--o{ FeedPost : has
  Team ||--o{ RosterEntry : lists
  Follower ||--o{ AlertMessage : receives
  Person ||--o{ AgentConnection : authorises
  Person ||--o{ AuditLog : acts
```

Planned from SPEC §5: relationships are inferred from the field references in that section, and none of them exists in code yet. `Follower.teams[]` and `FeedPost.photos[]` are array fields in the spec, not join tables.

## Entities and notable fields

| Entity | Notable fields / meaning |
|---|---|
| `School` | name, mascot, path (`ghh`/`phs`), colors, logo, address, contacts |
| `Season` | fall, winter or spring, plus school year |
| `Sport`, `Team` | Team has school, sport, level, season, slug and a record cache |
| `Person`, `RoleAssignment` | Person is a Google account. RoleAssignment holds role, optional school and team, and `starts`/`ends`. Access ends when the assignment ends ([roles](roles-permissions-privacy.md)). |
| `Game` | `arbiter_id`, team, opponent, home/away, `start_at`, venue, status, scores, `is_league`, `stream_url` (NFHS), `ticket_url` (GoFan), `last_synced_at`, `updated_fields[]`, `updated_at` |
| `ScheduleChange` | game, field, old, new, source, `matched_league_site`, status, rule, decided_by, decided_at ([sync rules](../integrations/schedule-sync-and-alerts.md)) |
| `Story` | team, optional game, title, body, status, author, `drafted_by_agent`, `published_at` |
| `Album` | team, optional game, title, cover photo, status |
| `Photo` | album, `storage_key`, sizes, width, height, `taken_at`, `alt_text`, credit, `held_reason`, `hidden_reason`, uploaded_by ([photos](photos.md)) |
| `PhotoReport` | photo, reporter contact, reason, status, decided_by |
| `FeedPost` | team, kind (photo, score or note), body, `photos[]`, optional game, author |
| `Follower` | contact, verified, `teams[]`, `wants_changes`, `wants_finals` |
| `AlertMessage` | follower, channel, kind, body, `sent_at`, `provider_id` ([alerts](../integrations/schedule-sync-and-alerts.md#alerts)) |
| `RosterEntry` | team link, directory-information display name, `photo_release_opt_out`. SPEC §5 lists more roster columns, but whether rosters carry jersey numbers is still open ([questions #4](../../docs/QUESTIONS.md)), so confirm before modelling any column beyond these. |
| `AgentConnection` | person, client, scopes, created, expires ([MCP](../integrations/mcp-server-and-agents.md)) |
| `AuditLog` | actor (a person, or an agent acting as a person), verb, object, scope, before/after, `undo_until`, `undone_by` |
| `Rule` | kind, scope, settings, for publishing and media rules |
| `Document`, `Sponsor`, `CoachNote` | Listed in SPEC §5 without fields |

## Status and lifecycle fields

Only the values named in SPEC §5 and §6 are listed. Other status fields are not enumerated yet.

| Entity.field | Values or meaning | Source |
|---|---|---|
| `ScheduleChange.status` | `pending`, `applied`, `held` | SPEC §5 |
| `Story.status` | `draft`, `published`; agents create drafts and people publish | SPEC §5, §8 |
| `FeedPost.kind` | `photo`, `score`, `note` | SPEC §5 |
| `Photo.held_reason` | Set when a photo is held, for example on a jersey-number match to an opted-out roster entry (SPEC §7 names no value list) | SPEC §7 |
| `Photo.hidden_reason` | Set when a family report hides a photo immediately | SPEC §7 |
| `Game.status`, `Album.status`, `PhotoReport.status` | Named in SPEC §5 without values. The UI shows Live, Tonight, Final and Updated states for games (SPEC §4). | SPEC §4, §5 |
| `Game.updated_fields[]`, `Game.last_synced_at` | Sync metadata behind the "Updated" tag | SPEC §3, §5 |

## Invariants the schema must support

- **Arbiter is the source of truth.** `Game.arbiter_id` links rows to Arbiter. The platform never writes to Arbiter, and unknown values are shown as unknown ([AGENTS.md](../../AGENTS.md)). Phases 1–2 seed from fixtures so the public sites work before Arbiter access is confirmed.
- **Sync holds are recorded as `ScheduleChange` rows.** A change within 2 hours of game time is held for a person. JV and C-team changes can publish automatically. A change the league site confirms publishes automatically, and any other change is held. Held changes stay `held` until a person decides ([sync rules](../integrations/schedule-sync-and-alerts.md)).
- **Every mutation is audited.** Each change, and each MCP tool call, writes an `AuditLog` row. Changes get an undo window, 30 minutes by default. Agents propose and people publish ([roles](roles-permissions-privacy.md)).
- **Agents never exceed the person who connected them.** `AgentConnection` records the scopes and expiry that bound each agent.
- **Photos.** `Photo.alt_text` is required before publishing. EXIF and location data is stripped before anything is stored publicly, and originals stay private. Photos showing jersey numbers that match an opted-out `RosterEntry` are held. Face recognition is never used ([photos](photos.md)).
- **Student data.** `RosterEntry` holds directory-information name fields and `photo_release_opt_out` only. The schema must never store or return student contact, medical or eligibility data, including through MCP. No student records belong in migrations, seeds, tests or logs ([AGENTS.md](../../AGENTS.md)).

## Change guidance

- Choose the ORM and record it in `docs/PLAN.md` first, then commit migrations with the schema. Update [planned architecture](../architecture/planned-architecture.md) when that happens.
- Seed only public schedule, record and school facts. Do not carry student data into seeds or test data.
- Test persistence of permission rules and of `ScheduleChange` states before wiring any UI. Permissions, sync rules and photo holds are test-first work ([roles](roles-permissions-privacy.md)).
- Open questions that affect this model: Arbiter access and which entity ID is which school ([question #1](../../docs/QUESTIONS.md)), the source of coaching assignments that feed `RoleAssignment` (question #5), and where photo-release opt-outs live and whether rosters carry jersey numbers (question #4).
