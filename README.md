# Clash Verge Rev 分流规则

适用于 Windows 上 Mihomo 内核的Clash Verge。

## 使用

1. 导入并选中订阅，将 [merged rules.yaml](merged%20rules.yaml) 的内容粘贴到「订阅 → 全局扩展覆写配置」并保存。
2. 切到「规则」模式，在「代理」页手动选出口。`Proxies` 可选订阅节点、地区组（`HK`、`JP`、`SG`、`US`、`TW`、`Others`）或 `DIRECT`。

## 分流

| 流量 | 出口 |
| --- | --- |
| 局域网、指定的国内及微软客户端 | `DIRECT` |
| ChatGPT、Claude、Gemini 域名及指定 AI 客户端 | `AI` |
| Steam 客户端和服务域名 | `Steam`，指定下载域名优先直连 |
| Git、GitHub 及指定海外站点 | `Proxies` |
| Google、Microsoft、Apple、PayPal、Cloudflare 域名 | 对应应用组 |
| 中国大陆域名和已知目标 IP | 未命中前序规则时直连 |
| 其余流量 | `Final`，可选 `Proxies` 或 `DIRECT` |