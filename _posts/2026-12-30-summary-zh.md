---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 21 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [字节跳动发布 SeedWorld 世界模型，称五项基准居首](#item-tech-news-1) ⭐️ 7.0/10
2. [glibc 曝出潜伏 26 年的本地提权漏洞](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，可根据提示词或图片生成可实时交互的虚拟世界。团队称 1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10。该模型支持分别控制视角、物体运动和事件，用户可用键鼠或文字指挥角色，也可拖动物体指定轨迹，并同步生成声音。团队还称 SeedWorld 可用于训练机器人、提高真机任务成功率。目前预览版仅向受邀企业开放，其他用户可申请候补；上述成绩均为团队自报，尚无独立验证。

telegram · zaihuapd · 12月30日 11:04

**「背景」** 世界模型通常指能够学习环境动态、预测未来状态并支持交互式生成的模型，常被用于虚拟环境构建和机器人训练等场景。SeedWorld 属于字节跳动 Seed 团队在这一方向上的发布，其 1.0 Preview 目前处于邀请制阶段。

**「影响」** 若团队自报的基准成绩和机器人训练效果得到验证，SeedWorld 可能为需要可控虚拟环境和机器人训练数据的开发者提供新选择，但当前仅受邀企业可用，实际效果仍待独立评估。

**标签**: `#world models`, `#ByteDance`, `#generative AI`, `#benchmarks`, `#robotics`

---

<a id="item-tech-news-2"></a>
### [glibc 曝出潜伏 26 年的本地提权漏洞](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 7.0/10

sysxplore 称，Linux 核心库 glibc 存在一个潜伏 26 年的漏洞，普通用户只需修改语言设置、无需密码即可取得 root 权限。该问题源于 UTF-7 字符集，报错信息可被利用来以 root 权限写入内存。据称，Wakefield 的 AI 智能体在测试德语报错信息时发现了该漏洞，并在 Ubuntu、Debian、Fedora 等发行版上均成功取得 root，编写利用程序仅花费“几分钱”。漏洞已于 12 月 8 日修复，未更新者应立即更新。上述信息来自一则简短的社交媒体转述，26 年的潜伏时间、修复日期及 AI 智能体发现等细节尚未得到独立核实。

telegram · zaihuapd · 12月30日 13:37

**「背景」** glibc 是 GNU C 库，也是多数 Linux 发行版中程序运行和系统工具依赖的核心库。该漏洞被报道为本地权限提升问题，涉及 locale 语言环境设置、UTF-7 字符集以及错误信息处理；外部资料将其编号为 CVE-2026-136270，并称可通过 setuid 程序触发。相关研究称已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 等系统上复现，Ubuntu 与 Debian 已提供修复。

**「影响」** 使用受影响 glibc 版本的 Ubuntu、Debian、Fedora 等发行版用户面临本地普通用户提权至 root 的风险，应尽快安装 12 月 8 日发布的修复更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://cybersecuritynews.com/linux-glibc-privilege-escalation/">26-Year-Old Linux glibc Flaw Lets Users Gain Root Access ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#linux-security`, `#privilege-escalation`, `#vulnerability`, `#locale`

---