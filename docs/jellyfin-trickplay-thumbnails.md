# Scrubber thumbnails (seek-bar previews): Jellyfin / Emby

两个功能对应的端点大概是这些，参数和字段含义看官方文档（文末链接）。

**Jellyfin — Trickplay（雪碧图）**

```
GET {server}/Items/{itemId}                                   → 详情里的 "Trickplay"（几何清单）
GET {server}/Videos/{itemId}/Trickplay/{width}/{index}.jpg    → 雪碧图
GET {server}/Videos/{itemId}/Trickplay/{width}/tiles.m3u8     → 同一份信息，可选
```

**Emby — BIF（帧存在一个文件里）**

```
GET {server}/Items/{itemId}/ThumbnailSet?Width=320   → 位置清单（JSON）
GET {server}/Videos/{itemId}/index.bif?Width=320     → BIF 文件本身
```

## 官方文档

- Jellyfin API 参考：<https://api.jellyfin.org/>
- Jellyfin `TrickplayController.cs`（路由与认证）：
  <https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Api/Controllers/TrickplayController.cs>
- Emby `BifService`：<https://dev.emby.media/reference/RestAPI/BifService.html>
  （`getItemsByIdThumbnailset` / `getVideosByIdIndexBif` 两页）
- BIF 容器格式（Roku）：<https://developer.roku.com/dev/docs/bif-file-creation>
