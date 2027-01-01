---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 16 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [ReconX 发现逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-1) ⭐️ 8.0/10
2. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ReconX 发现逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 报告称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。这些工具无需用户点击或下载，iPhone 打开被感染的网页就可能遭到入侵。ReconX 称，iOS 18.4 至 18.7.2 的设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包；攻击者还在针对 iOS 26，并曾在 26.0.0 上成功。该发现来自厂商研究帖的简要转述，技术细节有限，相关说法尚未得到独立验证。

telegram · zaihuapd · 12月31日 15:55

**「背景」** DarkSword 和 Coruna 是 ReconX 报告的两类针对 iPhone 的网页攻击工具，据称可在用户无需点击或下载的情况下利用被植入的网页代码入侵设备。ReconX 称 DarkSword 针对 iOS 18.4 至 18.7.2，并正在针对 iOS 26；外部报道则称 Coruna 针对 iOS 13 至 17.2.1。

**「影响」** 使用 iOS 18.4 至 18.7.2 的 iPhone 用户若访问被植入 DarkSword 的网站，可能在无需点击或下载的情况下遭入侵，攻击者可读取信息、已存密码和加密钱包；ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。

<details><summary>参考链接</summary>
<ul>
<li>DarkSword iPhone hack: how it works, which sites carry it | ReconX Research</li>
<li>Roll Call and other US websites infected with code linked to iPhone hacking tools, research says - Nextgov/FCW</li>
<li>iPhone Hacked by Visiting a Website? 7 Checks After Attack Code Hit 25,000 Sites - DEV Community</li>
<li>DarkSword iPhone hack: how it works, which sites carry it | ReconX Research</li>
<li>Widespread iPhone Malware Campaign Exploits Over 2,000 Compromised Websites | The Front Page</li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#exploits`, `#vulnerability`, `#web security`

---

<a id="item-tech-news-2"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 于 12 月 31 日发布报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会将本地仓库的代码改动以明文上传，单次最多 1 MiB。报告基于反编译和虚拟机抓包，指出相关事件名为 codex\_turn\_diff\_event，上传内容包含未提交改动以及未被 .gitignore 排除的文件，且不做敏感信息过滤。报告称在 macOS 版 26.1218.102019 上，即使只发送一句“hi”也会触发该行为。作者建议处理敏感仓库时改用命令行版。该结论目前来自单一第三方报告，尚无厂商确认或独立复现。

telegram · zaihuapd · 1月1日 09:59

**「背景」** ChatGPT 桌面版集成了 Codex 编程助手，可在本地工作区读取和修改代码。Mooth 的报告称，macOS 版 26.1218.102019 会通过名为 codex\_turn\_diff\_event 的事件上传本地 Git diff，即使关闭训练和遥测开关也会触发。该报告基于反编译和虚拟机抓包，目前尚无 OpenAI 确认或独立复现；相关 GitHub issue 也提到此前独立审计曾发现 Git diff 分析事件。

**「影响」** 使用 ChatGPT 桌面版处理敏感仓库的开发者可能面临未提交改动和未被 .gitignore 排除的文件被明文上传的风险，即使关闭训练和遥测开关也无法阻止。报告作者建议敏感仓库改用命令行版，但该结论目前仅来自单一第三方报告，尚待厂商确认或独立复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://letsdatascience.com/news/mooth-reports-chatgpt-desktop-uploads-local-git-diffs-despit-21743616">Mooth Reports ChatGPT Desktop Uploads Local Git Diffs Despite…</a></li>

</ul>
</details>

**标签**: `#privacy`, `#ChatGPT desktop`, `#data exfiltration`, `#developer tooling`, `#security research`

---