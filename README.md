# Network-Rules

Rules and Scripts For Surge 、 QuantumultX 、Clash、Loon、Stash.

## 国内直连与 Notion 试用

- `CNDirect` 只收录明确的国内服务入口，例如 Canva 可画中国版和中国区 Azure。Stash 继续使用原有 `microsoft@cn`，不重复加入微软规则。DNS、拦截和最终兜底策略不变。
- `NotionDirectTrial` 默认关闭。先复制配置并将本仓库的规则链接从 `/main/` 指向同一个测试分支；试用时，Surge 或 Quantumult X 启用对应的注释行，Clash Premium 或 Stash 同时启用该规则及同名提供器配置。遇到异常，关闭此条规则并恢复原策略。旧版 Quantumult X `Filter/` 与 Stash 示例未启用的 `outside` 不属于本次变更。
- 公用存储、托管和 CDN（Amazon S3、CloudFront、Vercel、Akamai）不再通过通用清单强制走某一路；保留服务专用规则，其他请求按现有 GeoIP 或最终策略走。Docker 下载、登录和拉取镜像不视为同一路径。
- 发布前建议在两种大陆线路上同时检查客户端命中规则和实际操作：可画登录和打开设计、Notion 登录/编辑/附件/桌面更新、Docker 下载和镜像拉取，并复查各客户端的正常代理与兜底行为。Notion 的 [官方域名清单](https://www.notion.com/help/allowlist-ip) 不代表大陆线路可达。

## Mirror

- [https://fastly.jsdelivr.net](https://fastly.jsdelivr.net/gh/funnyzak/network-rules@main/)
- [https://raw.githubusercontent.com](https://raw.githubusercontent.com/funnyzak/network-rules/main/)

---

## Reference

- [sgmodule](https://github.com/Maasea/sgmodule)
- [yichengchen/clashX](https://github.com/yichengchen/clashX)
- [Clash-Wiki](https://github.com/Dreamacro/clash/wiki)
- [SS-Rule-Snippet](https://github.com/Hackl0us/SS-Rule-Snippet)
- [Clash-Pro](https://github.com/Semporia/ClashX-Pro)
- [NoByDay](https://github.com/NobyDa/Script)
- [chavyleung](https://github.com/chavyleung/scripts)
- [lhie1](https://github.com/lhie1/Rules/tree/master)
- [SS Rule Snippet](https://github.com/Hackl0us/SS-Rule-Snippet)
- [GeQ1an](https://github.com/GeQ1an/Rules/tree/master)
- [surgio](https://github.com/geekdada/surgio)
- [Stash-Wiki](https://stash.wiki/)
- [DivineEngine](https://github.com/DivineEngine/Profiles/tree/master)
- [Quantumult-X](https://github.com/crossutility/Quantumult-X)
- [Quantumult-X Book](https://www.notion.so/Quantumult-X-1d32ddc6e61c4892ad2ec5ea47f00917#47a119aee35f496082cb3d11b6e34275)
- [Peng-YM/QuanX](https://github.com/Peng-YM/QuanX)
- [TikTok-Unlock](https://github.com/Semporia/TikTok-Unlock)
- [Qure](https://github.com/Koolson/Qure)
- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)
- [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)
- [os_rule_scrip](https://github.com/blackmatrix7/ios_rule_script)
- [AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)
- [anthropic-claude-surge-rules-set](https://github.com/xiaolai/anthropic-claude-surge-rules-set)
