---
type: "Reference"
title: "Workflow: public schedule and game-day pages"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-e87a93836425a98dfd155f02
    resource: repo://app/%5Bschool%5D/game/%5Bid%5D/page.tsx
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-7a735fb8251d3c3ae2bb4b47
    resource: repo://app/%5Bschool%5D/photos/%5Balbum%5D/%5Bphoto%5D/actions.ts
  - id: openwiki-source-a493ebe689809455fe135c0f
    resource: repo://app/%5Bschool%5D/photos/%5Balbum%5D/page.tsx
  - id: openwiki-source-839f777073d4d7717c38b28b
    resource: repo://app/%5Bschool%5D/schedule/page.tsx
  - id: openwiki-source-b082b708c6c152aa318266f6
    resource: repo://app/api/calendar/%5Bfeed%5D/route.ts
  - id: openwiki-source-1890952d1139cdf6bd83a282
    resource: repo://app/api/games/%5Bid%5D/ics/route.ts
  - id: openwiki-source-f5fbab601cec7b26babc0562
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.test.ts
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-6d7576248473bd024f325880
    resource: repo://components/athletics/game-actions.tsx
  - id: openwiki-source-9edcad0ddcdb3f786b66913c
    resource: repo://components/school/schedule-view.tsx
  - id: openwiki-source-451db606ba8a276a88be08ac
    resource: repo://e2e/gameday.spec.ts
  - id: openwiki-source-483dd332c93c0cca4ab263fa
    resource: repo://e2e/photos.spec.ts
  - id: openwiki-source-74d87d490ec4cab34708d2f4
    resource: repo://e2e/schedule.spec.ts
  - id: openwiki-source-abedd00041a712137e2e859d
    resource: repo://lib/data/db.ts
  - id: openwiki-source-859bdb44208ce88fbb63e426
    resource: repo://lib/data/queries.ts
  - id: openwiki-source-eba5cebb576e20e03fda59de
    resource: repo://lib/photos/albums.ts
  - id: openwiki-source-9de01c9c738c6934539ec4b6
    resource: repo://lib/photos/cards.ts
  - id: openwiki-source-5602741c060509fc24839ca1
    resource: repo://lib/schedule/calendar-links.ts
  - id: openwiki-source-2934de623e063b3870a21788
    resource: repo://lib/schedule/filters.ts
  - id: openwiki-source-3179db6bccb834723ca66dd5
    resource: repo://lib/schedule/games.ts
  - id: openwiki-source-0c607d008248eab29d9794e5
    resource: repo://lib/schedule/ics.test.ts
  - id: openwiki-source-7a2e205691af8f2dfc304d19
    resource: repo://lib/schedule/ics.ts
  - id: openwiki-source-0e75a236b9a1c42bb1185754
    resource: repo://lib/schedule/schedule-lib.test.ts
  - id: openwiki-source-1fc63686c46e38badc1e2eeb
    resource: repo://lib/schedule/time.ts
  - id: openwiki-source-5e753d9d77984cb67aae1517
    resource: repo://playwright.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---


# Workflow: public schedule and game-day pages

Families reach the public site without signing in. A request for a school's home, its schedule, one game's page, a photo album or an `.ics` calendar feed follows the same pattern: the App Router route resolves the school slug (and game or album id), a read query in `lib/data/queries.ts` returns plain `GameView` or album rows, pure helpers in `lib/schedule/` decide the state of each game from the clock, and the page or route handler renders HTML or iCalendar text. This page follows those steps for each entry point, names what is public and what is gated, and lists the empty and unknown-state behavior that the tests pin down.

The shared data model and the Studio side of publishing are covered in [Stories, team feed and roster content](../domain/stories-and-feed.md) and [Photos](../domain/photos.md). The route inventory is in [Surfaces and routes](../product/surfaces-and-routes.md). The Arbiter sync that writes the schedule is in [Schedule sync and alerts](../integrations/schedule-sync-and-alerts.md).

## Entry points

