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
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制]
products: [pi]
updatedAt: "提交 9171697c0d（2026-12-01）"
dateNote: "仓库文档不标发布日期，date 取收集时（2026-12-01）该文件最后一次提交的日期。2026-12-02 发现原文更新（提交 9171697c0d）：新增 mcp.json 的 JSON schema 说明，HTTP 服务器新增 `auth` 字段（用 Pi 提供方的凭据代替 OAuth）及对应小节；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/mcp.md；文档站 docs.pi.dev/latest/mcp 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：Pi 内置 MCP 支持，可通过 stdio 或可流式 HTTP（streamable HTTP）连接 MCP 服务器；用 `pi mcp add`/`list`/`login` 等命令配置，用户级配置在 `~/.pi/agent/mcp.json`，项目级在 `.pi/mcp.json`（项目信任后才读取），旧的 SSE 传输不支持。工具被注册为 `mcp__<server>__<tool>`，每个服务器的 `exposure` 有 `codemode`（默认）、`deferred`、`direct`、`hidden` 四种，可用 `toolExposure` 按工具覆盖；超过 20 KB 的文本结果会被截去中段。文档还涵盖 OAuth 登录（令牌存于 `~/.pi/agent/mcp-auth.json`，支持 Client ID Metadata Document 或动态注册；也可用 `auth` 字段改用 Pi 提供方的凭据作 bearer 令牌）、`2026-07-28` 无状态 MCP 修订的兼容、从 Claude Desktop/Claude Code/Cursor/VS Code/Codex/OpenCode 迁移配置、资源工具（`list_mcp_resources` 等）、权限（所有 MCP 调用经过 Pi 的工具管线，可用工具注解决定是否确认）以及扩展和 SDK 的用法。

**保留理由**：记录 Pi 如何在原先立场之外引入 MCP，并以 codemode 为默认暴露方式的具体设计，是 MCP 集成行为的一手细节。

---

MCP 服务器

