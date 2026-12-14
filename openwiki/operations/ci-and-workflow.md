---
type: Operations
title: CI, workflows and PR gates
description: How GitHub Actions gates psd-athletics pull requests through thin callers of PSD401/.github reusable workflows (psd-ci, security-scan, claude-review, openwiki, Dependabot auto-merge), the PR evidence bar, and why CI logic must never be added locally.
tags: [ci, github-actions, standards, pull-requests, codeowners, dependabot]
openwiki:
  roles: [delivery, operations]
  change_kinds: [ci, review-process]
  source_paths: [.github/workflows/psd-ci.yml, .github/workflows/claude-review.yml, .github/workflows/dependabot-auto-merge.yml, .github/workflows/security-scan.yml, .github/workflows/openwiki.yml, .github/CODEOWNERS, .github/dependabot.yml, AGENTS.md, docs/DECISIONS.md, docs/proposals/e2e-ci.md, CLAUDE.md, .openwikiignore]
  invariants: [Workflow files are thin callers of PSD401/.github reusable workflows; never add CI logic here., Tier A requires one human approval other than the author., Zero-test repos fail psd-ci., test:e2e is not part of psd-ci yet.]
  validation_commands: [bun run test, bun run lint, bun run typecheck, bun run build]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-1307a98427393d045f958ba3
    resource: repo://.github/CODEOWNERS
  - id: openwiki-source-79b37831c9c81206da1d88ec
    resource: repo://.github/dependabot.yml
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-05d151258449cebde5213d46
    resource: repo://docs/proposals/e2e-ci.md
  - id: openwiki-source-b27e9feed0debf4beca71a80
    resource: repo://docs/QUESTIONS.md
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# CI, workflows and PR gates

