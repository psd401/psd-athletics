---
type: "Reference"
title: "Photos"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-7a735fb8251d3c3ae2bb4b47
    resource: repo://app/%5Bschool%5D/photos/%5Balbum%5D/%5Bphoto%5D/actions.ts
  - id: openwiki-source-a493ebe689809455fe135c0f
    resource: repo://app/%5Bschool%5D/photos/%5Balbum%5D/page.tsx
  - id: openwiki-source-f5fbab601cec7b26babc0562
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.test.ts
  - id: openwiki-source-e636335651e96eb63728a6c5
    resource: repo://app/media/%5Bphoto%5D/%5Bsize%5D/route.ts
  - id: openwiki-source-1aeef871d81ce4ca7f8d9664
    resource: repo://app/studio/photos/%5Bid%5D/page.tsx
  - id: openwiki-source-e663425dcf4ede2222b5f308
    resource: repo://app/studio/photos/%5Bid%5D/upload/route.ts
  - id: openwiki-source-3e14f1d617a4c0246a8363cc
    resource: repo://app/studio/photos/actions.ts
  - id: openwiki-source-48be1cfe3f8fd28e0bef2a14
    resource: repo://app/studio/photos/page.tsx
  - id: openwiki-source-4c7514ba555127e0fb04fe74
    resource: repo://docs/SPEC.md
  - id: openwiki-source-483dd332c93c0cca4ab263fa
    resource: repo://e2e/photos.spec.ts
  - id: openwiki-source-6e492c78787e5c1ca18e8c24
    resource: repo://infra/modules/athletics/app.tf
  - id: openwiki-source-526feb2334febba699169a23
    resource: repo://lib/db/schema.ts
  - id: openwiki-source-e7cf93678c85dfb5b4d71767
    resource: repo://lib/feed/posts.test.ts
  - id: openwiki-source-595e6ce758179fbd4489df4a
    resource: repo://lib/feed/posts.ts
  - id: openwiki-source-729730dfdc4b20a97e407f3e
    resource: repo://lib/mcp/tools.ts
  - id: openwiki-source-7f2f5b39d55b822068323324
    resource: repo://lib/permissions/index.ts
  - id: openwiki-source-04e314f8ce9e5b83dbf358f0
    resource: repo://lib/permissions/permissions.test.ts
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
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---


# Photos

**Consult this page** for anything that ingests, holds, publishes, serves, reports or removes a photo. The feature is partly built: upload, metadata stripping, sizing, album publishing, public serving, family reports and the coach or AD decision are in code and tested. Agent assistance, the jersey-number opt-out check, MCP upload, official social posting and follower email are not. The status table below lists each item against the code.

Related: [roles, permissions and privacy](roles-permissions-privacy.md), [surfaces and routes](../product/surfaces-and-routes.md), [runtime and data access](../architecture/runtime-and-data-access.md), [data model](data-model.md), [test strategy](../testing/test-strategy.md), [Studio change lifecycle](../workflows/studio-change-lifecycle.md).

## Responsibilities and entrypoints

| Area | Code | Role |
| --- | --- | --- |
| Ingest | `lib/photos/ingest.ts` | `processPhoto` reads the capture time, applies EXIF orientation, and produces the public sizes and the private original. |
| Storage | `lib/photos/storage.ts`, `lib/photos/s3-storage.ts` | A three-method interface (`put`, `get`, `deletePrefix`) with a local-folder adapter, an in-memory adapter for tests, and an S3 adapter. |
| Albums and reports | `lib/photos/albums.ts` | Album and photo lifecycle, holds, descriptions, publishing, family reports, public reads, Studio reads, game suggestion. |
| Public pages | `lib/photos/cards.ts`, `app/[school]/photos/...` | Album cards with the game result, and the public album and photo pages. |
| Media route | `app/media/[photo]/[size]/route.ts` | The only way a photo file leaves the server. |
| Upload | `app/studio/photos/[id]/upload/route.ts`, `app/studio/photos/actions.ts` | Multipart upload into an album; Studio server actions for describe, release, remove, publish, unpublish, game and report decisions. |
| Feed photos | `lib/feed/posts.ts` | A photo feed post stores up to four described photos in the day's "Sideline" album and publishes them at once. |

## Ingest

`processPhoto` is the single place where image bytes become stored content.

- It reads the image with sharp and accepts only formats reported as `jpeg`, `png`, `webp`, `heif` or `avif`. It refuses unreadable files and images above 50 million pixels (a decompression-bomb guard). Refusals are `ValidationError`s with a user-facing message.
- Capture time comes from EXIF `DateTimeOriginal`, falling back to `DateTimeDigitized`. If the camera recorded a valid `OffsetTimeOriginal`, that offset is used. Otherwise the wall-clock time is read as Pacific time, where the games are. With no capture time, `takenAt` is null.
- Every output is re-encoded through sharp after `rotate()`, which applies the EXIF orientation. Sharp drops metadata on output by default, so no EXIF, XMP or IPTC block, and no GPS data, reaches a stored file. The private original is re-encoded the same way, so the camera and location details are not kept even there.
- Public sizes are WebP at widths 480 (`thumb`), 1200 (`card`) and 2400 (`full`), quality 80, never enlarged. The `original` is a JPEG at quality 90, kept only for the Studio.