Pi 通过 stdio 或可流式 HTTP（streamable HTTP）连接[模型上下文协议（Model Context Protocol）](https://modelcontextprotocol.io)服务器，并把它们的工具和资源提供给模型。

## 快速设置

添加一个本地 stdio 服务器，检查连接，然后启动 Pi：

```bash
pi mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .
pi mcp list
pi
```

对于远程服务器：

```bash
pi mcp add docs --url https://example.com/mcp --bearer-token-env-var DOCS_TOKEN
pi mcp list
```

这些命令默认添加用户级服务器。加上 `--local` 或 `-l` 则改为写入项目配置：

```bash
pi mcp add -l tools --env API_KEY='${TOOLS_KEY}' -- uvx tools-mcp
```

在交互式会话中使用 `/mcp` 来检查连接、登录、重连、更改暴露方式，或启用和禁用服务器。在会话之外添加、移除或更改服务器后，运行 `/reload`。

## 配置服务器

Pi 从 `~/.pi/agent/mcp.json` 读取用户级服务器，从 `.pi/mcp.json` 读取项目服务器。只有在授予[项目信任](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md#understand-project-trust)之后，才会读取项目配置。项目条目会替换同名的用户级条目。

没有 `command`、`url` 或 `type` 的项目条目只覆盖同名用户级服务器的 `enabled`、`exposure` 和 `toolExposure`，并保留其余内容，包括 `env`、`headers` 和 `auth`。例如，下面这项在一个项目中关闭某个用户级服务器：

```json
{
  "mcpServers": {
    "internal-tools": { "enabled": false }
  }
}
```

格式与其他 MCP 客户端一致：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
    },
    "docs": {
      "url": "https://example.com/mcp",
      "headers": { "Authorization": "Bearer ${DOCS_TOKEN}" },
      "description": "Search and read the product documentation"
    }
  }
}
```

在 `mcp.json` 中加入 `"$schema": "https://pi.dev/schemas/mcp.schema.json"`，以获得编辑器校验和补全。Pi 在加载时保留未知字段，因此拼错的字段名会静默地改变行为；schema 会在编辑器中标记出来。

Stdio 服务器使用 `command`、`args`、`env` 和 `cwd`。相对的 `cwd` 值相对于会话目录解析。`command`、某个参数或 `cwd` 开头的 `~/` 表示主目录。

HTTP 服务器使用 `url`、`headers`、`oauth`（见[使用 OAuth 认证](#authenticate-with-oauth)）和 `auth`（见[发送提供方令牌代替 OAuth](#send-a-provider-token-instead-of-oauth)）。不支持旧的 SSE 传输。

两种服务器类型都支持：

- `timeout`：每次请求的超时时间，单位为秒（默认 60）。进度通知会重置它。
- `protocol`：设为 `"2026-07-28"` 时只使用无状态 MCP 修订版（见[协议版本](#protocol-versions)）。默认：`"auto"`。
- `enabled: false`：保留条目但不连接到它。
- `exposure` 和 `toolExposure`：控制工具如何到达模型（见[控制工具暴露](#control-tool-exposure)）。
- `description`：用一句话说明该服务器提供什么。它会在系统提示中列出该服务器（见[控制工具暴露](#control-tool-exposure)），tool search 按它给服务器的工具排序，codemode 的 `describeNamespace()` 会返回它。没有它时，服务器连接后使用服务器指令的第一行。

把个人服务器和带凭据的服务器放在用户级文件中。项目文件只用于项目所需的服务器，并且只在受信任的项目中使用。

### 配置规则

- 服务器名称只能包含字母、数字、`_` 和 `-`。工具命名为 `mcp__<server>__<tool>`，其中除字母、数字和 `_` 之外的每个字符都替换为 `_`；如果某个服务器的工具名在这样替换后发生冲突，它们都会加上哈希后缀。只有 `-` 和 `_` 不同的服务器名称视为同一个服务器：第二个会被拒绝，`mcp.json` 中的服务器会覆盖已注册的服务器。
- `type` 是可选的。有 `command` 就选择 stdio，有 `url` 就选择可流式 HTTP。存在时，`type` 必须是 `stdio`、`http` 或 `streamable-http`。
- `sse` 会被拒绝。文档中给出 SSE 端点的服务器通常也提供可流式 HTTP，通常位于 `/mcp` 而不是 `/sse`。
- `command` 是一个可执行文件，`args` 包含它的参数。它不是 shell 命令字符串。
- `env` 和 `headers` 的值可以使用环境变量，例如 `${GITHUB_TOKEN}`。它们也可以用 `!command` 运行命令，但该命令必须构成整个值，例如 `"Authorization": "!echo Bearer $(gh auth token)"`。
- 无效条目会被报告并跳过，且不会阻止其他服务器连接。

`pi mcp add` 和 `pi mcp remove` 覆盖了从 shell 进行的常见修改。它们的选项见 [MCP 命令](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md#mcp-commands)。

### 查看或修改服务器

`/mcp` 列出已配置的服务器及其状态、工具数量、暴露方式和配置来源。需要注意的服务器会排在最前面。选择一个服务器可以查看它的工具和连接详情、重连、登录或登出、更改暴露方式，或启用和禁用它。

暴露方式和启用状态的更改会保存到定义该服务器的文件中，且不会替换无关内容。在受信任的项目中，「Enable in this project」和「Disable in this project」会为用户级服务器添加项目覆盖；之后对该服务器的更改会保存到这个覆盖中。被禁用的服务器仍会列出。在交互式 TUI 之外，`/mcp` 打印服务器状态；`/mcp login <server>`、`/mcp logout <server>` 和 `/mcp reconnect <server>` 直接执行相应操作。

Shell 命令无需会话即可工作：`pi mcp add`、`pi mcp remove`、`pi mcp list`、`pi mcp login` 和 `pi mcp logout`。Shell 命令不加载扩展。

### 诊断连接问题

运行 `pi mcp list` 可以连接到每个已启用的服务器，并打印其状态、工具和错误。当某个条目无效或某个已启用的服务器未连接时，它以状态 1 退出。`/mcp` 显示完整的连接错误，以及失败的 stdio 服务器 stderr 的末尾内容。

Pi 在启动后报告一次配置错误、连接失败和需要登录的情况。服务器日志通知会以 `<time> [<server>] <level> <logger>: <message>` 的形式追加到 `~/.pi/agent/mcp.log`。文件超过 5 MB 后会移到 `mcp.log.1`。

会话启动时，Pi 在后台连接每个已启用的服务器。服务器的工具会在它连接后出现；`codemode` 描述不会列出它们，因此服务器连接时该描述不会变化。第一条提示最多等待 10 秒，且只等待带有 `direct` 工具的服务器，这些工具必须在其请求中声明。其他服务器在需要时才会等待：codemode 脚本会等待它点名的服务器（`mcp__<server>`），当它调用 `searchTools()` 或读取 `ALL_TOOLS` 时，则等待所有服务器；`tool_search` 和资源工具也会等待所有服务器。HTTP 网络错误和临时状态码（408、429 和 5xx）会重试两次。断开的连接会显示为已断开，并在下一次调用时重连。当服务器宣布工具列表发生变化时，新工具会被加入，被撤下的工具会变为不可达。

停止 stdio 服务器时，会关闭其 stdin，发送 SIGTERM，然后向其进程组发送 SIGKILL。这也会停止通过 `npx` 或 `uvx` 等包装器启动的服务器。

### 协议版本

MCP `2026-07-28` 是一个无状态修订版，没有早期修订版的 `initialize` 握手。Pi 对每个连接都以 `initialize` 开始，因为早期修订版的服务器期望如此，所以它们照旧工作。同时支持两个修订版的服务器会响应它并使用较早的修订版：较旧的服务器遇到任何不认识的请求都会出错（mcp 1.9.4 之前的 Python 服务器会停止应答），因此 pi 不会询问它们是否也支持 `2026-07-28`。

拒绝 `initialize` 的服务器会用 `server/discover` 询问，并以 `2026-07-28` 与之通信。如果 stdio 服务器在拒绝 `initialize` 后退出，或在那个进程上拒绝 `server/discover`，则用 `2026-07-28` 再启动它一次。

设置 `"protocol": "2026-07-28"` 可以对同时支持两个修订版的服务器使用无状态修订版。

对于 `2026-07-28` 服务器，pi 会应答它们对工作区根目录的请求，并让请求其他输入（elicitation 或 sampling）的工具调用失败，因为 pi 不支持这些。Pi 会在 `subscriptions/listen` 流上跟踪它们的工具列表变化，并在流结束时重新打开它。

## 从其他客户端迁移配置

把转换后的条目移到 `mcp.json` 的 `mcpServers` 下，然后运行 `pi mcp list` 验证。

| 客户端 | 转换方式 |
|---|---|
| Claude Desktop、Claude Code 或 Cursor | 复制现有的 `mcpServers` 条目。 |
| VS Code | 从顶层 `servers` 对象中取出条目，并把 `${input:...}` 提示替换为 `${NAME}` 环境变量。 |
| Codex | 把 `[mcp_servers.<name>]` 中的 `command`、`args`、`env`、`url` 等 TOML 字段转换为 JSON。 |
| OpenCode | 把 `"type": "local"` 转换为 stdio 条目，把它的 `command` 数组拆分为 `command` 和 `args`，把 `environment` 重命名为 `env`，并把 `{env:NAME}` 替换为 `${NAME}`。把 `"type": "remote"` 转换为 URL 条目。 |

## 使用 OAuth 认证

使用 OAuth 的远程服务器（例如 Sentry）无需在 `mcp.json` 中提供凭据：

```json
{
  "mcpServers": {
    "sentry": { "url": "https://mcp.sentry.dev/mcp" }
  }
}
```

当服务器拒绝未认证的连接时，`/mcp` 会显示它需要登录。选择「Sign in」，运行 `/mcp login sentry`，或运行 `pi mcp login sentry`。Pi 打开授权页面并等待批准。如果浏览器运行在另一台机器上（例如通过 SSH），把其重定向后的 URL 粘贴到登录界面。运行中的会话会在下一回合使用新凭据。

Pi 通过其 Client ID Metadata Document 或注册客户端来向授权服务器表明身份，把令牌存储在 `~/.pi/agent/mcp-auth.json` 中，并在访问令牌过期或服务器拒绝时刷新它们。如果服务器之后请求额外的 scope，Pi 会再次要求登录。登出会删除已存储的凭据。

凭据属于服务器名称和 URL。同一 URL 下使用不同名称的服务器（例如每个账户一个）分别登录；不同 `mcp.json` 文件中名称和 URL 相同的服务器共享一次登录。

OAuth 适用于既未配置 `Authorization` 头也未配置 `auth` 的 HTTP 服务器。对于不支持动态客户端注册的服务器，配置一个已注册客户端：

```json
{
  "mcpServers": {
    "example": {
      "url": "https://mcp.example.com/mcp",
      "oauth": { "clientId": "my-client", "clientSecret": "${EXAMPLE_SECRET}", "callbackPort": 8765 }
    }
  }
}
```

重定向 URI 必须与注册的 URI 匹配。`callbackPort` 使用 `http://127.0.0.1:<port>/callback`。要使用另一个 URI，请设置 `callbackUrl`；它必须使用 HTTP，主机为 `localhost`、`127.0.0.1` 或 `[::1]`。Pi 会完全按原样发送它。当 `callbackUrl` 省略端口时，Pi 使用 `callbackPort` 或一个空闲端口，并将其加入 URI，这是 RFC 8252 对回环重定向所允许的。`clientSecret` 是可选的，可以使用环境变量或命令。

