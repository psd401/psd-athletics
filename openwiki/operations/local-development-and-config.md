---
type: operations-guide
title: Local development, configuration and database setup
description: Operational guide to running psd-athletics locally. Covers the bun package scripts, the dev server, the environment variables and switches (DATABASE_URL, RDS settings, alert channels, dev sign-in), macOS Keychain secrets, the in-memory PGlite database, migrations, fixture seeding and running jobs.
tags: [local-development, configuration, environment-variables, database, postgres, pglite, drizzle, migrations, seeding, secrets, keychain, jobs, operations]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-e3695face4270e9a5adbe811
    resource: repo://app/alerts/confirm/page.tsx
  - id: openwiki-source-1d7f0a25e1ca953b5bdaa4a1
    resource: repo://app/sign-in/page.tsx
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
  - id: openwiki-source-0ec504d4b2bc48a669486a67
    resource: repo://drizzle.config.ts
  - id: openwiki-source-6e492c78787e5c1ca18e8c24
    resource: repo://infra/modules/athletics/app.tf
  - id: openwiki-source-9fc9a16545b132c469f1676c
    resource: repo://infra/modules/athletics/secrets.tf
  - id: openwiki-source-862443b88cee5adeb9e4ba55
    resource: repo://infra/README.md
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-ca7b3f0ac1bcb5d6ea22d51c
    resource: repo://lib/alerts/contact.ts
  - id: openwiki-source-dd6ef07ec167d664051a8d24
    resource: repo://lib/alerts/follow.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-294e059501f7606f1b01b9a2
    resource: repo://lib/alerts/sender.ts
  - id: openwiki-source-9ce8bad17235eedde1e124e7
    resource: repo://lib/auth/dev.test.ts
  - id: openwiki-source-eab35248871987d603d536f5
    resource: repo://lib/auth/dev.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-70dd42ebd7b2d5249a092cc7
    resource: repo://lib/config/site.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-56bfd247a389cd772a22dc99
    resource: repo://lib/db/client.ts
  - id: openwiki-source-32cde4d88fda5c394f57c884
    resource: repo://lib/db/postgres.test.ts
  - id: openwiki-source-c7273c5ff7734e8de0347b34
    resource: repo://lib/db/postgres.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-9658c9ea36c8ead2548abd02
    resource: repo://lib/db/seed.test.ts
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
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Local development, configuration and database setup

This page is the working reference for running psd-athletics on a developer machine. It explains which process reads which setting, what the app does when a setting is missing, and which commands are safe to run. For the request-time data layer see [Runtime and data access](../architecture/runtime-and-data-access.md). For the sign-in model see [Identity, sign-in and sessions](../integrations/identity-and-sign-in.md). For the CI gates that run the same checks listed here, see [CI, review gates and automation](ci-and-workflow.md). For the AWS side, read `infra/README.md` and the Terraform files under `infra/`.

## Prerequisites and first run

The package manager is **bun**. `bun.lock` is committed, so install with the frozen lockfile:

```bash
bun install
bun run dev        # next dev, served at http://localhost:3000
```

Run tests with `bun run test`, which is the package script that runs Vitest. Never run bare `bun test`: that invokes Bun's own test runner, not the Vitest configuration in this repository (see [AGENTS.md](../../AGENTS.md)).

## Package scripts

These are the exact scripts defined in `package.json`:

| Script | Command it runs | Use |
|---|---|---|
| `bun run dev` | `next dev` | Local dev server on port 3000 |
| `bun run build` | `next build` | Production build; must pass before a PR |
| `bun run start` | `next start` | Serves a built app (used by the E2E web server) |
| `bun run lint` | `eslint .` | Lint, including test-quality rules |
| `bun run typecheck` | `tsc --noEmit` | Type check |
| `bun run test` | `vitest run` | Unit and component tests (CI gate) |
| `bun run test:watch` | `vitest` | Watch mode |
| `bun run db:generate` | `drizzle-kit generate` | Write a new SQL migration after editing `lib/db/schema.ts` |
| `bun run db:migrate` | `bun scripts/db-migrate.ts` | Apply committed migrations to a configured Postgres |
| `bun run db:seed` | `bun scripts/seed.ts` | Load fixtures into a configured Postgres |
| `bun run test:e2e` | `next build && playwright test` | Build, then Playwright smoke and accessibility suite |
| `bun run job <name>` | `bun scripts/job.ts` | Run one job handler from `jobs/` |