**Consult this page** before changing workflows, review rules, or opening a PR. The repo follows `psd-dev-standards`: Tier A (`a-production`), started from `template-nextjs-app`, bun, MIT licensed, owner @krishagel ([DECISIONS](../../docs/DECISIONS.md) #1–2). Tier A means a PR needs one human approval besides its author. The second approver is still open (question #11). Tier A also calls for E2E smoke tests and monitoring before launch.

## Thin callers, central logic

Every file in `.github/workflows/` is a caller. It declares triggers, the `GITHUB_TOKEN` permissions it grants, and the secrets it passes, then calls a reusable workflow in `PSD401/.github` pinned to a commit SHA. The reusable workflows' internals are not in this repository, so this page describes only what the callers pass and grant. CI logic does not belong here. To change what gates a PR, change the org reusable workflow and bump the pin, not the caller.

| File | Triggers | Delegates to | Notes |
|---|---|---|---|
| `psd-ci.yml` (job `psd-ci`) | `pull_request` | `reusable-psd-ci.yml` at `35a8234…` (`v1.24.0`) | Grants `contents: read` only. The required build gate. |
| `claude-review.yml` (job `claude-review`) | PR `opened`, `synchronize`, `ready_for_review`, `reopened`; not when the actor is `dependabot[bot]` | `reusable-claude-review.yml` at `fee7c33…` (`v1.23.0`) | Grants `id-token: write` for the reusable's claude-code-action OIDC exchange, because the org default is read-only. Passes `BEDROCK_API_KEY`. |
| `claude-review.yml` (job `claude-review-dependabot`) | PRs by `dependabot[bot]` only | `reusable-claude-review-skip.yml` at `35a8234…` (`v1.24.0`) | A no-op with `permissions: {}`. Its job is named `claude-review` so the required `claude-review / claude-review` check still reports. |
| `security-scan.yml` | `pull_request`, `push` to `main`, Monday 09:00 cron, manual | `reusable-security-scan.yml` at `35a8234…` (`v1.24.0`) | Grants `contents: read`. Per AGENTS.md, the license check runs inside this scan. There is no separate `license-check.yml` in this repo. |
| `openwiki.yml` | manual, `push` to `main` ignoring `openwiki/**`, Monday 08:00 cron | `reusable-openwiki.yml` at `35a8234…` (`v1.24.0`), `base_branch: main` | Grants `contents: read` and `pull-requests: read`. Passes `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY`. The reusable writes through the psd-automation App, not `GITHUB_TOKEN`. It refreshes this wiki. |
| `dependabot-auto-merge.yml` | `pull_request` from `dependabot[bot]` | `reusable-dependabot-auto-merge.yml` at `fee7c33…` (`v1.23.0`) | Grants `contents: write` and `pull-requests: write`. Sets `merge_method: squash` and `psd_reusable_pins: true`. See the exception below. |

Each caller's SHA pin carries a `# vX.Y.Z` comment. The pins are not uniform. `claude-review` and the auto-merge caller use `v1.23.0`, while the others use `v1.24.0`. A central change therefore reaches each caller only when its pin is bumped, typically in one PR that edits every caller. The `github-actions` Dependabot ecosystem proposes these bumps (see below).

The `test:e2e` script (`next build && playwright test`) is **not** part of psd-ci yet. psd-ci has no E2E input, and no `reusable-e2e.yml` exists. The proposal in [the E2E CI proposal](../../docs/proposals/e2e-ci.md) and open question 18 in `docs/QUESTIONS.md` track it. Until that lands, Playwright output is pasted into PRs by hand.

```mermaid
flowchart TD
  PR[Pull request opened or updated] --> Actor{Author is dependabot bot?}
  Actor -- no --> Gates[psd-ci, security-scan and claude-review run]
  Actor -- yes --> Skip[claude-review skip job reports the same check name]
  Skip --> AutoCheck{Auto-merge workflow accepts the update?}
  AutoCheck -- yes --> Merge[Auto-merge on green required checks, no approval]
  AutoCheck -- no --> Human[Waits for a human]
  Gates --> Approve[One human approval other than the author, Tier A]
  Approve --> Merge2[Merge]
```

## Dependabot

`.github/dependabot.yml` is managed per PSD standards and has two weekly ecosystems:

- **`github-actions`** at `/`. It has no ignore rules, so major action bumps are proposed like any other update. This is how central pin bumps reach the callers.
- **`bun`** at `/`. Minor and patch updates are grouped into one PR (`minor-and-patch`). Major updates are ignored for every dependency and for `typescript` specifically, because majors are scheduled migration work.

The `bun` ecosystem is deliberate. An npm-ecosystem update would edit `package.json` without `bun.lock`, and psd-ci's frozen-lockfile install correctly rejects that. Ignore rules do not suppress Dependabot security alerts, but the bun ecosystem produces no security-update PRs, so alerts need separate handling. Adding a dependency still requires a reason in the PR body.

### The Dependabot auto-merge exception

`dependabot-auto-merge.yml` turns on auto-merge for a Dependabot PR when every update is a patch to a development dependency, or a patch or minor bump of a PSD401/.github reusable pin. GitHub then merges the PR once required checks pass, with no human approval. Every other Dependabot PR, and every PR a person opens, still waits for a person. The CIO decided this exception on 2026-11-26 ([DECISIONS](../../docs/DECISIONS.md), 2026-11-26 entry 1). Its cost is that those PRs reach `main` on CI alone, and the AI review does not run on Dependabot PRs. Major bumps, other action bumps, production dependencies, and all human PRs keep the normal approval.

The split between the review caller and the skip job exists for one reason. A Dependabot run cannot grant the called workflow's `id-token: write`, so calling `reusable-claude-review.yml` would fail at startup. The skip job keeps the required check reported.

## Commands

```bash
bun install
bun run dev          # localhost:3000
bun run test         # vitest run (CI gate)
bun run lint         # eslint .
bun run typecheck    # tsc --noEmit
bun run build        # must pass before PR
```

Use `bun run test`, not bare `bun test`. `bun run test:e2e` runs `next build && playwright test` and is not gated by psd-ci. See [current app state](../architecture/current-app.md) for config details and focused invocation.

## Gates and what they require

- **psd-ci runs on every PR.** A repo with zero tests fails it, which is why the test suite must always contain tests ([AGENTS.md](../../AGENTS.md)). The repo's suite is Vitest unit tests beside the code plus Playwright specs in `e2e/`. See [test strategy](../testing/test-strategy.md).
- **Tier A approval.** The production ruleset requires one human approval other than the author. The rulesets live in GitHub org settings, not in these files. The E2E proposal records `psd-production` as still in evaluate mode when it was written, so the enforcement state should be checked in GitHub before relying on it.
- **Lint enforces test quality.** `eslint.config.mjs` sets `vitest/expect-expect`, `vitest/no-focused-tests` and `vitest/no-disabled-tests` to error for `**/*.test.{ts,tsx}` and `e2e/**/*.spec.ts`. A test without an assertion, or one that is focused or skipped, fails lint.
- **CODEOWNERS.** `.github/CODEOWNERS` assigns @krishagel to `/.github/`, `/.claude/`, `/.mcp.json`, `/CLAUDE.md`, `/AGENTS.md` and `/vendor/nexus/`. Agent configuration and CI are code, and changes to them need owner review.

## PR expectations

Branch + PR for every change, small and single-purpose. The body follows the org template: purpose, AI disclosure, and evidence (paste test, lint, typecheck and build output). Evidence bar: tests pass, lint clean, typecheck clean, build succeeds. Bug fixes include a failing-then-passing test. UI changes include screenshots at desktop and 390px. Convention changes update `CLAUDE.md` in the same PR, and choices go to `docs/DECISIONS.md` ([roadmap](../planning/roadmap-and-decisions.md)). Changing an existing test's assertion must be declared in the PR body.

## Anti-patterns that fail review

- Deleting or `.skip`-ing a failing test, or assertion-free tests (`vitest/expect-expect`).
- Weakening CI: loosening lint rules, removing gates, or editing `.github/workflows/` to bypass psd-ci. CI logic must live in `PSD401/.github`, not in a local workflow.
- Dependencies without justification; `any`; `@ts-ignore`/`@ts-expect-error` without a comment.
- Fetching in Client Components when a Server Component can.
- Secrets or student records in the repo, `.env` in synced folders ([privacy](../domain/roles-permissions-privacy.md)).

## OpenWiki scope

`.openwikiignore` keeps `fixtures/` (staff names and emails), `design/assets/photos/`, `design/*.dc.html` and `vendor/` out of the generated wiki ([DECISIONS](../../docs/DECISIONS.md) #9). The repo is public ([DECISIONS](../../docs/DECISIONS.md) #3), so everything committed is permanent.

Agent instructions are split by file. `CLAUDE.md` is the context file, and its OpenWiki block points to `AGENTS.md`. `AGENTS.md` says the wiki is optional just-in-time context, that source and tests are authoritative, and that generated `openwiki/` pages should not be hand-edited. Change source or docs and let the scheduled `openwiki.yml` refresh them. Both files are code-owned via CODEOWNERS.
