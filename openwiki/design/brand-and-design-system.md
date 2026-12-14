---
type: Design System
title: Brand, school themes and the Nexus design system
description: Two-layer visual system for PSD Athletics (school-themed public sites with theme tokens, Nexus for the Studio), school palettes and type, shared UI rules, the no-hex/no-px token rule and accessibility floor, and how to read the design comps.
tags: [design, brand, tokens, nexus, themes]
openwiki:
  roles: [domain, repository]
  change_kinds: [ui, theming, tokens]
  source_paths: [docs/BRAND.md, design/README.md, design/canvas.json, design/nexus-theme.css]
  invariants: [No hex colours, font families or px spacing in components when a token covers it., vendor/nexus is read-only and must be read before Studio UI work., School themes are tokens layered on Nexus., Text contrast is at least 4.5:1, touch targets are at least 44px and reduced motion is respected., Status is never colour alone., Logos come only from official files and are never redrawn or recoloured.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-1307a98427393d045f958ba3
    resource: repo://.github/CODEOWNERS
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-14f1f587e9a4a4284e31d1ee
    resource: repo://app/fonts.ts
  - id: openwiki-source-850cd942fe1e04537aa0d1df
    resource: repo://app/layout.tsx
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-013311f0529f2129ff102baf
    resource: repo://app/studio/layout.tsx
  - id: openwiki-source-8ea9b50f0cea90178ab62025
    resource: repo://components/athletics/tabs.tsx
  - id: openwiki-source-595869eb6f3b4de25c1062f7
    resource: repo://components/hub/hub.module.css
  - id: openwiki-source-d81209db1f56522525d96c53
    resource: repo://components/school/school.module.css
  - id: openwiki-source-2f6206d6ff9a1ebc89a7610e
    resource: repo://components/studio/ui.tsx
  - id: openwiki-source-a9632bd31c77ef3229e2c206
    resource: repo://design/nexus-theme.css
  - id: openwiki-source-31b494b9d1ddaa3b09fd3808
    resource: repo://design/README.md
  - id: openwiki-source-dd3bd3cd235a0035720bf6cb
    resource: repo://docs/BRAND.md
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-b27e9feed0debf4beca71a80
    resource: repo://docs/QUESTIONS.md
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-8739c7677a89fe54a5bb818a
    resource: repo://e2e/axe.ts
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-5e753d9d77984cb67aae1517
    resource: repo://playwright.config.ts
  - id: openwiki-source-716cf2514c3f8b7de53302c3
    resource: repo://styles/themes.css
  - id: openwiki-source-2690bca2ac82c010bc0c4fc4
    resource: repo://styles/themes.test.ts
  - id: openwiki-source-df14baa98c7e66700a5b680e
    resource: repo://styles/tokens.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Brand and design system

**Consult this page** before writing any UI. Sources: `docs/BRAND.md`, `design/README.md`, `AGENTS.md`, `styles/themes.css` and `app/layout.tsx`. The planned route set is in [surfaces and routes](../product/surfaces-and-routes.md).

**Status:** the token wiring is in place. `app/layout.tsx` loads the Nexus `vendor/nexus/tokens.css`, then `styles/themes.css`, and attaches the three `next/font` families from `app/fonts.ts` as CSS variables. Public school and hub pages and the Athletics Studio shell are built on these tokens. The approved comps in `design/` remain the visual reference, and the rules below are the contract that any new UI must meet.

## Two layers

- **Public sites** (district hub, `/ghh`, `/phs`) use a shared athletics system with a per-school theme. This is not Nexus. Spacing, radii, motion, breakpoints and z-index come from Nexus tokens. School colours and the athletics typefaces are defined once as theme tokens (CSS variables), never as raw values in components. Reading PSD standards/10 this way awaits Technology Services' sign-off (question #13 in `docs/QUESTIONS.md`), so the decision is recorded as pending in `docs/DECISIONS.md`.
- **Athletics Studio** (the coach CMS, `/studio`) uses Nexus as-is from `vendor/nexus/tokens.css`, with the Nexus theme by default (the Studio layout sets `data-theme="nexus"`). It must work in all five Nexus themes. The Nexus bundle targets React 18 while the app is on React 19 (question #15).

```mermaid
flowchart TD
  Nexus["Nexus tokens from vendor/nexus/tokens.css"] --> Studio["Studio pages use Nexus CSS classes with data-theme nexus"]
  Nexus --> Palettes["Raw school and hub palettes in styles/themes.css"]
  Palettes --> Semantic["Semantic --ath-* tokens per data-school"]
  Fonts["Font variables from app/fonts.ts"] --> Semantic
  Semantic --> Public["Public templates in components and app pages"]
  Public --> Check["styles/tokens.test.ts scans app and components"]
```

The diagram shows how values flow from the source token files to the components. Raw palette values stay in `styles/themes.css`, components only read `--ath-*` semantic tokens, and a Vitest check blocks raw values in component code.

Two kinds of files are not the production token source:

- `design/nexus-theme.css` holds Nexus tokens as CSS variables for the design comps only. The app uses `vendor/nexus/tokens.css`.
- `design/*.dc.html` are references, not production code, and are excluded from this wiki.

## Reading Nexus before Studio UI

`vendor/nexus/` is a read-only copy of Nexus from `psd-dev-standards` (DECISIONS #6). It is never edited and is owned through CODEOWNERS (`.github/CODEOWNERS`). ESLint ignores it, and `.openwikiignore` keeps it out of this wiki, so this page does not describe its contents. Before writing Studio UI, read `vendor/nexus/NEXUS-README.md` and `vendor/nexus/index.d.ts`. Those are the reference for the component props and the system's own rules. Studio screens follow the Nexus content rules in `docs/BRAND.md`: one primary action per view, a trust footer on every screen, context chips under the title, and undo with a stated window.

Studio screens do not mount the Nexus React bundle. `components/studio/ui.tsx` wraps Nexus's `nx-` CSS classes in small server components, and the Studio layout loads `vendor/nexus/bundle.css` (DECISIONS #73, question #15).

## Token rules

- **No raw values in components.** When a token covers a colour, font family or spacing value, components use the token. Raw hex colours, font-family names and px spacing are not allowed in component code. This is the rule in `AGENTS.md` (non-negotiables) and `docs/BRAND.md`.
- **Raw colours live in one file.** `styles/themes.css` is the only place raw colour values live: the Gig Harbor, Peninsula and hub palettes and the shared status colours. Its semantic `--ath-*` tokens are what components read.
- **Token names.** The Nexus token set uses names such as `--space-*`, `--radius-*`, `--duration-*`, `--touch-min` (44px), and semantic colour roles such as `--ink`, `--line`, `--focus`, `--action` and the `--*-soft` and `--*-ink` pairs. Use the semantic role, not the palette value.
- **School themes are tokens.** Each school's palette is a set of theme tokens layered on Nexus. A theme changes colour and type tokens, and the shared templates stay the same. Both schools use every shared public pattern. `styles/themes.test.ts` checks that every theme defines the same semantic token set.
- **Token use is checked by Vitest, not lint.** `styles/tokens.test.ts` scans the `.css` and `.tsx` files under `app/` and `components/` and fails on hex colours, literal font families, and px spacing or radius values that equal a Nexus `--space-*` or `--radius-*` token. Lint does not enforce this rule (see below).
- **Nothing is enforced by lint for design.** `eslint.config.mjs` ignores `design/` and `vendor/` and only adds test-quality rules. Accessibility and token checks run as tests, not as lint rules.

## Accessibility floor

<!-- openwiki: broken internal link [../domain/roles-permissions-privacy.md#accessibility-and-performance] heading anchor "accessibility-and-performance" does not exist in "../domain/roles-permissions-privacy.md". Fix the href or restore the target, then delete this comment. -->
These are the minimum bars for every screen. The fuller rules are in [privacy and accessibility](../domain/roles-permissions-privacy.md#accessibility-and-performance).

- **WCAG 2.1 AA.** Text contrast is at least 4.5:1. Large display text may use 3:1 at 24px and up (`docs/SPEC.md`).
- **Touch targets** are at least 44px. Nexus exposes this as the `--touch-min` token.
- **Reduced motion** is respected. The score ticker, wave drift and pulses stop under `prefers-reduced-motion`. Motion durations come from the `--duration-*` tokens.
- **Keyboard and screen readers.** Use real `<button>`, `<a>` and `<label>` elements. Every published photo has an image description. The shared `components/athletics/tabs.tsx` implements the ARIA tab pattern: arrow keys and Home and End move between tabs, and only the selected tab is in the tab order.
- **Status is never colour alone.** Status is always a word (Live, Tonight, Final, Updated, Home, Away).
- **Automated checks.** `styles/themes.test.ts` checks the listed text and background pairs in every theme at 4.5:1 (3:1 for large score numerals). Playwright with `@axe-core/playwright` runs WCAG 2.1 A and AA rules on desktop (1440px) and phone (390px) projects; see [test strategy](../testing/test-strategy.md) for how these suites are run.

## Public palettes and type

| Theme | Dark/primary | Accent | Light/page | Motif |
|---|---|---|---|---|
| Gig Harbor Tides | abyss `#011430`, navy `#022C66`, deep `#01204D` | columbia `#69ABE0` | foam `#EAF3FC`, paper `#F2F6FB` | Wave contour lines (15–25% opacity), slow drift that stops under reduced motion |
| Peninsula Seahawks | forest `#0D2726`, green `#194746`, deep `#123836` | silver `#A7A9AC` / `#B9BCC0` on dark | wash `#E5EDEC`, paper `#F2F5F5` | Chevron/wing slashes (20% opacity) |
| District hub | night `#0A111C`, ink `#0F1A28` | live red `#E5383B` | paper `#F3F5F8` | Both school palettes side by side |

The hex values above are the source values for theme tokens, not literals for components. They are defined as raw palette variables in `styles/themes.css`, and the semantic tokens that components use are mapped from them per `data-school`. Peninsula uses its logo colours, not MaxPreps' `#00824B`. The remaining tokens (ink, muted, line) are in `docs/BRAND.md`.

Type comes from Google Fonts:

- **Display:** Big Shoulders Display 700–900, uppercase, line height 0.86.
- **Text:** Barlow 400–700.
- **Labels:** Barlow Condensed 500–700, uppercase, tracked 0.08–0.16em.

These families are loaded by `next/font` in `app/fonts.ts`, and `styles/themes.css` maps them to `--ath-font-display`, `--ath-font-text` and `--ath-font-label`. The Nexus tokens use their own families for the Studio (`--font-display`, `--font-sans`, `--font-mono`, `--font-hand`). They are not the athletics families.

## Shared rules

- Buttons are verbs ("Buy tickets", "Watch on NFHS", "Directions", "Add to calendar"). No emoji.
- Icons are inline 2px stroke SVG.
- Cards have a 14–24px radius, a 1px border and a 2–3px lift on hover.
- Never place text directly on an untinted photo. Tint photos 20–35% over the darkest school colour, or use them as plain card images.
- Studio: one primary action per view, a trust footer on every screen, first-person agent wording that says what it did not change, and undo with a stated window ([agents](../integrations/mcp-server-and-agents.md)).
- Build each public page pattern once as a themed shared template. Match the comps closely, including the 390px mobile layouts.

## Logos and photos

- Logos come only from official files. The files in `design/assets/logos/` are the Gig Harbor and Peninsula marks and the PSD emblem. The GH and P files were cut from school websites, and official sources are requested (question #14). Logos are never redrawn, recoloured or AI-generated.
- The P logo's green fill disappears on green backgrounds, so it sits on a white tile there.
- Photos in `design/assets/photos/` are used as dark-tinted heroes or plain card images, under the rules above. Their credits are in `design/assets/photos/CREDITS.md`.

## Reading the design comps

`design/README.md` explains the comp format. The `.dc.html` files are approved look-and-behaviour references:

- Markup sits in `<x-dc>`. Sample data and interactions come from `renderVals()`.
- `<x-import component-from-global-scope="Nexus.Button">` mounts a Nexus component in Studio screens. Attributes become props, with kebab-case converted to camelCase.
- `design/canvas.json` lists the 18 screens with their titles and canvas positions.

The data in the comps falls into three groups:

- **Real** (as of Oct 8, 2026): schedules, scores, records, school facts and logos. Seed data is in `fixtures/fall-2026-snapshot.json`.
- **Placeholders** in `[brackets]`: coach names and bios, the Gig Harbor AD, sponsors, gate and parking details, and the booster club. Keep them as placeholders and do not invent people.
- **Illustrative**: Studio counts, the two Arbiter schedule changes on the sync screen, the family report and agent activity. They show behaviour, not real events.

## Related

- [Planned architecture](../architecture/planned-architecture.md) and [current app](../architecture/current-app.md) describe where the tokens and themes live and which parts of the app already use them.
- [CI and workflow](../operations/ci-and-workflow.md) lists the gates a UI PR goes through.
- [Quickstart](../quickstart.md) summarises the rules for new contributors.
