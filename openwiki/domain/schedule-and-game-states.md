---
type: Domain
title: Schedules, game states and calendar output
description: How the pure schedule logic in lib/schedule derives game states from source status and the Pacific clock, formats results, opponents and times, filters and groups games for the hub, school and team views, and emits ICS files and calendar subscription links.
tags: [schedule, game-status, pacific-time, ics, calendar, filters, game-day]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-b082b708c6c152aa318266f6
    resource: repo://app/api/calendar/%5Bfeed%5D/route.ts
  - id: openwiki-source-1890952d1139cdf6bd83a282
    resource: repo://app/api/games/%5Bid%5D/ics/route.ts
  - id: openwiki-source-9edcad0ddcdb3f786b66913c
    resource: repo://components/school/schedule-view.tsx
  - id: openwiki-source-859bdb44208ce88fbb63e426
    resource: repo://lib/data/queries.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-ff09854afea75be996e259f2
    resource: repo://lib/db/seed.ts
  - id: openwiki-source-63d3b3b07d018b666c007cb6
    resource: repo://lib/schedule/board.test.ts
  - id: openwiki-source-c5a2d4922db4c6bdec6781b6
    resource: repo://lib/schedule/board.ts
  - id: openwiki-source-5602741c060509fc24839ca1
    resource: repo://lib/schedule/calendar-links.ts
  - id: openwiki-source-2934de623e063b3870a21788
    resource: repo://lib/schedule/filters.ts
  - id: openwiki-source-44940ceaaef622d7f6c96c3c
    resource: repo://lib/schedule/gameday.ts
  - id: openwiki-source-3179db6bccb834723ca66dd5
    resource: repo://lib/schedule/games.ts
  - id: openwiki-source-0c607d008248eab29d9794e5
    resource: repo://lib/schedule/ics.test.ts
  - id: openwiki-source-7a2e205691af8f2dfc304d19
    resource: repo://lib/schedule/ics.ts
  - id: openwiki-source-9db5c42246af34ec03677723
    resource: repo://lib/schedule/month.ts
  - id: openwiki-source-0e75a236b9a1c42bb1185754
    resource: repo://lib/schedule/schedule-lib.test.ts
  - id: openwiki-source-a6bece8257b8edc5b1650070
    resource: repo://lib/schedule/team.ts
  - id: openwiki-source-838d8bef037ab3d584e118bf
    resource: repo://lib/schedule/time.test.ts
  - id: openwiki-source-1fc63686c46e38badc1e2eeb
    resource: repo://lib/schedule/time.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Schedules, game states and calendar output

**Consult this page** when changing how a game is labelled (Live, Tonight, Unreported, and so on), how dates and times are shown, how a school or team schedule is filtered or grouped, or what the `.ics` and calendar subscription output contains. The logic lives in `lib/schedule/`. It is pure: nothing there reads the database or the clock. Callers load games through the queries in `lib/data/queries.ts` and pass in `now`.

## Where the data comes from

Schedule rows are stored in the `game` table ([data model](data-model.md)). Today those rows come from the fixture seed, not from Arbiter. `seedFromFixtures` in `lib/db/seed.ts` writes games from the committed fixture snapshot, and it only ever produces the `scheduled`, `live` or `final` status. The Arbiter sync that would later update these rows is not implemented; see [Schedule sync, integrations and alerts](../integrations/schedule-sync-and-alerts.md) for the planned rules. Each game row carries a `source` value (`fixture` or `arbiter`), and the pages use it only to say whether a schedule is entirely Arbiter-sourced.

`listGames` in `lib/data/queries.ts` joins the game, team, sport, school and venue tables and produces the `GameView` type from `lib/schedule/games.ts`. Every schedule module works on that flat view, so it is safe to pass to Client Components. Its fields include the Pacific `startDate` (YYYY-MM-DD), the nullable `startTime` (HH:MM:SS), `isLeague`, `label`, the venue name and address, and the team's `record`.

## Game status and derived state

The stored status is a Postgres enum, `game_status`, with the values `scheduled`, `live`, `final`, `postponed` and `cancelled`. Two database checks back the status rules: a `final` game must have a score (`game_final_has_score`), and the two scores must be set together (`game_scores_pair`).

The UI does not show the stored status directly. `gameState(game, now)` in `lib/schedule/games.ts` derives a display state, `GameState`, with this precedence:

1. If the stored status is `live`, `final`, `postponed` or `cancelled`, that status is the state. The clock is not consulted.
2. Otherwise the Pacific calendar date of `now` decides. A start date before today gives `unreported`. A start date after today gives `upcoming`.
3. On the same day, a game with no listed time, or one starting at 17:00:00 or later, is `tonight`. An earlier game is `today`.

`scheduled` is never a display state. A `scheduled` game is placed by the clock rules in step 2 and 3. The `final` state is returned from the status alone and does not re-check the score; the database check is what keeps a final without a score out of the data.

