---
title: "用编程智能体构建 Agent SDK 项目"
linkTitle: "用编码智能体构建"
date: 2026-12-16
originalTitle: "Build with a coding agent"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/building-with-agents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：检出目录中的编程智能体可按 `agent-sdk-create-agent` skill 从目标创建 Agent SDK 项目，它会询问未定的决策、展示文件计划并搭建带 smoke eval 的首个版本。为现有项目添加能力时，可指向对应 skill，如 `agent-sdk-setup-slack`、`agent-sdk-mcp-auth` 或 `agent-sdk-github`。文档建议先让智能体直接调用工具并修复返回错误证据的工具，再调整提示，并用 `agent-sdk validate`、`agent-sdk tool call`、`agent-sdk run`、`agent-sdk session get` 和 `agent-sdk eval --tag smoke` 验证。结束前还需运行项目的 TypeScript 检查，只有 `run` 和 `eval` 需要 Grok Build 凭据；smoke turn 通过后可查阅 Hillclimbing 继续改进。

**保留理由**：记录了用编程智能体脚手架、扩展和验证 Agent SDK 项目的流程、对应 skill 名称及 CLI 验证命令。
