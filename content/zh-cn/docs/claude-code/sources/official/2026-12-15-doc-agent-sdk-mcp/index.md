---
title: "文档：通过 MCP 连接外部工具"
linkTitle: "Agent SDK 接入 MCP"
date: 2026-12-15
originalTitle: "Connect to external tools with MCP"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/mcp"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：MCP 是连接 AI 智能体与外部工具和数据源的开放标准，Agent SDK 中的 MCP 服务器可作为本地进程、通过 HTTP 连接，或在 SDK 应用进程内运行。MCP 服务器可在调用 query() 时通过 mcpServers 配置，或通过 settingSources 加载项目根目录的 .mcp.json；传输类型分为 stdio、HTTP/SSE 和 SDK MCP 服务器，allowedTools 用 mcp__<server-name>__<tool-name> 全名或通配符授权工具，其中服务器名中的点号和空格会替换为下划线。会话开始时服务器并行连接，首轮等待受若干规则影响，MCP_TIMEOUT 默认 30 秒，可用 CLAUDE_CODE_MCP_STARTUP_WAIT_MS 调整首轮等待（需 Claude Code v2.1.274 或更高），或设置 MCP_CONNECTION_NONBLOCKING=0 让启动等待整批连接（默认上限 5 秒）。工具搜索默认启用，会把工具定义从上下文暂缓加载；认证可通过环境变量或远程服务器 HTTP 头传入凭据，OAuth 2.1 流程需在应用内完成并传入 access token，SDK 不自行打开浏览器。初始化消息中服务器状态为 pending、connected、failed、needs-auth 或 disabled，连续 5 次重连失败后报告 failed 或 needs-auth；默认连接超时 30 秒，无图片且超过 25,000 tokens 的成功工具结果会保存到文件并替换为错误消息，可用 MAX_MCP_OUTPUT_TOKENS 调整。

**保留理由**：说明了 Agent SDK 配置 MCP 服务器的方式、传输类型、首轮连接等待、工具授权、认证和错误处理的配置细节。

---

通过 MCP 连接外部工具

> 配置 MCP 服务器，用外部工具扩展你的 agent。涵盖传输类型、面向大量工具集的工具搜索、认证和错误处理。

