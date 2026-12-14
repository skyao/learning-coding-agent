---
title: "Codex 文档：Model Context Protocol（MCP）"
linkTitle: "MCP"
date: 2026-12-04
originalTitle: "Model Context Protocol"
sourceUrl: "https://learn.chatgpt.com/docs/extend/mcp"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。示意图下载到 images/。已翻译。

**内容摘要**：页面分两条路径：用 Plugin Creator 与 Sites 构建封装 MCP 连接的插件（示例为 Support Ticket Lookup，含创建、连接、发布安装、使用四步，并给出 GPT 自定义 action 的迁移步骤），以及把现有 MCP 服务器接入各端。ChatGPT 桌面应用、Codex CLI 和 IDE 扩展共享同一份 MCP 配置，支持 STDIO 与 Streamable HTTP 服务器，认证含 bearer token、OAuth（含 CIMD 与 DCR）和 ChatGPT 会话认证，并读取服务器的 `instructions` 字段。配置在 `~/.codex/config.toml` 或项目级 `.codex/config.toml` 的 `[mcp_servers.<server-name>]` 表中，列出 `startup_timeout_sec`（默认 10）、`tool_timeout_sec`（默认 60）、工具白名单黑名单、审批模式等选项，以及 OAuth 预注册客户端与回调 URL 的选择规则；另有 `codex mcp add`、`codex mcp login` 等命令和常用 MCP 服务器清单。

**保留理由**：MCP 配置项、OAuth 回调规则与企业插件构建路径的完整官方参考，覆盖了其他篇只是顺带提到的 MCP 细节。

---

Model Context Protocol（MCP）让 ChatGPT 和 Codex 能够使用来自其他系统的工具和信息。MCP 服务器描述可用的工具并处理对这些工具的请求——例如查询一张工单或检索文档。

选择适合你任务的方式：