```mermaid
stateDiagram-v2
  [*] --> Scheduled
  Scheduled --> Upcoming: start date after Pacific today
  Scheduled --> Today: start date is today and time before 5 PM
  Scheduled --> Tonight: start date is today and time 5 PM or later, or no time
  Upcoming --> Today: Pacific date reaches start date
  Upcoming --> Tonight: Pacific date reaches start date
  Today --> Unreported: date passes with no source result
  Tonight --> Unreported: date passes with no source result
  Scheduled --> Live: source status live
  Scheduled --> Final: source status final
  Scheduled --> Postponed: source status postponed
  Scheduled --> Cancelled: source status cancelled
  Live --> Final: source status final
  Final --> [*]
  Postponed --> [*]
  Cancelled --> [*]
```

Caption: the display state of one game. Live, Final, Postponed and Cancelled come from the source status and win at any time; Upcoming, Today, Tonight and Unreported come from the Pacific date and the start time.

`result(game)` returns `W`, `L` or `T` only when the status is `final` and both scores are present. A game without that is `null`, so a result is never guessed from a score that is missing.

## Pacific time

Every game date and time is Pacific wall-clock time. `TIME_ZONE` is `America/Los_Angeles`, and `lib/schedule/time.ts` converts without a date library:

- `pacificDate(instant)` returns the Pacific calendar day as YYYY-MM-DD, using `Intl.DateTimeFormat`. A UTC evening can therefore still be the previous Pacific day.
- `pacificInstant(date, time)` turns a Pacific wall-clock date and time into a real instant. It guesses with the offset at that moment and corrects once, so PDT (UTC-7) and PST (UTC-8) both resolve, including on the days the clocks change.
- Date-only helpers (`addDays`, `formatWeekday`, `formatMonthDay`, `formatLongDate`, `formatMonthYear`) work on the string and format at noon UTC, so a date never shifts by a day when displayed.
- `formatTime` turns `19:00:00` into `7:00 PM`.

`currentTime()` is the only clock the pages use. It starts at the `ATHLETICS_NOW` value when that is set (the end-to-end tests pin it to the fixture snapshot time), then moves forward in real time from there. An unreadable `ATHLETICS_NOW` is ignored. The comment in the file states it is never set in production.

### Unknown values are shown as unknown

Missing data is shown as missing, not filled in:

- A null start time is shown as `Time TBA`, or as `Now` when the game is live. Null times sort after timed games on the same day, and count as evening for the `tonight` rule.
- The ICS event for a game with no time is an all-day event on its date, with the description line "Start time not listed yet."
- `isLeague` null shows no League or Non-league note. A missing venue address produces no `LOCATION` line.
- Missing record figures are left out of the stat tiles rather than shown as zero.

## Results and opponent display

`opponentLine` writes `@ Opponent` for an away game and `vs Opponent` for every other game, including neutral-site games. `homeAwayLabel` shows Home, Away or Neutral. The `levelLabel` map gives Varsity, JV, C-team and Freshman. Scores read as "us–them" in the team table and as "Team score, Opponent score" in the ticker.

## Ordering, grouping and summaries

`byStart` orders games by date, then puts live games first, then by start time with unknown times last, then by sport name. Every list in the schedule modules uses it.

- `groupByDay(games, from, days)` keeps games from `from` through `from + days` inclusive and drops empty days.
- `marqueeGame(schoolGames, now)` picks the school's hero game: the next varsity game that is not over, preferring football.
- `tickerItems(games, now, { mode, finals })` builds the scoreboard ticker from today's games, recent finals and each school's next marquee game, deduplicated by id. The hub mode leads with the school name and the school page leads with the sport.
- `recentForm`, `winStreak` and `latestFinals` work only on finals and treat cancelled and postponed games as not played.
- `latestFishBowl` finds the most recent final labelled "The Fish Bowl" and pairs both schools' rows. It returns null until a score exists.

`lib/schedule/school.ts` builds the school home summaries. `seasonFormCards` lists varsity teams that have at least one final, with the marquee sport first and then the most recently played. `heroHeadline` and `heroMeta` word the hero. `heroMeta` numbers the game among the team's games and leaves out cancelled ones. `teamMeta` and `streakNote` produce short team tile and streak text.

## Filters

`lib/schedule/filters.ts` keeps the filter state in the URL, so a filtered view can be shared and subscribed to. The fields are `q` (a search over opponent and sport, case-insensitive), `sport` (a sport slug), `level` and `where` (home or away).

- `parseFilters` accepts any input and falls back to "all" for values it does not recognise. `q` is cut to 60 characters, and `sport` must match a lowercase slug pattern. A bad link therefore still shows a schedule.
- `filtersToQuery` writes only the non-empty fields, and round-trips through `parseFilters`.
- `filterGames` applies all active filters together.
- `filterName` builds the calendar name from the school mascot and the active filters, for example "Seahawks · Football · Varsity · Home".

The school schedule page calls `parseFilters` on its search parameters and passes the result to the client `ScheduleView`. The same filters drive the calendar feed.

## School, team and game-day views

