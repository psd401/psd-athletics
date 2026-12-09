---
type: Architecture
title: Current app (Next.js starter)
description: What code actually exists in psd-athletics today (the template-nextjs-app Next.js 16 App Router starter, the Counter component and its Vitest test, and the Vitest, ESLint and TypeScript tooling), and how to validate changes with the exact bun run commands.
tags: [nextjs, vitest, eslint, typescript, template, tooling, testing]
openwiki:
  roles: [architecture, testing]
  change_kinds: [tooling, tests, routing]
  source_paths: [app/layout.tsx, app/page.tsx, components/counter.tsx, components/counter.test.tsx, package.json, vitest.config.ts, vitest.setup.ts, eslint.config.mjs, next.config.ts, tsconfig.json]
  symbols: [RootLayout, Home, Counter]
  test_paths: [components/counter.test.tsx]
  invariants: [At least one real behavior-asserting test must exist because psd-ci fails zero-test repos., Lint forbids .only, .skip and assertion-free tests in *.test.ts(x).]
  validation_commands: [bun run dev, bun run build, bun run test, bun run lint, bun run typecheck]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:18:57.389Z
sources:
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-850cd942fe1e04537aa0d1df
    resource: repo://app/layout.tsx
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-35d0299c7237e36cb0d7e461
    resource: repo://components/counter.test.tsx
  - id: openwiki-source-33432f5c74e62cdafbcaf700
    resource: repo://components/counter.tsx
  - id: openwiki-source-b2b98f6757449fa9689309ea
    resource: repo://docs/KICKOFF.md
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-50a18d054b596a7ed0eeffb0
    resource: repo://next.config.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-98d5ddb014a0fd4d678f6f2a
    resource: repo://tsconfig.json
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
  - id: openwiki-source-fa7e60e4d16a0910621fd6db
    resource: repo://vitest.setup.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:18:57.389Z" }
---

# Current app (Next.js starter)

**Consult this page** before touching `app/`, `components/` or the tooling config. The product is specified but not built yet. The repo is the `template-nextjs-app` starter plus spec, design and brand material. Anything in [planned architecture](planned-architecture.md) does not exist in code, and the planned routes in [surfaces and routes](../product/surfaces-and-routes.md) are not implemented.

## Template stack

- Next.js 16 App Router, React 19, TypeScript in strict mode with `noUncheckedIndexedAccess`.
- Vitest 4 with jsdom and `@testing-library/react`.
- ESLint 9 flat config (`eslint-config-next`).
- Bun is the package manager; `bun.lock` is committed.

## What exists

The whole app surface is two route files and one component with its test:

| Piece | File | Behavior |
|---|---|---|
| Root layout | `app/layout.tsx` (`RootLayout`, `metadata`) | Renders `<html lang="en">` and `<body>`. Metadata title is "PSD Athletics". No theming, fonts or tokens yet. |
| Home route `/` | `app/page.tsx` (`Home`) | Static placeholder: an `h1`, a notice that the site is being built (pointing at `docs/SPEC.md`), and `<Counter label="Example counter" />`. |
| Example client component | `components/counter.tsx` (`Counter`) | `"use client"`. Holds a `useState` count starting at 0 in memory, shown in an `<output>` inside a `<section>` labelled by `label`. An "Increment" button adds 1. No persistence and no other props. |
| Counter test | `components/counter.test.tsx` | Two behavior tests (see below). |

There are no other routes, route handlers, middleware or data-fetching code in the repo. The Counter exists so the template ships with a real test: its doc comment says psd-ci fails repos with zero tests by design.

The test asserts rendered behavior only. It finds the region by its name "Widgets", checks that the `status` role (the implicit role of `<output>`) starts at "0", and checks that two clicks on the "Increment" button show "2".

[Kickoff step 3](../planning/roadmap-and-decisions.md#kickoff-sequence-docskickoffmd) in `docs/KICKOFF.md` says to replace the template's counter component and test with real ones in Phase 1. Tests are colocated beside components as `*.test.tsx`.

## Tooling configuration

- **Scripts** (`package.json`): `dev` (`next dev`), `build` (`next build`), `start`, `lint` (`eslint .`), `typecheck` (`tsc --noEmit`), `test` (`vitest run`), `test:watch` (`vitest`).
- **Vitest** (`vitest.config.ts`): React plugin, `jsdom` environment, `globals: true` (the config comment says this is needed for Testing Library auto-cleanup between tests), setup file `vitest.setup.ts`, which loads the `@testing-library/jest-dom/vitest` matchers such as `toBeInTheDocument`. Test discovery is limited to `**/*.test.{ts,tsx}`, excluding `node_modules` and `.next`.
- **ESLint** (`eslint.config.mjs`): `eslint-config-next` core-web-vitals and TypeScript configs, with global ignores for `.next`, `out`, `node_modules`, `next-env.d.ts`, `coverage`, `design` and `vendor`. For `**/*.test.{ts,tsx}` files it sets `vitest/expect-expect`, `vitest/no-focused-tests` and `vitest/no-disabled-tests` to error. Do not loosen these rules; see [anti-patterns](../operations/ci-and-workflow.md#anti-patterns-that-fail-review).
- **TypeScript** (`tsconfig.json`): `strict` and `noUncheckedIndexedAccess`, `isolatedModules`, `@/*` alias to the repo root (no current file uses it; the app imports `../components/counter` by relative path), and `design` and `vendor` excluded from type checking.
- **Next** (`next.config.ts`): only `reactStrictMode: true`.
- `design/` and `vendor/` are reference and third-party material. The app does not import from `design/` (see [design system](../design/brand-and-design-system.md)).

## Validation commands

Use these exact commands from `AGENTS.md`:

| Check | Command | When |
|---|---|---|
| Dev server | `bun run dev` | local work |
| Unit tests | `bun run test` (focused: `bun run test components/counter.test.tsx`) | any component change |
| Lint | `bun run lint` | any change; includes the test-quality rules |
| Types | `bun run typecheck` | any TypeScript change |
| Production build | `bun run build` | before a PR; `AGENTS.md` says it must pass |

Always run tests with `bun run test`, which runs `vitest run`. Do not run bare `bun test`: that invokes Bun's own test runner, which ignores this Vitest, jsdom and Testing Library setup.

CI runs `psd-ci` on pull requests through a reusable workflow in `PSD401/.github`. That workflow's internals are not in this repo.

## Change guidance

- Server Components by default. Add `"use client"` only for state, effects or event handlers, and fetch data in Server Components rather than Client Components.
- Tests assert rendered behavior (roles, text, interactions), not snapshots or implementation details. Weakening or deleting an assertion must be declared in the PR body.
- Replacing the Counter is planned work; removing its test without a replacement that asserts behavior would leave the repo with zero tests and fail `psd-ci`.
