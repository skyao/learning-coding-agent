---
title: "命令与键盘快捷键速查表"
linkTitle: "命令与快捷键速查表"
date: 2026-12-16
originalTitle: "Commands and keyboard shortcuts cheat sheet"
sourceUrl: "https://antigravity.google/docs/cheatsheet/"
altUrls: ["https://antigravity.google/docs/cheatsheet.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：汇总 Antigravity App、Antigravity CLI 和 Web 的键盘快捷键、CLI 启动命令、提示框前缀、斜杠命令及定制扩展构件。App 快捷键按常用、搜索导航、对话、消息框与 agent 控制、选中文本、面板布局分组，`v2.29.0` 起可在 Settings > Shortcuts 中编辑；CLI 可用 `?` 查看当前快捷键，用 `/keybindings` 打开 `~/.gemini/antigravity-cli/keybindings.json`。斜杠命令分开列出 App 独有命令（如 `/automation`、`/generative_ui`、`/mcp-app-development`）、CLI 独有命令和两者共用的命令（如 `/plan`、`/swarm`、`/teamwork`、`/boost` 等），并标明各命令可用形态和付费计划限制。末尾表格列出放在 `.agents/` 或 `~/.gemini/config/` 下的 skills、rules、subagents、plugins、hooks、MCP 配置和动态工作流。

**保留理由**：把各形态的快捷键、启动命令、斜杠命令可用性以及扩展目录路径集中在一页，便于核对命令与配置位置。

---

命令与键盘快捷键速查表

适用于：Antigravity App、Antigravity CLI、Web

将本页用作 **Antigravity App** 和 **Antigravity CLI** 中键盘快捷键、CLI 启动命令、提示词前缀、[斜杠命令](#common-slash-commands)以及[定制扩展构件](#customize-and-extend)（技能、规则、子智能体、插件、钩子和 MCP）的快速参考。选择一个标签页查看各形态的快捷键。

## Antigravity App

要查看或自定义操作系统的快捷键，请打开 **Settings**（macOS 上为 Cmd + ,，Windows 和 Linux 上为 Ctrl + ,）并选择 **Shortcuts**，或在 macOS 上直接用 Cmd + Option + /（Windows 和 Linux 上为 Ctrl + Shift + /）打开 **Shortcuts**。在[命令面板](https://antigravity.google/docs/search)中，**Commands** 类别也会在每个带快捷键的命令旁显示对应快捷键。

### 必备快捷键

先从这六个日常快捷键开始：

| 操作 | macOS | Windows 和 Linux |
| --- | --- | --- |
| 搜索对话 | Cmd + K | Ctrl + K |
| 搜索文件 | Cmd + P | Ctrl + P |
| 聚焦消息框 | Cmd + L / Cmd + I | Ctrl + L / Ctrl + I |
| 打开模型选择器 | Cmd + / | Ctrl + / |
| 新建对话 | Cmd + N | Ctrl + N |
| 取消活动响应 | Ctrl + C | Ctrl + D |

### 搜索与导航

前四个快捷键会打开命令面板，并分别选中 **Conversations**、**Files**、**Commands** 或 **Projects** 类别：

| 操作 | macOS | Windows 和 Linux |
| --- | --- | --- |
| 搜索对话 | Cmd + K | Ctrl + K |
| 搜索文件 | Cmd + P | Ctrl + P |
| 搜索命令 | Cmd + Shift + P | Ctrl + Shift + P |
| 搜索项目 | Cmd + Shift + K | Ctrl + Shift + K |
| 在工作区代码中搜索 | Cmd + Shift + F | Ctrl + Shift + F |
| 在对话或文件中查找 | Cmd + F | Ctrl + F |
| 后退 | Cmd + \[ | Ctrl + \[ |
| 前进 | Cmd + \] | Ctrl + \] |
| 打开 **Settings** | Cmd + , | Ctrl + , |
| 搜索 **Settings** | Cmd + Option + , | Ctrl + Alt + , |
| 打开 **Shortcuts** | Cmd + Option + / | Ctrl + Shift + / |

在 **Settings** 内，按 Cmd + F（Windows 和 Linux 上为 Ctrl + F）会聚焦设置搜索框并选中已有的查询内容。**Automations** 没有默认快捷键，但你可以在 **Settings** > **Shortcuts** 中为其分配一个。

### 对话

使用这些快捷键来新建、切换、拆分、固定和归档对话：

| 操作 | macOS | Windows 和 Linux |
| --- | --- | --- |
| 新建对话 | Cmd + N | Ctrl + N |
| 上一个对话 | Option + ↑ | Alt + ↑ |
| 下一个对话 | Option + ↓ | Alt + ↓ |
| 跳到上一轮 | Cmd + Option + \[（或 \[） | Ctrl + Alt + \[（或 \[） |
| 跳到下一轮 | Cmd + Option + \]（或 \]） | Ctrl + Alt + \]（或 \]） |
| 向右拆分 | Cmd + D | Ctrl + D |
| 向下拆分 | Cmd + Shift + D | Ctrl + Shift + D |
| 固定或取消固定对话 | Cmd + Option + P | Alt + Shift + P |
| 归档对话 | Cmd + Option + A | Ctrl + Alt + A |

「上一个」和「下一个」遵循侧边栏中的对话顺序。当焦点不在文本输入框中时，单独的 \[ 和 \] 会在轮次之间跳转。拆分快捷键会在当前对话旁边或下方打开第二个对话。

### 消息框与智能体控制

在消息框中，输入 `@` 可[提及上下文](https://antigravity.google/docs/at-mentions)，例如文件或[规则](https://antigravity.google/docs/rules)；输入 `/` 可运行[斜杠命令](https://antigravity.google/docs/slash-commands)或[技能](https://antigravity.google/docs/skills)。

| 操作 | macOS | Windows 和 Linux |
| --- | --- | --- |
| 聚焦消息框 | Cmd + L / Cmd + I | Ctrl + L / Ctrl + I |
| 发送消息 | Enter | Enter |
| 换行 | Shift + Enter | Shift + Enter |
| 取消活动响应 | Ctrl + C | Ctrl + D |
| 接受等待中的智能体步骤 | Option + Enter | Alt + Enter |
| 拒绝等待中的智能体步骤 | Option + Shift + Backspace | Alt + Shift + Backspace |
| 打开模型选择器 | Cmd + / | Ctrl + / |
| 打开项目选择器 | Cmd + ; | Ctrl + ; |
| 打开环境选择器 | Cmd + . | Ctrl + . |
| 开始或停止语音输入 | Ctrl + M | Ctrl + M |
| 将语音麦克风静音或取消静音 | Option + M | Alt + M |
| 将语音扬声器静音或取消静音 | Option + Shift + M | Alt + Shift + M |

你也可以在空消息框中点击 **Cancel**（红色方块）来在智能体工作时停止它，或运行 [`/btw`](https://antigravity.google/docs/commands/btw) 提出只读的旁支问题，而不中断当前轮次。当你在智能体响应、产物、文件或差异中有选中文本时，Cmd + L（Ctrl + L）会引用该选区，而不仅仅聚焦输入框。在某些套餐上，语音输入仅在你按住 Ctrl + M 时录音。

### 选中文本

使用这些快捷键来引用、评论或针对选中的文本提出旁支问题：

| 操作 | macOS | Windows 和 Linux |
| --- | --- | --- |
| 引用选中文本 | Cmd + L / Cmd + I | Ctrl + L / Ctrl + I |
| 评论选中文本 | c / Cmd + Option + M | c / Ctrl + Alt + M |
| 针对选区提出旁支问题 | Cmd + E | Ctrl + E |

要引用文本，请在智能体响应、产物、文件或差异中选中它，然后按对应快捷键。要发表评论，请在产物、文件或差异中选中文本，然后按 c 或选择选区旁的 **Comment**。

### 面板与布局

使用这些快捷键控制侧边栏、[侧面板](https://antigravity.google/docs/side-panel)、终端和缩放级别：

| 操作 | macOS | Windows 和 Linux |
| --- | --- | --- |
| 显示或隐藏侧边栏 | Cmd + B | Ctrl + B |
| 显示或隐藏侧面板 | Cmd + Shift + B | Ctrl + Shift + B |
| 最大化或还原侧面板 | Cmd + Shift + M | Ctrl + Shift + M |
| 新建侧面板标签页 | Cmd + T | Ctrl + T |
| 重新打开上次关闭的标签页 | Cmd + Shift + T | Ctrl + Shift + T |
| 下一个侧面板标签页 | Ctrl + Tab | Ctrl + Tab |
| 上一个侧面板标签页 | Ctrl + Shift + Tab | Ctrl + Shift + Tab |
| 关闭当前侧面板标签页 | Cmd + W | Ctrl + W |
| 显示或隐藏终端 | Cmd + J / Ctrl + \` | Ctrl + J / Ctrl + \` |
| 显示或隐藏 **Overview** | Cmd + Option + O | Ctrl + Alt + O |
| 放大 | Cmd + \= | Ctrl + \= |
| 缩小 | Cmd + \- | Ctrl + \- |
| 重置缩放 | Cmd + 0 | Ctrl + 0 |

终端会作为侧面板中的一个标签页打开。**Overview** 是对话右上角的面板，其中链接到[**Review**](https://antigravity.google/docs/review-changes)、**Files** 和 **Terminal** 等视图。

如果侧面板已关闭，Cmd + W（Ctrl + W）会转而关闭当前聚焦的拆分窗格，或在视图未拆分时离开该对话（译注：原文为 "or leaves the conversation if the view isn't split"）。

提示

**在 Web 上使用 Antigravity**：作为独立桌面 PWA 安装时会使用上述相同的快捷键。在普通浏览器标签页中，浏览器保留的按键会切换为以下替代键：

| 操作 | macOS（浏览器标签页） | Windows 和 Linux（浏览器标签页） |
| --- | --- | --- |
| 聚焦、引用或提及 | Cmd + I | Ctrl + I |
| 新建对话 | Cmd + Shift + O / L | Ctrl + Shift + O / L |
| 显示或隐藏侧面板 | Cmd + Option + B | Ctrl + Alt + B |
| 下一个或上一个侧面板标签页 | Cmd + Shift + . / , | Ctrl + Shift + . / , |

浏览器标签页管理（新建、重新打开或关闭标签页）、最大化侧面板、前进/后退导航以及缩放仍由你的浏览器处理。

### Antigravity App 斜杠命令

以下斜杠命令在 **Antigravity App** 中可用（CLI 中不可用），由共享的命令注册表生成。与 Antigravity CLI 共用的命令请参阅[通用斜杠命令](#common-slash-commands)。

| 命令 | 作用 | 可用形态 |
| :-- | :-- | :-- |
| [`/automation`](https://antigravity.google/docs/commands/automation) | 设置按计划运行的周期性后台任务，可在 Automations 标签页中管理。 | App、Web |
| [`/generative_ui`](https://antigravity.google/docs/commands/generative-ui) | 在侧面板中或对话内联位置构建交互式小组件，例如图表、图形或讲解器。 | App |
| [`/mcp-app-development`](https://antigravity.google/docs/commands/mcp-app-development) | 加载 MCP Apps 开发指南，使智能体能够构建、设置主题、打包或调试交互式 MCP App 插件。 | App |

### 自定义 Antigravity App 快捷键

在 Antigravity App `v2.29.0` 及更高版本中，你可以直接在 **Settings** > **Shortcuts** 中编辑快捷键。该列表将快捷键分为 **Recommended**、**Navigation**、**Conversation** 和 **Layout Controls**。选择任意命令即可录制新的按键组合、添加或删除绑定，或将快捷键重置为默认值。如果某个组合与其他命令冲突，录制器会在保存前高亮显示该冲突。

![Linux 上 Antigravity App 设置中的 Shortcuts 页面，显示 Recommended 快捷键 Open Conversation Picker (Ctrl+K)、Open File Search (Ctrl+P)、Focus Input (Ctrl+L) 和 New Conversation (Ctrl+N)，随后是 Navigation 部分的开始](images/img-01-43649e.png)

## Antigravity CLI

要查看当前生效的快捷键列表，请在空输入框中按 ?。**Keyboard Shortcuts** 列表会反映当前绑定的按键，包括你更改过的按键，但方向键等基本导航键除外。按 ↑ 和 ↓ 滚动列表，按 Esc 关闭。

CLI 快捷键在 macOS、Windows 和 Linux 上使用相同的 Ctrl 绑定（macOS 终端将 Cmd 保留给终端操作，不过 Cmd + V 也会与 Ctrl + V 一样粘贴剪贴板图片）。在 macOS 上，Alt 快捷键使用 Option 键，并且无需在终端中启用 **Use Option as Meta key** 即可直接使用（设置 `AGY_CLI_MAC_OPTION_AS_ALT=0` 可恢复 macOS 默认的 Option 符号）。

### 启动命令与参数

从 shell 运行 `agy` 以启动交互式会话、继续工作，或以非交互方式运行一次性提示词：

| 命令 | 作用 |
| --- | --- |
| `agy` | 在当前目录中启动交互式 CLI 会话。 |
| `agy -i "fix the failing test"` | 交互式运行初始提示词并保持会话打开。 |
| `agy -p "summarize git diff"` | 在[无头模式](https://antigravity.google/docs/cli/headless)下运行单条提示词并打印响应（`--output-format json` 输出 JSON）。 |
| `agy -c` | 继续最近的对话（`--continue`）。 |
| `agy --conversation <id>` | 按 ID 恢复指定的已保存对话。 |
| `agy --mode plan` | 以指定的[执行模式](https://antigravity.google/docs/cli/modes)启动（`accept-edits`、`auto` 或 `plan`）。 |
| `agy --model <name> --effort high` | 在启动时选择[模型](https://antigravity.google/docs/models)（`agy models`）和[推理投入级别](https://antigravity.google/docs/cli/commands/effort)。 |
| `agy --sandbox` | 为会话启用操作系统终端沙箱。 |
| `agy mcp` / `agy plugin` / `agy update` | 管理 [MCP 服务器](https://antigravity.google/docs/mcp?tab=cli)、管理[插件](https://antigravity.google/docs/plugins?tab=cli)或更新 CLI。 |

完整的启动参数和子命令列表请参阅 [CLI 命令](https://antigravity.google/docs/cli/reference#command-line-flags)。

### 输入框前缀

在输入框中输入以下字符：

| 类型 | 结果 |
| --- | --- |
| `/` | 打开[斜杠命令](https://antigravity.google/docs/slash-commands)和[技能](https://antigravity.google/docs/skills)列表。 |
| `@` | 在提示词开头建议要[提及](https://antigravity.google/docs/at-mentions)的文件和目录、[规则](https://antigravity.google/docs/rules)以及[子智能体](https://antigravity.google/docs/subagents)。 |
| `!` | 在空输入框中开启 bash 模式。 |
| `?` | 在空输入框中打开 **Keyboard Shortcuts** 列表。 |
| `\` 然后 Enter | 插入新行。 |

在 bash 模式中，CLI 会将你输入的内容作为 shell 命令运行，并在对话中显示输出。按 Esc 退出 bash 模式。如果你的终端不发送 Shift + Enter，请使用 `\` 然后 Enter。

### 智能体工作期间

使用这些回合内控制键，且不会丢失当前位置：

| 按键 | 操作 |
| --- | --- |
| Esc | 中断智能体，或关闭已打开的面板。 |
| Alt + M | 使用相反的 **Queued Messages** 设置发送。 |
| Ctrl + B 两次 | 将正在运行的 shell 命令移到后台。 |
| Alt + J | 跳到等待批准的子智能体。 |
| Ctrl + K | 批准等待中的子智能体的请求。 |
| [`/btw`](https://antigravity.google/docs/commands/btw) | 提出只读的旁支问题，不中断当前轮次，也不加入历史。 |

使用 Alt + M 时，如果 **Queued Messages** 设置为立即发送消息，则智能体工作期间发送的消息会进入队列；如果该设置为排队，则立即发送。

### 编写提示词

在编写提示词时使用这些按键：

| 按键 | 操作 |
| --- | --- |
| Enter | 发送提示词。 |
| Shift + Enter / Ctrl + J | 插入新行（也可使用 Alt + Enter）。 |
| ↑ / ↓ | 浏览提示词历史。 |
| Ctrl + A / Ctrl + E | 将光标移到行首或行尾。 |
| Esc 两次 | 清除非空提示词。在空的空闲提示词上，打开转录模式（全屏）或仅聊天回退选择器（内联模式，`v1.5.19+`）。 |
| Ctrl + G | 在外部编辑器（`$EDITOR`）中编辑提示词。 |
| Ctrl + V / Alt + V | 从剪贴板粘贴图片或视频。 |
| Ctrl + \_ / Ctrl + Shift + \- | 撤销上次编辑。 |
| Ctrl + Shift + Z | 重做上次撤销的编辑。 |
| Ctrl + Y | 拉取（从清除环粘贴）。 |

### 智能体与会话控制

使用这些按键控制模式、视图、语音模式、swarm 和 CLI 会话：

| 按键 | 操作 |
| --- | --- |
| Esc 两次 | 在空的空闲提示词上，打开转录模式（全屏）或仅聊天回退选择器（内联模式，`v1.5.19+`；工作区文件保持不变）。 |
| Ctrl + C | 中断智能体。空闲时按两次退出。 |
| Ctrl + D | 在空输入框中退出 CLI。在非空文本上则向前删除。 |
| Shift + Tab | 循环切换[执行模式](https://antigravity.google/docs/cli/modes)。 |
| Ctrl + O | 展开或折叠智能体步骤的详情。 |
| Ctrl + R | 打开或关闭产物审阅。 |
| Alt + S | 全屏打开[实时 swarm 看板](https://antigravity.google/docs/swarm#live-board)。 |
| Alt + X | 关闭已完成 swarm 的[状态行](https://antigravity.google/docs/swarm#live-status-line)。 |
| F5 | 开始或停止[语音听写](https://antigravity.google/docs/cli/commands/voice)。 |
| F6 / Shift + F6 | 开始实时语音通话或静音（Shift + F6 仅切换静音）。 |
| F7 | 结束实时语音通话。 |
| Ctrl + L | 清屏并刷新。 |
| Ctrl + Z | 在 macOS 和 Linux 上挂起 CLI。在 shell 中运行 `fg` 返回。 |

### 列表、面板与确认

在列表、面板（例如 `/resume` 和 **Keyboard Shortcuts** 列表）以及确认提示中使用这些按键：

| 按键 | 操作 |
| --- | --- |
| ↑ / ↓ | 向上或向下移动选择。 |
| ← / → | 切换标签页或页面。 |
| Tab | 补全高亮的建议，或切换到下一个标签页。 |
| PgUp / PgDn | 向上或向下滚动一页。 |
| Shift + ↑ / Shift + ↓ | 向上或向下滚动半页。 |
| Ctrl + Home / Ctrl + End | 跳到顶部或底部。 |
| F2 | 在 [`/resume`](https://antigravity.google/docs/cli/commands/resume) 中重命名选中的对话。 |
| F4 | 在 `/resume` 中删除选中的对话。 |
| y / n | 批准或拒绝工具、命令或产物确认提示。 |
| Shift + A | 在 Review 面板中批准所有生成的产物。 |

### Antigravity CLI 斜杠命令

以下斜杠命令在 **Antigravity CLI** 中可用（App 中不可用），由共享的命令注册表生成。**Available on** 一列注明命令是否也适用于 IDE 扩展。与 Antigravity App 共用的命令请参阅[通用斜杠命令](#common-slash-commands)。

| 命令 | 作用 | 可用形态 |
| :-- | :-- | :-- |
| [`/codesearch`](https://antigravity.google/docs/cli/commands/codesearch) | 已从 Antigravity CLI 移除；改为让智能体搜索你的工作区。 | CLI |
| [`/voice`](https://antigravity.google/docs/cli/commands/voice) | 在语音模式下与智能体大声交谈，或通过实时转录听写提示词。 | CLI |
| [`/diff`](https://antigravity.google/docs/cli/commands/diff) | 在交互式差异查看器中显示工作区更改、提交历史和智能体的各轮次。 | CLI |
| [`/context`](https://antigravity.google/docs/cli/commands/context) | 显示对话使用了模型上下文窗口的多大比例。 | CLI |
| [`/resume`](https://antigravity.google/docs/cli/commands/resume) | 查找并重新打开过去的对话。 | CLI |
| [`/agents`](https://antigravity.google/docs/cli/commands/agents) | 在自定义智能体之间切换并监控后台子智能体。 | CLI |
| [`/permissions`](https://antigravity.google/docs/cli/commands/permissions) | 在交互式面板中管理智能体的权限规则。 | CLI |
| [`/effort`](https://antigravity.google/docs/cli/commands/effort) | 设置模型花费的推理投入级别，在速度与深度之间权衡。 | CLI |
| [`/statusline`](https://antigravity.google/docs/cli/commands/statusline) | 打开或关闭状态行，或设置渲染状态行的命令。 | CLI |
| [`/title`](https://antigravity.google/docs/cli/commands/title) | 打开或关闭实时终端窗口标题。 | CLI |
| [`/usage`](https://antigravity.google/docs/cli/commands/usage) | 显示你的模型配额已使用了多少。 | CLI、IDE 扩展（JetBrains、Android Studio、Zed、Xcode） |
| [`/credits`](https://antigravity.google/docs/cli/commands/credits) | 显示你的 AI 额度余额，并提供购买更多的链接。 | CLI |
| [`/changelog`](https://antigravity.google/docs/cli/commands/changelog) | 在终端中打开 Antigravity CLI 的更新日志。 | CLI |

### 自定义 CLI 快捷键

要更改快捷键，请运行 `/keybindings` 以在编辑器中打开 `~/.gemini/antigravity-cli/keybindings.json`。文件格式和可重新映射的操作请参阅[键绑定配置](https://antigravity.google/docs/settings?tab=cli#keybindings-configuration)。完整的默认绑定和参数列表请参阅 [CLI 命令](https://antigravity.google/docs/cli/reference#default-keybindings)。

![Antigravity CLI 中的 Keyboard Shortcuts 列表，打开在输入框下方的 shortcuts 标签页，显示 alt+m（使用相反的 Queued Messages 设置发送）、ctrl+g（在 $EDITOR 中打开提示词）、ctrl+o（切换轨迹视图）和 ctrl+r（审阅产物）等按键](images/img-02-4b8bca.png)

## 通用斜杠命令

在消息框或输入框中输入 `/` 以筛选可用的[斜杠命令](https://antigravity.google/docs/slash-commands)和[技能](https://antigravity.google/docs/skills)。以下所有命令均可在 **Antigravity App** 和 **Antigravity CLI** 中使用，直接取自共享的命令注册表。特定形态独有的命令请切换上方标签页。

| 命令 | 作用 | 可用形态 |
| :-- | :-- | :-- |
| [`/plan`](https://antigravity.google/docs/plan) | 在任何编辑前探索代码库、澄清需求并起草可审阅的实施计划。 | App、CLI、IDE 扩展（所有编辑器） |
| [`/grill-me`](https://antigravity.google/docs/commands/grill-me) | 在智能体开始工作前，逐个向你提问，并为每个问题附带推荐答案。 | App、CLI、IDE 扩展 |
| [`/goal`](https://antigravity.google/docs/commands/goal) | 持续工作，不中途暂停请求确认，直到目标被验证为已完成。 | App、CLI、IDE 扩展 |
| [`/boost`](https://antigravity.google/docs/boost) | 对疑难缺陷、竞态条件和算法运行多智能体深度推理。仅限付费套餐。 | App、CLI、IDE 扩展 |
| [`/swarm`](https://antigravity.google/docs/swarm) | 将任务拆分给具名智能体和一个验证者，它们在共享消息板上协作。所有套餐。 | App、CLI、Web |
| [`/teamwork`](https://antigravity.google/docs/teamwork) | 启动一个智能体团队，用于多日项目、迁移和研究。仅限付费套餐。 | App、CLI、IDE 扩展 |
| [`/run-workflow`](https://antigravity.google/docs/dynamic-workflows) | 编写并运行一个脚本，以并行和串行阶段编排多个智能体。所有套餐。 | App、CLI |
| [`/browser`](https://antigravity.google/docs/commands/browser) | 将 UI 测试、截图和网页检查交给浏览器子智能体，在 App 的内置浏览器或 Chrome 中运行。 | App、CLI、IDE 扩展 |
| [`/schedule`](https://antigravity.google/docs/commands/schedule) | 稍后在同一对话中唤醒智能体，可执行一次或按周期计划执行。 | App、CLI、IDE 扩展 |
| [`/btw`](https://antigravity.google/docs/commands/btw) | 在对话的只读分叉中回答旁支问题，不中断智能体，也不加入其历史。 | App、CLI、IDE 扩展 |
| [`/antigravity-guide`](https://antigravity.google/docs/commands/antigravity-guide) | 根据官方文档回答关于使用和配置 Antigravity 的问题。 | App、CLI |
| [`/compact`](https://antigravity.google/docs/commands/compact) | 将截至目前对话总结为一个检查点，以释放模型上下文窗口的空间。 | App、CLI |
| [`/learn`](https://antigravity.google/docs/commands/learn) | 通过你批准的提案，将会话中的纠正转化为规则或技能。 | App、CLI、IDE 扩展 |
| [`/agy-customizations`](https://antigravity.google/docs/commands/agy-customizations) | 加载定制参考文档，使智能体能够创建、修复或解释规则、技能、插件、钩子和 MCP 服务器。 | App、CLI、IDE 扩展 |
| [`/plugin`](https://antigravity.google/docs/plugins) | 管理你的插件并浏览 Marketplace。 | App、CLI、IDE 扩展 |

按任务分组并带示例提示词、覆盖各形态的说明请参阅[斜杠命令概览](https://antigravity.google/docs/slash-commands)和 [CLI 命令](https://antigravity.google/docs/cli/reference)。对于 **IDE 扩展**，上方的 **Available on** 列显示你的编辑器支持哪些斜杠命令；键盘快捷键遵循各宿主编辑器的键位映射（参见 [IDE 扩展](https://antigravity.google/docs/ide/extensions)）。

## 定制与扩展

使用这些构件将 Antigravity 调整为适合你的代码库和工作流。以下路径位于 `.agents/`（工作区）或 `~/.gemini/config/`（个人默认配置）内。运行 [`/agy-customizations`](https://antigravity.google/docs/commands/agy-customizations) 或查看[定制发现](https://antigravity.google/docs/customization-discovery)以了解完整的加载优先级。

| 功能 | 路径（`.agents/` 或 `~/.gemini/config/`） | 使用或配置方式 | 作用 |
| --- | --- | --- | --- |
| [技能](https://antigravity.google/docs/skills) | `skills/<name>/SKILL.md` | 输入 `/` 或让智能体自动加载 | 可复用的任务指令、脚本和参考资料，按需加载。 |
| [规则](https://antigravity.google/docs/rules) | `rules/*.md`、`AGENTS.md`、`GEMINI.md` | 始终开启、按文件限定范围，或通过 `@` 提及 | 持久的编码约定、样式指南和仓库约束。 |
| [子智能体](https://antigravity.google/docs/subagents) | `agents/<name>.md` 或 `agents/<name>/agent.md` | 用 `@` 提及，或用 [`/agents`](https://antigravity.google/docs/cli/commands/agents)（CLI）管理 | 具备各自提示词和工具的专用智能体，用于委派任务。 |
| [插件](https://antigravity.google/docs/plugins) | `plugins/<plugin-folder>/` | 用 [`/plugin`](https://antigravity.google/docs/plugins) 管理 | 可安装的技能、规则、子智能体、钩子和 MCP 服务器包。 |
| [钩子](https://antigravity.google/docs/hooks) | `hooks.json` | 编辑 hooks JSON | 在智能体生命周期事件（例如工具调用前后）触发的 shell 命令。 |
| [MCP 服务器](https://antigravity.google/docs/mcp) | `mcp_config.json` | 通过 MCP 配置连接 | 暴露给智能体的外部工具、API 和数据源。 |
| [动态工作流](https://antigravity.google/docs/dynamic-workflows) | — | 用 [`/run-workflow`](https://antigravity.google/docs/dynamic-workflows) 运行 | 以并行或分阶段流水线编排多个智能体的 Python 脚本。 |
| [`@` 提及](https://antigravity.google/docs/at-mentions) | — | 在提示词或消息框中输入 `@` | 将文件、目录、规则和其他上下文直接附加到提示词。 |

## 后续步骤

*   [快速入门](https://antigravity.google/docs/getting-started)：设置 Antigravity App 或 Antigravity CLI 并运行你的第一个任务。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：按任务和形态可用性浏览所有斜杠命令。
*   [技能](https://antigravity.google/docs/skills)和[规则](https://antigravity.google/docs/rules)：为你的团队创建可复用工作流和持久指令。
*   [CLI 命令](https://antigravity.google/docs/cli/reference)：查找所有 CLI 命令、默认键绑定和命令行参数。
*   [Settings](https://antigravity.google/docs/settings?tab=cli)：配置偏好设置，包括 `keybindings.json`。
