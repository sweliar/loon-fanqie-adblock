# 番茄小说 / 红果短剧 Loon 去广告插件（`.lpx`）

基于 [`abclq/home-dns-adblock`](https://github.com/abclq/home-dns-adblock) 与 [`liidolidol/fanqie-hongguo-adblock`](https://github.com/liidolidol/fanqie-hongguo-adblock) 精华整理的 **iOS Loon 原生插件**，支持 MITM 重写 + 精确域名拦截 + 白名单正片保护。

## 订阅地址

### 1. Loon 插件（`.lpx`，推荐）

- **GitHub Raw 直链**：
  ```text
  https://raw.githubusercontent.com/sweliar/loon-fanqie-adblock/main/FanqieNovel_AdBlock.lpx
  ```
- **国内直连加速（jsDelivr Fastly）**：
  ```text
  https://fastly.jsdelivr.net/gh/sweliar/loon-fanqie-adblock@main/FanqieNovel_AdBlock.lpx
  ```
- **Safari 一键导入 Loon**：
  [点击导入到 Loon](loon://import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Fsweliar%2Floon-fanqie-adblock%2Fmain%2FFanqieNovel_AdBlock.lpx)

### 2. 纯分流规则集（`.list`，可选）

> 适用于 Loon → 配置 → 分流规则 → 远程规则（策略选择 `REJECT`）。

- **GitHub Raw**：
  ```text
  https://raw.githubusercontent.com/sweliar/loon-fanqie-adblock/main/FanqieNovel_AdBlock.list
  ```
- **jsDelivr Fastly**：
  ```text
  https://fastly.jsdelivr.net/gh/sweliar/loon-fanqie-adblock@main/FanqieNovel_AdBlock.list
  ```

## 文件说明

| 文件 | 用途 |
|---|---|
| `FanqieNovel_AdBlock.lpx` | **Loon 插件（推荐）**：含 102 条拦截规则、12 条白名单保护、12 条 MITM 重写规则与 15 个纯广告解密域 |
| `FanqieNovel_AdBlock.list` | **Loon 远程分流规则集**：纯 102 条域名规则（策略绑定 `REJECT`） |

## 安装与生效步骤

1. 确认已在 Loon 中开启 **MITM 总开关**、**重写（Rewrite）总开关**，并已安装且信任 Loon CA 证书。
2. 打开 Loon → 底部 **配置** → **插件** → 右上角 **+** → 粘贴上方 `.lpx` 链接并开启插件。
3. **划掉番茄小说后台并清理一次 App 缓存**，重新打开即可生效。

## 核心特点

- **阻断字节 HTTPDNS**：拦截 `httpdns.bytedance.com` 与 `httpdns.volces.com`，防止绕过域名分流直连广告 IP。
- **双层去广告**：MITM `[Rewrite]` 优先返回 `reject-img`（1×1 透明图）与 `reject-dict`（空 JSON），消除阅读页裂图与报错重试；`[Rule]` 兜底阻断 QUIC/未解密广告连接。
- **白名单保护正片**：精确拦截 `-reading-ad.qznovelvod.com` 与 `-ad-sign.byteimg.com`，同时在插件底部放行 `qznovelvod.com`、`fqnovelpic.com`、`fqnovelstatic.com`、`fqnovel.com`、`p*-novel-sign.byteimg.com`、`is.snssdk.com`、`gecko.snssdk.com`，防止其他通用广告规则误伤正片、封面或风控接口。
- **零误伤**：已剔除 `DEST-PORT,53`、`DOMAIN-KEYWORD,ads/zijieapi/gecko`、`bytedance.com`、`doh.pub`、`dns.alidns.com` 等高风险规则。

> 提示：如需通过看激励视频领取听书时长或免广告时长，可临时在 Loon 插件列表关闭本插件，领完后再开启。
