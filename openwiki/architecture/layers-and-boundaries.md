---
type: architecture
title: Layers and boundaries
description: How route handlers, server actions, the shared lib domain modules, the database layer (Postgres or in-process PGlite), photo storage adapters and scheduled jobs depend on each other, and why the Studio and the MCP server share one library for permissions and audit.
tags: [architecture, layers, boundaries, permissions, audit, database, storage, jobs, mcp]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-2bebf081ade4d8a6a508e327
    resource: repo://app/connect/page.tsx
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-3e14f1d617a4c0246a8363cc
    resource: repo://app/studio/photos/actions.ts
  - id: openwiki-source-c10907c5f69bf34b2cc19255
    resource: repo://app/studio/stories/actions.ts
  - id: openwiki-source-6cfbe5c23725af86c749a83a
    resource: repo://app/studio/stories/page.tsx
  - id: openwiki-source-2c8d24606babe0b3d484dc73
    resource: repo://infra/modules/athletics/jobs.tf
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-294e059501f7606f1b01b9a2
    resource: repo://lib/alerts/sender.ts
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-56bfd247a389cd772a22dc99
    resource: repo://lib/db/client.ts
  - id: openwiki-source-c7273c5ff7734e8de0347b34
    resource: repo://lib/db/postgres.ts
  - id: openwiki-source-ff09854afea75be996e259f2
    resource: repo://lib/db/seed.ts
  - id: openwiki-source-bf759e5fd850d1e61da29c3b
    resource: repo://lib/mcp/server.ts
  - id: openwiki-source-729730dfdc4b20a97e407f3e
    resource: repo://lib/mcp/tools.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-710a4d5b8a0148fe900b1da0
    resource: repo://lib/photos/s3-storage.ts
  - id: openwiki-source-8631d66b21be5c5d385f4e27
    resource: repo://lib/photos/storage.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
  - id: openwiki-source-cc8d90c3c4a7bd751fa834ce
    resource: repo://lib/studio/errors.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-e9c8726a858e5a9789f6d82d
    resource: repo://scripts/db-migrate.ts
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Layers and boundaries

This page explains which layer may call which in the PSD Athletics app, and why. The short version: routes and server actions are thin adapters, `lib/` holds the domain, and the Studio and the MCP server both call the same `lib/` functions. That shared path is what makes permissions and the audit log apply identically to a person clicking in the Studio and to an AI assistant acting for that person. For the wider code map see [Current app](current-app.md).

## The layers

```mermaid
flowchart TD
  Routes["app pages, server actions and route handlers"] --> Lib["lib domain modules"]
  Mcp["app/mcp route and lib/mcp server"] --> Lib
  Jobs["jobs and scripts job runner"] --> Lib
  Lib --> Perm["lib/permissions can()"]
  Lib --> Audit["lib/audit recordChange"]
  Lib --> Db["lib/db getDb Postgres or PGlite"]
  Lib --> Store["lib/photos/storage adapters"]
```

Caption: the arrows show allowed calls. Route files, the MCP route and jobs all enter the domain through `lib/`; the domain modules call permissions, audit, the database and storage.

| Layer | Where | Responsibility |
|---|---|---|
| Route files | `app/**/page.tsx`, `actions.ts`, `route.ts` | Read the request, call one `lib/` entry point, then render or redirect. |
| Request context | `lib/studio/context.ts` | `requireStudio()` resolves the signed-in person through Better Auth, loads their actor and returns the scoped `can()` check. |
| Domain modules | `lib/studio/*`, `lib/photos/albums.ts`, `lib/feed/posts.ts`, `lib/mcp/tools.ts` | Validate input, check permission, make the change, record it for audit. |
| Permissions | `lib/permissions/index.ts` | The one permission module. It has no dependency on the domain modules. |
| Audit | `lib/audit/index.ts` | `recordChange` writes before and after snapshots; `undoChange` reverses a change inside its window. |
| Database | `lib/db/client.ts`, `lib/db/postgres.ts`, `lib/data/db.ts` | Supplies one `Db` type for either driver. |
| Storage | `lib/photos/storage.ts`, `lib/photos/s3-storage.ts` | `PhotoStorage` interface with memory, local-folder and S3 implementations. |
| Jobs | `jobs/*.ts`, `scripts/job.ts`, `scripts/db-migrate.ts` | Scheduled or manual runs that call `lib/` directly, without a request. |

