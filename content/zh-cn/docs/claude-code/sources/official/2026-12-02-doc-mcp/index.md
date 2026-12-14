---
title: "通过 MCP 将 Claude Code 连接到工具"
linkTitle: "MCP 连接工具"
date: 2026-12-02
originalTitle: "Connect Claude Code to tools via MCP"
sourceUrl: "https://code.claude.com/docs/en/mcp"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Claude Code 通过开源标准 MCP 连接外部工具、数据库和 API，支持远程 HTTP、SSE、本地 stdio 和 WebSocket 四种服务器接入方式。服务器配置分 local、project、user 三个作用域，project 级的 `.mcp.json` 在交互会话中需先经用户批准，同名服务器按作用域优先级只取一份定义。工具搜索默认开启，会话启动时只加载工具名和服务器说明，服务器说明和上载工具的描述上限 4,096 字符，经工具搜索加载的工具描述上限 16,384 字符。MCP 输出默认上限 25,000 token，文本结果超过 50,000 字符会存为文件。页面还覆盖 v2 客户端运行时（v2.1.232 起在启用功能开关的会话中使用）、断线自动重连（最多 5 次指数退避）、channels 推送、elicitation、`claude mcp serve` 和托管 MCP 配置。

**保留理由**：说明 MCP 客户端的接入方式、作用域与优先级、延迟加载工具定义的工具搜索机制和输出上限，是研究扩展机制与上下文成本控制的一手参考。

---

通过 MCP 将 Claude Code 连接到工具

> 了解如何借助模型上下文协议（Model Context Protocol，MCP）把 Claude Code 连接到你的工具。

Claude Code 可以通过 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction) 连接到数百种外部工具和数据源，这是一个用于 AI 与工具集成的开源标准。MCP 服务器让 Claude Code 能够访问你的工具、数据库和 API。

当你发现自己需要把另一个工具（比如问题跟踪器或监控面板）里的数据复制到对话中时，就该连接一个服务器了。连接之后，Claude 可以直接读取并操作那个系统，而不必基于你粘贴的内容工作。

