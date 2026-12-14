---
type: Operations runbook
title: Local development and database setup
description: How to run the psd-athletics app locally with bun, choose between the in-memory PGlite database and a DATABASE_URL Postgres, apply migrations and seed data, load secrets from the macOS Keychain wrapper, and run background jobs.
tags: [local-development, database, postgres, pglite, drizzle, migrations, seeding, keychain, jobs, operations]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
  - id: openwiki-source-0ec504d4b2bc48a669486a67
    resource: repo://drizzle.config.ts
  - id: openwiki-source-2c8d24606babe0b3d484dc73
    resource: repo://infra/modules/athletics/jobs.tf
  - id: openwiki-source-862443b88cee5adeb9e4ba55
    resource: repo://infra/README.md
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-eab35248871987d603d536f5
    resource: repo://lib/auth/dev.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-56bfd247a389cd772a22dc99
    resource: repo://lib/db/client.ts
  - id: openwiki-source-32cde4d88fda5c394f57c884
    resource: repo://lib/db/postgres.test.ts
  - id: openwiki-source-c7273c5ff7734e8de0347b34
    resource: repo://lib/db/postgres.ts
  - id: openwiki-source-ff09854afea75be996e259f2
    resource: repo://lib/db/seed.ts
  - id: openwiki-source-8631d66b21be5c5d385f4e27
    resource: repo://lib/photos/storage.ts
  - id: openwiki-source-1fc63686c46e38badc1e2eeb
    resource: repo://lib/schedule/time.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-5e753d9d77984cb67aae1517
    resource: repo://playwright.config.ts
  - id: openwiki-source-e9c8726a858e5a9789f6d82d
    resource: repo://scripts/db-migrate.ts
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
  - id: openwiki-source-919c449abaee368e1ca5c9bf
    resource: repo://scripts/seed.ts
  - id: openwiki-source-6cdf2ccc9750fd9cd41d4f99
    resource: repo://scripts/with-keychain.sh
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Local development and database setup

This page is the operational path for running the app on a developer machine. It covers the install and dev-server commands, how the database is chosen at runtime, how migrations and seed data are applied, how secrets are loaded, and how a job handler is run by hand. The command list is the one in `AGENTS.md` and `package.json`; for the first-time setup order see the [quickstart](../quickstart.md).

## Install and run

```bash
bun install          # bun is the PSD JS package manager (bun.lock is committed)
bun run dev          # local dev server (next dev), http://localhost:3000
```

