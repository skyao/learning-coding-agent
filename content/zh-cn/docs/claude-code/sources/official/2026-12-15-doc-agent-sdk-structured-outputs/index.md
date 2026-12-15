---
title: "文档：从智能体获取结构化输出（Get structured output from agents）"
linkTitle: "结构化输出"
date: 2026-12-15
originalTitle: "Get structured output from agents"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/structured-outputs"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：结构化输出让开发者为智能体返回的数据定义 JSON Schema，通过 query() 的 outputFormat（TypeScript）或 output_format（Python）传入，结果消息包含经校验的 structured_output 字段；若校验不匹配 SDK 会重新提示，超过重试上限则返回错误。除手写 JSON Schema 外，TypeScript 可用 Zod、Python 可用 Pydantic 生成 schema 并解析为带类型的对象，SDK 按 JSON Schema draft-07 校验，所以 Zod 需传 target: "draft-7"。设置输出格式后会话中会出现名为 StructuredOutput 的隐藏工具调用，结果应读取结果消息的 structured_output 而不是 tool_use 块。错误处理中结果 subtype 可能为 success 或 error_max_structured_output_retries，且需检查 is_error 和 structured_output 是否存在。文档还说明从 v2.1.205 起无效 schema 会在启动时失败，format 关键字仅作注解不被校验。

**保留理由**：说明结构化输出的 schema 配置、Zod/Pydantic 类型安全用法、StructuredOutput 工具调用识别与错误处理字段。
