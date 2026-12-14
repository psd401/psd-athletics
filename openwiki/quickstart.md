---
type: "Reference"
title: "PSD Athletics wiki"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-e119253b3c3737247dc63f2a
    resource: repo://.openwikiignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-43508ef342bd6031ce5045b5
    resource: repo://components/hub/hub-header.tsx
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-a32521a3e798a0a5f69faad2
    resource: repo://docs/PLAN.md
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-787ed48448c7994058b2949d
    resource: repo://infra/envs/prod/main.tf
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-b13cdfaed952f1156982ff8f
    resource: repo://lib/alerts/alerts.test.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-431974dd71e3febe1360cc08
    resource: repo://lib/auth/domain.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-56bfd247a389cd772a22dc99
    resource: repo://lib/db/client.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-5e753d9d77984cb67aae1517
    resource: repo://playwright.config.ts
  - id: openwiki-source-e9c8726a858e5a9789f6d82d
    resource: repo://scripts/db-migrate.ts
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---


# PSD Athletics wiki

**What this repo is:** the athletics platform for Peninsula School District: the district hub (`athletics.psd401.net`), Gig Harbor Tides (`/ghh`), Peninsula Seahawks (`/phs`), and Athletics Studio (`/studio`), the coach CMS. Studio includes an MCP endpoint (`/mcp`) so a coach's AI assistant can work there as that coach, with exactly the coach's grants. Schedules are meant to sync read-only from Arbiter. Tier A (public site, student data); owner @krishagel.

**Status (reconciled against the code and `docs/SPEC.md` §11):** the app code exists. The design was approved October 8, 2026, and the repository now holds a Next.js 16 App Router app: `app/` (routes), `lib/` (domain modules), `components/` (hub, school, athletics and Studio components), `jobs/`, `scripts/`, `drizzle/`, `e2e/` and `infra/`. The template counter component is gone, and `app/page.tsx` is the district hub. `AGENTS.md` still says the app isn't built yet; that line is stale. Phase by phase:

| SPEC phase | State in the repo |
|---|---|
| 1 Foundation (tokens, data model, fixture seed, Google sign-in, Playwright and axe) | Code present: `lib/db/`, `lib/auth/`, `styles/`, `e2e/` |
| 2 Public sites, read-only | Code present: `app/page.tsx`, `app/[school]/`, `components/school/`, `components/hub/` |
| 3 Arbiter sync | **Not built.** No sync module exists and `jobs/` holds only `deliver-alerts.ts`. Phase 3 also brings schedule caching and revalidation. |
| 4 Studio core (permissions, audit, stories, people) | Code present: `app/studio/`, `lib/permissions/`, `lib/audit/`, `lib/studio/` |
| 5 Photos and team feed | Code present: `lib/photos/`, `app/media/`, `app/studio/photos/`, `app/[school]/feed/` |
| 6 Alerts | Code present: `lib/alerts/`, `app/alerts/`, `jobs/deliver-alerts.ts`. The outbox's `queueGameChange` and `queueFinal` have no production caller (only tests call them) until Phase 3. |
| 7 MCP server | Code present: `app/mcp/route.ts`, `lib/mcp/` |
| 8 Migration and launch | Not evidenced in the repository |

The pages describe what the code does today. Where a page describes planned behavior, it says so. Treat `docs/SPEC.md` and `AGENTS.md` as the canonical contract, and prefer source code when they disagree.

## Read order

1. [Current app](architecture/current-app.md): what the codebase contains today.
2. [Layers and boundaries](architecture/layers-and-boundaries.md): which layer may call which.
3. [Planned architecture](architecture/planned-architecture.md): the intended end state and the stack choices in `docs/PLAN.md`.
4. `docs/SPEC.md`, `AGENTS.md`, `docs/DECISIONS.md` and `docs/QUESTIONS.md` in the repository: the canonical spec, rules, choices and open district questions.
5. The domain, product, integration, workflow and operations pages below, as the task requires.

## Task routing

Start from the wiki page, then open the code entry points it names. Validation uses package scripts only.