## Dependency rules

**Routes stay thin and call `lib/`.** Studio server actions follow one pattern. For example, `app/studio/stories/actions.ts` calls `requireStudio(...)` and then `createStory`, `updateStory`, `publishStory` or `unpublishStory` from `lib/studio/stories`. `app/studio/photos/actions.ts` does the same with `lib/photos/albums`. Each action wraps the call in a `try` block. A `ValidationError` or `PermissionError` becomes a redirect with an `error` query parameter; any other error is rethrown. After a successful change, actions call `revalidatePath` on the public school layout and redirect with a `saved` message.

Not every route is this thin. Some pages query the schema directly: `app/studio/stories/page.tsx`, `app/studio/post/page.tsx` and `app/connect/page.tsx` import `lib/db/schema` and call `can` or `loadActor` themselves. Treat direct reads as a read-only convenience. Any write should go through a `lib/` function, because only those record the audit entry and run the permission check on the write path.

**`lib/` does not import from `app/`.** No file under `lib/` imports an `app/` path. Next.js-specific code is limited to two modules: `lib/studio/context.ts` (which uses `next/headers` and `next/navigation`) and `lib/auth/server.ts`. Everything else in `lib/` is framework-neutral, which is why the same functions run under vitest, the MCP handler and a job.

**Domain modules depend downward.** The import pattern is consistent: `lib/studio/stories.ts`, `lib/studio/team-content.ts`, `lib/photos/albums.ts` and `lib/feed/posts.ts` import `recordChange` from `lib/audit`, `can` from `lib/permissions`, the `Db` type and schema, and the shared error classes from `lib/studio/errors.ts`. `lib/audit` imports `lib/permissions` for the undo check. `lib/permissions` imports only the database types and schema.

**Errors are shared across layers.** `PermissionError` and `ValidationError` live in `lib/studio/errors.ts`. Server actions turn them into redirects, and the MCP `run` wrapper turns them into tool results with `isError` set so the assistant can read the plain-language message. Other errors are rethrown, so they surface as failures rather than user messages.

## Studio and MCP share one library

The Studio and the MCP server are two front doors to the same functions. This is deliberate: "permissions and audit are shared" is a property of the call path, not of two copies of the rules.

- **Studio:** `requireStudio()` gets the session from Better Auth, calls `loadActor(db, userId, today)` and returns a context whose `can` is bound to that actor. Server actions pass this context to domain functions.
- **MCP:** `serveMcp` in `lib/mcp/server.ts` verifies nothing itself (the route in `app/mcp/route.ts` does token checks first). It resolves the agent connection with `resolveConnection`, calls `loadActor(db, personId, today, connectionId)`, and builds a `ToolContext` with the same `db`, `actor`, `now`, schools and teams. Each tool in `lib/mcp/tools.ts` then calls the same domain functions the Studio uses: `createStory`, `updateStory`, `publishStory`, `publishRoster`, `addRosterEntry`, `createPost` and `publishPost`.

Because the actor carries the connecting person's grants, an assistant can do exactly what that person can do and nothing more. `loadActor` takes an optional `agentConnectionId`, and `recordChange` writes that id into the audit row, so the log shows which assistant acted. The permission table itself is described in [Roles, permissions and privacy](../domain/roles-permissions-privacy.md), and the tool list and connection lifecycle in [MCP server and agents](../integrations/mcp-server-and-agents.md).

Two differences are intentional. The MCP tools expose a subset of Studio work: stories, roster entries, feed posts and publishing. Photos are not part of the MCP tool set; `feedPost` says photos never come through MCP and passes an in-memory storage. Also, MCP does not use `requireStudio`, because it runs outside a Next.js request and builds its own context.

## Database layer: two modes

The app has one `Db` type, a Drizzle handle over Postgres, and `getDb` in `lib/db/client.ts` picks the driver once per process and caches it on `globalThis`.

