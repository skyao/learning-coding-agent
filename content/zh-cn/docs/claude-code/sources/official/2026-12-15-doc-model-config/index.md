---
title: "文档：模型配置（Model configuration）"
linkTitle: "模型配置"
date: 2026-12-15
originalTitle: "Model configuration"
sourceUrl: "https://code.claude.com/docs/en/model-config"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档介绍 Claude Code 的模型配置方式：可以用 default、best、fable、sonnet、opus、haiku、sonnet[1m]、opus[1m]、opusplan 等模型别名，也可以用完整模型名或各提供商的模型 ID，别名在不同提供商上解析到不同版本。设置模型的优先级依次为会话内 /model、启动参数 --model、环境变量 ANTHROPIC_MODEL、settings 中的 model 字段，以及用于新会话默认值的 ANTHROPIC_DEFAULT_MODEL。文档还说明通过 availableModels、enforceAvailableModels、deniedModels 与 availableModelsMatch 限制可选模型，组织默认模型与组织 effort 上限，以及 fallbackModel 回退链和由安全分类器触发的自动模型回退（回退链最多保留三个模型）。effort 等级包括 low、medium、high、xhigh、max，另有 ultracode 开关，文档同时说明扩展思考、自适应推理与 thinking 关闭限制。扩展上下文方面，Fable 模型、Sonnet 5 及以后、Haiku 5.5、Opus 4.6 及以后和 Sonnet 4.6 支持 1M token 上下文；自动压缩窗口可通过 /autocompact、autoCompactWindow、--autocompact 或 CLAUDE_CODE_AUTO_COMPACT_WINDOW 设置，原生 1M 模型的 auto 默认在约 400K 时压缩（约 367K 触发）。文档末尾还涵盖第三方部署的模型固定、modelOverrides、提示缓存环境变量和版本历史。

**保留理由**：提供模型别名解析、模型选择优先级、可用模型限制、回退链与自动回退、effort 与思考控制、1M 上下文、自动压缩窗口及第三方部署固定模型等配置机制和设置项。
