---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 12 条内容中筛选出 2 条重要资讯。

---

**财经新闻**
1. [比亚迪 2026 年销量创新高，海外销量同比增长 76.5%](#item-finance-news-1) ⭐️ 7.0/10

**科技新闻**
1. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](#item-tech-news-1) ⭐️ 7.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [比亚迪 2026 年销量创新高，海外销量同比增长 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

比亚迪 1 月 1 日公布，2026 年累计销量 4,605,774 辆，同比增长 0.073%，创历史新高；其中乘用车及皮卡海外销售 1,852,552 辆，同比增长 76.5%，首次突破 180 万辆。

telegram · zaihuapd · 1月1日 19:44

**「背景」** 比亚迪全年海外目标曾从年初的 130 万辆上调至 180 万辆，最终 185.2 万辆的成绩略超这一目标；12 月单月销量为 483,860 辆，同比增长 15.1%。

**标签**: `#BYD`, `#electric vehicles`, `#auto sales`, `#overseas expansion`, `#China`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 于 12 月 31 日发布报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会将本地仓库的代码改动以明文上传，单次最多 1 MiB。报告称该行为在 macOS 版 26.1218.102019 上即使只发送一句“hi”也会触发。作者通过反编译和虚拟机抓包发现，相关事件名为 codex\_turn\_diff\_event，上传内容包括未提交的改动以及未被 .gitignore 排除的文件，且不做敏感信息过滤。作者据此建议处理敏感仓库的用户改用命令行版。该结论目前来自单一来源，尚未经独立验证。

telegram · zaihuapd · 1月1日 09:59

**「背景」** ChatGPT 桌面版包含本地代码工作区功能，用户可在其中让 AI 助手读取和修改本地仓库。隐私设置通常提供关闭训练数据使用和遥测/分析的选项，用户据此预期本地代码不会被上传。该报告通过反编译和虚拟机抓包，声称在 macOS 版 26.1218.102019 上，即使关闭这些开关，应用仍会通过名为 codex\_turn\_diff\_event 的事件上传未提交的 Git 改动及未被 .gitignore 排除的文件，单次上限为 1 MiB，且不做敏感信息过滤。

**「影响」** 使用 ChatGPT 桌面版处理敏感仓库的开发者，即使关闭训练与遥测开关，仍可能将未提交改动和未被 .gitignore 排除的文件以明文上传，因此报告作者建议此类仓库改用命令行版。该结论目前仅来自单一来源的反编译与抓包，尚未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.aicentralresources.com/news/codex-desktop-git-diff-upload-privacy-opt-out">Mooth: OpenAI Codex Desktop Sent Git Diffs Despite Opt-Out</a></li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**标签**: `#privacy`, `#ChatGPT desktop`, `#data exfiltration`, `#AI tooling`, `#security research`

---