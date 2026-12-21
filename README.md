# 代理分流规则

包含适用于 Windows 上 Mihomo 内核 Clash Verge Rev 与 iOS / macOS 上 Shadowrocket 的自用分流配置。

## Clash Verge Rev（Mihomo）

适用于 Windows 上 Mihomo 内核的 Clash Verge Rev，配置文件为 [merged rules.yaml](merged%20rules.yaml)。

### 使用

1. 导入并选中订阅，将 [merged rules.yaml](merged%20rules.yaml) 的内容粘贴到「订阅 → 全局扩展覆写配置」并保存。
2. 切到「规则」模式，在「代理」页手动选出口。`Proxies` 可选订阅节点、地区组（`HK`、`JP`、`SG`、`US`、`TW`、`Others`）或 `DIRECT`。

### 分流

| 流量 | 出口 |
| --- | --- |
| 局域网、Tailscale、指定的国内及微软客户端 | `DIRECT` |
| ChatGPT、Claude、Gemini 域名及指定 AI 客户端 | `AI` |
| Steam 客户端和服务域名 | `Steam`，指定下载域名优先直连 |
| Git、GitHub 及指定海外站点 | `Proxies` |
| Google、Microsoft、Apple、PayPal、Cloudflare 域名 | 对应应用组 |
| 中国大陆域名和已知目标 IP | 未命中前序规则时直连 |
| 其余流量 | `Final`，可选 `Proxies` 或 `DIRECT` |

## Shadowrocket

适用于 iOS / macOS 上的 Shadowrocket（不含广告拦截），配置文件为 [shadowrocket.conf](shadowrocket.conf)。采用「自定义前置规则 + 远程 `DOMAIN-SET` / `RULE-SET`（`Loyalsoldier/surge-rules` 与 `ACL4SSR`，经 jsDelivr CDN 加载）」架构。

### 使用

1. 在首页通过订阅导入节点，在「配置」页点右上角 `➕` 导入远程配置链接（或导入本地 [shadowrocket.conf](shadowrocket.conf)）并点击「使用配置」。
2. 首页全局路由切到「配置」模式；直接点击首页节点即可切换所有代理流量的出口。兜底分组 `Final` 支持双模式：推荐设为 `PROXY`（白名单模式，减少未收录域名/CDN 漏网），也可设为 `DIRECT`（黑名单模式）。可切换分组 `alternative` 默认 `DIRECT`，特殊情况可临时切到 `PROXY`。
3. 后续更新规则并推送到 GitHub 后，在 Shadowrocket「配置」页更新该配置即可拉取最新版本。
4. 如需使用 Tailscale，在 Shadowrocket 设置中开启内置 Tailscale 并登录，无需同时开启独立 Tailscale 客户端。

### 分流

| 流量 | 出口 |
| --- | --- |
| 回环、局域网地址及 `private.txt` 规则集 | `DIRECT` |
| Tailscale | 控制面直连，内网设备（`ts.net`、`100.64.0.0/10`、`fd7a:115c:a1e0::/48`）走内置 `TAILSCALE` 隧道 |
| Apple Intelligence / Siri / TestFlight / Apple News、Copilot、`pages.dev` / `workers.dev` | `PROXY`（首页当前节点） |
| OneDrive | `DIRECT`（`ACL4SSR` `OneDrive.list`） |
| Steam | 下载 CDN 与 `SteamCN.list` 直连；商店、社区、全部图片及 `Steam.list`（含 `steamusercontent.com`）走 `PROXY` |
| 主流海外 AI、Google / YouTube、Twitter / X、Discord、Telegram、海外流媒体 | `PROXY`（经 `ACL4SSR` 规则集及必要内联规则） |
| Apple、Cloudflare（主域名与验证域名）、Microsoft、PayPal | `alternative`，默认 `DIRECT`，特殊情况可临时切 `PROXY` |
| 国内全量域名规则集（10 万+ 条）与腾讯直连 IP / ASN | `DIRECT`（`Loyalsoldier` `direct.txt`） |
| 海外全量域名规则集与 GFW 列表 | `PROXY`（`Loyalsoldier` `proxy.txt` / `gfw.txt`） |
| 中国大陆域名（`.cn`）与 IP（`GEOIP,CN`） | 未命中前序规则时直连 |
| 其余流量 | `Final`，支持 `PROXY`（推荐白名单）或 `DIRECT`（黑名单） |
