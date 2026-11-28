# Scrubber thumbnails (seek-bar previews): Jellyfin Trickplay and Emby BIF

Two different protocols, not one data source. Jellyfin generates sprite sheets and
publishes their geometry; Emby keeps the frames in a BIF file and, separately, lists
positions. A server may answer either or both (an Emby-compatible layer can expose the
Jellyfin routes, and vice versa), so a 404 on one path says nothing about the other.

Checked against `jellyfin/jellyfin` master
(`Jellyfin.Api/Controllers/TrickplayController.cs`, `MediaBrowser.Model/Dto/TrickplayInfoDto.cs`)
and against Emby's published API (`BifService`: `GET /Items/{Id}/ThumbnailSet`,
`GET /Videos/{Id}/index.bif`; models `RokuMetadataApiThumbnailSetInfo`,
`RokuMetadataApiThumbnailInfo`).

Item ids are written as `<itemId>`; the numbers below are fields of the protocol, not
properties of any particular library.

| | Jellyfin Trickplay | Emby BIF |
|---|---|---|
| Manifest | `Trickplay` map on the item DTO (or `tiles.m3u8`) | `GET /Items/{id}/ThumbnailSet` (JSON positions) |
| Frames | `GET /Videos/{id}/Trickplay/{w}/{tile}.jpg` — sprite sheet, one grid | `GET /Videos/{id}/index.bif` — one file, all frames + an index |
| Who cuts | client crops one cell out of the grid | client slices JPEGs out of a byte stream by the index |
| Frame numbering | `ThumbnailCount` frames inside sheets of `TileWidth × TileHeight` | one index entry per frame; interval in the BIF header |
| Typical clients | Jellyfin web / Streamyfin / Swiftfin | Emby clients (e.g. Yamby in Emby mode) |

A Jellyfin client only needs the left column. The right column matters only if the app
also wants to behave natively on Emby servers.

## 1. Geometry is per item — never hard-coded

Whatever the server generated is the truth: grid, frame count, interval and cell size are
all per-item values. Read them; assume nothing — no fixed cell size, no square grid, no
fixed frame count, no fixed interval.

Consequences:

* read `TileWidth`, `TileHeight`, `ThumbnailCount`, `Interval` from the Jellyfin payload,
  and frame count / interval from the BIF header on Emby;
* a sheet is not fetched per frame: one sheet can be several MB and decode to tens of MB
  in memory. Fetch it when the pointer / gaze / focus enters the bar, keep one decoded
  sheet, drop it on item change;
* `ThumbnailCount` need not equal `TileWidth × TileHeight` (last sheet partially filled),
  so compute the tile index but clamp the frame;
* `Interval` is a published value — derive the frame from it rather than from an assumed
  step.

## 2. Jellyfin path (recommended on Jellyfin)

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

## 3. Emby path (BIF + ThumbnailSet)

Emby does not generate sprite sheets. A video's preview frames live in one BIF file
(Roku's BIF container, named `<name>-<width>-<interval>.bif` on disk), and Emby exposes it
through two endpoints of its `BifService`:

```
GET {server}/Items/{itemId}/ThumbnailSet?width=320     → JSON, positions only
GET {server}/Videos/{itemId}/index.bif?width=320       → the BIF file itself
```

`index.bif` needs no authentication on a stock Emby; `ThumbnailSet` requires a user token
(`X-Emby-Token`).

### 3.1 ThumbnailSet (JSON list of positions)

```json
{
  "AspectRatio": 1.7778,
  "Thumbnails": [
    { "PositionTicks": 0,          "ImageTag": "…" },
    { "PositionTicks": 100000000,  "ImageTag": "…" },
    { "PositionTicks": 990000000,  "ImageTag": "…" }
  ]
}
```

* **JSON list, not an image.** `PositionTicks` = .NET ticks (ms × 10 000).
* `ImageTag` is an **opaque string** — not a frame number, not a URL, and not guaranteed
  unique: Emby can return the same tag for every position. Do not build an image request
  from it and do not assume a `thumb_{n}` form.
* Emby answers a position every interval up to the item's runtime whenever a preview file
  exists, so the list can be **longer than the frames actually stored** — it is not proof
  that every position has a picture.
* `"AspectRatio": null` with `"Thumbnails": []` means "no preview for this item"
  (a 200 with an empty list, not a 404).

### 3.2 index.bif (where the frames actually are)

Roku BIF container:

| Offset | Size | Content |
|---|---|---|
| 0 | 8 | magic `89 42 49 46 0D 0A 1A 0A` (`\x89BIF\r\n\x1a\n`) |
| 8 | 4 | version, uint32 (little-endian) |
| 12 | 4 | frame count, uint32 |
| 16 | 4 | interval in **milliseconds**, uint32 |
| 20 | 44 | reserved, zero-filled to byte 64 |
| 64 | 8 × (count + 1) | index: `(frame number uint32, byte offset uint32)` pairs |
| … | … | the JPEGs, back to back |

* Entry *i* gives the start of frame *i*; entry *i+1*'s offset is the end of frame *i*;
  the last (count-th) entry's offset is the end of the file.
* Each frame is a complete JPEG with its own headers — slice `[offset, nextOffset)` and
  hand it to the decoder as-is. Do not assume a fixed frame size.
* Header + index is enough to know the count, the interval and every boundary. The
  endpoint answers `Range`, so reading the first 64 + 8×(count+1) bytes is enough to plan
  the layout; a whole file is a few MB, so fetching it once per item is also fine.
* An empty set (header with count 0, nothing after it) means "no previews" — the same
  answer an id that is not a video gets.

### 3.3 Position → frame → JPEG

```
positionMs = playback position in ms
frame      = min(positionMs / intervalMs, count - 1)   // integer division
start      = entries[frame].offset
end        = entries[frame + 1].offset
jpeg       = bytes[start:end]
```

## 4. Which path when

1. On a Jellyfin server use **Trickplay**: the manifest is a few numbers, the client
   controls the crop and its quality.
2. On Emby — or an Emby-compatible server — read the **BIF**: `ThumbnailSet` tells you the
   item has previews at all, `index.bif` gives the frames.
3. Nothing available (no `Trickplay` key and an empty `Thumbnails`, or an empty BIF) →
   keep the plain progress bar with time labels.

A 404 on one path is not proof that the server has no thumbnails: a server can expose
preview data through only one of the two families. Probe the `Trickplay` key or
`index.bif` before giving up. Conversely, when both are offered, use only one per playback
session — mixed requests just double the server's decode work.

## 5. Not the same as chapter images

Chapters are discrete markers with their own thumbnails (see
`jellyfin-chapter-images.md`). They give no continuous scrub preview, and on Jellyfin their
images can be animated WebP — never feed a chapter image into the scrubber.