| Family request | Route file | Reads | What it renders |
| --- | --- | --- | --- |
| `/[school]` | `app/[school]/page.tsx` | `listGames`, `listTeams`, `listHonors`, `listPublishedStories` | Home: scoreboard ticker, hero countdown, week, finals, team tabs |
| `/[school]/schedule` | `app/[school]/schedule/page.tsx` | `listGames` for one school | `ScheduleView`: list or month view, filters, subscribe links |
| `/[school]/game/[id]` | `app/[school]/game/[id]/page.tsx` | `getGame`, `listGames`, `listSchools` | Game-day page: hero, actions, know-before-you-go, up next |
| `/[school]/photos`, `/[school]/photos/[album]`, `/[school]/photos/[album]/[photo]` | the three photo pages | `albumCards`, `loadPublicAlbum` | Album grid, album, one photo with a report form |
| `/[school]/feed` | `app/[school]/feed/page.tsx` | `listFeed`, `listGames`, `listTeams` | Coach posts; no likes or comments |
| `/api/calendar/[feed]` | `app/api/calendar/[feed]/route.ts` | `listSchools`, `listGames`, `parseFilters`, `filterGames`, `calendar` | `.ics` feed for a school with optional filters |
| `/api/games/[id]/ics` | `app/api/games/[id]/ics/route.ts` | `getGame`, `calendar`, `gameSummary` | One game as an `.ics` download |
| `/media/[photo]/[size]` | `app/media/[photo]/[size]/route.ts` | `photoForServing` | Photo files as `image/webp` |

```mermaid
flowchart TD
  R["Family opens a public URL"] --> K{"Which route?"}
  K -->|"school game page"| GP["game page: load school and game"]
  K -->|"school schedule"| SP["schedule page: load all school games"]
  K -->|"school photos or album or photo"| PP["photo pages: published albums only"]
  K -->|"api calendar school.ics"| CF["calendar feed route"]
  K -->|"api games id ics"| GI["single game ics route"]
  GP --> Q["listGames and getGame in lib/data/queries.ts"]
  SP --> Q
  CF --> Q
  GI --> Q
  PP --> AL["lib/photos/albums.ts visible photos"]
  Q --> GV["GameView rows with school and venue"]
  GV --> ST["gameState in lib/schedule/games.ts"]
  GV --> FI["parseFilters and filterGames in lib/schedule/filters.ts"]
  GV --> IC["calendar in lib/schedule/ics.ts"]
  ST --> UI["Game page hero and actions or schedule rows"]
  FI --> UI
  FI --> CF
  IC --> CF
  IC --> GI
  AL --> PV["Album and photo pages and media route"]
```

Caption: the public read paths. Every schedule-facing route reads through the same `listGames` query and the same `GameView` shape, so the schedule page, the game page and the feeds agree on what a game is.

## Shared read path

`lib/data/queries.ts` is the only place these pages read games. `listGames` joins game, team, sport, school and an optional venue, and returns plain objects that are safe to pass to Client Components. It can filter by `id`, `schoolId`, and a date range. `getGame` rejects any id that is not a canonical UUID before it touches the database, and returns `null` otherwise. `listSchools` returns names, mascot, logo and the athletics office as names and roles only; email and phone stay in the database (the code comment cites DECISIONS 65).

Pages call `appDb()` from `lib/data/db.ts`. Without `DATABASE_URL` that is an in-memory PGlite database seeded from fixtures on first use. When dev sign-in is enabled, it also seeds made-up Studio people for local development and e2e.

Every page that depends on the clock calls `connection()` first, so it renders per request. `currentTime()` in `lib/schedule/time.ts` reads `ATHLETICS_NOW` when it is set (tests and demos only), and `pacificDate()` turns that instant into the Pacific calendar date used for every "today" decision.

## Game state: what the family sees

`gameState(game, now)` in `lib/schedule/games.ts` is the rule behind every status tag. The source's status wins when it is `live`, `final`, `postponed` or `cancelled`. For `scheduled` games, the clock decides:

- A past date with no reported result is `unreported`.
- A future date is `upcoming`.
- Today is `tonight` when the start time is 5 PM or later, or when there is no start time. Earlier today is `today`.

`result(game)` returns a W, L or T only for a final with both scores. The game page and schedule rows show a score only then, and `resultLabel` in `lib/photos/cards.ts` says "Never invented: no final, no label."

