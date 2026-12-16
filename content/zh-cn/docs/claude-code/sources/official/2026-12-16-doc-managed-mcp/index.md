---
title: "文档：为组织控制 MCP 服务器访问"
linkTitle: "MCP 访问控制"
date: 2026-12-16
originalTitle: "Control MCP server access for your organization"
sourceUrl: "https://code.claude.com/docs/en/managed-mcp"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：管理员可以限制组织内用户能添加或连接的 MCP 服务器，手段包括部署 `managed-mcp.json` 固定服务器集或完全禁用 MCP、在托管设置中用 `managedMcpServers` 向所有用户提供远程服务器，以及用 `allowedMcpServers`/`deniedMcpServers` 允许和拒绝列表做策略过滤。`managed-mcp.json` 是独立文件，不能通过 server-managed settings 下发，需放在系统路径：macOS `/Library/Application Support/ClaudeCode/managed-mcp.json`、Linux 和 WSL `/etc/claude-code/managed-mcp.json`、Windows `C:\Program Files\ClaudeCode\managed-mcp.json`；写入空的 `mcpServers` 映射即可禁用 MCP。`managedMcpServers` 需 Claude Code v2.1.259 或更高，只接受 `http`（含别名 `streamable-http`）或 `sse` 的 `https://` 远程服务器，不支持 `command`、`args`、`env` 或 `headersHelper`，也不展开 `${VAR}`。`serverName` 条目不是安全控制，应使用 `serverUrl` 或 `serverCommand`；设置 `allowManagedMcpServersOnly: true` 可让托管允许列表成为唯一生效的列表。`allowAllClaudeAiMcps` 与 `allowClaudeInChromeWithManagedMcp`（需 v2.1.282 或更高）只从管理员控制的策略源读取，前者可在 `managed-mcp.json` 存在时加载 claude.ai 连接器。

**保留理由**：集中说明托管 MCP 的多种管控模式、配置文件路径与格式、托管服务器的字段校验和加载优先级、允许/拒绝列表的匹配与评估规则，以及面向用户的报错与 OpenTelemetry 用量监控方法。

---

> 使用托管配置文件、托管设置、允许列表和拒绝列表，限制用户可添加或连接的 MCP 服务器，或向每位用户提供服务器。

