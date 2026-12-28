---
type: Product Spec
title: Surfaces and routes
description: Maps the built user-facing surfaces of the athletics app (district hub, per-school sites, families and alerts pages, signed-in Athletics Studio, and API and route handlers) against the planned routes in the spec, with the access rule for each group.
tags: [product, routes, public-site, studio, api]
openwiki:
  roles: [domain]
  change_kinds: [routing, ui, public-site]
  source_paths: [docs/SPEC.md, design/README.md, design/canvas.json]
  invariants: [Every public page pattern exists for both schools as a shared template with a school theme., Coach email addresses are never shown publicly., Status is conveyed by a word, never colour alone.]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-fb9a91a1723cebe1022a9f56
    resource: repo://app/%5Bschool%5D/feed/page.tsx
  - id: openwiki-source-e87a93836425a98dfd155f02
    resource: repo://app/%5Bschool%5D/game/%5Bid%5D/page.tsx
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-839f777073d4d7717c38b28b
    resource: repo://app/%5Bschool%5D/schedule/page.tsx
  - id: openwiki-source-ddf8f4717df4e16385c18a9c
    resource: repo://app/%5Bschool%5D/staff/page.tsx
  - id: openwiki-source-b657ef7337422d8dec8e649e
    resource: repo://app/%5Bschool%5D/teams/%5Bsport%5D/page.tsx
  - id: openwiki-source-776e3b287e5496990ea676c3
    resource: repo://app/alerts/actions.ts
  - id: openwiki-source-c78e1f152e60fec495dc82fe
    resource: repo://app/alerts/page.tsx
  - id: openwiki-source-b082b708c6c152aa318266f6
    resource: repo://app/api/calendar/%5Bfeed%5D/route.ts
  - id: openwiki-source-1890952d1139cdf6bd83a282
    resource: repo://app/api/games/%5Bid%5D/ics/route.ts
  - id: openwiki-source-a033c1c768c326d629fbfd90
    resource: repo://app/api/health/route.test.ts
  - id: openwiki-source-cb8dbb28d49f672186ae4f68
    resource: repo://app/api/health/route.ts
  - id: openwiki-source-2bebf081ade4d8a6a508e327
    resource: repo://app/connect/page.tsx
  - id: openwiki-source-5e214137cb5071c210f8ec39
    resource: repo://app/families/page.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-f5fbab601cec7b26babc0562
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.test.ts
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-f63ba5482783f8aa31cd7fbd
    resource: repo://app/page.tsx
  - id: openwiki-source-eedcd97e461041d0dc2226b1
    resource: repo://app/studio/assistants/page.tsx
  - id: openwiki-source-013311f0529f2129ff102baf
    resource: repo://app/studio/layout.tsx
  - id: openwiki-source-b475e089fc3011481f2ae003
    resource: repo://app/studio/page.tsx
  - id: openwiki-source-e663425dcf4ede2222b5f308
    resource: repo://app/studio/photos/%5Bid%5D/upload/route.ts
  - id: openwiki-source-53d6d682d73f0c7d89a7329b
    resource: repo://app/studio/photos/new/page.tsx
  - id: openwiki-source-bc0741f4f24016d50740527e
    resource: repo://app/studio/post/submit/route.ts
  - id: openwiki-source-6f843ed2186f49bbfcbe3f9d
    resource: repo://app/studio/stories/%5Bid%5D/page.tsx
  - id: openwiki-source-e63a942df232062eb5d73407
    resource: repo://app/studio/teams/%5Bid%5D/page.tsx
  - id: openwiki-source-43508ef342bd6031ce5045b5
    resource: repo://components/hub/hub-header.tsx
  - id: openwiki-source-c658d476da79db2aa2d040a2
    resource: repo://components/school/phone-tabbar.tsx
  - id: openwiki-source-fe6f19bdc0ee863f6d2ca5d3
    resource: repo://components/school/school-sections.tsx
  - id: openwiki-source-46ce9e5434166e60c45ce207
    resource: repo://components/studio/consent-buttons.tsx
  - id: openwiki-source-a32521a3e798a0a5f69faad2
    resource: repo://docs/PLAN.md
  - id: openwiki-source-8505c4ede282a39f4e898e17
    resource: repo://e2e/smoke.spec.ts
  - id: openwiki-source-e29abce5aeab0762321cd116
    resource: repo://e2e/studio.spec.ts
  - id: openwiki-source-dac2c020a8fb1330f5211197
    resource: repo://lib/auth/oauth-flow.ts
  - id: openwiki-source-7efb155c893579e9246e53d8
    resource: repo://lib/schools/content.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Surfaces and routes

