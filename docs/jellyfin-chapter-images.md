# Chapter images (Jellyfin / Emby)

概览：章节列表就在条目详情里，章节图是同一条图片路由的一个类型。参数细节、字段含义、
缓存规则请直接看官方文档（文末有链接），这里只写大概长什么样和几个客户端容易踩的点。
条目 id 用 `<itemId>` 占位。

## 接口大概长这样

```
GET {server}/Items/{itemId}
      → "Chapters": [ { "StartPositionTicks": …, "Name": …, "ImageTag": … }, … ]

GET {server}/Items/{itemId}/Images/Chapter/{index}?tag={ImageTag}&maxWidth={px}
X-Emby-Token: <token>
```

* `StartPositionTicks` 是 .NET ticks，秒 = ticks / 10 000 000（和 `RunTimeTicks` 同单位）。
* `{index}` 是章节在 `Chapters` 数组里的位置（0 起）；`tag` 带该章节的 `ImageTag`。
* 路由本体是 `/Items/{itemId}/Images/{imageType}/{imageIndex}`，`Chapter` 是 `ImageType`
  的一个值，Emby 是同一套路由同一个类型。
* 章节图返回的是图片本身，不是 JSON；没有图时 404。

## 客户端要注意

* 章节数和间隔随条目变（真标记 / 服务端按帧生成 / 压成粗网格），别按「每 N 秒一章」推算，
  也别假设 `ImageTag` 是连续索引 —— 列表以 `Chapters[]` 为准，图以 `ImageTag` 为准。
* 列表查询（`/Items?…`）要显式带 `fields=Chapters`，否则拿不到；单个条目接口默认就带全。
* 章节图不一定是 JPEG —— 可能是 PNG，也可能是**动态 WebP**，按响应的 content-type 嗅探解码
  （#13 加好的动图通路正好能覆盖）。
* 别用 `itemId + index` 当缓存键：源文件重新打标记后章节会挪位。

## 官方文档

* Jellyfin API 参考（`GET /Items/{itemId}`、`GET /Items/{itemId}/Images/{imageType}/{imageIndex}`）：
  <https://api.jellyfin.org/>
* Jellyfin `ImageController.cs`（图片路由、`tag` 参数、缓存头）：
  <https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Api/Controllers/ImageController.cs>
* Jellyfin `ImageType.cs`（`Chapter` 是其中一个值）：
  <https://github.com/jellyfin/jellyfin/blob/master/MediaBrowser.Model/Entities/ImageType.cs>
* Emby 图片下载指南（图片类型、章节图要带 index）：
  <https://dev.emby.media/doc/restapi/Images.html>
