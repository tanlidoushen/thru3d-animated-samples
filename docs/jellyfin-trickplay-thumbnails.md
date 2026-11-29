# Scrubber thumbnails (seek-bar previews): Jellyfin / Emby

概览：两家做法不同。Jellyfin 生成雪碧图并在条目里给出几何；Emby 把帧存进一个 BIF 文件，
另外提供一个位置清单。协议字段、参数约束、容器布局都以官方文档为准（文末链接），这里
只写大概长什么样和几个容易踩的点。条目 id 用 `<itemId>` 占位。

## Jellyfin：Trickplay

```
GET {server}/Items/{itemId}
      → "Trickplay": { "<mediaSourceId>": { "160": {
              "Width":…, "Height":…, "TileWidth":…, "TileHeight":…,
              "ThumbnailCount":…, "Interval":… } } }

GET {server}/Videos/{itemId}/Trickplay/{width}/{index}.jpg
GET {server}/Videos/{itemId}/Trickplay/{width}/tiles.m3u8      （可选，同样的数字）
X-Emby-Token: <token>
```

* 清单里每张雪碧图一个格子矩阵：`TileWidth × TileHeight` 格、每格 `Width × Height`，
  `ThumbnailCount` 是总帧数，`Interval` 是毫秒间隔；内层键是宽度，用清单里给的那个。
* 取图按「整张雪碧图」拿（`{index}` = 第几张），格子由客户端自己裁。
* 两种取法等价：读 DTO 里的 `Trickplay`，或者直接读 `tiles.m3u8`（`#EXT-X-TILES` 里
  有 `RESOLUTION` / `LAYOUT` / `DURATION`）。
* 列表查询要带 `fields=Trickplay`；单个条目接口默认带全。没有 `Trickplay` 键 = 没有预览。
* 要认证（API key 或用户令牌）。

## Emby：ThumbnailSet + BIF

```
GET {server}/Items/{itemId}/ThumbnailSet?Width=320
      → { "AspectRatio":…, "Thumbnails": [ { "PositionTicks":…, "ImageTag":… }, … ] }

GET {server}/Videos/{itemId}/index.bif?Width=320
      → BIF 文件本身（帧都在里面）
X-Emby-Token: <token>
```

* `Width` 是必填参数；两个接口都要用户令牌。
* `ThumbnailSet` 只给位置，`ImageTag` 是不透明字符串，不是图片地址，也不保证唯一；
  真正的帧在 BIF 里，客户端按文件头的帧数和间隔自己切（BIF 是 Roku 的容器格式）。
* 有清单不等于有帧：清单可能比实际存的帧长。以 BIF 为准。

## 两边都一样的两点

* 网格、帧数、间隔、单元尺寸都是**按条目变**的，必须读清单 / 文件头，不能写死。
* 一条路 404 不代表服务器没有预览：两套机制可能只开了一套，另一条要探一下。

## 和章节图的区别

章节图是离散标记，不是连续拖动预览；两篇分开写，别混用。

## 官方文档

Jellyfin：
* API 参考（`GET /Videos/{itemId}/Trickplay/{width}/{index}.jpg`、`…/tiles.m3u8`）：
  <https://api.jellyfin.org/>
* `TrickplayController.cs`（路由与认证）：
  <https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Api/Controllers/TrickplayController.cs>
* `TrickplayManager.cs`（播放列表怎么拼出来）：
  <https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Server.Implementations/Trickplay/TrickplayManager.cs>
* `TrickplayInfoDto.cs`（字段含义、`Interval` 毫秒）：
  <https://github.com/jellyfin/jellyfin/blob/master/MediaBrowser.Model/Dto/TrickplayInfoDto.cs>

Emby：
* REST 参考 `BifService`：
  <https://dev.emby.media/reference/RestAPI/BifService.html>
  * `GET /Items/{Id}/ThumbnailSet` —
    <https://dev.emby.media/reference/RestAPI/BifService/getItemsByIdThumbnailset.html>
  * `GET /Videos/{Id}/index.bif` —
    <https://dev.emby.media/reference/RestAPI/BifService/getVideosByIdIndexBif.html>

BIF 容器格式：
* Roku 官方规范：<https://developer.roku.com/dev/docs/bif-file-creation>
* 纯文本镜像：<https://github.com/zerorooot/BIFParser>