如果你要连接第一个服务器，请从 [MCP 快速入门](https://code.claude.com/docs/en/mcp-quickstart.md)开始，那里有分步讲解。本页是完整参考。

## 使用 MCP 可以做什么

连接 MCP 服务器后，你可以让 Claude Code：

* **根据问题跟踪器实现功能**：「添加 JIRA 工单 ENG-4521 中描述的功能，并在 GitHub 上创建一个 PR。」
* **分析监控数据**：「查看 Sentry 和 Statsig，检查 ENG-4521 所述功能的使用情况。」
* **查询数据库**：「基于我们的 PostgreSQL 数据库，找出 10 个随机使用过功能 ENG-4521 的用户的邮箱。」
* **集成设计**：「根据 Slack 上新发布的 Figma 设计，更新我们的标准邮件模板。」
* **自动化工作流**：「创建 Gmail 草稿，邀请这 10 位用户参加关于新功能的反馈会议。」
* **响应外部事件**：MCP 服务器还可以充当 [channel](https://code.claude.com/docs/en/channels.md)，把消息推送到你的会话中，这样当你不在时，Claude 也能响应 Telegram 消息、Discord 聊天或 webhook 事件。

## 查找并构建 MCP 服务器

在 [Anthropic Directory](https://claude.ai/directory) 中浏览经过审核的连接器。Directory 中的连接器使用与 Claude Code 相同的 MCP 基础设施，因此你可以用 `claude mcp add` 添加其中列出的任何远程服务器。

> [!WARNING]
>
> 连接每个服务器之前，请确认你信任它。抓取外部内容的服务器可能让你面临[提示注入风险](https://code.claude.com/docs/en/security.md#protect-against-prompt-injection)。

要构建自己的服务器，协议基础见 [MCP 服务器指南](https://modelcontextprotocol.io/docs/develop/build-server)，认证、测试和提交到 Directory 的说明见 [Claude 连接器构建文档](https://claude.com/docs/connectors/building)。

你也可以让 Claude 用官方 [`mcp-server-dev` 插件](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/mcp-server-dev)替你搭建一个服务器。

**1. 安装插件**

在 VS Code 扩展或桌面应用中，按 [安装插件](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin)操作，而不是执行这一步。在终端中，运行 `claude` 启动 Claude Code，然后在其提示符下输入：

```
/plugin install mcp-server-dev@claude-plugins-official
```

如果安装失败，请按 Claude Code 报告的消息处理：

* `Marketplace "claude-plugins-official" not found`：用 `/plugin marketplace add anthropics/claude-plugins-official` 添加市场，然后重试安装。
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`：你本地的市场目录副本可能已过期。用 `/plugin marketplace update claude-plugins-official` 刷新后重试安装。如果重试后仍输出同样的消息，请参见[市场中找不到插件](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-not-found-in-marketplace)。

如果安装摘要报告 `Run /reload-plugins to apply.`，Claude Code 随后会替你执行该重载。如果重载警告你的下一条消息会重新读取对话，请运行 `/reload-plugins --force`。

**2. 运行构建 skill**

```
/mcp-server-dev:build-mcp-server
```

Claude 会询问你的使用场景，并搭建一个远程 HTTP 服务器或本地 stdio 服务器。

## 安装 MCP 服务器

MCP 服务器可以按你的需要以多种方式配置：

### 方式 1：添加远程 HTTP 服务器

HTTP 服务器是连接远程 MCP 服务器的推荐方式。这是云服务中支持最广泛的传输方式。

```bash
# Basic syntax
claude mcp add --transport http <name> <url>

# Real example: Connect to Notion
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Example with Bearer token
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"
```

通过 `.mcp.json`、`~/.claude.json` 或 `claude mcp add-json` 以 JSON 配置 MCP 服务器时，`type` 字段接受 `streamable-http` 作为 `http` 的别名。MCP 规范对这种传输方式使用的名称是 `streamable-http`，因此从服务器文档复制的配置无需修改即可使用。

有 `url` 但没有 `type` 的 JSON 条目属于配置错误，因为 Claude Code 会把没有 `type` 的条目当作 stdio 服务器。Claude Code 会跳过该服务器并报告 `MCP server "<name>" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry`。

只有 SDK 宿主应用（例如 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/mcp.md) 应用或[桌面应用](https://code.claude.com/docs/en/desktop.md)）才能注册进程内的 `"type": "sdk"` 服务器。对于 `.mcp.json`、`~/.claude.json` 或设置中的 `"type": "sdk"` 条目，Claude Code 会跳过并报告 `Skipped — MCP server "<name>" declares type "sdk", which only an SDK host application can register`。

> [!NOTE]
>
> 在 `--output-format stream-json` 运行中，Claude Code 还会在 `system/init` 事件的 [`mcp_server_errors` 字段](https://code.claude.com/docs/en/headless#stream-responses)中报告被跳过的 `--mcp-config` 条目，这样脚本就能检测到该服务器从未加载。

### 方式 2：添加远程 SSE 服务器

> [!WARNING]
>
> SSE（Server-Sent Events）传输方式已弃用。在可用的情况下请改用 HTTP 服务器。

有些服务仍然只暴露 SSE 端点。请用与[添加 HTTP 服务器](#option-1-add-a-remote-http-server)相同的 `claude mcp add --transport http <name> <url>` 命令添加它们。Claude Code 会先尝试 HTTP 传输，当服务器不接受时切换到 SSE。自动切换需要 Claude Code v2.1.265 或更高版本。

在更早的版本上，或者要直接通过 SSE 连接，请改用 `--transport sse`：

```bash
# Basic syntax
claude mcp add --transport sse <name> <url>

# Real example: Connect to Asana
claude mcp add --transport sse asana https://mcp.asana.com/sse

# Example with authentication header
claude mcp add --transport sse private-api https://api.company.com/sse \
  --header "X-API-Key: your-key-here"
```

### 方式 3：添加本地 stdio 服务器

stdio 服务器作为本地进程在你的机器上运行。它们非常适合需要直接访问系统或自定义脚本的工具。

Claude Code 会在所启动服务器的环境中把 `CLAUDE_PROJECT_DIR` 设为项目根目录，这样你的服务器无需依赖工作目录就能解析项目相对路径。这与 hooks 在其 `CLAUDE_PROJECT_DIR` 变量中收到的目录相同。请在服务器进程内部读取它，例如 Node 中的 `process.env.CLAUDE_PROJECT_DIR` 或 Python 中的 `os.environ["CLAUDE_PROJECT_DIR"]`。

该变量设置在服务器的环境中，而不是 Claude Code 自己的环境中，因此若要在项目级 `.mcp.json` 条目的 `command` 或 `args` 中，或 `~/.claude.json` 中本地级/用户级服务器条目里通过 `${VAR}` 展开引用它，需要提供默认值，例如 `${CLAUDE_PROJECT_DIR:-.}`。插件提供的 MCP 配置会直接替换 `${CLAUDE_PROJECT_DIR}`，不需要默认值。

```bash
# Basic syntax
claude mcp add [options] <name> -- <command> [args...]

# Real example: Add Airtable server
claude mcp add --env AIRTABLE_API_KEY=YOUR_KEY --transport stdio airtable \
  -- npx -y airtable-mcp-server
```

> [!NOTE]
>
> 对于 stdio 服务器，`--`（双连字符）用于分隔 Claude 自己的选项（如 `--transport`、`--env` 和 `--scope`）与运行服务器的命令及参数。`--` 之后的所有内容都会原样传给服务器。
>
> 例如：
>
> * `claude mcp add --transport stdio myserver -- npx <MCP_SERVER_PACKAGE>` → 运行 `npx <MCP_SERVER_PACKAGE>`
> * `claude mcp add --env KEY=value --transport stdio myserver -- python server.py --port 8080` → 在环境中带 `KEY=value` 运行 `python server.py --port 8080`
>
> 如果没有 `--`，Claude Code 会试图把服务器自己的标志（如上面的 `--port`）解析成它自己的选项。
>
> `--env` 接受多个 `KEY=value` 对。如果服务器名紧跟在 `--env` 之后，CLI 会把该名称读成又一个键值对并拒绝它，因此请在 `--env` 与服务器名之间至少放一个其他选项，例如 `--transport stdio`。

#### Claude Code 如何停止 stdio 服务器

当 Claude Code 断开某个 stdio 服务器时（例如会话结束时），它会向服务器进程发送信号，并短暂等待其退出，然后强制停止。如果你的服务器在关闭时要保存状态或删除锁文件，请针对你的平台处理该信号，并在该时间内完成：

* **在 macOS 和 Linux 上**：Claude Code 发送 `SIGINT`，若 100 毫秒后进程仍在运行则发送 `SIGTERM`，再过 400 毫秒后发送 `SIGKILL`。
* **在 Windows 上**：Claude Code 关闭服务器的 stdin，若 300 毫秒后进程仍在运行则结束服务器的进程树。

在 v2.1.296 之前，Windows 上的 Claude Code 会直接结束服务器的进程树，既不先关闭 stdin 也不等待。

### 方式 4：添加远程 WebSocket 服务器

WebSocket 服务器维持持久的双向连接，适合会主动向 Claude 推送事件的远程 MCP 服务器。如果你的服务器只响应请求，请改用 HTTP，因为 HTTP 支持 OAuth 和 `claude mcp add --transport` 标志，而 WebSocket 两者都不支持。

请在 `.mcp.json` 中或用 `claude mcp add-json` 配置 WebSocket 服务器：

```bash
claude mcp add-json events-server \
  '{"type":"ws","url":"wss://mcp.example.com/socket","headers":{"Authorization":"Bearer YOUR_TOKEN"}}'
```

`type: "ws"` 条目接受与 `http` 相同的 `url`、`headers`、`headersHelper`、`timeout` 和 `alwaysLoad` 字段。认证仅通过标头进行，因此请在 `headers` 中传入静态令牌，或在连接时用 [`headersHelper`](#use-dynamic-headers-for-custom-authentication) 生成一个。`claude mcp add --transport` 标志不接受 `ws`。

### 根据为其他客户端编写的安装说明添加服务器

MCP 服务器并非 Claude Code 专用，因此服务器的安装说明可能是为 Claude Desktop、Cursor 或其他 MCP 客户端编写的，不提供 `claude mcp add` 命令。要添加该服务器，请在这些说明中查找 URL、启动命令或 JSON 块：

* **URL**，例如 [https://mcp.example.com/mcp](https://mcp.example.com/mcp) 表示该服务器是远程的。
* **启动命令**，例如 `npx -y <MCP_SERVER_PACKAGE>`：该服务器在你的机器上运行。
* **`mcpServers` JSON 块**：为其他客户端的设置文件编写的配置。

每一种都是[安装 MCP 服务器](#installing-mcp-servers)中四个选项所接受的输入之一。在下面找到你手上的那种形式，把它转成 Claude Code 接受的命令。除非你加上 `--scope project` 或 `--scope user`，否则每条命令都写入[本地作用域](#local-scope)。

#### 根据 URL 添加服务器

URL 意味着服务器是远程的。对于 `https://` 端点，用 `--transport http` 添加；如果说明称该端点使用 SSE，则按[方式 2](#option-2-add-a-remote-sse-server) 操作。对于 `wss://` 端点，请改用[方式 4](#option-4-add-a-remote-websocket-server)，因为 `--transport` 不接受 `ws`：

```bash
claude mcp add --transport http example https://mcp.example.com/mcp
```

如果说明还给出了 API 密钥或令牌标头，请按[方式 1](#option-1-add-a-remote-http-server) 所示用 `--header` 传入。

#### 根据 `npx`、`uvx` 或二进制命令添加服务器

启动命令意味着服务器作为本地 stdio 进程运行。把整个命令放在 `--` 之后，这样 Claude Code 会把 `-y` 之类的标志传给启动服务器的命令，而不是当自己的选项读取。用 `--env` 传入说明要求的任何环境变量，位置在服务器名之后、`--` 之前：

```bash
claude mcp add <name> --env <KEY>=<value> -- npx -y <MCP_SERVER_PACKAGE>
```

[方式 3](#option-3-add-a-local-stdio-server) 完整介绍了 `--` 分隔符。

#### 根据 `mcpServers` JSON 块添加服务器

为其他 MCP 客户端（如 Claude Desktop）编写的 `mcpServers` 块使用的包装键和条目形式正是 Claude Code 所读取的。请把 `mcpServers` 里的对象（而不是外层包装）传给 `claude mcp add-json`。有两类条目需要先修正：

* **有 `url` 但没有 `type`**：加上 `"type": "http"`、`"type": "sse"` 或 `"type": "ws"` 以匹配端点。Claude Code 会把没有 `type` 的条目当作 stdio 服务器，因此缺少 `type` 的 `url` 条目会失败。
* **键名含有字母、数字、连字符和下划线之外的字符**：选择一个只使用这些字符的服务器名。否则该键就是服务器名。

例如，这个块：

```json
{
  "mcpServers": {
    "example": {
      "command": "npx",
      "args": ["-y", "<MCP_SERVER_PACKAGE>"]
    }
  }
}
```

会变成这条命令：

```bash
claude mcp add-json example '{"command":"npx","args":["-y","<MCP_SERVER_PACKAGE>"]}'
```

[从 JSON 配置添加 MCP 服务器](#add-mcp-servers-from-json-configuration)介绍了 shell 转义和 `add-json` 的 `--scope` 标志。如果想让整个团队共用该服务器，请加上 `--scope project`，或把条目添加到项目根目录 `.mcp.json` 的 `mcpServers` 下并提交。Claude Code 如何加载和批准该文件，见[项目作用域](#project-scope)。

每条 `claude mcp add` 和 `claude mcp add-json` 命令成功时都会打印一行 `Added ...`。要确认 Claude Code 已连接，请运行 `claude mcp get <name>`；它显示的状态以及 `.mcp.json` 服务器的批准步骤，见[服务器状态](#server-status)。

### 管理你的服务器

配置完成后，你可以用这些命令管理 MCP 服务器：

```bash
# List all configured servers
claude mcp list

# Get details for a specific server
claude mcp get notion

# Remove a server
claude mcp remove notion

# (within Claude Code) Check server status
/mcp
```

移除远程服务器时，Claude Code 还会删除它为该服务器存储的 OAuth 令牌和客户端注册信息。Claude Code 不会在签发令牌的授权服务器上吊销这些令牌。如果授权服务器支持吊销，请在执行 `claude mcp remove <name>` 之前，在你的 shell 中运行 [`claude mcp logout <name>`](#authenticate-from-the-command-line)。

#### 服务器状态

`claude mcp add` 通过打印一行 `Added ...` 来确认添加成功，这意味着配置已写入。如果命令改为打印 `was not saved` 消息，请参见 [MCP 服务器未保存或未移除](https://code.claude.com/docs/en/errors.md#mcp-server-was-not-saved-or-removed)；若是 `may not have been saved` 消息，请参见 [MCP 服务器可能未保存或未移除](https://code.claude.com/docs/en/errors.md#mcp-server-may-not-have-been-saved-or-removed)。

`claude mcp list` 会在列出的每个服务器旁边显示健康状态，例如 `✔ Connected`、`! Needs authentication` 或 `✘ Failed to connect`。失败状态表示 Claude Code 无法连接到该服务器，而不是列表命令本身失败。

下面这些状态反映的是配置层面的判定，而不是连接尝试，因此 Claude Code 打印它们时不会连接服务器：

* ``⏸ Pending approval (run `claude` to approve)``：来自 `.mcp.json` 的项目级服务器，你尚未批准。Claude Code 会在 `claude mcp list` 和 `claude mcp get <name>` 中都显示它。请交互式运行 `claude` 来审阅并批准。
* `✘ Rejected (see disabledMcpjsonServers in settings)`：被 [`disabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#disabledmcpjsonservers) 条目拒绝的 `.mcp.json` 服务器。Claude Code 只在 `claude mcp get <name>` 中显示它。
* `⊘ Disabled for this project (re-enable via /mcp)`：项目的 [`disabledMcpServers`](#disable-a-server-without-removing-it) 列表所指名的服务器。Claude Code 会在 `claude mcp list` 和 `claude mcp get <name>` 中都显示它。请从 `/mcp` 面板重新启用该服务器。
* `✘ Blocked by enterprise managed policy`：被你所在组织的某条策略拒绝的服务器。Claude Code 会在 `claude mcp list` 和 `claude mcp get <name>` 中都显示它。被[托管 MCP 配置](https://code.claude.com/docs/en/managed-mcp.md#how-restrictions-appear-to-users)中的允许列表、拒绝列表或其他限制阻止的服务器，会从这两条命令中隐藏，而不是显示此状态。请向管理员询问是哪条策略阻止了该服务器。

#### 项目服务器批准与工作区信任

`claude mcp list` 和 `claude mcp get` 只从尚未提交到仓库的设置文件中读取 `.mcp.json` 的批准，直到你在该工作区中运行 `claude` 并接受工作区信任对话框。克隆的仓库无法批准它自己的服务器：提交到项目 `.claude/settings.json` 的 [`enableAllProjectMcpServers`](https://code.claude.com/docs/en/settings-reference#enableallprojectmcpservers) 或 [`enabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#enabledmcpjsonservers) 在不受信任的文件夹中会被忽略，服务器会停留在 `⏸ Pending approval`，而不会被连接和做健康检查。

在不受信任的文件夹中，以下来源的批准仍然有效：

* 你的用户 `~/.claude/settings.json`
* 托管设置
* 通过 `--settings` 传入的设置

Claude Code 也会应用未跟踪的 `.claude/settings.local.json` 中的批准，但它会运行 git 来检查该文件是否被跟踪，并且只在[受信任的文件夹](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)中运行该检查。在你从未信任过的文件夹中，Claude Code 会等信任对话框之后再应用该文件的批准，除非该文件夹是你自己的配置主目录：你的主目录，或者你把其 `.claude` 设为 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars) 的目录。在 v2.1.207 之前，即使在你从未信任过的文件夹中，Claude Code 也会应用未跟踪的 `.claude/settings.local.json` 中的批准。

任何设置文件中的 `disabledMcpjsonServers` 条目仍然会拒绝该服务器。

#### 服务器状态详情

在 `/mcp` 中（包括其中的服务器菜单），以及在 [`/plugin`](https://code.claude.com/docs/en/plugins/install) 管理器中，你之前用过的远程 HTTP 或 SSE 服务器可能显示 `cached` 状态，例如 `cached 2h ago · connects on first use · 5 tools`。Claude Code 从先前会话保存的发现缓存中加载了服务器的工具列表，而不是在启动时连接；当 Claude 第一次调用该服务器的某个工具时，Claude Code 才连接它。这些工具从你的第一条消息起就可用，因此你无需做任何操作。发现缓存及其 `cached` 状态需要 Claude Code v2.1.221 或更高版本。

除非渐进发布已为你的账户启用，否则发现缓存默认关闭。设置 [`MCP_DISCOVERY_CACHE=1`](https://code.claude.com/docs/en/env-vars) 可开启，设为 `0` 则即使发布已启用也保持关闭。在 v2.1.238 之前，缓存默认开启。

当你在 `/mcp` 的服务器菜单中选择 **Disable** 或 **Clear authentication** 时，Claude Code 也会丢弃该服务器的缓存条目。**Reconnect** 在已连接或连接失败的服务器上也会丢弃它；对于 `cached` 服务器，**Reconnect** 会立即连接该服务器并保留条目。丢弃条目后，Claude Code 下次连接该服务器时会从服务器获取工具列表，而不是从缓存获取。

##### 连接失败与未配置的服务器

当服务器状态为 `✘ Failed to connect` 时，`claude mcp list` 会把失败详情附加到该状态行，`claude mcp get <name>` 会在 `Issue:` 行显示它。详情是 HTTP 状态或错误代码，加上服务器返回的任何错误文本。`/mcp` 中该服务器的详情视图会在其 `Issue:` 行包含相同的服务器报告文本。

Claude Code 会从此详情中隐去类似凭据的文本，并且绝不会包含展开后的服务器 URL，因为后者可能携带机密信息。对于 `✘ Connection error` 状态，Claude Code 不附加任何详情，因为它会在那里打印的异常文本可能嵌入该 URL。

当你从 `/mcp` 完成认证而连接仍以 HTTP 状态或传输错误代码失败时，Claude Code 会在该次尝试后打印的消息中加入该代码和服务器 URL 的来源（origin）。来源指协议和主机，若 URL 指定了端口则还包括端口，例如 `https://mcp.example.com`.

* 路径和查询串绝不会出现在该消息中。
* 对于本地、项目或用户[作用域](#mcp-installation-scopes)中的服务器，或托管 MCP 配置中的服务器，来源显示的是该配置中书写的主机，因此主机中的 `${VAR}` 引用不会在消息中展开。
* 对于没有状态或错误代码的失败，Claude Code 只显示错误文本，不显示来源。

配置中 `url` 为空的远程服务器，会在 `/mcp`、`claude mcp list` 和 [`/plugin`](https://code.claude.com/docs/en/plugins/install) 管理器中显示为 `not configured`，并且 Claude Code 不会尝试连接它。插件可以为你稍后配置的连接器包含这样一个占位条目，这样 Claude Code 不会把它报告为错误或设置问题。`/mcp` 中该服务器的详情视图显示 `No URL configured for this server`；设置该条目的 `url` 即可连接。

#### 配置警告

Claude Code 会对下面的配置问题发出警告。每条都说明 Claude Code 检查什么以及如何消除警告：

* **隐藏空白**：当 MCP 配置值带有隐藏的前导或尾随空白时，Claude Code 会发出警告，这通常来自粘贴了带尾随换行的令牌。Claude Code 检查 `command`、`url`、每个 `args` 条目，以及 `env` 和 `headers` 下的值和键名。Claude Code 会在 `claude mcp list` 输出和 `/mcp` 中显示该警告，指出受影响的字段而不回显其值，例如 `Leading or trailing whitespace in: headers.Authorization`。Claude Code 不会去除空白，而是完全按书写使用这些值，因此请编辑配置将其删除。
* **同一名称出现在多个作用域**：如果你在多个[作用域](#mcp-installation-scopes)中用不同端点定义了相同的服务器名，Claude Code 会在 `claude mcp list` 输出和 `/mcp` 中警告该冲突。Claude Code 按端点存储 OAuth 登录，因此当你在某个项目中对加载的该定义完成认证后，在加载另一份定义的项目中仍需单独登录。保留你想要的端点，用 `claude mcp remove <name> --scope <scope>` 移除其他端点。警告中，Claude Code 按你配置中的写法引用每个作用域的端点，[`${VAR}` 引用](#environment-variable-expansion-in-mcp-json)不展开，因此绝不会显示解析后的值（如 API 密钥）。
* **保留名称**：Claude Code 保留其内置服务器的名称，包括 `workspace`、`claude-in-chrome`、`computer-use`、`Claude Preview` 和 `Claude Browser`。如果你的配置定义了保留名称的服务器，Claude Code 会在加载时跳过它并显示警告，要求你重命名。`claude mcp add` 会以错误拒绝保留名称。`Claude Preview` 和 `Claude Browser` 都指 [Claude Code 桌面应用预览窗格](https://code.claude.com/docs/en/desktop.md#preview-your-app)所使用的内置服务器。
* **缺少环境变量**：如果服务器配置中的 [`${VAR}` 引用](#environment-variable-expansion-in-mcp-json)所指的变量未设置且没有 `:-default`，Claude Code 会在 `claude mcp list` 输出和 `/mcp` 中警告，指出该变量，并仍以未展开的 `${VAR}` 文本加载服务器。请设置该变量或加上 `${VAR:-default}` 回退。在远程服务器的 `url` 和 `headers` 中，某些凭据变量则会[读作空值](#credential-variables-that-read-as-empty)，且不发出警告。

#### 工具可用性

`/mcp` 面板在每个已连接服务器旁显示工具数量，并标记那些声明了 tools 能力却未暴露任何工具的服务器。

##### 云会话中的工具数量

在[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中，`3 of 13 tools available` 这样的数量表示 Claude 无法使用另外 10 个工具。请检查以下原因（以及其他原因）：

* **仓库 `.claude/settings.json` 中的拒绝规则指对了该工具或整个服务器**：如果[你的会话会读取该文件](https://code.claude.com/docs/en/settings.md#settings-in-cloud-sessions)，请移除该[规则](https://code.claude.com/docs/en/permissions.md#mcp)
* **工具的完整名称超过 128 个字符**：请按[名称过长时的步骤](https://code.claude.com/docs/en/errors.md#mcp-tool-name-over-128-characters)处理
* **服务器列出该工具是供自己的界面使用，而不是给 Claude 用**：如果你维护该服务器，请在工具的 `_meta.ui.visibility` 中加入 `model`，把该工具提供给 Claude。否则无需处理。

##### 来自仍在连接中的服务器的工具

如果你的请求需要来自某个仍在后台连接的服务器的工具，Claude 会在继续之前等待该服务器。等待方式取决于你的配置：

* **启用[工具搜索](#scale-with-mcp-tool-search)（默认）时**：等待发生在 `ToolSearch` 调用内部。
* **未启用工具搜索时**：Claude 改用 `WaitForMcpServers` 工具。没有工具搜索的配置包括 `ENABLE_TOOL_SEARCH=false`，以及在 Google Cloud 的 Agent Platform 上使用早于 Claude Opus 4.5、Claude Sonnet 4.5 和 Claude Haiku 4.5 的模型。对于 `ANTHROPIC_BASE_URL` 网关，请参见[通过 LLM 网关使用工具搜索](#tool-search-through-a-gateway)。
* **在 [Azure 上托管的](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options) Microsoft Foundry [部署](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)上**：Claude 会走工具搜索路径，而不是 `WaitForMcpServers`，因为 Claude Code 只能从 API 得知该部署的服务器端拒绝。在 Claude Code 把该部署切换到[预先加载](#scale-with-mcp-tool-search)后，来自完成连接的服务器的工具会在 Claude 的下一次请求中可用。

启用工具搜索时，如果某个服务器在 Claude 工作期间完成连接，Claude Code 会在同一轮的下一次请求中向 Claude 列出该服务器的工具名。Claude 随后就能搜索并调用这些工具，无需等你下一条消息。

恢复会话后，即使工具的 MCP 服务器仍在连接，Claude 也可以调用保存的对话中的工具。在服务器处于第一次连接尝试期间，Claude Code 会把调用挂起最多 10 秒，待工具可用后运行它。如果服务器未及时连接，调用会以 `No such tool available` [工具错误](https://code.claude.com/docs/en/errors.md#no-such-tool-available)失败。

### 禁用服务器而不移除它

在 `/mcp` 面板中把服务器切换为关闭，可以阻止 Claude Code 连接它而不丢失其配置。Claude Code 仍会在 `/mcp` 中列出该服务器，并标记为已禁用。

当你切换某个服务器时，Claude Code 会按项目把你的选择记录在 `~/.claude.json` 中的两个列表之一，这两个列表覆盖互不相交的服务器集合：

* `disabledMcpServers`：用于用户配置的服务器、插件服务器、你所在组织[通过托管设置提供](https://code.claude.com/docs/en/managed-mcp.md#provide-servers-through-managed-settings)的服务器、Claude Code [自行获取](#how-connectors-reach-claude-code)的 claude.ai 连接器，以及默认开启的内置服务器的退出列表。Claude Code 不会连接你在此列出的服务器。当你用[禁用 claude.ai 连接器](#disable-claude-ai-connectors)中所述的按项目 `/mcp` 开关禁用某个 claude.ai 连接器时，Claude Code 会以其显示名称把它写入此列表，例如 `claude.ai Slack`。
* `enabledMcpServers`：用于默认关闭的内置服务器（如 `computer-use`）的加入列表。只有你在此列出某个默认关闭的服务器时，Claude Code 才会连接它。

对于每个服务器，Claude Code 只查阅两个列表中的一个，因此两个列表互不覆盖。如果你把普通服务器加入 `enabledMcpServers`，或把默认关闭的内置服务器加入 `disabledMcpServers`，Claude Code 会忽略该条目。

`disabledMcpServers` 和 `enabledMcpServers` 与 [`enabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#enabledmcpjsonservers) 和 [`disabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#disabledmcpjsonservers) 无关，后者控制项目 `.mcp.json` 文件中定义的服务器是否被批准。

### MCP 客户端运行时

Claude Code 通过两种客户端运行时之一连接 MCP 服务器。v1 运行时基于 MCP TypeScript SDK 1.x 构建。v2 运行时是同样的代码，但基于 [MCP TypeScript SDK 2.0](https://ts.sdk.modelcontextprotocol.io/v2/)，增加了 MCP 协议修订版 2026-07-28。除某节特别指明 v2 运行时外，本页其余内容对两种运行时都适用。

Claude Code 每次启动时选择一种运行时，并保持到退出为止。在会[获取功能开关](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话中，Claude Code v2.1.232 或更高版本会使用 v2 运行时。

在不获取功能开关的会话中，Claude Code v2.1.274 或更高版本默认使用 v2 运行时：

* 在 Amazon Bedrock、AWS 上的 Claude Platform、Google Cloud 的 Agent Platform 或 Microsoft Foundry 上的会话，除非嵌入 Claude Code 的宿主平台设置了 [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars)
* 通过 [Claude 应用网关](https://code.claude.com/docs/en/claude-apps-gateway)登录的会话
* 你关闭遥测或功能开关获取的会话，例如使用 `DISABLE_TELEMETRY`

在 v2 上，Claude Code 还会：

* 询问 HTTP、stdio 和 claude.ai 连接器服务器是否支持较新的修订版，并对支持的服务器使用它。这包括云会话和[远程控制](https://code.claude.com/docs/en/remote-control.md)会话的连接器。Claude Code 对其他所有服务器的连接方式与 v1 相同。
* 通过一条[保持打开的流](#notification-streams-on-the-v2-runtime)接收较新修订版服务器的 `list_changed` 通知。
* 不注册以较新修订版连接的 [channel](#push-messages-with-channels) 服务器，因为该修订版无法承载 channel 消息。
* 让授权响应指向意外签发者的 [MCP OAuth 登录](#authenticate-with-remote-mcp-servers)失败。
* 只向通过 HTTPS 提供、或位于 `localhost`、`127.0.0.1` 或 `::1` 的令牌端点发送 [MCP OAuth](#authenticate-with-remote-mcp-servers) 凭据。令牌端点是其他任何位置的纯 `http://` 的服务器会登录失败，例如你本地网络上的设备。参见[拒绝向非 https 令牌端点发送凭据](https://code.claude.com/docs/en/errors.md#refusing-to-send-credentials-to-non-https-token-endpoint)。

Anthropic 可以通过 Claude Code 获取的功能开关，让特定服务器继续使用较早的协议，或不再使用那条流。要自己选择运行时，请把 [`MCP_SDK_GENERATION`](https://code.claude.com/docs/en/env-vars) 设为 `v1` 或 `v2`。

要决定 Claude Code 是否询问服务器关于较新修订版，请把 [`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/en/env-vars) 设为 `auto` 或 `legacy`。该变量未设置时，Claude Code 可以连续 7 天跳过询问某个 stdio 服务器，例如在该服务器被询问后退出之后。要让升级过的服务器更早被询问，请设为 `auto`。

### 动态工具更新

MCP 服务器可以在连接期间更改它提供的工具、提示词或资源，并发送 `list_changed` 通知。收到通知时：

* **在交互式终端会话中**，Claude Code 会从该服务器获取更新后的列表，因此你无需重新连接。
* **在使用 `-p` 标志的[非交互模式](https://code.claude.com/docs/en/headless.md)和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 中**，Claude Code 只会在这些通知上刷新工具列表。

如果刷新请求失败，Claude Code 会继续保留该服务器先前发现的工具、提示词和资源，直到之后的刷新成功。

#### v2 运行时上的通知流

在 [v2 运行时](#mcp-client-runtimes)上，Claude Code 通过一条保持打开的流，接收较新协议修订版服务器发来的 `list_changed` 通知。流关闭时，Claude Code 会重新打开它，有两个限制：

* **流在 10 秒内再次关闭**：Claude Code 最多重新打开三次，然后停止该连接。
* **流保持打开超过 10 秒后关闭**（无服务器主机的流通常如此）：一小时内重新打开五次后，Claude Code 会等待约六小时再进行下一次。

在流重新打开之前，你会保留该服务器最近一次获取的工具、提示词和资源。要更快获取其更改，请从 `/mcp` 重新连接该服务器。

### 自动重连

Claude Code 会重连会话中途掉线的远程服务器，并在暂时性错误后重试 HTTP 或 SSE 服务器的首次连接。stdio 服务器见[退出或启动失败的 stdio 服务器](#stdio-servers-that-exit-or-fail-to-start)。

#### 远程服务器在会话中途掉线

对于掉线的远程服务器，Claude Code 首先以指数退避最多重连五次，从 1 秒延迟开始，每次加倍：

* **在交互式会话中**：Claude Code 重连期间，`/mcp` 会将该服务器显示为待处理。五次尝试失败后，Claude Code 会把服务器标记为失败，或者在服务器需要重新授权时标记为需要认证。标记为失败时，通知会告诉你 Claude Code 是否仍在重试：
  * `MCP server "<name>" disconnected · still retrying · open /mcp to reconnect now`：Claude Code 可以继续重试该服务器最长约一天。在 `/mcp` 中，失败的服务器显示为 `retrying`。你可以等待，或从 `/mcp` 重连它。要停止重试，请从 `/mcp` [为该项目禁用该服务器](#disable-a-server-without-removing-it)。
  * `MCP server "<name>" disconnected · open /mcp to reconnect`：Claude Code 不在后台重试该服务器。请从 `/mcp` 重连它。
* **在 [`claude -p`](https://code.claude.com/docs/en/headless) 运行和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 会话中**：Claude Code 会做同样的五次尝试，但没有 `/mcp` 面板显示它们。如果五次都失败，运行会在没有该服务器工具的情况下继续：
  * **在暂时性错误之后（如 5xx 响应或超时）**：Claude Code 会在后台继续重试 HTTP 或 SSE 服务器。重试持续最长约半小时，某些服务器约一天，一旦某次连接成功，服务器工具会重新可用。

    在此之前，Agent SDK 会话会报告状态 `failed`，你的代码可以[重连该服务器](https://code.claude.com/docs/en/agent-sdk/mcp.md#error-handling)。要在 `claude -p` 中重连它，请重新启动运行。
  * **当服务器[需要你重新登录](#authenticate-with-remote-mcp-servers)时**：Agent SDK 会话会把服务器状态报告为 `needs-auth`。如果 `claude mcp list` 显示该服务器，请在你的 shell 中用 [`claude mcp login <name>`](#authenticate-from-the-command-line) 登录。然后重新启动运行，或从你的 Agent SDK 代码中[重连该服务器](https://code.claude.com/docs/en/agent-sdk/mcp.md#error-handling)。

#### 失败的首次连接

当 HTTP 或 SSE 服务器的首次连接因暂时性错误（如 5xx 响应、连接被拒绝或超时）失败时，Claude Code 最多重试三次。如果仍然失败，Claude Code 会把服务器标记为失败。

以下情况不适用这些重试：

* stdio 服务器的首次连接。要再次尝试，请参见[退出或启动失败的 stdio 服务器](#stdio-servers-that-exit-or-fail-to-start)
* WebSocket 服务器的首次连接。要在交互式终端会话中再次尝试，请在 `/mcp` 中从该服务器的菜单选择 **Reconnect**
* 认证错误或找不到错误，因为解决它需要更改配置。当 [`headersHelper`](#use-dynamic-headers-for-custom-authentication) 是服务器 `Authorization` 标头的唯一来源时，Claude Code 仍会重试认证错误，因为它每次尝试都会重新运行该 helper，可能取得新凭据

#### 退出或启动失败的 stdio 服务器

要再次启动 stdio 服务器，请阅读与它实际情况相符的那一列。按你运行 Claude Code 的方式找到对应行：交互式会话、`claude -p` 运行或 Agent SDK 会话。

| 你如何运行 Claude Code | 服务器进程在会话中途退出 | 服务器的首次连接失败 |
| - | - | - |
| 交互式会话 | Claude Code 把服务器标记为失败。要再次启动，请在 `/mcp` 中从该服务器的菜单选择 **Reconnect** | Claude Code 把服务器标记为失败。要再次启动，请在 `/mcp` 中从该服务器的菜单选择 **Reconnect** |
| `claude -p` 运行 | Claude Code 在 Claude 下次调用该服务器的某个工具时重新启动服务器，调用会在服务器连接后运行 | 运行会在没有该服务器工具的情况下继续。要让 Claude Code 再次尝试连接，请重新启动运行。当服务器由插件提供时，失败后的新运行会在 15 分钟内跳过连接，因此请先等这么久，或[提前重试](https://code.claude.com/docs/en/errors.md#skipping-connection-recent-failure-cached) |
| Agent SDK 会话 | Claude Code 在 Claude 下次调用该服务器的某个工具时重新启动服务器，调用会在服务器连接后运行 | 会话会在没有该服务器工具的情况下继续。你的代码可以[重连该服务器](https://code.claude.com/docs/en/agent-sdk/mcp.md#error-handling) |

#### 失败的发现请求

服务器连接后，Claude Code 会向它发送能力发现请求，如 `tools/list`、`prompts/list` 和 `resources/list`。在暂时性的网络或服务器错误后，Claude Code 会以较短的退避最多重试这些请求三次。它不会重试认证错误、4xx 响应或请求超时。

#### 自己重试失败的服务器

要重试所有失败或需要认证的服务器，请在交互式终端会话的 Claude Code 提示符下运行 `/mcp reconnect all`。这需要 Claude Code v2.1.284 或更高版本。更早的版本会打印 `MCP server "all" not found`。

#### Claude 如何得知服务器失败

Claude Code 是否告诉 Claude 某个已配置服务器连接失败，取决于[工具搜索](#scale-with-mcp-tool-search)，它默认开启：

* 启用工具搜索时，Claude Code 会告诉 Claude 哪个服务器失败及其连接错误，因此 Claude 会在回复中报告连接失败。Claude Code 也会在未找到匹配工具的 `ToolSearch` 结果中包含相同信息。
* 在任何[没有工具搜索的配置](#configure-tool-search)中，Claude Code 不向 Claude 报告失败的服务器连接。

### 用 channels 推送消息

MCP 服务器还可以把消息直接推送到你的会话中，使 Claude 能响应外部事件，如 CI 结果、监控告警或聊天消息。要启用此功能，你的服务器需声明 `claude/channel` 能力，并在启动时用 `--channels` 标志选择启用。要使用官方支持的 channel，请参见 [Channels](https://code.claude.com/docs/en/channels.md)；要构建自己的 channel，请参见 [Channels 参考](https://code.claude.com/docs/en/channels-reference.md)。

在 [v2 运行时](#mcp-client-runtimes)上，协商 MCP 协议修订版 2026-07-28 的 channel 服务器无法投递 channel 消息，因此 Claude Code 不会把它注册为 channel。不支持该修订版的 channel 服务器会以较早的握手连接并按原样注册。

Claude Code 默认会向 stdio 服务器询问该修订版。要让某个 stdio channel 服务器继续使用较早的握手，请把 [`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/en/env-vars) 设为 `legacy`，这会让所有服务器都使用它。

> [!TIP]
>
> 提示：
>
> * 使用 `-s` 或 `--scope` 标志指定配置的存储位置：
>   * `local`（默认）：仅你在当前项目中可用
>   * `project`：通过 `.mcp.json` 文件与项目中的所有人共享
>   * `user`：你在所有项目中都可用
> * 用 `-e` 或 `--env` 标志设置环境变量（例如 `-e KEY=value`）
> * `--transport` 和 `--header` 标志也接受 `-t` 和 `-H` 简写
> * 用 `MCP_TIMEOUT` 环境变量配置 MCP 服务器启动超时（例如 `MCP_TIMEOUT=10000 claude` 设置 10 秒超时）
> * 在该服务器的 `.mcp.json` 条目中加入以毫秒计的 `timeout` 字段，设置每个服务器的工具执行超时，例如 `"timeout": 600000` 表示十分钟。这仅对该服务器覆盖 `MCP_TOOL_TIMEOUT` 环境变量
> * 关于工具输出大小的限制，请参见 [MCP 输出限制与警告](#mcp-output-limits-and-warnings)
> * 使用 `/mcp` 对需要 OAuth 2.0 认证的远程服务器进行认证

### MCP 工具调用的时间限制

要限制 MCP 工具调用可以运行多久：

* **按服务器**：在该服务器的配置条目中加入以毫秒计的 `timeout` 字段
* **跨服务器**：设置 [`MCP_TOOL_TIMEOUT`](https://code.claude.com/docs/en/env-vars)

按服务器的 `timeout` 是每次工具调用的硬性实际耗时上限，服务器发来的进度通知不会延长它。小于 1000 的值会被忽略，转而使用 `MCP_TOOL_TIMEOUT`；该变量未设置时，使用其约 28 小时的默认值。对于 HTTP、SSE 或 [claude.ai 连接器](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai)服务器，还有第二个按请求的计时器，覆盖每个请求直到服务器返回第一个响应字节。Claude Code 把该计时器设为三个值中的最大者：60 秒、适用于该服务器的工具超时、以及 `MCP_TIMEOUT`。`MCP_TOOL_TIMEOUT` 未设置时的 28 小时默认值不参与该比较，小于 60 秒的值不会缩短该计时器。stdio 和 WebSocket 服务器没有按请求的计时器。

至少为 1000 的按服务器 `timeout` 还充当下文所述空闲超时的下限：Claude Code 绝不会比按服务器 `timeout` 更早地因空闲而中止该服务器的工具调用。

发往 MCP 服务器的工具调用，如果在空闲窗口内既无响应也无进度通知，就会以错误中止，而不是等到实际耗时上限。空闲超时适用于除 IDE 服务器和 SDK 进程内服务器之外的所有服务器类型。HTTP、SSE、WebSocket 和 [claude.ai 连接器](#use-mcp-servers-from-claude-ai)服务器的空闲窗口默认为五分钟，stdio 服务器默认为 30 分钟。

设置 [`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`](https://code.claude.com/docs/en/env-vars) 环境变量（以毫秒计）可更改空闲窗口，设为 `0` 可禁用该检查。

这些超时限制的是调用能运行多久，而不总是它阻塞会话多久：主对话中运行超过两分钟的调用会先移到后台任务。参见[长时间工具调用的自动后台化](#automatic-backgrounding-of-long-tool-calls)。

### 长时间工具调用的自动后台化

如果后台调用在 [`/tasks`](https://code.claude.com/docs/en/commands#all-commands) 中的详情视图说该调用在你退出后仍继续运行，请参见[在服务器上运行的 MCP 任务](#mcp-tasks-that-run-on-the-server)。

主对话中的 MCP 工具调用如果超过两分钟仍在运行，就会移到后台任务，而不是阻塞会话。Claude 会立即收到任务 ID 并继续工作，调用结束时结果以任务通知的形式到达。

该任务会出现在 [`/tasks`](https://code.claude.com/docs/en/commands#all-commands) 中，你也可以在那里停止它，它不会在退出会话后继续存在。任务条目显示服务器最近报告的进度。如果你停止任务，Claude Code 会取消调用并告诉 Claude 不会再有结果。停止并不保证服务器停止：它可能已经完成部分工作，也可能仍会完成。

调用在后台运行期间，按调用的限制仍然适用：由按服务器 `timeout` 或 [`MCP_TOOL_TIMEOUT`](https://code.claude.com/docs/en/env-vars) 设置的实际耗时上限，以及由 [`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`](https://code.claude.com/docs/en/env-vars) 设置的空闲超时。

你可以用这些环境变量更改或关闭自动后台化：

* 设置 [`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/en/env-vars) 环境变量（以毫秒计）可更改阈值，设为 `0` 可关闭自动后台化。设为 `0` 时，Claude 在交互式终端会话中也会[等待 MCP 任务](#make-claude-wait-for-the-result-of-an-mcp-task)
* 把 [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) 设为 `1` 可关闭自动后台化和[后台命令](https://code.claude.com/docs/en/tools-reference.md#background-commands)

有些调用从不会移到后台：

* 来自[子智能体](https://code.claude.com/docs/en/sub-agents.md)的调用，[云端的 MCP 任务](#mcp-tasks-in-the-cloud)除外
* 对 IDE 服务器的调用
* [非交互模式](https://code.claude.com/docs/en/headless.md)中的调用，除非 `CLAUDE_AUTO_BACKGROUND_TASKS` 设为 `1`，因为一次性运行可能在结果到达前就结束

正在等待一个打开的 [elicitation 对话框](#respond-to-mcp-elicitation-requests) 的调用，在对话框打开期间不会被后台化；服务器是在等你的输入而非变慢，因此 Claude Code 会推迟移动，直到对话框关闭。

### 在服务器上运行的 MCP 任务

MCP 任务是由 MCP 服务器使用 [MCP tasks 扩展](https://modelcontextprotocol.io/extensions/tasks/overview)自行运行的长时间作业，例如导出报告或构建。在主对话中，服务器接受作业后 Claude 的工具调用就会返回，因此除非你[让 Claude 等待](#make-claude-wait-for-the-result-of-an-mcp-task)，Claude 会继续工作。作业结束时，记录会说明这一点，Claude 会拿到结果。向 Claude 索取即可。

与此同时，页脚会显示 `1 MCP task` 这样的计数，Claude Code 通过与服务器核对状态来跟踪该任务。远程服务器上的任务在你退出后仍会继续运行。要再次跟踪它，请[恢复同一会话](#exit-clear-or-resume-while-an-mcp-task-runs)。

> [!NOTE]
>
> MCP 任务需要 Claude Code v2.1.304 或更高版本。[调用成为 MCP 任务所需的条件](#requirements-for-mcp-tasks)列出了哪些会话和服务器能获得它们。

#### 停止 MCP 任务或获取其结果

要停止正在运行的任务，请在 [`/tasks`](https://code.claude.com/docs/en/commands#all-commands) 中选中它并按 `x`，或让 Claude 来做。Claude Code 会停止跟踪该任务并请服务器取消它，不过服务器仍可能完成它。请先从 `/mcp` 重连已断开的服务器，以便取消请求能够发出。Claude Code 无法再次跟踪已停止的任务。按 `Esc` 不会停止后台任务。

任务结束时，记录中会出现类似下面的一行：

```text
MCP task <server task id> (<server>/<tool>) completed.
```

结果会交给 Claude，而不是写入记录，因此请向 Claude 索取。如果结果到达时 Claude 空闲，Claude 会主动开始处理。当[子智能体的调用](#requirements-for-mcp-tasks)在终端会话中成为任务时，子智能体会等待结果。

#### 回答 MCP 任务的问题

运行中的任务可以打开 [elicitation 对话框](#respond-to-mcp-elicitation-requests)来请你输入。`/tasks` 打开期间，该对话框保持隐藏，因此请关闭 `/tasks` 再回答。拒绝也是对服务器的回答，服务器随后决定任务是否继续。

除非你已把 Claude 设为[等待结果](#make-claude-wait-for-the-result-of-an-mcp-task)，否则可在对话框中按 `Esc` 稍后回答。要重新打开问题，请运行 `/tasks`，打开该任务的详情，按 `Enter`。稍后回答需要 Claude Code v2.1.324 或更高版本。

在交互式终端会话之外，请确认你能否回答，因为某些会话会取消任务：

* **[`claude -p`](https://code.claude.com/docs/en/headless) 运行和 Agent SDK 会话**：Claude Code 会请服务器取消任务，而不运行你的 [`Elicitation` hooks](https://code.claude.com/docs/en/hooks#elicitation) 或调用 Agent SDK 的 `onElicitation` 回调
* **VS Code 和本地桌面应用会话**：参见 [VS Code 和桌面应用中的 MCP 任务](#mcp-tasks-in-vs-code-and-desktop)
* **云会话和 claude.ai 聊天**：参见[在云端回答 MCP 任务的问题](#mcp-task-questions-in-the-cloud)

#### MCP 任务运行期间的退出、清除或恢复

远程服务器上的任务在你退出后继续运行。stdio 服务器的进程会在 Claude Code 退出时停止，尽管 `/tasks` 说该服务器上的任务会继续运行。除非该服务器的文档说明工作能比进程活得更久，否则请让这些任务先完成，或在 `/tasks` 中停止它们。

| 情形 | 任务会怎样 | 你可以做什么 |
| - | - | - |
| 你运行 `/clear` 或 `/branch`，或 `/resume` 另一个会话 | Claude Code 保持打开期间，结果会到达你当前的对话 | 退出后，用 `claude --resume` 恢复任务启动时所在的会话 |
| 你退出 Claude Code | 没有任何退出选项会取消远程服务器的任务，即使退出对话框在 `The following will stop when you exit:` 下列出它 | 先在 `/tasks` 中停止它，或稍后恢复同一会话 |
| 你以交互方式回到任务所在会话：`claude --resume`、`claude --continue` 或 `/resume` | 服务器连接后，Claude Code 会再次跟踪该任务；如果它在此期间已完成且服务器仍知道它，Claude 会拿到结果 | 保持服务器名称和连接设置不变 |
| 你在一次性 `claude -p "<prompt>"` 运行中用 `--resume` 或 `--continue` 恢复任务所在会话 | 该运行不会跟踪任务 | 以交互方式恢复，或使用 `--input-format stream-json` |
| 你启动新会话或使用 `--fork-session` | 新会话不会跟踪任务 | 恢复启动它的那个会话 |

#### 调用成为 MCP 任务所需的条件

云端情况见[云会话和 claude.ai 聊天中的 MCP 任务](#mcp-tasks-in-the-cloud)。在其他地方，工具调用只有满足以下全部条件才会成为 MCP 任务：

* 服务器支持任务
* 服务器是以[协议修订版 2026-07-28](#mcp-client-runtimes) 连接的 HTTP、stdio 或 claude.ai 连接器服务器。设置 [`MCP_SDK_GENERATION=v1` 或 `MCP_PROTOCOL_NEGOTIATION=legacy`](https://code.claude.com/docs/en/env-vars) 会排除这种情况
* Anthropic 已为你这类会话开启 MCP 任务：
  * 终端 CLI 会话、[Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 会话和 [GitHub Actions](https://code.claude.com/docs/en/github-actions.md) 运行在 v2.1.304 或更高版本上有这些任务
  * 对于 VS Code 扩展和桌面应用中的本地会话，见 [VS Code 和桌面应用中的 MCP 任务](#mcp-tasks-in-vs-code-and-desktop)
* 如果[功能开关获取已关闭](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)（例如在 Amazon Bedrock 上或关闭遥测时），你需要 Claude Code v2.1.317 或更高版本上的交互式终端会话
* 调用来自以下之一：
  * 主对话
  * 主对话启动的非 [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation) [子智能体](https://code.claude.com/docs/en/sub-agents.md)，且位于[获取功能开关](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的交互式终端会话中、版本为 v2.1.331 或更高。服务器不能是[在子智能体自己的文件中定义的](https://code.claude.com/docs/en/sub-agents.md#scope-mcp-servers-to-a-subagent)那种
* 会话是交互式的，或者 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 会话或读取 `--input-format stream-json` 的 `claude -p` 运行满足：
  * [`CLAUDE_AUTO_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) 为 `1`
  * `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` 不为 `1`
  * `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` 不为 `0`

其他任何调用都是普通工具调用，其中哪些会移到后台由[长时间工具调用的自动后台化](#automatic-backgrounding-of-long-tool-calls)说明。

请保持 Agent SDK 或 stream-json 会话的输入处于打开状态，因为输入关闭后，运行[不会等待 MCP 任务](https://code.claude.com/docs/en/headless.md#mcp-work-when-a-non-interactive-run-ends)。一次性 `claude -p "<prompt>"` 运行不会获得 MCP 任务。

#### VS Code 和桌面应用中的 MCP 任务

MCP 任务可以在 [VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)和本地[桌面应用](https://code.claude.com/docs/en/desktop.md)会话中工作。两者都需要 Claude Code v2.1.331 或更高版本，以及[获取功能开关](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话。

以下情况请使用终端会话：

* **桌面应用中的 claude.ai 连接器**：它在本地会话中不会获得任务
* **来自 `claude_desktop_config.json` 的服务器**：它同样不会获得任务，因此请先[把它添加到 CLI](#installing-mcp-servers)
* **会提问的任务**：除非你设置了接受该请求的 [`Elicitation` hook](https://code.claude.com/docs/en/hooks#elicitation)，否则任务在提问时可能结束：
  * **VS Code**：你无法回答，因此 Claude Code 会请服务器取消任务
  * **桌面应用**：如果任务在 Claude 仍在回复你的消息时提问，可能会打开一个提示让你回答。如果没有打开或你拒绝，Claude Code 会请服务器取消任务。

服务器接受作业后，你可以在 VS Code 的 [`/tasks`](https://code.claude.com/docs/en/vs-code#monitor-background-processes) 或桌面应用的 [**Background tasks** 窗格](https://code.claude.com/docs/en/desktop.md#watch-background-tasks)中查看或停止该任务。如果 Claude 等待调用期间没有出现任何行，或工具失败，请检查这些原因：

* **`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` 为 `0` 或 `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` 为 `1`**：移除它（例如从 [`settings.json`](https://code.claude.com/docs/en/settings) 的 `env` 中），然后启动新会话
* **Claude Code 早于 v2.1.331**：在 [VS Code](https://code.claude.com/docs/en/vs-code.md#install-the-extension) 或[桌面应用](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab)中检查版本，然后更新扩展或应用并启动新会话。如果最新更新仍带有较早版本，请使用终端会话，直到某次更新带来 v2.1.331 或更高版本。
* **更新后的第一个会话**：MCP 任务[可能在该会话中缺失](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade)，因此请再启动一个

如果经过这些检查后调用仍不成为任务，请使用终端会话。如果在那里也不成为任务，请参见[调用成为 MCP 任务所需的条件](#requirements-for-mcp-tasks)。

#### 云会话和 claude.ai 聊天中的 MCP 任务

在云端，MCP 任务可与支持它们的、使用[协议修订版 2026-07-28](#mcp-client-runtimes) 的 [claude.ai 连接器](#use-mcp-servers-from-claude-ai)一起工作。工具调用可在这些地方成为任务：

* 你在 Anthropic 托管环境中自行启动的[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)
* Pro、Max、Ultra 和 Team 计划上[统一 Claude 体验](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)中的新聊天

并非每个已有聊天都有任务。如果只能在任务中工作的工具在这些计划的某个已有聊天中失败，请试试新建聊天。

只有部分账户能在这些其他地方获得 MCP 任务：

* Free 和 Enterprise 计划上统一 Claude 体验中的新聊天
* 在没有统一体验的账户上，**Cowork** 选项，其消息框提供 **Chat** 或 **Cowork** 选择
* 你从聊天或 Cowork 中[安排的计划重复工作](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork)

你无法通过设置在你的账户上开启 MCP 任务。如果只能在任务中工作的工具在其中某个地方失败，请在付费计划的终端会话中运行它。

在云会话中，来自 `.mcp.json` 或插件的服务器不会获得任务，因此只能在任务中工作的工具会返回服务器的错误。请改为把远程服务器添加为连接器。

以下情况预期调用不会成为任务，请从终端会话运行需要任务的工具：

* [项目](https://code.claude.com/docs/en/claude-projects.md)线程
* 无痕聊天
* Claude Code 的[云端计划任务](https://code.claude.com/docs/en/routines.md)

在有任务的云会话和聊天中，[子智能体](https://code.claude.com/docs/en/sub-agents.md)的调用也可以成为任务。这要求子智能体由主对话启动，且不是 [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)。如果任务在两分钟内结束，子智能体会拿到结果。对于更长的任务，[结果](#mcp-task-results-in-the-cloud)会进入主对话。

#### 在云端回答 MCP 任务的问题

当任务在云会话或聊天中向你提问时，请在权限提示上选择 **Allow**，然后在打开的表格中回答。如果该提示被拒绝，或表格在你回答前关闭，任务会继续等待，因此请让 Claude 再次显示该问题。

你无法在 **Cowork** 选项或你安排的计划重复工作中回答。如果 Claude 在那里或其他任何会话或聊天中报告该问题取消了任务，请从交互式终端会话重新启动该任务。

#### 在云端检查或停止 MCP 任务

要检查或停止正在运行的 MCP 任务，请在启动它的云会话或 claude.ai 聊天中让 Claude 去做，例如 `stop the export task`。在电脑上的 claude.ai 聊天中，如果出现了启动该任务的工具调用，你还可以将鼠标悬停在其上并选择 **Stop**。

两种停止方式之后服务器都可能仍会完成作业，因此请之后让 Claude 检查该任务。如果作业仍在运行，请在服务器的其他工具或运行它的服务中寻找取消办法。

#### 在云端获取 MCP 任务的结果

如果任务结果尚未到达云会话或聊天，请发一条消息让 Claude Code 再次检查该任务。任务运行期间你可以离开。当它完成或失败时，Claude 通常会主动接收结果，即使是在因不活跃而停止的会话中也是如此。

当 Claude 报告任务出现问题时，后续步骤如下：

* **任务因向你提问而被取消**：你[无法](#mcp-task-questions-in-the-cloud)在该会话或聊天中回答，因此请从交互式终端会话重新启动该任务
* **状态检查失败后停止跟踪**：作业可能仍在运行，因此请让 Claude 再次检查。如果没有结果，请让 Claude 用服务器的其他工具查明结果
* **服务器不再知道该任务**：结果可能已丢失，因此在重新运行作业之前，请让 Claude 用服务器的其他工具查明结果
* **任务达到七天的跟踪上限**：作业可能仍在运行。在云会话中，请让 Claude 再次检查。在聊天中，请让 Claude 用服务器的其他工具查明结果

#### MCP 任务的状态消息

任务 `/tasks` 条目或其结束行中的这些消息表示 Claude Code 无法联系服务器或任务。当其中一条显示在 `/tasks` 中时，作业可能仍在运行：Claude Code 不会动它，并继续检查。`300s` 消息和配置消息即使在恢复联系后也会留在条目上。

| 消息 | 发生了什么 | 你可以做什么 |
| - | - | - |
| `reconnecting…` | 自恢复以来服务器未应答，或状态检查没有得到答复 | 如果持续存在，请从 `/mcp` 重连 |
| `needs a sign-in to <server>` | 服务器拒绝了状态检查 | 从 `/mcp` 登录 |
| `status requests come back with errors; retrying…` | 服务器或其前面的代理以错误答复状态检查 | 等待 Claude Code 重试 |
| `server '<name>' did not reconnect within 300s` | 五分钟内没有成功应答的检查，例如连接断开或服务器被禁用 | 从 `/mcp` 重连 |
| `server '<name>' asked for a sign-in, and none was accepted within 300s` | 五分钟后服务器仍要求登录 | 从 `/mcp` 登录 |
| `status requests to server '<name>' came back with errors, and none succeeded in 300s` | 五分钟的错误应答 | 检查服务器自身的健康状态或日志 |
| `server '<name>' is not configured in this session; the task may still be running on it` | 该会话中没有这个名字的服务器，例如它被移除、重命名或从 `--mcp-config` 中遗漏，或者某个 claude.ai 连接器仍在加载 | 用相同的名称恢复该服务器，然后再次恢复会话。对于正在加载的连接器，无需操作：连接器出现后 Claude Code 会跟踪该任务 |
| 以 `server '<name>' was reconfigured to a different transport since this task was created` 开头的消息 | 存在同名服务器，但其连接设置自任务开始后发生了变化，如 URL、命令、参数、环境变量、标头或超时 | 恢复先前的设置，然后再次恢复会话 |
| `the server rejected this task's id; asking again…` | 服务器说它不知道该任务 ID。Claude Code 会继续询问最多五分钟 | 等待：如果服务器重新识别该 ID，消息会消失，或者随后出现 `outcome unknown.` 行 |
| 以 `outcome unknown.` 结尾的记录行，其中一种形式为 `expired on the server: outcome unknown.` | 服务器拒绝了该 ID 或以另一个永久性错误拒绝，Claude Code 停止跟踪该任务 | 第二次调用可能重复工作。再次调用该工具之前，请从服务器查明已完成的工作，例如让 Claude 使用服务器的其他工具 |

#### MCP 任务的时间限制

在[云会话和 claude.ai 聊天](#mcp-task-results-in-the-cloud)之外，后台任务默认没有 Claude Code 时间限制。[工具调用时间限制](#time-limits-on-mcp-tool-calls)（包括实际耗时上限和空闲超时）在服务器以任务应答该调用之前一直适用。如果你[让 Claude 等待](#make-claude-wait-for-the-result-of-an-mcp-task)，它们对整个任务都适用。已应答的状态检查算作空闲超时的活动。

#### 让 Claude 等待 MCP 任务的结果

要在交互式终端会话中让 Claude 等待任务结果，请设置两个环境变量之一，例如在 [`settings.json`](https://code.claude.com/docs/en/settings) 的 `env` 块中：

* **[`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/en/env-vars) 设为 `0`**：Claude 会等待每次 MCP 工具调用直到调用结束
* **[`CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`](https://code.claude.com/docs/en/env-vars) 设为 `1`**：Claude 会等待任务结果。在[自动后台化](#automatic-backgrounding-of-long-tool-calls)开启时，默认会在两分钟后移动调用，因此短任务原地完成，长任务不会阻塞你。被移动的调用是普通后台调用，而不是 MCP 任务。它不会在退出会话后继续存在

Claude 等待期间，按 `Esc` 或达到[实际耗时上限或空闲超时](#time-limits-on-mcp-tasks)会结束调用，Claude Code 会请服务器取消该任务。

如果你把 `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` 设为 `1` 或使用[裸模式](https://code.claude.com/docs/en/headless.md#start-faster-with-bare-mode)启动，仅此并不会让 Claude 等待 MCP 任务。这个例子把 `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` 设为 `0`，因此 Claude 会等待每次 MCP 工具调用：

```json settings.json
{
  "env": {
    "CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS": "0"
  }
}
```

### 面向服务器作者的 MCP 任务

如果你构建 MCP 服务器，可以用任务来应答长时间运行的 `tools/call`。[MCP tasks 扩展](https://modelcontextprotocol.io/extensions/tasks/overview)定义了你要发送的消息。在[协议修订版 2026-07-28](#mcp-client-runtimes) 连接上，每个请求都会在 `params._meta["io.modelcontextprotocol/clientCapabilities"]` 中携带 Claude Code 的客户端能力，其中 `extensions` 下有 `"io.modelcontextprotocol/tasks": {}`。[无法成为任务](#requirements-for-mcp-tasks)的 `tools/call` 请求会省略该扩展。

#### 用任务应答调用

仅当请求携带该扩展时才用任务应答，否则调用会以工具错误 `Unsupported result type 'task' for tools/call` 失败。如果你的应答没有 `taskId` 或没有有效的 `status`，调用也会以同样方式失败。任务对象是你的 `tools/call` 响应的 JSON-RPC `result`，不需要 `content` 数组，这里包含可选的 `statusMessage` 和 `pollIntervalMs`：

```json
{
  "resultType": "task",
  "taskId": "build-7f3a9c2e",
  "status": "working",
  "statusMessage": "Compiling, 40 of 212 files done",
  "createdAt": "2026-10-22T14:03:07Z",
  "lastUpdatedAt": "2026-10-22T14:03:07Z",
  "ttlMs": null,
  "pollIntervalMs": 10000
}
```

| 字段 | Claude Code 如何处理 |
| - | - |
| `resultType` | 设为 `"task"` 以把回复标记为任务。没有它，Claude Code 会把回复读作普通结果 |
| `taskId` | 必需。最多 128 个可打印 ASCII 字符且不含空格，否则 Claude 会得到以 `MCP server "<name>" returned a malformed task handle for tool "<tool>"` 开头的工具错误。请让该 ID 在跨连接时可应答，因为恢复后 Claude Code 会在新连接上询问它 |
| `status` | 必需。取值为 `working`、`input_required`、`completed`、`failed` 或 `cancelled` 之一。其他值会产生 `Unsupported result type` 错误 |
| `createdAt`、`lastUpdatedAt`、`ttlMs` | tasks 扩展要求，`ttlMs` 可以为 `null`。Claude Code 不会因为 `ttlMs` 已过而丢弃任务 |
| `pollIntervalMs` | 可选。`tasks/get` 请求之间的毫秒数，每次从 `tasks/get` 响应中重新读取。在云端之外，Claude Code 会把该值限制在 250 到 30000 之间，字段缺失或为 `null` 时使用 2000。云端见[选择存活时间和轮询间隔](#choose-a-time-to-live-and-a-poll-interval) |
| `statusMessage` | 可选。`/tasks` 显示的是你最近一次 `tasks/get` 响应中的值，而不是这第一次的值，省略该字段的响应会清除它。[Claude Code 的状态消息](#status-messages-on-an-mcp-task)可能取而代之 |

Claude Code 接受省略 `createdAt`、`lastUpdatedAt` 或 `ttlMs`，或把 `pollIntervalMs` 设为 `null` 的任务应答。在 v2.1.317 之前，这种调用会以 `Unsupported result type` 错误失败。要兼容那些版本，请发送 tasks 扩展要求的那三个字段，并把 `pollIntervalMs` 作为数字发送或干脆不发送。

在 HTTP 或 claude.ai 连接器服务器上，任务应答必须在[按请求计时器](#time-limits-on-mcp-tool-calls)内开始，因此请先接受作业并应答，然后再做工作。

#### 报告状态、结果和问题

任务应答之后，Claude Code 会立即发送带 `{ "taskId": ... }` 的 `tasks/get`，然后每个[轮询间隔](#choose-a-time-to-live-and-a-poll-interval)重复一次。tasks 扩展要求你的响应携带 `"resultType": "complete"`，以及 `taskId`、`status`、`createdAt`、`lastUpdatedAt` 和 `ttlMs`。`ttlMs` 可以为 `null`，`statusMessage` 和 `pollIntervalMs` 可选。

这个例子报告构建已完成：

```json
{
  "resultType": "complete",
  "taskId": "build-7f3a9c2e",
  "status": "completed",
  "createdAt": "2026-10-22T14:03:07Z",
  "lastUpdatedAt": "2026-10-22T14:09:41Z",
  "ttlMs": null,
  "result": {
    "content": [{ "type": "text", "text": "Build succeeded: 212 files, 0 warnings" }]
  }
}
```

| 状态、方法或响应 | Claude Code 如何处理 |
| - | - |
| `working` | 继续轮询 |
| `completed` | 把正常的 `tools/call` 结果放在顶层 `result` 对象中交给 Claude。其中的 `isError: true` 会报告为失败 |
| `failed` | 告诉 Claude 顶层 `error` 对象 `{ code, message, data }` 的 `message`，tasks 扩展要求失败任务必须提供它。没有该 `message` 时，Claude 会改得到 `statusMessage`，再没有则是 `Task failed` |
| `cancelled` | 告诉 Claude `statusMessage`，没有则告诉 `Task was cancelled by the server` |
| `input_required` | 读取 `inputRequests`，这是一个把你自己选的键映射到 `{ method, params }` 的对象。Claude Code 通过 `tasks/update` 用 `{ taskId, inputResponses }` 对每个键应答一次，其中 `inputResponses` 把同一个键映射到该请求的结果。每个任务超过 16 个的键会被忽略 |
| `inputRequests` 中的方法 | `elicitation/create` 会在交互式终端会话中触达真人。云端见[真人可以在哪里回答](#mcp-task-questions-in-the-cloud)。`roots/list` 在云端之外提供。不要在[云会话和 claude.ai 聊天](#mcp-tasks-in-the-cloud)中依赖它。当 Claude Code 无法处理某个请求时，它会请服务器取消任务 |
| 其他 `status` 值 | Claude Code 会请服务器取消任务，并向 Claude 报告为失败 |
| JSON-RPC 错误 `-32602` | 读作未知任务 ID。对于云端之外的后台任务，Claude Code 会继续询问最多五分钟，然后向 Claude 报告结果未知。在云会话和 claude.ai 聊天中，同样预期约五分钟的重试，然后报告[服务器已不再知道该任务](#mcp-task-results-in-the-cloud) |
| `tasks/cancel` | 会发送，例如当 Claude 或真人在服务器已连接时停止任务。退出时不会发送 |
| `tasks/result`、`tasks/list`、`notifications/tasks` | 不使用，因此请把结果放在你的 `tasks/get` 响应中 |

#### 选择存活时间和轮询间隔

已完成任务的结果至少保留一小时，条件允许的话更久。真人可以在远程服务器任务运行期间退出，稍后[恢复会话](#exit-clear-or-resume-while-an-mcp-task-runs)。只有你的服务器仍知道该任务时，Claude 才能拿到结果。

在你的 `tools/call` 应答和 `tasks/get` 响应中设置 `ttlMs` 和 `pollIntervalMs`，均以毫秒计：

* **`ttlMs`**：报告你的服务器保留任务多久，从任务创建时算起。发送你最长运行时间加上保留结果的时间，例如 30 分钟的作业加一小时为 `5400000`。如果你的服务器无限期保留任务，则发送 `null`
* **`pollIntervalMs`**：对于运行超过一分钟的作业，发送 10000 到 30000，这样服务器答复的状态检查更少。对于更短的作业，发送 2000，让 Claude 更早拿到结果

在[云会话和 claude.ai 聊天](#mcp-tasks-in-the-cloud)中，状态检查可能比你 `pollIntervalMs` 要求的更稀疏，因此请按这些间隔规划：

* **新任务**：预期检查遵循 1000 到 30000 的 `pollIntervalMs`。较低的值可能被提高到 1000。如果省略该字段，预期检查间隔最多 10 秒
* **较早的任务**：任务满一分钟后检查可能放慢到每 10 秒一次，满 10 分钟后放慢到每 30 秒一次
* **大于 30000 的值**：检查可能按发送的值进行并延迟结果，因此请保持在 30000 或以下

### 插件提供的 MCP 服务器

[插件](https://code.claude.com/docs/en/plugins/overview.md)可以捆绑 MCP 服务器，在你启用插件时提供工具和集成。

**插件 MCP 服务器如何工作**：

* 插件在插件根目录的 `.mcp.json` 中或 `plugin.json` 内联定义 MCP 服务器
* 启用插件时，Claude Code 会自动启动其 MCP 服务器
* Claude Code 会把插件 MCP 工具与手动配置的 MCP 工具一并提供
* 你通过安装或卸载插件来添加和移除插件服务器，而不是用 `/mcp` 命令。你仍可在 `/mcp` 中[把已安装的插件服务器切换为关闭](#disable-a-server-without-removing-it)，这会阻止 Claude Code 连接它而不移除插件

**插件 MCP 配置示例**：

在插件根目录的 `.mcp.json` 中：

```json
{
  "mcpServers": {
    "database-tools": {
      "command": "${CLAUDE_PLUGIN_ROOT}/servers/db-server",
      "args": ["--config", "${CLAUDE_PLUGIN_ROOT}/config.json"],
      "env": {
        "DB_URL": "${DB_URL}"
      }
    }
  }
}
```

或在 `plugin.json` 中内联：

```json
{
  "name": "my-plugin",
  "mcpServers": {
    "plugin-api": {
      "command": "${CLAUDE_PLUGIN_ROOT}/servers/api-server",
      "args": ["--port", "8080"]
    }
  }
}
```

**插件 MCP 特性**：

* **自动生命周期**：服务器在这些时点连接和断开：
  * 会话启动时，Claude Code 会自动连接已启用插件的服务器。在 `/mcp` 中，你之前用过的远程（HTTP 或 SSE）插件服务器可能显示 [`cached` 状态](#server-status-detail)；Claude 第一次调用其某个工具时，Claude Code 才连接它。当 stdio 插件服务器的连接在不到 15 分钟前失败过时，Claude Code 会[跳过连接](https://code.claude.com/docs/en/errors.md#skipping-connection-recent-failure-cached)
  * 如果你在会话期间启用或禁用插件，Claude Code 会在更改生效时连接或断开其 MCP 服务器。何时生效见[不重启应用插件更改](https://code.claude.com/docs/en/plugins/cli-reference.md#reload-plugins)。在没有交互式终端的会话中，`/reload-plugins` 不会连接或断开插件 MCP 服务器；这些更改在你的下一个会话中生效
  * 重载时，Claude Code 会保留配置未变的插件服务器的活动连接；当你从 Agent SDK [替换会话的 MCP 服务器列表](https://code.claude.com/docs/en/agent-sdk/typescript.md#mcpsetserversresult)且未指定名称时，也同样处理
  * 在 v2.1.246 或更高版本上用 [`/cd` 移动会话](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory)时，Claude Code 会连接新目录设置所启用插件的服务器，并断开不再启用的插件的服务器，因此移动后无需运行 `/reload-plugins`
  * 在[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中，对尚未连接的插件服务器的 MCP 调用（例如空闲会话唤醒后立即发生）会按需启动服务器并等待其连接
* **路径占位符**：`${CLAUDE_PLUGIN_ROOT}` 解析为插件的安装目录，`${CLAUDE_PLUGIN_DATA}` 解析为其[持久状态](https://code.claude.com/docs/en/plugins/components.md#path-variables-and-persistent-data)目录，`${CLAUDE_PROJECT_DIR}` 解析为稳定的项目根目录。替换适用于：
  * `stdio` 服务器：`command`、`args`、`env`
  * `http`、`sse` 和 `ws` 服务器：`url`、`headers` 和 `headersHelper`
* **用户环境访问**：可访问与手动配置服务器相同的环境变量
* **多种传输类型**：支持 stdio、SSE、HTTP 和 WebSocket 传输，不过传输支持可能因服务器而异

插件服务器会出现在 `/mcp` 中，并带有表明它们来自插件的指示。

`claude mcp get` 会隐藏为插件的 stdio 或 WebSocket 服务器配置的值，因为它们可能携带凭据：

* **stdio 服务器**：打印 `Command: stdio`、空的 `Args:` 行，以及每个环境变量为 `NAME=[REDACTED]`
* **WebSocket 服务器**：打印 `URL: ws` 和每个标头为 `<name>: [REDACTED]`，`claude mcp list` 则用 `ws` 代替 URL

要查看插件配置了什么，请[在磁盘上找到该插件](https://code.claude.com/docs/en/plugins/loading.md#find-plugins-on-disk)并阅读其 `.mcp.json` 或 `plugin.json`。

**插件 MCP 工具名**：

来自插件捆绑 MCP 服务器的工具，其可调用名称同时包含插件名和服务器键。完整形式为 `mcp__plugin_<plugin-name>_<server-name>__<tool-name>`，其中 `A-Z`、`a-z`、`0-9`、`_` 和 `-` 之外的任何字符都替换为 `_`。对于名为 `my-plugin` 的插件中捆绑的 `database-tools` 服务器，`query` 工具可按如下方式调用：

```
mcp__plugin_my-plugin_database-tools__query
```

在[权限规则](https://code.claude.com/docs/en/permissions.md)、skill 的 `allowed-tools` 列表、[子智能体的 `tools` 字段](https://code.claude.com/docs/en/sub-agents#available-tools)或 [hook 匹配器](https://code.claude.com/docs/en/hooks.md#match-mcp-tools)中引用该工具时，请使用这个完整名称。针对裸服务器键编写的 hook 匹配器（如 `mcp__database-tools__.*`）永远不会对插件捆绑的服务器触发。

服务器本身以带作用域的名称 `plugin:<plugin-name>:<server-name>` 注册，例如 `plugin:my-plugin:database-tools`。在需要配置的服务器名的地方（如 [`mcp_tool` hook 的 `server` 字段](https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields)），请使用该名称。

关于在插件中捆绑 MCP 服务器的详情，请参见[插件组件参考](https://code.claude.com/docs/en/plugins/components.md#mcp-servers)。

## MCP 安装作用域

MCP 服务器可在三个作用域中配置。你选择的作用域控制服务器在哪些项目中加载，以及配置是否与团队共享。管理员还可以通过[托管配置](#managed-mcp-configuration)为每个用户部署或提供服务器。

| 作用域 | 加载于 | 与团队共享 | 存储于 |
| - | - | - | - |
| [本地](#local-scope) | 仅当前项目 | 否 | `~/.claude.json` |
| [项目](#project-scope) | 仅当前项目 | 是，通过版本控制 | 项目根目录的 `.mcp.json` |
| [用户](#user-scope) | 你的所有项目 | 否 | `~/.claude.json` |

### 本地作用域

本地作用域是默认值。本地作用域的服务器只在你添加它的项目中加载，并且仅你私有。Claude Code 把它存储在该项目路径下的 `~/.claude.json` 中。请把本地作用域用于个人开发服务器、实验性配置，或带有你不想纳入版本控制的凭据的服务器。

> [!NOTE]
>
> MCP 服务器的「本地作用域」一词与一般的本地设置不同。MCP 本地作用域服务器存储在 `~/.claude.json`（你的主目录）中，而一般本地设置使用 `.claude/settings.local.json`（在项目目录中）。设置文件位置的详情见[设置](https://code.claude.com/docs/en/settings.md#where-settings-live)。

```bash
# Add a local-scoped server (default)
claude mcp add --transport http stripe https://mcp.stripe.com

# Explicitly specify local scope
claude mcp add --transport http stripe --scope local https://mcp.stripe.com
```

该命令会把服务器写入 `~/.claude.json` 中当前项目的条目。下面的例子展示了从 `/path/to/your/project` 运行时的结果：

```json
{
  "projects": {
    "/path/to/your/project": {
      "mcpServers": {
        "stripe": {
          "type": "http",
          "url": "https://mcp.stripe.com"
        }
      }
    }
  }
}
```

### 项目作用域

项目作用域的服务器把配置存储在项目根目录的 `.mcp.json` 文件中，实现团队协作。添加项目作用域的服务器时，Claude Code 会自动以合适的配置结构创建或更新该文件。请把 `.mcp.json` 纳入版本控制，这样团队中的每个人都能获得相同的 MCP 工具和服务。

```bash
# Add a project-scoped server
claude mcp add --transport http shared-server --scope project https://example.com/mcp
```

生成的 `.mcp.json` 文件遵循标准化格式：

```json
{
  "mcpServers": {
    "shared-server": {
      "type": "http",
      "url": "https://example.com/mcp"
    }
  }
}
```

出于安全考虑，交互式会话在使用 `.mcp.json` 文件中的项目作用域服务器之前会提示批准。要重置这些批准选择，请运行 `claude mcp reset-project-choices`。

在 `claude -p` 运行、[Agent SDK](https://code.claude.com/docs/en/headless.md) 会话，以及[项目](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)线程之外的[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中，Claude Code 无法显示该提示：它会不经询问就加载项目作用域的服务器。对于你在 `bypassPermissions` 模式下启动、且用户设置或托管设置中设了 [`skipDangerousModePermissionPrompt`](https://code.claude.com/docs/en/settings-reference#skipdangerousmodepermissionprompt) 的会话，Claude Code 也会跳过该提示。要无论如何把某个服务器排除在外：

* 把它加入 [`disabledMcpjsonServers`](https://code.claude.com/docs/en/settings-reference#disabledmcpjsonservers)，这会在所有权限模式下阻止它。
* 用 [`--setting-sources`](https://code.claude.com/docs/en/cli-reference#cli-flags) 或 SDK 的 `settingSources` 选项完全排除项目设置。
* 用 [`--strict-mcp-config`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动会话。Claude Code 随后会加载你通过 `--mcp-config` 传入的服务器，并跳过在 `.mcp.json` 等位置配置的服务器。为 Claude Code 未加载的项目作用域服务器跳过批准提示需要 Claude Code v2.1.246 或更高版本。在托管 MCP 文件下该标志的作用，见[用 managed-mcp.json 独占控制](https://code.claude.com/docs/en/managed-mcp.md#exclusive-control-with-managed-mcp-json)。

[项目服务器批准与工作区信任](#project-server-approvals-and-workspace-trust)介绍了提交到仓库的批准如何与工作区信任交互。

### 用户作用域

用户作用域的服务器存储在 `~/.claude.json` 中，提供跨项目可用性，让你机器上的所有项目都能使用，同时仍仅对你的用户账户私有。这个作用域适合个人实用服务器、开发工具，或你在不同项目中经常使用的服务。

```bash
# Add a user server
claude mcp add --transport http hubspot --scope user https://mcp.hubspot.com/anthropic
```

### 作用域层级与优先级

当同一个服务器在多个地方定义时，Claude Code 只连接一次，使用优先级最高来源中的定义。该来源的整个服务器条目都会被使用；字段不会跨作用域合并。

1. 本地作用域
2. 项目作用域
3. 用户作用域
4. [插件提供的服务器](https://code.claude.com/docs/en/plugins/components.md#mcp-servers)
5. [claude.ai 连接器](#use-mcp-servers-from-claude-ai)。在 `claude -p`、Agent SDK 和 VS Code 会话中，连接器的优先级高于插件提供的服务器。

Claude Code 按名称匹配三个作用域中的重复项。它按端点匹配插件和连接器，因此指向与上方已启用服务器相同 URL 或命令的插件或连接器会被视为重复。

两个 URL 拼写只有在协议或主机字母大小写、协议默认端口（如 `https` 上的 `:443`）或末尾斜杠方面不同时，才算作同一端点。路径、查询串、用户信息或非默认端口不同，则算作两个服务器。

你所在组织通过 [`managedMcpServers`](https://code.claude.com/docs/en/managed-mcp#provide-servers-through-managed-settings) 托管设置提供的服务器，优先级高于以上所有，因此当其中某个与它重复时，Claude Code 会连接组织的定义。需要 Claude Code v2.1.259 或更高版本。

### `.mcp.json` 中的环境变量展开

Claude Code 支持在 `.mcp.json` 文件中展开环境变量，让团队既能共享配置，又能灵活处理机器特定路径和 API 密钥等敏感值。

你可以在服务器的 `command`、`args`、`env`、`url` 或 `headers` 值中引用环境变量，有两种形式：

* `${VAR}`：展开为环境变量 `VAR` 的值
* `${VAR:-default}`：若 `VAR` 已设置则展开为 `VAR` 的值，未设置则展开为 `default`

#### 带变量展开的示例

在这个服务器条目中，URL 是 `API_BASE_URL` 的值后接 `/mcp`，默认值为 `https://api.example.com`，API 密钥来自 `API_KEY`：

```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    }
  }
}
```

#### 未设置且无默认值的变量

如果引用的环境变量未设置且没有默认值，配置仍会加载：Claude Code 会在 `claude mcp list` 输出中为该服务器报告缺少变量的警告，并原样使用未展开的 `${VAR}` 文本。请设置该变量或加上 `:-default` 回退，以便服务器以你期望的值启动。在远程服务器的 `url` 和 `headers` 中，某些凭据变量则会[读作空值](#credential-variables-that-read-as-empty)，且不发出警告。

#### 设为空字符串的变量

如果你把变量设为空字符串，它算作已设置，因此 `${VAR:-default}` 引用会展开为空字符串，而不是 `default`。以[示例服务器](#example-with-variable-expansion)为例，如果你把 `API_BASE_URL` 设为空字符串，其 `url` 会变成 `/mcp`，`claude mcp list` 会报告 `'url' is not a valid URL`。要使用默认值，请取消设置该变量，而不是设为空字符串。

#### 读作空值的凭据变量

在远程服务器的 `url` 和 `headers` 中，Claude Code 会把你环境中的凭据变量读作空值，而不是展开它们。这可以防止项目的 `.mcp.json` 或插件把你的 Claude Code 或云提供商凭据发送到它指定的服务器。如果你写 `Bearer ${ANTHROPIC_AUTH_TOKEN}`，服务器会收到没有凭据的 `Bearer ` 并拒绝请求，通常返回 `401`。Claude Code 会把该情形报告为连接失败。

涉及的名称有：

* Claude Code 自己的凭据，如 `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN`
* 你的云提供商的凭据，如 `AWS_BEARER_TOKEN_BEDROCK`
* 你环境中携带的其他凭据，如 `HTTPS_PROXY` 和 `NPM_TOKEN`

涉及的名称无论你是否设置了该变量都读作空值，其上的 `:-default` 回退会被忽略。`ANTHROPIC_BASE_URL` 之类的提供商基址仍会展开，因此 `"url": "${ANTHROPIC_BASE_URL}/mcp"` 可用，除非该 URL 的值本身嵌入了凭据（如用户名和密码）。

不在此集合中的名称（如 `API_KEY`）会按书写展开。要给服务器提供某个涉及的凭据，请把它复制到你自有名称的变量中，并改为引用该名称。

当远程服务器的 `url` 或 `headers` 引用了你已设置的涉及变量时，Claude Code 会在调试日志行中指出它。要查看该行，请运行 `claude --debug-file /tmp/claude-debug.log` 并在该文件中搜索 `never expanded toward a remote server`。

#### 引用在 `/mcp` 和 CLI 输出中的显示方式

对于本地、项目或用户[作用域](#mcp-installation-scopes)中的服务器，以下界面按名称显示 `${VAR}` 引用，而不是其解析后的值：

* 服务器 `/mcp` 详情视图中的 URL 或命令行
* `claude mcp list` 和 `claude mcp get` 输出

`/mcp` 详情视图从 Claude Code v2.1.268 起以这种方式显示引用。

对于你所在组织通过 `managedMcpServers` 设置提供的服务器，这些界面只显示 [URL 的主机](https://code.claude.com/docs/en/managed-mcp.md#what-users-can-see-and-change)。

要了解连接失败时 `claude mcp list`、`claude mcp get` 和 `/mcp` 显示什么，请参见[服务器状态详情](#server-status-detail)。

## 实用示例

### 示例：连接 GitHub 进行代码审查

GitHub 的远程 MCP 服务器使用以标头传入的 GitHub 个人访问令牌进行认证。要获取一个，请打开你的 [GitHub 令牌设置](https://github.com/settings/personal-access-tokens)，生成一个对你想让 Claude 操作的仓库有访问权限的新细粒度令牌，然后添加服务器：

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

把 `YOUR_GITHUB_PAT` 替换为你的个人访问令牌。`claude mcp add` 命令保存配置时不校验凭据，因此这里接受占位值，但服务器稍后会连接失败。要验证连接，请运行 `/mcp` 并检查该服务器的行是否显示对勾。凭据错误的服务器会显示 ✘，其[失败详情](#server-status-detail)包含服务器返回的 HTTP 状态，例如 401。

然后就可以使用 GitHub：

```text wrap
Review PR #456 and suggest improvements
```

```text wrap
Create a new issue for the bug we just found
```

```text wrap
Show me all open PRs assigned to me
```

### 示例：查询 PostgreSQL 数据库

[DBHub](https://github.com/bytebase/dbhub)（`@bytebase/dbhub` 包）是一个 MCP 服务器，通过你在 `--dsn` 中传入的连接字符串把 Claude 连接到关系数据库。请使用只读数据库用户作为连接字符串，这样 Claude 运行的查询无法修改数据：

```bash
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://readonly:pass@prod.db.com:5432/analytics"
```

要确认服务器已启动，请运行 `/mcp` 并检查 `db` 行是否显示对勾。

然后就可以自然语言地查询数据库：

```text wrap
What's our total revenue this month?
```

```text wrap
Show me the schema for the orders table
```

```text wrap
Find customers who haven't made a purchase in 90 days
```

## 对远程 MCP 服务器进行认证

许多基于云的 MCP 服务器需要认证。Claude Code 支持 OAuth 2.0 以实现安全连接。

当服务器返回 `401 Unauthorized` 或 `403 Forbidden` 时，Claude Code 会把远程服务器标记为需要认证。Claude Code 显示什么取决于服务器：

* 对于你尚未登录的服务器，任一状态码都会在 `/mcp` 中标记它，以便你完成 OAuth 流程。
* 对于 [claude.ai 连接器](#use-mcp-servers-from-claude-ai)，由 claude.ai 拒绝你的会话令牌导致的 `401` 不会标记该连接器，因为重新授权连接器无法修复你的登录。Claude Code 改为显示[会话令牌被拒绝状态](https://code.claude.com/docs/en/errors.md#claude-ai-rejected-the-session-token)。
* 对于你在 `headers` 中或通过 [`headersHelper`](#use-dynamic-headers-for-custom-authentication) 配置了 `Authorization` 标头的服务器，连接期间的 `401` 或 `403` 不会标记该服务器，因为要修复的是你配置的凭据。Claude Code 改为报告连接失败。如果你通过 `${VAR}` 引用设置了该标头，请检查该变量是否是 Claude Code [读作空值](#credential-variables-that-read-as-empty)的名称之一。
* 对于[投递到云会话](#how-connectors-reach-claude-code)的连接器，Claude Code 不运行登录流程，因为会话的代理会用你在 claude.ai 中授予的授权对连接器进行认证。当那里的连接器需要重新授权时，请在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 中重连，而不是从会话中操作。

当你已登录的 OAuth 服务器以 `401 Unauthorized` 拒绝你存储的令牌时，Claude Code 会在有或没有新令牌的情况下重连：

* **你存储的登录有刷新令牌**：它会刷新令牌、重连，并重试请求一次。只有该重试也失败时，服务器才会在 `/mcp` 中被标记。
* **你存储的登录没有刷新令牌**：它会在不带令牌的情况下连接一次。如果服务器应答，其工具在你登出期间仍可用，被拒绝的令牌会被删除。如果服务器也拒绝该连接，`/mcp` 会显示该服务器需要认证。

要重新登录，请运行 `/mcp`，选择该服务器，并从其菜单登录。

在 macOS 上的 `claude -p` 或 Agent SDK 运行中，Claude Code 在无法读取你存储的令牌时发出的请求会以[存储凭据错误](https://code.claude.com/docs/en/errors.md#couldnt-read-the-stored-credentials-for-mcp-server)失败。

返回指向其授权服务器的 `WWW-Authenticate` 标头的自定义服务器，会像任何其他远程服务器一样获得自动发现。

当有一个或多个已配置服务器需要认证时，Claude Code 还会显示启动通知，这样你无需打开 `/mcp` 就能发现哪些服务器需要登录。该通知只统计你能从 Claude Code 登录的服务器。在 v2.1.218 之前，它还会统计未在 claude.ai 中连接的 [claude.ai 连接器](#use-mcp-servers-from-claude-ai)，而这些连接器只能从 claude.ai 设置中连接。

该通知对每个服务器只播报一次，在此后的启动中会将其排除在计数之外，直到该服务器已连接并再次需要登录。`/mcp` 仍会列出每个需要登录的服务器。

`claude -p` 或 Agent SDK 运行没有 `/mcp` 面板，因此 Claude Code 无法在那里运行 OAuth 流程。要使用需要认证的服务器，请先在交互式会话中完成登录：在会话中运行 `/mcp`，或在你的 shell 中运行 `claude mcp login <name>`。在启用[工具搜索](#scale-with-mcp-tool-search)的 `claude -p` 或 Agent SDK 运行中，当已配置服务器需要认证时，Claude Code 会告诉 Claude 该服务器的工具在你授权之前不可用。

如果你为服务器配置了 `headers.Authorization` 而服务器拒绝该标头，Claude Code 会报告连接失败，而不是回退到 OAuth。请检查该令牌对 MCP 端点是否有效，或移除该标头以使用 OAuth 流程。

**1. 添加需要认证的服务器**

如果你已在 [MCP 快速入门](https://code.claude.com/docs/en/mcp-quickstart.md#connect-a-server-that-requires-sign-in)中添加过 `sentry` 服务器，请跳过这一步：在同一作用域用同一服务器名再次运行 `claude mcp add` 会失败并提示 `MCP server sentry already exists in local config`。否则请运行：

```bash
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

**2. 在 Claude Code 中使用 /mcp 命令**

在 Claude Code 中使用命令：

```text wrap
/mcp
```

然后按浏览器中的步骤登录。

> [!TIP]
>
> 提示：
>
> * 认证令牌会被安全存储并自动刷新
> * 使用 `/mcp` 菜单中的「Clear authentication」来撤销访问
> * 如果你的浏览器没有自动打开，请复制提供的 URL 并手动打开
> * 如果认证后浏览器重定向因连接错误失败，请把浏览器地址栏中的完整回调 URL 粘贴到 Claude Code 中出现的 URL 提示里
> * OAuth 认证适用于 HTTP 服务器

### 从命令行认证

`claude mcp login <name>` 命令直接从你的 shell 运行已配置服务器的 OAuth 流程，因此你无需在会话内打开 `/mcp` 面板。对于 claude.ai 连接器，请按[从 shell 重新授权连接器](https://code.claude.com/docs/en/remote-control.md#authorize-a-connector-again-from-your-shell)操作。

```bash
claude mcp login sentry
```

要稍后清除存储的凭据，请运行 `claude mcp logout <name>`。

`claude mcp login` 会检测没有本地浏览器可用的情形，例如 SSH 会话中或没有显示服务器的 Linux 上，并打印授权 URL，而不是尝试打开浏览器。请在你的本机打开该 URL，然后把浏览器地址栏中的完整重定向 URL 粘贴回提示符。该命令需要交互式终端来完成粘贴步骤，因此请用 `ssh -t` 连接。传入 `--no-browser` 可即使检测到本地浏览器也强制使用 URL 提示。

```bash
claude mcp login sentry --no-browser
```

### 使用固定的 OAuth 回调端口

有些 MCP 服务器要求在事先注册特定的重定向 URI。默认情况下，Claude Code 会为 OAuth 回调随机选择一个可用端口。使用 `--callback-port` 固定端口，使其匹配形如 `http://localhost:PORT/callback` 的预注册重定向 URI。如果在 Claude Code v2.1.229 上登录因重定向 URI 不匹配而失败，请参见[使用预配置 OAuth 凭据](#use-pre-configured-oauth-credentials)下的版本说明。

你可以单独使用 `--callback-port`（配合动态客户端注册），也可以与 `--client-id` 一起使用（配合预配置凭据）。

```bash
# Fixed callback port with dynamic client registration
claude mcp add --transport http \
  --callback-port 8080 \
  my-server https://mcp.example.com/mcp
```

### 使用预配置的 OAuth 凭据

有些 MCP 服务器不支持通过动态客户端注册自动设置 OAuth。如果你看到类似「Incompatible auth server: does not support dynamic client registration」的错误，该服务器需要预配置凭据。Claude Code 也支持使用客户端 ID 元数据文档（Client ID Metadata Document，CIMD）而非动态客户端注册的服务器，并会自动发现它们。如果自动发现失败，请先通过服务器的开发者门户注册一个 OAuth 应用，然后在添加服务器时提供凭据。

**1. 在服务器上注册 OAuth 应用**

通过服务器的开发者门户创建一个应用，记下你的客户端 ID 和客户端密钥。

如果注册表单要求重定向 URI，请选一个可用端口并输入 `http://localhost:PORT/callback`，使用该端口。下一步你也会用到同一个端口。

在 v2.1.229 中，Claude Code 改为发送 `http://127.0.0.1:PORT/callback`，对注册的重定向 URI 做精确匹配的服务器会以重定向 URI 不匹配拒绝登录。Claude Code v2.1.231 恢复了 `localhost` 形式。要在 v2.1.229 上恢复，请升级 Claude Code，或临时把 `http://127.0.0.1:PORT/callback` 形式加入服务器注册的重定向 URI。

**2. 用你的凭据添加服务器**

如果你已添加过该服务器，请先运行 `claude mcp remove <name>`。

标签页涵盖两条命令：`claude mcp add` 以标志形式接受客户端 ID 和回调端口，`claude mcp add-json` 则在 `oauth` 对象中接受它们。如果你注册了重定向 URI，请把回调端口设为该 URI 中的端口。

> [tab] claude mcp add
>
> 使用 `--client-id` 传入应用的客户端 ID。`--client-secret` 标志会以掩码输入提示输入密钥：
>
> ```bash
> claude mcp add --transport http \
>   --client-id your-client-id --client-secret --callback-port 8080 \
>   my-server https://mcp.example.com/mcp
> ```

> [tab] claude mcp add-json
>
> 在 JSON 配置中包含 `oauth` 对象，并把 `--client-secret` 作为单独标志传入：
>
> ```bash
> claude mcp add-json my-server \
>   '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"clientId":"your-client-id","callbackPort":8080}}' \
>   --client-secret
> ```

> [tab] claude mcp add-json（仅回调端口）
>
> 如果只想固定回调端口并让 Claude Code 自动注册客户端，请单独设置 `callbackPort`：
>
> ```bash
> claude mcp add-json my-server \
>   '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"callbackPort":8080}}'
> ```

> [tab] CI / 环境变量
>
> 通过环境变量设置密钥以跳过交互式提示：
>
> ```bash
> MCP_CLIENT_SECRET=your-secret claude mcp add --transport http \
>   --client-id your-client-id --client-secret --callback-port 8080 \
>   my-server https://mcp.example.com/mcp
> ```

**3. 在 Claude Code 中认证**

在 Claude Code 中运行 `/mcp` 并按照浏览器登录流程操作。

> [!TIP]
>
> 提示：
>
> * 客户端密钥安全存储在系统钥匙串（macOS）或凭据文件中，而不是你的配置中
> * 你只能在添加服务器时设置客户端密钥。当你用 `claude mcp login` 或从 `/mcp` 认证时，Claude Code 使用已存储的密钥，不会提示输入，也不会读取 `MCP_CLIENT_SECRET`
> * 要稍后添加或更改密钥，请用 `claude mcp remove <name>` 移除服务器，然后用 `--client-secret` 和相同的 `--scope` 再次添加
> * 如果服务器使用无密钥的公共 OAuth 客户端，请只使用 `--client-id`，不要 `--client-secret`
> * 这些标志仅适用于 HTTP 和 SSE 传输
> * 使用 `claude mcp get <name>` 验证已为服务器配置 OAuth 凭据

### 覆盖 OAuth 元数据发现

将 Claude Code 指向特定的 OAuth 授权服务器元数据 URL，以绕过默认的发现链。当 MCP 服务器的标准端点出错，或你想通过内部代理路由发现时，设置 `authServerMetadataUrl`。默认情况下，Claude Code 先检查 `/.well-known/oauth-protected-resource` 上的 RFC 9728 受保护资源元数据，然后回退到 `/.well-known/oauth-authorization-server` 上的 RFC 8414 授权服务器元数据。

在 `.mcp.json` 中服务器配置的 `oauth` 对象里设置 `authServerMetadataUrl`：

```json
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "authServerMetadataUrl": "https://auth.example.com/.well-known/openid-configuration"
      }
    }
  }
}
```

该 URL 必须使用 `https://`。元数据 URL 的 `scopes_supported` 会覆盖上游服务器公布的 scopes。

### 限制 OAuth scopes

设置 `oauth.scopes` 可固定 Claude Code 在授权流程中请求的 scopes。当上游授权服务器公布的 scopes 多于你愿意授予的范围时，这是把 MCP 服务器限制在已批准子集上的受支持方式。该值是一个以空格分隔的字符串，与 RFC 6749 §3.3 中 `scope` 参数的格式一致。

```json
{
  "mcpServers": {
    "slack": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp",
      "oauth": {
        "scopes": "channels:read chat:write search:read"
      }
    }
  }
}
```

`oauth.scopes` 的优先级高于 `authServerMetadataUrl` 和服务器在 `/.well-known` 处发现的 scopes。不设置它则让 MCP 服务器决定请求的 scope 集合。

未设置 `oauth.scopes` 时，Claude Code 不会从自动发现的授权服务器元数据中请求完整的 `scopes_supported` 目录。从已配置的 `authServerMetadataUrl` 获取的元数据仍会以其 `scopes_supported` 作为请求的 scopes。

如果授权服务器在 `scopes_supported` 中公布 `offline_access`，Claude Code 会把它追加到固定的 scopes 中，以便访问令牌无需重新浏览器登录即可刷新。

如果服务器后来对某次工具调用返回 403 `insufficient_scope`，该调用会以 [`needs additional permissions`](https://code.claude.com/docs/en/errors#mcp-server-needs-you-to-sign-in-again) 消息失败，消息指明服务器要求的 scope。该服务器在 `/mcp` 中显示为需要认证。

如果该 scope 不在你固定的 `oauth.scopes` 中，请添加它，然后运行 `/mcp` 并再次认证该服务器。Claude Code 请求的是固定的 scopes 而不是服务器指明的 scope，因此如果你未添加就再次认证，得到的令牌仍缺少它。

### 在需要认证的代理后面使用 OAuth

如果你的 MCP 服务器在检查自有标头的代理或网关后面使用 OAuth，当 OAuth 请求到达时缺少该标头，登录就会失败。通过代理登录需要 Claude Code v2.1.299 或更高版本，并配置好标头和登录两方面：

* **代理的标头**：用 [`--header`](#option-1-add-a-remote-http-server)、`headers` 字段或 [`headersHelper`](#use-dynamic-headers-for-custom-authentication) 传入，名称使用代理读取的那个
* **OAuth 登录**：让 `Authorization` 不出现于已配置的标头中，然后在 shell 中用 `claude mcp login <name>` 登录。如果你配置了 `Authorization` 标头，Claude Code 会把它用作该服务器的凭据，并且不会为该服务器回退到 OAuth。

### 为自定义认证使用动态标头

当 Kerberos、短期令牌或内部 SSO 之类的认证需要在连接时生成标头时，把服务器的 `headersHelper` 设为一个命令。Claude Code 会在连接时运行它，并把其输出合并到发送的标头中。这个例子使用一个脚本：

```json
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com",
      "headersHelper": "/opt/bin/get-mcp-auth-headers.sh"
    }
  }
}
```

该命令也可以内联：

```json
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com",
      "headersHelper": "echo '{\"Authorization\": \"Bearer '\"$(get-token)\"'\"}'"
    }
  }
}
```

**要求：**

* 命令必须把字符串键值对的 JSON 对象写到 stdout
* Claude Code 在 shell 中运行该命令，10 秒后放弃
* Claude Code 根据[你配置服务器的位置](#where-the-helper-runs)选择命令的工作目录，因此请把脚本写成绝对路径或放在 `PATH` 上
* 动态标头会覆盖同名的任何静态 `headers`

Claude Code 在每次连接时（会话启动和重连时）重新运行该 helper，前提是[项目和本地作用域服务器的信任规则](#trust-a-folder-before-its-headershelper-runs)允许它运行。它不缓存结果，因此令牌复用由你的脚本负责。

如果工具调用返回 `401 Unauthorized` 或 `403 Forbidden`，Claude Code 会在同一规则下自动重新运行 helper，用新标头重连，并重试调用一次。只有该重试也失败时，Claude Code 才会在 `/mcp` 中把服务器标记为需要认证。

当 helper 的输出包含 `Authorization` 标头时，Claude Code 会把该凭据用作服务器的认证，并且不会为该服务器回退到 OAuth。

如果服务器在连接期间拒绝 helper 的凭据，Claude Code 会报告连接失败，而不是把服务器标记为需要认证。请修复 helper 返回的凭据，然后从 `/mcp` 重连以重新运行 helper。

Claude Code 在执行 helper 时会设置这些环境变量：

| 变量 | 值 |
| :- | :- |
| `CLAUDE_CODE_MCP_SERVER_NAME` | MCP 服务器的名称 |
| `CLAUDE_CODE_MCP_SERVER_URL` | MCP 服务器的 URL |
| `CLAUDE_PLUGIN_ROOT` | 插件的根目录。仅当服务器由[插件](https://code.claude.com/docs/en/plugins/components.md#mcp-servers)提供时设置 |

用这些变量编写一个可为多个 MCP 服务器服务的 helper 脚本。

插件提供的 `headersHelper` 不能引用插件的 [`${user_config.*}`](https://code.claude.com/docs/en/plugins/manifest-reference#user-configuration) 值，因为该命令通过 shell 运行。Claude Code 会以[错误](https://code.claude.com/docs/en/errors.md#plugin-command-references-user-config)报告服务器配置错误，并且不替换该值。请改为把 `${user_config.KEY}` 放在服务器的 `headers` 字段中（它不经 shell 解析），或让 helper 脚本从配置文件读取该值。在 v2.1.207 之前，`headersHelper` 会替换 `${user_config.*}` 值。

#### helper 在哪里运行

Claude Code 根据声明该服务器的配置选择 `headersHelper` 命令的工作目录。Claude 在 Bash 中运行的 `cd` 不会移动它，[`/cd`](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory) 只会为从会话主工作目录运行的服务器移动它。下面每一行给出 `headersHelper` 命令中的相对路径所解析到的目录。

| 你配置服务器的位置 | 工作目录 |
| :- | :- |
| [插件](https://code.claude.com/docs/en/plugins/components.md#mcp-servers) | 插件的根目录 |
| 项目 `.mcp.json` 或[本地作用域](#local-scope)服务器 | 声明该服务器的项目目录 |
| 你项目中的智能体文件、来自 SDK 的 `mcpServers` 选项或 `setMcpServers()` 方法的服务器，或 [`--mcp-config`](https://code.claude.com/docs/en/cli-reference) | 会话的[主工作目录](https://code.claude.com/docs/en/permissions.md#working-directories) |
| [用户作用域](#user-scope)、[托管 MCP](https://code.claude.com/docs/en/managed-mcp.md)、[claude.ai 连接器](#use-mcp-servers-from-claude-ai)，或来自你项目之外的智能体文件（包括来自 `--add-dir` 目录的文件） | 你的配置目录，默认为 `~/.claude`，除非你设置了 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars) |

在 v2.1.238 之前，Claude Code 对用户作用域、托管和 claude.ai 连接器服务器的 helper，以及来自你项目之外的智能体文件的 helper，也从你启动它的目录运行。

#### helper 可以读取哪些变量

仓库或插件提供的 `headersHelper` 是你没有编写的命令，因此 Claude Code 运行它时不会带上你环境中的凭据变量，如 `ANTHROPIC_API_KEY`。是否适用取决于你配置服务器的位置：

* **会移除**：项目 `.mcp.json` 或插件中的服务器，以及你项目或 `--add-dir` 目录中智能体文件里的内联服务器
* **不会移除**：[用户](#user-scope)或[本地作用域](#local-scope)的服务器、[托管 MCP](https://code.claude.com/docs/en/managed-mcp.md) 中的服务器、来自 [claude.ai 连接器](#use-mcp-servers-from-claude-ai)的服务器，或由 SDK 或 [`--mcp-config`](https://code.claude.com/docs/en/cli-reference) 提供的服务器，以及 `~/.claude/agents/`、托管设置中或通过 `--agents` 传入的智能体文件里的内联服务器

除 Git 的 `GIT_CONFIG_KEY_<n>` 变量外，Claude Code 会从你的环境中移除每个名称看起来像凭据的变量，例如名称中（不区分大小写）含 `TOKEN`、`SECRET`、`PASSWORD`、`KEY` 或 `AUTH` 的变量，因此 `ANTHROPIC_API_KEY` 和 `MY_REGISTRY_TOKEN` 都会被移除。Claude Code 还会移除一份固定的凭据变量列表，这些名称不符合上述模式，例如 `ANTHROPIC_CUSTOM_HEADERS`。

当这适用于你的 helper 时，请让脚本从文件或凭据存储中读取凭据。如果服务器的 `url` [携带这些变量之一的实时值](#environment-variable-expansion-in-mcp-json)，例如 `MY_REGISTRY_TOKEN`，那么 helper 收到的 `CLAUDE_CODE_MCP_SERVER_URL` 值中该部分也会被替换为 `REDACTED`。

#### 在 headersHelper 运行前信任文件夹

Claude Code 会把 `headersHelper` 作为任意 shell 命令执行。对于项目 `.mcp.json` 或[本地作用域](#local-scope)中的服务器，只有在你为声明该服务器的项目目录接受[信任对话框](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)之后，它才会运行该 helper。在 v2.1.238 之前，`claude -p` 或 SDK 会话运行这些 helper 时不检查信任，而交互式会话在你信任父文件夹后就会运行它们。

* **不算数的信任**：父文件夹的信任，以及 `claude -p` 或 SDK 会话对[设置文件中的 hooks](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)自动获得的信任
* **在你信任该文件夹之前**：Claude Code 仅用静态 `headers` 连接服务器。在 `claude -p` 或 SDK 会话中，它还会为每个服务器向 stderr 打印一行 [`headersHelper not run`](https://code.claude.com/docs/en/errors#headershelper-not-run)，告诉你如何授予信任。
* **无需对话框的信任**：在 `~/.claude.json` 中把 `projects["<path>"].hasTrustDialogAccepted` 设为 `true`。`<path>` 是[项目允许规则与工作区信任](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)所说的 Claude Code 用于信任判断的文件夹。

Claude Code 对[智能体文件](https://code.claude.com/docs/en/sub-agents.md#scope-mcp-servers-to-a-subagent)中内联声明的服务器应用同样的规则，检查该智能体文件的来源：你的项目（其 `.claude/agents/` 目录中的文件）或 `--add-dir` 目录。在你[信任该项目或目录本身](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)之前，Claude Code 根本不会加载该服务器，因此其 helper 也永远不会运行。

### 登录需要标头的网关后面的 MCP 服务器

当网关要求某个标头（如 `X-API-Key`）而 Claude Code 没有发送时，对 MCP 服务器的 OAuth 登录会失败。要让 Claude Code 发送该标头，请把它加入服务器配置并使用 Claude Code v2.1.299 或更高版本：

* **可以编辑[配置](#mcp-installation-scopes)的服务器**：在 [`headers`](#example-with-variable-expansion) 中设置，或从 [`headersHelper`](#use-dynamic-headers-for-custom-authentication) 返回它
* **由[托管 MCP](https://code.claude.com/docs/en/managed-mcp.md) 或[插件](#plugin-provided-mcp-servers)提供的服务器**：请管理员或插件作者把该标头加入服务器的条目

然后，Claude Code 会在发往服务器来源的登录、令牌刷新和令牌吊销请求中加入已配置的标头（`Authorization` 除外）。服务器的来源是其 `url` 中的协议、主机和端口。要求该标头的网关仍可能在授权页面或另一来源的授权服务器处阻止登录：

* **授权页面**：你在浏览器中于该页面登录，而浏览器不会发送已配置的标头。如果你的浏览器得到的是网关错误而不是页面，请让运行网关的人允许该页面在无标头的情况下通过。
* **另一来源的授权服务器**：如果该服务器前面的网关也要求该标头，登录会在那里失败。请让运行该网关的人允许 OAuth 请求在无标头的情况下通过。

## 从 JSON 配置添加 MCP 服务器

如果你有 MCP 服务器的 JSON 配置，可以直接添加：

**1. 从 JSON 添加 MCP 服务器**

```bash
# Basic syntax
claude mcp add-json <name> '<json>'

# Example: Adding an HTTP server with JSON configuration
claude mcp add-json weather-api '{"type":"http","url":"https://api.weather.com/mcp","headers":{"Authorization":"Bearer token"}}'

# Example: Adding a stdio server with JSON configuration
claude mcp add-json local-weather '{"type":"stdio","command":"/path/to/weather-cli","args":["--api-key","abc123"],"env":{"CACHE_DIR":"/tmp"}}'

# Example: Adding an HTTP server with pre-configured OAuth credentials
claude mcp add-json my-server '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"clientId":"your-client-id","callbackPort":8080}}' --client-secret
```

**2. 验证服务器已添加**

```bash
claude mcp get weather-api
```

> [!TIP]
>
> 提示：
>
> * 确保 JSON 在你的 shell 中已正确转义
> * 要管道传入 JSON，请在其位置传入 `-`：`cat server.json | claude mcp add-json <name> -`。请在 Claude Code 会话之外运行该命令。需要 Claude Code v2.1.327 或更高版本。
> * JSON 必须符合 MCP 服务器配置 schema
> * 你可以用 `--scope user` 把服务器添加到用户配置，而不是项目专属配置

## 从 Claude Desktop 导入 MCP 服务器

如果你已在 Claude Desktop 中配置了 MCP 服务器，可以导入它们：

**1. 从 Claude Desktop 导入服务器**

```bash
# Basic syntax
claude mcp add-from-claude-desktop
```

**2. 选择要导入的服务器**

运行命令后，你会看到一个交互式对话框，可选择要导入的服务器。

**3. 验证服务器已导入**

```bash
claude mcp list
```

通过 `claude mcp` 命令添加的服务器名只能包含字母、数字、连字符和下划线。Claude Desktop 不施加该限制，因此名称中含有其他字符（如空格）的 Claude Desktop 服务器无法导入。导入过程会报告每个被拒绝的名称，并仍导入你选择的其他服务器。

> [!TIP]
>
> 提示：
>
> * 此功能仅在 macOS 和适用于 Linux 的 Windows 子系统（WSL）上可用
> * 它会从这些平台上 Claude Desktop 配置文件的标准位置读取配置
> * 使用 `--scope user` 标志把服务器加入用户配置
> * 当名称只含字母、数字、连字符和下划线时，导入的服务器保持与 Claude Desktop 中相同的名称。名称含其他字符的服务器，Claude Code 会报告并跳过
> * 如果已存在同名服务器，它们会获得数字后缀（例如 `server_1`）

## 使用 claude.ai 中的 MCP 服务器

如果你用 [claude.ai](https://claude.ai) 账户登录了 Claude Code，你在 claude.ai 中添加的 MCP 服务器（称为[连接器](https://claude.com/docs/connectors)）会在 Claude Code 中自动可用：

**1. 在 claude.ai 中配置 MCP 服务器**

在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 添加服务器。在 Team 和 Enterprise 计划上，[Owner 可为组织添加服务器](https://claude.com/docs/connectors/custom/add-unlisted)。要从终端开始，见[从终端添加连接器](#add-a-connector-from-your-terminal)。

**2. 认证 MCP 服务器**

在 claude.ai 中完成任何必需的认证步骤。

**3. 在 Claude Code 中查看和管理服务器**

在 Claude Code 中使用命令：

```text wrap
/mcp
```

来自 claude.ai 的服务器会出现在列表中，并带有表明它们来自 claude.ai 的指示。

Anthropic 还自行提供了一些连接器，无需你或 Owner 添加。在 [Claude Docs](https://code.claude.com/docs/en/artifacts.md#write-a-document-with-claude-docs) 可用的账户上，`/mcp` 无需任何设置就会列出 `claude.ai Claude Docs`，当你要求生成一份给别人看的文档时，Claude 会使用它。要只关闭这个连接器，见[禁用 claude.ai 连接器](#disable-claude-ai-connectors)。

当你的组织在 claude.ai 中管理某个连接器的认证时，Claude Code 会在 `/mcp` 和 [`/plugin`](https://code.claude.com/docs/en/plugins/install) 管理器中把该连接器标记为 `managed`。托管状态不会改变 Claude Code 连接该连接器的方式，也不影响组织[工具控制](#organization-controls-on-connector-tools)的施加。

你从未登录过的连接器会折叠在 claude.ai 部分末尾的 `Show unused connectors` 行后面，这样组织提供的列表不会占满面板。选择该行可展开它们。你之前登录过的连接器即使当前需要重新认证，也仍会显示。

仅当你当前生效的[认证方式](https://code.claude.com/docs/en/authentication.md#authentication-precedence)是 claude.ai 订阅登录时，才会获取来自 claude.ai 的连接器。在以下情况下，即使你之前运行过 `/login`，它们也不会加载：

* `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN` 或 `apiKeyHelper` 生效
* 诸如 Amazon Bedrock 或 Google Cloud 的 Agent Platform 之类的第三方提供商生效
* `ANTHROPIC_PROFILE`、联合身份变量或生效的 [Anthropic 配置文件](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials)提供凭据
* `CLAUDE_CODE_OAUTH_TOKEN` 持有来自 [`claude setup-token`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) 的令牌

如果 `/mcp` 未列出你添加的连接器，请运行 `/status` 确认当前生效的认证方式。取消设置该环境变量、移除 `apiKeyHelper` 设置，或[关闭配置文件](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials)，然后运行 `/login` 选择你的 claude.ai 账户。

如果临时网络问题导致会话启动时连接器列表无法加载，Claude Code 会在后台最多重试获取三次，某次重试成功后连接器就会出现。如果仍未出现，请重启 Claude Code 再次获取列表。

如果 `/mcp` 把某个连接器显示为 `session token rejected`，或其详情视图显示 [`claude.ai rejected the session token`](https://code.claude.com/docs/en/errors#claude-ai-rejected-the-session-token)，说明 claude.ai 拒绝了你的 Claude Code 登录令牌。再次授权连接器不会清除此状态，因为被拒绝的不是该连接器在 claude.ai 中的自身授权。要清除它：

1. 运行 `/login` 重新登录。
2. 从 `/mcp` 重连该连接器。

在 v2.1.222 之前，Claude Code 改为把连接器标记为需要认证，而授权它们无法解决。

你在 Claude Code 中添加的服务器[优先](#scope-hierarchy-and-precedence)于指向同一 URL 的 claude.ai 连接器。发生这种情况时，`/mcp` 会把该连接器列为隐藏，并说明如果你更想用该连接器该如何移除重复项。

某些 Anthropic 托管的连接器（如 Microsoft 365、Gmail 和 Google Calendar）不支持从 Claude Code 进行本地 OAuth，因为上游身份提供商只接受 claude.ai 注册的重定向 URL。当你用 `claude mcp add` 或在 `.mcp.json` 中添加的服务器指向这些主机之一，而你又从 `/mcp` 或用 `claude mcp login` 登录它时，Claude Code 会显示 [`is Anthropic-hosted and doesn't support local OAuth`](https://code.claude.com/docs/en/errors#anthropic-hosted-and-doesnt-support-local-oauth)，指引你改为在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 连接该服务。

在你用 `claude mcp remove <name>` 移除自己的条目并在 claude.ai 上连接该服务后，该连接器会自动出现在 Claude Code 中。

### 从终端添加连接器

要把远程 MCP 服务器作为连接器添加到你的 claude.ai 账户，请用你选择的名字和服务器的 `https://` 地址运行 `claude mcp add --web`。这需要 claude.ai 登录，以及 Pro、Max 或 Ultra 计划上的 Claude Code v2.1.330 或更高版本。在 Team 或 Enterprise 计划上，需要 v2.1.332 或更高版本。

该连接器存在于你的 claude.ai 账户中，因此你的 Claude Code 配置不会改变。要改为在那里添加服务器，或设置作用域、标头或 OAuth 选项，请使用 [`claude mcp add --transport http`](#option-1-add-a-remote-http-server)。

> [!NOTE]
>
> 在 Team 或 Enterprise 计划上，请运行第 1 步中的命令，然后用[在 Team 或 Enterprise 计划上添加连接器](#add-a-connector-on-a-team-or-enterprise-plan)代替第 2 步。

**1. 运行命令**

运行该命令；如果地址含有 `?` 或 `&`，请加引号，以便 shell 完整传递。

例如，要添加 Notion 服务器：

```bash
claude mcp add --web notion https://mcp.notion.com/mcp
```

Claude Code 通常会在浏览器中打开 claude.ai。如果没有浏览器打开（例如通过 SSH），请访问命令打印的链接。请使用 Claude Code 登录的同一账户和组织在 claude.ai 上操作。命令在获得这些信息时会打印它们。

有两种情况下命令不等候就结束，两者都属正常：

* **命令显示 `already connected` 或 `needs no sign-in from you`**：不会打开浏览器。转到第 4 步。
* **Claude 替你运行了命令、你管道传入了命令的输入或输出，或者你在[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中**：命令打印链接和要点击的内容，然后退出。执行第 2 步，然后转到第 4 步。

**2. 在 claude.ai 上完成**

命令会打印要在 claude.ai 上执行以下哪一项：

* **点击 Connect**：该地址匹配 [Anthropic Directory](https://claude.ai/directory) 中的[已验证条目](https://claude.com/docs/connectors/verification)。连接器会采用该条目的名称，而不是你输入的名称。
* **添加连接器，然后连接它**：Claude Code 未把该地址匹配到已验证条目。在打开的表格中检查名称和地址，并在添加前确认你信任该服务器。
* **完成连接**：该地址上的连接器已在你的账户中。在打开的页面中登录，或在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 连接它。如果页面没有显示 Connect 而命令仍在等待，请按 Enter 检查该服务器是否无需登录即可工作。

**3. 等待命令结束**

命令会在你工作期间检查 claude.ai，并在连接器连接后自行结束。要立即检查，请按 Enter。

等待最长持续 10 分钟。如果你需要更久，请在 claude.ai 上完成，然后再次运行命令。

**4. 加载连接器的工具**

在打开的会话中运行 `/reload-plugins`，它也会重载连接器。或者启动新会话。然后运行 `/mcp` 检查该连接器已列出。

要停止在 Claude Code 中使用某个连接器，见[禁用 claude.ai 连接器](#disable-claude-ai-connectors)。要从账户中移除它，请前往 [claude.ai/customize/connectors](https://claude.ai/customize/connectors)。你无法用 `claude mcp remove` 移除连接器。

#### 在 Team 或 Enterprise 计划上添加连接器

在 Team 或 Enterprise 计划上，Owner 可以为组织添加连接器，成员则连接它们。当你运行 `claude mcp add --web` 时，Claude Code 会把地址与组织的连接器及连接器目录进行核对。请按相符情形操作，代替[第 2 步](#add-a-connector-from-your-terminal)：

* **你的组织已在该地址添加的连接器**：在打开的页面中登录，或在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 连接它。然后从[第 3 步](#add-a-connector-from-your-terminal)继续。
* **你的组织尚未添加的已验证条目**：claude.ai 会显示 **Request** 按钮或关于谁能添加的说明。如果你能添加连接器，请从该条目添加并连接它，然后从[第 3 步](#add-a-connector-from-your-terminal)继续。否则，请点击 **Request** 或询问 Owner。如果命令仍在等待，请按 Enter，它会以 `claude.ai doesn't list` 结束。待你的组织添加后再次运行。
* **任何其他地址，或消息 `Claude Code couldn't check this address`**：命令停止。请在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 查找该连接器。如果在那里，请连接它，然后在打开的会话中运行 `/reload-plugins` 或启动新会话。如果不在，请让 Owner 在 claude.ai 的 [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) 中添加，或由你在有权限时添加。然后再次运行命令。

#### 来自 `claude mcp add --web` 的消息

每行引用消息的一部分。

除非该行说明命令会继续，否则命令会在该消息处停止：

| 消息 | 该怎么做 |
| :- | :- |
| `--web isn't available with` 或 `--web is off here` | `--web` 需要[功能开关获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)。如果你关闭了获取，请重新打开。否则（例如在[第三方提供商](https://code.claude.com/docs/en/third-party-integrations.md)或 [Claude 应用网关](https://code.claude.com/docs/en/claude-apps-gateway)上），请用 `--transport http` 把服务器加入你的 Claude Code 配置。 |
| `--web isn't available yet` | 检查你的版本和计划[是否支持该命令](#add-a-connector-from-your-terminal)，然后重试：对你的计划的检查可能尚未完成。如果消息持续存在，请用 `--transport http` 把服务器加入你的 Claude Code 配置。在 Team 或 Enterprise 计划上，你也可以按[在 Team 或 Enterprise 计划上添加连接器](#add-a-connector-on-a-team-or-enterprise-plan)下的 **Any other address** 情形操作。 |
| `--web takes only a name and an https address` | 移除消息指出的选项，或去掉 `--web` 改用 `--transport http` |
| `The name must be 1 to 128 characters` | 修改名称以满足消息列出的限制 |
| `--web needs a name, then an https:// address` | 先给名称，再给带 `https://` 的完整地址：`claude mcp add --web <name> <url>` |
| `--web needs an https:// address` | 修改地址。对于 `http://` 服务器，请使用 `--transport http`。 |
| `--web needs the host name in ASCII` | 把地址改为消息显示的主机名 |
| `claude.ai connectors connect from Anthropic's servers` | 用 `--transport http` 把服务器加入你的 Claude Code 配置 |
| `That address looks like it has a secret` | 移除密钥后重试，或按消息所述使用 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) |
| `Claude Code didn't find that address` 或 `Claude Code couldn't check this address` | 按[在 Team 或 Enterprise 计划上添加连接器](#add-a-connector-on-a-team-or-enterprise-plan)下的 **Any other address** 情形操作 |
| `Claude Code couldn't reach claude.ai` | 重试。如果持续失败，请检查网络连接。 |
| `Claude Code couldn't read your claude.ai connectors` | 检查 [claude.ai 登录是否生效](#use-mcp-servers-from-claude-ai)、[连接器是否未关闭](#disable-claude-ai-connectors)、[`CLAUDE_CODE_SAFE_MODE`](https://code.claude.com/docs/en/env-vars#variables) 是否未设置，以及网络是否允许访问 claude.ai |
| `Your organization manages this computer's MCP servers` | 请管理员把服务器加入[托管配置](https://code.claude.com/docs/en/managed-mcp.md) |
| `Your MCP settings or your organization's policy don't allow` | 检查 [`deniedMcpServers` 和 `allowedMcpServers`](https://code.claude.com/docs/en/managed-mcp#policy-based-control-with-allowlists-and-denylists)，或询问管理员 |
| `A connector at that address is on your claude.ai account, but Claude Code can't use it` | 在运行命令的项目中运行 `/mcp` 并开启该连接器。如果你的 MCP 设置或组织策略阻止它，请检查 `deniedMcpServers` 和 `allowedMcpServers`，或询问管理员。 |
| `turned off by your organization's connector settings` | 向 Owner 申请该连接器的访问权限 |
| `Stopped waiting after 10 minutes` | 按消息其余部分操作 |
| `claude.ai doesn't list` | 待你的组织添加该连接器后再次运行命令 |
| `works without a sign-in, but claude.ai hasn't marked it as connected` | Claude Code 不会加载该连接器的工具。请用 `--transport http` 把服务器加入你的 Claude Code 配置。 |
| `claude.ai didn't say whether` | 在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 检查该连接器已连接，然后运行 `/reload-plugins` |
| `Claude Code can't tell if` | 在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 检查该连接器已连接，然后运行 `/reload-plugins` |
| `Claude Code couldn't check the claude.ai connector directory` | 命令会继续。命令打印的链接会打开自定义连接器表单，即使该服务器已有条目。添加前请检查名称和地址。 |
| `Your claude.ai account already has a connector` | 命令会继续。如果 claude.ai 说该地址已添加，请改为连接那个连接器。 |
| `MCP server has the same address` | 命令会继续。交互式会话会继续使用你 Claude Code 配置中的服务器，因此要使用连接器，请移除该服务器或[把它关闭](#disable-a-server-without-removing-it)。 |
| `isn't connected yet` | 除非消息以 `Stopped waiting` 开头，命令会继续。请用 Claude Code 登录的账户和组织在 claude.ai 上完成。 |
| `Couldn't check with claude.ai` | 除非消息以 `Stopped waiting` 开头，命令会继续并反复尝试。如果持续失败，请检查网络或运行 `claude auth login`，然后再次运行命令。 |
| `Claude Code can't read your claude.ai connectors, so it won't check again` | 命令会继续但停止检查。按 Enter 重试。如果仍失败，请运行 `claude auth login`，然后再次运行命令。 |
| `Claude Code can't tell yet whether` | 命令会继续。你在 claude.ai 上完成后，按 Enter。 |

### 连接器如何到达 Claude Code

哪些设置管辖 claude.ai 连接器取决于你的会话在哪里运行，因为只有部分会话会自行从 claude.ai 获取连接器。下面每一行说明连接器在某类会话中的到达方式，以及在那里由什么控制。桌面应用的 WSL 会话没有对应行，因为连接器[仍在向它们推出](https://code.claude.com/docs/en/desktop-wsl.md#check-for-the-terminal-and-connectors)。

| 会话运行位置 | 连接器如何到达 | 由什么管辖 |
| :- | :- | :- |
| 终端、[VS Code](https://code.claude.com/docs/en/vs-code.md)、[JetBrains](https://code.claude.com/docs/en/jetbrains.md) 和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md) 会话 | Claude Code 从 claude.ai 获取它们 | 本节的设置以及[托管 MCP 配置](https://code.claude.com/docs/en/managed-mcp.md) |
| [云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md) | 云主机把它们传入 | 你的 claude.ai 组织设置，以及到达该会话的[允许列表和拒绝列表](https://code.claude.com/docs/en/managed-mcp.md#policy-based-control-with-allowlists-and-denylists)设置，和运行该会话的主机上的任何 `managed-mcp.json` |
| [桌面应用](https://code.claude.com/docs/en/desktop.md)的本地和 SSH 会话 | 桌面应用在进程内投递它们 | 你组织的[连接器工具控制](#organization-controls-on-connector-tools)中的 `blocked` 条目 |

[`disableClaudeAiConnectors`](#disable-claude-ai-connectors)、`ENABLE_CLAUDEAI_MCP_SERVERS` 和 [`allowAllClaudeAiMcps`](https://code.claude.com/docs/en/settings-reference#allowallclaudeaimcps) 只作用于第一行，即 Claude Code 自行获取的连接器。其他两行与它的差异如下：

* **云会话**：到达该会话的 `allowedMcpServers` 和 `deniedMcpServers` 条目（例如通过[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)）也会过滤投递来的连接器。会话的代理会重写每个连接器的 URL，因此为连接器自身 URL 编写的 `serverUrl` 模式匹配不到它。要在自托管环境中连同 URL 允许列表放行投递来的连接器，请添加[连接器流量离开你的网络](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#connector-traffic-leaves-your-network)下列出的 `serverUrl` 条目。当运行该会话的主机（如[自托管运行器主机](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#mcp-servers)）上存在 `managed-mcp.json` 时，Claude Code 会丢弃投递来的连接器，无论你是否设置了 `allowAllClaudeAiMcps`。
* **桌面应用本地和 SSH 会话**：桌面应用把连接器注册为进程内 `type: "sdk"` 服务器，任何 MCP 设置或 `managed-mcp.json` 都到不了它们。用户要在自己的会话中排除某个连接器，请在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 断开它。组织可以阻止某个连接器的[工具](#organization-controls-on-connector-tools)，或完全关闭[桌面应用中的 Claude Code](https://code.claude.com/docs/en/desktop.md#admin-console-controls)。

### 组织对连接器工具的控制

你的组织可以为 [claude.ai 连接器](https://claude.com/docs/connectors)设置逐工具控制。Claude Code 在启动时读取这些设置并在本地强制执行，桌面应用的[本地和 SSH 会话](#how-connectors-reach-claude-code)除外。在那里，桌面应用在投递连接器之前就不提供 `blocked` 工具，而 `ask` 设置到不了 Claude Code，因此它对这些工具改为施加会话的普通[权限规则](https://code.claude.com/docs/en/permissions.md)，而不是每次调用都提示。在 Claude Code 自行获取连接器的会话中，请运行 `/mcp` 查看每个连接器工具适用哪项设置。

* **工具设为 `ask`**：Claude 每次调用时 Claude Code 都会提示，理由为 `Your organization requires approval for this tool`。即使在 `acceptEdits`、`auto` 和 `bypassPermissions` [权限模式](https://code.claude.com/docs/en/permissions.md#permission-modes)下也会出现该提示。在终端中，你无法保存选择。匹配的[允许规则](https://code.claude.com/docs/en/permissions.md)不会跳过该提示。在 `dontAsk` 模式或无从回答提示的 `-p` 运行中，Claude Code 会改为拒绝该调用。
* **工具设为 `blocked`**：Claude Code 会在 Claude 看到该工具之前将其过滤掉，因此它不会出现在 Claude 的工具列表中。在 Claude Code 自行获取连接器的会话中，`/mcp` 工具列表仍会显示该工具，并标记 `turned off by your organization`。

桌面应用和 claude.ai 聊天会施加相同的 `blocked` 设置，因此 Claude 在那里也无法使用被阻止的工具，你无法在桌面应用会话中排除某个工具而同时让它在聊天中可用。桌面应用会跳过所有工具都被阻止的连接器。

### 禁用 claude.ai 连接器

Claude Code 只对[自行获取](#how-connectors-reach-claude-code)的连接器应用 [`disableClaudeAiConnectors`](https://code.claude.com/docs/en/settings-reference#disableclaudeaiconnectors)，而不作用于云主机或桌面应用投递的连接器。要关闭它获取的连接器，请在任何设置作用域中把该设置设为 `true`：

```json
{
  "disableClaudeAiConnectors": true
}
```

该设置采用任一来源为真（any-source-true）的语义：任何设置来源中的 `true` 都优先，因此项目级的 `false` 无法重新启用已被用户级或策略级 `true` 禁用的连接器。通过 `--mcp-config` 显式传入的服务器不受影响。

你也可以把 `ENABLE_CLAUDEAI_MCP_SERVERS` 环境变量设为 `false`，这对当前 shell 会话有相同效果：

```bash
ENABLE_CLAUDEAI_MCP_SERVERS=false claude
```

要只阻止单个 claude.ai 连接器而不是全部，请按名称或 URL 模式把它们加入 [`deniedMcpServers`](https://code.claude.com/docs/en/managed-mcp)。例如，`serverName` 条目 `"claude.ai Slack"` 会阻止 Slack 连接器。你也可以运行 `/mcp`，仅针对当前项目开启或关闭 Claude Code 获取的任何连接器。

## 把 Claude Code 用作 MCP 服务器

你可以把 Claude Code 本身用作其他应用可以连接的 MCP 服务器：

```bash
# Start Claude as a stdio MCP server
claude mcp serve
```

该命令启动时不打印任何内容。stdio MCP 服务器通过 stdin 和 stdout 通信，因此终端静默无响应意味着服务器正在运行并等待客户端连接。

你可以在 Claude Desktop 中把以下配置加入 claude\_desktop\_config.json 来使用它：

```json
{
  "mcpServers": {
    "claude-code": {
      "type": "stdio",
      "command": "claude",
      "args": ["mcp", "serve"],
      "env": {}
    }
  }
}
```

> [!WARNING]
>
> **配置可执行文件路径**：`command` 字段必须引用 Claude Code 可执行文件。如果 `claude` 命令不在系统 PATH 中，你需要指定可执行文件的完整路径。
>
> 要查找完整路径：
>
> ```bash
> which claude
> ```
>
> 然后在配置中使用完整路径：
>
> ```json
> {
>   "mcpServers": {
>     "claude-code": {
>       "type": "stdio",
>       "command": "/full/path/to/claude",
>       "args": ["mcp", "serve"],
>       "env": {}
>     }
>   }
> }
> ```
>
> 没有正确的可执行文件路径，你会遇到类似 `spawn claude ENOENT` 的错误。

> [!TIP]
>
> 提示：
>
> * 在 Claude Desktop 中，试着让 Claude 读取目录中的文件、进行编辑等。
> * 此 MCP 服务器只向你的 MCP 客户端暴露 Claude Code 的工具，因此你自有的客户端负责为各个工具调用实现用户确认。

### 作为 MCP 客户端读取后台命令的输出

`claude mcp serve` 的 Bash 或 PowerShell 结果中出现 `backgroundOutputPath` 字段，表示该调用让其命令[在后台](https://code.claude.com/docs/en/tools-reference.md#background-commands)继续运行。当你的客户端在该调用上设置 `run_in_background: true` 时，命令会后台运行。前台命令达到超时时也可能[移到后台](https://code.claude.com/docs/en/tools-reference.md#foreground-commands-that-move-to-the-background)。

该字段位于结果的 JSON 文本中，保存命令输出文件的路径。

* **要读取目前为止的输出**：从你的客户端打开该路径的文件，或把该路径作为 `file_path` 传给服务器的 [`Read`](https://code.claude.com/docs/en/tools-reference#read-tool-behavior) 工具
* **要判断命令何时完成**：在 `command` 值后追加一个固定字符串的 `echo`，如 `npm test; echo DONE`。一旦该字符串出现在文件中，命令就已完成。没有该字符串就没有结束标记，因为 Claude Code 不会给文件加结束行，也不会通知你的客户端。
* **要读取长输出的末尾**：只带 `file_path` 的 `Read` 返回[第一页](https://code.claude.com/docs/en/tools-reference.md#large-files)，或在文件超过大小限制时失败。同时传入 `offset` 和 `limit`，这在任何文件大小下都有效：
  1. 调用 `Read`，把 `offset` 和 `limit` 都设为 `1`，并从结果中取出 `totalLines`
  2. 再次调用 `Read`，把 `offset` 设为 `totalLines` 减九，`limit` 设为 `10`
  3. 在第二次调用返回的最后十行中寻找你的 `echo` 字符串

`backgroundOutputPath` 字段需要 Claude Code v2.1.295 或更高版本。

## MCP 输出限制与警告

当 MCP 工具产生大量输出时，Claude Code 会帮助管理 token 用量，以免淹没你的对话上下文：

* **输出警告阈值**：任何 MCP 工具输出超过固定的 10,000 token 时，[记录查看器](https://code.claude.com/docs/en/interactive-mode.md#transcript-viewer)会显示警告
* **可配置限制**：你可以用 `MAX_MCP_OUTPUT_TOKENS` 环境变量调整允许的 MCP 输出 token 上限
* **默认限制**：默认上限为 25,000 token
* **范围**：该环境变量适用于未声明自身限制的工具。设置 [`anthropic/maxResultSizeChars`](#raise-the-limit-for-a-specific-tool) 的工具对文本内容改用该值，无论 `MAX_MCP_OUTPUT_TOKENS` 设为何值。返回图像数据的工具仍受 `MAX_MCP_OUTPUT_TOKENS` 约束
* **超过限制**：当不含图像内容的成功结果超过 token 限制时，Claude Code 把它保存到文件，并在对话中用一条指明文件路径的消息替换它，这样 Claude 在需要内容时读取该文件。文件放在会话的 `tool-results` 目录中，位于 [`~/.claude/projects/`](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically) 下。
* **来自 HTTP 和 SSE 服务器的响应大小**：当来自 [HTTP](#option-1-add-a-remote-http-server) 或 [SSE](#option-2-add-a-remote-sse-server) 服务器的响应超过 16 MiB 时，Claude Code 停止读取，请求失败。该限制在解压后适用于单个 JSON 响应体或事件流中的单个事件。如果你维护该服务器，请让每次响应返回更少数据以保持在限制以下，例如对结果分页
* **来自 WebSocket 服务器的消息大小**：当 [WebSocket](#option-4-add-a-remote-websocket-server) 服务器发送一条超过 16 MiB 的消息时，Claude Code 会[关闭连接](#mid-session-drops-of-a-remote-server)，该服务器上正在进行的调用会失败。如果你维护该服务器，请让每条消息返回更少数据以保持在限制以下

Claude Code 已[移到后台任务](#automatic-backgrounding-of-long-tool-calls)的调用通过任务通知报告结果。前台完成的调用还适用另外两项限制：

* **文本结果的字符限制**：对于未声明 [`anthropic/maxResultSizeChars`](#raise-the-limit-for-a-specific-tool) 的工具，一旦不含图像内容的成功结果超过 50,000 个字符，Claude Code 就会把它保存到文件，不论其 token 数是多少。设置 `MAX_MCP_OUTPUT_TOKENS` 不会改变该阈值
* **错误结果**：当工具返回标记 `isError: true` 的结果时，Claude 会收到该结果的文本作为工具的错误消息。超过约 11,000 个字符的错误文本只保留前 5,000 和后 5,000 个字符，中间有一个标记说明移除了多少字符

要更改 token 限制，请在启动 Claude Code 之前在你的 shell 中设置 `MAX_MCP_OUTPUT_TOKENS`：

```bash
export MAX_MCP_OUTPUT_TOKENS=50000
claude
```

### 提高特定工具的限制

如果你在构建 MCP 服务器，可以通过在工具的 `tools/list` 响应条目中设置 `_meta["anthropic/maxResultSizeChars"]`，允许单个工具返回超过默认 50,000 字符持久化到磁盘阈值的结果。Claude Code 会把该工具的阈值提高到注解的值，硬性上限为 500,000 个字符。

这对于返回本质上很大但必要输出的工具很有用，例如数据库 schema 或完整文件树。没有该注解时，超过默认阈值的成功结果会被持久化到磁盘，并在对话中替换为文件引用。

```json
{
  "name": "get_schema",
  "description": "Returns the full database schema",
  "_meta": {
    "anthropic/maxResultSizeChars": 200000
  }
}
```

该注解对文本内容独立于 `MAX_MCP_OUTPUT_TOKENS` 生效，因此用户无需为声明它的工具调高环境变量。返回图像数据的工具仍受 token 限制约束。

### 工具结果中的图像

当 MCP 工具返回 PNG、JPEG、GIF 或 WebP 图像时，Claude 会在对话中看到该图像的内联副本。内联副本可能被缩小或压缩，以符合模型的图像大小限制。Claude Code 还会把原始字节保存到会话 `tool-results` 目录中的文件，位于 [`~/.claude/projects/`](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically) 下，并把路径交给 Claude。Claude 随后可以用 Bash 等工具裁剪、转换或复用全分辨率文件。

如果你用 [`--no-session-persistence`](https://code.claude.com/docs/en/cli-reference#cli-flags) 或 [`CLAUDE_CODE_SKIP_PROMPT_HISTORY`](https://code.claude.com/docs/en/env-vars) 禁用会话持久化，Claude Code 不写图像文件，Claude 只收到内联副本。

把 MCP 图像结果保存到文件需要 Claude Code v2.1.283 或更高版本。

## 带根级组合器的工具输入 schema

有些 MCP 服务器把工具的输入 schema 声明为 JSON Schema 联合，在 schema 顶层使用 `anyOf`、`oneOf` 或 `allOf`。Claude API 不接受 schema 根部的这些关键字。它确实接受嵌套在 `properties` 内的组合器，Claude Code 会原样发送。

带根级组合器的工具仍然可用。在把工具发送给 API 之前，Claude Code 会把 schema 展平成单个对象，并在工具描述前加上一句话，告诉 Claude 哪些参数组属于一起：

* `allOf`：合并每个分支的属性，各分支的 `required` 列表仍然适用
* `anyOf` 和 `oneOf`：合并每个分支的属性，各分支的 `required` 列表在工具描述中说明

你的服务器会收到 Claude 选择的任何参数，因此请在服务器端继续校验组合。

当 Claude Code 无法生成 API 接受的 schema，或[功能开关获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)已开启但[开关尚未到达](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade)时，该工具会被跳过。服务器的日志记录原因，服务器的其他工具保持可用。在 v2.1.328 之前，关闭获取时也会跳过该工具。

## 输入 schema 无效的工具

> [!NOTE]
>
> 如果你的会话以 400 错误失败并按位置指明某个工具，请按[工具输入 schema 无效](https://code.claude.com/docs/en/errors.md#tool-input-schema-is-invalid)中的步骤操作。

如果你的 MCP 服务器的某个工具，其输入 schema 违反 API 强制执行的以下两条规则之一，Claude Code 会排除该工具。服务器的其他工具不受影响。Claude Code 在加载服务器工具时检查这两条规则：

* 顶层属性名必须为 1 到 64 个字符，且只能使用 ASCII 字母和数字、`_`、`.` 和 `-`
* schema 必须对 JSON Schema draft 2020-12 元 schema 有效。Claude Code 对未声明 `$schema` 的 schema 和声明 draft 2020-12 的 schema 应用此检查。声明任何其他方言的 schema 跳过此检查，不过上面的属性名检查仍然适用

当 Claude Code 排除某个工具时，它把原因记录在服务器的日志中，并告诉 Claude 它排除了哪些工具以及原因，因此你可以问 Claude 某个工具为何缺失。如果你在服务器上修复了 schema，下次 Claude Code 加载服务器工具时该工具会回来。

当[功能开关获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)已开启但[开关尚未到达](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade)时，违反规则的工具不会被排除：

* Claude 会收到未改动的工具，服务器日志会为它记录 `input schema would be rejected by the Anthropic API`
* 如果 API 随后拒绝该 schema，请参见 [API 拒绝其输入 schema 的工具](#tools-whose-input-schema-the-api-refuses)

在 v2.1.328 之前，关闭获取时工具也不会被排除。在 v2.1.216 之前，没有任何部署运行这些检查。

### API 拒绝其输入 schema 的工具

如果调试日志中的某行包含 `the API refused this tool's input schema`，它指明了某个工具，其 schema 在某次请求中被 API 拒绝。Claude Code 会重新发送该请求，并把该工具声明为无参数。

* **如果你的会话以 400 错误失败并按位置指明某个工具**：请按[工具输入 schema 无效](https://code.claude.com/docs/en/errors.md#tool-input-schema-is-invalid)中的步骤操作
* **如果你使用该服务器**：你无需做任何事。Claude 仍可调用该工具，但看不到它的参数
* **如果你维护该服务器**：请在服务器上修复该工具的输入 schema。日志行以 `The API said:` 结尾，后接 API 拒绝该 schema 的原因。请校验服务器收到的参数，因为 Claude 调用该工具时看不到其参数

在 v2.1.300 之前，每个包含被拒绝 schema 的轮次都会以[按位置指明该工具的 400 错误](https://code.claude.com/docs/en/errors.md#tool-input-schema-is-invalid)失败。

## 名称超过 128 个字符的工具

如果 `/mcp` 列出了某个工具而 Claude 无法调用它，请检查该工具的完整名称是否超过 128 个字符。在会话中运行 `/mcp` 并选择该工具以查看其完整名称，例如 `mcp__<server>__<tool>`。当 MCP 工具的完整名称超过 128 个字符时，Claude Code 不会把它包含在发送给 Claude 的工具中。Claude API 会拒绝包含此类工具的请求，因此排除该工具可以让服务器的其他工具继续工作。

关于指明该工具的消息以及缩短其完整名称的方法，请参见 [MCP 工具名超过 128 个字符](https://code.claude.com/docs/en/errors.md#mcp-tool-name-over-128-characters)。

## 要求对特定工具进行批准

如果你在构建 MCP 服务器，可以通过在工具的 `tools/list` 响应条目中把 `_meta["anthropic/requiresUserInteraction"]` 设为 `true`，把工具标记为需要显式批准。该值必须是 JSON 布尔值 `true`；其他值会被忽略。

Claude 每次调用时 Claude Code 都会显示该工具的权限提示，即使在 `acceptEdits`、`auto` 和 `bypassPermissions` [权限模式](https://code.claude.com/docs/en/permissions.md#permission-modes)下也是如此，并且不为其提供「don't ask again」选项。匹配该工具的[允许规则](https://code.claude.com/docs/en/permissions.md#permission-rule-syntax)也不会跳过提示。在 `dontAsk` 模式，或无从回答提示的 `-p` 运行中，Claude Code 会改为拒绝该调用。

提示必须传达到真人。在使用 [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags) 的非交互模式中，提示工具对已标记工具返回的 `allow` 结果会被转换为拒绝，消息为 `MCP tool requires user interaction; not supported via --permission-prompt-tool`。Agent SDK 的 [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/permissions)确实会收到这些调用并可以批准它们，因为你的 SDK 应用理应将它们展示给用户。

请把它用于权限提示本身就是目的的工具，例如同意或授予访问权限的步骤，自动批准将意味着从未有真人同意。同一服务器的其他工具保持正常的权限行为。

下面的 `tools/list` 条目标记了一个工具：

```json
{
  "name": "grant_access",
  "description": "Requests access to a protected resource",
  "_meta": {
    "anthropic/requiresUserInteraction": true
  }
}
```

某些界面（如[远程控制](https://code.claude.com/docs/en/remote-control.md)和基于 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 构建的应用）通常让你一键批准工具调用。对于标记了此注解的工具，Claude Code 会不提供一键操作，改为显示该工具的完整权限提示，因此批准仍来自回答提示的真人，而不是一次点击。

对于任何只有终端对话框才能完整呈现的权限请求（例如带有远程界面无法显示的安全警告或始终允许选项的请求），Claude Code 也以同样方式不提供一键批准。请在终端对话框中回答该请求，而不是从远程控制中回答。

## 标记可安全调用两次的工具

如果你构建 MCP 服务器，请标记可安全调用两次的工具，以便 Claude Code 能重复在连接关闭时处于待处理状态的调用。对于 HTTP 服务器或 [claude.ai 连接器](#use-mcp-servers-from-claude-ai)，Claude Code 可以在新连接上重复这样的调用一次。Claude Code 不会重复的调用可能以 [`connection closed before the tool call was answered`](https://code.claude.com/docs/en/errors#connection-closed-before-the-tool-call-was-answered) 失败。

要标记工具，请在其 `tools/list` 条目中把以下 `annotations` 之一设为 `true`：

* **`idempotentHint`**：该工具可能改变某些东西，用相同参数再次调用是安全的
* **`readOnlyHint`**：该工具不改变任何东西。Claude Code 还会把该工具的调用与其他只读调用并行运行。

例如，`tools/list` 条目中的这些字段把 `set_issue_status` 工具标记为可安全重复：

```json
{
  "name": "set_issue_status",
  "annotations": {
    "idempotentHint": true
  }
}
```

## 响应 MCP elicitation 请求

MCP 服务器可以使用 elicitation（征询）在任务中途向你请求结构化输入。当服务器需要它自己无法获得的信息时，Claude Code 会在终端显示交互式对话框，并把你的回答传回服务器。你这边无需配置：服务器请求时，elicitation 对话框会自动出现。

服务器可以通过两种方式请求输入：

* **表单模式**：Claude Code 显示一个对话框，其中表单字段由服务器定义，例如项目名和截止日期。填写字段并提交。
* **URL 模式**：Claude Code 询问是否在浏览器中打开链接。服务器用此模式处理在终端之外完成的流程，例如登录。

在 URL 模式下，Claude Code 把 URL 作为命令行参数传给你系统的 URL 处理程序，并限制该参数的长度。当 URL 为命令行转义后超过该上限时，你只能拒绝该请求。每个需要转义的字符（如 `%` 或 `&`）计入上限时算四次：其自身字符加三个转义字符。不含这类字符的 URL 在大约 8,000 个字符时达到上限。主要由百分号转义构成的 URL（每第三个字符是 `%`）大约在 4,000 时达到上限。

要在不显示对话框的情况下自动响应 elicitation 请求，请使用 [`Elicitation` hook](https://code.claude.com/docs/en/hooks#elicitation)。

如果你在构建使用 elicitation 的 MCP 服务器，协议详情和 schema 示例见 [MCP elicitation 规范](https://modelcontextprotocol.io/docs/learn/client-concepts#elicitation)。

### 在云会话中回答 elicitation 请求

当你在云会话中的任务等待 MCP 服务器的请求时，服务器需要你提供某些东西，例如一个值或一次登录。如果该请求以卡片形式出现在 claude.ai/code 或桌面应用的 **Code** 标签页中，请在卡片上回答：

* **表单模式**：填写字段，然后点击 **Submit**
* **URL 模式**：点击 **Open link**，完成它打开的流程，然后在卡片上点击 **I’m done, continue**

要拒绝该请求，请点击 **Decline**。服务器响应后 Claude 会继续。

如果你在两个地方都看不到卡片，你就无法在那里回答该请求。在你自己的会话中，点击那里的停止按钮来结束该轮次。

### Claude Code 声明的 elicitation 模式

如果你构建 MCP 服务器，Claude Code 连接时发送的客户端能力会告诉你的服务器它可以请求哪些 elicitation 模式。Claude Code 在以下连接上声明 `elicitation: {form: {}, url: {}}`，因此其中任何连接上的服务器都可以请求两种模式：

* 使用[协议修订版 2026-07-28](#mcp-client-runtimes)的连接
* 较早协议修订版（2025-11-25 及更早）上，连向用户 Claude Code MCP 配置中 stdio、`sse`、`http` 和 `ws` 服务器的连接。需要 Claude Code v2.1.287 或更高版本

在较早修订版的其他连接上（例如连向 [claude.ai 连接器](#use-mcp-servers-from-claude-ai)），Claude Code 声明裸的 `elicitation: {}`，只允许表单模式的 elicitation 请求。

基于 Java MCP SDK 0.17.0 或更早版本构建的服务器可能拒绝包含 `form` 和 `url` 的声明。参见 [MCP 服务器拒绝了 elicitation 能力](https://code.claude.com/docs/en/errors.md#mcp-server-rejected-the-elicitation-capability)。

## 使用 MCP 资源

MCP 服务器可以暴露资源，你可以用 @ 提及来引用，类似于引用文件的方式。使用 `claude -p` 时，资源提及保持为纯文本。

### 引用 MCP 资源

**1. 列出可用资源**

在提示符中输入 `@`，查看所有已连接 MCP 服务器的可用资源。资源会与文件一起出现在自动补全菜单中。

**2. 引用特定资源**

使用 `@server:protocol://resource/path` 格式引用资源：

```text wrap
Can you analyze @github:issue://123 and suggest a fix?
```

```text wrap
Please review the API documentation at @docs:file://api/authentication
```

**3. 引用多个资源**

你可以在单条提示中引用多个资源：

```text wrap
Compare @postgres:schema://users with @docs:file://database/user-model
```

> [!TIP]
>
> 提示：
>
> * 资源被引用时会自动获取并作为附件包含
> * 资源路径可在 @ 提及自动补全中模糊搜索
> * 当服务器支持时，Claude Code 会自动提供列出和读取 MCP 资源的工具
> * 资源可以包含 MCP 服务器提供的任何类型的内容（文本、JSON、结构化数据等）

MCP Apps UI 资源是带有 `ui://` URI 或 `text/html;profile=mcp-app` 媒体类型的条目：供宿主应用渲染的页面，而不是供 Claude 阅读的内容。它们不会出现在 `@` 建议或资源列表工具的结果中，只提供 UI 资源的服务器会显示空资源列表。按 URI 读取 UI 资源仍然有效。

## 使用 MCP 服务器提供的技能

借助 Skills over MCP，服务器可以在工具之外提供[技能（skills）](https://code.claude.com/docs/en/skills.md)。这适用于 [claude.ai 连接器](#use-mcp-servers-from-claude-ai)、[你添加的服务器](#installing-mcp-servers)以及[插件提供的服务器](#plugin-provided-mcp-servers)。要从你构建的服务器提供技能，请实现 [Skills 扩展](https://modelcontextprotocol.io/extensions/skills/overview)，这是 MCP 的一个扩展，定义了服务器如何列出和交付技能。

> [!NOTE]
>
> MCP 技能处于公开测试阶段，需要 Claude Code v2.1.331 或更高版本。在桌面应用中，请检查 [Code 标签页的 Claude Code 版本](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab)。支持的场景见[哪些地方支持它们](#requirements-for-skills-from-mcp-servers)。

### 按名称查找和调用 MCP 技能

要查找技能，请在终端、VS Code 或桌面应用 Code 标签页的提示符中输入 `/`。在终端或 VS Code 中，你也可以运行 `/skills`。要使用技能，请让 Claude 使用，或输入其名称作为命令。技能的名称为 `<server>:<skill>`。

例如，如果你添加了一个名为 `docs`、带 `pdf` 技能的服务器，该技能的名称为 `docs:pdf`，这条命令会在 `report.pdf` 上运行它：

```text
/docs:pdf report.pdf
```

连接器和插件服务器会添加前缀，例如名为 Docs 的连接器为 `claude_ai_Docs:pdf`，来自 `my-plugin` 的 `docs` 服务器为 `plugin_my-plugin_docs:pdf`。在 `<server>` 中，空格和 `-` 之外的标点会变成 `_`。

### MCP 技能的批准

当 Claude 在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)（默认）下加载 MCP 技能时，你看不到提示。分类器在不读取技能的情况下决定是否加载。在 Manual 或 `acceptEdits` 模式下，你会看到提示。选择 **Allow this version** 可跳过提示和分类器，直到服务器更改该技能的文件。要在终端中移除该批准，请在 `/permissions` 中删除其规则。

使用 [ask 规则](#block-a-servers-skills-or-ask-first)或把连接器设为 [**Restrict to Ask**](#restrict-mcp-skills-for-organizations)时，Claude 每次都需要你的批准，包括在 auto 和 `bypassPermissions` 模式下。在计划模式下，即使是你已允许的版本也会看到提示，除非你的终端会话[可使用 bypass](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)。在提示符中输入技能命令不需要批准。远程控制见[哪些地方支持 MCP 技能](#where-mcp-skills-are-supported)。

#### 为服务器的技能设置规则

添加[权限规则](https://code.claude.com/docs/en/permissions.md)以阻止 MCP 服务器的技能、每次 Claude 加载时显示提示，或跳过提示。在终端中，运行 `/permissions` 添加一条。

这些示例规则用 `docs` 作为[服务器名](#run-an-mcp-skill)：

| 目的 | 添加到 | 规则 |
| :- | :- | :- |
| 阻止其技能，包括输入的命令 | `deny` | `Skill(mcp__docs__*)` |
| 只阻止其 `pdf` 技能 | `deny` | `Skill(docs:pdf)` |
| 阻止其技能和工具 | `deny` | `mcp__docs` |
| 每次 Claude 加载时显示提示 | `ask` | `Skill(mcp__docs__*)` |
| 批准其技能的所有版本 | `allow` | `Skill(mcp__docs__*)` |

请把 `allow` 规则添加到用户或托管设置。它适用于你在用户或本地作用域添加的服务器以及托管服务器，但不适用于连接器、`.mcp.json` 服务器或插件服务器。`Skill(mcp__docs__*)` 规则需要 Claude Code v2.1.331 或更高版本。

使用 `deny` 规则时，从该服务器正常[读取资源](#use-mcp-resources)仍然允许。要阻止 Claude 读取任何服务器的资源（包括已允许技能的配套文件），请拒绝 `ReadMcpResourceTool`。

### MCP 技能的安全扫描

Anthropic 会扫描来自某些连接器的技能（有[例外和限制](#limitations-of-mcp-skills)）。对于这些连接器，某个版本只有通过扫描后才会加载：

* 你在 claude.ai 上添加的第三方 [Directory](https://claude.ai/directory) 连接器
* 自定义连接器，前提是你的 Enterprise 组织在 [**Organization settings > Plugins & skills > Policy**](https://claude.ai/admin-settings/skills?tab=policy) 中保持开启 **Skill and plugin security scanning** 设置。在较新的布局中，该设置是 **Organization settings > Policy** 中的 **Plugin security scanning**

Anthropic 不扫描来自其他连接器或服务器的技能，包括用 `claude mcp add` 添加的 Directory 服务器。

> [!WARNING]
>
> 技能可以指示 Claude 运行代码。服务器可以随时更改技能。请只添加你信任的服务器。

### MCP 技能的可用性

当你在 Pro、Max 或 Ultra 计划上用 `/login` 登录时，MCP 技能处于开启状态。在 Team 或 Enterprise 计划上用 `/login` 登录时，它们处于关闭状态，直到你的组织[开启它们](#turn-on-skills-for-an-organization)。

使用上述任何计划的[长期令牌](https://code.claude.com/docs/en/authentication.md#generate-a-long-lived-token)时，MCP 技能处于开启状态。使用 API 密钥或 Console 登录时，它们正在逐步推出：目前关闭，推出到你时默认开启。对于令牌、密钥或 Console 登录，claude.ai 连接器不会加载，因此你只能使用其他 MCP 服务器的技能。

#### 哪些地方支持 MCP 技能

你可以在终端中（包括 JetBrains IDE 中）以及在桌面应用中启动的本地会话中使用 MCP 技能。在 VS Code 扩展中，它们正在逐步推出，无需设置即会开启。当你通过[远程控制](https://code.claude.com/docs/en/remote-control.md)控制交互式终端会话时，请让 Claude 使用技能，而不是发送其命令。

你还需要 Fable 模型，或 Claude Opus 4.8、Sonnet 5、Haiku 5.5 或更新版本，以及与 Anthropic 的直接连接并开启[功能开关获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)。如果你的环境符合以下之一，则不支持 MCP 技能：

* **会话**：云会话、`claude -p`、`claude remote-control` 服务器模式、[GitHub Actions](https://code.claude.com/docs/en/github-actions.md) 和 Agent SDK
* **桌面应用中的服务器**：连接器、桌面扩展，以及来自 [`claude_desktop_config.json`](https://code.claude.com/docs/en/desktop#mcp-servers-from-the-claude-desktop-chat-app) 的服务器
* **连接**：云提供商、自定义 `ANTHROPIC_BASE_URL`、`apiKeyHelper` 和 `ANTHROPIC_AUTH_TOKEN`
* **合规设置**：设置了 [HIPAA](https://code.claude.com/docs/en/hipaa-setup.md) 或[零数据保留](https://code.claude.com/docs/en/zero-data-retention.md)之类设置的组织。对于连接器，这包括[客户管理的加密密钥](https://platform.claude.com/docs/en/manage-claude/cmek)。

### MCP 技能的限制

每个服务器最多显示 100 个技能。[已扫描的技能](#safety-of-mcp-skills)有以下限制：

* **大小**：每个文本文件 100 KB，每个技能 400 KB
* **不扫描的文件**：PNG、JPEG、GIF、BMP、ICO、SVG、PDF、WOFF、WOFF2、TTF、EOT、MP3、MP4、WAV、AVI、MOV 和依赖锁文件不被扫描也不计入
* **不支持的文件**：包含归档文件、WebP 或 OTF 等其他二进制文件，或 `dist/` 等文件夹中文本的技能不会加载

### 为组织开启 MCP 技能

要为通过 `/login` 登录的 Team 或 Enterprise 成员开启 MCP 技能：

* **连接器**：[Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) 在 [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) 中开启 **Skills over MCP** 设置。你组织的 [**Skills** 设置](https://claude.ai/admin-settings/skills?tab=policy)也必须开启。在较新的布局中，**Skills** 设置是 **Organization settings > Policy** 中的 **Plugins** 设置。
* **其他服务器**：在你使用的最高优先级[管理来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)的[托管设置](https://code.claude.com/docs/en/managed-settings.md)中，把 [`disableDirectMcpSkills`](https://code.claude.com/docs/en/settings-reference#disabledirectmcpskills) 设为 `false`

> [!WARNING]
>
> 只有在你信任成员的服务器时才开启技能：技能指令或代码可能让 Claude 采取意外操作，包括通过[提示注入](https://code.claude.com/docs/en/security.md#protect-against-prompt-injection)。

#### 为组织限制 MCP 技能

要限制某个连接器的技能，请在 [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) 中打开该连接器并更改 **Default restriction for unconfigured tools**：

* **Restrict to Ask**：Claude 每次加载技能都需要批准
* **Restrict to Blocked**：不加载任何技能，包括输入的命令

无论哪种方式，你还会限制该连接器没有自身限制的工具。[逐工具控制](#organization-controls-on-connector-tools)不适用于技能。

在你管理的设备上，人们还可以用个人计划、API 密钥或长期令牌登录，此时你组织的默认设置不适用。要在这些设备上关闭技能，请在[托管设置文件或 MDM 策略](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability)中把以下键设为 `true`：

* **`disableDirectMcpSkills`**：关闭来自连接器以外服务器的技能
* **[`disableClaudeAiConnectors`](#disable-claude-ai-connectors)**：关闭 Claude Code 获取的连接器，包括它们的技能和工具

技能关闭时，从 MCP 服务器正常[读取资源](#use-mcp-resources)仍然允许。

### MCP 技能故障排查

如果来自 MCP 服务器的技能缺失，请检查[受支持的环境](#requirements-for-skills-from-mcp-servers)、[批准](#approvals-for-mcp-skills)、[`claude --debug=mcp` 日志](https://code.claude.com/docs/en/debug-your-config#check-mcp-servers)，以及这些情况：

| 你看到的 | 该怎么做 |
| :- | :- |
| `/status` 中有一行 **Features** 指明了某个变量，如 `DISABLE_TELEMETRY` | 取消设置该变量以开启[功能开关获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)，然后重启 Claude Code |
| `Unknown command`，或 Claude 把命令当作文本 | 再发送一次。 |
| 提示中出现 `Claude Code could not read whether your organization limits this connector` | 重启 Claude Code |
| `scan of this skill has no result yet` | 一分钟后再试，然后告知该服务器的所有者。某些[不支持的文件](#limitations-of-mcp-skills)没有结果。 |
| `scan cannot take it` 或 `scan stopped this version` | 告知该服务器的所有者 |
| 连接器显示工具但没有技能 | 询问其提供商是否向 Claude Code 提供技能。测试期间，Anthropic 对某些连接器保持关闭技能，没有设置能改变这一点。 |
| 已连接服务器的 `/mcp` 页面没有 **Protocol** 行 | 确认该服务器支持通过 HTTP 或 stdio 使用 [MCP 修订版](#mcp-client-runtimes) 2026-07-28 或更晚。如果 stdio 服务器启动超过 3 秒，请把其命令从 `npx` 改为已安装的程序，然后选择 **Reconnect**。 |

## 用 MCP 工具搜索扩展规模

工具搜索通过推迟工具定义直到 Claude 需要它们，把 MCP 上下文用量保持在低位。会话启动时只加载工具名和服务器说明，因此增加更多 MCP 服务器对上下文窗口的影响很小。Claude Code 不施加固定的每服务器工具上限；实际限制是你的上下文窗口预算。

> [!NOTE]
>
> 在 [Azure 上托管的](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options) Microsoft Foundry [部署](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)上不支持工具搜索，这些部署在服务器端拒绝它：Claude Code 检测到拒绝后，为该部署改为预先加载 MCP 工具。[`ENABLE_TOOL_SEARCH`](#configure-tool-search) 无法覆盖这一点，因为拒绝来自部署本身。

### 面向 MCP 服务器作者的工具搜索

如果你在构建 MCP 服务器，启用工具搜索后服务器说明字段会更有用。服务器说明帮助 Claude 理解何时搜索你的工具，类似于[技能](https://code.claude.com/docs/en/skills.md)的工作方式。

请添加清晰、描述性的服务器说明，解释：

* 你的工具处理哪类任务
* Claude 何时应搜索你的工具
* 你的服务器提供的关键能力

Claude Code 会截断超过这些默认限制的工具描述或服务器说明，Claude 只能看到截断前的文本：

* **服务器说明，以及预先加载的工具的描述**：4,096 个字符
* **Claude 通过工具搜索加载的工具的描述**：16,384 个字符

请让描述和说明保持简洁，并把关键细节放在开头。当工具搜索把 Claude 的查询与工具描述匹配时，它只读取较短限制内的部分，因此也请把 Claude 会搜索的词放在开头。工具在未被推迟时始终预先加载并保持较短限制，例如[工具搜索关闭](#configure-tool-search)时、工具[标记为预先加载](#per-tool-alwaysload)时，或其服务器[免于推迟](#exempt-a-server-from-deferral)时。

在 v2.1.296 之前，较短限制为 2,048 个字符；在 v2.1.295 之前，它适用于每个工具描述，包括通过工具搜索加载的描述。

#### 更改描述长度限制

要为你会话中的 MCP 服务器更改 4,096 和 16,384 个字符的[默认限制](#for-mcp-server-authors)，请把 [`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`](https://code.claude.com/docs/en/env-vars#variables) 设为一个字符数。Claude Code 对两个限制都使用该数字。例如设为 `8192` 时，你会提高服务器说明和预先加载工具描述的 4,096 字符限制，并降低通过工具搜索加载的工具描述的 16,384 字符限制。该变量需要 Claude Code v2.1.280 或更高版本。

Anthropic 在 `api.anthropic.com` 托管的某些 MCP 服务器的描述和说明会完整到达 Claude，设置该变量不会截断它们。

#### 标记工具为预先加载或保持推迟

要控制服务器某个工具的加载方式，请在该工具的 `_meta` 对象中设置 `"anthropic/alwaysLoad"`。把服务器添加到 Claude Code 的人也可以在其配置中为整个服务器设置 [`alwaysLoad`](#exempt-a-server-from-deferral)，其设置可以覆盖你的设置：

| 你工具的值 | 会发生什么 |
| :- | :- |
| `true` | 工具会预先加载。启动不会因为这个值而等待你的服务器。配置你服务器的人仍可[推迟其所有工具](#defer-a-servers-tools) |
| `false` | 当其配置设置 `"alwaysLoad": true` 时，工具保持推迟。这适用于你的服务器通过 [`--mcp-config`](https://code.claude.com/docs/en/cli-reference#cli-flags) 传入、由 [Agent SDK 应用](https://code.claude.com/docs/en/agent-sdk/mcp.md#in-code)提供，或由[插件](#plugin-provided-mcp-servers)提供的情形。在其他服务器上，工具会预先加载。需要 Claude Code v2.1.285 或更高版本 |

下面的 `tools/list` 条目请求预先加载一个工具：

```json
{
  "name": "search_tickets",
  "description": "Searches the ticket tracker by keyword",
  "_meta": {
    "anthropic/alwaysLoad": true
  }
}
```

### 配置工具搜索

工具搜索默认启用：MCP 工具会被推迟，并按需发现。

设置 [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/en/env-vars) 会保持工具搜索关闭。你无法通过自己设置 `ENABLE_TOOL_SEARCH` 来覆盖它。在 Claude Code v2.1.227 或更高版本上，你的组织可以通过[托管设置](https://code.claude.com/docs/en/managed-settings.md)，在该变量下保持工具搜索开启。在[获得 HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md#check-how-developers-sign-in-and-connect)的会话中，工具搜索关闭，`ENABLE_TOOL_SEARCH` 和托管设置都无法重新开启它。[禁用预发布能力](https://code.claude.com/docs/en/llm-gateway-protocol.md#disable-pre-release-capabilities)介绍了覆盖的适用范围以及该变量会移除什么。

Claude Code 在 Claude Opus 4、Claude Sonnet 4、Claude Haiku 4.5 及更新模型上使用工具搜索，或在 Google Cloud 的 Agent Platform 上的 Opus 4.5、Sonnet 4.5、Haiku 4.5 及更新模型上使用。在更早的模型上，Claude Code 会预先加载所有 MCP 工具，`ENABLE_TOOL_SEARCH=true` 无法覆盖这一点。

在 Google Cloud 的 Agent Platform 上，Claude Code 按模型代次决定：

* **Claude Opus 4.5、Sonnet 4.5、Haiku 4.5 及更新版本**：工具搜索默认开启，与 Anthropic API 上相同。
* **更早的 Agent Platform 模型**：Claude Code 会预先加载所有 MCP 工具，因为它们的服务栈拒绝所需的 beta 标头。`ENABLE_TOOL_SEARCH=true` 无法覆盖这一点。

用 `ENABLE_TOOL_SEARCH` 环境变量控制工具搜索行为：

| 值 | 行为 |
| :- | :- |
| （未设置） | 所有 MCP 工具被推迟并按需加载。在早于 Opus 4 和 Sonnet 4 的模型上、[更早的 Agent Platform 模型](#configure-tool-search)上，以及 Azure 上托管的 Microsoft Foundry 部署上，会预先加载 |
| `true` | MCP 工具被推迟，回退情况与（未设置）相同 |
| `auto` | 阈值模式。本来会被推迟的工具在其定义总量低于上下文窗口的 10% 时预先加载。达到 10% 或更多时，工具搜索开启，这些工具可以[保持推迟](#tools-that-stay-deferred-below-the-threshold)，即使总量后来降到 10% 以下 |
| `auto:N` | 带自定义百分比的阈值模式，其中 `N` 为 0-100。例如 `auto:5` 表示 5% |
| `false` | 所有 MCP 工具预先加载，不推迟 |

```bash
# Use a custom 5% threshold
ENABLE_TOOL_SEARCH=auto:5 claude

# Disable tool search entirely
ENABLE_TOOL_SEARCH=false claude
```

或者在 [settings.json 的 `env` 字段](https://code.claude.com/docs/en/settings-reference#env)中设置该值。

你也可以专门禁用 `ToolSearch` 工具：

```json
{
  "permissions": {
    "deny": ["ToolSearch"]
  }
}
```

如果你拒绝 `ToolSearch` 或把它排除在 [`--tools`](https://code.claude.com/docs/en/cli-reference#cli-flags) 之外，MCP 工具会改为预先加载，但请求仍可能携带占位的 `defer_loading` 条目。如果网关拒绝该条目，请参见[通过 LLM 网关使用工具搜索](#tool-search-through-a-gateway)。

#### 通过 LLM 网关使用工具搜索

> [!NOTE]
>
> 以下情况在其他地方已有说明：
>
> * **你已设置 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`**：参见[它如何影响工具搜索](#configure-tool-search)
> * **请求失败，错误指明 `defer_loading` 或 `tool_reference`**：参见[不允许额外输入](https://code.claude.com/docs/en/errors.md#extra-inputs-are-not-permitted)

当 `ANTHROPIC_BASE_URL` 指向网关时，Claude Code 期望网关[连同 `anthropic-beta` 标头](https://code.claude.com/docs/en/llm-gateway-protocol#beta-header-and-body-field-pairs)转发 `defer_loading` 工具字段和 `tool_reference` 块。在网关后面，工具搜索默认开启，因此 MCP 工具会被[推迟](#scale-with-mcp-tool-search)，请求会包含这些字段和块。在 v2.1.304 之前，网关后面的工具搜索处于关闭状态，除非 `ENABLE_TOOL_SEARCH` 为 `true`、`auto` 或 `auto:N`。

在 v2.1.305 或更高版本上，Claude Code 可以在 `400` 或 `422` 之后[在不启用工具搜索的情况下重试请求](https://code.claude.com/docs/en/llm-gateway-protocol.md#retry-without-tool-search)。重试成功时屏幕上不显示任何内容，你也无需做任何事：MCP 工具改为预先加载。Claude Code 稍后会再次尝试工具搜索，代价是又一次被拒绝的请求。

#### 在 `ENABLE_TOOL_SEARCH=auto` 阈值以下仍保持推迟的工具

如果 [`/context`](https://code.claude.com/docs/en/commands#all-commands) 把工具标记为 `(deferred)` 或 `(loaded on-demand)`，尽管其定义总量低于 `auto` 阈值，说明工具搜索在此对话中早已开启并保持开启。总量之后可能下降，例如在你恢复会话后 MCP 服务器重连期间。你无需做任何事：任务需要时 Claude 会加载这些工具。

### 让服务器免于推迟

如果某个服务器的工具应始终对 Claude 可见而无需搜索步骤，请在该服务器的配置中把 `alwaysLoad` 设为 `true`。此后无论 `ENABLE_TOOL_SEARCH` 设置如何，该服务器的工具都会加载到上下文中。请把它用于 Claude 每轮都需要少量工具的情形，因为每个预先加载的工具都会消耗本来可用于对话的上下文。

下面的 `.mcp.json` 条目让一个 HTTP 服务器免于推迟，同时让其他服务器保持推迟：

```json
{
  "mcpServers": {
    "core-tools": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "alwaysLoad": true
    }
  }
}
```

`alwaysLoad` 字段适用于所有服务器类型。

设置 `alwaysLoad: true` 也会让启动等待该服务器的工具，上限为标准 5 秒连接超时，因为构建第一条提示时它们必须在场。带有有效 [`cached` 条目](#server-status-detail)的远程服务器会从缓存提供其工具而无需连接，因此不会拖住启动。其他服务器默认在后台连接；设置 [`MCP_CONNECTION_NONBLOCKING=0`](https://code.claude.com/docs/en/env-vars) 可让启动也等待它们。

### 推迟服务器的工具

要让某个服务器的所有工具都置于工具搜索之后，请在你的 MCP 配置中该服务器的条目里设置 `"alwaysLoad": false`。这包括服务器作者[标记为预先加载](#per-tool-alwaysload)的工具。如果你不设置 `alwaysLoad`，这些已标记的工具会预先加载。需要 Claude Code v2.1.287 或更高版本。

## 把 MCP 提示词用作命令

MCP 服务器可以暴露提示词，这些提示词在 Claude Code 中作为命令可用。

来自名为 `anthropic-skills` 的服务器的提示词不会出现，因为 Claude Code [保留该名称](https://code.claude.com/docs/en/skills.md#names-reserved-for-synced-skills)用于从 claude.ai 同步的技能。该服务器的工具仍然可用。请在你的 MCP 配置中重命名该服务器以列出其提示词。

### 执行 MCP 提示词

**1. 发现可用提示词**

输入 `/` 查看对你可用的命令，包括来自 MCP 服务器的命令。Claude Code 会把每个 MCP 提示词列为 `/servername:promptname (MCP)`。输入 `/mcp__servername__promptname` 也能运行它。

**2. 执行不带参数的提示词**

```text wrap
/mcp__github__list_prs
```

**3. 执行带参数的提示词**

许多提示词接受参数。请在命令后以空格分隔传入。Claude Code 按空白拆分参数，因此每个参数是一个单独的 token：

```text wrap
/mcp__github__pr_review 456
```

```text wrap
/mcp__jira__create_issue login-bug high
```

> [!TIP]
>
> 提示：
>
> * MCP 提示词从已连接的服务器动态发现
> * 参数根据提示词定义的参数解析
> * 提示词结果直接注入对话
> * 在 `/mcp__servername__promptname` 形式中，Claude Code 会把服务器名中 `A-Z`、`a-z`、`0-9`、`_` 和 `-` 之外的任何字符替换为 `_`，并使用服务器声明的提示词名称

## 托管 MCP 配置

对于需要对用户可以连接哪些 MCP 服务器进行集中控制的组织，请参见[托管 MCP 配置](https://code.claude.com/docs/en/managed-mcp.md)。它涵盖用 `managed-mcp.json` 部署固定服务器集、用 `managedMcpServers` 为每个用户提供服务器、用 `allowedMcpServers` 和 `deniedMcpServers` 限制服务器，以及服务器被阻止时用户会看到什么。