- **Team table.** `teamRows` in `lib/schedule/team.ts` sorts a team's games and gives each row one result cell: a final with its outcome and score, live, unreported, postponed, cancelled, the next game, or upcoming. The next game is the first game that is tonight, today or upcoming. `gameNote` shows the game label, then League or Non-league, and nothing else. `recordStats` builds the record band from only the figures that are published.
- **Month view.** `monthGrid` in `lib/schedule/month.ts` lays out a month as Sunday-first weeks, with padding days marked as outside the month. `monthsOf` lists the months that have games.
- **Game day.** `lib/schedule/gameday.ts` builds the game-day page. `gameDayStats` shows up to two tiles, the overall record with league standing and the last-three note. `upNext` lists the school's next games that are not over, and `startWord` says "Kickoff" for football and "Start" for other sports.
- **Week board.** `boardDays` in `lib/schedule/board.ts` builds the week board used by the school home page. It shows every weekday from today through the requested number of days, and weekend days only when they have games. Games of the same sport, opponent, start time and home or away side share one card, so a JV and freshman game in the same slot read "JV · Freshman". A game in progress reads "Live now". `filterBoard` narrows the board to varsity cards or to the other levels.

## Calendar output

`lib/schedule/ics.ts` writes RFC 5545 iCalendar text. `calendar(games, { name, siteUrl, stamp })` produces one `VEVENT` per game inside a `VCALENDAR` with `PRODID:-//Peninsula School District//Athletics//EN`, `METHOD:PUBLISH` and the `America/Los_Angeles` calendar timezone.

- `UID` is the game id with `@athletics.psd401.net`.
- `DTSTAMP` is the `stamp` the caller passes, in UTC.
- `DTSTART` is the Pacific start converted to UTC, or an all-day `VALUE=DATE` when no time is listed. No `DTEND` is written, because the schedule does not give a duration.
- `SUMMARY` comes from `gameSummary`, which names the school, sport, level when it is not varsity, and the opponent line.
- `DESCRIPTION` holds the label, the no-time note and a link to the school's schedule page.
- Only a cancelled game gets `STATUS:CANCELLED`. Postponed games are not marked in the ICS output.
- Text values are escaped for commas, semicolons, backslashes and newlines, and every line longer than 75 octets is folded without splitting a multi-byte character.

Two routes produce the output:

- `app/api/calendar/[feed]/route.ts` serves `ghh.ics` or `phs.ics` only, and any other name returns 404. It applies the URL filters, names the calendar with `filterName`, and returns `inline` `text/calendar` with `cache-control: public, max-age=900`.
- `app/api/games/[id]/ics/route.ts` serves one game as an attachment named after the school, sport and date. It returns 404 for an unknown id and sends `no-store`.

`lib/schedule/calendar-links.ts` builds the subscribe links for a feed: the `https` address, a `webcal` address, a Google Calendar add-by-URL link and an Outlook web add link. The school schedule view (`components/school/schedule-view.tsx`) shows these links for the feed matching the current filters.

## Invariants and failure modes

- Schedule functions never read the clock or the database. Passing a fixed `now` makes every state reproducible in tests.
- A state from the source (live, final, postponed, cancelled) is never overridden by the date.
- The filter parser never throws on bad input; it falls back to "all".
- A missing time, league flag, score, venue or record figure is shown as absent, not as a guess.

## Tests that matter

- `lib/schedule/games.test.ts` covers state derivation (source states first, Tonight and Today split at 17:00, unreported past games, Pacific date at 11 PM), results, ticker wording for the hub and school modes, marquee selection and the Fish Bowl pairing.
- `lib/schedule/time.test.ts` covers the PDT and PST offsets, the two clock-change days, the Pacific calendar date, time and date formatting, and the `ATHLETICS_NOW` clock.
- `lib/schedule/ics.test.ts` covers the exact output of a timed game, the all-day fallback, cancelled games, text escaping, line folding and multi-byte folding.
- `lib/schedule/schedule-lib.test.ts` covers filter parsing and round-tripping, the filter name, subscribe links, the month grid and `monthsOf`.
- `lib/schedule/board.test.ts` covers weekend suppression, the shared level card, "Live now" and the level filter.
- `lib/schedule/test-games.ts` provides the `makeGame` and `final` factories used by these tests.

## Change guidance

- To add a stored status, change the `game_status` enum in `lib/db/schema.ts` and the `GameStatus` type, then decide its display state in `gameState`, its result cell in `teamRows`, and whether the ICS needs a flag. Update the status tests in `games.test.ts` at the same time.
- Keep the source-status precedence in `gameState` unless the product rules change. Moving the clock check above it would let a date hide a postponement or a final.
- Keep time-zone work in `time.ts`. Callers should use `pacificDate` and `pacificInstant` rather than reading `Date` fields directly.
- When Arbiter sync lands, the sync code should write the same `game` columns the fixture seed writes. The schedule modules should not need to change, which is why they accept only the `GameView` shape.
- Sort and filter changes affect the calendar feeds as well as the pages, because the feed uses the same filter parser.
