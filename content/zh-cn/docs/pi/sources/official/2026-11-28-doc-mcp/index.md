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
collectedAt: 2026-12-15
tags: [扩展机制]
products: [pi]
updatedAt: "提交 d3a56cf947（2026-12-11）"
dateNote: "仓库文档不标发布日期，date 取收集时（2026-12-01）该文件最后一次提交的日期。2026-12-02 发现原文更新（提交 9171697c0d）：新增 mcp.json 的 JSON schema 说明，HTTP 服务器新增 `auth` 字段（用 Pi 提供方的凭据代替 OAuth）及对应小节；目录与 date 不改。2026-12-15 发现原文更新（提交 d3a56cf947）：`codemode` 服务器的连接等待改为仅在调用或查询点名该服务器时等待（最多一分钟），`codemode` 激活时已连接或连接中的服务器改列在 `codemode` 区的命名空间，`api()` 成为查找工具的方式且短服务器说明可由 `api(\"<server>\")` 查看，参数名不被提供商接受的 `direct` 工具改由 codemode 调用；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/mcp.md；文档站 docs.pi.dev/latest/mcp 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：Pi 内置 MCP 支持，可通过 stdio 或可流式 HTTP（streamable HTTP）连接 MCP 服务器；用 `pi mcp add`/`list`/`login` 等命令配置，用户级配置在 `~/.pi/agent/mcp.json`，项目级在 `.pi/mcp.json`（项目信任后才读取），旧的 SSE 传输不支持。工具被注册为 `mcp__<server>__<tool>`，每个服务器的 `exposure` 有 `codemode`（默认）、`deferred`、`direct`、`hidden` 四种，可用 `toolExposure` 按工具覆盖；超过 20 KB 的文本结果会被截去中段。文档还涵盖 OAuth 登录（令牌存于 `~/.pi/agent/mcp-auth.json`，支持 Client ID Metadata Document 或动态注册；也可用 `auth` 字段改用 Pi 提供方的凭据作 bearer 令牌）、`2026-07-28` 无状态 MCP 修订的兼容、从 Claude Desktop/Claude Code/Cursor/VS Code/Codex/OpenCode 迁移配置、资源工具（`list_mcp_resources` 等）、权限（所有 MCP 调用经过 Pi 的工具管线，可用工具注解决定是否确认）以及扩展和 SDK 的用法。新版中 `codemode` 暴露方式的工具由脚本通过 `api()` 查找；带 `codemode` 或 `deferred` 工具、尚未注册工具的连接中服务器列为 `codemode` 区的命名空间并显示为 connecting，只有点名该服务器的脚本调用或 `api()` 等查询会等待（最多一分钟），`codemode` 激活时已连接或连接中的服务器也列在该区（`mcp_servers` 保留失败或需登录的服务器），参数名不被提供商接受的 `direct` 工具改由 codemode 调用，短服务器说明可由 `api("<server>")` 查看。

**保留理由**：记录 Pi 如何在原先立场之外引入 MCP，并以 codemode 为默认暴露方式的具体设计，是 MCP 集成行为的一手细节。

---

MCP 服务器

