---
type: Wiki Entrypoint
title: PSD Athletics wiki quickstart
description: Entry point for the psd-athletics repository, the Peninsula School District athletics platform. Summarizes what is built, partly built and planned, routes each task to the right system page, and lists the exact validation commands.
tags: [quickstart, overview, routing, status, validation, athletics]
openwiki:
  roles: [repository]
  source_paths: [AGENTS.md, CLAUDE.md, README.md, docs/SPEC.md, docs/PLAN.md, docs/DECISIONS.md, docs/QUESTIONS.md, package.json, eslint.config.mjs, vitest.config.ts, vitest.setup.ts, playwright.config.ts, drizzle.config.ts, app/layout.tsx, app/page.tsx, app/mcp/route.ts, app/studio/post/actions.ts, lib/data/db.ts, lib/db/client.ts, lib/db/schema.ts, lib/db/seed.ts, lib/db/fixtures.ts, lib/permissions/index.ts, lib/audit/index.ts, lib/studio/context.ts, lib/mcp/server.ts, lib/mcp/connection.ts, lib/alerts/outbox.ts, lib/alerts/sender.ts, lib/auth/domain.ts, lib/auth/server.ts, lib/auth/dev.ts, lib/photos/ingest.ts, jobs/deliver-alerts.ts, scripts/job.ts, scripts/seed.ts, scripts/db-migrate.ts, drizzle/meta/_journal.json, infra/README.md, infra/modules/athletics/app.tf, infra/modules/athletics/jobs.tf, .github/workflows/psd-ci.yml, .github/workflows/dependabot-auto-merge.yml, .openwikiignore]
  validation_commands: [bun install, bun run dev, bun run start, bun run test, bun run test:watch, bun run lint, bun run typecheck, bun run build, bun run test:e2e, bun run db:generate, bun run db:migrate, bun run db:seed, bun run job deliver-alerts]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-e119253b3c3737247dc63f2a
    resource: repo://.openwikiignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-b082b708c6c152aa318266f6
    resource: repo://app/api/calendar/%5Bfeed%5D/route.ts
  - id: openwiki-source-850cd942fe1e04537aa0d1df
    resource: repo://app/layout.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-013311f0529f2129ff102baf
    resource: repo://app/studio/layout.tsx
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-a32521a3e798a0a5f69faad2
    resource: repo://docs/PLAN.md
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-3a0a7bce5d28ded4e01431f0
    resource: repo://drizzle/meta/_journal.json
  - id: openwiki-source-8505c4ede282a39f4e898e17
    resource: repo://e2e/smoke.spec.ts
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-2c8d24606babe0b3d484dc73
    resource: repo://infra/modules/athletics/jobs.tf
  - id: openwiki-source-862443b88cee5adeb9e4ba55
    resource: repo://infra/README.md
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-b13cdfaed952f1156982ff8f
    resource: repo://lib/alerts/alerts.test.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-294e059501f7606f1b01b9a2
    resource: repo://lib/alerts/sender.ts
  - id: openwiki-source-431974dd71e3febe1360cc08
    resource: repo://lib/auth/domain.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-56bfd247a389cd772a22dc99
    resource: repo://lib/db/client.ts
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
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-04e314f8ce9e5b83dbf358f0
    resource: repo://lib/permissions/permissions.test.ts
  - id: openwiki-source-eba5cebb576e20e03fda59de
    resource: repo://lib/photos/albums.ts
  - id: openwiki-source-6c048e4f7c89780e17cd2617
    resource: repo://lib/photos/ingest.ts
  - id: openwiki-source-710a4d5b8a0148fe900b1da0
    resource: repo://lib/photos/s3-storage.ts
  - id: openwiki-source-8631d66b21be5c5d385f4e27
    resource: repo://lib/photos/storage.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-5e753d9d77984cb67aae1517
    resource: repo://playwright.config.ts
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
  - id: openwiki-source-df14baa98c7e66700a5b680e
    resource: repo://styles/tokens.test.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# PSD Athletics wiki quickstart

