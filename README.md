# 番茄小说 / 红果短剧 Loon 去广告插件（`.lpx`）

面向 **iOS Loon 3.2+** 的原生去广告插件，整合域名级精准拦截、字节 HTTPDNS 与 QUIC 阻断、结构化空列表 JSON 响应（消除阅读页空白兜底卡）、MITM 透明图替换及正文白名单保护。

## 版本选择（二选一，请勿同时开启）

| 文件 | 定位 | 说明 |
|---|---|---|
| [`FanqieNovel_AdBlock.lpx`](FanqieNovel_AdBlock.lpx) | **标准稳定版（推荐）** | 拦截阅读流插页、开屏、穿山甲联盟、预加载广告、广告视频与埋点；**不解密正文域 `reading.snssdk.com`**，零正文异常风险 |
| [`FanqieNovel_AdBlock_Pro.lpx`](FanqieNovel_AdBlock_Pro.lpx) | **深度增强版（可选）** | 在标准版基础上，额外精确净化 `reading.snssdk.com` 下的章末商品卡/游戏卡/底部 Banner/书末推荐与 `fqnovelpic.com` 广告素材目录（均带独立开关） |
| [`FanqieNovel_AdBlock.list`](FanqieNovel_AdBlock.list) | **纯分流规则集（可选）** | 纯域名规则，用于 Loon 远程规则集（策略选 `REJECT`）；不含 MITM 空列表脚本与白名单 |

## 订阅地址（GitHub Raw）

### 1. 标准稳定版（推荐）

- **GitHub Raw**：
  ```text
  https://raw.githubusercontent.com/sweliar/loon-fanqie-adblock/main/FanqieNovel_AdBlock.lpx
  ```
- **Safari 一键导入 Loon**：
  [点击导入标准版到 Loon](loon://import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Fsweliar%2Floon-fanqie-adblock%2Fmain%2FFanqieNovel_AdBlock.lpx)

### 2. 深度增强版（可选）

- **GitHub Raw**：
  ```text
  https://raw.githubusercontent.com/sweliar/loon-fanqie-adblock/main/FanqieNovel_AdBlock_Pro.lpx
  ```
- **Safari 一键导入 Loon**：
  [点击导入深度版到 Loon](loon://import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Fsweliar%2Floon-fanqie-adblock%2Fmain%2FFanqieNovel_AdBlock_Pro.lpx)

### 3. 纯分流规则集（可选）

> 适用于 Loon → 配置 → 分流规则 → 远程规则（策略选择 `REJECT`）。

```text
https://raw.githubusercontent.com/sweliar/loon-fanqie-adblock/main/FanqieNovel_AdBlock.list
```

## 安装与生效步骤

1. 在 Loon 中开启 **MITM 总开关**、**重写（Rewrite）总开关**与 **脚本（Script）总开关**，并在 iOS **设置 → 通用 → 关于本机 → 证书信任设置** 中信任 Loon CA 证书。
2. 打开 Loon → 底部 **配置** → **插件** → 右上角 **+** → 粘贴上方 `.lpx` 链接并开启插件。
3. **调整插件顺序（重要）**：请将本插件排在其他通用去广告插件**之前**，以确保底部 `DIRECT` 白名单优先于其他规则集生效，避免误伤正文与封面。
4. **划掉番茄小说后台并清理一次 App 缓存**（跳过本地预加载广告缓存），重新打开即可生效。

## 核心优化亮点

- **阻断 HTTPDNS + QUIC 降级**：拦截 `httpdns.bytedance.com` / `httpdns.volces.com` 防止直连广告 IP，同时阻断关键路径级 MITM 域名的 UDP/443（QUIC），迫使 TTNet 回退 TCP/HTTPS，避免广告流量绕过重写与脚本。
- **结构化空列表 JSON 响应（`scripts/empty_ad.js`）**：对阅读流插页（`/api/ad/v1/banner` 等）、开屏、联盟召回及 `ib.snssdk.com/api/ad/` 预加载广告返回结构合规的空列表 JSON（HTTP 200），引导阅读器 SDK 走正常的 `list empty` 分支，显著减少硬 `REJECT` 导致的 `defaultAd` 空白占位卡与假广告页。
- **独立参数开关**：
  - `拦截激励视频接口`（默认关闭）：默认放行 `ad.zijieapi.com` 下的 `inspire` / `incentive` 接口，减少对看激励视频领听书/免广告时长的影响；若激励视频拉取的穿山甲 CDN 视频仍无法播放，可临时关闭插件领取后再开启。
  - 深度版额外提供 `拦截章末卡与底部Banner`、`拦截书末猜你喜欢` 开关，方便按需微调。
- **零跨 App 误伤与白名单保护**：放行 `reading.snssdk.com`、`is.snssdk.com`、`gecko.snssdk.com`、`qznovelvod.com`、`fqnovel*.com`、`p3/p6/p9-novel(-sign).byteimg.com`；已剔除易误伤抖音直播、环信客服、腾讯登录组件及高危通用关键词规则。

## 已知边界与排查

- **网络层无法完全拦截的部分**：随正文数据一并下发的段中内嵌广告（`inline_trigger_ad`）、无网/兜底时的纯本地离线假广告页、以及尚未清理的本地预加载缓存（`preload_lynx_bundle`）。
- **深度版正文加载异常排查**：由于 `reading.snssdk.com` 同时承载正文与商业化软广，如在极少数网络或证书环境下出现正文加载失败，请先在插件参数中关闭「拦截章末卡与底部Banner」，或直接切换回**标准稳定版**。

## 致谢与参考

- [`abclq/home-dns-adblock`](https://github.com/abclq/home-dns-adblock)
- [`liidolidol/fanqie-hongguo-adblock`](https://github.com/liidolidol/fanqie-hongguo-adblock)
- [`aixi134/fanqie-loon-adblock`](https://github.com/aixi134/fanqie-loon-adblock)（番茄小说 iOS 阅读页广告链路与接口逆向参考）
