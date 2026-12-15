---
title: "Pi 1.8.0 版本说明"
linkTitle: "1.8.0 版本说明"
date: 2026-12-03
originalTitle: "v1.8.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.8.0"
altUrls: ["https://pi.dev/changelog/releases/1.8.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载 Release v1.8.0 的说明正文；pi.dev/changelog 同版本页内容相同。保留原文章节标题、列表和链接。原文存为 original.md。待翻译。

**内容摘要**：Pi 1.8.0 新增对无状态 MCP `2026-07-28` 修订的支持（服务器拒绝 `initialize` 时自动使用，或在 `mcp.json` 设置 `"protocol": "2026-07-28"`）、`mcp.json` 的 JSON schema、`/model` 列出未加载的 llama.cpp 模型、codemode 图像生成支持只在 `POST /images` 提供的 OpenRouter 图像模型，以及扩展用 `pi.appendUsage()` 记录会话消息未携带的模型用量。破坏性变化有三项：Windows 上 Git Bash 等 `bash.exe` 的 `getShellConfig()` 现在返回 `commandTransport: "env"`，命令放进 `SHELL_COMMAND_ENV_VAR` 指定的环境变量；`SessionManager.open(path)` 未传 `sessionDir` 时新会话建在会话 cwd 的默认目录；OpenRouter 聊天补全图像 API 从 `openrouter-images` 改名为 `openrouter-chat-images`。新增还包括 OpenCode Go 与 OpenCode Zen 的决策模型（`jev-1.14`、`gemini-decision-1`、`gpt-6-luna-decision`，其中 Zen 的 `jev-1.13` 与 `jev-1.13-free` 支持图像）和 Baseten 的五个决策模型供 `models.classify()` / `ctx.modelRegistry.classify()` 使用。另更新 `cross-spawn` 到 7.1.2、`minimatch` 到 11.0.9 修复安全公告，并列出大量修复（终端键盘处理、会话目录误判、HTML 导出 `$` 丢失、各提供商重试等）。

**保留理由**：记录 1.8 在 MCP 无状态修订、Windows Git Bash 启动器契约与 OpenRouter 图像 API 命名上的破坏性变更，以及 `pi.appendUsage()` 进入扩展 API 的版本节点。
