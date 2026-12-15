---
title: "模型上下文协议（MCP）"
linkTitle: "MCP"
date: 2026-12-14
originalTitle: "Model Context Protocol (MCP)"
sourceUrl: "https://antigravity.google/docs/mcp/"
altUrls: ["https://antigravity.google/docs/mcp.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity 支持 Model Context Protocol，可连接本地工具、数据库与远程 API，提供实时上下文、自定义工具以及通过 `ui://` HTML 资源渲染的 MCP Apps 交互界面。CLI 支持本地 `stdio` 与远程 Streamable HTTP 服务器，可通过 `/mcp`、`agy mcp` 子命令或全局 `~/.gemini/config/mcp_config.json`、工作区 `.agents/mcp_config.json` 配置，旧版 HTTP+SSE 与 `httpUrl`、`sseUrl` 字段不受支持。默认所有启用的 MCP 工具按 lazy 方式加载，把工具 schema 缓存在磁盘并经由 `call_mcp_tool` 调用，配置 `"eager": true` 才会提前注册为 `mcp_<serverName>_<toolName>`。默认连接与列出工具超时 5 分钟、每次工具调用超时 3 分钟，`timeoutSeconds` 可覆盖或设为负值关闭；此外支持 Google ADC、OAuth 2.0 PKCE（CIMD/DCR）和自定义请求头，默认未配置的 MCP 工具处于 Ask 模式。

**保留理由**：给出 `mcp_config.json` 字段、lazy/eager 加载与磁盘缓存机制、超时默认值与负值关闭规则、OAuth/CIMD/DCR 解析顺序以及各表面重定向 URI 差异。

---

模型上下文协议（Model Context Protocol，MCP）

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed、Xcode）、Antigravity IDE

Antigravity 支持 [Model Context Protocol (MCP)](https://modelcontextprotocol.io)，这是一个开放标准，让 AI 智能体和编辑器能够安全地连接本地开发者工具、数据库、文件解析器和外部远程 API。该集成让 AI 模型获得超出当前工作区的实时上下文和执行能力。

在本指南中，你将学习如何在 Antigravity 的各产品中连接和配置 MCP 服务器。

## 什么是 MCP？

MCP 充当 Antigravity 与更广泛开发环境之间的通用桥梁。无需手动将数据库 schema、日志或 API 规范复制粘贴到提示词或聊天面板中，MCP 让 Antigravity 可以直接获取结构化上下文，或在需要时代表你执行安全操作。

### 添加上下文

借助 MCP，Antigravity 可以使用来自已连接 MCP 服务器的实时数据来辅助其推理和建议：

*   编写 SQL 查询时，Antigravity 可以检查你实时的 Neon、Supabase 或 AlloyDB schema，以建议正确的表和列名。
*   调试部署失败时，Antigravity 可以直接从 Netlify 或 Heroku 拉取最近的构建日志。

### 添加自定义工具

借助 MCP，Antigravity 可以执行由已连接服务器定义的特定、安全操作：

*   为 `TODO` 项创建一个 Linear 问题。
*   在 Notion 或 GitHub 中搜索身份验证模式。

### 添加交互式 UI（MCP Apps）

借助 [MCP Apps](https://antigravity.google/docs/mcp-apps)，MCP 工具可以指向同一服务器上的 `ui://` HTML 资源，使 Antigravity App 能够在聊天中内联渲染交互式视图、在侧边面板中渲染、从左侧边栏全页渲染，或作为自定义文件查看器渲染。非 UI 界面（例如 Antigravity CLI）则使用工具的纯文本 `content` 结果运行相同的工具。

## 按界面入门

### Antigravity App

在 Antigravity App 中，你可以在 **自定义**（Customizations）页面的 **MCP 服务器**（MCP Servers）部分管理你的 MCP 服务器。

要查看和更新你的 MCP 服务器：

1.  点击侧边栏中的 **自定义**。
2.  点击 **已安装**（Installed）并滚动到 **MCP 服务器**部分。

要从 **MCP 服务器**部分安装 MCP 服务器：

1.  点击 **添加 MCP 服务器**（Add MCP Server）（**+**）。这会打开一个可搜索的可用 MCP 服务器列表。
2.  搜索或滚动到你想安装的 MCP 服务器。
3.  点击 **添加**（Add）。

要管理 MCP 服务器，点击其旁边的 **更多操作**（More actions）（**⋮**），然后选择 **重启**（Restart）、**禁用**（Disable）或 **删除**（Delete）。要查找配置文件，点击该部分标题中的 **复制配置文件路径**（Copy Config File Path）。

### Antigravity CLI

Antigravity CLI 同时支持本地 `stdio` 进程和远程 Streamable HTTP MCP 服务器。你可以使用 `/mcp` 交互式地管理 MCP 服务器，在终端中使用 `agy mcp`，或直接编辑全局或工作区的 `mcp_config.json`。

#### 交互式 MCP 管理器

在提示面板中输入 `/mcp` 并按 Enter，打开交互式 **MCP 管理器**（MCP Manager）面板。该面板会重新加载你的配置，并列出归类在 **已配置**（Configured）（`~/.gemini/config/mcp_config.json`）和 **插件**（Plugins）（`~/.gemini/config/plugins`）下的服务器，显示每个服务器的连接状态（`✓` 已连接、`initializing...`、`✗` 错误或 `-` 已禁用）、身份验证标记（`[Authed]` 或 `[Auth Needed]`）以及已启用的工具。

在 `/mcp` 中使用以下键盘控件：

*   ↑ / ↓：选择已配置的或插件提供的 MCP 服务器。
*   Enter：打开所选服务器的内联操作菜单，或确认高亮的操作。
*   ← / →：循环切换所选服务器的可用操作：
    *   **重启**（Restart）：重新连接并重新加载服务器（或启用并启动已禁用的服务器）。
    *   **禁用**（Disable） / **启用**（Enable）：在 `mcp_config.json` 中切换服务器的 `disabled` 状态，而不移除其配置。
    *   **身份验证**（Authenticate）：在浏览器中启动交互式 [OAuth](https://antigravity.google/docs/mcp#oauth) 登录流程（或在远程终端中复制授权 URL），并将授权码直接粘贴到 CLI 中。
    *   **退出登录**（Sign Out）：清除已通过身份验证的服务器的已存储 OAuth 令牌（按 y 确认，按 n 取消）。
*   Esc：关闭内联操作菜单或退出 `/mcp` 面板。

#### 从终端管理 MCP 服务器（`agy mcp`）

你也可以直接在 shell 中使用 `agy mcp`，在 `~/.gemini/config/mcp_config.json` 中添加、检查、启用、禁用或移除 MCP 服务器：

| 子命令 | 描述 |
| --- | --- |
| **`agy mcp add [flags] <name> <commandOrUrl> [args...]`** | 在 `~/.gemini/config/mcp_config.json` 中添加或更新 MCP 服务器。 |
| **`agy mcp remove <name>`** | 移除已配置的 MCP 服务器。 |
| **`agy mcp list`** | 列出所有已配置的 MCP 服务器，包括其传输类型、状态和命令或 URL。 |
| **`agy mcp enable <name>`** | 启用已禁用的 MCP 服务器。 |
| **`agy mcp disable <name>`** | 禁用 MCP 服务器（包括插件提供的服务器），而不删除其条目。 |

`agy mcp add` 在 `<name>` 之前接受以下标志：

| 标志 | 描述 |
| --- | --- |
| **`-t`, `--type <stdio|http>`** | 传输类型（默认 `stdio`）。以 `http://` 或 `https://` 开头的目标会自动检测为 `http`。 |
| **`-e`, `--env <KEY=value>`** | 为本地 `stdio` 服务器设置环境变量（可重复）。 |
| **`-H`, `--header <Key: Value>`** | 为远程 `http` 服务器附加 HTTP 请求头（可重复；接受 `Key: Value` 或 `Key=Value`）。 |
| **`--`** | 停止标志解析，使以 `-` 开头的命令或参数传递给 `stdio` 服务器可执行文件。 |

例如，要注册一个带环境变量和标志的本地 `stdio` 服务器，或一个带 bearer 令牌的远程 Streamable HTTP 服务器：

```bash
# Add a local stdio server (use -- before server arguments that start with -)
agy mcp add -e GITHUB_PERSONAL_ACCESS_TOKEN=ghp_xxx github -- npx -y @modelcontextprotocol/server-github

# Add a remote Streamable HTTP server with a custom header
agy mcp add --type http -H "Authorization: Bearer YOUR_API_TOKEN" my-remote-server https://api.example.com/mcp/
```

#### 全局和工作区服务器配置

Antigravity CLI 从两个配置文件加载 MCP 服务器定义：

*   **全局配置**：`~/.gemini/config/mcp_config.json`，适用于你所有的项目。
*   **工作区配置**：`<workspace>/.agents/mcp_config.json`，仅适用于该工作区。

已启用的[插件](https://antigravity.google/docs/plugins)也可以添加 MCP 服务器（定义在插件的 `<plugin-root>/mcp_config.json` 文件中；参见[构建插件](https://antigravity.google/docs/build-plugins#mcp-servers)）。

使用标准的 [MCP 服务器配置结构](https://antigravity.google/docs/mcp#mcp-configuration-structure)直接编辑任一文件。例如，以下条目连接到一个远程服务器，并将其[超时](https://antigravity.google/docs/mcp#mcp-server-timeouts)提高到 600 秒（10 分钟），以支持长时间运行的工具：

```json
{
  "mcpServers": {
    "my-remote-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      },
      "timeoutSeconds": 600
    }
  }
}
```

远程服务器

远程 MCP 服务器必须使用 Streamable HTTP 传输。在 `serverUrl` 中设置服务器端点（`url` 也可以）。不支持旧版 HTTP+SSE 传输以及 `httpUrl` 和 `sseUrl` 字段。

### Antigravity IDE

在 Antigravity IDE 中，管理 MCP 服务器最简单的方式是通过内置的 MCP 商店（MCP Store）。在 MCP 商店中，你可以浏览、发现和安装受支持的 MCP 服务器。你也可以通过更新 `mcp_config.json` 来安装自定义服务器。

要使用 MCP 商店：

1.  点击编辑器智能体侧边面板顶部的 **…**，然后选择 **MCP 服务器**。
2.  将鼠标悬停在任一受支持的服务器上并点击 **安装**（Install）（或点击服务器查看详情，然后点击 **安装**）。
3.  按照屏幕上的提示操作。

安装后，该服务器的资源和工具会自动在编辑器中可用。

要连接商店中未列出的自定义 MCP 服务器：

1.  点击编辑器智能体侧边面板顶部的 **…**，然后选择 **MCP 服务器**。
2.  点击 **管理 MCP 服务器**（Manage MCP Servers）。
3.  点击 **查看原始配置**（View raw config）。
4.  使用你的自定义 [MCP 服务器配置](https://antigravity.google/docs/mcp#mcp-configuration-structure)修改 `mcp_config.json` 文件。

配置文件位于全局路径 `~/.gemini/config/mcp_config.json`（或工作区中的本地路径 `.agents/mcp_config.json`）。

Antigravity SDK

在使用 [Antigravity SDK](https://antigravity.google/docs/sdk/overview) 构建的 Python 应用中，通过 `LocalAgentConfig`（或其他 `AgentConfig` 子类）上的 `mcp_servers=[...]` 以编程方式配置 MCP 服务器。SDK 在与内置工具和自定义 Python 函数相同的工具执行管道中支持本地 `stdio` 服务器（`McpStdioServer`）和远程 Streamable HTTP 服务器（`McpStreamableHttpServer`），并且不会自动加载用户（`~/.gemini/config/mcp_config.json`）或工作区（`.agents/mcp_config.json`）文件。有关配置选项、工具过滤和策略规则，请参阅 [Antigravity SDK MCP 指南](https://antigravity.google/docs/sdk/mcp)。

## MCP 配置结构

无论是为 Antigravity App、Antigravity IDE、Antigravity CLI 还是[插件](https://antigravity.google/docs/plugins)（`<plugin-root>/mcp_config.json`）配置自定义服务器，`mcp_config.json` 都遵循标准化的 JSON schema。根对象包含一个 `mcpServers` 映射，其中每个键都是唯一的服务器标识符：

```json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "env": {
        "SQLITE_DB_PATH": "/var/data/app.db"
      }
    },
    "my-remote-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

### MCP 配置属性

`mcpServers` 下的每个服务器条目必须指定**一个传输属性**（本地 `stdio` 服务器使用 `command`，远程 Streamable HTTP 服务器使用 `serverUrl`），并可以包含以下任意可选属性：

| 属性 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| **`command`** | `string` | _`stdio` 必填_ | 用于启动本地 `stdio` MCP 服务器进程的可执行文件路径或命令名。 |
| **`serverUrl`** | `string` | _远程必填_ | 使用 Streamable HTTP 传输的远程 MCP 服务器的端点 URL。你也可以使用 `url`。 |
| **`args`** | `string[]` | `[]` | 传递给 `command` 可执行文件的命令行参数（仅 `stdio` 传输）。 |
| **`env`** | `object` | `{}` | 注入本地 `stdio` 服务器进程的环境变量键值映射。 |
| **`cwd`** | `string` | — | 启动本地 `stdio` 服务器进程时使用的工作目录。 |
| **`headers`** | `object` | `{}` | 随远程 `serverUrl` 连接发送的自定义 HTTP 请求头（例如 `Authorization` 或 API 密钥请求头）。 |
| **`authProviderType`** | `string` | — | 内置身份验证提供程序。设为 `"google_credentials"` 以附加 Google Application Default Credentials（ADC）。 |
| **`oauth`** | `object` | — | 远程服务器的手动 OAuth 2.0 客户端凭据（`clientId` 和可选的 `clientSecret`），适用于不支持 Client ID Metadata Documents（CIMD）或 Dynamic Client Registration（DCR）的服务器。 |
| **`disabled`** | `boolean` | `false` | 当为 `true` 时，暂停服务器连接，但不从 `mcp_config.json` 中移除其配置。 |
| **`enabledTools`** | `string[]` | — | 允许向智能体公开的该服务器工具名称白名单。设置后，服务器上的所有其他工具都会被隐藏。 |
| **`disabledTools`** | `string[]` | `[]` | 不向智能体公开的工具名称黑名单。 |
| **`tools`** | `object` | — | 按工具名称索引的逐工具设置（`tools.<toolName>`）。`eager`（boolean）提前注册工具而不是延迟加载（见[工具加载](https://antigravity.google/docs/mcp#tool-loading-lazy-vs-eager)）。`background`（`"off"` 或 `"always"`）控制后台执行：`"always"` 将工具调用作为后台任务运行，`"off"` 在前台运行。 |
| **`timeoutSeconds`** | `integer` | 每次工具调用 `180`，连接 `300` | 连接服务器和列出其工具的超时，以及每次工具调用的超时，单位为秒。负值（例如 `-1`）会同时关闭两者。参见 [MCP 服务器超时](https://antigravity.google/docs/mcp#mcp-server-timeouts)。 |

### MCP 服务器超时

默认情况下，Antigravity 最多等待 5 分钟让 MCP 服务器连接并列出其工具，每次工具调用最多等待 3 分钟。运行时间更长的工具调用会失败，并报错指出服务器名称和限制，例如：

```text
MCP tool call to server "sqlite-explorer" timed out after 3m0s
```

如果服务器的工具需要更多时间，请在该服务器的条目中设置 `timeoutSeconds`：

*   正值（以秒为单位）会替换两个限制。例如，`600` 允许每次工具调用最多运行 10 分钟。
*   负值（例如 `-1`）会关闭两个限制。
*   `0` 或不设置 `timeoutSeconds`，则保留默认值。

由于同一个值也限制服务器建立连接的时间，较小的值可能导致启动较慢的服务器无法连接。

以下示例允许对 `sqlite-explorer` 服务器的每次工具调用最多运行 10 分钟：

```json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "timeoutSeconds": 600
    }
  }
}
```

## 工具加载：延迟加载与提前加载

已连接的 MCP 服务器可能公开数十个带有大型 JSON schema 的工具。在每一轮次中把每个工具定义加载到模型上下文窗口中会消耗 token 并增加延迟，即使这些工具并未被使用。为保持较低的上下文使用量，Antigravity 同时支持**延迟**（lazy）和**提前**（eager）工具加载。

### 延迟加载（默认）

默认情况下，所有已启用的 MCP 工具均为**延迟加载**：

1.  **磁盘上的 schema 缓存**：当 MCP 服务器连接时，Antigravity 将每个工具的 JSON schema（`name`、`description` 和 `parameters`）写入 `<app-data-dir>/mcp/<serverName>/<toolName>.json`（Antigravity App 和 Antigravity IDE 中为 `~/.gemini/antigravity/mcp/<serverName>/`，Antigravity CLI 中为 `~/.gemini/antigravity-cli/mcp/<serverName>/`），如果服务器在初始化期间提供说明，还会写入可选的 `instructions.md` 文件。
2.  **紧凑的系统提示词**：Antigravity 在智能体的系统提示词中包含确切的 `<app-data-dir>/mcp/<serverName>` 目录路径（因此你不需要知道路径，智能体也能工作），并列出每个服务器的工具名称（归在 `Eager` 和 `Lazy` 下），而不是完整声明。
3.  **按需调用**：当智能体需要延迟加载的工具时，它会读取 `<app-data-dir>/mcp/<serverName>/<toolName>.json` 来检查工具参数，然后通过内置的 `call_mcp_tool` 工具调用该工具（传递 `ServerName`、`ToolName` 和 `Arguments`）。

### 提前加载

当已启用的工具配置了 `"eager": true` 时，Antigravity 会预先在模型的本地工具声明中将其完整描述和参数 schema 注册为 `mcp_<serverName>_<toolName>`（列在系统提示词的 `Eager` 下）。

*   **直接调用**：智能体在单轮中直接调用 `mcp_<serverName>_<toolName>`，无需从磁盘读取 schema 文件或调用 `call_mcp_tool`。
*   **更高的 token 占用**：由于工具的完整 schema 每轮都会发送给模型，提前加载应保留给频繁使用的核心工具，因为省去额外的一次文件读取步骤比每轮的 token 成本更划算。

注意

如果 Antigravity 在初始化期间无法将服务器的工具 schema 文件写入磁盘，它会自动回退为提前加载该服务器的所有已启用工具。

### 配置提前加载的工具

要从 MCP 服务器提前加载特定工具，请在 `mcp_config.json` 中该服务器的条目里添加一个 `tools` 映射，并为每个想要预注册的工具设置 `"eager": true`：

```json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "env": {
        "SQLITE_DB_PATH": "/var/data/app.db"
      },
      "tools": {
        "read_query": {
          "eager": true
        },
        "list_tables": {
          "eager": true
        }
      }
    }
  }
}
```

服务器上任何未以 `"eager": true` 列出的已启用工具仍默认延迟加载。提前加载与延迟加载是在应用 `enabledTools` 和 `disabledTools` 之后评估的，因此 `"eager": true` 只影响已启用的工具；标记为 `"eager": true` 但也在 `disabledTools` 中的工具，或不在非空 `enabledTools` 列表中的工具，仍然保持隐藏。

### 动态工具更新

Antigravity 监听来自已连接服务器的 MCP `notifications/tools/list_changed` 事件。当服务器在运行时添加、移除或更新其工具并发出 `notifications/tools/list_changed` 时，Antigravity 会自动重新获取 `tools/list`，验证更新后的 schema，并刷新智能体可用的工具，而无需你重启服务器。

## MCP 身份验证

已连接的 MCP 服务器可以使用内置 Google 凭据、自动 OAuth 流程或自定义 HTTP 请求头，安全地向外部服务进行身份验证。

### Google 凭据

将 `authProviderType` 设置为 `"google_credentials"` 以使用 Google Application Default Credentials（ADC）：

```json
{
  "mcpServers": {
    "my-gcp-service": {
      "serverUrl": "https://example.googleapis.com/mcp/",
      "authProviderType": "google_credentials"
    }
  }
}
```

这要求在本地配置 Application Default Credentials。要进行设置，请运行：

```bash
gcloud auth application-default login
```

如果你之前已登录，请运行以下命令确保已设置配额项目：

```bash
gcloud auth application-default set-quota-project {QUOTA_PROJECT}
```

为了保护你的凭据，Antigravity 仅在 `serverUrl` 指向受信任的 Google 域（例如 `*.googleapis.com` 或 `*.google.com`）、`localhost` 或本地 `unix://` 套接字时，才会附加 Google Application Default Credentials。

### OAuth

对于支持 [Client ID Metadata Documents（CIMD）](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document)或 [Dynamic Client Registration（DCR）](https://datatracker.ietf.org/doc/html/rfc7591)的远程 MCP 服务器，Antigravity 会自动处理带 Proof Key for Code Exchange（PKCE）的 OAuth 2.0。对于这些服务器，无需额外的客户端配置：

```json
{
  "mcpServers": {
    "oauth-server": {
      "serverUrl": "https://api.example.com/mcp/"
    }
  }
}
```

连接到受 OAuth 保护的 MCP 服务器时，Antigravity 会发现服务器的 Protected Resource Metadata（`/.well-known/oauth-protected-resource`，其 `resource` 值必须与 MCP 服务器 URL 匹配）以及 `authorization_servers` 中的第一个条目（`/.well-known/oauth-authorization-server` 或 `/.well-known/openid-configuration`），然后按以下顺序解析客户端凭据：

1.  **手动或预注册的客户端凭据**：如果在 `mcp_config.json` 中指定了 `oauth.clientId`（以及可选的 `oauth.clientSecret`），则使用它们；或者使用为内置集成或 Marketplace 集成配置的预注册 OAuth 客户端。
2.  **Client ID Metadata Document（CIMD）** _（仅本地界面）_：如果授权服务器元数据包含 `"client_id_metadata_document_supported": true`，则使用 Antigravity 托管的元数据 URL 作为 `client_id`（在 Antigravity App、Antigravity CLI 和 Antigravity IDE 2.6.0 或更高版本中受支持；[Remote Agents](https://antigravity.google/docs/remote-agents) 不使用）。
3.  **Dynamic Client Registration（DCR）**：如果授权服务器元数据包含 `registration_endpoint`，则通过 [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591) 动态注册客户端。

#### 重定向 URI 与 Dynamic Client Registration

Antigravity 在本地界面与 [Remote Agents](https://antigravity.google/docs/remote-agents) 上使用不同的 OAuth 重定向 URI 和 DCR 客户端名称：

| Antigravity 界面 | OAuth 重定向 URI | DCR `client_name` | 支持的客户端注册方式 |
| --- | --- | --- | --- |
| **Antigravity App、CLI 和 IDE**（本地） | `https://antigravity.google/oauth-callback` | `Google Antigravity` | 手动 `oauth` 凭据、CIMD 或 DCR |
| **[Remote Agents](https://antigravity.google/docs/remote-agents)**（`antigravity.google.com`） | `https://antigravity.google.com/oauth/callback` | `Google Antigravity Remote` | 预注册 OAuth 客户端或 DCR |

根据你的 OAuth 授权服务器处理客户端注册和重定向 URI 的方式对其进行配置：

*   **开放 Dynamic Client Registration（RFC 7591）**：如果你的授权服务器公开 `registration_endpoint` 并接受任意 `https://` 重定向 URI，则无需手动添加允许列表条目或预注册客户端。Antigravity 会动态注册自己的客户端（本地为 `Google Antigravity`，Remote Agents 上为 `Google Antigravity Remote`），并自动发送匹配的回调 URI。
*   **带重定向 URI 允许列表的 Dynamic Client Registration**：如果你的授权服务器在注册期间限制 `redirect_uris`，请将 `https://antigravity.google/oauth-callback`（本地界面）和 `https://antigravity.google.com/oauth/callback`（Remote Agents）**两者**都加入允许列表，以便在所有界面上都能成功登录。
*   **不支持 Dynamic Client Registration**：在你的 OAuth 客户端上注册**两个**重定向 URI（`https://antigravity.google/oauth-callback` 和 `https://antigravity.google.com/oauth/callback`）。在本地界面上，你还可以选择支持 [CIMD](#client-id-metadata-document-cimd) 或在 `mcp_config.json` 中提供手动 `oauth` 凭据。由于 Remote Agents 不使用 CIMD，不支持 DCR 的服务器需要为 Remote Agents 使用预注册 OAuth 客户端（对于已发布的 Marketplace 插件，参见 [本地界面和 Remote Agents 的 OAuth](https://antigravity.google/docs/build-plugins#oauth-for-local-surfaces-and-remote-agents)）。

#### Client ID Metadata Document（CIMD）

Antigravity 在以下 URL 发布其面向本地界面（Antigravity App、Antigravity CLI 和 Antigravity IDE 2.6.0 或更高版本）的 OAuth Client ID Metadata Document（Remote Agents 使用 Dynamic Client Registration 或预注册 OAuth 客户端，而非 CIMD）：

```text
https://antigravity.google/oauth/client-metadata.json
```

MCP 服务器和 OAuth 授权服务器可以使用 CIMD 对本地 Antigravity 客户端进行身份验证，而无需动态客户端注册或手动为每个用户设置 `clientId`：

1.  在授权服务器元数据（`/.well-known/oauth-authorization-server` 或 `/.well-known/openid-configuration`）中声明 `"client_id_metadata_document_supported": true`、`"code_challenge_methods_supported": ["S256"]`（要求 PKCE）以及非空的 `issuer`。
2.  发起 OAuth 流程时，Antigravity 会在授权和令牌请求中发送 `client_id=https://antigravity.google/oauth/client-metadata.json`、`redirect_uri=https://antigravity.google/oauth-callback`、一个 `S256` PKCE challenge 以及 RFC 8707 的 `resource` 参数。
3.  你的授权服务器可以动态从 `https://antigravity.google/oauth/client-metadata.json` 获取并验证 JSON 文档，也可以预先将 URL 列入允许列表，作为公共客户端 ID，并将 `https://antigravity.google/oauth-callback` 作为重定向 URI。

作为参考，`https://antigravity.google/oauth/client-metadata.json` 提供以下元数据：

```json
{
  "client_id": "https://antigravity.google/oauth/client-metadata.json",
  "client_name": "Google Antigravity",
  "client_uri": "https://antigravity.google",
  "logo_uri": "https://antigravity.google/assets/image/brand/antigravity-icon__full-color.png",
  "redirect_uris": [
    "https://antigravity.google/oauth-callback"
  ],
  "grant_types": [
    "authorization_code",
    "refresh_token"
  ],
  "response_types": [
    "code"
  ],
  "token_endpoint_auth_method": "none"
}
```

#### 手动客户端凭据

如果服务器既不支持 CIMD 也不支持动态客户端注册，你可以手动提供客户端凭据：

```json
{
  "mcpServers": {
    "oauth-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "oauth": {
        "clientId": "your-client-id",
        "clientSecret": "your-client-secret"
      }
    }
  }
}
```

如果你手动提供客户端凭据或注册预注册 OAuth 客户端，请确保在 OAuth 提供程序中注册匹配的重定向 URI（如果你的 MCP 服务器也与 [Remote Agents](https://antigravity.google/docs/remote-agents) 一起使用，请注册两者）：

```text
# Antigravity App, Antigravity CLI, and Antigravity IDE
https://antigravity.google/oauth-callback

# Antigravity Remote Agents (antigravity.google.com)
https://antigravity.google.com/oauth/callback
```

#### 对服务器进行身份验证

要连接到启用了 OAuth 的服务器：

1.  在 Antigravity App 中，点击侧边栏中的 **自定义**，然后点击 **已安装**。
    
2.  在 **MCP 服务器**下，点击服务器旁边的 **身份验证**。
    
    ![自定义页面的 MCP 服务器部分，显示 bookmarks-docs 服务器、红色状态点、身份验证按钮和未授权错误](images/img-01-02db92.png)
    
3.  在浏览器中完成身份验证并复制授权码。
    
    ![复制授权码](images/img-02-7489ae.png)
    
4.  将代码粘贴到 **输入授权码**（Enter authorization code）字段中，然后点击 **提交**（Submit）。
    
    ![MCP 服务器部分中的 bookmarks-docs 服务器，显示输入授权码字段以及提交和取消按钮](images/img-03-822509.png)
    

身份验证后，服务器会自动重新连接。在 **Antigravity CLI** 中，运行 `/mcp`，选择标记为 `[Auth Needed]` 的服务器，按 Enter，然后选择 **身份验证**以启动浏览器流程，并将授权码直接粘贴到终端中。

![MCP 服务器部分中的 bookmarks-docs 服务器，显示绿色状态点、退出登录按钮和已启用的 2 个工具](images/img-04-e722fa.png)

访问令牌存储在 `~/.gemini/antigravity/mcp_oauth_tokens.json` 中。过期的令牌会自动刷新，无效的令牌会被移除。

### 自定义请求头

对于需要自定义 HTTP 请求头（例如 API 密钥或 bearer 令牌）的远程服务器，将它们添加到 `headers` 对象中。例如：

```json
{
  "mcpServers": {
    "my-remote-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

## MCP 权限与访问控制

对 Model Context Protocol 工具和资源的访问由 Antigravity 的[权限系统](https://antigravity.google/docs/permissions)管理。默认情况下，未配置的 MCP 工具以**询问**（Ask）模式运行，执行前需要你的批准。你可以在策略配置中允许特定工具或整个服务器：

*   **`mcp(server/tool)`**：匹配特定服务器上的特定工具。
*   **`mcp(server/*)`**：匹配指定服务器上的所有工具。
*   **`mcp(*)`**：全局通配符，匹配所有已连接服务器上的任意 MCP 工具。

## 受支持的 MCP 服务器

在 [Antigravity Marketplace](https://antigravity.google/docs/marketplace/#browse-marketplace-plugins) 或 Antigravity IDE 的内置 MCP 商店中，浏览并安装涵盖数据库、开发者工具、CI/CD、设计、安全、云和生产力服务的预配置 MCP 集成：

[在 Antigravity 中打开 Marketplace](antigravity://customizations/marketplaces "Open Customizations > Marketplace in the Antigravity App")[浏览所有 Marketplace 插件](https://antigravity.google/docs/marketplace/#browse-marketplace-plugins)

### 示例：搜索 Google 开发者文档

[Google Developer Knowledge MCP server](https://developers.google.com/knowledge/mcp) 让 Antigravity 能够搜索和阅读官方、最新的 Google 开发者文档，包括 Android、Firebase、Google Cloud、Google Maps Platform 以及本站点上的 Antigravity 文档，这样智能体在编写代码之前可以检查当前 API，而不是仅依赖其训练数据。它公开三个工具：`search_documents`、`get_documents` 和 `answer_query`。

直接在 Antigravity App 中打开 **Google Developer Knowledge** 插件，按照[按界面入门](#getting-started-by-surface)中的说明从 MCP 商店安装它，或运行下面的 CLI 安装命令。它使用你的 Google 凭据连接，因此不需要 API 密钥。对于共享工作区配置，请遵循 Developer Knowledge 文档中的 [Antigravity 步骤](https://developers.google.com/knowledge/mcp?tab=google-antigravity#configure-ide)。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-developer-knowledge "Open Google Developer Knowledge in the Antigravity App")

连接后，你可以让智能体基于文档开展工作。例如：

```prompt
Look up the current Antigravity hooks documentation and add a PreToolUse hook that blocks shell commands which modify files outside this workspace.
```

提示

将此服务器与 [`retrieving-developer-knowledge`](https://developers.google.com/knowledge/mcp#agent-skill) 智能体技能配合使用，该技能会告诉智能体选择哪个工具，以及如果 MCP 服务器不可用，如何回退到 [Developer Knowledge API](https://developers.google.com/knowledge/api)。

## 后续步骤

*   [AI 智能体如何工作](https://antigravity.google/docs/learn/how-agents-work)：了解 MCP 工具调用如何与内置工具和 swarms 一起融入智能体循环。
*   [MCP Apps](https://antigravity.google/docs/mcp-apps)：在 Antigravity App 中为 MCP 工具附加交互式 HTML 视图。
*   [使用 Google 构建](https://antigravity.google/docs/build-with-google)：启用精选的 Google 生态系统捆绑包，其中结合了技能和 MCP 服务器。