默认情况下，任何运行 Claude Code 的人都可以连接其选择的任何 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)。Anthropic 会先按照[收录标准](https://claude.com/docs/connectors/building/review-criteria)审查连接器，再将其加入 [Anthropic Directory](https://claude.ai/directory)，但不会对任何 MCP 服务器进行安全审计或管理。作为管理员，你可以限制组织内可运行的服务器，从部署固定的已批准集合到完全禁用 MCP，并且你可以向每位用户提供服务器。

这些限制覆盖 Claude Code 自行加载的服务器，包括它获取的 claude.ai 连接器。有关云会话和桌面应用会话中连接器的控制，请参阅[连接器如何到达 Claude Code](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code)。

本页介绍如何：

* [选择适合你需要多少控制的模式](#choose-a-pattern)
* [使用 `managed-mcp.json` 部署固定服务器集](#exclusive-control-with-managed-mcp-json)，包括如何[完全禁用 MCP](#disable-mcp-entirely)
* 在用户保留自有服务器的同时[通过托管设置提供服务器](#provide-servers-through-managed-settings)
* [用允许列表和拒绝列表实施基于策略的控制](#policy-based-control-with-allowlists-and-denylists)
* 当限制阻止某台服务器时[告知用户会遇到什么](#how-restrictions-appear-to-users)
* [监控组织实际使用哪些服务器](#monitor-mcp-usage)

> [!NOTE]
>
> [安全](https://code.claude.com/docs/en/security.md)页面介绍 MCP 威胁模型以及如何在批准服务器之前评估它。[决定要强制执行什么](https://code.claude.com/docs/en/admin-setup.md#decide-what-to-enforce)将 MCP 限制与其他管理控制一并介绍。

## 选择模式

Claude Code 支持一系列限制级别。每种模式使用下文所述机制中的一种或多种：`managed-mcp.json` 用于部署固定集合，`managedMcpServers` 托管设置用于在用户自行添加的服务器之外提供服务器，`allowedMcpServers`/`deniedMcpServers` 用于过滤用户配置的内容。

| 模式 | 作用 | 配置 |
| :- | :- | :- |
| **禁用 MCP** | 除[在独占控制下加载](#exclusive-control-with-managed-mcp-json)的服务器外，不加载任何服务器 | 服务器映射为空的 `managed-mcp.json` |
| **固定部署** | 每位用户都会获得你列出的服务器，且用户在 Claude Code 中配置的服务器不会加载 | 含有所需服务器的 `managed-mcp.json` |
| **提供的服务器** | 每位用户都会获得你列出的远程服务器，并保留自己的服务器 | 托管设置中的 `managedMcpServers` |
| **已批准目录** | 发布已批准服务器列表；用户添加他们想要的服务器，其他一律阻止 | `allowedMcpServers` + `allowManagedMcpServersOnly: true` |
| **仅插件服务器** | 用户不能通过 `~/.claude.json` 或 `.mcp.json` 添加服务器；[技能目录插件](https://code.claude.com/docs/en/plugins/loading.md#skills-directory-plugins-blocked-by-managed-settings)不再作为插件加载，其他插件提供的服务器仍会加载 | 在列表中含 `mcp` 的 [`strictPluginOnlyCustomization`](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomization) |
| **软允许列表** | 强制执行允许列表，用户可在自己的设置中放宽 | 不带 `allowManagedMcpServersOnly` 的 `allowedMcpServers` |
| **仅拒绝列表** | 阻止已知的不良服务器 | `deniedMcpServers` |
| **无限制** | 用户可以添加任何内容 | 不要部署任何托管 MCP 配置。如果你使用 [Enterprise Admin Console](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code)，请保持 **Allow local MCP servers** 开关开启 |

> [!NOTE]
>
> Claude Code 没有供用户浏览和安装的内置 MCP 服务器注册表。对于已批准目录模式，请在用户能找到的地方（例如内部 wiki）分享已批准列表及其 `claude mcp add` 命令，或者通过[托管插件市场](https://code.claude.com/docs/en/plugins/org.md#restrict-what-users-can-install)将服务器作为插件分发，以便用户从 `/plugin` 浏览和安装它们。

## 使用 managed-mcp.json 进行独占控制

当你部署 `managed-mcp.json` 文件时，仍可加载的 MCP 服务器包括：

* 该文件定义的服务器
* 你[通过 `managedMcpServers` 提供](#provide-servers-through-managed-settings)的服务器
* 启动会话的应用注册的进程内服务器，例如 VS Code 扩展自带的服务器，或桌面应用的[连接器](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code)以及[用户添加到其中的服务器](#local-servers-in-claude-desktop)
* Claude Code 在 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md)[添加工具](https://code.claude.com/docs/en/plugins/mods/api.md#add-a-tool)时创建的服务器。要阻止用户的 mod 添加的工具，请[停止加载用户安装的 mod](https://code.claude.com/docs/en/plugins/mods/admin.md#stop-user-installed-mods-from-loading)。
* 内置的 [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) 服务器，前提是你[允许它在托管集合之外加载](#allow-claude-in-chrome-alongside-the-managed-set)
* 在 Claude Code v2.1.301 或更高版本的自托管运行器上，`claude-code-remote` 服务器，[仅含其仓库工具](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#turn-off-built-in-session-tools)

从下一次启动开始，用户不能使用 `.mcp.json` 和 `~/.claude.json` 文件或[插件](https://code.claude.com/docs/en/mcp.md#plugin-provided-mcp-servers)中的服务器。他们也不能用 [`--mcp-config` CLI 标志](https://code.claude.com/docs/en/cli-reference#cli-flags)添加服务器。除非你[允许它们在托管集合之外加载](#allow-claude-ai-connectors-alongside-the-managed-set)，否则该文件还会抑制 Claude Code 自行获取的 claude.ai 连接器。

### 部署 managed-mcp.json

`managed-mcp.json` 是独立文件，因此无法通过[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)下发。如果改为通过托管设置提供服务器且不要独占控制，请使用 [`managedMcpServers`](#provide-servers-through-managed-settings)。

任何能以管理员权限写入系统路径的进程都可以部署该文件。在整个机群中，这通常通过设备管理工具完成，例如 macOS 上的 Jamf 或配置描述文件、Windows 上的组策略或 Intune，或 Linux 上你选择的机群管理工具。Claude Code 会在以下路径之一查找该文件：

| 平台 | 路径 |
| :- | :- |
| macOS | `/Library/Application Support/ClaudeCode/managed-mcp.json` |
| Linux 和 WSL | `/etc/claude-code/managed-mcp.json` |
| Windows | `C:\Program Files\ClaudeCode\managed-mcp.json` |

该文件使用与项目 [`.mcp.json`](https://code.claude.com/docs/en/mcp#project-scope) 文件相同的格式：

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "sentry": {
      "type": "http",
      "url": "https://mcp.sentry.dev/mcp"
    },
    "company-internal": {
      "type": "stdio",
      "command": "/usr/local/bin/company-mcp-server",
      "args": ["--config", "/etc/company/mcp-config.json"],
      "env": {
        "COMPANY_API_URL": "https://internal.example.com"
      }
    }
  }
}
```

### 使用每用户凭据进行身份验证

机器上的任何用户都可以读取该文件，因此不要在 `env` 块中存储 API 密钥或其他凭据。请改用以下方式之一传递每用户凭据：

* [`${VAR}` 展开](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json)以从每个用户的环境读取机密。
* [OAuth 或每用户标头（headers）](https://code.claude.com/docs/en/mcp.md#authenticate-with-remote-mcp-servers)以便每个用户以自己的身份进行身份验证。
* [`headersHelper`](https://code.claude.com/docs/en/mcp#use-dynamic-headers-for-custom-authentication)在连接时生成凭据。

### 通过 `--mcp-config` 或 `--strict-mcp-config` 传入的服务器

当会话通过 `--mcp-config` 接收服务器，同时部署了 Claude Code 可读取并解析的 `managed-mcp.json` 时，用户看到的结果在工作站和云会话中有所不同：

* 在工作站上，Claude Code 在启动时退出，并显示 `You cannot dynamically configure MCP servers when an enterprise MCP config is present`。
* 在部署了该文件的主机上的[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中，Claude Code 会跳过 claude.ai 连接器以及云主机通过 `--mcp-config` 传递的其他服务器，[少数例外](#exclusive-control-with-managed-mcp-json)除外。[自托管运行器](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#mcp-servers)就是这样的主机之一。会话中没有任何内容告知用户 Claude Code 跳过了哪些服务器。Claude Code 会在其 stderr 的警告中列出它们，自托管运行器会以 `debug` 日志级别记录该警告。

`--strict-mcp-config` 标志要求替换托管集合。如果用户在此类文件已部署时传入该标志，Claude Code 会在启动时退出，无论是在工作站还是在云会话中。

### 允许列表和拒绝列表如何应用于托管集合

要让 `managed-mcp.json` 中的服务器不加载，请在托管设置或用户设置中添加匹配的 `deniedMcpServers` 条目。文件中的服务器只有在 `env` 之外使用 [`${VAR}` 展开](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json)时才需要 `allowedMcpServers` 条目。

在用户从 v2.1.304 或更早版本升级之前，请找出被你的 `allowedMcpServers` 列表阻止的 `managed-mcp.json` 服务器。将这些服务器添加到托管设置中的 `deniedMcpServers` 列表，或为每个用户组部署单独的 `managed-mcp.json` 文件。否则这些服务器会在不提示的情况下加载：

* **从 v2.1.259 起**：没有 `${VAR}` 展开的服务器
* **从 v2.1.305 起**：仅在 `env` 中有展开的服务器

### 验证配置

要在受管机器上确认该文件已生效，请执行两项检查：

1. `claude mcp list` 仅显示 `managed-mcp.json` 中的服务器，以及你通过 `managedMcpServers` 提供的任何服务器。其他两种结果说明有问题：
   * 如果用户自己的服务器仍然出现，说明 Claude Code 没有读取该文件，请检查其路径及其父目录的权限。
   * 如果文件中的服务器未出现，并且 `MCP config diagnostics` 部分列出了企业配置的错误，请修复这些错误，然后让用户重启 Claude Code。
2. `claude mcp add --transport http test https://example.com/mcp` 失败并显示 `Cannot add MCP server: enterprise MCP configuration is active and has exclusive control over MCP servers`。该 URL 不需要是真实服务器，因为策略检查会在联系任何服务器之前拒绝该命令。

### 完全禁用 MCP

部署包含空服务器映射的 `managed-mcp.json`，即可阻止除[在独占控制下加载](#exclusive-control-with-managed-mcp-json)的服务器之外的所有 MCP 服务器：

```json
{
  "mcpServers": {}
}
```

`claude mcp add` 会失败并显示上面的企业策略错误。用户先前在 Claude Code 中配置的服务器会在每个用户的下一个会话开始时停止加载。你通过 `managedMcpServers` 提供的服务器，以及你在托管集合之外允许的任何其他内容，在空映射下[仍会加载](#exclusive-control-with-managed-mcp-json)，因此请将这些键留空不设置。

在本地 Code 标签页会话中，用户添加到 Claude Desktop 的服务器也仍会加载。要在那里阻止它们，请在 [Claude Desktop 读取你的列表的位置](#local-servers-in-claude-desktop)将 `allowedMcpServers` 设为 `[]`、`allowManagedMcpServersOnly` 设为 `true`，并且不要把 `desktopMcpServersListScope` 设为 `"off"`。

### 允许 claude.ai 连接器与托管集合并存

默认情况下，部署 `managed-mcp.json` 会抑制 Claude Code 自行获取的 [claude.ai 连接器](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai)，包括管理员在 claude.ai 管理控制台中为组织配置的连接器。要在 `managed-mcp.json` 中的服务器之外也加载这些连接器，请在[托管设置来源](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices)中设置 `"allowAllClaudeAiMcps": true`。

启用该设置后，Claude Code 会加载与未部署 `managed-mcp.json` 时相同的 claude.ai 连接器。[允许列表和拒绝列表](#policy-based-control-with-allowlists-and-denylists)仍适用于这些连接器，因此你可以用 `deniedMcpServers` 阻止特定连接器。该设置只影响 Claude Code 自行获取的 claude.ai 连接器；插件提供的服务器仍被抑制。

云会话以及桌面应用的本地会话和 SSH 会话通过另一种方式接收连接器，详见[连接器如何到达 Claude Code](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code)。运行云会话的主机（例如[自托管运行器主机](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#mcp-servers)）上的 `managed-mcp.json` 会抑制该会话的连接器，无论你是否设置 `allowAllClaudeAiMcps`。没有任何 `managed-mcp.json` 会到达桌面应用向其本地和 SSH 会话提供的连接器。

Claude Code 只从管理员控制的策略层级读取 `allowAllClaudeAiMcps`：服务器托管设置、通过 MDM 部署的 plist 或 HKLM 注册表键，或系统 `managed-settings.json` 文件。把它放在用户或项目设置中不会生效，因此用户无法重新启用被独占控制抑制的连接器。

### 允许 Claude in Chrome 与托管集合并存

默认情况下，当你部署 `managed-mcp.json` 时，Claude Code 会在终端会话中阻止内置的 [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) 服务器。用户不会收到[扩展安装提示](https://code.claude.com/docs/en/chrome.md#install-the-extension-when-claude-asks)，并且用户[默认开启 Chrome](https://code.claude.com/docs/en/chrome.md#enable-chrome-by-default)的会话启动时不会带有它，也不会打印警告。如果原本可以运行 Claude in Chrome 的用户启动 `claude --chrome`，Claude Code 会在启动时退出，并给出指明 `allowClaudeInChromeWithManagedMcp` 设置的错误。

要让用户在托管集合之外也能运行 Claude in Chrome，请在设备自身的托管设置中设置 `"allowClaudeInChromeWithManagedMcp": true`。将其放在通过 MDM 部署的 plist、HKLM 注册表键或系统 `managed-settings.json` 文件中，即 Claude Code 在该设备上[选择](https://code.claude.com/docs/en/managed-settings.md#precedence-within-the-managed-tier)的那一种。需要 Claude Code v2.1.282 或更高版本。即使[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)下发了你策略的其余部分，Claude Code 也只从这些设备来源读取该设置。即使该设置开启，针对 `claude-in-chrome` 的 [`deniedMcpServers`](#policy-based-control-with-allowlists-and-denylists) 条目仍会阻止该服务器。

## 通过托管设置提供服务器

要在不独占控制 MCP 的情况下为每位用户提供一组远程 MCP 服务器，请在[托管设置来源](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices)中将它们列在 `managedMcpServers` 下：服务器托管设置、[Claude 应用网关](https://code.claude.com/docs/en/claude-apps-gateway-config.md#what-goes-in-cli)策略、MDM 描述文件或注册表策略，或 `managed-settings.json`。用户保留自己添加的服务器，并额外获得你提供的服务器。需要 Claude Code v2.1.259 或更高版本。更早的客户端会忽略该键。

该值是一个以服务器名称为键的对象。每个条目的结构与项目 [`.mcp.json`](https://code.claude.com/docs/en/mcp#project-scope) 文件中的 HTTP 或 SSE 服务器相同，包括[使用远程 MCP 服务器进行身份验证](https://code.claude.com/docs/en/mcp.md#authenticate-with-remote-mcp-servers)中所述的可选 `headers` 和 `oauth` 成员。此示例提供一个每位用户通过 OAuth 登录的搜索服务器，以及一个发送组织签发的标头的记录服务器：

```json
{
  "managedMcpServers": {
    "search": {
      "type": "http",
      "url": "https://search.example.com/mcp"
    },
    "records": {
      "type": "http",
      "url": "https://records.example.com/mcp",
      "headers": {
        "X-Records-Key": "key-issued-for-all-claude-code-users"
      }
    }
  }
}
```

任何能读取机器上托管设置的人（包括用户）都可以读取你在这里设置的标头值。请使用为整个受众签发的凭据，或者省略 `headers`，让每位用户用 OAuth 登录。

### 条目可以包含什么

Claude Code 仅在条目通过以下每项检查时加载它。如果某条目未通过检查，它会丢弃该条目，记录一条可通过 `/status` 查看的通知，并仍加载其他条目：

* `type` 为 `http` 或 `sse`。与 `.mcp.json` 一样，`streamable-http` 被接受为 `http` 的别名。
* `url` 为 `https://` URL。Claude Code 拒绝纯 `http://` URL，包括指向 `localhost` 的 URL。
* 条目没有 `command`、`args`、`env` 或 `headersHelper` 成员。
* 任何值都不包含 `${VAR}` 引用。Claude Code 不会在这些条目中展开环境变量，因此请写入字面值。
* 服务器名称仅包含字母、数字、连字符和下划线，且任何键或值都不包含控制字符或不可见格式字符。

Claude Desktop 有一个同名的托管设置，其值是一个条目结构不同的数组，因此不要相互复制。Claude Code 不接受数组形式，而会记录一条通知，而不是加载它。

Claude 应用网关在启动时运行相同的检查；请参阅[策略中的 MCP 服务器](https://code.claude.com/docs/en/claude-apps-gateway-config.md#mcp-servers-in-a-policy)。

### 提供的服务器如何加载

以下规则决定当提供的服务器与其他服务器定义或与本页其他设置重叠时加载什么：

* 提供的服务器优先于本地、项目或用户作用域中同名的服务器，也优先于指向同一 URL 的插件服务器或 claude.ai 连接器。
* 如果你还部署了 `managed-mcp.json`，Claude Code 会一并加载其中的服务器和提供的服务器，当两者定义同一名称时，该文件中的条目优先。
* 当 [`strictPluginOnlyCustomization`](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomization)锁定 `mcp` 表面时，提供的服务器仍会继续加载。
* 要阻止提供的服务器，请在托管设置或用户设置中添加匹配的 `deniedMcpServers` 条目。提供的服务器跳过 `allowedMcpServers` 检查。

当你没有同时部署 `managed-mcp.json` 时，每次运行的标志保持其原有含义：

* 用户通过 `--mcp-config` 以相同名称传入的服务器会在该次运行中替换提供的服务器，并会依据 `allowedMcpServers` 检查。
* `--strict-mcp-config` 会在排除所有其他已配置服务器的同时排除提供的服务器。

部署了 `managed-mcp.json` 时，这两个标志的行为如[使用 managed-mcp.json 进行独占控制](#exclusive-control-with-managed-mcp-json)所述。

### 用户可以看到和更改什么

用户无法编辑或移除提供的服务器：

* `claude mcp remove` 会报告该服务器由组织提供。
* 当你没有同时部署 `managed-mcp.json` 时，用户以相同名称添加的条目会被保存，但在你提供的条目存在期间不会被使用。
* 用户仍可在 [`/mcp`](https://code.claude.com/docs/en/mcp#disable-a-server-without-removing-it)中自行关闭提供的服务器，该命令会在 **Managed MCPs** 下列出提供的服务器。

`claude mcp get` 和 `/mcp` 仅将提供的服务器的 URL 显示为主机名部分，例如 `https://mcp.example.com/…`，并且 `claude mcp get` 显示其标头名称而不显示值。

### `managedMcpServers` 适用于哪里

Claude Code 从它在[Claude Code 如何合并托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)下选择的托管来源读取 `managedMcpServers`。当该来源将 [`managedSourcesBehavior`](https://code.claude.com/docs/en/settings-reference#managedsourcesbehavior) 设为 `"merge"` 时，Claude Code 改为从每个管理员来源提供服务器，并且当两个来源定义同一名称时，排名较高的来源的条目整体生效。它绝不会从用户可写的 HKCU 注册表、从[嵌入宿主提供的父设置](https://code.claude.com/docs/en/managed-settings.md#parent-settings-from-embedding-hosts)，或从用户、项目或本地设置文件中读取该键；在后者中它会丢弃该键并给出警告。

在第三方部署的 Claude Desktop 应用的 Code 标签页中，或在应用的 Cowork 会话中，Claude Code 不会读取该键，因为 Claude Desktop 自行提供并锁定这些会话的 MCP 服务器。当你的托管设置在这些位置带有该键时，`/status` 和 `claude doctor` 会如此说明。

### 提供的服务器何时连接

当 `managedMcpServers` 通过服务器托管设置到达时，其时序遵循[获取与缓存行为](https://code.claude.com/docs/en/server-managed-settings.md#fetch-and-caching-behavior)：

* 在具有已缓存设置的机器上，Claude Code 会暂扣该键的缓存副本，直到服务器确认该会话的设置，并在确认之前等待而不加载 MCP 服务器。如果确认失败，会话会在没有提供的服务器的情况下继续，`/status` 会说明它们被暂扣。
* 在机器首次启动、尚无任何缓存时，在设置到达之前启动的交互式会话会在设置到达后立即连接提供的服务器，而已经启动的 `claude -p` 运行可能在未获得它们的情况下完成。

使用[网关登录](https://code.claude.com/docs/en/claude-apps-gateway-config.md#precedence-with-other-managed-sources)时，Claude Code 会在会话开始前加载策略，因此两种情况都不会延迟或跳过提供的服务器。

已经在运行的交互式会话会应用你对该键的编辑：

* **添加服务器**：更新后的设置到达时，Claude Code 会连接它，无需重启。
* **更改服务器条目**：这些会话会使用新定义重新连接它。
* **移除服务器**：运行中的交互式会话在读取更改后的设置后断开该服务器。非交互式（`-p`）运行会保留它直到结束。

## 使用允许列表和拒绝列表实施基于策略的控制

`allowedMcpServers` 和 `deniedMcpServers` 列表过滤哪些已配置的服务器可以加载。[某些服务器会跳过允许列表](#servers-that-skip-the-allowlist-check)。这两个列表还会过滤用户通过 [`--mcp-config`](https://code.claude.com/docs/en/cli-reference#cli-flags) 标志传入的服务器，进程内 `type: "sdk"` 条目除外。`--strict-mcp-config` 标志不会绕过任一列表。

要让允许列表具有权威性，请在[托管设置来源](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices)中同时设置 `allowedMcpServers` 和 `allowManagedMcpServersOnly: true`。如果你将 `allowManagedMcpServersOnly` 设置保持关闭，用户可以从任何设置文件（包括 `~/.claude/settings.json`）放宽你的允许列表。见[将允许列表限制为仅托管设置](#restrict-the-allowlist-to-managed-settings-only)。

> [!NOTE]
>
> `allowManagedMcpServersOnly` 与 `allowManagedPermissionRulesOnly` 是分开的，后者仅锁定[权限规则](https://code.claude.com/docs/en/permissions.md#managed-settings)。设置该标志不会强制执行 MCP 允许列表。

### 按 URL、命令或名称匹配服务器

`allowedMcpServers` 和 `deniedMcpServers` 是条目列表。每个条目是一个只有一个键的对象，通过 URL、命令或名称标识服务器：

| 键 | 匹配 | 用于 |
| :- | :- | :- |
| `serverUrl` | 远程服务器 URL，精确匹配或使用 `*` 通配符 | HTTP 和 SSE 服务器 |
| `serverCommand` | 启动 stdio 服务器的确切命令和参数 | Stdio 服务器 |
| `serverName` | 用户指定的标签。仅精确匹配；不展开通配符 | 两种类型皆可，但见 [`serverName` 条目如何匹配](#how-servername-entries-match) |

不设置 `allowedMcpServers` 与将其设为空数组不同：

| 设置 | 未设置（默认） | 空数组 `[]` | 已填充 |
| :- | :- | :- | :- |
| `allowedMcpServers` | 不阻止任何服务器 | 除[跳过允许列表检查的服务器](#servers-that-skip-the-allowlist-check)外，不允许任何服务器 | 除[跳过允许列表检查的服务器](#servers-that-skip-the-allowlist-check)外，仅允许匹配的服务器 |
| `deniedMcpServers` | 不阻止任何服务器 | 不阻止任何服务器 | 阻止匹配的服务器 |

有关条目未通过模式验证时会发生什么，请参阅[托管设置中的无效条目](https://code.claude.com/docs/en/managed-settings.md#invalid-entries-in-managed-settings)。

#### `serverName` 条目如何匹配

`serverName` 条目精确匹配用户指定的标签，不使用通配符。

> [!WARNING]
>
> 任一列表中的 `serverName` 条目都不是安全控制。名称是用户在运行 `claude mcp add` 或编辑配置文件时指定的标签，而不是底层服务器，因此用户可以把任何服务器称为 `github`。对于 claude.ai 连接器，名称是 claude.ai 返回的显示名称，它可能会变化。要确保实际运行哪些服务器，请添加 `serverCommand` 或 `serverUrl` 条目。

`serverName` 的验证在两个列表之间有所不同：

* 在 `deniedMcpServers` 中，`serverName` 接受任何不带前导或尾随空白的非空字符串，因此你可以按显示名称阻止 [claude.ai 连接器](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai)。例如，`{ "serverName": "claude.ai Slack" }` 会阻止以该确切名称列出的 Slack 连接器。
* 在 `allowedMcpServers` 中，`serverName` 仅限于字母、数字、连字符和下划线。请使用 `serverUrl` 将 Claude Code 自行获取的 claude.ai 连接器加入允许列表；对于云主机提供给自托管会话的连接器，请改用[连接器流量离开你的网络](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#connector-traffic-leaves-your-network)下所列的条目。

要关闭 Claude Code 自行获取的所有 claude.ai 连接器，请参阅 [`disableClaudeAiConnectors`](https://code.claude.com/docs/en/mcp#disable-claude-ai-connectors)。

#### `serverCommand` 条目如何匹配

`serverCommand` 条目将命令及其参数作为一个数组保存，例如 `{ "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."] }`。Claude Code 会将该数组与服务器配置中的命令和参数进行比较：

* **命令必须完全匹配。** 每个参数都按顺序匹配。条目 `["npx", "-y", "@modelcontextprotocol/server-filesystem", "."]` 不匹配以下任一命令：
  * `["npx", "@modelcontextprotocol/server-filesystem", "."]`，它省去了 `-y`
  * `["npx", "-y", "@modelcontextprotocol/server-filesystem", ".", "--flag"]`，它增加了一个参数
* **不比较 `env` 块。** `["node", "server.js"]` 会匹配以该命令运行且带有任何 `env` 值的服务器。某些环境变量会改变 `node` 启动时加载的内容。要自行设置 `env` 值，请在 [`managed-mcp.json`](#exclusive-control-with-managed-mcp-json) 中定义该服务器。

#### `serverUrl` 条目如何匹配

URL 支持 `*` 通配符，包括将 `*` 作为整个协议（scheme）。主机名匹配不区分大小写，并忽略末尾的 FQDN 点，因此 `https://Mcp.Example.com/*` 匹配 `https://mcp.example.com/api`。路径仍区分大小写。如果你不指定端口，主机名的写法决定模式仅匹配协议的默认端口还是匹配每个端口：

* **完整写出主机名**：仅默认端口，`https` 为 443，`http` 为 80
* **主机名中含有 `*`**：每个端口

下表显示常见模式允许的内容：

| 模式 | 允许 |
| :- | :- |
| `https://mcp.example.com/*` | 特定域上仅端口 443 的所有路径 |
| `https://mcp.example.com` | 同一域上仅端口 443 的所有路径。没有路径的模式匹配任意路径 |
| `https://mcp.example.com:8443/*` | 该域上仅端口 8443 的所有路径 |
| `https://mcp.example.com:*/*` | 该域上任一端口（包括 443）的所有路径 |
| `https://*.example.com/*` | `example.com` 的任意子域，任意端口 |
| `http://localhost:*/*` | localhost 上的任意端口 |
| `*://mcp.example.com/*` | 到特定域的任意协议，每种协议仅使用其默认端口 |

`deniedMcpServers` 中的条目以相同方式匹配端口，因此请根据你需要阻止的端口和协议来选择 `staging.example.com` 的条目：

* `https://staging.example.com/*`：仅阻止该主机上端口 443 的 `https` 服务器，因此不会阻止位于 `https://staging.example.com:8443/api` 的服务器
* `https://staging.example.com:*/*`：阻止该主机上所有端口的 `https` 服务器
* `*://staging.example.com:*/*`：以任意协议、在任意端口上阻止该主机

#### `serverCommand` 和 `serverUrl` 条目中的环境变量

`serverCommand` 和 `serverUrl` 值会在匹配前展开。策略条目和服务器配置的值都会经过 [`${VAR}` 和 `${VAR:-default}` 展开](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json)。写成 `["${HOME}/bin/server"]` 的条目会匹配使用相同引用或展开后路径的 `.mcp.json` 服务器。

两侧读取不同的环境：

* **服务器配置的值**：从实时进程环境展开，与 `.mcp.json` 的其余部分一样
* **策略条目**：从固定（pinned）环境展开，因此项目或用户设置文件设置的变量无法改变允许列表条目的含义

由于策略条目仍取决于启动 shell 对它所引用的任何变量的值，对于依赖其强制执行的条目，请使用字面 URL 和命令。

在 Windows 上，请引用在那里设置的变量，例如用 `${USERPROFILE}` 代替 `${HOME}`。

两个列表的展开方式不同：

| 条目列表 | 从何处展开 | 会改变 URL 条目的协议、主机或路径范围的展开 |
| - | - | - |
| `allowedMcpServers` | Claude Code 启动时的环境，加上托管设置中的 `env` 值 | Claude Code 忽略该条目 |
| `deniedMcpServers` | 同上；此外，没有启动值也没有 `:-default` 的变量会从仓库之外的设置文件（例如用户或托管设置）填充，这只会扩大条目匹配的范围 | 条目仍然匹配 |

固定环境和本表中的规则需要 Claude Code v2.1.219 或更高版本。

### 服务器如何被评估

在加载服务器（包括 `managed-mcp.json` 中的服务器）之前，Claude Code 会按顺序运行以下三项检查。当用户重新连接服务器或在 `/mcp` 中重新开启已禁用的服务器时，它会再次运行这些检查。对于桌面应用的连接器，请参阅[连接器如何到达 Claude Code](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code)。其他进程内 `type: "sdk"` 服务器（由启动会话的应用注册）会跳过所有三项检查。

1. **合并列表。** 来自每个设置作用域的允许列表条目会合并。如果你在托管设置中将 `allowManagedMcpServersOnly` 设为 `true`，托管设置之外的允许列表不计入。如果你使用多个托管来源，关于哪些来源提供托管允许列表和拒绝列表，请参阅[从每个管理员来源读取的键](https://code.claude.com/docs/en/managed-settings.md#keys-read-from-every-admin-source)。
2. **检查拒绝列表。** 与托管设置、用户设置或 `--settings` 标志中的 `deniedMcpServers` 条目匹配的服务器会被阻止。即使它在允许列表中，也仍会被阻止。
3. **检查允许列表。** [某些服务器跳过此检查](#servers-that-skip-the-allowlist-check)。如果设置了 `allowedMcpServers` 列表，服务器必须匹配什么取决于其类型，如下表所示。

| 服务器类型 | 何时允许 |
| :- | :- |
| 远程（HTTP 或 SSE） | 匹配 `serverUrl` 条目。仅当允许列表不包含任何 `serverUrl` 条目时，`serverName` 匹配才算数 |
| Stdio | 匹配 `serverCommand` 条目。仅当允许列表不包含任何 `serverCommand` 条目时，`serverName` 匹配才算数 |

#### 跳过允许列表检查的服务器

除进程内 `type: "sdk"` 服务器之外，跳过允许列表检查的服务器还包括以下各组：

* 组织自己的服务器：每个 `managedMcpServers` 条目，以及任何在 `env` 之外不使用 `${VAR}` 展开的 `managed-mcp.json` 条目。
* 某些内置服务器，例如 Claude Code 在运行中的 VS Code 或 JetBrains IDE 里连接的 `ide` 服务器，以及终端会话中的 Claude in Chrome。
* [Claude Tag](https://code.claude.com/docs/en/claude-tag.md) 会话的 Slack 工具：它用于读取线程和发布回复的服务器无需允许列表条目即可加载。
* 在自托管运行器上，`claude-code-remote` 服务器在没有条目匹配它时[仅以其仓库工具](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#turn-off-built-in-session-tools)加载。

关于更改了哪些 `managed-mcp.json` 服务器会被检查的版本，以及如何阻止其中某个服务器加载，请参阅[允许列表和拒绝列表如何应用于托管集合](#how-allowlists-and-denylists-apply-to-the-managed-set)。

### 配置示例

以下配置设置了一个带拒绝列表的允许列表。高亮行会改变列表其余部分的评估方式，代码块之后的说明解释了每一行：

```json
{
  "allowedMcpServers": [
    { "serverUrl": "https://api.githubcopilot.com/*" },
    { "serverUrl": "https://mcp.sentry.dev/*" },
    { "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."] },
    { "serverCommand": ["python", "/usr/local/bin/approved-server.py"] },
    { "serverUrl": "https://mcp.example.com/*" },
    { "serverUrl": "https://*.internal.example.com/*" }
  ],
  "deniedMcpServers": [
    { "serverName": "dangerous-server" },
    { "serverCommand": ["python", "/usr/local/bin/unapproved-server.py"] },
    { "serverUrl": "https://*.untrusted.example.com/*" }
  ]
}
```

* **第 3 行**：第一个 `serverUrl` 条目。一旦存在一个，每个远程服务器都必须匹配 URL 模式，因此用户不能通过给未列出的远程服务器一个已允许的名称来绕过。
* **第 5 行**：第一个 `serverCommand` 条目。对 stdio 服务器有相同效果，因此每个本地服务器都必须精确匹配列出的命令。
* **第 11 行**：拒绝列表中的一个 `serverName` 条目。当该条目位于托管设置中时，名为 `dangerous-server` 的服务器仅凭名称就会被阻止。

此允许列表中的 `serverName` 条目将永远不会匹配任何内容，因为两种传输类型都已经有了更严格的条目。

以下折叠面板将逐步说明如何针对其他允许列表和拒绝列表组合评估服务器。

> [accordion] 仅 URL 的允许列表
>
> ```json
> {
>   "allowedMcpServers": [
>     { "serverUrl": "https://mcp.example.com/*" },
>     { "serverUrl": "https://*.internal.example.com/*" }
>   ]
> }
> ```
>
> | 服务器 | 结果 |
> | :- | :- |
> | 位于 `https://mcp.example.com/api` 的 HTTP 服务器 | 允许：匹配 URL 模式 |
> | 位于 `https://api.internal.example.com/mcp` 的 HTTP 服务器 | 允许：匹配通配符子域 |
> | 位于 `https://external.example.com/mcp` 的 HTTP 服务器 | 阻止：不匹配任何 URL 模式 |
> | 使用任意命令的 stdio 服务器 | 阻止：没有可匹配的名称或命令条目 |

> [accordion] 仅命令的允许列表
>
> ```json
> {
>   "allowedMcpServers": [
>     { "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."] }
>   ]
> }
> ```
>
> | 服务器 | 结果 |
> | :- | :- |
> | 使用 `["npx", "-y", "@modelcontextprotocol/server-filesystem", "."]` 的 stdio 服务器 | 允许：匹配命令 |
> | 使用 `["node", "server.js"]` 的 stdio 服务器 | 阻止：不匹配命令 |
> | 名为 `my-api` 的 HTTP 服务器 | 阻止：没有可匹配的名称条目 |

> [accordion] 名称与命令混合的允许列表
>
> ```json
> {
>   "allowedMcpServers": [
>     { "serverName": "github" },
>     { "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."] }
>   ]
> }
> ```
>
> | 服务器 | 结果 |
> | :- | :- |
> | 名为 `local-tool`、使用 `["npx", "-y", "@modelcontextprotocol/server-filesystem", "."]` 的 stdio 服务器 | 允许：匹配命令 |
> | 名为 `local-tool`、使用 `["node", "server.js"]` 的 stdio 服务器 | 阻止：存在命令条目但不匹配 |
> | 名为 `github`、使用 `["node", "server.js"]` 的 stdio 服务器 | 阻止：存在命令条目时 stdio 服务器必须匹配命令 |
> | 名为 `github` 的 HTTP 服务器 | 允许：匹配名称 |
> | 名为 `other-api` 的 HTTP 服务器 | 阻止：名称不匹配 |

> [accordion] 仅名称的允许列表
>
> ```json
> {
>   "allowedMcpServers": [
>     { "serverName": "github" },
>     { "serverName": "internal-tool" }
>   ]
> }
> ```
>
> | 服务器 | 结果 |
> | :- | :- |
> | 名为 `github`、使用任意命令的 stdio 服务器 | 允许：没有命令限制 |
> | 名为 `internal-tool`、使用任意命令的 stdio 服务器 | 允许：没有命令限制 |
> | 名为 `github` 的 HTTP 服务器 | 允许：匹配名称 |
> | 名为 `other` 的任何服务器 | 阻止：名称不匹配 |

> [accordion] 允许列表与拒绝列表覆盖
>
> ```json
> {
>   "allowedMcpServers": [
>     { "serverUrl": "https://*.example.com/*" }
>   ],
>   "deniedMcpServers": [
>     { "serverUrl": "https://staging.example.com/*" }
>   ]
> }
> ```
>
> | 服务器 | 结果 |
> | :- | :- |
> | 位于 `https://mcp.example.com/api` 的 HTTP 服务器 | 允许：匹配允许列表 URL 模式，无拒绝列表匹配 |
> | 位于 `https://staging.example.com/api` 的 HTTP 服务器 | 阻止：两者都匹配，但拒绝列表优先 |
> | 位于 `https://staging.example.com:8443/api` 的 HTTP 服务器 | 允许：匹配允许列表 URL 模式，[此端口上没有拒绝列表匹配](#how-serverurl-entries-match) |
> | 位于 `https://other.com/mcp` 的 HTTP 服务器 | 阻止：不匹配允许列表 |

### 将允许列表限制为仅托管设置

要使托管允许列表成为唯一适用的列表，请在托管设置文件中设置 `allowManagedMcpServersOnly`：

```json
{
  "allowManagedMcpServersOnly": true,
  "allowedMcpServers": [
    { "serverUrl": "https://api.githubcopilot.com/*" },
    { "serverUrl": "https://*.internal.example.com/*" }
  ]
}
```

用户仍可在其用户设置中用 `deniedMcpServers` 条目阻止服务器。

### 托管列表如何应用于用户添加到 Claude Desktop 的服务器

默认情况下，Claude Desktop 会在本地 [Code 标签页](https://code.claude.com/docs/en/desktop.md)会话中根据你的托管 `allowedMcpServers` 和 `deniedMcpServers` 列表检查用户的 `claude_desktop_config.json` 服务器和桌面扩展，但在 Chat 或 Cowork 中不会。需要 Claude Desktop v5.1231.0 或更高版本。

要在 Chat 和 Cowork 中也检查 `claude_desktop_config.json` 服务器，或仅在本地 Code 标签页会话中应用拒绝列表，请设置 [`desktopMcpServersListScope` 设置](https://code.claude.com/docs/en/settings-reference#desktopmcpserverslistscope)。

要让你的列表覆盖这些服务器，请同时执行以下两项：

* 要允许服务器，请用 `serverCommand` 条目[匹配它](#how-a-server-is-evaluated)，或者如果你的允许列表没有 `serverCommand` 条目，则用 `serverName` 条目。要拒绝服务器，可使用任一类型的条目
* 在[排名最高](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)的托管设置来源中设置你的列表和 [`allowManagedMcpServersOnly`](#restrict-the-allowlist-to-managed-settings-only)。Claude Desktop 不会从 [`policyHelper`](https://code.claude.com/docs/en/settings-reference#policyhelper)或网关策略读取它们

在 Claude Desktop 获取[服务器托管](https://code.claude.com/docs/en/server-managed-settings.md)列表之前启动的会话可能会获得这些列表所阻止的服务器。

## 限制如何呈现给用户

有关部署 `managed-mcp.json` 且会话同时有 `--mcp-config` 服务器时用户在启动时看到的内容，请参阅[使用 managed-mcp.json 进行独占控制](#exclusive-control-with-managed-mcp-json)。

下表显示在其他情况下用户看到的内容：

| 限制 | 用户看到的内容 |
| :- | :- |
| `managed-mcp.json` 存在且用户运行 `claude mcp add` | `Cannot add MCP server: enterprise MCP configuration is active and has exclusive control over MCP servers` |
| `managed-mcp.json` 存在且原本可以运行 Claude in Chrome 的用户运行 `claude --chrome` | Claude Code 在启动时退出，并显示 `Claude in Chrome is blocked by your organization's managed MCP configuration (managed-mcp.json). An administrator can allow it with allowClaudeInChromeWithManagedMcp in device policy.` |
| 服务器在拒绝列表中且用户运行 `claude mcp add` | `Cannot add MCP server "<name>": server is explicitly blocked by enterprise policy` |
| 服务器不在允许列表中且用户运行 `claude mcp add` | `Cannot add MCP server "<name>": not allowed by enterprise policy` |
| [`strictPluginOnlyCustomization`](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomization) 为 `true` 或包含 `mcp`，且用户运行 `claude mcp add` | [`Cannot add MCP server: your organization's managed settings allow only MCP servers that plugins provide`](https://code.claude.com/docs/en/errors#cannot-add-mcp-server-when-managed-settings-allow-only-plugin-servers) |
| [Enterprise Admin Console](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code)中的 **Allow local MCP servers** 开关关闭，且用户在 Claude Code v2.1.335 或更高版本上运行 `claude mcp list` | `Your organization blocks MCP servers that run on this computer unless your admin allows them.` |
| 用户对来自 `managedMcpServers` 的服务器运行 `claude mcp remove` | `MCP server "<name>" is provided by your organization (managed settings) and cannot be removed locally.` |
| `managed-mcp.json` 在终端会话打开时生效 | 以 `Your organization now manages MCP servers on this computer` 开头的通知 |
| 先前配置的服务器现在被策略阻止 | 该服务器从 `/mcp` 和 `claude mcp list` 中消失 |
| 服务器在会话运行期间变为被阻止，且用户选择 **Reconnect** 或在 `/mcp` 中重新开启它 | [`MCP server <name> is blocked by enterprise managed policy`](https://code.claude.com/docs/en/errors#mcp-server-is-blocked-by-enterprise-managed-policy) |

当服务器悄无声息地消失时，用户得不到任何表明原因是策略的信号，因此在你推出新限制时，请告知受影响的用户哪些服务器被阻止。

## 监控 MCP 使用情况

当你配置 [OpenTelemetry 导出](https://code.claude.com/docs/en/monitoring-usage.md)时，Claude Code 可以记录用户调用哪些 MCP 服务器和工具。设置 `OTEL_LOG_TOOL_DETAILS=1` 以在工具事件中以及[成本和 token 计数器](https://code.claude.com/docs/en/monitoring-usage.md#cost-counter)上包含 MCP 服务器和工具名称，然后在你的收集器中聚合它们，以查看用户实际连接哪些服务器。请参阅[监控](https://code.claude.com/docs/en/monitoring-usage.md)设置导出器并获取完整事件模式。

## 配置摘要

本页介绍的每个文件和设置、它控制什么以及如何下发：

| 表面 | 控制什么 | 位于何处 | 如何下发 |
| :- | :- | :- | :- |
| `managed-mcp.json` | 固定服务器集、独占控制 | 系统路径：`/Library/Application Support/ClaudeCode/`、`/etc/claude-code/` 或 `C:\Program Files\ClaudeCode\` | MDM、GPO、机群管理，或任何具有管理员权限的进程。不能通过服务器托管设置设置 |
| `managedMcpServers` | 向每位用户提供、与其自有服务器并存的远程服务器 | 仅托管设置来源；该设置在其他位置无效 | [托管设置来源](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices)：服务器托管设置、网关策略、`managed-settings.json`、MDM 描述文件或 HKLM 注册表 |
| `allowedMcpServers` | 允许服务器的允许列表 | 任何[设置作用域](https://code.claude.com/docs/en/settings.md#where-settings-live)；[服务器如何被评估](#how-a-server-is-evaluated)说明来自多个作用域和托管来源的列表如何合并 | 如需强制执行，使用[托管设置来源](https://code.claude.com/docs/en/admin-setup.md#decide-how-settings-reach-devices)：服务器托管设置、`managed-settings.json`、MDM 描述文件或注册表 |
| `deniedMcpServers` | 被阻止服务器的拒绝列表 | 任何设置作用域；[服务器如何被评估](#how-a-server-is-evaluated)说明来自多个作用域和托管来源的列表如何合并 | 同 `allowedMcpServers` |
| `allowManagedMcpServersOnly` | 将允许列表锁定为仅托管来源 | 仅托管设置来源；[从每个管理员来源读取的键](https://code.claude.com/docs/en/managed-settings.md#keys-read-from-every-admin-source)说明哪些托管来源可以开启它。该设置在其他作用域无效 | 同 `allowedMcpServers` |
| `desktopMcpServersListScope` | [这两个列表在何处](#local-servers-in-claude-desktop)适用于用户添加到 Claude Desktop 的服务器 | 仅托管设置来源；其[参考条目](https://code.claude.com/docs/en/settings-reference.md#desktopmcpserverslistscope)说明是哪些 | 同 `allowedMcpServers` |
| `allowClaudeInChromeWithManagedMcp` | 允许内置 Claude in Chrome 服务器与 `managed-mcp.json` 并存运行 | 仅设备上的托管设置：MDM 描述文件、HKLM 注册表或 `managed-settings.json`。服务器托管设置和用户可写来源无效 | MDM、GPO、机群管理，或任何具有管理员权限的进程 |
| `allowAllClaudeAiMcps` | 加载 Claude Code 自行获取的 claude.ai 连接器，与 `managed-mcp.json` 并存。[运行云会话的主机上的 `managed-mcp.json` 仍会抑制该会话的连接器](#allow-claude-ai-connectors-alongside-the-managed-set) | 仅托管设置来源；该设置在其他位置无效 | 同 `allowedMcpServers` |

## 相关资源

* [决定要强制执行什么](https://code.claude.com/docs/en/admin-setup.md#decide-what-to-enforce)：MCP 限制与权限规则、沙箱及其他管理控制
* [通过 MCP 将 Claude Code 连接到工具](https://code.claude.com/docs/en/mcp.md)：完整的 MCP 参考，包括传输、作用域和身份验证
* [设置](https://code.claude.com/docs/en/settings.md)：设置层级以及托管设置如何优先
* [服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)：从 claude.ai 管理控制台下发 `allowedMcpServers` 和 `deniedMcpServers`
* [安全](https://code.claude.com/docs/en/security.md)：这些控制所防范的威胁模型
* [Claude Enterprise 管理员指南](https://claude.com/resources/tutorials/claude-enterprise-administrator-guide)：SSO、SCIM、席位管理以及上线手册
