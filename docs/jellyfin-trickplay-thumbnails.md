# Trickplay thumbnails (seek-bar / scrubber previews, Jellyfin / Emby)

How a Jellyfin-compatible client draws the hover preview on the progress bar.
Standard Jellyfin protocol, verified 2026-11 against `jellyfin/jellyfin` master
(`Jellyfin.Api/Controllers/TrickplayController.cs`, `MediaBrowser.Model/Dto/TrickplayInfoDto.cs`)
and against a live Jellyfin-compatible server serving a real library.

Item ids are placeholders (`scene-<id>`); timings/sizes are real measurements.

## 1. Where the geometry comes from

`GET {server}/Items/{itemId}` — the DTO carries a `Trickplay` map:

```json
{
  "Id": "scene-<id>",
  "RunTimeTicks": 88141000000,
  "MediaSources": [ { "Id": "scene-<id>" } ],
  "Trickplay": {
    "scene-<id>": {
      "160": {
        "Width": 160, "Height": 90,
        "TileWidth": 9, "TileHeight": 9,
        "ThumbnailCount": 81,
        "Interval": 108809,
        "Bandwidth": 0
      }
    }
  }
}
```

* Outer key = **media source id** (use `MediaSources[0].Id`, not the item id, when
  the item has several versions).
* Inner key = thumbnail **width** as a string; a server may publish several.
* Field meanings:

| Field | Meaning |
|---|---|
| `Width` / `Height` | size of one thumbnail cell in px (160×90 here) |
| `TileWidth` / `TileHeight` | cells per row × rows in one sprite image (9×9 = 81 per file) |
| `ThumbnailCount` | total thumbnails; **not** aligned to `TileWidth*TileHeight` |
| `Interval` | milliseconds between thumbnails (108,809 ms ≈ 1 min 49 s) |
| `Bandwidth` | informational, bits/s |

`Trickplay` is only meaningful on the **detail** response; list items may omit it.
Absent/empty map → no scrubber previews; keep the plain bar.

## 2. The images: sprite sheets, not frames

```
GET {server}/Videos/{itemId}/Trickplay/{width}/{index}.jpg[?mediaSourceId={mediaSourceId}]
X-Emby-Token: <token>
```

* `{width}` = the inner key from the map (`160`).
* `{index}` = **tile file index**, i.e. `frameIndex / (TileWidth * TileHeight)`.
  There is no per-frame endpoint: `1.jpg` returns 404 when the item only needs
  one 9×9 sheet.
* `mediaSourceId` is only needed for multi-version items.

Measured: `0.jpg` → `200 image/jpeg`, 538,934 B, 1440×810 (= 9×160 × 9×90).

Optional manifest, same data as HLS (`application/vnd.apple.mpegurl`):

```
#EXTM3U
#EXT-X-TARGETDURATION:1
#EXT-X-VERSION:7
#EXT-X-MEDIA-SEQUENCE:1
#EXT-X-PLAYLIST-TYPE:VOD
#EXT-X-IMAGES-ONLY
#EXTINF:8813.529,
#EXT-X-TILES:RESOLUTION=160x90,LAYOUT=9x9,DURATION=108.809
0.jpg
#EXT-X-ENDLIST
```

`DURATION` = seconds per thumbnail (= `Interval` / 1000), `LAYOUT` = `TileWidthxTileHeight`.
Parsing the manifest is convenient (one request, no JSON), but the `Trickplay`
object avoids it entirely.

## 3. Position → pixel mapping

```
positionMs   = playback position in ms
frame        = min(positionMs / Interval, ThumbnailCount - 1)      // integer division
tile         = frame / (TileWidth * TileHeight)
cell         = frame % (TileWidth * TileHeight)
srcX         = (cell % TileWidth) * Width
srcY         = (cell / TileWidth) * Height
url          = /Videos/{itemId}/Trickplay/{width}/{tile}.jpg
```

Correctness depends on `ThumbnailCount`, not on the sheet being full: the last
sheet is partially filled, so clamp `frame` and never read a cell past
`ThumbnailCount`.

Verification values from the sample above (9×9, 81 thumbs, 1 min 49 s apart):
frame 0 → `0.jpg` (0,0); frame 8 → `0.jpg` (1280,0); frame 9 → `0.jpg` (0,90);
frame 80 → `0.jpg` (1280,720); frame 81 would be `1.jpg` → 404 here.

## 4. Client checklist

1. Read `Trickplay[mediaSourceId][width]` once per item; pick the width closest to
   the size you will actually draw (160 is enough for a VR HUD preview).
2. Fetch a tile on demand when the pointer/focus enters the bar, then cache the
   decoded sheet (≈539 KB, 1440×810) — one sheet covers 81 positions.
3. At tile boundaries prefetch the next sheet so scrubbing does not stall.
4. 404 → hide the preview bubble; the bar keeps working.
5. Do not re-request the same tile per pointer move; map position → `(tile, cell)`
   locally. A server sends `cache-control: no-cache` on the playlist but the JPEG
   bytes never change for a given item.

## 5. Emby servers (optional second path)

Emby uses a different, non-Jellyfin pair of endpoints; Emby-only clients (e.g. Yamby
in Emby mode) use these and never touch `/Trickplay`:

```
GET {server}/Items/{itemId}/ThumbnailSet?Width=400        -> JSON
{"AspectRatio":1.7778,"Thumbnails":[{"PositionTicks":0,"ImageTag":"thumb_0"}, ...]}
GET {server}/Items/{itemId}/Images/Thumbnail?maxWidth=400&tag=thumb_5&quality=90
                                                          -> single JPEG (~5 KB)
```

`PositionTicks` = ms × 10,000; `ImageTag` is what selects the frame. The two
protocols are **not interchangeable**: a Jellyfin client asks for `/Trickplay`,
an Emby client asks for `ThumbnailSet`. Supporting only `/Trickplay` is fine for
Jellyfin and for the server this repo's samples come from.
