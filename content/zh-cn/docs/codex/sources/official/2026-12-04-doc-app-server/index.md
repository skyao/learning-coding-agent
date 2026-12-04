---
title: "Codex 文档：App Server"
linkTitle: "App Server"
date: 2026-12-04
originalTitle: "Codex App Server"
sourceUrl: "https://learn.chatgpt.com/docs/app-server"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [产品形态, 扩展机制, Agent 循环]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Codex app-server 是 Codex 驱动富客户端（如 VS Code 扩展）的接口，用于在自有产品中深度集成认证、会话历史、审批和流式 agent 事件，实现开源；自动化任务和 CI 则应使用 Codex SDK。协议与 MCP 类似，采用双向 JSON-RPC 2.0，传输支持 `stdio`（默认）、WebSocket（实验性、不受支持）和 Unix socket，请求队列满时返回错误码 `-32001`。核心概念为 Thread、Turn、Item，生命周期是 `initialize`、`initialized`，再 `thread/start`、`turn/start`，之后读取通知直至 `turn/completed`。页面逐项列出 thread、turn、review、命令执行、文件系统、审批、skills、apps 等 API，以及远程 TUI（`codex --remote`）和远程 Code Mode host 的连接方式。

**保留理由**：官方对 Codex 客户端与 agent 核心之间协议的一手参考，包含线程、回合、条目模型和审批事件流，是理解 harness 对外接口的依据。
