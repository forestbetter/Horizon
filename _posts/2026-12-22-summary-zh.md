---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 22 条内容中筛选出 5 条重要资讯。

---

**财经新闻**
1. [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](#item-finance-news-1) ⭐️ 7.0/10

**科技新闻**
1. [OpenAI 发布 GPT-6.2 Cyber 安全模型](#item-tech-news-1) ⭐️ 8.0/10
2. [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [MiniMax 与四家国产 EDA 企业合作，M4 完成百万门级设计](#item-tech-news-4) ⭐️ 7.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

美国国会于 12 月 21 日通过《死亡押注法案》，禁止 Kalshi、Polymarket 等受美国商品期货交易委员会（CFTC）监管的预测市场提供涉及死亡、恐怖主义、暗杀、战争和美军行动的押注合约。

telegram · zaihuapd · 12月22日 18:32

**「背景」** 美国商品期货交易委员会（CFTC）此前已有权叫停违背公共利益的押注，但新法将恐怖主义、暗杀、战争和美军行动相关合约列为直接禁止，而非逐案审查。

**「影响」** 受美国商品期货交易委员会（CFTC）监管的预测市场平台将不能再上线涉及死亡、恐怖主义、暗杀、战争和美军行动的合约，Kalshi、Polymarket 等平台的相关业务因此受限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kalshi">Kalshi - Wikipedia</a></li>
<li><a href="https://polymarket.com/">Polymarket | The World’s Largest Prediction Market</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#regulation`, `#CFTC`, `#Kalshi`, `#Polymarket`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 GPT-6.2 Cyber 安全模型](https://x.com/OpenAI/status/2135114759423078503) ⭐️ 8.0/10

OpenAI 发布网络安全模型 GPT-6.2 Cyber，称其是该公司发现漏洞利用、编写补丁并进行红队测试修复的最佳模型。据 OpenAI 图表，该模型在 ExploitBench Plus 上的 Chrome ACE 率为 82.7%。OpenAI 同时扩大 GPT-6 Astra 和 GPT-6.1 Sol 的 Daybreak Blue alpha 访问范围，并计划在新年向防御方开放更多模型。该消息来自 Telegram 对 OpenAI 公告的简短转述，未提供独立验证、评测方法或技术细节。

telegram · zaihuapd · 12月22日 08:46

**「背景」** OpenAI 此前已推出面向漏洞发现与修复的 GPT-6 Cyber，并强调模型被训练为在授权范围内工作。此次发布的 GPT-6.2 Cyber 延续这一方向，定位为漏洞研究、二进制逆向工程以及补丁编写与验证的网络安全模型，早期访问通过 Daybreak Red 提供。ExploitBench Plus 是围绕 Chrome 渲染器已知漏洞构建的测试集，用于衡量模型在相关场景中实现任意代码执行的能力。

**「影响」** 若该数据得到独立复现，GPT-6.2 Cyber 将把“发现漏洞—编写补丁—红队验证”的自动化能力推进到 Chrome 渲染器任意代码执行这一高价值场景，对安全研究团队和漏洞防御方的工作方式产生直接影响。不过，82.7% 的 Chrome ACE 率目前仅来自 OpenAI 自报图表，缺少方法学与第三方验证，实际效果仍需谨慎看待。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-2-cyber/">Introducing GPT‑6.2 Cyber and cyber-critical models in ...</a></li>
<li><a href="https://www.aicentralresources.com/news/openai-gpt-6-2-cyber-daybreak-red-exploitbench-plus">OpenAI’s GPT-6.2 Cyber Scores 82.7% on ExploitBench Plus</a></li>
<li><a href="https://openai.com/index/introducing-gpt-6-cyber/">GPT‑6 Cyber: Advancing the frontier of aligned ... - OpenAI</a></li>
<li><a href="https://exploitbench.ai/plus/">ExploitBench PLUS (Preview)</a></li>
<li><a href="https://atlas.village.dev/benchmarks/exploitbench-plus">ExploitBench PLUS ( Chrome ACE rate) leaderboard</a></li>

</ul>
</details>

**标签**: `#AI security`, `#OpenAI`, `#vulnerability research`, `#benchmarks`, `#model release`

---

<a id="item-tech-news-2"></a>
### [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布了 4.25.4、4.24.11 和 4.23.15 三个版本，修复编号为 CVE-2026-125632 的漏洞，该漏洞影响自 3.4.0 以来的所有 Samba 版本。攻击者无需认证即可利用该漏洞，每次请求最多读取 8 KiB 服务器内存，从而窃取密码哈希，并可能进一步接管域控制器。由于已泄露的密码在升级后依然有效，怀疑遭到攻击的管理员应更换相关密码。设置“restrict anonymous = 2”只能阻止匿名攻击，不能替代升级。

telegram · zaihuapd · 12月22日 14:31

**「背景」** Samba 是广泛用于 Linux 和 Unix 系统的 SMB/CIFS 文件与打印服务实现，也常作为 Active Directory 域控制器运行。CVSS 9.8 属于严重级别评分，通常对应无需认证、可远程利用且影响机密性、完整性和可用性的漏洞。

**「影响」** 运行受影响 Samba 版本的组织面临匿名攻击者窃取密码哈希的风险，域控制器环境尤其需要尽快升级并轮换可能已泄露的凭据。

**标签**: `#security`, `#vulnerability`, `#Samba`, `#CVE`, `#systems`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 本周发布 25.12.7，修复 uhttpd 中一个 CVSS 评分 9.8 的漏洞：能访问路由器网页界面的人无需登录即可用 root 身份执行命令。项目称相关代码可追溯到 2013 年，所有带 uhttpd-mod-ubus 的版本都受影响。默认防火墙不允许从互联网访问该服务，攻击者需处于可访问网页界面的网络；目前只在一个构建上演示了 root 执行。24.10 已停止支持，没有专门修复。

telegram · zaihuapd · 12月22日 19:40

**「背景」** uhttpd 是 OpenWrt 默认的轻量级 Web 服务器，uhttpd-mod-ubus 模块让它通过网页界面暴露 ubus 接口，用于路由器管理。该漏洞的代码可追溯到 2013 年，意味着它长期存在于使用该模块的固件中。

**「影响」** 运行带 uhttpd-mod-ubus 的 OpenWrt 固件、且网页界面可被局域网内其他设备访问的用户，应升级到 25.12.7；仍停留在已停止支持的 24.10 的用户没有专门修复可用。

**标签**: `#security`, `#openwrt`, `#vulnerability`, `#router-firmware`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [MiniMax 与四家国产 EDA 企业合作，M4 完成百万门级设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 于 12 月 22 日宣布与四家国产 EDA 企业达成战略合作：与华大九天研发芯片设计智能体，与概伦电子、鸿芯微纳分别推进模拟和数字芯片设计，与芯和半导体探索封装方案。MiniMax 同时称，其 M4 模型已调用七款国产 EDA 工具，完成百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证。该成果尚未流片签核，相关说法来自厂商公告，仍待独立验证。

telegram · zaihuapd · 12月22日 18:15

**「背景」** EDA 工具覆盖芯片设计从 RTL 到版图实现的关键环节，长期由少数国际厂商主导。将大模型或智能体用于调用 EDA 工具、编排设计流程，是 AI for EDA 领域近年受到关注的方向。

**「影响」** 若该流程经独立复现，将说明国产大模型与国产 EDA 工具链可在百万门级设计上协同工作；但在流片签核完成前，其实际设计质量与可制造性仍不确定。

**标签**: `#AI for EDA`, `#chip design`, `#MiniMax`, `#China semiconductor`, `#agentic AI`

---