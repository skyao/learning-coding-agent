---
title: "文档：OpenTelemetry 可观测性"
linkTitle: "OpenTelemetry 观测"
date: 2026-12-15
originalTitle: "Observability with OpenTelemetry"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/observability"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档介绍 Agent SDK 如何通过 OpenTelemetry 将 traces、metrics 和 log events 以 OTLP 导出到可观测性后端。SDK 本身不产生遥测，而是把环境变量配置传给其运行的 Claude Code CLI 子进程；默认子进程继承进程环境，也可在每次调用的 `env` 中设置（Python 与继承环境合并，TypeScript 则整体替换）。三类信号各自独立启用：`OTEL_METRICS_EXPORTER`、`OTEL_LOGS_EXPORTER` 和需要 `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` 的 `OTEL_TRACES_EXPORTER`，且必须先设置 `CLAUDE_CODE_ENABLE_TELEMETRY=1`；默认 metrics 每 60 秒、traces 和 logs 每 5 秒导出。Span 包括 `claude_code.interaction`、`claude_code.llm_request`、`claude_code.tool` 和 `claude_code.hook`，SDK 自动传播 W3C 的 `TRACEPARENT`/`TRACESTATE`，并可用 `OTEL_SERVICE_NAME`、`OTEL_RESOURCE_ATTRIBUTES` 及 `enduser.id`、`tenant.id` 标记和归属到终端用户。默认不记录 prompt 文本和工具内容，需用 `OTEL_LOG_USER_PROMPTS=1`、`OTEL_LOG_TOOL_DETAILS=1`、`OTEL_LOG_TOOL_CONTENT=1`（默认截断 60 KB）和 `OTEL_LOG_RAW_API_BODIES` 等显式开启。

**保留理由**：说明 SDK 遥测通过 CLI 子进程导出的配置方式、三信号与 span 结构、追踪上下文传播，以及敏感内容开关和审计事件。