```mermaid
flowchart TD
  A["Studio album upload route"] --> B["Check Origin, session, file count and size"]
  B --> C["processPhoto reads capture time and re-encodes"]
  C --> D{"Every file readable?"}
  D -- no --> E["Reject the batch and store nothing"]
  D -- yes --> F["Store thumb, card, full WebP and original JPEG under p/id"]
  F --> G["Insert photo row with sizes, takenAt and heldReason"]
  G --> H{"Uploader has album.publish?"}
  H -- no --> I["Held: waiting for the coach to review"]
  H -- yes --> J["Ready for the coach to describe and publish"]
  I --> J
  J --> K["Publish needs a description on every ready photo"]
  K --> L["GET media photo size"]
  L --> M{"Published, not hidden, not held?"}
  M -- yes --> N["Serve thumb, card or full with a 5 minute public cache"]
  M -- no --> O{"Signed in with upload or takedown on the team?"}
  O -- yes --> P["Serve with no-store"]
  O -- no --> Q["404 Not found"]
```

Caption: the Studio upload path, from ingest through storage and holds to publishing and the media route. Feed photo posts skip the hold and publish at once (see below).

## Storage

- Keys are short relative paths such as `p/<uuid>/thumb.webp`. `checkKey` rejects anything else, including `..` segments, and every adapter calls it.
- The default is a local folder: `PHOTO_STORAGE_DIR`, or `.data/photos` under the working directory when unset. `PHOTO_STORAGE=s3` selects the S3 adapter and requires `PHOTO_BUCKET`; the process throws at first use if the bucket is missing. The deployment module sets `PHOTO_STORAGE=s3` for the app.
- The S3 adapter implements the same three methods. It sets the content type from the key extension, treats `NoSuchKey` as a miss, and implements `deletePrefix` by listing and batch-deleting keys under the prefix.
- The app never builds a public URL from a storage key. Files are reached only through the media route.
- No test in the repository imports the S3 adapter. The unit tests and the media route test use the in-memory and local adapters only, so the S3 path is verified only by deployment.

## Albums, uploads and holds

- An album belongs to one team and optionally to one of that team's games. Creating an album and adding photos require `photo.upload` on the team. Titles are 1 to 120 characters.
- `addPhotos` processes every file before storing any of them, so one bad file in a batch stores nothing. Each stored photo is recorded with its sizes, dimensions and `takenAt`, and is audited as an upload.
- A photo is held with `heldReason` "Waiting for the coach to review" when the uploader lacks `album.publish`. Photographers and assistant coaches therefore upload into a hold. Only the head coach, an AD, or an assistant coach that a head-coach rule allows, can release a hold. Permissions are defined in [roles, permissions and privacy](roles-permissions-privacy.md).
- Upload is a route handler, not a server action, so only that endpoint takes large bodies. It requires a session and an `Origin` header equal to the request origin, allows up to 20 files of 25 MB each per request, and redirects back to the album with "Location data removed." on success.

## Descriptions and publishing

- Every published photo needs an image description. The rule is enforced three ways: `describePhoto` rejects blank text and text over 300 characters after collapsing whitespace; `publishAlbum` refuses to publish while any ready photo lacks one; and the `photo_published_has_alt` database check rejects a published row with blank `alt_text`.
- `describePhoto` is allowed to the coach, an AD, or the uploader when the uploader can upload for the team.
- `publishAlbum` requires `album.publish`. It publishes only photos that are neither held nor hidden, orders them by capture time, sets `publishedAt` on each newly published photo, chooses the cover (the existing cover if still ready, otherwise the first photo), and audits the change. An album with no ready photos is refused.
- `unpublishAlbum` returns the album to draft. It does not change the photos.
- `removePhoto` sets `hiddenReason` to "Removed in the Studio". The files are kept, so the audited removal can be undone.

## Family reports

- The public "Report this photo" action (`reportPhoto`) needs no sign-in. It works only for a photo that is currently public, requires a contact and a reason (120 and 500 character limits), sets `hiddenReason` to "Reported by a family; waiting for review" and inserts an open `photo_report` row, in one transaction. The photo is hidden at once, before anyone decides.
- The reporter's contact is stored on the report and is not included in the Studio report list.
- A coach, or an AD with `content.takedown`, decides the report. "Restore it" (`kept`) clears the hold; "Keep it down" (`removed`) sets "Removed after a report". Both record the decision and are audited, and can be undone from the Studio activity log.
- The Studio photos page shows open reports to the coach and AD with a thumbnail, and the AD sees counts of albums this week, fall teams with a published album, and open reports.
- No notification is sent when a report is filed, and nothing notifies the coach or AD other than the Studio list. The SPEC's "notifies coach and AD" is not implemented.