Pi 通过 stdio 或可流式 HTTP（streamable HTTP）连接 [Model Context Protocol](https://modelcontextprotocol.io) 服务器，并使其工具和资源对模型可用。

## 快速设置

添加本地 stdio 服务器，检查连接，然后启动 Pi：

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

这些命令默认添加用户级服务器。添加 `--local` 或 `-l` 来改写项目配置：

```bash
pi mcp add -l tools --env API_KEY='${TOOLS_KEY}' -- uvx tools-mcp
```

在交互式会话内使用 `/mcp` 检查连接、登录、重新连接、更改暴露方式，或启用和禁用服务器。在会话外添加、移除或更改服务器后运行 `/reload`。

## 配置服务器

Pi 从 `~/.pi/agent/mcp.json` 读取用户级服务器，从 `.pi/mcp.json` 读取项目服务器。项目配置只有在[授予项目信任](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md#understand-project-trust)之后才会读取。项目条目会替换同名的用户级条目。

没有 `command`、`url` 或 `type` 的项目条目只覆盖同名用户级服务器的 `enabled`、`exposure` 和 `toolExposure`，并保留其余部分，包括 `env`、`headers` 和 `auth`。例如，这会在一个项目中关闭某个用户级服务器：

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

把 `"$schema": "https://pi.dev/schemas/mcp.schema.json"` 添加到 `mcp.json` 以获得编辑器验证和补全。Pi 在加载时保留未知字段，因此拼错的字段名会静默改变行为；schema 会在编辑器中标记它。

Stdio 服务器使用 `command`、`args`、`env` 和 `cwd`。相对 `cwd` 值相对于会话目录解析。`command`、某个参数或 `cwd` 中开头的 `~/` 表示主目录。

HTTP 服务器使用 `url`、`headers`、`oauth`（见[用 OAuth 认证](#authenticate-with-oauth)）和 `auth`（见[发送提供方令牌而不是 OAuth](#send-a-provider-token-instead-of-oauth)）。不支持旧的 SSE 传输。

两种服务器类型都支持：

- `timeout`：每个请求的超时时间，单位为秒（默认 60）。进度通知会重置它。
- `protocol`：`"2026-07-28"` 表示只使用无状态 MCP 修订版（见[协议版本](#protocol-versions)）。默认：`"auto"`。
- `enabled: false`：保留条目但不连接它。
- `exposure` 和 `toolExposure`：控制工具如何到达模型（见[控制工具暴露方式](#control-tool-exposure)）。
- `description`：服务器提供什么，一句话。它会把服务器列入系统提示（见[控制工具暴露方式](#control-tool-exposure)），工具搜索按它给服务器的工具排序，codemode 的 `describeNamespace()` 也会返回它。没有它时，服务器连接后使用服务器指令的第一行。

把个人服务器和带凭据的服务器放在用户级文件中。项目文件只用于项目需要的服务器，并且只在受信任的项目中使用。

### 配置规则

- 服务器名称只能包含字母、数字、`_` 和 `-`。工具命名为 `mcp__<server>__<tool>`，除字母、数字和 `_` 之外的每个字符都替换为 `_`；名称因此冲突的同一服务器的工具都会得到哈希后缀。仅在 `-` 和 `_` 上不同的服务器名称被视为同一个服务器：第二个会被拒绝，并且 `mcp.json` 服务器覆盖已注册的服务器。
- `type` 是可选的。`command` 选择 stdio，`url` 选择可流式 HTTP。存在时，`type` 必须是 `stdio`、`http` 或 `streamable-http`。
- 拒绝 `sse`。记录 SSE 端点的服务器通常也提供可流式 HTTP，通常在 `/mcp` 而不是 `/sse`。
- `command` 是一个可执行文件，`args` 包含其参数。它不是 shell 命令字符串。
- `env` 和 `headers` 值可以使用环境变量，例如 `${GITHUB_TOKEN}`。它们也可以用 `!command` 运行命令，但命令必须构成整个值，例如 `"Authorization": "!echo Bearer $(gh auth token)"`。
- 无效条目会被报告并跳过，而不会阻止其他服务器连接。

`pi mcp add` 和 `pi mcp remove` 涵盖从 shell 进行的常见更改。选项见 [MCP 命令](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md#mcp-commands)。

### 检查或更改服务器

`/mcp` 列出已配置服务器及其状态、工具数量、暴露方式和配置来源。需要注意的服务器排在最前面。选择一个服务器来检查其工具和连接详情、重新连接、登录或登出、更改暴露方式，或启用和禁用它。

暴露方式和启用状态的更改会保存到定义该服务器的文件中，而不会替换无关内容。在受信任的项目中，「在此项目中启用」和「在此项目中禁用」会为用户级服务器添加项目覆盖；之后对该服务器的更改会保存到覆盖中。已禁用的服务器仍会被列出。在交互式 TUI 之外，`/mcp` 打印服务器状态；`/mcp login <server>`、`/mcp logout <server>` 和 `/mcp reconnect <server>` 直接执行这些操作。

Shell 命令无需会话即可工作：`pi mcp add`、`pi mcp remove`、`pi mcp list`、`pi mcp login` 和 `pi mcp logout`。Shell 命令不加载扩展。

### 诊断连接问题

运行 `pi mcp list` 连接每个已启用的服务器并打印其状态、工具和错误。当某个条目无效或已启用服务器未连接时，它以状态 1 退出。`/mcp` 显示完整连接错误，以及失败的 stdio 服务器的 stderr 尾部。

Pi 在启动后报告一次配置错误、连接失败和需要登录。服务器日志通知追加到 `~/.pi/agent/mcp.log`，格式为 `<time> [<server>] <level> <logger>: <message>`。文件增长超过 5 MB 后移到 `mcp.log.1`。

Pi 在会话启动时在后台连接每个已启用的服务器。服务器连接后其工具出现；`codemode` 工具的说明不会随服务器连接而改变。第一条提示最多等待 10 秒，只等待具有 `direct` 工具的服务器，因为这些工具必须在其请求中声明。其他服务器只在需要时才等待。当一个具有 `codemode` 或 `deferred` 工具的服务器在没有工具注册的情况下连接时（它的第一次连接，以及失败后的重新连接或登录），它在 `codemode` 区中被列为正在连接，脚本调用它的某个工具（`tools.mcp__<server>__<tool>`）会等待它，最多一分钟；`api()` 和其他点名该服务器的查询也是如此。对失败的服务器的调用会说明原因。`tool_search` 和资源工具等待所有服务器。HTTP 网络错误和瞬态状态码（408、429 和 5xx）重试两次。断开的连接显示为已断开，并在下一次调用时重新连接。当服务器宣布工具列表发生变化时，添加新工具，被撤回的工具变得不可达。

停止 stdio 服务器会关闭其 stdin，发送 SIGTERM，然后向其进程组发送 SIGKILL。这也会停止通过 `npx` 或 `uvx` 等包装器启动的服务器。

### 协议版本

MCP `2026-07-28` 是无状态修订版，没有早期修订版的 `initialize` 握手。Pi 按照早期修订版服务器的预期，以 `initialize` 开始每个连接，因此它们像以前一样工作。同时支持两个修订版的服务器会回答它并使用较早的版本：旧服务器会因任何它们不认识的请求而出错（mcp 1.9.4 之前的 Python 服务器停止响应），所以 pi 不会问它们是否也说 `2026-07-28`。

拒绝 `initialize` 的服务器会被用 `server/discover` 询问，并以 `2026-07-28` 对话。拒绝 `initialize` 后退出，或在那个进程上拒绝 `server/discover` 的 stdio 服务器，会用 `2026-07-28` 再启动一次。

设置 `"protocol": "2026-07-28"` 以对同时支持两个版本的服务器使用无状态修订版。

对于 `2026-07-28` 服务器，pi 回答它们对工作区根的请求，并让请求其他输入（elicitation 或 sampling）的工具调用失败，pi 不支持这些。Pi 在 `subscriptions/listen` 流上跟踪它们的工具列表变化，该流结束时会重新打开。

## 从其他客户端迁移配置

把转换后的条目移到 `mcp.json` 中的 `mcpServers` 下，然后运行 `pi mcp list` 验证它。

| 客户端 | 转换 |
|---|---|
| Claude Desktop、Claude Code 或 Cursor | 复制现有的 `mcpServers` 条目。 |
| VS Code | 把条目从顶层的 `servers` 对象移出，并把 `${input:...}` 提示替换为 `${NAME}` 环境变量。 |
| Codex | 把 `[mcp_servers.<name>]` TOML 字段（如 `command`、`args`、`env` 和 `url`）转换为 JSON。 |
| OpenCode | 把 `"type": "local"` 转换为 stdio 条目，把它的 `command` 数组拆分为 `command` 和 `args`，把 `environment` 重命名为 `env`，并把 `{env:NAME}` 替换为 `${NAME}`。把 `"type": "remote"` 转换为 URL 条目。 |

## 用 OAuth 认证

使用 OAuth 的远程服务器（例如 Sentry）不需要在 `mcp.json` 中放置凭据：

```json
{
  "mcpServers": {
    "sentry": { "url": "https://mcp.sentry.dev/mcp" }
  }
}
```

当服务器拒绝未认证的连接时，`/mcp` 会显示它需要登录。选择「登录」，运行 `/mcp login sentry`，或运行 `pi mcp login sentry`。Pi 打开授权页面并等待批准。如果浏览器在另一台机器上运行（例如通过 SSH），把其重定向后的 URL 粘贴到登录界面。正在运行的会话在下一轮使用新凭据。

Pi 用其 Client ID Metadata Document 或通过注册客户端向授权服务器表明身份，将令牌存储在 `~/.pi/agent/mcp-auth.json`，并在访问令牌过期或服务器拒绝它们时刷新它们。如果服务器之后请求额外 scope，Pi 会要求再次登录。登出会删除存储的凭据。

凭据属于服务器名称和 URL。同一 URL 下不同名称的服务器（例如每个账户一个）分别登录；不同 `mcp.json` 文件中相同名称和 URL 的服务器共享一次登录。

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

重定向 URI 必须与注册的 URI 匹配。`callbackPort` 使用 `http://127.0.0.1:<port>/callback`。要使用另一个 URI，设置 `callbackUrl`；它必须在 `localhost`、`127.0.0.1` 或 `[::1]` 上使用 HTTP。Pi 完全按写出的内容发送它。当 `callbackUrl` 省略端口时，Pi 使用 `callbackPort` 或一个空闲端口并将其加到 URI 中，这符合 RFC 8252 对回环重定向的允许。`clientSecret` 是可选的，可以使用环境变量或命令。

对于不公布其所需 scope 的服务器，把 `scope` 设置为以空格分隔的列表。否则，Pi 请求公布的 scope。之后的 scope 请求会添加到已配置的值中。

Pi 注册为 `pi`。有些服务器只接受来自已知客户端的注册。设置 `clientName` 发送另一个名称：

```json
{
  "mcpServers": {
    "figma": { "url": "https://mcp.figma.com/mcp", "oauth": { "clientName": "Claude Code" } }
  }
}
```

名称仅在 Pi 注册客户端时发送。要以新名称重新注册，请先登出。

没有 `clientId` 时，当授权服务器公布支持文档和公共客户端时，Pi 用其在 pi.dev 上的 Client ID Metadata Document 表明身份。否则它动态注册客户端。之前注册的客户端在其重定向 URI 匹配期间继续使用，直到你登出。使用文档时，客户端 ID 为 `https://pi.dev/oauth/client.json`，重定向 URI 为 `http://127.0.0.1:<port>/callback`。如果授权服务器在授权响应中不发送 `iss` 参数（RFC 9207），Pi 改用特定于该 MCP 服务器的文档和重定向路径：`https://pi.dev/oauth/<id>/client.json` 搭配 `http://127.0.0.1:<port>/callback/<id>`。

当设置了 `clientName`，或 `callbackUrl` 不是 `localhost` 或 `127.0.0.1` 上的 `/callback` 时，Pi 会注册而不是使用文档。设置 `clientRegistration` 选择方法：`auto`（默认）按上述，`dcr` 总是注册，或 `cimd` 总是使用文档。使用 `cimd` 时，如果授权服务器不支持公共客户端文档，登录失败。当授权页面报告无效客户端时使用 `dcr`：

```json
{
  "mcpServers": {
    "example": { "url": "https://mcp.example.com/mcp", "oauth": { "clientRegistration": "dcr" } }
  }
}
```

`pi mcp add --oauth-client-registration <mode>` 在添加服务器时设置它。`cimd` 不能与 `clientId` 或 `clientName` 组合使用，并且 `callbackUrl` 必须在 `localhost` 或 `127.0.0.1` 上使用路径 `/callback`。

Pi 通过服务器的受保护资源元数据（RFC 9728）找到授权服务器，并检查授权服务器的元数据是否点名预期的签发者（RFC 8414）。有些服务器公布错误的授权服务器或根本不公布，因此登录会打开一个不存在的页面。把 `authServerMetadataUrl` 设置为正确授权服务器的元数据文档：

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

Pi 使用该文档而不是发现，并信任所配置的内容，因此只指向你信任的文档。URL 必须使用 HTTPS，`localhost`、`127.0.0.1` 或 `[::1]` 除外。

### 发送提供方令牌而不是 OAuth

对于接受 Pi [提供方](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/providers.md)凭据的服务器——你通过 `/login` 登录或配置了密钥的提供方——设置 `auth` 而不是配置 OAuth：

```json
{
  "mcpServers": {
    "internal": { "url": "https://mcp.example.com/mcp", "auth": { "provider": "mycompany" } }
  }
}
```

Pi 把提供方当前凭据作为 bearer `Authorization` 头发送，并为每次 MCP 调用再次查找它，因此刷新后的凭据无需重新连接即可生效。当服务器回答 401 时，Pi 报告需要 `/login <provider>`。凭据会发送到 `url`：因此 `auth` 只允许在用户级 `mcp.json` 中，这样项目配置无法把存储的凭据指向它选择的 URL，并且 `url` 必须使用 HTTPS，`localhost`、`127.0.0.1` 或 `[::1]` 除外。

## 控制工具暴露方式

每个服务器工具注册为 `mcp__<server>__<tool>`。服务器的 `exposure` 决定模型如何到达它：

| 暴露方式 | 行为 | 典型用途 |
|---|---|---|
| `codemode`（默认） | 可从 [`codemode`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md#tools) 脚本调用，但不向模型声明。脚本用 `api()` 查找工具。 | 一般 MCP 服务器，特别是脚本应组合或过滤调用时。 |
| `deferred` | 在 [`tool_search`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md#tools) 为下一次模型调用加载匹配之前不声明。 | 工具应在发现后直接调用的大型服务器。 |
| `direct` | 像内置工具一样向模型声明，也可从 codemode 调用。 | 小型、经常使用的工具集。 |
| `hidden` | 已注册但不可达。 | 应保持不可用的服务器或工具。 |

`codemode-deferred` 被接受为 `codemode` 的别名。

具有 `codemode` 或 `deferred` 工具的服务器列在系统提示的 `mcp_servers` 区中，并说明其工具如何到达，以及来自配置的 `description` 或连接后来自服务器指令的一行摘要。Pi 在提示开始时、等待具有 `direct` 工具的服务器之后更新该区。当它发生变化时（例如因为服务器连接且其摘要变得可用），Pi 会把新追加到对话中，而不是更改工具声明，这样较早的消息保持缓存。当 `codemode` 处于活动状态时，正在连接或已连接的服务器改在 `codemode` 区中列为具有相同摘要的命名空间（见[查找工具](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/codemode.md#find-tools)）；`mcp_servers` 区保留失败或需要登录的服务器。`api()`、`describeNamespace()` 和 `searchTools()` 的 `namespace` 选项接受 `mcp__dev-radius`、`mcp__dev_radius`、`dev-radius` 或 `dev_radius`。

Pi 在具有 `codemode` 暴露方式的服务器连接时激活 `codemode`。它为具有 `deferred` 暴露方式的服务器激活 `tool_search`。要让模型无需搜索即可看到工具，用 `toolExposure` 给它 `direct` 暴露方式。具有某些提供商拒绝的参数名的 `direct` 工具（字母、数字、`_`、`.` 和 `-` 之外的任何内容，例如 `$vectorSearch`）改为从 codemode 到达，因为声明它会使每个请求失败；Pi 会在其他需要注意的问题中说明这一点。

`toolExposure` 为单个工具覆盖服务器暴露方式。键是精确的服务器工具名，或 `*` 匹配任意字符的模式。精确名称优先于模式；模式中第一个匹配胜出。具有 `hidden` 暴露方式的服务器可以只暴露选定的工具：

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

`pi mcp list` 会标记暴露方式与服务器不同的工具。`/mcp` 中的工具视图还显示实际生效的暴露方式。

具有 `codemode` 或 `deferred` 暴露方式的工具可以通过任一间接机制到达：codemode 脚本可以调用它们，`tool_search` 可以加载它们。Codemode 调用不依赖活动工具集，因此在 `/tree`、恢复和 fork 之后仍然可用。由 `tool_search` 加载的工具记录在会话转录中，并在该分支上保持声明。

`--tools` 不会移除 MCP 工具，除非它的某个条目以 `mcp__` 开头；`pi --tools read,codemode,'mcp__radius__*'` 只保留 `radius` 的工具。`--exclude-tools` 接受同样的模式，`--no-mcp` 为一次运行禁用 MCP（见[工具](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md#mcp-tools)）。

要让 `codemode` 在没有 MCP 服务器时保持活动状态，把 `"defaultTools": ["+codemode"]` 添加到[设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md#tools)。要阻止自动激活 codemode，在 `mcpServers` 旁设置 `"autoEnableCodemode": false`。项目值覆盖用户级值。当 `codemode` 和 `tool_search` 都未激活且非 direct 工具无法调用时，Pi 会警告一次。

超过 20 KB 的文本结果到达模型时，中间部分会在 `…N chars truncated…` 标记周围被移除。完整文本保存到结果中点名的临时文件。Codemode 脚本收到完整结果，并可以在将输出返回给模型之前缩减它。

Codemode 脚本收到完整的 MCP `CallToolResult`，包括 `content`、`structuredContent` 和 `isError`。具有 `isError` 的结果在脚本内部 resolve，但对于 direct 调用报告为错误。`image(result.content[0])` 转发图像块。服务器指令不是任何工具描述的一部分；`api("<server>")` 在它们较短时与服务器的工具一起显示它们，`describeNamespace("mcp__<server>")` 返回它们的全部内容和服务器的工具名称。

## 使用资源

当已连接的服务器提供[资源](https://modelcontextprotocol.io/specification/2025-11-25/server/resources)时，Pi 添加 Codex 和 OpenCode 使用的资源工具：

- `list_mcp_resources` 以 JSON 列出资源：`{ server?, resources: [{ server, uri, name, ... }], nextCursor? }`。带 `server` 时，它列出一页；`cursor` 继续下一页。不带 `server` 时，它列出每个服务器的每个资源。
- `list_mcp_resource_templates` 列出服务器没有直接列出的资源的 URI 模板。
- `read_mcp_resource` 按 `server` 和 `uri` 读取资源。文本以文本到达模型，图像以图像到达。其他二进制资源保存到临时文件，模型收到路径。脚本收到 `{ server, uri, contents }`。

这些工具到达每个已启用、非 hidden 且具有资源的服务器。它们的暴露方式是那些服务器中最宽的暴露方式：`direct`，然后是 `codemode` 或 `deferred`。工具结果中的资源链接会指明 `read_mcp_resource` 和服务器。

MCP Apps 的资源（由 `ui://` URI 或 `text/html;profile=mcp-app` 标识）被省略，因为 Pi 不渲染它们。资源图标也被省略。

读取和列出资源在瞬态 HTTP 错误（408、429 或 5xx）后重试一次。工具调用不重试，因为服务器可能已经执行了它们。

## 权限

每次 MCP 调用都经过 Pi 的工具管线。扩展的 `tool_call` 和 `tool_result` 处理器（包括权限门）因此适用于 MCP 工具。从 codemode 脚本发出的调用携带 codemode 调用 ID 作为 `parentToolCallId`。

`pi.getAllTools()` 报告每个服务器声明的注解：`readOnlyHint`、`destructiveHint`、`idempotentHint` 和 `openWorldHint`。权限扩展可以使用这些提示来决定哪些调用需要确认（见[工具暴露方式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md#tool-exposure)）。资源工具被标记为只读。

## 扩展与 SDK

### 从扩展添加服务器

扩展可以用 `pi.registerMcpServer(name, config)` 为当前会话添加服务器，使用与 `mcpServers` 条目相同的结构（见[扩展中的 MCP 服务器](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md#mcp-servers)）。注册的服务器像已配置的服务器一样连接，并在 `/mcp` 中以扩展作为来源出现。

对启用状态或暴露方式的更改只适用于当前会话。同名的文件配置服务器优先，`/mcp` 会列出被覆盖的注册。`pi mcp` shell 命令不加载扩展，只看到文件配置的服务器。

### 替换内置 MCP 支持

注册了 `/mcp` 的已安装扩展（例如 `pi-mcp-adapter`）会替换会话的内置 MCP 支持。Pi 随后在会话中不读取 `mcp.json` 也不连接其服务器，`/mcp` 属于该扩展。移除该扩展以恢复内置行为。要在没有替代品的情况下禁用内置 MCP 支持，在 `pi config` 的「Built-in」下禁用 `mcp`，或在[设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md#resources)中设置 `"extensions": ["-builtin:mcp"]`。`--no-mcp` 为一次运行禁用它。

注册 `codemode` 或 `tool_search` 的扩展同样以该名称替换内置工具。Pi 为 MCP 服务器激活替代品，并且只有在它声明 [`reachesTools`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md#tool-exposure) 时才等待其调用所需的服务器。Shell 级别的 `pi mcp` 命令始终使用内置实现。

### 从 SDK 使用 MCP

SDK 会话不加载内置扩展。把 MCP 扩展、用于 `codemode` 服务器的 codemode 扩展，以及用于 `deferred` 服务器的工具搜索扩展添加到资源加载器。见 [Codemode 与 MCP](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md#codemode-mcp)。