A focused run narrows the Vitest path, for example `bun run test lib/db`. Use it for quick checks, then run the full gate.

## Choosing a database

The app has one data layer with two possible backends. The choice is made when the database is first requested by `getDb` in `lib/db/client.ts`, which calls `postgresTarget` in `lib/db/postgres.ts`.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: a semicolon inside a label breaks rendering; rephrase the label. -->
```text
flowchart TD
  A["First database request (getDb)"] --> B{"DATABASE_URL set?"}
  B -- yes --> C["Postgres pool. The app does not migrate or seed it."]
  B -- no --> D{"DATABASE_HOST, DATABASE_NAME and DATABASE_SECRET_ARN set?"}
  D -- yes --> E["RDS pool. Password read from Secrets Manager; TLS verified."]
  D -- no --> F["In-memory PGlite. Migrated from drizzle/, seeded from fixtures/, dev people added if dev sign-in is on."]
```

**In-memory (the default locally).** With no database settings, the app creates a fresh PGlite instance in the Node process, applies every migration in `drizzle/`, and then runs the fixture seed. The instance is cached on `globalThis` for the life of the process, so the data lasts only until the process restarts. No database server is needed for `bun run dev`, `bun run test` or `bun run test:e2e`.

**Postgres via `DATABASE_URL`.** The app connects with a `pg` pool (up to 10 connections). It does not run migrations or seeding at startup. Apply migrations first with `bun run db:migrate`, and load fixtures with `bun run db:seed` if the database should show the same content as the in-memory database. Setting `DATABASE_URL` also turns off the in-memory database and local dev sign-in (see below).

**Postgres via RDS settings.** `DATABASE_HOST`, `DATABASE_NAME` and `DATABASE_SECRET_ARN` (with optional `DATABASE_PORT` and `DATABASE_CA_FILE`) describe the RDS instance from `infra/`. The password is not in configuration. `poolConfig` reads the RDS-managed secret from AWS Secrets Manager when a connection opens. The result, a username and password, is cached for 60 seconds, so a rotated password is picked up by new connections. TLS uses the CA bundle at `DATABASE_CA_FILE` (default `/etc/ssl/rds/global-bundle.pem`, which the Dockerfile installs) with `rejectUnauthorized` set to true. Locally, this path is only useful if you have the same secret and network access; otherwise use `DATABASE_URL`.

`DATABASE_URL` wins if it and the RDS settings are both present. Partial RDS settings (for example only `DATABASE_HOST`) are ignored and fall through to the in-memory database.

## Environment variables

Names and purpose only. Store values in the Keychain locally or in Secrets Manager in AWS (see the next section); never commit them or put them in `.env` files. `.gitignore` excludes `.env*`.

**Database**

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Postgres connection string. Selects Postgres over the in-memory database and disables local dev sign-in. |
| `DATABASE_HOST` | RDS host. Used only when `DATABASE_URL` is unset and `DATABASE_NAME` and `DATABASE_SECRET_ARN` are also set. |
| `DATABASE_PORT` | RDS port; defaults to 5432. |
| `DATABASE_NAME` | RDS database name. |
| `DATABASE_SECRET_ARN` | ARN of the RDS-managed secret holding the username and password, read at connection time. |
| `DATABASE_CA_FILE` | Path to the RDS CA bundle; defaults to `/etc/ssl/rds/global-bundle.pem`. |

**Sign-in and sessions** (see [Identity, sign-in and sessions](../integrations/identity-and-sign-in.md))

| Variable | Purpose |
|---|---|
| `BETTER_AUTH_SECRET` | Better Auth signing secret. Also the fallback for the alert stop-link secret. |
| `BETTER_AUTH_URL` | Base URL of the app; defaults to `http://localhost:3000`. The MCP endpoint is derived from it. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in for psd401.net accounts. Google sign-in is offered only when both are set. |
| `ATHLETICS_DEV_SIGN_IN` | Set to `1` to enable local password sign-in for made-up people (see below). |

**Alerts** (see [Schedule sync and alerts](../integrations/schedule-sync-and-alerts.md))

