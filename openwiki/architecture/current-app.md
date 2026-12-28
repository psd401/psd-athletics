---
type: "Reference"
title: "Application architecture and module map"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-a033c1c768c326d629fbfd90
    resource: repo://app/api/health/route.test.ts
  - id: openwiki-source-850cd942fe1e04537aa0d1df
    resource: repo://app/layout.tsx
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-013311f0529f2129ff102baf
    resource: repo://app/studio/layout.tsx
  - id: openwiki-source-1705291ca763407f89d25d70
    resource: repo://bun.lock
  - id: openwiki-source-b2b98f6757449fa9689309ea
    resource: repo://docs/KICKOFF.md
  - id: openwiki-source-12402ec30f8dddb4e9651615
    resource: repo://e2e/hub.spec.ts
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-50a18d054b596a7ed0eeffb0
    resource: repo://next.config.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-98d5ddb014a0fd4d678f6f2a
    resource: repo://tsconfig.json
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
  - id: openwiki-source-fa7e60e4d16a0910621fd6db
    resource: repo://vitest.setup.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---


# Application architecture and module map

**Consult this page** before changing `app/`, `lib/`, `components/`, `jobs/`, `scripts/` or the tooling config. The repo is one Next.js 16 App Router application (`psd-athletics`), and it is built: the district hub, the two school sites, the Athletics Studio coach CMS, the MCP endpoint, the alert outbox and the photo media route all exist in code. `AGENTS.md` still says the app is not built yet; that status line is stale, so this page describes what the code contains. Product intent is in [surfaces and routes](../product/surfaces-and-routes.md) and [roadmap and decisions](../planning/roadmap-and-decisions.md).

## Layer map

```mermaid
flowchart LR
  subgraph Routes["app/ routes and route handlers"]
    Hub["/ hub page"]
    School["/ghh and /phs school pages"]
    Studio["/studio pages and actions"]
    RH["/mcp, /media, /api/* handlers"]
  end
  Components["components/ hub, school, athletics, studio"]
  Lib["lib/ domain modules"]
  Schedule["lib/schedule (pure logic)"]
  Data["lib/data queries and lib/db"]
  Perm["lib/permissions can()"]
  Auth["lib/auth Better Auth"]
  Audit["lib/audit recordChange"]
  MCP["lib/mcp serveMcp and tools"]
  Alerts["lib/alerts outbox and senders"]
  Jobs["jobs/ via scripts/job.ts"]
  DB[("Postgres, or in-memory PGlite")]

  Hub --> Components
  School --> Components
  Studio --> Components
  Hub --> Data
  School --> Data
  Hub --> Schedule
  Studio --> Lib
  Studio --> Perm
  Studio --> Auth
  RH --> Auth
  RH --> MCP
  MCP --> Perm
  MCP --> Data
  Lib --> Audit
  Audit --> Perm
  Jobs --> Alerts
  Alerts --> Data
  Data --> DB
```

Pages and handlers call into `lib/`; the read path for public pages goes through `lib/data` and then the pure `lib/schedule` helpers. Permission checks, audit and the database all sit below the Studio and the MCP server, so both surfaces share one set of rules.

## Layers and responsibilities

| Layer | Location | Responsibility |
|---|---|---|
| Root layout | [app/layout.tsx](../../app/layout.tsx), [app/fonts.ts](../../app/fonts.ts) | `<html lang="en">`, metadata title "Peninsula Athletics", global Nexus and school theme CSS, three `next/font/google` families. |
| Pages | `app/page.tsx`, `app/[school]/**`, `app/studio/**`, `app/alerts/**`, `app/families`, `app/connect`, `app/sign-in` | Server Components that load data and compose components. |
| Server actions | `actions.ts` beside pages, e.g. [app/studio/post/actions.ts](../../app/studio/post/actions.ts), `app/studio/photos/actions.ts`, `app/alerts/actions.ts` | Form mutations: check the session through `requireStudio`, delegate to `lib/`, then redirect with a message. |
| Route handlers | `app/mcp/route.ts`, `app/media/[photo]/[size]/route.ts`, `app/api/**`, `app/studio/**/route.ts` | Non-page HTTP: MCP, photo files, health, calendar feeds, exports and uploads. |
| Components | `components/hub`, `components/school`, `components/athletics`, `components/studio` | Presentation with CSS modules and colocated `*.test.tsx` files. Client Components are small islands, such as [studio-nav](../../components/studio/studio-nav.tsx), which reads `usePathname`. |
| Domain and services | `lib/**` | Business logic: schedule, permissions, audit, auth, alerts, photos, MCP tools, Studio operations. |
| Data | `lib/db/` (client, postgres, schema, seed, fixtures), `lib/data/` (db, queries), `drizzle/` | Drizzle schema, connection selection, read queries, committed SQL migrations. |
| Jobs | `jobs/`, `scripts/job.ts` | Scheduled handlers, run by name with `bun run job <name>`. |
| Infra and image | `Dockerfile`, `infra/` (Terraform), `.github/workflows/` | ECS Fargate image, EventBridge schedule, database, mail and SMS, CI callers. |
| Styles | `styles/themes.css`, `styles/css-tokens.ts`, `vendor/nexus/` (not in this checkout) | School palettes and `--ath-*` tokens; raw colors live only in `styles/themes.css`. |

