---
type: Testing
title: Test strategy
description: How psd-athletics tests are organized, run and gated, covering the 56 colocated Vitest unit and component files, the Testing Library rendered-behavior convention, the 19 Playwright and axe end-to-end specs at desktop and 390px, the lint rules that block skipped or assertion-free tests, and the test-first expectations for permissions, sync rules and photo holds.
tags: [testing, vitest, playwright, axe, accessibility, testing-library, lint, permissions, photos, alerts]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-a033c1c768c326d629fbfd90
    resource: repo://app/api/health/route.test.ts
  - id: openwiki-source-893be410c17cd026f471704d
    resource: repo://components/school/countdown.test.tsx
  - id: openwiki-source-b54ad88124d11c78893d02e3
    resource: repo://components/studio/ui.test.tsx
  - id: openwiki-source-8739c7677a89fe54a5bb818a
    resource: repo://e2e/axe.ts
  - id: openwiki-source-3ece8b375c02eb41cadf64c6
    resource: repo://e2e/mcp.spec.ts
  - id: openwiki-source-b10456a3b2276b192161330e
    resource: repo://e2e/phone.spec.ts
  - id: openwiki-source-8505c4ede282a39f4e898e17
    resource: repo://e2e/smoke.spec.ts
  - id: openwiki-source-c444f44cc454c25f8423428e
    resource: repo://e2e/studio-helpers.ts
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-b13cdfaed952f1156982ff8f
    resource: repo://lib/alerts/alerts.test.ts
  - id: openwiki-source-acdf713a7e59f8f8146c382f
    resource: repo://lib/alerts/outbox.ts
  - id: openwiki-source-20d9ca084456506265518609
    resource: repo://lib/permissions/load-actor.test.ts
  - id: openwiki-source-04e314f8ce9e5b83dbf358f0
    resource: repo://lib/permissions/permissions.test.ts
  - id: openwiki-source-0672eb0de9a9ef4b5560dfa9
    resource: repo://lib/photos/albums.test.ts
  - id: openwiki-source-5fe78929564491442c23e340
    resource: repo://lib/photos/ingest.test.ts
  - id: openwiki-source-2cadbe3c8583a070f8a2e508
    resource: repo://lib/studio/people.test.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-5e753d9d77984cb67aae1517
    resource: repo://playwright.config.ts
  - id: openwiki-source-2690bca2ac82c010bc0c4fc4
    resource: repo://styles/themes.test.ts
  - id: openwiki-source-df14baa98c7e66700a5b680e
    resource: repo://styles/tokens.test.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
  - id: openwiki-source-fa7e60e4d16a0910621fd6db
    resource: repo://vitest.setup.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Test strategy

**Consult this page** before writing or changing a test, before deciding which layer a new behavior belongs in, or before touching permissions, alert and sync rules, or photo holds. The tests are contracts: an assertion you weaken or delete changes what the project promises.

## Layers at a glance

| Layer | Runner and command | Where | Count | Gate |
|---|---|---|---|---|
| Unit and server logic | Vitest, `bun run test` | Beside source, `lib/**/*.test.ts` | 37 files under `lib/` | psd-ci runs the test script on every PR |
| Component | Vitest with jsdom and Testing Library | Beside source, `components/**/*.test.tsx` | 15 files under `components/` | Same |
| Style tokens and contrast | Vitest, node environment | `styles/*.test.ts` | 2 files | Same |
| Route handlers | Vitest, `app/**/route.test.ts` | Beside the route | 2 files under `app/` | Same |
| End to end and accessibility | Playwright with axe, `bun run test:e2e` | `e2e/*.spec.ts` | 19 specs plus two helper modules | Not a CI gate yet |

The Vitest suite is 56 files: 37 under `lib/`, 15 under `components/`, 2 under `styles/` and 2 under `app/`. The Playwright suite is 19 `*.spec.ts` files. `e2e/axe.ts` and `e2e/studio-helpers.ts` are shared helpers, not specs. Counts were taken from a file listing of the repository, so update them when files are added or removed.

```mermaid
flowchart TD
  Change["Source or test change"] --> Unit["bun run test runs Vitest files"]
  Change --> Lint["bun run lint enforces test-quality rules"]
  Unit --> Gate["psd-ci gate on pull_request"]
  Lint --> Evidence["Lint output pasted into the PR"]
  Change --> E2E["bun run test:e2e builds, then runs Playwright and axe"]
  E2E -. "output pasted into the PR by hand" .-> Evidence
```

The diagram shows what gates a PR today. AGENTS.md names `bun run test` as the CI gate, while the Playwright run is manual and its output goes into the PR body. The reusable CI workflow itself lives in another repository, so which checks it runs beyond the test script is not visible here (see [CI, workflows and PR gates](../operations/ci-and-workflow.md)).

## Vitest unit and component tests

