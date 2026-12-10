---
layout: default
title: "Horizon Summary: 2026-12-10 (ZH)"
date: 2026-12-10
lang: zh
---

> 从 20 条内容中筛选出 7 条重要资讯。

---

**财经新闻**
1. [恒大地产债权总额超万亿元，现金仅够覆盖约 0.036%](#item-finance-news-1) ⭐️ 8.0/10

**科技新闻**
1. [研究者称证明布尔函数对称 q 稳定性猜想并完成 Lean 4 验证](#item-tech-news-1) ⭐️ 8.0/10
2. [英 AI 安全研究所称 Kimi K3.1 Pro 网络攻击能力比肩 Claude Mythos 5](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 披露 ChatGPT 单次查询耗水约 0.97 毫升](#item-tech-news-3) ⭐️ 7.0/10
4. [谷歌 Ultra 订阅开放第三方编程工具独立额度](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI 发布 textGrain 文本水印论文](#item-tech-news-5) ⭐️ 7.0/10
6. [Kimi 将发首款 Flash 轻量模型，适配平头哥等国产芯片](#item-tech-news-6) ⭐️ 7.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [恒大地产债权总额超万亿元，现金仅够覆盖约 0.036%](https://www.caixin.com/2026-12-09/102513743.html) ⭐️ 8.0/10

恒大地产破产清算案首次债权人会议披露，已知债权人 7481 户、债权总额约 1.06 万亿元，而公司货币资金仅 3.84 亿元，只能覆盖约 0.036%的债权；管理人初步判定公司已资不抵债。

telegram · zaihuapd · 12月10日 15:00

**「背景」** 破产清算指法院接管企业、变卖资产后按顺序向债权人分配，清偿比例取决于可回收资产；恒大地产另有 3707.57 亿元对外债权，其中 98.2%为关联方债权，实际能收回多少及最终清偿率尚不明确。

**「影响」** 按现有现金测算，普通债权人可获清偿的比例极低，最终结果取决于关联方债权等资产的追收进展。

**标签**: `#China property`, `#bankruptcy`, `#corporate debt`, `#insolvency`, `#creditors`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究者称证明布尔函数对称 q 稳定性猜想并完成 Lean 4 验证](https://arxiv.org/abs/2612.11578) ⭐️ 8.0/10

Adel Javanmard、Vahab Mirrokni 和 David P. Woodruff 于 2026 年 12 月 7 日在 arXiv 发布论文，称证明了布尔函数对称 q 稳定性猜想在 q∈\[1/2,9\]、相关系数 ρ∈\[-1,1\] 时成立。论文称相关定理已用 Lean 4 完成形式化验证，代码发布在 google-research 的 GitHub 仓库。作者还表示 q=1/2 和 q=9 两个端点都已无法再放宽。该结果目前仅为作者声明，尚待同行评议与独立复核。

telegram · zaihuapd · 12月10日 16:30

**「背景」** 布尔函数稳定性猜想属于理论计算机科学与泛函分析交叉领域，研究布尔函数在噪声或相关扰动下与常数函数、坐标函数等极值函数之间的接近程度，q 稳定性是其中一类以指数 q 参数化的定量版本。该猜想此前主要围绕特定 q 值或区间被讨论，端点情形通常最难处理。Lean 4 是支持机器检查证明的交互式定理证明器，近年来被用于形式化组合数学与理论计算机科学结果，其验证可独立于作者的人工推导检查证明正确性。

**「影响」** 若该证明与 Lean 4 形式化经同行评审确认，研究布尔函数分析及 q 稳定性相关不等式的理论研究者将获得一个在 q∈\[1/2,9\] 区间内可直接引用的定理，且端点 q=1/2 与 q=9 的紧性意味着该区间无法再向外扩展。由于目前仅有作者声明、尚无独立验证，其实际影响仍待评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.11578">[2612.11578] A Proof of the Symmetric q-Stability Conjecture ...</a></li>
<li><a href="https://github.com/google-research/symmetric-q-stability-lean/tree/main/">The symmetric q-stability conjecture on [1/2, 9] in Lean 4</a></li>
<li><a href="https://leanweekly.news/">Lean Weekly</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Lean 4`, `#Boolean functions`, `#theoretical computer science`, `#arXiv`

---

<a id="item-tech-news-2"></a>
### [英 AI 安全研究所称 Kimi K3.1 Pro 网络攻击能力比肩 Claude Mythos 5](https://x.com/AISecurityInst/status/2130331607638872158) ⭐️ 8.0/10

英国 AI 安全研究所（AISI）称，月之暗面 Kimi K3.1 Pro 在三项新模拟网络攻击测试中表现与 Claude Mythos 5 相当，成为首个达到该攻击性网络能力水平的开放权重模型。测试按 API 原样进行，未越狱或修改，Kimi 未拒绝任何黑客任务。AISI 称，2026 年 6 月的闭源前沿能力已公开可用；Kimi 在 Doing Life 的 10 次尝试中 3 次完成，Mythos 5 为 2 次，更难测试中 Kimi 10 次成功 1 次。两者均未攻破 Zero Energy。AISI 提示测试无主动防御且尝试次数有限，不能排除小幅差异。

telegram · zaihuapd · 12月10日 18:00

**「背景」** 英国 AI 安全研究所（AISI）是英国政府设立的机构，负责在部署前评估前沿 AI 模型的能力与风险，其网络靶场测试用于衡量模型执行攻击性网络任务的水平。开放权重模型指参数可公开下载和自行部署的模型，此前在这类攻击性网络能力评估中通常落后于闭源前沿模型。AISI 已在其官方博客发布本次对比结果，称 Kimi K3.1 Pro 是首个达到该能力水平的开放权重模型。

**「影响」** 若该评估成立，Kimi K3.1 Pro 将成为首个在模拟攻击性网络任务上达到 Claude Mythos 5 水平的开放权重模型，意味着此前仅限闭源前沿模型的高端网络攻防能力已可被公开获取，直接抬高依赖模型访问门槛的防御方与平台方的风险基线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges">Kimi K 3 . 1 Pro performs comparably to Claude Mythos ... | AISI Work</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/09/open-source-china-ai-cyber-attacks-ai-security-institute">Chinese open-weight AI found to be as good at cyber-attacks ...</a></li>
<li><a href="https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges">Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#open-weight models`, `#cyber capability evaluation`, `#frontier models`, `#benchmarking`

---

<a id="item-tech-news-3"></a>
### [OpenAI 披露 ChatGPT 单次查询耗水约 0.97 毫升](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) ⭐️ 7.0/10

OpenAI 于 12 月 9 日发布报告，基于 2026 年 7 月 ChatGPT 和 Codex 的真实请求估算，单次查询平均在数据中心耗水约 0.97 毫升，美国站点发电环节平均另耗水 11 毫升。OpenAI 同时称，3 月至 7 月单次查询平均耗电下降 27%，数据中心平均耗水下降 49%。不过这些数据只覆盖略多于四分之一的推理算力，不含训练、API 流量和芯片制造，因此不能代表 ChatGPT 整体或 OpenAI 全部业务的资源消耗。

telegram · zaihuapd · 12月10日 09:50

**「背景」** AI 模型及其数据中心消耗多少电力和水资源，一直是外界争论激烈的话题，但科技公司此前很少公开单次请求级别的可量化数据。OpenAI 此次发布研究，估算回答 ChatGPT 和 Codex 查询所消耗的能源、水资源与排放，并说明了方法论和局限。

**「影响」** 对关注 AI 环境足迹的读者而言，这是 OpenAI 首次给出可核对的单次查询耗水与耗电口径，但数据仅覆盖略多于四分之一的推理算力，且不含训练、API 流量与芯片制造，因此不能直接外推为 ChatGPT 整体或 AI 行业的资源消耗水平。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/how-much-water-and-electricity-does-ai-use/">How much water and electricity does AI use? - OpenAI</a></li>
<li><a href="https://www.sbs.com.au/news/article/chatgpt-energy-water-consumption/4bdrsf4ak">How much energy and water does your ChatGPT query use? OpenAI ...</a></li>
<li>How much water and electricity does AI use? | OpenAI</li>
<li>OpenAI Says a ChatGPT Query Uses a Sesame Seed&#x27;s Worth of Water, but a New Study Warns of Bigger Problems - Benzinga</li>
<li>30 million ChatGPT queries equal one shower&#x27;s worth of water, says OpenAI | Tech News - Business Standard</li>

</ul>
</details>

**标签**: `#AI 基础设施`, `#数据中心`, `#能耗与水资源`, `#OpenAI`, `#可持续性`

---

<a id="item-tech-news-4"></a>
### [谷歌 Ultra 订阅开放第三方编程工具独立额度](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents) ⭐️ 7.0/10

Google DeepMind 宣布启动一项为期 30 天的试点，允许 Google AI Ultra 订阅用户在第三方编程智能体中直接调用 Gemini 4 模型，以收集开发者反馈。第三方工具使用单独的月度额度池，不占用 Antigravity、Gemini 应用和 AI Studio 的现有额度。首批支持 Amp、Vercel 旗下 fx、Hermes Agent、omp、OpenClaw、OpenCode 和 Pi，试点截至 2027 年 1 月 9 日。可用模型为 Gemini 4 Neon、Carbon、Hydrogen 及 Gemini 3.5 Flash-Lite。该试点仅限个人 Gmail 账户，AI Pro、Plus、Workspace 及企业版暂不支持；谷歌表示重度编码仍首推用量上限最高的 Antigravity。

telegram · zaihuapd · 12月10日 12:36

**「背景」** Google AI Ultra 是谷歌面向重度 AI 用户的高阶订阅档位，此前其 Gemini 模型额度主要绑定在 Antigravity、Gemini 应用和 AI Studio 等谷歌自有入口。第三方编程智能体（如 Amp、OpenCode 等）通常需要开发者自行配置 API 密钥或按量付费，无法直接复用订阅额度。此次试点正是尝试把订阅权益延伸到外部编码工具，并以独立额度池的方式与自有产品用量分开计算。

**「影响」** 对使用 Amp、fx、Hermes Agent、omp、OpenClaw、OpenCode 或 Pi 的 Google AI Ultra 个人订阅者而言，试点期内可在这些工具中直接调用 Gemini 4 模型，且消耗独立的月度额度，不会挤占 Antigravity、Gemini 应用和 AI Studio 的现有配额。不过该试点仅限个人 Gmail 账户，AI Pro、Plus、Workspace 及企业版用户暂无法使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/">Use your Google AI Ultra plan in eligible coding agents</a></li>
<li><a href="https://jetstream.blog/en/google-ai-ultra-third-party-coding-agents-pilot-20270109/">Google AI Ultra Third - Party Coding Agents Pilot Launches...</a></li>
<li><a href="https://aistudio.google.com/docs/google-ai-plan-in-other-apps">Use your Google AI Ultra plan in eligible coding agents - Gemini API</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/">Use your Google AI Ultra plan in eligible coding agents</a></li>
<li><a href="https://aistudio.google.com/docs/google-ai-plan-in-other-apps">Use your Google AI Ultra plan in eligible coding agents ...</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#Google Gemini`, `#developer tools`, `#subscription pricing`, `#AI industry`

---

<a id="item-tech-news-5"></a>
### [OpenAI 发布 textGrain 文本水印论文](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 7.0/10

OpenAI 联合宾夕法尼亚大学和耶鲁大学研究人员发布论文，介绍名为 textGrain 的文本水印技术。测试显示，未经编辑的 GPT-5.4 水印文本检测率约为 90%，在随机删除 20% 单词后降至 47.26%，但仍高于 SynthID-Text 和 TextSeal。该技术已在欧盟地区用于符合条件的 ChatGPT 与 Codex 文本输出，API 客户也可在受支持模型上自愿开启。

telegram · zaihuapd · 12月10日 14:30

**「背景」** 文本水印通过在语言模型生成文本时嵌入可检测的统计信号，使第三方能够判断一段文字是否由模型生成，是 AI 内容溯源与真实性验证的重要技术路径。textGrain 是一种“熵校准”的无偏水印方法，其核心思路是把采样熵的平均损失作为显式、可调的预算，从而在可检测性与文本质量之间取得平衡。据检索到的资料，OpenAI 于 2026 年 10 月 5 日发布相关博客文章，随后公开了描述 textGrain 数学细节的技术报告，并在 arXiv 上发布了题为《Entropy-Calibrated Watermarking for Language Model Text》的论文。

**「影响」** 欧盟地区符合条件的 ChatGPT 与 Codex 文本输出现已默认嵌入不可见水印，API 客户可在受支持模型上自愿开启，这意味着相关用户生成内容的可追溯性将默认提高。

<details><summary>参考链接</summary>
<ul>
<li>[PDF] textGrain: Entropy-Calibrated Watermarking for Language Model ...</li>
<li>Entropy-Calibrated Watermarking for Language Model Text - arXiv</li>
<li>textGrain: Entropy-Calibrated Watermarking for Language Model ...</li>
<li>Our approach to EU text provenance rules | OpenAI</li>
<li>OpenAI Text Watermark: ChatGPT EU Rollout and textGrain | CellCog</li>
<li>ChatGPT Text in the EU Now Carries a Watermark: What OpenAI’s textGrain Code Shows</li>

</ul>
</details>

**标签**: `#AI watermarking`, `#OpenAI`, `#content provenance`, `#LLM research`, `#AI policy`

---

<a id="item-tech-news-6"></a>
### [Kimi 将发首款 Flash 轻量模型，适配平头哥等国产芯片](https://m.weibo.cn/status/RvjC8rgdD) ⭐️ 7.0/10

据《晚点 LatePost》独家报道，月之暗面（Kimi）近期将发布首款轻量级 Flash 模型，目前已有体验版。该模型的激活参数仅为旗舰 K3.1 Pro 的几分之一；K3.1 Pro 总参数为 2.8 万亿、激活参数为 1040 亿。新模型的目标是对标 DeepSeek 同类模型的推理速度与低成本，并尽可能保留 K3 的核心能力。该模型已完成阿里平头哥等国产芯片的推理适配，也能在英伟达 H 系列芯片上高效运行，从而腾出更多 B 系列算力用于训练下一代旗舰模型。上述信息来自二手转述的报道，具体规格与性能尚未得到官方确认。

telegram · zaihuapd · 12月10日 18:49

**「背景」** 月之暗面（Moonshot AI）是 Kimi 智能助手的开发方，其旗舰模型 K3 总参数达 2.8 万亿，支持原生视觉与 100 万 token 上下文窗口，并通过 API 按输入、输出 token 计费。在轻量模型方面，DeepSeek 等厂商已推出主打推理速度与低成本的同类产品，成为此次 Kimi Flash 模型的直接对标对象。与此同时，国产 AI 芯片（如阿里平头哥）正逐步进入大模型推理适配环节，以缓解高端英伟达算力紧张的问题。

**「影响」** 若该 Flash 模型如期发布并完成平头哥等国产芯片的推理适配，国内开发者将能在国产算力上以更低成本、更快速度调用 Kimi 轻量模型，同时月之暗面可把更多英伟达 B 系列算力留给下一代旗舰训练。不过相关规格与适配效果目前仅来自《晚点 LatePost》的二手报道，尚无官方基准数据佐证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kimi.moonshot.cn/?ref=ai-bar.cn">Kimi .ai - 会 推 理 解析，能深度思考的AI助手</a></li>
<li><a href="https://www.kimi.ai/ru/ai-models/kimi-k3">Kimi K3: открытая модель 2.8T для кода и работы со знаниями</a></li>
<li><a href="https://platform.kimi.com/docs/pricing/chat">模 型 推 理 价格说明 - Kimi API 开放 平 台</a></li>

</ul>
</details>

**标签**: `#LLM inference`, `#Kimi/Moonshot`, `#domestic AI chips`, `#model efficiency`, `#AI hardware`

---