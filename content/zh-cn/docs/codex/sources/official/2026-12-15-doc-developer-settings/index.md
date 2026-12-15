---
title: "Codex 文档：开发者设置"
linkTitle: "开发者设置"
date: 2026-12-15
originalTitle: "Developer settings"
sourceUrl: "https://learn.chatgpt.com/docs/developer-settings"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制, 协作流程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文按 codex-surface 以 ContentModeSwitch 标签分成 web、app、cli、ide 四个区块，原文存档保留了这些标签，翻译时需按四个界面分节呈现。已翻译。

**内容摘要**：页面按 Web、桌面 app、CLI 和 IDE extension 四种界面分别说明 Codex 的开发者设置。Web 上在 ChatGPT settings 中管理产品与工作区偏好，云任务运行于受管环境且不读取本地 Codex 配置文件；app 设置涵盖项目与终端行为、Code review 的 Inline/Detached 交付、IDE extension 同步、agent 配置、Git、Integrations and MCP，以及需开启 Enable full CDP access 的 Browser developer mode。CLI 从 ~/.codex/config.toml 读取个人默认值并可在受信任项目或子文件夹用 .codex/config.toml 覆盖，页面列出 /status、/debug-config、--strict-config 等检查命令，单次运行的 --model、--profile、--config 等覆盖方式，命令行与 --config 高于项目、profile、用户、系统和内置设置的优先级，以及 /tui、/model、/permissions 等 TUI 命令。IDE extension 分为共享的 Codex settings（读取 config.toml）和 VS Code 兼容编辑器的 Editor settings（使用 chatgpt.* 键），页面给出打开设置的步骤和含默认值的编辑器设置表。

**保留理由**：官方集中说明 Codex 在 Web、桌面 app、CLI、IDE extension 各面的设置入口、配置层与覆盖优先级，并附 CLI 检查命令、TUI 命令和 IDE 编辑器设置默认值表。

---

开发者设置

<ContentModeSwitch group="codex-surface" id="web">

在 Web 上，在 ChatGPT 设置中管理产品和工作区偏好。云端任务运行在受管环境中，不会读取本地 Codex 配置文件。使用你的工作区在 ChatGPT 设置中提供的控件；工作区管理员可能会为你管理某些设置。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