[vitest.config.ts](../../vitest.config.ts) enables globals, sets jsdom as the default environment, loads [vitest.setup.ts](../../vitest.setup.ts) (which imports the jest-dom matchers), and includes only `**/*.test.{ts,tsx}`. The config excludes `node_modules` and `.next`, so Playwright specs in `e2e/` never run under Vitest. Globals are on because `@testing-library/react` relies on them for automatic cleanup between tests.

Tests are colocated with the code they cover, following the convention in [AGENTS.md](../../AGENTS.md) that each shared component has a `*.test.tsx` beside it. In practice the suites sit beside the modules they test across `lib/`, `components/`, `app/` and `styles/`. Server-side suites opt out of jsdom with a `// @vitest-environment node` comment on the first line, for example [permissions.test.ts](../../lib/permissions/permissions.test.ts). Style tests in `styles/` also run in node because they read CSS files from disk.

### Rendered behavior, not implementation

Component tests query what a user perceives. [ui.test.tsx](../../components/studio/ui.test.tsx) finds each `Decision` by its region name, `getByRole("region", { name })`, and checks the text inside it. [countdown.test.tsx](../../components/school/countdown.test.tsx) finds the timer by role and name, then advances fake timers to check the switch to Live. No snapshot assertions appear in the suite. Tests assert roles, text and interactions, as AGENTS.md requires.

### Server-side tests run against the seeded in-memory database

The `lib/` suites do not mock the database. They call `createMemoryDb()` and `seedFromFixtures(db)` in `beforeAll`, then look up real seeded teams and games. [alerts.test.ts](../../lib/alerts/alerts.test.ts) does this at its top, and [albums.test.ts](../../lib/photos/albums.test.ts) does the same for photo flows. Fixed clocks are passed in as `now` values rather than read from the system, for example `new Date("2026-10-09T18:00:00Z")` in the photo and people suites. Reusing the seeded snapshot keeps the tests aligned with the data the dev app serves. The seed has its own suite, [seed.test.ts](../../lib/db/seed.test.ts).

### Style and token tests

Two suites in `styles/` enforce the design rules as code. [tokens.test.ts](../../styles/tokens.test.ts) scans CSS and TSX under `app/` and `components/` (skipping test files) for raw pixel spacing and radius values when a token covers the value, and parses `vendor/nexus/tokens.css` to know which values are tokens. [themes.test.ts](../../styles/themes.test.ts) checks each school theme (`hub`, `ghh`, `phs`) against text and background pairs. Body text must reach 4.5:1 and display type 3:1, following WCAG 2.1 1.4.3. A failing token or contrast test is usually a design fix, not a test edit.

## Test-first expectations

AGENTS.md requires test-first work for non-trivial logic, named as permissions, sync rules and photo holds. Write the test, watch it fail, then make it pass. Bug fixes ship a failing-then-passing test. The existing tests in these areas define current behavior. Changing one of their assertions must be declared in the PR body.

### Permissions

[permissions.test.ts](../../lib/permissions/permissions.test.ts) is a contract table for `can` and `canAssign`. Each row fixes one role, one action and one scope. Head coaches publish their own team and cannot take down content. Assistants draft, and publish only when the head coach allows it. Photographers upload but cannot publish albums or see the roster. School ADs act only at their school, and only the district AD shares to official social. Two further tests check that a team grant does not leak to school scope and that a grant does not apply to a same-id team at another school. [load-actor.test.ts](../../lib/permissions/load-actor.test.ts) checks the loading side: an assignment past its end date grants nothing, assistant publish rights appear only after a publish rule is stored, and an agent connection changes no grants. The rules themselves are described in [roles, permissions and privacy](../domain/roles-permissions-privacy.md).

### Alert and sync rules

[alerts.test.ts](../../lib/alerts/alerts.test.ts) covers the follower and outbox path. Codes are six digits, expire after 30 minutes, and lock after five wrong tries. A new code cannot be sent within two minutes. Each change produces one message per follower. Quiet hours hold non-same-day messages, and a same-day game's change goes out even at night. Finals are queued only when the game has a recorded score. A stopped follower, or a number the text provider reports as opted out, receives nothing more. The behavior is described in [schedule sync and follower alerts](../integrations/schedule-sync-and-alerts.md).

The Arbiter sync is a gap in this suite. The alert functions it will call, `queueGameChange` and `queueFinal`, are tested directly, but no code polls Arbiter or applies the hold rule. The [outbox](../../lib/alerts/outbox.ts) comment says these functions are called "after the sync rules decide". Until that caller exists, the two-hour hold and the publish-or-hold decision have no tests, and any new sync work should start with failing tests for those rules.

### Photo holds

