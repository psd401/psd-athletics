---
type: Data Model
title: Data model and migrations
description: The implemented Drizzle schema for PSD Athletics, grouped by domain (schools and teams, people and auth, roles, schedule, content, followers and alerts, agents and audit), with enum values, key constraints, the three committed migrations, the seed mapping, and the rules for changing the schema safely.
tags: [data-model, schema, database, drizzle, migrations, postgres, privacy]
openwiki:
  roles: [domain, architecture]
  change_kinds: [schema, persistence]
  source_paths: [lib/db/schema.ts, lib/db/seed.ts, lib/db/client.ts, drizzle.config.ts, drizzle/0000_initial_schema.sql, drizzle/0001_roster_publish.sql, drizzle/0002_mcp_oauth.sql, drizzle/meta/_journal.json, lib/data/queries.ts, lib/db/schema.test.ts, lib/db/seed.test.ts]
  invariants: [Committed migrations are never edited; a schema change goes into lib/db/schema.ts and then bun run db:generate writes a new migration., Game rows carry an arbiter_id; Arbiter is the source of truth and is never written to., Photo.alt_text must be non-blank before a photo is published (database check)., RosterEntry holds directory-information fields and photo_release_opt_out only, with no contact, medical or eligibility columns., The seed runs only when the school table is empty.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-21T08:16:32.840Z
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
  - id: openwiki-source-0ec504d4b2bc48a669486a67
    resource: repo://drizzle.config.ts
  - id: openwiki-source-8aa1a7b3a159d53ea0b8e43b
    resource: repo://drizzle/0000_initial_schema.sql
  - id: openwiki-source-90ebfa8f0780ad60c9b8e7b4
    resource: repo://drizzle/0001_roster_publish.sql
  - id: openwiki-source-bd8fabac2edbf3f03779daf7
    resource: repo://drizzle/0002_mcp_oauth.sql
  - id: openwiki-source-3a0a7bce5d28ded4e01431f0
    resource: repo://drizzle/meta/_journal.json
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-859bdb44208ce88fbb63e426
    resource: repo://lib/data/queries.ts
  - id: openwiki-source-56bfd247a389cd772a22dc99
    resource: repo://lib/db/client.ts
  - id: openwiki-source-63c211953c469363822ce34c
    resource: repo://lib/db/schema.test.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-9658c9ea36c8ead2548abd02
    resource: repo://lib/db/seed.test.ts
  - id: openwiki-source-ff09854afea75be996e259f2
    resource: repo://lib/db/seed.ts
  - id: openwiki-source-eba5cebb576e20e03fda59de
    resource: repo://lib/photos/albums.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:16:32.840Z" }
---

# Data model and migrations

**Consult this page** before writing a migration, changing the seed, or writing a query that touches more than one table. The schema is implemented in `lib/db/schema.ts` (Drizzle ORM over Postgres) and the committed migrations in `drizzle/` create it. Where this page and the code disagree, the code wins; update this page in the same change.

<!-- openwiki: broken internal link [../architecture/runtime-and-data-access.md] file "../architecture/runtime-and-data-access.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The database is reached through one `Db` type. With `DATABASE_URL` (or the RDS settings) the app uses `node-postgres`. Without them it creates an in-memory PGlite database, migrates it from `drizzle/`, and seeds it on first use. See [runtime and data access](../architecture/runtime-and-data-access.md) for the wiring.

## Migration history

`drizzle/meta/_journal.json` lists the three migrations in order (dialect `postgresql`, idx 0 to 2): `0000_initial_schema`, `0001_roster_publish`, `0002_mcp_oauth`. The contents below were checked against the SQL files.

| Migration | What it adds |
|---|---|
| `0000_initial_schema.sql` | Creates 15 enum types (`CREATE TYPE`), 30 tables, the foreign keys between them, the indexes and unique indexes, and the check constraints on `game`, `photo` and `role_assignment`. It covers the schools and teams, people and Better Auth session tables, roles, schedule, content, followers and alerts, agents and audit tables. |
| `0001_roster_publish.sql` | One statement: adds a nullable `published_at` timestamptz column to `roster_entry`. Nothing else changes. |
| `0002_mcp_oauth.sql` | Creates eight OAuth and JWT tables for the MCP authorization server (`jwks`, `oauth_client`, `oauth_resource`, `oauth_client_resource`, `oauth_refresh_token`, `oauth_access_token`, `oauth_consent`, `oauth_client_assertion`) with their foreign keys. It also adds two columns to `agent_connection`: `oauth_client_id` and `last_used_at`. |

The schema test expects exactly these 38 tables, so a migration that drops or renames one fails the test suite (see [tests](#tests-that-guard-the-schema)).

## Migration policy

- **Never edit a committed migration.** `lib/db/schema.ts` says so in its header, and `AGENTS.md` repeats it. A committed file in `drizzle/` is history; a fix is a new migration.
- **Change the schema in `lib/db/schema.ts`, then run `bun run db:generate`.** That runs `drizzle-kit generate`, which writes a new SQL file and a journal entry. `drizzle.config.ts` points at `./lib/db/schema.ts` and writes to `./drizzle`, and it needs no database connection.
- **Check `drizzle/meta/_journal.json`** after generating. The new tag must appear as the last entry, and the SQL file must match it.
- **Apply with `bun run db:migrate`** (`scripts/db-migrate.ts`) against `DATABASE_URL`. The in-memory dev database and the test database migrate themselves from the same folder on creation.
- **Review the generated SQL**, not just the TypeScript. Check constraints, enum additions and column defaults are written by hand into `schema.ts` and must come through unchanged.

## Schools and teams

| Table | Purpose and notable columns |
|---|---|
| `school` | Text primary key (fixture id), unique `slug` used as the URL segment, names, mascot, address, `logo_path`, `social` jsonb, `arbiter_entity_id`. |
| `school_contact` | Athletics office contacts per school: name, role, `email`, `phone`, sort. Email and phone are stored so the message relay can use them. Public pages never render them; `listSchools` returns only name and role. |
| `honor` | Titles and figures shown on school pages: sport, figure, title, detail, `featured_on_hub`, sort. |
| `season` | `school_year` plus `term` (`fall`, `winter`, `spring`), unique together. |
| `sport` | Name and unique slug. |
| `team` | School, sport, season, `level` (`varsity`, `jv`, `c_team`, `freshman`), slug, and a `record` jsonb cache of published results. Unique on school, sport, season and level. |

## People and auth

- `person` is Better Auth's user table, renamed. The schema comment says it holds psd401.net accounts only. Google sign-in is restricted to that domain in `lib/auth`.
- `session`, `account` and `verification` are the other Better Auth tables from `0000`. `session` and `account` cascade on person delete.
- The `0002` OAuth tables are described in [migration history](#migration-history). They let this app act as the authorization server for coaches' AI assistants. Client, token and consent rows cascade when their person or client is removed.

## Roles

`role_assignment` links a person to one of six roles: `district_ad`, `school_ad`, `secretary`, `head_coach`, `assistant_coach`, `photographer`. It has optional `school_id` and `team_id`, `starts_on`, nullable `ends_on`, and a `source` text column that records where the assignment came from. Access depends on the dates, so an ended assignment stops granting access (see [roles, permissions and privacy](roles-permissions-privacy.md)).

Two check constraints enforce the scope rules:

- `role_assignment_scope`: `school_ad` and `secretary` need a school and no team; `head_coach`, `assistant_coach` and `photographer` need a team. `district_ad` is allowed without either, and the check does not forbid a school or team on it.
- `role_assignment_dates`: `ends_on` is null or on or after `starts_on`.

## Schedule

| Table | Purpose and notable columns |
|---|---|
| `venue` | Name, address, maps URL. |
| `game` | Team, opponent, `home_away`, `start_date` (Pacific calendar date), `start_time` (nullable), venue, `status`, `score_us` and `score_them`, `is_league` (nullable), `label`, `stream_url`, `ticket_url`, `source` (`fixture` or `arbiter`), `last_synced_at`, `updated_fields` text array. `arbiter_id` is unique and nullable. |
| `schedule_change` | Game, field, old and new values, `source`, `matched_league_site`, `status` (`pending`, `applied`, `held`), optional `rule_id`, `decided_by` and `decided_at`, `detected_at`. |
| `rule` | `kind` (`publish`, `media`, `sync`), optional school or team, `settings` jsonb, `updated_by`. |

<!-- openwiki: broken internal link [schedule-and-game-states.md] file "schedule-and-game-states.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The sync and hold behaviour that uses `schedule_change` is in [schedule sync and alerts](../integrations/schedule-sync-and-alerts.md). The game states the UI shows are in [schedule and game states](schedule-and-game-states.md).

## Content

| Table | Purpose and notable columns |
|---|---|
| `story` | School (required), optional team and game, title, unique `slug` per school, summary, body, `status` (`draft`, `published`), author, `drafted_by_agent`, optional `cover_photo_id` (a real foreign key), `published_at`. |
| `album` | Team (required), optional game, title, `status` (`draft`, `published`, `hidden`), `created_by`, `published_at`. `cover_photo_id` has no foreign key on purpose: photos reference albums, so the link would be circular. |
| `photo` | Album, `storage_key` (key of the stripped derivative set; the private original is stored separately), `sizes` jsonb, width, height, `taken_at`, `alt_text`, `credit`, `held_reason`, `hidden_reason` (both free text), `uploaded_by`, `published_at`. |
| `photo_report` | Photo, `reporter_contact`, reason, `status` (`open`, `kept`, `removed`), `decided_by`, `decided_at`. |
| `feed_post` | Team, `kind` (`photo`, `score`, `note`), body, optional game, author, `published_at`. |
| `feed_post_photo` | Join table from feed post to photo with a `position`. Primary key on `(post_id, photo_id)`; deleting a post cascades to it. |
| `roster_entry` | Team, `display_name`, `jersey_number`, `position`, `grade`, `photo_release_opt_out` (default false), `published_at`. |
| `document` | School, optional team, title, kind, `url` or `storage_key`, `published_at`. |
| `sponsor` | School, optional team, name, url, `logo_key`, sort, `active`. |
| `coach_note` | Team, author, body, `published_at`. |

<!-- openwiki: broken internal link [team-content-and-feed.md] file "team-content-and-feed.md" does not exist. Fix the href or restore the target, then delete this comment. -->
`roster_entry` is deliberately narrow. It has no contact, medical or eligibility columns, and the schema test checks its column list. The schema's own comment cites the district's directory-information rules and the student-privacy rule in `AGENTS.md`. Public team pages read only published roster entries and their directory fields (see [team content and feed](team-content-and-feed.md)).

Roster jersey numbers, position and grade are present as columns, but [open question 4](../../docs/QUESTIONS.md) still asks whether rosters carry jersey numbers and where photo-release opt-outs live. Treat those columns as provisional until the answer is recorded.

## Followers and alerts

- `follower` holds a contact (`contact_kind` is `sms` or `email`, plus `contact_value`), `verified_at`, `wants_changes` (default true), `wants_finals` (default false), and `stopped_at`. Contact kind and value are unique together.
- `follower_team` is the join table for the teams a follower chose. Its primary key is `(follower_id, team_id)`, and deleting a follower cascades to it. The SPEC's `teams[]` array is modelled as this table, not as an array column.
- `alert_message` records each outgoing message: follower, `channel` (`sms` or `email`), `kind` (`change`, `final`, `album`), optional game, body, `status` (`queued`, `sent`, `failed`), `sent_at`, `provider_id`. It is indexed on status, which is how the outbox finds queued rows.

## Agents and audit

- `agent_connection` records the person, the client name, the optional `oauth_client_id` for MCP connections, `scopes`, `expires_at`, `revoked_at` and `last_used_at`. Connections cascade when their person is deleted.
- `audit_log` records `actor_person_id`, an optional `agent_connection_id`, `verb`, `object_type`, `object_id`, optional school and team, `before` and `after` jsonb snapshots, `undo_until`, `undone_by` and `undone_at`. The object is referenced by type and id, not by a foreign key, so it can point at any of the undoable tables.

The schema comment calls the table append-only, and only the undo columns are ever updated. That is a convention; the database does not enforce it.

## Entity relationships

```mermaid
erDiagram
  School ||--o{ Team : has
  Team ||--o{ Game : plays
  School |o--o{ RoleAssignment : "school roles"
  Team |o--o{ RoleAssignment : "team roles"
  School ||--o{ Story : publishes
  Team |o--o{ Story : "team story"
  Game |o--o{ Story : "optionally covers"
  Team ||--o{ Album : has
  Game |o--o{ Album : "optionally covers"
  Album ||--o{ Photo : contains
  Team ||--o{ FeedPost : has
  Photo }o--o{ FeedPost : "shown in"
  Team }o--o{ Follower : "followed through follower_team"
  Follower ||--o{ AlertMessage : receives
  Game |o--o{ AlertMessage : "optionally about"
  Team |o--o{ AuditLog : scopes
```

The diagram shows the core entities only; the join tables and the `person` and `agent_connection` tables are left out. Many-to-many links are drawn as `}o--o{`. The relationship from `Photo` to `FeedPost` is the `feed_post_photo` join table.

## Enum values

| Enum | Values |
|---|---|
| `term` | `fall`, `winter`, `spring` |
| `team_level` | `varsity`, `jv`, `c_team`, `freshman` |
| `role` | `district_ad`, `school_ad`, `secretary`, `head_coach`, `assistant_coach`, `photographer` |
| `home_away` | `home`, `away`, `neutral` |
| `game_status` | `scheduled`, `live`, `final`, `postponed`, `cancelled` |
| `data_source` | `fixture`, `arbiter` |
| `schedule_change_status` | `pending`, `applied`, `held` |
| `story_status` | `draft`, `published` |
| `album_status` | `draft`, `published`, `hidden` |
| `photo_report_status` | `open`, `kept`, `removed` |
| `feed_post_kind` | `photo`, `score`, `note` |
| `alert_channel` | `sms`, `email` |
| `alert_kind` | `change`, `final`, `album` |
| `alert_status` | `queued`, `sent`, `failed` |
| `rule_kind` | `publish`, `media`, `sync` |

Enum values are database-level. Adding a value is a schema change and needs its own migration. The `game_status` enum rejects unknown values; the schema test checks that.

## Key constraints

- **Game scores come in pairs.** `game_scores_pair` requires both scores or neither. `game_scores_nonnegative` rejects negative scores. `game_final_has_score` requires a score on any game marked `final`.
- **Published photos need a description.** `photo_published_has_alt` allows a photo to have a `published_at` only when `alt_text` is non-blank after trimming. A draft photo can have no description.
- **Role scope and dates** are checked as described under [roles](#roles).
- **Uniqueness.** `team` is unique on school, sport, season and level. `season` is unique on school year and term. `story` slug is unique per school. `game.arbiter_id`, `follower` contact, `person.email`, and `oauth_client.client_id` are unique.
- **Cascades.** Deleting a person removes their sessions, accounts, role assignments, agent connections and OAuth rows. Deleting a follower removes its team links. Deleting a feed post removes its photo links. Other foreign keys are `no action`, so deleting a referenced team, game or photo fails while rows still point at it.

## Nullable by design

Some fields are null on purpose because the source does not say. The UI shows them as unknown; it does not guess.

- `game.start_time` is null when the source does not list a time. The schema comment says "Pacific wall-clock time; null when the source doesn't list one."
- `game.is_league` is null when the source does not say whether a game is a league game.
- `game.stream_url`, `game.ticket_url`, and `venue` for away games stay null until a source provides them. The seed does not write them.

`listGames` passes these values through unchanged, and the seed tests assert that a game with an unknown start time or league flag stays null.

## Seed

`lib/db/seed.ts` loads the two fixture files into the database. Their contents are excluded from the wiki by `.openwikiignore`, and this page describes only the mapping rules.

- **Runs only on an empty database.** `seedFromFixtures` returns `{ seeded: false }` without writing if any school row exists. It runs inside one transaction. The in-memory dev database calls it on first use; `bun run db:seed` (`scripts/seed.ts`) calls it against `DATABASE_URL` after migrations.
- **Schools.** The school id comes from the fixture id, and the slug is the fixture path without its leading slash. The logo path is rewritten under `/logos/`. The Arbiter entity id comes from the content file.
- **Seasons.** One season row per term is created for the school year of the snapshot's as-of date. The school year starts in July.
- **Teams.** A varsity team is created for each school, sport and season in the fixture's sport lists. Each game attaches to a team by school, sport slug and level. One fixture sport name is aliased to the sport name the school uses.
- **Games.** All fixture games belong to the fall term. A game with a score is `final`, a game whose note says it is in progress is `live`, and every other game is `scheduled`. A score written as us-then-them is split into `score_us` and `score_them`. Source is `fixture`.
- **Venues.** Home games get the school's home venue. Away games get no venue.
- **Honors.** Honors come from the content file, in order.

The seed writes no ticket links, stream links or away venues, because the fixtures do not contain them. [Decision 15](../../docs/DECISIONS.md) says missing data shows as missing.

## Tests that guard the schema

- `lib/db/schema.test.ts` runs against a fresh PGlite database. It asserts the exact table list, the role scope and date checks, the team uniqueness, the game checks, the photo description check, and the roster column list.
- `lib/db/seed.test.ts` checks that the seed loads every game, splits scores, keeps unknown values null, creates each season's teams, and does nothing on a second run.

Run them with `bun run test` (the package script), not bare `bun test`.

## Change guidance

- **Add a column or table:** edit `lib/db/schema.ts`, run `bun run db:generate`, review the new SQL, check the journal entry, and add or update the schema test. Do not touch a committed migration.
- **Change a constraint or enum:** the same path. Enum changes and check changes go in a new migration with the data change they need.
- **Roster columns:** do not add contact, medical or eligibility columns. Any new roster column needs the open questions answered first.
- **Public data:** school contacts' email and phone stay out of public queries. Any new public query must select only the columns it renders.
- **Seed changes:** keep the seed idempotent and public. Do not carry student data into seeds, fixtures used by tests, or migrations.
- **Test first** for permissions, schedule-change states and photo holds, per [roles](roles-permissions-privacy.md).
<!-- openwiki: broken internal link [../architecture/planned-architecture.md] file "../architecture/planned-architecture.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **Choose the ORM and database before the first migration** (already done here: Drizzle over Postgres). Update [planned architecture](../architecture/planned-architecture.md) if the stack changes.

## Open questions

- Whether rosters carry jersey numbers and where photo-release opt-outs live ([question 4](../../docs/QUESTIONS.md)).
- Arbiter access and which entity id belongs to which school ([question 1](../../docs/QUESTIONS.md)).
- The source of coaching assignments that feed `role_assignment` ([question 5](../../docs/QUESTIONS.md)).
