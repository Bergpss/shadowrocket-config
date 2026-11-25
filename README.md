# Shadowrocket 最简配置

国内网站直连，其余走你当前选中的节点。不含广告拦截，也不含节点，节点用你自己的订阅。

## 使用

1. Shadowrocket →「配置」→ 右上角 `+` → 粘贴下面的地址 → 下载：
   ```
   https://raw.githubusercontent.com/Bergpss/shadowrocket-config/main/berg.conf
   ```
   下载失败的话先连上任意节点，把全局路由切到「代理」再下载。
2. 点下载好的 `berg.conf` →「使用配置」。
3. 首页「全局路由」选「配置」。
4. 以后更新：「配置」里点 `berg.conf` →「更新」。

## 规则

七条：

| 规则 | 走向 |
|---|---|
| 局域网、广告拦截（按域名清单） | 直连 / 拦截 |
| 常用国内网站（ACL4SSR 域名清单） | 直连 |
| 苹果海外下载站 `secure-appldnld.apple.com` | 当前选中的节点 |
| 苹果服务（按域名清单） | 直连 |
| 国内域名总清单（blackmatrix7 ChinaMax，11 万条） | 直连 |
| 其他国内 IP | 直连 |
| 其余全部 | 当前选中的节点 |

用 Claude、ChatGPT、Gemini 等 AI 服务的话，节点要选美国等支持的地区。

DNS 用阿里 `223.5.5.5` 和腾讯 `119.29.29.29` 的加密查询（DoH）。常用国内网站按域名直连，不依赖 DNS 解析出的 IP，避免被绕到海外节点。

国内域名分两层：ACL4SSR 那张只有 726 行、偏手工维护，新域名跟不上；下面再用 blackmatrix7 的 ChinaMax 域名集兜住 11 万条。少了这一层，豆包、DeepSeek、建行官网这类没被 ACL4SSR 收录的国内站会一路掉到「其余全部」走代理。

域名清单都来自 [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) 和 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)，由作者持续更新。
