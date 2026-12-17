# Shadowrocket 最简配置

国内网站直连，其余默认走多协议自动容灾策略组（也可随时切回当前选中的单节点）。不含节点信息，节点用你自己的订阅或本地配置。

## 使用

1. Shadowrocket →「配置」→ 右上角 `+` → 粘贴下面的地址 → 下载：
   ```
   https://raw.githubusercontent.com/Bergpss/shadowrocket-config/main/berg.conf
   ```
   下载失败的话先连上任意节点，把全局路由切到「代理」再下载。
2. 点下载好的 `berg.conf` →「使用配置」。
3. 首页「全局路由」选「配置」。
4. 以后更新：「配置」里点 `berg.conf` →「更新」。

## 多协议自动容灾（`[Proxy Group]`）

配置内置两个策略组，**不写入任何节点地址、端口或凭据**，全部通过备注标签动态匹配你的本地节点：

- **`代理出口`（`select`）**：默认选中 `自动容灾`；临时想强制走首页选中的单个节点，切换为 `PROXY` 即可。
- **`自动容灾`（`fallback`）**：每 60 秒用 Cloudflare `generate_204`（超时 4 秒）检测连通性，严格按 Shadowrocket 首页的**节点排列顺序**优先使用排在最前面的可用节点，故障时顺延到下一个，恢复后自动切回。
  - 匹配规则（不区分大小写）：自动匹配备注含 `Hy2`、`Hysteria`、`VLESS`、`Reality` 的节点，并**自动排除常见非美国家/地区关键词**（如港、日、新、韩、台、英、德等）；备注中显式带 `[Auto]` 的节点会无条件纳入。
  - 调整优先级：在 Shadowrocket 首页把主用节点拖到最上方，备用协议节点排在后面；如需加入其他机房的兜底节点，在其备注里加上 `[Auto]` 并排在最后即可。

## 规则

八条：

| 规则 | 走向 |
|---|---|
| Tailscale 内网（`100.64.0.0/10`）、打洞与中继（`login.tailscale.com` 走代理） | 直连 |
| 局域网、广告拦截（按域名清单） | 直连 / 拦截 |
| 常用国内网站（ACL4SSR 域名清单） | 直连 |
| 苹果海外下载站 `secure-appldnld.apple.com` | `代理出口`（默认自动容灾） |
| 苹果服务（按域名清单） | 直连 |
| 国内域名总清单（blackmatrix7 ChinaMax，11 万条） | 直连 |
| 其他国内 IP | 直连 |
| 其余全部 | `代理出口`（默认自动容灾） |

用 Claude、ChatGPT、Gemini 等 AI 服务的话，节点要选美国等支持的地区。

DNS 用阿里 `223.5.5.5` 和腾讯 `119.29.29.29` 的加密查询（DoH）。常用国内网站按域名直连，不依赖 DNS 解析出的 IP，避免被绕到海外节点。

国内域名分两层：ACL4SSR 那张只有 726 行、偏手工维护，新域名跟不上；下面再用 blackmatrix7 的 ChinaMax 域名集兜住 11 万条。少了这一层，豆包、DeepSeek、建行官网这类没被 ACL4SSR 收录的国内站会一路掉到「其余全部」走代理。

域名清单都来自 [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) 和 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)，由作者持续更新。
