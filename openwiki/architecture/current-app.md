---
type: "Reference"
title: "Current app structure"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-b082b708c6c152aa318266f6
    resource: repo://app/api/calendar/%5Bfeed%5D/route.ts
  - id: openwiki-source-1890952d1139cdf6bd83a282
    resource: repo://app/api/games/%5Bid%5D/ics/route.ts
  - id: openwiki-source-a033c1c768c326d629fbfd90
    resource: repo://app/api/health/route.test.ts
  - id: openwiki-source-cb8dbb28d49f672186ae4f68
    resource: repo://app/api/health/route.ts
  - id: openwiki-source-14f1f587e9a4a4284e31d1ee
    resource: repo://app/fonts.ts
  - id: openwiki-source-850cd942fe1e04537aa0d1df
    resource: repo://app/layout.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-f5fbab601cec7b26babc0562
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.test.ts
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-013311f0529f2129ff102baf
    resource: repo://app/studio/layout.tsx
  - id: openwiki-source-0ee668164e1af8815fb3d3ea
    resource: repo://components/athletics/score-ticker.tsx
  - id: openwiki-source-123f5f94ceb82ccaef2df024
    resource: repo://components/studio/studio-nav.tsx
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
  - id: openwiki-source-b2b98f6757449fa9689309ea
    resource: repo://docs/KICKOFF.md
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-eab35248871987d603d536f5
    resource: repo://lib/auth/dev.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-56bfd247a389cd772a22dc99
    resource: repo://lib/db/client.ts
  - id: openwiki-source-bf759e5fd850d1e61da29c3b
    resource: repo://lib/mcp/server.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-eba5cebb576e20e03fda59de
    resource: repo://lib/photos/albums.ts
  - id: openwiki-source-7efb155c893579e9246e53d8
    resource: repo://lib/schools/content.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
  - id: openwiki-source-50a18d054b596a7ed0eeffb0
    resource: repo://next.config.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
  - id: openwiki-source-98d5ddb014a0fd4d678f6f2a
    resource: repo://tsconfig.json
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
  - id: openwiki-source-fa7e60e4d16a0910621fd6db
    resource: repo://vitest.setup.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---


# Current app structure

**Consult this page** before changing `app/`, `components/`, `lib/`, `jobs/`, `scripts/` or the tooling config. The repository is no longer the bare `template-nextjs-app` starter. It holds a working Next.js 16 App Router application for the Peninsula School District athletics platform, with a database layer, auth, a Studio CMS, an MCP endpoint and photo serving. Some product behavior is still in progress, so check [planned architecture](planned-architecture.md) for what is intended but not yet built, and [surfaces and routes](../product/surfaces-and-routes.md) for what each surface is meant to do.

## Template leftovers

