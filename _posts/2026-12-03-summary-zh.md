---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 22 条内容中筛选出 6 条重要资讯。

---

**财经新闻**
1. [两办发文：探索延长义务教育年限](#item-finance-news-1) ⭐️ 8.0/10

**科技新闻**
1. [八家科技巨头联合支持 NIST 后量子密码标准](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 模型可经 Bedrock 在客户自有数据中心运行](#item-tech-news-2) ⭐️ 7.0/10
3. [欧盟实施 AI“脱衣”应用禁令，最高罚全球年营业额 7%](#item-tech-news-3) ⭐️ 7.0/10
4. [马克龙巴黎召集欧洲工业巨头联手发展 AI](#item-tech-news-4) ⭐️ 7.0/10
5. [特斯拉因内存带宽问题取消 AI 4.5 车载芯片](#item-tech-news-5) ⭐️ 7.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [两办发文：探索延长义务教育年限](https://www.gov.cn/zhengce/202612/content_7087837.htm) ⭐️ 8.0/10

中共中央办公厅、国务院办公厅发布《关于深入推进基础教育高质量发展的意见》，提出探索延长义务教育年限，并设定到 2030 年免费教育范围稳步扩大、普通高中学位供给持续增加，到 2035 年全面建成高质量基础教育体系的目标。

telegram · zaihuapd · 12月3日 09:54

**「背景」** 中国目前实行九年义务教育，即小学和初中阶段免学费、强制入学；此次文件属于方向性部署，延长年限仍处“探索”阶段，尚未公布具体年限或实施时间表。

**「影响」** 若延长义务教育年限落地，相关学段的家庭学费负担和入学安排将受影响，地方财政教育支出结构也可能随之调整，但具体范围取决于后续配套方案。

**标签**: `#education policy`, `#compulsory education`, `#China policy`, `#public services`, `#fiscal spending`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [八家科技巨头联合支持 NIST 后量子密码标准](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府指导意见，敦促各组织机构采用美国国家标准与技术研究院（NIST）的后量子密码学（PQC）标准算法，并尽快加快迁移进程，同时表示正努力支持各机构和政府在互联网上实施这一变革。声明发布之际，美国国家安全局于 12 月 1 日发布网络安全公告，建议国家安全系统运营方立即加速向 PQC 迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 解读称，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡方案，ML-DSA 和 ML-KEM 才是最终迁移目标。

telegram · zaihuapd · 12月3日 12:50

**「背景」** 后量子密码学（PQC）旨在采用能够抵御未来量子计算机攻击的算法，替代当前广泛使用的公钥密码体系。美国国家标准与技术研究院（NIST）此前已发布 PQC 标准，为算法选型提供依据。此次八家科技公司联合声明的直接背景，是美国政府及国家安全局推动各组织加速迁移，而现有 256 位椭圆曲线等算法被认为不再满足长期安全要求。

**「影响」** 对使用 TLS 和数字签名的组织而言，迁移重点将转向 ML-KEM 与 ML-DSA，P-256、Ed25519 等 256 位曲线被排除，RSA 3072 与 P-384 仅作过渡；同时需清点密码资产、升级至 TLS 1.3 并建立支持 PQC 的证书颁发机构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post-quantum cryptography</a></li>
<li><a href="https://officechai.com/ai/anthropic-openai-google-microsoft-apple-amazon-cloudflare-and-oracle-back-us-government-call-to-accelerate-post-quantum-cryptography-migration/">Anthropic, OpenAI, Google, Microsoft, Apple, Amazon ...</a></li>
<li><a href="https://cybersecuritynews.com/nsa-post-quantum-cryptography/">NSA Urges Immediate Shift to Post-Quantum Cryptography to ...</a></li>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post-Quantum</a></li>
<li><a href="https://quantumcomputingreport.com/nsa-advises-immediate-acceleration-of-post-quantum-cryptography-transition-ahead-of-2027-cnsa-2-0-procurement-mandate/">NSA Advises Immediate Acceleration of Post-Quantum ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security`, `#NIST standards`, `#industry collaboration`, `#cryptography migration`

---

<a id="item-tech-news-2"></a>
### [OpenAI 模型可经 Bedrock 在客户自有数据中心运行](https://x.com/OpenAI/status/2128193948124619259) ⭐️ 7.0/10

OpenAI 于 12 月 2 日宣布，客户现可借助 AWS AI Factories，通过 Amazon Bedrock 在自有数据中心运行 OpenAI 模型。亚马逊云科技负责搭建和运营专用基础设施，模型推理在客户的安全边界内完成，客户可继续沿用其在 AWS 区域使用的 Amazon Bedrock API。这一组合让对数据驻留和合规有严格要求的企业能够在自有设施内完成推理，同时保持与云端一致的接口体验。公告未披露支持的具体模型、可用区域、定价或性能数据。

telegram · zaihuapd · 12月3日 03:49

**「背景」** AWS AI Factories 是亚马逊云科技提供的专用 AI 基础设施服务，由 AWS 负责搭建和运营，客户提供机房、电力与冷却设施。据外部报道，该服务于 2025 年 12 月 2 日推出，而本次 OpenAI 与 Anthropic 模型接入则发生在一年后的 2026 年 12 月 2 日，并借 AWS re:Invent 大会公布。此前企业若要在自有数据中心运行前沿大模型，通常缺乏云厂商托管的标准化路径，此次通过 Amazon Bedrock API 复用区域云上的调用方式，降低了本地部署的适配成本。

**「影响」** 对受数据驻留和合规约束的企业与政府机构而言，这意味着可在自有数据中心内完成 OpenAI 模型推理，同时继续沿用熟悉的 Amazon Bedrock API，无需将数据送出安全边界。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/damogallagher/aws-ai-factories-now-run-claude-and-openai-models-on-prem-what-is-stated-5ejb">AWS AI Factories Now Run Claude and OpenAI Models On-Prem...</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on-premises... | TechCrunch</a></li>
<li><a href="https://dealroom.co/news/177644-aws-puts-anthropic-s-claude-in-customer-data-centres-for-first-time/">AWS puts Anthropic&#x27;s Claude in customer data centres for first time</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/">Introducing AWS AI Factories</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-data-centers-ai-factories">AI Factories: AWS brings AI infrastructure directly to ...</a></li>

</ul>
</details>

**标签**: `#openai`, `#amazon-bedrock`, `#aws`, `#on-premises-ai`, `#enterprise-ai`

---

<a id="item-tech-news-3"></a>
### [欧盟实施 AI“脱衣”应用禁令，最高罚全球年营业额 7%](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply) ⭐️ 7.0/10

欧盟已开始实施针对 AI“脱衣”应用的禁令：自 2026 年 12 月 2 日起，禁止将用于在未经当事人同意的情况下生成裸照的 AI 系统投放欧盟市场，也禁止在欧盟境内启用或使用这类系统。违规者最高可被处以 3500 万欧元罚款，企业罚款最高可达其全球年营业额的 7%。该消息由欧盟委员会发布，属于欧盟 AI 监管框架下的具体执法动作。

telegram · zaihuapd · 12月3日 09:19

**「背景」** 欧盟《人工智能法案》（AI Act）按风险分级监管 AI 系统，此次生效的是其中针对生成未经同意的性化或私密内容（包括“脱衣”应用和儿童性虐待材料）的禁令条款。该禁令自 2026 年 12 月 2 日起适用，禁止此类 AI 系统投放欧盟市场，也禁止在欧盟境内启用或使用。违规最高可罚 3500 万欧元，企业最高可达全球年营业额的 7%。

**「影响」** 面向欧盟市场提供图像生成或“脱衣”类功能的 AI 系统供应商需在 2026 年 12 月 2 日前完成合规评估与功能下线，否则可能面临最高 3500 万欧元或全球年营业额 7%的罚款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply">EU ban on AI ‘nudification&#x27; apps starts to apply</a></li>
<li><a href="https://commission.europa.eu/news-and-media/news/ai-act-ban-nudification-apps-starts-applying-2026-12-02_en">AI Act ban on nudification apps starts applying - European ...</a></li>
<li><a href="https://casrai.org/news/eu-ai-act-nudification-ban-applies-2026">EU Bans AI Nudification Apps From 2 December — CASRAI</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#EU policy`, `#AI safety`, `#compliance`, `#generative AI`

---

<a id="item-tech-news-4"></a>
### [马克龙巴黎召集欧洲工业巨头联手发展 AI](https://www.bloomberg.com/news/articles/2026-12-02/macron-rallies-european-firms-to-challenge-us-and-china-in-ai) ⭐️ 7.0/10

法国总统马克龙周三在巴黎召集阿斯麦（ASML）、西门子、空客等欧洲大型科技与工业企业的高管，与欧洲政界人士会面，动员各方为发展人工智能投入资源，以减少欧洲在技术上对美国和中国依赖。此次行动旨在推广欧洲本土技术供应商，并重点推介法国 AI 模型公司 Mistral AI 及其企业客户。报道未披露具体投资金额、时间表或参与企业的承诺细节，事件性质更接近高层战略动员而非技术突破。

telegram · zaihuapd · 12月3日 10:33

**「背景」** 欧洲长期在 AI 基础模型和算力上依赖美国和中国供应商，欧盟及成员国近年多次提出“技术主权”目标，试图扶持本土替代方案。法国此前已通过 Mistral AI 等公司布局本土大模型，并推动欧洲层面的 AI 投资协调。此次巴黎会议延续了这一政策方向，将工业巨头与 AI 供应商对接，以具体项目形式推进。

**「影响」** 对欧洲本土 AI 供应商而言，此次动员可能强化 Mistral AI 作为政企合作核心厂商的地位；该公司此前已获 30 亿欧元融资，并推出区域内推理等主权 AI 能力。不过，此次会议属战略层面号召，尚未公布具体投资金额或采购承诺，实际落地效果仍待观察。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/aerospace-defense/european-leaders-back-industrial-ai-projects-paris-tech-summit-2026-12-02/">European leaders back industrial AI projects at Paris tech summit</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-02/macron-rallies-european-firms-to-challenge-us-and-china-in-ai">Macron Rallies European Firms to Challenge US and China in AI</a></li>
<li><a href="https://www.euronews.com/2026/12/03/eight-european-groups-agree-in-paris-to-collaborate-to-win-the-ai-race">Eight European groups agree in Paris to collaborate to &#x27;win ...</a></li>
<li><a href="https://presenc.ai/research/mistral-and-european-ai-sovereignty-2026">Mistral and European AI Sovereignty 2026 - Presenc AI</a></li>
<li><a href="https://techcrunch.com/2026/09/08/mistral-raises-e3b-as-sovereign-ai-becomes-big-business/">Mistral raises €3B as sovereign AI becomes big business</a></li>
<li><a href="https://mistral.ai/news/regional-inference-open-models-new-compute/">In-region inference, open models, and new European ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Europe`, `#AI industry`, `#Mistral AI`, `#technology sovereignty`

---

<a id="item-tech-news-5"></a>
### [特斯拉因内存带宽问题取消 AI 4.5 车载芯片](https://www.theinformation.com/articles/tesla-cancels-ai-chip-vehicles-leaving-gap-hardware-roadmap) ⭐️ 7.0/10

据 The Information 报道，特斯拉已取消下一代完全自动驾驶芯片 AI 4.5。马斯克因开发中遇到内存带宽问题决定放弃该芯片，特斯拉需要重新考虑车载硬件策略。就在约 10 天前，马斯克刚公开下调该芯片的内存规格，称由于内存价格高企，特斯拉将把单颗芯片的计划配套内存容量从 32 GB 降至 24 GB。该消息目前来自对一篇付费报道的简要转述，尚无独立验证，具体技术细节有限。

telegram · zaihuapd · 12月3日 11:40

**「背景」** 特斯拉当前量产车型搭载的是 AI4 车载计算平台，AI4.5 原本是其面向完全自动驾驶（FSD）的下一代迭代芯片。车载 AI 芯片需要在有限功耗与散热条件下实时处理多路摄像头数据，内存带宽往往比峰值算力更直接地决定推理吞吐，因此带宽不足会限制传感器数据供给和模型规模。据 The Information 报道，特斯拉正是在 AI4.5 开发过程中遇到内存带宽问题后取消该项目，而马斯克此前已因内存价格高企将该芯片的单颗配套内存从 32 GB 下调至 24 GB。

**「影响」** 特斯拉现有车型将继续沿用 AI4 硬件，短期内无法获得 AI4.5 带来的算力与内存升级，其完全自动驾驶硬件路线图出现空档。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.channelnewsasia.com/business/tesla-scraps-ai45-chip-over-memory-bandwidth-issues-information-reports-6600756">Tesla scraps AI4.5 chip over memory bandwidth issues, The ...</a></li>
<li><a href="https://www.gate.com/news/detail/tesla-cancels-next-gen-ai45-chip-project-over-memory-bandwidth-issues-26032838">Tesla Cancels Next-Gen AI4.5 Chip Project Over Memory ...</a></li>
<li><a href="https://www.ainvest.com/news/memory-bill-tesla-canceled-car-chip-2612/">The Memory Bill Behind Tesla&#x27;s Canceled Car Chip | AInvest</a></li>
<li><a href="https://www.gate.com/news/detail/tesla-cancels-next-gen-ai45-chip-project-over-memory-bandwidth-issues-26032838">Tesla Cancels Next-Gen AI4.5 Chip Project Over Memory ...</a></li>
<li><a href="https://www.ainvest.com/news/memory-bill-tesla-canceled-car-chip-2612/">The Memory Bill Behind Tesla&#x27;s Canceled Car Chip | AInvest</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#automotive chips`, `#memory bandwidth`, `#Tesla`, `#hardware roadmap`

---