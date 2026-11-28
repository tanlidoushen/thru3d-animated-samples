# Scrubber thumbnails (seek-bar previews): Jellyfin Trickplay + Emby ThumbnailSet

Two protocols, one data source. A Jellyfin-compatible server may answer either or both,
and may be configured to answer only one — so treat a 404 on one path as normal. Both
were verified 2026-11 against a live server (Stash-Jellyfin-Proxy, serving Stash sprite
sheets) and against `jellyfin/jellyfin` master
(`Jellyfin.Api/Controllers/TrickplayController.cs`, `MediaBrowser.Model/Dto/TrickplayInfoDto.cs`).

Item ids are placeholders (`scene-<id>`). All timings, counts and byte sizes below are
real measurements.

| | Jellyfin Trickplay | Emby ThumbnailSet |
|---|---|---|
| Manifest | `Trickplay` map on the item DTO (or `tiles.m3u8`) | `GET /Items/{id}/ThumbnailSet` (JSON) |
| Image | `GET /Videos/{id}/Trickplay/{w}/{tile}.jpg` — whole sprite sheet | `GET /Items/{id}/Images/Thumbnail?tag=thumb_N` — one frame |
| Who crops | client | server |
| Frame numbering | `ThumbnailCount` frames inside sheets of `TileWidth × TileHeight` | one `ImageTag` per frame |
| Typical clients | Jellyfin web / Streamyfin / Swiftfin | Emby clients (e.g. Yamby in Emby mode) |

A Jellyfin client only needs the left column. The right column matters only if the app
also wants to behave natively on Emby servers.

## 1. Geometry is per item — never hard-coded

The sheet is whatever the server generated: grid, frame count and interval all vary per
file. Measured across 59 items of one library:

| Frames (`ThumbnailCount`) | Grid (`TileWidth × TileHeight`) | Frame px | Sheet px | Sheet bytes |
|---|---|---|---|---|
| 81 | 9 × 9 | 160 × 90 | 1440 × 810 | 581 KB |
| 196 | 14 × 14 | 160 × 90 | 2240 × 1260 | 1.4 MB |
| 841 | 29 × 29 | 160 × 90 | **4640 × 2610** | **6.7 MB** |

Range in that sample: 81 … 1296 frames, grids 9×9 … 30×30, interval ≈ 8.9–9.4 s
(interval ≈ duration / frame count; a server may publish any value). "One 9×9 sheet of
81 thumbnails" is the smallest common case, not a rule.

Consequences:

* read `TileWidth`, `TileHeight`, `ThumbnailCount`, `Interval` from the payload — do not
  assume square grids or 81 frames;
* a sheet is not fetched per frame: one file is 0.5–7 MB and the 29×29 one decodes to
  ~36 MB in memory. Fetch it when the pointer/focus enters the bar, keep one decoded
  sheet, drop it on item change;
* on real Jellyfin `ThumbnailCount` need not equal `TileWidth × TileHeight` (last sheet
  partially filled), so compute the tile index but clamp the frame.

## 2. Jellyfin path (recommended)

### 2.1 Manifest on the item DTO

`GET {server}/Items/{itemId}`:

```json
{
  "Id": "scene-<id>",
  "RunTimeTicks": 78790400000,
  "MediaSources": [ { "Id": "scene-<id>" } ],
  "Trickplay": {
    "scene-<id>": {
      "160": {
        "Width": 160, "Height": 90,
        "TileWidth": 29, "TileHeight": 29,
        "ThumbnailCount": 841,
        "Interval": 9343,
        "Bandwidth": 0
      }
    }
  }
}
```

| Field | Meaning |
|---|---|
| `Width` / `Height` | one cell in px (160×90 here) |
| `TileWidth` / `TileHeight` | cells per row × rows in one sheet (29×29 here) |
| `ThumbnailCount` | total thumbnails for the item |
| `Interval` | **milliseconds** per thumbnail (9,343 ms here) |
| `Bandwidth` | informational, bits/s |

* Outer key = **media source id** — use `MediaSources[0].Id` (the playing version), not
  the item id.
* Inner key = frame **width** as a string; a server may publish several.
* Present on the detail response; do not rely on it in list responses.
* Absent/empty map → no previews; keep the plain bar.

### 2.2 Playlist (optional)

```
GET {server}/Videos/{itemId}/Trickplay/{width}/tiles.m3u8[?mediaSourceId=…]
X-Emby-Token: <token>
```

```
#EXTM3U
#EXT-X-TARGETDURATION:1
#EXT-X-VERSION:7
#EXT-X-MEDIA-SEQUENCE:1
#EXT-X-PLAYLIST-TYPE:VOD
#EXT-X-IMAGES-ONLY
#EXTINF:7857.463,
#EXT-X-TILES:RESOLUTION=160x90,LAYOUT=29x29,DURATION=9.343
0.jpg
#EXT-X-ENDLIST
```

