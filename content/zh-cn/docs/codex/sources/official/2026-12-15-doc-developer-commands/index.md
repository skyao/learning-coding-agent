---
title: "Codex 文档：开发者命令"
linkTitle: "开发者命令"
date: 2026-12-15
originalTitle: "Developer commands"
sourceUrl: "https://learn.chatgpt.com/docs/developer-commands"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。Markdown 版里的交互式 ConfigTable 只有组件占位、没有表格数据，原文从 HTML 渲染结果抽取。"
---

{{< source-info >}}

**收录说明**：直接下载网页（浏览器标识），从渲染后的 HTML 抽取正文并存为 original.md；页面地址加 `.md` 的版本里交互式 `<ConfigTable>` 只有组件占位、没有表格数据，因此改从 HTML 渲染出的表格提取。删去页面导航、图标、按钮、脚本和移动端重复表格，表格保留为 Markdown 表格；唯一的一级标题降为普通文本，站内链接补为绝对地址并把 `/codex/` 路径改为规范的 `/docs/` 路径。已翻译。

**内容摘要**：本页是 Codex 开发者界面的命令与斜杠命令参考。页面开头说明 ChatGPT 网页版有自己的输入框命令菜单，不提供桌面应用或 CLI 的命令集，ChatGPT 桌面应用的命令和斜杠命令则分别见独立页面。主体说明本页收录所有已文档化的 Codex CLI 命令和 flag：CLI 默认值继承自 `~/.codex/config.toml`，`-c key=value` 可为本次调用覆盖配置；页面用带成熟度标签（Experimental、Beta、Stable、Deprecated）的表格列出全局 flags（如 `--add-dir`、`--sandbox`、`--approve-for-me`、`--remote`、`--worktree`）、命令总览（如 `codex`、`codex exec`、`codex app-server`、`codex review`、`codex sandbox`）及逐命令详情。页面还给出 flag 组合与安全建议、交互快捷键（如 `@` 选文件、`Ctrl`+`R` 历史搜索、`Ctrl`+`O` 复制最近回复、`Tab` 排队、`Enter` 注入指令、连按两次 `Escape` 编辑并 fork、`!` 执行 shell），以及 TUI 内置斜杠命令表和各命令的操作步骤。结尾介绍 VS Code 扩展命令的按键绑定方法、扩展命令表（如 `chatgpt.newChat`、`chatgpt.openSidebar`）及扩展内斜杠命令（如 `/cloud`、`/local`、`/reasoning`、`/status`）。

**保留理由**：把 Codex CLI 的全部命令与全局 flag（含成熟度、冲突与安全组合）、交互快捷键、内置斜杠命令操作说明，以及 VS Code 扩展命令 ID、默认键位和扩展内斜杠命令集中在一页，可作为跨终端与 IDE 界面的命令速查依据。

---

开发者命令

Codex 开发者界面中的命令与斜杠命令参考

ChatGPT 网页版有自己的输入框命令菜单。输入 `/` 查看当前聊天中可用的操作。它不提供 ChatGPT 桌面应用或 CLI 的命令集；本参考中的 Codex 斜杠命令、CLI 命令和标志不适用于 ChatGPT 网页版。

## ChatGPT 桌面应用命令

