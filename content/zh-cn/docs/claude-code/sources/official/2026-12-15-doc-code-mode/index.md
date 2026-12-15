---
title: "文档：用 Code Mode 从代码运行工具调用"
linkTitle: "Code Mode"
date: 2026-12-15
originalTitle: "Run tool calls from code with Code Mode"
sourceUrl: "https://code.claude.com/docs/en/code-mode"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 功能更新, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Code Mode 是 Claude Code 的实验性功能，默认关闭，Claude 改为编写一段 JavaScript 在一次代码中发起多个工具调用，由 Claude Code 在会话中运行该代码。它适合重复修改多文件、需要过滤搜索结果以及并行执行多个独立命令等任务，代码在对话中以折叠的 Code 行出现，可按 Ctrl+O 查看。启用需设置环境变量 CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1，要求 Claude Code v2.1.323 或更高版本、原生构建和受支持的模型（Claude Opus 5.5、Sonnet 5.5、Haiku 5.5 或 Fable 5.2），使用云提供商需 v2.1.331 或更高版本。限制包括不支持 VS Code 面板、Desktop app 和云会话，且无法使用 Remote Control、Claude in Chrome 或 computer use，恢复会话时也必须保持 Code Mode 开启。

**保留理由**：给出 Code Mode 的工作原理、适用任务、版本与提供商/模型要求、启用步骤，以及权限检查、长时运行与后台执行、hook 脱敏和故障排查等操作细节。
