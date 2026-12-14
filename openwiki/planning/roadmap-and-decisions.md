---
type: Roadmap
title: Roadmap, decisions and open questions
description: Current status of the eight PSD Athletics build phases, the decisions recorded in docs/DECISIONS.md with their dates and supersessions, and the open district questions in docs/QUESTIONS.md that must be asked before changing behavior.
tags: [roadmap, phases, decisions, open-questions, status]
openwiki:
  roles: [workflow, repository]
  change_kinds: [planning]
  source_paths: [docs/SPEC.md, docs/KICKOFF.md, docs/DECISIONS.md, docs/QUESTIONS.md]
  invariants: [Phases 1-2 run on fixtures so public sites work before Arbiter access., Questions for the district go in docs/QUESTIONS.md and choices in docs/DECISIONS.md in the same PR.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-f5fbab601cec7b26babc0562
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.test.ts
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-a32521a3e798a0a5f69faad2
    resource: repo://docs/PLAN.md
  - id: openwiki-source-05d151258449cebde5213d46
    resource: repo://docs/proposals/e2e-ci.md
  - id: openwiki-source-b27e9feed0debf4beca71a80
    resource: repo://docs/QUESTIONS.md
  - id: openwiki-source-8aa1a7b3a159d53ea0b8e43b
    resource: repo://drizzle/0000_initial_schema.sql
  - id: openwiki-source-8505c4ede282a39f4e898e17
    resource: repo://e2e/smoke.spec.ts
  - id: openwiki-source-862443b88cee5adeb9e4ba55
    resource: repo://infra/README.md
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-b13cdfaed952f1156982ff8f
    resource: repo://lib/alerts/alerts.test.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-431974dd71e3febe1360cc08
    resource: repo://lib/auth/domain.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-859bdb44208ce88fbb63e426
    resource: repo://lib/data/queries.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-745ccbaad60e172f51298ea9
    resource: repo://lib/mcp/server.test.ts
  - id: openwiki-source-bf759e5fd850d1e61da29c3b
    resource: repo://lib/mcp/server.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-20d9ca084456506265518609
    resource: repo://lib/permissions/load-actor.test.ts
  - id: openwiki-source-eba5cebb576e20e03fda59de
    resource: repo://lib/photos/albums.ts
  - id: openwiki-source-6c048e4f7c89780e17cd2617
    resource: repo://lib/photos/ingest.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
  - id: openwiki-source-473f90618eb7a29163e2c2d5
    resource: repo://lib/studio/team-content.ts
  - id: openwiki-source-e9c8726a858e5a9789f6d82d
    resource: repo://scripts/db-migrate.ts
  - id: openwiki-source-919c449abaee368e1ca5c9bf
    resource: repo://scripts/seed.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Roadmap, decisions and open questions

**Consult this page** to know what is built, what is still blocked, and which settled decisions a change must respect. Design was approved on Oct 8, 2026 (SPEC). The app now exists and most phases are built, but the Arbiter sync and the launch are not. For the code as it stands, see [current app structure](../architecture/current-app.md); for the target design, see [planned architecture](../architecture/planned-architecture.md).

Decision numbers below refer to the numbered entries in `docs/DECISIONS.md`. Where a later entry changes an earlier one, both are named.

## Phase status (SPEC §11)

| # | Phase | Status | Notes and where to read more |
|---|---|---|---|
| 1 | Foundation: themes as tokens, data model, seed, Google sign-in, Playwright and axe | Built | Themes and seed: DECISIONS 17–23. Sign-in: DECISIONS 24–26. The [data model](../domain/data-model.md) is in place. The Playwright suite exists but no CI workflow runs it (see Open questions, item 18). |
| 2 | Public sites, read-only, driven by fixtures | Built | Hub, school home, schedule, team, game-day, staff and families pages: DECISIONS 27–62. Ticket and Watch buttons still wait for per-event links (QUESTIONS 9). |
| 3 | [Arbiter sync](../integrations/schedule-sync-and-alerts.md) | Not built | No Arbiter client or change-diff code exists. `jobs/` holds only `deliver-alerts.ts`, and the `schedule_change` table from the plan is not in `lib/db/schema.ts`. Blocked on QUESTIONS 1. |
| 4 | Studio core: Today, team pages, roster, stories, people and roles, audit log | Built | DECISIONS 70–85 and 76–80. The Studio agent, the coach onboarding checklist and the migration agent are not built (DECISIONS 85). See [roles, permissions and privacy](../domain/roles-permissions-privacy.md). |
| 5 | [Photos](../domain/photos.md) | Built | DECISIONS 86–102. Jersey-number and photo-release checks are not built and wait on QUESTIONS 4. |
| 6 | Alerts | Built, texts off | DECISIONS 103–106. The outbox and sender code exist, but nothing queues change or final messages yet. Texting waits for carrier registration (DECISIONS 113–114). |
| 7 | [MCP server](../integrations/mcp-server-and-agents.md) | Built | DECISIONS 109–113. Seven tools at `/mcp`. Assistants act with their person's full access (DECISIONS 112). Gateway placement is still open (QUESTIONS 16, 28). |
| 8 | Migration and launch: content from school sites and PlayOn, redirects, accessibility audit, load test | Not started | Production AWS was applied on 2026-10-09 (DECISIONS 116), but sign-in cannot work until a real Google OAuth client replaces the placeholder (QUESTIONS 17). The district-network DNS record is still open (QUESTIONS 29). No content import exists in the repo. |

Operational detail for phases 6–8 is in [infrastructure and jobs](../operations/infrastructure-and-jobs.md) and [local development](../operations/local-development.md).

## Kickoff sequence (`docs/KICKOFF.md`)

The kickoff asked for four steps: write `docs/PLAN.md` as its own PR, add needs to `docs/QUESTIONS.md`, build Phase 1 in small PRs (replacing the template counter), and start Phase 2 with the hub and the Gig Harbor home at 390px. Steps 1–4 are complete (DECISIONS 13–23 and 27–35, and PLAN §4). The kickoff's rule not to provision cloud or buy anything no longer applies, since infrastructure was approved and applied on 2026-10-09 (DECISIONS 107 and 116).

## Decisions on record

These are the decisions a change must respect. Read the full entry in `docs/DECISIONS.md` before reversing one.

**Repository and hosting (2026-10-08, DECISIONS 1–12).**
- The repo is `psd401/psd-athletics`, created from `template-nextjs-app`, classified Tier A, and public (DECISIONS 1–3). Because it is public, student data and secrets must never be committed (DECISIONS 3). Student photos are cleared for use (DECISIONS 12).
- The app is one Next.js project, not a monorepo, so the public sites, Studio and MCP server share one permission module (DECISIONS 4).
- Nexus is vendored at commit `4f0358a` (DECISIONS 6). School themes are tokens layered on Nexus, pending sign-off (DECISIONS 7; QUESTIONS 13).
- MCP tool names follow `psd_<system>_<resource>_<verb>` (DECISIONS 8). `mcp-server` in the repo properties is set to `true` (DECISIONS 11; set 2026-12-09, after `server.json` and `docs/MCP.md` landed with the server).

**Build stack (2026-10-08, DECISIONS 13–16).**
- Postgres with Drizzle and committed SQL migrations. PGlite runs in-process when `DATABASE_URL` is unset, so development, Vitest and Playwright need no database server (DECISIONS 13; PLAN §2).
- Better Auth replaces Auth.js (DECISIONS 14). The Better Auth decision was approved on 2026-10-08 (QUESTIONS 21, closed).
- Missing data renders as missing: buttons, stories and alert forms stay hidden or disabled until the data or phase exists (DECISIONS 15). Public pages render per request in Phase 2 (DECISIONS 16).

**Sign-in and domain (DECISIONS 24–26, 82).** Studio access is limited to `psd401.net` through three checks: Google's `hd` option, `validateUserInfo` on each sign-in, and a session-creation hook. The rule lives in one function. Sign-up is off, so person rows come only from an AD or a Google sign-in (DECISIONS 82).

**Public-site behavior (DECISIONS 27–62, 65–66).** Key settled points:
- Missing scores or venues are shown as missing (DECISIONS 20, 44).
- The hub ticker shows losses as well as wins (DECISIONS 29).
- Sites show no coach or athletics-office email addresses (DECISIONS 65, which supersedes DECISIONS 52).
- Away venues come only from Arbiter (DECISIONS 39).
- Team and school links use confirmed URLs only (DECISIONS 46–47).

**Studio, people and stories (DECISIONS 70–85).**
- A single `can(actor, action, scope)` function governs Studio and MCP actions. Agents carry the connecting person's grants (DECISIONS 70).
- Every change is audited with before and after snapshots and can be undone for 30 minutes (DECISIONS 71).
- Roster names must be "first name, last initial" (DECISIONS 74), and roster entries stay off the site until published (DECISIONS 63, 74).
- Stories are drafts until a head coach or AD publishes them, and story bodies are plain text (DECISIONS 76, 78).
- Access ends when a role assignment ends (DECISIONS 70, 83).

**Photos (DECISIONS 86–102).**
- Uploads are re-encoded with `sharp`, which drops all camera metadata, including location. The camera's original file is not kept, which departs from SPEC §7 (DECISIONS 86).
- Photo bytes are served only through `app/media`, and only for public published photos (DECISIONS 87).
- Uploads from people who cannot publish albums are held for the coach (DECISIONS 88).
- A family report hides a photo immediately, and the coach or AD decides whether it returns (DECISIONS 89, 96).
- Publishing requires an image description for every photo (DECISIONS 88).
- Feed posts go live when posted by a person with `feed.post`. An AI agent's post waits as a draft (DECISIONS 99, superseded for assistants by DECISIONS 112).

**Alerts (DECISIONS 103–106).** Following needs no account, only a contact and a six-digit confirmation code. Email goes through AWS SES. Quiet hours run from 9 pm to 7 am Pacific. Texts wait for carrier registration.

**Infrastructure and AWS (DECISIONS 107–117).**
- The site runs as one ECS Fargate container behind an ALB with WAF. RDS PostgreSQL runs single-AZ with no NAT gateway (DECISIONS 107, 114).
- Texts share psd-eoc's End User Messaging pool and opt-out list, which carries the risks recorded in DECISIONS 114. A separate athletics number would need a variable change and its own registration.
- Terraform was applied on 2026-10-09 (DECISIONS 116). The placeholder Google secrets have not been replaced yet.
- On 2026-12-13 the AWS account id was removed from the repo. `aws_account_id` and `sms_origination_identity_arn` have no defaults and are set outside git (DECISIONS 117). The account id stays in git history, which the CIO accepted as a risk.

**MCP and agents (DECISIONS 109–112).** The MCP server at `/mcp` uses OAuth through Better Auth's MCP plugin. Its seven tools are `teams_list`, `schedule_get`, `drafts_list`, `story_draft`, `roster_update`, `feed_post` and `content_publish`. Two earlier rules no longer hold:
- DECISIONS 109 said `psd_athletics_content_publish` never publishes. DECISIONS 112 supersedes this: it publishes when the person may.
- DECISIONS 109 made change tools dry-run by default. DECISIONS 112 removed the dry-run default.

The "agents propose; people publish" rule in CLAUDE.md was changed in the same PR (DECISIONS 112). Assistants still cannot upload media or share to social accounts (DECISIONS 109). Read [MCP server and agents](../integrations/mcp-server-and-agents.md) before changing agent behavior.

**Repo workflow (2026-11-26).** The Dependabot auto-merge workflow merges without a human approval only for patch updates to development dependencies and for patch or minor bumps of PSD401/.github reusable-workflow pins. Those PRs must pass required checks, and the AI review does not run on them. Every other PR still needs a person's approval (see `.github/workflows/dependabot-auto-merge.yml`).

Decisions change only through the same PR that changes the build, in `docs/DECISIONS.md` (header of that file).

## Open questions

Owners and full text are in `docs/QUESTIONS.md`. Items that block a behavior change are listed first. Each row links to the wiki page that owns the area.

| # | Question | Blocks | Owning page |
|---|---|---|---|
| 1 | How Arbiter data is obtained (API, partner feed or ICS). Entity IDs are settled: 8486 is Gig Harbor, 17802 is Peninsula. | Phase 3 sync and away venues | [schedule sync and alerts](../integrations/schedule-sync-and-alerts.md) |
| 17 | Google OAuth client for dev and production. Its placeholder secrets are in place, but the client does not exist yet. | Every sign-in in production | [infrastructure and jobs](../operations/infrastructure-and-jobs.md) |
| 29 | Internal split-horizon DNS needs an `athletics` CNAME to the load balancer. Browsers on the district network get a certificate error. | Access from the district network | [infrastructure and jobs](../operations/infrastructure-and-jobs.md) |
| 27 and 3 | Athletics' own carrier registration on psd-eoc's number, and the SMS budget. Email is answered (SES). | Text alerts | [schedule sync and alerts](../integrations/schedule-sync-and-alerts.md) |
| 4 | Where photo-release opt-outs live and whether rosters carry jersey numbers. | Photo-release holds (Phase 7 agent work) | [photos](../domain/photos.md) |
| 5 | Source of coaching assignments. Until it is known, assignments are entered by hand. | Automatic role assignment | [roles, permissions and privacy](../domain/roles-permissions-privacy.md) |
| 16 and 28 | Whether the MCP server sits behind the planned gateway, and whether MCP-3 review, client registration and CI scanning are required before production. | MCP launch policy | [MCP server and agents](../integrations/mcp-server-and-agents.md) |
| 18 | A reusable E2E workflow in `PSD401/.github`, so the Playwright smoke tests can block merges. The proposal is in `docs/proposals/e2e-ci.md`. | Merge gate for UI tests | [CI and workflow](../operations/ci-and-workflow.md) |
| 11 | A second Tier A human approver. | Merging Tier A PRs | [CI and workflow](../operations/ci-and-workflow.md) |
| 9 | PlayOn contract end dates and GoFan and NFHS event mapping. | Per-game Tickets and Watch links | [schedule sync and alerts](../integrations/schedule-sync-and-alerts.md) |

Other items still marked open in `docs/QUESTIONS.md` are 6, 7, 8, 10, 13, 14, 15, 22, 23, 24 and 25. QUESTIONS 2 (hosting) and 26 (Terraform location and account) are answered in practice by DECISIONS 107, 116 and 117, but their status in `docs/QUESTIONS.md` still needs updating. QUESTIONS 8 (Spanish) matters because the EN · ES toggle is not built. QUESTIONS 13 (sign-off on school-themed tokens) is still pending, although the themed sites are built.

## Before changing behavior

- Changing how Arbiter data is read, or adding a sync, needs QUESTIONS 1 answered and the sync rules in SPEC §6 reconfirmed.
- Changing sign-in or the `psd401.net` rule needs a DECISIONS entry (DECISIONS 24, 82).
- Changing photo stripping, holds or serving needs a DECISIONS entry, because DECISIONS 86 already departs from SPEC §7.
- Changing agent permissions needs a DECISIONS entry, because DECISIONS 112 changed the agent model.
- Adding texting or changing the shared number needs QUESTIONS 27 and DECISIONS 114.
- Adding a new public surface or route needs a check against the product intent in [surfaces and routes](../product/surfaces-and-routes.md).

For the day-to-day workflow, see the [quickstart](../quickstart.md).