通用的 [命令](https://learn.chatgpt.com/docs/reference/commands) 页面介绍应用导航、聊天快捷键、键盘自定义，以及聊天、设置、技能、计划任务、插件和宠物（pets）的深层链接。

[斜杠命令](https://learn.chatgpt.com/docs/reference/slash-commands) 页面介绍应用输入框中可用的命令，包括 `/feedback`、`/goal`、`/init`、`/mcp`、`/plan`、`/review` 和 `/status`。

## 如何阅读本参考

本页收录所有已文档化的 Codex CLI 命令和标志（flag）。可使用交互式表格按键或描述搜索。每节显示该选项的成熟度，并标出已弃用的选项和有风险的组合。

CLI 从 `~/.codex/config.toml` 继承大多数默认值。在命令行传入的任何 `-c key=value` 覆盖项在该次调用中优先。更多信息见[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence)。

## 全局标志

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--add-dir` | `path` | 除主工作区外，再为额外目录授予写访问权限。多个路径可重复传入。 |
| `--approve-for-me, --not-so-yolo` | `boolean` | 使用自动审批审查，搭配 `on-request` 审批和 `workspace-write` 沙盒。与 `--sandbox` 和 `--yolo` 冲突；交互式 CLI 还会拒绝 `--ask-for-approval`。 |
| `--ask-for-approval, -a` | `on-request \| never` | 控制 Codex 在运行命令前何时暂停以等待人工审批。 |
| `--cd, -C` | `path` | 在智能体开始处理你的请求之前，设置其工作目录。 |
| `--config, -c` | `key=value` | 覆盖配置值。取值尽可能按 TOML 解析；否则使用字面字符串。 |
| `--dangerously-bypass-approvals-and-sandbox, --yolo` | `boolean` | 运行每条命令时都不需要审批且不启用沙盒。仅应在由外部加固的环境中使用。 |
| `--dangerously-bypass-hook-trust` | `boolean` | 本次调用中运行已启用的钩子（hook），无需持久化的钩子信任。仅用于已经审查过钩子来源的自动化。 |
| `--disable` | `feature` | 强制禁用一个功能标志（转换为 `-c features.<name>=false`）。可重复。 |
| `--enable` | `feature` | 强制启用一个功能标志（转换为 `-c features.<name>=true`）。可重复。 |
| `--image, -i` | `path[,path...]` | 向初始提示附加一个或多个图片文件。多个路径可用逗号分隔，或重复传入标志。 |
| `--local-provider` | `lmstudio \| ollama` | 选择与 `--oss` 配合使用的本地提供方，在本次运行中覆盖 `oss_provider`。 |
| `--model, -m` | `string` | 覆盖配置中设置的模型（例如 `gpt-6.2-sol`）。 |
| `--no-alt-screen` | `boolean` | 为 TUI 禁用备用屏幕模式（在本次运行中覆盖 `tui.alternate_screen`）。 |
| `--no-daemon` | `boolean` | 不通过共享后台服务器运行交互式 CLI。不能与 `--remote` 或 `codex agents` 组合使用。 |
| `--oss` | `boolean` | 使用本地开源模型提供方。Codex 会使用 `--local-provider`、你配置的 `oss_provider`，或提示你在 LM Studio 和 Ollama 之间选择。 |
| `--profile, -p` | `string` | 在基础用户配置之上叠加 `$CODEX_HOME/profile-name.config.toml`。 |
| `--remote` | `ws://host:port \| wss://host:port \| unix:// \| unix://PATH` | 通过 WebSocket 或 Unix 套接字连接远程 app-server 端点。`codex`、`codex agents`、`codex queue`、`codex resume`、`codex fork`、`codex archive`、`codex delete` 和 `codex unarchive` 支持该选项；其他子命令拒绝远程模式。 |
| `--remote-auth-token-env` | `ENV_VAR` | 从该环境变量读取 bearer token，并在使用 `--remote` 连接时发送。需要 `--remote`；token 仅通过 `wss://` URL 或仅限本地的 `ws://` URL 发送。 |
| `--sandbox, -s` | `read-only \| workspace-write \| danger-full-access` | 选择对模型生成的 shell 命令使用的沙盒策略。 |
| `--search` | `boolean` | 启用实时网络搜索（将 `web_search` 设为 `"live"`，而非默认的 `"cached"`）。 |
| `--strict-config` | `boolean` | 当 `config.toml` 包含此 Codex 版本无法识别的字段时报错。`codex`、`exec`、`review`、`resume`、`fork`、`app-server` 和 `exec-server` 等运行时命令支持该选项。 |
| `--worktree` | `boolean` | 在一个新的受管 Git 工作树中启动。支持新的交互式会话、`codex fork <SESSION_ID>`、`codex exec` 和 `codex exec fork`；需要本地执行。 |
| `PROMPT` | `string` | 可选的文本指令，用于启动会话。省略则启动不带预填消息的 TUI。 |

这些选项适用于基础 `codex` 命令。大多数会传播到子命令；例外情况见上文说明或相关命令的帮助。对于会传播的标志，请参照相关命令的帮助。例如 `codex exec --oss ...` 会将 `--oss` 应用于 `exec`。

## 命令总览

成熟度（Maturity）列使用功能成熟度标签，例如实验性（Experimental）、Beta、稳定（Stable）和已弃用（Deprecated）。这些标签的含义见[功能成熟度](https://learn.chatgpt.com/docs/feature-maturity)。

| 键 | 成熟度 | 详情 |
| --- | --- | --- |
| [`codex`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-interactive) | 稳定 | 启动终端界面（TUI）。接受上述全局标志，以及可选的提示或图片附件。 |
| [`codex agents`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-agents) | 稳定 | 在共享的本地或远程服务器上打开智能体命令中心。 |
| [`codex app`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-app) | 稳定 | 在 macOS 或 Windows 上启动 ChatGPT 桌面应用。在 macOS 上，Codex 可打开工作区路径；在 Windows 上，Codex 会打印要打开的路径。 |
| [`codex app-server`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-app-server) | 实验性 | 启动 Codex 应用服务器，用于本地开发或通过 stdio、WebSocket 或 Unix 套接字进行调试。 |
| [`codex archive`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-archive-and-codex-unarchive) | 稳定 | 按会话 ID 或会话名称归档已保存的交互式会话。 |
| [`codex completion`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-completion) | 稳定 | 为 Bash、Zsh、Fish 或 PowerShell 生成 shell 补全脚本。 |
| [`codex debug app-server send-message-v2`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-debug-app-server-send-message-v2) | 实验性 | 通过内置测试客户端发送单条 V2 消息，以调试 app-server。 |
| [`codex debug models`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-debug-models) | 实验性 | 打印 Codex 看到的原始模型目录，包含一个仅检查内置目录的选项。 |
| [`codex debug prompt-input`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-debug-prompt-input) | 实验性 | 将模型可见的提示输入列表渲染为 JSON，可选携带提示和图片。 |
| [`codex delete`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-delete) | 稳定 | 按会话 ID 或会话名称永久删除已保存的交互式会话。 |
| [`codex doctor`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-doctor) | 稳定 | 生成本地安装、配置、认证、运行时、Git、终端、app-server 和线程清单问题的诊断报告。 |
| [`codex exec`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-exec) | 稳定 | 以非交互方式运行 Codex。别名：`codex e`。将结果流式输出到 stdout 或 JSONL，恢复会话，或将会话 fork 为新会话。 |
| [`codex execpolicy`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-execpolicy) | 实验性 | 评估 execpolicy 规则文件，查看命令将被允许、提示还是阻止。 |
| [`codex features`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-features) | 稳定 | 列出功能标志，并在 `config.toml` 中持久启用或禁用它们。 |
| [`codex fork`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-fork) | 稳定 | 将先前的交互式会话 fork 为新聊天，保留原始记录。 |
| [`codex login`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-login) | 稳定 | 使用 ChatGPT OAuth、设备认证、API 密钥或通过标准输入（stdin）管道传入的访问令牌认证 Codex。 |
| [`codex logout`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-logout) | 稳定 | 移除已存储的认证凭据。 |
| [`codex mcp`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-mcp) | 稳定 | 管理 Model Context Protocol 服务器（列出、添加、移除、认证）。 |
| [`codex plugin`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-plugin) | 稳定 | 从已配置的市场源安装、列出和移除插件。 |
| [`codex plugin marketplace`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-plugin-marketplace) | 稳定 | 从 Git 或本地源添加、列出、升级或移除插件市场。 |
| [`codex queue`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-queue) | 稳定 | 按 UUID 或精确名称向现有会话排队一条文本消息。 |
| [`codex remote-control`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-remote-control) | 实验性 | 运行或管理本地 app-server 的远程控制，或创建短期配对码。 |
| [`codex resume`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-resume) | 稳定 | 按 ID 继续先前的交互式会话，或恢复最近的聊天。 |
| [`codex review`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-review) | 稳定 | 对未提交的更改、基础分支差异、某次提交或自定义审查指令运行非交互式审查。 |
| [`codex sandbox`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-sandbox) | 稳定 | 在 Codex 提供的 macOS、Linux 或 Windows 沙盒中运行任意命令。 |
| [`codex unarchive`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-archive-and-codex-unarchive) | 稳定 | 按会话 ID 或会话名称恢复已归档的交互式会话。 |
| [`codex update`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-update) | 稳定 | 当已安装版本支持自更新时，检查并应用 Codex CLI 更新。 |

## 命令详情

### `codex`（交互式）

不带子命令运行 `codex` 会启动交互式终端界面（TUI）。智能体接受上述全局标志以及图片附件。网络搜索默认为缓存模式；使用 `--search` 切换到实时浏览。对于低摩擦的本地工作，使用 `--sandbox workspace-write --ask-for-approval on-request`。

使用 `--remote ws://host:port` 或 `--remote wss://host:port` 将 TUI 连接到由 `codex app-server --listen ws://IP:PORT` 启动的 app server。对于本地 Unix 套接字，使用 `--remote unix://` 连接默认套接字，或使用 `--remote unix://PATH` 指定显式路径。当服务器要求使用 bearer token 进行 WebSocket 认证时，添加 `--remote-auth-token-env <ENV_VAR>`。

### `codex agents`

打开命令中心，在共享服务器上浏览聊天并在智能体之间切换。使用 `--remote <URL>` 连接远程服务器，使用 `--cd <DIR>` 设置新远程任务的目录。`codex agents` 不支持 `--no-daemon`。

### `codex queue`

为现有会话排队一条文本消息：

```
codex queue --thread <SESSION_ID> --message "Run the remaining checks"
```

`--thread` 接受 UUID 或精确的会话名称。当多个会话共享同一名称时使用 UUID。排队的消息使用该会话的模型。该命令仅接受文本。

添加 `--resume` 可排队消息，然后在会话尚未加载时恢复该会话。恢复需要正在运行的本地守护进程（daemon）或通过 `--remote` 选择的服务器。如果服务器需要 token，使用 `--remote-auth-token-env`。如果 Codex 无法恢复该会话，它会打印警告，仍以成功状态退出。

### `codex app-server`

在本地启动 Codex 应用服务器。这主要用于开发和调试，可能在不另行通知的情况下发生变化。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--analytics-default-enabled` | `boolean` | 除非用户在配置中选择退出，否则对第一方 app-server 客户端默认启用分析（analytics）。 |
| `--code-mode-host` | `http://HOST[:PORT] \| https://HOST[:PORT]` | 在线程间共享一个指向远程 Code Mode 主机的出站 HTTP/2 gRPC 连接。提供的 HTTP 或 HTTPS 源不能包含凭据、路径、查询或片段。 |
| `--listen` | `stdio:// \| ws://IP:PORT \| unix:// \| unix://PATH \| off` | 传输监听 URL。`stdio://` 用于 JSONL，`ws://IP:PORT` 用于 TCP WebSocket 端点，`unix://` 用于默认 Unix 套接字，`unix://PATH` 用于自定义 Unix 套接字，`off` 用于禁用本地传输。 |
| `--stdio` | `boolean` | 使用 stdio 传输。等价于 `--listen stdio://`，与 `--listen` 互斥。 |
| `--ws-audience` | `string` | 签名 bearer token 的预期 `aud` 声明。需要 `--ws-auth signed-bearer-token`。 |
| `--ws-auth` | `capability-token \| signed-bearer-token` | app-server WebSocket 客户端的认证模式。省略时禁用 WebSocket 认证；非本地监听器会在启动时警告。 |
| `--ws-issuer` | `string` | 签名 bearer token 的预期 `iss` 声明。需要 `--ws-auth signed-bearer-token`。 |
| `--ws-max-clock-skew-seconds` | `number` | 验证签名 bearer token 的 `exp` 和 `nbf` 声明时允许的时钟偏差。需要 `--ws-auth signed-bearer-token`。 |
| `--ws-shared-secret-file` | `absolute path` | 包含用于验证签名 JWT bearer token 的 HMAC 共享密钥的文件。与 `--ws-auth signed-bearer-token` 一起使用时必需。 |
| `--ws-token-file` | `absolute path` | 包含共享能力 token 的文件。与 `--ws-auth capability-token` 一起使用，除非你改为提供 `--ws-token-sha256`。 |
| `--ws-token-sha256` | `hexadecimal SHA-256 digest` | 能力 token 认证的预期 SHA-256 摘要。当客户端 token 来自其他来源时，用其代替 `--ws-token-file`。 |

`codex app-server --listen stdio://` 保留默认的 JSONL-over-stdio 行为，`codex app-server --stdio` 是该传输的别名。`--listen ws://IP:PORT` 为 app-server 客户端启用 WebSocket 传输。服务器接受 `ws://` 监听 URL；当客户端使用 `wss://` 连接时，请使用 TLS 终止或安全代理。使用 `--listen unix://` 在 Codex 的默认 Unix 套接字上接受 WebSocket 握手，或使用 `--listen unix:///absolute/path.sock` 选择套接字路径。如果你要为客户端绑定生成 schema，请添加 `--experimental` 以包含受限的字段和方法。

使用 `--code-mode-host https://code-mode.example.com` 通过 gRPC 将 app-server 进程中的所有线程连接到远程 Code Mode 主机。`--listen` 控制客户端如何连接到 app server。

### `codex remote-control`

运行 `codex remote-control` 时，若条件允许，会通过受管后台服务器启动远程控制，并带有前台回退。使用 `codex remote-control --no-daemon` 明确在前台运行。使用 `codex remote-control start` 启动启用远程控制的本地 app-server 守护进程，使用 `codex remote-control stop` 停止它。受管远程控制客户端和 SSH 远程工作流使用这些命令；在构建本地协议客户端时，它们不能替代 `codex app-server --listen`。

守护进程运行后，使用 `codex remote-control pair` 创建并打印短期手动配对码。向任何 remote-control 命令添加 `--json` 可获得机器可读输出。对于 `pair`，JSON 响应包含 `pairingCode`、`manualPairingCode`、`environmentId` 和 `expiresAt`。`--no-daemon` 仅适用于不带子命令的 `remote-control` 命令；不要将其与 `start`、`stop` 或 `pair` 组合使用。

### `codex app`

在 macOS 或 Windows 上从终端启动 ChatGPT 桌面应用。在 macOS 上，Codex 可打开特定工作区路径；在 Windows 上，Codex 会打印要打开的路径。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--download-url` | `url` | 安装期间使用的 ChatGPT 桌面应用安装程序 URL 的高级覆盖项。 |
| `PATH` | `path` | ChatGPT 桌面应用的工作区路径。在 macOS 上，Codex 打开此路径；在 Windows 上，Codex 打印该路径。 |

`codex app` 打开已安装的 ChatGPT 桌面应用，或在应用缺失时启动安装程序。在 macOS 上，Codex 打开所提供的工作区路径；在 Windows 上，它会打印安装后要打开的路径。

### `codex debug app-server send-message-v2`

使用内置的 app-server 测试客户端，通过 app-server 的 V2 线程/轮次（thread/turn）流程发送一条消息。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `USER_MESSAGE` | `string` | 通过内置 V2 测试客户端流程发送给 app-server 的消息文本。 |

该调试流程以 `experimentalApi: true` 初始化，启动一个线程，发送一个轮次，并流式接收服务器通知。可用它在本地复现和检查 app-server 协议行为。

### `codex debug models`

将 Codex 看到的原始模型目录打印为 JSON。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--bundled` | `boolean` | 跳过刷新，仅打印当前 Codex 二进制文件内置的模型目录。 |

当你只想检查当前二进制文件内置的目录、而不从远程模型端点刷新时，使用 `--bundled`。

### `codex debug prompt-input`

将模型可见的精确提示输入列表渲染为 JSON。在调试指令发现、会话上下文或提示构建时使用。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--image, -i` | `path[,path...]` | 向用户提示附加一个或多个图片。多个路径可用逗号分隔，或重复传入标志。 |
| `PROMPT` | `string` | 可选用户提示，附加在会话上下文之后。 |

### `codex review`

以非交互方式运行代码审查。必须恰好选择一个审查目标，或以提示形式传入自定义审查指令。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--base` | `branch` | 对照指定基础分支审查更改。 |
| `--commit` | `SHA` | 审查指定提交引入的更改。 |
| `--strict-config` | `boolean` | 当 `config.toml` 包含此 Codex 版本无法识别的字段时报错。 |
| `--title` | `string` | 设置审查摘要中显示的提交标题。需要 `--commit`。 |
| `--trust` | `boolean` | 在本次审查和未来聊天中信任此项目，包括其配置的 MCP 服务器。Codex 会拒绝明确标记为不受信任的项目。 |
| `--uncommitted` | `boolean` | 审查已暂存、未暂存和未跟踪的更改。 |
| `PROMPT` | `string \| - (read stdin)` | 自定义审查指令。使用 `-` 从标准输入（stdin）读取指令。 |

`--uncommitted`、`--base`、`--commit` 和自定义 `PROMPT` 相互冲突。`--title` 只能与 `--commit` 一起使用。

### `codex archive` 和 `codex unarchive`

按会话 ID 或会话名称归档或恢复已保存的交互式会话。当你希望整理会话选择器而不删除记录时使用这些命令。会话 ID 优先于会话名称。

归档或恢复会话时，Codex 还会尝试归档或恢复它派生的子智能体会话，包括这些会话的后代。

```
codex archive <SESSION>
codex unarchive <SESSION>
```

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--remote` | `ws://host:port \| wss://host:port \| unix:// \| unix://PATH` | 在更改归档状态之前连接远程 app-server 端点。 |
| `--remote-auth-token-env` | `ENV_VAR` | 当 `--remote` 需要认证时，从该环境变量读取 bearer token。 |
| `SESSION` | `session ID \| session name` | 要归档或恢复的已保存会话。会话 ID 优先于会话名称。 |

### `codex delete`

按会话 ID 或会话名称永久删除已保存的交互式会话。仅在你想移除记录而不是将其从活动会话列表中隐藏时使用。

```
codex delete <SESSION>
codex delete <SESSION_UUID> --force
```

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--force` | `boolean` | 删除时不提示。会话参数必须是 UUID；名称仍需要交互式确认。 |
| `--remote` | `ws://host:port \| wss://host:port \| unix:// \| unix://PATH` | 在删除会话之前连接远程 app-server 端点。 |
| `--remote-auth-token-env` | `ENV_VAR` | 当 `--remote` 需要认证时，从该环境变量读取 bearer token。 |
| `SESSION` | `session ID \| session name` | 要删除的已保存会话。会话 ID 优先于会话名称。 |

`--force` 只能与会话 UUID 一起使用。命名会话仍需要确认，这样 Codex 不会在未提示的情况下删除重复或存在歧义的名称。

### `codex completion`

生成 shell 补全脚本，并将输出重定向到合适的位置，例如 `codex completion zsh > "${fpath[1]}/_codex"`。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `SHELL` | `bash \| zsh \| fish \| power-shell \| elvish` | 要为其生成补全的 shell。输出打印到 stdout。 |

### `codex doctor`

在提交支持问题前或调查损坏的 Codex 安装时，生成本地诊断报告。报告检查安装、配置、认证、运行时、Git、终端、app-server 和线程清单的健康状况。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--all` | `boolean` | 在详细的可读报告中展开长列表。 |
| `--ascii` | `boolean` | 在可读输出中使用 ASCII 状态标签和分隔符。 |
| `--json` | `boolean` | 输出经脱敏处理的机器可读支持报告。 |
| `--network-only` | `boolean` | 将检查限制为配置、网络环境、提供方 HTTP 连接性和 Responses WebSocket 连接性。 |
| `--no-color` | `boolean` | 在可读输出中禁用 ANSI 颜色。 |
| `--summary` | `boolean` | 仅显示分组的检查行和最终计数摘要。 |

### `codex features`

管理存储在 `$CODEX_HOME/config.toml` 中的功能标志。`enable` 和 `disable` 命令会持久化更改，使其应用于未来会话。`features` 子命令不接受 `--profile`。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `Disable subcommand` | `codex features disable <feature>` | 在 `$CODEX_HOME/config.toml` 中持久禁用一个功能标志。 |
| `Enable subcommand` | `codex features enable <feature>` | 在 `$CODEX_HOME/config.toml` 中持久启用一个功能标志。 |
| `List subcommand` | `codex features list` | 显示已知功能标志、其成熟度阶段及生效状态。 |

### `codex exec`

使用 `codex exec`（或简写 `codex e`）进行应在无人交互情况下完成的脚本化或 CI 风格运行。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--approve-for-me, --not-so-yolo` | `boolean` | 使用自动审批审查，搭配 `on-request` 审批和 `workspace-write` 沙盒。与 `--sandbox` 和 `--yolo` 冲突；交互式 CLI 还会拒绝 `--ask-for-approval`。 |
| `--cd, -C` | `path` | 在执行任务前设置工作区根目录。 |
| `--color` | `always \| never \| auto` | 控制 stdout 中的 ANSI 颜色。 |
| `--cyber-access-program` | `standard \| daybreak_blue \| daybreak_red` | 为此轮次请求一个网络访问计划（cyber access program）（实验性，仅限 OpenAI 提供方）。需要账户和模型具备访问权限。在审查模式下不可用。fork 需要提示。 |
| `--dangerously-bypass-approvals-and-sandbox, --yolo` | `boolean` | 绕过审批提示和沙盒。危险——仅在隔离的运行器内使用。 |
| `--dangerously-bypass-hook-trust` | `boolean` | 本次调用中运行已启用的钩子，无需持久化的钩子信任。仅用于已经审查过钩子来源的自动化。 |
| `--ephemeral` | `boolean` | 运行时不将会话 rollout 文件持久化到磁盘。 |
| `--ignore-rules` | `boolean` | 本次运行不加载用户或项目的 execpolicy `.rules` 文件。 |
| `--ignore-user-config` | `boolean` | 不加载 `$CODEX_HOME/config.toml`。认证仍使用 `CODEX_HOME`。 |
| `--image, -i` | `path[,path...]` | 向第一条消息附加图片。可重复；支持逗号分隔的列表。 |
| `--json, --experimental-json` | `boolean` | 打印以换行分隔的 JSON 事件，而非格式化文本。 |
| `--local-provider` | `lmstudio \| ollama` | 选择与 `--oss` 配合使用的本地提供方，在本次运行中覆盖 `oss_provider`。 |
| `--model, -m` | `string` | 覆盖本次运行配置的模型。 |
| `--oss` | `boolean` | 使用本地开源提供方。Codex 使用 `--local-provider` 或你配置的 `oss_provider`；若两者均未设置，则以错误退出。 |
| `--output-last-message, -o` | `path` | 将助手的最终消息写入文件。便于下游脚本处理。 |
| `--output-schema` | `path` | 模型最终响应的 JSON Schema 路径。 |
| `--profile, -p` | `string` | 在基础用户配置之上叠加 `$CODEX_HOME/profile-name.config.toml`。 |
| `--sandbox, -s` | `read-only \| workspace-write \| danger-full-access` | 模型生成命令的沙盒策略。默认为配置值。 |
| `--skip-git-repo-check` | `boolean` | 允许在 Git 仓库外运行（适用于一次性目录）。 |
| `--thread-source` | `SOURCE` | 为新线程或 fork 的线程设置来源标签。恢复线程时保留其原始标签。 |
| `--trust` | `boolean` | 为本次运行和未来聊天保存项目信任，即使使用 `--ephemeral` 也是如此。与 `--ignore-user-config` 冲突。 |
| `--worktree` | `boolean` | 在受管 Git 工作树中运行新会话或 fork 的会话。需要本地执行；不能与 `resume`、`review`、`--ephemeral` 或 `--ignore-user-config` 组合使用。 |
| `-c, --config` | `key=value` | 非交互式运行的内联配置覆盖（可重复）。 |
| `PROMPT` | `string \| - (read stdin)` | 任务的初始指令。使用 `-` 从 stdin 管道传入提示。 |
| `Resume subcommand` | `codex exec resume [SESSION_ID]` | 按 ID 恢复 exec 会话，或添加 `--last` 继续当前工作目录中最近的会话。添加 `--all` 以考虑任意目录中的会话。接受可选的后续提示。 |

Codex 默认写入格式化输出。添加 `--json` 可接收以换行分隔的 JSON 事件（每个状态变更一条）。可选的 `resume` 子命令可让你继续非交互式任务。使用 `--last` 选择当前工作目录中最近的会话，或添加 `--all` 在所有会话中搜索：

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--all` | `boolean` | 选择最近会话时，包含当前工作目录之外的会话。 |
| `--image, -i` | `path[,path...]` | 向后续提示附加一个或多个图片。多个路径可用逗号分隔，或重复传入标志。 |
| `--last` | `boolean` | 恢复当前工作目录中最近的聊天。 |
| `PROMPT` | `string \| - (read stdin)` | 恢复后立即发送的可选后续指令。 |
| `SESSION_ID` | `uuid \| session name` | 恢复指定会话。省略并配合 `--last` 继续最近的会话。 |

使用 `codex exec fork <SESSION_ID> [PROMPT]` 将已保存会话复制为新会话。会话参数接受 UUID 或名称。不带提示时，Codex 创建 fork 但不启动轮次。传入 `-` 作为提示以从 stdin 读取，或添加 `--image` 附加图片。

使用图片、`--output-schema`、`--output-last-message` 或 `--ephemeral` 时需要提供提示。

添加 `--worktree` 到新运行或 fork 的运行中，以创建受管 Git 工作树：

```
codex exec --worktree "implement the next step"
codex exec fork <SESSION_ID> --worktree "try an alternative approach"
```

`--worktree` 需要本地执行。不要将其与 `resume`、`review`、`--ephemeral` 或 `--ignore-user-config` 组合使用。

### `codex execpolicy`

在保存 `execpolicy` 规则文件之前对其进行检查。`codex execpolicy check` 接受一个或多个 `--rules` 标志（例如 `~/.codex/rules` 下的文件），并输出 JSON，显示最严格的决策以及所有匹配的规则。添加 `--pretty` 可格式化输出。`execpolicy` 命令目前处于预览（preview）阶段。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--pretty` | `boolean` | 美化打印 JSON 结果。 |
| `--rules, -r` | `path (repeatable)` | 要评估的 execpolicy 规则文件路径。提供多个标志可组合多个文件中的规则。 |
| `COMMAND...` | `var-args` | 要按指定策略检查的命令。 |

### `codex login`

使用 ChatGPT 账户、API 密钥或访问令牌认证 CLI。不带标志时，Codex 打开浏览器进行 ChatGPT OAuth 流程。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--device-auth` | `boolean` | 使用 OAuth 设备码流程，而非启动浏览器窗口。 |
| `--with-access-token` | `boolean` | 从 stdin 读取访问令牌（例如 `printenv CODEX_ACCESS_TOKEN \| codex login --with-access-token`）。 |
| `--with-api-key` | `boolean` | 从 stdin 读取 API 密钥（例如 `printenv OPENAI_API_KEY \| codex login --with-api-key`）。 |
| `status subcommand` | `codex login status` | 打印当前认证模式，已登录时以 0 退出。 |

存在凭据时，`codex login status` 以 `0` 退出，这有助于自动化脚本。

### `codex logout`

移除 API 密钥和 ChatGPT 认证的已保存凭据。该命令没有标志。

### `codex mcp`

管理存储在 `~/.codex/config.toml` 中的 Model Context Protocol 服务器条目。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `add <name>` | `-- <command...> \| --url <value>` | 使用 stdio 启动命令或可流式 HTTP URL 注册服务器。stdio 传输支持 `--env KEY=VALUE`。 |
| `get <name>` | `--json` | 显示特定服务器配置。`--json` 打印原始配置条目。 |
| `list` | `--json` | 列出已配置的 MCP 服务器。添加 `--json` 获取机器可读输出。 |
| `login <name>` | `[--scopes scope1,scope2] [--no-browser] [--oauth-client-registration auto\|cimd\|dcr]` | 登录到支持 OAuth 的可流式 HTTP 服务器。使用 `--no-browser` 时，在浏览器中打开打印的 URL，并将完整重定向 URL 粘贴到 CLI 中。 |
| `logout <name>` |  | 移除可流式 HTTP 服务器已存储的 OAuth 凭据。 |
| `remove <name>` |  | 删除已存储的 MCP 服务器定义。 |

`add` 子命令同时支持 stdio 和可流式 HTTP 传输：

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--bearer-token-env-var` | `ENV_VAR` | 连接可流式 HTTP 服务器时，其值作为 bearer token 发送的环境变量。 |
| `--env KEY=VALUE` | `repeatable` | 启动 stdio 服务器时应用的环境变量赋值。 |
| `--oauth-client-id` | `CLIENT_ID` | 可流式 HTTP MCP 服务器的 OAuth 客户端标识符。需要 `--url`。 |
| `--oauth-resource` | `RESOURCE` | 登录可流式 HTTP MCP 服务器期间包含的 OAuth 资源参数。需要 `--url`。 |
| `--url` | `https://…` | 注册可流式 HTTP 服务器而非 stdio。与 `COMMAND...` 互斥。 |
| `COMMAND...` | `stdio transport` | 启动 MCP 服务器的可执行文件及参数。在 `--` 之后提供。 |

OAuth 操作（`login`、`logout`）仅适用于可流式 HTTP 服务器（且仅当服务器支持 OAuth 时）。

### `codex plugin`

从已配置的市场安装、列出和移除插件。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `add <plugin[@marketplace]>` | `[--marketplace, -m NAME] [--json]` | 从已配置的市场安装插件。当插件参数省略 `@marketplace` 时，使用 `--marketplace` 或 `-m`。 |
| `list` | `[--marketplace, -m NAME] [--available --json] [--json]` | 列出已安装插件。使用 `--json` 时，输出包含 `installed` 和 `available` 数组；`--available` 包含未安装的市场插件，且需要 `--json`。 |
| `marketplace` |  | 管理已配置的市场源。见下文 `codex plugin marketplace`。 |
| `remove <plugin[@marketplace]>` | `[--marketplace, -m NAME] [--json]` | 从本地配置和缓存中移除已安装插件。使用 `--json` 获取适合自动化的输出。 |

`codex plugin add --json` 打印 `pluginId`、`name`、`marketplaceName`、`version`、`installedPath` 和 `authPolicy`。`codex plugin list --json` 打印 `installed` 和 `available` 数组。条目包括 `pluginId`、`name`、`marketplaceName`、`version`、`installed`、`enabled`、`source`、`installPolicy`、`authPolicy`，以及在可用时包含 `marketplaceSource`，其值为已配置的市场源类型和取值。`codex plugin remove --json` 打印 `pluginId`、`name` 和 `marketplaceName`。

### `codex plugin marketplace`

管理 Codex 可浏览并从中安装插件的插件市场源。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `add <source>` | `[--ref REF] [--sparse PATH] [--json]` | 从 GitHub 简写、Git URL、SSH URL 或本地市场根目录安装插件市场。`--sparse` 仅支持 Git 源，且可重复。 |
| `list` | `[--json]` | 显示 Codex 当前考虑的插件市场以及每个市场的根路径。 |
| `remove <marketplace-name>` | `[--json]` | 移除已配置的插件市场。 |
| `upgrade [marketplace-name]` | `[--json]` | 刷新一个已配置的 Git 市场；未提供名称时，刷新所有已配置的 Git 市场。 |

`codex plugin marketplace add` 接受 GitHub 简写（如 `owner/repo` 或 `owner/repo@ref`）、HTTP 或 HTTPS Git URL、SSH Git URL 以及本地市场根目录。使用 `--ref` 固定 Git ref，重复 `--sparse PATH` 以对 Git 支持的插件市场仓库使用稀疏检出。

`codex plugin marketplace list` 打印作用范围内的市场名称和根路径，包括隐式发现的默认市场和已配置的市场快照。

向 marketplace add、list、upgrade 或 remove 命令添加 `--json` 可获取适合自动化的输出。market add 的 JSON 包含 `marketplaceName`、`installedRoot` 和 `alreadyAdded`；list JSON 包含 `marketplaces` 数组，其中包含 `name`、`root` 和可选的 `marketplaceSource`；upgrade JSON 包含 `selectedMarketplaces`、`upgradedRoots` 和 `errors`；remove JSON 包含 `marketplaceName` 和 `installedRoot`。

### `codex mcp-server`

`codex mcp-server` 命令和独立的 `codex-mcp-server` 二进制文件已被移除。请改用 [Codex app server](https://learn.chatgpt.com/docs/app-server)。

### `codex resume`

按 ID 继续交互式会话，或恢复最近的聊天。除非传入 `--all`，否则 `codex resume` 将 `--last` 限定在当前工作目录。它接受模型和沙盒覆盖项，但不接受 `--worktree`。

如果当前工作目录与会话保存的目录不同，Codex 会询问使用哪个目录。将 [`tui.resume_cwd`](https://learn.chatgpt.com/docs/config-file/config-reference) 设为 `"current"` 或 `"session"`，可在不提示的情况下复用该选择。显式的 `--cd`（`-C`）覆盖优先于 `tui.resume_cwd`。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--all` | `boolean` | 选择最近会话时，包含当前工作目录之外的会话。 |
| `--include-non-interactive` | `boolean` | 在选择器和 `--last` 选择中包含非交互式会话。 |
| `--last` | `boolean` | 跳过选择器，恢复当前工作目录中最近的聊天。 |
| `SESSION_ID` | `uuid \| session name` | 恢复指定会话。省略并配合 `--last` 继续最近的会话。 |

### `codex fork`

将先前的交互式会话 fork 为新聊天。默认情况下，`codex fork` 打开会话选择器。使用 `--last` fork 当前目录中最近的会话。使用 `--last --all` fork 所有目录中最近的会话。

当当前目录与保存的会话目录不同时，`codex fork` 使用与 `codex resume` 相同的工作目录提示和 `tui.resume_cwd` 设置。

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--all` | `boolean` | 在选择器中显示当前工作目录之外的会话。 |
| `--last` | `boolean` | 跳过选择器，自动 fork 最近的聊天。 |
| `SESSION_ID` | `uuid` | fork 指定会话。省略并配合 `--last` fork 最近的会话。 |

要 fork 到受管 Git 工作树中，运行 `codex fork <SESSION_ID> --worktree`。这需要显式会话 ID 和本地执行；不支持 `--last` 或会话选择器。

### `codex sandbox`

使用沙盒辅助工具，在 Codex 内部使用的相同策略下运行命令。

#### macOS seatbelt 沙盒

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--allow-unix-socket` | `path` | 允许沙盒中的命令绑定或连接位于此路径之下的 Unix 套接字。重复传入可允许多个路径。 |
| `--cd, -C` | `DIR` | 用于解析配置档案和执行命令的工作目录。需要 `--permission-profile`。 |
| `--config, -c` | `key=value` | 将配置覆盖项传入沙盒运行（可重复）。 |
| `--include-managed-config` | `boolean` | 解析显式权限档案时包含受管要求。需要 `--permission-profile`。 |
| `--log-denials` | `boolean` | 在命令运行期间使用 `log stream` 捕获 macOS 沙盒拒绝记录，并在退出后打印。 |
| `--permission-profile, -P` | `NAME` | 从当前生效的配置栈应用一个命名权限档案。 |
| `--profile, -p` | `NAME` | 在基础用户配置之上叠加 `$CODEX_HOME/NAME.config.toml`。 |
| `COMMAND...` | `var-args` | 在 macOS Seatbelt 下执行的 shell 命令。`--` 之后的所有内容都会转发。 |

#### Linux 沙盒

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--cd, -C` | `DIR` | 用于解析配置档案和执行命令的工作目录。需要 `--permission-profile`。 |
| `--config, -c` | `key=value` | 启动沙盒前应用的配置覆盖（可重复）。 |
| `--include-managed-config` | `boolean` | 解析显式权限档案时包含受管要求。需要 `--permission-profile`。 |
| `--permission-profile, -P` | `NAME` | 从当前生效的配置栈应用一个命名权限档案。 |
| `--profile, -p` | `NAME` | 在基础用户配置之上叠加 `$CODEX_HOME/NAME.config.toml`。 |
| `COMMAND...` | `var-args` | 在 bubblewrap 文件系统隔离和 seccomp 过滤下执行的命令。在 `--` 之后提供可执行文件。 |

#### Windows

| 键 | 类型 / 取值 | 详情 |
| --- | --- | --- |
| `--cd, -C` | `DIR` | 用于解析配置档案和执行命令的工作目录。需要 `--permission-profile`。 |
| `--config, -c` | `key=value` | 启动沙盒前应用的配置覆盖（可重复）。 |
| `--include-managed-config` | `boolean` | 解析显式权限档案时包含受管要求。需要 `--permission-profile`。 |
| `--permission-profile, -P` | `NAME` | 从当前生效的配置栈应用一个命名权限档案。 |
| `--profile, -p` | `NAME` | 在基础用户配置之上叠加 `$CODEX_HOME/NAME.config.toml`。 |
| `COMMAND...` | `var-args` | 在原生 Windows 沙盒下执行的命令。在 `--` 之后提供可执行文件。 |

在移除旧版 Windows 沙盒之前，停止使用它的应用。如果已安装沙盒预配（provisioning）服务，也请将其停止。然后以管理员身份运行 `codex sandbox uninstall`。该命令会移除机器范围的沙盒账户和网络规则。它会保留你的 Codex 主目录，包括沙盒目录和文件系统权限。

### `codex update`

当已安装版本支持自更新时，检查并应用 Codex CLI 更新。调试构建会打印一条消息，提示你改为安装发布构建。

## 标志组合与安全提示

- 对于可以保持在工作区内的无人值守本地工作，使用 `--sandbox workspace-write`，并避免使用 `--dangerously-bypass-approvals-and-sandbox`，除非你位于专用的沙盒虚拟机中。
- 当你需要为 Codex 授予更多目录的写访问权限时，优先使用 `--add-dir`，而不是强制使用 `--sandbox danger-full-access`。
- 在 CI 中将 `--json` 与 `--output-last-message` 搭配使用，以捕获机器可读的进度和最终的自然语言摘要。

## 交互式快捷键

- 输入 `@` 搜索工作区中的文件，并将其路径添加到提示中。
- 按 `Up` 或 `Down` 恢复草稿历史。
- 按 `Ctrl`+`R` 搜索提示历史，然后按 `Enter` 使用匹配项，或按 `Escape` 取消。
- 按 `Ctrl`+`O` 复制最近完成的响应。运行 `/copy` 选择要复制的内容。
- 在行首加 `!`，在当前审批和沙盒设置下运行本地 shell 命令。
- 在 Codex 工作时按 `Tab`，将后续提示、斜杠命令或 shell 命令排队到下一轮次。
- 在 Codex 工作时按 `Enter`，将新指令注入当前轮次。
- 在输入框为空时连按两次 `Escape`，编辑上一条用户消息并从该处 fork 聊天。
- 按 `Ctrl`+`C` 或运行 `/exit` 关闭会话。

## 相关资源

- [Codex CLI 概览](https://learn.chatgpt.com/docs/cli)：安装、升级和快速提示。
- [配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)：持久保存模型和提供方等默认值。
- [高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced)：配置档案、提供方、沙盒调优和集成。
- [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)：Codex 智能体能力与最佳实践的概念概览。

斜杠命令为你提供快速、键盘优先的 Codex 控制方式。在输入框中输入 `/` 打开斜杠弹出菜单，选择一个命令，Codex 就会执行相应操作，例如切换模型、调整权限或总结长聊天，而无需离开终端。

本指南说明如何：

- 为任务找到合适的内置斜杠命令
- 使用 `/model`、`/fast`、`/permissions`、`/approve`、`/raw`、`/agents`、`/subagents` 和 `/status` 等命令引导活动会话

## 内置斜杠命令

Codex 自带以下命令。打开斜杠弹出菜单并开始输入命令名称以筛选列表。当命令提示参数时，按 `Tab` 补全高亮的参数。例如，输入 `/mcp lo` 并按 `Tab` 补全为 `/mcp login`。

当聊天已在运行时，你可以输入斜杠命令并按 `Tab` 将其排队到下一轮次。Codex 在运行排队命令时才会解析它们，因此命令菜单和错误会在当前轮次结束后出现。在你排队该命令之前，斜杠补全仍然有效。

| 命令 | 用途 | 何时使用 |
| --- | --- | --- |
| [`/permissions`](#update-permissions-with-permissions) | 设置 Codex 在无需先询问的情况下可以做什么。 | 在会话中途放宽或收紧审批要求，例如在 Auto 和 Read Only 之间切换。 |
| [`/ide`](#include-ide-context-with-ide) | 包含打开的文件、当前选区和其它 IDE 上下文。 | 将编辑器上下文带入下一条提示，无需重新解释 IDE 中打开的内容。 |
| [`/config`](#change-terminal-preferences-with-config) | 搜索并更改终端偏好设置。 | 调整主题、通知、键盘快捷键或文本选择。 |
| [`/keymap`](#remap-tui-shortcuts-with-keymap) | 重新映射 TUI 键盘快捷键。 | 检查并持久化 `config.toml` 中的自定义快捷键绑定。 |
| [`/vim`](#toggle-vim-mode-with-vim) | 切换输入框的 Vim 模式。 | 在 Vim 普通/插入行为与默认输入框编辑模式之间切换。 |
| [`/setup-default-sandbox`](#set-up-the-elevated-windows-sandbox-with-setup-default-sandbox) | 设置提权后的智能体沙盒（仅限 Windows）。 | 在 Codex 提供提权设置后，替换降级的 Windows 沙盒。 |
| [`/agents`](#manage-chats-with-agents) | 打开智能体命令中心。 | 在已连接的服务器上浏览聊天并在智能体之间切换。 |
| [`/subagents`](#switch-agent-threads-with-subagents) | 切换活动子智能体线程。 | 从当前会话检查或继续子智能体中的工作。 |
| [`/apps`](#browse-apps-with-apps) | 浏览应用（连接器）并将其插入提示。 | 在让 Codex 使用某个应用之前，将其以 `$app-slug` 附加。 |
| [`/plugins`](#browse-plugins-with-plugins) | 浏览已安装和可发现的插件。 | 检查插件工具、安装建议的插件，或管理插件可用性。 |
| [`/hooks`](#view-and-manage-lifecycle-hooks-with-hooks) | 查看并管理生命周期钩子。 | 检查已配置的钩子，信任新增或更改的钩子，或在非受管钩子运行前将其禁用。 |
| [`/clear`](#clear-the-terminal-and-start-a-new-chat-with-clear) | 清空终端并开始新聊天。 | 当你想要全新开始时，同时重置可见 UI 和聊天上下文。 |
| [`/rename`](#rename-the-current-chat-with-rename) | 重命名当前聊天。 | 不离开 TUI 即可为已保存会话起一个容易识别的名称。 |
| [`/archive`](#archive-the-current-session-with-archive) | 归档当前会话。 | 从活动会话列表中移除当前会话，而不删除其记录。 |
| [`/delete`](#delete-the-current-session-with-delete) | 永久删除当前会话。 | 当归档不够时，移除记录和后代会话。 |
| [`/compact`](#keep-transcripts-lean-with-compact) | 总结可见聊天以释放 token。 | 在长时间运行后使用，让 Codex 保留要点而不撑爆上下文窗口。 |
| [`/copy`](#copy-the-latest-response-with-copy) | 复制响应、代码块或引用。 | 无需使用菜单，按 `Ctrl`+`O` 复制最近完成的响应。 |
| [`/diff`](#review-changes-with-diff) | 显示 Git diff，包括 Git 尚未跟踪的文件。 | 在提交或运行测试前审查 Codex 的编辑。 |
| [`/exit`](#exit-the-cli-with-quit-or-exit) | 退出 CLI（与 `/quit` 相同）。 | 另一种写法；两个命令都会退出会话。 |
| [`/experimental`](#toggle-experimental-features-with-experimental) | 切换实验性功能。 | 启用网络代理（Network proxy）或运行时阻止休眠（Prevent sleep while running）等选项。 |
| [`/approve`](#approve-an-auto-review-denial-with-approve) | 批准对最近一次自动审查拒绝的重试一次。 | 重试自动审查者拒绝的命令或操作。 |
| [`/memories`](#configure-memories-with-memories) | 配置记忆（memories）的使用和生成。 | 不离开 TUI 即可开启或关闭记忆注入或记忆生成。 |
| [`/skills`](#use-skills-with-skills) | 浏览并使用技能（skills）。 | 通过选择相关的本地技能改进特定任务的行为。 |
| [`/import`](#import-claude-code-or-cursor-setup-with-import) | 导入 Claude Code 或 Cursor 的设置、项目和聊天。 | 将受支持的外部智能体产物迁移到 Codex 配置和本地文件。 |
| [`/feedback`](#send-feedback-with-feedback) | 发送反馈或保存诊断 ZIP。 | 报告问题或向支持团队分享诊断信息。 |
| [`/init`](#generate-agentsmd-with-init) | 在当前目录生成 `AGENTS.md` 脚手架。 | 记录你正在工作的仓库或子目录的持久指令。 |
| [`/logout`](#sign-out-with-logout) | 退出 Codex 登录。 | 使用共享机器时清除本地凭据。 |
| [`/mcp`](#list-mcp-tools-with-mcp) | 列出已配置的 Model Context Protocol（MCP）工具。 | 检查 Codex 在会话期间可以调用哪些外部工具；添加 `verbose` 查看服务器详情。 |
| [`/mention`](#highlight-files-with-mention) | 将文件附加到聊天。 | 让 Codex 关注你希望它接下来检查的特定文件或文件夹。 |
| [`/model`](#set-the-active-model-with-model) | 选择活动模型（以及可用的推理强度）。 | 如果你的工作区有访问权限，选择 GPT-6.2 Sol 用于日常编码。 |
| [`/presets`](#reuse-prompts-and-commands-with-presets) | 保存并运行提示或斜杠命令。 | 调出你常用的命令或提示。 |
| [`/fast`](#toggle-fast-mode-with-fast) | 当模型目录提供快速（Fast）服务层级时切换该层级。 | 开启或关闭当前模型的 Fast 层级并持久化该选择。 |
| [`/daybreak`](#toggle-daybreak) | 当账户和模型符合条件时切换 Daybreak。 | 为聊天使用已批准的网络访问计划。 |
| [`/voice`](#talk-to-codex-with-voice) | 在可用时开始或停止语音对话。 | 在支持语音的终端构建中与 Codex 对话。 |
| [`/plan`](#switch-to-plan-mode-with-plan) | 切换到计划模式，并可选发送提示。 | 在实现工作开始前，让 Codex 提出执行计划。 |
| [`/goal`](#set-or-view-a-task-goal-with-goal) | 设置、编辑、暂停、恢复、查看或清除任务目标。 | 为 Codex 提供一个在较大任务运行期间持续跟踪的目标。 |
| [`/ps`](#check-background-terminals-with-ps) | 显示后台终端及其最近输出。 | 不离开主记录即可检查长时间运行的命令。 |
| [`/stop`](#stop-background-terminals-with-stop) | 停止所有后台终端。 | 取消当前会话启动的后台终端工作。 |
| [`/fork`](#fork-the-current-chat-with-fork) | 将当前聊天 fork 为新聊天。 | 从活动会话分支以探索新方法，同时不丢失当前记录。 |
| [`/app`](#continue-in-the-desktop-app-with-app) | 在 ChatGPT 桌面应用中继续当前会话。 | 在 macOS 或 Windows 上从 TUI 转到桌面应用。 |
| [`/side`, `/btw`](#start-a-side-chat-with-side) | 打开侧边聊天（side chat）。 | 提出聚焦的后续问题，而不打断主聊天的记录。 |
| [`/raw`](#toggle-raw-scrollback-with-raw) | 切换原始回滚模式。 | 在审查长输出时，让终端选择和复制减少格式化干扰。 |
| [`/resume`](#resume-a-saved-chat-with-resume) | 从会话列表恢复已保存的聊天。 | 继续之前 CLI 会话的工作，而无需从头开始。 |
| [`/new`](#start-a-new-chat-with-new) | 在同一 CLI 会话中开始新聊天。 | 当你想在同一仓库中使用全新提示时，重置聊天上下文而不离开 CLI。 |
| [`/quit`](#exit-the-cli-with-quit-or-exit) | 退出 CLI。 | 立即离开会话。 |
| [`/review`](#ask-for-a-working-tree-review-with-review) | 请 Codex 审查你的工作树。 | 在 Codex 完成工作后运行，或在你想让另一双眼睛检查本地更改时运行。 |
| [`/status`](#inspect-the-session-with-status) | 显示会话配置和 token 使用情况。 | 确认活动模型、审批策略、可写根目录和剩余上下文容量。 |
| [`/usage`](#view-account-usage-with-usage) | 查看账户 token 使用情况或使用速率限制重置。 | 在 TUI 内检查每日、每周或累计的 ChatGPT token 活动。 |
| [`/debug-config`](#inspect-config-layers-with-debug-config) | 打印配置层级和需求诊断信息。 | 调试优先级和策略要求，包括实验性网络约束。 |
| [`/statusline`](#configure-footer-items-with-statusline) | 交互式配置 TUI 状态栏字段。 | 选择并重新排序页脚项（model/context/limits/git/tokens/session），并持久化到 config.toml。 |
| [`/title`](#configure-terminal-title-items-with-title) | 交互式配置终端窗口或标签页标题字段。 | 选择并重新排序项目、状态、线程、分支、模型和任务进度等标题项。 |
| [`/theme`](#choose-a-syntax-theme-with-theme) | 选择语法高亮主题。 | 预览并持久化终端语法高亮主题。 |
| [`/pets`, `/pet`](#choose-a-terminal-pet-with-pets) | 选择或隐藏终端宠物。 | 用内置或自定义的陪伴宠物个性化 TUI。 |
| [`/tui`](#choose-the-terminal-mode-with-tui) | 为下次启动选择终端模式。 | 在终端回滚与全屏记录之间切换。 |
| [`/export`](#export-a-conversation-with-export) | 将对话导出为 Markdown。 | 将完整记录保存到文件或复制到剪贴板。 |
| [`/recap`](#summarize-the-chat-with-recap) | 生成当前对话的摘要。 | 在不压缩上下文的情况下了解聊天进展。 |
| [`/cd`](#change-directories-with-cd) | 更改会话的工作目录。 | 在另一个目录中继续空闲的主聊天。 |
| [`/pwd`, `/cwd`](#change-directories-with-cd) | 显示工作目录。 | 检查活动会话使用的目录。 |
| [`/worktree`](#continue-in-a-worktree-with-worktree) | 在受管 Git 工作树中开始或继续聊天。 | 在本地仓库的单独检出中进行工作。 |
| [`/daemon`](#manage-the-background-server-with-daemon) | 打开后台服务器控制。 | 检查连接并管理由 Codex 拥有的本地服务器。 |
| [`/warnings`](#inspect-warnings-with-warnings) | 查看保留的警告和诊断信息。 | 回顾会话期间出现的警告。 |

`/quit` 和 `/exit` 都会退出 CLI。仅在保存或提交重要工作后使用它们。

使用 `/permissions` 调整 Codex 在无需先询问的情况下可以做什么。仅当你需要重试最近被自动审查拒绝的操作时使用 `/approve`。

## 用斜杠命令控制会话

以下工作流程可在不重启 Codex 的情况下让会话保持正轨。

### 使用 `/config` 更改终端偏好设置

输入 `/config` 打开终端偏好设置。按组浏览设置，或按 `/` 搜索。Codex 会自动保存你的更改。

### 使用 `/tui` 选择终端模式

1. 输入 `/tui`。
2. 选择回滚或全屏模式，然后确认。
3. 重启 Codex 以应用选择。

预期：下次启动使用保存的终端模式。`--no-alt-screen` 等启动覆盖项仍然生效。

### 使用 `/export` 导出对话

1. 输入 `/export`。
2. 选择 **复制到剪贴板** 或 **保存到文件**。

预期：Codex 将完整对话导出为 Markdown。要直接保存到文件，运行 `/export session.md`。导出前等待当前轮次完成。

### 使用 `/recap` 总结聊天

1. 当 Codex 空闲时，输入 `/recap`。

预期：即使 `tui.auto_recap = false`，Codex 也会生成对话摘要。当你想释放上下文空间时使用 `/compact`。

### 使用 `/cd` 更改目录

1. 输入 `/pwd`（或 `/cwd`）检查当前目录。
2. 输入 `/cd <path>` 更改目录，或输入 `/cd` 使用主目录。

预期：Codex 在所选目录中继续聊天。更改目录需要空闲的主会话，且没有排队的输入或后台终端。

### 使用 `/worktree` 在工作树中继续

1. 在本地 Git 仓库中输入 `/worktree`。
2. 选择是在新工作树中开始新聊天，还是继续当前对话。

预期：Codex 创建受管 Git 工作树并在其中启动所选聊天。选择 **浏览工作树** 可查找现有工作树及其所属聊天。该命令需要本地工作树支持，在任务运行期间不可用。

### 使用 `/daemon` 管理后台服务器

1. 输入 `/daemon`。
2. 查看服务器连接和可用操作。

预期：Codex 提供为本地后台服务器安装最新公开稳定版或使用当前 CLI 构建的选项。确认更新会退出 Codex，并可能中断正在进行的工作。要重启受管的本地服务器，选择 **重启后台服务器** 并确认。Codex 会自动重新连接。重启可能中断其他聊天中进行中或排队中的工作。对于远程连接，请在其主机上管理服务器。

### 使用 `/warnings` 检查警告

1. 输入 `/warnings`。

预期：Codex 显示保留的警告及其诊断详情。

### 使用 `/model` 设置活动模型

选择器显示你的账户和工作区可用的模型。见[按方案列出的模型可用性](https://learn.chatgpt.com/docs/pricing#feature-availability)。

1. 启动 Codex 并打开输入框。
2. 输入 `/model` 并按 Enter。
3. 从列表中选择模型。对于复杂的调试任务，选择 GPT-6.3 Astra。对于日常编码，选择 GPT-6.2 Sol。

预期：Codex 在记录中确认新模型。运行 `/status` 验证更改。

要直接更改当前会话的设置，使用 `/model [model] [--reasoning=<level>] [--speed=<tier>]`。例如，`/model --reasoning=high` 保留当前模型，并在模型支持时将推理强度设为 high。

### 使用 `/presets` 复用提示与命令

输入 `/presets` 并按 `n`，将提示或斜杠命令保存到编号槽位。按 `s` 从当前模型、权限、终端标题或状态栏创建预设。要运行已保存的预设，打开 `/presets` 并按对应数字。

### 使用 `/fast` 切换快速模式

1. 输入 `/fast` 开启当前模型的 Fast 服务层级。
2. 再次输入 `/fast` 将其关闭。

预期：Codex 切换该层级并保存选择。在 TUI 页脚中，你还可以使用 `/statusline` 显示快速模式状态栏项。

快速层级命令由模型目录驱动。如果当前模型未声明 Fast 层级，Codex 不会显示 `/fast`。

### 切换 Daybreak

如果你使用 OpenAI 提供方，并且你的账户和模型有 [Daybreak 访问权限](https://learn.chatgpt.com/docs/cyber-safety)，使用 `/daybreak` 开启或关闭 Daybreak。Codex 将该选择应用于当前聊天，并保存为未来聊天的默认值。

### 使用 `/voice` 与 Codex 对话

当你的 CLI 构建和会话支持语音时，使用 `/voice` 或 `F8` 开始或停止语音对话。使用 `/voice mute` 打开或关闭麦克风，使用 `/voice stop` 结束对话。使用 `/voice settings` 为未来对话选择声音。

### 使用 `/plan` 切换到计划模式

1. 输入 `/plan` 并按 Enter，将活动聊天切换到计划模式。
2. 可选：提供内联提示文本（例如 `/plan Propose a migration plan for this service`）。
3. 使用内联 `/plan` 参数时，你可以粘贴内容或附加图片。

预期：Codex 进入计划模式，并将你可选的内联提示作为第一个规划请求。

选择 **是，清除上下文并实现** 以在全新聊天中携带完整计划开始。如果 Codex 无法转移计划，它会保持当前聊天打开。

当 Codex 已在工作时，`/plan` 暂时不可用。

### 使用 `/goal` 设置或查看任务目标

1. 输入 `/goal <objective>` 设置目标，例如 `/goal Finish the migration and keep tests green`。
2. 输入 `/goal` 查看当前目标。
3. 使用 `/goal edit` 修改目标。使用 `/goal pause`、`/goal resume` 或 `/goal clear` 暂停、恢复或移除目标。

预期：在工作继续期间，Codex 将目标附加到活动聊天上。

目标内容必须非空，且最多 4,000 个字符。对于更长的指令，将详情放在文件中，并让目标指向该文件。

### 使用 `/experimental` 切换实验性功能

1. 输入 `/experimental` 并按 Enter。
2. 切换你需要的功能（例如网络代理（Network proxy）或运行时阻止休眠（Prevent sleep while running）），如果提示要求，则重启 Codex。

预期：Codex 将你的功能选择保存到配置，并在重启时应用。

### 使用 `/approve` 批准被自动审查拒绝的操作

当自动审查者拒绝了最近的操作，而你希望 Codex 重试一次时，使用 `/approve`。

1. 输入 `/approve`。
2. 当 Codex 显示相关的被拒绝操作时，确认重试。

预期：Codex 在当前会话策略下将该被拒绝操作重试一次。

### 使用 `/memories` 配置记忆

1. 输入 `/memories`。
2. 选择 Codex 应使用现有记忆、生成新记忆，还是保持记忆行为禁用。

预期：Codex 为未来会话更新相关记忆设置。

### 使用 `/skills` 使用技能

1. 输入 `/skills`。
2. 选择你希望 Codex 应用的技能。

预期：Codex 插入所选技能上下文，使下一个请求遵循该技能的指令。

### 使用 `/import` 导入 Claude Code 或 Cursor 设置

1. 输入 `/import`。
2. 选择 **Claude Code** 或 **Cursor**。
3. 选择要迁移的设置、项目文件或最近聊天。

Codex 查找过去 30 天内最多 50 个聊天。当连接到本地守护进程或远程服务器时，Codex 在运行该守护进程或服务器的机器上读取并导入文件。在开始导入前等待当前任务完成。

桌面应用工作流程和受支持的产物类型见[从另一个智能体导入](https://learn.chatgpt.com/docs/import)。

### 使用 `/clear` 清空终端并开始新聊天

1. 输入 `/clear` 并按 Enter。

预期：Codex 清空终端、重置可见记录，并在同一 CLI 会话中开始新聊天。

要在创建新聊天时为其命名，运行 `/clear release prep`。

与 `Ctrl`+`L` 不同，`/clear` 会开始新聊天。

`Ctrl`+`L` 只清除终端视图并保留当前聊天。任务进行中时，Codex 会禁用这两个操作。

### 使用 `/archive` 归档当前会话

1. 输入 `/archive` 并按 Enter。
2. 确认要归档当前会话。

预期：当连接到本地后台服务器或远程服务器时，Codex 归档会话并返回命令中心。没有共享服务器时，Codex 退出。Codex 保留记录；之后可用 `codex unarchive <SESSION>` 恢复。

如果有轮次正在运行，确认 `/archive` 会在归档前停止该轮次。

### 使用 `/delete` 删除当前会话

1. 输入 `/delete` 并按 Enter。
2. 确认要删除当前会话。

预期：Codex 永久删除记录、其保存的侧边聊天以及派生的后代会话。当连接到本地后台服务器或远程服务器时，Codex 返回命令中心。没有共享服务器时，Codex 退出。

聊天正在运行或处于侧边聊天时，`/delete` 不可用。

### 使用 `/permissions` 更新权限

1. 输入 `/permissions` 并按 Enter。
2. 选择符合你舒适程度的审批预设，例如 `Auto` 用于放手运行，或 `Read Only` 用于审查编辑。当命名权限档案处于活动状态时，选择器还会显示已配置的自定义档案及其描述。

要为当前会话按 ID 选择档案，使用 `/permissions <profile-id> [--approval-policy=<policy>] [--reviewer=user|auto_review]`。例如，`/permissions :workspace --approval-policy=on-request --reviewer=user` 选择工作区访问权限，并在配置允许时向你发送审批请求。

### 使用 `/ide` 包含 IDE 上下文

1. 输入 `/ide`。
2. 如果你希望说明 Codex 应如何处理当前 IDE 选区或打开的文件，可添加可选的内联文本。

预期：Codex 在下一个提示中包含可用的 IDE 上下文。

### 使用 `/vim` 切换 Vim 模式

1. 输入 `/vim`。
2. 在输入框中继续编辑。

预期：Codex 为当前会话切换输入框的 Vim 模式。要将 Vim 模式设为新会话的默认值，在 `config.toml` 中设置 `tui.vim_mode_default = true`。

### 使用 `/setup-default-sandbox` 设置提权后的 Windows 沙盒

该命令仅在 Windows 上、且 Codex 正在使用降级的受限令牌沙盒时出现。

1. 输入 `/setup-default-sandbox`。
2. 按照管理员设置流程操作。

预期：Codex 配置提权后的 Windows 沙盒，并选择相应的自动审批预设。

### 使用 `/copy` 复制最新响应

在回滚模式下，输入 `/copy`，从最近完成的响应中选择完整响应、代码块或引用。在全屏模式下，在记录中选择一个块。按 `Enter` 复制所选内容。

在 `/status` 之后，使用 `/copy` 复制完整状态或单个字段。要直接复制最近完成的响应，按 `Ctrl`+`O`。

### 使用 `/raw` 切换原始回滚

1. 输入 `/raw`、`/raw on` 或 `/raw off`。

预期：Codex 切换原始回滚模式，使终端选择和复制更直接。你也可以使用默认的 `Alt`+`R` 绑定，或通过 `tui.raw_output_mode = true` 持久保存默认启用状态。

### 使用 `/status` 检查会话

1. 在任意聊天中，输入 `/status`。
2. 查看输出中的活动模型、审批策略、可写根目录和当前 token 使用情况。当 TUI 远程连接时，输出还会显示远程地址和服务器版本。

预期：Codex 打印摘要，确认它正按你预期的方式运行。

### 使用 `/usage` 查看账户用量

1. 输入 `/usage` 打开用量菜单。
2. 选择是显示 token 活动，还是兑换可用的已获得重置。
3. 要直接打开 token 活动，输入 `/usage daily`、`/usage weekly` 或 `/usage cumulative`。

预期：Codex 打开用量操作，或显示所选视图的账户 token 活动。如果会话没有 Codex 服务账户认证，Codex 会显示登录要求。

### 使用 `/debug-config` 检查配置层级

1. 输入 `/debug-config`。
2. 查看输出中的配置层级顺序（优先级最低的在前）、开启/关闭状态和策略来源。

预期：Codex 打印层级诊断信息以及策略详情，例如 `allowed_approval_policies`、`allowed_sandbox_modes`、`mcp_servers`、`rules`，以及配置后的 `network_proxy`。

使用此输出调试为什么某个生效设置与 `config.toml` 不同。

### 使用 `/statusline` 配置页脚项

1. 输入 `/statusline`。
2. 使用选择器切换并重新排序项目，然后确认。

预期：页脚状态栏立即更新，并持久保存到 `config.toml` 中的 `tui.status_line`。

可用的状态栏项包括 model、model+reasoning、context stats、rate limits、git branch、token counters、session id、current directory/project root 和 Codex version。

要仅为当前会话设置页脚，按显示顺序列出项目。例如，`/statusline model project-name` 将模型显示在项目名称之前。使用 `/statusline --clear` 隐藏当前会话的所有项目。

### 使用 `/title` 配置终端标题项

1. 输入 `/title`。
2. 使用选择器切换并重新排序项目，然后确认。

预期：终端窗口或标签页标题立即更新，并持久保存到 `config.toml` 中的 `tui.terminal_title`。

可用的标题项包括 app name、project、spinner、status、thread、git branch、model 和 task progress。

要仅为当前会话设置标题，按显示顺序列出项目。例如，`/title project-name model` 将项目名称显示在模型之前。使用 `/title --clear` 清除当前会话的标题项。

### 使用 `/theme` 选择语法主题

1. 输入 `/theme`。
2. 从选择器预览主题，然后确认。

预期：Codex 更新语法高亮，并将选择持久保存到 `config.toml` 中的 `tui.theme`。

### 使用 `/pets` 选择终端宠物

1. 输入 `/pets`（或 `/pet`）打开宠物选择器。
2. 选择内置或自定义宠物，或关闭宠物。

预期：Codex 在支持的终端中显示所选陪伴宠物，并持久保存该选择。你也可以输入 `/pets off` 将其隐藏。

### 使用 `/keymap` 重新映射 TUI 快捷键

使用 `/keymap` 检查、更新并持久保存 TUI 的键盘快捷键绑定。

1. 输入 `/keymap`。
2. 选择要更改的快捷键上下文和操作。
3. 输入新绑定或移除现有绑定。

预期：Codex 更新活动键位映射，并将自定义绑定写入 `config.toml` 中的 `tui.keymap`。

键位绑定使用 `ctrl-a`、`shift-enter` 和 `page-down` 等名称。特定上下文的绑定会覆盖 `tui.keymap.global`；空绑定列表会解除该操作的绑定。

### 使用 `/ps` 检查后台终端

1. 输入 `/ps`。
2. 查看后台终端列表及其状态。

预期：Codex 显示每个后台终端的命令以及最多三行最近的、非空输出，让你一眼掌握进度。

后台终端在使用 `unified_exec` 时出现；否则列表可能为空。

### 使用 `/stop` 停止后台终端

1. 输入 `/stop`。
2. 如果 Codex 在停止所列终端前询问，则确认。

预期：Codex 停止当前会话的所有后台终端。`/clean` 仍可作为 `/stop` 的别名使用。

### 使用 `/compact` 保持记录精简

1. 在长时间交流后，输入 `/compact`。
2. 当 Codex 提出总结目前聊天时，确认。

预期：Codex 用简洁摘要替换较早的轮次，在保留关键细节的同时释放上下文。

### 使用 `/diff` 审查更改

1. 输入 `/diff` 检查 Git diff。
2. 在 CLI 内滚动查看输出，审查编辑和新增文件。

预期：Codex 显示你已暂存的更改、尚未暂存的更改以及 Git 尚未开始跟踪的文件，供你决定保留哪些内容。

### 使用 `/mention` 突出显示文件

1. 输入 `/mention` 后跟路径，例如 `/mention src/lib/api.ts`。
2. 从弹出窗口中选择匹配结果。

预期：Codex 将该文件添加到聊天，确保后续轮次直接引用它。

### 使用 `/new` 开始新聊天

1. 输入 `/new` 并按 Enter。
2. 如果 Codex 提供检出选择，选择当前目录或新工作树。

预期：Codex 在同一 CLI 会话中开始全新聊天，因此你可以在不离开终端的情况下切换聊天。

要在创建新聊天时为其命名，运行 `/new bug bash`。

与 `/clear` 不同，`/new` 不会先清除当前终端视图。

### 使用 `/rename` 重命名当前聊天

1. 输入 `/rename <name>`，或输入 `/rename` 打开命名提示。
2. 输入一个帮你之后找到该聊天的短名称。

预期：Codex 更新已保存的聊天名称，而不更改其记录。

### 使用 `/resume` 恢复已保存聊天

1. 输入 `/resume` 并按 Enter。
2. 在选择器中选择搜索范围。`Cwd` 显示当前目录中的聊天。`Repo` 在可用时包含关联本地工作树中的对应目录。`All` 跨目录搜索。
3. 选择要恢复的聊天。

预期：Codex 重新加载所选聊天的记录，让你从上次离开的地方继续，并保持原始历史完整。

要预览所选聊天，在选择器中按 `Ctrl`+`T`。在预览中点击线程链接可阅读关联聊天的记录。在打开的聊天中点击线程链接会切换到该关联聊天。

### 使用 `/fork` fork 当前聊天

1. 输入 `/fork` 并按 Enter。
2. 如果 Codex 提供检出选择，选择当前目录或新工作树。

预期：Codex 将当前聊天克隆为具有新 ID 的新聊天，保持原始记录不变，以便你并行探索另一种方法。

如果你需要 fork 已保存的会话而不是当前会话，在终端中运行 `codex fork` 打开会话选择器。

### 使用 `/app` 在桌面应用中继续

在 macOS 和 Windows 上，输入 `/app` 在 ChatGPT 桌面应用中打开当前会话。如果应用未安装或未运行，Codex 会显示错误，要求你安装或启动它。

预期：桌面应用打开同一个已保存聊天，你可以在那里继续。

### 使用 `/side` 开始侧边聊天

使用 `/side` 在主聊天继续进行的同时，在单独聊天中提出后续问题。

1. 输入 `/side` 打开侧边聊天。
2. 可选地添加内联文本，例如 `/side Check whether this plan has an obvious risk`。
3. 在聚焦的岔路完成后返回父聊天。

预期：Codex 打开一个记录与父聊天分开的侧边聊天。当你处于侧边模式时，TUI 继续显示父聊天的状态，让你知道主聊天是否仍在运行。

侧边聊天默认是临时的。在启用 `features.tui_workspace` 且有已保存历史可用的本地全屏会话中，`/side` 会重新打开现有侧边聊天，`/side <prompt>` 会开始新的侧边聊天。重启 Codex 后，你可以从侧栏重新打开已保存的侧边聊天。

在另一个侧边聊天内部以及审查模式期间，`/side` 不可用。

### 使用 `/init` 生成 `AGENTS.md`

1. 在你希望 Codex 查找持久指令的目录中运行 `/init`。
2. 审查生成的 `AGENTS.md`，然后编辑以匹配你的仓库约定。

预期：Codex 创建一个 `AGENTS.md` 脚手架，你可以完善并提交，用于未来会话。

### 使用 `/review` 请求工作树审查

1. 输入 `/review`。
2. 如果你想检查确切的文件更改，接着使用 `/diff`。

预期：Codex 总结它在你的工作树中发现的问题，重点关注行为变化和缺失的测试。除非你在 `config.toml` 中设置 `review_model`，否则它使用当前会话模型。

### 使用 `/mcp` 列出 MCP 工具

1. 输入 `/mcp`。
2. 查看列表，确认哪些 MCP 服务器和工具可用。

预期：你会看到 Codex 在当前会话中可以调用的已配置 Model Context Protocol（MCP）工具。

使用 `/mcp verbose` 包含详细的服务器诊断信息。使用 `/mcp login <name>` 从活动会话登录已配置的 MCP 服务器。

### 使用 `/apps` 浏览应用

1. 输入 `/apps`。
2. 从列表中选择一个应用。

预期：Codex 将应用提及以 `$app-slug` 形式插入输入框，这样你可以立即让 Codex 使用它。

### 使用 `/plugins` 浏览插件

1. 输入 `/plugins`。
2. 选择一个市场标签页，然后选择插件以检查其能力或可用操作。

预期：Codex 打开插件浏览器，让你查看已安装插件、配置允许的可发现插件以及已安装插件状态。在已安装插件上按 `Space` 切换其启用状态。

### 使用 `/hooks` 查看并管理生命周期钩子

1. 输入 `/hooks`。
2. 选择钩子事件以检查匹配的处理程序。
3. 根据需要信任、禁用或重新启用非受管钩子。

预期：Codex 打开钩子浏览器，让你查看已配置的生命周期钩子。受管钩子显示为受管，且不能从用户钩子浏览器中禁用。

### 使用 `/agents` 管理聊天

1. 输入 `/agents` 并按 Enter，或从终端运行 `codex agents`。
2. 要查找较早的聊天，按 `F3` 或 `/`，然后输入其名称、提示预览或工作目录的一部分。搜索忽略大小写。
3. 选择一个聊天以打开。

在任务列表中，按 `Shift`+`↓` 或 `Shift`+`↑` 跳到下一个或上一个分组中的第一个任务。

在 macOS 和 Linux 上，已使用 ChatGPT 登录且符合条件的本地会话可以使用实验性的 Cloud 连接。启用 `features.tui_multi_backend`，然后使用新聊天输入框中显示的主机快捷键，在发送第一条提示前从 Local 切换到 Cloud。在 Cloud 聊天中，你可以发送图片、为下一轮选择模型和推理强度，以及归档或恢复聊天。

### 使用 `/subagents` 切换智能体线程

1. 输入 `/subagents` 并按 Enter。
2. 从选择器中选择你想要的线程。

预期：Codex 切换活动线程，让你检查或继续该智能体的工作。

### 使用 `/feedback` 发送反馈

1. 输入 `/feedback` 并按 Enter。
2. 选择反馈类别以及是否包含日志。
3. 在备注编辑器中按 `Enter` 提交反馈。在本地连接上，按 `Ctrl`+`S` 改为保存诊断 ZIP。

Codex 显示 ZIP 的路径。即使你的设置阻止上传，你也可以保存它。

### 使用 `/logout` 退出登录

1. 输入 `/logout` 并按 Enter。

预期：Codex 清除当前用户会话的本地凭据。

### 使用 `/quit` 或 `/exit` 退出 CLI

1. 输入 `/quit`（或 `/exit`）并按 Enter。

预期：Codex 立即退出。请先保存或提交任何重要工作。

使用这些命令从 VS Code 命令面板（Command Palette）控制 Codex。你也可以将它们绑定到键盘快捷键。

## 分配键位绑定

要为 Codex 命令分配或更改键位绑定：

1. 打开命令面板（macOS 上为 **Cmd+Shift+P**，Windows/Linux 上为 **Ctrl+Shift+P**）。
2. 运行 **首选项：打开键盘快捷方式**。
3. 搜索 `Codex` 或命令 ID（例如 `chatgpt.newChat`）。
4. 选择铅笔图标，然后输入你想要的快捷键。

## 扩展命令

| 命令 | 默认键位绑定 | 描述 |
| --- | --- | --- |
| `chatgpt.addToThread` | - | 将所选文本范围作为当前聊天的上下文添加 |
| `chatgpt.addFileToThread` | - | 将整个文件作为当前聊天的上下文添加 |
| `chatgpt.newChat` | macOS：`Cmd+N` Windows/Linux：`Ctrl+N` | 创建新聊天 |
| `chatgpt.newCodexPanel` | - | 创建新的 Codex 面板 |
| `chatgpt.openCommandMenu` | - | 打开 Codex 命令菜单 |
| `chatgpt.openSidebar` | - | 打开 Codex 侧栏面板 |

斜杠命令让你无需离开输入框即可控制 Codex。用它们检查状态、在本地和云端模式之间切换，或发送反馈。

## 使用斜杠命令

1. 在 Codex 输入框中输入 `/`。
2. 从列表中选择命令，或继续输入以筛选（例如 `/status`）。
3. 按 **Enter**。

## 可用斜杠命令

| 斜杠命令 | 描述 |
| --- | --- |
| `/approve` | 当自动审查处于活动状态时，批准对最近一次自动审查拒绝的重试一次。 |
| `/cloud` | 当云执行可用时，在云端运行聊天。 |
| `/cloud-environment` | 为聊天选择云环境。 |
| `/compact` | 压缩当前聊天的上下文。 |
| `/fast` | 在可用时开启或关闭由模型目录提供的 Fast 服务层级。 |
| `/feedback` | 打开反馈对话框以提交反馈，并可选包含日志。 |
| `/fork` | 将本地聊天复制为新的本地聊天。 |
| `/goal` | 为 Codex 设置一个持续努力的目标。 |
| `/ide-context` | 开启或关闭自动 IDE 上下文。 |
| `/init` | 为当前项目生成 `AGENTS.md` 脚手架。 |
| `/local` | 在你的本地工作区中运行聊天。 |
| `/mcp` | 打开 MCP 状态以查看已连接的服务器。 |
| `/memories` | 当记忆功能可用时，配置聊天是否可以使用或生成记忆。 |
| `/model` | 为当前聊天选择模型。 |
| `/plan` | 切换多步骤规划的计划模式。 |
| `/project` | 为新聊天选择项目。 |
| `/reasoning` | 为当前聊天选择推理强度。 |
| `/review` | 启动代码审查模式，以审查未提交的更改或与基础分支比较。 |
| `/side` | 在不打断主聊天的情况下开始临时侧边聊天。 |
| `/status` | 显示聊天 ID、上下文使用量和速率限制。 |
| `/worktree` | 在新的 Git 工作树中运行聊天。 |