## Serving

- `photoForServing` decides whether a photo is public: its album is `published`, and the photo has `publishedAt` set, no `hiddenReason` and no `heldReason`.
- The media route serves only `thumb`, `card` and `full`, as `image/webp`. Any other size, including the original, returns 404, and a malformed id is rejected before any lookup.
- A public photo is returned with `Cache-Control: public, max-age=300`, so a report or removal takes effect within five minutes. A non-public photo is served only to a signed-in person who has `photo.upload` or `content.takedown` on its team, with `Cache-Control: private, no-store`; anyone else gets 404.
- Public album pages are found only under the owning school's address. `loadPublicAlbum` returns nothing for an album that belongs to the other school. Only visible photos are listed, and each photo's image uses the `card` size.

## Team feed photos

- A photo feed post (`createPost` with kind `photo`) requires `feed.post`, which photographers lack, so photographers cannot post to the feed. Each photo must have a description and up to four photos are allowed per post.
- Feed photos are stored in the team's "Sideline" album for the day, created on demand as published, and the photos are published at once. They do not go through the coach hold.
- Reported or removed feed photos are excluded from the feed, because the feed reads the same visibility rules.
- The team feed has no likes or comments (stated in the module header and the SPEC).

## Game matching

`suggestGame` ranks the team's games by how many photos fall within one hour before to four hours after a game's start time, in Pacific time. Games without a start time never match, and a tie returns no suggestion. The Studio album page shows the suggestion only when the album has no game. The suggestion is never applied automatically; a person chooses the game.

## Implemented versus not implemented

| Item from the SPEC | Status in code |
| --- | --- |
| EXIF and location stripping at ingest | Implemented (`processPhoto`), tested. |
| Capture time for matching | Implemented, with camera offset and Pacific fallback. |
| Size variants and private original | Implemented; the original is never served. |
| Local and S3 storage adapters | Implemented; the S3 adapter has no test. |
| Coach hold for volunteer uploads | Implemented (`heldReason`). |
| Image description gate | Implemented in application code and by a database check. |
| Family report hides at once | Implemented. |
| Notify coach and AD on report, follower email on new album | Not implemented: no notification is sent. |
| Jersey-number and photo-release opt-out hold | Not implemented. `roster_entry.photo_release_opt_out` exists in the schema, but no runtime code reads it, and no code reads jersey numbers from photos. |
| Agent assistance (game matching aside, drop blurry or near-duplicate photos, draft descriptions) | Not implemented; `suggestGame` is the only automated assist. |
| MCP `psd_athletics_media_upload` | Not implemented; the MCP tool set has no media tool. The SPEC lists it as Draft. |
| Official social posting and carousel export | Not implemented. |
| Face recognition | Never used; no face-recognition code exists. |
| `credit` field | Read for display, but no write path sets it. |
| AD governance inventory of unofficial team social accounts | Not implemented; the Studio page shows only the counts described above. |

Because the opt-out check is absent, a published photo's only protection against a restricted student is the coach's review. Do not describe the opt-out hold as working until that check exists.

## Configuration and operations

- `PHOTO_STORAGE` (`s3` or unset), `PHOTO_BUCKET` (required for `s3`), and `PHOTO_STORAGE_DIR` (local folder, default `.data/photos`, git-ignored).
- The media route's caching is part of the operating model: a five-minute public cache for published photos, and `no-store` for everything else.

## Tests that matter

- `lib/photos/ingest.test.ts`: capture time with and without a camera offset, orientation, no enlargement, refusal of non-photos, and metadata absence in every stored variant (the test fixture carries a location block).
- `lib/photos/albums.test.ts`: the publish path, the volunteer hold, team scoping, refusal without storing, undo of a removal, the report path, the AD decision, Studio views, and the game suggestion.
- `app/media/[photo]/[size]/route.test.ts`: public cache header, and 404 for drafts, the original, path-like sizes and malformed ids.
- `lib/feed/posts.test.ts`: feed photo posts, description rules, and exclusion of reported photos.
- `e2e/photos.spec.ts`: the family path from album to report to AD restore, and cross-school 404s. See [test strategy](../testing/test-strategy.md).

## Change guidance

- Privacy changes start with tests. Metadata stripping, description gating and hold behaviour should be asserted on stored output, as the ingest test already does.
- Keep the visibility rule in one place. `photoForServing`, `visible` in the public read path, and the feed filter must all agree on what is public.
- Adding the opt-out check means reading `photo_release_opt_out` for roster entries and holding matching photos. That belongs before `addPhotos` marks a photo ready, and it also applies to any future MCP upload.
- Design photos in `design/assets/photos/` are excluded from this wiki (see `.openwikiignore`). Committing student-athlete photos to the repo was accepted in DECISIONS #12 ([privacy rules](roles-permissions-privacy.md#student-privacy)); that decision covers the repo only and does not relax the product's metadata stripping or opt-out holds.
