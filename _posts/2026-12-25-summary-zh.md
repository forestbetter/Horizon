---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 20 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [谷歌称 Debian anacron 软件包被植入后门](#item-tech-news-1) ⭐️ 9.0/10
2. [ZeroTier 披露未授权访问并建议重建网络](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌称 Debian anacron 软件包被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队称，在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行特定的 4 KB 载荷。团队表示，后门自 2025 年 12 月起存在，藏在一项错误修复代码中，载荷内容未知，推测用于加载更多代码。团队已在本地验证后门可用，并于 12 月 23 日通报 Debian。上述说法来自谷歌安全团队，所提供内容中未见独立佐证。

telegram · zaihuapd · 12月25日 12:40

**「背景」** anacron 是 Linux 系统中用于定期执行任务的工具，通常以 root 权限运行，因此其软件包一旦被篡改，影响范围可能覆盖依赖它的 Debian 及衍生发行版。此次事件属于软件供应链后门：恶意代码被隐藏在看似正常的错误修复中，并随软件包版本分发。

**「影响」** 运行 anacron 2.3-46 至 2.3-53 的 Debian 系统可能被攻击者以 root 权限执行与特定 SHA-256 哈希匹配的 4 KB 载荷，因此这些版本的用户应尽快核查并升级。

<details><summary>参考链接</summary>
<ul>
<li>Google Security uncovers year-long root backdoor in upstream Debian anacron | MLQ.ai</li>
<li>Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian</li>
<li>Google Security have reported on a backdoor in the anacron package in Debian, which would execute a file as root.</li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#debian`, `#linux`, `#backdoor`, `#root-privilege`

---

<a id="item-tech-news-2"></a>
### [ZeroTier 披露未授权访问并建议重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 表示，公司于 2026 年 12 月 21 日发现系统遭到未授权访问，初步认定访问发生在 12 月 18 日至 22 日之间，涉及内部网络、数据库和有限的账单数据，代码仓库也可能受到影响。公司称攻击者可能接触过托管控制器密钥，这类密钥可用于篡改用户网络配置，但目前无法确认密钥是否被访问，也没有证据显示已发生篡改。ZeroTier 建议用户新建网络并迁移设备、重置多因素认证，并留意账户异常。该消息来自 Telegram 转发，细节尚未得到独立核实。

telegram · zaihuapd · 12月25日 12:13

**「背景」** ZeroTier 是一种虚拟网络服务，其网络控制器负责决定哪些设备可以加入网络，并向设备分配地址和路由；ZeroTier Central 是官方托管的控制器，用户也可以自行托管控制器。此次事件中，ZeroTier 称攻击者可能接触过托管控制器密钥，因此建议用户新建网络并迁移设备。

**「影响」** 使用 ZeroTier 托管控制器的用户应按建议重建网络、迁移设备并重置多因素认证，以降低控制器密钥可能泄露带来的配置篡改风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://manual.mikrotik.com/docs/virtual-private-networks/zerotier-controller/">Self- hosted ZeroTier controller on a hAP ax³ | RouterOS Manual</a></li>

</ul>
</details>

**标签**: `#security`, `#ZeroTier`, `#incident-response`, `#networking`, `#open-source`

---