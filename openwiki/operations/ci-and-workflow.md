---
type: Operations
title: CI, review gates and automation workflows
description: What the GitHub Actions workflows in psd-athletics do, how each is a thin caller of a PSD401/.github reusable workflow pinned by commit SHA, how Dependabot PRs are routed, the OpenWiki refresh, and which checks are or are not required gates.
tags: [ci, github-actions, reusable-workflows, code-review, dependabot, codeowners, openwiki]
openwiki:
  roles: [delivery, operations]
  change_kinds: [ci, review-process]
  source_paths: [.github/workflows/psd-ci.yml, .github/workflows/claude-review.yml, .github/workflows/security-scan.yml, .github/workflows/dependabot-auto-merge.yml, .github/workflows/openwiki.yml, .github/CODEOWNERS, .github/dependabot.yml, AGENTS.md, CLAUDE.md, docs/DECISIONS.md, docs/QUESTIONS.md]
  invariants: [Workflow files are thin callers of PSD401/.github reusable workflows; never add CI logic here., Tier A requires one human approval other than the author once the production ruleset is active., The E2E suite is not in psd-ci and no workflow in this repository runs the infrastructure checks., Zero-test repos fail psd-ci.]
  validation_commands: [bun run test, bun run lint, bun run typecheck, bun run build]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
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
  - id: openwiki-source-b88f05a67b8a24b17755e715
    resource: repo://docs/MCP.md
  - id: openwiki-source-05d151258449cebde5213d46
    resource: repo://docs/proposals/e2e-ci.md
  - id: openwiki-source-b27e9feed0debf4beca71a80
    resource: repo://docs/QUESTIONS.md
  - id: openwiki-source-862443b88cee5adeb9e4ba55
    resource: repo://infra/README.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# CI, review gates and automation workflows

**Consult this page** before changing anything under `.github/`, adding a required check, bumping a reusable workflow pin, or opening a PR. Every check that gates a change is defined outside this repository. The files in `.github/workflows/` only say when to run a check, which reusable to call, and what permissions and secrets to pass. This repository contains no CI logic, and changes that try to add some are against the repository's rules ([AGENTS.md](../../AGENTS.md)).

The repository follows `psd-dev-standards` at Tier A (`a-production`) and is owned by the CIO ([DECISIONS](../../docs/DECISIONS.md), entry 2).

## Workflow inventory

| File and job | Triggers | Calls (pinned by commit SHA) | Caller permissions |
|---|---|---|---|
| `psd-ci.yml` (`CI`, job `psd-ci`) | `pull_request` only | `PSD401/.github` `reusable-psd-ci.yml` at `c911a6a…` (`# v1.27.0`) | `contents: read` |
| `claude-review.yml` (job `claude-review`) | `pull_request` types `opened`, `synchronize`, `ready_for_review`, `reopened`; skipped for same-repo Dependabot PRs | `reusable-claude-review.yml` at `a594985…` (`# v1.29.2`); passes `BEDROCK_API_KEY` | `contents: read`, `pull-requests: write`, `issues: read` |
| `claude-review.yml` (job `claude-review-dependabot`, named `claude-review`) | Same events; runs only for same-repo Dependabot PRs | `reusable-claude-review-skip.yml` at `c911a6a…` (`# v1.27.0`), a no-op | `{}` (none) |
| `security-scan.yml` (`Security Scan`) | `pull_request`, `push` to `main`, Monday 09:00 cron, manual | `reusable-security-scan.yml` at `a594985…` (`# v1.29.2`) | `contents: read` |
| `dependabot-auto-merge.yml` (`Dependabot auto-merge`) | `pull_request`, only when the author is `dependabot[bot]` | `reusable-dependabot-auto-merge.yml` at `a594985…` (`# v1.29.2`); `merge_method: squash`, `psd_reusable_pins: true` | Workflow `{}`; job `contents: write`, `pull-requests: write` |
| `openwiki.yml` (`OpenWiki Update`) | Manual; `push` to `main` except paths under `openwiki/**`; Monday 08:00 cron | `reusable-openwiki.yml` at `a594985…` (`# v1.29.2`), `base_branch: main`; passes `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY` | `contents: read`, `pull-requests: read` |

There is no `license-check.yml` in this checkout. [AGENTS.md](../../AGENTS.md) says the `security-scan` run includes the license check, so the license check is part of that reusable. Its behavior cannot be read from this repository.

