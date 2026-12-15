---
title: "MCP 服务器"
linkTitle: "MCP 服务器"
date: 2026-12-15
originalTitle: "MCP servers"
sourceUrl: "https://docs.grok.com/build/features/mcp-servers"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：MCP 服务器向 Grok 暴露外部工具，工具以 `<server>__<tool>` 命名空间提供。可用 `grok mcp add` 添加本地 stdio 或基于 HTTP 的远程服务器（支持 `--header`，OAuth 自动处理），用 `list`、`remove`、`doctor` 管理，`list` 与 `doctor` 支持 `--json`；也可在 `~/.grok/config.toml` 的 `[mcp_servers.<name>]` 中声明，`${VAR}` 展开适用于 `url`、`command`、`args`、`env` 和 `headers`，OAuth token 存于 `~/.grok/mcp_credentials.json`。`grok mcp add --scope project` 写入当前目录 `.grok/config.toml`，加载时从当前目录向上走到 git 根，同名项目服务器会整体覆盖用户配置；`/mcps` 打开扩展面板的 MCP 标签页。Grok 还会从 `~/.claude.json`、`.cursor/mcp.json` 和项目 `.mcp.json` 加载配置（优先级低于 `config.toml`），可用 `[compat.claude]`/`[compat.cursor]` 的 `mcps = false` 禁用，`grok inspect` 显示所有已加载服务器及来源。

**保留理由**：补充 MCP 服务器的命令行管理、TOML 配置项、项目作用域覆盖规则、厂商配置兼容及排障日志路径。

---