## Game-day page

`app/[school]/game/[id]/page.tsx` loads the game through `load(slug, id)`. That function returns `null` unless the slug is in `schoolContent`, the id resolves, `game.schoolSlug` equals the requested slug, and the school exists. Any `null` calls `notFound()`. A game from the other school's URL therefore returns 404, as does a malformed id.

After loading, the page reads the school's games once and derives four things:

- `upNext(schoolGames, game, now, 4)` lists the next four games that are not over.
- `latestFinals(..., 1)` gives the most recent final, excluding this game. The section is omitted when there is none.
- `gameDayStats` builds up to two stat tiles from the published record.
- `result(game)` decides whether the hero shows the final score or the countdown.

The hero shows a `CompactCountdown` only for `live`, `tonight`, `today` or `upcoming` games that have a start instant. A game with no start time shows an empty placeholder instead.

The action row follows these rules:

- Tickets use `game.ticketUrl`, or the school's ticket link for home games. The button is hidden once the state is `final`.
- Watch replaces Calendar when `streamUrl` is set. Otherwise the Calendar button points at `/api/games/{id}/ics`, which is the per-game feed described below.
- Directions appears only when the venue has an address.

"Know before you go" renders only for home games. Its four accordion entries still contain bracketed placeholders such as `[time]`, `[lot]` and `[Cash policy]`. The code comment says they stay until the athletics office supplies the details, so families can see that text today. The away-game test checks that the section and the ticket link are absent.

## Schedule page

`app/[school]/schedule/page.tsx` loads every game for the school with `listGames`, sorts them with `byStart`, and derives the sport and level chips from the games it actually has. It parses `searchParams` with `parseFilters` and passes the result to the client component `ScheduleView`. `?view=month` selects the month grid; anything else gives the list.

Filtering runs in the browser. `ScheduleView` holds the filter state, runs `filterGames` over the games it was given, and writes the filters back into the URL with `history.replaceState`. The search box matches opponent or sport, ignoring case. A count line shows `N of M games`, and an empty result shows "No games match those filters. Clear filters to see the whole schedule."

The source line reads "Synced from Arbiter" only when every game came from Arbiter. Otherwise it says "Fall schedule snapshot", which is a fixed label in the page.

The subscribe block builds its links from `${siteUrl}/api/calendar/${slug}.ics${filtersToQuery(filters)}`. `subscribeLinks` in `lib/schedule/calendar-links.ts` produces a `webcal` address, a Google Calendar add link, an Outlook add link, and a copyable HTTPS address. The links change as the family changes filters, so the feed a family subscribes to matches what they see.

## Calendar feed route

`app/api/calendar/[feed]/route.ts` is the only route that accepts filters for a whole school. The request flows like this:

```mermaid
sequenceDiagram
  participant C as Calendar app
  participant R as Feed route
  participant Q as listGames
  participant L as Schedule filters and ics
  C->>R: GET api calendar slug ics with query
  alt slug is not ghh.ics or phs.ics
    R-->>C: 404 Calendar not found
  else known school
    R->>Q: listSchools then listGames by schoolId
    Q-->>R: all school GameView rows
    R->>L: parseFilters from query string
    R->>L: filterGames by sport level where and q
    R->>L: sportName from whole schedule and filterName
    R->>L: calendar with one VEVENT per game
    R-->>C: 200 text/calendar cache max-age 900
  end
```

Caption: the feed route. Parameter validation happens before any database read beyond the school lookup.

Path parameters:

- The `[feed]` segment must match `/^(ghh|phs)\.ics$/`. Anything else, including a valid slug without the `.ics` suffix, returns a 404 with the plain-text body "Calendar not found".
- A slug that matches the regex but has no school row also returns 404.

Query parameters are read by `parseFilters` from `lib/schedule/filters.ts`, the same function the schedule page uses:

- `q` is trimmed and capped at 60 characters.
- `sport` must match `^[a-z0-9-]{1,40}$`.
- `level` must be one of `varsity`, `jv`, `c_team` or `freshman`.
- `where` must be `home` or `away`.

