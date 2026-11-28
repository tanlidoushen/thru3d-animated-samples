# Scrubber thumbnails (seek-bar previews): Jellyfin Trickplay + Emby ThumbnailSet

Two protocol paths over the same sprite data. A Jellyfin-compatible server may answer
either or both — a 404 on one path says nothing about the other. Checked against
`jellyfin/jellyfin` master
(`Jellyfin.Api/Controllers/TrickplayController.cs`, `MediaBrowser.Model/Dto/TrickplayInfoDto.cs`).

Item ids are written as `<itemId>`; the numbers below are fields of the protocol, not
properties of any particular library.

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

The sheet is whatever the server generated: grid, frame count and interval are all
per-item values. Read them; assume nothing — no fixed cell size, no square grid, no
fixed frame count, no fixed interval.

Consequences:

* read `TileWidth`, `TileHeight`, `ThumbnailCount`, `Interval` from the payload;
* a sheet is not fetched per frame: one sheet can be several MB and decode to tens of MB
  in memory. Fetch it when the pointer / gaze / focus enters the bar, keep one decoded
  sheet, drop it on item change;
* `ThumbnailCount` need not equal `TileWidth × TileHeight` (last sheet partially filled),
  so compute the tile index but clamp the frame;
* `Interval` is a published value — derive the frame from it rather than from an assumed
  step.

## 2. Jellyfin path (recommended)

### 2.1 Manifest on the item DTO

`GET {server}/Items/{itemId}`:

```json
{
  "Id": "<itemId>",
  "RunTimeTicks": 10000000000,
  "MediaSources": [ { "Id": "<mediaSourceId>" } ],
  "Trickplay": {
    "<mediaSourceId>": {
      "160": {
        "Width": 160, "Height": 90,
        "TileWidth": 10, "TileHeight": 10,
        "ThumbnailCount": 100,
        "Interval": 10000,
        "Bandwidth": 0
      }
    }
  }
}
```

| Field | Meaning |
|---|---|
| `Width` / `Height` | one cell, in px |
| `TileWidth` / `TileHeight` | cells per row × rows in one sheet |
| `ThumbnailCount` | total thumbnails for the item |
| `Interval` | **milliseconds** per thumbnail |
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
#EXTINF:<sheet span in seconds>,
#EXT-X-TILES:RESOLUTION=<cellW>x<cellH>,LAYOUT=<tileW>x<tileH>,DURATION=<s per thumbnail>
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
* One sheet holds `TileWidth × TileHeight` frames, so a small item serves a single
  `0.jpg`; out-of-range indexes (`1.jpg`, …) return **404**, exactly like a server with
  no trickplay.
* Multi-version items take `?mediaSourceId=`; single-version items ignore it.
* Use the width key from the DTO rather than inventing one — a server may ignore the
  `{width}` segment and always serve its native size.
* `content-type: image/jpeg`, typically `cache-control: public, max-age=…` — immutable
  per item, safe to cache.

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
    { "PositionTicks": 0,          "ImageTag": "thumb_0" },
    { "PositionTicks": 100000000,  "ImageTag": "thumb_1" },
    { "PositionTicks": 990000000,  "ImageTag": "thumb_99" }
  ]
}
```

* **JSON list, not an image.** `PositionTicks` = .NET ticks (ms × 10 000); `ImageTag`
  selects the frame.
* One entry per frame — the item's whole frame list as one array, where the Jellyfin path
  needs a handful of numbers in the DTO.
* `AspectRatio` = source width / height (4 dp). `"AspectRatio": null` together with
  `"Thumbnails": []` means "no preview for this item": a **200 with an empty list**,
  not a 404.
* `ETag` + `Cache-Control: public, max-age=…`; `If-None-Match` yields 304. The ETag
  changes when frame count or duration changes, so revalidation is safe.

Frame image:

```
GET {server}/Items/{itemId}/Images/Thumbnail?maxWidth=400&tag=thumb_99&quality=90
X-Emby-Token: <token>
```

* `content-type: image/jpeg`; the server crops the sheet and returns the native cell —
  `maxWidth` / `quality` do not upscale.
* `tag` must be `thumb_{index}` as emitted above; a bare index is a 404.
* Wrong `tag`, out-of-range index or no sprite → 404.

## 4. Which path when

1. Prefer **Jellyfin Trickplay**: standard for Jellyfin servers, tiny manifest, the client
   controls the crop and its quality.
2. If the detail DTO has no `Trickplay` but the server is Emby-flavoured, try
   `ThumbnailSet`; an empty `Thumbnails` array means stop asking.
3. Both 404 when trickplay is disabled server-side or no sprite was generated — fall back
   to a plain progress bar with time labels.

A 404 on one path is not proof that the server has no thumbnails: a server can expose the
same sprite data through only one of the two. Probe the `Trickplay` key or the other
endpoint before giving up. Conversely, when both are offered, use only one per playback
session — mixed requests just double the server's decode work.

## 5. Not the same as chapter images

Chapters are discrete markers with their own thumbnails (see
`jellyfin-chapter-images.md`). They give no continuous scrub preview, and their images
can be animated WebP — never feed a chapter image into the scrubber.