[albums.test.ts](../../lib/photos/albums.test.ts) holds a volunteer photographer's uploads with a reason, `Waiting for the coach to review`, until the head coach releases them. The photographer cannot publish the album or release a photo, and publishing with nothing released fails with a message that says what to do. Other tests check that coaches stay on their own teams, that non-photos are refused before anything is stored, and that a removal can be undone through the audit log. [ingest.test.ts](../../lib/photos/ingest.test.ts) checks the file side: capture time is read in Pacific time, all metadata is stripped from every variant, sideways phone photos are rotated before sizing, small photos are never enlarged, and files that are not images are refused. The photo rules are summarized in [photos](../domain/photos.md).

## Playwright and axe end-to-end specs

[playwright.config.ts](../../playwright.config.ts) runs specs in `./e2e` against a production build. It starts `bun run start` on port 3210, pins the clock with `ATHLETICS_NOW`, enables dev sign-in with `ATHLETICS_DEV_SIGN_IN`, and sets a non-secret `BETTER_AUTH_SECRET` for the test server. Two Chromium projects run each spec: `desktop` at 1440×900 and `phone` at 390×844 with `isMobile` and touch. Tests run fully parallel, `forbidOnly: true` makes a committed `.only` fail the run, retries are zero, and traces are kept on failure.

[axe.ts](../../e2e/axe.ts) provides two helpers. `axeViolations` runs axe with the WCAG 2.0 and 2.1 A and AA tags and returns one readable line per violation. `hasHorizontalScroll` compares `scrollWidth` and `clientWidth` so that a 390px page that scrolls sideways fails. [studio-helpers.ts](../../e2e/studio-helpers.ts) provides `signInAs`, which opens the sign-in page, clicks a made-up dev person, and waits for the redirect. Real Google accounts are not used in tests.

Specs cover the core journeys with a shared accessibility bar:

- [smoke.spec.ts](../../e2e/smoke.spec.ts) checks that signed-out Studio visitors go to sign-in, that the sign-in page explains a missing Google client, and that sign-in errors are announced. The sign-in page must pass axe and have no horizontal scroll.
- [mcp.spec.ts](../../e2e/mcp.spec.ts) runs the full assistant path: protected-resource discovery, a 401 challenge without a token, client registration, the coach's consent, the token exchange, `tools/list` expecting seven tools, a draft and publish of a story that appears on the public site, and a 403 after the coach turns the assistant off. It also refuses a forged token and a consent request without a valid signature. The MCP rules are in [MCP server and agents](../integrations/mcp-server-and-agents.md).
- [phone.spec.ts](../../e2e/phone.spec.ts) holds layout checks that differ by project. It uses `test.skip` keyed on `isMobile`, so the tab bar, My teams and the 16px side gutter are checked on the phone project, and phone-only sections are checked as hidden on desktop.

The other specs in `e2e/`, including the school, team, photo, feed, schedule and Studio journeys, are not described one by one here. Read each spec before changing the page it covers, and keep the axe check it already makes.

## Lint rules that block bad tests

[eslint.config.mjs](../../eslint.config.mjs) adds the `@vitest/eslint-plugin` rules `vitest/expect-expect`, `vitest/no-focused-tests` and `vitest/no-disabled-tests`, all set to error. They apply to `**/*.test.{ts,tsx}` and `e2e/**/*.spec.ts`. An assertion-free test, a committed `.only`, or a committed `.skip` fails `bun run lint`. The phone spec's conditional `test.skip` is inside the rule's scope, so confirm with a lint run that it is accepted before relying on that pattern elsewhere. Do not loosen these rules to get a PR green; AGENTS.md lists both assertion-free tests and skipped failing tests as review failures.

## Commands and gates

Run the suite with `bun run test`, which maps to `vitest run`. Never run bare `bun test`, because that invokes Bun's own runner and skips the project's Vitest configuration. Other commands are `bun run lint`, `bun run typecheck`, `bun run build` and `bun run test:e2e`. The last one runs `next build` and then `playwright test`, and needs `bunx playwright install chromium` on the first run.

The `psd-ci` workflow runs on every pull request and is the required build gate. Its caller passes no E2E input, so `test:e2e` is not a CI gate. Until a reusable E2E workflow exists, the PR body must paste the Playwright output by hand, as described in [CI, workflows and PR gates](../operations/ci-and-workflow.md). The PR evidence bar also requires a desktop and 390px screenshot for UI changes.

## Adding or changing a test

1. Pick the layer by what the behavior is. Permission, sync and photo-hold rules get unit tests against the seeded database with a fixed `now`. Rendered UI gets a Testing Library test that queries by role and name. A journey across pages gets a Playwright spec with axe at both widths.
2. For permissions, sync rules and photo holds, add the failing case first, run `bun run test`, and confirm it fails for the expected reason.
3. Assert something specific. A test that only renders or only navigates fails `vitest/expect-expect` or proves nothing.
4. If you must change an existing assertion, state the change and its reason in the PR body.
5. Keep student data out of tests and fixtures. Use made-up dev people for end-to-end sign-in, as the existing specs do.
