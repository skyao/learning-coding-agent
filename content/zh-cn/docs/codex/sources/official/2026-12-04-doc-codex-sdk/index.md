---
title: "Codex 文档：Codex SDK"
linkTitle: "Codex SDK"
date: 2026-12-04
originalTitle: "Codex SDK"
sourceUrl: "https://learn.chatgpt.com/docs/codex-sdk"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [扩展机制, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Codex SDK 用于以编程方式控制 Codex，场景包括接入 CI/CD、构建与 Codex 协作的自有 agent、嵌入内部工具和应用。TypeScript 库用 `npm install @openai/codex-sdk` 安装，需 Node.js 18 或更高版本，可启动、继续和恢复本地 Codex 线程；Python SDK 通过 JSON-RPC 控制本地 app-server，需 Python 3.10 或更高版本，用 `pip install openai-codex` 安装，为稳定版本。页面说明配置覆盖、`ExternalMessage`（作为低于用户和开发者指令优先级的工具输出）以及 `Sandbox.read_only`、`Sandbox.workspace_write`、`Sandbox.full_access` 三个预设。`codex mcp-server` 命令和独立的 `codex-mcp-server` 二进制已移除，现有集成应改用 app server。

**保留理由**：官方对 SDK 两种语言库的安装、用法与限制的说明，并明确 SDK 与 app-server、已移除的 MCP server 之间的分工。