The starter scaffolding is gone. `components/counter.tsx` and its test no longer exist, and `app/page.tsx` is now the public hub rather than a placeholder. Nothing in `app/`, `components/` or `lib/` refers to a `Counter`. What remains from the template is tooling: the Vitest, ESLint, TypeScript and Next configuration files, which are now customized for the product. Treat any reference to a Counter or to a starter home page in older notes as historical. The kickoff step that asked for the replacement is recorded in [roadmap and decisions](../planning/roadmap-and-decisions.md#kickoff-sequence-docskickoffmd).

## Route surfaces under app/

There are no route groups (`(name)` folders). Each top-level segment is a distinct surface, and they are kept apart by path rather than by layout grouping:

- **Public hub at `/`.** `app/page.tsx` (`HubPage`) is an async Server Component. It calls `connection()` so its live and tonight states are computed per request, loads games, schools, honors and teams through `appDb()` and `lib/data/queries`, and then composes the `components/hub` sections. It throws if the two schools are missing from the database.
- **School sites at `/[school]`.** `app/[school]/page.tsx` (`SchoolPage`) is one template for both schools. `generateStaticParams` returns only `ghh` and `phs`, and `dynamicParams = false` makes any other slug a 404. Per-school copy, links and imagery come from `lib/schools/content.ts`. The nested `feed`, `game/[id]`, `photos`, `schedule`, `staff`, `stories` and `teams` segments all sit under this slug.
- **Studio CMS at `/studio`.** `app/studio/layout.tsx` (`StudioLayout`) is the gate for every Studio page. It calls `requireStudio()` from `lib/studio/context.ts`, which redirects signed-out visitors to `/sign-in`. It then builds the navigation from `ctx.can(...)` checks, so menu items appear only for actions the person may take. A server action handles sign-out. Studio pages use server actions (`actions.ts` files) for mutations, plus a few route handlers for uploads, exports and post submission.
- **Route handlers under `/api`.** `api/health` answers a shallow liveness check without touching the database. `api/calendar/[feed]` serves school `.ics` feeds, accepting only `ghh.ics` and `phs.ics` and returning 404 for anything else. `api/games/[id]/ics` serves a single game's calendar file.
- **MCP endpoint at `/mcp`.** `app/mcp/route.ts` is the only POST entry point. It wraps the handler in `requireMcpAuth` with the MCP resource URL and then calls `lib/mcp/server.ts`. The GET and DELETE methods return 405, because the server is stateless.
- **Photo serving at `/media/[photo]/[size]`.** `app/media/[photo]/[size]/route.ts` is the only route that returns photo files. Its access rules are described under [Photo serving](#photo-serving) below.
- **Other top-level pages.** `/sign-in`, `/connect`, `/families` and `/alerts` (with its `confirm` and `stop` subpages and `actions.ts`) are the sign-in, connection, family and alert-signup surfaces. Their behavior is covered in [integrations](../integrations/schedule-sync-and-alerts.md) and the product pages, not here.

The root layout (`app/layout.tsx`, `RootLayout`) applies to all of these. It sets `lang="en"`, attaches the three font CSS variables from `app/fonts.ts` (Big Shoulders, Barlow and Barlow Condensed, loaded through `next/font/google`), imports the vendored `vendor/nexus/tokens.css` and the repo-owned `styles/themes.css`, and sets the metadata title to "Peninsula Athletics". The Studio layout, the sign-in page and the connect page also import the vendored Nexus bundle, so Nexus styles reach only those surfaces.

```mermaid
flowchart LR
  V1["Visitor at root"] --> Hub["Hub page app/page.tsx"]
  V2["Visitor at ghh or phs"] --> School["School page app/[school]/page.tsx"]
  V3["Coach in browser"] --> Studio["Studio layout app/studio/layout.tsx"]
  V4["AI agent over MCP"] --> Mcp["MCP route app/mcp/route.ts"]
  V5["Browser requesting a photo"] --> Media["Media route app/media/photo/size"]
  Hub --> Data["appDb in lib/data/db.ts"]
  School --> Data
  Studio --> Perm["can in lib/permissions"]
  Studio --> Data
  Mcp --> Perm
  Media --> Perm
  Media --> Photos["photoStorage in lib/photos"]
  Data --> Pg["Postgres or in-memory PGlite"]
```

Caption: how the main surfaces reach the shared permission module and the database. The hub and school pages read public data only, while the Studio, MCP and media routes check permissions.

## Photo serving

`app/media/[photo]/[size]/route.ts` is the single path for photo bytes. It accepts only the sizes `thumb`, `card` and `full`, so the private `original` copy is unreachable through HTTP. It looks the photo up with `photoForServing`, which marks a photo public only when its album is published and the photo has no hidden or held reason. Public photos are returned with `Cache-Control: public, max-age=300`. Anything else requires a session and a `photo.upload` or `content.takedown` grant for the photo's school and team, and otherwise returns 404 with `no-store`. Files come from the `photoStorage()` interface, which is a local folder today and is meant to be swapped for S3 later.

## Shared components

`components/` is grouped by surface, and each group has colocated `*.test.tsx` files:

- `components/athletics/` holds widgets shared by the public sites, such as the score ticker, tabs, status tags, game actions and icons.
- `components/hub/` holds the hub header, hero, week view and section bands.
- `components/school/` holds the school template: hero, sections, Seahawks-specific sections, week board, schedule, teams tabs and menu, stories, my-teams, quick links, countdown, album grid and phone tab bar.
- `components/studio/` holds the Studio shell pieces: navigation, shared UI primitives, consent buttons and the trust footer.

Thirteen of these files declare `"use client"`, which is how event handlers and local state reach the browser. Everything else is a Server Component by default, which matches the repo convention in [AGENTS.md](../operations/ci-and-workflow.md#anti-patterns-that-fail-review).

## lib domain modules

`lib/` holds all the logic that routes and jobs call. Its modules are organized by domain, not by route:

- **Data access.** `lib/data/db.ts` exports `appDb()`, the one accessor that pages and handlers use. `lib/data/queries.ts` holds the read queries that pages call. `lib/db/client.ts` holds the driver setup, `lib/db/schema.ts` the Drizzle schema, and `lib/db/postgres.ts`, `seed.ts` and `fixtures.ts` the connection target and seeding helpers.
- **Auth.** `lib/auth/server.ts` configures Better Auth. Google sign-in is enabled only when its client ID and secret are present, and it is restricted to `psd401.net`: Better Auth checks the `hd` claim, and `validateUserInfo` checks the verified email domain again on each Google sign-in. Sign-up is disabled, and the password path exists only for local development through `lib/auth/dev.ts`. The domain rule itself is in `lib/auth/domain.ts`.
- **Permissions.** `lib/permissions/index.ts` defines the roles, the `Action` list and `can()`. The Studio, the photo route and the MCP server all call it, and an MCP agent carries only the grants of the person who connected it.
- **Studio.** `lib/studio/` holds the request context (`context.ts`), error types, and the team, story, people and activity logic that the Studio actions use.
- **Photos.** `lib/photos/` handles ingest with `sharp` (`ingest.ts`), the storage interface with local and S3 backends (`storage.ts`, `s3-storage.ts`), and albums and serving rules (`albums.ts`).
- **Schedule.** `lib/schedule/` holds the game model and state logic (`games.ts`), Pacific time helpers (`time.ts`), filters, board and week builders, and the `.ics` generator (`ics.ts`).
- **Alerts.** `lib/alerts/` holds the outbox (`outbox.ts`), the senders (`sender.ts`, `ses-sender.ts`, `eum-sender.ts`), and follower handling with confirmation codes and signed stop links (`follow.ts`, `contact.ts`).
- **MCP.** `lib/mcp/` holds the MCP server (`server.ts`), its tools (`tools.ts`) and the connection resolution (`connection.ts`).
- **Other.** `lib/audit/` records changes, `lib/security/url.ts` admits only absolute `https` links supplied by coaches, `lib/config/site.ts` exports `SITE_URL`, and `lib/feed/`, `lib/families/` and `lib/schools/` hold the feed, family-step and school-content helpers.

Most of these modules have colocated tests, including `lib/permissions/permissions.test.ts`, the permission contract.

## Data access and the database lifecycle

`appDb()` is the only way pages and handlers get a database. Its behavior depends on the environment:

- When `postgresTarget()` finds a `DATABASE_URL` or the RDS settings, `getDb` returns a Drizzle connection to Postgres. Migrations are not applied at request time; `bun run db:migrate` applies them at deploy.
- When neither is set, `getDb` creates an in-memory PGlite, applies every migration from `drizzle/`, and seeds it from `fixtures/` once per process. The handle is cached on `globalThis`, so dev servers and tests share one database.
- In that in-memory mode only, `appDb` also seeds made-up Studio people when `devSignInEnabled()` is true, which requires `ATHLETICS_DEV_SIGN_IN=1`, no database settings and a localhost base URL.

Migrations are committed under `drizzle/`. `lib/db/schema.ts` says to add a new migration rather than edit a committed one.

## Jobs and scripts

- `jobs/deliver-alerts.ts` drains the alert outbox. It calls `deliverOutbox(appDb(), appSenders(), now)`. `deliverOutbox` sends only messages with status `queued`, marks each one sent or failed, and holds non-same-day messages during Pacific quiet hours. The job is therefore safe to re-run. The file header says AWS runs it on a schedule from `infra/`, but a search of `infra/` for the job name found no reference, so the schedule definition is not in this repo.
- `scripts/job.ts` is the runner. `bun run job <name>` accepts only names matching `^[a-z0-9-]+$`, imports `jobs/<name>.ts`, calls its default export and prints the JSON result.
- `scripts/db-migrate.ts` refuses to run without a configured database, since without one the app migrates its own in-memory copy. `scripts/seed.ts` loads fixtures into a configured database. `scripts/with-keychain.sh` wraps local commands so secrets come from the macOS Keychain.

## Configuration

- **Scripts** (`package.json`): `dev` (`next dev`), `build` (`next build`), `start` (`next start`), `lint` (`eslint .`), `typecheck` (`tsc --noEmit`), `test` (`vitest run`), `test:watch` (`vitest`), plus `db:generate`, `db:migrate`, `db:seed`, `job` and `test:e2e`, which runs `next build` and then Playwright. The stack is Next.js `^16.4.6` with React `^19.3.1`, the Drizzle ORM with PGlite and `pg`, Better Auth, the MCP SDK, the AWS SDK clients and `sharp`. Bun is the package manager, and `bun.lock` is committed.
- **Next** (`next.config.ts`): `reactStrictMode: true`. `@electric-sql/pglite` is listed in `serverExternalPackages` so its WebAssembly and data files are not bundled. `images.unoptimized` is `true`, because `public/` images are pre-sized and on-the-fly optimization is deferred.
- **TypeScript** (`tsconfig.json`): `strict` with `noUncheckedIndexedAccess`, `isolatedModules`, the Next plugin, and a `@/*` path alias to the repo root. No source file uses the alias; imports are relative. `node_modules`, `design` and `vendor` are excluded from type checking.
- **Vitest** (`vitest.config.ts`): React plugin, `jsdom` environment, `globals: true`, setup file `vitest.setup.ts`, which loads the `@testing-library/jest-dom/vitest` matchers, and discovery limited to `**/*.test.{ts,tsx}`.
- **ESLint** (`eslint.config.mjs`): `eslint-config-next` core-web-vitals and TypeScript configs. It ignores `.next`, `out`, `node_modules`, `next-env.d.ts`, `coverage`, `design` and `vendor`. For `**/*.test.{ts,tsx}` and `e2e/**/*.spec.ts` it sets `vitest/expect-expect`, `vitest/no-focused-tests` and `vitest/no-disabled-tests` to error.
- **Container** (`Dockerfile`): built on `node:24` with Bun copied in. The runtime image installs production dependencies, copies `lib`, `drizzle`, `fixtures`, `jobs`, `scripts` and `public`, and runs `bun run start` as the non-root `node` user. The RDS CA bundle is fetched into the image so Postgres TLS is verified.
- `design/` and `vendor/` are reference and third-party material. The only app imports from `vendor/` are the Nexus CSS files. Nothing imports from `design/`; see [brand and design system](../design/brand-and-design-system.md).

## Tests in place

Tests are colocated with the code they cover and use Vitest with Testing Library, in jsdom for components and `@vitest-environment node` for route handlers. The route handler tests are representative. `app/api/health/route.test.ts` checks the health response and its `no-store` header, and `app/media/[photo]/[size]/route.test.ts` checks that published public sizes are cached for 300 seconds, that drafts and the `original` size are refused to signed-out visitors, and that unknown or path-like inputs return 404. Other tests cover the permission rules, the alert outbox and senders, the MCP tools, the schedule logic and the photo ingest. The Playwright suite in `e2e/` covers the public sites, the Studio and the MCP endpoint, and is not part of `psd-ci` yet.

Two repo rules protect the test suite. `psd-ci` fails a repository that has zero tests, so at least one behavior-asserting test must always exist. Lint blocks `.only`, `.skip` and assertion-free tests in `*.test.ts(x)` files. The reusable workflow that enforces the first rule lives in `PSD401/.github`, and this repo only calls it from `.github/workflows/psd-ci.yml`.

## Validation commands

Use the commands from `AGENTS.md`:

| Check | Command | When |
|---|---|---|
| Dev server | `bun run dev` | local work |
| Unit tests | `bun run test` (focused: `bun run test <path>`) | any change with logic |
| Lint | `bun run lint` | any change; includes the test-quality rules |
| Types | `bun run typecheck` | any TypeScript change |
| Production build | `bun run build` | before a PR; must pass |
| End-to-end | `bun run test:e2e` | UI or route changes; not yet part of `psd-ci` |

Always run tests with `bun run test`, which runs `vitest run`. Do not run bare `bun test`, because it invokes Bun's own runner and skips this Vitest, jsdom and Testing Library setup.

## Change guidance

- Keep pages and handlers thin. Read data through `appDb()` and the `lib/data` queries, and put decisions in the matching `lib/` module.
- Put every new access rule in `lib/permissions`, and call `can()` from the Studio, the media route and the MCP tools. Do not check roles inline.
- Keep photo bytes behind `app/media`. Do not add another route that serves files from `photoStorage()`.
- Add a Client Component only when state, effects or event handlers are needed. Fetch data in Server Components.
- Replace a removed piece with a behavior-asserting test in the same change. Removing the last test would fail `psd-ci`.
- Add a new database table by editing `lib/db/schema.ts` and running `bun run db:generate`. Never edit a committed migration in `drizzle/`.
