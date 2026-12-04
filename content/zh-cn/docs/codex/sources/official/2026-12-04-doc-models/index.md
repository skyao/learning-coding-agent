---
title: "Codex 文档：模型"
linkTitle: "模型"
date: 2026-12-04
originalTitle: "Models"
sourceUrl: "https://learn.chatgpt.com/docs/models"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [模型, 开放与价格]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：页面按桌面应用、网页、CLI、IDE 说明如何选择模型和推理强度，Ultra 模式使用子 agent 并行处理复杂任务，Max 则给单任务更多推理时间。推荐模型为 GPT-6.2 Astra（面向复杂项目，Codex 默认上下文 272,000 tokens）、GPT-6.2 Sol（日常任务，默认 500,000 tokens）、GPT-6.1 Terra 和 Luna，两款 GPT-6.2 模型最高支持 100 万 tokens 上下文，可通过 `model_context_window` 配置。页面记录了退役时间线：GPT-5.3-Codex-Spark 于 2026-09-14 退役，gpt-5.4 与 gpt-5.4-mini 于 2026-08-31 退役，GPT-5.5 于 2026-10-14 退役，GPT-5.6 Sol 与 Terra 于 2026-12-02 从模型选择器移除、12 月 23 日起自动切换。还说明在 `config.toml` 用 `model` 设置默认模型，以及自定义模型提供方须兼容 Responses API。

**保留理由**：2026-12 时点 Codex 可用模型、默认上下文窗口和各代模型退役日期的官方一手记录。