**What this repo is:** the athletics platform for Peninsula School District. It serves the district hub (`athletics.psd401.net`), the Gig Harbor Tides site (`/ghh`), the Peninsula Seahawks site (`/phs`), Athletics Studio (`/studio`, the coach and athletic staff content tool), and an MCP endpoint (`/mcp`) so a coach's AI assistant can work in Studio with that coach's own access. The repository is one Next.js 16 App Router application with a Drizzle schema, Better Auth sign-in, an alert outbox, Terraform under `infra/`, about 56 colocated Vitest test files and 19 Playwright specs under `e2e/` (file counts from this checkout; this page did not run the suite). The platform is Tier A (public site, student data). The owner is the CIO (Technology Services).

**Canonical sources.** `docs/SPEC.md`, `docs/DECISIONS.md` and `docs/QUESTIONS.md` are canonical. `docs/PLAN.md` is the build plan that turns the spec into phases. This wiki summarizes them and the code; when a wiki page and a canonical document disagree, follow the document and the code, and fix the wiki. The repository's own `README.md` and `AGENTS.md` still say the app "isn't built yet". That text is stale: the code and `docs/DECISIONS.md` show Phases 1, 2 and 4 through 7 built, with the exceptions listed below. Phase 3 (the Arbiter sync) is not built.

**Excluded from the wiki.** `.openwikiignore` excludes `fixtures/`, `vendor/`, `design/*.dc.html` and `design/assets/photos/`. Their contents are intentionally undocumented here. `vendor/` is a read-only third-party copy and is never edited. Root `skills/` and `conversation_history/` are agent tooling, not product code.

**Checkout gap.** `fixtures/` and `vendor/` are listed in the git index but are not present in this checkout. Code imports both: [app/layout.tsx](../app/layout.tsx) imports `vendor/nexus/tokens.css`, and [lib/db/fixtures.ts](../lib/db/fixtures.ts) imports the seed JSON from `fixtures/`. In this checkout the build, the in-memory seed and `bun run db:seed` therefore cannot be verified; confirm them in a full clone before relying on them.

## Status by area

Status is read from code and tests first, then from `docs/DECISIONS.md`. "Built" means code, routes or tests exist for it in this repository. It does not mean it is live for users.

| Area | Status | What exists | What is missing |
|---|---|---|---|
| Public sites: hub, `/ghh`, `/phs`, schedule, team, game-day, staff, feed, photos, families | Built (read-only, on seed fixtures) | `app/page.tsx`, `app/[school]/…`, `components/athletics/`, `components/hub/`, `components/school/` | Ticket and stream links per game, away venues (not in the seed data), Spanish, search |
| Schedule logic: game states, Pacific time, ICS, calendar links | Built | `lib/schedule/*`, `app/api/games/[id]/ics/route.ts`, `app/api/calendar/[feed]/route.ts` | Live data behind it (see the sync row) |
| Data model and migrations | Built | `lib/db/schema.ts` (including `schedule_change`), `drizzle/0000` to `0002`, `lib/db/client.ts`, `lib/db/seed.ts` | Seed JSON is not in this checkout (see the checkout gap); production migrations run with `bun run db:migrate` as a one-off task |
| Sign-in and sessions | Built, pending credentials | `lib/auth/server.ts`, `lib/auth/domain.ts`, `lib/auth/dev.ts`, `app/sign-in/page.tsx` | A Google OAuth client for production; sign-in fails at Google until it is set |
| Permissions and audit | Built | `lib/permissions/index.ts`, `lib/audit/index.ts`, `lib/studio/context.ts` | Nothing blocking; changes go through `can()` |
| Athletics Studio: stories, people and roles, teams, photos, posts, assistants, activity | Built | `app/studio/**`, `lib/studio/*`, `lib/feed/posts.ts`, `app/studio/post/actions.ts` | Official social posting: `social.share` is granted only to the district AD, and no posting integration exists |
| Photos: ingest, variants, storage adapters, albums, family reports, media route | Built | `lib/photos/ingest.ts`, `lib/photos/storage.ts`, `lib/photos/s3-storage.ts`, `app/media/[photo]/[size]/route.ts` | Jersey-number opt-out checks (no code in `lib/photos/`) and agent-written image descriptions |
| Alert sign-up and outbox | Built (outbox), partly (senders) | `lib/alerts/outbox.ts`, `lib/alerts/follow.ts`, `app/alerts/**`, `jobs/deliver-alerts.ts` | Texting needs a carrier-registered number and `SMS_POOL_ARN`; the SES and End User Messaging senders are off unless configured |
| Arbiter schedule sync (Phase 3) | Planned, not built | The `schedule_change` table and the `queueGameChange` and `queueFinal` functions exist | No production caller of `queueGameChange` or `queueFinal` (tests only), no sync job, no confirmed Arbiter access path |
| MCP server and assistant access | Built | `app/mcp/route.ts`, `lib/mcp/server.ts` (seven `psd_athletics_*` tools), `lib/mcp/tools.ts`, `lib/mcp/connection.ts` | The spec's extra tools (`upload_media`, `share_to_social`) are not registered; MCP gateway (QUESTIONS 16) |
| AWS infrastructure | Built as code, applied to production | `infra/modules/athletics`, `infra/envs/prod`, `infra/bootstrap`, `infra/README.md` (records the 2026-10-09 apply) | Texting stays off until a carrier-registered number is set; CI does not run the IaC checks |
| CI and gates | Built | `.github/workflows/psd-ci.yml` (thin caller), security scan, Claude review, Dependabot auto-merge, OpenWiki update | The E2E suite is not in `psd-ci` (QUESTIONS 18) |
| Design tokens and themes | Built | `styles/themes.css`, `styles/css-tokens.ts`, `styles/tokens.test.ts` | Nothing blocking |
| Spanish, search, EN · ES switch | Planned | Omitted from the UI on purpose | Translation decision (QUESTIONS 8) |
| Migration and launch (Phase 8) | No evidence in this repository | None | Content move from the school sites and PlayOn, redirects, load test |

