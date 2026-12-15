---
title: "Google Antigravity 2.0 评测：我实测了 Gemini 3.5 Flash"
linkTitle: "Antigravity 2.0"
date: 2026-05-27
originalTitle: "Google Antigravity 2.0 Review: I Tested Gemini 3.5 Flash"
sourceUrl: "https://thomas-wiegold.com/blog/google-antigravity-review-i-tested-gemini-3-5-flash/"
altUrls: []
author: "Thomas Wiegold"
publisher: "thomas-wiegold.com"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [实测评测, 开放与价格, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去网站导航、作者栏与页尾订阅/推荐。原文存为 original.md，待翻译。

**内容摘要**：作者在 Antigravity 2.0 于 2026 年 5 月 19 日 I/O 发布后一周进行测试，完成两个落地页和半个扑克终端应用后即耗尽 token，约两个半真实任务，是作者用过的编码工具中最快耗尽 token 的一次。他观察到 2.0 将原先单一应用拆为五个产品：独立桌面应用、原 IDE、Go 编写的 CLI、SDK 和可在 Gemini API 调用的 Managed Agents API；默认模型为 Gemini 3.5 Flash，API ID 为 gemini-3.5-flash。悉尼咖啡烘焙店落地页一次生成、速度快、结构干净、动画不错，但视觉风格像 2017 年模板；流行文化服饰店落地页设计出色，接近作者用 Claude Code 设计工具产出的基准，说明输出质量随提示而波动。定价为每百万输入 token 1.50 美元、输出 9.00 美元，表面比 Gemini 3.1 Pro 便宜约 25%；但 Artificial Analysis 的 Intelligence Index 基准在 Gemini 3.5 Flash 上花费 1,552 美元，是前代 Flash 同套测试的 5.5 倍，比 Gemini 3.1 Pro 贵 74%，因平均每任务 49 个 agentic 轮次高于 Gemini 3.1 Pro 的 23 轮。在 Artificial Analysis 更广的 Intelligence Index 上 Flash 约排第 7 到第 8，落后 GPT-5.5 与 Claude Opus 4.7；SWE-Bench Pro 上 Opus 4.7 以 64.3% 对 55.1% 领先；桌面应用功能单薄，还有付费 Pro 订阅无法完成 OAuth 认证的反馈，作者结论是不会切换。

**保留理由**：提供首发一周的 Gemini 3.5 Flash 实测样本、token 消耗速度、Artificial Analysis 成本换算和 SWE-Bench Pro 对比数据，是资料中少见的 Antigravity 2.0 独立实测。

---
