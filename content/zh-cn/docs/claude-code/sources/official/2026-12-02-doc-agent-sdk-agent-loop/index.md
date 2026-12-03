---
title: "Agent 循环如何工作"
linkTitle: "Agent SDK：Agent 循环"
date: 2026-12-02
originalTitle: "How the agent loop works"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/agent-loop"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Agent SDK 运行与 Claude Code 相同的执行循环：Claude 收到提示、系统提示词、工具定义和历史后评估状态，请求工具调用，SDK 执行并把结果送回，重复到某次响应不含工具调用，再返回带文本、token 用量、费用和 session ID 的 ResultMessage。一个「修复 auth.ts 失败测试」的示例共四个 turn（三个带工具调用，一个纯文本收尾）。循环产出 SystemMessage、AssistantMessage、UserMessage、StreamEvent、ResultMessage 五类核心消息；内置工具分文件、搜索、执行、Web、Discovery、编排几类，只读工具可并发，Edit/Write/Bash 等改状态的工具顺序执行。可用 max_turns、max_budget_usd（含子 agent 开销）、effort、permission_mode（default、acceptEdits、plan、dontAsk、auto、bypassPermissions）控制循环；上下文随 turn 累积，接近自动压缩窗口时自动压缩，并提供 PreCompact hook、CLAUDE.md 摘要指令和会话 resume/fork。

**保留理由**：给出 Claude Code agent 循环的消息生命周期、工具并发规则、预算与权限控制、上下文压缩钩子等实现层面的细节。
