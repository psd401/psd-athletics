---
type: "Reference"
title: "Photos and albums"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:19:45.764Z
sources:
  - id: openwiki-source-7a735fb8251d3c3ae2bb4b47
    resource: repo://app/%5Bschool%5D/photos/%5Balbum%5D/%5Bphoto%5D/actions.ts
  - id: openwiki-source-f5fbab601cec7b26babc0562
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.test.ts
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-1aeef871d81ce4ca7f8d9664
    resource: repo://app/studio/photos/%5Bid%5D/page.tsx
  - id: openwiki-source-e663425dcf4ede2222b5f308
    resource: repo://app/studio/photos/%5Bid%5D/upload/route.ts
  - id: openwiki-source-48be1cfe3f8fd28e0bef2a14
    resource: repo://app/studio/photos/page.tsx
  - id: openwiki-source-8cc00b595f36ac50faf3d2e8
    resource: repo://docs/DECISIONS.md
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-5da1c810fc8e5e61dc507458
    resource: repo://lib/audit/index.ts
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-0672eb0de9a9ef4b5560dfa9
    resource: repo://lib/photos/albums.test.ts
  - id: openwiki-source-eba5cebb576e20e03fda59de
    resource: repo://lib/photos/albums.ts
  - id: openwiki-source-9de01c9c738c6934539ec4b6
    resource: repo://lib/photos/cards.ts
  - id: openwiki-source-5fe78929564491442c23e340
    resource: repo://lib/photos/ingest.test.ts
  - id: openwiki-source-6c048e4f7c89780e17cd2617
    resource: repo://lib/photos/ingest.ts
  - id: openwiki-source-710a4d5b8a0148fe900b1da0
    resource: repo://lib/photos/s3-storage.ts
  - id: openwiki-source-8631d66b21be5c5d385f4e27
    resource: repo://lib/photos/storage.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:19:45.764Z" }
---


# Photos and albums

