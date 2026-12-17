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

模块内自带地区自动组（香港自动/台湾自动/日本自动/美国自动/新加坡自动，url-test 自动选最低延迟，tolerance=50 避免出口 IP 频繁变）和 AI自动组，节点按名字正则自动归组。注意：模块重定义主配置同名分组会被 Shadowrocket 忽略，所以这里用新分组名。

## 规则概览

- **Meta 独立成块，全部走香港**：Meta AI、Muse（含 metaaivm.com）、Llama、Facebook、Instagram、Threads、WhatsApp、Messenger、meta.com、Oculus、Workplace 等，外加 Facebook 规则集兜底（CDN、短链、IP 段）。
- **Bybit 走台湾，YouTube、Spotify、GitHub、Cloudflare 走香港（香港全挂时自动兜底美国），Cursor 在 AI 规则集内走 AI 组**。
- **Google 账号层走美国**：accounts / myaccount / policies / Play / pay / payments / wallet / Google One / Gemini / AI Studio 钉到美国自动，与美区 Play 和付款资料对齐，减少账号关联地区漂移；YouTube、Gmail 等日常流量维持原分流。
- **苹果**：大陆官网直连，国际官网和商城走代理。
- **税务和银行域名**不进代理、不用 Fake IP，网银不受干扰。
- **Cloudflare Tunnel** 域名和边缘 IP 直连，cloudflared 不进 TUN。
- **AI自动组只允许日本/台湾/新加坡/美国（按延迟排，美国最后）**（url-test 自动选延迟最低地区）：Claude、OpenAI、Gemini 都支持这四地，香港不在支持名单；模块内 AI 规则集直接指向 AI自动组。
- 其余流量（微软等）不在模块里管，交给主配置（如 lazy_group）自己的分流。

## 更新

模块带 `update-url`，在 Shadowrocket「配置 → 模块」里点「更新模块」即可拉到最新版，不用重新导入。

## 更新日志

- **2026-12-17**：Google 账号层（accounts/myaccount/policies/Play/pay/payments/wallet/One/Gemini/AI Studio）钉到美国自动。
- **2026-12-16**：YouTube 钉到香港兜底。
- **2026-12-16**：香港规则改走香港兜底组（fallback：香港自动优先，全挂切美国自动）。
- **2026-12-16**：GitHub、Cloudflare 钉到香港自动。
- **2026-12-16**：模块重定义同名分组被忽略，改用香港自动/AI自动等新分组名，tolerance 与 AI 限制才真正生效。
- **2026-12-16**：删除 Cursor 单独走日本的手写规则（已在 AI 规则集内）；Spotify 改走香港；新加坡加入 AI 组选项。
- **2026-12-16**：地区组 tolerance 改为 50 避免出口 IP 频繁变；AI 组限制为日本/美国/台湾（url-test 自动选延迟最低地区）。
- **2026-12-16**：移除整服务规则集块（AI / YouTube / Spotify / GitHub / Netflix / Disney / HBO / 游戏 / 微软直连），这些回到主配置分流，模块只保留手写规则。
- **2026-12-16**：首个分享版。Meta 规则独立成块并补齐 threads.com / threads.net、llama.com、mapillary.com、react.dev、metaaivm.com。
