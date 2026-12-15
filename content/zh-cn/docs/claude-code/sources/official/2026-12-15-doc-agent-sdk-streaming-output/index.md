---
title: "文档：实时流式响应（Stream responses in real-time）"
linkTitle: "实时流式输出"
date: 2026-12-15
originalTitle: "Stream responses in real-time"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/streaming-output"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：默认情况下，Agent SDK 在 Claude 生成完每个非空内容块后返回完整的 AssistantMessage；将 include_partial_messages（Python）或 includePartialMessages（TypeScript）设为 true 可启用部分消息流式输出。启用后 SDK 除常规消息外还会产出来自 Claude API 的原始 StreamEvent（Python）或 type 为 stream_event 的 SDKPartialAssistantMessage（TypeScript），需要自行提取并累积 text_delta 文本。流事件仅针对主会话发出，子智能体的 token 级增量不会转发，parent_tool_use_id 始终为 None/null。文档给出消息顺序、工具调用流式输入（input_json_delta）和流式 UI 示例，并说明流中断时仍会收到 message_stop：Claude Code v2.1.290 之前可能在未发出 message_stop 时结束回合，TypeScript Agent SDK v0.3.290 起、Python v0.2.164 起内置了 v2.1.290 或更高版本。已知限制中，结构化输出的 JSON 会以未校验的 input_json_delta 块流出。

**保留理由**：提供启用流式输出的选项、StreamEvent 事件结构、消息顺序、工具调用增量解析与断流处理等实现细节。