| Variable | Purpose |
|---|---|
| `ALERTS_SECRET` | Signs alert stop links. If unset, `BETTER_AUTH_SECRET` is used. In production, one of the two must be set or the app throws. |
| `ALERTS_EMAIL` | Set to `ses` to send email through AWS SES. |
| `ALERTS_EMAIL_FROM` | Sender address for SES email. Both `ALERTS_EMAIL` and this are required. |
| `SES_CONFIGURATION_SET` | Optional SES configuration set for alert email. |
| `ALERTS_SMS` | Set to `eum` to send texts through AWS End User Messaging. |
| `SMS_POOL_ARN` | Origination identity used for texts. Required with `ALERTS_SMS=eum`. |
| `SMS_CONFIGURATION_SET` | Optional configuration set for texts. |
| `SITE_URL` | Public site URL written into alert links. Defaults to the production hostname, so set it locally if you want links to point at localhost. |

**Photos** (see [Photos: ingest, storage, serving, holds and reports](../domain/photos.md))

| Variable | Purpose |
|---|---|
| `PHOTO_STORAGE` | Set to `s3` to store photos in S3. Otherwise local disk is used. |
| `PHOTO_BUCKET` | S3 bucket; required when `PHOTO_STORAGE=s3`, otherwise the app throws. |
| `PHOTO_STORAGE_DIR` | Local photo folder; defaults to `.data/photos`, which is git-ignored. |

**Clock and runtime**

| Variable | Purpose |
|---|---|
| `ATHLETICS_NOW` | Pins the app clock to a timestamp so tests and demos start from a known time; the clock then moves forward from that point. Ignored if unreadable. Playwright sets it. Never set in production. |
| `NODE_ENV`, `PORT`, `HOSTNAME` | Standard Next.js runtime settings. The container image sets them for AWS. |

Terraform in `infra/modules/athletics/app.tf` sets the AWS values for the task: `SITE_URL`, `BETTER_AUTH_URL`, `PHOTO_STORAGE=s3`, the `DATABASE_*` RDS settings, `ALERTS_EMAIL=ses`, and the SES configuration set. It sets `ALERTS_SMS=eum`, `SMS_POOL_ARN` and `SMS_CONFIGURATION_SET` only when SMS is enabled.

## Secrets: Keychain locally, Secrets Manager in AWS

**Locally** the app reads secrets from environment variables. `scripts/with-keychain.sh` fills in missing ones from the macOS login Keychain and then runs the command you give it:

```bash
scripts/with-keychain.sh bun run dev
```

The script looks up five names: `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `DATABASE_URL`. For each one, it exports the Keychain value only if the variable is not already set in the environment, so an explicit export wins. Each secret is stored once with the `security add-generic-password` command, keyed by the variable name and the current user. The script's header documents the exact form.

Two consequences follow from the code:

- Do not store `DATABASE_URL` in the Keychain for everyday development. Once it is set, the app uses Postgres instead of the in-memory database and local dev sign-in is switched off.
- `ALERTS_SECRET` is not in the script's list. Without it locally, stop-link signing falls back to `BETTER_AUTH_SECRET` if present, and otherwise to a development-only constant. The constant is never used in production, where the app throws instead.

**In AWS** Terraform creates four app secrets empty: `BETTER_AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `ALERTS_SECRET`. An administrator sets their values by hand so they never enter Terraform state. The task definition passes them to the container as secrets. The database password is not an app secret at all. It lives in the RDS-managed secret, which the app reads at connection time.

## Local sign-in for made-up people

Password sign-in exists only for development. `devSignInEnabled` in `lib/auth/dev.ts` returns true only when all three hold:

1. `ATHLETICS_DEV_SIGN_IN` is `1`.
2. Neither `DATABASE_URL` nor `DATABASE_HOST` is set.
3. The host of `BETTER_AUTH_URL` (default `localhost`) is `localhost` or `127.0.0.1`.

When it is on, `createAuth` enables email-and-password sign-in with sign-up disabled, and `appDb` seeds a fixed set of made-up people with `[Dev]` display names. They cover a district athletics director, school athletics directors, an athletic secretary, head and assistant coaches, and a volunteer photographer, each with a role assignment for one school or team. Their emails are on the district domain only so the domain checks still apply. The password is a fixed local-only value defined in `lib/auth/dev.ts`; it works only on the local in-memory database. The sign-in page throws if dev sign-in is off, so the route is unavailable in any other mode.