The `@/*` path alias is defined but unused; modules import each other by relative path.

## Route map

| URL | File | What it does |
|---|---|---|
| `/` | [app/page.tsx](../../app/page.tsx) | District hub. Renders per request, loads games, schools, honors and teams, and builds the week, ticker and Fish Bowl band. |
| `/ghh`, `/phs` | `app/[school]/page.tsx` | One school-site template for both schools. Other slugs return `notFound()`. |
| `/ghh/...`, `/phs/...` | `app/[school]/feed`, `game/[id]`, `schedule`, `staff`, `stories/[slug]`, `teams/[sport]`, `photos/[album]/[photo]` | School sub-pages. |
| `/studio/...` | `app/studio/layout.tsx` and pages | Athletics Studio coach CMS: Today, team pages, stories, post, photos, people and roles, activity, assistants. |
| `/alerts`, `/alerts/confirm`, `/alerts/stop`, `/families`, `/connect`, `/sign-in` | matching `page.tsx` files | Alert sign-up, confirmation and stop pages, families, connect and sign-in pages. |
| `POST /mcp` | [app/mcp/route.ts](../../app/mcp/route.ts) | Bearer-token-protected MCP endpoint. `GET` and `DELETE` return 405. |
| `/media/[photo]/[size]` | [app/media/[photo]/[size]/route.ts](../../app/media/[photo]/[size]/route.ts) | Photo files by size. |
| `/api/health` | [app/api/health/route.ts](../../app/api/health/route.ts) | Shallow load-balancer health check. |
| `/api/calendar/[feed]`, `/api/games/[id]/ics` | matching `route.ts` files | Calendar and ICS feeds. |

The school routes are static for the two known slugs. `app/[school]/page.tsx` sets `dynamicParams = false` and `generateStaticParams` returns `ghh` and `phs`. The product's planned route list in `AGENTS.md` is no longer the source of truth; the file tree above is.

## Request flow: the hub

1. `app/page.tsx` calls `connection()` first, so Live, Tonight and Final states are computed for each request.
2. `appDb()` in [lib/data/db.ts](../../lib/data/db.ts) returns the shared database. The first call seeds the fixtures and, when local dev sign-in is on, the made-up Studio people.
3. `lib/data/queries.ts` reads games, schools, honors and teams and returns plain objects that are safe to pass to Client Components.
4. The `lib/schedule/*` helpers derive the marquee game, the seven-day grouping, the ticker and the Fish Bowl band. They receive `now` as an argument and never read the database or the clock.
5. `components/hub` and `components/athletics` render the result. The school pages follow the same pattern, with `connection()` and the school's own data.

## Data access and state

- **Connection selection.** `getDb()` in [lib/db/client.ts](../../lib/db/client.ts) caches one promise per process on `globalThis`. `postgresTarget()` in [lib/db/postgres.ts](../../lib/db/postgres.ts) chooses Postgres when `DATABASE_URL` is set, or when `DATABASE_HOST`, `DATABASE_NAME` and `DATABASE_SECRET_ARN` are set for RDS. Otherwise it creates an in-memory PGlite, applies every migration in `drizzle/`, and runs the fixture seed once. The RDS password is read from Secrets Manager and cached for 60 seconds.
- **Schema and migrations.** [lib/db/schema.ts](../../lib/db/schema.ts) is the Drizzle model. `bun run db:generate` writes a new migration. Committed migrations (`drizzle/0000` to `0002`, listed in `drizzle/meta/_journal.json`) are never edited. Postgres targets get migrations from `bun run db:migrate`; the in-memory database migrates itself.
- **Dev people.** Made-up Studio accounts are seeded only when `devSignInEnabled()` is true.
- **Pure domain logic.** [lib/schedule/games.ts](../../lib/schedule/games.ts) states that nothing in the schedule module reads the database or the clock; callers pass `now`.

## Domain modules (lib/)

