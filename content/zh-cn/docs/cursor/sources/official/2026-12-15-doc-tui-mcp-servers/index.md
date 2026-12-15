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
translation: 已翻译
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

MCP 服务器

本页介绍终端 UI（Terminal UI）。Agents Window 请见 [Agents Window 中的 MCP](https://docs.grok.com/build/agents-window/mcp)。

MCP（[模型上下文协议（Model Context Protocol）](https://modelcontextprotocol.io)）服务器向 Grok 暴露外部工具。配置之后，它们的工具与内置工具并列可用，命名空间为 `<server>__<tool>`。

## 添加服务器

最快的方式是 `grok mcp` 命令：

```bash
# Local stdio server; everything after -- is the server command
grok mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/dir

# Remote server over HTTP (OAuth handled automatically)
grok mcp add --transport http linear https://mcp.linear.app/mcp

# Remote server with a static auth header (--header is repeatable)
grok mcp add --transport http api https://mcp.example.com/mcp --header "Authorization: Bearer ${API_TOKEN}"
```

`grok mcp list` 显示已配置的服务器，`grok mcp remove <name>` 删除一个服务器，`grok mcp doctor [name]` 诊断配置与连接性。`list` 和 `doctor` 支持 `--json` 以输出机器可读结果。

服务器也可以直接在 `~/.grok/config.toml` 中声明：

```toml
[mcp_servers.filesystem]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
env = { API_KEY = "${MY_API_KEY}" }   # ${VAR} expands at load time
startup_timeout_sec = 30              # default 30
tool_timeout_sec = 6000               # default 6000

[mcp_servers.linear]
url = "https://mcp.linear.app/mcp"
headers = { "x-mcp-session-id" = "{{session_id}}" }
```

Grok 会在 `url`、`command`、`args`、`env` 和 `headers` 中展开 `${VAR}`（以及 `${VAR:-default}`），因此密钥可以留在环境中。需要 OAuth 的服务器在首次使用时会触发浏览器流程；令牌存储在 `~/.grok/mcp_credentials.json` 下。

## 项目作用域

给 `grok mcp add` 传入 `--scope project`（它会写入当前目录的 `.grok/config.toml`），即可定义随仓库一起分发的服务器。加载时，Grok 从当前目录向上走到 git 根目录，依次读取每个 `.grok/config.toml`，与用户配置同名的项目服务器会完全替换用户配置。

## 在 TUI 中

`/mcps` 打开扩展面板的 MCP 标签页：用 `Space` 开关服务器，在配置编辑后用 `r` 刷新，用 `i` 给 OAuth 服务器认证，用 `a` 和 `x` 添加或移除服务器。

## 兼容性

Grok 还会从 `~/.claude.json`、`.cursor/mcp.json` 和项目的 `.mcp.json` 文件加载 MCP 配置，合并后优先级低于 `config.toml`。可用 `[compat.claude] mcps = false` 或 `[compat.cursor] mcps = false` 禁用某个厂商的配置。`grok inspect` 显示每个已加载的服务器及其来源。

## 排障

`grok mcp doctor` 是第一站。对于能启动但连接失败的 stdio 服务器，Grok 会把 stderr 捕获到 `~/.grok/logs/mcp/<server>.stderr.log`。首次启动时下载包的冷启动 `npx` 服务器可能需要更高的 `startup_timeout_sec`。