- **`DATABASE_URL` set (or the RDS settings):** `postgresTarget()` in `lib/db/postgres.ts` returns a target and `getDb` builds a `pg` pool with `drizzle-orm/node-postgres`. Migrations are not applied by the app at startup. They are applied by `bun run db:migrate` (`scripts/db-migrate.ts`), which exits with an error if no target is configured.
- **Neither set:** `createMemoryDb()` creates an in-memory PGlite, applies the Drizzle migrations from `drizzle/` with the PGlite migrator, and then runs a `prepare` step once per process. `appDb()` in `lib/data/db.ts` supplies that step: it seeds the fixtures through `seedFromFixtures`, and seeds made-up Studio people only when `devSignInEnabled()` is true. `seedFromFixtures` does nothing when school rows already exist, so the seed is safe to repeat.

Both modes are Postgres, so queries are written once. Dev and tests need no database server, while production needs a real Postgres reached over verified TLS. On RDS, `poolConfig` reads the username and password from Secrets Manager when a connection opens and checks the server certificate against the bundled RDS CA file, so credentials are not stored in configuration. See [Infrastructure and jobs](../operations/infrastructure-and-jobs.md) for deployment details.

## Storage adapters

Photo bytes go through a `PhotoStorage` interface with three methods: `put`, `get` and `deletePrefix`. Three implementations exist:

- `memoryPhotoStorage()` for tests and the MCP feed path;
- `localPhotoStorage(root)`, the default, which writes under `PHOTO_STORAGE_DIR` or `.data/photos`;
- `s3PhotoStorage(bucket)`, selected by `PHOTO_STORAGE=s3` with `PHOTO_BUCKET` required.

`photoStorage()` caches one instance per process. Every key passes `checkKey`, which rejects anything outside a short relative path and rejects `..` segments; the local adapter also resolves paths under its root. Storage is never served directly: visitors reach photos through the media route in `app/media/[photo]/[size]/route.ts`, which checks whether the photo is public or whether the requester can upload or take down for that team. Domain modules receive the storage as an argument: the Studio upload route passes `photoStorage()` to `addPhotos`, and the feed submit route passes it to `createPost`. The media route reads bytes straight from `photoStorage()` after its own permission check.

## Jobs

Jobs are plain modules in `jobs/` that export a default async function. `scripts/job.ts` loads one by name (`bun run job deliver-alerts`) and prints its result as JSON. The only job today, `jobs/deliver-alerts.ts`, calls `deliverOutbox` with `appDb()`, the senders from `appSenders()` and the app clock. Sender selection is configuration-driven: email uses SES when `ALERTS_EMAIL=ses`, texting uses End User Messaging when `ALERTS_SMS=eum`, and local development only logs messages. The job is idempotent, sending only queued messages. In AWS, EventBridge Scheduler runs the same app image with that command every five minutes, as described in `infra/modules/athletics/jobs.tf`.

Jobs enter the domain without a request, so they cannot rely on `requireStudio`. They use `lib/` functions and the same database handle, and their writes follow the same rules as any other `lib/` write.

## Audit and undo across layers

Every domain module that changes content calls `recordChange` from `lib/audit`, including albums and photos, stories, team content, feed posts and people. The entry stores the actor, the agent connection (if any), the scope and before and after snapshots. The change is undoable for 30 minutes (`UNDO_MINUTES`). `undoChange` allows the person who made the change, or anyone with `content.takedown` on that scope, to reverse it, and it writes its own audit entry. Because all entry points use these functions, the undo rules are the same whether a change came from the Studio or from an assistant.

## Invariants to preserve

- New Studio or MCP writes must call a `lib/` domain function, and that function must call `can()` and `recordChange`. A route that writes directly to the database bypasses both.
- Do not import `app/` or Next.js modules from `lib/` outside `lib/studio/context.ts` and `lib/auth/server.ts`.
- Keep `lib/permissions` free of domain imports, so the rules stay readable in one place.
- Any new storage backend must implement `PhotoStorage` and validate keys with `checkKey`.
- Migrations are committed under `drizzle/` and applied with `bun run db:migrate` before a Postgres deploy; the in-memory path migrates itself.

## Related pages

- [Current app](current-app.md) for the file-level map of what exists today.
- [Data model](../domain/data-model.md) for the tables the `Db` handle exposes.
- [Roles, permissions and privacy](../domain/roles-permissions-privacy.md) for the grants `can()` checks.
- [MCP server and agents](../integrations/mcp-server-and-agents.md) for the assistant connection lifecycle.
- [Infrastructure and jobs](../operations/infrastructure-and-jobs.md) for deployment, the RDS settings and the scheduler.
