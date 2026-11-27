# Clash Verge Rev / Mihomo 分流规则

一套面向 Windows 的全局分流配置。局域网和指定的常用客户端直连，AI、Steam、Google 等服务可各自选择出口。游戏可以按进程指定出口，也可以只对该进程访问的特定主机设置代理例外。

## 适用范围

- **客户端**使用 Clash Verge Rev 和 Mihomo 内核，配置中的进程名以 Windows 可执行文件为准。
- **订阅**使用顶层 `proxies` 列表提供节点。仅通过 `proxy-providers` 提供节点的订阅需要调整代理组的节点引入方式。[Mihomo 节点引入文档](https://wiki.metacubex.one/config/proxy-groups/#include-all-proxies)
- **覆写范围**包括 `find-process-mode`、`proxy-groups` 和 `rules`。全局扩展会整体替换订阅的代理组和规则列表，各订阅提供自己的代理节点。[Clash Verge Rev 扩展配置文档](https://www.clashverge.dev/guide/extend.html)

## 快速开始

1. 在 Clash Verge Rev 中导入并选中自己的 Clash 或 Mihomo 订阅。
2. 在「订阅」页打开「全局扩展覆写配置」，粘贴 [merged rules.yaml](merged%20rules.yaml) 的完整内容并保存。
3. 将运行模式设为「规则」。在「代理」页给 `Proxies` 选择常用节点，再按需调整 `AI`、`Steam` 和 `Final` 的出口。
4. 发起连接，在「连接」页核对命中的规则和实际链路。游戏流量可通过 TUN 交给 Mihomo。[Mihomo TUN 文档](https://wiki.metacubex.one/config/inbound/tun/)

## 代理组与分流顺序

所有代理组均为手动选择。多个应用组选择 `Proxies` 时会共用它的出口，每个应用组也可以单独选择地区组或 `DIRECT`。

| 代理组 | 用途 |
| --- | --- |
| `Proxies` | 共用出口，可直接选择订阅节点、地区组或 `DIRECT` |
| `HK`、`JP`、`SG`、`US`、`TW` | 按节点名称归类，对应香港、日本、新加坡、美国和台湾 |
| `Others` | 收录未匹配上述地区的节点，并过滤指定的订阅状态提示 |
| `AI`、`Steam` | 分别控制 AI 服务和 Steam 客户端及服务的出口 |
| `Google`、`Microsoft`、`Apple`、`Paypal` | 分别控制各自服务域名的出口 |
| `Final` | 处理未命中前述规则的连接，可选 `Proxies` 或 `DIRECT` |

Mihomo 按列表从上到下匹配。把精确例外放在范围更广的规则之前，才能优先命中。[Mihomo 路由规则文档](https://wiki.metacubex.one/config/rules/#优先级)

1. **本地网络**。回环、局域网域名和常用私网网段直连。
2. **游戏规则**。先匹配进程与目标主机的组合，再匹配游戏进程的一般出口。
3. **应用进程**。QQ、微信、腾讯会议、OneDrive、Office 等已列出的进程直连。ChatGPT、Antigravity 和原生 Claude Code 使用 `AI`，Steam 客户端使用 `Steam`。
4. **服务域名**。ChatGPT、Claude、Gemini 和 Steam 的域名先匹配，随后匹配 PayPal、Apple、Microsoft 和 Google。Gemini 的专用规则先于 Google 的通用分类。
5. **国内直连与兜底**。命中中国大陆域名或 IP 分类的连接直连，其中 IP 规则使用已有的目标地址。其余连接由 `Final` 决定出口。

## 自定义游戏和进程规则

启动应用并触发联网，在「连接」页找到对应记录，确认实际发起连接的进程和目标主机。`find-process-mode: strict` 表示按需查找进程。`PROCESS-NAME` 使用带 `.exe` 的文件名，同名程序可用 `PROCESS-PATH` 按完整路径区分。[Mihomo 进程配置](https://wiki.metacubex.one/config/general/#进程匹配模式)

若要为游戏进程指定常规出口，在 `rules` 的「游戏进程」段添加一条进程规则。下面的示例将 `Game.exe` 的连接交给 `JP` 组选节点。

```yaml
  - PROCESS-NAME,Game.exe,JP
```

若只需代理游戏访问的某个域名，将 `AND` 例外写在该游戏的进程规则上方。仓库中的以下规则把游戏访问 `thumb.modcdn.io` 的连接交给 `Steam`，该游戏的其余连接走直连。

```yaml
  - AND,((PROCESS-NAME,FSD-Win64-Shipping.exe),(DOMAIN,thumb.modcdn.io)),Steam
  - PROCESS-NAME,FSD-Win64-Shipping.exe,DIRECT
```

将连接页显示的主机拆成域名与端口。`DOMAIN` 填域名部分，需要同时限定端口时，在 `AND` 中加入 `(DST-PORT,443)` 这类条件。[Mihomo 逻辑规则文档](https://wiki.metacubex.one/config/rules/#and-or-not)

## 验证分流

- **核对规则与出口**。修改后发起新连接，分别检查「规则」和「链路」。命中代理组后，实际出口取决于该组当前的选择。
- **检查地区组**。地区组为空时，核对订阅节点名称是否包含该组匹配的地区信息，并在需要时调整 `filter`。[Mihomo 代理组过滤文档](https://wiki.metacubex.one/config/proxy-groups/#filter)
- **检查 UDP**。游戏的 UDP 连接使用代理时，所选节点需要支持 UDP。[Mihomo 匹配优先级](https://wiki.metacubex.one/config/rules/#优先级)
