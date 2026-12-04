---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 23 条内容中筛选出 7 条重要资讯。

---

**科技财经**
1. [亚马逊云科技推出新款自研芯片，进军低延迟计算领域](#item-tech-finance-1) ⭐️ 6.0/10

**财经新闻**
1. [特朗普签署法案放宽电力设施监管](#item-finance-news-1) ⭐️ 7.0/10

**科技新闻**
1. [MiniMax M4 发布：2.74 万亿参数、100 万 token 上下文](#item-tech-news-1) ⭐️ 8.0/10
2. [千问开源 Qwen4-35B-A3B 多模态 MoE 模型](#item-tech-news-2) ⭐️ 8.0/10
3. [Chrome 将于 2027 年停止信任 ECDSA P-256 证书](#item-tech-news-3) ⭐️ 8.0/10
4. [工信部拟以强制性国标禁止人形机器人诱导情感依赖](#item-tech-news-4) ⭐️ 7.0/10
5. [谷歌搜索向全球订阅用户推送 Gemini 4 Neon](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技财经

<a id="item-tech-finance-1"></a>
### [亚马逊云科技推出新款自研芯片，进军低延迟计算领域](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 6.0/10

Semianalysis 预告了 AWS Re:Invent 2026 大会的回顾内容，涵盖亚马逊新发布的 Trainium3SR、Trainium4、Graviton5 和 Ergo 芯片，以及亚马逊进入低延迟计算领域。所提供的内容未包含这些芯片的性能、规模或定价数据。

rss · Semianalysis · 12月4日 12:01

**「背景」** AWS 在 2026 年 12 月 1 日的 re:Invent 大会上发布了自研芯片更新，包括将 Trainium3 与一款基于 SRAM 的新芯片搭配、用于加速 AI 推理的 Trainium3SR，以及六款 Graviton5 实例和 Nitro v7；据 aistackcurrent 报道，AWS 还披露其定制芯片年化收入规模超过 250 亿美元，并称 Trainium4 目标在 2027 年下半年实现 10 倍算力提升。

**「影响」** 亚马逊扩大自研芯片阵容，意味着其云客户未来在训练和推理 AI 模型时可能多一个英伟达之外的选项；据工具结果，Anthropic 和 OpenAI 已承诺使用大量 Trainium 未来产能。不过现有信息未披露新芯片的性能、价格或规模，具体影响尚无法评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip">Amazon’s Trainium3SR, Trainium4, Graviton5, and Nitro v7 ...</a></li>
<li><a href="https://www.aistackcurrent.com/news/aws-trainium3sr-trainium4-10x-graviton5-nitro-v7-silicon/">AWS unveils Trainium3SR SRAM decode chip, upgrades Trainium4 ...</a></li>
<li><a href="https://www.linkedin.com/posts/tokenandoai_amazon-seeks-to-offload-8bn-of-nvidia-chips-activity-7511691734905503745-pglX">Amazon seeks to offload $8bn of Nvidia chips to investors | Tokenando</a></li>
<li><a href="https://introl.com/blog/amazon-trainium3-aws-nvidia-ai-chip-competition-2025">Amazon &#x27;s Trainium3 throws down the gauntlet in the AI chip</a></li>

</ul>
</details>

**标签**: `#Amazon AWS`, `#semiconductors`, `#cloud computing`, `#AI chips`, `#custom silicon`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案放宽电力设施监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

美国总统特朗普签署「两党减负与就业法案」，放宽发电站、输电网和管道等基础设施的建设与维护监管，缩短环境审查和许可时间，并原则上禁止后续政府干预已获批项目；数据中心运营商须承担全部输电费用。特朗普称美国将赶上中国。

telegram · zaihuapd · 12月4日 09:20

**「背景」** 该法案名为「两党减负与就业法案」，签署前，发电站、输电网和管道等基础设施的建设与维护须经过环境审查和许可程序。

**「影响」** 根据该法案，数据中心运营商须承担全部输电费用，这可能推高其用电成本；发电站、输电网和管道项目则因环境审查和许可时间缩短而面临更快的审批流程。

**标签**: `#energy policy`, `#permitting reform`, `#infrastructure`, `#data centers`, `#regulation`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [MiniMax M4 发布：2.74 万亿参数、100 万 token 上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4，总参数 2.74 万亿，每个 token 激活 660 亿参数，上下文窗口达 100 万 token。官方称 M4 在长周期编程和智能体任务上位居开源模型前列，但模型权重尚未公布，相关性能数据均为厂商自报。在硬件适配方面，官方称 M4 在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，并称这一表现高于在 GB300 上运行的更小开源模型。

telegram · zaihuapd · 12月3日 23:09

**「背景」** 混合专家（MoE）架构通过稀疏激活控制推理成本：模型总参数量可以很大，但每个 token 只调用其中一部分专家。MiniMax 此前已在该路线上迭代多代模型，M4 延续这一思路，将总参数推至 2.74 万亿、每 token 激活 660 亿。原生多模态指模型从训练阶段即整合多种模态，而非在纯文本模型上外挂视觉等模块；100 万 token 上下文则面向长文档与长周期智能体任务。

**「影响」** 由于模型权重尚未公布，开发者目前无法直接下载或本地部署 M4，只能等待官方后续开放；其宣称的长周期编程与智能体性能及升腾 950DT 上的吞吐数据均为厂商自报，实际可用性仍待第三方验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://tproger.ru/news/minimax-anonsirovala-otkrytuyu-model-m4-na-2-74-trln-parametrov">MiniMax представила открытую MoE -модель M 4 на 2 , 74 трлн...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>

</ul>
</details>

**标签**: `#large language models`, `#mixture-of-experts`, `#multimodal AI`, `#long context`, `#model release`

---

<a id="item-tech-news-2"></a>
### [千问开源 Qwen4-35B-A3B 多模态 MoE 模型](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 8.0/10

12 月 4 日，千问团队在魔搭社区和 Hugging Face 开源了 Qwen4-35B-A3B 的模型权重，开发者可按 Apache 2.0 协议免费下载、部署和商用。该模型为原生多模态模型，采用混合专家（MoE）架构，支持百万词元上下文，每次推理激活 30 亿个参数。千问团队称，其量化版本可在单张显卡上运行。此次发布未附带基准测试成绩或详细技术说明，实际性能尚待独立验证。

telegram · zaihuapd · 12月4日 10:50

**「背景」** 混合专家（MoE）架构将模型拆分为多个专家网络，每次推理只激活其中一部分参数，从而在保持较大总参数规模的同时降低单次计算开销。千问系列此前已开源多种规模的稠密与 MoE 模型，其中包括 30B-A3B 这一档位，即总参数约 300 亿、每次激活约 30 亿参数。本次发布的 Qwen4-35B-A3B 延续该命名思路，并进一步定位为原生多模态模型。

**「影响」** 采用 Apache 2.0 协议意味着开发者可免费下载、部署并商用该模型权重，而量化版本可在单张显卡上运行，降低了多模态大模型的本地部署门槛。

<details><summary>参考链接</summary>
<ul>
<li>Qwen3 is the large language model series developed by Qwen ... - GitHub</li>
<li>All Models &amp; Pricing · Ai-商店</li>

</ul>
</details>

**标签**: `#open-source AI`, `#multimodal models`, `#mixture-of-experts`, `#Qwen`, `#model release`

---

<a id="item-tech-news-3"></a>
### [Chrome 将于 2027 年停止信任 ECDSA P-256 证书](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 安全团队于 12 月 3 日宣布，自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256 密钥的 CA，证书链挂在这类 CA 下的网站必须更换证书，否则访问时会显示全屏警告页。同日 Mozilla 表示，因美国国家安全局建议立即迁移后量子密码，Firefox 将调整密钥共享配置，在无法使用混合后量子方案时优先选择 P-384 而非 P-256。两项调整共同指向 PKI 生态向抗量子密码迁移的方向。

telegram · zaihuapd · 12月4日 14:27

**「背景」** ECDSA P-256（secp256r1）是当前 TLS 证书和密钥交换中广泛使用的椭圆曲线算法，大量 CA 根证书和中间证书依赖它签发。随着量子计算威胁受到重视，业界正推动向抗量子算法迁移，混合后量子密钥交换方案（如 ML-KEM 与 ECDHE 结合）已在主流浏览器和 CDN 中部署。Chrome 与 Mozilla 的最新调整正是在这一背景下，将传统椭圆曲线密钥逐步让位于更强的 P-384 及后量子方案。

**「影响范围」** 使用 ECDSA P-256 CA 签发证书的网站运营方需在 2027 年 3 月 15 日前完成换证，否则 Chrome 用户将看到全屏安全警告；Firefox 的密钥共享偏好调整则会影响依赖 P-256 的 TLS 配置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://joho-todai.com/en/firefox-quantum-resistant-cryptography-p384/">Firefox Accelerates Its Post-Quantum Transition and Will ...</a></li>
<li><a href="https://postquantum.com/security-pqc/rfc-10024-hybrid-mlkem-tls/">RFC 10024: Hybrid ML-KEM TLS 1.3 Standard Finalized</a></li>

</ul>
</details>

**标签**: `#TLS/PKI`, `#post-quantum cryptography`, `#Chrome`, `#Firefox`, `#certificate migration`

---

<a id="item-tech-news-4"></a>
### [工信部拟以强制性国标禁止人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部将就制定人形机器人强制性伦理国家标准公开征求意见，方案拟限制情感陪伴功能，并禁止机器人诱导用户产生情感依赖。拟议标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责。按方案，机器人开机期间须持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式。生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。

telegram · zaihuapd · 12月3日 21:04

**「背景」** 人形机器人与 AI 聊天机器人近年快速普及，情感陪伴成为重要卖点，但已有报道指出部分用户因此陷入情感依赖与使用成瘾，并在缺乏官方诊疗标准的情况下通过互助会寻求戒瘾。中国此前对这类新兴产品主要依靠一般性数据与算法监管，尚无专门针对人形机器人伦理的强制性国家标准。此次工信部拟议的标准若落地，将成为覆盖机器人全生命周期的强制性伦理规范。

**「影响」** 若该强制性国标按草案落地，面向中国市场的机器人厂商需重新设计情感陪伴功能、身份提示与数据生命周期流程，合规成本将前移至产品定义阶段；但标准仍处征求意见阶段，最终适用范围与强制力度尚不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jandan.net/p/124484">像是和毒贩做朋友：聊天 机 器 人 的 情 感 陷阱 - 煎蛋</a></li>
<li><a href="https://www.chinadaily.com.cn/a/202612/03/WS6b1149e5e4b03ebf851a0247.html">China proposes mandatory ethical rules for humanoid robots</a></li>
<li><a href="https://explainx.ai/blog/china-miit-humanoid-robot-ethics-emotional-dependence-draft-december-2026">China MIIT Humanoid Robot Ethics Draft: Emotional Dependence ...</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1375509.shtml">China’s MIIT proposes mandatory ethics standard barring ...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#humanoid robots`, `#robotics ethics`, `#data privacy`, `#standards`

---

<a id="item-tech-news-5"></a>
### [谷歌搜索向全球订阅用户推送 Gemini 4 Neon](https://x.com/Google/status/2128672364518887798) ⭐️ 7.0/10

12 月 4 日，谷歌宣布在搜索的 AI 模式中，开始向全球 Google AI Pro 和 Ultra 订阅用户推送 Gemini 4 Neon。订阅用户可在模型下拉菜单中选择该模型，用于处理较复杂、需要多步分析的问题。该公告未披露模型参数、基准测试成绩或与既有模型的性能对比，也未说明免费用户或其他地区用户是否以及何时可用。

telegram · zaihuapd · 12月4日 13:52

**「背景」** 谷歌搜索的 AI 模式是谷歌将 Gemini 前沿能力率先引入搜索的入口，谷歌曾表示会根据反馈把 AI 模式中的功能逐步迁移到核心搜索体验中。Gemini 4 Neon 是谷歌 DeepMind 推出的新模型，定位偏向企业、分析与科研类任务，在模型序列中位于面向日常快速任务的 Hydrogen 与面向最复杂任务的 Carbon 之间。据外部报道，Neon 是谷歌约一个月内发布的第四款新 Gemini 模型。

**「影响」** 全球 Google AI Pro 和 Ultra 订阅用户现在可在搜索 AI 模式的模型下拉菜单中直接选用 Gemini 4 Neon 处理多步复杂查询，无需切换到 Gemini 应用或 API。该模型此前已通过 Gemini API、Google AI Studio、Gemini 应用及 Google Antigravity 向付费订阅用户提供，此次接入搜索意味着订阅权益进一步覆盖谷歌核心搜索入口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/products-and-platforms/products/search/google-search-ai-mode-update/">AI Mode in Google Search : Updates from Google I/O 2025</a></li>
<li><a href="https://vff.ai/article/2026/11/19/introducing-gemini-4-neon">Google Launches Gemini 4 Neon for... | VFF - The signal in the noise</a></li>
<li><a href="https://takefiveai.com/p/google-ships-its-fourth-new-gemini-model-in-a-month">Google Gemini 4 Neon : Fourth New Gemini Model in a Month</a></li>
<li><a href="https://www.seroundtable.com/google-ai-mode-gemini-4-neon-42681.html">Gemini 4 Neon Now On Google AI Mode For Subscribers</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>

</ul>
</details>

**标签**: `#google`, `#gemini`, `#ai-search`, `#llm`, `#product-launch`

---