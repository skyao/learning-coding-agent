---
title: "文档：用 Remote Control 从任意设备继续本地会话"
linkTitle: "Remote Control"
date: 2026-12-16
originalTitle: "Continue local sessions from any device with Remote Control"
sourceUrl: "https://code.claude.com/docs/en/remote-control"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Remote Control 将 claude.ai/code 或 Claude 的 iOS/Android 应用连接到本机运行的 Claude Code 会话，代码执行和文件系统访问始终留在本地，终端、浏览器和手机之间的消息、子代理和动态工作流进度保持同步。它要求 Pro、Max、Ultra、Team 或 Enterprise 订阅并支持 claude.ai 登录，不支持 API key，也不适用于 Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 或 `ANTHROPIC_BASE_URL` 指向非 `api.anthropic.com` 的场景。可通过 `claude remote-control`（别名 `claude rc`）、`claude --remote-control` 或 `/remote-control` 在 CLI、VS Code 扩展和 Desktop 应用中启动，server 模式默认最多 32 个并发会话。文档还说明 Trusted Devices（18 小时内的最近登录或生物识别/passkey 确认）、移动端推送通知、停止服务器后约四小时内的会话恢复，以及网络中断、HTTP 403、命令限制等细节。

**保留理由**：系统说明 Remote Control 的本地执行与云端会话差异、订阅/认证/API 端点/特性开关等可用性条件、server 模式启动旗标与容量、Trusted Devices 规则和各类限制。

---

> 使用远程控制（Remote Control）从手机、平板或任意浏览器继续本地 Claude Code 会话。可与 claude.ai/code 和 Claude 移动应用配合使用。

