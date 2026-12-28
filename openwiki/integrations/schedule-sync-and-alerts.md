---
type: Integration
title: Arbiter schedule sync and follower alerts
description: Status of the planned read-only Arbiter schedule sync (not built, Arbiter is the source of truth) and of the built follower alert system - confirmation codes, the alert outbox with quiet hours, the SES and End User Messaging senders, and the five-minute drain job.
tags: [arbiter, sync, alerts, outbox, ses, sms, integrations]
openwiki:
  roles: [integration, workflow]
  change_kinds: [sync-rules, integration, notifications]
  source_paths: [docs/SPEC.md, docs/DECISIONS.md, docs/QUESTIONS.md, lib/alerts/outbox.ts, lib/alerts/sender.ts, lib/alerts/follow.ts, lib/alerts/contact.ts, lib/alerts/ses-sender.ts, lib/alerts/eum-sender.ts, lib/alerts/alerts.test.ts, jobs/deliver-alerts.ts, scripts/job.ts, infra/modules/athletics/jobs.tf, infra/modules/athletics/sms.tf, infra/modules/athletics/app.tf]
  invariants: [The platform never writes to Arbiter. (spec, planned sync), Arbiter values that are not known stay unknown (null), not guessed. (planned sync), Only confirmed followers who have not stopped receive alerts., One queued alert per change text per game per follower., Quiet hours (21:00 to 07:00 Pacific) hold messages unless they are about a game on the Pacific date., Texts stay off unless the text sender's environment switches are set.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-fe17762cd9b975e399882674
    resource: repo://app/alerts/stop/page.tsx
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-b88f05a67b8a24b17755e715
    resource: repo://docs/MCP.md
  - id: openwiki-source-b27e9feed0debf4beca71a80
    resource: repo://docs/QUESTIONS.md
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-6e492c78787e5c1ca18e8c24
    resource: repo://infra/modules/athletics/app.tf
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
  - id: openwiki-source-1fc63686c46e38badc1e2eeb
    resource: repo://lib/schedule/time.ts
  - id: openwiki-source-980b3981a710e7d0b4a4f92e
    resource: repo://scripts/job.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Arbiter schedule sync and follower alerts

**Consult this page** for how schedule changes are meant to reach followers and for what the alert system does today. Read the status table first. The Arbiter sync is **planned and has no code**. The alert system is **built and tested**, but nothing in production calls the functions that queue a message from a schedule change or a final, so followers receive nothing yet from real games.

## Status at a glance

| Part | Status | Where |
|---|---|---|
| Arbiter read-only sync (poll, diff, publish or hold) | Planned; no code | `docs/SPEC.md` §6 |
| `schedule_change` and `game.updated_fields` | Schema exists; no code writes them | `lib/db/schema.ts` |
| `queueGameChange`, `queueFinal` | Built; **no production caller** (tests only) | `lib/alerts/outbox.ts` |
| `deliverOutbox` and the drain job | Built and tested | `lib/alerts/outbox.ts`, `jobs/deliver-alerts.ts` |
| Email sender (SES) | Built; selected by environment switches; Terraform for the sending identity is written | `lib/alerts/ses-sender.ts`, `infra/modules/athletics/email.tf` |
| Text sender (End User Messaging) | Built; off until `sms_origination_identity_arn` is set and the athletics registration exists | `lib/alerts/eum-sender.ts`, `infra/modules/athletics/sms.tf` |
| Log sender | Built; local development only | `lib/alerts/sender.ts` |
| Album alert emails | Planned; the `album` kind exists in the schema but nothing queues it | `docs/DECISIONS.md` 106 |

## Arbiter sync (planned)

Arbiter is the source of truth for schedules, times, venues and scores. The platform never writes to Arbiter. The spec's Sync agent is meant to read Arbiter only, and the MCP server offers no `update_schedule` tool ([MCP server](mcp-server-and-agents.md)).

Nothing in the repository reads Arbiter yet. `jobs/` contains one handler, `deliver-alerts`, and no sync job exists. The access path is unconfirmed: the ArbiterLive team pages (entity IDs 8486 for Gig Harbor and 17802 for Peninsula, per `docs/QUESTIONS.md` #1) block automated access, and an API, partner feed or ICS export has not been chosen. Until the sync exists, the seed fixtures are the only schedule data, and missing values stay missing: times, venues and league flags are stored as null, not guessed (DECISIONS 20).

The planned rules from `docs/SPEC.md` §6 ("Sync behavior"):

- Poll every 15 minutes, 6 AM to 10 PM, and diff against the `game` rows.
- A change within 2 hours of game time is held for a person.
- JV and C-team changes publish automatically.
- Any other change publishes automatically only when the league site shows the same change; otherwise it is held.
- A published change marks the game "Updated" and texts followers once.

```mermaid
flowchart TD
  Poll["Poll every 15 min, 6 AM to 10 PM (planned)"] --> Diff[Diff vs Game rows]
  Diff --> Near{"Within 2 hours of game time?"}
  Near -- yes --> Hold[Held for a person]
  Near -- no --> Lvl{"JV or C-team?"}
  Lvl -- yes --> Auto[Publish automatically]
  Lvl -- no --> League{"League site shows same change?"}
  League -- yes --> Auto
  League -- no --> Hold
  Auto --> Notify["Mark Updated, queue one follower message"]
  Hold --> Review["AD or coach decides in Studio schedule-sync diff"]
```

The spec lists the rules separately. The order shown, with the 2-hour hold checked first, is an inference; confirm it in `docs/PLAN.md` before coding. The planned results are `schedule_change` rows (status `pending`, `applied` or `held`, the rule, and `matched_league_site`). Nothing writes them today ([data model](../domain/data-model.md)).

Caching is also not yet tied to the sync. Pages render per request in Phase 2 (DECISIONS 16), and revalidate-on-sync arrives with the sync in Phase 3. Schedule feeds may be cached for 15 minutes and will be revalidated by the sync (DECISIONS 42).

## Follower sign-up and confirmation (built)

Following a team needs no account. `startFollow` in `lib/alerts/follow.ts` does the following:

- Parses the contact with `parseContact`: an email, lowercased, or a US mobile number stored as `+1XXXXXXXXXX`. Anything else is refused.
- Refuses the request when the channel has no sender. A text is refused with "Text alerts aren't available yet", and an email with "Alerts start later this season". This is how the environment switches show up to a visitor.
- Requires at least one team and at least one of schedule changes or finals.
- Creates or updates the `follower` row, then adds the teams without removing ones already followed.
- Sends a six-digit code. It is stored hashed, expires after 30 minutes, locks after five wrong tries, and a new code can be requested at most every two minutes.

`confirmFollow` checks the code and sets `verifiedAt`. The code confirms email and text alike (DECISIONS 103). Only a follower with `verifiedAt` set and no `stoppedAt` can receive alerts.

Every message has a way to stop. Email carries a signed stop link to `/alerts/stop`, built with an HMAC of the follower ID. The signing key is `ALERTS_SECRET`, falling back to `BETTER_AUTH_SECRET`, and production refuses to start without one. The stop page requires a button press, so link scanners cannot unsubscribe anyone (DECISIONS 104). Texts end with "Reply STOP to end.", and AWS handles the STOP reply itself. A provider's opt-out error also stops the follower (see below).

## Alert outbox (built)

Records: `follower` (contact kind and value, `verifiedAt`, `wantsChanges`, `wantsFinals`, `stoppedAt`), `follower_team`, and `alert_message` (channel, kind `change`, `final` or `album`, `game_id`, `body`, status `queued`, `sent` or `failed`, `sent_at`, `provider_id`).

### Queueing

- `queueGameChange(db, gameId, { what }, now)` builds the body "`<team> <opponent> <what>. Details: <game link>`", for example "moved to Thu, Oct 8 at 7:30 PM". It is called after a sync rule decides a change goes out; no caller does that yet.
- `queueFinal(db, gameId, now)` builds a final from the recorded score only. A game with no result, or with a missing score, queues nothing.
- The shared `queue` function selects followers of the game's team who are verified, not stopped, and opted in to that kind (`wantsChanges` or `wantsFinals`). It skips any follower who already has a row for the same game and body, whatever that row's status. It then inserts one `queued` row per remaining follower, using the follower's contact kind as the channel.

The body-based dedupe has a consequence: a second, different change written with identical wording for the same game is suppressed for that follower.

```mermaid
flowchart TD
  Q1["queueGameChange / queueFinal (no production caller yet)"] --> Q2["Select verified, not-stopped followers of the team who opted in"]
  Q2 --> Q3{"Already a row for this game and body?"}
  Q3 -- yes --> Skip[Skip follower]
  Q3 -- no --> Row["Insert alert_message, status queued"]
  Row --> D1["deliverOutbox (drain job, every 5 min)"]
  D1 --> D2["Take up to 200 queued rows"]
  D2 --> S1{"Follower stopped?"}
  S1 -- yes --> F1["status failed"]
  S1 -- no --> Q4{"Quiet hours 21:00-07:00 Pacific and game is not on today's Pacific date?"}
  Q4 -- yes --> W1["Waiting: stays queued"]
  Q4 -- no --> S2{"Sender for channel configured?"}
  S2 -- no --> W1
  S2 -- yes --> Send["sender.send with footer"]
  Send -- ok --> St1["status sent, sent_at, provider_id"]
  Send -- error --> St2["status failed (no automatic retry)"]
  St2 -- OptedOutError --> Stop["Set follower stoppedAt"]
```

### Delivery (`deliverOutbox`)

`deliverOutbox(db, senders, now, limit = 200)` in `lib/alerts/outbox.ts` runs in this order for each queued row:

1. **Stopped followers.** A row whose follower has `stoppedAt` is marked `failed` before any other check.
2. **Quiet hours.** The Pacific hour is computed from `now`. Between 21:00 and 06:59 Pacific, every row waits unless its game's `startDate` equals today's Pacific date (`pacificDate`). A row with no game, such as a future album message, has no start date and therefore waits during quiet hours.
3. **Sender.** `senders[channel]` must exist. A missing sender leaves the row `queued` and counts it as waiting.
4. **Send.** The footer is a signed stop link for email, or "Reply STOP to end." for text. Email subjects are "Final score" or "Schedule change". On success the row becomes `sent` with `sent_at` and the provider's id. On any error the row becomes `failed`. An `OptedOutError` also sets the follower's `stoppedAt`.

The function returns `{ sent, failed, waiting }`. Only `queued` rows are read, so each run is safe to repeat. There is no ordering, and no code path moves a `failed` row back to `queued`. The comment in `lib/alerts/eum-sender.ts` says the outbox owns retries, but `deliverOutbox` has no retry logic, so a provider error is terminal.

## Senders

`appSenders()` in `lib/alerts/sender.ts` chooses the senders once per process, by environment. The switches below are verified in code.

| Condition | Email | Text |
|---|---|---|
| Local dev sign-in on (`devSignInEnabled`) | Log sender: writes the masked contact to the server log and sends nothing | Log sender, same behaviour |
| `ALERTS_EMAIL=ses` and `ALERTS_EMAIL_FROM` set | SES sender from `ALERTS_EMAIL_FROM`, with `SES_CONFIGURATION_SET` if set | - |
| `ALERTS_SMS=eum` and `SMS_POOL_ARN` set | - | End User Messaging sender with `SMS_CONFIGURATION_SET` if set |
| Anything else | `null`: sign-up refuses the channel, and queued rows wait | `null` |

- **SES** (`ses-sender.ts`) sends one `SendEmailCommand` per message. The sender name is "Peninsula Athletics" with the configured address.
- **End User Messaging** (`eum-sender.ts`) sends one `SendTextMessage` per message, with `MessageType: TRANSACTIONAL` and the shared pool ARN as the origination identity. The client is created with `maxAttempts: 1`, so the SDK does not retry. A `ConflictException` with `DESTINATION_PHONE_NUMBER_OPTED_OUT` becomes `OptedOutError`.
- **Log sender** (`logSender`) records the message in memory for the dev confirm page (`devLastMessage`) and writes one masked line to the log. It is not used in AWS.

In AWS, `infra/modules/athletics/app.tf` always sets `ALERTS_EMAIL=ses`, `ALERTS_EMAIL_FROM` and `SES_CONFIGURATION_SET`. It adds the three text variables only when `sms_origination_identity_arn` is set (`sms.tf` creates the athletics configuration set only then). Texting therefore stays off until that variable is set. The variable has no default (DECISIONS 113 and 117). Texts are planned to share psd-eoc's End User Messaging pool and number (DECISIONS 114). The athletics carrier registration is still needed, and `docs/QUESTIONS.md` #27 is answered only for the approach, not the live number.

The email decision was made by the CIO (Decided, 2026-10-09; DECISIONS 105). The text pool decision was made by the same role (DECISIONS 113 and 114).

## Scheduled drain job

- `scripts/job.ts` runs `bun run job <name>`. It accepts a lowercase name, imports `jobs/<name>.ts`, runs its default export, and prints the result as JSON.
- `jobs/deliver-alerts.ts` calls `deliverOutbox(await appDb(), appSenders(), currentTime())`.
- In AWS, `infra/modules/athletics/jobs.tf` defines an EventBridge Scheduler schedule (`var.alerts_schedule`, default `rate(5 minutes)`). It runs the app task on Fargate with the command override `bun run job deliver-alerts`. Retries are set to 0, so a failed run is not retried by the scheduler. The next run picks up any rows still `queued`.

## Tests

`lib/alerts/alerts.test.ts` covers the built behaviour against an in-memory database and `memorySender`:

- contact parsing, including refusals;
- the code flow: wrong codes, the five-try lock, the 30-minute expiry, and the two-minute resend limit;
- text sign-up refused when no text provider is set;
- stop links, including a rejected token;
- one message per change per follower and the link format;
- quiet hours holding a message and a same-day game sending during them;
- finals from the recorded score only;
- a provider refusal marking a row `failed`;
- a text-stop error setting `stoppedAt`.

`lib/alerts/ses-sender.test.ts` and `lib/alerts/eum-sender.test.ts` exist for the wire calls. Run them with `bun run test lib/alerts`.

## External systems

| System | Use | Status |
|---|---|---|
| Arbiter | Schedules, times, venues, scores | Access path to confirm (QUESTIONS 1) |
| Puget Sound League site | Standings; second source for the league-match rule | Data access to confirm |
| MaxPreps | Optional records backfill; never a source of truth | Optional |
| NFHS Network | Stream link per home game | Per-event mapping |
| GoFan | Ticket link per event | Needs event mapping |
| Sideline Store | Spirit wear links | Links only |
| Final Forms (`peninsula-wa.finalforms.com`) | Registration; possibly photo-release opt-outs | Links; opt-out source unconfirmed |
| Google Workspace | Studio sign-in, `psd401.net` only | Chosen |
| Email provider (AWS SES) | Alert email | Built; enabled by environment switches |
| Text provider (AWS End User Messaging) | Alert text | Built; off until the variable is set and the athletics registration exists (QUESTIONS 27) |
| Official school social accounts | AD-approved sharing | API feasibility TBD |

## Change guidance

- Build the sync rules (2-hour hold, JV and C-team auto-publish, league match) as pure functions, test first. Call `queueGameChange` only after the rules decide a change goes out. Do not add a sync that writes to Arbiter.
- Keep `queueGameChange` and `queueFinal` behind a caller when they are wired, and keep the body dedupe in mind when changing message wording.
- A new retry needs an explicit design. Today `failed` is terminal and the scheduler does not retry.
- Do not log contact details beyond what the provider needs ([privacy](../domain/roles-permissions-privacy.md)). Masked contacts are the only form written to logs or screens.
- Infrastructure for the text sender depends on the athletics carrier registration (QUESTIONS 27). Changing `sms_origination_identity_arn` is the switch; no code change is needed to turn texting on.
- Hosting and deployment context lives in [infrastructure and deployment](../operations/infrastructure-and-deployment.md). The roadmap and phases are in [the roadmap](../planning/roadmap-and-decisions.md).