**Consult this page** for anything that uploads, holds, publishes, reports or removes photos. Photos are filed under albums that belong to a team and can be tied to one of that team's games. The product intent comes from `docs/SPEC.md` §7: one home for every team's pictures, so teams stop running their own social accounts. The code implements the core pipeline described below. Several SPEC items are still unbuilt, and they are listed under [Not built yet](#not-built-yet).

Two rules hold across the whole domain:

- **No face recognition.** SPEC §7 says it is never used, and no code in the photo domain performs it.
- **Location metadata is stripped at ingest.** Every file is re-encoded before anything is stored, so camera and GPS data never reach storage, including the private original. The capture time is read first and kept as a timestamp.

## Map of the code

| Responsibility | Where |
| --- | --- |
| Ingest: validate, read capture time, rotate, re-encode into variants | [lib/photos/ingest.ts](../../lib/photos/ingest.ts) |
| Albums, photos, holds, descriptions, publishing, reports, reads for the public and Studio | [lib/photos/albums.ts](../../lib/photos/albums.ts) |
| Storage interface, local folder and key rules | [lib/photos/storage.ts](../../lib/photos/storage.ts) |
| S3 implementation of the same interface | [lib/photos/s3-storage.ts](../../lib/photos/s3-storage.ts) |
| Public album cards and album loading, with the game result label | [lib/photos/cards.ts](../../lib/photos/cards.ts) |
| Studio upload route (`POST /studio/photos/[id]/upload`) | `app/studio/photos/[id]/upload/route.ts` |
| Studio server actions (create, describe, release, remove, publish, report decisions) | `app/studio/photos/actions.ts` |
| Studio album page and photo index with open reports | `app/studio/photos/[id]/page.tsx`, `app/studio/photos/page.tsx` |
| Public school photo hub, album and single-photo pages, report form action | `app/[school]/photos/` |
| Media route (`GET /media/[photo]/[size]`) | `app/media/[photo]/[size]/route.ts` |

Callers in the Studio and on the public site go through `lib/photos/albums.ts`. Each mutating function takes a `Ctx` (database, actor, time), checks permissions against the album's team, and writes an audit entry through `recordChange`.

## Lifecycle

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: a semicolon inside a label breaks rendering; rephrase the label. -->
```text
flowchart TD
  U["Studio upload route, POST /studio/photos/id/upload"] --> O{"Origin matches and signed in?"}
  O -- no --> X["403, or redirect to sign-in"]
  O -- yes --> L["Limits: up to 20 files, 25 MB each"]
  L --> P["processPhoto: validate, read capture time, rotate, re-encode"]
  P --> V["Store thumb, card and full as WebP, plus original as JPEG, under p/id"]
  V --> R["Insert photo row; held unless uploader can publish"]
  R --> D["Image description added by uploader or coach"]
  D --> Pub{"Publish album: every ready photo has a description?"}
  Pub -- no --> B["ValidationError; nothing goes live"]
  Pub -- yes --> Live["publishedAt set; album status published"]
  Live --> Serve["Media route serves thumb, card or full"]
  Live --> Rep["Family report: photo hidden, open report row"]
  Rep --> Dec{"Coach or AD decides"}
  Dec -- kept --> Back["hiddenReason cleared; photo back on site"]
  Dec -- removed --> Gone["hiddenReason set to Removed after a report"]
```

A photo has three independent gates before it is visible to the public: it must not be held (`heldReason`), must not be hidden (`hiddenReason`), and its album must be published with the photo's `publishedAt` set. The public query checks all of these together.

## Upload and ingest

- **Upload route.** `app/studio/photos/[id]/upload/route.ts` is a route handler, not a server action, so it alone accepts large bodies. It rejects a cross-site `Origin`, requires a session, and caps a request at 20 non-empty files of 25 MB each. Errors redirect back to the album page with a message. A successful upload reports "Location data removed."
- **Accepted files.** `processPhoto` reads the image with sharp and accepts formats `jpeg`, `png`, `webp`, `heif` and `avif`. Anything else, including an SVG and plain text, fails with the message "That file isn't a photo we can read." Images over 50 megapixels are refused as decompression-bomb protection.
- **Capture time.** The EXIF `DateTimeOriginal` (falling back to `DateTimeDigitized`) is read as wall-clock time. If the camera recorded a valid `OffsetTimeOriginal`, that offset is used. Otherwise the time is interpreted as Pacific time, where the games are. A file with no usable capture time stores `takenAt` as null.
- **Variants.** EXIF orientation is applied first. Then the file is written as `thumb` (480 px wide), `card` (1200 px), and `full` (2400 px) WebP at quality 80, and `original` as a JPEG at quality 90. Public sizes are never enlarged. Output is WebP and JPEG only; no AVIF variant is produced.
- **Metadata stripping.** sharp drops metadata on output by default. The tests assert that no variant, including `original`, carries EXIF, XMP or IPTC data. Stored output therefore has no GPS fields.
- **Batch behavior.** Every file in a batch is processed before any is written. A bad file therefore stores nothing from that batch.
- **Storage keys.** Each photo gets the prefix `p/<uuid>/`, with files `thumb.webp`, `card.webp`, `full.webp` and `original.jpg`. The `sizes` column records only the public sizes. The `original.jpg` file sits in the same storage prefix as the public sizes; it stays private only because the media route never serves it.

## Storage

`photoStorage()` in `lib/photos/storage.ts` returns the app's `PhotoStorage` (`put`, `get`, `deletePrefix`). With `PHOTO_STORAGE=s3` it uses the S3 bucket named by `PHOTO_BUCKET` (the variable is required; `photoStorage()` throws on first use without it). Otherwise it uses a local folder from `PHOTO_STORAGE_DIR`, defaulting to `.data/photos`. The S3 adapter sets content type from the key extension and is documented as a private, KMS-encrypted bucket. Both adapters validate keys with `checkKey`, which rejects `..` segments and anything outside a simple path pattern. The app never builds a public URL from a storage key. `deletePrefix` exists on both adapters, but no caller in the app removes files: removal is a soft hide, so files stay available for undo.

## Albums and game matching

- **Creating an album** requires `photo.upload` on the team. The title is trimmed and limited to 120 characters. An optional game must belong to the same team.
- **Attaching a game** (`setAlbumGame`) follows the same rule and is also audited.
- **Suggesting a game** (`suggestGame`) tallies, for each game with a start time, how many photo capture times fall between one hour before the start and four hours after it, using Pacific time. The game with the most matches wins. Ties and zero matches return null, and games without a start time never match. The Studio album page shows the suggestion with a "Use this game" button; nothing is attached automatically.
- **Album cover.** On publish, the existing cover is kept if it is still ready. Otherwise the first ready photo by capture time becomes the cover.
- **Result label.** Public album cards show a result such as "W 31–28" only when the game has a final score (`resultLabel` in `lib/photos/cards.ts`). A missing final yields no label.

## Holds, release and who can publish

- **Volunteer and non-publisher uploads are held.** `addPhotos` sets `heldReason` to "Waiting for the coach to review" unless the uploader holds `album.publish` on that team. A head coach or AD uploading is not held.
- **Release.** `releasePhoto` requires `album.publish` and clears `heldReason`. A photographer cannot release their own uploads.
- **Held photos are invisible.** They are excluded from publishing, from the public query and from the media route for anyone outside the Studio. The Studio album page counts them.
- **Opt-out holds are not implemented.** SPEC §7 describes checking visible jersey numbers against roster entries flagged as photo-release opt-outs, and holding any match. The schema has a `photo_release_opt_out` column on roster entries, but nothing in the photo pipeline reads it, and the pipeline has no jersey-number input at all. DECISIONS 97 says the public photo hub does not claim jersey-number checks until they exist, and the hub's copy reflects that. Treat any opt-out behavior as absent today; the open question about where opt-out data lives is still listed in `docs/QUESTIONS.md`.

## Image descriptions

- **Who can write one.** `describePhoto` accepts the photo's uploader (when they hold `photo.upload`) or anyone with `album.publish` or `content.takedown` on the team. Text is trimmed, whitespace is collapsed, and it must be 1 to 300 characters.
- **Publishing gate.** `publishAlbum` takes the "ready" photos, meaning not held and not hidden. If any ready photo has an empty description, publishing fails with a count of photos still needing one. Held photos are not checked until they are released, and removed photos are not checked at all.
- **Database backstop.** The `photo` table has a check constraint, `photo_published_has_alt`, that rejects a row with `published_at` set and a blank `alt_text`.
- **Drafting is not built.** The agent that drafts descriptions, as SPEC §7 describes, does not exist; coaches write every description.
- **Public use.** The public photo page shows the description as the image's alt text and as a visible "Image description" line.

## Publishing and unpublishing

- `publishAlbum` requires `album.publish` (head coach or AD). It needs at least one ready photo, sets `publishedAt` on photos that are newly published, keeps the album's first `publishedAt`, and sets status to `published`. It is audited as `publish`.
- `unpublishAlbum` (requires `album.publish` or `content.takedown`) sets the album back to `draft`. Photos keep their own `publishedAt`, but the public query requires an album in status `published`, so the album disappears from the site. Both actions can be undone from the audit log.
- **Public reads.** `listPublishedAlbums` returns a school's published albums, newest first, default limit 24, and drops albums with no visible photos. A photo is visible only when `publishedAt` is set and neither `hiddenReason` nor `heldReason` is set. `loadPublicAlbum` in `cards.ts` returns an album only under its own school's slug.

## Removal and family reports

- **Studio removal.** `removePhoto` lets an uploader remove their own draft photo (not yet published). Otherwise it requires `album.publish` or `content.takedown`. It sets `hiddenReason` to "Removed in the Studio" and keeps the files. The change is audited as `remove`, and the audit undo window is 30 minutes (`UNDO_MINUTES` in `lib/audit/index.ts`).
- **Family reports need no sign-in.** The public form posts to `reportPhotoAction`, which calls `reportPhoto`. The photo must be public at that moment. The contact (1 to 120 characters) and reason (1 to 500 characters) are required. In one transaction, the photo gets `hiddenReason` "Reported by a family; waiting for review" and an `open` row is inserted in `photo_report`. The photo is hidden before anyone reviews it.
- **What the report path does not do.** It writes no audit entry and sends no notification. Coaches and the AD see open reports on the Studio photos index (`listOpenReports`), which lists reports at schools where the viewer holds `content.takedown`. The reporter's contact is not included in that list.
- **Decisions.** `decideReport` accepts only open reports, and requires `album.publish` or `content.takedown` on the photo's team. "Kept" clears `hiddenReason`. "Removed" sets it to "Removed after a report". The report row records the status, the decider and the time, and the change is audited as `keep-after-report` or `remove-after-report`.
- **Edge cases in the current code.** A "kept" decision clears `hiddenReason` even if the coach removed the photo in the Studio in the meantime, and it does not check whether another open report on the same photo is still pending. Both are worth keeping in mind when changing this flow.

## Serving: the media route only

`GET /media/[photo]/[size]` is the only way photo files leave storage.

- Only `thumb`, `card` and `full` are accepted. Anything else returns 404, and the original is never served. The photo id must match a UUID shape before any lookup.
- A photo is public when its album is published and the photo is not held or hidden. Public responses carry `Cache-Control: public, max-age=300`, so a report or removal takes effect within minutes.
- A non-public photo is served only to a signed-in person who holds `photo.upload` or `content.takedown` on that team. Everyone else gets a 404 with `no-store`, not a 403, so the route does not reveal that a held or draft photo exists.
- Responses are always `image/webp` with `X-Content-Type-Options: nosniff`, which matches the public sizes.
- Public pages never link to storage. They render `/media/<id>/full` for the image and for the download link.

## Roles and permissions

The actions above rely on three permissions: `photo.upload` (coaches and photographers on a team), `album.publish` (head coach and AD, the people who publish albums and release holds), and `content.takedown` (AD, who can remove or decide reports across the school). The full matrix and privacy rules are on the [roles and privacy page](roles-permissions-privacy.md).

## Not built yet

These SPEC §7 items are not in the code. Do not describe them as shipped.

- Jersey-number opt-out holds, and the data source for opt-outs (Final Forms or the student information system is still open).
- Agent assistance: drafting descriptions, dropping blurry or near-duplicate photos, and picking the best set. Only the game-by-time suggestion exists.
- AVIF variants. Today's variants are WebP and JPEG.
- MCP upload. SPEC lists `psd_athletics_media_upload` as a draft tool, and no `lib/mcp` code references it. See [MCP tools](../integrations/mcp-server-and-agents.md).
- Notifications to coach and AD when a report comes in, and the AD's broader governance view (held counts, teams not posting).
<!-- openwiki: broken internal link [../integrations/schedule-sync-and-alerts.md#alerts] heading anchor "alerts" does not exist in "../integrations/schedule-sync-and-alerts.md". Fix the href or restore the target, then delete this comment. -->
- Follower emails for new albums. No album alert path exists in `lib/photos`; alerts are described on [schedule sync and alerts](../integrations/schedule-sync-and-alerts.md#alerts).
- Team feed and official social-account export. Posting to official social accounts is planned as AD-only.

## Tests that matter

- `lib/photos/ingest.test.ts` covers Pacific and camera-offset capture time, absent capture time, metadata stripping on every variant, EXIF orientation, no enlargement, and rejection of non-photos.
- `lib/photos/albums.test.ts` covers publishing with descriptions, volunteer holds and release, team scoping, atomic rejection of bad files, Studio removal with undo, the report-and-decide flow, public serving rules, game suggestion and the Studio lists.
- `app/media/[photo]/[size]/route.test.ts` covers the public cache header, and 404 for drafts when signed out, for the original size, for path-like sizes, for unknown ids and for malformed ids.
- `lib/db/schema.test.ts` checks the published-needs-description constraint.

When changing holds or reports, add a test first, in the style of `albums.test.ts`.

## Change guidance

- **Privacy invariants** belong in the [roles and privacy rules](roles-permissions-privacy.md). The hold, description and metadata rules are each covered by a test; keep them that way.
- **Do not serve originals.** New sizes need a whitelist entry in the media route and a test showing the original is still refused.
- **Keep storage keys internal.** Public URLs go through `/media/`; do not expose a storage key or bucket URL. [Data model](data-model.md) describes the `album`, `photo` and `photo_report` tables.
- **Opt-out holds, when built,** must read roster opt-out data and block publication before the description gate, and they need a test before any UI claims them.
- Runtime configuration for storage is described under `PHOTO_STORAGE`, `PHOTO_STORAGE_DIR` and `PHOTO_BUCKET` in `docs/DECISIONS.md` (entries 87 and 108). Layering rules for where this code may import from are in [layers and boundaries](../architecture/layers-and-boundaries.md).
- Design photos under `design/assets/photos/` are excluded from this wiki. Committing student-athlete photos to the repo was accepted in DECISIONS 12; that decision covers the repo only and does not relax the product's metadata stripping or holds.
- The product surfaces for these pages are listed in [surfaces and routes](../product/surfaces-and-routes.md).
