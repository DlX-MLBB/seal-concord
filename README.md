# SEAL — Secure Encrypted Anti-Leak

订阅覆写脚本，单文件、不分平台。仓库含两个版本：

- `seal-concord.js` — FlClash（Concord 内核）版；
- `seal-bettbox.js` — Bettbox（mihomo 内核）版，见文末「Bettbox 版」一节。

基于 [AIsouler/MyClash](https://github.com/AIsouler/MyClash) 的
[concordScript.js](https://raw.githubusercontent.com/AIsouler/MyClash/main/Script/concordScript.js)
优化，结构、开关、smart 参数与规则集保持上游原样，仅做以下有意偏离：

## 改动清单

- **关局域网开放代理**：`allow-lan=false`，`bind-address` 绑 `127.0.0.1`（上游为局域网开放无认证代理）。
- **DNS 全加密并锁定**：国内 / 国外 / default / proxy-server 等日常解析列表均只留 DoH/DoT；`dns.listen=''`、`append-system=false` 显式写死。
- **私有 DNS 优先加密、不混公共**：订阅自带私有 DNS 有加密条目时只保留加密条目，节点域名解析只用私有 DNS（防公共 DNS 的 NXDOMAIN 并发抢答），节点域名 policy 全覆盖；公共 DNS（114 / 8.8.8.8 / 1.1.1.1 等明文形态）永远剔除。
- **明文私有 DNS 自动兜底**（2026-12-31）：订阅无任何加密私有 DNS、但有明文私有 DNS 时，明文条目自动保留，但只写进 `proxy-server-nameserver-policy` 解析节点域名，日常解析仍全加密——机场只有明文私有 DNS 且节点域名是私有域名时也能连上。代价是节点域名查询走明文（路上可被看到查询的节点域名）；兜底生效时脚本打一条 `[SEAL]` 告警（FlClash 看仪表盘告警预览），有加密私有 DNS 或无私有 DNS 时不告警、行为不变。
- **异常节点容错**：坏条目（null / 非对象 / 无名）过滤，同名节点加后缀保留，与策略组撞名加前缀，`proxy-providers` 型订阅明确报错不支持。
- **规则顺序**：AI 规则前置于 Google 之前；补全量 `cn` 规则集直连，`google.cn` / `googleapis.cn` 例外走 Google 组；所有 IP 类规则加 `no-resolve`。
- **FCM 默认走代理**：推送组 `default-selected` 为「默认代理」，直连仍可手动切回。
- **单文件不分平台**：手机与电脑同一份脚本，不做省电分档（log info、进程匹配 strict、NTP 保持上游）。
- MATCH 后 `NETWORK,UDP,REJECT` 兜底保留：不支持 UDP 的节点上语音 / 游戏 UDP 会被拒，换防流量直连泄漏真实 IP。
- **畸形输入降级告警**：坏节点、fake-ip-filter 非字符串条目、非映射的 `proxy-providers`、引用不存在 rule-set 的规则一律忽略并打 `[SEAL]` 告警汇总，不拖死整份配置；订阅只有 `proxy-providers` 时仍明确报错不支持（思路借 [skullvek/Mihomo-RouteKit](https://github.com/skullvek/Mihomo-RouteKit)，自实现）。
- **fake-ip-filter 合并与补漏**：合并订阅自带 blacklist 条目并去重，whitelist / rule 模式语义相反不继承；内联补 APNs、VoWiFi（`+.3gppnetwork.org`）、STUN/TURN、连通性探测、反向解析等条目（借 [Chunlion/Clash_Rule-Set](https://github.com/Chunlion/Clash_Rule-Set)，MIT，逐条核对）。
- **关键域名防误杀**（借 [wchiway/mihomo-proxy](https://github.com/wchiway/mihomo-proxy)，MIT）：`connectivitycheck.gstatic.com` / `fonts.googleapis.com` 在 cn 直连之前走 Google 组；`cloudflareinsights.com` 前置直连防广告集误杀；腾讯游戏 / WeGame 窄后缀（`igame.qq.com`、`tgp.qq.com`、`wegame.com.cn`、`wegame.com`）直连且豁免 fake-ip；Turnstile（`challenges.cloudflare.com`）刻意不加规则、跟随主站路由保持 IP 一致。
- **ChatGPT Voice 正向路由**（借 [powerfullz/override-rules](https://github.com/powerfullz/override-rules)，MIT）：`turn.livekit.cloud` 走 AI 组；通用 UDP 3478 不整端口劫持，避免误伤 FaceTime / Teams / Tailscale，纯 IP 的 TURN 连接仍由 MATCH 与尾部 UDP 守卫兜底，节点须支持 UDP。
- **游戏下载直连开关**（借 [KuGouGo/Rules](https://github.com/KuGouGo/Rules)，MIT，只借 games-download 这一集）：脚本内开关 `游戏下载直连` 默认关，关时不生成该 provider / 规则；开启后游戏下载域名直连跑满宽带。注意开关在脚本内，按 URL 更新脚本会回退为默认关，要开启请改本地副本。

## 上游同步（2026-12-30，至上游 `3070d65`）

- **dialer-proxy 加固**（上游 `538f990` / `2c41cb8` / `684c48b`）：引用 trim、自引用与无效引用清理、未启用链式代理时删除自定义节点 `dialer-proxy`；自定义节点缺有效 name 按降级告警忽略，不抛错；节点与策略组重名仍加前缀。
- **低倍率正则收紧**（上游 `538f990` / `cc8ad22`）：x0 后仅空白 / 结尾才算低倍率（x01 不再误判），移除「下载」关键词；「实验性」保留。
- **Emby 进程规则**（上游 `3070d65`）：新增 8 个安卓包名 + 2 个 Windows exe 的 `PROCESS-NAME` 规则，排在 emby 规则集之前。
- **新增组**（上游 `26bd52c` 部分）：Cloudflare 与英国 / 法国 / 加拿大 / 澳大利亚 / 俄罗斯 / 印度 / 马来西亚 7 个地区组，默认关（脚本内开关开启后生成，地区组含智能选择）；Reddit / Line / PikPak / Crypto / PayPal / EHentai / Patreon 默认保持启用，不随上游改关。
- 未同步：上游纯重构 / 标签树压缩 / 开关改名、重名抛错、DNS 策略收拢整段搬入（与 SEAL 加固冲突或无行为收益）。

## 导入方法

FlClash 中以脚本覆写订阅，脚本直链：

```
https://raw.githubusercontent.com/DlX-MLBB/seal-concord/main/seal-concord.js
```

导入时注意：

- 「网络 → 覆写项」中 DNS、TUN 留空，不要开 FlClash 自带 DNS 覆写；
- 「追加系统 DNS」保持关闭；
- 「信任订阅入站」保持关闭；
- 导入后重启内核，查看仪表盘告警预览，确认 FCM 组选中的是「默认代理」。

## Bettbox 版（`seal-bettbox.js`）

Bettbox 覆写脚本直链：

```
https://raw.githubusercontent.com/DlX-MLBB/seal-concord/main/seal-bettbox.js
```

与 Concord 版同一套加固（DNS 全加密、私有 DNS 优先加密 + 明文私有自动兜底、降级告警、fake-ip 补漏、防误杀、UDP 守卫等全保留），差异仅为 Bettbox / mihomo 内核适配：

- **smart → url-test**：Bettbox 内核不支持 smart 组类型，智能选择组改为 url-test（interval / tolerance / lazy 参数保留，组名改为「自动选择」）；建议在客户端开启「智能接管」补位。
- **图形开关**：脚本内开关映射为 Bettbox 图形开关（分「策略组 / 其他设置」两区，默认值与 Concord 版一致）；按 URL 更新开关值保留，改名或删脚本重导入会丢失。
- **path-in-bundle**：bett-rules 规则集补内置路径，离线时可用客户端内置规则兜底。
- **x-node 保护**：节点库节点（带 `x-node` 标记）豁免过滤、字段原样保留，不会被脚本吞掉。
- `proxy-providers` 型订阅仍明确报错不支持（Bettbox 自定义脚本不展开 providers），可用节点库节点替代。

导入手动项（脚本值会被 Bettbox Patch 覆盖，必须在客户端设置里改）：

- 关闭 allow-lan；
- 开启 find-process-mode（Emby 进程规则依赖）；
- 开启「智能接管」。

Bettbox 版已通过本地 mock 验证，**尚未真机验证**。

## 说明

- 本脚本仅覆写机场订阅并读取 `config.proxies`，不支持 `proxy-providers` 型订阅。
- 已通过本地 mock 订阅验证（正常样本与异常样本），**尚未真机验证**，使用后果自负。
- 上游 MyClash 采用 MIT 许可（Copyright (c) 2026 AIsouler），本仓库沿用 MIT，脚本头保留上游署名与出处。
