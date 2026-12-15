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
collectedAt: 2026-12-15
tags: [扩展机制]
products: [pi]
updatedAt: "提交 d3a56cf947（2026-12-11）"
dateNote: "仓库文档不标发布日期，date 取收集时（2026-12-01）该文件最后一次提交的日期。2026-12-02 发现原文更新（提交 9171697c0d）：新增 mcp.json 的 JSON schema 说明，HTTP 服务器新增 `auth` 字段（用 Pi 提供方的凭据代替 OAuth）及对应小节；目录与 date 不改。2026-12-15 发现原文更新（提交 d3a56cf947）：`codemode` 服务器的连接等待改为仅在调用或查询点名该服务器时等待（最多一分钟），`codemode` 激活时已连接或连接中的服务器改列在 `codemode` 区的命名空间，`api()` 成为查找工具的方式且短服务器说明可由 `api(\"<server>\")` 查看，参数名不被提供商接受的 `direct` 工具改由 codemode 调用；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/mcp.md；文档站 docs.pi.dev/latest/mcp 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：Pi 内置 MCP 支持，可通过 stdio 或可流式 HTTP（streamable HTTP）连接 MCP 服务器；用 `pi mcp add`/`list`/`login` 等命令配置，用户级配置在 `~/.pi/agent/mcp.json`，项目级在 `.pi/mcp.json`（项目信任后才读取），旧的 SSE 传输不支持。工具被注册为 `mcp__<server>__<tool>`，每个服务器的 `exposure` 有 `codemode`（默认）、`deferred`、`direct`、`hidden` 四种，可用 `toolExposure` 按工具覆盖；超过 20 KB 的文本结果会被截去中段。文档还涵盖 OAuth 登录（令牌存于 `~/.pi/agent/mcp-auth.json`，支持 Client ID Metadata Document 或动态注册；也可用 `auth` 字段改用 Pi 提供方的凭据作 bearer 令牌）、`2026-07-28` 无状态 MCP 修订的兼容、从 Claude Desktop/Claude Code/Cursor/VS Code/Codex/OpenCode 迁移配置、资源工具（`list_mcp_resources` 等）、权限（所有 MCP 调用经过 Pi 的工具管线，可用工具注解决定是否确认）以及扩展和 SDK 的用法。新版中 `codemode` 暴露方式的工具由脚本通过 `api()` 查找；带 `codemode` 或 `deferred` 工具、尚未注册工具的连接中服务器列为 `codemode` 区的命名空间并显示为 connecting，只有点名该服务器的脚本调用或 `api()` 等查询会等待（最多一分钟），`codemode` 激活时已连接或连接中的服务器也列在该区（`mcp_servers` 保留失败或需登录的服务器），参数名不被提供商接受的 `direct` 工具改由 codemode 调用，短服务器说明可由 `api("<server>")` 查看。

**保留理由**：记录 Pi 如何在原先立场之外引入 MCP，并以 codemode 为默认暴露方式的具体设计，是 MCP 集成行为的一手细节。