**Consult this page** to find which route a surface lives at, whether it is public, signed-in Studio or an API handler, and whether the route is built or only planned. The routes below were checked against the `app/` tree. The design screens in `design/*.dc.html` are reference only and are not imported by the app; the spec tables in `docs/SPEC.md` are the planning source.

## Status legend

- **Built**: a file exists under `app/` and renders or serves the surface.
- **Planned**: named in the spec or the design README, with no route file in `app/`.
- **Differs**: built, but at a different path than the spec suggests.

## Surfaces at a glance

| Surface | Built route | Audience | Access |
|---|---|---|---|
| District hub | `/` | Families, both schools | Public |
| Gig Harbor (Tides) site | `/ghh` and sub-routes | Tides families | Public |
| Peninsula (Seahawks) site | `/phs` and sub-routes | Seahawks families | Public |
| Follow a team, families | `/alerts`, `/families` | Families | Public, no account |
| Athletics Studio | `/studio` and sub-routes | Coaches, athletic directors, secretaries, volunteer photographers | Signed in; scoped by role |
| Studio sign-in and assistant consent | `/sign-in`, `/connect` | Studio users, AI assistants acting for them | Public entry; consent needs a verified request |
| API and handlers | `/api/*`, `/media/*`, `/mcp`, `/studio/*/route.ts` | Calendar apps, load balancer, photo viewers, Studio forms, MCP clients | Mixed; see below |

The two school sites share one template. The school slug is the only per-school input: `app/[school]/…` routes are the same files for `ghh` and `phs`, and `lib/schools/content.ts` supplies the per-school words, links, images and layout (`tides` or `seahawks`). `app/[school]/page.tsx` pre-declares only `ghh` and `phs` and sets `dynamicParams = false`, so other slugs do not render.

## District hub (`/`)

`app/page.tsx` is the hub. It calls `connection()` so Live, Tonight and Final states use the request time, loads games, schools, honors and teams, and renders the hub header, hero, score ticker (`#scores`), a seven-day week board (`#week`), the Fish Bowl band (`#fishbowl`), school cards, the families grid, and the follow-a-team form (`#alerts`). The hub header links to `/ghh`, `/phs`, `/families`, and in-page anchors; `/#alerts` is the follow-a-team entry. Search and the EN · ES toggle are not built: the header comment says they wait until they work.

## Per-school public pages

All of these live under `app/[school]/`. Each one looks up the school with `listSchools`, returns `notFound()` when the slug is unknown, and renders the shared `Masthead`, `UtilityBar`, `SchoolFooter` and, on phones, `PhoneTabBar`.