| Module | Responsibility |
|---|---|
| `lib/schedule/` | Pure game, school, team, board, gameday, ICS and calendar-link logic, plus Pacific time helpers. |
| `lib/data/` | Read queries and the shared database accessor, used by pages, Studio and MCP. |
| `lib/db/` | Drizzle client, Postgres target selection, schema, fixture seeding. |
| `lib/permissions/` | The one `can()` decision function and `loadActor()`. Used by the Studio and the MCP server. |
| `lib/studio/` | Studio operations (context, people, stories, team content, activity) and the `ValidationError` and `PermissionError` types. |
| `lib/audit/` | Change records with before and after snapshots, and undo. |
| `lib/auth/` | Better Auth server setup, dev sign-in, the district-domain rule, sign-in redirects and the OAuth flow. |
| `lib/mcp/` | MCP server, tool implementations and connection resolution. |
| `lib/alerts/` | Follower contacts, outbox queueing and delivery, email (SES) and SMS (End User Messaging) senders. |
| `lib/photos/`, `lib/feed/`, `lib/families/`, `lib/schools/`, `lib/config/`, `lib/security/` | Photo ingest, storage and albums; team feed posts; family steps; school content; site URL; security helpers. |

## Permissions, audit and auth

- **Permissions.** `can(actor, action, scope)` in [lib/permissions/index.ts](../../lib/permissions/index.ts) is the only decision function. Scope is a school and, for team actions, a team. A district AD can do everything. School ADs and secretaries are school-scoped, and secretaries are limited to school albums. Head coaches, assistant coaches and photographers are team-scoped. Assistants gain publishing only when the head coach allows it. `social.share` is district-AD only. An agent acting for a person carries the person's grants unchanged.
- **Audit.** `recordChange` in [lib/audit/index.ts](../../lib/audit/index.ts) stores a verb, the object, and before and after snapshots. `undoChange` restores the before snapshot inside `UNDO_MINUTES`, which is 30. Audited object types include stories, roster entries, documents, albums, photos and feed posts.
- **Sign-in.** [lib/auth/server.ts](../../lib/auth/server.ts) builds Better Auth on the Drizzle schema. Google is enabled only when the OAuth client ID and secret are set. Sign-up is disabled, and the district domain is checked in three places: the Google `hd` claim, a `validateUserInfo` hook, and a session-creation hook.
- **Dev sign-in.** Password sign-in exists only when `ATHLETICS_DEV_SIGN_IN=1`, with no `DATABASE_URL` or `DATABASE_HOST`, and a localhost base URL ([lib/auth/dev.ts](../../lib/auth/dev.ts)).

## Studio

[app/studio/layout.tsx](../../app/studio/layout.tsx) calls `requireStudio()` for every Studio page. `requireStudio` in [lib/studio/context.ts](../../lib/studio/context.ts) redirects signed-out visitors to `/sign-in`, loads the actor and returns a `can()` helper. The sidebar items are derived from that helper, so a person only sees pages they can use. Mutations are server actions in `actions.ts` files. Each one calls `requireStudio`, delegates to a `lib/` module, turns `ValidationError` and `PermissionError` into a redirect message, and revalidates the public school layout.

## MCP endpoint

[app/mcp/route.ts](../../app/mcp/route.ts) wraps `serveMcp` with `requireMcpAuth`, which checks the bearer token's signature, issuer, audience and expiry. The audience is `${baseUrl()}/mcp`. [lib/mcp/server.ts](../../lib/mcp/server.ts) is stateless and registers seven tools. Each tool runs as the connected person, using `loadActor` and the shared permission rules.

## Alerts and scheduled jobs

- **Queueing.** `queueGameChange` and `queueFinal` in [lib/alerts/outbox.ts](../../lib/alerts/outbox.ts) insert one `alert_message` row per verified, not-stopped follower who opted in to that kind of message. A repeat with the same body is skipped, so a change is not sent twice to the same follower.
- **Delivery.** `deliverOutbox` sends up to 200 queued messages per run. Between 21:00 and 07:00 Pacific it holds everything except messages about games on today's date. A message whose follower has stopped is marked failed. A `OptedOutError` from the provider also stops the follower. Email carries a signed stop link; texts carry "Reply STOP to end."
- **Senders.** `appSenders()` in [lib/alerts/sender.ts](../../lib/alerts/sender.ts) uses logging senders when dev sign-in is on, which send nothing and mask contacts. Email uses SES when `ALERTS_EMAIL=ses` and `ALERTS_EMAIL_FROM` are set. Texts use End User Messaging only when `ALERTS_SMS=eum` and `SMS_POOL_ARN` are set. When a channel has no sender, its messages stay queued.
- **Job runner.** [scripts/job.ts](../../scripts/job.ts) loads `jobs/<name>.ts` and prints its JSON result. [jobs/deliver-alerts.ts](../../jobs/deliver-alerts.ts) drains the outbox. In AWS, [infra/modules/athletics/jobs.tf](../../infra/modules/athletics/jobs.tf) runs the same image on ECS Fargate through EventBridge Scheduler with `bun run job deliver-alerts`.