通用[设置](https://learn.chatgpt.com/docs/reference/settings)页面涵盖 app 偏好设置，包括个人资料、键盘快捷键、通知、外观、个性化、记忆和已归档的聊天。

## 项目与终端行为

选择文件打开的位置、聊天中显示多少命令输出，以及终端标签页默认打开的位置。

## 代码审查

在 **Settings > Git** 下，使用 **Review delivery** 选择 **Inline**，以便在可能时于当前聊天中运行 `/review`，或选择 **Detached** 以启动单独的审查聊天。

## IDE 扩展同步

当 ChatGPT 桌面 app 和 IDE 扩展在同一项目中打开时，它们共享活动聊天和编辑器上下文。在 app 输入框中开启 **IDE context**，让 Codex 使用你编辑器中当前打开的文件。当你希望 app 的提示词排除该编辑器上下文时，将其关闭。

你可以从 IDE 扩展打开 app 聊天，并在 app 中继续 IDE 聊天。两个界面使用同一项目来确定共享哪些聊天和上下文。

## Agent 配置

app 中的 Codex Agent 继承与 IDE 扩展和 CLI 相同的配置。使用 app 内控件处理常见设置，或编辑 `config.toml` 以使用高级选项。有关详情，请参阅 [Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) 和 [Config basics](https://learn.chatgpt.com/docs/config-file/config-basic)。

## Git

使用 Git 设置统一分支命名，并选择 Codex 是否使用强制推送。你还可以设置 Codex 用来生成提交消息和拉取请求描述的提示词。

## 集成与 MCP

通过模型上下文协议（Model Context Protocol，MCP）连接外部工具。启用推荐的服务器或添加你自己的服务器。如果服务器需要 OAuth，app 会启动身份验证流程。这些设置也适用于 Codex CLI 和 IDE 扩展，因为 MCP 配置位于 `config.toml`。有关详情，请参阅[模型上下文协议](https://learn.chatgpt.com/docs/extend/mcp)。

## 浏览器开发者模式

在 **Developer mode** 下，开启 **Enable full CDP access**，让 ChatGPT 使用 Chrome 开发者工具协议（Chrome DevTools Protocol）进行性能分析和更深入的浏览器调试。如果你的组织已禁用完整 CDP 访问，你无法在本地启用它。有关设置、风险、审批和管理员要求，请参阅[开发者模式](https://learn.chatgpt.com/docs/browser?surface=app#app-developer-mode)。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

Codex CLI 从 `~/.codex/config.toml` 读取你的个人默认值。当你需要项目特定的覆盖配置时，在受信任的项目或子文件夹中添加 `.codex/config.toml` 文件。CLI 和 IDE 扩展共享这些配置层。

## 检查你的设置

使用以下命令了解当前会话的有效设置：

- 运行 `/status` 查看活动模型、审批策略、可写根目录和 token 用量。
- 运行 `/debug-config` 按优先级顺序查看配置层，以及受管策略要求的来源。
- 以 `--strict-config` 启动 Codex，将未识别的 `config.toml` 键视为错误而不是忽略它们。

有关完整的交互式命令参考，请参阅[开发者命令](https://learn.chatgpt.com/docs/developer-commands?surface=cli)。

## 更改单次运行的设置

当存在专用标志时，请使用专用标志。常见示例包括 `--model`、`--sandbox`、`--ask-for-approval`、`--profile` 和 `--search`。使用 `-c` 或 `--config` 为单次运行覆盖任何受支持的配置键。

下面的模型覆盖需要 GPT-6.2 Sol 访问权限。如果你的账户或工作区无法使用它，请省略 `--model` 或选择 `/model` 列出的模型。请参阅[按套餐划分的模型可用性](https://learn.chatgpt.com/docs/pricing#feature-availability)。

```bash
codex --model gpt-6.2-sol
codex --profile deep-review
codex --config model_reasoning_effort='"medium"'
```

命令行标志和 `--config` 值的优先级最高。完整的标志列表请参阅[开发者命令](https://learn.chatgpt.com/docs/developer-commands?surface=cli)。

## 配置层

CLI 在项目、profile、用户、系统和内置设置之前应用命令行标志和 `--config` 覆盖。利用这种优先级，将共享默认值保存在配置文件中，将一次性更改放在命令行上。

有关完整顺序和常见选项，请参阅[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)。

## 在 TUI 中更改设置

交互式终端 UI 为常见的会话和显示设置提供选择器：

| 目标                      | 命令                                      | 相关配置                          |
| ------------------------- | -------------------------------------------- | ---------------------------------------------- |
| 选择终端模式    | `/tui`                                       | `tui.fullscreen_transcript`（需重启） |
| 选择模型            | `/model`                                     | `model`, `model_reasoning_effort`              |
| 更改权限        | `/permissions`                               | 审批和沙箱设置                  |
| 配置可选工具  | `/experimental`, `/memories`                 | 功能特定的 `config.toml` 键            |
| 自定义终端 UI | `/keymap`, `/statusline`, `/title`, `/theme` | `[tui]` 下的键                             |
| 设置编辑默认值      | `/vim`, `/raw`                               | `tui.vim_mode_default`, `tui.raw_output_mode`  |

在全屏对话记录中，打开 `/config`，选择 **Sessions**，然后开启 **Collapse turn details**，将已完成的活动折叠到每条提示词下。最终答案保持可见，对话记录搜索会包含已折叠的输出。该设置默认关闭。

有些命令仅适用于当前会话，而有些选择器会提供保存选择。如果你希望为未来会话设置默认值，请设置相关的配置键。关于终端主题、编辑器、补全和快捷键工作流，请参阅 [CLI 自定义](https://learn.chatgpt.com/docs/cli-customization)。

## 设置参考

- [高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced)涵盖 profile、一次性覆盖和其他高级工作流。
- [配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)列出可用的键和值。
- [示例配置](https://learn.chatgpt.com/docs/config-file/config-sample)提供完整的示例文件。
- [环境变量](https://learn.chatgpt.com/docs/config-file/environment-variables)记录 CLI 和安装程序使用的变量。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

Codex IDE 扩展有两个设置层：

- **Codex 设置**控制与 Codex CLI 共享的 agent 行为，包括模型、推理强度、权限、沙箱、MCP 服务器和个性化。Codex 从 `config.toml` 读取这些设置。
- **编辑器设置**控制扩展在 VS Code 及兼容编辑器中的行为。这些设置在编辑器的设置系统中使用 `chatgpt.*` 键。

## 打开 Codex 设置

在 Codex 侧边栏中选择齿轮图标，然后选择 **Codex Settings**。使用设置面板进行常见 agent 控制，或选择 **Open config.toml** 直接编辑活动配置层。

有关配置层顺序和常见键，请参阅[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)。有关每个受支持的 `config.toml` 键，请参阅[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

## 更改编辑器设置

要更改设置，请按以下步骤操作：

1. 打开编辑器设置。
2. 搜索 `@ext:openai.chatgpt`、`Codex` 或设置名称。
3. 更新值。

该扩展还为 Codex 聊天界面遵循 VS Code 内置的聊天字体设置。

## 编辑器设置参考

| 设置                                      | 默认值        | 描述                                                                                                                                                                                                                                                                                |
| -------------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `chatgpt.commentCodeLensEnabled`             | `true`         | 在 `TODO` 注释上方显示代码透镜（CodeLens），以便 Codex 处理它们。                                                                                                                                                                                                                             |
| `chatgpt.openOnStartup`                      | `false`        | 当扩展完成启动时，将焦点移到 Codex 侧边栏。                                                                                                                                                                                                                              |
| `chatgpt.followUpQueueMode`                  | `queue`        | 选择在运行期间发送的消息是等待下一次运行（`queue`）还是引导当前运行（`steer`）。该扩展将旧版 `interrupt` 值视为 `steer`。按 <kbd>Cmd</kbd>/<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd> 可为单条消息反转该行为。 |
| `chatgpt.composerEnterBehavior`              | `enter`        | 选择 <kbd>Enter</kbd> 是否始终发送（`enter`），<kbd>Cmd</kbd>/<kbd>Ctrl</kbd>+<kbd>Enter</kbd> 是否发送多行提示词（`cmdIfMultiline`），或是否始终需要修饰键（`cmdAlways`）。                                                                                      |
| `chatgpt.reviewDelivery`                     | `inline`       | 在可能时于当前聊天中运行 `/review`（`inline`），或启动单独的审查聊天（`detached`）。                                                                                                                                                                                   |
| `chatgpt.localeOverride`                     | Auto           | 设置 Codex UI 的首选语言。留空以自动检测。                                                                                                                                                                                                       |
| `chatgpt.runCodexInWindowsSubsystemForLinux` | `false`        | 仅 Windows：当 Windows Subsystem for Linux（WSL）可用时在 WSL 中运行 Codex。当你的仓库和工具位于 WSL2 中，或你需要 Linux 原生工具时使用此项。更改此设置会重新加载 VS Code。                                                                                               |
| `chatgpt.cliExecutable`                      | Unset          | 仅开发：设置 Codex CLI 可执行文件的路径。除非你在开发 Codex CLI，否则不需要此设置；手动覆盖捆绑的可执行文件可能会使扩展的某些部分无法工作。                                                                |
| `chat.fontSize`                              | 编辑器默认值 | 控制 Codex 侧边栏中的聊天文本，包括聊天内容和输入框。                                                                                                                                                                                                           |
| `chat.editor.fontSize`                       | 编辑器默认值 | 控制 Codex 聊天中代码渲染的内容，包括代码片段和差异。                                                                                                                                                                                                           |

上述 `chatgpt.*` 键属于 IDE 扩展，不应放入 `config.toml`。关于共享的 agent 设置，请使用[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)、[高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced)和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

</ContentModeSwitch>