Phases come from `docs/SPEC.md` §11. Phases 1, 2 and 4 through 7 have implementing code in this repository. Phase 3 (Arbiter sync) has none, and Phase 8 has no evidence here. The [roadmap page](planning/roadmap-and-decisions.md) carries the detail.

The planned Arbiter path is the single most important gap. Schedule data in this build comes from the seed fixtures loaded by `bun run db:seed` and from the in-memory database; it is not refreshed from Arbiter. Treat any claim that a change or final is texted automatically as not yet true.

## Read order

1. [Application architecture and module map](architecture/current-app.md): the layers and where code lives.
2. [Request, data access and runtime paths](architecture/runtime-and-data-access.md): how a request becomes data.
3. `docs/SPEC.md`, then `docs/DECISIONS.md`, in the repository: the canonical spec and decision log.
4. [Roles, permissions, audit and undo](domain/roles-permissions-privacy.md) and [Studio change lifecycle](workflows/studio-change-lifecycle.md): the write path every change follows.
5. [Identity, sign-in and sessions](integrations/identity-and-sign-in.md): who may reach Studio.
6. [Data model and migrations](domain/data-model.md) and [Schedules, game states and calendar output](domain/schedule-and-game-states.md).
<!-- openwiki: broken internal link [domain/team-content-and-feed.md] file "domain/team-content-and-feed.md" does not exist. Fix the href or restore the target, then delete this comment. -->
7. [Team content: stories, feed posts, roster and team pages](domain/team-content-and-feed.md) and [Photos](domain/photos.md).
8. [Surfaces and routes](product/surfaces-and-routes.md): the public and Studio route map.
9. [MCP server and AI assistant access](integrations/mcp-server-and-agents.md) and [Arbiter schedule sync and follower alerts](integrations/schedule-sync-and-alerts.md).
10. [Brand, theme tokens and accessibility rules](design/brand-and-design-system.md).
11. [Local development, configuration and database setup](operations/local-development-and-config.md).
12. [Test strategy: unit, component, token and end-to-end tests](testing/test-strategy.md).
13. [CI, review gates and automation workflows](operations/ci-and-workflow.md) and [AWS infrastructure and deployment](operations/infrastructure-and-deployment.md).
14. [Roadmap, phases, decisions and open questions](planning/roadmap-and-decisions.md).

```mermaid
flowchart LR
  Visitor["Browser, Studio user or AI assistant"] --> Routes["app/ pages and route handlers"]
  Routes --> Auth["lib/auth: Better Auth, psd401.net rule"]
  Routes --> Perm["lib/permissions: can() and loadActor"]
  Routes --> Data["lib/data and lib/db: Drizzle on Postgres or PGlite"]
  Routes --> Sched["lib/schedule: pure game-state logic"]
  Mcp["app/mcp/route.ts"] --> Perm
  Job["jobs/deliver-alerts.ts via bun run job"] --> Outbox["lib/alerts/outbox.ts"]
  Outbox --> Data
  Outbox --> Senders["lib/alerts/sender.ts: SES, End User Messaging or log"]
```

