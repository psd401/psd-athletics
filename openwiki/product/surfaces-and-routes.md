---
type: Product Spec
title: Surfaces and routes
description: Maps every built public route, Studio route, alert and calendar endpoint, and the MCP endpoint in the app/ tree to its source file and design intent, and marks which Studio routes are built versus only designed.
tags: [product, routes, public-site, studio, app-router]
openwiki:
  roles: [domain]
  change_kinds: [routing, ui, public-site]
  source_paths: [docs/SPEC.md, design/README.md, design/canvas.json, app, lib/config/site.ts]
  invariants: [Every public page pattern exists for both schools as a shared template with a school theme., Coach email addresses are never shown publicly., Status is conveyed by a word, never colour alone.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-fb9a91a1723cebe1022a9f56
    resource: repo://app/%5Bschool%5D/feed/page.tsx
  - id: openwiki-source-e87a93836425a98dfd155f02
    resource: repo://app/%5Bschool%5D/game/%5Bid%5D/page.tsx
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-7e7f7cb7c8259b2bba79669d
    resource: repo://app/%5Bschool%5D/photos/%5Balbum%5D/%5Bphoto%5D/page.tsx
  - id: openwiki-source-024463755d7a968cd86ea286
    resource: repo://app/%5Bschool%5D/photos/page.tsx
  - id: openwiki-source-839f777073d4d7717c38b28b
    resource: repo://app/%5Bschool%5D/schedule/page.tsx
  - id: openwiki-source-ddf8f4717df4e16385c18a9c
    resource: repo://app/%5Bschool%5D/staff/page.tsx
  - id: openwiki-source-8bc120c44945d6522e7daaf5
    resource: repo://app/%5Bschool%5D/stories/%5Bslug%5D/page.tsx
  - id: openwiki-source-b657ef7337422d8dec8e649e
    resource: repo://app/%5Bschool%5D/teams/%5Bsport%5D/page.tsx
  - id: openwiki-source-e3695face4270e9a5adbe811
    resource: repo://app/alerts/confirm/page.tsx
  - id: openwiki-source-c78e1f152e60fec495dc82fe
    resource: repo://app/alerts/page.tsx
  - id: openwiki-source-fe17762cd9b975e399882674
    resource: repo://app/alerts/stop/page.tsx
  - id: openwiki-source-b082b708c6c152aa318266f6
    resource: repo://app/api/calendar/%5Bfeed%5D/route.ts
  - id: openwiki-source-1890952d1139cdf6bd83a282
    resource: repo://app/api/games/%5Bid%5D/ics/route.ts
  - id: openwiki-source-cb8dbb28d49f672186ae4f68
    resource: repo://app/api/health/route.ts
  - id: openwiki-source-2bebf081ade4d8a6a508e327
    resource: repo://app/connect/page.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-1d7f0a25e1ca953b5bdaa4a1
    resource: repo://app/sign-in/page.tsx
  - id: openwiki-source-b0a5d1877f5f67302d2d527a
    resource: repo://app/studio/activity/page.tsx
  - id: openwiki-source-eedcd97e461041d0dc2226b1
    resource: repo://app/studio/assistants/page.tsx
  - id: openwiki-source-013311f0529f2129ff102baf
    resource: repo://app/studio/layout.tsx
  - id: openwiki-source-b475e089fc3011481f2ae003
    resource: repo://app/studio/page.tsx
  - id: openwiki-source-bee474171005e9ec9db07e28
    resource: repo://app/studio/people/export/route.ts
  - id: openwiki-source-48be1cfe3f8fd28e0bef2a14
    resource: repo://app/studio/photos/page.tsx
  - id: openwiki-source-bc0741f4f24016d50740527e
    resource: repo://app/studio/post/submit/route.ts
  - id: openwiki-source-6f843ed2186f49bbfcbe3f9d
    resource: repo://app/studio/stories/%5Bid%5D/page.tsx
  - id: openwiki-source-96bc991d66150cc3fbcd87d6
    resource: repo://components/hub/hub-sections.tsx
  - id: openwiki-source-5ebbe4a529ace401f75fba51
    resource: repo://components/school/coach-directory.tsx
  - id: openwiki-source-fe6f19bdc0ee863f6d2ca5d3
    resource: repo://components/school/school-sections.tsx
  - id: openwiki-source-dac2c020a8fb1330f5211197
    resource: repo://lib/auth/oauth-flow.ts
  - id: openwiki-source-7efb155c893579e9246e53d8
    resource: repo://lib/schools/content.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Surfaces and routes

**Consult this page** to decide which route a feature belongs to, which source file serves it, and whether a designed screen is actually built. Route facts come from the `app/` tree; design intent comes from `docs/SPEC.md` §1, §3 and §4. The design comps in `design/*.dc.html` are reference only: the app does not import them, and this wiki does not quote them, so use the file names in the tables as pointers.

## Surfaces

| Surface | URL | Audience | Look |
|---|---|---|---|
| District hub | `athletics.psd401.net` (`/`) | Families, both schools | Neutral night ink with both school colours |
| Gig Harbor High School (Tides) | `/ghh` | Tides families | Navy, Columbia blue, wave motif |
| Peninsula High School (Seahawks) | `/phs` | Seahawks families | Deep teal-green, silver, chevron motif |
| Athletics Studio (CMS) | `/studio` | Coaches, ADs, secretaries | Nexus design system |

The site replaces the athletics pages on the school sites and the PlayOn sites. Back-end pieces: [Arbiter sync and alerts](../integrations/schedule-sync-and-alerts.md) and the [MCP server](../integrations/mcp-server-and-agents.md). Visual rules live in the [design system page](../design/brand-and-design-system.md). The request-level architecture is in [current app](../architecture/current-app.md).

## How the route tree is organised

- The hub is the root page, `app/page.tsx`. It is one server component that loads games, schools, honors and teams, then renders the week grid, score ticker, Fish Bowl band, school cards, families grid and the follow-a-team form. It calls `connection()` first, so Live, Tonight and Final states are computed per request.
- Each school is not a separate route tree. Everything under `app/[school]/` is one dynamic segment. Those pages set `dynamicParams = false` and `generateStaticParams` returns only `ghh` and `phs`, and each page also returns `notFound()` when `lib/schools/content` has no entry for the slug. Unknown slugs therefore 404, and both schools share one template with a per-school theme.
- Inside the school template, `app/[school]/page.tsx` picks one of two layouts from `content.layout`: `tides` (Gig Harbor home) or `seahawks` (Peninsula home). Both use the same shared section components. The phone variants described in the design are not separate routes; the same pages include the phone tab bar and the phone-first sections.
- Studio pages live under `app/studio/` and sit behind `requireStudio`, which is covered below.

## Public routes

| Route | Source file | Design intent | Status and notes |
|---|---|---|---|
| `/` | `app/page.tsx` | `Main` (split hero, combined week with filters, Fish Bowl band, families hub, follow-a-team) | Built. The week grid reads "Synced from Arbiter" only when every game is from Arbiter; otherwise it says it comes from the fall schedule snapshot. |
| `/ghh`, `/phs` | `app/[school]/page.tsx` | `GHHS-Home` and `PHS-Home` | Built. Tides layout has the hero, this-week grid, season form cards and tradition band; Seahawks layout has the match hero, live strip, week board, champions band, pillars and athletics office. |
| `/[school]/teams/[sport]` | `app/[school]/teams/[sport]/page.tsx` | `GHHS-Football` (pattern for every team) | Built as one template for every sport. The level switcher is the `?level=` query parameter and defaults to varsity. The page shows schedule and results, team albums and team feed posts. |
| `/[school]/schedule` | `app/[school]/schedule/page.tsx` | `PHS-Schedule` (pattern for both) | Built as the master schedule for both schools, with filter query parameters shared with the calendar feeds. |
| `/[school]/game/[id]` | `app/[school]/game/[id]/page.tsx` | `GHHS-GameDay-Mobile` | Built. The page only loads a game whose school slug matches the URL. The know-before-you-go section still holds bracketed placeholders (gates, parking, bag policy) until the athletics office supplies the details. |
| `/[school]/photos` | `app/[school]/photos/page.tsx` | `GHHS-Photos` | Built. Album grid with team filter, a "From the sidelines" block linking to the feed, and the photo-release explainer that links to Final Forms. |
| `/[school]/photos/[album]` and `/[school]/photos/[album]/[photo]` | `app/[school]/photos/[album]/page.tsx`, `app/[school]/photos/[album]/[photo]/page.tsx` | Lightbox (download, share, follow, report) | Built. The photo page carries the report action (`actions.ts`). See [photos](../domain/photos.md). |
| `/[school]/feed` | `app/[school]/feed/page.tsx` | `PHS-Feed-Mobile` ("pattern for both schools") | Built for both schools, not only phones. Team filter through `?team=`. The page states there are no likes or comments. |
| `/[school]/staff` | `app/[school]/staff/page.tsx` | `PHS-Staff` (pattern for both schools) | Built. Athletics office contacts plus one head-coach card per varsity sport, with season filter and search. See the note on coach contact below. |
| `/[school]/stories/[slug]` | `app/[school]/stories/[slug]/page.tsx` | Story pages attached to teams | Built. Only published stories resolve; drafts and unpublished stories return not found. |
| `/families` | `app/families/page.tsx` | Families hub (SPEC §4) | Built at hub level, not under a school. It renders the registration steps from `lib/families/steps` and links out to Final Forms. Registration is not rebuilt. |
| `/alerts`, `/alerts/confirm`, `/alerts/stop` | `app/alerts/page.tsx`, `app/alerts/confirm/page.tsx`, `app/alerts/stop/page.tsx` | Follow a team (SPEC §9) | Built. See the alerts section below. |
| `/sign-in`, `/connect` | `app/sign-in/page.tsx`, `app/connect/page.tsx` | Studio sign-in and assistant consent | Built. See the agent access section below. |

Two design features are not in the app code as far as the current components show:

- **Coach messaging.** The staff page shows coach names and links to team pages, and it renders no coach email addresses. The page text says a "Message the coach" button is coming and that until then the athletics office can pass a message along. The relay button is not built.
- **EN · ES toggle.** The SPEC puts a language toggle in the header. The header component in `components/school/school-sections` has no language switch, so treat bilingual output as unbuilt. The open question is in [open questions](../planning/roadmap-and-decisions.md#open-questions).

## Studio routes: built versus designed

Every Studio page resolves its viewer through `requireStudio`, so the route table below is also a list of what a signed-in person can reach. The `/studio/*` path names in the design files do not always match the app. The table uses the app path and marks the status.

| Design route (SPEC §3) | App route | Status |
|---|---|---|
| `/studio` (`CMS-Today`) | `app/studio/page.tsx` | **Built.** Shows a coach's day with decision cards, context chips, a status strip and the team-page checklist. |
| `/studio/stories/:id` (`CMS-Story-Editor`) | `app/studio/stories/[id]/page.tsx` | **Built without the agent.** The page comment says it is the editor "without the agent"; the agent-drafted recap and "Needs you" blocks are not in this route. |
| `/studio/media/albums/new` (`CMS-Photo-Upload`) | `app/studio/photos/new/page.tsx` | **Built under a different path.** Album creation. |
| `/studio/post` (`CMS-Sideline-Mobile`) | `app/studio/post/page.tsx`, submit in `app/studio/post/submit/route.ts` | **Built.** Posting is a page plus a route handler, because phone photos can exceed a server-action body size. |
| `/studio/media` (`CMS-Media-Review`, AD) | `app/studio/photos/page.tsx` | **Partly built.** The photos page is shared: coaches see albums for their teams, and ADs see every team at their schools plus open family reports and take-down actions. The governance panels in the design (official-account requests, social-account wind-down) are not separate routes. |
| `/studio/schedule-sync` (`CMS-Schedule-Sync`, AD) | none | **Designed only.** No route file exists under `app/studio/`, and the nav in `app/studio/layout.tsx` has no entry for it. |
| `/studio/people` (`CMS-People-Roles`, AD) | `app/studio/people/page.tsx`, export in `app/studio/people/export/route.ts` | **Built.** Shown to any person who can assign a head coach at a school, so athletic directors and secretaries. The page exports an access list as a route handler. |
| `/studio/agents` (`CMS-Agents`, AD) | `app/studio/assistants/page.tsx` | **Partly built.** Lists the signed-in person's connected assistants with a turn-off action, and shows the MCP address to connect. It has no MCP tool table; the agent activity log with undo is at `/studio/activity`. |

Studio routes that are built but not in the SPEC §3 table: `/studio/teams` and `/studio/teams/[id]` (team pages a person can edit), `/studio/stories`, `/studio/stories/new` (story list and drafting), `/studio/photos/[id]` with its upload route (album detail), and `/studio/activity` (the audit log with undo, see below).

The Studio nav in `app/studio/layout.tsx` is built from the person's grants, so a page appears only when the viewer can use it:

- **Always:** Today, Activity, Assistants.
- **When the person has team drafts:** Team pages and Stories.
- **When the person can post to a team feed:** Post.
- **When the person can upload photos to a team or take content down anywhere:** Photos.
- **When the person can assign a head coach at a school:** People and roles.

```mermaid
flowchart TD
  A["Request to a /studio route"] --> B{"Session present?"}
  B -- no --> C["Redirect to /sign-in with next param"]
  B -- yes --> D["loadActor for the person and today"]
  D --> E["Build context: schools, teams, myTeams, can()"]
  E --> F["Layout builds nav from grants"]
  E --> G["Page checks can() for the scope"]
  G -- denied --> H["notFound"]
  G -- allowed --> I["Render Studio page"]
```

Caption: how a Studio request is gated. The redirect and the layout nav come from `requireStudio` and `app/studio/layout.tsx`; per-page checks use the same `can()` helper.

## Alerts, calendar, media and API endpoints

| Endpoint | Source | Behaviour |
|---|---|---|
| `/alerts` form action (also used by the hub and school follow forms) | `app/alerts/actions.ts`, `components/hub/hub-sections.tsx`, `components/school/school-sections.tsx` | Follow-a-team starts with a team, a contact and the change and final options. The hub and school forms both post to the same `startFollowAction`. |
| `/alerts/confirm` | `app/alerts/confirm/page.tsx` | Enter the code that was sent. The follower's address is shown masked. Unknown or malformed follower ids return not found. |
| `/alerts/stop` | `app/alerts/stop/page.tsx` | Target of the stop link in every message. Stopping takes a button press on this page, so link scanners that open the URL do not stop alerts. |
| `/api/calendar/[feed]` | `app/api/calendar/[feed]/route.ts` | Serves `ghh.ics` or `phs.ics` (any other value is a 404), with `sport` and `level` filters parsed from the query string. Responses are `text/calendar` with a 900-second public cache. |
| `/api/games/[id]/ics` | `app/api/games/[id]/ics/route.ts` | One game as an attachment for "Add to calendar", with no-store caching. |
| `/media/[photo]/[size]` | `app/media/[photo]/[size]/route.ts` | Serves `thumb`, `card` or `full` WebP files. Published photos are public with a 300-second cache. Held or draft photos return not found unless the request has a session whose person can upload to that team or take content down. The private original is never served. |
| `/api/health` | `app/api/health/route.ts` | Shallow health check for the load balancer. It returns `{ ok: true }` without checking the database, so a database blip does not mark every task unhealthy. |

<!-- openwiki: broken internal link [../integrations/schedule-sync-and-alerts.md#alerts] heading anchor "alerts" does not exist in "../integrations/schedule-sync-and-alerts.md". Fix the href or restore the target, then delete this comment. -->
Alert delivery rules (SMS and email, double opt-in, quiet hours, one message per change) are in [schedule sync and alerts](../integrations/schedule-sync-and-alerts.md#alerts).

## Agent access: MCP, consent and sign-in

- **`/mcp`** (`app/mcp/route.ts`) accepts only `POST`. Each request goes through `requireMcpAuth`, which checks the bearer token's signature, issuer, audience and expiry, and answers unauthenticated calls with the RFC 9728 challenge. `GET` and `DELETE` return 405 with `Allow: POST`, because the server is stateless and opens no streams or sessions.
- The tool names in `lib/mcp/server.ts` are the seven `psd_athletics_*` tools covered by the MCP integration page. The SPEC table also lists `media_upload` and `share_to_social`; the server test expects only the seven names in code, so treat those two as designed only. `update_schedule` is deliberately not offered.
- **`/connect`** is the consent screen an assistant reaches during OAuth. It verifies the signed query parameters, asks the person to sign in if needed, and lists what the assistant can do as that person.
- **`/sign-in`** offers Google sign-in restricted to district accounts. A development sign-in path exists behind `devSignInEnabled()`. An assistant's pending authorization is carried through sign-in.
- **Gap to check.** The OAuth and sign-in code redirects to `/api/auth/...` paths (for example `lib/auth/oauth-flow.ts`), but `app/api/auth/` is an empty directory in this tree and no Better Auth Next.js handler is mounted elsewhere in the repository. Confirm where that handler is mounted before relying on these redirects.

## Public site requirements (SPEC §4)

- **Every game** shows date, time, level, opponent, home/away and actions Tickets (GoFan, home games), Watch (NFHS), Directions, Add to calendar. States: Live / Tonight / Final / Updated.
- **Score ticker** (live, tonight, final, next) pauses under `prefers-reduced-motion`; **countdowns** switch to "Live" at start time.
- **Calendar subscriptions** per school, team and filtered view (ICS + Google/Apple/Outlook), served by the calendar endpoint above.
<!-- openwiki: broken internal link [../integrations/schedule-sync-and-alerts.md#alerts] heading anchor "alerts" does not exist in "../integrations/schedule-sync-and-alerts.md". Fix the href or restore the target, then delete this comment. -->
- **Follow a team** by text or email with no account; see [alerts](../integrations/schedule-sync-and-alerts.md#alerts).
- Team pages for every sport and level from one template; stories attach to teams and optionally games.
- Staff directory relays messages so coach emails stay hidden (see the coach-messaging note above; the relay is not built yet).
- Families hub: links and plain-language steps for Final Forms registration, physicals (MyWIAA), ASB card, transportation, insurance/health forms, eligibility. Registration is **not** rebuilt.
- EN · ES header toggle: not built (see above).
- Monthly athletics updates become pages, not PDFs; partner/sponsor blocks per school and team.
<!-- openwiki: broken internal link [../domain/roles-permissions-privacy.md#accessibility-and-performance] heading anchor "accessibility-and-performance" does not exist in "../domain/roles-permissions-privacy.md". Fix the href or restore the target, then delete this comment. -->
- Responsive to 390 px; accessibility per [privacy and accessibility rules](../domain/roles-permissions-privacy.md#accessibility-and-performance).

## Change guidance

- Add a public page under `app/[school]/` so both schools get it from one template; add the slug to `lib/schools/content` only when a new school is added, and keep `generateStaticParams` in sync.
- Placeholders in `[brackets]` in designs (coach names, GH AD, sponsors, gate/parking) stay placeholders; don't invent people.
- When a design and the spec disagree, follow the spec and note it in `docs/DECISIONS.md`.
- When you build a designed Studio route, update the status column above and the nav in `app/studio/layout.tsx` in the same change.
