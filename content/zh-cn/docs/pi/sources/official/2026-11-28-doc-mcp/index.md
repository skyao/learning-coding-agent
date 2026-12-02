---
title: "Pi 文档：MCP 服务器"
linkTitle: "MCP 服务器"
date: 2026-11-28
originalTitle: "MCP Servers"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/mcp.md"
altUrls: ["https://docs.pi.dev/latest/mcp"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [扩展机制]
products: [pi]
updatedAt: "提交 9171697c0d（2026-12-01）"
dateNote: "仓库文档不标发布日期，date 取收集时（2026-12-01）该文件最后一次提交的日期。2026-12-02 发现原文更新（提交 9171697c0d）：新增 mcp.json 的 JSON schema 说明，HTTP 服务器新增 `auth` 字段（用 Pi 提供方的凭据代替 OAuth）及对应小节；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/mcp.md；文档站 docs.pi.dev/latest/mcp 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：Pi 内置 MCP 支持，可通过 stdio 或可流式 HTTP（streamable HTTP）连接 MCP 服务器；用 `pi mcp add`/`list`/`login` 等命令配置，用户级配置在 `~/.pi/agent/mcp.json`，项目级在 `.pi/mcp.json`（项目信任后才读取），旧的 SSE 传输不支持。工具被注册为 `mcp__<server>__<tool>`，每个服务器的 `exposure` 有 `codemode`（默认）、`deferred`、`direct`、`hidden` 四种，可用 `toolExposure` 按工具覆盖；超过 20 KB 的文本结果会被截去中段。文档还涵盖 OAuth 登录（令牌存于 `~/.pi/agent/mcp-auth.json`，支持 Client ID Metadata Document 或动态注册；也可用 `auth` 字段改用 Pi 提供方的凭据作 bearer 令牌）、`2026-07-28` 无状态 MCP 修订的兼容、从 Claude Desktop/Claude Code/Cursor/VS Code/Codex/OpenCode 迁移配置、资源工具（`list_mcp_resources` 等）、权限（所有 MCP 调用经过 Pi 的工具管线，可用工具注解决定是否确认）以及扩展和 SDK 的用法。

**保留理由**：记录 Pi 如何在原先立场之外引入 MCP，并以 codemode 为默认暴露方式的具体设计，是 MCP 集成行为的一手细节。
