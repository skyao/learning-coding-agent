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
collectedAt: 2026-12-15
tags: [扩展机制]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：把 ChatGPT Work 改为 ChatGPT（Work task、Work 中的提示词与插件使用说明），并将 MCP 示例图链接改回已存档的本地图片；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。示意图下载到 images/。已翻译。

**内容摘要**：页面分两条路径：用 Plugin Creator 与 Sites 构建封装 MCP 连接的插件（示例为 Support Ticket Lookup，含创建、连接、发布安装、使用四步，并给出 GPT 自定义 action 的迁移步骤），以及把现有 MCP 服务器接入各端。ChatGPT 桌面应用、Codex CLI 和 IDE 扩展共享同一份 MCP 配置，支持 STDIO 与 Streamable HTTP 服务器，认证含 bearer token、OAuth（含 CIMD 与 DCR）和 ChatGPT 会话认证，并读取服务器的 `instructions` 字段。配置在 `~/.codex/config.toml` 或项目级 `.codex/config.toml` 的 `[mcp_servers.<server-name>]` 表中，列出 `startup_timeout_sec`（默认 10）、`tool_timeout_sec`（默认 60）、工具白名单黑名单、审批模式等选项，以及 OAuth 预注册客户端与回调 URL 的选择规则；另有 `codex mcp add`、`codex mcp login` 等命令和常用 MCP 服务器清单。

**保留理由**：MCP 配置项、OAuth 回调规则与企业插件构建路径的完整官方参考，覆盖了其他篇只是顺带提到的 MCP 细节。

---

模型上下文协议（Model Context Protocol，MCP）

MCP 让 ChatGPT 和 Codex 能够使用其他系统中的工具和信息。MCP 服务器（MCP server）描述可用的工具并处理这些工具的请求——例如，查询工单或获取文档。

选择适合你任务的路径：