```mermaid
flowchart TD
  PR["Pull request event"] --> CI["psd-ci caller (reusable pinned v1.27.0)"]
  PR --> SEC["security-scan caller (reusable pinned v1.29.2)"]
  PR --> DEP{"Author and actor are Dependabot, same repo?"}
  DEP -- "no" --> REV["claude-review reusable (human PRs)"]
  DEP -- "yes" --> SKIP["claude-review no-op job with the same check name"]
  PR --> AM{"Author is Dependabot?"}
  AM -- "yes" --> AUTO["dependabot-auto-merge reusable"]
```

Caption: how one pull request fans out to the CI, security, review and auto-merge callers. The routing for Dependabot PRs lives in `claude-review.yml` and `dependabot-auto-merge.yml`; the checks themselves run in the reusables.

## What each workflow is responsible for

**psd-ci.** The CI gate. It runs on pull requests only, not on pushes to `main`. What it enforces is defined in the reusable, which this repository cannot read. Two behaviors are documented in the repository: a repository with zero tests fails psd-ci ([AGENTS.md](../../AGENTS.md)), and its install is frozen-lockfile, so a `package.json` change without a matching `bun.lock` change is rejected ([dependabot.yml](../../.github/dependabot.yml)). psd-ci has no Postgres service, and the app's tests run against in-process PGlite instead ([DECISIONS](../../docs/DECISIONS.md), entry 13).

**Claude review.** An AI review of human-opened pull requests. From reusable v1.27.0 the review posts its comments with the job's `GITHUB_TOKEN`, so the caller grants `pull-requests: write` and no longer needs `id-token: write`. The CIO's security review on 2026-12-18 led to that change. The job's `if` expression excludes only pull requests whose author and actor are both `dependabot[bot]` and whose head is in this repository. Any other pull request goes to the review reusable, and the reusable fails rather than skipping. A Dependabot-authored branch pushed from a fork is therefore reviewed, not skipped. The skip job reports the same `claude-review` check name, so a required context for `claude-review / claude-review` still gets a result on Dependabot PRs. Keep that job name if the file is edited.

**Security scan.** Runs on pull requests, on pushes to `main`, weekly, and on demand. Its contents come from the reusable. [AGENTS.md](../../AGENTS.md) names the license check as part of it.

**Dependabot auto-merge.** Only Dependabot-authored PRs reach the reusable, which turns on auto-merge with squash. The caller passes `psd_reusable_pins: true`. Eligibility is decided in the reusable, not here. The repository's decision record ([DECISIONS](../../docs/DECISIONS.md), 2026-11-26, entry 1) states the rule: every update is a patch to a development dependency, or a patch or minor bump of a PSD401/.github reusable pin; Dependabot wrote and signed every commit; and `main` enforces a required status check. GitHub then merges once the required checks pass. Every other PR still waits for a person.

**OpenWiki update.** Refreshes `openwiki/`. The caller's own token is read-only, and the reusable writes through the `psd-automation` GitHub App, whose private key is passed as a secret. The workflow's comment says the resulting docs PR is auto-merged and that pushes touching only `openwiki/**` are ignored to avoid a loop. The auto-merge for that PR is implemented in the reusable and is not visible here. Do not hand-edit generated pages. Change the source or the canonical docs and let this workflow refresh them ([AGENTS.md](../../AGENTS.md)).

## Dependency and action updates

`dependabot.yml` opens weekly update PRs for two ecosystems:

- **`github-actions`.** Default cooldown of 7 days before a new release is proposed. The `PSD401/.github/*` reusables are excluded from the cooldown, so central pin bumps are proposed as soon as they are released. Dependabot must match that exclusion case-sensitively, which is why the entry is written in the same form as the `uses:` lines.
- **`bun`.** Not the npm ecosystem. An npm update would edit `package.json` without `bun.lock`, which psd-ci's frozen-lockfile install rejects. The trade-off, recorded in the file, is that the bun ecosystem does not open security-update PRs. Dependabot alerts still arrive, and ignore rules do not suppress them. Minor and patch updates are grouped into one PR. All major updates are ignored, including every `typescript` major, so majors are scheduled migration work.

Pins are commit SHAs with a version comment, not branch names. A central change reaches this repository when the pin is bumped in each caller in one PR. The callers are not all on the same release today: `psd-ci` and the Claude review skip job are at v1.27.0, and the other callers are at v1.29.2. Keep that in mind when bumping, because a partial bump leaves mixed versions across the required checks.

