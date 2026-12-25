---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 21 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [谷歌称 Debian anacron 软件包被植入后门](#item-tech-news-1) ⭐️ 9.0/10
2. [ZeroTier 披露未授权访问，建议重建网络](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌称 Debian anacron 软件包被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队称，在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行特定的 4 KB 载荷。团队称后门自 2025 年 12 月起存在，藏在一项错误修复代码中。载荷内容未知，推测用于加载更多代码。团队已在本地验证后门可用，并于 12 月 23 日通报 Debian。

telegram · zaihuapd · 12月25日 12:40

**「背景」** anacron 是 Linux 上用于定期执行任务的工具，常与 cron 配合，在系统未持续运行时补跑错过的任务。Debian 软件包由维护者上传并经仓库分发，因此一旦软件包源码或构建环节被篡改，影响会随更新扩散到大量系统。

**「影响」** 使用受影响版本 anacron 的 Debian 系统可能被植入后门，攻击者可获得 root 权限执行代码，因此相关用户应尽快核查版本并关注 Debian 的修复与公告。

**标签**: `#supply-chain-security`, `#debian`, `#backdoor`, `#linux`, `#vulnerability-disclosure`

---

<a id="item-tech-news-2"></a>
### [ZeroTier 披露未授权访问，建议重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 表示，公司于 2026 年 12 月 21 日发现系统遭到未授权访问，初步认定访问发生在 12 月 18 日至 22 日之间，涉及内部网络、数据库和有限的账单数据，代码仓库也可能受到影响。公司称攻击者可能接触过托管控制器密钥，这类密钥可用于篡改用户网络配置，但目前无法确认密钥是否被访问，也没有证据显示已经发生篡改。ZeroTier 建议用户新建网络并迁移设备、重置多因素认证，并留意账户异常。

telegram · zaihuapd · 12月25日 12:13

**「背景」** ZeroTier 提供虚拟组网服务，其托管控制器负责管理用户网络的成员与配置，控制器密钥一旦泄露，攻击者理论上可以修改网络设置。因此，即使尚未确认密钥被访问，厂商仍会建议用户重建网络以降低风险。

**「影响」** 使用 ZeroTier 托管控制器的用户需要按建议新建网络、迁移设备并重置多因素认证，以防范可能存在的配置篡改风险。

**标签**: `#security`, `#networking`, `#incident-response`, `#ZeroTier`, `#open-source`

---