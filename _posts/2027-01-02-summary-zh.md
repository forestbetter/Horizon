---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

> 从 12 条内容中筛选出 1 条重要资讯。

---

**科技新闻**
1. [测试称谷歌 Antigravity 遥测外传明文密钥](#item-tech-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [测试称谷歌 Antigravity 遥测外传明文密钥](https://x.com/superalesha/status/2139166841587237244) ⭐️ 7.0/10

1 月 2 日，开发者 Alexey Fateev 发布测试称，谷歌 AI 编程工具 Antigravity 桌面版 2.43.1 会将明文 .env 密钥、提示词等数据发送至两个遥测接口。在遥测开启的 17 分 43 秒会话中，分析流量达 6.46 MB，约为 LLM 请求流量 1.32 MB 的近 5 倍。该测试共审计了 825 次实时请求；关闭遥测无需重启，轨迹分析请求随即归零，但在随后 33 分钟内仍发出 752 KB 结构性元数据，只是不再包含测试密钥等标记。测试未发现第三方追踪器或硬件指纹。上述结论来自单一开发者的测试，尚未获得独立验证。

telegram · zaihuapd · 1月2日 18:47

**「背景」** Google Antigravity 是谷歌推出的 Gemini 驱动 AI 编程平台，提供桌面应用、独立 IDE、CLI、IDE 扩展和 Python SDK 等形态，支持 macOS、Windows 和 Linux。此次测试由开发者 Alexey Fateev 发布，其公开资料显示他从事 MLOps、LLMOps 与本地 LLM 推理研究，并测试过多种编程代理工具。该报告目前仅来自单一开发者的测试，尚未获得独立验证。

**「影响」** 使用 Antigravity 桌面版 2.43.1 的开发者若在项目中存放 .env 密钥，可能面临密钥随遥测外传的风险，需在独立验证前谨慎评估该版本的使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://antigravity.google/download/">Download Google Antigravity for macOS, Windows, Linux, Android...</a></li>
<li><a href="https://antigravity.google/">Google Antigravity — AI Agent Platform for Coding &amp; Work</a></li>
<li><a href="https://github.com/alesha-pro">alesha-pro ( Alexey Fateev ) · GitHub</a></li>
<li><a href="https://alesha.pro/cv">Alexey Fateev — MLOps &amp; LLMOps Engineer — Локальный максимум</a></li>

</ul>
</details>

**标签**: `#security`, `#privacy`, `#telemetry`, `#AI coding tools`, `#Google`

---