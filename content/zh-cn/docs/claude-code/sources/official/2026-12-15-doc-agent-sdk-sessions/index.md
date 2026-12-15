---
title: "文档：处理会话（Agent SDK）"
linkTitle: "处理会话"
date: 2026-12-15
originalTitle: "Work with sessions"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/sessions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：会话是 SDK 在智能体工作期间累积的对话历史，包含提示词、每次工具调用及结果和每次回复，SDK 会自动将其写入磁盘，持久化的是对话而非文件系统。继续（continue）查找当前目录最近的会话；恢复（resume）需要传入特定会话 ID；分叉（fork）创建带原历史副本的新会话，原会话保持不变。Python 提供 `ClaudeSDKClient` 自动管理会话，TypeScript 通过 `continue: true` 拾取最近会话；实验性的 V2 会话 API 已在 TypeScript Agent SDK 0.3.142 中移除。会话 ID 可从结果消息的 `session_id` 字段获取，会话文件存放在 `~/.claude/projects/<encoded-cwd>/*.jsonl`，跨主机恢复可借助 `sessionStore` 适配器或移动会话文件。设置 `CLAUDE_CODE_PROJECT_DIR_NAME` 需要 TypeScript Agent SDK v0.3.234 或更高，或 Python Agent SDK v0.2.140 或更高；v2.1.223 之前只在当前项目目录及其 git worktrees 中查找会话。

**保留理由**：讲清会话持久化的边界，以及 continue、resume、fork 三种方式、自动管理接口、会话 ID 与文件位置和跨主机恢复的做法。