`bun run dev` runs the Next.js dev server. Without any database variables set, the app needs no database server at all: it creates its own in-memory database on first use (see below). To run the dev server with local secrets, prefix the command with the Keychain wrapper, `scripts/with-keychain.sh bun run dev` (see [Secrets](#secrets-from-the-macos-keychain)).

Use `bun run test` (the package script that runs `vitest run`), never bare `bun test`, which invokes bun's own runner. The other gates (`bun run lint`, `bun run typecheck`, `bun run build`) are listed in [CI and workflow](ci-and-workflow.md); the test layers are described in [test strategy](../testing/test-strategy.md).

## Choosing a database

The app picks its database from environment variables. The decision lives in `postgresTarget` in `lib/db/postgres.ts`, and the connection itself is created in `lib/db/client.ts`.

```mermaid
flowchart TD
  A[App or script starts] --> B{DATABASE_URL set?}
  B -- yes --> C[Postgres over the connection string]
  B -- no --> D{DATABASE_HOST, DATABASE_NAME and DATABASE_SECRET_ARN all set?}
  D -- yes --> E[Postgres on RDS, password read from Secrets Manager]
  D -- no --> F[In-memory PGlite, migrated and seeded once per process]
```

- **`DATABASE_URL` set:** the app connects to that Postgres. This is the path to use when you need data that survives a restart or want to run the migration and seed scripts against a real server.
- **RDS settings set** (`DATABASE_HOST`, `DATABASE_NAME`, `DATABASE_SECRET_ARN`, optional `DATABASE_PORT` and `DATABASE_CA_FILE`): the same app code connects to RDS over verified TLS. This is the deployed configuration, not a local one.
- **Nothing set:** `getDb` creates a fresh in-memory PGlite (`@electric-sql/pglite`), applies every migration from `drizzle/`, and then runs the fixture seed. The database lives only in that process. Restarting the dev server gives you an empty database that is migrated and seeded again. The in-memory database is process-scoped and is shared by pages and route handlers through `appDb` in `lib/data/db.ts`.

Two rules follow from this selection:

<!-- openwiki: broken internal link [../integrations/auth-and-sign-in.md] file "../integrations/auth-and-sign-in.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Development sign-in (the made-up Studio people with password sign-in) is available only when `ATHLETICS_DEV_SIGN_IN=1`, the base URL is localhost, and neither `DATABASE_URL` nor `DATABASE_HOST` is set. Setting a database URL therefore turns the dev people off. See [Auth and sign-in](../integrations/auth-and-sign-in.md).
- Because the Keychain wrapper exports `DATABASE_URL` when it is stored in the Keychain, a stored value silently switches the dev server from PGlite to Postgres. Check the Keychain entries if the dev server behaves like a real database unexpectedly.

## Migrations

Schema changes are made in `lib/db/schema.ts`, and the SQL they produce is committed under `drizzle/`.

- `bun run db:generate` runs `drizzle-kit generate`, which writes a new SQL migration into `drizzle/` from the schema. `drizzle.config.ts` points drizzle-kit at `lib/db/schema.ts` and the `drizzle/` output folder, and says it needs no database connection.
- `bun run db:migrate` runs `scripts/db-migrate.ts`. It applies the committed migrations from `drizzle/` through drizzle's node-postgres migrator to the database named by `DATABASE_URL` (or the RDS settings). If no database is configured it prints an error and exits with status 1, because the in-memory database migrates itself and does not need this script.
- Committed migrations are never edited. To change the schema, edit `lib/db/schema.ts`, run `bun run db:generate`, and commit the new migration file.

On AWS, migrations are not run by the app on startup. The infrastructure notes say they run as a one-off task using `bun run db:migrate` during deployment (see [CI and workflow](ci-and-workflow.md) and `infra/README.md`).

## Seeding

`bun run db:seed` runs `scripts/seed.ts`, which loads the fixtures into the database named by `DATABASE_URL` after migrations have been applied. It calls `seedFromFixtures` in `lib/db/seed.ts`.

- The seed is idempotent. It first counts the `school` table, and if any school row already exists it returns without writing and the script prints that nothing was seeded.
- The seed writes in a single transaction, so a partial load is not left behind.
- With no database configured, the script exits with an error. In that case the in-memory database seeds itself on first use through `appDb`, so you never need `db:seed` for PGlite.
- The fixture files are not described in this wiki. The seed code is documented here only for how it runs; it does not write ticket links, stream links or away venues, which the UI shows as unavailable.

## Running a job by hand

Background handlers live in `jobs/`. `bun run job <name>` runs `scripts/job.ts`, which imports `jobs/<name>.ts` and prints the handler's result as one line of JSON. The name must match `^[a-z0-9-]+$`; anything else prints a usage message and exits.

```bash
bun run job deliver-alerts
```

`deliver-alerts` drains the alert outbox. It is idempotent: only queued messages are sent, and each one is marked sent or failed, so re-running it does not resend delivered messages. Locally it uses whatever database is configured, which is the in-memory database unless `DATABASE_URL` is set. In AWS, EventBridge Scheduler runs the same image with the same command every five minutes (`infra/modules/athletics/jobs.tf`).

## Secrets from the macOS Keychain

Secrets live in the macOS login Keychain locally and never in `.env` files in synced folders. `AGENTS.md` states this rule for the whole repository; in AWS, secrets are in Secrets Manager instead.

`scripts/with-keychain.sh` is a small bash wrapper. For each of `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `DATABASE_URL`, it:

1. Leaves the variable alone if it is already set in the environment (environment wins).
2. Otherwise reads a generic password item with that name and the current `$USER` as account from the Keychain, and exports it when found.
3. Runs the command given as its arguments with `exec`.

The script's header comment shows how to store a value once in the Keychain under the variable's name and the current user as account. Use the wrapper with the dev server as `scripts/with-keychain.sh bun run dev`, as `AGENTS.md` documents. The wrapper only loads names from its fixed list; other variables such as `ATHLETICS_DEV_SIGN_IN` or `ALERTS_SECRET` are not read from the Keychain and must be set in the environment when needed. Note that `DATABASE_URL` is in the list, so it changes the database choice described above.

## Other local settings

- **Pinned clock:** `ATHLETICS_NOW` sets where the app's clock starts, so demos and tests see a fixed date. Time keeps moving from that point. The code says it is never set in production (`lib/schedule/time.ts`).
- **Photo storage:** photos are kept under `.data/photos` in the project directory unless `PHOTO_STORAGE=s3` is set, in which case `PHOTO_BUCKET` is used (`lib/photos/storage.ts`).
- **Production-style start:** `bun run start` serves a built app. The Dockerfile runs the app on Node and uses bun for packages and jobs, so `bun run build` must succeed before you start it.
- **End-to-end tests:** `bun run test:e2e` runs `next build` and then Playwright. The Playwright config starts the built server on port 3210 with the pinned clock, the dev sign-in flag and a localhost auth URL, against the in-memory database. First-time browser setup is `bunx playwright install chromium`, as listed in `AGENTS.md`.

## Focused tests for this setup

- `lib/db/postgres.test.ts` checks the target precedence (URL first, then RDS settings, otherwise none), that RDS credentials are re-read after the one-minute cache expires so a rotated password is used for new connections, and that RDS connections require verified TLS.
- `lib/db/seed.test.ts` runs the fixture seed against an in-memory database and checks the loaded rows.
- `lib/db/schema.test.ts` exercises the schema against the in-memory database, which also confirms the committed migrations apply.

## Failure modes to expect

- **Data disappears on restart:** expected with PGlite. Set `DATABASE_URL` to a real Postgres when data must persist.
- **`db:migrate` or `db:seed` exits with "No database configured":** neither `DATABASE_URL` nor the RDS settings are set. Set `DATABASE_URL` or use the wrapper that loads it.
- **Dev sign-in missing:** `ATHLETICS_DEV_SIGN_IN` is off, the base URL is not localhost, or a database URL is set.
- **A secret is empty in the app:** the wrapper only exports values that exist in the Keychain under the exact variable name and only for the names in its fixed list. Confirm the item was stored under that name for the current user. A non-empty value already in the environment takes precedence over the Keychain; an empty one does not.