## Task routing

Find the row for your task, read the linked page, then run the minimal validation. Symbols and tests are the starting points; search the repository for the rest.

| Intent | Wiki page | Entry points | Key symbols | Focused tests | Minimal validation |
|---|---|---|---|---|---|
| Understand the app layout or add a module | [Application architecture and module map](architecture/current-app.md) | `app/layout.tsx`, `app/page.tsx`, `lib/`, `components/` | `RootLayout`, `HubPage` | `components/hub/hub-week.test.tsx` | `bun run test` then `bun run typecheck` |
| Trace a request, database selection or actor loading | [Request, data access and runtime paths](architecture/runtime-and-data-access.md) | `lib/db/client.ts`, `lib/data/db.ts`, `lib/db/postgres.ts` | `getDb`, `appDb`, `createMemoryDb`, `postgresTarget` | `lib/db/postgres.test.ts`, `lib/data/queries.test.ts` | `bun run test lib/db` |
| Add or change a public or Studio route | [Surfaces and routes](product/surfaces-and-routes.md) | `app/[school]/**`, `app/studio/**`, `app/families/page.tsx`, `app/alerts/**` | `requireStudio` (`lib/studio/context.ts`) | `components/school/*.test.tsx`, `e2e/*.spec.ts` | `bun run test && bun run build` |
| Any content change, from Studio or an assistant's tool call: permission, write, audit, undo | [Studio change lifecycle: permission, write, audit and undo](workflows/studio-change-lifecycle.md) | `lib/studio/context.ts`, `lib/permissions/index.ts`, `lib/audit/index.ts`, `lib/mcp/connection.ts`, `app/studio/post/actions.ts` | `requireStudio`, `can`, `resolveConnection`, `recordChange` | `lib/audit/audit.test.ts`, `lib/mcp/connection.test.ts`, `lib/studio/activity.test.ts` | `bun run test lib/audit lib/mcp lib/studio` |
| Change the schema or migrations | [Data model and migrations](domain/data-model.md) | `lib/db/schema.ts`, `drizzle/`, `drizzle.config.ts` | `roleEnum`, `gameStatusEnum`, `alertMessage`, `auditLog` | `lib/db/schema.test.ts`, `lib/db/seed.test.ts` | `bun run db:generate`, then `bun run test lib/db` and `bun run typecheck` |
| Roles, grants, publish and takedown, privacy | [Roles, permissions, audit and undo](domain/roles-permissions-privacy.md) | `lib/permissions/index.ts`, `lib/audit/index.ts` | `can`, `loadActor`, `Action`, `Grant` | `lib/permissions/permissions.test.ts`, `lib/permissions/load-actor.test.ts`, `lib/audit/audit.test.ts` | `bun run test lib/permissions` |
| Photo upload, holds, albums, reports, media serving | [Photos: ingest, storage, serving, holds and reports](domain/photos.md) | `lib/photos/ingest.ts`, `lib/photos/storage.ts`, `app/media/[photo]/[size]/route.ts`, `app/studio/photos/**` | `processPhoto` in `lib/photos/ingest.ts`, `addPhotos`, `reportPhoto`, `decideReport` in `lib/photos/albums.ts`, `photoStorage` | `lib/photos/ingest.test.ts`, `lib/photos/albums.test.ts`, `app/media/[photo]/[size]/route.test.ts` | `bun run test lib/photos` |
| Game states, Pacific time, results, filters, calendars | [Schedules, game states and calendar output](domain/schedule-and-game-states.md) | `lib/schedule/games.ts`, `lib/schedule/time.ts`, `lib/schedule/ics.ts`, `lib/schedule/board.ts` | `gameState`, `pacificDate`, ICS builders | `lib/schedule/games.test.ts`, `lib/schedule/ics.test.ts`, `lib/schedule/time.test.ts` | `bun run test lib/schedule` |
<!-- openwiki: broken internal link [domain/team-content-and-feed.md] file "domain/team-content-and-feed.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Team stories, feed posts, roster and team pages | [Team content: stories, feed posts, roster and team pages](domain/team-content-and-feed.md) | `lib/studio/stories.ts`, `lib/studio/team-content.ts`, `lib/feed/posts.ts`, `app/studio/post/actions.ts` | story and post server actions | `lib/studio/stories.test.ts`, `lib/studio/team-content.test.ts`, `lib/feed/posts.test.ts` | `bun run test lib/studio lib/feed` |
| Sign-in, Google domain rule, sessions | [Identity, sign-in and sessions](integrations/identity-and-sign-in.md) | `lib/auth/server.ts`, `lib/auth/domain.ts`, `lib/auth/dev.ts`, `app/sign-in/page.tsx` | `getAuth`, `createAuth`, `isDistrictAccount`, `devSignInEnabled` | `lib/auth/domain.test.ts`, `lib/auth/server.test.ts`, `lib/auth/oauth-flow.test.ts` | `bun run test lib/auth` |
| MCP tools, assistant connections, OAuth | [MCP server and AI assistant access](integrations/mcp-server-and-agents.md) | `app/mcp/route.ts`, `lib/mcp/server.ts`, `lib/mcp/tools.ts`, `lib/mcp/connection.ts` | `buildServer`, `serveMcp`, `resolveConnection`, `psd_athletics_*` tools | `lib/mcp/server.test.ts`, `lib/mcp/tools.test.ts`, `lib/mcp/connection.test.ts` | `bun run test lib/mcp` |
| Arbiter sync (planned), alert outbox, senders, scheduled drain | [Arbiter schedule sync and follower alerts](integrations/schedule-sync-and-alerts.md) | `lib/alerts/outbox.ts`, `lib/alerts/sender.ts`, `jobs/deliver-alerts.ts`, `scripts/job.ts` | `deliverOutbox`, `queueGameChange`, `queueFinal`, `appSenders` | `lib/alerts/alerts.test.ts`, `lib/alerts/ses-sender.test.ts`, `lib/alerts/eum-sender.test.ts` | `bun run test lib/alerts` and `bun run job deliver-alerts` |
| Themes, tokens, fonts, contrast, accessibility | [Brand, theme tokens and accessibility rules](design/brand-and-design-system.md) | `styles/themes.css`, `app/fonts.ts`, `components/**/*.module.css` | token parsers in `styles/css-tokens.ts` | `styles/tokens.test.ts`, `styles/themes.test.ts` | `bun run test styles` and `bun run lint` |
| CI, PR gates, review and automation | [CI, review gates and automation workflows](operations/ci-and-workflow.md) | `.github/workflows/*.yml`, `.github/CODEOWNERS` | n/a | n/a (workflow review) | `bun run test && bun run lint && bun run typecheck && bun run build` |
| AWS, Terraform, deploy, alarms | [AWS infrastructure and deployment](operations/infrastructure-and-deployment.md) | `infra/modules/athletics/*.tf`, `infra/envs/prod`, `infra/bootstrap` | Terraform modules | Local checks listed in `infra/README.md` (fmt, validate, tflint, Checkov) | `terraform fmt -check` and `terraform validate` in `infra/envs/prod` (local only; never apply without approval) |
| Local setup, env vars, database setup, secrets | [Local development, configuration and database setup](operations/local-development-and-config.md) | `scripts/db-migrate.ts`, `scripts/seed.ts`, `scripts/job.ts`, `lib/db/postgres.ts` | `postgresTarget`, `rdsCredentials` | `lib/db/postgres.test.ts`, `lib/db/seed.test.ts` | `bun install` then `bun run dev` |
| Test layers, test-quality rules, e2e suite | [Test strategy: unit, component, token and end-to-end tests](testing/test-strategy.md) | `vitest.config.ts`, `vitest.setup.ts`, `eslint.config.mjs`, `playwright.config.ts`, `e2e/` | `vitest/expect-expect`, `vitest/no-focused-tests`, `vitest/no-disabled-tests` | `e2e/smoke.spec.ts`, `e2e/hub.spec.ts` | `bun run test` and `bun run test:e2e` |
| Phase scope, decisions, open questions | [Roadmap, phases, decisions and open questions](planning/roadmap-and-decisions.md) | `docs/PLAN.md`, `docs/DECISIONS.md`, `docs/QUESTIONS.md` | n/a | n/a | Read the canonical document before changing behavior |