The dev people are added only to the in-memory database. `bun run db:seed` does not create them.

## Local alert messages

Alerts are not sent on a developer machine when dev sign-in is on. `appSenders` returns log-only senders for both email and text. Each send writes one line to the server log with the contact masked, and the sender keeps the last message per contact. The alert confirmation page uses `devLastMessage` to show that last message, which is how a developer reads a confirmation code. `devLastMessage` returns nothing outside dev sign-in mode.

Without dev sign-in, the senders are chosen from the environment: email uses SES only when `ALERTS_EMAIL=ses` and `ALERTS_EMAIL_FROM` are set; texts use End User Messaging only when `ALERTS_SMS=eum` and `SMS_POOL_ARN` are set. If neither applies, both channels are unavailable and sign-up tells people that alerts will start later.

## Migrations and seeding

1. Edit the data model in `lib/db/schema.ts`.
2. Run `bun run db:generate`. `drizzle.config.ts` points drizzle-kit at that schema, writes to `drizzle/`, and needs no database connection.
3. Review the new SQL file. Committed migrations in `drizzle/` are never edited; a change always becomes a new migration.
4. Apply it to a configured Postgres with `bun run db:migrate`. Without `DATABASE_URL` or the RDS settings, the script exits with an error. The in-memory database does not need this step because it migrates itself on first use.

Seeding loads `fixtures/fall-2026-snapshot.json` and `fixtures/school-content.json` through `seedFromFixtures` in `lib/db/seed.ts`. It does nothing if the database already has a school, so `bun run db:seed` is safe to repeat. It also exits with an error when no database is configured. The fixtures are real fall 2026 schedule and school data, and they do not include ticket links, stream links or away venues; those stay unavailable in the UI.

## Running jobs locally

`bun run job <name>` loads `jobs/<name>.ts` and prints the handler's result as JSON. The name must be lowercase letters, digits and hyphens. The only job today is `deliver-alerts`:

```bash
bun run job deliver-alerts
```

The handler drains the alert outbox through `deliverOutbox`. It is safe to repeat: only messages with status `queued` are sent, and each one is marked `sent` or `failed`. Quiet hours (9 pm to 7 am Pacific) hold every message except those about today's games. A message whose channel has no sender stays queued and is counted as waiting. The job runs on a schedule in AWS, as the file's header comment states.

Locally, be aware of process boundaries. The in-memory database lives inside one Node process. A job run from a separate shell starts its own empty in-memory database and does not see messages queued by a running `bun run dev`. To drain a real outbox, point `DATABASE_URL` at a Postgres that has been migrated, and run the dev server and the job against that same database.

## Local behaviour that can surprise

- **Setting `DATABASE_URL` or `DATABASE_HOST` changes three things at once:** the database backend, the absence of seeding and dev people, and the disabling of local dev sign-in.
- **Postgres is not migrated at startup.** If you point the app at a database you have not migrated, queries fail; run `bun run db:migrate` first.
- **Photos on S3:** `PHOTO_STORAGE=s3` without `PHOTO_BUCKET` throws when storage is first used. Locally, photos go to `.data/photos`.
- **Alert links:** `SITE_URL` defaults to the production hostname, so set it locally if links in messages should point at your machine.

## Verification

Before a change is ready for review, run the gate: `bun run test`, `bun run lint`, `bun run typecheck` and `bun run build`. `bun run test:e2e` builds the app, starts it on port 3210 with `ATHLETICS_NOW` pinned, dev sign-in on and a made-up Better Auth secret, and runs the desktop and 390px Playwright suite. It is not part of the required CI gate, so paste its output into the pull request.

Focused tests that cover this page's behaviour:

- `lib/auth/dev.test.ts` checks the dev sign-in gate (flag, database URL, host) and that the made-up people get the roles they are named for.
- `lib/db/postgres.test.ts` checks the precedence of `DATABASE_URL` over the RDS settings, the 60-second password cache, and TLS settings for RDS.
- `lib/db/seed.test.ts` checks the fixture load: both schools, every snapshot game, and the derived scores.
- `lib/schedule/time.test.ts` checks `ATHLETICS_NOW` pinning and that an unreadable value is ignored.
- `lib/alerts/alerts.test.ts` covers the outbox behaviour described above.