对于不公布所需 scope 的服务器，把 `scope` 设置为以空格分隔的列表。否则，Pi 请求公布的 scope。之后的 scope 请求会添加到配置的值上。

Pi 以 `pi` 注册。有些服务器只接受已知客户端的注册。设置 `clientName` 可发送另一个名称：

```json
{
  "mcpServers": {
    "figma": { "url": "https://mcp.figma.com/mcp", "oauth": { "clientName": "Claude Code" } }
  }
}
```

该名称只在 Pi 注册客户端时发送。要以新名称重新注册，请先登出。

没有 `clientId` 时，如果授权服务器声明支持文档和公共客户端，Pi 会用在 pi.dev 上的 Client ID Metadata Document 表明身份。否则它会动态注册客户端。之前注册的客户端在其重定向 URI 匹配期间会继续使用，直到你登出。使用文档时，客户端 ID 是 `https://pi.dev/oauth/client.json`，重定向 URI 是 `http://127.0.0.1:<port>/callback`。如果授权服务器不在授权响应中发送 `iss` 参数（RFC 9207），Pi 会改用特定于该 MCP 服务器的文档和重定向路径：`https://pi.dev/oauth/<id>/client.json`，搭配 `http://127.0.0.1:<port>/callback/<id>`。

当设置了 `clientName`，或 `callbackUrl` 在 `localhost` 或 `127.0.0.1` 上不是 `/callback` 时，Pi 会注册而不是使用文档。设置 `clientRegistration` 选择方式：`auto`（默认）按上述规则，`dcr` 总是注册，`cimd` 总是使用文档。使用 `cimd` 时，如果授权服务器不支持公共客户端文档，登录会失败。当授权页面报告客户端无效时，使用 `dcr`：

