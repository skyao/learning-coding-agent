---
title: "模型与混合执行"
linkTitle: "模型与混合执行"
date: 2026-12-16
originalTitle: "Models and hybrid execution"
sourceUrl: "https://antigravity.google/docs/business/models/"
altUrls: ["https://antigravity.google/docs/business/models.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [模型, 开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Google Antigravity 商业与企业套餐中可用的模型及计费启用方式。Gemini Team plans、Workspace pay-as-you-go 和 Gemini Enterprise 提供第一方 Gemini 模型 Gemini 4 Neon、Gemini 4 Carbon、Gemini 4 Hydrogen 和 Orchestrator，以及通过预付费额度或企业管理员开启的 Claude Sonnet 5.5 (thinking) 和 Claude Opus 5.5 (thinking)；Gemini 4 Argon 与 Gemini 3.8 Flash 仅在 Gemini Enterprise 提供。文档列出各模型在 CLI / API 中的标识符（如 gemini-pro-orchestrator），说明 Claude 5.5 有 low、medium（默认）、high、max 四档 thinking 级别，并给出 App、IDE 与 CLI 中选择或切换模型及 --effort 的示例。最后说明混合执行：选择 Claude 模型时由该模型执行主要推理、规划、工具编排和代码生成，轻量第一方 Gemini 模型继续在后台处理上下文管理与摘要等高频协调工作，并消耗第一方 token。

**保留理由**：给出商业与企业各套餐的模型可用范围、CLI/API 标识符表、thinking 级别与 Orchestrator 在 Gemini Enterprise 中的固定搭配，以及第三方模型混合执行的计费说明。
