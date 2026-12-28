---
type: Testing
title: "Test strategy: unit, component, token and end-to-end tests"
description: The test layers in psd-athletics (Vitest unit and component tests colocated with code, jsdom and node environments, token and theme tests, Playwright and axe end-to-end specs at desktop and 390px), the lint test-quality rules, what the CI gate does and does not run, and how to choose a focused test.
tags: [testing, vitest, playwright, axe, accessibility, eslint, tokens, e2e, ci]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-bac399d47eed5f09df03b070
    resource: repo://components/school/my-teams.tsx
  - id: openwiki-source-8b18e3881c414bff41263804
    resource: repo://components/school/schedule-view.test.tsx
  - id: openwiki-source-b54ad88124d11c78893d02e3
    resource: repo://components/studio/ui.test.tsx
  - id: openwiki-source-8739c7677a89fe54a5bb818a
    resource: repo://e2e/axe.ts
  - id: openwiki-source-12402ec30f8dddb4e9651615
    resource: repo://e2e/hub.spec.ts
  - id: openwiki-source-3ece8b375c02eb41cadf64c6
    resource: repo://e2e/mcp.spec.ts
  - id: openwiki-source-b10456a3b2276b192161330e
    resource: repo://e2e/phone.spec.ts
  - id: openwiki-source-483dd332c93c0cca4ab263fa
    resource: repo://e2e/photos.spec.ts
  - id: openwiki-source-f5c2c570118adb4607190213
    resource: repo://e2e/school.spec.ts
  - id: openwiki-source-8505c4ede282a39f4e898e17
    resource: repo://e2e/smoke.spec.ts
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-9ce8bad17235eedde1e124e7
    resource: repo://lib/auth/dev.test.ts
  - id: openwiki-source-eab35248871987d603d536f5
    resource: repo://lib/auth/dev.ts
  - id: openwiki-source-56bfd247a389cd772a22dc99
    resource: repo://lib/db/client.ts
  - id: openwiki-source-32cde4d88fda5c394f57c884
    resource: repo://lib/db/postgres.test.ts
  - id: openwiki-source-745ccbaad60e172f51298ea9
    resource: repo://lib/mcp/server.test.ts
  - id: openwiki-source-04e314f8ce9e5b83dbf358f0
    resource: repo://lib/permissions/permissions.test.ts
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
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Test strategy: unit, component, token and end-to-end tests

**Consult this page** before adding or changing a test, before deciding which layer a new check belongs in, or before touching the test-quality lint rules. The layers below are configured in [vitest.config.ts](../../vitest.config.ts), [vitest.setup.ts](../../vitest.setup.ts), [playwright.config.ts](../../playwright.config.ts) and [eslint.config.mjs](../../eslint.config.mjs). The commands are in [AGENTS.md](../../AGENTS.md) and [package.json](../../package.json).

## The layers at a glance

```mermaid
flowchart LR
  subgraph Vitest["bun run test (vitest run)"]
    U["Unit tests, node environment: lib/ and some app/ routes"]
    C["Component tests, jsdom: components/ and app/ pages"]
    T["Token and theme tests: styles/*.test.ts"]
  end
  subgraph PW["bun run test:e2e (next build, then Playwright)"]
    E["e2e/*.spec.ts against a production server on port 3210"]
    A["axe WCAG 2.x A and AA, and no sideways scroll, at desktop and 390px"]
  end
  U --> CI["psd-ci runs bun run test"]
  C --> CI
  T --> CI
  E -. "run locally and pasted into PR evidence, not in psd-ci" .-> A
```

Caption: the Vitest layers are the CI gate; the Playwright layer is run by hand and recorded in the pull request.

| Layer | Tool and environment | Where the files are | What it proves |
|---|---|---|---|
| Unit | Vitest, `node` environment, chosen per file | Colocated `*.test.ts` in `lib/`, and route tests such as [app/api/health/route.test.ts](../../app/api/health/route.test.ts) | Rules and logic: permissions, schedule rules, auth and domain checks, photo ingest, MCP tools |
| Component | Vitest, `jsdom` (the default), React Testing Library | Colocated `*.test.tsx` in `components/` | Rendered behavior through roles, text and interactions |
| Token and theme | Vitest, `node` environment, reads CSS and source as text | [styles/tokens.test.ts](../../styles/tokens.test.ts), [styles/themes.test.ts](../../styles/themes.test.ts) | Raw colors and spacing stay in tokens; school themes stay complete and meet contrast |
| End-to-end | Playwright, Chromium, with `@axe-core/playwright` | `e2e/*.spec.ts`, with helpers in `e2e/axe.ts` and `e2e/studio-helpers.ts` | Journeys through a built server, at desktop and phone widths |

