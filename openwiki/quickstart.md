---
type: Wiki Entrypoint
title: PSD Athletics wiki quickstart
description: Entry point for the psd-athletics knowledge base, covering the Peninsula School District athletics platform (spec-stage, Next.js template starter), task-routing table, validation commands, page map and backlog.
tags: [quickstart, overview, routing]
openwiki:
  roles: [repository]
  source_paths: [README.md, CLAUDE.md, AGENTS.md, docs/SPEC.md, docs/DECISIONS.md, package.json, app/layout.tsx, app/page.tsx, components/counter.tsx, .openwikiignore]
  validation_commands: [bun run test, bun run lint, bun run typecheck, bun run build]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:18:57.389Z
sources:
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-e119253b3c3737247dc63f2a
    resource: repo://.openwikiignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-33432f5c74e62cdafbcaf700
    resource: repo://components/counter.tsx
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:18:57.389Z" }
---

# PSD Athletics wiki

**What this repo is:** the planned athletics platform for Peninsula School District: district hub (`athletics.psd401.net`), Gig Harbor Tides (`/ghh`), Peninsula Seahawks (`/phs`), and Athletics Studio (`/studio`, the coach CMS) with an MCP server so coaches' AI assistants work as them. Schedules sync read-only from Arbiter. Tier A (public site, student data); owner @krishagel.

**Status that shapes everything:** design approved October 8, 2026, but the app is **not built**. The only real code is the Next.js template starter: `app/layout.tsx`, `app/page.tsx`, and `components/counter.tsx` with its colocated test. Everything else (routes, permission module, data layer, sync, photo ingest, MCP server) is planned. Most of this wiki therefore documents the *contract* from `docs/SPEC.md`, `docs/BRAND.md`, and `AGENTS.md`; treat it as intent, and prefer code once it exists. Excluded from the wiki by `.openwikiignore`: `fixtures/`, `vendor/`, `design/*.dc.html`, `design/assets/photos/`.

## Read order

1. [Current app](architecture/current-app.md): what the starter actually does today.
2. [Planned architecture](architecture/planned-architecture.md): the intended single-app shape and the still-open stack choices.
3. `docs/SPEC.md` and `AGENTS.md` in the repository: the canonical build spec and agent rules. This wiki summarizes them; it does not replace them.
4. The domain, product, and integration pages below, as the task requires.

## Task routing

| Intent | Wiki page | Entry points (today / planned) | Key symbols | Focused tests | Minimal validation |
|---|---|---|---|---|---|
| Edit the existing starter, tooling or tests | [Current app](architecture/current-app.md) | `app/layout.tsx`, `app/page.tsx`, `components/counter.tsx`, `vitest.config.ts`, `eslint.config.mjs` | `RootLayout`, `Home`, `Counter` | `components/counter.test.tsx` | `bun run test components/counter.test.tsx` then `bun run lint && bun run typecheck` |
| Decide where a feature lives; pick stack | [Planned architecture](architecture/planned-architecture.md) | `docs/SPEC.md`, `AGENTS.md`; `docs/PLAN.md` (to be written in Phase 1, not yet present) | permission module (planned) | none yet | doc review only |
| Add a route/page | [Surfaces and routes](product/surfaces-and-routes.md) | `app/` (planned `/ghh`, `/phs`, `/studio`, `/mcp`) | shared themed templates | colocated `*.test.tsx` | `bun run test && bun run build` |
| Roles, publish/takedown, privacy | [Roles, permissions, privacy](domain/roles-permissions-privacy.md) | planned shared server module | `RoleAssignment`, `AuditLog` | write test-first | `bun run test <file>` |
| Schema, migrations, seed | [Data model](domain/data-model.md) | planned DB layer; `fixtures/fall-2026-snapshot.json` (seed, excluded from the wiki) | `Game`, `ScheduleChange`, `Photo` | write test-first | `bun run typecheck` plus focused test |
| Photos, holds, reports | [Photos](domain/photos.md) | planned ingest pipeline | `Photo`, `PhotoReport`, `RosterEntry` | write test-first | `bun run test <file>` |
| Arbiter sync, alerts, external links | [Schedule sync and alerts](integrations/schedule-sync-and-alerts.md) | planned job runner | `ScheduleChange`, `Follower`, `AlertMessage` | write test-first | `bun run test <file>` |
| MCP tools, agents | [MCP and agents](integrations/mcp-server-and-agents.md) | planned `/mcp` | `psd_athletics_*` tools | write test-first, plus MCP eval in CI | `bun run test <file>` |
| Styling, themes, Nexus | [Brand and design system](design/brand-and-design-system.md) | `docs/BRAND.md`, `vendor/nexus/` (read-only, excluded from the wiki) | theme tokens | axe/Playwright (planned) | `bun run test && bun run lint` |
| CI, PR, review | [CI and workflow](operations/ci-and-workflow.md) | `.github/workflows/*.yml`, `.github/CODEOWNERS` | n/a | n/a | `bun run test && bun run lint && bun run typecheck && bun run build` (build conditional on code changes) |
| Phase scope, decisions, questions | [Roadmap and decisions](planning/roadmap-and-decisions.md) | `docs/DECISIONS.md`, `docs/QUESTIONS.md` | n/a | n/a | n/a |

