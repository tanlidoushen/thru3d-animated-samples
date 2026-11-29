# Chapter images (Jellyfin / Emby)

端点大概是这两个，参数和字段含义看官方文档（文末链接）。

```
GET {server}/Items/{itemId}                                → 详情里的 "Chapters"
GET {server}/Items/{itemId}/Images/Chapter/{index}?tag=…    → 章节图（返回图片本身）
```

## 官方文档

- Jellyfin API 参考（`GET /Items/{itemId}`、`GET /Items/{itemId}/Images/{imageType}/{imageIndex}`）：
  <https://api.jellyfin.org/>
- Jellyfin `ImageController.cs`（图片路由与 `tag`）：
  <https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Api/Controllers/ImageController.cs>
- Jellyfin `ImageType.cs`（`Chapter` 是其中一个图片类型）：
  <https://github.com/jellyfin/jellyfin/blob/master/MediaBrowser.Model/Entities/ImageType.cs>
- Emby 图片下载指南：
  <https://dev.emby.media/doc/restapi/Images.html>
