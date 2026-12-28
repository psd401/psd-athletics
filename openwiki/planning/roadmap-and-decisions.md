---
type: Roadmap
title: Roadmap, decisions and open questions
description: Status of the eight build phases for the PSD Athletics platform as evidenced by code (Phases 1, 2, 4, 5, 6 and 7 built; Arbiter sync and launch not started), the decision log in docs/DECISIONS.md with deciding roles, and the open questions in docs/QUESTIONS.md with their status as written there.
tags: [roadmap, phases, decisions, open-questions, status]
openwiki:
  roles: [workflow, repository]
  change_kinds: [planning]
  source_paths: [docs/SPEC.md, docs/KICKOFF.md, docs/DECISIONS.md, docs/QUESTIONS.md]
  invariants: [Phases 1-2 run on fixtures so public sites work before Arbiter access., Questions for the district go in docs/QUESTIONS.md and choices in docs/DECISIONS.md in the same PR.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-b88f05a67b8a24b17755e715
    resource: repo://docs/MCP.md
  - id: openwiki-source-a32521a3e798a0a5f69faad2
    resource: repo://docs/PLAN.md
  - id: openwiki-source-b27e9feed0debf4beca71a80
    resource: repo://docs/QUESTIONS.md
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-8aa1a7b3a159d53ea0b8e43b
    resource: repo://drizzle/0000_initial_schema.sql
  - id: openwiki-source-8505c4ede282a39f4e898e17
    resource: repo://e2e/smoke.spec.ts
  - id: openwiki-source-af576ffe690517e34af2b19f
    resource: repo://infra/envs/prod/variables.tf
  - id: openwiki-source-2c8d24606babe0b3d484dc73
    resource: repo://infra/modules/athletics/jobs.tf
  - id: openwiki-source-d17598ab33846886a152857b
    resource: repo://infra/modules/athletics/sms.tf
  - id: openwiki-source-2faeb7de483271faff7db5a4
    resource: repo://infra/modules/athletics/variables.tf
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-b13cdfaed952f1156982ff8f
    resource: repo://lib/alerts/alerts.test.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-431974dd71e3febe1360cc08
    resource: repo://lib/auth/domain.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-ff09854afea75be996e259f2
    resource: repo://lib/db/seed.ts
  - id: openwiki-source-745ccbaad60e172f51298ea9
    resource: repo://lib/mcp/server.test.ts
  - id: openwiki-source-729730dfdc4b20a97e407f3e
    resource: repo://lib/mcp/tools.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-6c048e4f7c89780e17cd2617
    resource: repo://lib/photos/ingest.ts
  - id: openwiki-source-50a18d054b596a7ed0eeffb0
    resource: repo://next.config.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
  - id: openwiki-source-716cf2514c3f8b7de53302c3
    resource: repo://styles/themes.css
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Roadmap, decisions and open questions

**Consult this page** to know which build phase the code has reached, which decisions shape it, and which district questions still block work. The canonical documents are [`docs/SPEC.md`](../../docs/SPEC.md) (phases in §11), [`docs/PLAN.md`](../../docs/PLAN.md) (task list), [`docs/DECISIONS.md`](../../docs/DECISIONS.md) and [`docs/QUESTIONS.md`](../../docs/QUESTIONS.md). This page summarizes them and checks each phase against the code. Where the code and a document diverge, the divergence is listed under [Where code and docs diverge](#where-code-and-docs-diverge).

**Status as of the repository state.** The design was approved on 2026-10-08, and the app has since been built well beyond the foundation. The repository's `AGENTS.md` and `README.md` still say the app is not built; that wording is stale. For the current module and route map, see [current app](../architecture/current-app.md).

## Phase status (SPEC §11, PLAN §4)

| # | Phase | Status in code | Evidence | Still open or blocked by |
|---|---|---|---|---|
| 1 | Foundation: themes as tokens, data model, seed, Google sign-in, Playwright and axe | **Built** | `styles/themes.css`, `drizzle/0000_initial_schema.sql`, `lib/db/seed.ts`, `lib/auth/domain.ts`, `e2e/smoke.spec.ts`, `playwright.config.ts` | The E2E suite is not in a CI gate; QUESTIONS 18. Studio is built with Nexus CSS classes, not the Nexus React bundle, because of React 18 (QUESTIONS 15). |
| 2 | Public sites, read-only (hub, school homes, schedule, team pages, staff, families, game-day page) | **Built on fixtures** (PLAN §4 lists tasks 2.1 to 2.8) | `app/page.tsx`, `app/[school]/**`, `app/families/page.tsx`, `app/api/calendar/[feed]/route.ts` | Ticket and stream links per game (QUESTIONS 9, 20); translation (QUESTIONS 8); marquee rule (QUESTIONS 22); families link targets (QUESTIONS 23); Peninsula results (QUESTIONS 24); Fish Bowl record (QUESTIONS 25). |
| 3 | Arbiter sync | **Not built** | No sync job in `jobs/` (only `jobs/deliver-alerts.ts`); no Arbiter client in `lib/`; `schedule_change` table is defined in `lib/db/schema.ts` with no writer. | Arbiter data access (QUESTIONS 1). |
| 4 | Studio core: team pages, roster, stories, people and roles, audit log | **Built** | `lib/permissions/index.ts` (`can()`), `lib/audit/index.ts`, `app/studio/teams`, `app/studio/stories`, `app/studio/people`, `app/studio/activity`, `drizzle/0001_roster_publish.sql` | Coaching-assignment source (QUESTIONS 5). The coach onboarding checklist and the migration agent are not built ([DECISIONS 85](../../docs/DECISIONS.md)). |
| 5 | Photos: ingest, albums, lightbox, team feed, sideline posting, reports, AD media view | **Built** (WebP only; see divergences) | `lib/photos/ingest.ts`, `lib/photos/storage.ts`, `lib/photos/s3-storage.ts`, `app/media/[photo]/[size]/route.ts`, `app/studio/photos`, `lib/feed/posts.ts` | Photo-release opt-out source (QUESTIONS 4). Jersey-number check, AI picks and official social posting are not built. |
| 6 | Alerts: follow a team, SMS and email, change and final notifications | **Built, but nothing queues schedule changes or finals** | `app/alerts/**`, `lib/alerts/outbox.ts`, `lib/alerts/ses-sender.ts`, `lib/alerts/eum-sender.ts`, `jobs/deliver-alerts.ts`, `infra/modules/athletics/jobs.tf` | No caller of `queueGameChange` or `queueFinal` outside tests (waits on Phase 3). Texts stay off until `sms_origination_identity_arn` is set. SMS provider and budget (QUESTIONS 3, 27). |
| 7 | MCP server and agent access | **Built** (seven `psd_athletics_*` tools) | `app/mcp/route.ts`, `lib/mcp/server.ts`, `lib/mcp/tools.ts`, `lib/mcp/connection.ts`, `e2e/mcp.spec.ts`, `server.json`, `docs/MCP.md` | Gateway placement, mcp-scan and eval suite in CI, dynamic client registration (QUESTIONS 16, 28). Built-in Studio, Sync and Comms agents from SPEC §8 are not built. |
| 8 | Migration and launch: content from the school sites and PlayOn, redirects, accessibility audit, load test | **Not started in code** | `next.config.ts` has no redirects; no content-import tooling exists in `scripts/`. | Launch depends on Phase 3 and on the open questions below, including Google OAuth client credentials (QUESTIONS 17) and the internal DNS record (QUESTIONS 29). |

The phase table is the status of the code. Individual tasks inside a phase may be marked differently in `docs/PLAN.md` §4 (for example, the sideline posting and the feed items under Phase 5).

## Kickoff sequence (`docs/KICKOFF.md`)

The kickoff asked for four steps in order, all of which are now reflected in the repository: write `docs/PLAN.md` as its own change; add needs to `docs/QUESTIONS.md`; build Phase 1 in small changes; then start Phase 2 with the hub and the Gig Harbor home. The kickoff also says not to provision cloud infrastructure or buy anything until hosting is confirmed. That constraint was later lifted by the AWS decisions in the log (DECISIONS 107 to 117).

## Build plan decisions that shape the phases (`docs/PLAN.md` §2)

- **One Next.js app.** The public sites, the Studio and `/mcp` share one permission module (`lib/permissions/`) and one database client.
- **PostgreSQL with Drizzle ORM**, with committed SQL migrations. PGlite runs in process when `DATABASE_URL` is unset, so dev, Vitest and Playwright need no database server.
- **Better Auth instead of Auth.js.** This departs from the suggestion in the repo's `CLAUDE.md` and was approved (DECISIONS 14; QUESTIONS 21).
- **Job handlers are plain functions in `jobs/`**, run with `bun run job <name>`. PLAN §2 says the Arbiter sync runs every 15 minutes between 6 AM and 10 PM. The only schedule in Terraform is the alert drain, at `rate(5 minutes)`, which is what `infra/modules/athletics/variables.tf` sets.
- **Photos go to S3** behind a storage interface, with a local folder for development. The code path that serves them is `app/media/[photo]/[size]`.

## Decisions on record (`docs/DECISIONS.md`)

`docs/DECISIONS.md` is the decision log; it is numbered 1 to 117 across dated sections, plus a 2026-11-26 section with one entry. The table lists the decisions that change how the system behaves or is run. Deciders are given by role. Where the log does not name a decider, the entry is recorded as "a staff member".

| Date | Decision | Decided by (role) | Log entries |
|---|---|---|---|
| 2026-10-08 | Repository from `template-nextjs-app`, Tier A, public after the publication checklist, one Next.js app, bun, Vitest and ESLint, Playwright and axe in Phase 1, Nexus vendored at commit `4f0358a`, MCP names `psd_<system>_<resource>_<verb>`, OpenWiki caller, CODEOWNERS on agent config and workflows. | Repository owner: the CIO for visibility (entry 12); a staff member for the rest | 1 to 11 |
| 2026-10-08 | Visibility public; student photos of athletes kept in the repo. | The CIO (2026-10-08) | 3, 12 |
| 2026-10-08 | Stack for open slots: Postgres and Drizzle, PGlite fallback, S3 for photos, scheduled job handlers, official TypeScript MCP SDK. | A staff member (plan review) | 13 |
| 2026-10-08 | Better Auth instead of Auth.js. | The CIO (2026-10-08) | 14 |
| 2026-10-08 | Missing data shows as missing: no Tickets, Watch or Directions buttons without links; stories hidden when empty; alert forms disabled until Phase 6. Public pages render per request in Phase 2. | A staff member (plan review) | 15, 16 |
| 2026-10-08 | School themes are tokens in `styles/themes.css` layered on Nexus; a Vitest check blocks raw hex colors in components. Live red is `#D62F33` for contrast. | A staff member (task 1.2) | 17 to 19 |
| 2026-10-08 | Snapshot mapping: scored games are `final`, "in progress" is `live`; the seed runs only on an empty database. | A staff member (task 1.4) | 20 to 23 |
| 2026-10-08 | Sign-in limited to `psd401.net` by three checks; `BETTER_AUTH_SECRET` required in production. | A staff member (task 1.5) | 24 to 26 |
| 2026-10-08 | Google OAuth client is a runbook entry in `psd-gcp-infra`; away venues come from Arbiter only; PRs stay stacked. | A staff member (plan review) | 38 to 40 |
| 2026-10-08 | School links (GoFan, NFHS Network, BSN Sideline, ArbiterLive, Puget Sound League) are live in the site. | A staff member | 46, 47 |
| 2026-10-09 | No athletics-office email addresses or phone numbers on public pages; contacts stay in the database. | The CIO (2026-10-09) | 65 |
| 2026-10-09 | Permissions and audit (Phase 4): one `can()` function; every change audited with before and after; 30-minute undo; role-scoped grants that end when an assignment ends. | A staff member (Phase 4 design) | 70 to 75 |
| 2026-10-09 | Stories are drafts until a publisher publishes them; story bodies are plain text. | A staff member (Phase 4) | 76 to 80 |
| 2026-10-09 | Only the district AD and school ADs can add roles, and only as the rule in `canAssign()` allows. | A staff member (Phase 4) | 81 to 84 |
| 2026-10-09 | Photos: no camera metadata is stored; the private full-size copy is a metadata-free JPEG; uploads from non-publishers are held; family reports hide photos at once. | A staff member (Phase 5); storage interface per the CIO (2026-10-09) | 86 to 90, 96 |
| 2026-10-09 | Feed posts go live when posted by anyone with `feed.post`; agents' posts wait as drafts for a person. | A staff member (Phase 5) | 99 to 102 |
| 2026-10-09 | Alerts need no account: contact plus team plus a six-digit code; one message per change per follower; quiet hours 9 pm to 7 am Pacific. Email goes through AWS SES. | The CIO (2026-10-09, SES) | 103 to 106 |
| 2026-10-09 | AWS is confirmed and Terraform is the standard; Terraform lives in `infra/`. | The CIO (2026-10-09) | 91, 107 |
| 2026-10-09 | Texts share psd-eoc's End User Messaging pool and number; the database is single-AZ in production. Risks accepted: carrier filtering and one shared opt-out list. | The CIO (2026-10-09) | 113, 114 |
| 2026-10-09 | Production apply: bootstrap, then `envs/prod` (92 resources added); Google sign-in held on a filler secret. | The CIO approved each step (2026-10-09) | 116 |
| 2026-10-09 | MCP server in this app, with its own OAuth; assistants have their person's full access, gated by OAuth and `can()`, with audit and undo kept. This supersedes the drafts-only and dry-run parts of entries 109 and 111 and of SPEC §8. | The CIO (2026-10-09) | 109 to 112 |
| 2026-12-09 | `mcp-server` repository property set to `true`. | The CIO (recorded in entry 11) | 11 |
| 2026-12-13 | The AWS account id leaves the repo: no default in Terraform; the id stays in git history as an accepted risk. | The CIO (2026-12-13) | 117 |
| 2026-11-26 | A Dependabot PR that the auto-merge workflow accepts merges without a human approval. Narrow class only: patch updates to development dependencies, and patch or minor bumps of PSD401/.github reusable pins. | The CIO (2026-11-26) | 2026-11-26 entry 1 |

Two decisions have effects a reader should know about before changing code:

- **Assistants have full access, not drafts only** (DECISIONS 112). The MCP server does not preview or ask for confirmation; it relies on OAuth and `can()`, with audit and a 30-minute undo. This overrides the dry-run default in SPEC §8 and standards/07 for this server, as recorded in the log.
- **No camera metadata is kept** (DECISIONS 86). SPEC §7 asks to keep the original private. The build keeps only a metadata-free copy, so students' locations are not stored.

## Open questions (`docs/QUESTIONS.md`)

The status column below is what `docs/QUESTIONS.md` says. Owners are given by role. A question marked answered or closed in that file is listed as written there; where a later decision changes the picture, the note says so. Nothing here changes a question's status.

| # | Question (short form) | Owner (role) | Status in QUESTIONS.md |
|---|---|---|---|
| 1 | Arbiter data access (API, partner feed or ICS); which entity id is which school | District AD, Technology Services | Partly answered 2026-10-08: 8486 is Gig Harbor, 17802 is Peninsula. Access method open. |
| 2 | Hosting and DNS for `athletics.psd401.net`; Amplify or CDK; which account | Technology Services | Open (AWS `us-west-2` and the production apply are recorded in DECISIONS 107 and 116) |
| 3 | SMS and email provider, and budget | District AD | Open |
| 4 | Where photo-release opt-outs live; whether rosters carry jersey numbers | District AD | Partly answered 2026-10-09: no directory-information opt-out in athletics. Photo-release and jersey numbers open. |
| 5 | Source of coaching assignments | District AD, HR | Open |
| 6 | Gig Harbor AD name; all head coach names and photos | School ADs | Open |
| 7 | Official school social accounts and who holds them | District AD | Open |
| 8 | Spanish at launch: human, machine or both | District AD, Communications | Open |
| 9 | PlayOn contract end dates; GoFan and NFHS event mapping | District AD | Open |
| 10 | Hall of fame and records source | School ADs | Open |
| 11 | Second human approver for Tier A PRs | Technology Services | Open |
| 12 | Stay internal or go public | Technology Services | Closed 2026-10-08: public (DECISIONS 3) |
| 13 | Is school-themed styling over Nexus an acceptable reading of standards/10 | Technology Services | Open |
| 14 | Official source files for the GH and P logos | Communications, schools | Open |
| 15 | Packaged Nexus for React 19 | Technology Services | Open |
| 16 | MCP behind the gateway or app-level OAuth at launch | Technology Services | Open |
| 17 | Who creates the Google OAuth client, and in which project | Technology Services | Answered 2026-10-08 (runbook entry in `psd-gcp-infra`); open until the client exists. Production secrets still hold a filler value (DECISIONS 116). |
| 18 | Org reusable E2E workflow so the smoke suite blocks merge | Technology Services | Open. Proposal in `docs/proposals/e2e-ci.md`. |
| 19 | Away-game venues: wait for Arbiter or enter by hand | District AD | Closed 2026-10-08: wait for Arbiter (DECISIONS 39) |
| 20 | GoFan and NFHS school pages for links | District AD | Answered 2026-10-08 (DECISIONS 46). Per-game links still need event mapping (Q9). |
| 21 | Sign-off on Better Auth instead of Auth.js | Technology Services | Closed 2026-10-08: approved (DECISIONS 14) |
| 22 | Which game gets the countdown hero; winter and spring rule | District AD | Open |
| 23 | Link targets for the families hub | School ADs, athletic secretaries | Open |
| 24 | Peninsula varsity football results for Sep 25 and Oct 2 | Peninsula AD | Open |
| 25 | Fish Bowl series record and first year | School ADs | Open |
| 26 | Terraform home, account, region and state backend | Technology Services | Partly answered 2026-10-09: `infra/` in this repo, the shared account, `us-west-2`. Google OAuth client credentials still open. |
| 27 | Text alerts provider and budget; email sending address | Technology Services | Answered 2026-10-09: texts use psd-eoc's pool (DECISIONS 114); email from `alerts@athletics.psd401.net` through SES. |
| 28 | MCP before production: tier, gateway, dynamic registration, scanning and eval suite | Technology Services | Open |
| 29 | Internal split-horizon DNS for `athletics.psd401.net` | Technology Services (DNS) | Open. Needs a CNAME in the internal zone. |

Count by status: 20 open, 3 partly answered (1, 4, 26), 3 answered but still open or unconfirmed (17, 20, 27), and 3 closed (12, 19, 21). Items 17 and 20 are answered in the file, but 17 stays open until the client exists.

## Where code and docs diverge

These are the points where a reader who trusts one source over the other would be wrong. The canonical document is named first in each case.

1. **Build status.** `AGENTS.md` and `README.md` say the app is not built. The code has Phases 1, 2, 4, 5, 6 and 7. Follow the code and this page for status.
2. **MCP SDK.** `docs/PLAN.md` §2 names `@modelcontextprotocol/sdk` 1.x. `package.json` lists `@modelcontextprotocol/server` at 2.5.0, and DECISIONS 109 records 2.1.0. Check `package.json` before changing the MCP code.
3. **MCP writes.** SPEC §8 and standards/07 call for dry-run defaults and confirmation on change tools. DECISIONS 112 supersedes that for this server, and `psd_athletics_content_publish` publishes when the person is allowed to (`lib/mcp/tools.ts`). `docs/MCP.md` agrees with the code.
4. **Photo originals and formats.** SPEC §7 asks for the original to be kept private and for WebP and AVIF sizes. DECISIONS 86 keeps only a metadata-free copy and ships WebP only, with AVIF deferred.
5. **Arbiter sync schedule.** PLAN §2 describes a 15-minute sync window. The only scheduled job in `infra/` is the alert drain at five minutes. There is no sync schedule because there is no sync.
6. **"Synced from Arbiter" labels.** Several pages show "Synced from Arbiter" when every row has `source = 'arbiter'` (for example `app/page.tsx`). The seed writes only `fixture` rows (`lib/db/seed.ts`), so the label appears only if an Arbiter producer writes rows later.
7. **Texts.** DECISIONS 113 and 114 describe texting through psd-eoc's pool. Texting stays off in the module until `sms_origination_identity_arn` is set (`infra/modules/athletics/sms.tf`). That variable is supplied outside the repo, so this page cannot confirm whether it is set in production.
8. **`mcp-server` repository property.** DECISIONS 11 records it as set to `true` on 2026-12-09. The repository files show `server.json` and `docs/MCP.md`, but the property itself is not visible from the repository, so this is a record, not a verified fact.
9. **AWS status in QUESTIONS.** QUESTIONS 2 is still marked open, while DECISIONS 107 and 116 record AWS and a production apply. Treat the decision log as the record of what was done and QUESTIONS 2 as the open hosting and DNS question.
10. **Phase 8 scope.** SPEC §11 lists redirects from `ghh.psd401.net`, `phs.psd401.net` and PlayOn. None exists in code, and the open questions (9, 10, 14) cover the content those redirects need.

## Related pages

- [Current app](../architecture/current-app.md) for what the code contains today.
- [Surfaces and routes](../product/surfaces-and-routes.md) for the public and Studio routes that the phases deliver.
- [Schedule sync and alerts](../integrations/schedule-sync-and-alerts.md) for Phase 3 and Phase 6 detail.
- [MCP server and agents](../integrations/mcp-server-and-agents.md) for Phase 7 detail.
- [CI and workflow](../operations/ci-and-workflow.md) for the required gate and the Dependabot auto-merge workflow.
- [Quickstart](../quickstart.md) for the validation commands.
