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
collectedAt: 2026-12-15
tags: [模型, 开放与价格]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：加入 GPT-6.3 Astra（Codex 可用 `codex -m gpt-6.3-astra`）、Persistent mode 与 Ultra 使用子 agent 的说明，并把桌面应用的 Work/Codex 选择改述为 ChatGPT 统一界面与 Instant 默认；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：页面把 GPT-6.3 Astra 列为推荐模型，面向代码、应用和研究中的高难度端到端工作，在 Codex 的 App 和 CLI 可用，默认上下文为 272,000 tokens；GPT-6.2 Sol 用于日常工作，默认上下文 500,000 tokens。在 Codex 中 **Ultra** 模式用 subagents 并行处理任务，使用 GPT-6.3 Astra 时可开启 Persistent mode 让 Codex 自行跨多个阶段工作。ChatGPT 中补充 **Instant** 快速回复、移动滑块可在跨模型范围内切换模型或推理强度，并举例 GPT-6.3 Astra 在 Pro 账户提供 Light、Medium、Pro，在 Plus 提供 Light、Medium。页面还列出 GPT-6.2 Astra、GPT-6 Astra、GPT-6.1 Sol、GPT-6.1 Terra 和 GPT-6 Luna，并称 GPT-6.3 Astra 或 GPT-6.2 Sol 可在 Codex 中通过 `model_context_window` 将上下文最高提升到 872,000 tokens。退役信息仍包括 GPT-5.6 Sol/Terra 于 2026-12-02 从模型选择器移除、2026-12-23 自动切换为 GPT-6.2 Sol/GPT-6.1 Terra，以及 GPT-5.5、GPT-5.4、GPT-5.4-mini、GPT-5.3-Codex-Spark 的退役时间。

**保留理由**：更新了 GPT-6.3 Astra、Instant、Persistent mode 的官方模型页描述及上下文配置上限，并保留各代模型退役时间线的记录。