## Vitest: unit, component, token and theme tests

[vitest.config.ts](../../vitest.config.ts) includes every `**/*.test.{ts,tsx}` file and excludes `node_modules` and `.next`. The default environment is `jsdom`, `globals` is on so that React Testing Library cleans up between tests, and [vitest.setup.ts](../../vitest.setup.ts) loads the jest-dom matchers. Files that need a real Node environment opt out with a `// @vitest-environment node` comment on the first line. The permission matrix, the token and theme tests, the MCP server test and the Postgres configuration test all do this.

**Unit tests** cover the rules the product depends on. [lib/permissions/permissions.test.ts](../../lib/permissions/permissions.test.ts) is a table of `can` and `canAssign` checks. Each row names a role, an action and a school or team scope, and expects a boolean. The table covers the head coach, assistant, photographer, school AD, secretary and district AD roles, plus two cross-scope checks: a team-level grant does not grant school-level actions, and a team id from one school does not match the same id at another school. Changes to the permission module should add or change rows here, because the table is the contract for [roles, permissions and privacy](../domain/roles-permissions-privacy.md).

Tests that need a database use `createMemoryDb()` from [lib/db/client.ts](../../lib/db/client.ts), which runs an in-process PGlite instance. [lib/mcp/server.test.ts](../../lib/mcp/server.test.ts) builds that database, seeds it from the fixture loader in [lib/db/seed.ts](../../lib/db/seed.ts), and calls the MCP endpoint directly with a fake token claim set. The test suite therefore needs no Postgres service. [lib/db/postgres.test.ts](../../lib/db/postgres.test.ts) checks the RDS connection settings without connecting, by passing in fake secret and file readers.

**Component tests** render one component and assert what a person can see or do. [components/school/schedule-view.test.tsx](../../components/school/schedule-view.test.tsx) renders the schedule with a fixed "today" and checks result text, the level filter, the subscribe links, and the month table by role and title. [components/studio/ui.test.tsx](../../components/studio/ui.test.tsx) checks that each decision is a named region, so it can be found on its own. Shared test factories for game data live beside the code, for example [lib/schedule/test-games.ts](../../lib/schedule/test-games.ts), and the schedule component test uses them.

**Token tests** enforce the rule in [AGENTS.md](../../AGENTS.md) that raw values belong in `styles/themes.css`:

- [styles/tokens.test.ts](../../styles/tokens.test.ts) reads every `.css` and `.tsx` file under `app/` and `components/`, skipping `.test.tsx`, and fails on a hex color, a literal `font-family` or `font` family name, or a pixel spacing or radius value that a Nexus token already covers. Spacing and radius values come from `vendor/nexus/tokens.css`, so the check follows that file. The same test file includes unit cases for the scanner itself, so a change to the scanner is tested too.
- [styles/themes.test.ts](../../styles/themes.test.ts) reads `styles/themes.css`. It checks that every school theme (`hub`, `ghh`, `phs`) defines the same semantic token names as the hub theme, that the listed foreground and background pairs meet 4.5:1 for text (3:1 for the score display), and that the brand hex values the test pins (the values listed in [docs/BRAND.md](../../docs/BRAND.md)) still resolve to the same colors. The test does not read `docs/BRAND.md` itself, so a brand change must update both places.

A failing token test usually means a color or spacing value was typed into a component instead of using a token. Fix the component, or add a token in `styles/themes.css` if none covers the value.

## Playwright and axe: end-to-end specs

[playwright.config.ts](../../playwright.config.ts) defines two projects against the same server:

- `desktop`: Chromium at 1440 by 900.
- `phone`: Chromium with a 390 by 844 viewport, mobile emulation and touch.

Both run the whole `e2e/` directory. The config sets `forbidOnly: true`, `retries: 0`, the `list` reporter, and `trace: "retain-on-failure"`. The `webServer` block starts `bun run start -p 3210` with these environment values:

- `ATHLETICS_NOW` pins the clock to Thursday 8 October 2026, 7:00 PM Pacific, so game states are stable.
- `BETTER_AUTH_SECRET` is a test-only value. The comment says production mode refuses Better Auth's default secret.
- `BETTER_AUTH_URL` points at the same local port.
- `ATHLETICS_DEV_SIGN_IN=1` turns on the made-up dev people.

