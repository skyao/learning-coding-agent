---
title: "Visual Studio Code 扩展"
linkTitle: "VS Code 扩展"
date: 2026-12-16
originalTitle: "Visual Studio Code"
sourceUrl: "https://antigravity.google/docs/ide/extensions/vscode/"
altUrls: ["https://antigravity.google/docs/ide/extensions/vscode.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity for Visual Studio Code 扩展的安装条件与功能，需 VS Code 1.90 或更高版本，以及带有任意 Antigravity 套餐（含免费层）或启用 Gemini Enterprise 的 Google 账号，首次启动会自动安装本地 agy 后端服务。文档说明统一登录及 Cloud Workstations、Cloud Shell、Remote-SSH、WSL、Dev Containers 等环境的认证处理，@terminal 会附带终端工作目录、最后一条命令及退出码和约最后 8,000 字符输出，还介绍行内评论排队反馈、语音听写限制、内联或并排 diff 审核操作、两套快捷键方案及完整按键表。设置项列出 antigravity.keybindingScheme、enableInlineDiff、autoAcceptOnChat、autoOpenFiles、enableComments、serverPort、serverStartupTimeoutMs、heartbeatIntervalMs、caCertificates 等默认值与说明，并给出企业代理和自定义根 CA 配置、后台服务器连续 3 次健康探针失败自动重启（最多 10 分钟内 3 次）及支持下诊断日志的方法。

**保留理由**：提供 VS Code 扩展的快捷键对照表、全部设置项及默认值、远程/受限网络认证方式、企业 TLS 代理配置和后台服务器自动恢复规则。

---

Visual Studio Code

**Antigravity for Visual Studio Code** 扩展将 Google Antigravity 完整的智能体能力（agentic capabilities）带入 VS Code。在专用侧面板中与智能体对话、审阅细粒度的内联 diff（inline diff）、检查交互式计划，并在不离开编辑器的情况下执行多步骤工程任务。

[1\. 下载 VS Code](https://code.visualstudio.com/)如果你还没有，请获取适用于 macOS、Linux 或 Windows 的 Visual Studio Code。

[2\. 安装 Antigravity 扩展](https://marketplace.visualstudio.com/items?itemName=Google.google-antigravity)从 VS Code Marketplace 下载 Google Antigravity 官方扩展。

* * *

## 先决条件

在安装扩展之前，请确保满足以下先决条件：

*   **Visual Studio Code**：macOS、Linux 或 Windows 上的 1.90 或更高版本。
*   **Antigravity 权益（entitlement）**：拥有任意 Antigravity 套餐（包括免费层）的 Google 账号，或已启用 **Gemini Enterprise** 的企业账号。

* * *

## 安装与设置

完成以下步骤以安装 VS Code 扩展：

1.  打开 Visual Studio Code。
2.  打开扩展侧边栏（Windows 和 Linux 上为 Ctrl + Shift + X，macOS 上为 Cmd + Shift + X），或访问 [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Google.google-antigravity)。
3.  搜索 **Google Antigravity**（发布者为 **Google**）。
4.  点击 **安装（Install）**。
5.  点击活动栏（Activity Bar）中的 Antigravity 图标以登录并开始设置。扩展在首次启动时会自动安装本地 `agy` 后端服务。

![Visual Studio Code 中的 Antigravity](images/img-01-4744a6.png)

* * *

## 身份验证与登录

Antigravity 在所有界面使用统一的登录。**Antigravity** 状态栏项显示你的登录状态，并打开登录面板或分组的 **Antigravity: Show Menu**（`antigravity.statusMenu`）命令菜单。要从任何窗口退出登录，请从命令面板（Command Palette）或状态栏菜单运行 **Antigravity: Sign Out**（`antigravity.signOut`）；登录和退出状态会在打开的 VS Code 窗口之间自动同步。

了解更多关于身份验证和权益的信息：

[Gemini Enterprise 身份验证](https://antigravity.google/docs/enterprise)了解企业开发人员和管理员如何配置使用 Google Cloud 凭证和 IAM 策略登录。

[Antigravity App 概览](https://antigravity.google/docs/overview)了解登录和账号权益在 Antigravity App 及各类开发界面中的工作方式。

### 远程和云环境

*   **Google Cloud Workstations 和 Google Cloud Shell**：安装 Cloud Developer Environments 伴随扩展（companion extension，`google.cloud-developer-environments-auth`）后，Antigravity 会自动检测环境凭证（ambient credentials）并在无需手动登录步骤的情况下启动。如果环境凭证不可用，扩展会回退到 VS Code 终端中的交互式登录流程。当 Cloud Workstations 或 Cloud Shell 中存在预装的 `/usr/bin/agy` 二进制文件时，扩展会直接使用它，而不是将后端二进制文件下载到 `~/.gemini/bin/agy`，从而允许在无互联网出站（internet egress）的受限 VPC 环境中启动。
*   **Remote-SSH、WSL、Dev Containers 和隧道**：在浏览器登录期间，Antigravity 会通过 Remote-SSH、WSL 和 Dev Containers 自动转发 localhost 回调端口。当回环端口转发不可用（例如在云隧道或 Codespaces 中）时，Antigravity 会回退到授权码登录（authorization-code sign-in）。

* * *

## 聊天与上下文

点击活动栏中的 Antigravity 图标打开 Antigravity 聊天，或在默认的 **VS Code Default** 快捷键方案（keybinding scheme）中按 Cmd + L（macOS）或 Ctrl + L（Windows 和 Linux）：

| 操作 | 如何触发 | 快捷键 |
| --- | --- | --- |
| 附加代码选区 | 选择代码，或右键单击并选择 **Antigravity** > **将选区添加到聊天（Add Selection to Chat）** | Cmd + L（macOS）/ Ctrl + L（Windows 和 Linux） |
| 附加活动文件 | 在编辑器中没有选区时，或右键单击文件、文件夹或选项卡并选择 **Antigravity: Add to Antigravity Chat**（`antigravity.addFileToChat`） | Cmd + L（macOS）/ Ctrl + L（Windows 和 Linux） |
| 拖放文件或图像 | 在将本地或远程文件、文件夹或图像拖入聊天输入框时按住 Shift | — |
| 发送消息或添加新行 | 在 Antigravity **设置** > **通用** > **输入框** > **发送消息** 中自定义，将 Enter 与 Cmd + Enter / Ctrl + Enter 互换 | Enter（发送）/ Shift + Enter（新行） |
| 打开快速访问菜单 | 点击状态栏中的 **Antigravity**，运行 **Antigravity: Show Menu**，在编辑器内右键单击打开 **Antigravity** 子菜单，或使用面板标题栏中的 **新对话（New Conversation）** 和 **更多操作…（More Actions…）** | — |

### 附加终端输出（`@terminal`）

在聊天提示词中输入 `@terminal`，即可将你打开的一个 VS Code 终端附加到提示词。每次提及都会包含该终端的工作目录、最后一条命令及其退出码，以及约最后 8,000 个字符的输出，这样智能体无需你复制输出即可诊断失败的构建或测试运行。此功能依赖 VS Code 的[终端 shell 集成](https://code.visualstudio.com/docs/terminal/shell-integration)。

要附加终端自身的输出，请在终端中右键单击并选择 **将终端选区或输出添加到聊天（Add Terminal Selection or Output to Chat）**（或从命令面板运行 **Antigravity: Add Terminal Selection or Output to Chat**）。当终端处于焦点状态时，你还可以使用以下快捷键：

| 平台 | 选中的终端文本 | 最近的终端输出（无选区） |
| --- | --- | --- |
| **macOS** | Cmd + L（**Antigravity Style** 中为 Cmd + I） | Cmd + L（**Antigravity Style** 中为 Cmd + I） |
| **Windows 和 Linux** | Ctrl + L（**Antigravity Style** 中为 Ctrl + I） | Ctrl + Alt + L |

点击聊天输入框（composer）中已附加的终端上下文标签（pill）会聚焦发起该上下文的终端。

### 为智能体评论代码

直接在本地文件、远程文件、Git 视图和 diff 视图中留下行级评论，将反馈排入你的下一条提示词队列（默认通过 `antigravity.enableComments` 启用）：

1.  点击任意行编辑器装订线（gutter）中的 **+** 按钮，或选择多行并按 Cmd + Option + M（macOS）或 Ctrl + Alt + M（Windows 和 Linux）。你也可以右键单击选区并选择 **Antigravity** > **为 Antigravity 评论（Comment for Antigravity）**，或从命令面板运行 **Antigravity: Comment for Antigravity**（`antigravity.commentForSelection`）。
2.  输入你的指令并点击 **将评论添加到聊天（Add Comment to Chat）**。

你可以内联编辑或删除已排队的评论草稿。当你发送下一条聊天消息时，所有排队的评论会自动清除。

### 语音听写

在本地桌面版 VS Code（macOS、Linux 和 Windows）上，使用个人 Google 账号，你可以直接将提示词听写到聊天输入框中。点击聊天输入框中的麦克风按钮开始和停止录音。

语音听写在远程工作区（如 Remote-SSH、Dev Containers、WSL、Cloud Workstations 和 Cloud Shell）、VS Code Web，以及 Gemini Enterprise 和 Google Workspace 账号中不可用。

* * *

## 审阅智能体更改

当智能体编辑文件时，其更改会以编辑器中的内联 diff 形式出现：

| 操作 | 菜单或按钮 | macOS | Windows 和 Linux |
| --- | --- | --- | --- |
| 接受聚焦的更改 | **接受（Accept）** CodeLens 或 **Antigravity: Accept Focused Change** | Option + Enter | Alt + Enter |
| 拒绝聚焦的更改 | **拒绝（Reject）** CodeLens 或 **Antigravity: Reject Focused Change** | Option + Shift + Enter | Alt + Shift + Enter |
| 处理当前文件 | 编辑器标题栏或上下文菜单中的 **接受当前文件的更改（Accept Changes in Current File）** / **拒绝当前文件的更改（Reject Changes in Current File）** | — | — |
| 处理所有待处理文件 | **接受所有文件中的更改（Accept Changes in All Files）** / **拒绝所有文件中的更改（Reject Changes in All Files）** | — | — |
| 撤销审阅决定 | 撤销单个或文件级的 **接受** 或 **拒绝** | Cmd + Z | Ctrl + Z |
| 重做审阅决定 | 重做已撤销的 **接受** 或 **拒绝** | Cmd + Shift + Z | Ctrl + Y / Ctrl + Shift + Z |

要在并排（side-by-side）diff 选项卡中审阅更改，请关闭 `antigravity.enableInlineDiff`。此时 diff 选项卡的标题栏会显示 **接受当前文件的更改** 和 **拒绝当前文件的更改** 按钮。

默认情况下，发送新消息或排队的聊天消息会接受后台文件中待处理的更改，并保持活动文件的内联 diff 打开以供审阅。要让所有待处理的审阅在多个轮次之间保持打开，并将之后对同一文件的编辑合并为一个累积 diff，请关闭 `antigravity.autoAcceptOnChat`。

* * *

## 键盘快捷键

### 快捷键方案

在 Antigravity **设置** > **快捷键** 中（或通过设置 `antigravity.keybindingScheme`）在两套内置快捷键方案之间选择：

*   **VS Code Default**（`"vscode"`，默认）：保持 VS Code 内置快捷键不变，并为 Antigravity 使用不冲突的快捷键。
*   **Antigravity Style**（`"agy"`）：为聊天、设置和对话历史使用与独立 Antigravity App 相同的键盘快捷键。

当你选择 **Antigravity Style** 时，以下快捷键会替换默认快捷键：

| 操作 | macOS | Windows 和 Linux |
| --- | --- | --- |
| 聚焦聊天或附加代码 | Cmd + I | Ctrl + I |
| 开始新对话 | Cmd + Shift + O | Ctrl + Shift + O |
| 在聊天中选择对话 | Cmd + K | Ctrl + K |
| 打开 Antigravity 设置 | Cmd + , | Ctrl + , |
| 历史中的上一个或下一个对话 | Cmd + \[ / Cmd + \] | Ctrl + \[ / Ctrl + \] |
| 打开 VS Code 设置（重新绑定） | Cmd + Option + , | Ctrl + Alt + , |

注意

**Antigravity Style** 会替换 VS Code 内置的 **转到编辑器中的符号（Go to Symbol in Editor）** 和 **触发建议（Trigger Suggest）** 快捷键。在 **快捷键** 页面选择 **打开键盘快捷键（Open Keyboard Shortcuts）**，可在 VS Code 原生键盘快捷键编辑器中检查或覆盖任何绑定（已筛选为 `antigravity.` 命令）。

### 默认快捷键

下表列出默认 **VS Code Default** 方案的快捷键：

| 操作 | macOS | Windows 和 Linux |
| --- | --- | --- |
| 切换聊天焦点，或将编辑器选区或活动文件添加到聊天 | Cmd + L | Ctrl + L |
| 将终端选区或输出添加到聊天（终端处于焦点状态） | Cmd + L | Ctrl + L（选区）/ Ctrl + Alt + L |
| 开始新对话 | Cmd + Shift + L | Ctrl + Shift + L |
| 搜索或选择对话 | Cmd + Shift + A | Ctrl + Shift + A |
| 打开 Antigravity 设置 | Cmd + Shift + , | Ctrl + Shift + , |
| 切换模型选择器（面板处于焦点状态） | Cmd + / | Ctrl + / |
| 选择上一个或下一个对话（面板处于焦点状态） | Option + ↑ / Option + ↓ | Alt + ↑ / Alt + ↓ |
| 在对话中查找（面板处于焦点状态） | Cmd + F | Ctrl + F |
| 为 Antigravity 评论选中的代码 | Cmd + Option + M | Ctrl + Alt + M |
| 接受聚焦的内联 diff 更改或并排 diff | Option + Enter | Alt + Enter |
| 拒绝聚焦的内联 diff 更改或并排 diff | Option + Shift + Enter | Alt + Shift + Enter |
| 撤销内联 diff 决定 | Cmd + Z | Ctrl + Z |
| 重做内联 diff 决定 | Cmd + Shift + Z | Ctrl + Y / Ctrl + Shift + Z |
| 取消或停止生成（面板处于焦点状态） | Esc | Esc |

要更改快捷键，请打开 **首选项：打开键盘快捷键（Preferences: Open Keyboard Shortcuts）** 并搜索其命令 ID：

*   **聊天与上下文**：`antigravity.toggleChatFocus`、`antigravity.insertSnippet`、`antigravity.addFileToChat`、`antigravity.insertTerminalSnippet`、`antigravity.insertTerminalOutput`、`antigravity.startNewConversation`、`antigravity.commentForSelection`
*   **导航与面板控制**：`antigravity.searchConversations`、`antigravity.openSettings`、`antigravity.dynamic.toggleModelSelector`、`antigravity.dynamic.conversation.selectPrevious`、`antigravity.dynamic.conversation.selectNext`、`antigravity.dynamic.conversationView.findInConversation`
*   **接受**：`antigravity.inlineDiff.acceptFocusedHunk`、`antigravity.inlineDiff.acceptAll`、`antigravity.acceptAllChanges`、`antigravity.sideBySide.acceptAll`
*   **拒绝**：`antigravity.inlineDiff.rejectFocusedHunk`、`antigravity.inlineDiff.rejectAll`、`antigravity.rejectAllChanges`、`antigravity.sideBySide.rejectAll`
*   **撤销和重做**：`antigravity.inlineDiff.undo`、`antigravity.inlineDiff.redo`
*   **取消生成**：`antigravity.dynamic.interruptAgent`

* * *

## 扩展设置

在 VS Code 的 **设置** 编辑器中（搜索 `antigravity`）或在你的 `settings.json` 文件中配置该扩展：

| 设置 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `antigravity.keybindingScheme` | String | `"vscode"` | VS Code 中 Antigravity 快捷键的快捷键方案：`"vscode"`（**VS Code Default**）或 `"agy"`（**Antigravity Style**）。应用程序范围（Application scope）。 |
| `antigravity.enableInlineDiff` | Boolean | `true` | 将智能体更改显示为带有 **接受** 和 **拒绝** CodeLens 操作的内联 diff。当为 `false` 时，更改会在并排 diff 选项卡中打开，选项卡标题栏中带有 **接受当前文件的更改** 和 **拒绝当前文件的更改** 按钮。 |
| `antigravity.autoAcceptOnChat` | Boolean | `true` | 当你发送新消息或排队的聊天消息时，接受后台文件中待处理的更改，同时保持活动文件的内联 diff 打开。当为 `false` 时，待处理的审阅会在多个轮次之间累积，之后对同一文件的编辑会合并为一个累积 diff。 |
| `antigravity.autoOpenFiles` | Boolean | `false` | 当智能体提议编辑时，自动在编辑器中打开文件。 |
| `antigravity.enableComments` | Boolean | `true` | 启用通过装订线 **+** 按钮、编辑器上下文菜单或键盘快捷键在编辑器和 Git diff 视图中为智能体留下评论。 |
| `antigravity.serverPort` | Number | `0` | Antigravity 后台服务器的端口。保持为 `0`（推荐）以自动分配临时端口。每个 VS Code 窗口都会生成自己的后台服务器，因此最好在工作区设置（Workspace Settings）而不是用户设置（User Settings）中设置固定端口；如果配置的端口已被占用，Antigravity 会自动回退到可用的临时端口。 |
| `antigravity.serverStartupTimeoutMs` | Number | `60000` | 等待后台服务器启动并通过健康检查的时间（毫秒）。 |
| `antigravity.heartbeatIntervalMs` | Number | `15000` | 后台服务器 `/healthz` 存活探针之间的间隔（毫秒）（最小 `1000`；当 Antigravity 视图隐藏或未聚焦时慢 4 倍）。连续 3 次错过探针后，Antigravity 会自动重启服务器。设为 `0` 可禁用心跳探测（heartbeat probing）。 |
| `antigravity.caCertificates` | String | `""` | PEM 编码的 CA 证书文件路径（例如企业 TLS 检测根 CA），扩展和后台服务器会将其与系统根证书一起信任。机器范围（Machine scope）；更改后重新加载窗口。 |
| `antigravity.enableTelemetry` | Boolean | `true` | **已弃用。** 请改用 Antigravity **设置** > **账号** 中的 **启用遥测（Enable Telemetry）** 开关，或运行 **Antigravity: Manage Data Sharing & Telemetry**。 |

* * *

## 企业网络

如果你的组织通过代理路由流量或检测 TLS 流量，请在启动 VS Code 之前配置以下内容。

### 代理服务器

扩展及其后台服务器使用标准的 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY` 环境变量。如果未设置这些变量，扩展会将 VS Code 的 `http.proxy` 和 `http.noProxy` 设置复制到其中；环境变量始终优先。扩展会将 `localhost` 和 `127.0.0.1` 保留在代理绕过列表中，以便始终能够访问本地 `agy` 后台服务器。

### 自定义根 CA 证书

如果 TLS 检测代理（例如 Zscaler）使用你组织的根证书重新签名流量，请通过系统信任存储以及 `antigravity.caCertificates` 设置或 `NODE_EXTRA_CA_CERTS` 配置信任：

1.  **操作系统信任存储**：将根证书安装到系统的信任存储中（macOS 上的钥匙串访问（Keychain Access）、Windows 证书存储或 Linux 发行版的 CA 包）。
    
2.  **`antigravity.caCertificates` 设置（推荐）**：将你组织的根 CA 导出为 PEM 文件，在 VS Code 用户设置或远程设置中设置 `"antigravity.caCertificates"`（例如 `"/etc/ssl/certs/corp-root-ca.pem"` 或 `"~/certs/corporate-root-ca.pem"`），然后运行 **Developer: Reload Window**。扩展宿主（extension host）和后台服务器都会将该证书与系统根证书一起信任。
    
3.  **`NODE_EXTRA_CA_CERTS` 回退**：如果你通过环境变量而不是 VS Code 设置管理证书，请在启动 VS Code 之前将 `NODE_EXTRA_CA_CERTS` 指向你的 PEM 文件。Antigravity 在扩展登录、二进制文件下载和代理连接期间将其作为回退信任。
    
    在 macOS 和 Linux 上：
    
    ```bash
    export NODE_EXTRA_CA_CERTS="$HOME/certs/corporate-root-ca.pem"
    code .
    ```
    
    在 Windows 上，从 PowerShell 或命令提示符（Command Prompt）持久设置它，然后重启 VS Code：
    
    ```powershell
    setx NODE_EXTRA_CA_CERTS "C:\certs\corporate-root-ca.pem"
    ```
    

* * *

## 故障排查与诊断

### 自动服务器恢复

如果本地后台服务器崩溃或连续 3 次错过 `/healthz` 存活探针，Antigravity 会自动重启它（最多 10 分钟内重启 3 次），并重新连接聊天侧边栏以及打开的 **设置**、**产物（Artifact）** 和 **终端（Terminal）** 选项卡。要调整存活探针间隔或关闭心跳探测，请配置 `antigravity.heartbeatIntervalMs`。

### 下载日志以供支持

要收集用于故障排查或支持请求的诊断信息，请从命令面板、Antigravity 面板的 **更多操作…（More Actions…）** 菜单或状态栏菜单（**Antigravity: Show Menu**）运行 **Antigravity: Download Logs for Support**（`antigravity.downloadLogs`）：

1.  查看隐私声明并点击 **继续（Continue）**。
2.  选择保存归档的位置（默认文件名：`antigravity-logs-YYYYMMDD-HHmmss.zip`）。

`.zip` 归档包含诊断摘要（`summary.txt`）、扩展和安装日志、当前窗口的后端会话日志，以及打开的聊天面板的最近控制台日志。常见机密和个人数据会尽力进行脱敏（redacted）；在分享之前请检查归档内容。在远程工作区中，归档保存到远程主机上——在资源管理器（Explorer）视图中右键单击它并选择 **下载…（Download…）**，将其复制到本地机器。