Unknown or malformed values are dropped silently, so `?level=pro` returns the whole school feed rather than an error. Other parameters, such as `view`, are ignored. `filterGames` then applies the same rules as the schedule page, so the feed holds exactly the games the family sees on that filtered page.

The calendar name comes from `filterName(mascot, filters, sportName)`, for example "Seahawks · Football · Varsity". `sportName` is looked up in the whole school schedule, not the filtered one, so a filter that matches no games still names its sport.

The body comes from `calendar()` in `lib/schedule/ics.ts`:

- It has one `VEVENT` per game, including games with status `cancelled`, which also get `STATUS:CANCELLED`.
- Nothing filters out past games, so the feed carries the whole filtered season.
- A game with a start time becomes a UTC `DTSTART`. A game with no start time becomes an all-day event on its date, and its description says "Start time not listed yet." No `DTEND` is written.
- `LOCATION` appears only when the venue has an address. `DESCRIPTION` includes the game's label and a link to `/{school}`.
- Lines are folded at 75 octets, and text values are escaped for commas, semicolons, backslashes and newlines.

Response headers are `content-type: text/calendar; charset=utf-8`, `content-disposition: inline; filename="{slug}.ics"`, and `cache-control: public, max-age=900`. The route's comment says calendar apps poll and that the Arbiter sync will revalidate the cache later.

The `postponed` status is not flagged in the feed. Only `cancelled` gets `STATUS:CANCELLED`, so a postponed game appears with its original date and no marker.

## Per-game calendar download

`app/api/games/[id]/ics/route.ts` serves one game. It calls `getGame` directly, with no school check, so any valid game id works under this path. An unknown or malformed id returns 404 with "Game not found". The response is an attachment named `{schoolSlug}-{sportSlug}-{startDate}.ics` with `cache-control: no-store`, and its SUMMARY comes from `gameSummary` (for example "Gig Harbor Football @ Central Kitsap").

Families reach it from the "Add to calendar" icon on schedule rows and hub game cards (through `GameActions` in `components/athletics/game-actions.tsx`), and from the Calendar button on the game page when the game has no stream link. The hub's end-to-end test downloads one of these and checks the summary and the UTC start.

## Photo pages

`/[school]/photos` shows albums from `albumCards`, which wraps `listPublishedAlbums`. That query returns only albums with `status = published` for the school, newest first, and drops any album whose visible photo count is zero. A photo is visible only when all three hold: `publishedAt` is set, `hiddenReason` is null, and `heldReason` is null.

`loadPublicAlbum` in `lib/photos/cards.ts` returns `null` unless the album id is a 36-character id-shaped string, the album is published, it belongs to the requested school, and it has at least one visible photo. The album page and the photo page both call it. The photo page also returns 404 when the requested photo is not in the visible list, so a reported photo disappears from the pager.

The report form is public and needs no sign-in. `reportPhotoAction` calls `reportPhoto`, which:

1. Confirms the photo is public through `photoForServing`.
2. Requires a non-empty contact (120 characters or fewer) and a non-empty reason (500 characters or fewer).
3. In one transaction, sets `hiddenReason` to "Reported by a family; waiting for review" and inserts a `photoReport` row.

On success the action revalidates and redirects to `/{school}/photos?reported=1`, which shows the notice "The photo is hidden while the athletics office takes a look." On a validation error it redirects back to the photo page with `?error=`.

Publishing is gated in the other direction. `addPhotos` holds photos from anyone who cannot publish albums with the reason "Waiting for the coach to review". `publishAlbum` refuses to publish unless every photo that is not held or removed has an image description, and it names how many are missing.

## Media route

`/media/[photo]/[size]` in `app/media/[photo]/[size]/route.ts` serves `thumb`, `card` and `full` as `image/webp`. The `original` size is never served, and any other size returns 404.

- For a published, unhidden, unheld photo, the response is `cache-control: public, max-age=300`, so a report or removal takes effect within minutes.
- For any other photo, the route requires a signed-in session whose actor has `photo.upload` or `content.takedown` for that team. Without both, it returns 404. A signed-out family asking for a draft or a held photo gets the same 404 as an unknown id.

## What is public and what is gated

