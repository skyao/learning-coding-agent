---
title: "文档：用 hooks 拦截和控制智能体行为"
linkTitle: "Agent SDK 钩子"
date: 2026-12-15
originalTitle: "Intercept and control agent behavior with hooks"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/hooks"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Hooks 是 Agent SDK 中响应智能体事件运行代码的回调函数，可用于在执行前拦截危险操作、记录和审计工具调用、转换输入输出、要求人工批准以及跟踪会话生命周期。SDK 按事件类型注册 hooks，其中 PreToolUse、PostToolUse、Stop 等 Python 与 TypeScript 均支持，PostToolBatch、SessionStart、SessionEnd 等为 TypeScript 独有；matcher 可按工具名等过滤回调，回调接收事件输入、工具调用 ID 和上下文，并通过 hookSpecificOutput 返回 permissionDecision（allow、deny、ask、defer）等决定。多个 PreToolUse 决定冲突时，优先级为 deny 高于 defer、defer 高于 ask、ask 高于 allow。多数事件的回调默认超时为 600 秒，UserPromptSubmit、Interrupt、PreModelSwitch 和 PostModelSwitch 为 30 秒，MessageDisplay 为 10 秒，SessionEnd 默认为 1.5 秒；onFailure: "block" 可在回调失败时阻断操作，要求 TypeScript Agent SDK v0.3.317 或更高、Python Agent SDK v0.2.177 或更高。SessionStart 和 SessionEnd 在 Python SDK 中不能注册为 SDK 回调钩子，只能作为设置文件中的 shell command hooks 使用。

**保留理由**：介绍了 Agent SDK 中 hooks 的事件清单、matcher 过滤、回调输入输出、超时与失败处理等机制和配置细节。