| Intent | Wiki page | Code entry points | Focused tests | Validation |
|---|---|---|---|---|
| Find where code lives; orient in the repo | [Current app](architecture/current-app.md) | `app/`, `lib/`, `components/`, `jobs/`, `scripts/` | colocated `*.test.ts(x)` | `bun run test` |
| Decide which layer owns a change | [Layers and boundaries](architecture/layers-and-boundaries.md) | `app/**` route files call `lib/**`; `lib/permissions/index.ts` | `lib/permissions/permissions.test.ts` | `bun run typecheck && bun run lint` |
| Phase scope, stack, what is not built | [Planned architecture](architecture/planned-architecture.md) | `docs/PLAN.md`, `docs/SPEC.md` §11 | none | doc review |
| Add or change a public route or page | [Surfaces and routes](product/surfaces-and-routes.md) | `app/page.tsx`, `app/[school]/**`, `app/families/`, `app/alerts/` | colocated tests; `e2e/hub.spec.ts`, `e2e/school.spec.ts` | `bun run test && bun run build` |
<!-- openwiki: broken internal link [integrations/auth-and-sign-in.md] file "integrations/auth-and-sign-in.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Sign-in, district domain rule, dev sign-in, MCP OAuth | [Authentication and sign-in](integrations/auth-and-sign-in.md) | `app/sign-in/page.tsx`, `lib/auth/server.ts`, `lib/auth/domain.ts`, `lib/auth/dev.ts`, `lib/auth/oauth-flow.ts` | `lib/auth/domain.test.ts`, `lib/auth/oauth-flow.test.ts` | `bun run test` |
<!-- openwiki: broken internal link [domain/schedule-and-games.md] file "domain/schedule-and-games.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Public schedule, game-day page, ICS calendar | [Schedule, games and calendar](domain/schedule-and-games.md), [public game-day pages](workflows/public-game-day-pages.md) | `app/[school]/schedule/page.tsx`, `app/[school]/game/[id]/page.tsx`, `app/api/games/[id]/ics/route.ts`, `app/api/calendar/[feed]/route.ts`, `lib/schedule/` | `lib/schedule/*.test.ts`; `e2e/schedule.spec.ts`, `e2e/gameday.spec.ts` | `bun run test` |
| Stories, team feed, roster content | [Stories, team feed and roster](domain/stories-and-feed.md) | `app/studio/stories/`, `lib/studio/stories.ts`, `lib/feed/posts.ts`, `app/[school]/feed/page.tsx` | `lib/studio/stories.test.ts`, `lib/feed/posts.test.ts`; `e2e/studio-stories.spec.ts`, `e2e/feed.spec.ts` | `bun run test && bun run test:e2e` |
| A coach drafts and publishes end to end (Studio or MCP) | [Coach drafts and publishes a story](workflows/coach-publishes-story.md) | `app/studio/stories/actions.ts`, `lib/mcp/tools.ts`, `lib/audit/index.ts` | `lib/mcp/tools.test.ts`; `e2e/studio-team.spec.ts` | `bun run test` |
| Roles, publish and takedown rules, audit, privacy | [Roles, permissions and privacy](domain/roles-permissions-privacy.md) | `lib/permissions/index.ts` (`can`, `loadActor`, `canAssign`), `lib/audit/index.ts` (`recordChange`, `undoChange`) | `lib/permissions/permissions.test.ts`, `lib/audit/audit.test.ts`; write new rules test-first | `bun run test` |
| Schema, migrations, seed data | [Data model](domain/data-model.md), [local development](operations/local-development.md) | `lib/db/schema.ts`, `lib/db/client.ts` (`getDb`), `lib/db/seed.ts`, `drizzle.config.ts`, `drizzle/`, `scripts/db-migrate.ts`, `scripts/seed.ts` | `lib/db/schema.test.ts`, `lib/db/seed.test.ts`, `lib/db/postgres.test.ts` | `bun run db:generate`, `bun run db:migrate`, `bun run db:seed` |
| Photos, albums, holds, reports, media serving | [Photos and albums](domain/photos.md) | `lib/photos/ingest.ts`, `lib/photos/storage.ts`, `lib/photos/s3-storage.ts`, `lib/photos/albums.ts`, `app/media/[photo]/[size]/route.ts`, `app/studio/photos/` | `lib/photos/ingest.test.ts`, `app/media/[photo]/[size]/route.test.ts` | `bun run test` |
| Arbiter sync (Phase 3, not built), alerts, STOP | [Schedule sync and follower alerts](integrations/schedule-sync-and-alerts.md) | `lib/alerts/outbox.ts`, `lib/alerts/follow.ts`, `lib/alerts/sender.ts`, `jobs/deliver-alerts.ts`, `app/alerts/` | `lib/alerts/alerts.test.ts`, `lib/alerts/ses-sender.test.ts` | `bun run test`, `bun run job deliver-alerts` |
| MCP tools, agent connections, revocation | [MCP server and agents](integrations/mcp-server-and-agents.md) | `app/mcp/route.ts`, `lib/mcp/server.ts`, `lib/mcp/tools.ts`, `lib/mcp/connection.ts` | `lib/mcp/tools.test.ts`, `lib/mcp/connection.test.ts`; `e2e/mcp.spec.ts` | `bun run test` |
| Styling, themes, tokens, accessibility | [Brand and design system](design/brand-and-design-system.md) | `styles/themes.css`, `components/**` | colocated component tests; `e2e/axe.ts` | `bun run test && bun run lint` |
| Local setup, dev server, secrets wrapper | [Local development](operations/local-development.md) | `scripts/with-keychain.sh`, `lib/db/client.ts` | none | `bun run dev` |
| AWS infrastructure, jobs schedule, deploy | [Infrastructure, jobs and runtime](operations/infrastructure-and-jobs.md) | `infra/modules/athletics/*.tf`, `infra/envs/prod/`, `Dockerfile` | none (Terraform is not a package script) | `bun run build`; never `terraform apply` without owner go-ahead |
| CI, PR gates, reviews | [CI, workflows and PR gates](operations/ci-and-workflow.md) | `.github/workflows/psd-ci.yml` (thin caller of `PSD401/.github`) | n/a | `bun run test && bun run lint && bun run typecheck && bun run build` |
| Test strategy, new test or lint rule | [Test strategy](testing/test-strategy.md) | `vitest.config.ts`, `vitest.setup.ts`, `eslint.config.mjs`, `playwright.config.ts`, `e2e/` | the suite itself | `bun run test`, `bun run test:e2e` |
| Phase scope, decisions, open questions | [Roadmap and decisions](planning/roadmap-and-decisions.md) | `docs/DECISIONS.md`, `docs/QUESTIONS.md`, `docs/SPEC.md` §11 | n/a | n/a |