远程控制将 [claude.ai/code](https://claude.ai/code) 或 Claude 应用（[iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) 和 [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude)）连接到在你机器上运行的 Claude Code 会话。在书桌前开始任务，然后在沙发上用手机或在另一台电脑的浏览器中接着做。

在你机器上启动远程控制会话时，Claude 始终在本地运行，因此你的代码执行和文件系统访问都留在你的机器上。使用远程控制，你可以：

* **远程使用完整的本地环境**：你的文件系统、[MCP 服务器](https://code.claude.com/docs/en/mcp.md)、工具和项目配置都保持可用。在 claude.ai/code 上，输入 `@` 会从本地项目自动补全文件路径。
* **同时在两个界面工作**：对话以及[子代理](https://code.claude.com/docs/en/sub-agents.md)和[动态工作流](https://code.claude.com/docs/en/workflows.md)的进度在所有已连接设备之间保持同步，因此你可以从终端、浏览器和手机交替发送消息。
* **从手机或浏览器发送图片和文件**：在 Claude 应用或 claude.ai/code 中附加照片或文件，可以带说明文字也可以不带。Claude 可以直接将附加的照片作为消息的一部分看到。Claude Code 将其他文件下载到你的机器，并以 `@` 文件引用的形式传给 Claude。
* **经受中断**：如果你的笔记本电脑休眠或网络断开，Claude Code 会在你的机器恢复在线时自动重新连接，[限制](#limitations)中列出的情况除外。

与运行在云基础设施上的[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)不同，远程控制会话直接在你的机器上运行，并与本地文件系统交互。网页和移动界面是通往该本地会话的窗口，因此你的电脑必须保持开机并保持 `claude` 进程运行。

> [!NOTE]
>
> 远程控制是 Claude Code 的功能。其他 Claude 产品中的对话，见 [Claude 帮助中心](https://support.claude.com)。

## 要求

使用远程控制之前，请确认你的环境满足这些条件：

* **订阅**：适用于 Pro、Max、Ultra、Team 和 Enterprise 计划。不支持 API 密钥。在 Team 和 Enterprise 上，Owner 必须先到 [Claude Code 管理设置](https://claude.ai/admin-settings/claude-code)中开启 Remote Control 开关。
* **自定义角色**：如果你的 Enterprise 组织通过[自定义角色](https://support.claude.com/en/articles/13930452)管理访问权限，你的角色必须同时拥有云会话权限和 **Claude Code remote control** 权限。如果缺少任一项，`/remote-control` 会显示 [`Remote Control is disabled by your organization's policy`](#remote-control-is-disabled-by-your-organizations-policy)。请让 Owner 在 [**Organization settings > Roles**](https://claude.ai/admin-settings/roles) 检查你的角色并补上缺少的权限。
* **认证**：运行 `claude` 并使用 `/login` 通过 claude.ai 登录（如果尚未登录）。没有符合条件的登录时，`claude remote-control` 会报错退出，而 `claude --remote-control` 会启动一个关闭远程控制的交互式会话。
* **API 端点**：在以下任何配置中不可用：
  * 你使用 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry。
  * 你将 [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/en/env-vars) 指向 `api.anthropic.com` 以外的主机，例如 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)或代理。取消设置该变量以使用远程控制。
  * 你通过企业 [Claude 应用网关](https://code.claude.com/docs/en/claude-apps-gateway)登录。
* **特性标志评估**：如果你设置了某个[关闭特性标志评估的环境变量](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)，远程控制是否可用取决于设置的是哪一个：
  * 如果你设置 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 或 [`CLAUDE_CODE_DISABLE_FEATURE_FLAGS`](https://code.claude.com/docs/en/env-vars#variables)，远程控制不可用。请在设置该变量的任何地方取消设置它（你的 shell 环境或 [`settings.json` 文件](https://code.claude.com/docs/en/settings-reference#all-settings)的 `env` 块），以使用远程控制。
  * 如果你只设置 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK`，远程控制保持可用，除非你的组织要求[可信设备（Trusted Devices）](#trusted-devices)。如果要求，请取消设置该变量以使用远程控制。在设置其中任一变量的情况下使用远程控制需要 Claude Code v2.1.283 或更高版本，或在 Claude Desktop 应用中需要 v2.1.304 或更高版本。
* **工作区信任**：在你尚未信任的目录中，`claude remote-control` 会打印信任它会开启什么，并在启动前询问 `Trust <directory>? [y/N]`。回答 `y` 会保存该选择，主目录除外。当标准输入或输出不是终端时，命令无法询问，并以 [`Workspace not trusted`](https://code.claude.com/docs/en/errors#workspace-not-trusted-when-starting-remote-control) 错误退出。

## 启动远程控制会话

你可以从 CLI、[Claude Desktop 应用](https://code.claude.com/docs/en/desktop.md)或 VS Code 扩展启动远程控制会话。CLI 提供三种调用模式；Desktop 应用和 VS Code 使用 `/remote-control` 命令。

> [tab] 服务器模式
>
> 在你的项目目录中运行：
>
> ```bash
> claude remote-control
> ```
>
> `claude rc` 是此命令的别名。
>
> 在你接受远程控制的一次性确认之前，`claude remote-control` 会说明它的作用，并在启动服务器之前询问 `Enable Remote Control? (y/n)`。回答 `y` 即接受并启动服务器。如果你拒绝，Claude Code 会在不启动服务器的情况下退出，并在你下次运行该命令时再次询问。
>
> 在服务器模式下，进程留在你的终端中运行，等待远程连接。它会显示一个 URL，你可以用它[从另一台设备连接](#connect-from-another-device)，还可以按空格键显示二维码，以便从手机快速访问。当有远程会话处于活动状态时，终端显示连接状态和工具活动。
>
> 在 `remote-control` 之后传入以下任一标志：
>
> | 标志 | 说明 |
> | - | - |
> | `--name "My Project"` | 设置自定义会话标题，在 claude.ai/code 的会话列表中可见。 |
> | `--remote-control-session-name-prefix <prefix>` | 未设置显式名称时自动生成的会话名称前缀。默认为你机器的主机名，生成类似 `myhost-graceful-unicorn` 的名称。设置 `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX` 可达到同样效果。 |
> | `-c`, `--continue` | 恢复该目录中上一次服务器启动的会话，而不是创建新会话。见[停止服务器后恢复会话](#resume-sessions-after-stopping-the-server)。不能与 `--session-id`、`--spawn`、`--capacity` 或 `--create-session-in-dir` 组合使用。需要 Claude Code v2.1.200 或更高版本。 |
> | `--session-id <id>` | 按 ID 恢复一个会话。见[停止服务器后恢复会话](#resume-sessions-after-stopping-the-server)。不能与 `--continue`、`--spawn`、`--capacity` 或 `--create-session-in-dir` 组合使用。需要 Claude Code v2.1.200 或更高版本。 |
> | `--spawn <mode>` | 服务器创建会话的方式。• `same-dir`（未保存模式时的默认值）：会话共享一份文件副本，因此它们的编辑可能冲突。• `worktree`：每个按需会话获得自己的 [git worktree](https://code.claude.com/docs/en/worktrees.md)。需要 git 仓库或 [`WorktreeCreate` 钩子](https://code.claude.com/docs/en/hooks#worktreecreate)。• `session`：单会话模式。只服务一个会话并拒绝额外连接。只能在启动时设置。要保存默认值，见[为项目设置默认生成模式](#set-the-default-spawn-mode-for-a-project)。 |
> | `--capacity <N>` | 最大并发会话数。默认 32。不能与 `--spawn=session` 一起使用。 |
> | `--[no-]create-session-in-dir` | 服务器启动时在当前目录预先创建一个会话，让你立即有地方输入。在 `worktree` 模式下，该会话留在当前目录，而按需会话获得隔离的 worktree。默认开启。如果你传入 `--no-create-session-in-dir` 以在不创建任何会话的情况下启动，Claude Code 会在你停止服务器时归档该服务器的会话，因此没有可[恢复](#resume-sessions-after-stopping-the-server)的内容。 |
> | `--permission-mode <mode>` | 设置起始[权限模式](https://code.claude.com/docs/en/permission-modes.md)，例如 `acceptEdits`。接受 `manual` 作为 `default` 的别名；无法识别的模式会在启动时停止服务器并列出有效模式。要设置项目线程的权限模式，见[在你自己的电脑上运行线程](https://code.claude.com/docs/en/claude-projects.md#run-a-thread-on-your-own-computer)。 |
> | `--settings <file>` | 将 JSON 设置文件应用到服务器的会话，[优先级](https://code.claude.com/docs/en/settings.md#settings-precedence)与 `claude --settings` 相同。传入文件路径，而不是 JSON 字符串。需要 Claude Code v2.1.321 或更高版本。 |
> | `--chrome` / `--no-chrome` | 在服务器创建的会话中开启或关闭 [Chrome 集成](https://code.claude.com/docs/en/chrome.md)，以便你在另一台设备上工作时 Claude 也能使用你机器上的 Chrome。不带任一标志时，服务器预先创建的会话以及你从 claude.ai/code 或 Claude 应用自行启动的会话都以关闭 Chrome 开始，即使你[默认启用了 Chrome](https://code.claude.com/docs/en/chrome.md#enable-chrome-by-default)。服务器为你的某个[项目](https://code.claude.com/docs/en/claude-projects.md)线程启动的会话则遵循该设置，`bypassPermissions` 模式除外。需要 Claude Code v2.1.273 或更高版本。 |
> | `-d`, `--debug[=<filter>]` | 为服务器开启调试日志，可选按类别过滤。只能在 `=` 形式中传过滤器，例如 `--debug=api,hooks`。需要 Claude Code v2.1.282 或更高版本。 |
> | `--debug-file <path>` | 将调试日志写入给定文件。 |
> | `--verbose` | 显示详细的连接和会话日志。 |
> | `--sandbox`, `--no-sandbox` | 在 v2.1.300 中已移除。如果你传入任一标志，服务器会[以错误退出](https://code.claude.com/docs/en/errors.md#sandbox-is-not-supported-by-claude-remote-control)而不是启动。 |
>
> 如果你在 `remote-control` 之前传入全局 `claude` 标志，或包装脚本添加了一个，Claude Code 不会把该标志带到服务器创建的会话中。服务器仍会以某些标志（例如 `--verbose` 或 `--model`）启动。带任何其他标志时，服务器[不会启动](https://code.claude.com/docs/en/errors.md#not-carried-over-to-the-sessions-remote-control-starts)。要传入设置文件，请将 `--settings` 放在 `remote-control` 之后。
>
> 要为服务器启动的会话添加沙箱，请在设置文件中开启[沙箱](https://code.claude.com/docs/en/sandboxing.md)。
>
> 要在终端中打印 `remote-control` 的标志，请运行 `claude remote-control --help`。在 v2.1.302 之前，没有符合条件的登录时，该命令会返回[故障排查](#troubleshooting)下的某个错误。

> [tab] 交互式会话
>
> 要启动启用了远程控制的普通交互式 Claude Code 会话，使用 `--remote-control` 标志（或 `--rc`）：
>
> ```bash
> claude --remote-control
> ```
>
> 可选地为会话传入名称：
>
> ```bash
> claude --remote-control "My Project"
> ```
>
> 你可以在本地输入消息，同时该会话也可远程访问。

> [tab] 从已有会话
>
> 如果你已经在 Claude Code 会话中并希望远程继续它，使用 `/remote-control`（或 `/rc`）命令：
>
> ```text
> /remote-control
> ```
>
> 将名称作为参数传入以设置自定义会话标题：
>
> ```text
> /remote-control My Project
> ```
>
> 这会启动一个远程控制会话，并沿用你当前的对话历史。
>
> 在你接受远程控制的一次性确认之前，`/remote-control` 连接前会弹出一个对话框。选择 **Enable Remote Control** 以接受并连接。如果你选择 **Never mind** 或按 Esc，Claude Code 不会连接，并在你下次运行 `/remote-control` 时再次询问。
>
> 此命令不可用 `--verbose` 标志。

> [tab] VS Code
>
> 在 [Claude Code VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)中，在提示词框中输入 `/remote-control` 或 `/rc`。
>
> ```text
> /remote-control
> ```
>
> 远程控制开启时，Claude Code 在提示词框底部显示 **Remote Control** 指示器。会话连接后，点击该指示器可直接进入会话，或在 [claude.ai/code](https://claude.ai/code) 的会话列表中找到它。Claude Code 还会在对话中发布会话 URL。要断开连接，再次运行 `/remote-control`。
>
> 与 CLI 不同，VS Code 命令不接受名称参数，也不显示二维码。会话标题根据你的对话历史或第一个提示词得出。

> [tab] Desktop 应用
>
> 在 [Claude Desktop 应用](https://code.claude.com/docs/en/desktop.md)的 Code 标签页的本地会话中，在提示词框中输入 `/remote-control` 或 `/rc`。
>
> ```text
> /remote-control
> ```
>
> 会话连接后，在 [claude.ai/code](https://claude.ai/code) 的会话列表中找到它。要断开连接，再次运行 `/remote-control`。
>
> 要改为默认对每个会话开启远程控制，见[为所有会话启用远程控制](#enable-remote-control-for-all-sessions)。

### 检查连接状态

远程控制已连接时，交互式终端会话会显示一个 `/rc` 指示器，链接到 claude.ai 上的会话。在页脚中查找它。在[全屏渲染](https://code.claude.com/docs/en/fullscreen.md)中，滚动到对话顶部找到它。终端太窄放不下该指示器时，它会隐藏。

要查看会话 URL 和用于[从另一台设备连接](#connect-from-another-device)的二维码，再次运行 `/remote-control` 打开状态面板。该面板也允许你在本地会话继续运行的同时断开远程控制。

如果交互式会话中连接失败，指示器会变化以显示失败，Claude Code 会在通知中显示原因并将其添加到对话中。运行 `/remote-control` 重新连接，除非原因说明会话已在别处更改：

* **另一个连接接管了此会话**：另一台设备或 Claude Code 会话现在拥有它。仅当你想要拿回它时才运行 `/remote-control`。
* **此会话已从另一台设备或应用结束或归档**：仅当你想要恢复该会话时才运行 `/remote-control`。Claude Code 会重新打开已归档的会话。
* **服务器不再报告此会话**：它可能已从另一台设备或应用中删除。

如果 `/remote-control` 打开的对话框显示 `Remote Control isn't connected.`，请遵循对话框给出的步骤，例如运行 `/login` 或选择 **Continue** 并重试。

### 从另一台设备连接

远程控制会话激活后，有几种方式从另一台设备连接：

* **在任意浏览器中打开 Claude Code 显示的 URL**，前往 [claude.ai/code](https://claude.ai/code)。
* **扫描** URL 旁显示的**二维码**，在 Claude 应用中打开它。使用 `claude remote-control` 时，按空格键切换二维码显示。
* **打开 [claude.ai/code](https://claude.ai/code) 或 Claude 应用**，在会话列表中按名称找到会话。在 Claude 移动应用中，点击导航中的 **Code** 进入会话列表。远程控制会话在线时显示带绿色状态点的电脑图标。

连接时，设备会显示该会话已在后台运行的子代理和工作流。从设备停止其中一个，Claude Code 会在你的机器上停止该任务。

远程会话标题按以下顺序选择：

1. 传给 `--name`、`--remote-control` 或 `/remote-control` 的名称
2. 用 `/rename` 设置的标题
3. 现有对话历史中最后一条有意义的消息
4. 自动生成的名称，例如 `myhost-graceful-unicorn`，其中 `myhost` 是你机器的主机名或用 `--remote-control-session-name-prefix` 设置的前缀

如果你没有设置显式名称，Claude Code 会在你发送提示词后更新标题以反映它。当你从 claude.ai 或 Claude 应用重命名会话时，Claude Code 也会更新 `claude --resume` 中显示的本地标题。

如果你还没有 Claude 应用，在 Claude Code 内运行 `/mobile` 显示 [claude.ai/mobile](https://claude.ai/mobile) 的二维码，它会打开适合你手机的对应应用商店。

### 已连接设备看到什么

已连接的设备会实时显示你终端中的对话。以下情况超出了普通消息：

* **压缩和 `/clear`**：当 Claude Code [压缩对话](https://code.claude.com/docs/en/context-window.md#what-survives-compaction)时，已连接设备会显示进度以及对话被压缩的位置。当你运行 `/clear` 时，已连接设备上的对话也会重置。
* **在 `/resume` 或 `/teleport` 后断开连接**：如果已连接的会话有[分享链接](https://code.claude.com/docs/en/share-sessions.md)，或 Claude Code 无法检查是否有，那么当任一命令打开另一个对话时，远程控制会断开连接。否则持有该链接的人会看到那个对话。要连接新对话，请在你的终端中运行 `/remote-control`。分享链接检查需要 Claude Code v2.1.324 或更高版本。
* **用 `/resume` 切换对话**：已连接的设备不会收到切换到的对话的标题或更早的历史记录，但双向的新消息会与终端中当前打开的对话互通。要从设备再次处理原对话，请在你的终端中运行 `/resume` 并切回它。
* **用 `/teleport` 拉取会话**：当你用 `/teleport` 将一个[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#from-cloud-to-terminal)拉取到终端时，已连接的设备不会收到被拉取对话的较早历史记录。双向的新消息会与被拉取的对话互通，此时它已成为你终端中打开的对话。
* **来自你其他会话的消息**：通过[跨会话消息传递](https://code.claude.com/docs/en/cross-session-messaging.md)，同一连接会携带你在不同机器上的自有会话之间的消息。
* **你的更改的差异**：当会话目录位于 git 仓库中时，已连接设备的差异面板会显示你的更改。在领先仓库默认分支的提交分支上，面板显示自该分支从默认分支分出以来的更改，包括你的未提交编辑。在默认分支本身或未领先于它的分支上，面板仅显示你的未提交更改。
* **模型**：当你从已连接设备选择[模型](https://code.claude.com/docs/en/model-config.md)时，Claude Code 会在该模型上运行会话。需要 Claude Code v2.1.238 或更高版本。从设备的模型控件选择的模型仅适用于当前会话。当你从设备向交互式会话发送 `/model <name>` 时，Claude Code 也会为新会话设置你的默认值。
* **推理力度等级**：当你从已连接设备通过 `/effort` 或设备的推理力度控件设置[推理力度等级](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)时，Claude Code 会将其应用到你的机器上的会话。如果你用 `CLAUDE_CODE_EFFORT_LEVEL` 固定了等级，会话会保持该等级。从推理力度控件选择等级需要你的机器上安装 Claude Code v2.1.234 或更高版本。
* **连接失败后重新连接**：运行 `/remote-control` 重新连接。如果在此期间压缩重写了对话，或者你用 `/resume` 切换了对话，Claude Code 会归档它正在使用的服务器会话。你仍然可以在 claude.ai/code 的[已归档会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#find-an-archived-session)中找到该会话。

### 从浏览器 fork 会话

要尝试另一个方向而不中断会话，在 [claude.ai/code](https://claude.ai/code) 打开它并在会话菜单中选择 **Fork**，或从对话记录中较早的消息 fork。fork 会作为新会话在会话列表中打开，并从该点继续对话，同时原会话继续运行。fork 需要你的机器上安装 Claude Code v2.1.277 或更高版本。

用 `--spawn session` 启动的 `claude remote-control` 服务器只有容纳其一个会话的空间，因此无法运行 fork。

Claude Code 在以下情况中会拒绝 fork：

* 会话正忙。在它空闲时 fork。
* 会话由 VS Code 扩展或基于 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 的其他应用托管。

### 为所有会话启用远程控制

远程控制只在你显式运行 `claude remote-control`、`claude --remote-control` 或 `/remote-control` 时激活，除非自动连接已开启。要为每个交互式会话开启自动连接，在 Claude Code 内运行 `/config` 并设置 **Enable Remote Control for all sessions**。该开关有三个值：

* **`on`**：交互式会话启动时自动连接。
* **`off`**：在你的用户设置中关闭自动连接。
* **`default`**：清除你的选择并遵循你组织设置的管理员默认值（如果设置了），否则遵循 Claude Code 自身的默认值。当适用于你的默认值为开启时，Claude Code 会在终端会话中先询问你，然后才开启自动连接。如果你设置了 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK`，见[在设置 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK` 时自动连接](#auto-connect-with-disable-telemetry-or-do-not-track)。

VS Code 扩展和 Desktop 应用也有自动连接开关：

* **VS Code 扩展**：[命令菜单](https://code.claude.com/docs/en/vs-code-settings.md#command-menu)的 Settings 部分的 **Enable Remote Control for all sessions**。
* **Desktop 应用**：**Settings > Code** 或 **Settings > Claude Code** 中的 **Connect new sessions to Remote Control**。见[控制哪些会话显示在你的其他设备上](https://code.claude.com/docs/en/desktop.md#control-which-sessions-appear-on-your-other-devices)。

要改为从设置中开启自动连接，将 [`remoteControlAtStartup`](https://code.claude.com/docs/en/settings-reference#remotecontrolatstartup) 设为 `true`。对于终端会话，结果取决于你在哪里设置该键：

* **用户设置**（`~/.claude/settings.json`）：除非[更高优先级的来源](https://code.claude.com/docs/en/settings.md#settings-precedence)设为 `false`，否则自动连接开启。
* **[Claude Code 应用的 MDM 策略或托管设置文件](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)**：自动连接开启，即使开发者选择了 `off`。
* **[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)**：如果管理员仅在这些设置中设为 `true`，选择了 `off` 的开发者仍保持自动连接关闭。在开启自动连接之前，Claude Code 会询问尚未选择 `on` 或 `off` 的开发者。需要 Claude Code v2.1.339 或更高版本。
* **项目或本地设置**（`.claude/settings.json`、`.claude/settings.local.json`）：Claude Code 会忽略 `true`，因此你不能用签入的文件为所有打开该仓库的人开启远程控制。它遵循 `false`，并为该仓库关闭自动连接，即使托管设置中为 `true`。

自动连接使用你自己的 claude.ai 账号登录，因此它启动的会话只会出现在你自己账号的 Claude 应用中，不会授予任何其他人访问权限。

#### 在设置 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK` 时自动连接

仅设置 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK` 时，你的会话不会通过你组织的管理员默认值或 Claude Code 自身的默认值自动连接。如果其他因素导致远程控制对你不可用，例如 [`CLAUDE_CODE_DISABLE_FEATURE_FLAGS`](https://code.claude.com/docs/en/env-vars#variables) 或 LLM 网关，请先查看[要求](#requirements)。

在仅设置 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK` 的情况下开启自动连接之前，请确认你的 Claude Code 版本满足[这些变量的要求](#requirements)。然后检查你的组织是否要求[可信设备](#trusted-devices)：

* **不要求**：在 `/config` 中开启 **Enable Remote Control for all sessions**。
* **要求**：设置 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK` 时远程控制不可用。取消设置你所设置的这两个变量中的那一个。如果你的会话仍不自动连接，请在 `/config` 中开启 **Enable Remote Control for all sessions**。

### 停止服务器后恢复会话

当你用 Ctrl+C 停止 `claude remote-control` 时，它正在服务的会话在手机或浏览器上会停止响应。只要你在同一目录中没有运行另一个 `claude remote-control`，并且没有用 `--no-create-session-in-dir` 启动这个服务器，Claude Code 就不会归档这些会话。要恢复它们，请在同一目录中运行以下命令之一：

* **`claude remote-control`**：恢复服务器此前正在服务的所有会话。
* **`claude remote-control --continue`**：只恢复服务器启动时创建的那个会话，并在该会话结束时退出。如果该目录没有记录，Claude Code 会使用此仓库其他 git worktree 中最新的记录。
* **`claude remote-control --session-id <id>`**：只恢复你传入其 ID 的会话，并在该会话结束时退出。ID 是该会话在 claude.ai/code 的 URL 中位于 `/code/` 与任何 `?` 之间的部分。

这些命令在服务器停止后约四小时内有效。之后，请运行 `claude remote-control` 启动新会话。如果你在此期间归档了会话，在 Claude Code v2.1.228 或更高版本上，`--continue` 和 `--session-id` 会取消归档它。

要恢复你通过 `claude --remote-control` 或 `/remote-control` 保持连接的会话，请在启动它的位置恢复对话：

* **Desktop 应用或 VS Code**：如果恢复后远程控制处于关闭状态，运行 `/remote-control` 将对话重新附加到其现有的 claude.ai 会话。
* **终端**：运行 `claude --continue` 或 `claude --resume`。恢复后的对话以什么权限模式启动，见[恢复时的权限模式](https://code.claude.com/docs/en/sessions.md#permission-mode-on-resume)。如果远程控制没有重新连接，见[无法重新连接到你的远程控制会话](#couldnt-reconnect-to-your-remote-control-session)。

如果你在第二个终端中恢复对话，而第一个终端仍开启远程控制，你会看到 `Remote Control not started here` 提示。在第二个终端中运行 `/remote-control` 将远程控制转移到它。

### 为项目设置默认生成模式

如果 `claude remote-control` 启动时打印带有 `saved for this folder` 的 `Spawn mode` 行，说明服务器正以之前为此项目保存的生成模式启动。

保存的模式来自你在自己终端中做出的选择。如果 `claude remote-control` 在那里询问 `Spawn mode for this project:`，Claude Code 保留你所回答的内容：`1` 表示 `same-dir`，`2` 表示 `worktree`。如果你在它运行时按了 `w`，Claude Code 会保留你切换到的模式，即使是在你用 `--spawn same-dir` 或 `--spawn worktree` 启动的运行中。

* 当服务器以 `same-dir` 或 `worktree` 模式运行时，在服务器终端中按 `w` 可切换到另一个模式。切换需要 git 仓库或 `WorktreeCreate` 钩子。
* 要为单次运行使用不同模式，传入 `--spawn <mode>`。

## 连接与安全

你的本地 Claude Code 会话只发起出站 HTTPS 请求，从不在你的机器上打开入站端口。当你启动远程控制时，它会向 Anthropic API 注册并轮询工作。当你从另一台设备连接时，服务器通过流式连接在网页或移动客户端与你的本地会话之间路由消息。

所有流量都通过 TLS 经由 Anthropic API 传输，与任何 Claude Code 会话的传输安全相同。连接使用多个短期凭据，每个凭据只针对单一用途并独立过期。

远程控制连接期间，会话对话记录（包括你的消息、Claude 的响应和工具活动）存储在 Anthropic 服务器上。存储的对话记录让你的设备之间保持对话同步，并让会话在网络断开后重新连接。执行和文件系统访问仍留在你的机器上，存储的对话记录按照[数据使用](https://code.claude.com/docs/en/data-usage.md)政策保留。

### 远程控制可用性

启用了[零数据保留（Zero Data Retention）](https://code.claude.com/docs/en/zero-data-retention.md)的组织无法启用远程控制。应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)的组织在拥有[统一 HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md#cloud-sessions-and-remote-control-under-the-hipaa-configuration)后可以启用它。要关闭远程控制，使用 [`disableRemoteControl`](https://code.claude.com/docs/en/settings-reference#disableremotecontrol) 设置。

## 可信设备

> [!NOTE]
>
> 可信设备适用于 Pro、Max、Ultra、Team 和 Enterprise 计划，默认关闭。在 Team 和 Enterprise 计划上，由 Owner 为组织开启。在 Pro、Max 和 Ultra 计划上，你可以在设置的 Cowork 或 Account 页面自行开启 **Require trusted devices**。

可信设备要求先验证设备，然后你才能从 claude.ai、Claude 移动应用或 Claude Desktop 查看或操控远程控制会话。该要求适用于你组织的每位成员，或在 Pro、Max 或 Ultra 计划上仅适用于你本人。

该设置开启时，与远程控制会话交互需要同时满足以下两项：

* **已注册的设备**：成员用于远程控制的每个浏览器、手机或桌面应用都会注册自己的凭据。
* **近期登录**：成员的登录时间不得超过 18 小时，除非 claude.ai 接受[设备绑定的登录](#device-bound-sign-ins)。成员无需每天重新登录，而是通过 Face ID、Touch ID、Windows Hello 或通行密钥确认在场。此生物识别升级会立即刷新会话。

生物识别检查通过操作系统或浏览器在设备上运行，与通行密钥登录的机制相同。Anthropic 从不接收或存储指纹、面部数据或任何其他生物识别信息。只存储设备的公钥和基本元数据，例如显示名称、平台和注册时间。

该设置适用于 Claude Code 中的远程控制以及 [Cowork](https://claude.com/docs/cowork/overview) 中的 Computer access。本页涵盖 Claude Code 一侧。常规 Claude 聊天、终端中的 Claude Code 以及 API 使用不受影响。

### 为 Team 或 Enterprise 组织启用可信设备

Owner 从 claude.ai 组织设置启用该设置。

**1. 前往 Capabilities 页面**

前往 [**Organization settings > Capabilities > Remote sessions**](https://claude.ai/admin-settings/capabilities)。

**2. 开启 Require trusted devices**

该设置适用于组织的每位成员以及你启用之后启动的远程控制会话。开启开关之前已经在运行的会话不会追溯受保护。不支持按团队或按项目限定范围。

**3. 告知成员会有什么预期**

成员在首次使用某个浏览器、手机或桌面应用查看或操控新的远程控制会话时，可能会被提示注册。提前告知他们可避免困惑。

### 成员会看到什么

如果 claude.ai 接受浏览器的[设备绑定登录](#device-bound-sign-ins)，成员可能不会在该浏览器中被提示。

* **每台设备首次使用**：成员会被要求注册。如果其登录不够新，他们先通过你的常规流程（包括配置的 SSO）登录，然后确认注册。
* **日常使用**：拥有已注册设备和近期登录的成员不会看到提示。当登录超过 18 小时后，下一次远程控制交互会显示一次 Face ID、Touch ID、Windows Hello 或通行密钥提示。
* **未注册的设备**：在设备注册之前，无法查看或操控远程控制会话。该设备上的常规 Claude 聊天不受影响。
* **没有平台验证器**：在 Claude Desktop 中，没有 Face ID、Touch ID 或 Windows Hello 的成员在提示时重新登录。在浏览器中，他们可以重新登录，或使用他们已经[添加为通行密钥](https://claude.ai/settings/account#passkey)的硬件安全密钥。
* **在终端中**：开发者登录 CLI 时，运行 Claude Code 的机器会自动获得自己的凭据。

### 设备绑定的登录

某些浏览器（例如 Chrome）可以使用设备绑定会话凭据（Device Bound Session Credentials，DBSC），将登录绑定到存储在计算机上的密钥。如果 claude.ai 接受该密钥用于可信设备，那么只要浏览器持续证明它持有该密钥，成员就可能不会被提示登录或注册：

* **近期登录**：成员可以工作超过 18 小时而无需确认在场。该密钥并不显示谁在使用这台计算机。
* **注册**：浏览器可以为该次登录在后台注册。以这种方式注册的浏览器可能不会出现在成员的 [**Trusted devices** 列表](#manage-enrolled-devices)中，也不会触发注册邮件。

要结束后台注册的浏览器的访问权限，成员可在[账号设置](https://claude.ai/settings/account)的 **Where you're logged in** 列表中将其登出。

### 管理已注册设备

成员可以在账号设置中查看并撤销自己的设备。

打开 [claude.ai/settings/account](https://claude.ai/settings/account#trusted-devices) 并找到 **Trusted devices** 部分，查看已注册设备的名称、平台和注册日期。移除设备会立即撤销其凭据，该设备之后可以重新注册。凭据如果未续期也会自行过期，因此不再使用的设备会自动从可信列表中消失。

#### 撤销丢失或被盗的设备

对于丢失或被盗的设备，成员在[账号设置](https://claude.ai/settings/account)中选择 **Log out of all devices**。然后他们重新登录，如果该设备仍在 **Trusted devices** 部分中列出，则将其移除。

如果成员无法登录，管理员可以在管理控制台中使用 **Sign out everywhere** 撤销该成员的每个会话和已注册设备。然后成员重新注册他们仍然拥有的设备。

## 远程控制与云会话

远程控制和[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)都使用 claude.ai/code 界面。关键区别在于会话运行的位置：远程控制在你自己的机器上执行，因此你本地的 MCP 服务器、工具和项目配置保持可用。云会话在云基础设施上执行，默认由 Anthropic 管理。

当你正在进行本地工作时想从另一台设备接着做，使用远程控制。当你想无需任何本地设置启动任务、处理尚未克隆的仓库，或并行运行多个任务时，使用云会话。[项目](https://code.claude.com/docs/en/claude-projects.md)结合了两者：它的线程在云端运行，当你要求在电脑上运行线程时，它使用远程控制[在你自己的电脑上运行线程](https://code.claude.com/docs/en/claude-projects.md#run-a-thread-on-your-own-computer)。

当你不在终端前时，Claude Code 提供多种工作方式。它们在触发方式、Claude 运行的位置以及需要多少设置上有所不同。

| | 触发 | Claude 运行于 | 设置 | 最适合 |
| :- | :- | :- | :- | :- |
| [远程控制](https://code.claude.com/docs/en/remote-control.md) | 从 [claude.ai/code](https://claude.ai/code) 或 Claude 移动应用驱动正在运行的会话 | 你的机器（CLI、Desktop 或 VS Code） | 运行 [`claude remote-control` 或 `/remote-control`](https://code.claude.com/docs/en/remote-control#start-a-remote-control-session) | 从另一台设备操控进行中的工作 |
| [通道（Channels）](https://code.claude.com/docs/en/channels.md) | 推送来自聊天应用（如 Telegram 或 Discord）或你自己服务器的事件 | 你的机器（CLI） | [安装频道插件](https://code.claude.com/docs/en/channels.md#quickstart) 或[自行构建](https://code.claude.com/docs/en/channels-reference.md) | 响应 CI 失败或聊天消息等外部事件 |
| [自托管环境](https://code.claude.com/docs/en/self-hosted-environments) | 启动[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)并选择你组织的环境 | 你组织的基础设施 | [部署运行器](https://code.claude.com/docs/en/self-hosted-environments-quickstart.md)，在 Team 和 Enterprise 计划上 | 必须在你网络内运行的云会话 |
| [定时任务](https://code.claude.com/docs/en/scheduled-tasks.md) | 设置计划 | [CLI](https://code.claude.com/docs/en/scheduled-tasks.md)、[Desktop](https://code.claude.com/docs/en/desktop-scheduled-tasks.md) 或 [云](https://code.claude.com/docs/en/routines.md) | 选择频率 | 每日评审等周期性自动化 |

## 移动推送通知

远程控制激活时，Claude 可以向你的手机发送推送通知。

推送可以在长时间运行的任务完成时或 Claude 需要你做决定时到达。你也可以在提示词中请求推送，例如 `notify me when the tests finish`。除了下面两个开/关切换项之外，没有按事件配置。

设置移动推送通知：

**1. 安装 Claude 移动应用**

下载 [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) 或 [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude) 的 Claude 应用。

**2. 使用你的 Claude Code 账号登录**

使用你在终端中运行 Claude Code 时相同的账号和组织。

**3. 允许通知**

接受操作系统的通知权限提示。

**4. 在 Claude Code 中启用推送**

在你的终端中运行 `/config`，为主动通知启用 **Push when Claude decides**，为权限提示和问题启用 **Push when actions required**，或两者都启用。

如果通知没有到达：

* 如果 `/config` 显示 **No mobile registered**，请打开手机上的 Claude 应用，以便它刷新其推送令牌。下次远程控制连接时该警告会消失。
* 在 iOS 上，专注模式和通知摘要可能会抑制或延迟推送。检查 设置 → 通知 → Claude。
* 在 Android 上，激进的电量优化可能会延迟投递。在系统设置中将 Claude 应用排除在电量优化之外。

当你在已连接的终端中输入时，Claude Code 会跳过移动推送通知。在服务器模式之外，设置 [`CLAUDE_CLIENT_PRESENCE_FILE`](https://code.claude.com/docs/en/env-vars) 变量为标记文件路径，以便只要你就在机器前，就跳过权限提示和问题的推送。配置屏幕锁定监听器或类似工具，在屏幕解锁时创建该文件，在屏幕锁定时删除它。

## 限制

* **每个交互式进程一个远程会话**：在服务器模式之外，每个 Claude Code 实例一次支持一个远程会话。使用[服务器模式](#start-a-remote-control-session)从单个进程运行多个并发会话。
* **本地进程必须保持运行**：远程控制作为本地进程运行。如果你关闭终端、退出在机器上运行会话的 Desktop 应用或 VS Code，或以其他方式停止 `claude` 进程，会话会离线，直到你[恢复它](#resume-sessions-after-stopping-the-server)。如果你在远程机器的终端中运行 `claude`，请在 `tmux` 或 `screen` 中启动它，以便在断开 SSH 后会话继续运行。
* **服务器模式下的崩溃会话**：如果由 `claude remote-control` 服务的会话崩溃，从已连接设备向它发送消息。Claude Code 会再次服务它。需要 Claude Code v2.1.238 或更高版本。如果你用 `--spawn=session`、`--continue` 或 `--session-id` 启动服务器，服务器会改为退出，因此请[重新启动它](#resume-sessions-after-stopping-the-server)。
* **已连接会话上的 HTTP 403 拒绝**：一旦交互式会话已连接，当你的机器与 Anthropic 服务器之间的某处返回 HTTP 403 时（例如在 VPN 或网络变化之后可能发生），Claude Code 会继续重试最多三分钟。如果拒绝持续更久，Claude Code 会断开连接，原因会指明拒绝来自什么：网络边缘，或你自己网络上的代理、VPN 或防火墙。
* **长时间网络中断**：如果你的机器处于唤醒状态但无法访问网络，接下来怎么做取决于模式：
  * **服务器模式**：Claude Code 在大约 10 分钟后放弃，`claude remote-control` 进程退出。要重启服务器，见[停止服务器后恢复会话](#resume-sessions-after-stopping-the-server)。
  * **交互式会话**：继续在本地工作。在你的终端显示远程控制失败之前，Claude Code 会持续重试，并在网络恢复时自行重新连接。如果你的终端显示了失败，请等网络恢复，然后遵循[失败后重新连接的步骤](#session-ended-elsewhere)。
* **无法下载的附件**：如果你从手机或浏览器附加的文件无法下载到你的机器，Claude 仍会收到你的消息和已下载的文件。对于缺失的文件，Claude Code 会在消息中添加一条注释，例如 `[1 of 3 attachments did not arrive]`。
* **在场心跳失败**：如果交互式会话因 `could not reach the Remote Control server for about 30 minutes` 断开，请运行 `/remote-control` 重新连接。
* **转发的对话框过期**：Claude Code 会保持转发的权限提示和 `AskUserQuestion` 问题开放直到你回答。其他一些转发的对话框，例如安全拒绝后显示的模型选择提示，默认五分钟后关闭，Claude Code 会以该对话框的无操作默认值继续。设置 [`dialogExpiry`](https://code.claude.com/docs/en/settings-reference#dialogexpiry) 可调整或禁用该期限。需要 Claude Code v2.1.224 或更高版本。
* **未回答的 Fable 用量积分提示可能结束该轮**：[同意提示](https://code.claude.com/docs/en/model-config.md#fable-and-usage-credits)会在 [`dialogExpiry`](https://code.claude.com/docs/en/settings-reference#dialogexpiry) 期限关闭。Claude Code 随后会[结束该轮](https://code.claude.com/docs/en/errors.md#the-prompt-to-confirm-went-unanswered)，而不发送请求。
* **部分命令仅限本地**：只在终端界面中运行的命令，例如 `/plugin` 或 `/resume`，无论是否传入参数，都只能从本地 CLI 工作。从移动端或网页输入 `/claude-api` 也不可用。Claude 仍可以在那里[自行加载该技能](https://code.claude.com/docs/en/skills.md#work-on-claude-api-projects)。以下命令可从移动端和网页工作：
  * 文本输出命令：`/compact`、`/clear`、`/context`、`/usage`、`/exit`、`/usage-credits`、`/recap` 和 `/reload-plugins`。`/exit` 和 `/reload-plugins` 命令仅在会话运行于交互式终端时有效。
  * `/model`、`/effort`、`/fast`、`/color` 和 `/rename`：将值作为参数传入，例如 `/model sonnet` 或 `/effort high`。从移动端和网页，`/model` 和 `/effort` 接受参数以代替终端中的选择器或滑块。
  * `/fast on`：如果会话运行在服务器模式或 Desktop 应用中，请改用 claude.ai/code 模型菜单中的 **Fast mode** 开关。请先检查[成本](https://code.claude.com/docs/en/fast-mode.md#understand-the-cost-tradeoff)，因为该开关立即生效。该开关要求会话运行 Claude Code v2.1.340 或更高版本。
  * `/mcp`：从移动应用，返回服务器状态的文本摘要，而不是打开选择器。在网页上，单独运行 `/mcp` 会打开 [claude.ai 连接器](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai)目录，而不是返回摘要。当会话运行在交互式终端中时，`reconnect`、`enable` 和 `disable` [子命令](https://code.claude.com/docs/en/commands.md#all-commands)在两端都有效。不带服务器名称的 `/mcp reconnect` 会重试每个已失败或需要认证的服务器。要在不使用选择器的情况下授权 claude.ai 连接器，见[从你的 shell 再次授权连接器](#authorize-a-connector-again-from-your-shell)。
  * `/config`：从移动应用，传入 `key=value` 设置某个值，或不带参数运行以列出你可以设置的键。在网页上，`/config` 会打开 **Settings > Code**。
  * 如果你是没有计费访问权限的 Team 或 Enterprise 成员，从移动端或网页运行 `/usage-credits` 不会[向你的管理员发送用量积分请求](https://code.claude.com/docs/en/costs.md#add-usage-credits-to-your-subscription)。发送需要仅在交互式 CLI 中出现的确认，因此该命令会提示你在那里运行它。
  * `/autocompact`（从 v2.1.221 起）：将窗口大小作为参数传入，例如 `/autocompact 500k`。不带参数时，它会以文本打印当前窗口大小，而不是打开该命令在终端会话中显示的对话框。
  * `/advisor`（从 v2.1.260 起）：将模型作为参数传入，例如 `/advisor opus`，或传入 `off` 关闭顾问。两种形式都只应用于当前会话，并保持你保存的默认值不变。不带参数时，它以文本打印当前顾问，而不是打开选择器。
  * `/output-style`（从 v2.1.269 起）：将样式名称作为参数传入，例如 `/output-style concise`，或不带参数运行以列出样式。从移动端和网页，你只能列出并选择[内置样式](https://code.claude.com/docs/en/output-styles.md#built-in-output-styles)。要使用[自定义样式](https://code.claude.com/docs/en/output-styles.md#create-a-custom-output-style)，请在会话本身中选择它。
  * `/focus`（从 v2.1.281 起）：将 `on` 或 `off` 作为参数传入，例如 `/focus on`，或不带参数运行以切换[专注视图](https://code.claude.com/docs/en/commands.md#all-commands)。两种形式都只应用于当前会话，并保持你保存的选择不变。

## 从你的 shell 再次授权连接器

当 claude.ai 连接器在你通过远程控制驱动的会话中需要认证时，`/mcp` 面板在移动应用或网页中不可用。从运行会话的机器上的终端获取授权链接，然后在你正在使用的设备上打开该链接。你不能从移动应用或网页运行该命令。你从那里发送的以 `!` 开头的行会作为消息发给 Claude，而不会在 [shell 模式](https://code.claude.com/docs/en/interactive-mode.md#shell-mode-with-prefix)中运行。

**1. 获取授权链接**

在运行会话的机器上的终端中（例如通过 SSH），运行 `claude mcp login`，连接器名称带引号。连接器名称以 `claude.ai` 开头，例如 Slack 连接器为 `claude.ai Slack`。以下命令获取 Slack 连接器的链接：

```bash
claude mcp login "claude.ai Slack" --no-browser
```

该命令打印 claude.ai 链接并退出。在你的浏览器中打开该链接，并在 claude.ai 上完成授权。`--no-browser` 会阻止该命令在那台机器上打开浏览器，因为那台机器可能不是你在用的设备。

**2. 在会话中使用连接器**

启动新会话，或重新连接已在运行的会话中的连接器：

* **新会话**：你在授权后启动的会话会连接到该连接器，无需任何进一步步骤。
* **正在运行的会话**：在 Claude Code 提示词处，或从移动应用或网页，运行 `/mcp reconnect` 并带上相同名称且不加引号。要检查你的会话是否接受来自那里的该命令，见[限制](#limitations)中从移动端和网页可用的命令下的 `/mcp` 条目。

以下命令重新连接 Slack 连接器：

```text
/mcp reconnect claude.ai Slack
```

在终端中，Claude Code 会显示已重新连接到 `claude.ai Slack`。从移动应用或网页，回复是 `Reconnected "claude.ai Slack".`

## 故障排查

### 「远程控制已断开」或「无法连接」

在 [claude.ai/code](https://claude.ai/code) 或 Desktop 应用中，**Remote Control disconnected** 或 **Can't reach** 消息表示你的浏览器或应用与电脑上的 Claude Code 失去了联系。这两条消息都不会告诉你 Claude 或你正在关注的子代理是否仍在你的电脑上工作。在那台电脑上检查 Claude Code 处于什么状态，并执行相应的步骤重新连接：

* **交互式会话显示 `Remote Control disconnected`**：遵循[该行给出的原因对应的重新连接步骤](#session-ended-elsewhere)
* **Claude Code 正在运行且未显示失败**：一旦机器唤醒并联网，交互式会话会自行重新连接，因此你无需操作。如果你使用了 `claude remote-control`，见[限制](#limitations)下的**网络长时间中断**。
* **Claude Code 未运行**：[再次启动它并恢复会话](#resume-sessions-after-stopping-the-server)

### 「远程控制需要 claude.ai 订阅」

你没有使用 claude.ai 账号登录，或另一个凭据的优先级高于你的登录。该消息有以下几种形式：

* 未登录，来自 `/remote-control`：`Remote Control requires a claude.ai subscription.` 或 `/remote-control requires a claude.ai subscription.`
* 未登录，来自 `claude remote-control`：`You must be logged in to use Remote Control. Remote Control is only available with claude.ai subscriptions.`
* 已登录，但使用了 API 密钥或令牌：`Remote Control requires claude.ai subscription auth.`，后面跟着正在使用的凭据，例如 `ANTHROPIC_API_KEY is set, so this session is using API-key auth`。`apiKeyHelper` 设置和 `ANTHROPIC_AUTH_TOKEN` 以同样方式命名。

运行 `claude auth login` 并选择 claude.ai 选项。如果消息提到 `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN`，请在设置它的任何地方移除它：shell 环境或[设置文件](https://code.claude.com/docs/en/settings-reference.md#env)的 `env` 块。如果提到 `apiKeyHelper`，移除该设置。

### 「远程控制需要完整范围的登录令牌」

你使用来自 `claude setup-token` 或 `CLAUDE_CODE_OAUTH_TOKEN` 环境变量的长期令牌进行认证。这些令牌无法建立远程控制会话。从你的 shell 环境或[设置文件](https://code.claude.com/docs/en/settings-reference.md#env)的 `env` 块中移除 `CLAUDE_CODE_OAUTH_TOKEN`，运行 `claude auth login`，然后重启 Claude Code。

### 「无法确定你的组织以判断远程控制资格」

你缓存的账户信息已过时或不完整。运行 `claude auth login` 刷新它。

### 「此账户未启用远程控制」

Claude Code 检查了你所登录账户的远程控制可用性，检查结果为关闭。常见原因是计划变更后缓存的权益已过时。运行 `claude auth logout` 然后 `claude auth login` 刷新它们，如果版本较旧请更新 Claude Code。

运行 `claude doctor` 查看哪项单独的资格检查失败。

在 v2.1.239 之前，此消息显示为 "Remote Control is not yet enabled for your account"。

### 「无法验证远程控制资格」

Claude Code 无法访问特性标志服务来检查远程控制是否对你的账户启用，通常是因为你离线或代理阻止了请求。恢复网络访问后重试，或运行 `claude doctor` 查看详情。相关消息 "Couldn't verify your organization's Remote Control policy" 表示 Claude Code 读取该策略时遇到错误，修复方法相同。

### 「远程控制需要评估特性标志」

设置了某个[关闭特性标志评估的环境变量](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)，完整消息会指明 Claude Code 找到的变量。在 2.1.154 之前的版本中，相同配置会显示 "Remote Control is not yet enabled for your account"。该怎么做取决于消息指明的变量：

* **`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`、`CLAUDE_CODE_DISABLE_FEATURE_FLAGS` 或 `DISABLE_GROWTHBOOK`**：在设置该变量的任何地方取消设置它，包括你的 shell 环境或 [`settings.json` 文件](https://code.claude.com/docs/en/settings-reference#all-settings)的 `env` 块。
* **`DISABLE_TELEMETRY` 或 `DO_NOT_TRACK`**：在 Pro、Max、Ultra、Team 或 Enterprise 计划上，且未设置 `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` 和 `DISABLE_GROWTHBOOK` 时，远程控制在这些变量设置的情况下保持可用，除非你的组织要求[可信设备](#trusted-devices)。如果要求，请在设置该变量的任何地方取消设置它。在 v2.1.154 到 v2.1.282 上，设置任一变量都会看到此消息，因此请将 Claude Code 更新到满足[这些变量的要求](#requirements)的版本。

### 「远程控制仅在使用 api.anthropic.com 访问 Claude 时可用」

会话没有直接与 Anthropic API 通信，而远程控制需要这种连接。这发生在 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry 上。当 [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/en/env-vars) 指向 `api.anthropic.com` 以外的主机（例如 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)或代理）时也会发生，即使你使用 claude.ai 登录。完整原因列表见[错误参考](https://code.claude.com/docs/en/errors.md#remote-control-requires-the-anthropic-api)。

消息会指明是什么将会话路由到 Anthropic API 之外，例如 `CLAUDE_CODE_USE_BEDROCK` 或自定义的 `ANTHROPIC_BASE_URL`。如果你有符合条件的 claude.ai 登录，请取消设置该变量，如果是在[设置](https://code.claude.com/docs/en/settings.md)的 `env` 键中设置的则将其移除，然后重启会话。

### 「远程控制被你的组织策略禁用」

某个策略阻止了远程控制。按顺序检查这些原因：

* **错误提到 `disableRemoteControl`**：从你的设置文件中移除该键。如果它位于[托管设置](https://code.claude.com/docs/en/managed-settings.md)中，请询问管理员。更改登录方式或组织开关没有帮助。
* **你的 claude.ai 计划是 Pro、Max 或 Ultra**：Claude Code 仍处于较早登录的 Team 或 Enterprise 组织下，因此它检查该组织的远程控制策略。运行 `/status` 查看你的登录使用的是哪个计划和组织。运行 `claude auth logout` 然后 `claude auth login`，以你的当前计划重新登录。
* **消息没有说要联系组织管理员**：在应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)的情况下，远程控制默认关闭，Owner 可以在应用统一 HIPAA 配置后开启它。在 v2.1.267 之前，这种情况显示为 "Remote Control isn't available for your organization due to its compliance policy"。
  * **检查方式**：运行 `/status`，查看 `Organization configuration` 行中的 `HIPAA`
  * **开启方式**：请 Owner 按照[HIPAA 配置下的云会话和远程控制](https://code.claude.com/docs/en/hipaa-setup.md#cloud-sessions-and-remote-control-under-the-hipaa-configuration)，然后重启 Claude Code
* **远程控制对你组织中的其他人可用，但对你不可用**：如果你的 Enterprise 组织通过[自定义角色](https://support.claude.com/en/articles/13930452)管理你的访问权限，你的角色可能是原因。远程控制需要同时拥有云会话权限和 **Claude Code remote control** 权限。请 Owner 检查你的角色是否包含两者，并在 [**Organization settings > Roles**](https://claude.ai/admin-settings/roles) 补上缺少的权限。
* **Owner 在[管理设置](https://claude.ai/admin-settings/claude-code)中看到[零数据保留](https://code.claude.com/docs/en/zero-data-retention.md)横幅**：你的组织无法使用远程控制，Owner 也无法开启它。
* **其他情况，Owner 尚未为你的组织启用它**：远程控制在 Team 和 Enterprise 计划上默认关闭。Owner 可以在 [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) 打开 **Remote Control** 开关来启用它。该开关是服务器端的组织设置。

在 v2.1.281 之前，当 Claude Code 尚未在此机器上加载你组织的策略时（例如离线启动后），也会出现此消息。之后的版本会将该状态报告为 [`Couldn't verify your organization's policy for remote control`](#couldnt-verify-your-organizations-policy-for-remote-control)。

### 「远程控制已被你的组织策略关闭」

你的组织策略在会话已连接时停止允许远程控制，因此 Claude Code 断开了它。会话会发生什么取决于你启动远程控制的方式：

* **通过 `/remote-control`、`claude --remote-control` 或[自动连接](#enable-remote-control-for-all-sessions)**：会话继续在没有远程控制的情况下运行，Claude Code 会在 claude.ai 上归档它
* **通过 `claude remote-control`**：服务器停止并归档它正在服务的会话，然后退出

要再次找到这些会话之一，请在 claude.ai/code 打开你的[已归档会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#find-an-archived-session)。

远程控制不会自行重新连接。在你的组织再次允许之后，要在会话中重新开启它，请在会话中运行 `/remote-control` 或在 shell 中运行 `claude remote-control`。这两条命令都可能以 [`Remote Control is disabled by your organization's policy`](#remote-control-is-disabled-by-your-organizations-policy) 失败，直到此机器上的 Claude Code 获取到已更改的策略。打开的会话大约每小时获取一次策略。

### 「无法验证你的组织用于远程控制的策略」

Claude Code 无法获取你组织的策略，并且此机器上没有保存的副本可用，因此它会保持远程控制关闭，直到能确认你的组织允许它。这通常发生在你离线启动 Claude Code 或 VPN 连接之前，或代理干扰请求时。在网络较慢时，第一个请求仍在进行中也可能会出现。

该消息有以下几种形式：

* 来自 `/remote-control` 或 `claude remote-control`：`Couldn't verify your organization's policy for remote control.` 后面跟着下一步该怎么做
* 来自会话启动时的[自动连接](#enable-remote-control-for-all-sessions)：`couldn't verify your organization's policy — check your network connection and try again`，通知中带 `Remote Control failed` 前缀，对话中带 `Remote Control disconnected` 前缀。会话随后保持远程控制关闭。

先恢复网络连接。如果消息要求，请重启 Claude Code，然后运行 `/remote-control` 或再次运行该命令。如果消息持续出现，请运行 `claude doctor` 并读取其 `Organization policy` 行，它会说明策略为什么没有加载。

在 v2.1.281 之前，此状态改为显示 `Remote Control is disabled by your organization's policy`。

### 「获取远程凭据失败」

Claude Code 无法从 Anthropic API 获得用于建立连接的短期凭据。要查看完整错误，请从 shell 启动带调试日志的会话，然后在日志中搜索 `code-session`：

```bash
claude --remote-control --debug-file claude-debug.log
```

常见原因：

* 网络或代理问题：防火墙或代理可能阻止了出站 HTTPS 请求。远程控制需要访问 Anthropic API 的 443 端口。
* 会话创建失败：如果你还看到 `Session creation failed — see debug log`，说明失败发生在设置的更早阶段。运行相同的搜索以找到错误。

### 「找不到工作文件夹」

在运行 [`claude remote-control`](#start-a-remote-control-session) 的终端中，`Session failed: working folder not found:` 后跟带引号的路径，表示会话无法启动，因为该路径下不存在文件夹。

* **服务器仍在运行**：恢复该文件夹并再次启动会话，或停止服务器
* **服务器已退出**：从存在的文件夹再次运行 `claude remote-control`

在 v2.1.318 之前，以此方式失败的会话会显示 `Session failed: spawn error:` 和一条 `ENOENT` 消息，指明的是某个程序文件而不是缺失的文件夹。

### 「启动此远程控制程序的程序文件已不存在」

在运行 [`claude remote-control`](#start-a-remote-control-session) 的终端中，此警告表示服务器启动时所用的程序文件已丢失，新会话会运行取代它的较新版本。要也将服务器迁移到该版本，请停止服务器并再次运行 `claude remote-control`。如果 Claude Code 安装在网络存储上，请立即重启服务器并遵循[安装到网络存储](https://code.claude.com/docs/en/setup.md#install-on-network-storage)。否则，新会话无需重启即可启动。

当程序文件丢失且 Claude Code 找不到可运行的较新版本时，新会话会失败。终端会显示类似 `Session failed: program not found:` 或带 `ENOENT` 的 `Session failed: spawn error:` 的错误。停止服务器，如果 `claude` 在你的 shell 中无法运行，请[再次安装 Claude Code](https://code.claude.com/docs/en/setup.md#install-claude-code)，然后再次运行 `claude remote-control`。在 v2.1.318 之前，即使安装了较新版本，新会话也会以此方式失败。

### 「无法重新连接到你的远程控制会话」

当你用 `claude --resume` 或 `claude --continue` 恢复对话时，Claude Code 会重新连接到该对话中记录的远程控制会话。此消息表示由于可能是临时的原因（例如网络中断或服务器错误），重新连接失败，因此 Claude Code 无法确认远程会话是否仍然存在。

完整消息如下所示：

```text
Couldn't reconnect to your Remote Control session. Retry, or start a fresh session without --resume.
```

运行 `/remote-control` 重试连接，或用 `claude --remote-control` 启动新会话以创建新的远程控制会话。在此期间，你的本地会话会在没有远程控制的情况下继续运行。

如果服务器报告先前的会话已不存在，你不会看到此消息。Claude Code 会在其位置启动新会话，或显示 [`Previous session is unavailable — run /remote-control to start a new one`](#previous-session-is-unavailable)。

### 「先前的会话不可用——运行 /remote-control 启动新会话」

Claude Code 无法恢复先前的远程控制会话，于是停止而不是自行启动一个新会话。你可能会在用 `claude --resume` 或 `claude --continue` 恢复对话之后，或在 Claude Code [在断开连接后自行重新连接](https://code.claude.com/docs/en/errors.md#remote-control-couldnt-refresh-your-login)之后看到此消息。

运行 `/remote-control`，在当前登录下启动新的远程控制会话；在此期间，你的本地会话会在没有远程控制的情况下继续运行。相关消息 `Remote Control could not verify the signed-in account — run /remote-control to reconnect` 的修复方法相同。如果你在 `Previous session is unavailable` 之后运行 `/remote-control` 而没有先重启 Claude Code，Claude Code 会在新会话中遗漏该对话较早的消息。

### 「远程控制收到意外的服务器响应」

远程控制服务器接受了请求，但在创建远程会话或获取其凭据时以此版本 Claude Code 无法读取的形式回复。退出 Claude Code，运行 `claude update`，并用 `claude --continue` 恢复对话。然后运行 `/remote-control` 重新连接。

### 「现在要求可信设备——运行 /remote-control 启动新会话」

此消息表示你的远程控制会话启动时没有[可信设备](#trusted-devices)要求，而现在该要求适用于你。你的本地会话会在没有远程控制的情况下继续运行。

如果你设置了 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK`，在启动新会话之前请查看[针对这些变量的远程控制要求](#requirements)。在你终端中的 Claude Code 提示词处运行 `/remote-control` 启动新的远程控制会话。然后从你的手机或浏览器[打开新会话](#connect-from-another-device)。新会话有不同的 URL，你的手机或浏览器可能不会显示该对话较早的消息。

### 「你的组织要求远程控制使用可信设备，但这台设备尚未注册」

你的组织启用了[可信设备](#trusted-devices)，而这台机器尚未注册。在 Claude Code 中运行 `/login`。注册是登录的一部分。

### 「可信设备检查的会话已过期」

你的登录已超过 18 小时。在 Claude Code 中运行 `/login`，或在 claude.ai 或移动应用提示你时，用 Face ID、Touch ID、Windows Hello 或通行密钥确认。见[可信设备](#trusted-devices)。

## 相关资源

* [在云端使用 Claude Code](https://code.claude.com/docs/en/claude-code-on-the-web.md)：在云端而不是你的机器上运行会话，通过[云环境](https://code.claude.com/docs/en/cloud-environments.md)配置
* [跨会话消息传递](https://code.claude.com/docs/en/cross-session-messaging.md)：让 Claude 向你其他机器上的会话或你的[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)发送消息
* [通道（Channels）](https://code.claude.com/docs/en/channels.md)：将 Telegram、Discord 或 iMessage 转发到会话中，让 Claude 在你离开时响应消息
* [认证](https://code.claude.com/docs/en/authentication.md)：设置 `/login` 并管理 claude.ai 的凭据
* [CLI 参考](https://code.claude.com/docs/en/cli-reference.md)：包含 `claude remote-control` 在内的完整标志和命令列表
* [安全](https://code.claude.com/docs/en/security.md)：远程控制会话如何融入 Claude Code 安全模型
* [数据使用](https://code.claude.com/docs/en/data-usage.md)：本地、远程控制和云会话期间哪些数据流经 Anthropic API
