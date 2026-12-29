---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 19 条内容中筛选出 2 条重要资讯。

---

**财经新闻**
1. [美国国防部将长鑫存储移出“中国军事企业”名单](#item-finance-news-1) ⭐️ 7.0/10

**科技新闻**
1. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-1) ⭐️ 8.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国国防部将长鑫存储移出“中国军事企业”名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部决定将中国存储芯片制造商长鑫存储（CXMT）从 1260H 条款规定的“中国军事企业”名单中移除，相关通知将于 12 月 29 日刊登在《联邦公报》；该名单上一次公布是在 6 月 10 日。国防部称此举是为遵循美国哥伦比亚特区联邦巡回上诉法院 8 月 18 日在禾赛科技诉国防部一案中的判决，并指出这不妨碍其以其他或补充理由将长鑫存储重新列入名单。

telegram · zaihuapd · 12月29日 09:50

**「背景」** 1260H 名单由美国国防部依据《国防授权法》第 1260H 条每年在《联邦公报》公布，被列入的企业可能面临联邦合同和联邦资金方面的限制。此次移出是国防部为遵循哥伦比亚特区联邦巡回上诉法院 8 月 18 日在禾赛科技诉国防部一案中的判决而作出的。

**「影响」** 此次移出仅涉及国防部的 1260H 名单，不改变商务部管理的出口管制；该名单被用于国防部拨款规则，美国国家科学基金会也计划采用，因此长鑫存储及其相关供应商在联邦拨款和采购方面的限制可能随之调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://law.justia.com/cases/federal/appellate-courts/cadc/25-5256/25-5256-2026-08-18.html">Hesai Technology Co., Ltd v. DOD, 25-5256 (D.C. Cir. 2026)</a></li>
<li><a href="https://casrai.org/news/pentagon-removes-cxmt-1260h-list-2026">Pentagon Drops CXMT From 1260 H Military List — CASRAI</a></li>

</ul>
</details>

**标签**: `#US-China tech policy`, `#semiconductor industry`, `#defense regulation`, `#CXMT`, `#Federal Register`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具被曝出一个严重漏洞：当 nginx 在未先检查文件是否存在的情况下将请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。公告将 1.2.0 至 1.2.31 列为受影响版本，评分为 9.8，目前尚无修复版本，概念验证代码已公开。研究人员在实验室中复现了该问题，并指出三种配置可阻止攻击；目前没有确认的攻击事件，也没有 CVE 编号，该问题以 GHSA-qpc4-4j9q-wc9g 跟踪。建议限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查账户与 SNMP 字符串。

telegram · zaihuapd · 12月28日 21:57

**「背景」** Cacti 是基于 PHP 的网络监控与图形化工具，通常部署在 nginx 与 PHP-FPM 组合的 Web 环境中。当 nginx 把请求路径直接交给 PHP-FPM 而不校验对应文件是否存在时，PHP-FPM 可能按路径信息解析并执行其他脚本，这类配置问题在历史上曾导致多个 PHP 应用出现未授权访问漏洞。

**「影响」** 使用受影响版本且 nginx 未做文件存在检查的 Cacti 部署，可能被未授权者直接创建管理员账户，从而获得对监控系统的完全控制。

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---