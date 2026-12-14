---
type: Integration
title: Schedule sync and follower alerts
description: Arbiter schedule sync (read-only source of truth, specified change-detection and hold rules, not yet implemented) and the implemented follower alert path, covering sign-up with code verification, the alert outbox, quiet hours, one message per change, finals, email and text delivery, and STOP handling.
tags: [arbiter, sync, alerts, sms, email, integrations]
openwiki:
  roles: [integration, workflow]
  change_kinds: [sync-rules, integration, notifications]
  source_paths: [docs/SPEC.md, docs/DECISIONS.md, docs/QUESTIONS.md, app/alerts/actions.ts, app/alerts/confirm/page.tsx, app/alerts/stop/page.tsx, jobs/deliver-alerts.ts, lib/alerts/alerts.test.ts, lib/alerts/contact.ts, lib/alerts/eum-sender.ts, lib/alerts/follow.ts, lib/alerts/outbox.ts, lib/alerts/sender.ts, lib/alerts/ses-sender.ts, lib/schedule/games.ts, lib/db/schema.ts, scripts/job.ts, infra/modules/athletics/jobs.tf]
  invariants: [The platform never writes to Arbiter., Changes within 2 hours of game time are held for a person (specified, not implemented)., One alert message per change per follower., SMS requires double opt-in and honours STOP/HELP.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-776e3b287e5496990ea676c3
    resource: repo://app/alerts/actions.ts
  - id: openwiki-source-e3695face4270e9a5adbe811
    resource: repo://app/alerts/confirm/page.tsx
  - id: openwiki-source-fe17762cd9b975e399882674
    resource: repo://app/alerts/stop/page.tsx
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-a32521a3e798a0a5f69faad2
    resource: repo://docs/PLAN.md
  - id: openwiki-source-b27e9feed0debf4beca71a80
    resource: repo://docs/QUESTIONS.md
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-8aa1a7b3a159d53ea0b8e43b
    resource: repo://drizzle/0000_initial_schema.sql
  - id: openwiki-source-2c8d24606babe0b3d484dc73
    resource: repo://infra/modules/athletics/jobs.tf
  - id: openwiki-source-2faeb7de483271faff7db5a4
    resource: repo://infra/modules/athletics/variables.tf
  - id: openwiki-source-fe6799112607ed1e7c7b39f9
    resource: repo://jobs/deliver-alerts.ts
  - id: openwiki-source-b13cdfaed952f1156982ff8f
    resource: repo://lib/alerts/alerts.test.ts
  - id: openwiki-source-ca7b3f0ac1bcb5d6ea22d51c
    resource: repo://lib/alerts/contact.ts
  - id: openwiki-source-b318dd06ebca1e1ba2dd339e
    resource: repo://lib/alerts/eum-sender.ts
  - id: openwiki-source-dd6ef07ec167d664051a8d24
    resource: repo://lib/alerts/follow.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-294e059501f7606f1b01b9a2
    resource: repo://lib/alerts/sender.ts
  - id: openwiki-source-638993c1b7a038a7a449c082
    resource: repo://lib/alerts/ses-sender.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-bf759e5fd850d1e61da29c3b
    resource: repo://lib/mcp/server.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-3179db6bccb834723ca66dd5
    resource: repo://lib/schedule/games.ts
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Schedule sync and follower alerts

**Consult this page** for how schedule changes are supposed to reach families, what the code does today, and how follower sign-up, delivery, quiet hours and STOP work.

**Status in one paragraph.** The follower alert path is implemented: sign-up with a verification code, an alert outbox, a delivery job, email through SES and texts through End User Messaging when configured, and a signed STOP link. The Arbiter sync is **not** implemented. No code polls Arbiter, diffs schedules, or decides whether a change is published or held. The functions that would queue schedule-change and final messages exist, but no caller invokes them yet. The sync rules below come from the spec.

| Area | Status | Notes |
|---|---|---|
| Arbiter polling, diff, and hold rules | Specified only | [SPEC §6](../../docs/SPEC.md); no Arbiter client in `lib/` |
| `schedule_change` table | Defined in migrations, not in the Drizzle schema | Nothing writes it |
| Enqueue on change (`queueGameChange`) | Implemented, no caller | Called only by tests |
| Enqueue on final (`queueFinal`) | Implemented, no caller | Called only by tests |
| Follower sign-up and code verification | Implemented and tested | `app/alerts/`, `lib/alerts/follow.ts` |
| Outbox delivery job | Implemented, scheduled by Terraform | Every 5 minutes by default |
| Email (SES) | Implemented when configured | Needs `ALERTS_EMAIL=ses` and a from address |
| Text (End User Messaging) | Implemented when configured, otherwise unavailable | Needs `ALERTS_SMS=eum` and a pool ARN |
| Album alerts | Enum value only | No code queues an `album` message |

## Arbiter as source of truth

Arbiter is the source of truth for schedules, times, venues and scores. The platform never writes to Arbiter. The `Game` table carries the link: `arbiter_id` is unique, `source` is an enum of `fixture` or `arbiter`, and `last_synced_at` and `updated_fields` are present for sync results ([schema](../../lib/db/schema.ts), [game view](../../lib/schedule/games.ts)). The `school` table has `arbiter_entity_id`, which the seed fills with `8486` and `17802`.

The access path is not settled. [SPEC §6](../../docs/SPEC.md) says the ArbiterLive team pages block automated access and recommends asking Arbiter for an API, partner feed or ICS export. The same spec records that entity 8486 is Gig Harbor and 17802 is Peninsula (confirmed 2026-10-08). [QUESTIONS](../../docs/QUESTIONS.md) still lists how data is obtained as open. Phases 1–2 run on fixture data, so the app does not currently connect to Arbiter.

## Specified sync rules (not implemented)

[SPEC §6 "Sync behavior"](../../docs/SPEC.md) describes the intended sync:

- Poll every 15 minutes, 6 AM to 10 PM.
- A change within 2 hours of game time is held for a person.
- A JV or C-team change can publish automatically.
- Otherwise, if the Puget Sound League site shows the same change, publish automatically and text followers once. If not, hold for a person.
- The AD or coach decides held changes in the Studio schedule-sync diff. The `schedule.confirm` permission action exists for this, but no route or action calls it.

```mermaid
flowchart TD
  Poll["Poll every 15 min, 6 AM to 10 PM"] --> Diff[Diff vs Game rows]
  Diff --> Near{"Within 2 hours of game time?"}
  Near -- yes --> Hold[Held for a person]
  Near -- no --> Lvl{"JV or C-team?"}
  Lvl -- yes --> Auto[Publish automatically]
  Lvl -- no --> League{"League site shows same change?"}
  League -- yes --> Auto
  League -- no --> Hold
  Auto --> Notify["Mark Updated, text followers once"]
  Hold --> Review["AD/coach decides in Studio schedule-sync diff"]
```

The spec lists the rules separately. The precedence in the diagram (2-hour hold checked first) is an inference, so confirm it in the plan before coding. The intended change record is `schedule_change` with `status` pending, applied or held, plus `rule_id`, `matched_league_site`, `decided_by` and `decided_at`. The migration defines this table, but `lib/db/schema.ts` does not export it, so application code has no typed access to it yet.

The Arbiter-facing MCP surface is read-only. `psd_athletics_schedule_get` is annotated read-only, and the spec says no `update_schedule` tool is offered ([MCP server](mcp-server-and-agents.md)).

## Change-to-alert path

The intended path runs from the sync to the outbox to the provider. Only the enqueue and delivery steps exist today. The sync step is a planned caller.

```mermaid
sequenceDiagram
  participant Sync as Arbiter sync (planned, not built)
  participant Q as queueGameChange / queueFinal
  participant DB as Postgres
  participant Job as deliver-alerts job (every 5 min)
  participant Out as deliverOutbox
  participant P as Sender (SES or End User Messaging)
  Sync->>Q: game changed, after sync rules say publish
  Q->>DB: load game view and team
  Q->>DB: followers of the team: verified, not stopped, wants this kind
  Q->>DB: skip followers who already have this game and body
  Q->>DB: insert alert_message rows with status queued
  Job->>Out: run with app DB, senders and clock
  Out->>DB: select up to 200 queued messages
  alt follower stopped
    Out->>DB: mark failed, no send
  else quiet hours and game not today
    Out-->>Out: leave queued (counted as waiting)
  else sender available
    Out->>P: send(to, subject, body + footer)
    alt accepted
      Out->>DB: mark sent, set sent_at and provider_id
    else provider refused
      Out->>DB: mark failed
      opt opted out by AWS
        Out->>DB: set follower.stopped_at
      end
    end
  end
```

Changes and finals enter the path through two functions in [outbox.ts](../../lib/alerts/outbox.ts):

- `queueGameChange(db, gameId, { what }, now)` writes "Team Opponent `what`. Details: link" to followers who want changes.
- `queueFinal(db, gameId, now)` writes a final only when the game has a result and both scores. Otherwise it queues nothing.

[DECISIONS 104](../../docs/DECISIONS.md) records that the Arbiter sync and the Studio change confirmation will call these functions, and that nothing calls them yet.

## Follower sign-up and verification

Following a team needs no account. [follow.ts](../../lib/alerts/follow.ts) and [contact.ts](../../lib/alerts/contact.ts) handle the flow:

- **Contact parsing.** An email is lowercased and validated. A US mobile number is normalized to `+1XXXXXXXXXX`. Anything else is refused.
- **Channel availability.** If the sender for the contact's channel is not configured, sign-up fails with a message that alerts start later (or texts are not yet available).
- **Input checks.** At least one team, and at least one of schedule changes or finals. Every team ID must exist.
- **Follower row.** A new contact creates an unverified `follower` row. An existing contact updates its preferences and keeps its teams. Teams are added with conflict-ignore, so none are dropped.
- **Code.** A six-digit code is generated and sent through the channel sender. Only a salted SHA-256 hash is stored, with a try counter, in `verification` with the identifier `follow:<followerId>`. The code expires after 30 minutes. A new code cannot be requested within two minutes of the last one.
- **Confirmation.** `confirmFollow` checks the code with a timing-safe comparison. Five wrong tries or expiry ends the code, and the user must sign up again. A correct code sets `verified_at` and clears `stopped_at`.

Only a verified, non-stopped follower can receive queued messages. Unverified followers are never queued, even if they have teams and preferences. The confirmation page shows the contact masked, and the follow screen shows the team names. Both use the masking helper so the full contact is not displayed.

## One message per change, finals and quiet hours

**One message per change per follower.** `queue` skips any follower who already has an `alert_message` for the same game with the same body, in any status. The deduplication key is the message text, so two changes with identical text for the same game collapse into one. A message that failed also blocks a resend of identical text.

**Recipients.** A change goes to followers of the game's team with `wants_changes` set. A final goes to followers with `wants_finals` set. The channel is the follower's `contact_kind` at queue time.

**Quiet hours.** `deliverOutbox` holds messages from 9 PM to 7 AM Pacific, except messages about a game whose `start_date` is today's Pacific date. A held message stays `queued` and is counted as waiting. This matches [DECISIONS 104](../../docs/DECISIONS.md).

**Content.** Change messages read "Team Opponent `what`. Details: link". Final messages read "Final: school score, opponent score (sport level). Details: link". Every message links to the game page under the school slug.

## Delivery job and senders

`jobs/deliver-alerts.ts` calls `deliverOutbox` with the app database, the senders from `appSenders()` and the current time. `scripts/job.ts` runs it by name, as in `bun run job deliver-alerts`. In AWS, an EventBridge Scheduler in [jobs.tf](../../infra/modules/athletics/jobs.tf) runs the same app image with that command. The rate comes from `alerts_schedule`, which defaults to `rate(5 minutes)`.

`appSenders()` picks the channel senders from configuration:

- **Local development sign-in.** Both channels log the message, with the contact masked. Nothing is sent. The sign-up pages can show the last logged message in local development only.
- **AWS.** Email uses SES when `ALERTS_EMAIL=ses` and `ALERTS_EMAIL_FROM` is set. Text uses End User Messaging when `ALERTS_SMS=eum` and `SMS_POOL_ARN` is set.
- **Otherwise.** Neither channel is available, and sign-up refuses with a message that alerts start later.

Queued texts wait indefinitely when no SMS sender is configured. The job reports them as waiting, so they are not lost, but they are not sent either.

**Delivery semantics.** Each run loads up to 200 `queued` rows and processes them one at a time. A successful send sets `sent`, `sent_at` and `provider_id`. A thrown error sets `failed`. The row is not retried. The job selects only `queued` rows, so a re-run does not resend a finished message. There is no row lock or claim step, so overlapping runs could select the same queued row. The status update comes after the provider call, so a crash between those two steps could resend.

## STOP and opt-out

Every message ends with a way to stop:

- **Text.** The body ends with "Reply STOP to end." AWS answers STOP and HELP and keeps the opt-out list. The app does not add its own stop link to texts.
- **Email.** The body ends with a signed stop link, `/alerts/stop?f=<followerId>&t=<token>`. The token is an HMAC-SHA256 of the follower ID, keyed by `ALERTS_SECRET`, falling back to `BETTER_AUTH_SECRET`. Outside production, a development secret is used. In production, a missing secret throws.
- **Stop page.** The link opens a page with a button. Pressing it posts the stop action, so email link scanners cannot unsubscribe anyone. `stopFollow` checks the token with a timing-safe comparison and sets `stopped_at` on the follower.
- **AWS opt-out.** When End User Messaging reports `DESTINATION_PHONE_NUMBER_OPTED_OUT`, the sender throws `OptedOutError`. The outbox then sets `stopped_at` on that follower, so all of their alerts stop, not only texts.
- **Stopped followers.** Any queued message for a stopped follower is marked `failed` without a send attempt.

Stop is per follower and covers every team and channel. The stop page says so.

## Records

The alert tables are defined in [schema.ts](../../lib/db/schema.ts):

- `follower`: `contact_kind` (sms or email), `contact_value`, `verified_at`, `wants_changes` (default true), `wants_finals` (default false), `stopped_at`. Contacts are unique per kind.
- `follower_team`: the teams a follower follows.
- `alert_message`: `follower_id`, `channel`, `kind` (change, final, album), `game_id`, `body`, `status` (queued, sent, failed), `sent_at`, `provider_id`, `created_at`.
- `verification`: the pending follow code, stored as a hash with a try count.

The `album` kind is defined but unused. The photo-album email in the [photos domain](../domain/photos.md) is specified, but no code in `lib/alerts/` queues it.

## External systems

| System | Use | Status |
|---|---|---|
| Arbiter | Schedules, times, venues, scores | Access path to confirm |
| Puget Sound League site | Standings; second source for league-match rule | Data access to confirm |
| MaxPreps | Optional records backfill; never a source of truth | Optional |
| NFHS Network | Stream link per home game | Per-event mapping |
| GoFan | Ticket link per event | Needs event mapping |
| Sideline Store | Spirit wear links | Links only |
| Final Forms (`peninsula-wa.finalforms.com`) | Registration; possibly photo-release opt-outs | Links; opt-out source unconfirmed |
| Google Workspace | Studio sign-in, `psd401.net` only | Chosen |
| SMS and email providers | Alerts | Email via SES when configured; text via End User Messaging when configured |
| Official school social accounts | AD-approved sharing | API feasibility TBD |

## Tests

[alerts.test.ts](../../lib/alerts/alerts.test.ts) covers the implemented behavior against an in-memory database and memory senders:

- Contact parsing, including refused inputs.
- Follow flow: code sent, confirmation, wrong-code and lockout after five tries, 30-minute expiry, two-minute resend limit, teams added without dropping others, and text sign-up refused without a sender.
- Stop: a wrong token is refused and the right token stops the follower.
- Outbox: one message per change, the stop footer in email, quiet hours and the same-day exception, finals from the recorded score only, failed sends, and the text footer with AWS opt-out stopping the follower.

Adapter tests exist for [SES](../../lib/alerts/ses-sender.ts) and [End User Messaging](../../lib/alerts/eum-sender.ts). There are no tests for Arbiter sync, because there is no sync code. The end-to-end alert spec lives in `e2e/alerts.spec.ts`.

## Change guidance

- Keep sync decisions (hold, auto-publish, league match) as pure functions, and test them before wiring them to the database. Record each decision in `schedule_change`, and migrate the table into the Drizzle schema when the sync is built.
- Changes must flow through `queueGameChange` and `queueFinal`. Do not insert `alert_message` rows directly, or the dedupe and recipient rules are bypassed.
- A change to the dedupe key, quiet-hour window, or stop token changes what families receive. Update `alerts.test.ts` with it.
- Do not log full contact details. Use the masking helper, and send only what the provider needs ([roles and privacy](../domain/roles-permissions-privacy.md)).
- The job runner and its schedule already exist in Terraform. Before changing the scheduler or the sender configuration, check the infrastructure notes ([current app](../architecture/current-app.md), [planned architecture](../architecture/planned-architecture.md)).
