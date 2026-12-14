---
type: Architecture
title: Planned architecture and build phases
description: The intended end state for PSD Athletics, organized by the SPEC §11 build phases, with the code evidence for each phase and an explicit list of planned pieces that are not yet built (Arbiter sync, Studio schedule sync, MCP dry-run, photo-release holds, launch migration).
tags: [architecture, planning, phases, nextjs, mcp, alerts, photos, arbiter]
openwiki:
  roles: [architecture]
  change_kinds: [design, phase-status]
  source_paths: [AGENTS.md, docs/SPEC.md, docs/PLAN.md, docs/DECISIONS.md, docs/MCP.md]
  invariants: [One Next.js app, not a monorepo, unless docs/PLAN.md argues otherwise., Permissions live on the server in one module shared by web app and MCP server., Arbiter is read only; the platform never writes to it., Infrastructure is defined in Terraform under infra/ and is never applied locally without the owner's go-ahead.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-e87a93836425a98dfd155f02
    resource: repo://app/%5Bschool%5D/game/%5Bid%5D/page.tsx
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-839f777073d4d7717c38b28b
    resource: repo://app/%5Bschool%5D/schedule/page.tsx
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-013311f0529f2129ff102baf
    resource: repo://app/studio/layout.tsx
  - id: openwiki-source-b475e089fc3011481f2ae003
    resource: repo://app/studio/page.tsx
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-8505c4ede282a39f4e898e17
    resource: repo://e2e/smoke.spec.ts
  - id: openwiki-source-6e492c78787e5c1ca18e8c24
    resource: repo://infra/modules/athletics/app.tf
  - id: openwiki-source-537e102a8253c8fdbec26c8a
    resource: repo://infra/modules/athletics/database.tf
  - id: openwiki-source-007d307edc784696cd4c527a
    resource: repo://infra/modules/athletics/email.tf
  - id: openwiki-source-2c8d24606babe0b3d484dc73
    resource: repo://infra/modules/athletics/jobs.tf
  - id: openwiki-source-d17598ab33846886a152857b
    resource: repo://infra/modules/athletics/sms.tf
  - id: openwiki-source-3a63f648d333c5774c0ca601
    resource: repo://infra/modules/athletics/storage.tf
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-b13cdfaed952f1156982ff8f
    resource: repo://lib/alerts/alerts.test.ts
  - id: openwiki-source-b318dd06ebca1e1ba2dd339e
    resource: repo://lib/alerts/eum-sender.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-294e059501f7606f1b01b9a2
    resource: repo://lib/alerts/sender.ts
  - id: openwiki-source-638993c1b7a038a7a449c082
    resource: repo://lib/alerts/ses-sender.ts
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-431974dd71e3febe1360cc08
    resource: repo://lib/auth/domain.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-1532a51eda084c6baefb77df
    resource: repo://lib/db/fixtures.ts
  - id: openwiki-source-c7273c5ff7734e8de0347b34
    resource: repo://lib/db/postgres.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-0c6b6df664d3539b473dceab
    resource: repo://lib/mcp/connection.ts
  - id: openwiki-source-bf759e5fd850d1e61da29c3b
    resource: repo://lib/mcp/server.ts
  - id: openwiki-source-729730dfdc4b20a97e407f3e
    resource: repo://lib/mcp/tools.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-eba5cebb576e20e03fda59de
    resource: repo://lib/photos/albums.ts
  - id: openwiki-source-6c048e4f7c89780e17cd2617
    resource: repo://lib/photos/ingest.ts
  - id: openwiki-source-710a4d5b8a0148fe900b1da0
    resource: repo://lib/photos/s3-storage.ts
  - id: openwiki-source-8631d66b21be5c5d385f4e27
    resource: repo://lib/photos/storage.ts
  - id: openwiki-source-3179db6bccb834723ca66dd5
    resource: repo://lib/schedule/games.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
  - id: openwiki-source-50a18d054b596a7ed0eeffb0
    resource: repo://next.config.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
  - id: openwiki-source-919c449abaee368e1ca5c9bf
    resource: repo://scripts/seed.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Planned architecture and build phases

**Consult this page** to see what the intended PSD Athletics platform is, which phase each piece belongs to, and whether the code already has it. The intended end state is in [SPEC](../../docs/SPEC.md); this page maps it onto the repository as it stands. For what the running app does today, see [current app](current-app.md). For dated choices and open questions, see [roadmap and decisions](../planning/roadmap-and-decisions.md).

Status labels used below:

- **Built**: routes, library code and tests exist for the phase's core behavior.
- **Partial**: some of the phase exists in code; named pieces are still missing.
- **Not started**: no code evidence in the repository.

## Shape

One Next.js App Router app, not a monorepo ([DECISIONS #4](../../docs/DECISIONS.md)). The public sites, the Studio and the MCP endpoint share one permission module and one database client. The diagram below separates what exists from what is planned.

```mermaid
flowchart LR
  Fam["Families and community"] --> Pub["Public pages: hub, school, team, schedule"]
  Staff["Coaches and athletic directors"] --> Studio["/studio Athletics Studio"]
  Agents["Coaches' AI assistants"] --> Mcp["/mcp MCP endpoint"]
  Fam --> Follow["Follow a team sign-up"]
  Pub --> Perm["Permission module and audit log"]
  Studio --> Perm
  Mcp --> Perm
  Follow --> Perm
  Perm --> DB[("Postgres through Drizzle")]
  Perm --> Photos[("Photo storage: S3 or local folder")]
  Deliver["Job deliver-alerts on a schedule"] --> DB
  Deliver --> Senders["SES email and SMS senders"]
  Arb["Arbiter, read only"] -.-> Sync["Arbiter sync job"]
  Sync -.-> DB
  classDef planned stroke-dasharray: 4 4
  class Arb,Sync planned
```

Caption: solid nodes exist in code; the dashed Arbiter source and sync job are planned and have no code yet.

Routes are listed in [surfaces and routes](../product/surfaces-and-routes.md). The school pages are one dynamic segment, `app/[school]`, whose `generateStaticParams` limits it to the two schools, so each public page pattern is built once and themed per school.

## Build phases (SPEC §11 spine)

The phase list in [SPEC §11](../../docs/SPEC.md) is the spine. The table records what the repository contains for each phase and what is still missing. "Missing" means no code evidence was found in the inspected paths.

| Phase | Intent (SPEC §11) | Code evidence | Status and gaps |
|---|---|---|---|
| 1. Foundation | Template app with both school themes as tokens, Nexus in the Studio, data model, fixture seed, Google sign-in, Playwright and axe | Theme tokens in `styles/`; Drizzle schema and migrations in `drizzle/`; Better Auth and the `psd401.net` rule in `lib/auth/`; `e2e/smoke.spec.ts` | **Built.** The fixture JSON that `lib/db/fixtures.ts` imports is not present in the inspected working tree (see below). |
| 2. Public sites, read-only | Hub, both school homes, schedule, team template, staff, families, game-day phone page, driven by fixtures | `app/page.tsx`, `app/[school]/` (home, schedule, teams, game, staff, feed, stories, photos), `app/families/`, `components/athletics/`, `components/school/`, `lib/schedule/`, ICS routes under `app/api/`; school and hub specs in `e2e/` | **Built.** Ticket, stream and away-venue links stay absent until data exists, by design. |
| 3. Arbiter sync | Poll Arbiter, diff changes, apply rules, hold changes, show "Updated" tags | No Arbiter client in `lib/`. `jobs/` holds only `deliver-alerts.ts`. The `schedule_change` table is defined in `lib/db/schema.ts` but nothing writes it. | **Not started.** Schedule data is still the fixture seed. |
| 4. Studio core | Today, team pages, roster, stories with the Studio agent, people and roles, audit log | `app/studio/` routes for Today, teams, stories, people, activity and assistants; `lib/studio/`, `lib/audit/`; Studio specs in `e2e/` | **Partial.** The Studio agent's drafting is absent. The AD schedule-sync page is absent. |
| 5. Photos | Ingest, albums, lightbox, team feed, sideline posting, reports, AD media view | `lib/photos/` (ingest, storage, albums), `app/media/`, public album and photo pages, `app/studio/photos/`, `app/studio/post/`, `lib/feed/` | **Partial.** Jersey-number opt-out holds are not implemented. The AD media view is absent. |
| 6. Alerts | Follow a team, SMS and email, change and final notifications | `app/alerts/`, `lib/alerts/` (follow, outbox, senders), `jobs/deliver-alerts.ts`, Terraform in `infra/modules/athletics/jobs.tf` | **Partial.** Delivery exists, but nothing in the app yet enqueues schedule-change or final messages. |
| 7. MCP and agent access | Tools, OAuth, permission requests, activity log with undo | `app/mcp/route.ts`, `lib/mcp/` (server, tools, connection), `app/connect/`, `app/studio/assistants/`, `e2e/mcp.spec.ts` | **Partial.** The dry-run and confirmation gate is absent; media upload and social share tools are not offered. |
| 8. Migration and launch | Move content from the school sites and PlayOn, redirects, accessibility audit, load test | `next.config.ts` has no redirects. No content-migration code was found. | **Not started.** The accessibility smoke tests exist, but the launch work does not. |

Infrastructure is separate from the phase list. Terraform under `infra/modules/athletics/` defines the app on ECS Fargate behind a load balancer, RDS, a private photo bucket, SES and End User Messaging for SMS, WAF, Secrets Manager, KMS and the EventBridge alert schedule. The repository does not show whether that infrastructure has been applied, so treat it as defined, not deployed. `AGENTS.md` says never to run `terraform apply` locally.

## Planned pieces with no code yet

Readers should not assume these exist:

- **Arbiter schedule sync** (phase 3): the client, the 15-minute poll window (6 AM to 10 PM), change diffing, the publishing rules for JV and C-team changes, the two-hour hold window and the "Updated" tag. The sync is also where the platform's schedule-change messages would start. See [schedule sync and alerts](../integrations/schedule-sync-and-alerts.md).
- **Studio schedule-sync and media pages** for athletic directors (`/studio/schedule-sync`, `/studio/media` in the spec). The Studio layout's navigation lists only the pages that exist.
- **Studio agent drafting**: the Studio agent that writes recaps from Arbiter finals. No language-model client is wired in. The `drafted_by_agent` flag is set only when a story is created through an assistant connection.
- **Photo-release check**: the `roster_entry.photo_release_opt_out` column exists, but no code reads it. Photo holds are only for photographer uploads awaiting coach review.
- **MCP dry-run confirmation**: SPEC §8 asks that change tools be dry-run by default. The tools carry read-only and destructive annotations, but no dry-run mode.
- **MCP tools `media_upload` and `share_to_social`**: photos never pass through MCP, so these tools are not offered.
- **Launch work**: redirects from the legacy school sites and PlayOn pages, and a load test before a Friday.
- **Spanish (EN · ES) and search**: deliberately left out of the header until they work ([roadmap](../planning/roadmap-and-decisions.md)).

## Stack: what the code uses

The stack choices below come from the code. Where a planning document named a different package, the table records what is actually installed.

| Area | Choice in code | Notes |
|---|---|---|
| Framework | Next.js 16 App Router, React 19, strict TypeScript | Matches [AGENTS.md](../../AGENTS.md). |
| Database | Postgres through Drizzle ORM; PGlite (in-process Postgres) when `DATABASE_URL` is unset | PGlite is used for local dev and tests, not production (see [current app](current-app.md)). |
| Auth | Better Auth with Google, limited to `psd401.net` | [docs/PLAN.md](../../docs/PLAN.md) §2 recorded the Auth.js replacement for sign-off; QUESTIONS 21 tracks it. |
| Photos | `sharp` for re-encoding; S3 in AWS, local folder otherwise | See [photos](../domain/photos.md). |
| Alerts | SES for email; End User Messaging for SMS, selected by environment | Senders are chosen by `ALERTS_EMAIL` and `ALERTS_SMS`. |
| MCP | `@modelcontextprotocol/server` with `@better-auth/mcp` and the OAuth provider plugin | The plan named `@modelcontextprotocol/sdk`; the installed package is `@modelcontextprotocol/server`. |
| Jobs | Plain TypeScript handlers in `jobs/`, run by `bun run job <name>` and by EventBridge Scheduler on Fargate | No queue service. |
| Hosting | AWS, Terraform in `infra/` | `AGENTS.md` records AWS as confirmed; region `us-west-2` is assumed. |

## Cross-cutting invariants to design around

- Permissions are checked on the server in one module (`lib/permissions/`). The Studio and the MCP tools both call it, and an assistant acts only with the signed-in person's rights ([roles and privacy](../domain/roles-permissions-privacy.md)).
- Every change is recorded in the audit log with before and after snapshots, and an undo window (30 minutes by default). Changes made through an assistant carry the connection id ([data model](../domain/data-model.md)).
- Arbiter is the source of truth and is read only. Phases 1–2 run on fixtures so the public sites work before Arbiter access is in place.
- Unknown schedule values render as unknown; the seed and the code never invent them.
- Friday-night traffic: the school and team pages can be pre-rendered, and [SPEC §10](../../docs/SPEC.md) asks for schedule pages to revalidate on sync. Sync is not built, so pages currently render per request. That matches [docs/PLAN.md](../../docs/PLAN.md) §2.

## Repository gaps that affect reading this page

- `lib/db/fixtures.ts` and `scripts/seed.ts` load `fixtures/fall-2026-snapshot.json` and `fixtures/school-content.json`. Those files are tracked in git and excluded from this wiki by `.openwikiignore`, but they are not present in the inspected working tree, so the seed cannot be exercised from this checkout.

## Change guidance

- When a phase changes status, update its row in the table and the matching planned-piece bullet together. A stale status is worse than a missing one.
- Test-first for non-trivial logic (permissions, sync rules, photo holds). Record choices in [docs/DECISIONS.md](../../docs/DECISIONS.md) and district questions in [docs/QUESTIONS.md](../../docs/QUESTIONS.md) in the same PR ([roadmap](../planning/roadmap-and-decisions.md), [CI](../operations/ci-and-workflow.md)).
- Do not add Arbiter writes, face recognition, a drag-and-drop page builder or ParentSquare integration. These are excluded by [SPEC §1](../../docs/SPEC.md) and [AGENTS.md](../../AGENTS.md).