| Surface | Access | Notes |
| --- | --- | --- |
| School home, schedule, game-day page, feed, photo pages | Public, no sign-in | Only published and visible rows are read |
| `/api/calendar/{slug}.ics` and `/api/games/{id}/ics` | Public | Feed is cached for 900 seconds; the game download is `no-store` |
| Published photo sizes (`thumb`, `card`, `full`) | Public | Cached for 300 seconds |
| Report a photo | Public, no sign-in | Requires a contact and a reason; hides the photo at once |
| Held, draft, hidden or removed photos | Gated | Served only to Studio actors with upload or takedown rights on that team |
| Original full-size file | Never served by the public media route | Stored privately |
| Athletics office email and phone | Not exposed | `listSchools` returns names and roles only |
| Studio pages and publish actions | Gated by role | See [Roles, permissions and privacy](../domain/roles-permissions-privacy.md) |

## Empty and unknown states

| Situation | Behavior |
| --- | --- |
| Unknown school slug on any school page | `notFound()` from the page, and `dynamicParams = false` with only `ghh` and `phs` generated |
| Game id that is not a UUID, or unknown | `getGame` returns `null`, the page returns 404; the ICS route returns 404 "Game not found" |
| Game from the other school's URL | The page returns 404 because `game.schoolSlug` does not match |
| Game with no start time | Label "Time TBA" (or "Now" when live); sorted last; all-day ICS event |
| Past game with no reported result | Tag "Result not reported"; no score |
| Filters match nothing | "No games match those filters" with a Clear filters control |
| Filters with unknown values | Dropped by `parseFilters`; the page or feed shows the wider set |
| Feed for a filter with no games | 200 calendar with the sport still named and no `VEVENT` |
| Album with no visible photos | Not listed; the album route returns 404 |
| No albums or no posts | Empty messages: "No albums yet. Coaches post them after games." and "No posts yet. Coaches post here during the season." |
| No final to show | "Latest final" section is omitted |

## Tests that matter

- `e2e/gameday.spec.ts` covers the tonight card reaching the game page, the countdown, the ticket link, the "Up next" section, the away-game case with no venue tips, the 404 for another school's game and for a malformed id. It also runs axe and a horizontal-scroll check.
- `e2e/schedule.spec.ts` covers filters persisted in the URL and reloaded, subscribe links following filters, opponent search and its empty state, the month view, and the filtered feed. It asserts a `text/calendar` response, eight events for a varsity football filter, the calendar name, the empty-but-named feed for `c_team`, and a 404 for `elsewhere.ics`.
- `e2e/photos.spec.ts` publishes an album through the Studio, browses it, reports a photo, confirms the photo and its full-size file return 404, and confirms the AD can restore it. It also checks that albums are not found under the other school's address.
- `app/media/[photo]/[size]/route.test.ts` covers the public cache header for published photos and 404 for a draft to a signed-out viewer, the original size, a path-like size, an unknown id and a malformed id.
- `lib/schedule/ics.test.ts` covers UTC timed events, all-day events for games with no time, cancelled status, escaping, and line folding.
- `lib/schedule/schedule-lib.test.ts` covers `parseFilters` dropping unknown values, `filterGames` combinations, and `filterName`.
- `e2e/hub.spec.ts` downloads a per-game ICS from a hub card and checks its summary and UTC start.

The e2e server pins the clock to Thursday October 8, 2026, 7:00 PM Pacific (`playwright.config.ts`), so the "tonight" fixtures are stable. For the wider test setup see [Test strategy](../testing/test-strategy.md).

## Operational notes

- The schedule, game and feed pages are dynamic. Their time-based labels depend on the request time, so they are not prerendered.
- The feed is marked `public, max-age=900`, so shared caches may hold a copy for up to 15 minutes after a schedule change. The route comment says the Arbiter sync is expected to revalidate it later.
- Postponed games look like ordinary games in the feed. Only cancellation is marked.
- The per-game ICS route is school-agnostic, while the game page and schedule are scoped to one school. Ids are UUIDs, so this is not a practical leak, but it is a difference to keep in mind when changing either route.
- Game pages render the bracketed placeholders in "Know before you go" until the athletics office replaces them. Those strings are visible to families.