`RESOLUTION` = one cell, `LAYOUT` = `TileWidth x TileHeight`, `DURATION` = seconds per
thumbnail, `#EXTINF` = the tile's time span; `application/vnd.apple.mpegurl`.
Handy when the DTO lacks `Trickplay` (older server) — same numbers.

### 2.3 Tile images

```
GET {server}/Videos/{itemId}/Trickplay/{width}/{tile}.jpg
X-Emby-Token: <token>
```

* `{tile}` = `frameIndex / (TileWidth * TileHeight)`, from 0.
* One sheet holds `TileWidth × TileHeight` frames, so the 9×9, 14×14 and 29×29 examples
  above all serve a single `0.jpg`; out-of-range indexes (`1.jpg`, …) return **404**,
  exactly like a server with no trickplay.
* Multi-version items take `?mediaSourceId=`; single-version items ignore it.
* This server ignores the `{width}` segment (all sheets are native 160 px frames), so
  use the width key from the DTO rather than inventing one.
* `content-type: image/jpeg`, `cache-control: public, max-age=86400` — immutable per
  item, safe to cache.

### 2.4 Position → pixel

```
positionMs = playback position in ms
frame      = min(positionMs / Interval, ThumbnailCount - 1)   // integer division
tile       = frame / (TileWidth * TileHeight)
cell       = frame % (TileWidth * TileHeight)
srcX       = (cell % TileWidth)  * Width
srcY       = (cell / TileWidth)  * Height
url        = /Videos/{itemId}/Trickplay/{width}/{tile}.jpg
```

Checked against the 29×29 / 841 / 9.343 s example: frame 0 → (0,0); frame 28 →
(4320,0); frame 29 → (0,90); frame 840 → (4320,2520); frame 841 would be tile 1 → 404.

Whether you sample by pointer position, gaze ray or HUD cursor, map locally — request a
tile at most once per tile index.

## 3. Emby path (for Emby-compatible servers)

```
GET {server}/Items/{itemId}/ThumbnailSet?Width=400
X-Emby-Token: <token>
```

```json
{
  "AspectRatio": 1.7778,
  "Thumbnails": [
    { "PositionTicks": 0,           "ImageTag": "thumb_0" },
    { "PositionTicks": 93420000,    "ImageTag": "thumb_1" },
    { "PositionTicks": 78478470000, "ImageTag": "thumb_840" }
  ]
}
```

* **JSON list, not an image.** `PositionTicks` = .NET ticks (ms × 10 000); `ImageTag`
  selects the frame.
* One entry per frame — the same 841 for the 29×29 sheet, i.e. an ~40 KB array where the
  Jellyfin path needs four numbers in the DTO.
* `AspectRatio` = source width / height (4 dp). `"AspectRatio": null` together with
  `"Thumbnails": []` means "no preview for this item": a **200 with an empty list**,
  not a 404.
* `ETag` + `Cache-Control: public, max-age=86400`; `If-None-Match` yields 304. The ETag
  changes when frame count or duration changes, so revalidation is safe.

Frame image:

```
GET {server}/Items/{itemId}/Images/Thumbnail?maxWidth=400&tag=thumb_840&quality=90
X-Emby-Token: <token>
```

* `content-type: image/jpeg`, 5–6 KB per frame measured: the server crops the sheet and
  returns the native 160×90 cell (`maxWidth` does not upscale — the source is that
  small).
* `tag` must be `thumb_{index}` as emitted above; a bare index is a 404.
* Wrong `tag`, out-of-range index, non-`scene-` id or no sprite → 404.

## 4. Which path when

1. Prefer **Jellyfin Trickplay**: standard for Jellyfin servers, tiny manifest, the client
   controls the crop and its quality.
2. If the detail DTO has no `Trickplay` but the server is Emby-flavoured, try
   `ThumbnailSet`; an empty `Thumbnails` array means stop asking.
3. Both 404 when trickplay is disabled server-side or no sprite was generated — fall back
   to a plain progress bar with time labels.

### Why one path can be missing on this server

The server in these measurements serves the same sprite sheets through both protocols,
but a config key selects which ones it advertises:

| `trickplay_mode` | `Trickplay` in DTO + `/Videos/…/Trickplay` | `/Items/…/ThumbnailSet` + `Images/Thumbnail` |
|---|---|---|
| `both` (default) | yes | yes |
| `jellyfin` | yes | 404 (and no ThumbnailSet) |
| `emby` | no `Trickplay` key, 404 | yes |
| `off` | 404 | 404 |
| missing / invalid value | treated as `both` | treated as `both` |

So "the server has no thumbnails" is not a safe conclusion from one 404: probe the other
path (or the `Trickplay` key) before giving up. Conversely, when both are offered, use
only one per playback session — mixed requests just double the server's decode work.

## 5. Not the same as chapter images

Chapters are discrete markers with their own thumbnails (see
`jellyfin-chapter-images.md`). They give no continuous scrub preview, and their images
can be animated WebP — never feed a chapter image into the scrubber.
