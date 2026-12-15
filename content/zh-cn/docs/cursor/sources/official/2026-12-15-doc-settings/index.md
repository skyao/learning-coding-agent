---
title: "Grok Build 设置"
linkTitle: "设置"
date: 2026-12-15
originalTitle: "Settings"
sourceUrl: "https://docs.grok.com/build/settings"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：设置保存在 `~/.grok/config.toml`（Windows 为 `%USERPROFILE%\.grok\config.toml`），默认主目录可用 `$GROK_HOME` 配置，TUI 中 `/settings` 提供多项配置。配置分为 Environment（`GROK_*` 变量）、User、Project（`.grok/config.toml`）、Managed 与 Requirements 五种作用域，项目配置仅支持 MCP 服务器、插件和权限规则。可用 `grok inspect` 确认实际生效的配置。示例 `config.toml` 展示 `[models]` 默认模型与 `web_search` 模型、自定义 `[model.<id>]` 字段（`base_url`、`api_backend`、`context_window` 等）、`[mcp_servers.*]` 的 stdio 与 HTTP 写法以及 `[ui]` 选项。

**保留理由**：给出设置文件的路径、五层作用域划分和一份完整配置示例，是理解 Grok Build 配置体系的入口。

---

设置

Grok Build 提供多种配置以满足你的需求，其中许多直接在 TUI 中通过 `/settings` 可用。

设置持久化保存在 `~/.grok/config.toml`（Windows 上为 `%USERPROFILE%\.grok\config.toml`）。要配置默认主目录，可以设置 `$GROK_HOME`。

关于 MCP 服务器，见 [MCP 服务器](https://docs.grok.com/build/features/mcp-servers)。关于市场、技能和插件，见[技能、插件与市场](https://docs.grok.com/build/features/skills-plugins-marketplaces)；关于 hooks，见 [Hooks](https://docs.grok.com/build/features/hooks)。

## 作用域

| 作用域 | 路径 | 用途 |
| --- | --- | --- |
| Environment | `GROK_*`（及相关）变量 | 会话／CI 覆盖 |
| User | `~/.grok/config.toml`（或 `$GROK_HOME/config.toml`） | 个人默认值 |
| Project | 仓库中的 `.grok/config.toml` | 仓库共享的 MCP、插件和权限规则 |
| Managed | `~/.grok/managed_config.toml`、`/etc/grok/managed_config.toml` | 企业下发的默认值 |
| Requirements | `~/.grok/requirements.toml`、`/etc/grok/requirements.toml` | 策略固定项 |

项目配置仅限于 MCP 服务器、插件和权限规则，而不是完整的用户配置。关于作用域合并顺序和受管部署，见[企业部署](https://docs.grok.com/build/enterprise#configuration)。日常的[权限](https://docs.grok.com/build/features/permissions)和[沙箱](https://docs.grok.com/build/features/sandbox)适用于个人使用；受管锁定和无头模式位于 Enterprise 文档中。

## 验证

要确认 Grok Build 采用了哪些配置，请运行以下命令：

```bash
grok inspect
```

## `config.toml` 示例

复制到 `$GROK_HOME/config.toml`；当 `GROK_HOME` 未设置时，复制到 `~/.grok/config.toml`。对于 UI、通知和其他应用内选项，优先使用 `/settings`。

```toml
[models]
default = "grok-build"                       # recommended for coding / agent sessions
web_search = "grok-4.7"                      # model used by client-side web_search tool

[model."grok-4.7"]
model = "grok-4.7"                           # id sent to the API
base_url = "https://api.x.ai/v1"             # provider endpoint
name = "Grok 4.7"                            # shown in model picker
description = "Grok 4.7 from SpaceXSI"
env_key = "XAI_API_KEY"                      # env var holding the API key
api_backend = "responses"                    # chat_completions | responses | messages
temperature = 0.7
top_p = 0.95
max_completion_tokens = 8192
context_window = 500000
extra_headers = { "x-api-key" = "xai-..." }
supports_backend_search = true               # if the endpoint supports Grok-hosted server-side search tools

[mcp_servers.filesystem]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/directory"]
enabled = true
startup_timeout_sec = 30
tool_timeout_sec = 6000

[mcp_servers.linear]
url = "https://mcp.linear.app/mcp"
headers = { "Authorization" = "Bearer ${LINEAR_API_KEY}", "x-mcp-session-id" = "{{session_id}}" }

[ui]
compact_mode = false
theme = "auto"
show_thinking_blocks = true
```

## TOML 值

关于部分 `config.toml` 键，见 [TOML 值](https://docs.grok.com/build/settings/reference#toml-values)。

## 环境变量

关于部分环境变量，见[环境变量](https://docs.grok.com/build/settings/reference#environment-variables)。