## Required gates and what is not gated

Which checks are required is set in repository rulesets. This checkout does not contain them, so confirm the live configuration in the repository's settings before relying on it.

| Control | Status | Evidence in this repository |
|---|---|---|
| `psd-ci` | The CI gate. Its name and rules come from the reusable. | `psd-ci.yml`; [AGENTS.md](../../AGENTS.md) describes `bun run test` as the CI gate |
| `claude-review / claude-review` | Named as required for production repositories. Dependabot PRs get a passing result from the skip job. | Comment in `claude-review.yml` |
| Human approval | Tier A needs one human approval other than the author, once the production ruleset is active. Who the second approver is remains open. | [DECISIONS](../../docs/DECISIONS.md), entry 2; [QUESTIONS](../../docs/QUESTIONS.md), question 11 |
| Code owner review | CODEOWNERS routes `.github/`, `.claude/`, `.mcp.json`, `CLAUDE.md`, `AGENTS.md` and `vendor/nexus/` to the CIO. Whether an approval is enforced for those paths depends on the ruleset. | `.github/CODEOWNERS` |
| `security-scan` | Runs on every PR. Whether it is required is set in the ruleset, not in this repository. | `security-scan.yml` |
| Dependabot auto-merge | Depends on a required status check on `main`. Merges without human approval, by the CIO's decision of 2026-11-26. | [DECISIONS](../../docs/DECISIONS.md), entry 1 under 2026-11-26 |

**Not gates, even though the work exists:**

- **The E2E suite.** `bun run test:e2e` runs `next build` and then Playwright with axe at desktop and 390px widths. It is not part of psd-ci or any other workflow. A reusable E2E workflow was proposed but is not built, and the question is open with Technology Services ([QUESTIONS](../../docs/QUESTIONS.md), question 18; [proposal](../../docs/proposals/e2e-ci.md)). Until then, Playwright output is pasted into PR evidence.
- **Infrastructure checks.** Terraform formatting, validation, tflint and Checkov were run locally. No workflow runs them. The org's reusable IaC workflow does not exist yet, and [infra/README.md](../../infra/README.md) says CI does not run these checks. No workflow in this repository applies Terraform either. The deploy path depends on a reusable that is not yet in `PSD401/.github`.
- **MCP scanning and evals.** [MCP documentation](../../docs/MCP.md) lists `mcp-scan` and an eval suite as needing the org's reusable workflow. Neither runs in CI today.

## Commands and PR evidence

```bash
bun install
bun run dev          # localhost:3000
bun run test         # vitest run (CI gate)
bun run lint         # eslint .
bun run typecheck    # tsc --noEmit
bun run build        # must pass before PR
bun run test:e2e     # next build + Playwright; not in CI, paste output in the PR
```

Use `bun run test`, not bare `bun test`, which is Bun's own runner. Every change goes through a branch and a PR. The PR body follows the org template: purpose, AI disclosure, and pasted test, lint, typecheck and build output. A bug fix includes a test that fails before the fix and passes after it. A UI change includes screenshots at desktop and 390px. Convention changes update `CLAUDE.md` in the same PR, and choices go to `docs/DECISIONS.md`.

## Changing workflows safely

- Do not weaken a gate: do not remove or rename a required check, loosen lint or test rules to get green, or edit `.github/workflows/` to route around psd-ci. These are listed as review failures in [AGENTS.md](../../AGENTS.md).
- Keep workflow files thin. Put new behavior in a reusable in `PSD401/.github`, and the repository only calls it.
- Keep the `claude-review` skip job's name and its `if` in sync with the review job's `if`. A mismatch leaves Dependabot PRs without a result for the required context, or sends a fork PR past review.
- Bump every caller's pin in one PR, and note any intentional mismatch in the PR body.
- Changes under `.github/` need the CIO's review through CODEOWNERS.
- Record a new gate or a changed automation rule in `docs/DECISIONS.md` in the same PR.

Related: [Quickstart](../quickstart.md) for the repository's shape and commands; [Current app](../architecture/current-app.md) for what the CI callers cover; [Roles, permissions and privacy](../domain/roles-permissions-privacy.md) for why a PR review gate matters for student data; [Roadmap and decisions](../planning/roadmap-and-decisions.md) for the open questions on approvers and the E2E workflow.
