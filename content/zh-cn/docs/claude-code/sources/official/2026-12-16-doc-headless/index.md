---
title: "文档：以编程方式运行 Claude Code（无头模式）"
linkTitle: "无头模式与编程调用"
date: 2026-12-16
originalTitle: "Run Claude Code programmatically"
sourceUrl: "https://code.claude.com/docs/en/headless"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 可通过 Agent SDK 在 CLI（claude -p）、Python 或 TypeScript 中编程调用，复用与交互会话相同的工具、Agent 循环和上下文管理，并支持退出码和 text、json、stream-json 输出格式。--bare 模式跳过对 hooks、skills、自定义命令、子代理、MCP 服务器、自动记忆和 CLAUDE.md 的自动发现以加快启动，从 v2.1.286 起在无头会话中限制 MCP 连接、系统提醒和后台任务；官方推荐脚本和 SDK 调用使用该模式，未来它将成为 -p 的默认模式。claude -p 运行结束后最多等待后台工作 10 分钟（可用 CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS 调整），管道 stdin 上限为 10MB，收到 SIGTERM 时以退出码 143 结束，并可用 --permission-prompts none（需 v2.1.259 或之后）在无人值守时拒绝所有需要审批的操作。文档还给出 --allowedTools、--json-schema、--append-system-prompt、--continue/--resume 等示例，并说明 -p 模式下技能、命令和会话管理的行为。

**保留理由**：系统汇总了 claude -p 的 bare 模式边界、后台任务退出等待、SIGTERM 处理、结构化输出与权限控制等机制和版本门槛，是脚本与 CI 集成的官方参考。