## Validation commands

Use exactly these package scripts from `package.json`. The first five are the PR gates in `AGENTS.md`:

```bash
bun install          # install dependencies; bun.lock is committed
bun run dev          # next dev, local server on http://localhost:3000
bun run test         # vitest run (CI gate; a zero-test repo fails psd-ci)
bun run lint         # eslint . (includes test-quality rules)
bun run typecheck    # tsc --noEmit
bun run build        # next build (must pass before a PR)
bun run test:e2e     # next build, then playwright test (desktop and 390px, with axe)
bun run db:generate  # drizzle-kit generate: write a new SQL migration after editing lib/db/schema.ts
bun run db:migrate   # bun scripts/db-migrate.ts: apply drizzle/ migrations to DATABASE_URL or RDS settings
bun run db:seed      # bun scripts/seed.ts: load fixtures into the configured database
bun run job <name>   # bun scripts/job.ts: run jobs/<name>.ts, e.g. bun run job deliver-alerts
```

- Always run `bun run test`, the package script. Never run bare `bun test`, which invokes bun's own runner.
- `bun run test:e2e` is not part of psd-ci yet; paste its output into PRs.
- Without `DATABASE_URL` or the RDS settings, the app uses an in-memory PGlite database that migrates and seeds itself on first use. `bun run db:migrate` and `bun run db:seed` exit with an error in that case.
- A PR's evidence bar is tests, lint, typecheck and build all passing, with a failing-then-passing test for bug fixes. UI changes also need a desktop and 390px screenshot.
- Lint blocks committed `.only` and `.skip` tests and assertion-free tests. Do not weaken those rules to get green.