## Validation commands

Use exactly these package scripts (from `package.json`). Each one is a gate in `AGENTS.md`:

```bash
bun install          # install; bun.lock is committed
bun run dev          # local dev server on http://localhost:3000
bun run test         # vitest run; CI gate, and a zero-test repo fails psd-ci
bun run lint         # eslint .; includes test-quality rules
bun run typecheck    # tsc --noEmit
bun run build        # next build; must pass before a PR
```

- Always run `bun run test`, the package script. Never run bare `bun test`, which invokes bun's own runner.
- A PR's evidence bar is tests, lint, typecheck and build all passing, with a failing-then-passing test for bug fixes. UI changes also need a desktop and 390px screenshot.
- Lint blocks committed `.only` and `.skip` tests and assertion-free tests. Do not weaken those rules to get green.

## Page map

- Architecture: [current app](architecture/current-app.md), [planned architecture](architecture/planned-architecture.md)
- Product: [surfaces and routes](product/surfaces-and-routes.md)
- Domain: [roles, permissions, privacy](domain/roles-permissions-privacy.md), [data model](domain/data-model.md), [photos](domain/photos.md)
- Integrations: [schedule sync and alerts](integrations/schedule-sync-and-alerts.md), [MCP server and agents](integrations/mcp-server-and-agents.md)
- Design: [brand and design system](design/brand-and-design-system.md)
- Operations: [CI and workflow](operations/ci-and-workflow.md)
- Planning: [roadmap and decisions](planning/roadmap-and-decisions.md)

## Cross-cutting rules (canonical homes linked)

- Permissions live on the server in one module, shared by the web app and the MCP server; every change is audited with an undo window; agents propose and people publish ([roles](domain/roles-permissions-privacy.md)).
- Arbiter is the source of truth and is never written to; unknown schedule values stay unknown ([sync](integrations/schedule-sync-and-alerts.md)).
- Student privacy: strip photo location data, hold opted-out jersey numbers, no face recognition, never expose student contact, medical or eligibility data, and no student records in the repo, fixtures, tests or logs ([photos](domain/photos.md), [roles](domain/roles-permissions-privacy.md)).
- WCAG 2.1 AA and token-only styling: no hex colors, font families or px spacing in components when a token covers them ([design](design/brand-and-design-system.md)).
- Secrets never go in the repo or in `.env` files in synced folders ([CI and workflow](operations/ci-and-workflow.md)).
- No drag-and-drop page builder and no ParentSquare integration.

## Backlog

- `docs/PLAN.md` does not exist yet; when written, update [planned architecture](architecture/planned-architecture.md) with the chosen DB/ORM, storage, auth, job runner and MCP SDK.
- Once app code appears under `app/` and `lib/` (or similar), document real entry points, symbols and tests; the routing table currently points to planned locations.
- `fixtures/` and `vendor/nexus/` are excluded by `.openwikiignore`; their contents are intentionally undocumented.
- Root `skills/` (OpenWiki agent skill files, `skills/mermaid-diagrams/SKILL.md` and `skills/write-connector/SKILL.md`) and the empty `conversation_history/` directory are agent tooling, not product code; intentionally undocumented.