## Validation commands

Every script in `package.json` is listed here. The gate for a pull request is tests, lint, typecheck and build passing.

```bash
bun install              # install dependencies; bun.lock is committed
bun run dev              # next dev: local dev server on http://localhost:3000
bun run build            # next build; must pass before a PR
bun run start            # next start: serves the production build (run after build)
bun run test             # vitest run (the package script; CI gate)
bun run test:watch       # vitest: the same suite in watch mode
bun run lint             # eslint . (includes test-quality rules)
bun run typecheck        # tsc --noEmit
bun run test:e2e         # next build, then Playwright (desktop and 390px) with axe
bun run db:generate      # drizzle-kit generate: new SQL migration after editing lib/db/schema.ts
bun run db:migrate       # bun scripts/db-migrate.ts: apply migrations to DATABASE_URL (in-memory PGlite migrates itself)
bun run db:seed          # bun scripts/seed.ts: load the seed fixtures into DATABASE_URL (in-memory dev database seeds itself)
bun run job deliver-alerts   # bun scripts/job.ts: run one job handler from jobs/
```

- Always run `bun run test`, the package script. Never run bare `bun test`, which invokes Bun's own test runner instead of the Vitest configuration in this repository.
- `bun run test <path>` narrows the run to a file or folder; use it for focused checks before the full gate.
- `bun run test:e2e` is not part of `psd-ci`, so paste its output into the pull request.
- Lint blocks committed `.only` and `.skip` tests and assertion-free tests. Do not weaken those rules to get green.
- A PR's evidence bar: tests, lint, typecheck and build pass; a bug fix includes a failing-then-passing test; UI changes include a desktop and a 390px screenshot.