```json
{
  "mcpServers": {
    "example": { "url": "https://mcp.example.com/mcp", "oauth": { "clientRegistration": "dcr" } }
  }
}
```

`pi mcp add --oauth-client-registration <mode>` 在添加服务器时设置它。`cimd` 不能与 `clientId` 或 `clientName` 组合使用，并且 `callbackUrl` 必须使用 `localhost` 或 `127.0.0.1`，路径为 `/callback`。

Pi 通过服务器的受保护资源元数据（RFC 9728）找到授权服务器，并检查授权服务器的元数据是否指明了预期的签发者（RFC 8414）。有些服务器公布的授权服务器有误，或根本没有公布，因此登录会打开一个不存在的页面。把 `authServerMetadataUrl` 设置为正确授权服务器的元数据文档：

```json
{
  "mcpServers": {
    "example": {
      "url": "https://mcp.example.com/mcp",
      "oauth": { "authServerMetadataUrl": "https://example.okta.com/.well-known/openid-configuration" }
    }
  }
}
```

Pi 使用该文档而不是发现机制，并按其配置信任它，因此只应指向你信任的文档。该 URL 必须使用 HTTPS，`localhost`、`127.0.0.1` 或 `[::1]` 上除外。

### 发送提供方令牌代替 OAuth

对于接受 Pi [提供方](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/providers.md)凭据的服务器——即你通过 `/login` 登录或为其配置密钥的提供方——设置 `auth`，而不是配置 OAuth：

```json
{
  "mcpServers": {
    "internal": { "url": "https://mcp.example.com/mcp", "auth": { "provider": "mycompany" } }
  }
}
```

