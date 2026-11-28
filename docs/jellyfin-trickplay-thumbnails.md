# Scrubber thumbnails (seek-bar previews): Jellyfin Trickplay and Emby BIF

Two different protocols, not one data source. Jellyfin generates sprite sheets and
publishes their geometry; Emby keeps the frames in a BIF file and, separately, lists
positions. A server may answer either or both (an Emby-compatible layer can expose the
Jellyfin routes, and vice versa), so a 404 on one path says nothing about the other.

Sources: `jellyfin/jellyfin` master (`Jellyfin.Api/Controllers/TrickplayController.cs`,
`Jellyfin.Server.Implementations/Trickplay/TrickplayManager.cs`,
`MediaBrowser.Model/Dto/TrickplayInfoDto.cs`) and Emby's REST API reference (`BifService`:
`GET /Items/{Id}/ThumbnailSet`, `GET /Videos/{Id}/index.bif`). Links in
[References](#references).

Item ids are written as `<itemId>`; the numbers below are fields of the protocol, not
properties of any particular library.

| | Jellyfin Trickplay | Emby BIF |
|---|---|---|
| Manifest | `Trickplay` map on the item DTO (or `tiles.m3u8`) | `GET /Items/{id}/ThumbnailSet?Width=` (JSON positions) |
| Frames | `GET /Videos/{id}/Trickplay/{w}/{tile}.jpg` — sprite sheet, one grid | `GET /Videos/{id}/index.bif?Width=` — one file, all frames + an index |
| Who cuts | client crops one cell out of the grid | client slices JPEGs out of a byte stream by the index |
| Frame numbering | `ThumbnailCount` frames inside sheets of `TileWidth × TileHeight` | one index entry per frame; frame spacing from the BIF header |
| Auth | API key / user token (`[Authorize]` on the controller) | user token on both endpoints |
| Typical clients | Jellyfin web / Streamyfin / Swiftfin | Emby clients (e.g. Yamby in Emby mode) |

A Jellyfin client only needs the left column. The right column matters only if the app
also wants to behave natively on Emby servers.

## 1. Geometry is per item — never hard-coded

Whatever the server generated is the truth: grid, frame count, interval and cell size are
all per-item values. Read them; assume nothing — no fixed cell size, no square grid, no
fixed frame count, no fixed interval.

Consequences:

* read `TileWidth`, `TileHeight`, `ThumbnailCount`, `Interval` from the Jellyfin payload,
  and frame count / spacing from the BIF header on Emby;
* a sheet is not fetched per frame: one sheet can be several MB and decode to tens of MB
  in memory. Fetch it when the pointer / gaze / focus enters the bar, keep one decoded
  sheet, drop it on item change;
* `ThumbnailCount` counts only non-black thumbnails, so it need not equal
  `TileWidth × TileHeight` (the last sheet is partially filled) — compute the tile index
  but clamp the frame;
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
| `ThumbnailCount` | total non-black thumbnails for the item |
| `Interval` | **milliseconds** between thumbnails |
| `Bandwidth` | peak bandwidth, bits/s (informational) |

* Outer key = **media source id** — use `MediaSources[0].Id` (the playing version), not
  the item id.
* Inner key = frame **width** — an `int` in the model, serialized as a JSON object key
  (so `"160"`); a server may publish several widths.
* The single-item endpoint builds its DTO with all optional fields enabled, so `Trickplay`
  is present without asking. In **query/list** responses it is opt-in: pass
  `fields=Trickplay` (`ItemFields` enum) or the key will be missing.
* Absent/empty map → no previews; keep the plain bar.

### 2.2 Playlist (optional)

```
GET {server}/Videos/{itemId}/Trickplay/{width}/tiles.m3u8[?mediaSourceId=…]
X-Emby-Token: <token>
```

```
#EXTM3U
#EXT-X-TARGETDURATION:<tile count>
#EXT-X-VERSION:7
#EXT-X-MEDIA-SEQUENCE:1
#EXT-X-PLAYLIST-TYPE:VOD
#EXT-X-IMAGES-ONLY
#EXTINF:<frames in this tile × seconds per thumbnail>,
#EXT-X-TILES:RESOLUTION=<cellW>x<cellH>,LAYOUT=<tileW>x<tileH>,DURATION=<seconds per thumbnail>
<index>.jpg?MediaSourceId=<id>&ApiKey=<key>
#EXT-X-ENDLIST
```

* One block per sheet: an item whose `ThumbnailCount` exceeds `TileWidth × TileHeight`
  gets several `#EXTINF` / `#EXT-X-TILES` / URL groups (index 0, 1, …).
* `RESOLUTION` = one cell, `LAYOUT` = `TileWidth x TileHeight`, `DURATION` = seconds per
  thumbnail, `#EXTINF` = that tile's time span (the last tile is shorter when the count
  does not fill it).
* Jellyfin writes the **tile count** into `#EXT-X-TARGETDURATION` — do not parse that line
  as a duration.
* The tile URLs carry `MediaSourceId` and `ApiKey` as query parameters, so a playlist
  fetched with a token can be played without extra headers.
* MIME: `application/vnd.apple.mpegurl`. Handy when the DTO lacks `Trickplay` (older
  server) — same numbers.

### 2.3 Tile images

```
GET {server}/Videos/{itemId}/Trickplay/{width}/{tile}.jpg[?mediaSourceId=…]
X-Emby-Token: <token>
```