## Non-negotiable constraints

- **Excluded from wiki reading and never quoted:** `fixtures/`, `design/*.dc.html`, `design/assets/photos/` and `vendor/` (see `.openwikiignore`). Do not copy their contents into code, tests, pages or logs.
- **Student and staff privacy:** strip photo location data, hold photos with opted-out jersey numbers, never use face recognition, and never expose student contact, medical or eligibility data, including through MCP. Quote no student, staff contact, medical or eligibility data anywhere. No student records in the repo, fixtures, tests or logs.
- **Permissions on the server, in one module** (`lib/permissions/`), shared by the Studio and the MCP server. Agents never exceed the person who connected them.
- **Every change is audited** (`lib/audit/`) with an undo window, including changes made through an assistant over MCP.
- **Arbiter is the source of truth.** Never write to it, never invent schedule data, and show unknown values as unknown.
- **WCAG 2.1 AA and token-only styling:** no hex colors, font families or px spacing in components when a token covers them.
- **Secrets** never go in the repo or in `.env` files in synced folders: macOS Keychain locally (`scripts/with-keychain.sh`), AWS Secrets Manager in the cloud.
- **Infrastructure:** `infra/` holds Terraform. Never run `terraform apply` locally, and never apply or provision anything without the owner's go-ahead.
- **CI:** `.github/workflows/` holds thin callers of `PSD401/.github` reusable workflows. Never add CI logic there.
- No drag-and-drop page builder and no ParentSquare integration.

## Page map

- Architecture: [current app](architecture/current-app.md), [layers and boundaries](architecture/layers-and-boundaries.md), [planned architecture](architecture/planned-architecture.md)
- Product: [surfaces and routes](product/surfaces-and-routes.md)
<!-- openwiki: broken internal link [domain/schedule-and-games.md] file "domain/schedule-and-games.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Domain: [data model](domain/data-model.md), [photos and albums](domain/photos.md), [roles, permissions and privacy](domain/roles-permissions-privacy.md), [schedule, games and calendar](domain/schedule-and-games.md), [stories, team feed and roster](domain/stories-and-feed.md)
- Workflows: [coach drafts and publishes a story](workflows/coach-publishes-story.md), [public schedule and game-day pages](workflows/public-game-day-pages.md)
<!-- openwiki: broken internal link [integrations/auth-and-sign-in.md] file "integrations/auth-and-sign-in.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Integrations: [authentication and sign-in](integrations/auth-and-sign-in.md), [MCP server and agents](integrations/mcp-server-and-agents.md), [schedule sync and follower alerts](integrations/schedule-sync-and-alerts.md)
- Design: [brand and design system](design/brand-and-design-system.md)
- Operations: [local development](operations/local-development.md), [CI, workflows and PR gates](operations/ci-and-workflow.md), [infrastructure, jobs and runtime](operations/infrastructure-and-jobs.md)
- Testing: [test strategy](testing/test-strategy.md)
- Planning: [roadmap, decisions and open questions](planning/roadmap-and-decisions.md)

## Backlog

- Phase 3 (Arbiter sync) is the largest gap: no sync module, no production caller of `queueGameChange`/`queueFinal` (only tests call them), and no schedule change detection. Update [schedule sync and follower alerts](integrations/schedule-sync-and-alerts.md) and [planned architecture](architecture/planned-architecture.md) when it lands.
- `AGENTS.md` still describes the project as pre-build; update it in the same PR that changes that status.
- `docs/PLAN.md` now exists and records the stack choices (Postgres with Drizzle, PGlite fallback, Better Auth, `jobs/` handlers, the MCP SDK); keep [planned architecture](architecture/planned-architecture.md) aligned with it.
- `fixtures/` and `vendor/` are excluded by `.openwikiignore`; their contents are intentionally undocumented.
