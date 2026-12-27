# SEAL — Secure Encrypted Anti-Leak

FlClash（Concord 内核）订阅覆写脚本，单文件、不分平台。

基于 [AIsouler/MyClash](https://github.com/AIsouler/MyClash) 的
[concordScript.js](https://raw.githubusercontent.com/AIsouler/MyClash/main/Script/concordScript.js)
优化，结构、开关、smart 参数与规则集保持上游原样，仅做以下有意偏离：

## 改动清单

- **关局域网开放代理**：`allow-lan=false`，`bind-address` 绑 `127.0.0.1`（上游为局域网开放无认证代理）。
- **DNS 全加密并锁定**：国内 / 国外 / default / proxy-server 均只留 DoH/DoT，无明文 DNS；`dns.listen=''`、`append-system=false` 显式写死。
- **私有 DNS 只留加密、不混公共**：订阅自带私有 DNS 仅保留加密条目，节点域名解析只用私有 DNS（防公共 DNS 的 NXDOMAIN 并发抢答），节点域名 policy 全覆盖。
- **异常节点容错**：坏条目（null / 非对象 / 无名）过滤，同名节点加后缀保留，与策略组撞名加前缀，`proxy-providers` 型订阅明确报错不支持。
- **规则顺序**：AI 规则前置于 Google 之前；补全量 `cn` 规则集直连，`google.cn` / `googleapis.cn` 例外走 Google 组；所有 IP 类规则加 `no-resolve`。
- **FCM 默认走代理**：推送组 `default-selected` 为「默认代理」，直连仍可手动切回。
- **单文件不分平台**：手机与电脑同一份脚本，不做省电分档（log info、进程匹配 strict、NTP 保持上游）。
- MATCH 后 `NETWORK,UDP,REJECT` 兜底保留：不支持 UDP 的节点上语音 / 游戏 UDP 会被拒，换防流量直连泄漏真实 IP。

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

## 说明

- 本脚本仅覆写机场订阅并读取 `config.proxies`，不支持 `proxy-providers` 型订阅。
- 已通过本地 mock 订阅验证（正常样本与异常样本），**尚未真机验证**，使用后果自负。
- 上游 MyClash 采用 MIT 许可（Copyright (c) 2026 AIsouler），本仓库沿用 MIT，脚本头保留上游署名与出处。
