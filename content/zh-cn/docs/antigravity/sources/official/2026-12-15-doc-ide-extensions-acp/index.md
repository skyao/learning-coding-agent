---
title: "通过 ACP 接入编辑器"
linkTitle: "ACP 接入"
date: 2026-12-15
originalTitle: "Agent Client Protocol (ACP)"
sourceUrl: "https://antigravity.google/docs/ide/extensions/acp/"
altUrls: ["https://antigravity.google/docs/ide/extensions/acp.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity CLI 提供 ACP 服务器 `agy acp`，通过 stdin/stdout 上的 JSON-RPC 与编辑器通信，让任意支持 Agent Client Protocol 的客户端在自己的面板中运行 agent。JetBrains IDE、Android Studio 和 Zed 可从 ACP Registry 一键安装，默认以 `agy acp --process-per-session` 启动；其他客户端需手动配置 `agy` 加参数 `acp`，服务器使用 ACP 协议版本 1 并标识为 `Antigravity ACP Server`。服务器暴露模型、`thought_level`（None、Low、Medium、High、Extra、Max）和模式（Default、Accept edits、Auto、Plan）三个会话选项，并支持权限请求、hook、会话加载/恢复/列表/fork/关闭等功能。认证支持 Continue with Google、Gemini API key、Gemini Enterprise Agent Platform（原 Vertex AI）和终端登录；未登录请求返回错误码 `-32000`，加载不存在的或来自其他界面的会话返回 `-32002`。

**保留理由**：完整记录了 `agy acp` 的协议行为、会话选项与错误码、认证方式、命令行标志和旧版 ACP 扩展迁移差异，是编辑器接入的机制细节来源。

---

Agent Client Protocol (ACP)

在任意支持 [Agent Client Protocol](https://agentclientprotocol.com)（ACP）的编辑器中使用 Antigravity。Antigravity CLI 包含一个 ACP 服务器 `agy acp`，因此任何 ACP 客户端都可以运行它，并在自己的面板中与智能体聊天。JetBrains IDE、Android Studio 和 Zed 原生支持 ACP，可从 [ACP Registry](https://agentclientprotocol.com/get-started/registry) 一键安装。其他编辑器也可以手动连接（VS Code 请使用官方 [VS Code 扩展](https://antigravity.google/docs/ide/extensions/vscode)；Xcode 请使用 [Xcode Intelligence](https://antigravity.google/docs/ide/extensions/xcode)）。

`agy acp` 会启动一个通过 `stdin` 和 `stdout` 使用 JSON-RPC 通信的 ACP 服务器。你的编辑器将其作为子进程启动，发送提示词，并在其原生 UI 中渲染智能体的回复、工具调用、文件 diff 和权限请求。智能体、其工具和你的设置都来自 Antigravity CLI，因此智能体在编辑器中的行为与在终端中相同。

使用 JetBrains IDE、Android Studio 或 Zed？

按照 [IntelliJ 系列 IDE](https://antigravity.google/docs/ide/extensions/jetbrains)、[Android Studio](https://antigravity.google/docs/ide/extensions/android-studio) 或 [Zed](https://antigravity.google/docs/ide/extensions/zed) 指南，从 [ACP Registry](https://agentclientprotocol.com/get-started/registry) 一键安装 Antigravity——你的编辑器会自动下载并管理 `agy acp`，无需在本地安装 Antigravity CLI。可直接跳到[与智能体协作](#work-with-the-agent)、[认证](#authentication)或[故障排除](#troubleshooting)。

本视频演示如何在 Zed 编辑器中配置自定义本地 `agy acp` 智能体：

## 准备工作

如果你是从 ACP Registry 安装的 Antigravity（JetBrains IDE、Android Studio 或 Zed），可跳过本节——你的编辑器会自动安装和更新 `agy acp`。仅当你正在配置其他 ACP 客户端，或希望用本地 Antigravity CLI 安装覆盖 `agy acp` 标志时，才需要完成以下步骤：

*   [安装 Antigravity CLI](https://antigravity.google/docs/getting-started?tab=cli)，并确认 `agy` 位于你的 `PATH` 中：

    ```bash
    agy --version
    ```

*   使用交互式 `agy` 会话登录一次（个人 Google 账号可运行 `agy acp --login`）。`agy acp` 会复用缓存的凭据。若要改为从编辑器认证，请参阅[认证](#authentication)。

*   找到 `agy` 的绝对路径。有些编辑器启动智能体时不会使用你 shell 的 `PATH`：

    ```bash
    which agy
    ```

## 连接编辑器

JetBrains IDE、Android Studio 和 Zed 可从 [ACP Registry](https://agentclientprotocol.com/get-started/registry) 一键安装，它会自动启动 `agy acp --process-per-session`。如果你想直接运行本地 `agy` 可执行文件或自定义[标志](#flags)，请使用下面的自定义智能体配置。每种自定义设置都会注册同一条命令：`agy`，参数为 `acp`。

### VS Code

VS Code 不原生支持 ACP。安装社区 [ACP Client](https://marketplace.visualstudio.com/items?itemName=formulahendry.acp-client) 扩展，然后在用户 `settings.json` 中添加 Antigravity：

```json
{
  "acp.agents": {
    "Antigravity": {
      "command": "agy",
      "args": ["acp"]
    }
  }
}
```

启动会话：

1.  从活动栏打开 **ACP Client** 视图。
2.  从命令面板运行 **ACP: Connect to Agent** 并选择 **Antigravity**。
3.  在 **Chat** 面板中输入提示词。

注意

ACP Client 扩展由社区维护，不是由 Google 维护。官方 Antigravity VS Code 扩展请参阅 [VS Code](https://antigravity.google/docs/ide/extensions/vscode)。

![VS Code 用户 settings.json 在 acp.agents 下注册 Antigravity，command 为 agy，args 为 acp](images/img-01-104a6d.png)

### Zed

从 ACP Registry 一键安装，请参阅专门的 [Zed](https://antigravity.google/docs/ide/extensions/zed) 指南。若要改为运行本地 `agy` 可执行文件，请在 Zed 的 `settings.json`（**zed: open settings file**）中添加 Antigravity 作为自定义智能体服务器：

```json
{
  "agent_servers": {
    "Antigravity": {
      "type": "custom",
      "command": "agy",
      "args": ["acp"]
    }
  }
}
```

要启动会话，打开 Agent Panel，点击 **+**，并在 **External Agents** 下选择 **Antigravity**。

![Zed settings.json 在 agent\_servers 下注册 Antigravity，command 为 agy，args 为 acp](images/img-02-509f1a.png)

![Zed Agent Panel 的新线程菜单在 External Agents 下列出 Antigravity](images/img-03-7b54be.png)

### JetBrains IDE

从 ACP Registry 一键安装，请参阅专门的 [IntelliJ 系列 IDE](https://antigravity.google/docs/ide/extensions/jetbrains) 指南。若要改为运行本地 `agy` 可执行文件，JetBrains IDE（IntelliJ IDEA、PyCharm、GoLand、WebStorm 等）会在 **AI Chat** 工具窗口中运行自定义 ACP 智能体，该窗口随 **AI Assistant** 插件提供。如果 AI Chat 要求你安装插件，请点击 **Install Plugin**。

IDE 从 `~/.jetbrains/acp.json` 读取自定义智能体。可在 **AI Chat** 工具窗口中通过 **Add Custom Agent** 打开它，或自行创建：

```json
{
  "agent_servers": {
    "Antigravity": {
      "command": "/absolute/path/to/agy",
      "args": ["acp"]
    }
  }
}
```

使用 `which agy` 得到的绝对路径。JetBrains IDE 不总会继承你 shell 的 `PATH`。

重新打开 **AI Chat** 工具窗口，然后从提示框下方的智能体选择器中选择 **Antigravity**。

![IntelliJ IDEA 的 AI Chat，选中 Antigravity 作为智能体，显示对 main.py 编辑的权限请求及 Allow 和 Deny 按钮](images/img-04-950e48.png)

### Android Studio

在 Android Studio 中，Antigravity 通过 ACP Registry 提供。安装、设置和权限指南请参阅专门的 [Android Studio](https://antigravity.google/docs/ide/extensions/android-studio) 指南。

[Antigravity for Android Studio](https://antigravity.google/docs/ide/extensions/android-studio) 从 ACP Registry 在 Android Studio 中安装和配置 Google Antigravity。

### Xcode

通过 Xcode Intelligence 内置安装，请参阅专门的 [Xcode](https://antigravity.google/docs/ide/extensions/xcode) 指南。若要改为手动连接本地 `agy` 可执行文件：

1.  打开 **Xcode > Settings > Intelligence**。
2.  在 **Agents** 下点击 **Add an Agent**。
3.  将 **Command** 设为 `which agy` 得到的绝对路径。Xcode 不会展开 `~`，也不会读取你 shell 的 `PATH`。
4.  将 **Arguments** 设为 `acp`，然后点击 **Add**。

### 其他客户端

任何 ACP 客户端都可以启动 Antigravity CLI。将其配置为以项目目录作为工作目录运行以下命令：

```bash
agy acp
```

要将每个会话隔离在各自的 worker 进程中（与 ACP Registry 的配置一致），传入 `--process-per-session`（`agy acp --process-per-session`）。服务器通过 `stdio` 使用 ACP 协议版本 1，并将自己标识为 `Antigravity ACP Server`。

## 与智能体协作

连接后，像在终端中一样提示智能体。编辑器会显示该轮次的每一步：

*   **工具调用**在运行时显示，并带有其操作的命令或文件。
*   **编辑**以 diff 形式流式返回，因此你可以在编辑器中审查更改。
*   **权限请求**会暂停该轮次，直到你允许或拒绝该操作。
*   Antigravity CLI 支持的**斜杠命令（slash commands）**会出现在客户端的命令菜单中。
*   **对话标题**会随会话进展自动更新。
*   **附件与嵌入资源**：在提示词中粘贴或附加图片、音频、视频、PDF 和工作区文件作为上下文。
*   **提问**：当智能体提问时，支持 ACP 征询表单（elicitation forms）的客户端会显示原生表单。其他客户端在聊天中显示问题。
*   **引导**：在一轮运行期间发送提示词会引导该轮次，而不是启动新一轮。
*   **取消**：取消一轮会结束未完成的工具调用并放弃待处理的权限请求。

![Zed 权限卡片，请求允许或拒绝 Antigravity 发起的 git 命令](images/img-05-800536.png)

![Zed Agent Panel 中 Antigravity 的内联 diff、python3 运行及执行输出，旁边是已编辑的 main.py](images/img-06-9eea40.png)

### 模型、思考级别和模式

服务器暴露三个会话选项，客户端将其显示为选择器：

| 选项 | ID | 值 |
| --- | --- | --- |
| 模型（Model） | `model` | 你的账户可用的模型 |
| 思考级别（Thinking level） | `thought_level` | `None`、`Low`、`Medium`、`High`、`Extra`、`Max`（当活动模型提供 effort 变体时显示） |
| 模式（Mode） | `mode` | `Default`、`Accept edits`、`Auto`、`Plan` |

每个 ACP 客户端都会收到你的账户可用的模型。`Mode` 选项也通过 `session/set_mode` 暴露：

*   **Default**（`default`）：根据你的权限设置，在编辑和命令前询问。
*   **Accept edits**（`accept-edits`）：无需询问即批准工作区中的文件编辑。
*   **Auto**（`auto`）：批准编辑和安全命令，在不可逆操作前询问。当你的环境和账户支持 Auto 模式和操作系统终端沙箱时提供。
*   **Plan**（`plan`）：在执行任务前仔细规划。

### 权限

当智能体想要运行命令或更改文件时，客户端会显示带 **Allow** 和 **Deny** 选项的权限请求。你的 [CLI 权限规则](https://antigravity.google/docs/permissions?tab=cli)仍然生效：你的规则已经允许或拒绝的操作不会提示。

若要在自定义本地配置中完全跳过提示，请在智能体的 `args` 中添加 `--dangerously-skip-permissions`。请只在[沙箱](https://antigravity.google/docs/sandbox)或一次性环境中这样做。

### 会话

服务器支持加载、恢复、列出、分叉（fork）和关闭会话。支持这些 ACP 功能的客户端可以重新打开之前的 Antigravity 对话，而不是启动新对话。恢复会话会重新打开对话而不重放其历史。支持多根工作区的编辑器（如 Zed）还可以发送额外的工作区文件夹。

分叉会话（`session/fork`）会从现有对话的副本开始一个新会话，以便你探索不同方向而不更改原始对话。新会话立即可用于提示词，且不会重放复制的历史。支持分叉点的客户端（如 JetBrains IDE）还可以从特定智能体消息处分叉。

会话列表显示 Antigravity CLI 保存的对话，以及来自早期 ACP 扩展版本的未导入对话；当你加载、恢复或分叉它们时，会在同一会话 ID 下自动导入。由其他 Antigravity 界面（如 Antigravity App 或 Antigravity IDE）保存的对话不会列出，加载、恢复或分叉它们会失败并返回错误码 `-32002`。使用不存在的会话 ID 调用 `session/load`、`session/fork`、`session/prompt`、`session/set_model`、`session/set_mode` 或 `session/set_config_option` 也会返回 `-32002`，并附带 `Session not found: <id>`。

### 钩子

`agy acp` 会运行工作区中 `.agents/hooks.json` 的 [Antigravity CLI 钩子](https://antigravity.google/docs/hooks?tab=cli) 以及全局的 `~/.gemini/config/hooks.json`。如果你正在从早期 ACP 扩展版本迁移钩子，请注意以下差异：

*   **shell 执行**：命令钩子通过 shell 运行（macOS 和 Linux 上为 `sh -c`，Windows 上为 `cmd`），而不是直接拆分参数，因此标准 shell 引号、管道和展开都会生效。
*   **工作目录**：每个钩子命令从其 `hooks.json` 文件所在目录（例如 `.agents/` 或 `~/.gemini/config/`）启动。工作区目录通过 `stdin` 上 JSON 载荷的 `cwd` 字段传入。
*   **`Stop` 钩子**：执行循环终止时，`Stop` 钩子会在每个轮次结束时运行。
*   **严格配置校验**：格式错误的 `hooks.json` 文件会被拒绝，而不是部分加载。

## 认证

当编辑器在没有缓存凭据的情况下启动 ACP 会话时（包括从早期 ACP 扩展版本升级后），请求会返回 `Authentication required`（代码 `-32000`），客户端会提示你直接在编辑器中使用以下方法之一登录。如果你已在本地通过交互式 `agy` 会话登录，`agy acp` 会自动复用这些缓存凭据。

注意

**从早期 ACP 扩展版本升级？** 以前存储的凭据不会延续到 `agy acp`。请在提示时登录一次；之后 `agy acp` 和 Antigravity CLI 共享同一份缓存凭据。重新打开现有对话时会自动导入它们。

| 方法 | ID | 说明 |
| --- | --- | --- |
| 使用 Google 继续（Continue with Google） | `oauth-personal` | 打开统一的浏览器登录流程，同时适用于个人 Google 账号和 **Gemini Enterprise**（包括 Google Cloud SSO、BYOID / WIF 以及许可证选择） |
| Gemini API key | `gemini-api-key` | 从智能体环境中读取 `GEMINI_API_KEY`，或使用客户端在 `_meta` 中传递的 API key |
| Gemini Enterprise Agent Platform | `agent-platform` | 原为 Vertex AI。使用 Application Default Credentials，配合 `GOOGLE_CLOUD_PROJECT` 和 `GOOGLE_CLOUD_LOCATION`，或 `settings.json` 中的 `gcp.project` 和 `gcp.location` |
| 从终端登录（Log in from the terminal） | `terminal-login` | 通过在终端中粘贴代码以个人 Google 账号登录。可在 SSH 下使用。仅提供给支持 ACP 终端认证的客户端 |

要通过编辑器传递 API key，请在智能体环境中设置它。例如在 Zed 中：

```json
{
  "agent_servers": {
    "Antigravity": {
      "type": "custom",
      "command": "agy",
      "args": ["acp"],
      "env": { "GEMINI_API_KEY": "<your-api-key>" }
    }
  }
}
```

小心

编辑器设置文件以纯文本存储，并且经常被同步或分享。不要提交包含 API key 的设置文件。尽可能通过编辑器或 `agy` 登录，或在启动编辑器的环境中导出 `GEMINI_API_KEY`。

## 标志

这些标志适用于使用本地 `agy` 安装的自定义智能体配置。ACP Registry 安装会自动运行 `agy acp --process-per-session`。在客户端的 `args` 列表中把标志加在 `acp` 之后，例如 `["acp", "--sandbox"]`。

| 标志 | 默认值 | 说明 |
| --- | --- | --- |
| `--add-dir` | — | 将目录添加到工作区。可重复以添加更多目录。 |
| `--agent` | — | 用于 ACP 会话的智能体（参阅 `agy agents`） |
| `--sandbox` | `false` | 在启用终端沙箱限制的情况下运行 |
| `--dangerously-skip-permissions` | `false` | 自动批准所有工具权限请求 |
| `--process-per-session` | `false` | 由隔离的 worker 进程为每个会话提供服务（ACP Registry 安装默认使用） |
| `--ide-mcp-port` | — | 编辑器 MCP 服务器的端口，用于向智能体暴露其工具。需要 `PATH` 上有 `nc`。 |
| `--login` | `false` | 在终端中通过粘贴代码以个人 Google 账号交互式登录，然后退出。可在 SSH 下使用。 |
| `--log-file` | — | 将 ACP 服务器日志写入此路径 |
| `--disable-telemetry` | `false` | 为此服务器禁用遥测 |

## 故障排除

**智能体没有启动。** 对于 ACP Registry 安装，请在编辑器的 ACP Registry 或智能体设置中更新或重新安装 Antigravity，并检查 `~/.gemini/antigravity-cli/log/acp-*.log` 中的启动错误。对于自定义本地 CLI 配置，在终端中运行 `agy acp --help` 以确认已安装版本包含 ACP；如果终端中可用但编辑器中不可用，请将 `agy` 替换为 `which agy` 得到的绝对路径。

**请求失败并返回 `Authentication required`。** 启动新会话或在编辑器的 ACP 面板中重新触发登录以打开认证提示。对于本地 CLI 配置，你也可以交互式运行一次 `agy` 登录，或如[认证](#authentication)所示通过智能体环境传递凭据。

**在 SSH 下或无浏览器时登录失败。** 如果你的客户端支持 ACP 终端认证，请在编辑器的登录提示中选择 `terminal-login`（**Log in from the terminal**）。对于本地 CLI 配置，你也可以在该机器的终端中运行 `agy acp --login` 后重试，或使用 Gemini API key。

**需要更多细节。** 服务器将日志写入 `~/.gemini/antigravity-cli/log/acp-*.log`。对于自定义本地配置，传入 `--log-file` 以选择其他路径。

## 后续步骤

*   **[权限](https://antigravity.google/docs/permissions?tab=cli)**：配置智能体可以在不询问的情况下执行哪些操作。
*   **[钩子](https://antigravity.google/docs/hooks?tab=cli)**：在工具调用、模型调用和轮次前后运行自定义脚本。
*   **[MCP](https://antigravity.google/docs/mcp)**：连接 MCP 服务器以给智能体更多工具。
*   **[无头模式](https://antigravity.google/docs/cli/headless)**：在脚本和 CI 中以非交互方式运行智能体。
*   **[参考](https://antigravity.google/docs/cli/reference)**：完整命令和标志参考。
