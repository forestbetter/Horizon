---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 19 条内容中筛选出 4 条重要资讯。

---

**财经新闻**
1. [奔驰与工会达成初步协议：保留德国全部工厂，员工每周无偿多工作 2.5 小时](#item-finance-news-1) ⭐️ 7.0/10

**科技新闻**
1. [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化](#item-tech-news-1) ⭐️ 8.0/10
2. [NSA 拟限制 AI 密码学研究，三大 AI 公司暂停相关工作](#item-tech-news-2) ⭐️ 8.0/10
3. [pnpm 12.10.0 之前版本存在满分路径遍历漏洞](#item-tech-news-3) ⭐️ 8.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [奔驰与工会达成初步协议：保留德国全部工厂，员工每周无偿多工作 2.5 小时](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

梅赛德斯-奔驰与劳方代表达成初步协议，将保留德国全部工厂，员工放弃每周 35 小时工作制，每周多工作 2.5 小时且不加薪；双方联合声明称，奔驰将向德国整车组装和零部件工厂投资超过 70 亿欧元（约 76 亿美元）。

telegram · zaihuapd · 12月6日 21:46

**「背景」** 此前奔驰管理层曾提出关闭两家德国本土工厂，双方围绕本土生产前景长期僵持；这项初步协议结束了这一僵局。

**「影响」** 协议若最终落实，德国工厂员工将以更长工时换取工厂和岗位保留，奔驰则获得本土产能的转型缓冲期。

**标签**: `#automotive`, `#labor agreement`, `#Mercedes-Benz`, `#Germany`, `#manufacturing investment`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

谷歌 DeepMind 在 GitHub 开源了 Formal Papers 项目，收录由 AI 自主生成、并经 Lean 4 内核检查的数学与计算机科学论文形式化版本，分布在 43 个仓库中。初始版本覆盖近 2.8 万篇论文的 Lean 4 形式化代码。其中 1,109 篇论文被标注为“关键结论被证伪”，DeepMind 预计这些标注中存在错误，定理表述可能偏离原论文。该消息来自 Telegram 频道转述，尚无一手来源核实，具体规模与标注含义需以项目仓库为准。

telegram · zaihuapd · 12月7日 08:19

**「背景」** Lean 4 是一种证明助手兼函数式编程语言，其类型论基础源自与 Coq（2024 年更名为 Rocq）共同发展的构造演算与归纳类型，可用于将数学定理写成机器可逐条检查的形式化证明。DeepMind 的 Formal Papers 项目正是基于 Lean 4 构建，并依托共享库 PaperLib 提供可复用的定义、结构与定理。

**「影响」** 对数学与计算机科学研究者而言，该语料库提供了可机器检查的大规模 Lean 4 形式化代码，但 1,109 篇被标注“关键结论被证伪”的条目更可能源于翻译过程中的语义漂移，而非原论文本身有误，因此不能直接据此判定原研究结论失效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://finance.biggo.com/news/1b2a3cf1-5b7c-4a48-a702-dd372f37de12">Google DeepMind Open-Sources Formalized Code for Nearly ...</a></li>
<li><a href="https://getaibook.com/news/deepmind-formal-papers-27939-lean-formalizations-paperlib/">DeepMind quietly releases Lean formalizations of about 27,900 ...</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#Lean 4`, `#AI for mathematics`, `#open source`, `#DeepMind`

---

<a id="item-tech-news-2"></a>
### [NSA 拟限制 AI 密码学研究，三大 AI 公司暂停相关工作](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

据路透社援引两名知情人士报道，美国国家安全局（NSA）正考虑限制 AI 公司的密码学研究，措施可能包括要求相关研究人员持有安全许可，并让 NSA 优先查看 AI 破解密码方面的重大发现。谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停此类研究。若安全许可要求落地，这将是自 1990 年代以来美国最严格的密码技术限制。OpenAI 和 Anthropic 周六表示，放缓正当研究无法阻止对手取得类似发现。该报道为单一信源，具体技术细节和措施范围尚未得到官方证实。

telegram · zaihuapd · 12月7日 09:24

**「背景」** 密码学是研究加密与破解密码的技术领域，长期被视为国家安全敏感方向。美国自 1990 年代以来对密码技术的出口与公开发表设有管控，此次若要求研究人员持有安全许可，将是该领域数十年来最严格的限制。AI 模型近年来在数学与代码推理上的能力提升，使其有可能加速密码分析，这被认为是 NSA 关注此类研究的背景。

**「影响」** 若安全许可要求落地，谷歌、OpenAI 和 Anthropic 的密码学研究人员将面临自 1990 年代以来最严格的准入限制，相关 AI 破解密码研究可能被迫放缓或转入受控渠道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html">NSA is weighing restrictions on AI-powered cryptography work</a></li>
<li><a href="https://www.usnews.com/news/top-news/articles/2026-12-06/exclusive-us-nsa-weighing-restrictions-on-ai-powered-cryptography-work">Exclusive-US NSA Weighing Restrictions on AI-Powered ...</a></li>
<li><a href="https://nypost.com/2026/12/06/tech/anthropic-openai-google-pause-ai-powered-cryptography-research-at-trump-admins-request-report/">Anthropic, OpenAI, Google pause AI-powered cryptography ...</a></li>
<li>U.S. NSA weighs curbs on AI code-breaking research | Arirang News</li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#AI safety`, `#national security`, `#industry news`

---

<a id="item-tech-news-3"></a>
### [pnpm 12.10.0 之前版本存在满分路径遍历漏洞](https://www.rapid7.com/db/vulnerabilities/cve-2026-145650/) ⭐️ 8.0/10

Rapid7 漏洞库于 12 月 6 日收录了 CVE-2026-145650，指出 pnpm 12.0.0 至 12.10.0 之前的版本存在路径遍历漏洞，CVSS 评分为满分 10 分。该漏洞在启用 enable-global-virtual-store 时触发：恶意依赖可通过构造的版本字符串将文件写到存储目录之外，并覆盖 git hooks 以执行代码。由于 pnpm 是广泛使用的包管理器，且该漏洞可导致代码执行，因此对使用受影响版本并开启该配置的开发者构成较高供应链安全风险。

telegram · zaihuapd · 12月7日 14:48

**「背景」** pnpm 是 JavaScript 生态中广泛使用的包管理器，其 v12 版本引入了全局虚拟存储（global virtual store）机制，用于在多个项目间共享依赖文件。启用 enable-global-virtual-store 后，pnpm 会根据依赖的版本字符串构造存储路径，而该版本字符串在受影响版本中未经过充分校验。CVE-2026-145650 正是利用这一路径构造环节的缺陷，使恶意依赖能够将文件写到存储目录之外。

**「影响」** 使用 pnpm 12.0.0 至 12.10.0 之前版本并启用 enable-global-virtual-store 的开发者，在安装恶意依赖时可能被覆盖 git hooks 并执行任意代码，应尽快升级至 12.10.0。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cve.now/CVE-2026-145650">CVE-2026-145650: pnpm path traversal in global virtual store</a></li>
<li><a href="https://safeguard.sh/resources/blog/pnpm-cve-2026-145650-path-traversal-global-virtual-store">pnpm CVE-2026-145650: path traversal, exposure check and fix</a></li>
<li><a href="https://www.upwind.io/blog/threat-post/cve-2026-145650-path-traversal-in-pnpm-enable-global-virtual-store-allows-dependency-file-overwrite">CVE-2026-145650 - Path traversal in pnpm enable-global ...</a></li>
<li>pnpm 12.10.0</li>
<li>CVE-2026-145650: pnpm: pnpm from 12.0.0 before 12.10.0 contains a path traversal vulnerability that allows malicious dependencies to write… - Rapid7</li>

</ul>
</details>

**标签**: `#security`, `#pnpm`, `#vulnerability`, `#supply-chain`, `#package-managers`

---