The database is not set, so the server uses the in-memory database. [lib/auth/dev.ts](../../lib/auth/dev.ts) refuses dev sign-in unless the flag is set, no `DATABASE_URL` or `DATABASE_HOST` is present, and the auth URL is `localhost` or `127.0.0.1`. The same rules are checked in [lib/auth/dev.test.ts](../../lib/auth/dev.test.ts). The test data therefore cannot reach a real database or a public host.

`bun run test:e2e` runs `next build` before `playwright test`, so the server always serves a fresh production build. The `webServer` block does not rebuild, and `reuseExistingServer` is `false`, so each run starts its own server.

```mermaid
flowchart TD
  S["bun run test:e2e"] --> B["next build"]
  B --> W["Playwright starts bun run start -p 3210 with pinned clock and dev sign-in"]
  W --> D["desktop project, 1440 by 900"]
  W --> P["phone project, 390 by 844, mobile emulation"]
  D --> X["axe: no WCAG 2.x A or AA violations"]
  P --> X
  P --> H["no sideways scroll"]
```

**Helpers.** [e2e/axe.ts](../../e2e/axe.ts) exports `axeViolations`, which runs axe with the `wcag2a`, `wcag2aa`, `wcag21a` and `wcag21aa` tags and returns one readable line per violation. It also exports `hasHorizontalScroll`, which compares `scrollWidth` with `clientWidth`. Specs assert that the violation list equals `[]`, and that horizontal scroll is `false` on pages where the 390px layout matters. [e2e/studio-helpers.ts](../../e2e/studio-helpers.ts) signs in as a named dev persona (for example, the Girls Soccer head coach persona) by clicking its button on `/sign-in`, and has `escapeRegExp` for matching text in URLs.

**Journeys.** The specs cover one area each. [e2e/hub.spec.ts](../../e2e/hub.spec.ts) covers the district hub: schools, scores, the week filter, the calendar download, and the ticker pause and reduced-motion behavior. [e2e/smoke.spec.ts](../../e2e/smoke.spec.ts) covers Studio sign-in redirects and error messages. [e2e/studio.spec.ts](../../e2e/studio.spec.ts) covers the coach's Today view, the activity log and sign-out. [e2e/phone.spec.ts](../../e2e/phone.spec.ts) covers the phone-only layout, and [e2e/photos.spec.ts](../../e2e/photos.spec.ts) covers the photo album path. [e2e/mcp.spec.ts](../../e2e/mcp.spec.ts) covers the assistant path end to end: protected-resource metadata, the 401 challenge, client registration, the consent page, the token exchange, tool calls, publishing a draft to the public site, and turning the assistant off, which then makes the endpoint return 403.

**Serial and shared state.** [e2e/mcp.spec.ts](../../e2e/mcp.spec.ts) and [e2e/photos.spec.ts](../../e2e/photos.spec.ts) set `mode: "serial"`, because both projects share one server and one in-memory database. They put the project name into client names and album titles so the two projects do not collide. New specs that write data should follow the same pattern.

**Project-specific checks.** Phone-only and desktop-only tests are gated inside the spec with `test.skip(({ isMobile }) => ...)`, for example at the top of [e2e/phone.spec.ts](../../e2e/phone.spec.ts) and in [e2e/school.spec.ts](../../e2e/school.spec.ts). Those are the only places where a `skip` call appears in the test files; see the lint section below.

## Lint test-quality rules

[eslint.config.mjs](../../eslint.config.mjs) adds three rules from `@vitest/eslint-plugin` for `**/*.test.{ts,tsx}` and `e2e/**/*.spec.ts`:

- **`vitest/expect-expect`** (error). A test must contain an assertion. This stops tests that only run code to inflate coverage. The axe and horizontal-scroll helpers are not `expect`, so a spec must still assert the helper's result.
- **`vitest/no-focused-tests`** (error). A committed `.only` is an error. Playwright's `forbidOnly: true` is a second guard for the same mistake.
- **`vitest/no-disabled-tests`** (error). A committed `.skip` is an error. The spec-level conditional skips described above are calls to the same API, so they fall in this rule's scope. The repository has no `eslint-disable` comment that exempts any test or spec from these three rules; the only `eslint-disable` in the source is for a React hook rule in [components/school/my-teams.tsx](../../components/school/my-teams.tsx).

These rules are part of the review standard. [AGENTS.md](../../AGENTS.md) lists deleting or `.skip`-ing a failing test, assertion-free tests, and loosening lint rules as failures to fix before merge. Do not lower a rule, add a file to an ignore list, or add a disable comment to get a change through. If a test must be removed or its assertion changed, say so in the pull request body, as [AGENTS.md](../../AGENTS.md) requires for existing tests. When a conditional `test.skip` in an e2e spec causes a lint error, fix the spec's structure rather than the rule.