## Styles and tokens

[app/layout.tsx](../../app/layout.tsx) imports the Nexus token CSS and then [styles/themes.css](../../styles/themes.css). The Studio layout also imports Nexus CSS. Fonts come from [app/fonts.ts](../../app/fonts.ts) as CSS variables. The school palettes and the `--ath-*` tokens live in `styles/themes.css`, which is the only place raw colors are defined. Components use the semantic tokens. The school theme is selected with `data-school` (`hub`, `ghh`, `phs`) on the page, and the Studio uses `data-theme="nexus"`.

## Configuration

| File | Settings that matter |
|---|---|
| [next.config.ts](../../next.config.ts) | `reactStrictMode: true`; `@electric-sql/pglite` is a server-external package; `images: { unoptimized: true }`. |
| [tsconfig.json](../../tsconfig.json) | `strict`, `noUncheckedIndexedAccess`, `isolatedModules`; `@/*` alias to the repo root; `node_modules`, `design` and `vendor` excluded. |
| [eslint.config.mjs](../../eslint.config.mjs) | `eslint-config-next` core-web-vitals and TypeScript; global ignores for build output, `design/` and `vendor/`; Vitest test-quality rules for `*.test.ts(x)` and `e2e/**/*.spec.ts`. |
| [vitest.config.ts](../../vitest.config.ts) | React plugin, jsdom, `globals: true`, `vitest.setup.ts` loading the jest-dom matchers, tests matched by `**/*.test.{ts,tsx}`. |
| [playwright.config.ts](../../playwright.config.ts) | Specs in `e2e/`; desktop 1440x900 and phone 390x844 Chromium projects; a production build served on port 3210 with `ATHLETICS_NOW` pinned and dev sign-in on. |
| [Dockerfile](../../Dockerfile) | Node 24 base with Bun; `bun run build`; the runtime image copies `lib`, `jobs`, `scripts`, `drizzle` and `fixtures`, adds the RDS CA bundle, runs as `node`, and starts with `bun run start`. |

## Tests

Tests sit beside the code they cover, for example `lib/permissions/permissions.test.ts`, `lib/audit/audit.test.ts`, `lib/mcp/server.test.ts`, `app/api/health/route.test.ts` and `components/hub/hub-week.test.tsx`. Playwright smoke and accessibility specs live in `e2e/`. `AGENTS.md` says `bun run test:e2e` is not yet part of `psd-ci`.

## Validation commands

| Check | Command | When |
|---|---|---|
| Dev server | `bun run dev` | local work |
| Unit tests | `bun run test` (focused: `bun run test <file>`) | any change to behavior |
| Lint | `bun run lint` | any change; includes the test-quality rules |
| Types | `bun run typecheck` | any TypeScript change |
| Production build | `bun run build` | before a PR; must pass |
| End-to-end | `bun run test:e2e` | UI or route changes; output goes in the PR |

Always run tests with `bun run test`, which runs `vitest run`. Do not run bare `bun test`: that invokes Bun's own runner, which ignores this Vitest and Testing Library setup.

## Known gaps and cautions

- **`vendor/` and `fixtures/` are not in this checkout.** [.openwikiignore](../../.openwikiignore) excludes both from wiki reading. The code still depends on them: [app/layout.tsx](../../app/layout.tsx) imports `vendor/nexus/tokens.css`, and [lib/db/fixtures.ts](../../lib/db/fixtures.ts) imports the seed JSON. Without them the build and the in-memory seed cannot resolve those imports.
- **Starter Counter removed.** The template's `components/counter.tsx` and its test are no longer in the repo, and no current file references `Counter`. The Kickoff plan asked for that replacement ([docs/KICKOFF.md](../../docs/KICKOFF.md)).
- **`AGENTS.md` status and map are stale.** Its "not built" status and its planned-routes map describe an earlier state. Use the route and module tables above.
- **CI internals are external.** `psd-ci` is a reusable workflow in `PSD401/.github`; this repo calls it and does not contain its logic.

## Change guidance

- **New public page or Studio page:** add `page.tsx` under the matching `app/` segment. Keep it a Server Component, and read data through `lib/data` or a domain module. Add Studio pages to the nav list in `app/studio/layout.tsx`.
- **New Studio action:** add the action to the `Action` union and the grant tables in `lib/permissions/index.ts`, check it with `can()`, and record changes with `recordChange`.
- **Schema change:** edit `lib/db/schema.ts`, run `bun run db:generate`, and commit the new migration. Never edit a committed migration.
- **New scheduled job:** add `jobs/<name>.ts`, run it with `bun run job <name>`, and add the schedule in `infra/` through Terraform. Never apply Terraform locally.
- **Colors and type:** add raw values only in `styles/themes.css` and reference the `--ath-*` tokens from components.
