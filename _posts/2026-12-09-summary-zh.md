---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 21 条内容中筛选出 6 条重要资讯。

---

**科技财经**
1. [AI 推理公司转向自购 GPU，云服务商要求预付算力费用](#item-tech-finance-1) ⭐️ 5.0/10

**科技新闻**
1. [欧盟将 AWS 与 Azure 列为 DMA 守门人](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌发布图像模型 Nano Banana 3](#item-tech-news-2) ⭐️ 7.0/10
3. [Perplexity 智能体登陆英伟达本地设备](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenRouter 报告：单周 250 万亿 token，智能体占 79%](#item-tech-news-4) ⭐️ 7.0/10
5. [Kroah-Hartman：2026 年 Linux 内核安全修复增长 500%](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技财经

<a id="item-tech-finance-1"></a>
### [AI 推理公司转向自购 GPU，云服务商要求预付算力费用](https://www.newcomer.co/p/inference-providers-move-to-invest) ⭐️ 5.0/10

据 Newcomer 报道，AI 推理服务商 Baseten 和 Modal 正在筹集大额融资，据称 Fireworks 也在进行类似融资，用于投资 GPU；原因是被称为“neoclouds”的算力云服务商要求客户为算力预付费用。报道未披露融资金额、估值或时间等具体数字，Fireworks 的融资也尚未确认。

rss · Newcomer · 12月8日 23:37

**「背景」** Baseten、Modal 和 Fireworks 都属于“推理服务商”：它们把训练好的 AI 模型部署到 GPU 上运行，并按使用量向开发者收费。据工具结果，Modal 提供无服务器推理，开发者无需自行管理服务器或规划算力容量；Baseten 提供专用 GPU 和按分钟计费；Fireworks 则在共享 GPU 上运行自研推理引擎。

**「影响」** 若这些融资落地，Baseten、Modal 等推理服务商将把更多资金用于自购 GPU，以应对 neocloud（专门提供 GPU 算力的云服务商）要求预付算力费用的模式；这会使它们的现金流更依赖外部融资，而非按用量付费的云支出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiengineeringfromscratch.com/lesson?path=phases/17-infrastructure-and-production/02-inference-platform-economics">Inference Platform Economics — Fireworks , Together</a></li>
<li><a href="https://mangodeveloper.com/articles/modal-labs-triples-valuation-to-1575b-as-inference-gold-rush-accelerates">Modal Labs Triples Valuation to $15.75B as Inference Gold Rush...</a></li>
<li><a href="https://www.newcomer.co/p/inference-providers-move-to-invest">Inference Providers Move to Invest in GPUs as Neoclouds ...</a></li>
<li><a href="https://www.amcompute.com/blog/state-of-the-neoclouds-2026">State of the Neoclouds 2026: 536 GPU Cloud Operators ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#venture funding`, `#GPUs`, `#cloud computing`, `#compute costs`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [欧盟将 AWS 与 Azure 列为 DMA 守门人](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

欧盟委员会于 12 月 8 日将亚马逊 AWS 和微软 Azure 正式指定为《数字市场法》（DMA）下的“守门人”，要求两家公司在六个月内完成合规。此前 6 月的初步认定已认为这两家云服务应受该法约束。欧盟委员会表示，两家是欧洲最大的云服务商，企业依赖度高且难以转向其他供应商。亚马逊称这一认定在事实和法律上都是错误的，将向欧盟法院上诉；微软则表示监管机构忽视了谷歌云和 Gemini 日益增强的实力。DMA 实施以来，共有 7 家企业被正式指定为守门人，包括 Alphabet、苹果、亚马逊、微软、Meta、字节跳动和 Booking。

telegram · zaihuapd · 12月9日 10:53

**「背景」** 《数字市场法》（DMA）是欧盟针对大型在线平台的事前监管规则，被指定的“守门人”须在限期内履行一系列开放与公平竞争义务，否则面临处罚。在云服务方面，欧盟委员会于 2025 年 11 月 18 日启动针对亚马逊和微软云服务的市场调查，并于 2026 年 6 月作出初步认定，认为 AWS 和 Azure 应受 DMA 约束；两家公司此前已因其他服务被列为守门人。

**「影响」** AWS 与 Azure 须在六个月内履行 DMA 义务，包括降低企业客户迁移壁垒、消除软件捆绑与跨平台迁移限制；谷歌云因市场份额差距约三个百分点未被指定，形成不对称的合规竞争格局。两家公司须在欧盟委员会敲定云服务具体规则之前先行合规，且亚马逊已提起上诉，执行时间表仍存不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wallstreetcn.com/articles/3787603">欧 盟 再度重拳出击美国科技巨头！ AWS 、 Azure ...</a></li>
<li><a href="https://f5.pm/go-425779.html">欧 盟 初步决 定 将亚马逊 AWS 和微软 Azure ...</a></li>
<li><a href="https://m.jiemian.com/article/14648409_sina.html">欧 盟 委 员 会 初步认 定 AWS 及 Azure ...</a></li>
<li><a href="https://digital-markets-act.ec.europa.eu/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act-2026-12-08_en">Commission designates Amazon&#x27;s and Microsoft&#x27;s cloud services ...</a></li>
<li><a href="https://qsentinel.com/knowledge-base/legal-exposure/dma-cloud-gatekeeper-designation-aws-azure-and-what-it-means/">DMA Cloud Gatekeeper Designation: AWS, Azure and What It ...</a></li>
<li><a href="https://aiweekly.co/alerts/eu-names-aws-and-azure-its-first-cloud-gatekeepers-under-dma">EU names AWS and Azure its first cloud gatekeepers under DMA</a></li>

</ul>
</details>

**标签**: `#欧盟DMA`, `#云计算`, `#AWS`, `#Azure`, `#科技监管`

---

<a id="item-tech-news-2"></a>
### [谷歌发布图像模型 Nano Banana 3](https://www.theverge.com/tech/1051620/google-gemini-nano-banana-3-ai-image-generator) ⭐️ 7.0/10

谷歌于 12 月 9 日发布图像模型 Nano Banana 3，并从当天起在 Gemini 应用、谷歌搜索等产品中向全球推送。该模型支持编辑图中的单个对象，可用十六进制色值改色、指定字体，并支持透明背景和自定义风格。Google AI Pro 和 Ultra 订阅用户还可在 Google Pics、Docs、Slides 和 Drive 中使用该模型。谷歌表示，新模型在多轮一致性、主体一致性和文字渲染方面有所改进。

telegram · zaihuapd · 12月9日 01:06

**「背景」** Nano Banana 是谷歌 Gemini 系列中的图像生成与编辑模型，此前版本以对话式修图和主体一致性见长。Nano Banana 3 延续这一产品线，重点提升精确控制能力，例如通过多张参考图保持品牌风格一致、借助 Gemini 的实时知识与网页搜索更准确地渲染现实主体，并适配不同宽高比。谷歌同时将其开放给企业用户，通过 API 在 Gemini for business 中提供，并逐步扩展到 Google Pics 等订阅产品。

**「影响」** 对使用 Gemini 和谷歌搜索的普通用户而言，Nano Banana 3 将对象级编辑、十六进制色值改色、字体指定和透明背景等精细控制直接带入日常图像生成流程；Google AI Pro 和 Ultra 订阅用户还可在 Google Pics、Docs、Slides 和 Drive 中使用这些能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3">Announcing Nano Banana 3 | Google Cloud Blog</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Nano Banana 3 brings precise creative control to your images</a></li>
<li><a href="https://9to5google.com/2026/12/08/nano-banana-3-launch/">Google rolling out Nano Banana 3, new Gemini app image editor</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#image-models`, `#google-deepmind`, `#product-launch`, `#ai-tools`

---

<a id="item-tech-news-3"></a>
### [Perplexity 智能体登陆英伟达本地设备](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/) ⭐️ 7.0/10

英伟达于 12 月 8 日表示，Perplexity 正将其智能体从云端扩展到本地设备，其 Portable Computer 可在 DGX Spark、RTX Spark PC 和 RTX GPU 上运行，并由 Nemotron 开放模型负责多模型编排和端侧智能体能力。英伟达称，内部试点已运行超过 200 万次会话，平均每次会话包含约 15 个智能体操作；面向全球内部开放后的启动活动在 4 天内带来数千次注册。该消息来自英伟达官方博客，属于厂商公告，带有推广性质，目前披露的技术细节有限，尚无独立验证。

telegram · zaihuapd · 12月9日 11:41

**「背景」** Perplexity 此前主要通过云端 GPU 运行其智能体，而 Portable Computer 是其面向本地优先场景推出的产品，可在设备上启动任务或安排周期性工作，仅在需要时调用云端模型。英伟达的 Nemotron 是一系列开放模型，在此次方案中负责多模型编排与端侧智能体运行。据 Perplexity 介绍，Portable Computer 可在 NVIDIA DGX Spark 上运行 Qwen 3.8 27B 或经后训练的 PPLX 27B，30B 的 Nemotron 3.5 Lightning 也将加入模型选择列表。

**「影响」** 对使用 DGX Spark、RTX Spark PC 或 RTX GPU 的开发者与企业用户而言，Perplexity 智能体可在本地硬件上运行，并由 Nemotron 开放模型完成多模型编排，从而在端侧保留智能体访问控制；英伟达内部试点超过 200 万次会话、平均每次 15 个智能体操作的数据，可作为该方案在受控企业环境中可用性的初步参考。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/">Perplexity Computer Runs on NVIDIA Accelerated Computing ...</a></li>
<li><a href="https://www.perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai">Introducing Portable Computer for local-first AI - perplexity.ai</a></li>
<li><a href="https://www.perplexity.ai/hub/products/portable-computer">Portable Computer: Local-First AI - perplexity.ai</a></li>
<li><a href="https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/">Perplexity Computer Runs on NVIDIA Accelerated Computing...</a></li>
<li><a href="https://nemotron-ai.com/">NVIDIA Nemotron AI | Open Multimodal Models for Agentic AI</a></li>

</ul>
</details>

**标签**: `#on-device AI`, `#AI agents`, `#NVIDIA`, `#Perplexity`, `#open models`

---

<a id="item-tech-news-4"></a>
### [OpenRouter 报告：单周 250 万亿 token，智能体占 79%](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter 年度 AI 报告称，2026 年 11 月最后一个完整周平台处理了 250 万亿个 token，而 2025 年 12 月 1 日当周为 5.4 万亿个。报告将增长首要归因于智能体：11 月由智能体 API 密钥发送的 token 占比达 79%，2025 年 12 月为 19%。同期开放权重模型的 token 份额从 2025 年 12 月 1 日当周的 31% 升至 11 月 23 日当周的 78%。这些数据来自 OpenRouter 单一平台的自报统计，二手摘要未说明统计口径、定义或验证方法，因此应视为趋势性信号而非经独立核实的行业结论。

telegram · zaihuapd · 12月9日 12:11

**「背景」** OpenRouter 是一个聚合多家大模型 API 的路由平台，开发者可通过统一接口调用不同厂商的模型，其平台流量数据常被用来观察模型使用趋势。该平台此前已发布年度《State of AI》报告，本次数据即出自其 2026 年度报告。需要注意的是，OpenRouter 上的用量只反映经由该平台调用的部分，许多用户直接通过模型原厂渠道使用闭源模型，因此平台内开放权重模型的份额未必等同于整体市场格局。

**「影响」** 若该口径成立，依赖 OpenRouter 路由的开发者与模型提供方需重新评估容量规划与成本结构，因为智能体工作负载和开放权重模型已成为平台流量的主体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/state-of-ai/2026">State of AI 2026 | OpenRouter</a></li>
<li><a href="https://news.ycombinator.com/item?id=50810899">State of AI , 2026 | Hacker News</a></li>
<li><a href="https://extrapolator.ai/2026/11/16/hugging-face-switches-to-openrouter-for-open-weight-model-routing/">Hugging Face switches to OpenRouter for open - weight model routing</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#open-weight models`, `#LLM infrastructure`, `#AI industry trends`, `#token usage`

---

<a id="item-tech-news-5"></a>
### [Kroah-Hartman：2026 年 Linux 内核安全修复增长 500%](http://social.kernel.org/) ⭐️ 7.0/10

Linux 稳定版内核维护者 Greg Kroah-Hartman 于 12 月 8 日在 social.kernel.org 表示，2026 年 Linux 内核接受的变更比 2025 年增加 40%，Bug 修复增加 200%，安全修复增加 500%，维护者面临很大压力。相关数据出自他 12 月 9 日在日本开源峰会发表的主题演讲幻灯片，演讲题为“Linux in the Land of LLMs”。该消息经 Telegram 频道转述，具体统计口径与数据尚未得到独立核实。

telegram · zaihuapd · 12月9日 18:35

**「背景」** Greg Kroah-Hartman 是 Linux 内核稳定版（stable）分支的主要维护者，也是 Linux 基金会的研究员，长期负责将修复与安全补丁回合并发布到各稳定版本。他于 2026 年 12 月 9 日在东京举行的开源峰会日本站（Open Source Summit Japan）发表主题演讲，题为“Linux in the Land of LLMs”，相关数据此前已发布在 social.kernel.org 上。该演讲将内核变更、Bug 修复与安全修复的激增与 LLM 参与内核开发联系起来，但具体统计口径与验证情况在现有材料中尚不明确。

**「影响」** 若这些数字得到确认，最直接受影响的是 Linux 稳定版维护者与 staging 等子系统的审核者：他们需要在变更量激增的情况下维持审查质量。Kroah-Hartman 此后已对 drivers/staging 中 LLM 生成的补丁采取限制性政策，仅对真实安全修复保留例外，显示维护压力正转化为具体的准入规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ossjapan2026.sched.com/event/2aekw/keynote-linux-in-the-land-of-llms-greg-kroah-hartman-linux-kernel-maintainer-fellow-the-linux-foundation">OSS Japan + ALS + ELC Asia 2026: Keynote: Linux in the Land ...</a></li>
<li><a href="https://www.youtube.com/watch?v=_MwMLPmMccs">Keynote: Linux in the Land of LLMs - Greg Kroah-Hartman ... OSS Japan + ALS + ELC Asia 2026: Keynote: Greg Kroah-Hartman ... Linux kernel security fixes are up 500% this year, and AI is why Keynote: Linux in the Land of LLMs - Greg Kroah-Hartman ... Linux in the Land of LLMs Linux Kernel Security Fixes Up 500% in 2026, Stable ...</a></li>
<li><a href="https://www.phoronix.com/news/Linux-Staging-Reject-LLMs">Linux&#x27;s Staging Area To Now Reject LLM-Generated Patches ...</a></li>
<li><a href="https://freenode.net/article/kernel-staging-maintainer-will-reject-llm-generated-patches">Kernel staging maintainer will reject LLM-generated patches</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#open-source`, `#security`, `#llm`, `#software-maintenance`

---