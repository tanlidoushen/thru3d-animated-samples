# Chapter images (Jellyfin / Emby)

How a Jellyfin-compatible client discovers chapters and draws a thumbnail for each one.
Standard Jellyfin protocol — verified 2026-11 against `jellyfin/jellyfin` master
(`ImageController.cs`, `MediaBrowser.Model/Entities/ChapterInfo.cs`) and against a live
Jellyfin-compatible server (Stash-Jellyfin-Proxy) serving a real library.

Item ids are placeholders (`scene-<id>`); the server under test uses this id form instead
of a 32-hex GUID, but the paths are identical.

## 1. Where chapters come from

`GET {server}/Items/{itemId}` — the item DTO carries a `Chapters` array. No extra
endpoint, no separate request. (Also on `/Users/{userId}/Items/{itemId}`.)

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
| `StartPositionTicks` | int64 | start offset in .NET ticks; **seconds = ticks / 10 000 000** (same unit as `RunTimeTicks`) |
| `Name` | string | label; a server may fall back to a timestamp string (`"0:02:57"`) |
| `ImageTag` | string \| absent | opaque token for the chapter thumbnail. **Not an index** |
| `ImagePath` | string \| absent | server-side file path; irrelevant to a client |

`Chapters` may be absent, empty, or hold a single entry at tick 0 — draw the plain bar
then.

### Count and spacing are per item

Measured on 59 items of one library: **11 … 81 chapters**, and the spacing follows
whatever produced them:

| Source of chapters | Count | Spacing (measured) |
|---|---|---|
| real chapter markers in the file / library | one per marker (2–20 typical) | whatever the marker says — e.g. 7 s, 9 s, 28 s, uneven |
| server-generated from its sprite sheet (no markers) | 1 per sprite frame while ≤ 81 frames | uniform: duration ÷ frames (e.g. 7,257 s ÷ 81 ≈ 89.6 s) |
| same, downsampled when the sheet has more frames | ≈ duration ÷ 180 s | uniform, ~177.5 s measured on a 7,879 s item |

So a client must not assume "one chapter per N seconds", nor that `ImageTag` values are
contiguous — always drive the list from `Chapters[]` and the image from `ImageTag`.

## 2. Chapter thumbnail

```
GET {server}/Items/{itemId}/Images/Chapter/{index}?tag={ImageTag}&maxWidth={px}&quality=90
X-Emby-Token: <token>
```

* `{index}` = position of the chapter in the `Chapters` array (0-based).
* `{ImageTag}` = that chapter's `ImageTag`. Send it even when `{index}` is correct: the
  tag is what lets the server serve a changed image and what a client should use as its
  cache key. Some clients send `0` as the path index for every chapter and rely on `tag`
  alone, so a server that prefers the tag is the safe implementation; ours does exactly
  that (tag wins, path index is the fallback).
* `maxWidth` / `quality` are hints; animated content overrides them (below).
* **Do not cache on `{itemId}` + `{index}` alone** — chapter markers move when the source
  is re-marked.

Responses actually observed:

| Case | Status | content-type | Size | Notes |
|---|---|---|---|---|
| chapter backed by a real marker | 200 | `image/webp` | 110 KB – 1.1 MB | **animated WebP**: `RIFF/WEBP` + `VP8X` + 60 `ANMF` frames, canvas 640×360 |
| marker with only a static screenshot | 200 | `image/jpeg` / `image/png` | varies (a 500×240 PNG placeholder measured at 1.2 KB) | passthrough, sniff the type — do not assume JPEG |
| chapter cut from the server's sprite sheet | 200 | `image/jpeg` | 0.9 KB – 6.5 KB | single 160×90 frame; `maxWidth=720` is ignored, the source frame is that small |
| index out of range / no image | 404 | — | — | keep the name, draw no image |

Payload types to expect: **`image/webp`, `image/jpeg`, `image/png`** — decode by sniffing
the response, not by URL or extension.

`cache-control: no-cache, no-store, must-revalidate` is sent for these images, so
client-side caching is the client's own responsibility.

### Client checklist

1. Parse `Chapters`; clamp `StartPositionTicks` to `[0, RunTimeTicks]`, drop negatives.
2. Request chapter images lazily — a handful is enough for the list; the rest can stream
   in as the user looks.
3. Decode `image/webp` **including the animated variant**. 60 frames at 640×360 is small
   (0.7 MB); a client that only understands stills should show frame 1 and keep going.
4. Clicking a chapter seeks to `StartPositionTicks / 10_000_000` seconds.
5. 404 → keep the `Name`, draw no image.
6. Chapter images are not scrub previews: do not index them by playback position.

## 3. Not the same thing as the scrubber preview

Chapter images are discrete markers (a handful per file, or a coarse 1-per-90–180 s
grid). The seek-bar preview is a different protocol with its own per-item tile geometry —
see `jellyfin-trickplay-thumbnails.md`. A client can ship either one independently, but
the pair is what makes a player feel complete.