- **构建连接**：使用 [Plugin Creator 和 Sites](#build-an-mcp-plugin)为你的团队系统创建一个插件（plugin）。
- **使用现有服务器**：[把它接入 ChatGPT 或 Codex](#connect-an-existing-mcp-server)，Web、桌面应用、CLI 和 IDE 各有安装选项。

![关于工单 123 的提问从 ChatGPT 经 MCP 服务器传到工单系统。结果经服务器返回，ChatGPT 报告该工单处于打开状态。](images/img-01-9bb5fe.webp)

_示例：在你的团队的支持系统中查询一张工单。_

插件把 MCP 连接打包，供 ChatGPT 使用。插件还可以包含带可复用指令的技能。如果你只需要指令，见[构建插件](https://learn.chatgpt.com/docs/build-plugins)。

## 用 Plugin Creator 和 Sites 构建 MCP 插件

用 Plugin Creator 创建和编辑插件，用 [Sites](https://help.openai.com/en/articles/20001547-hosting-a-plugin-with-chatgpt-sites)托管它的 MCP 服务器。

### 开始之前

先查看[插件目录](https://chatgpt.com/plugins)。如果你需要新的连接，请收集你的系统的 API 文档和一种已获批准的连接方式。需要帮助时询问系统所有者。

下面的示例创建一个 **Support Ticket Lookup** 插件。把 **[ticketing system]** 替换为你的系统名称。

<ToggleSection title="使用 ChatGPT Enterprise？" open>

请你的工作区所有者或管理员检查 **Workspace settings → Permissions & roles**：

- **Use plugins**，以创建、编辑和使用插件。编辑还要求对该插件有编辑权限。
- **Sites** 访问权限，以创建和发布你的 Site。
- 为发布由 MCP 支持的插件的 Site 所有者提供 **Upload plugins** 和 **Create plugins with MCPs**。

**Use plugins** 默认开启；两项 MCP 发布权限默认关闭。见 [Sites 访问](https://help.openai.com/en/articles/20001338-managing-chatgpt-sites-for-your-workspace)和[插件权限](https://help.openai.com/en/articles/20001547-hosting-a-plugin-with-chatgpt-sites)。

</ToggleSection>

### 1. 创建插件

新建一个 Work 任务，选择 **@Plugin Creator**，并附上你的 API 文档。描述任务：

**创建你的插件：**

```text
Create a Support Ticket Lookup plugin with an MCP server hosted on Sites, using the attached [ticketing system] API docs. Let me look up a ticket's status, owner, and latest update by ticket number. Make it read-only and tell me what's needed to connect it.
```

API 访问权限还没安排好？先让 Plugin Creator 使用示例数据。

### 2. 连接你的系统

在同一对话中，让 Plugin Creator 把服务器连接到你的系统的 API，并带你完成登录。使用你组织批准的认证方式，并让密码、API 密钥和其他机密不要出现在聊天中。

需要帮助？把 Plugin Creator 对话和 API 文档发给你系统的所有者或开发者，以便他们帮助设置访问权限。

<ToggleSection title="连接与托管细节">

Sites 负责 ChatGPT 与你的 MCP 服务器之间的登录。你的服务器仍然需要与你的系统的 API 建立已获批准的连接，该连接决定它能访问哪些记录和操作。

若使用其他宿主，请按[构建 MCP 服务器](https://developers.openai.com/plugins/build/mcp-server)操作，然后[连接并测试你的插件](https://developers.openai.com/plugins/deploy/connect-chatgpt)。登录设置见[认证指南](https://developers.openai.com/plugins/build/auth)。

</ToggleSection>

### 3. 发布并安装

让 Plugin Creator 用 Sites 发布服务器，并把插件链接给你，同时保留你当前的访问设置。[Site 所有者必须发布](https://learn.chatgpt.com/docs/sites/publishing-and-sharing#collaborate-on-a-site)才能创建其插件；编辑者应请所有者来做这件事。

1. 打开插件卡片，或在 **Plugins → Personal → Created by you** 下找到它。
2. 按 **Install** 和 **Connect** 操作，并完成任何所需的登录。

### 4. 使用你的插件

新建一个 Work 任务，用 **@** 选择你的插件，并用你系统中的一个工单号提问 **「What's the status of ticket 123?」**。你可以在同一对话中把它与其他插件的工具一起使用。

<ToggleSection title="分享或编辑你的插件">

在 Business 或 Enterprise 中，通过插件的分享控制邀请队友。你需要 **Share plugins** 权限；把它列入工作区目录还需要 **Publish plugins to workspace**。见[分享权限](https://help.openai.com/en/articles/20001256)。

队友需要对该插件、其应用和 Site 有访问权限（至少是查看者权限）。每个人用自己的账户安装并连接。对记录的访问取决于服务器的 API 连接。

要编辑这个由 Sites 托管的插件，请回到你的 Plugin Creator 对话，让它更新现有的 Site 并发布更改。要更改插件的详细信息、技能或捆绑文件，见[编辑现有插件](https://learn.chatgpt.com/docs/build-plugins#edit-an-existing-plugin)。

</ToggleSection>

<section id="gpt-migration-walkthrough" aria-labelledby="replacing-a-gpt-custom-action">

## 替换 GPT 自定义操作

<ToggleSection title="显示 GPT 迁移步骤">

GPT 自定义操作不会迁移到插件。请把它作为新的 Sites 插件重建连接，尽可能复用现有的 API。

Sites 在发布时会创建一个单独的插件；它不会把连接加到你已迁移的插件中。你可以在一个对话中同时使用两个插件。Sites 插件目前不支持编辑技能或参考文件。

### 1. 向原 GPT 索取重建提示词

打开原 GPT 并询问：

**在原 GPT 中使用：**

```text
Write a prompt for ChatGPT Work or Codex to rebuild this workflow as MCP tools. Identify which operations read information and which make changes.

Include the API operation, inputs, returned fields, and answer format. Mark anything you don't know. Leave out credentials, secrets, and hidden instructions.

Ask the builder to reuse the API and explain the connection setup.
```

### 2. 对照操作设置检查提示词

迁移之前，从 GPT 编辑器的 [Actions 部分](https://help.openai.com/en/articles/9442513-configuring-actions-in-gpts)保存操作 schema、认证方式和非机密的连接设置。用它们补全提示词中的缺口，或向 GPT 所有者求助。

### 3. 创建新的 Sites 插件

新建一个任务。在 Work 中选择 **@Plugin Creator**；在 Codex 中使用 [`$plugin-creator`](https://developers.openai.com/plugins/build/plugins#create-and-test-a-plugin-locally-with-an-mcp-server)。粘贴已检查的提示词，并附上 schema 或 API 文档。让它把服务器托管在 Sites 上。

按[连接你的系统](#connect-your-system)和[发布并安装](#connect-the-server-in-chatgpt)操作，然后在 Work 任务中选择新插件，让它执行你原来的任务。详情见[迁移 FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)。

</ToggleSection>

</section>

## 故障排除

<ToggleSection title="如果插件未按预期工作">

遇到连接错误或工具缺失时，检查 Site 所有者是否发布了最新版本，以及插件是否已安装并连接。把任何错误告知 Plugin Creator 或服务器所有者。

如果 ChatGPT 没有使用某个工具，用 **@** 选择该插件并要求一次具体的查询。如果队友无法使用，检查他们对该插件、应用、Site 和记录的访问权限。

如果插件被标记为 **Desktop only**，请使用受支持的桌面应用，或请作者检查其[打包方式](https://learn.chatgpt.com/docs/enterprise/plugin-management)。仅有远程 MCP 服务器并不会让插件兼容 Web。

</ToggleSection>

## 连接现有 MCP 服务器

ChatGPT Web 通过插件使用远程 MCP 工具。如果你已有服务器，请按[连接并测试你的插件](https://developers.openai.com/plugins/deploy/connect-chatgpt)操作。本地 Codex 客户端也可以直接连接 MCP 服务器并共享其配置。

选择你使用的端，查看它的设置与配置选项。

<a id="supported-mcp-features"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

ChatGPT 桌面应用、Codex CLI 和 IDE 扩展支持 MCP 服务器，并在同一个 Codex 宿主上共享 MCP 配置。

下面支持的服务器功能适用于在 Codex 宿主上配置的 MCP 服务器。托管插件的工具可能具有不同的能力。

## 支持的 MCP 功能

- **STDIO 服务器**：作为本地进程运行的服务器（由命令启动）。
  - 环境变量
- **Streamable HTTP 服务器**：通过地址访问的服务器。
  - Bearer token 认证
  - OAuth 认证，包括客户端 ID 元数据文档（Client ID Metadata Documents，CIMD）和动态客户端注册（Dynamic Client Registration，DCR）
  - 面向受信任第一方服务器的 ChatGPT 会话认证
- **服务器指令**：Codex 读取初始化期间返回的 MCP `instructions` 字段，并把它作为服务器级指导与服务器的工具一起使用。

如果你为 Codex 构建或维护 MCP 服务器，请用 `instructions` 说明跨工具的工作流、约束和适用于整个服务器的速率限制。让前 512 个字符自成一体，以便 Codex 决定如何使用该服务器时能获得最重要的指导。

## 将 Codex 连接到 MCP 服务器

Codex 把 MCP 配置与其他 Codex 配置设置一起存放在 `config.toml` 中。默认是 `~/.codex/config.toml`，但你也可以用 `.codex/config.toml` 把 MCP 服务器限定到某个项目（仅限受信任项目）。

ChatGPT 桌面应用、Codex CLI 和 IDE 扩展共享这份配置。配置好 MCP 服务器后，你可以在这些客户端之间切换，无需重新设置。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 在 ChatGPT 桌面应用中配置

1. 打开 **Settings**，然后选择 **MCP servers**。
2. 选择 **Add server**。
3. 输入名称，选择 **STDIO** 或 **Streamable HTTP**，并提供服务器的命令或 URL。
4. 保存服务器，然后选择 **Restart**。

服务器列表显示哪些服务器已启用、哪些需要 OAuth。当 OAuth 服务器要求登录时，选择 **Authenticate**。在撰写框中输入 `/mcp` 可查看已连接的服务器。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

## 在 ChatGPT Web 中使用由 MCP 支持的工具

在其他设备上通过 Work Cloud 的本地计算机访问（Local computer access）继续对话，不会安装插件，也不会授予对已连接账户的访问权限。

在 Work Cloud 的本地计算机访问中，Agent Security 里的企业 `mcp_servers` TOML 要求适用于本地执行器。云容器保留 Work Cloud 策略。本地 MCP 服务器和传输在云中可能不可用；请分别检查连接性和认证。

关于 Work Cloud 本地计算机访问中的企业 hook：

- **企业 hook。** 在你的工作区启用的情况下，Work Cloud 的本地计算机访问支持管理员定义的 MCP hook，它们在云协调器（编排器）上针对受支持的生命周期和工具事件运行。命令 hook 以及来自本地配置或插件的 hook 在云编排下不受支持，即使工具在本地执行。
- **审计。** 依赖这些 hook 之前，请测试回调连接、确认它收到的事件，并检查失败如何影响任务。MCP hook 不提供完整的 Compliance API 审计轨迹。
- **限制：** 命令 hook 以及来自本地配置或插件的 hook 在云编排下不受支持，即使工具在本地执行。消费者在此功能中没有 hook 支持。当编排和执行都在本地时，现有受支持的 hook 在仅本地的 Work 和 Codex 线程中继续工作。管理员仍可在 Agent Security 中为这些工作流配置受支持的托管 hook。

支持范围见 [Hooks](https://learn.chatgpt.com/docs/hooks) 和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

在托管的 ChatGPT Work 聊天中，安装[插件](https://learn.chatgpt.com/docs/plugins)以使用它捆绑的连接器和远程 MCP 工具。安装后，Chat 和 Work 都可以使用这些工具。工作区管理员可以控制哪些插件和工具可用。

ChatGPT Web 不读取本地 Codex 配置文件，也不显示本地 Codex 命令菜单。打开 **Plugins** 标签页浏览和管理可用的工具。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

### 用 CLI 配置

#### 添加 MCP 服务器

```bash
codex mcp add <server-name> --env VAR1=VALUE1 --env VAR2=VALUE2 -- <stdio server-command>
```

例如，要添加 Context7（一个免费的开发者文档 MCP 服务器），可以运行以下命令：

```bash
codex mcp add context7 -- npx -y @upstash/context7-mcp
```

#### 其他 CLI 命令

运行 `codex mcp list` 查看已配置的服务器。要查看所有可用的 MCP 命令，运行 `codex mcp --help`。对于支持 OAuth 的服务器，运行 `codex mcp login <server-name>`。如果你使用的终端没有本地浏览器，运行 `codex mcp login <server-name> --no-browser`。在浏览器中打开打印出的授权 URL 并登录。把完整的重定向 URL 粘贴回终端，即使浏览器无法加载回调页面。

#### 终端界面（TUI）

在 `codex` TUI 中，用 `/mcp` 查看活动的 MCP 服务器。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

### 在 IDE 扩展中配置

1. 打开齿轮菜单，然后选择 **MCP servers**。
2. 选择 **Add server**。
3. 输入名称，选择 **STDIO** 或 **Streamable HTTP**，并提供服务器的命令或 URL。
4. 保存服务器，然后选择 **Restart extension**。

MCP 服务器列表显示哪些服务器已启用、哪些需要 OAuth。当 OAuth 服务器要求登录时，选择 **Authenticate**。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

### 用 config.toml 配置

如需更细粒度的控制，编辑 `~/.codex/config.toml` 或项目级的 `.codex/config.toml`。每个受支持的 MCP 选项的可搜索列表见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

在配置文件中用 `[mcp_servers.<server-name>]` 表配置每个 MCP 服务器。

</ContentModeSwitch>

<a id="stdio-servers"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

#### STDIO 服务器

- `command`（必填）：启动服务器的命令。
- `args`（可选）：传给服务器的参数。
- `env`（可选）：为服务器设置的环境变量。
- `env_vars`（可选）：允许并转发给服务器的环境变量。
- `cwd`（可选）：启动服务器时使用的工作目录。

`env_vars` 可以包含纯变量名，或带来源（source）的对象：

```toml
env_vars = ["LOCAL_TOKEN", { name = "REMOTE_TOKEN", source = "remote" }]
```

字符串条目和 `source = "local"` 从 Codex 的本地环境读取。`source = "remote"` 从远程执行器环境读取，需要远程 MCP stdio。

</ContentModeSwitch>

<a id="streamable-http-servers"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

#### Streamable HTTP 服务器

- `url`（必填）：服务器地址。
- `auth`（可选）：在已配置的 bearer token 和授权头之后尝试的认证。使用 `oauth`（默认）以使用已存储的 MCP OAuth 凭据。使用 `chatgpt` 以对受信任的第一方 ChatGPT 来源使用当前 ChatGPT 会话，并以已存储的 OAuth 作为回退。
- `bearer_token_env_var`（可选）：在 `Authorization` 中发送的 bearer token 的环境变量名。
- `http_headers`（可选）：头名称到静态值的映射。
- `env_http_headers`（可选）：头名称到环境变量名的映射（值从环境读取）。
- `http_headers_helper`（可选）：本地命令，打印一个由头名称和字符串值组成的 JSON 对象，例如 `{"X-Auth": "temporary-token"}`。仅支持从本地环境建立的 HTTP MCP 连接；不支持 stdio 服务器或通过远程执行环境建立的连接。

Codex 会为该连接缓存 helper 提供的头。同一来源的 POST 返回 `401` 或 `403` 后，它刷新一次头，并且仅当 helper 返回了变化的值时才重试。显式的 bearer token 和 OAuth 凭据优先于 helper 提供的 `Authorization` 头。报告作用域不足的 OAuth `403` 响应不会触发 helper 刷新。

如果没有任何凭据来源可用，Codex 可以不经认证连接到该服务器。单独运行 `codex mcp login <server-name>` 可启动 MCP OAuth 登录。

#### 其他配置选项

- `environment_id` 选择 stdio 或 Streamable HTTP 服务器使用的环境。默认是 `local`。要通过远程执行器连接，请使用它注册的环境 ID。
- `startup_timeout_sec`（可选）：服务器启动的超时时间（秒）。默认：`10`。
- `tool_timeout_sec`（可选）：服务器运行工具的超时时间（秒）。默认：`60`。
- `enabled`（可选）：设为 `false` 可在不删除服务器的情况下禁用它。
- 设置 `required = true`，使该已启用的服务器未就绪时启动失败。默认情况下，`startup_readiness = "connection"` 要求有活动连接。设置 `startup_readiness = "catalog"`，让有效的缓存工具目录满足该要求。工具调用仍需要活动连接。
- `enabled_tools`（可选）：工具允许列表。
- `disabled_tools`（可选）：工具拒绝列表（在 `enabled_tools` 之后应用）。
- `default_tools_approval_mode`（可选）：此服务器工具的默认审批行为。支持的值为 `auto`、`prompt`、`writes` 和 `approve`。`writes` 模式会为未标记为只读的工具提示确认。
- `tools.<tool>.approval_mode`（可选）：按工具覆盖审批行为。
- `tools.<tool>.output_token_limit`（可选）：单个工具输出的正 token 预算，在标准的 20% 序列化余量之前计算。覆盖该工具对应的模型默认输出截断预算。

默认情况下，如果 Codex 已经拥有某个可选 stdio 服务器可用的工具列表，它可以等到第一次工具调用时再启动该服务器。如果你设置 `startup_readiness = "catalog"`，必需的 stdio 服务器也可以在首次使用时启动。没有缓存的工具列表时，Codex 会在线程启动时启动服务器。设置 `features.mcp_lazy_stdio_startup = false` 可让这些服务器随线程一起启动。

顶层设置 `mcp_optional_startup_grace_ms` 控制 Codex 在构建初始工具目录时为可选 MCP 服务器等待多久。它默认是 `1000` 毫秒。设为 `0` 则改为等待每个服务器的 `startup_timeout_sec`。必需的服务器仍使用其启动超时。

#### OAuth 客户端注册与回调

当你的授权服务器要求预注册 OAuth 客户端时，在添加 MCP 服务器时提供其客户端 ID：

```bash
codex mcp add example --url https://mcp.example.com --oauth-client-id my-client
```

对于机密客户端，还要传入 `--oauth-client-secret`。从环境变量读取该密钥：

```bash
codex mcp add example --url https://mcp.example.com --oauth-client-id my-client --oauth-client-secret "$MCP_CLIENT_SECRET"
```

此选项要求非空的客户端 ID 和密钥。Codex 把密钥保存为 `config.toml` 中的 `mcp_servers.example.oauth.client_secret`。请保持该文件私密，不要纳入版本控制。

注册 `codex mcp add` 打印出的确切回调 URL。当授权服务器声明支持 issuer 时，CLI 可以打印此 URL。

```text
OAuth callback URL: http://127.0.0.1/callback
```

对于此示例中的公共客户端，Codex 会把回调和客户端 ID 保存到 `config.toml`，供之后的登录使用：

```toml
[mcp_servers.example]
url = "https://mcp.example.com"

[mcp_servers.example.oauth]
client_id = "my-client"
callback_url = "http://127.0.0.1/callback"
```

新添加的预注册客户端只有在授权服务器声明 `authorization_response_iss_parameter_supported: true` 且在元数据中提供 `issuer` 时，才会使用稳定的回调。如果未声明 issuer 支持，Codex 会附加一个服务器特定的回调 ID，例如 `http://127.0.0.1/callback/XuuuHAzzHOni`.
没有保存回调的现有客户端继续使用其回调 ID 特定的重定向。

登录期间，回调的选择取决于 OAuth 配置和授权服务器元数据：

| OAuth 配置 | Issuer 支持 | 使用的回调 |
| ------------------------------------------------------------------ | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `callback_url` 且无 `client_id` | 支持 | 客户端注册使用所配置的回调。 |
| `callback_url` 且无 `client_id` | 不支持 | 客户端注册使用所配置的回调，并附加服务器特定的回调 ID。 |
| `client_id` 和 `callback_url` | 支持 | 复用所配置的回调；授权响应必须包含匹配的 `iss`。 |
| `client_id` 和以正确回调 ID 结尾的 `callback_url` | 不支持 | 原样复用所配置的回调。 |
| `client_id` 和缺少正确回调 ID 的 `callback_url` | 不支持 | 忽略所配置的回调。Codex 使用 `mcp_oauth_callback_url`（未设置时为 `http://127.0.0.1/callback`），并附加回调 ID。 |
| `client_id` 且未配置 `callback_url` | 支持或不支持 | Codex 使用全局或默认回调，并附加服务器特定的回调 ID。 |

回退不会修改已存储的回调 URL。Codex 从 MCP 服务器 URL（包括其路径和查询字符串）派生回调 ID。相同的选择规则适用于自动登录和显式登录。

当你需要自定义回调路径或远程 Devbox 入口 URL 时，设置 `mcp_oauth_callback_url`。新添加的预注册客户端在其提供方支持 issuer 标识时原样使用该 URL。否则，它们使用所配置的 URL 并附加服务器特定的回调 ID。始终注册 `codex mcp add` 显示的确切回调。

对于没有显式端口的 `http://127.0.0.1` 回调，Codex 会在它显示和存储的 URL 中省略监听端口，然后在授权期间插入活动的监听端口。此替换不适用于 `localhost`、IPv6 主机、HTTPS URL 或已包含端口的回调。授权服务器必须按 [RFC 8252 第 7.3 节](https://www.rfc-editor.org/rfc/rfc8252#section-7.3)接受可变的环回端口。

设置 `mcp_oauth_callback_port` 可选择固定的全局监听端口，或设置 `mcp_servers.<server-name>.oauth.callback_port` 为单个服务器覆盖它。回调 URL 中的显式端口不会配置监听器。对于直接的环回回调，使用不带显式端口的 `http://127.0.0.1`，或为回调 URL 和监听器配置相同的显式端口。经代理的回调可以有意识地使用与本地监听端口不同的外部 URL 端口。本地回调 URL 绑定到本地接口；非本地回调 URL 绑定到 `0.0.0.0`。

Codex 在交换授权码之前验证任何返回的 `iss`。`iss` 不匹配时总是拒绝该响应。当声明了 issuer 支持时，缺少 `iss` 也会拒绝。这两种失败都不会交换授权码，也不会回退到另一个回调。回调 URL 格式错误，或声明了 issuer 支持但元数据中没有 issuer，也仍是硬性失败。见[认证用户](https://developers.openai.com/plugins/build/auth)。

在 `config.toml` 中设置 `mcp_servers.<server-name>.scopes` 可选择某个服务器的 OAuth 作用域。要为一次登录覆盖它们，运行 `codex mcp login <name> --scopes read,write`。如果两者都未设置，Codex 请求服务器初始 `WWW-Authenticate` 质询中的作用域。如果质询省略了作用域，Codex 在可用时使用受保护资源元数据中声明的作用域。

空列表（`scopes = []`）仍允许 OAuth 库选择作用域。当授权服务器支持时，该库还可以添加 `offline_access`。

#### OAuth 客户端注册

Codex 支持 [OAuth 客户端 ID 元数据文档（CIMD）](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/)和动态客户端注册（DCR）。默认情况下，当授权服务器声明 `client_id_metadata_document_supported: true`、在 `token_endpoint_auth_methods_supported` 中包含 `none`，且回调使用受支持的环回 URL 时，Codex 自动选择 CIMD。否则，Codex 在可用时使用 DCR。已配置的 OAuth 客户端 ID 总是优先，并跳过客户端注册。

对于没有绑定 issuer 响应的 CIMD，Codex CLI 使用 ChatGPT 托管的、特定于该 MCP 服务器的元数据文档：

```text
https://chatgpt.com/oauth/codex/<callback_id>/client.json
```

Codex 从 MCP 服务器 URL 派生 `<callback_id>`，并把它包含在环回重定向 URI 中，例如 `http://127.0.0.1:<port>/callback/<callback_id>`。该元数据文档注册匹配的、不带端口的环回 URI。授权服务器必须按 [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252.html#section-7.3) 的要求，在精确匹配主机和路径的同时接受登录时选择的端口。自定义回调主机、路径或查询参数需要 DCR 或已配置的 OAuth 客户端 ID。

Codex CLI 还支持一个稳定的共享 CIMD 文档：

```text
https://chatgpt.com/oauth/codex/client.json
```

当授权服务器声明 `authorization_response_iss_parameter_supported: true`、在其元数据中提供有效的 `issuer`，并在授权响应中包含匹配的 `iss` 时，Codex CLI 使用该稳定文档和共享的 `/callback` 路径。没有绑定 issuer 响应的服务器使用回调特定的文档。

要为一次 CLI 登录选择注册方式，使用 `--oauth-client-registration`：

```bash
codex mcp login <server-name> --oauth-client-registration cimd
codex mcp login <server-name> --oauth-client-registration dcr
```

默认是 `auto`。注册选择只适用于当前登录，不会存入 `config.toml`。

#### config.toml 示例

```toml
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]
env_vars = ["LOCAL_TOKEN"]

[mcp_servers.context7.env]
MY_ENV_VAR = "MY_ENV_VALUE"
```

```toml
# Optional MCP OAuth callback overrides (used by `codex mcp login`)
mcp_oauth_callback_port = 5555
mcp_oauth_callback_url = "https://devbox.example.internal/callback"
```

```toml
[mcp_servers.figma]
url = "https://mcp.figma.com/mcp"
bearer_token_env_var = "FIGMA_OAUTH_TOKEN"
http_headers = { "X-Figma-Region" = "us-east-1" }
```

```toml
[mcp_servers.chrome_devtools]
url = "http://localhost:3000/mcp"
enabled_tools = ["open", "screenshot"]
disabled_tools = ["screenshot"] # applied after enabled_tools
default_tools_approval_mode = "prompt"
startup_timeout_sec = 20
tool_timeout_sec = 45
enabled = true

[mcp_servers.chrome_devtools.tools.open]
approval_mode = "approve"
output_token_limit = 30000
```

### 插件提供的 MCP 服务器

已安装的插件可以在其插件清单中捆绑 MCP 服务器。这些服务器由插件启动，因此用户配置不设置它们的传输命令。用户配置仍可在 `plugins.<plugin>.mcp_servers.<server>` 下控制开关状态和工具策略。

```toml
[plugins."sample@test".mcp_servers.sample]
enabled = true
default_tools_approval_mode = "prompt"
enabled_tools = ["read", "search"]

[plugins."sample@test".mcp_servers.sample.tools.search]
approval_mode = "approve"
```

插件提供的 HTTP MCP 服务器还可以在 `.mcp.json` 中声明 OAuth 设置。插件清单使用 camelCase 字段名 `clientId`、`callbackUrl` 和 `callbackPort`：

```json
{
  "mcpServers": {
    "sample": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "clientId": "my-pre-registered-client",
        "callbackUrl": "http://127.0.0.1/callback/registered"
      }
    }
  }
}
```

插件提供的 MCP 服务器遵循与其他 MCP 服务器相同的回调选择规则。如果插件提供了 `clientId`、其提供方不支持绑定 issuer 的回调，且 `callbackUrl` 缺少服务器特定的回调 ID，Codex 会在登录时忽略该 URL，改用 `mcp_oauth_callback_url`（未设置时为 `http://127.0.0.1/callback`），并附加回调 ID。所配置的 `callbackUrl` 保持不变。

插件的 `oauth.callbackPort` 覆盖全局 `mcp_oauth_callback_port`；如果两者都未设置，Codex 选择一个临时端口。嵌入在 `callbackUrl` 中的端口不会选择监听端口。对于使用固定端口的直接环回回调，把两个值配置为一致：

```json
{
  "callbackUrl": "http://127.0.0.1:4321/callback/registered",
  "callbackPort": 4321
}
```

对于远程入口或其他代理，当代理转发到所配置的监听器时，回调 URL 端口和本地监听端口可以有意识地不同。

## 有用的 MCP 服务器示例

MCP 服务器列表在不断增加。以下是几个常见的：

- [OpenAI Docs MCP](https://developers.openai.com/learn/docs-mcp)：搜索和阅读 OpenAI 开发者文档。
- [Context7](https://github.com/upstash/context7)：连接最新的开发者文档。
- Figma [Local](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/) 和 [Remote](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)：访问你的 Figma 设计。
- [Playwright](https://www.npmjs.com/package/@playwright/mcp)：用 Playwright 控制和检查浏览器。
- [Chrome Developer Tools](https://github.com/ChromeDevTools/chrome-devtools-mcp/)：控制和检查 Chrome。
- [Sentry](https://docs.sentry.io/product/sentry-mcp/#codex)：访问 Sentry 日志。
- [GitHub](https://github.com/github/github-mcp-server)：管理 `git` 之外超出其能力的 GitHub 功能（例如拉取请求和议题）。

</ContentModeSwitch>
