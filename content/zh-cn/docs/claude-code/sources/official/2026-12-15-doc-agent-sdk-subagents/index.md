---
title: "文档：SDK 中的子智能体（Subagents in the SDK）"
linkTitle: "SDK 子智能体"
date: 2026-12-15
originalTitle: "Subagents in the SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/subagents"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：子智能体是主智能体可以派生的独立智能体实例，用来隔离上下文、并行运行分析并应用专门指令。文档列出三种创建方式：在 query() 选项的 agents 参数中编程定义（推荐）、在 .claude/agents/ 中用 Markdown 文件定义，以及内置的 general-purpose 子智能体。AgentDefinition 配置包含 description、prompt、tools、disallowedTools、model、skills、memory、mcpServers、maxTurns、background 等字段，其中 skills 最多预加载前 32 个不同名称。默认子智能体在后台运行，也可以要求 Claude 等待，或从 Claude Code v2.1.302 起通过 subagent_type: "fork" 启动 fork。文档还说明子智能体的继承内容、检测与恢复方式、工具限制，以及深度、并发和花费上限。

**保留理由**：提供 AgentDefinition 字段、子智能体创建与调用、恢复、工具限制及深度/并发/花费上限的环境变量与选项细节。
