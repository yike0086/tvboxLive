# TVBox / 影视仓 配置

在 [YueChan/Live](https://github.com/YueChan/Live) 基础上做了探活筛选。

## 配置地址

- 仅直播：`https://cdn.jsdelivr.net/gh/yike0086/tvboxLive@main/tvbox.json`
- 直播 + 点播：`https://cdn.jsdelivr.net/gh/yike0086/tvboxLive@main/tvbox-full.json`
- 直接当直播源加：`https://cdn.jsdelivr.net/gh/yike0086/tvboxLive@main/live/all-ok.m3u`（或 `live/all-ok.txt`）

## 筛选结果

`GNTV.m3u` 共 124 个源，探活通过 87 个，见 `live/all-ok.m3u`。
`Hunan.txt` 90 个源全部区域锁（0 可用），保留原文件备查。
`IPTV.m3u` / `CUTV.txt` 是 `rtp://` 组播，需要所在网络有 udpxy 才能用。

明细在 `report.json`，含每个失效源的状态码。

## 注意

播放列表失效很快，重跑一次探活脚本覆盖本仓库即可。jsDelivr 对 `@main` 有缓存，急用可以发 tag 走 `@v2`。