[模型上下文协议（Model Context Protocol，MCP）](https://modelcontextprotocol.io/docs/getting-started/intro) 是连接 AI agent 与外部工具和数据源的开放标准。借助 MCP，你的 agent 可以查询数据库、与 Slack 和 GitHub 这类 API 集成，并连接到其他服务，而无需编写自定义工具实现。

MCP 服务器可以作为本地进程运行、通过 HTTP 连接，或直接在你的 SDK 应用内执行。

> [!NOTE]
>
> 本页涵盖 Agent SDK 的 MCP 配置。要将 MCP 服务器添加到 Claude Code CLI 以便在每个项目中加载，见 [MCP 安装作用域](https://code.claude.com/docs/en/mcp.md#mcp-installation-scopes)。

## 快速开始

此示例使用 [HTTP 传输](#http%2Fsse-servers)连接到 [Claude Code 文档](https://code.claude.com/docs) MCP 服务器，并使用带通配符的 [`allowedTools`](#allow-mcp-tools) 允许来自该服务器的所有工具。

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Use the docs MCP server to explain what hooks are in Claude Code",
  options: {
    mcpServers: {
      "claude-code-docs": {
        type: "http",
        url: "https://code.claude.com/docs/mcp"
      }
    },
    allowedTools: ["mcp__claude-code-docs__*"]
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage


async def main():
    options = ClaudeAgentOptions(
        mcp_servers={
            "claude-code-docs": {
                "type": "http",
                "url": "https://code.claude.com/docs/mcp",
            }
        },
        allowed_tools=["mcp__claude-code-docs__*"],
    )

    async for message in query(
        prompt="Use the docs MCP server to explain what hooks are in Claude Code",
        options=options,
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

agent 连接到文档服务器，搜索关于 hooks 的信息，并返回结果。

## 添加 MCP 服务器

你可以在调用 `query()` 时在代码中配置 MCP 服务器，或通过 [`settingSources`](#from-a-config-file) 加载 `.mcp.json` 文件进行配置。

### 在代码中添加服务器

在 `mcpServers` 选项中直接传入 MCP 服务器。以下示例启动一个本地文件系统 MCP 服务器。`args` 中的路径必须存在，服务器才能启动。

将 `/Users/me/projects` 替换为你会话的[工作目录](https://code.claude.com/docs/en/agent-sdk/configuration.md#set-the-working-directory)：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "List files in my project",
  options: {
    mcpServers: {
      filesystem: {
        command: "npx",
        args: ["-y", "@modelcontextprotocol/server-filesystem", "/Users/me/projects"]
      }
    },
    allowedTools: ["mcp__filesystem__*"]
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage


async def main():
    options = ClaudeAgentOptions(
        mcp_servers={
            "filesystem": {
                "command": "npx",
                "args": [
                    "-y",
                    "@modelcontextprotocol/server-filesystem",
                    "/Users/me/projects",
                ],
            }
        },
        allowed_tools=["mcp__filesystem__*"],
    )

    async for message in query(prompt="List files in my project", options=options):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

### 从配置文件添加服务器

在项目根目录创建 `.mcp.json` 文件。当启用 `project` 设置源时会读取该文件，默认的 `query()` 选项会启用它。如果你显式设置 `settingSources`，请包含 `"project"` 才能加载此文件。将 `/Users/me/projects` 替换为你机器上的目录：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/me/projects"]
    }
  }
}
```

## 连接时机

会话开始时，你的 MCP 服务器开始连接，首轮会等待其中一些服务器，以便 Claude 可以立即使用它们的工具。

下表展示首轮对来自 `options.mcpServers`、插件和设置文件的服务器等待多久：

| 服务器 | 首轮等待时长 |
| :- | :- |
| HTTP 或 SSE 服务器，带有[缓存的工具列表](https://code.claude.com/docs/en/mcp.md#server-status-detail) | 不等待。首轮使用缓存的工具启动，服务器在首次工具调用时连接 |
| 任何其他提供你的 [`permissionPromptToolName`](https://code.claude.com/docs/en/agent-sdk/typescript#options) 工具的服务器 | 最多等待 [`MCP_TIMEOUT`](https://code.claude.com/docs/en/env-vars) 的值，默认 30 秒 |
| `options.mcpServers` 中的任何其他 stdio、HTTP 或 SSE 服务器 | 等待服务器连接或失败。连接在 `MCP_TIMEOUT` 后[超时](#connection-timeouts) |
| `options.mcpServers` 中的进程内 [SDK 服务器](#sdk-mcp-servers) | 等待服务器连接并列出其工具。每次连接尝试在 `MCP_TIMEOUT` 后超时 |
| 来自插件或[设置文件](#from-a-config-file)（如 `.mcp.json`）的任何其他服务器，当 `options.mcpServers` 中有 stdio、HTTP 或 SSE 服务器时 | 最多 `MCP_TIMEOUT` |
| 来自插件或设置文件的任何其他服务器，当你关闭[工具搜索](https://code.claude.com/docs/en/agent-sdk/tool-search.md#configure-tool-search)、你的模型不支持它，或你将 `ANTHROPIC_BASE_URL` 设置为[网关](https://code.claude.com/docs/en/mcp.md#tool-search-through-a-gateway)且未设置 `ENABLE_TOOL_SEARCH` 时 | 最多 2 秒 |
| 来自插件或设置文件的任何其他服务器 | [命名服务器](#named-servers)或设置了 [`alwaysLoad: true`](#make-startup-wait-for-servers) 的服务器最多 2 秒，其他服务器不等待 |

首轮开始时仍在连接的服务器会在[初始化消息](#error-handling)中显示 `pending` 状态。它会在后台继续连接，连接后 Claude 就可以[使用该服务器的工具](https://code.claude.com/docs/en/mcp.md#tool-availability)。

### 命名服务器

通过在 [`allowedTools`](#allow-mcp-tools) 或 `settings` 选项中的 `permissions.allow` 规则里列出服务器的任意工具（如 `mcp__github__list_issues` 或 `mcp__github__*`），即可为一台服务器命名。当你在提示词提交、工具使用、权限、子代理、任务、elicitation 或 worktree 事件上配置 [`mcp_tool` hook](https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields) 时，它也会命名所调用的服务器。在 v2.1.284 之前，为服务器命名对首轮等待没有影响。

### 自行设置首轮等待

要延长或缩短首轮等待，在 [`env` 选项](https://code.claude.com/docs/en/agent-sdk/configuration#set-environment-variables)中设置 `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` 环境变量，例如 `CLAUDE_CODE_MCP_STARTUP_WAIT_MS: "5000"`。需要 Claude Code v2.1.274 或更高版本。

然后首轮会最多等待该毫秒数，让仍在连接中的 stdio、HTTP 和 SSE 服务器完成连接，无论你在哪里配置它们。将该变量设为 `0` 可跳过该等待。

无论你设置什么值（包括 `0`），有三种等待仍然适用：

* **`permissionPromptToolName` 服务器**：最多 `MCP_TIMEOUT`。
* **进程内 [SDK 服务器](#sdk-mcp-servers)**：每次连接尝试最多 `MCP_TIMEOUT`。
* **仍在连接的[命名服务器](#named-servers)**：至少最多 2 秒，因此低于 `2000` 的值不会缩短它的等待。

### 让启动等待服务器

有两个设置会让启动本身等待，在 Claude Code 发送初始化消息之前：

* **[`MCP_CONNECTION_NONBLOCKING`](https://code.claude.com/docs/en/env-vars) 设为 `0`**：启动会等待整批连接，默认最多 5 秒。设置 [`MCP_CONNECT_TIMEOUT_MS`](https://code.claude.com/docs/en/env-vars)（毫秒）可更改该上限。达到上限时仍在等待的服务器会在后台继续连接。
* **服务器配置上的 `alwaysLoad: true`**：启动最多等待同一上限，以获取该服务器的工具，因此首轮可以拿到完整 schema 的它们，[不受工具搜索延迟加载](https://code.claude.com/docs/en/mcp.md#exempt-a-server-from-deferral)影响。带有缓存工具列表的远程服务器无需连接或占用启动时间即可提供这些工具。

初始化消息报告 Claude Code 发送该消息时每台服务器的状态。

## 允许 MCP 工具

MCP 工具在 Claude 可以使用之前需要显式权限。没有权限时，Claude 会看到工具可用但无法调用它们。

### 工具命名约定

MCP 工具命名为 `mcp__<server-name>__<tool-name>`，其中 `<server-name>` 是你注册服务器时使用的名称，例如它在 `mcpServers` 中的键。

服务器名称中的 `.` 和空格等字符会被替换为 `_`。下表展示两个服务器键下 `list_issues` 工具的完整名称：

| `mcpServers` 中的键 | 完整工具名 |
| :- | :- |
| `github` | `mcp__github__list_issues` |
| `my.server` | `mcp__my_server__list_issues` |

在 `allowedTools` 和 [MCP 权限规则](https://code.claude.com/docs/en/permissions.md#mcp)中使用完整工具名。对于由[插件](https://code.claude.com/docs/en/agent-sdk/plugins.md)提供的服务器，`<server-name>` 采用[插件作用域形式](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers)，以 `plugin_` 开头。

### 用 allowedTools 自动批准

使用 `allowedTools` 自动批准特定的 MCP 工具：

```typescript TypeScript
const _ = {
  options: {
    mcpServers: {
      // your servers
    },
    allowedTools: [
      "mcp__github__*", // All tools from the github server
      "mcp__db__query", // Only the query tool from db server
      "mcp__slack__send_message" // Only send_message from slack server
    ]
  }
};
```

```python Python
options = ClaudeAgentOptions(
    mcp_servers={
        # your servers
    },
    allowed_tools=[
        "mcp__github__*",  # All tools from the github server
        "mcp__db__query",  # Only the query tool from db server
        "mcp__slack__send_message",  # Only send_message from slack server
    ],
)
```

通配符（`*`）让你无需逐个列出即可允许来自某服务器的所有工具。

> [!NOTE]
>
> **对于 MCP 访问，优先使用 `allowedTools` 而不是权限模式。** `permissionMode: "acceptEdits"` 不会自动批准 MCP 工具（只会自动批准文件编辑和文件系统 Bash 命令）。`permissionMode: "bypassPermissions"` 确实会自动批准 MCP 工具，但也会禁用大多数其他安全提示，这比需要的范围更广；关于仍然保留的提示，见[权限如何评估](https://code.claude.com/docs/en/agent-sdk/permissions.md#how-permissions-are-evaluated)。`allowedTools` 中的通配符只授予你想要的 MCP 服务器，不多也不少。完整比较见[权限模式](https://code.claude.com/docs/en/agent-sdk/permissions.md#permission-modes)。

### 发现可用工具

要查看 MCP 服务器提供哪些工具，请查看服务器文档或检查 `system` 初始化消息中的 `tools` 数组。MCP 工具名以 `mcp__` 开头。

Claude Code 会在对 `options.mcpServers` 中传入的服务器完成[首轮连接等待](#connection-timing)后发出初始化消息，因此 `tools` 数组列出到那时已连接的每台服务器的 `mcp__` 工具，以及带有[缓存工具列表](#connection-timing)的服务器的工具（它们在首次使用时连接）。任何其他尚未连接的服务器，其工具不会出现；读取各服务器状态见[错误处理](#error-handling)。

此过滤器打印 MCP 工具名：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const options = {
  mcpServers: {
    // your servers
  },
};

for await (const message of query({ prompt: "...", options })) {
  if (message.type === "system" && message.subtype === "init") {
    const mcpTools = message.tools.filter((name) => name.startsWith("mcp__"));
    console.log("Available MCP tools:", mcpTools);
  }
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, SystemMessage


async def main():
    options = ClaudeAgentOptions(
        mcp_servers={
            # your servers
        },
    )
    async for message in query(prompt="...", options=options):
        if isinstance(message, SystemMessage) and message.subtype == "init":
            mcp_tools = [t for t in message.data.get("tools", []) if t.startswith("mcp__")]
            print("Available MCP tools:", mcp_tools)


asyncio.run(main())
```

你也可以让 Claude 列出某台服务器可用的工具。

## 传输类型

MCP 服务器使用不同的传输协议与你的 agent 通信。查看服务器文档了解它支持哪种传输：

* 如果文档给出的是**要运行的命令**（如 `npx @modelcontextprotocol/server-filesystem`），使用 stdio
* 如果文档给出的是 **URL**，使用 HTTP 或 SSE
* 如果你在代码中构建自己的工具，使用 SDK MCP 服务器

### stdio 服务器

通过 stdin/stdout 通信的本地进程。用于你在同一台机器上运行的 MCP 服务器。对于 `.mcp.json` 形式，使用[从配置文件添加服务器](#from-a-config-file)中展示的相同字段。在代码中，传入命令及其参数。将 `/Users/me/projects` 替换为你机器上的目录：

```typescript TypeScript
const _ = {
  options: {
    mcpServers: {
      filesystem: {
        command: "npx",
        args: ["-y", "@modelcontextprotocol/server-filesystem", "/Users/me/projects"]
      }
    },
    allowedTools: ["mcp__filesystem__read_file", "mcp__filesystem__list_directory"]
  }
};
```

```python Python
options = ClaudeAgentOptions(
    mcp_servers={
        "filesystem": {
            "command": "npx",
            "args": [
                "-y",
                "@modelcontextprotocol/server-filesystem",
                "/Users/me/projects",
            ],
        }
    },
    allowed_tools=["mcp__filesystem__read_file", "mcp__filesystem__list_directory"],
)
```

### HTTP/SSE 服务器

对于云托管的 MCP 服务器和远程 API，使用 HTTP 或 SSE。对于 `.mcp.json` 形式，使用[远程服务器的 HTTP 头](#http-headers-for-remote-servers)示例中的相同字段，SSE 服务器使用 `"type": "sse"`。在代码中，传入服务器的 URL：

```typescript TypeScript
const _ = {
  options: {
    mcpServers: {
      "remote-api": {
        type: "sse",
        url: "https://api.example.com/mcp/sse",
        headers: {
          Authorization: `Bearer ${process.env.API_TOKEN}`
        }
      }
    },
    allowedTools: ["mcp__remote-api__*"]
  }
};
```

```python Python
options = ClaudeAgentOptions(
    mcp_servers={
        "remote-api": {
            "type": "sse",
            "url": "https://api.example.com/mcp/sse",
            "headers": {"Authorization": f"Bearer {os.environ['API_TOKEN']}"},
        }
    },
    allowed_tools=["mcp__remote-api__*"],
)
```

对于可流式 HTTP 传输，改用 `"type": "http"`。在 `.mcp.json` 和其他 JSON 配置文件中，`"streamable-http"` 被接受为 `"http"` 的别名。SDK 的 `McpHttpServerConfig` 类型只声明了 `"http"`，因此在代码中传入服务器时请使用 `"http"`。

### SDK MCP 服务器

直接在应用代码中定义自定义工具，而不是运行单独的服务器进程。实现细节见[自定义工具指南](https://code.claude.com/docs/en/agent-sdk/custom-tools.md)。

通过 [`initialize` 控制请求](https://code.claude.com/docs/en/agent-sdk/typescript#sdkcontrolinitializeresponse)注册的 SDK MCP 服务器会在 Claude Code 处理该请求后立即开始连接。

## MCP 工具搜索

当你配置了许多 MCP 工具时，工具定义可能占用上下文窗口的很大一部分。工具搜索（tool search）通过将工具定义暂缓放入上下文、只加载 Claude 每轮需要的工具来解决这个问题。

工具搜索默认启用。配置选项、最佳实践以及在自定义 SDK 工具上使用工具搜索，见[工具搜索](https://code.claude.com/docs/en/agent-sdk/tool-search.md)。

## 认证

大多数 MCP 服务器需要认证才能访问外部服务。在服务器配置中通过环境变量传入凭据。

### 通过环境变量传入凭据

使用 `env` 字段向 MCP 服务器传入 API key、token 和其他凭据：

> [tab] 在代码中
>
> ```typescript TypeScript
> const _ = {
>   options: {
>     mcpServers: {
>       "api-server": {
>         command: "npx",
>         args: ["-y", "<MCP_SERVER_PACKAGE>"],
>         env: {
>           API_KEY: process.env.API_KEY
>         }
>       }
>     },
>     allowedTools: ["mcp__api-server__*"]
>   }
> };
> ```
>
> ```python Python
> options = ClaudeAgentOptions(
>     mcp_servers={
>         "api-server": {
>             "command": "npx",
>             "args": ["-y", "<MCP_SERVER_PACKAGE>"],
>             "env": {"API_KEY": os.environ["API_KEY"]},
>         }
>     },
>     allowed_tools=["mcp__api-server__*"],
> )
> ```

> [tab] .mcp.json
>
> ```json
> {
>   "mcpServers": {
>     "api-server": {
>       "command": "npx",
>       "args": ["-y", "<MCP_SERVER_PACKAGE>"],
>       "env": {
>         "API_KEY": "${API_KEY}"
>       }
>     }
>   }
> }
> ```
>
> `${API_KEY}` 语法会在运行时展开环境变量。

### 远程服务器的 HTTP 头

对于 HTTP 和 SSE 服务器，直接在服务器配置中传入认证头：

> [tab] 在代码中
>
> ```typescript TypeScript
> const _ = {
>   options: {
>     mcpServers: {
>       "secure-api": {
>         type: "http",
>         url: "https://api.example.com/mcp",
>         headers: {
>           Authorization: `Bearer ${process.env.API_TOKEN}`
>         }
>       }
>     },
>     allowedTools: ["mcp__secure-api__*"]
>   }
> };
> ```
>
> ```python Python
> options = ClaudeAgentOptions(
>     mcp_servers={
>         "secure-api": {
>             "type": "http",
>             "url": "https://api.example.com/mcp",
>             "headers": {"Authorization": f"Bearer {os.environ['API_TOKEN']}"},
>         }
>     },
>     allowed_tools=["mcp__secure-api__*"],
> )
> ```

> [tab] .mcp.json
>
> ```json
> {
>   "mcpServers": {
>     "secure-api": {
>       "type": "http",
>       "url": "https://api.example.com/mcp",
>       "headers": {
>         "Authorization": "Bearer ${API_TOKEN}"
>       }
>     }
>   }
> }
> ```
>
> `${API_TOKEN}` 语法会在运行时展开环境变量。

关于使用头认证的远程服务器的完整可运行示例，见[列出一个仓库的 issue](#list-issues-from-a-repository)。

### OAuth2 认证

[MCP 规范支持 OAuth 2.1](https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization) 授权。SDK 不会打开浏览器或运行交互式 OAuth 流程。当已配置的服务器返回授权挑战且 Claude Code 没有可发送的 token 时，SDK 会将服务器报告为 `needs-auth` 或 `failed`：

* **`needs-auth`**：Claude Code 找不到可用于该服务器的登录。请在 `headers` 中传入 token，或在运行前在同一台机器上[从交互式 Claude Code 会话登录](https://code.claude.com/docs/en/mcp.md#authenticate-with-remote-mcp-servers)。
* **`failed`**，其 [`McpServerStatus`](https://code.claude.com/docs/en/agent-sdk/typescript#mcpserverstatus) 条目中的 `error` 以 `Couldn't read the stored credentials` 或 `A request to MCP server` 开头：Claude Code 无法读取其凭据存储。处理方法见 [Couldn't read the stored credentials for MCP server](https://code.claude.com/docs/en/errors.md#couldnt-read-the-stored-credentials-for-mcp-server)（无法读取 MCP 服务器存储的凭据）。在 Claude Code v2.1.307 之前，当 Mac 的登录钥匙串被锁定时，状态会是 `needs-auth`。

无论哪种情况，agent 运行都会在没有该服务器工具的情况下继续。[系统初始化消息](https://code.claude.com/docs/en/agent-sdk/typescript.md#sdksystemmessage)的 `mcp_servers` 数组在发出时仍可能对该服务器显示 `pending`。要确认服务器是否需要凭据，在 TypeScript SDK 中轮询 `mcpServerStatus()`，或在 Python 中轮询 [`get_mcp_status()`](https://code.claude.com/docs/en/agent-sdk/python#methods)。

要提供凭据，在你自己的应用中完成 OAuth 流程，并将获得的 access token 传入服务器的 `headers`：

```typescript TypeScript
// After completing OAuth flow in your app.
// Implement getAccessTokenFromOAuthFlow for your OAuth provider.
const accessToken = await getAccessTokenFromOAuthFlow();

const options = {
  mcpServers: {
    "oauth-api": {
      type: "http",
      url: "https://api.example.com/mcp",
      headers: {
        Authorization: `Bearer ${accessToken}`
      }
    }
  },
  allowedTools: ["mcp__oauth-api__*"]
};
```

```python Python
# After completing OAuth flow in your app.
# Implement get_access_token_from_oauth_flow for your OAuth provider.
access_token = await get_access_token_from_oauth_flow()

options = ClaudeAgentOptions(
    mcp_servers={
        "oauth-api": {
            "type": "http",
            "url": "https://api.example.com/mcp",
            "headers": {"Authorization": f"Bearer {access_token}"},
        }
    },
    allowed_tools=["mcp__oauth-api__*"],
)
```

## 示例

### 列出一个仓库的 issue

此示例连接到远程 [GitHub MCP 服务器](https://github.com/github/github-mcp-server)以列出最近的 issue。示例包含调试日志，用于验证 MCP 连接和工具调用。

运行前，创建一个对你要查询的仓库有读权限的 [GitHub 个人访问令牌（personal access token）](https://github.com/settings/personal-access-tokens)，并将其设置为环境变量：

```bash
export GITHUB_TOKEN=YOUR_GITHUB_PAT
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "List the 3 most recent issues in anthropics/claude-code",
  options: {
    mcpServers: {
      github: {
        type: "http",
        url: "https://api.githubcopilot.com/mcp/",
        headers: {
          Authorization: `Bearer ${process.env.GITHUB_TOKEN}`
        }
      }
    },
    allowedTools: ["mcp__github__list_issues"]
  }
})) {
  // Verify MCP server connected successfully
  if (message.type === "system" && message.subtype === "init") {
    console.log("MCP servers:", message.mcp_servers);
  }

  // Log when Claude calls an MCP tool
  if (message.type === "assistant") {
    for (const block of message.message.content) {
      if (block.type === "tool_use" && block.name.startsWith("mcp__")) {
        console.log("MCP tool called:", block.name);
      }
    }
  }

  // Print the final result
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

```python Python
import asyncio
import os
from claude_agent_sdk import (
    query,
    ClaudeAgentOptions,
    ResultMessage,
    SystemMessage,
    AssistantMessage,
)


async def main():
    options = ClaudeAgentOptions(
        mcp_servers={
            "github": {
                "type": "http",
                "url": "https://api.githubcopilot.com/mcp/",
                "headers": {"Authorization": f"Bearer {os.environ['GITHUB_TOKEN']}"},
            }
        },
        allowed_tools=["mcp__github__list_issues"],
    )

    async for message in query(
        prompt="List the 3 most recent issues in anthropics/claude-code",
        options=options,
    ):
        # Verify MCP server connected successfully
        if isinstance(message, SystemMessage) and message.subtype == "init":
            print("MCP servers:", message.data.get("mcp_servers"))

        # Log when Claude calls an MCP tool
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if hasattr(block, "name") and block.name.startswith("mcp__"):
                    print("MCP tool called:", block.name)

        # Print the final result
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

在 `MCP servers:` 行中，`github` 的 `status` 为 `connected` 表示 token 有效。如果 Claude Code 有该服务器的[缓存工具列表](#connection-timing)，状态可能显示为 `pending`，服务器会在首次工具调用时连接。如果状态是 `failed` 或 `needs-auth`，在信任结果之前见[错误处理](#error-handling)，因为服务器不可用时 Claude 可能回退到内置工具。

### 查询数据库

此示例使用 [DBHub](https://github.com/bytebase/dbhub) 查询 Postgres 数据库。agent 会自动发现数据库 schema、编写 SQL 查询并返回结果。

除非你加以限制，否则 DBHub 的 `execute_sql` 工具会运行 agent 发出的任何 SQL，包括写入。在 [DBHub 配置文件](https://dbhub.ai/config/toml)中设置 `readonly = true` 会让 DBHub 拒绝 `INSERT`、`UPDATE`、`DELETE` 和 DDL 语句，因此即使 agent 发出写入，该示例也无法修改你的数据。DBHub 在加载配置时会从进程环境解析 `${DATABASE_URL}`，因此连接字符串不会留在文件中。在你的脚本旁边创建此 `dbhub.toml`：

```toml dbhub.toml
[[sources]]
id = "production"
dsn = "${DATABASE_URL}"

[[tools]]
name = "execute_sql"
source = "production"
readonly = true
```

然后脚本让 DBHub 指向该配置文件，而不是直接传入连接字符串。运行前，将 `DATABASE_URL` 环境变量设置为你的连接字符串。将占位值替换为你自己的数据库详细信息：

```bash
export DATABASE_URL=postgresql://user:password@localhost:5432/mydb
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  // Natural language query - Claude writes the SQL
  prompt: "How many users signed up last week? Break it down by day.",
  options: {
    mcpServers: {
      postgres: {
        command: "npx",
        // dbhub.toml sets readonly = true, so execute_sql rejects writes
        args: ["-y", "@bytebase/dbhub", "--config", "dbhub.toml"]
      }
    },
    allowedTools: ["mcp__postgres__execute_sql"]
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage


async def main():
    options = ClaudeAgentOptions(
        mcp_servers={
            "postgres": {
                "command": "npx",
                # dbhub.toml sets readonly = true, so execute_sql rejects writes
                "args": [
                    "-y",
                    "@bytebase/dbhub",
                    "--config",
                    "dbhub.toml",
                ],
            }
        },
        allowed_tools=["mcp__postgres__execute_sql"],
    )

    # Natural language query - Claude writes the SQL
    async for message in query(
        prompt="How many users signed up last week? Break it down by day.",
        options=options,
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

## 错误处理

MCP 服务器可能因各种原因无法连接：服务器进程可能未安装、凭据可能无效，或远程服务器可能不可达。

Claude Code 在每次查询开始时发出 subtype 为 `init` 的 `system` 消息。该消息包含每个 MCP 服务器的连接状态。`status` 字段可以是 `"pending"`、`"connected"`、`"failed"`、`"needs-auth"` 或 `"disabled"`。对于 `options.mcpServers` 中传入的服务器，Claude Code 会在[首轮连接等待](#connection-timing)后发出初始化消息，因此在等待期间已连接的此类服务器会显示 `"connected"`。

在初始化消息中，不要单独把 `"pending"` 当作失败。它可能意味着以下任意情况：

* 服务器尚未连接。见 [Claude Code 在首轮前等待它多久](#connection-timing)
* 服务器的工具列表[来自缓存](#connection-timing)，在首次使用时建立连接
* 连接截止时间已过。根据时机，此类服务器报告 `"pending"` 或 `"failed"`

检查 `"failed"` 或 `"needs-auth"` 以检测不可用的服务器：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

try {
  for await (const message of query({
    prompt: "Process data",
    options: {
      mcpServers: {
        // Replace dataServer with your server configuration
        "data-processor": dataServer
      }
    }
  })) {
    if (message.type === "system" && message.subtype === "init") {
      const unavailableServers = message.mcp_servers.filter(
        (s) => s.status === "failed" || s.status === "needs-auth"
      );

      if (unavailableServers.length > 0) {
        console.warn("Unavailable MCP servers:", unavailableServers);
      }
    }

    if (message.type === "result" && message.subtype === "error_during_execution") {
      console.error("Execution failed");
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result. If the
  // failure was an error result, the error subtype branch above has
  // already run; a failure to start or reach the Claude Code process
  // yields no result message. MCP servers that fail to connect don't
  // throw: use the status check above, and note that servers still
  // "pending" at init need a later status check.
  console.log(`Session ended with an error: ${error}`);
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, SystemMessage, ResultMessage


async def main():
    # Replace data_server with your server configuration
    options = ClaudeAgentOptions(mcp_servers={"data-processor": data_server})

    try:
        async for message in query(prompt="Process data", options=options):
            if isinstance(message, SystemMessage) and message.subtype == "init":
                unavailable_servers = [
                    s
                    for s in message.data.get("mcp_servers", [])
                    if s.get("status") in ("failed", "needs-auth")
                ]

                if unavailable_servers:
                    print(f"Unavailable MCP servers: {unavailable_servers}")

            if (
                isinstance(message, ResultMessage)
                and message.subtype == "error_during_execution"
            ):
                print("Execution failed")
    except Exception as error:
        # A single-shot query() raises after yielding an error result. If the
        # failure was an error result, the error subtype branch above has
        # already run; a failure to start or reach the Claude Code process
        # yields no result message. MCP servers that fail to connect don't
        # raise: use the status check above, and note that servers still
        # "pending" at init need a later status check.
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

远程服务器的状态也可能在报告 `"connected"` 之后发生变化。Claude Code 在[重新连接](https://code.claude.com/docs/en/mcp.md#automatic-reconnection)时会将服务器移回 `"pending"`。之后在 TypeScript 中调用 `mcpServerStatus()`，或在 Python 中调用 [`ClaudeSDKClient.get_mcp_status()`](https://code.claude.com/docs/en/agent-sdk/python#methods)，可能对你先前看到已连接的服务器报告 `"pending"`，而你这边没有任何配置更改。

五次重连尝试失败后，服务器报告 `"failed"`，或在需要重新授权时报告 `"needs-auth"`。`"failed"` 的 HTTP 或 SSE 服务器仍可能在你未调用的情况下回到 `"connected"`，因为 Claude Code 在瞬时错误后会继续[在后台重试](https://code.claude.com/docs/en/mcp.md#mid-session-drops-of-a-remote-server)。要手动重试，在 TypeScript 中调用 [`reconnectMcpServer()`](https://code.claude.com/docs/en/agent-sdk/typescript#methods)，或在 Python 中调用 [`ClaudeSDKClient.reconnect_mcp_server()`](https://code.claude.com/docs/en/agent-sdk/python#methods)。

## 故障排查

### 服务器显示 "failed" 状态

检查 `init` 消息以查看哪些服务器连接失败：

```typescript TypeScript
if (message.type === "system" && message.subtype === "init") {
  for (const server of message.mcp_servers) {
    if (server.status === "failed") {
      console.error(`Server ${server.name} failed to connect`);
    }
  }
}
```

```python Python
if isinstance(message, SystemMessage) and message.subtype == "init":
    for server in message.data.get("mcp_servers", []):
        if server.get("status") == "failed":
            print(f"Server {server['name']} failed to connect")
```

`"pending"` 状态并不意味着服务器失败。关于它在初始化时涵盖的情况，见[错误处理](#error-handling)。要在会话稍后获取更新后的状态，在 TypeScript SDK 中调用 query 的 `mcpServerStatus()` 方法，或在 Python 中调用 [`ClaudeSDKClient.get_mcp_status()`](https://code.claude.com/docs/en/agent-sdk/python#methods)。

常见原因：

* **缺少环境变量**：确保所需的 token 和凭据已设置。对于 stdio 服务器，检查 `env` 字段与服务器期望的一致。
* **服务器未安装**：对于 `npx` 命令，验证包存在且 Node.js 在你的 PATH 中。
* **连接字符串无效**：对于数据库服务器，验证连接字符串格式以及数据库可访问。
* **网络问题**：对于远程 HTTP/SSE 服务器，检查 URL 可达且防火墙允许连接。

### 工具未被调用

如果 Claude 看到工具但不使用它们，检查你是否已用 `allowedTools` 授予权限：

```typescript TypeScript
const _ = {
  options: {
    mcpServers: {
      // your servers
    },
    allowedTools: ["mcp__servername__*"] // Auto-approve calls from this server
  }
};
```

```python Python
options = ClaudeAgentOptions(
    mcp_servers={
        # your servers
    },
    allowed_tools=["mcp__servername__*"],  # Auto-approve calls from this server
)
```

### SDK MCP 服务器中缺少某个工具

在 TypeScript SDK 中，当某个工具的输入 schema 无法转换为 JSON Schema 时，你用 [`createSdkMcpServer()`](https://code.claude.com/docs/en/agent-sdk/typescript#createsdkmcpserver) 创建的服务器在列出工具时会省略该工具。SDK 此时会发出警告。在 Node.js 下，该警告是代码为 `CLAUDE_SDK_MCP_TOOL_SCHEMA_UNCONVERTIBLE` 的进程警告，开头文本为：

```text
Tool "<name>" on SDK MCP server "<server>" was left out of the server's tool list, because its input schema cannot be converted to JSON Schema
```

警告的其余部分会在有转换错误消息时给出该消息，然后说明要检查和更改什么。

在 TypeScript Agent SDK v0.3.286 之前，一个无法转换的 schema 会导致服务器的整个工具列表失败且没有此警告，因此该服务器的任何工具都不会到达 Claude。

### 连接超时

MCP 服务器连接默认在 30 秒后超时。要更改运行中工具调用可以花费的时长，设置 [`MCP_TOOL_TIMEOUT`](https://code.claude.com/docs/en/env-vars)。如果你的服务器启动需要更长时间，连接会失败。使用 [`MCP_TIMEOUT`](https://code.claude.com/docs/en/env-vars) 环境变量（毫秒）提高连接限制。对于需要更多启动时间的服务器，还可以考虑：

* 如果有更轻量的服务器可用，使用它
* 在启动 agent 前预热服务器
* 检查服务器日志以找出初始化缓慢的原因

在 TypeScript 中，你可以通过向 [`createSdkMcpServer()` 传入 `timeout`](https://code.claude.com/docs/en/agent-sdk/typescript#createsdkmcpserver) 为单个 [SDK MCP 服务器](#sdk-mcp-servers) 设置工具调用限制。

### 工具输出超过允许的最大 token 数

SDK 应用与 Claude Code 相同的 MCP 输出限制。当没有图片内容的成功工具结果大于 25,000 tokens 时，Claude Code 会将输出保存到文件，并用一条指明文件路径的错误消息替换工具结果，以便 agent 可以分段读取该输出。

要更改 token 限制，设置 [`MAX_MCP_OUTPUT_TOKENS`](https://code.claude.com/docs/en/env-vars) 环境变量。除非工具声明了 `anthropic/maxResultSizeChars`，否则超过 50,000 个字符的成功文本结果无论 token 限制如何都会保存到文件。完整行为见 [MCP 输出限制和警告](https://code.claude.com/docs/en/mcp.md#mcp-output-limits-and-warnings)，包括服务器如何声明该注解。

## 相关资源

* **[自定义工具指南](https://code.claude.com/docs/en/agent-sdk/custom-tools.md)**：构建在你的 SDK 应用进程内运行的自定义 MCP 服务器
* **[权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)**：用 `allowedTools` 预先批准 MCP 工具，用 `disallowedTools` 拒绝它们
* **[TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md)**：完整 API 参考，包含 MCP 配置选项
* **[Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md)**：完整 API 参考，包含 MCP 配置选项
* **[MCP 服务器目录](https://github.com/modelcontextprotocol/servers)**：浏览适用于数据库、API 等的可用 MCP 服务器
