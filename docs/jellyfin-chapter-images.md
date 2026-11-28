# Chapter images (Jellyfin / Emby)

How a Jellyfin-compatible client discovers chapters and draws a thumbnail for each one.
Everything below is standard Jellyfin protocol (verified 2026-11 against
`jellyfin/jellyfin` master: `ImageController.cs`, `MediaBrowser.Model/Entities/ChapterInfo.cs`)
and against a live Jellyfin-compatible server serving a real library.

Item ids are shown as placeholders (`scene-<id>`); the server under test uses this
id form instead of a 32-hex GUID, but the paths are identical.

## 1. Where chapters come from

`GET {server}/Items/{itemId}` — the item DTO carries a `Chapters` array.
No extra endpoint, no separate request. (Also present on `/Users/{userId}/Items/{itemId}`.)

```json
{
  "Id": "scene-<id>",
  "Name": "<title>",
  "RunTimeTicks": 37119600000,
  "Chapters": [
    { "StartPositionTicks": 7120000000,  "Name": "Chapter 1", "ImageTag": "chapter_0" },
    { "StartPositionTicks": 9000000000,  "Name": "Chapter 2", "ImageTag": "chapter_1" },
    { "StartPositionTicks": 11250000000, "Name": "Chapter 3", "ImageTag": "chapter_2" }
  ]
}
```

| Field | Type | Meaning |
|---|---|---|
| `StartPositionTicks` | int64 | start offset in .NET ticks; **seconds = ticks / 10 000 000** (matches `RunTimeTicks`) |
| `Name` | string | chapter label. A server may fall back to a timestamp string (`"0:01:48"`) |
| `ImageTag` | string \| absent | opaque cache-busting token for the chapter thumbnail. **Not an index** |
| `ImagePath` | string \| absent | server-side file path; irrelevant to a client |

`Chapters` may be absent, empty, or contain one entry at tick 0 — render the plain
seek bar in that case.

## 2. Chapter thumbnail

```
GET {server}/Items/{itemId}/Images/Chapter/{index}?tag={ImageTag}&maxWidth={px}&quality=90
X-Emby-Token: <token>
```

* `{index}` = position of the chapter in the `Chapters` array (0-based).
* `{ImageTag}` = that chapter's `ImageTag`. Send it even when `{index}` is right:
  the tag is what lets the server serve a changed image and what a client should
  use as its cache key. **Do not cache on `{itemId}` + `{index}` alone** — chapter
  markers move when the source is re-marked.
* `maxWidth` / `quality` are hints. Animated content overrides them (see below).

Responses actually observed:

| Case | Status | content-type | Size | Notes |
|---|---|---|---|---|
| chapter backed by a real marker | 200 | `image/webp` | 693,128 B | **animated WebP**: `RIFF/WEBP` + `VP8X` + 60 `ANMF` frames, canvas 640×360 |
| chapter derived from the server's own sprite sheet | 200 | `image/jpeg` | 1,011 B | single 160×90 frame; `maxWidth=720` is ignored, the source frame is that small |
| index out of range / no image | 404 | — | — | handle gracefully, fall back to text-only chapter list |

`cache-control: no-cache, no-store, must-revalidate` is sent for these images, so a
client-side cache is its own responsibility.

### Client checklist

1. Parse `Chapters`; clamp `StartPositionTicks` to `[0, RunTimeTicks]` and drop negatives.
2. On opening the detail page (or the player's chapter list), request chapter images
   lazily — one is enough to show the list; the rest can stream in.
3. Decode `image/webp` **including the animated variant**. 60 frames ≈ the same
   budget as a short animated cover; a client that only understands still images
   should render frame 1 and keep going.
4. Clicking a chapter seeks to `StartPositionTicks / 10_000_000` seconds.
5. 404 → keep the `Name`, draw no image.

## 3. Not the same thing as the scrubber preview

Chapter images are discrete markers (often 1 per scene, or a handful per file).
The seek-bar hover preview is a different protocol with its own tile geometry —
see `jellyfin-trickplay-thumbnails.md`. A client can ship either one independently.
