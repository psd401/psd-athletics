---
type: domain-concept
title: Stories, team feed and roster content
description: How coaches draft and publish stories (including agent-drafted recaps), post photo, score and note items to the team feed, publish roster entries and coach notes, and how the resulting content reaches school and team pages, with the permissions and undo rules that govern each step.
tags: [stories, feed, roster, team-content, publishing, studio, permissions, audit]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-46c9c37cae7fb00e31b2f128
    resource: repo://app/%5Bschool%5D/page.tsx
  - id: openwiki-source-8bc120c44945d6522e7daaf5
    resource: repo://app/%5Bschool%5D/stories/%5Bslug%5D/page.tsx
  - id: openwiki-source-06a3c4897a2326cebf573a9e
    resource: repo://app/studio/post/actions.ts
  - id: openwiki-source-bc0741f4f24016d50740527e
    resource: repo://app/studio/post/submit/route.ts
  - id: openwiki-source-c10907c5f69bf34b2cc19255
    resource: repo://app/studio/stories/actions.ts
  - id: openwiki-source-a6f7858c6fc3e498cdacb389
    resource: repo://app/studio/stories/new/page.tsx
  - id: openwiki-source-d76fe49f01b84c63f19b8810
    resource: repo://components/school/stories-section.tsx
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-859bdb44208ce88fbb63e426
    resource: repo://lib/data/queries.ts
  - id: openwiki-source-e7cf93678c85dfb5b4d71767
    resource: repo://lib/feed/posts.test.ts
  - id: openwiki-source-595e6ce758179fbd4489df4a
    resource: repo://lib/feed/posts.ts
  - id: openwiki-source-729730dfdc4b20a97e407f3e
    resource: repo://lib/mcp/tools.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-ecab154eac6d77ed3c900fa0
    resource: repo://lib/studio/activity.ts
  - id: openwiki-source-ce7f5ce93baeb63ef30d2f8e
    resource: repo://lib/studio/stories.test.ts
  - id: openwiki-source-b901c1c031f33939af127002
    resource: repo://lib/studio/stories.ts
  - id: openwiki-source-4a3898aea76b7ec40e4de9c7
    resource: repo://lib/studio/team-content.test.ts
  - id: openwiki-source-473f90618eb7a29163e2c2d5
    resource: repo://lib/studio/team-content.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---

# Stories, team feed and roster content

This page covers the team-level content a coach produces in the Studio (and, through MCP, in an AI assistant acting for that coach): **stories**, the **team feed**, the **coach's note**, **roster entries**, plus the documents and partners that sit on a team page. It explains the draft-to-published lifecycle of each, who may change it, and where published content appears on public school and team pages.

The core idea: most team content is either **published on write** (feed posts, coach notes, documents, partners, and sideline albums) or **drafted first and published explicitly** (stories and roster entries). Removal is never a hard delete for the public-facing items; it moves them back to a non-public state and the change is audited with a 30-minute undo window.

## Content types at a glance

| Content | Stored as | Created as | Becomes public when | Public where |
| --- | --- | --- | --- | --- |
| Story | `story` row, `status` `draft` or `published` | Draft | Story is published | School home Stories section, `/[school]/stories/[slug]`, team page |
| Feed post | `feed_post` row, nullable `publishedAt` | Published at once | Created (or re-published after removal) | `/[school]/feed`, latest posts on the team page |
| Coach's note | `coach_note` row, `publishedAt` | Published at once | Created | Newest note on the team page |
| Roster entry | `roster_entry` row, nullable `publishedAt` | Draft | Roster is published | Team page roster |
| Document, partner | `document`, `sponsor` rows | Published at once | Created | Team page |
| Sideline album | `album` row, `status` | Published at once, one per team per day | Created with first photo post | Team photos |

Photos attached to feed posts are covered in [Photos](photos.md). Table and column details are in [Data model](data-model.md).

## Stories

### Drafting

`createStory` in `lib/studio/stories.ts` is the single write path. It checks that the team exists, requires the `story.draft` action, validates the title (120 characters), optional summary (240), and body (8,000, required), and checks that an optional game belongs to the same team. It assigns a school-unique slug (`slugify` of the title, with `-2`, `-3` suffixes on collision, enforced by the `story_school_slug` unique index). It records `authorId`, and sets `draftedByAgent` to true when the actor carries an `agentConnectionId`.

Coaches reach this through `createStoryAction` in `app/studio/stories/actions.ts`, which redirects to the story editor with a "Draft saved" message. The new-story page can start from a final score: `factsFromGame` builds a title and body from the result, date and venue, and states that no athlete names are included; the coach adds the rest.

### Editing and publishing

`updateStory` saves title, summary and body. Editing a **published** story additionally requires `story.publish`, because it changes words that are already public. `publishStory` sets `status` to `published` and `publishedAt` (kept from the first publish). `unpublishStory` returns the story to `draft` and clears `publishedAt`.