- **构建连接：** 使用 [Plugin Creator 和 Sites](#build-an-mcp-plugin) 为团队的系统创建一个插件。
- **使用现有服务器：** [将其连接到 ChatGPT 或 Codex](#connect-an-existing-mcp-server)，提供针对网页版、桌面端、CLI 和 IDE 的设置选项。

![关于工单 123 的问题从 ChatGPT 经由 MCP 服务器传到工单系统。结果经由服务器返回，ChatGPT 报告该工单处于打开状态。](images/img-01-9bb5fe.webp)

_示例：在团队的支持系统中查看一张工单。_

插件（plugin）把 MCP 连接打包，以便在 ChatGPT 中使用。插件还可以包含带可复用指令的 skill（技能）。如果你只需要指令，请参阅[构建插件](https://learn.chatgpt.com/docs/build-plugins)。

## 使用 Plugin Creator 和 Sites 构建 MCP 插件

使用 Plugin Creator 创建和编辑你的插件，并使用 [Sites](https://help.openai.com/en/articles/20001547-hosting-a-plugin-with-chatgpt-sites) 托管其 MCP 服务器。

### 开始之前

先查看[插件目录](https://chatgpt.com/plugins)。如果你需要新的连接，请收集系统的 API 文档和经批准的方式进行连接。需要帮助时，请询问系统所有者。

下面的示例创建一个 **Support Ticket Lookup** 插件。将 **[ticketing system]** 替换为你系统的名称。

<ToggleSection title="使用 ChatGPT Enterprise？" open>

请让你的工作区所有者或管理员检查 **工作区设置 → 权限与角色**：

- **使用插件**：用于创建、编辑和使用插件。编辑插件还需要拥有该插件的编辑权限。
- **Sites** 访问权限：用于创建和发布你的 Site。
- **上传插件** 和 **使用 MCP 创建插件**：供发布由 MCP 支持的插件的 Site 所有者使用。

**使用插件** 默认开启；两项 MCP 发布权限默认关闭。参见 [Sites 访问权限](https://help.openai.com/en/articles/20001338-managing-chatgpt-sites-for-your-workspace) 和[插件权限](https://help.openai.com/en/articles/20001547-hosting-a-plugin-with-chatgpt-sites)。

</ToggleSection>

### 1. 创建插件

开始一个 ChatGPT 对话，选择 **@Plugin Creator**，并附上你的 API 文档。描述任务：

**创建你的插件：**

```text
Create a Support Ticket Lookup plugin with an MCP server hosted on Sites, using the attached [ticketing system] API docs. Let me look up a ticket's status, owner, and latest update by ticket number. Make it read-only and tell me what's needed to connect it.
```

还在安排 API 访问？先让 Plugin Creator 暂时使用示例数据。

### 2. 连接你的系统

在同一对话中，请 Plugin Creator 将服务器连接到你的系统 API，并带你完成登录。使用你组织批准的身份验证方法，并让密码、API 密钥和其他机密远离聊天。

需要帮助？把 Plugin Creator 对话和 API 文档发给系统所有者或开发者，让他们帮助你设置访问。

<ToggleSection title="连接与托管详情">

Sites 处理 ChatGPT 与你的 MCP 服务器之间的登录。你的服务器仍然需要与你的系统 API 建立经批准的连接，这决定了它可以访问哪些记录和执行哪些操作。

使用其他主机时，请遵循[构建 MCP 服务器](https://developers.openai.com/plugins/build/mcp-server)，然后[连接并测试你的插件](https://developers.openai.com/plugins/deploy/connect-chatgpt)。登录设置请参阅[身份验证指南](https://developers.openai.com/plugins/build/auth)。

</ToggleSection>

### 3. 发布并安装

请 Plugin Creator 使用 Sites 发布服务器并给你插件链接，同时保留你当前的访问设置。[Site 所有者必须执行发布](https://learn.chatgpt.com/docs/sites/publishing-and-sharing#collaborate-on-a-site)才能创建其插件；编辑者应请所有者执行此操作。

1. 打开插件卡片，或在 **插件 → 个人 → 由你创建** 下找到它。
2. 按照 **安装** 和 **连接** 操作，并完成任何所需的登录。

### 4. 使用你的插件

开始一个 ChatGPT 对话，用 **@** 选择你的插件，并使用你系统中的工单号询问 **「工单 123 的状态是什么？」**。你可以在同一对话中将其工具与其他插件一起使用。

<ToggleSection title="共享或编辑你的插件">

在 Business 或 Enterprise 中，通过插件的共享控件邀请队友。你需要 **共享插件** 权限；将其列入工作区目录还需要 **将插件发布到工作区** 权限。参见[共享权限](https://help.openai.com/en/articles/20001256)。

队友需要能够访问该插件、其应用以及 Site（至少是查看者访问权限）。每个人使用自己的账户安装和连接。对记录的访问取决于服务器的 API 连接。

要编辑这个由 Sites 托管的插件，请返回你的 Plugin Creator 对话，请它更新现有 Site 并发布更改。有关更改插件详情、技能或捆绑文件，请参阅[编辑现有插件](https://learn.chatgpt.com/docs/build-plugins#edit-an-existing-plugin)。

</ToggleSection>

<section id="gpt-migration-walkthrough" aria-labelledby="replacing-a-gpt-custom-action">

## 替换 GPT 自定义操作

<ToggleSection title="显示 GPT 迁移步骤">

GPT 自定义操作不会迁移到插件。请将其重新构建为新的 Sites 插件，尽可能复用现有 API。

Sites 在发布时会创建一个单独的插件；它不会把连接添加到你的已迁移插件中。你可以在一个对话中同时使用两个插件。Sites 插件目前不支持编辑技能或参考文件。

### 1. 向原始 GPT 索取重建提示词

打开原始 GPT 并询问：

**在原始 GPT 中使用：**

```text
Write a prompt for ChatGPT or Codex to rebuild this workflow as MCP tools. Identify which operations read information and which make changes.

Include the API operation, inputs, returned fields, and answer format. Mark anything you don't know. Leave out credentials, secrets, and hidden instructions.

Ask the builder to reuse the API and explain the connection setup.
```

### 2. 对照操作设置检查提示词

在迁移之前，从 GPT 编辑器的[操作（Actions）部分](https://help.openai.com/en/articles/9442513-configuring-actions-in-gpts)保存操作 schema、身份验证方法和非机密连接设置。用它们来填补提示词中的空白，或向 GPT 所有者寻求帮助。

### 3. 创建新的 Sites 插件

开始一个新任务。在 ChatGPT 中选择 **@Plugin Creator**。在 Codex 中，使用 [`$plugin-creator`](https://developers.openai.com/plugins/build/plugins#create-and-test-a-plugin-locally-with-an-mcp-server)。粘贴已审阅的提示词并附上 schema 或 API 文档。请它在 Sites 上托管服务器。

按照[连接你的系统](#connect-your-system)和[发布并安装](#connect-the-server-in-chatgpt)操作，然后在 ChatGPT 对话中选择新插件，请它执行你原来的任务。详情请参阅[迁移 FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)。

</ToggleSection>

</section>

## 故障排除

<ToggleSection title="如果插件未按预期工作">

遇到连接错误或缺少工具时，检查 Site 所有者是否发布了最新版本，以及插件是否已安装并连接。请把任何错误告知 Plugin Creator 或服务器所有者。

如果 ChatGPT 没有使用该工具，请用 **@** 选择该插件并要求具体的查询。如果队友无法使用它，请检查他们的插件、应用、Site 和记录访问权限。

如果插件标记为 **仅桌面端**，请使用受支持的桌面应用，或请作者检查其[打包方式](https://learn.chatgpt.com/docs/enterprise/plugin-management)。仅有一个远程 MCP 服务器并不能让插件兼容网页端。

</ToggleSection>

## 连接现有 MCP 服务器

ChatGPT 网页版通过插件使用远程 MCP 工具。如果你已有服务器，请遵循[连接并测试你的插件](https://developers.openai.com/plugins/deploy/connect-chatgpt)。本地 Codex 客户端也可以直接连接 MCP 服务器并共享其配置。

选择你的使用界面以查看其设置和配置选项。

<a id="supported-mcp-features"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

ChatGPT 桌面应用、Codex CLI 和 IDE 扩展支持 MCP 服务器，并在同一 Codex 主机上共享 MCP 配置。

下面支持的服务器功能适用于在 Codex 主机上配置的 MCP 服务器。托管的插件工具可能具有不同的能力。

## 支持的 MCP 功能

- **STDIO 服务器**：作为本地进程运行的服务器（由命令启动）。
  - 环境变量
- **Streamable HTTP 服务器**：通过某个地址访问的服务器。
  - Bearer token（持有者令牌）身份验证
  - OAuth 身份验证，包括 Client ID Metadata Documents（CIMD，客户端 ID 元数据文档）和 Dynamic Client Registration（DCR，动态客户端注册）
  - 针对受信任第一方服务器的 ChatGPT 会话身份验证
- **服务器指令**：Codex 读取初始化期间返回的 MCP `instructions` 字段，并将其与服务器的工具一起用作服务器范围的指导。

如果你为 Codex 构建或维护 MCP 服务器，请使用 `instructions` 说明跨工具的工作流、约束以及适用于整个服务器的速率限制。让前 512 个字符自成一体，使最重要的指导在 Codex 决定如何使用该服务器时可用。

## 将 Codex 连接到 MCP 服务器

Codex 将 MCP 配置与其他 Codex 配置设置一起存储在 `config.toml` 中。默认位置是 `~/.codex/config.toml`，但也可以用 `.codex/config.toml` 将 MCP 服务器限定在某个项目内（仅限受信任的项目）。

ChatGPT 桌面应用、Codex CLI 和 IDE 扩展共享此配置。一旦配置好 MCP 服务器，你就可以在这些客户端之间切换而无需重新设置。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 在 ChatGPT 桌面应用中配置

1. 打开 **设置**，然后选择 **MCP 服务器**。
2. 选择 **添加服务器**。
3. 输入名称，选择 **STDIO** 或 **Streamable HTTP**，并提供服务器的命令或 URL。
4. 保存服务器，然后选择 **重启**。

服务器列表会显示哪些服务器已启用，以及哪些需要 OAuth。当 OAuth 服务器需要登录时，选择 **身份验证**。在输入框中输入 `/mcp` 查看已连接的服务器。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

## 在 ChatGPT 网页版中使用基于 MCP 的工具

在另一台设备上使用 Work Cloud 的本地计算机访问（Local computer access）继续对话时，不会安装插件，也不会授予对已连接账户的访问权限。

在 Work Cloud 的本地计算机访问中，Agent Security 中的企业级 `mcp_servers` TOML 要求适用于本地执行器。云容器保留 Work Cloud 策略。本地 MCP 服务器和传输方式在云端可能不可用；请分别检查连接性和身份验证。

对于 Work Cloud 本地计算机访问中的企业级 hook（钩子）：

- **企业级钩子。** 在你的工作区启用的情况下，Work Cloud 的本地计算机访问支持管理员定义的 MCP 钩子，这些钩子在云协调器（编排器）上针对受支持的生命周期和工具事件运行。即使工具在本地执行，云编排也不支持命令钩子以及来自本地配置或插件的钩子。
- **审计。** 在依赖这些钩子之前，请测试回调连接、确认它接收的事件，并检查失败会如何影响任务。MCP 钩子不提供完整的 Compliance API 审计追踪。
- **限制：** 即使工具在本地执行，云编排也不支持命令钩子以及来自本地配置或插件的钩子。消费者在此功能中没有钩子支持。当编排和执行都在本地时，现有受支持的钩子在仅本地的 Work 和 Codex 线程中继续有效。管理员仍可在 Agent Security 中为这些工作流配置受支持的托管钩子。

参见 [Hooks](https://learn.chatgpt.com/docs/hooks) 和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)了解支持范围。

在 ChatGPT 中，安装[插件](https://learn.chatgpt.com/docs/plugins)以使用其捆绑的连接器和远程 MCP 工具。工作区管理员可以控制哪些插件和工具可用。

ChatGPT 网页版不会读取本地 Codex 配置文件，也不会公开本地 Codex 命令菜单。打开 **插件** 标签页以浏览和管理可用工具。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

### 使用 CLI 配置

#### 添加 MCP 服务器

```bash
codex mcp add <server-name> --env VAR1=VALUE1 --env VAR2=VALUE2 -- <stdio server-command>
```

例如，要添加 Context7（一个面向开发者文档的免费 MCP 服务器），可以运行以下命令：

```bash
codex mcp add context7 -- npx -y @upstash/context7-mcp
```

#### 其他 CLI 命令

运行 `codex mcp list` 查看已配置的服务器。要查看所有可用的 MCP 命令，运行 `codex mcp --help`。对于支持 OAuth 的服务器，运行 `codex mcp login <server-name>`。如果你使用的终端没有本地浏览器，运行 `codex mcp login <server-name> --no-browser`。在浏览器中打开打印出的授权 URL 并登录。将完整的重定向 URL 粘贴回终端，即使浏览器无法加载回调页面。

#### 终端 UI（TUI）

在 `codex` TUI 中，使用 `/mcp` 查看活动的 MCP 服务器。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

### 在 IDE 扩展中配置

1. 打开齿轮菜单，然后选择 **MCP 服务器**。
2. 选择 **添加服务器**。
3. 输入名称，选择 **STDIO** 或 **Streamable HTTP**，并提供服务器的命令或 URL。
4. 保存服务器，然后选择 **重启扩展**。

MCP 服务器列表会显示哪些服务器已启用，以及哪些需要 OAuth。当 OAuth 服务器需要登录时，选择 **身份验证**。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

### 使用 config.toml 配置

如需更细粒度的控制，编辑 `~/.codex/config.toml` 或项目范围的 `.codex/config.toml`。参见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)获取所有支持 MCP 选项的可搜索列表。

在配置文件中用 `[mcp_servers.<server-name>]` 表配置每个 MCP 服务器。

</ContentModeSwitch>

<a id="stdio-servers"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

#### STDIO 服务器

- `command`（必填）：启动服务器的命令。
- `args`（可选）：传递给服务器的参数。
- `env`（可选）：为服务器设置的环境变量。
- `env_vars`（可选）：允许并转发的环境变量。
- `cwd`（可选）：启动服务器时使用的工作目录。

`env_vars` 可以包含普通变量名或带来源的对象：

```toml
env_vars = ["LOCAL_TOKEN", { name = "REMOTE_TOKEN", source = "remote" }]
```

字符串条目和 `source = "local"` 从 Codex 的本地环境读取。`source = "remote"` 从远程执行器环境读取，并且需要远程 MCP stdio。

</ContentModeSwitch>

<a id="streamable-http-servers"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

#### Streamable HTTP 服务器

- `url`（必填）：服务器地址。
- `auth`（可选）：在已配置的 bearer token 和授权头之后尝试的身份验证方式。使用 `oauth`（默认）表示已存储的 MCP OAuth 凭据。使用 `chatgpt` 表示针对受信任第一方 ChatGPT 源使用当前 ChatGPT 会话，并以已存储的 OAuth 作为回退。
- `bearer_token_env_var`（可选）：环境变量名，其 bearer token 会在 `Authorization` 中发送。
- `http_headers`（可选）：头名称到静态值的映射。
- `env_http_headers`（可选）：头名称到环境变量名的映射（值从环境中获取）。
- `http_headers_helper`（可选）：本地命令，打印一个由头名称和字符串值组成的 JSON 对象，例如 `{"X-Auth": "temporary-token"}`。仅支持从本地环境发起的 HTTP MCP 连接；不支持 stdio 服务器或通过远程执行环境建立的连接。

Codex 会为连接缓存 helper 提供的头。同源 POST 返回 `401` 或 `403` 后，它会刷新一次头，并且仅在 helper 返回的值发生变化时才重试。显式的 bearer token 和 OAuth 凭据优先于 helper 提供的 `Authorization` 头。报告作用域不足的 OAuth `403` 响应不会触发 helper 刷新。

如果没有凭据来源可解析，Codex 可以在不进行身份验证的情况下连接到服务器。请单独运行 `codex mcp login <server-name>` 启动 MCP OAuth 登录。

#### 其他配置选项

- `environment_id` 为 stdio 或 Streamable HTTP 服务器选择环境。默认为 `local`。要通过远程执行器连接，请使用其注册的环境 ID。
- `startup_timeout_sec`（可选）：服务器启动超时（秒）。默认值：`10`。
- `tool_timeout_sec`（可选）：服务器运行工具的超时（秒）。默认值：`60`。
- `enabled`（可选）：设为 `false` 以在不删除服务器的情况下禁用服务器。
- 设置 `required = true`，在此已启用服务器未就绪时使启动失败。默认情况下，`startup_readiness = "connection"` 要求有活跃连接。设置 `startup_readiness = "catalog"` 可让有效的缓存工具目录满足该要求。工具调用仍需要活跃连接。
- `enabled_tools`（可选）：工具允许列表。
- `disabled_tools`（可选）：工具拒绝列表（在 `enabled_tools` 之后应用）。
- `default_tools_approval_mode`（可选）：来自此服务器的工具的默认审批行为。支持的值为 `auto`、`prompt`、`writes` 和 `approve`。`writes` 模式会为未标记为只读的工具弹出提示。
- `tools.<tool>.approval_mode`（可选）：按工具覆盖审批行为。
- `tools.<tool>.output_token_limit`（可选）：单个工具输出的正数 token 预算，在标准的 20% 序列化余量之前。覆盖该工具所用模型的默认输出截断预算。

默认情况下，如果 Codex 已经拥有某个可选 stdio 服务器的可用工具列表，它可以等到第一次工具调用时才启动该服务器。如果你设置 `startup_readiness = "catalog"`，必需的 stdio 服务器也可以在首次使用时启动。没有缓存的工具列表时，Codex 会在线程启动时启动服务器。设置 `features.mcp_lazy_stdio_startup = false` 可让这些服务器随线程一起启动。

顶层 `mcp_optional_startup_grace_ms` 设置控制 Codex 在构建初始工具目录时等待可选 MCP 服务器的时间。默认值为 `1000` 毫秒。将其设为 `0` 则改为等待每个服务器的 `startup_timeout_sec`。必需的服务器仍使用其启动超时。

#### OAuth 客户端注册与回调

当你的授权服务器要求使用预先注册的 OAuth 客户端时，在添加 MCP 服务器时提供其客户端 ID：

```bash
codex mcp add example --url https://mcp.example.com --oauth-client-id my-client
```

对于机密客户端，还需传入 `--oauth-client-secret`。从环境变量读取密钥：

```bash
codex mcp add example --url https://mcp.example.com --oauth-client-id my-client --oauth-client-secret "$MCP_CLIENT_SECRET"
```

此选项要求非空的客户端 ID 和密钥。Codex 将密钥保存为 `config.toml` 中的 `mcp_servers.example.oauth.client_secret`。请将该文件保密，不要纳入版本控制。

注册 `codex mcp add` 打印出的确切回调 URL。当授权服务器声明支持 issuer 时，CLI 可以打印该 URL。

```text
OAuth callback URL: http://127.0.0.1/callback
```

对于此示例中的公共客户端，Codex 将回调和客户端 ID 保存到 `config.toml` 中供以后的登录使用：

```toml
[mcp_servers.example]
url = "https://mcp.example.com"

[mcp_servers.example.oauth]
client_id = "my-client"
callback_url = "http://127.0.0.1/callback"
```

新添加的预注册客户端仅在授权服务器声明 `authorization_response_iss_parameter_supported: true` 并提供元数据 `issuer` 时，才使用稳定的回调。如果未声明支持 issuer，Codex 会附加一个特定于服务器的回调 ID，例如 `http://127.0.0.1/callback/XuuuHAzzHOni`。没有保存回调的现有客户端继续使用其特定于回调 ID 的重定向。

登录期间，回调的选择取决于 OAuth 配置和授权服务器元数据：

| OAuth 配置 | 支持 issuer | 使用的回调 |
| --- | --- | --- |
| 没有 `client_id` 的 `callback_url` | 支持 | 配置的回调用于客户端注册。 |
| 没有 `client_id` 的 `callback_url` | 不支持 | 配置的回调用于客户端注册，并附加特定于服务器的回调 ID。 |
| `client_id` 和 `callback_url` | 支持 | 复用配置的回调；授权响应必须包含匹配的 `iss`。 |
| `client_id` 和以正确回调 ID 结尾的 `callback_url` | 不支持 | 按原样复用配置的回调。 |
| `client_id` 和缺少正确回调 ID 的 `callback_url` | 不支持 | 忽略配置的回调。Codex 使用 `mcp_oauth_callback_url`，未设置时使用 `http://127.0.0.1/callback`，并附加回调 ID。 |
| `client_id` 但没有配置 `callback_url` | 支持或不支持 | Codex 使用全局或默认回调，并附加特定于服务器的回调 ID。 |

回退不会修改已存储的回调 URL。Codex 从 MCP 服务器 URL（包括其路径和查询字符串）派生回调 ID。相同的选择规则适用于自动登录和显式登录。

当你需要自定义回调路径或远程 Devbox 入口 URL 时，设置 `mcp_oauth_callback_url`。当提供程序支持 issuer 标识时，新添加的预注册客户端按原样使用该 URL。否则，它们使用配置的 URL 并附加特定于服务器的回调 ID。始终注册 `codex mcp add` 显示的确切回调。

对于没有显式端口的 `http://127.0.0.1` 回调，Codex 在显示和存储的 URL 中省略监听端口，然后在授权期间插入活动监听端口。此替换不适用于 `localhost`、IPv6 主机、HTTPS URL 或已包含端口的回调。授权服务器必须接受 [RFC 8252 第 7.3 节](https://www.rfc-editor.org/rfc/rfc8252#section-7.3)下的可变回环端口。

设置 `mcp_oauth_callback_port` 以选择固定的全局监听端口，或设置 `mcp_servers.<server-name>.oauth.callback_port` 为单个服务器覆盖它。回调 URL 中的显式端口不会配置监听器。对于直接回环回调，使用不带显式端口的 `http://127.0.0.1`，或为回调 URL 和监听器配置相同的显式端口。代理回调可以有意使用与本地监听端口不同的外部 URL 端口。本地回调 URL 绑定到本地接口；非本地回调 URL 绑定到 `0.0.0.0`。

Codex 在交换授权码之前验证任何返回的 `iss`。不匹配的 `iss` 总会拒绝响应。当声明支持 issuer 时，缺少 `iss` 也会拒绝响应。这两种失败都不会交换授权码，也不会回退到其他回调。格式错误的回调 URL，或声明支持 issuer 但元数据中没有 issuer，也仍然是硬失败。参见[对用户进行身份验证](https://developers.openai.com/plugins/build/auth)。

在 `config.toml` 中设置 `mcp_servers.<server-name>.scopes` 以为服务器选择 OAuth 作用域。要为单次登录覆盖它们，运行 `codex mcp login <name> --scopes read,write`。如果两者都未设置，Codex 会请求服务器初始 `WWW-Authenticate` 质询中的作用域。如果质询省略了作用域，Codex 会在可用时使用受保护资源元数据中声明的作用域。

空列表（`scopes = []`）仍然允许 OAuth 库选择作用域。当授权服务器支持时，该库还可以添加 `offline_access`。

#### OAuth 客户端注册

Codex 支持 [OAuth Client ID Metadata Documents（CIMD）](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/) 和 Dynamic Client Registration（DCR）。默认情况下，当授权服务器声明 `client_id_metadata_document_supported: true`、在 `token_endpoint_auth_methods_supported` 中包含 `none`，且回调使用受支持的回环 URL 时，Codex 会自动选择 CIMD。否则，Codex 在可用时使用 DCR。配置的 OAuth 客户端 ID 始终优先并跳过客户端注册。

对于没有 issuer 绑定响应的 CIMD，Codex CLI 使用特定于该 MCP 服务器的 ChatGPT 托管元数据文档：

```text
https://chatgpt.com/oauth/codex/<callback_id>/client.json
```

Codex 从 MCP 服务器 URL 派生 `<callback_id>` 并将其包含在回环重定向 URI 中，例如 `http://127.0.0.1:<port>/callback/<callback_id>`。该元数据文档注册了不带端口的匹配回环 URI。如 [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252.html#section-7.3) 所要求，授权服务器必须接受登录时选择的端口，同时精确匹配主机和路径。自定义回调主机、路径或查询参数需要 DCR 或配置的 OAuth 客户端 ID。

Codex CLI 还支持一个稳定、共享的 CIMD 文档：

```text
https://chatgpt.com/oauth/codex/client.json
```

当授权服务器声明 `authorization_response_iss_parameter_supported: true`、在其元数据中提供有效的 `issuer`，并在授权响应中包含匹配的 `iss` 时，Codex CLI 使用该稳定文档和共享的 `/callback` 路径。没有 issuer 绑定响应的服务器使用特定于回调的文档。

要为单次 CLI 登录选择注册方法，使用 `--oauth-client-registration`：

```bash
codex mcp login <server-name> --oauth-client-registration cimd
codex mcp login <server-name> --oauth-client-registration dcr
```

默认值为 `auto`。注册选择仅适用于当前登录，不会存储在 `config.toml` 中。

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

### 由插件提供的 MCP 服务器

已安装的插件可以在其插件清单中捆绑 MCP 服务器。这些服务器从插件启动，因此用户配置不设置其传输命令。用户配置仍可在 `plugins.<plugin>.mcp_servers.<server>` 下控制开关状态和工具策略。

```toml
[plugins."sample@test".mcp_servers.sample]
enabled = true
default_tools_approval_mode = "prompt"
enabled_tools = ["read", "search"]

[plugins."sample@test".mcp_servers.sample.tools.search]
approval_mode = "approve"
```

由插件提供的 HTTP MCP 服务器还可以在 `.mcp.json` 中声明 OAuth 设置。插件清单使用驼峰式字段名 `clientId`、`callbackUrl` 和 `callbackPort`：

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

由插件提供的 MCP 服务器遵循与其他 MCP 服务器相同的回调选择规则。如果插件提供了 `clientId`，其提供程序不支持 issuer 绑定的回调，并且 `callbackUrl` 缺少特定于服务器的回调 ID，Codex 会在登录时忽略该 URL，并使用 `mcp_oauth_callback_url`，未设置时使用 `http://127.0.0.1/callback`，并附加回调 ID。配置的 `callbackUrl` 保持不变。

插件的 `oauth.callbackPort` 会覆盖全局的 `mcp_oauth_callback_port`；如果两者都未设置，Codex 选择一个临时端口。`callbackUrl` 中嵌入的端口不会选择监听端口。对于使用固定端口的直接回环回调，请配置两个值使其匹配：

```json
{
  "callbackUrl": "http://127.0.0.1:4321/callback/registered",
  "callbackPort": 4321
}
```

对于远程入口或其他代理，当代理转发到配置的监听器时，回调 URL 端口和本地监听端口可以有意不同。

## 有用的 MCP 服务器示例

MCP 服务器的列表不断增长。以下是一些常见的服务器：

- [OpenAI Docs MCP](https://developers.openai.com/learn/docs-mcp)：搜索并阅读 OpenAI 开发者文档。
- [Context7](https://github.com/upstash/context7)：连接到最新的开发者文档。
- Figma [Local](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/) 和 [Remote](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)：访问你的 Figma 设计。
- [Playwright](https://www.npmjs.com/package/@playwright/mcp)：使用 Playwright 控制和检查浏览器。
- [Chrome Developer Tools](https://github.com/ChromeDevTools/chrome-devtools-mcp/)：控制和检查 Chrome。
- [Sentry](https://docs.sentry.io/product/sentry-mcp/#codex)：访问 Sentry 日志。
- [GitHub](https://github.com/github/github-mcp-server)：管理 `git` 所支持范围之外的 GitHub 内容（例如拉取请求和议题）。

</ContentModeSwitch>