## What the CI gate runs, and what it does not

- **psd-ci runs on pull requests.** [.github/workflows/psd-ci.yml](../../.github/workflows/psd-ci.yml) calls a reusable workflow pinned by commit SHA in `PSD401/.github`. The reusable's steps are not in this repository. [AGENTS.md](../../AGENTS.md) names `bun run test` as the CI gate and says a repository with zero tests fails psd-ci. Which lint, typecheck and build steps the reusable runs is not visible here, so confirm it there. See [CI, review gates and automation workflows](../operations/ci-and-workflow.md) for the full workflow picture.
- **The Vitest suite is the CI test gate.** Every `*.test.ts` and `*.test.tsx` file in the repository is included in `vitest run`, so a new unit, component or token test runs in CI without extra configuration.
- **The Playwright suite is not in psd-ci.** `bun run test:e2e` is not called by any workflow in this repository. [AGENTS.md](../../AGENTS.md) records that it is not in psd-ci yet (QUESTIONS 18). The author runs it locally and pastes the output into the pull request.
- **Lint, typecheck and build are PR evidence.** [AGENTS.md](../../AGENTS.md) requires the pull request to show passing `bun run test`, `bun run lint`, `bun run typecheck` and `bun run build` output, plus Playwright output for UI changes, with screenshots at desktop and 390px.
- **Infrastructure checks are not tests of the app.** Terraform checks are run by hand, as [infra/README.md](../../infra/README.md) describes, and are not part of this suite.

## Commands

```bash
bun run test                  # vitest run: the CI test gate
bun run test -- components/school/schedule-view.test.tsx   # one file, passed to vitest
bun run test:watch            # vitest in watch mode
bun run lint                  # eslint . with the test-quality rules
bun run typecheck             # tsc --noEmit
bun run build                 # production build
bun run test:e2e              # next build, then Playwright at desktop and 390px
bunx playwright test e2e/hub.spec.ts --project=phone   # one spec, one project, after a build
```

Use `bun run test`, not bare `bun test`, which is Bun's own runner ([AGENTS.md](../../AGENTS.md)). The first Playwright run needs `bunx playwright install chromium`.

## Choosing a focused test

Pick the lowest layer that can observe the behavior, then add one focused test.

1. **A rule with no rendering**, such as a permission, a schedule calculation, a domain check or a photo rule: add a unit test in the module's colocated `*.test.ts`, in `node` mode if it touches `crypto`, the database or the file system. For a permission change, add a row to the table in [lib/permissions/permissions.test.ts](../../lib/permissions/permissions.test.ts).
2. **A component's rendered behavior**: add a component test beside it, query by role, name and visible text, and use Testing Library's interactions. Do not assert on class names or snapshots; [AGENTS.md](../../AGENTS.md) asks for behavior-level tests.
3. **A color, font or spacing value**: put the value in `styles/themes.css` or use the existing token. If a contrast pair is new, add it to the pair list in [styles/themes.test.ts](../../styles/themes.test.ts).
4. **A journey that needs the server, the database and a browser together**: extend the existing spec for that surface before adding a new file. Keep the spec to the journey, assert the axe violation list is empty, and use `hasHorizontalScroll` on pages that must fit at 390px.
5. **A bug fix**: write the test that fails on the current code first, then make it pass. [AGENTS.md](../../AGENTS.md) requires this for bug fixes.

Keep these invariants when you write any test:

- Assertions must be real. Every test needs at least one `expect` that can fail.
- Do not weaken a test to get green. If the expected behavior changed, change the assertion and declare it in the pull request.
- Keep data made up. [AGENTS.md](../../AGENTS.md) forbids student records in tests, fixtures and logs; use the dev personas and the fixture data loaded by [lib/db/seed.ts](../../lib/db/seed.ts).
- Pin time through `ATHLETICS_NOW` or an explicit `now` argument, as the schedule and MCP tests do, so results do not depend on the wall clock.

## Related pages

- [Current app](../architecture/current-app.md) for the surfaces and routes the specs cover.
- [Roles, permissions and privacy](../domain/roles-permissions-privacy.md) for the rules behind the permission table.
- [CI, review gates and automation workflows](../operations/ci-and-workflow.md) for what psd-ci and the other workflows run.
- [Local development and config](../operations/local-development-and-config.md) for the environment variables and dev sign-in setup.
- [Quickstart](../quickstart.md) for the repository's shape and commands.