## Cross-cutting rules

- **Permissions live on the server, in one module** (`lib/permissions/index.ts`), shared by Studio and the MCP server. An assistant acts with exactly its person's grants ([roles](domain/roles-permissions-privacy.md), [MCP](integrations/mcp-server-and-agents.md)).
- **Every change is audited** with an undo window, including changes made through an assistant ([roles](domain/roles-permissions-privacy.md), [change lifecycle](workflows/studio-change-lifecycle.md)).
- **Arbiter is the source of truth and is never written to.** Unknown schedule values stay unknown ([sync and alerts](integrations/schedule-sync-and-alerts.md)).
- **Student privacy:** photo location data is stripped at ingest, jersey-number opt-outs are a planned check, there is no face recognition, and student contact, medical or eligibility data is never exposed, including through MCP ([photos](domain/photos.md), [roles](domain/roles-permissions-privacy.md)). No student records in the repository, fixtures, tests or logs.
- **Tokens, not raw values:** no hex colors, font families or px spacing in components when a token covers them. The token tests enforce this ([brand and design](design/brand-and-design-system.md)).
- **Secrets never go in the repository or in `.env` files.** Locally they come from the macOS Keychain (`scripts/with-keychain.sh`); in AWS they come from Secrets Manager ([local development](operations/local-development-and-config.md), [infrastructure](operations/infrastructure-and-deployment.md)).
- **Server Components by default;** `"use client"` only when state, effects or events are needed.
- **Arbiter, AWS and a provider are external.** Do not invent their data, and do not run Terraform apply locally without the owner's go-ahead.
- No drag-and-drop page builder and no ParentSquare integration.

## Gaps and verification notes

- The Arbiter sync, scheduled schedule refresh and schedule-change confirmation are planned. Alert functions that would call them are tested but have no production caller.
- Text alerts stay off until a carrier-registered number and provider are configured; email sends only with `ALERTS_EMAIL=ses` and `ALERTS_EMAIL_FROM` set.
- The E2E suite runs locally and in PR evidence, not in the org's required CI.
- Infrastructure checks (fmt, validate, tflint, Checkov) were run locally when the stack was applied; no workflow runs them yet.
- `fixtures/` and `vendor/` are absent from this checkout, so the build, the seed and the in-memory database cannot be verified here (see the checkout gap above).
- When behavior changes, update the matching system page and the canonical document together; this page only routes.