* The controller is `[Authorize]`d: an API key (`?apiKey=` or `X-Emby-Token`) or a user
  token is required.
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
GET {server}/Items/{itemId}/ThumbnailSet?Width={px}   → JSON, positions only
GET {server}/Videos/{itemId}/index.bif?Width={px}     → the BIF file itself
```

* `Width` is a **required** query parameter on both; `{px}` is the width of the stored
  frames (e.g. `320`), not a resize request.
* Both require authentication as a user (`X-Emby-Token`); unauthenticated calls get
  **401**.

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

Roku BIF container — little-endian throughout, header fixed at 64 bytes:

| Offset | Size | Content |
|---|---|---|
| 0 | 8 | magic `89 42 49 46 0D 0A 1A 0A` (`\x89BIF\r\n\x1a\n`) |
| 8 | 4 | version, uint32 (spec version 0) |
| 12 | 4 | image count **N**, uint32 |
| 16 | 4 | timestamp **multiplier** in ms, uint32; `0` means 1000 |
| 20 | 44 | reserved, must be 0, up to byte 63 |
| 64 | 8 × (N+1) | index: `(timestamp uint32, absolute byte offset uint32)` per entry |
| … | … | the JPEGs, adjacent and in index order |

* Frame *i*'s timestamp is `entry[i].timestamp × multiplier` ms; in Emby's files the
  multiplier carries the spacing between frames (the same value as the `-<interval>` part
  of the file name), and the timestamps run 0, 1, 2, … So read the multiplier rather than
  assuming, but `position / spacing` is the same arithmetic.
* Entry *i* gives the start of frame *i*; entry *i+1*'s offset is the end of frame *i*.
  The N-th entry is a sentinel: timestamp `0xffffffff`, offset = last byte + 1 (end of
  file).
* Each frame is a complete JPEG with its own headers — slice `[offset, nextOffset)` and
  hand it to the decoder as-is. Do not assume a fixed frame size.
* Header + index is enough to know the count, the spacing and every boundary. The
  endpoint answers `Range`, so reading the first `64 + 8×(N+1)` bytes is enough to plan the
  layout; a whole file is a few MB, so fetching it once per item is also fine.
* An empty set (header with N = 0, nothing after it) means "no previews" — the same answer
  an id that is not a video gets.

### 3.3 Position → frame → JPEG

```
positionMs = playback position in ms
spacingMs  = entry[1].timestamp * multiplier   (or intervalMs from the file name)
frame      = min(positionMs / spacingMs, N - 1)   // integer division
start      = entry[frame].offset
end        = entry[frame + 1].offset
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
preview data through only one of the two families, and even within one family the
manifest can be present while no images were generated. Probe the `Trickplay` key and
`index.bif` before giving up. Conversely, when both are offered, use only one per playback
session — mixed requests just double the server's decode work.

## 5. Not the same as chapter images

Chapters are discrete markers with their own thumbnails (see
`jellyfin-chapter-images.md`). They give no continuous scrub preview, and on Jellyfin their
images can be animated WebP — never feed a chapter image into the scrubber.

## References

Jellyfin:

* API reference (OpenAPI, generated from master):
  <https://api.jellyfin.org/> — `GET /Videos/{itemId}/Trickplay/{width}/{index}.jpg`,
  `GET /Videos/{itemId}/Trickplay/{width}/tiles.m3u8`
* `TrickplayController.cs` (routes, `[Authorize]`, `mediaSourceId`):
  <https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Api/Controllers/TrickplayController.cs>
* `TrickplayManager.cs` (`GetHlsPlaylist` — `#EXT-X-TILES`, `#EXTINF`,
  `#EXT-X-TARGETDURATION`, the `ApiKey` in tile URLs):
  <https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Server.Implementations/Trickplay/TrickplayManager.cs>
* `TrickplayInfoDto.cs` (field meanings, `Interval` in ms, `Bandwidth` in bits/s):
  <https://github.com/jellyfin/jellyfin/blob/master/MediaBrowser.Model/Dto/TrickplayInfoDto.cs>
* `BaseItemDto.cs` (`Trickplay` = media source id → width → `TrickplayInfoDto`):
  <https://github.com/jellyfin/jellyfin/blob/master/MediaBrowser.Model/Dto/BaseItemDto.cs>
* `ItemFields.cs` (`Trickplay` opt-in for query endpoints):
  <https://github.com/jellyfin/jellyfin/blob/master/MediaBrowser.Model/Querying/ItemFields.cs>
* `DtoService.cs` (manifest attached only when the field is enabled):
  <https://github.com/jellyfin/jellyfin/blob/master/Emby.Server.Implementations/Dto/DtoService.cs>

Emby:

* REST API reference, `BifService`:
  <https://dev.emby.media/reference/RestAPI/BifService.html>
  * `GET /Items/{Id}/ThumbnailSet` — <https://dev.emby.media/reference/RestAPI/BifService/getItemsByIdThumbnailset.html>
  * `GET /Videos/{Id}/index.bif` — <https://dev.emby.media/reference/RestAPI/BifService/getVideosByIdIndexBif.html>
* `ThumbnailSetInfo` / `ThumbnailInfo` models (also generated as
  `RokuMetadataApiThumbnailSetInfo` / `RokuMetadataApiThumbnailInfo`):
  <https://dev.emby.media/reference/RestAPI/BifService.html>

BIF container:

* Roku BIF file specification and tooling:
  <https://developer.roku.com/dev/docs/bif-file-creation>
* The same specification, mirrored in plain markdown (easier to read):
  <https://github.com/zerorooot/BIFParser>
