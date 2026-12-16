---
title: "LLM 安全与控制"
linkTitle: "LLM 安全与控制"
date: 2026-12-16
originalTitle: "LLM safety and controls"
sourceUrl: "https://docs.grok.com/build/agents-window/enterprise/llm-safety-and-controls"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 上下文工程, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：文档把管理 AI agent 行为的方法分为两类：确定性的安全控制（终端命令限制、enforcement hooks、审批流程、沙箱）和非确定性的 LLM steering（Rules、Commands、MCP 等上下文与工作流引导）。Grok Build 默认在执行任何终端命令前要求批准；在 Grok Build 3.6 及以上，用户可在 Auto-review（默认）、Allowlist 和 Run Everything 模式中选择，Auto-review 会运行允许列表中的命令、在可能时沙箱化 shell 命令并用 LLM 分类器判断其余调用。文档说明 `.cursorignore` 不是安全边界，用户仍可手动读取被忽略文件，终端命令和 MCP 工具也能读取，并提供 `.cursor` 目录保护（Enterprise）和浏览器来源控制（Enterprise）等 dashboard 配置。此外还描述了通过 endpoint DLP 监控 `*.cursor.sh` 流量、用 hooks 实现 DLP 以及第三方 DLP 集成的做法；Rules 分 User、Project、Team 三个作用域，但只是建议而非保证。

**保留理由**：记录了安全控制与 LLM steering 的分工、run mode 版本门槛与默认值、敏感文件/DLP 机制及各控制手段的边界。
