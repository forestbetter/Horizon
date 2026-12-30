---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 19 条内容中筛选出 4 条重要资讯。

---

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-1) ⭐️ 7.0/10

**科技新闻**
1. [glibc 曝出潜伏 26 年的本地提权漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [英伟达客户考虑替代芯片，谷歌 TPU 产量预计 2027 年追平](#item-tech-news-2) ⭐️ 7.0/10
3. [字节跳动发布 SeedWorld 世界模型](#item-tech-news-3) ⭐️ 7.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 23:00

**「背景」** 该规划是“十五五”时期（2026—2030 年）城市基础设施建设的国家级部署，共提出 9 项发展指标，并安排 5 个重点任务、7 个重大工程和 6 方面保障措施。

**「影响」** 规划还要求补强综合交通和停车设施，完善供水供热及无障碍适老化设施，并强化燃气、排水防涝和道路桥梁等领域的安全韧性建设，相关建设与改造需求将主要落在城市公用事业和市政工程领域。

**标签**: `#China policy`, `#infrastructure`, `#urban development`, `#construction`, `#15th Five-Year Plan`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 曝出潜伏 26 年的本地提权漏洞](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 8.0/10

社交平台账号 sysxplore 称，Linux 核心库 glibc 存在一个潜伏 26 年的漏洞，普通本地用户只需修改语言设置、无需密码即可取得 root 权限。据称该漏洞由 Wakefield 的 AI 智能体在测试德语报错信息时发现，根源在于 UTF-7 字符集，报错信息可被用来以 root 权限写入内存。该智能体在 Ubuntu、Debian、Fedora 等发行版上均成功拿到 root，编写利用程序仅花费“几分钱”。消息称漏洞已于 12 月 8 日修复，未更新的系统应立即更新。上述内容来自一条简短的社交媒体转述，缺少漏洞编号、受影响版本和修复提交等细节，相关说法尚未得到独立核实。

telegram · zaihuapd · 12月30日 13:37

**「背景」** glibc 是 Linux 系统广泛使用的 GNU C 库，负责字符集转换、区域设置和错误信息处理等基础功能，因此其中的缺陷可能影响大量发行版。据外部报道，该问题被编号为 CVE-2026-136270，涉及 setuid 程序中的本地权限提升，并已有 Ubuntu 和 Debian 的修复版本。研究方称已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现该问题，并协助 glibc 完成修复。

**「影响」** 未及时更新 glibc 的 Ubuntu、Debian、Fedora 等发行版用户面临本地普通用户无需密码即可提权至 root 的风险，应尽快安装 12 月 8 日发布的修复更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://cybersecuritynews.com/linux-glibc-privilege-escalation/">26-Year-Old Linux glibc Flaw Lets Users Gain Root Access ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26-year-old glibc bug gives you root without a password</a></li>
<li><a href="https://corgea.com/research/cve-2026-136270-glibc-output-charset-setuid-format-string-december-2026">glibc OUTPUT_CHARSET injects printf directives into setuid... | Corgea</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#privilege escalation`, `#vulnerability disclosure`, `#AI-assisted research`

---

<a id="item-tech-news-2"></a>
### [英伟达客户考虑替代芯片，谷歌 TPU 产量预计 2027 年追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 的 AI 芯片，谷歌预计到 2027 年芯片产量追平英伟达。Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。报道称短期财务影响可能有限，英伟达表示芯片供不应求，并预计下一财年营收增长 75%。微软商业业务 CEO 表示不想受制于任何一家供应商，将继续自研芯片；黄仁勋上月辞职后复职，公司仍面临美国议员审查。

telegram · zaihuapd · 12月30日 10:09

**「背景」** 英伟达 GPU 长期是训练和运行大模型的主流 AI 加速器，谷歌 TPU 则是其自研的专用 AI 芯片，此前主要供谷歌内部使用。随着 AI 算力需求激增，大型云厂商和科技公司开始评估多供应商策略，以降低对单一芯片来源的依赖。

**「影响」** 若谷歌 TPU 产量在 2027 年追平英伟达，大型客户将获得更现实的第二供应来源，但报道同时指出短期财务影响可能有限。

**标签**: `#AI hardware`, `#Nvidia`, `#Google TPU`, `#AMD`, `#supply chain`

---

<a id="item-tech-news-3"></a>
### [字节跳动发布 SeedWorld 世界模型](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，可根据提示词或图片生成可实时交互的虚拟世界。团队称 1.0 Preview 版在五项公开基准上均超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10。用户可分别控制视角、物体运动和事件，通过键鼠或文字指挥角色，也可拖动物体指定轨迹，声音同步生成。团队还称该模型可用于训练机器人并提高真机任务成功率。预览版目前仅向受邀企业开放，其他用户可申请候补；上述成绩为团队自报，尚无独立验证。

telegram · zaihuapd · 12月30日 11:04

**「背景」** 字节跳动 Seed 团队成立于 2023 年，专注于探索通用智能的新方法。世界模型通常指能够根据文本或图像生成并模拟可交互虚拟环境的 AI 模型，SeedWorld 1.0 Preview 被定位为可精确控制空间、运动和事件的世界模拟系统。

**「影响」** 受邀企业可率先试用 SeedWorld 1.0 Preview，用于实时交互式虚拟世界生成和机器人训练；其他用户目前只能申请候补，实际可用性仍受邀请制限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>
<li><a href="https://techimo.ru/news/bytedance-predstavila-seedworld-mirovuyu-ii-model-dlya-sozdaniya-3d-sred">ByteDance представила SeedWorld : мировую... - Techimo</a></li>

</ul>
</details>

**标签**: `#world models`, `#generative AI`, `#ByteDance`, `#benchmarks`, `#robotics`

---