# CXY 自定义规则（分享版）

个人 Shadowrocket 分流规则模块，配合 lazy_group 类配置使用。规则按服务分组，Meta 相关域名独立成块，方便查看和维护。

## 安装

在 Shadowrocket 里进入「配置 → 模块」，点右上角「+」，粘贴下面的链接导入，然后启用模块：

```
https://raw.githubusercontent.com/Zero-Hub/shadowrocket-rules/main/CXY.sgmodule
```

一键安装链接（在装有 Shadowrocket 的设备上点开）：

```
shadowrocket://install?module=https://raw.githubusercontent.com/Zero-Hub/shadowrocket-rules/main/CXY.sgmodule
```

## 前提：策略组

模块里的规则引用了以下策略组，你的配置里需要有同名分组（lazy_group 配置自带）：

- `香港节点`、`台湾节点`、`日本节点`

如果你的分组名字不一样，把模块里对应的名字改成你的即可，或者在配置里新建同名分组指向你想用的节点。

## 规则概览

- **Meta 独立成块，全部走香港**：Meta AI、Muse（含 metaaivm.com）、Llama、Facebook、Instagram、Threads、WhatsApp、Messenger、meta.com、Oculus、Workplace 等，外加 Facebook 规则集兜底（CDN、短链、IP 段）。
- **Bybit 走台湾，Cursor 走日本**。
- **苹果**：大陆官网直连，国际官网和商城走代理。
- **税务和银行域名**不进代理、不用 Fake IP，网银不受干扰。
- **Cloudflare Tunnel** 域名和边缘 IP 直连，cloudflared 不进 TUN。
- 其余流量（AI、YouTube、微软等）不在模块里管，交给主配置（如 lazy_group）自己的分流。

## 更新

模块带 `update-url`，在 Shadowrocket「配置 → 模块」里点「更新模块」即可拉到最新版，不用重新导入。

## 更新日志

- **2026-12-16**：移除整服务规则集块（AI / YouTube / Spotify / GitHub / Netflix / Disney / HBO / 游戏 / 微软直连），这些回到主配置分流，模块只保留手写规则。
- **2026-12-16**：首个分享版。Meta 规则独立成块并补齐 threads.com / threads.net、llama.com、mapillary.com、react.dev、metaaivm.com。
