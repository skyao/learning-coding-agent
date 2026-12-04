---
title: "用 GPT-5.1-Codex-Max 构建更多"
linkTitle: "GPT-5.1-Codex-Max"
date: 2025-11-19
originalTitle: "Building more with GPT‑5.1‑Codex‑Max"
sourceUrl: "https://openai.com/index/gpt-5-1-codex-max/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [发布, 模型, 上下文工程, 安全]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 1 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。页面内嵌的交互示例（iframe）补为链接行。待翻译。

**内容摘要**：GPT-5.1-Codex-Max 是 Codex 中新的前沿 agentic coding 模型，也是首个原生训练为通过 compaction 跨多个上下文窗口工作的模型，可在单个任务中处理数百万 token。接近上下文窗口上限时会自动压缩会话并重复直至任务完成，内部评测中观察到其连续工作超过 24 小时。在 medium 推理强度下，SWE-bench Verified 表现优于 GPT-5.1-Codex 且少用 30% 思考 token，并新增 xhigh 推理强度；xhigh 下 SWE-bench Verified 为 77.9%（GPT-5.1-Codex high 为 73.7%）。它是首个训练用于 Windows 环境的模型，在 Codex 中取代 GPT-5.1-Codex 成为默认模型；网络安全能力未达 High，但为迄今部署的最强者。

**保留理由**：官方对 compaction 原生训练、长时程任务与 xhigh 推理强度的一手说明，并给出安全沙箱默认设置、网络安全准备度判断及基准数据表。
