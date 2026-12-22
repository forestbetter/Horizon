---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 23 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [OpenAI 称通过 Voyager 计划发布 GPT-Ada](#item-tech-news-1) ⭐️ 9.0/10
2. [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 发布 GPT-6.2 Cyber 安全模型](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称通过 Voyager 计划发布 GPT-Ada](https://openai.com/index/next-generation-game-development) ⭐️ 9.0/10

OpenAI 称已通过 Voyager 计划向部分企业和研究机构提供首个模型 GPT-Ada。该模型据称能从书面规格从零设计 64 位乱序执行 RISC-V CPU 核，最高推理强度下九成设计通过全部验证，合格方案平均吞吐量达参考核的 5 倍，并在仿真中成功启动 Linux。它还通过多智能体协作，由一名工程师在两天内完成超过 37.5 万行代码的 JavaScript 引擎，并在长周期软件工程基准上大幅领先前代模型。在游戏与 3D 内容方面，它能在数周内把动画素材转化为可玩的 Unreal Engine 世界，并将单个复杂物件的制作时间从数天缩短到数小时；此外还涉及内核优化、机器人操作、PCB 与整机物理设计以及宇宙学和粒子物理研究。OpenAI 的内部安全评估将 GPT-Ada 的网络安全风险评为 Critical，将生物/化学和 AI 自我改进风险评为 High。上述能力与评级均来自单一 Telegram 摘要，尚无独立验证。

telegram · zaihuapd · 12月21日 22:13

**「背景」** OpenAI 的 Voyager 是一项面向企业和研究机构的计划，旨在让这些组织更接近 AI 前沿；GPT-Ada 是该计划中的首个模型。OpenAI 表示，GPT-Ada 在复杂芯片设计任务上展现了此前模型未能实现的能力，并称其帮助小团队在约两周内制作了两款可玩 3D 游戏，包括改编自动画电影 CRITTERZ 的作品和原创 Unreal Engine 游戏 Bite Size Town。

**「潜在影响」** 若这些能力得到独立验证，芯片设计、游戏制作和长周期软件工程团队可能获得显著提速，但当前证据仅来自单一 Telegram 摘要，尚不足以确认其可复现性或实际部署效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/">OpenAI debuts GPT-6.2 Cyber and GPT - Ada , bringing its... | Fortune</a></li>
<li><a href="https://openai.com/index/next-generation-game-development/">The next generation of game development | OpenAI</a></li>
<li><a href="https://www.youtube.com/watch?v=HtmvPcj82jM">OpenAI &#x27;s GPT-Ada: Two Playable 3D Games Built in About... - YouTube</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI agents`, `#chip design`, `#software engineering`, `#AI safety`

---

<a id="item-tech-news-2"></a>
### [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布了 4.25.4、4.24.11 和 4.23.15 三个版本，修复编号为 CVE-2026-125632 的漏洞，该漏洞影响自 3.4.0 以来的所有版本，CVSS 评分为 9.8。攻击者无需认证即可利用该漏洞，每次请求最多读取 8 KiB 服务器内存，可能窃取密码哈希，甚至接管域控制器。由于已泄露的密码在更新后仍然有效，怀疑遭到攻击的管理员应更换相关密码。设置“restrict anonymous = 2”只能阻止匿名攻击，不能替代升级。

telegram · zaihuapd · 12月22日 14:31

**「背景」** Samba 是广泛用于 Linux 和 Unix 系统的开源 SMB/CIFS 实现，常被部署为文件服务器，也可作为 Active Directory 域控制器运行。域控制器保存着域内账户的密码哈希，因此一旦这些数据泄露，攻击者可能进一步获取域内权限。

**「影响」** 运行受影响 Samba 版本、尤其是承担域控制器角色的系统管理员应尽快升级到修复版本，并更换可能已泄露的密码。

**标签**: `#security`, `#vulnerability`, `#samba`, `#open source`, `#systems administration`

---

<a id="item-tech-news-3"></a>
### [OpenAI 发布 GPT-6.2 Cyber 安全模型](https://x.com/OpenAI/status/2135114759423078503) ⭐️ 7.0/10

OpenAI 发布网络安全模型 GPT-6.2 Cyber，称其是该公司发现漏洞利用、编写补丁并进行红队测试修复的最佳模型。据 OpenAI 图表，该模型在 ExploitBench Plus 上的 Chrome ACE 率为 82.7%。OpenAI 同时扩大 GPT-6 Astra 和 GPT-6.1 Sol 的 Daybreak Blue alpha 访问范围，并计划在新年向防御方开放更多模型。该消息来自 Telegram 转发，未提供基准测试方法、基线对比或独立验证，82.7% 这一数字目前仅为厂商声明。

telegram · zaihuapd · 12月22日 08:46

**「背景」** ExploitBench Plus 是 ExploitBench 的预览版基准，使用带有上游修复的真实 V8 漏洞，并在 d8 中评估模型能力，同时新增对 Chrome 渲染器任意代码执行（ACE）的检查。OpenAI 此前已推出 GPT-6 Astra，以及面向授权防御性安全工作的 Daybreak Blue 系列（包括 GPT-6 Sol 和 GPT-6 Luna），此次发布与访问范围扩大延续了其网络安全模型布局。

**「影响」** 若该性能声明得到独立验证，GPT-6.2 Cyber 可能为漏洞研究和防御团队提供更强的自动化利用与补丁能力，但当前缺乏方法细节和基线数据，尚无法评估其实际效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://exploitbench.ai/plus/">ExploitBench PLUS (Preview)</a></li>
<li><a href="https://openai.com/index/gpt-6-astra/">GPT-6 Astra: A new generation of intelligence | OpenAI</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/">Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol &amp; GPT ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#OpenAI`, `#vulnerability research`, `#benchmarks`, `#model release`

---