```mermaid
stateDiagram-v2
    [*] --> Draft: createStory (human or agent)
    Draft --> Draft: updateStory (story.draft)
    Draft --> Published: publishStory (story.publish)
    Published --> Published: updateStory (story.publish)
    Published --> Draft: unpublishStory (story.publish or content.takedown)
```

The story lifecycle. Publishing is the only transition that makes a story public; unpublishing returns it to draft, not to deletion. The caption: drafts are visible only in the Studio, and every transition writes an audit row.

Each transition writes an `auditLog` row through `recordChange`, so every publish, unpublish and edit can be undone within the undo window (see [Activity and undo](#activity-and-undo)).

### Who can do what

- `story.draft` is granted to head coaches, assistant coaches and school ADs (`lib/permissions/index.ts`).
- `story.publish` is granted to head coaches and school ADs. An assistant coach gets it only when the head coach has set the team's `assistantsMayPublish` publish rule.
- Unpublishing accepts either `story.publish` or `content.takedown`, so a school AD can take down a story a coach published.
- The Studio editor shows "The head coach or an athletic director publishes this story" to users who can draft but not publish.

Coaches publish their own team's stories directly. There is no review or approval step between publish and the public site; the safeguard is takedown by the school AD (or the district AD), which unpublishes the story.

### Agent-drafted recaps

An AI assistant connected to a coach's account (over MCP, see [Roles, permissions and privacy](roles-permissions-privacy.md)) acts with exactly that coach's grants. The MCP tool `storyDraft` in `lib/mcp/tools.ts` calls the same `createStory` or `updateStory` as the Studio, so an agent-created story is a normal draft with `draftedByAgent` set. The MCP `contentPublish` tool publishes it through `publishStory`, subject to the same `story.publish` check. The Studio drafts list exposes `drafted_by_assistant`, so the coach can see which drafts came from an assistant before publishing.

Agent drafting therefore does not bypass publishing rules: an agent can publish only when the coach it acts for could publish.

## Team feed

### Posting

The feed is short posts from coaches, of three kinds: `photo`, `score` and `note` (`PostInput` in `lib/feed/posts.ts`). `createPost` requires `feed.post` on the team, which head coaches, assistant coaches and school ADs hold. Photographers cannot post to the feed; they upload to albums.

Rules enforced in `createPost`:

- Body up to 500 characters. Notes and score updates need a body.
- A score update must name one of the team's games. Score posts are words only: the game's score stays whatever the schedule source provides, and the post does not change the game row.
- A photo post needs 1 to 4 photos (`MAX_POST_PHOTOS`), each with an image description of up to 300 characters. Photos are processed before anything is stored.
- The post is inserted with `publishedAt` set to now. Posting is immediate; there is no draft state on the create path.

Photo posts are written by the route handler `app/studio/post/submit/route.ts`, which is a route handler rather than a server action so that phone photos (up to 25 MB each) fit the request size. It checks the request origin, requires a session, and redirects back with a message. Posts from MCP are limited to notes and score updates; photos never come through MCP.

Each photo post's images are stored in the team's sideline album for the day, titled `Sideline · <date>` in Pacific time. The album is created as published on first use, and its cover is set to the first photo if it has none.

### Removing and re-publishing

Feed posts have no hard delete path in this code. `removePost` sets `publishedAt` to null, which turns the post into a draft and removes it from the public feed. It can be called by the post's author (who still has `feed.post`), by anyone with `team.edit` (head coach), or by anyone with `content.takedown` (school AD). `publishPost` sets `publishedAt` again for a draft, for anyone with `feed.post` on the team. The Studio post page lists unpublished posts on the user's teams as drafts, which in practice are posts that were removed.

### Where the feed appears

`listFeed` returns published posts for a school, newest first, optionally filtered to some teams. It joins through the team to the sport and level, and keeps only photos that are published, not hidden and not held. A photo post whose photos are all gone and that has no body is left out. Those rules mean the public feed shows the same photos the photo pages show.

The public surfaces are:

- `/[school]/feed` (`app/[school]/feed/page.tsx`): all teams, or one team via `?team=`, with the 60 most recent posts. Rendered by `FeedList` in `components/school/feed-list.tsx`, which shows the team, kind label, date and time, photos, game label, and body. There are no likes or comments.
- The team page `/[school]/teams/[sport]` (`app/[school]/teams/[sport]/page.tsx`): the six latest posts for that team.

## Coach's note

`postCoachNote` inserts a published note with `publishedAt` set to now; the body is limited to 600 characters. The team page shows the newest published note. Notes are append-only in the public sense: a new note supersedes the old one on the page, and the old one is still in the table. Undo of a note change is supported through the audit log.

## Roster

Roster entries are directory information only: first name and last initial, jersey number (1 to 3 digits), position (up to 30 characters) and grade (9 to 12). `rosterFields` in `lib/studio/team-content.ts` enforces this with a name pattern, and the schema has no contact, medical or eligibility columns.

The publish flow is two-step:

1. `addRosterEntry` (Studio, or MCP `rosterUpdate`) inserts a row with no `publishedAt`. It is a draft, visible only to people who can see the roster in the Studio.
2. `publishRoster` sets `publishedAt` on every unpublished entry for the team, one audit row each, and returns the count. The Studio's Publish roster button and the MCP `contentPublish` tool with `kind: roster` both call it. A repeat call returns 0.

Public roster reads (`getTeamContent` in `lib/data/queries.ts`) return only entries with a `publishedAt`, so an added but unpublished player never shows on the team page.

## Documents and partners

Documents and partner links are added by `addDocument` and `addSponsor` with `team.edit`. Links must be `https://` (checked through `safeHttpsUrl`). Documents are published on creation. Only active partners appear on the team page. These are described here for completeness; the roster and feed are the main team-content flows.

## Activity and undo

Every change above is written through `recordChange` in `lib/audit`, with before and after snapshots and an `undoUntil` 30 minutes out (`UNDO_MINUTES`). `undoChange` restores the before state inside that window. It is allowed for the person who made the change and for anyone with `content.takedown` on the scope. An undo writes its own `undo` row and marks the original as undone.

`listActivity` in `lib/studio/activity.ts` builds the Studio activity log. It shows a person's own changes plus, for schools where they hold `content.takedown`, every change at that school, so school ADs see activity from coaches. Each item gets a short summary (a title, a roster name, or the start of a note), an `viaAgent` flag when an agent connection made the change, and `canUndo` when the window is open and the viewer is allowed. Verb and object labels such as "published a story" come from `describeChange`.

## Where published content reaches the public site

- **School home.** `app/[school]/page.tsx` loads the four most recent published stories with `listPublishedStories` and renders the Stories section through `StoriesSection` in `components/school/stories-section.tsx`. The section is hidden until there is at least one published story. The first story is the feature; up to three more follow.
- **Story page.** `/[school]/stories/[slug]` loads the story with `getPublishedStory`, which looks up by school and slug among published stories. Drafts and unpublished stories return not found. Body text is split into paragraphs on blank lines and rendered as text, not HTML.
- **Team page.** `getTeamContent` returns published stories, published albums, documents, the newest coach note, active partners, and published roster entries. The team page also shows the latest feed posts.
- **Feed page.** Described above.

Studio actions call `revalidatePath("/[school]", "layout")` after story and feed changes, so the public school layout is refreshed. The team-content actions in `app/studio/teams/[id]/actions.ts` revalidate only the Studio team page path.

```mermaid
flowchart TD
    S["Studio story or agent draft"] --> P["publishStory"]
    P --> L["listPublishedStories"]
    L --> H["School home Stories section"]
    L --> SP["Story page by slug"]
    P --> T["getTeamContent stories"]
    T --> TP["Team page"]
    F["createPost"] --> LF["listFeed"]
    LF --> FP["School feed page"]
    LF --> TP
    R["publishRoster"] --> GT["getTeamContent roster"]
    GT --> TP
```

How published content reaches public pages. Stories pass through an explicit publish step; feed posts are public as soon as they are created; roster entries reach the team page only after the roster is published. The caption: each arrow is a read of published rows only.

## Failure modes and invariants

- A story can be published only by someone with `story.publish`; an assistant coach's attempt fails with a message that the head coach or an AD must publish, unless the head coach has enabled assistant publishing.
- A story's game must belong to the same team; a score post's game too. Other team IDs are rejected with "Pick one of this team's games, or none."
- Story slugs are unique per school. Two stories with the same title get `-2` and later suffixes.
- Public readers never see drafts: every public query filters on published status or `publishedAt`.
- Roster names that do not match first name plus last initial are rejected before a row is written.
- Errors from validation and permission checks come back to the page as messages (`ValidationError`, `PermissionError`); other errors are rethrown.

## Tests that pin this behavior

- `lib/studio/stories.test.ts`: draft privacy until publish, publish logging, assistant publish limits, the same-team game rule, edit and unpublish with undo, and `factsFromGame`.
- `lib/feed/posts.test.ts`: immediate posting, photo posts into the daily album, score posts leaving the game row unchanged, post validation, agent-posted items, removal with undo, feed filtering that hides held or hidden photos, and re-publishing a draft.
- `lib/studio/team-content.test.ts`: roster publishing counts and repeat calls, the roster name rule, and coach note behavior.
- `lib/data/queries.test.ts`: `getTeamContent` returns only published stories, roster entries and coach notes, and only directory fields.
- `lib/mcp/tools.test.ts`: agent-drafted stories are created as drafts with `draftedByAgent` set.