| Route | File | Built behaviour |
|---|---|---|
| `/ghh`, `/phs` | `app/[school]/page.tsx` | Home. Ticker, marquee hero, "my teams" for the current term, seven- or eight-day week grid, latest finals, stories (up to four published), season form, team tabs, follow-a-team, quick links. The `seahawks` layout swaps the hero, adds a live strip and a Fish Bowl champions band. |
| `/[school]/schedule` | `schedule/page.tsx` | Master schedule for the whole school. Filters come from search params through `parseFilters`; `?view=month` selects the month view, list is the default. Times are labelled Pacific. |
| `/[school]/teams/[sport]` | `teams/[sport]/page.tsx` | One template for every sport and level. The level comes from `?level=`, defaulting to varsity, then the first team. The page shows the schedule and results table, the roster, the coach note, documents, partners, album cards and the latest feed posts. Unknown sports return `notFound()`. |
| `/[school]/game/[id]` | `game/[id]/page.tsx` | Game-day page for one game. The game must belong to the slug (`game.schoolSlug !== slug` returns not found). Shows status tag, countdown, tickets (home games), Watch or Calendar, Directions, the "Know before you go" accordion for home games, a follow-this-sport link to `/alerts?team=`, up-next and latest-final cards. |
| `/[school]/photos` | `photos/page.tsx` | Photo index. |
| `/[school]/photos/[album]` | `photos/[album]/page.tsx` | Album page. |
| `/[school]/photos/[album]/[photo]` | `photos/[album]/[photo]/page.tsx` | One photo with description, previous and next links, and a report action (`actions.ts`). |
| `/[school]/feed` | `feed/page.tsx` | Coach posts from every team, filtered by `?team=<sport slug>`. It states there are no likes or comments. |
| `/[school]/staff` | `staff/page.tsx` | Athletics office contacts and one head-coach card per sport (the varsity team's coach). The page shows names and roles and no email addresses. |
| `/[school]/stories/[slug]` | `stories/[slug]/page.tsx` | One published story. There is no public stories index route; stories appear on the school home. |

The school navigation (`Masthead`) links Schedule, Photos, Feed and Coaches to these routes. Teams, Scores, Fan Zone, Tradition/Community, Forms and Follow a team are in-page anchors on the home page, and go back to `/{slug}#…` from other pages.

### Phone patterns

`components/school/phone-tabbar.tsx` renders a four-tab bottom bar: Today (`/{slug}`), Schedule, Scores (`/{slug}#results`) and Teams (`/{slug}#teams`). Its comment says it is hidden above 640 px. The school home, schedule, game-day, team and feed pages import it. The bar only switches the `current` tab for the page that renders it.

## Families and alerts

- **`/families`** (`app/families/page.tsx`) lists the registration steps from `lib/families/steps`. Each step shows its how-to lines and a link where one exists; steps without a link show "Link coming soon. Your athletics office can help now." Registration itself stays in Final Forms, which the page links to. The athletics office contacts for both schools are shown in a side panel.
- **`/alerts`** (`app/alerts/page.tsx`) is the follow-a-team form: team select, contact (email or mobile), and two options (schedule changes, final scores). Submission calls `startFollowAction`, which creates a follower and redirects to **`/alerts/confirm?f=<id>`**, where the code is entered. Validation errors go back to `/alerts?error=…`, keeping the team if it is a valid id. Unsubscribe is at **`/alerts/stop`**. The same form is embedded on the hub and on each school home, and both submit to the same action.

## Athletics Studio (signed in)

Studio is a set of pages under `app/studio/` with a shared layout (`app/studio/layout.tsx`).

### Access rule

The layout calls `requireStudio()`, and every Studio page calls `requireStudio(next)` with its own path. A signed-out visitor is redirected to `/sign-in?next=…`. `requireStudio` (`lib/studio/context.ts`) loads the session, the actor's grants for the Pacific date, all schools and teams, and the teams the person can draft for or upload to. Page-level scope checks then return `notFound()` rather than an error page: for example, the story editor requires `story.draft` or `content.takedown` on the story's scope, and the team page requires `team.edit` or `roster.view`. Action-level checks live in each `actions.ts` file.

```mermaid
sequenceDiagram
    participant Visitor
    participant Layout AS as Studio layout
    participant Ctx AS as requireStudio
    participant Session AS as Auth session
    participant Actor AS as loadActor and can
    Visitor->>Layout: GET studio route
    Layout->>Ctx: requireStudio with next path
    Ctx->>Session: getSession with request headers
    alt no session
        Ctx-->>Visitor: redirect to sign-in with next
    else session found
        Ctx->>Actor: load grants for today
        Actor-->>Ctx: actor and scope checks
        Ctx-->>Layout: person, schools, teams, myTeams
        Layout-->>Visitor: nav filtered by can checks
    end
```

Caption: every Studio page passes through this gate. The layout's navigation shows only the items the person's grants allow.

### Navigation and built pages

The layout always shows **Today**, **Activity** and **Assistants**. It adds:

| Nav item | Route | Shown when |
|---|---|---|
| Team pages | `/studio/teams`, `/studio/teams/[id]` | The person has at least one team (draft or photo rights) |
| Stories | `/studio/stories`, `/new`, `/[id]` | Same as Team pages |
| Post | `/studio/post` (+ `/submit` route) | `feed.post` on any team |
| Photos | `/studio/photos`, `/new`, `/[id]` (+ `/upload` route) | `photo.upload` on any team, or `content.takedown` at any school |
| People and roles | `/studio/people` (+ `/export` route) | The person can assign a head coach at some school |

The layout's comment says "Pages are added here as they're built", so this list is the authoritative built set.

- **Today** (`/studio`) shows the coach's or athletic director's day: a draft-story decision, schedule changes awaiting confirmation (from the `scheduleChange` table, with a note that Arbiter sync arrives later), the coming-up list, record stats and a team-page checklist. A signed-in person with no assignment sees a message to ask an athletic director to add them.
- **Stories**, **Team pages**, **Photos**, **People and roles**, **Activity** (audit log with undo) and **Assistants** (connected MCP assistants, turn off) are the other built Studio surfaces.
- **Sign-in** (`/sign-in`) is outside the Studio gate. It offers Google sign-in for the district domain, and a development-only list of sample people when `devSignInEnabled()` is true.
- **Connect** (`/connect`) is the consent screen for an AI assistant. It verifies the signed OAuth query, sends a signed-out person to sign-in, looks up the client, and lists what the assistant can and cannot do. Its footer points to Activity and Assistants.

### Planned Studio routes not built

- **`/studio/schedule-sync`** (AD only, SPEC §3) has no route file and no nav entry. Today's page says the Arbiter sync is not connected yet.
- **`/studio/media`** is built as **`/studio/photos`** (the review view is shown to athletic directors on the same page).
- **`/studio/media/albums/new`** is built as **`/studio/photos/new`**.
- **`/studio/agents`** is built as **`/studio/assistants`**.
- **`/studio/stories/:id`** is built as **`/studio/stories/[id]`** and is gated by `story.draft` or `content.takedown`.
- **`/studio/post`** is built with the same path the spec names, but as a standard page with a route handler for the submit step.

## API and route handlers

| Route | File | Behaviour |
|---|---|---|
| `/api/health` | `app/api/health/route.ts` | Shallow `GET` for the load balancer: returns `{ ok: true }` with `no-store`. It does not check the database. |
| `/api/calendar/ghh.ics`, `/api/calendar/phs.ics` | `app/api/calendar/[feed]/route.ts` | Calendar feed for a school. Only `ghh.ics` and `phs.ics` resolve; other names return 404. Query params (`sport`, `level`, and the other filters) narrow the games. Responses carry `public, max-age=900`. |
| `/api/games/[id]/ics` | `app/api/games/[id]/ics/route.ts` | One game as an attachment file. Responses are `no-store`. The game page's Calendar action links here. |
| `/media/[photo]/[size]` | `app/media/[photo]/[size]/route.ts` | Photo bytes. `size` is `thumb`, `card` or `full`; the full-size copy is never served here. Published photos are public with `max-age=300`. Held or draft photos return 404 unless the session holder has `photo.upload` or `content.takedown` for the photo's scope. |
| `/mcp` | `app/mcp/route.ts` | `POST` only: the MCP endpoint, wrapped in `requireMcpAuth`, which checks the bearer token's signature, issuer, audience and expiry. `GET` and `DELETE` return 405. |
| `/studio/post/submit` | `app/studio/post/submit/route.ts` | Sideline post (photo, score or note). Rejects a request whose `Origin` does not match the request URL with 403; unsigned requests redirect to sign-in; photos are limited to 25 MB each. |
| `/studio/photos/[id]/upload` | `app/studio/photos/[id]/upload/route.ts` | Album upload. The same `Origin` check and 303 redirects. Up to 20 files per request. Upload messages report held photos for coach review. |
| `/studio/people/export` | `app/studio/people/export/route.ts` | Access list as CSV for the schools the person manages. `no-store`. Returns 404 when the person manages no school. |
| `/api/auth/[...all]` | `app/api/auth/[...all]/route.ts` | Better Auth HTTP handler (Google callback and OAuth endpoints). Documented in `docs/PLAN.md`, and the OAuth consent code calls `/api/auth/oauth2/*`. This review could not read the file from the working tree (the tool rejects the `[...all]` path), so treat its presence as unverified here; see [identity and sign-in](../integrations/identity-and-sign-in.md). |

The `/api/games/[id]` directory has no handler of its own; only its `ics` child exists.

## Built versus planned: public requirements

The spec's public requirements (SPEC §4) map to the app as follows.

- **Every game** shows date, time, level, opponent, home or away, and actions. The game page shows Tickets on home games, Watch when a stream URL exists (otherwise Calendar), Directions when a venue address exists, and "Add to calendar" through the ICS route. The status words are Live, Tonight, Final, Updated and Result not reported (see [schedule and game states](../domain/schedule-and-game-states.md)).
- **Score ticker** and **countdowns** are built (`ScoreTicker`, `CompactCountdown`). Reduced-motion handling is not checked in this review.
- **Calendar subscriptions** are built per school with filters (`/api/calendar/ghh.ics?sport=…&level=…`). Per-team subscription uses the same query parameters. ICS and the Google, Apple or Outlook buttons are not separately verified.
- **Follow a team** is built (see above), with no account and a code confirmation step.
- **Team pages for every sport and level** come from one template.
- **Staff directory** shows coach names and roles. The page does not show coach email addresses.
- **Families hub** is built; registration is not rebuilt.
- **EN · ES** is not built.
- **Monthly athletics updates as pages** and **partner or sponsor blocks** appear on the school home and team pages (`Partners`, team sponsors).
- **Feed without likes or comments** is built.

## Tests that matter

- Route tests: `app/api/health/route.test.ts` and `app/media/[photo]/[size]/route.test.ts`.
- End-to-end specs in `e2e/`: `hub`, `school`, `phs`, `schedule`, `gameday`, `team`, `feed`, `photos`, `staff`, `families`, `alerts`, `phone`, `mcp`, `smoke`, and `studio`, `studio-people`, `studio-photos`, `studio-stories`, `studio-team`.
- Component tests that cover public surfaces: `components/hub/hub-week.test.tsx`, `components/school/feed-list.test.tsx`, `components/school/schedule-view.test.tsx`, `components/school/teams-tabs.test.tsx`, `components/school/coach-directory.test.tsx`, `components/school/stories-section.test.tsx`.

## Change guidance

- Add a public route as a file under `app/[school]/` so both schools get it, and read school-specific words from `lib/schools/content.ts`. Do not copy the page per school.
- Add a Studio page under `app/studio/`, call `requireStudio` with its own path, and add a nav item in `app/studio/layout.tsx` gated by the matching `can` check. Route handlers that take form posts must keep the `Origin` check.
- Placeholders in brackets in the design comps (coach names, gate and parking details, sponsors) stay placeholders until the athletics office supplies them. The game page shows bracketed text in "Know before you go" for this reason.
- When the spec and the design disagree, follow the spec and note the decision in `docs/DECISIONS.md`.
