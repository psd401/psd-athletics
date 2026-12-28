---
type: architecture
title: Request, data access and runtime paths
description: How a request becomes data in the athletics app. Covers page and route-handler entry, appDb selection between Postgres and a per-process in-memory PGlite, fixture seeding, actor loading, the Pacific time clock, and the deliver-alerts job entrypoint.
tags: [runtime, data-access, drizzle, postgres, pglite, studio, jobs, time]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-013311f0529f2129ff102baf
    resource: repo://app/studio/layout.tsx
  - id: openwiki-source-06a3c4897a2326cebf573a9e
    resource: repo://app/studio/post/actions.ts
  - id: openwiki-source-2c8d24606babe0b3d484dc73
    resource: repo://infra/modules/athletics/jobs.tf
  - id: openwiki-source-862443b88cee5adeb9e4ba55
    resource: repo://infra/README.md
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-294e059501f7606f1b01b9a2
    resource: repo://lib/alerts/sender.ts
  - id: openwiki-source-eab35248871987d603d536f5
    resource: repo://lib/auth/dev.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-859bdb44208ce88fbb63e426
    resource: repo://lib/data/queries.ts
  - id: openwiki-source-56bfd247a389cd772a22dc99
    resource: repo://lib/db/client.ts
  - id: openwiki-source-32cde4d88fda5c394f57c884
    resource: repo://lib/db/postgres.test.ts
  - id: openwiki-source-c7273c5ff7734e8de0347b34
    resource: repo://lib/db/postgres.ts
  - id: openwiki-source-9658c9ea36c8ead2548abd02
    resource: repo://lib/db/seed.test.ts
  - id: openwiki-source-ff09854afea75be996e259f2
    resource: repo://lib/db/seed.ts
  - id: openwiki-source-595e6ce758179fbd4489df4a
    resource: repo://lib/feed/posts.ts
  - id: openwiki-source-bf759e5fd850d1e61da29c3b
    resource: repo://lib/mcp/server.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-1fc63686c46e38badc1e2eeb
    resource: repo://lib/schedule/time.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
  - id: openwiki-source-5e753d9d77984cb67aae1517
    resource: repo://playwright.config.ts
  - id: openwiki-source-e9c8726a858e5a9789f6d82d
    resource: repo://scripts/db-migrate.ts
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
  - id: openwiki-source-919c449abaee368e1ca5c9bf
    resource: repo://scripts/seed.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Request, data access and runtime paths

This page traces how work reaches the database. It covers the three entry paths (a public page, the MCP route, and a Studio server action), the one function they share for a database handle, the fallback from Postgres to an in-memory database, and the scheduled job that drains the alert outbox. For the layers and module map, read [Application architecture and module map](current-app.md). For the tables, read [Data model](../domain/data-model.md).

## The database handle: `appDb`

Every entry point gets its database from `appDb()` in `lib/data/db.ts`. It calls `getDb` with a prepare step:

- The prepare step runs `seedFromFixtures` against the database.
<!-- openwiki: broken internal link [#local-development-sign-in] heading anchor "local-development-sign-in" does not exist in /openwiki/architecture/runtime-and-data-access.md. Fix the href or restore the target, then delete this comment. -->
- If `devSignInEnabled()` is true, it also seeds the local development people (see [Local sign-in](#local-development-sign-in)).

`getDb` in `lib/db/client.ts` owns the choice of driver. It stores one promise per process on `globalThis` (`__athleticsDb`), so the driver is created once and reused by every request in that process.

```mermaid
flowchart TD
  A["appDb called"] --> B{"postgresTarget returns a target?"}
  B -- "yes: DATABASE_URL or full RDS settings" --> C["node-postgres pool, max 10"]
  B -- "no" --> D["new PGlite per process"]
  D --> E["migrate from drizzle folder"]
  E --> F["seedFromFixtures if no schools"]
  F --> G["seed dev people if dev sign-in is on"]
```

Caption: the database selection in `getDb`. The Postgres branch runs no migration and no seed in the app process.

### Postgres when a target is configured

`postgresTarget` in `lib/db/postgres.ts` returns a target in two cases. The first is `DATABASE_URL`. The second is the full set `DATABASE_HOST`, `DATABASE_NAME` and `DATABASE_SECRET_ARN`, which points at the RDS instance. On RDS the password is not stored in config. `poolConfig` reads it from Secrets Manager through a credential cache with a 60-second TTL, so rotated passwords are picked up by new connections. The connection uses the RDS CA bundle with `rejectUnauthorized: true`.

Two consequences follow from the code:

- Nothing is migrated or seeded when the app connects. Migrations are a separate step: `bun run db:migrate` (`scripts/db-migrate.ts`) applies the `drizzle/` folder to the configured database, and the infrastructure runs it as a one-off task at deploy. Fixtures are loaded only by the separate `bun run db:seed` command (`scripts/seed.ts`), which is a no-op when the database already has schools.
- The dev sign-in people are never seeded on this path, because `devSignInEnabled()` is false when `DATABASE_URL` or `DATABASE_HOST` is set.

If `DATABASE_HOST` is set without the name or the secret ARN, `postgresTarget` returns `null`. `getDb` then falls through to the in-memory database rather than failing. `lib/db/postgres.test.ts` asserts that partial configuration yields no target. A deployment with a partial RDS configuration would therefore run on an empty in-memory database without an error at startup.

### The in-memory fallback

With no database target, `createMemoryDb` creates a new `PGlite`, applies every migration in `drizzle/` (resolved from `process.cwd()`), and returns it. `appDb`'s prepare step then seeds it once per process. Each process has its own database. Nothing written in one process is visible in another, so a `bun run job` invocation without `DATABASE_URL` starts from the fixture seed and sees none of a running server's rows.

The fixture seed is loaded from the `fixtures/` folder through `lib/db/fixtures.ts`. The contents of those fixtures are not documented on this page.

`seedFromFixtures` in `lib/db/seed.ts` is idempotent at the table level. It returns without writing if the `school` table already has rows. Otherwise, in one transaction, it:

- inserts the schools, their contacts, and a home venue for each school;
- creates the three seasons for the school year that contains the snapshot date, and a varsity team for each sport a school lists in that season;
- inserts the snapshot's games with `source` set to `fixture`, mapping finals to recorded scores and games with an "in progress" note to `live`;
- inserts the honors.

It does not write ticket links, stream links or away venues, because the fixtures do not contain them. The UI shows those as unavailable.

### Local sign-in

`devSignInEnabled()` in `lib/auth/dev.ts` requires `ATHLETICS_DEV_SIGN_IN=1`, neither `DATABASE_URL` nor `DATABASE_HOST` set, and a `BETTER_AUTH_URL` whose host is `localhost` or `127.0.0.1`. When it is on, `appDb` also seeds made-up Studio people with a fixed development password. Those people exist only in the in-memory database and in the end-to-end runs. The same switch makes the alert senders log messages instead of sending them (see [Schedule sync and alerts](../integrations/schedule-sync-and-alerts.md)).

## Public pages

The school home page is `app/[school]/page.tsx`. Its route is static for the two schools in `generateStaticParams`, and `dynamicParams` is `false`, so any other slug is a 404 before any data is read.

On each request the page:

1. Looks up the school's content in `lib/schools/content`, and returns `notFound()` if the slug has no content.
2. Calls `connection()` from `next/server`. The comment in the page says this is needed because the live, tonight and countdown views depend on the time of the request. It marks the route dynamic.
3. Reads the clock with `currentTime()` and the Pacific calendar day with `pacificDate()`.
4. Gets the database with `appDb()`.
5. Reads the schools, then the games, honors, teams and published stories (`listSchools`, `listGames`, `listHonors`, `listTeams` and `listPublishedStories`), and keeps the games of this school.
6. Passes the rows to pure helpers in `lib/schedule` (for game state, the marquee game, the week grouping and streaks) and renders the result.

The query layer in `lib/data/queries.ts` is server-only. It returns plain objects that are safe to pass to Client Components. Some behavior is set here and not in the page:

- `listSchools` returns the athletics office names and roles only. Email and phone stay in the database.
- `getGame` rejects an id that is not in UUID form before it queries.
- `getTeamContent` returns only published stories, albums, coach notes and sponsors. Roster entries carry directory fields only, and only when they are published.

The page labels its week as synced from the Arbiter feed when every game in the week has `source` set to `arbiter`, and as the fall schedule snapshot otherwise.

```mermaid
sequenceDiagram
  participant Browser
  participant Page as School page
  participant Db as appDb
  participant Get as getDb
  participant Mem as PGlite in memory
  participant Pg as Postgres pool
  participant Q as Query layer
  Browser->>Page: GET school slug
  Page->>Page: schoolContent lookup, notFound if unknown
  Page->>Page: connection then currentTime
  Page->>Db: appDb
  Db->>Get: getDb with prepare
  alt DATABASE_URL or RDS settings
    Get->>Pg: connectPostgres pool
  else no database target
    Get->>Mem: createMemoryDb and migrate drizzle folder
    Get->>Mem: seedFromFixtures once per process
    Get->>Mem: seed dev people if dev sign-in is on
  end
  Get-->>Db: Db handle
  Page->>Q: listSchools, listGames, listHonors, listTeams
  Q-->>Page: plain view objects
  Page-->>Browser: rendered school page
```

Caption: a public school page request, from the route through `appDb` and `getDb` to the query layer.

## The MCP route

`app/mcp/route.ts` accepts `POST` only. `GET` and `DELETE` return 405 with `Allow: POST`. For `POST`, `requireMcpAuth` from `@better-auth/mcp` checks the bearer token's signature, issuer, audience (the MCP resource from `mcpResource()`) and expiry. A request without a valid token gets the RFC 9728 challenge. A verified request is passed to `serveMcp` in `lib/mcp/server.ts` with `appDb()` and `currentTime()`.

`serveMcp` resolves the assistant connection from the token claims, then loads the actor for that person on the Pacific day of `now`, together with the schools and teams. It passes those in a tool context to the MCP handler. The actor is therefore the same permission model the Studio uses, scoped to the assistant connection (see [MCP server and agents](../integrations/mcp-server-and-agents.md)).

## Studio server actions

Every Studio page and action starts with `requireStudio()` in `lib/studio/context.ts`. The Studio layout calls it too, so the check also runs for the layout. The post-publish action is a typical example:

1. `publishPostAction` in `app/studio/post/actions.ts` calls `requireStudio("/studio/post")`.
2. `requireStudio` reads the request headers and gets the auth instance with `getAuth()`. It then calls `auth.api.getSession`. With no session it redirects to `/sign-in` with a `next` parameter and does not continue.
3. It gets `appDb()`, reads the clock and the Pacific day, and calls `loadActor(db, userId, today)`.
4. It loads the schools and teams. It then keeps as `myTeams` the teams where the person can draft a story or upload a photo.
5. The action passes the context to `publishPost`, which checks `can(actor, "feed.post", scope)` before it updates the row. A `ValidationError` or `PermissionError` redirects back to the page with a message. Anything else is rethrown.

`loadActor` in `lib/permissions/index.ts` builds the actor from `roleAssignment` rows that started on or before the day and have not ended. Each team grant takes its school from the team row. A rule on the team can allow assistant coaches to publish. The permission rules themselves are described in [Roles, permissions and privacy](../domain/roles-permissions-privacy.md).

```mermaid
sequenceDiagram
  participant Form as Studio form
  participant Action as publishPostAction
  participant Ctx as requireStudio
  participant Auth as getAuth
  participant Db as appDb
  participant Actor as loadActor
  participant Post as publishPost
  Form->>Action: publish post id
  Action->>Ctx: requireStudio with post path
  Ctx->>Auth: getSession from request headers
  alt no session
    Ctx-->>Form: redirect to sign-in
  else session present
    Ctx->>Db: appDb
    Ctx->>Actor: loadActor with user id and Pacific day
    Actor->>Db: active role assignments and team rules
    Actor-->>Ctx: actor grants
    Ctx->>Db: listSchools and listTeams
    Ctx-->>Action: StudioContext
  end
  Action->>Post: publishPost with context and post id
  Post->>Post: can feed.post on the team scope
  Post->>Db: set publishedAt and record the change
  Action-->>Form: revalidate and redirect with saved message
```

Caption: a Studio publish action, from `requireStudio` through `appDb` and `loadActor` to the feed write.

`getAuth` also calls `appDb()` the first time it runs, so sign-in and the Studio share the same database handle as the public pages.

## Time

All time reads go through `lib/schedule/time.ts`.

- `currentTime()` returns the app clock. When `ATHLETICS_NOW` is set, the clock starts at that instant and then moves on with real time, so two changes in one test still get distinct times. The comment in the file says it is never set in production. The end-to-end configuration and the hub and school specs use it.
- `pacificDate(instant)` returns the Pacific calendar date as `YYYY-MM-DD`. Game dates and times in the data are Pacific wall-clock values, so every "today" check (the actor's active roles, the page's week, and the quiet-hours rule for alerts) uses this function rather than the UTC date.
- `pacificInstant(date, time)` converts a Pacific wall-clock date and time to an instant and handles daylight and standard time.

## The scheduled job

`bun run job <name>` runs `scripts/job.ts`. It checks that the name is lowercase letters, digits and hyphens, dynamically imports `jobs/<name>.ts`, calls the default export, and prints its result as JSON. The only handler in `jobs/` is `deliver-alerts`.

`jobs/deliver-alerts.ts` does four things in order: it calls `appDb()`, calls `appSenders()` from `lib/alerts/sender.ts`, reads `currentTime()`, and calls `deliverOutbox(db, senders, now)`. `deliverOutbox` in `lib/alerts/outbox.ts`:

- takes up to 200 messages with status `queued`;
- marks a message `failed` when its follower has stopped;
- holds every message between 9 pm and 7 am Pacific unless it is about a game on that Pacific day;
- holds a message when its channel has no sender configured;
- sends the rest, then records `sent` with the provider id or `failed`. An `OptedOutError` from a sender also sets the follower's `stoppedAt`.

The job is idempotent in the sense that only `queued` rows are picked up, and each row is marked after its attempt. In AWS, `infra/modules/athletics/jobs.tf` defines an EventBridge Scheduler schedule (`var.alerts_schedule`) that runs the application task on Fargate with the command override `bun run job deliver-alerts`. Its retry count is 0, so a failed run is not retried by the scheduler. `infra/README.md` documents the cadence as every 5 minutes.

## Failure modes and operational notes

- **Silent fallback.** A missing or partial database target does not fail. It selects the in-memory database, so the app appears to work with fixture data. Check the database settings first when a deployed app shows fixture games.
- **Cached failure.** `getDb` caches the promise it creates, including a rejected one, for the life of the process. A failed connection or migration therefore persists until the process restarts.
- **Per-process state.** In-memory data is never shared between processes, and the job, the web server and each test worker each have their own copy.
- **Clock pinning.** `ATHLETICS_NOW` changes every "today" and "live" decision on the pages. It is for tests and demos only.
- **Migrations are not automatic in Postgres mode.** A new migration must be applied with `bun run db:migrate` before the app is deployed against it.

## Focused tests

- `lib/db/seed.test.ts` builds an in-memory database and checks that the fixtures load both schools with their URL slugs, load every game in the snapshot, and split finals into scores.
- `lib/db/postgres.test.ts` checks the target precedence (`DATABASE_URL`, then RDS, otherwise none), the 60-second credential cache, and the verified TLS settings.
- `lib/auth/dev.test.ts` covers the conditions under which local sign-in is allowed.
- `lib/data/queries.test.ts` covers the read queries.

Run the database tests with `bun run test lib/db`. The end-to-end suite sets `ATHLETICS_NOW` through `playwright.config.ts`.
