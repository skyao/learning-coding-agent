---
title: "Codex 文档：Hooks"
linkTitle: "Hooks"
date: 2026-12-04
originalTitle: "Hooks"
sourceUrl: "https://learn.chatgpt.com/docs/hooks"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环, 安全]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：MCP 工具 hook 行改为「MCP tools called by the model」并说明包含 code mode 中的调用，新增「Direct calls from MCP Apps」不可 hook 一行；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Hooks 是 Codex 的扩展框架，可在 agent 循环中运行脚本或 MCP 工具，用于日志分析、拦截提示词中的 API key、自动总结记忆、对话回合结束时校验等。事件包括 `SessionStart`、`SessionEnd`、`SubagentStart`、`SubagentStop`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`PreModelRequest`、`PostModelRequest`、`PreCompact`、`PostCompact`、`UserPromptSubmit`、`Stop`、`Interrupt`。`hooks.json` 可放在系统、用户和受信任项目三个位置，也可在 `config.toml` 的 `[hooks]` 下内联声明；非托管 hook 须先审查并信任（按 hash 记录），`/hooks` 用于查看，`--dangerously-bypass-hook-trust` 可跳过。页面还说明 MCP 工具 hook、`requirements.toml` 托管 hook、插件自带 hook、matcher 模式、输入输出字段，以及 `async` 后台 hook（每会话最多同时运行八个）；模型调用的 MCP 工具（含 code mode 中的调用）可触发 hook，而 MCP Apps 小部件直接发起的 `tools/call` 不会触发。

**保留理由**：hook 事件、信任模型、托管与后台执行的完整官方参考，说明 Codex 在 agent 循环各节点开放的拦截点。
