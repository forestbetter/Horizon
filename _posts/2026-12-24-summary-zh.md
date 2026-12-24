---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> 从 21 条内容中筛选出 4 条重要资讯。

---

**财经新闻**
1. [国家发改委就虚拟货币“挖矿”释义公开征求意见](#item-finance-news-1) ⭐️ 7.0/10
2. [美国称中美贸易休战协议延长六个月至 2027 年 7 月 10 日](#item-finance-news-2) ⭐️ 7.0/10

**科技新闻**
1. [苹果修复证书验证漏洞，可致流量被截获](#item-tech-news-1) ⭐️ 8.0/10
2. [智谱 GLM-5.4 开源：Loop Transformer 旗舰模型](#item-tech-news-2) ⭐️ 7.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [国家发改委就虚拟货币“挖矿”释义公开征求意见](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

国家发展改革委会同有关部门起草通知，拟明确虚拟货币“挖矿”活动的释义，并于 2026 年 12 月 22 日至 2027 年 1 月 21 日公开征求意见。征求意见稿拟将“矿机”进口、生产、销售、使用、维修，“矿池”搭建、运营以及“挖矿”程序运行等纳入范围。

telegram · zaihuapd · 12月23日 19:20

**「背景」** 该释义对应《产业结构调整指导目录（2024 年本）》相关条款，目的是防范和处置虚拟货币风险；目前仍属征求意见稿，尚未正式实施。

**标签**: `#cryptocurrency`, `#China regulation`, `#mining`, `#industrial policy`, `#public consultation`

---

<a id="item-finance-news-2"></a>
### [美国称中美贸易休战协议延长六个月至 2027 年 7 月 10 日](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

美国财政部长贝森特 12 月 23 日宣布，中美已同意将 2025 年 10 月达成的釜山贸易协议再延长六个月，至 2027 年 7 月 10 日；中方暂未证实这一说法。

telegram · zaihuapd · 12月24日 09:32

**「背景」** 釜山协议于 2025 年 10 月达成，结束了此前双方关税升至三位数、中国稀土及磁材等关键矿产出口一度中断的贸易战；协议内容包括美方维持高关税冻结、中方暂缓稀土出口管制并增加采购美国农产品。该协议原定今年 9 月延期至 2027 年 1 月，此次再延长六个月。

**「影响」** 若延期生效，依赖中美贸易的出口商和稀土等关键材料的下游制造商可继续按较低关税和放宽的出口限制安排采购，但中方尚未证实，且特朗普是否签署国会通过的对华芯片出口限制法案仍不确定，相关企业面临的政策风险并未消除。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/china/us-china-agree-6-month-extension-busan-trade-pact-2026-12-23/">US and China agree on 6-month extension of Busan trade pact</a></li>
<li><a href="https://www.afr.com/world/north-america/us-and-china-agree-six-month-extension-of-busan-trade-pact-20261224-p61olz">US and China agree six-month extension of Busan trade pact</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/22/explainer-us-export-controls-bill-trump-china-eu-unhappy">Why are China and the EU unhappy about a US law to restrict ...</a></li>
<li><a href="https://www.reuters.com/world/us-house-vote-sweeping-chips-export-control-legislation-2026-12-21/">US House approves broad chips export-control legislation ...</a></li>
<li><a href="https://www.reuters.com/world/china/new-us-chip-bill-threatens-widen-tech-war-pain-suppliers-allies-2026-12-22/">New US chip bill threatens to widen tech war pain to ...</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#tariffs`, `#trade policy`, `#rare earths`, `#export controls`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [苹果修复证书验证漏洞，可致流量被截获](https://support.apple.com/en-mide/150287) ⭐️ 8.0/10

苹果于 12 月 21 日发布覆盖多类设备的系统更新，修复证书验证漏洞 CVE-2026-114015。苹果表示，处于特权网络位置的攻击者可能利用该漏洞截获网络流量，新版本通过改进证书验证机制予以修复。该漏洞影响 27.3.1 之前的 iOS 和 macOS 版本。次日，有 GitHub 用户向开源代理工具 mitmproxy 提交 \#8731 号拉取请求，拟加入对该漏洞的支持，相关内容称攻击者可借此对受影响版本实施中间人攻击。鉴于已出现针对该漏洞的工具化利用尝试，建议受影响用户将系统升级至最新安全版本。

telegram · zaihuapd · 12月23日 23:58

**「背景」** 证书验证是 TLS 等加密连接建立信任的基础，客户端需确认服务器证书由受信任机构签发且与目标主机匹配。若验证逻辑存在缺陷，处于网络路径上的攻击者可能伪造证书并解密或篡改流量，即中间人攻击。mitmproxy 是常用的开源代理与流量分析工具，其拉取请求通常用于扩展对特定场景或漏洞的支持。

**「影响」** 运行 27.3.1 之前 iOS 或 macOS 版本的用户在公共或不可信网络中面临流量被截获的风险，应尽快升级至最新安全版本。

**标签**: `#security`, `#Apple`, `#iOS`, `#macOS`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [智谱 GLM-5.4 开源：Loop Transformer 旗舰模型](http://z.ai/) ⭐️ 7.0/10

截至 12 月 23 日，智谱（Z.ai）已在 Hugging Face 上线 GLM-5.4，这是其首个基于 Loop Transformer 架构的旗舰模型，官方称其智能水平可比肩 2 万亿至 3 万亿参数模型。官方将其定位为「泛化编程」的起点，即以代码为底座解决更广泛的任务。本地部署支持 SGLang、vLLM、TokenSpeed 和 Transformers，也可直接调用 Z.ai 平台 API；Hugging Face Jobs 支持微调、批量推理、跑基准测试和生成 4-bit 量化版本。上述能力对标说法来自厂商，目前尚无公开基准测试、权重细节或独立评测佐证。

telegram · zaihuapd · 12月23日 22:53

**「背景」** Loop Transformer 是一种通过循环复用部分网络层来增加有效计算深度的架构思路，与单纯堆叠更多参数不同。智谱此前已发布 GLM-5 系列模型，GLM-5.4 被定位为以代码为底座、面向更广泛任务的“泛化编程”起点。第三方资料称该模型为约 750B 规模的 Loop Transformer，并提到 1M 上下文等规格，但这些细节未在原始发布信息中给出，需以官方模型卡为准。

**「影响」** 对开发者而言，GLM-5.4 已提供 SGLang、vLLM、TokenSpeed、Transformers 及 Z.ai API 等接入路径，并可通过 Hugging Face Jobs 进行微调、批量推理和生成 4-bit 量化版本，降低了本地部署与二次开发门槛。不过，官方“对标 2-3 万亿参数模型”的说法目前缺少基准测试和独立评测支撑，实际能力仍需验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/zai-org/GLM-5.4">zai -org/ GLM - 5 . 4 · Hugging Face</a></li>
<li><a href="https://huggingface.co/Baekpica/GLM-5.4-VQ-GGUF">Baekpica/ GLM - 5 . 4 -VQ-GGUF · Hugging Face</a></li>
<li><a href="https://unst33r.si/blog/glm-5-4-benchmark-vacuum-security-assessment">GLM - 5 . 4 is eight days old: no weights, no leaderboard... | UNST33R</a></li>
<li><a href="https://huggingface.co/zai-org/GLM-5.4">zai-org/GLM-5.4 · Hugging Face</a></li>
<li><a href="https://cookbook.sglang.io/autoregressive/GLM/GLM-5.4">GLM-5.4 - SGLang Documentation</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#transformer architecture`, `#inference frameworks`, `#Z.ai`

---