Pi 会把提供方当前的凭据作为 bearer `Authorization` 头发送，并在每次 MCP 调用时重新查找，因此刷新后的凭据无需重连即可生效。当服务器返回 401 时，Pi 报告需要 `/login <provider>`。凭据会发往 `url`：因此 `auth` 只允许在用户级 `mcp.json` 中使用，这样项目配置就无法把已存储的凭据引向它选定的 URL；并且 `url` 必须使用 HTTPS，`localhost`、`127.0.0.1` 或 `[::1]` 上除外。

## 控制工具暴露

每个服务器工具都注册为 `mcp__<server>__<tool>`。服务器的 `exposure` 决定模型如何访问它：

| 暴露方式 | 行为 | 典型用途 |
|---|---|---|
| `codemode`（默认） | 可从 [`codemode`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md#tools) 脚本调用，但既不向模型声明，也不在 codemode 描述中列出。脚本通过 `searchTools()`、`describeTool()` 或 `ALL_TOOLS` 找到工具。 | 通用 MCP 服务器，尤其是希望脚本组合或过滤调用时。 |
| `deferred` | 在 [`tool_search`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md#tools) 为下一次模型调用加载匹配项之前不声明。 | 大型服务器，其工具应在发现后直接调用。 |
| `direct` | 像内置工具一样向模型声明，也可从 codemode 调用。 | 小型、频繁使用的工具集。 |
| `hidden` | 已注册但不可达。 | 应保持不可用的服务器或工具。 |

`codemode-deferred` 可作为 `codemode` 的别名接受。

带有 `codemode` 或 `deferred` 工具的服务器会列在系统提示的 `mcp_servers` 区域中，并附上工具如何到达模型，以及来自配置的 `description` 的一行内容；连接后则来自服务器指令。Pi 在提示开始时更新该区域，并在等待带有 `direct` 工具的服务器之后进行。当该区域发生变化时——例如因为某个服务器已连接且其摘要可用——Pi 会把新区域追加到对话中，而不是更改工具声明，这样更早的消息保持缓存。`describeNamespace()` 和 `searchTools()` 的 `namespace` 选项接受 `mcp__dev-radius`、`mcp__dev_radius`、`dev-radius` 或 `dev_radius`。

当带有 `codemode` 暴露方式的服务器连接时，Pi 会激活 `codemode`。对于带有 `deferred` 暴露方式的服务器，它会激活 `tool_search`。要让模型无需搜索就能看到某个工具，请通过 `toolExposure` 给它 `direct` 暴露方式。

`toolExposure` 为单个工具覆盖服务器暴露方式。键是精确的服务器工具名，或 `*` 匹配任意字符的模式。精确名称优先于模式；在模式中，第一个匹配项胜出。带有 `hidden` 暴露方式的服务器可以只暴露选定的工具：

```json
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "exposure": "deferred",
      "toolExposure": {
        "search_code": "direct",
        "get_*": "codemode",
        "delete_*": "hidden"
      }
    }
  }
}
```

`pi mcp list` 会标记暴露方式与其服务器不同的工具。`/mcp` 中的 Tools 视图也会显示实际生效的暴露方式。

带有 `codemode` 或 `deferred` 暴露方式的工具可以通过任一间接机制访问：codemode 脚本可以调用它们，`tool_search` 可以加载它们。Codemode 调用不依赖活动的工具集，因此在 `/tree`、resume 和 fork 之后仍然可用。由 `tool_search` 加载的工具会记录在对话记录中，并在该分支上保持声明。

除非 `--tools` 的某个条目以 `mcp__` 开头，否则它不会移除 MCP 工具；`pi --tools read,codemode,'mcp__radius__*'` 只保留 `radius` 的工具。`--exclude-tools` 接受相同的模式，`--no-mcp` 在一次运行中禁用 MCP（见 [工具](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md#mcp-tools)）。

要在没有 MCP 服务器的情况下保持 `codemode` 处于活动状态，把 `"defaultTools": ["+codemode"]` 加入[设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md#tools)。要阻止自动激活 codemode，在 `mcpServers` 旁边设置 `"autoEnableCodemode": false`。项目值覆盖用户级值。当 `codemode` 和 `tool_search` 都未激活、且非 direct 工具无法调用时，Pi 会警告一次。

超过 20 KB 的文本结果到达模型时，其中间部分会围绕 `…N chars truncated…` 标记被移除。完整文本会保存到结果中指定的临时文件。Codemode 脚本会收到完整结果，并可以在把输出返回给模型之前缩减它。

Codemode 脚本会收到完整的 MCP `CallToolResult`，包括 `content`、`structuredContent` 和 `isError`。带 `isError` 的结果在脚本内部会正常解析，但对于直接调用会报告为错误。`image(result.content[0])` 会转发一个图像块。服务器指令不属于任何工具描述；脚本用 `describeNamespace("mcp__<server>")` 读取它们，该函数还会返回服务器的工具名称。

## 使用资源

当已连接的服务器提供[资源](https://modelcontextprotocol.io/specification/2025-11-25/server/resources)时，Pi 会添加 Codex 和 OpenCode 使用的资源工具：

- `list_mcp_resources` 以 JSON 列出资源：`{ server?, resources: [{ server, uri, name, ... }], nextCursor? }`。带 `server` 时，它列出一页；`cursor` 继续下一页。不带 `server` 时，它列出每个服务器的所有资源。
- `list_mcp_resource_templates` 列出服务器未直接列出的资源的 URI 模板。
- `read_mcp_resource` 按 `server` 和 `uri` 读取资源。文本以文本形式到达模型，图像以图像形式到达。其他二进制资源会保存到临时文件，模型收到路径。脚本收到 `{ server, uri, contents }`。

这些工具可以触达每个已启用、未隐藏且有资源的服务器。它们的暴露方式是这些服务器中最宽的暴露方式：`direct`，然后是 `codemode` 或 `deferred`。工具结果中的资源链接会标识 `read_mcp_resource` 和服务器。

MCP Apps 的资源（通过 `ui://` URI 或 `text/html;profile=mcp-app` 标识）会被省略，因为 Pi 不渲染它们。资源图标也会被省略。

读取和列出资源在遇到临时 HTTP 错误（408、429 或 5xx）后会重试一次。工具调用不会重试，因为服务器可能已经执行了它们。

## 权限

每次 MCP 调用都会经过 Pi 的工具管线。因此，扩展的 `tool_call` 和 `tool_result` 处理器（包括权限门）也适用于 MCP 工具。从 codemode 脚本发起的调用会以 `parentToolCallId` 携带 codemode 调用 ID。

`pi.getAllTools()` 会报告每个服务器声明的注解：`readOnlyHint`、`destructiveHint`、`idempotentHint` 和 `openWorldHint`。权限扩展可以使用这些提示来决定哪些调用需要确认（见[工具暴露](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md#tool-exposure)）。资源工具标记为只读。

## 扩展与 SDK

### 从扩展添加服务器

扩展可以用 `pi.registerMcpServer(name, config)` 为当前会话添加服务器，形状与 `mcpServers` 条目相同（见[扩展中的 MCP 服务器](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md#mcp-servers)）。注册的服务器像已配置的服务器一样连接，并在 `/mcp` 中以该扩展作为来源出现。

对启用状态或暴露方式的更改只适用于当前会话。同名的文件配置服务器优先，`/mcp` 会列出被覆盖的注册。`pi mcp` shell 命令不加载扩展，只能看到文件配置的服务器。

### 替换内置 MCP 支持

已安装的扩展如果注册了 `/mcp`（例如 `pi-mcp-adapter`），就会替换会话的内置 MCP 支持。Pi 随后不会读取 `mcp.json`，也不会在会话中连接其服务器，而 `/mcp` 归该扩展所有。移除扩展即可恢复内置行为。要在没有替代品的情况下禁用内置 MCP 支持，请在 `pi config` 的 Built-in 下禁用 `mcp`，或在[设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md#resources)中设置 `"extensions": ["-builtin:mcp"]`。`--no-mcp` 在一次运行中禁用它。

注册了 `codemode` 或 `tool_search` 的扩展同样会替换该名称的内置工具。Pi 会为 MCP 服务器激活替代品，并且只有当它声明 [`reachesTools`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md#tool-exposure) 时，才会等待其调用所需的服务器。Shell 级的 `pi mcp` 命令始终使用内置实现。

### 在 SDK 中使用 MCP

SDK 会话不加载内置扩展。请把 MCP 扩展、用于 `codemode` 服务器的 codemode 扩展，以及用于 `deferred` 服务器的 tool-search 扩展加入资源加载器。参见 [Codemode 与 MCP](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md#codemode-mcp)。
