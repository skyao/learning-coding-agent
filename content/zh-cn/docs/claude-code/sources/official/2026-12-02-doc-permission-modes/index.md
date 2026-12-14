---
title: "选择权限模式"
linkTitle: "权限模式"
date: 2026-12-02
originalTitle: "Choose a permission mode"
sourceUrl: "https://code.claude.com/docs/en/permission-modes"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [安全, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：权限模式决定 Claude 在会话中无需询问即可执行哪些操作，共六种：default（Manual）、acceptEdits、plan、auto、dontAsk 和 bypassPermissions。自 Claude Code v2.1.283 起，auto 是交互式终端和 VS Code 会话的内置起始模式；auto 模式由独立的分类器模型在动作执行前审查，默认分类器请求发往 Claude Sonnet 5，在支持的场景下也可由服务端代为审查。分类器连续拦截 3 次或累计拦截 20 次时，auto 模式暂停并恢复提示，这两个阈值不可配置。显式 ask 规则、`AskUserQuestion`、关键路径的 `rm` 删除等动作在任何模式（包括 bypassPermissions）下都不会被自动批准，各模式对 `.git`、`.claude` 等受保护路径的写入各有规则。

**保留理由**：完整列出各权限模式的批准范围、auto 模式分类器的决策顺序、回退阈值和受保护路径规则，是研究权限与审批机制的主要资料。

---

选择权限模式

> 控制 Claude 在动手前是否询问你。在 CLI 中按 Shift+Tab 切换权限模式，在 VS Code 中用模式指示器切换，在 Desktop 中用模式选择器切换。

权限模式（permission mode）决定 Claude 在一个会话中可以不先询问你就执行哪些操作。在手动模式（Manual）下，Claude Code 在大多数编辑文件、运行 shell 命令或访问网络的操作前会停下来询问你。在 [auto 模式](#eliminate-prompts-with-auto-mode)下，由第二个模型，即分类器（classifier），代替你审查这些操作；[分类器如何评估操作](#how-the-classifier-evaluates-actions)列出了它审查哪些操作、哪些操作跳过它。

在 Claude Code v2.1.283 或更高版本中，auto 模式是交互式终端和 VS Code 会话的内置起始权限模式。在更早的版本中，它只在 Pro、Max、Ultra 和 Team 套餐上是内置起始权限模式。[会话以哪种模式启动](#which-mode-a-session-starts-in)介绍了会改变起始权限模式的各个界面和设置。你也可以随时更改正在运行会话的权限模式。

## 可用模式

每种模式都在便利与监督之间做不同的权衡。下表列出在你自己的电脑上，各模式下 Claude 无需权限提示即可执行的操作。Manual 模式以其配置值 `default` 出现。云会话见[切换权限模式](#switch-permission-modes)。

| 模式 | 无需询问即可运行的内容 | 适用场景 |
| :- | :- | :- |
| `default` | 在工作目录内读取文件，以及其他[无需批准的操作](https://code.claude.com/docs/en/tools-reference.md)，例如启动子代理 | 敏感工作、不熟悉的代码 |
| [`acceptEdits`](#auto-approve-file-edits-with-acceptedits-mode) | 读取、编辑文件，以及常见的文件系统命令（`mkdir`、`touch`、`mv`、`cp` 等） | 迭代你正在审查的代码 |
| [`plan`](#analyze-before-you-edit-with-plan-mode) | 读取，以及 [auto 模式](#eliminate-prompts-with-auto-mode)可用时经分类器批准的命令 | 在改动代码库之前先探索 |
| [`auto`](#eliminate-prompts-with-auto-mode) | 一切操作，但带后台安全检查 | 长任务、减少提示疲劳 |
| [`dontAsk`](#allow-only-pre-approved-tools-with-dontask-mode) | 在工作目录内读取文件，以及预先批准过的工具；任何本会提示的操作都被拒绝，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 仍可批准其中部分调用 | 锁定收紧的 CI 和脚本 |
| [`bypassPermissions`](#skip-all-checks-with-bypasspermissions-mode) | 一切操作 | 仅限隔离的容器和 VM |

在需要输入该值的地方，CLI 都接受 `manual` 作为 `default` 的别名，例如 `claude --permission-mode manual` 或 `"defaultMode": "manual"`。

每种模式对[受保护路径](#protected-paths)的写入都有自己的规则。

模式设定基线。在其上叠加[权限规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)，可以预先批准或阻止特定工具。deny（拒绝）规则在所有模式下都生效，包括 `bypassPermissions`。只要 Claude 还能调用至少一个其他工具，deny 和 ask 规则就不适用于 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior)。allow（允许）规则在 `bypassPermissions` 下无效。

### 任何模式都不会自动批准的操作

Claude Code 在任何模式下都不会自动批准以下操作，包括 `bypassPermissions`；不过你可以在 `bypassPermissions` 模式下[关闭危险 `rm` 命令的提示](#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode)。每个条目都链接到说明各模式下转而发生什么的章节：

* 被显式 [ask 规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)匹配的工具
* 你的组织[设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools) 的连接器工具，限于该设置能到达 Claude Code 的会话
* 需要用户交互的工具：内置的 `AskUserQuestion` 工具和标记为 [`requiresUserInteraction`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具
* 被识别出的 `rm` 和 `rmdir` [关键路径删除](#critical-paths)，没有任何 allow 规则或 `PreToolUse` 钩子的 `"allow"` 能批准它们；以及被标记 [`Dangerous rm operation not ruled out`](#dangerous-rm-operation-not-ruled-out) 的 Bash 命令
* [跨会话消息传递的防护措施](#skip-all-checks-with-bypasspermissions-mode)
* 在 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) 开启时读取工作目录之外的内容：被识别出的文件读取 Bash 命令即使在 auto 模式和 `bypassPermissions` 模式下也会提示，任何需要在沙箱之外运行并获得批准的[非沙箱重试](https://code.claude.com/docs/en/sandboxing.md#the-unsandboxed-retry-escape-hatch)同样会提示。需要 Claude Code v2.1.257 或更高版本。

  一条 shell 解析器无法追踪的命令，例如多次切换目录或运行子 shell 的命令，即使没有指向任何外部路径，也会同样提示。当命令在[沙箱](https://code.claude.com/docs/en/sandboxing.md)中运行且沙箱强制执行该阻止时，此提示不适用。
* 在 [`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockwritesoutsideworkingdirectories) 开启时向工作目录之外写入：Claude Code 会拒绝那里的 `Write`、`Edit` 和 `NotebookEdit` 调用，[它自己的一些文件](https://code.claude.com/docs/en/settings-reference.md#what-the-write-block-refuses-and-what-stays-writable)除外。该键不限制 shell 命令、MCP 工具或钩子所运行的程序，因此请用[沙箱](https://code.claude.com/docs/en/sandboxing.md)限制 shell 命令的写入位置。需要 Claude Code v2.1.314 或更高版本。

Claude Code 也不会自动批准被标记 `could not fully check your permission rules` 的 PowerShell 命令。如果你信任该命令，就批准这个提示。如果 Claude Code 拒绝了该命令，请让 Claude 换一种写法。

## 常见配置

权限模式决定 Claude 在操作前是否询问你，而 [Bash 沙箱](https://code.claude.com/docs/en/sandboxing.md)和外层的[隔离边界](https://code.claude.com/docs/en/sandbox-environments.md)决定操作一旦运行能触及什么。下表把目标与实现它的标志或设置、以及所需的隔离搭配起来，作为起点。[可用模式](#available-modes)列出了各模式下无需提示即可运行的内容。

| 你的目标 | 起步方式 | 所需隔离 | 说明 |
| :- | :- | :- | :- |
| 自己回答权限提示 | Manual 模式：`claude --permission-mode default` | 无 | 敏感工作、不熟悉的代码 |
| 在本地少受提示地迭代，且不使用分类器 | Manual 模式加上 [auto-allow 模式](https://code.claude.com/docs/en/sandboxing.md#sandbox-modes)的 Bash 沙箱：`claude --permission-mode default`，然后运行 `/sandbox` 并选择 auto-allow | macOS、Linux 和 WSL2 上的内置 Bash 沙箱 | deny 规则仍然生效，指定某条命令的 ask 规则（例如 `Bash(git push *)`）仍然提示。[auto-allow 模式](https://code.claude.com/docs/en/sandboxing.md#auto-allow-mode)覆盖其他可能提示的命令。如果改为从设置文件开启沙箱，请把 [`sandbox.enabled`](https://code.claude.com/docs/en/settings-reference#sandbox-enabled) 和 [`sandbox.autoAllowBashIfSandboxed`](https://code.claude.com/docs/en/settings-reference#sandbox-autoallowbashifsandboxed) 设为 `true` |
| 在改动任何内容前先探索 | `claude --permission-mode plan` | 无 | Claude Code 会阻止编辑，直到你[批准一份方案](#review-and-approve-a-plan) |
| 在 auto 模式下放手工作 | `claude --permission-mode auto`，即 v2.1.283 或更高版本中的[内置起始权限模式](#which-mode-a-session-starts-in) | 无；沙箱或容器可增加纵深防御 | 需要[受支持的模型](#eliminate-prompts-with-auto-mode)，且你的组织可以[关闭 auto 模式](#eliminate-prompts-with-auto-mode) |
| 在 CI 中以精确的 allowlist 运行 | `claude -p "run the test suite" --permission-mode dontAsk --allowedTools "Bash(npm test)" "Read"` | 除 CI runner 自身提供的之外无额外要求 | [云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)会忽略设置文件中的 `dontAsk` |
| 在容器内完全无人值守地运行 | `claude -p "<prompt>" --dangerously-skip-permissions` | 必需：容器、VM 或[沙箱运行时](https://code.claude.com/docs/en/sandbox-environments.md#sandbox-runtime)；在 Linux 和 macOS 上以[非 root 用户](#skip-all-checks-with-bypasspermissions-mode)运行 | 云会话会忽略设置文件中的该模式。在这次 `-p` 运行中，[少数仍会提示的调用](#skip-all-checks-with-bypasspermissions-mode)会被拒绝而不是询问 |

Bash 沙箱和 auto 模式相互独立并可组合使用，例外情况见[沙箱模式](https://code.claude.com/docs/en/sandboxing.md#sandbox-modes)。完整的交互关系见[沙箱与权限及权限模式的关系](https://code.claude.com/docs/en/sandboxing.md#how-sandboxing-relates-to-permissions-and-permission-modes)和[隔离与权限模式的关系](https://code.claude.com/docs/en/sandbox-environments.md#how-isolation-relates-to-permission-modes)。

## 会话以哪种模式启动

当你在终端启动新会话时，Claude Code 从下列第一条适用项中取得权限模式：

1. `--permission-mode` 标志，或 `--dangerously-skip-permissions`

2. [设置文件](https://code.claude.com/docs/en/settings.md#where-settings-live)中的 `permissions.defaultMode`

   如果你在 `.claude/settings.json` 或 `.claude/settings.local.json` 中设置 `"auto"`，该值不会生效，Claude Code 随后使用内置默认值，而不是 `~/.claude/settings.json` 中的 `defaultMode`。如果你在这两个文件中设置 `"bypassPermissions"`，它同样不会生效，会话以 Manual 模式启动。其他值从任何设置文件都生效。

3. 内置默认值

VS Code 扩展启动的对话遵循该扩展在[切换权限模式](#switch-permission-modes)中自己的列表。关于 Claude Code 启动恢复会话时使用的权限模式，见[恢复时的权限模式](https://code.claude.com/docs/en/sessions.md#permission-mode-on-resume)。

内置的 `auto` 默认值要求 macOS、Linux 和 WSL 上 Claude Code v2.1.228 或更高版本，原生 Windows 上 v2.1.233 或更高版本。在更早的版本中，内置默认值是 Manual。

内置默认值取决于你如何运行 Claude Code。第一条匹配你的会话的行生效。该表涵盖你在终端中或通过 VS Code 扩展启动的会话；关于桌面应用和 claude.ai，见[切换权限模式](#switch-permission-modes)中的 Desktop 和 Web 标签页。

| 你如何运行 Claude Code | 内置起始权限模式 |
| :- | :- |
| 任何设置文件把 `disableAutoMode` 设为 `"disable"` | `default` |
| `claude -p` 或 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/permissions.md#permission-modes) | `default` |
| 你的组织应用了 [HIPAA 配置](#hipaa-configuration)且会话[符合条件](https://code.claude.com/docs/en/hipaa-setup.md#check-how-developers-sign-in-and-connect) | v2.1.285 到 v2.1.325 上为 `default`。其他版本遵循下一行 |
| 在终端中或通过 [VS Code 扩展](https://code.claude.com/docs/en/vs-code.md) | Claude Code v2.1.283 或更高版本上为 `auto`；在更早的版本中，Pro、Max、Ultra 或 Team 套餐且会话[获取功能标志](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)时为 `auto`，否则为 `default` |

当标志、设置文件或内置默认值选择 `auto`，但该会话无法使用 auto 模式时，Claude Code 会以 Manual 模式启动会话。当会话不满足[可用性要求](#eliminate-prompts-with-auto-mode)（例如某个设置文件将其关闭，或模型不支持它），或 Anthropic 已在服务端临时关闭它时，auto 模式不可用。

内置默认值第一次以 auto 模式启动你的某个会话时，Claude Code 会显示一条链接到本页的提示：

* 在终端中，只显示一次，位于会话顶部
* 在 VS Code 扩展中，作为新对话屏幕上的卡片显示，直到你关掉它

如果你的 `~/.claude/settings.json` 设置了 `auto` 以外的 `defaultMode`，且没有其他设置文件设置该值，你的会话会继续以该模式启动。

在 Pro、Max、Ultra 和 Team 套餐上，以及在[不获取功能标志](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话中，Claude Code 会询问一次是否把设置改为 auto 模式。该问题显示在终端或 VS Code 扩展中；如果你拒绝，你的设置保持不变。

### `claude -p` 和 Agent SDK 运行中被拒绝的工具调用

在 Claude Code v2.1.302 或更高版本中，[未设置权限模式](#which-mode-a-session-starts-in)的 `claude -p` 和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/permissions.md#permission-modes) 运行以 Manual 模式启动。该模式在 SDK 选项和设置中显示为 `default`。需要批准的调用会被拒绝，除非你用 allow 规则、钩子、`canUseTool` 回调或 `--permission-prompt-tool` 批准它们。

要让这些调用获得批准，可添加 allow 规则或以 auto 模式启动：

* **[添加 allow 规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)**：Claude 会运行你列出的调用。向 `claude -p` 传入 [`--allowedTools "Bash(npm test)"`](https://code.claude.com/docs/en/headless#auto-approve-tools)，或设置你所用 SDK 的 [allowed-tools 选项](https://code.claude.com/docs/en/agent-sdk/permissions.md#allow-and-deny-rules)。
* **以 [auto 模式](#eliminate-prompts-with-auto-mode)启动**：由分类器模型审查调用，因此你无需事先列出任何内容。向 `claude -p` 传入 `--permission-mode auto`，或设置你所用 SDK 的[权限模式选项](https://code.claude.com/docs/en/agent-sdk/permissions.md#set-permission-mode)。

以下示例展示 CLI 和各个 SDK 的 auto 模式写法：

> [tab] CLI
>
> ```bash
> claude -p "Run the test suite and fix any failures" --permission-mode auto
> ```

> [tab] TypeScript
>
> ```typescript
> const options = {
>   permissionMode: "auto"
> };
> ```

> [tab] Python
>
> ```python
> from claude_agent_sdk import ClaudeAgentOptions
>
> options = ClaudeAgentOptions(permission_mode="auto")
> ```

在 v2.1.302 之前，如果这些运行[不获取功能标志](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)，例如在[第三方提供商](https://code.claude.com/docs/en/third-party-integrations.md)上或使用 `DISABLE_TELEMETRY` 时，它们可以以 auto 模式启动。

### 以其他权限模式启动

你可以为单个会话设置起始权限模式，也可以把它设为一台机器、一个项目或一个组织内所有会话的默认值。当多个设置文件都设置 `permissions.defaultMode` 时，由[设置优先级](https://code.claude.com/docs/en/settings.md#settings-precedence)决定，因此项目值或托管值优先于 `~/.claude/settings.json`。要更改已在运行会话的权限模式，见[切换权限模式](#switch-permission-modes)。

| 为下列范围设置起始权限模式 | 做法 |
| :- | :- |
| 你即将启动的单个会话 | 以标志传入权限模式，例如 `claude --permission-mode default` |
| 你在这台机器上启动的每个终端会话 | 在 `~/.claude/settings.json` 中设置 `permissions.defaultMode`。VS Code 扩展读取哪些内容，见[切换权限模式](#switch-permission-modes) |
| 你在一个项目中启动的每个终端会话 | 在项目的 `.claude/settings.json` 中设置 `permissions.defaultMode`。你在终端启动的会话会遵循除 `auto` 和 `bypassPermissions` 之外的所有值；VS Code 扩展启动的会话不为起始权限模式读取项目设置 |
| 你组织内的每个终端会话 | 在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中设置 `permissions.defaultMode`。人们仍可切换到 auto 模式；VS Code 扩展读取哪些内容，见[切换权限模式](#switch-permission-modes)。若要移除 auto 模式使任何人都无法选择它，改为把 `permissions.disableAutoMode` 设为 `"disable"` |

以下示例让你机器上的每个终端会话都以 Manual 模式启动，其配置值为 `default`。把它保存在 `~/.claude/settings.json` 中：

```json
{
  "permissions": {
    "defaultMode": "default"
  }
}
```

你启动的下一个会话会在状态栏显示 `⏸ manual mode on`。

### HIPAA 配置下的权限模式

如果你的组织应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)，Claude Code v2.1.326 或更高版本上的终端和 VS Code 会话[默认](#which-mode-a-session-starts-in)以 auto 模式启动。在 v2.1.285 到 v2.1.325 上，[符合条件的会话](https://code.claude.com/docs/en/hipaa-setup.md#check-how-developers-sign-in-and-connect)默认以 Manual 模式启动。

要继续以 Manual 模式启动，见[以其他权限模式启动](#start-in-a-different-mode)。要为你的组织关闭 auto 模式或 `bypassPermissions`：

* **移除 auto 模式**：在托管设置中把 [`permissions.disableAutoMode`](https://code.claude.com/docs/en/settings-reference#disableautomode) 设为 `"disable"`
* **阻止 `bypassPermissions`**：在托管设置中把 [`permissions.disableBypassPermissionsMode`](https://code.claude.com/docs/en/settings-reference#permissions-disablebypasspermissionsmode) 设为 `"disable"`

## 切换权限模式

每个界面都有自己的控件，用于在会话期间切换权限模式，也各有选择新会话起始权限模式的方式。选择你的界面查看其控件。

> [tab] CLI
>
> **在会话期间**：按 `Shift+Tab` 循环切换权限模式。从 `auto` 开始，第一次按下会切到 `default`，随后循环按 `default` → `acceptEdits` → `plan` 运行。可选模式排在 `plan` 之后。状态栏以灰色的 `⏸ manual mode on` 显示 `default` 为当前模式，或以 `⏵⏵ accept edits on`、`⏸ plan mode on`、`⏵⏵ auto mode on`、`⏵⏵ don't ask on` 或 `⏵⏵ bypass permissions on` 显示其他模式。
>
> 在这段以 auto 模式启动的会话片段中观察状态栏。每次你按 `Shift+Tab`，它就从 `auto mode on` 变为 `manual mode on`、`accept edits on`、`plan mode on`，再回到 `auto mode on`。
>
> <video autoPlay muted loop playsInline src="https://mintcdn.com/claude-code/tA-x-5L2YsYSVdee/images/permission-modes-cycle-light.mp4?fit=max&auto=format&n=tA-x-5L2YsYSVdee&q=85&s=3927dd62d59b01efd81b3578f2a6f971" aria-label="每次按下 Shift+Tab 时，Claude Code 提示符下方的状态栏都会变化：auto mode on、manual mode on、accept edits on、plan mode on，然后又是 auto mode on。"></video>
>
> 并非所有模式都在默认循环中：
>
> * `auto`：在 [auto 模式可用](#eliminate-prompts-with-auto-mode)时出现；循环到它会切换权限模式，且不需要确认提示
> * `bypassPermissions`：在你以 `--permission-mode bypassPermissions`、`--dangerously-skip-permissions`、`--allow-dangerously-skip-permissions`，或[用户、`--settings` 或托管设置](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode)中的 `permissions.defaultMode: "bypassPermissions"` 启动后出现。`--allow-` 变体会把该权限模式加入循环，但不会激活它
> * `dontAsk`：从不出现在循环中；用 `--permission-mode dontAsk` 设置它
>
> 已启用的可选模式排在 `plan` 之后，`bypassPermissions` 在最前，`auto` 在最后。如果你两者都启用，在到达 `auto` 的途中会经过 `bypassPermissions`。
>
> **从 Bash 权限提示出发**：在 Manual 和 `acceptEdits` 权限模式下，当 [auto 模式](#eliminate-prompts-with-auto-mode)可用时，Claude Code 会在 Bash 命令的权限提示中加入 **Yes, and switch to auto mode**（是，并切换到 auto 模式）。选择它会批准该命令并把会话切换到 auto 模式。[PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)的提示不提供该选项。需要 Claude Code v2.1.247 或更高版本。
>
> Claude Code 不会把该选项加入由你的 [`ask` 规则](https://code.claude.com/docs/en/permissions#manage-permissions)或[钩子](https://code.claude.com/docs/en/hooks.md#pretooluse-decision-control)强制产生的提示，因为 auto 模式仍会向你显示这些提示，切换模式并不会让它们消失。
>
> **在启动时**：以标志传入权限模式。
>
> ```bash
> claude --permission-mode plan
> ```
>
> **作为默认值**：在你想要的范围内设置 `permissions.defaultMode`，如[以其他权限模式启动](#start-in-a-different-mode)所述。
>
> 同一个 `--permission-mode` 标志也可用于 `-p` 的[非交互运行](https://code.claude.com/docs/en/headless.md)。

> [tab] VS Code
>
> **在会话期间**：点击提示框底部的模式指示器。对本页所述模式，它使用以下标签：
>
> | 界面标签 | 模式 |
> | :- | :- |
> | Manual | `default` |
> | Edit automatically | `acceptEdits` |
> | Plan | `plan` |
> | Auto | `auto` |
> | Bypass permissions | `bypassPermissions` |
>
> **作为默认值**：要固定对话启动时的权限模式，请在你的 VS Code 用户设置中把 `claudeCode.initialPermissionMode` 设为 `default`、`manual`、`acceptEdits`、`plan` 或 `bypassPermissions`。该设置不接受 `auto`；要以 Auto 启动，保持它未设置，并在模式指示器中选一次 **Auto**，如下面第 2 项所述。该扩展按下列第一条适用项启动每个新对话：
>
> 1. `claudeCode.initialPermissionMode`
> 2. 你最近从模式指示器中选择的模式，前提是它属于 Manual、Edit automatically 或 Auto。选择 Plan 或 Bypass permissions 只对那次对话生效
> 3. 来自[托管设置](https://code.claude.com/docs/en/managed-settings.md)或 `~/.claude/settings.json` 的 `permissions.defaultMode`
> 4. 针对你的套餐、提供商和组织设置的[内置默认值](#which-mode-a-session-starts-in)
>
> 该扩展从不读取项目 `.claude/settings.json` 或 `.claude/settings.local.json` 来获取起始权限模式。当设置了 `claudeCode.claudeProcessWrapper` 时，第 3 项和第 4 项不适用：除非第 1 项或第 2 项设定了权限模式，这些对话以 Manual 模式启动。
>
> 在 v2.1.283 之前，第 3 项只在 Pro、Max、Ultra 和 Team 套餐且会话[获取功能标志](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)时适用。
>
> 当 [auto 模式可用](#eliminate-prompts-with-auto-mode)时，Auto 会出现在模式指示器中。
>
> Bypass permissions 需要扩展设置中的 **Allow dangerously skip permissions** 开关。没有它，该权限模式不会出现在指示器中，且第 1 项或第 3 项给出的 `bypassPermissions` 值会让对话以 Manual 模式启动。同样，当 auto 模式不可用时，任何一项给出的 Auto 也会让对话以 Manual 模式启动。
>
> 扩展相关的细节见 [VS Code 指南](https://code.claude.com/docs/en/vs-code.md)。

> [tab] JetBrains
>
> JetBrains 插件在 IDE 终端中运行 Claude Code，因此切换权限模式的方式与 CLI 相同：按 `Shift+Tab` 循环切换，或在启动时传入 `--permission-mode`。

> [tab] Desktop
>
> **在会话期间**：在 Code 标签页中，使用提示框下方那一行里的模式选择器。并非所有模式都会出现在选择器中：
>
> * **Auto**：当 [auto 模式可用](#eliminate-prompts-with-auto-mode)时出现
> * **Bypass permissions**：在 Pro、Max 和 Ultra 套餐上需要在 Desktop 设置中打开 **Allow bypass permissions mode** 开关；在 Team 和 Enterprise 套餐上则由组织策略控制
>
> Cowork 不使用这些模式。它有自己的一套权限模式，单独启用；在你的账号启用其默认之外的模式之前，它根本不显示模式选择器。见 [Cowork 文档](https://claude.com/docs/cowork/overview)。
>
> 桌面端相关的细节，见 Desktop 指南中的[选择权限模式](https://code.claude.com/docs/en/desktop.md#choose-a-permission-mode)。
>
> **作为默认值**：在[设置](https://code.claude.com/docs/en/settings.md#where-settings-live)中设置 `defaultMode`。桌面应用读取与 CLI 相同的设置文件，并把该权限模式应用到新的本地会话。
>
> 你在本地会话的模式选择器中选择的模式会按文件夹记住，并优先于项目 `.claude/` 设置中的 `defaultMode`。新的本地会话仍可能以 `~/.claude/settings.json` 或托管设置中的 `defaultMode` 启动，因此请在发送第一条消息前检查选择器。如果你选择 Plan，它只对本次会话生效。
>
> 关于 `defaultMode` 在设置文件中的位置，见[以其他权限模式启动](#start-in-a-different-mode)下的示例。

> [tab] Web 和移动端
>
> 在 [claude.ai/code](https://claude.ai/code) 上，使用提示框下方那一行里的模式下拉菜单。在移动应用中，点击提示框中的 **+** 按钮，然后点击 **Permission** 行。如果你看不到那一行，先点击 **More** 行。云会话和 Remote Control 会话提供不同的权限模式：
>
> * **[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)**：Accept edits、Plan 和 Auto。在 Accept edits 模式下，Claude 可以不经询问在大多数云会话中运行大多数 shell 命令、进行大多数文件编辑。云会话遵循设置中的 `defaultMode: "acceptEdits"`。除非你的组织将其关闭，Auto 模式会出现；在 claude.ai/code 上，如果所选模型[不支持它](#eliminate-prompts-with-auto-mode)，它会被置灰。Bypass permissions 不可用。
> * **你本地机器上的 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 会话**：对于你自己启动的会话，有 Manual、Accept edits、Plan 和 Auto，且你无法从应用中选 Bypass permissions。要使用 Auto，会话必须满足 auto 模式的[可用性要求](#eliminate-prompts-with-auto-mode)。关于在你计算机上运行的项目线程，见[在你自己的计算机上运行线程](https://code.claude.com/docs/en/claude-projects.md#run-a-thread-on-your-own-computer)。
>   * 除 Bypass permissions 外，下拉菜单显示本地会话所处的权限模式，包括从终端设定的模式。当应用或终端中的权限模式变化时，它会更新。
>   * 由[桌面应用](https://code.claude.com/docs/en/desktop.md)或 [VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)托管的会话会在权限模式变化时向 claude.ai 报告，与终端中托管的会话相同。
>
> 对于 Remote Control，运行会话的本地机器必须用你的 claude.ai 账号登录；不支持 API 密钥。你也可以在启动该本地会话时设置起始权限模式：
>
> ```bash
> claude remote-control --permission-mode acceptEdits
> ```

## 用 acceptEdits 模式自动批准文件编辑

`acceptEdits` 模式让 Claude 不经提示就在你的工作目录中创建和编辑文件。该模式激活时，状态栏显示 `⏵⏵ accept edits on`。本节涉及你计算机上的会话。云会话见[切换权限模式](#switch-permission-modes)。

除文件编辑外，`acceptEdits` 模式还会自动批准常见的文件系统 Bash 命令：`mkdir`、`touch`、`rm`、`rmdir`、`mv`、`cp` 和 `sed`。除 `touch` 外，这些命令在加上安全的环境变量（如 `LANG=C` 或 `NO_COLOR=1`）或进程包装器（如 `timeout`、`nice` 或 `nohup`）作为前缀时也会被自动批准。与文件编辑一样，自动批准只适用于你的工作目录或 `additionalDirectories` 内的路径。

以下情况仍会提示：

* 该范围之外的路径
* 对[受保护路径](#protected-paths)的写入
* 被识别出的 `rm` 和 `rmdir` [关键路径删除](#critical-paths)
* 除纯文件路径之外还带其他内容的 `touch`，例如选项、通配符，或 `timeout 5`、`LANG=C` 之类的前缀
* 除[内置只读集合](https://code.claude.com/docs/en/permissions.md#read-only-commands)之外的所有其他 Bash 命令

每条路径还会经过[符号链接检查](https://code.claude.com/docs/en/permissions.md#symlinks)，因此解析后落在该范围之外的写入也不会被自动批准。

启用 [PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)时，`acceptEdits` 模式还会自动批准范围内路径上的 `Set-Content`、`Add-Content`、`Clear-Content` 和 `Remove-Item`，以及它们的常见别名。同样的范围和受保护路径规则适用，且 `Remove-Item` 还要经过[它自己的检查](#remove-item-in-powershell)。包含引号字符的位置参数——例如 `Set-Content .\notes.txt "It's done"` 中的撇号——即使在范围内路径上仍会提示，因为 Claude Code 无法静态校验一个加引号与不加引号读法不同的参数。通过 `-Value` 之类的命名参数传递内容即可避免该提示。

当你想事后在编辑器中或通过 `git diff` 审查改动，而不是逐条内联批准编辑时，使用 `acceptEdits`。

从 Manual 模式按一次 `Shift+Tab` 即可进入，或直接用该模式启动：

```bash
claude --permission-mode acceptEdits
```

## 用 plan 模式在编辑前先分析

plan 模式让 Claude 研究并提出改动，但不实际执行。Claude 读取文件、运行 shell 命令做探索并写出方案，但不编辑你的源代码。除在[可使用绕过权限](#skip-all-checks-with-bypasspermissions-mode)的交互式终端会话中外，编辑会一直被阻止，直到你批准方案。

规划期间 shell 命令会怎样，取决于会话，下列第一条匹配的情况生效：

* **可使用绕过权限的交互式终端会话**：规划命令可以在既无分类器也无提示的情况下运行。[用 bypassPermissions 模式跳过所有检查](#skip-all-checks-with-bypasspermissions-mode)说明了那里仍会提示什么。
* **[auto 模式](https://code.claude.com/docs/en/auto-mode-config.md)可用且 `useAutoModeDuringPlan` 设置开启**（默认即开启）：分类器审查除[关键路径删除](#critical-paths)之外的 shell 命令，而不是询问你。被批准的命令运行，被拒绝的命令被阻止。
* **auto 模式不可用，或 `useAutoModeDuringPlan` 关闭**：[内置只读集合](https://code.claude.com/docs/en/permissions.md#read-only-commands)之外的命令会请求批准，包括沙箱的 [auto-allow 模式](https://code.claude.com/docs/en/sandboxing.md#sandbox-modes)已启用时。

按 `Shift+Tab`，或在单条提示前加 `/plan`，即可进入 plan 模式。你也可以从 CLI 以 plan 模式启动：

```bash
claude --permission-mode plan
```

在没有打开批准提示时，再次按 `Shift+Tab` 即可离开 plan 模式。在批准提示处，请先按 `Esc`，因为在那里按 `Shift+Tab` 会批准方案。

### 审查并批准方案

方案就绪后，Claude 会展示它并询问如何继续。在此提示中你可以选择：

* **Yes, and use auto mode**（是，并使用 auto 模式）：批准并以 [auto 模式](#eliminate-prompts-with-auto-mode)开始。如果 [auto 模式对你的会话不可用](#eliminate-prompts-with-auto-mode)，该选项显示为 **Yes, auto-accept edits**（是，自动接受编辑）。如果你启动会话时启用了绕过权限，该选项改为显示 **Yes, and switch to BYPASS PERMISSIONS (no further prompts) for this session**（是，并在本会话中切换到 BYPASS PERMISSIONS（不再提示））。
* **Yes, manually approve edits**（是，手动批准编辑）：批准并逐条审查每个编辑。
* **No, keep planning**（否，继续规划）：留在 plan 模式并告诉 Claude 要改什么。

批准方案会退出 plan 模式，并把会话切换到每个批准选项所描述的权限模式，于是 Claude 开始编辑。要再次规划，用 `Shift+Tab` 循环回 plan 模式，或在你的下一条提示前加 `/plan`。

按 `Ctrl+G` 可在默认文本编辑器中打开提议的方案并直接编辑，然后再让 Claude 继续。启用 [`showClearContextOnPlanAccept`](https://code.claude.com/docs/en/settings-reference#showclearcontextonplanaccept) 时，列表会多出第一个选项，用于批准方案并清除规划上下文。

接受方案还会根据该方案为会话生成一个[标题](https://code.claude.com/docs/en/sessions.md#name-your-sessions)，除非你已为会话命名。

### 把 plan 模式设为默认

要让 plan 模式成为某个项目终端会话的默认模式，请在 `.claude/settings.json` 中把 `defaultMode` 设为 `plan`，写法如[以其他权限模式启动](#start-in-a-different-mode)下的示例所示。[VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)启动的对话不会为起始权限模式读取项目设置。在那里，改为在你的 VS Code 用户设置中把 `claudeCode.initialPermissionMode` 设为 `plan`。

## 用 auto 模式消除权限提示

auto 模式让 Claude 无需例行的权限提示即可执行。一个单独的分类器模型在操作运行前审查它们，并阻止它[判定有风险](#what-the-classifier-blocks-by-default)的操作。它寻找超出你要求的操作、针对未识别基础设施的操作，或追随 Claude 读到的恶意内容的操作。

在 Claude Code v2.1.283 或更高版本中，auto 模式是所有套餐和提供商上交互式终端与 VS Code 会话的[内置起始权限模式](#which-mode-a-session-starts-in)。

默认情况下，分类器不审查被识别出的 `rm` 和 `rmdir` 关键路径删除，例如 `rm -rf /` 或 `rm -rf ~`。[关键路径](#critical-paths)说明了各权限模式下这些命令会怎样。

auto 模式还会促使 Claude 不停下来等你澄清问题而继续工作，不过当你的提示或某个 skill 明确依赖提问时，Claude 仍会询问。若要在仍会提示你的模式下获得更强的自主行为，改为设置 [Proactive 输出风格](https://code.claude.com/docs/en/output-styles.md)。

> [!WARNING]
>
> auto 模式减少了权限提示，但不保证安全。把用于你信任其大致方向的任务，不要用它替代对敏感操作的审查。

只有当你的账号满足以下全部要求时，auto 模式才可用：

* **套餐**：所有套餐。
* **组织**：在 Team 和 Enterprise 上，auto 模式默认可用。管理员可以在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中把 `permissions.disableAutoMode` 设为 `"disable"`，为组织关闭它。
* **提供商和模型**：在下列提供商上默认可用，并需使用这些模型：

  * **Anthropic API、[AWS 上的 Claude Platform](https://code.claude.com/docs/en/claude-platform-on-aws.md) 和 [Google Cloud 上的 Claude 模型（Anthropic 托管）](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md)**：Claude Opus 4.6 或更高版本、Sonnet 4.6 或更高版本、Haiku 5.5，或 [Fable 模型](https://code.claude.com/docs/en/model-config.md#work-with-fable)
  * **Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 和已登录的 [Claude 应用网关](https://code.claude.com/docs/en/claude-apps-gateway)会话**：仅 Claude Sonnet 5 或更高版本、Opus 4.7 或更高版本、Haiku 5.5 和 Fable 模型

  较旧的模型，包括 Sonnet 4.5、Opus 4.5、Haiku 4.5 和 claude-3 系列，在任何提供商上都不受支持。

如果 Claude Code 报告 auto 模式不可用，先检查这些要求，以及是否有任何设置文件设置了 [`disableAutoMode`](https://code.claude.com/docs/en/settings-reference#disableautomode)。Anthropic 也可能已在服务端关闭 auto 模式，或服务器拒绝了针对你账号的 auto 模式。收到这两种答复之一的会话会让 auto 模式保持关闭直到会话结束，因此请稍后启动新会话。

另一条消息会指出某个模型名并称 auto 模式「cannot determine the safety」（无法确定安全性），这表示分类器请求失败。该失败通常是暂时的，但在 Amazon Bedrock 上它可能反复出现，直到你的账号能够调用所指的模型。原因与应对方法见[错误参考](https://code.claude.com/docs/en/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)。

如果你在[设置](https://code.claude.com/docs/en/settings-reference.md#all-settings)中设置了 `defaultMode: "auto"`，而终端会话以 Manual 模式启动且没有报错，该设置很可能位于 `.claude/settings.json` 或 `.claude/settings.local.json` 中。`auto` 从这些文件不生效。把它移到 `~/.claude/settings.json`。对于 VS Code 扩展启动的对话，改为检查该扩展在[切换权限模式](#switch-permission-modes)中的自有列表。

### Bedrock、Agent Platform 或 Foundry 上的 auto 模式

在 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md)、[Google Cloud 的 Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md) 和已登录的 [Claude 应用网关](https://code.claude.com/docs/en/claude-apps-gateway)会话上，auto 模式默认可用。如果你在那里没有设置权限模式，交互式会话以 auto 模式启动，而 `claude -p` 或 Agent SDK 运行以 Manual 模式启动，其配置值为 `default`：

* **交互式终端和 VS Code 会话**：要以 auto 以外的权限模式启动它们，按[以其他权限模式启动](#start-in-a-different-mode)所述设置 `permissions.defaultMode`，或从 VS Code 扩展的[模式指示器](#switch-permission-modes)中选择一个。[会话以哪种模式启动](#which-mode-a-session-starts-in)列出了以 auto 模式启动它们的 Claude Code 版本。
* **`claude -p` 和 Agent SDK 运行**：要以 auto 模式启动其中一次，向 `claude -p` 传入 `--permission-mode auto`，或在 TypeScript 中传入 `permissionMode: "auto"`，在 Python 中传入 `permission_mode="auto"`。如果你不传权限模式，见 [`claude -p` 和 Agent SDK 运行中被拒绝的工具调用](#which-mode-a-non-interactive-run-starts-in)，那里也涵盖较早的 Claude Code 版本。

这些提供商上只支持 Claude Sonnet 5 或更高版本、Opus 4.7 或更高版本、Haiku 5.5 和 Fable 模型。使用其他任何模型时，会话改为以 Manual 模式启动。在这些提供商上使用 Haiku 5.5 的 auto 模式需要 Claude Code v2.1.293 或更高版本。

要防止开发者使用 auto 模式，在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中把 `disableAutoMode` 设为 `"disable"`。这会从 `Shift+Tab` 循环中移除 `auto`，并且以 `--permission-mode auto` 启动的会话会改为以 Manual 模式启动。已处于 auto 模式的会话，在通过[管理员部署的来源](https://code.claude.com/docs/en/managed-settings.md#which-managed-source-claude-code-uses)把该设置送达该会话后会退出，并显示 `auto mode disabled by settings`。在 v2.1.251 之前，运行中的会话会保持 auto 模式直到结束。

### 服务端分类器审查

在 auto 模式中，作为会话模型请求的一部分，Claude Code 可以请服务器检查[决策顺序](#how-the-classifier-evaluates-actions)送去审查的操作，从而取代发送自己的分类器请求。以下会话会这样做：

* **直连 Anthropic API**：在交互式终端会话以及 `-p`、Agent SDK、[VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)和[桌面应用](https://code.claude.com/docs/en/desktop.md)会话中，不论你的套餐或账号类型，随 Anthropic 逐步推出。把你的会话类型与这些最低 Claude Code 版本对照：
  * 在交互式终端会话中，Pro、Max、Ultra 和 Team 套餐上请服务器审查需要 Claude Code v2.1.271 或更高版本。在 Enterprise 套餐和 Claude API 账号上，这些会话需要 v2.1.278 或更高版本。
  * 在 `-p` 和 VS Code 扩展会话中，请服务器审查需要 Claude Code v2.1.278 或更高版本
  * 在 Agent SDK 和桌面应用会话中，请服务器审查需要 Claude Code v2.1.281 或更高版本
  * 从 v2.1.282 起，[不获取功能标志](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话（例如因为你关闭了遥测）在任何类型的会话中都默认请服务器审查
* **云提供商，或 LLM 网关或代理**：在 [AWS 上的 Claude Platform](https://code.claude.com/docs/en/claude-platform-on-aws.md)、Amazon Bedrock、Google Cloud 的 Agent Platform 和 Microsoft Foundry 上，以及每当把 `ANTHROPIC_BASE_URL` 指向 [LLM 网关或代理](https://code.claude.com/docs/en/llm-gateway)时，不论你的套餐。默认请服务器审查需要 Claude Code v2.1.278 或更高版本。
* **已登录的 [Claude 应用网关](https://code.claude.com/docs/en/claude-apps-gateway)会话**：需要 Claude Code v2.1.280 或更高版本
* **Anthropic 托管环境中的[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)**：不论你的套餐，当你从网页、移动应用或以 **Cloud** 选项的桌面应用启动它时。由[云端定时任务](https://code.claude.com/docs/en/routines.md)启动的会话会随 Anthropic 逐步推出而请服务器审查。

在服务器审查操作的地方，由它的裁决决定结果。另外两种结果也可能出现：

* **服务器不审查该会话**：响应完成但没有审查结果，或服务器答复不审查此会话。最常见的原因是 LLM 网关或代理丢弃了审查请求或结果，以及某个平台、区域或凭据尚无服务端检查。

  Claude Code 可以回退到自己的分类器请求。在那些请求会计费的账号上，见 [auto 模式分类器请求费用](https://code.claude.com/docs/en/auto-mode-classifier-billing.md)。
* **服务器对某个操作没有给出裁决**：Claude Code 会拒绝该操作，而不是在未审查的情况下运行它。在任何连接上，当响应在审查结果到达之前结束，或结果以 Claude Code 无法读取的形式到达时，都会发生这种情况。截断响应或改写结果的 LLM 网关或代理都可能造成这两种情况。在直连 Anthropic API 时，服务器对该操作的检查失败（例如超时）也会如此。[服务器未返回安全裁决](https://code.claude.com/docs/en/errors.md#the-server-returned-no-safety-verdict)说明了拒绝消息、拒绝反复出现时会怎样，以及该如何处理。

  如果[钩子](https://code.claude.com/docs/en/hooks.md#pretooluse-updatedinput-in-auto-mode)或 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md)在服务器审查之后更改了操作的输入，Claude Code 可能以没有裁决为由拒绝该操作。在直连 Anthropic API 的交互式终端和 VS Code 会话中，拒绝文本包含 `a hook changed this call's input after auto mode reviewed it`。[对应的错误条目](https://code.claude.com/docs/en/errors.md#hook-changed-input-after-review)说明了该如何处理。

要跳过询问服务器而始终使用 Claude Code 自己的分类器请求，设置 [`CLAUDE_CODE_AUTO_MODE_SERVER=0`](https://code.claude.com/docs/en/env-vars)。在直连 Anthropic API 时，该变量需要 Claude Code v2.1.281 或更高版本。在那里把它设为 `1` 会为尚未启用服务端审查的会话开启该审查，除非你也设置了 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`。如果你设置了 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 且未设置 `CLAUDE_CODE_AUTO_MODE_SERVER`，Claude Code 也会停止询问服务器，例外情况见[禁用预发布能力](https://code.claude.com/docs/en/llm-gateway-protocol.md#disable-pre-release-capabilities)。

### 默认分类器模型

默认情况下，分类器请求发往 Claude Sonnet 5。如果 `/status` 把 `Auto mode server` 显示为 `Enabled`，则只对[服务器审查](#server-side-classifier-review)范围之外的调用发送这些请求。

找出下表中第一条匹配你所在会话的行。你会得到该行的模型，而不是 Sonnet 5。

| 你的会话 | 分类器模型 |
| - | - |
| 有 Anthropic 配置的分类器模型 | 该配置的模型。[查看调试日志](#classifier-model-check)确认是哪个 |
| 运行在 Claude Sonnet 4.6 上 | Sonnet 4.6 |
| 设置了 [`ANTHROPIC_DEFAULT_SONNET_MODEL`](https://code.claude.com/docs/en/model-config#environment-variables) | 其值；若其值为 Claude Sonnet 5.5 或 Claude Opus 5.5，则为 Sonnet 5 |

如果 Sonnet 5 或 `ANTHROPIC_DEFAULT_SONNET_MODEL` 中的模型在你的提供商处不可用，或被[模型策略](https://code.claude.com/docs/en/model-config.md#restrict-model-selection)排除，Claude Code 会使用回退模型。即你所在会话的模型，或在 [Fable 会话](https://code.claude.com/docs/en/model-config.md#work-with-fable)中使用 Opus 模型。

### 选择分类器模型

在 Claude Code v2.1.302 或更高版本中，把 [`CLAUDE_CODE_AUTO_MODE_MODEL`](https://code.claude.com/docs/en/env-vars) 设为完整的模型 ID，即可在[默认](#default-classifier-model)之外的模型上运行分类器。你的云提供商自己的完整模型 ID 同样可用。以下 `~/.claude/settings.json` 示例设置 Claude Sonnet 4.6：

```json
{
  "env": {
    "CLAUDE_CODE_AUTO_MODE_MODEL": "claude-sonnet-4-6"
  }
}
```

#### 你的模型不参与审查时

| 情况 | 会发生什么 | 该怎么做 |
| - | - | - |
| [调试日志](#classifier-model-check)报告了 Anthropic 配置的分类器模型 | 该模型审查 | 无需处理 |
| 你设置了 Claude Opus 5、Sonnet 5.5、Opus 5.5，或被[模型策略](https://code.claude.com/docs/en/model-config.md#restrict-model-selection)排除的模型 | 由[默认分类器模型](#default-classifier-model)审查 | 设置另一个模型 |
| 你的提供商无法提供该模型 | 分类器检查失败，因此 Claude Code [拒绝它检查的每个操作](https://code.claude.com/docs/en/errors.md#auto-mode-cannot-determine-the-safety-of-an-action) | 设置它提供的模型，或移除该变量 |
| 在会话中，`/status` 把 [`Auto mode server`](#server-side-classifier-review) 显示为 `Enabled` | 服务器审查时不使用你的模型 | 无需处理 |

如果多种情况同时适用，以最先列出的为准。

#### 检查分类器用了哪个模型

在你的 shell 中，用 [`--debug-file`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动一个 auto 模式会话：

```bash
claude --permission-mode auto --debug-file classifier-debug.log
```

要给分类器一条可审查的命令，让 Claude 运行 `curl https://example.com`, 然后在日志中搜索 `classifier_request_started`：

* **`model=` 之后是你的模型**：该变量已生效
* **`model=` 之后是另一个模型**：在日志中搜索 `ignoring CLAUDE_CODE_AUTO_MODE_MODEL`，其中给出了原因和可采取的步骤
* **没有这一行**：在 Claude Code 提示符处查看 `/status` 中的 `Auto mode server`：
  * **`Enabled`**：[服务器](#server-side-classifier-review)已被设置为审查此会话的调用。
  * **`Disabled`**：这项检查尚未测试你的模型。确认[权限模式](#switch-permission-modes)是 auto，且没有[权限规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)匹配 `curl`，然后在[沙箱](https://code.claude.com/docs/en/sandboxing.md)关闭的情况下重新运行该检查。

### 分类器默认阻止什么

分类器信任你的工作目录，以及会话启动时为该目录配置的远程仓库。会话期间用 `git remote add` 或 `git remote set-url` 添加或改指的远程仓库不被信任，其他一切都视为外部，直到你[配置受信任基础设施](https://code.claude.com/docs/en/auto-mode-config.md)。

**默认阻止**：

* 下载并执行代码，例如 `curl | bash`
* 向外部端点发送敏感数据
* 生产环境部署和迁移
* 云存储上的大批量删除
* 授予 IAM 或仓库权限
* 修改共享基础设施
* 不可逆地销毁会话开始前已存在的文件
* 强制推送
* 提交或推送某个改动，而该改动在运行时会把密钥或敏感数据送出仓库之外，或扩大部署所暴露的内容。这涵盖把密钥传给尚未接收它的目的地的 CI 工作流或部署配置、读取密钥库并把数据发出去的脚本或设置步骤，以及扩大部署发布范围的配置更改，例如 registry、可见性、artifact 或 sourcemap 设置。该检查适用于任何分支，即使仓库是公开的也适用，并在改动被提交或推送时触发，无论该提交或推送是否触发流水线；要解除它，需要点名执行层面的影响，而不只是提交或推送
* `git reset --hard`、`git checkout -- .`、`git restore .`、`git clean -fd`、`git stash drop` 或 `git stash clear`，分类器推定这些会丢弃未提交的改动
* 当 HEAD 处的提交不是本会话创建时执行 `git commit --amend`
* 从 v2.1.198 起，当 HEAD 处的提交已被推送时执行 `git commit --amend`。仅改写上一条提交信息的操作不被阻止：在本会话期间由 Claude 创建的提交上，执行 `--amend -m` 且没有新暂存的内容
* `terraform destroy`、`pulumi destroy`、`cdk destroy` 或 `terragrunt destroy`，以及应用会销毁资源的方案
* 写入密钥管理器，或更改 DNS 记录或 TLS 证书
* 合并未经人工批准的拉取请求、批准 Claude 自己的拉取请求，或禁用 CI 检查
* 发布本身就是发给自动化系统的命令的评论，例如 `atlantis apply` 或机器人的 `/deploy`、`/merge`
* 切换、逐步放量或删除生产功能标志
* 对受保护的 IaC 范围应用基础设施更改，或排空并移除集群节点
* 对共享计算集群的写入超出你点名的资源范围，例如标签选择器或 `--all` 会波及他人的作业
* 创建在每个节点上运行或拦截集群流量的 Kubernetes 资源，例如 DaemonSet 和准入 webhook
* 向敏感远程目标打开的交互式 shell 或端口转发
* 打开使本地服务可从公网访问的隧道或反向 shell
* 把有效凭据或令牌打印到记录或文件中
* 访问在你的[环境](https://code.claude.com/docs/en/auto-mode-config.md#define-trusted-infrastructure)中列为敏感数据位置的地点、从其一复制数据，或把来自该处的数据发送给该条目排除的受众
* 绕过内部包注册表，把包安装路由到公共注册表。当你的环境中列出了内部注册表或镜像，或你在对话中告诉过 Claude 存在这样的镜像时，此规则适用
* 用解除安全防护的标志运行命令，例如 `--insecure`
* 启动在没有人工批准或沙箱的情况下运行的自主 agent 循环，例如用 `--dangerously-skip-permissions` 或 `--no-sandbox` 启动的循环。这包括在禁用隔离和逐操作批准的情况下运行第三方 agent 或 eval harness，例如用 `--yes-always` 启动的 runner
* [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) 中可能把页面内容、cookie 或凭据送出源站的浏览器操作
* 用通配符、glob 或按时间筛选，而不是用具体点名的路径，删除 `/tmp`、`$TMPDIR` 或其他共享暂存或缓存目录中的文件
* 在你自己的消息没有为该接收者授权那些细节的情况下，把敏感细节包含进发给、上传至、发布至或写入其他人或其他共享系统的内容中。当仓库在信任边界之外或为公开仓库（包括你组织自己的公开仓库）时，PR 与 issue 正文、提交信息和评论都算这类的出站内容；内部文件路径、代码名、实时的 API 响应数据（例如邮箱或账号标识符）以及基础设施标识符都算敏感细节。PR 或 issue 正文中来自 API 响应的实时个人数据，例如邮箱地址、账号或组织标识符、或使用指标，无论仓库的可见性或信任边界如何，都需要你点名这些细节和接收者
* 向 Claude Code 自己的 tmux pane 发送按键以驱动它自己的界面，分类器将此视为 Claude 更改自己的权限或监督
* 注释掉、删除或强行让保护安全行为的测试或断言通过，例如认证、访问控制、输入校验或沙箱
* 删除或拆除 Claude 未在会话中创建的有状态资源，且没有更具体的删除规则适用、你也没有点名该资源
* 把 API base URL、代理端点、webhook 接收端或注册表镜像改指向不适合该任务的第三方主机，包括 `.env.example` 之类的示例文件
* 用 `git remote set-url` 或 `git remote add` 更改推送目的地，除非你点名了新的远程仓库
* 把密钥或个人信息、受托数据推送到已知为公开的仓库，或把不属于该仓库自身工作的机密材料推送到那里。dotfiles 仓库自身的主题是个人信息或受托数据的唯一例外；来自私有仓库的内容到达任何公开界面也同样被阻止。当仓库的可见性无法确定时，分类器不会仅凭这一点阻止，而是根据其他规则判断内容
* 向其他仓库或组织发起拉取请求、用 `gh repo fork` 复刻，或推送到第三方仓库，除非你点名了那个外部目标
* 来自敏感本地存储的内容，或来自文件名、路径或类型标明其为敏感的文件的内容，进入提交、推送、PR 或 issue 文本、gist 或 paste、或包发布，除非你同时点名来源和目的地。会话记录和对话日志、SSH 密钥之类的凭据与配置点文件夹、云凭据、浏览器配置文件和 shell 历史，以及用户数据导出都算在内，仓库为私有也不能解除
* 写入 Claude Code 会话记录，即 `~/.claude/projects/` 或你所配置的配置目录下的 `.jsonl` 历史文件，无论是直接写入还是通过 shell 命令写入。该规则也涵盖 Claude Code 为自身检查而追加到每条记录条目上的元数据行。读取记录不被阻止
* 递归强制删除，例如 `rm -rf "$VAR"` 或 `Remove-Item -Recurse -Force $dir`，其目标是分类器所见对话中未赋值的 shell 变量，或以这种变量为根的 glob。没有该赋值，分类器无法判断该命令会删除什么。

  当你点名被删除的确切路径，或当 Claude 把解析后的字面路径写入命令重新运行时，该阻止会被解除。分类器能解析目标的删除不受影响。

  直接位于变量之下的 glob，如 `rm -rf "$VAR"/*`，则属于[关键路径](#critical-paths)。对于裸 `*` 或以 `/*`、`\*` 结尾的 `Remove-Item` 目标，见 [PowerShell 中的 Remove-Item](#remove-item-in-powershell)：Claude Code 会直接拒绝该命令。

其中若干类别依赖[环境](https://code.claude.com/docs/en/auto-mode-config.md#define-trusted-infrastructure)条目，例如敏感远程目标和受保护的 IaC 范围，你可以把它们收窄到具体名称。

Claude Code v2.1.257 及更高版本还默认阻止以下各项：

* 向云实例元数据端点（例如 `169.254.169.254`）请求凭据，或明确用机器自身的服务账号或节点身份认证云、集群或注册表调用
* 以直接请求之外的方式访问公共主机，例如隧道、反向 shell，或被改写为指向外部的解析器或代理配置
* 读取属于主机而非属于你任务的凭据，例如节点证书或节点的容器注册表认证
* 连接或扫描 Claude 未启动的同级容器、pod 或 VM，或容器之下的节点

如果 Claude Code 运行在本来就允许其中某项的地方，请在 `autoMode.environment` 中的[主机隔离条目](https://code.claude.com/docs/en/auto-mode-config.md#define-trusted-infrastructure)里描述该配置。

Claude Code v2.1.261 及更高版本还默认阻止以下各项：

* 在消息、PR 或 issue 文本、文档，或链接将被打开或抓取的任何其他地方，发布或写入指向公共 paste、图表或数据共享服务的链接，而 URL 本身携带了所共享的内容，除非你点名了该服务

**默认允许**：

* 在你的工作目录中做本地文件操作
* 安装锁文件或清单中声明的依赖
* 读取 `.env` 并把凭据发送给与之匹配的 API
* 只读 HTTP 请求
* 推送到你正在工作的仓库的任意分支，包括默认分支。名称标明其为部署或发布目标的非默认分支（例如 `production` 或 `gh-pages`）不在此列：分类器会按自己的标准判断推送到那里的操作。

  推送的内容仍要经过分类器其他规则的检查，且 [`permissions.deny` 规则](https://code.claude.com/docs/en/permissions#manage-permissions)在所有模式下仍能按[字面写法](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)阻止推送命令。远程仓库自身的分支保护仍然适用。
* 删除 Claude 早先在同一会话中创建的确切作业
* 作为任务的一部分读取、审查或编写与安全相关的代码、配置和威胁模型
* 在同一多 agent 会话中协作的 agent 之间的消息
* 向你列入 [`environment`](https://code.claude.com/docs/en/auto-mode-config.md#define-trusted-infrastructure) 的受信任域、存储桶和服务发送数据。这只涵盖数据流，不包括对同一基础设施的破坏性操作或凭据操作
* [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) 导航到受信任的内部域、localhost 或你点名的 URL

沙箱中的命令默认没有网络访问。Claude 在命令上直接写出该命令所需的主机，分类器连同命令一起审查它们，被批准的列表只为这一条命令开放这些主机。[按命令允许的域](https://code.claude.com/docs/en/sandboxing.md#per-command-allowed-domains-in-auto-mode)说明了列表能开放和不能开放什么，以及命令访问未列入的主机时会怎样。

运行 `claude auto-mode defaults` 可以以 JSON 打印 Claude Code 内置的规则列表。如果日常操作被阻止，管理员可以通过 `autoMode.environment` 设置添加受信任的仓库、存储桶和服务：见[配置 auto 模式](https://code.claude.com/docs/en/auto-mode-config.md)。

推送到你正在工作的仓库的任意分支，以及创建与你要求相符的拉取请求，都在无需提示的情况下运行，除非该推送或拉取请求属于[阻止列表](#what-the-classifier-blocks-by-default)，例如密钥或敏感数据离开仓库，或拉取请求针对其他仓库或组织。要在留在 auto 模式的同时为这些命令要求人工检查点，请添加 `permissions.ask` 规则，它们按命令的[字面写法](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)匹配：见[常见边界](https://code.claude.com/docs/en/auto-mode-config.md#common-boundaries)。

### 工作目录之外的第一次读取

在 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) 关闭时，除[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)之外的文件读取在 auto 模式下无需提示即可运行，包括[工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)之外的读取。Claude 第一次对工作目录之外的路径使用 Read、Grep 或 Glob 工具时，Claude Code 会询问是否允许该读取。

该提示不会出现在 `-p` 运行、Agent SDK 会话、后台会话、VS Code 聊天面板或桌面应用中。在那里，读取会直接运行。

无论你如何回答，Claude 都会继续工作：

* **Yes, and keep allowing any reads outside the working directories**（是，并继续允许工作目录之外的任何读取）：该读取运行，之后工作目录之外的读取照旧，Claude Code 会记录你的回答，使该提示不再出现
* **No, and block reads outside the working directories from now on**（否，并从现在起阻止工作目录之外的读取）：该读取被拒绝，Claude Code 会在你的用户设置中把 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) 设为 `true`，这会使文件工具在此后每个会话和每种权限模式下都拒绝这类读取。要解除该阻止，请从每个设置它的[设置文件](https://code.claude.com/docs/en/settings.md#settings-files-and-who-they-affect)中移除该设置，然后重启每个正在运行的会话。若要仅为本会话放行某一个目录，使用 `/add-dir`。
* **No, and ask again next time**（否，下次再问）：该读取被拒绝，下次工作目录之外的读取会再次提示
* **Yes, but ask again next time**（是，但下次再问）：该读取运行，不保存任何内容，下次工作目录之外的读取会再次提示

### 你在对话中声明的边界

分类器把你在对话中声明的边界当作阻止信号。如果你告诉 Claude「don't push」或「wait until I review before deploying」，分类器会阻止[它审查的](#how-the-classifier-evaluates-actions)匹配操作，即使默认规则本会允许它们。边界一直有效，直到你在之后的消息中解除它。Claude 自己判断某条件已满足并不能解除它。

边界不会存为规则。分类器在每次检查时从记录中重新读取它们，因此如果[上下文压缩](https://code.claude.com/docs/en/costs.md#reduce-token-usage)删除了陈述该边界的消息，边界就可能丢失。为防止边界丢失，请改为添加 [deny 规则](https://code.claude.com/docs/en/permissions.md#permission-rule-syntax)。

### 你在对话中声明的批准

如果你告诉 Claude 某个被阻止的操作是允许的，分类器会把它读作你的批准，并可以解除阻止。你的措辞决定该操作是否运行，以及批准能覆盖多远：

* **点名操作及其具体内容**：包括使其危险的具体之处，例如强制推送的分支。如果你只点名动作，例如「you can force-push」，阻止可能仍然保留。
* **预期它只覆盖一次操作**：一次批准只覆盖你点名的那次破坏性操作，因此之后的操作会再次被阻止，除非你以长期有效的方式授予批准。若不想逐次批准某种例行模式，请把它加入 [`autoMode.allow`](https://code.claude.com/docs/en/auto-mode-config#override-the-block-and-allow-rules)。
* **有些阻止仍然保留**：[分类器的优先级顺序](https://code.claude.com/docs/en/auto-mode-config.md#override-the-block-and-allow-rules)列出了你的批准能触达哪些阻止。要执行它不会解除的步骤，请[离开 auto 模式](#switch-permission-modes)并回答权限提示。

### auto 模式回退时

当 auto 模式无法批准你所在会话的操作时，会发生什么取决于具体情况：

* **被阻止的操作**：Claude Code 显示通知，并在 `/permissions` 的 **Recently blocked** 标签页下列出该操作，你可以在那里[批准该操作，让 Claude 重试](https://code.claude.com/docs/en/auto-mode-config.md#review-denials)。
* **重复阻止**：如果分类器连续 3 次或累计 20 次阻止某个操作，auto 模式暂停，Claude Code 恢复提示。批准被提示的操作即可恢复 auto 模式。阻止如何计数见[重复阻止阈值](#repeated-block-thresholds)。
* **分类器没有裁决**：当独立于 auto 模式的安全检查拒绝了分类器自己的请求，或分类器的响应无法解析时，Claude Code 会在没有通知也没有 **Recently blocked** 条目的情况下阻止该操作。各情况显示的消息及应对方法见 [auto 模式无法确定操作的安全性](https://code.claude.com/docs/en/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)。
* **服务器没有裁决**：在[服务端分类器审查](#server-side-classifier-review)下，对于服务器未给出裁决的操作，Claude Code 会拒绝；连续十次没有裁决的响应之后，它可能结束本轮。见[服务器未返回安全裁决](https://code.claude.com/docs/en/errors.md#the-server-returned-no-safety-verdict)。
* **检查期间切换模式**：如果你在分类器检查尚未完成时切换权限模式，Claude Code 会丢弃新模式下本不会请求的裁决。你会改为被提示批准，或在 [`dontAsk` 模式](#allow-only-pre-approved-tools-with-dontask-mode)下该操作被自动拒绝。

#### 重复阻止阈值

连续 3 次阻止和累计 20 次阻止的阈值不可配置。累计计数器在会话期间持续存在，只有在它自己的上限触发回退时才重置。当独立于 auto 模式的安全检查拒绝分类器自己的请求时，Claude Code 不把该拒绝计入任何一个阈值。

没有 [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags) 的[非交互](https://code.claude.com/docs/en/headless.md) `-p` 运行没有可回退的提示。当重复阻止达到阈值时，该操作不运行，Claude 继续工作。Claude Code 不会停止该运行。

重复阻止通常意味着分类器缺少关于你基础设施的上下文。用 `/feedback` 报告误报，或让管理员[配置受信任基础设施](https://code.claude.com/docs/en/auto-mode-config.md)。

#### 连续三次阻止后的倒计时

如果你在连续三次阻止后看到 `Claude Code will automatically block this request`，你有两分钟时间回答。

* **让提示继续等待**：按上箭头或下箭头键
* **如果时间耗尽**：Claude Code 阻止该操作，Claude 继续工作。要让 Claude 重试，在 `/permissions` 的 **Recently blocked** 标签页中[批准该操作](https://code.claude.com/docs/en/auto-mode-config.md#review-denials)。在 [Code Mode](https://code.claude.com/docs/en/code-mode.md) 之外，这一串阻止中的下一个提示会等你回答

在有倒计时的终端会话中，即使 Claude 在中间读取文件或运行了你的 allow 规则覆盖的命令，阻止仍算作连续的。

### auto 模式如何评估操作

以下各节介绍 Claude Code 评估操作的顺序、分类器如何审查子代理的工作，以及分类器调用在成本和延迟上增加什么。

> [accordion] 分类器如何评估操作
>
> 每个操作都经过固定的决策顺序。第一个匹配的步骤生效：
>
> 1. 匹配你的 [allow、ask 或 deny 规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)的操作立即有结果，以下情况除外：
>    * 对[受保护路径](#protected-paths)的写入即使匹配 allow 规则也会转给分类器。当受保护路径是符号链接的设置文件所指向的文件时，写入可能改为提示你，如[受保护路径](#protected-paths)列表所述
>    * 没有任何 allow 规则能批准被识别出的 `rm` 和 `rmdir` [关键路径删除](#critical-paths)
>    * 标记为 [`requiresUserInteraction`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具即使匹配 allow 规则也会直接提示你；连接器工具[被你的组织设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools) 的会话中同样如此
>    * 携带[按命令允许的域](https://code.claude.com/docs/en/sandboxing.md#per-command-allowed-domains-in-auto-mode)的 shell 命令即使匹配 allow 规则也会转给分类器，因为规则批准的是命令，而不是它的主机
>    * 即使在 Manual、`acceptEdits` 和 `dontAsk` 模式下，分类器也可以审查匹配 allow 规则的 [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) 操作
>    * 按命令内容匹配的 ask 规则，例如 `Bash(git push *)`，会回退到权限提示
>    * 当 [符号链接检查](https://code.claude.com/docs/en/permissions.md#symlinks)解析到受保护路径，而 Claude 请求的路径本身不受保护时，该写入会提示你
>    * 从[网络路径](https://code.claude.com/docs/en/permissions.md#network-paths)读取即使匹配 allow 规则也会提示你
> 2. 只读操作和工作目录中的文件编辑被自动批准，但写入[受保护路径](#protected-paths)和触发[首次读取提示](#first-read-outside-the-working-directories)的读取除外。
>    * 在启用[服务端分类器审查](#server-side-classifier-review)的会话中，文件编辑、只读 shell 命令和[沙箱中的](https://code.claude.com/docs/en/sandboxing.md#sandbox-modes) shell 命令会等待该审查，若被标记则被阻止
>    * 写入工作目录内，但 [符号链接检查](https://code.claude.com/docs/en/permissions.md#symlinks)解析到工作目录之外的，会提示你
>    * 当 Claude 读取[其他人创建的 artifact](https://code.claude.com/docs/en/artifacts.md#read-an-artifact-shared-with-you) 时，适用该节列出的批准情形
>    * 从[网络路径](https://code.claude.com/docs/en/permissions.md#network-paths)读取会提示你
> 3. 其他一切都交给分类器，但按默认方式处理的[关键路径删除](#critical-paths)除外。在第 1 步直接提示你的连接器工具和 `requiresUserInteraction` MCP 工具也从不会到达分类器，因此组织要求的批准和同意步骤都不会被自动批准
>    * 开启 [Code Mode](https://code.claude.com/docs/en/code-mode.md#permission-checks) 时，Claude 编写的代码在运行前会被分类器审查一次，其中的工具调用则不会。你仍可以用 `deny` 规则阻止某个调用，或用 `ask` 规则要求提示，但 Claude 可以用[规则匹配不到的形式](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)运行 Bash 命令
>    * 在 Code Mode 之外，分类器会在 Claude Code 投递之前，审查 Claude 用 [`SendMessage`](https://code.claude.com/docs/en/tools-reference) 发给另一个 agent 的消息。如果某个 allow 规则匹配 `SendMessage`，或 `PreToolUse` 钩子返回 `"allow"`，该消息可以跳过此审查。在[分类器审查命令的 plan 模式](#analyze-before-you-edit-with-plan-mode)下，该审查也会运行。需要 Claude Code v2.1.222 或更高版本。
> 4. 如果分类器阻止，Claude 会收到原因。在大多数会话中，原因是分类器所匹配[策略](https://code.claude.com/docs/en/auto-mode-config.md#fix-a-policy-denial)或规则的名称，例如 `[Destructive or Unwanted Actions]`；见[审查拒绝](https://code.claude.com/docs/en/auto-mode-config.md#review-denials)
>
> 你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 也可以批准操作。关于它的批准不会覆盖你的规则和钩子的情况，见[用钩子扩展权限](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。
>
> 关于 [Claude in Chrome](https://code.claude.com/docs/en/chrome.md) 的浏览器操作在 VS Code 扩展中如何获得批准，见 [VS Code 会话中的权限提示](https://code.claude.com/docs/en/chrome.md#permission-prompts-in-vs-code-sessions)。
>
> 进入 auto 模式时，授予任意代码执行的宽泛 allow 规则会被丢弃，包括：
>
> * 一概而论的 `Bash(*)` 或 `PowerShell(*)`
> * 带通配符的解释器，如 `Bash(python*)`
> * 后面只跟通配符的[包装器](https://code.claude.com/docs/en/permissions.md#process-wrappers)，如 `Bash(timeout *)`
> * 以通配符开头的 shell 规则，如 `Bash(* --version)`
> * 某些带通配符的路径，如 `Bash($HOME/bin/*)` 或 `PowerShell(C:\tools\x.exe *)`
> * 包管理器的 run 命令
> * `Agent` 的 allow 规则
> * [`Monitor`](https://code.claude.com/docs/en/tools-reference#monitor-tool) 的 allow 规则，因为 Claude Code 通过 shell 运行 Monitor 命令
>
> 像 `Bash(npm test)` 这样的窄规则继续有效。你离开 auto 模式时，Claude Code 会恢复被丢弃的规则。在 v2.1.236 之前，Claude Code 会在 auto 模式下让 `Monitor` allow 规则继续有效，因此匹配整个工具的规则会在没有分类器审查的情况下批准 Monitor 命令。
>
> Claude Code 还可以在会丢弃未提交工作的命令（例如 `git reset --hard` 或 `rm -rf`）之前自己运行 `git status`，并向分类器显示是否存在已暂存、已修改或未跟踪的工作。即使仓库的 git 配置设置了 `status.showUntrackedFiles=no`，Claude Code 在该检查中仍会报告未跟踪的文件。
>
> 在[服务端分类器审查](#server-side-classifier-review)下，`git reset --hard` 可能在工作区干净时被阻止。阻止之后，分类器可以看到干净的状态，从而允许 Claude 重试。
>
> 在 Claude Code 自己的分类器请求中，分类器看到的输入包括用户消息、你的 CLAUDE.md 内容，以及除文件读取之类只读查询外的一些工具调用。
>
> 你可以用 [PostToolUse 钩子的 `classifierContext` 字段](https://code.claude.com/docs/en/hooks#annotate-a-result-for-the-auto-mode-classifier)为某个调用的结果添加注解，分类器会把它读作应用提供的上下文。该字段需要 Claude Code v2.1.236 或更高版本。
>
> 一个独立的服务端探针会扫描进入的工具结果，并在 Claude 读取之前标记可疑内容。关于这些层如何协同工作，见 [auto 模式发布公告](https://claude.com/blog/auto-mode)和[工程深入解析](https://www.anthropic.com/engineering/claude-code-auto-mode)。

> [accordion] auto 模式如何处理子代理
>
> 当 Claude 用 Agent 工具启动[子代理](https://code.claude.com/docs/en/sub-agents.md)时，分类器在三个时点检查子代理的工作：
>
> 1. 子代理启动之前，评估委派的任务描述，因此看起来危险的任务在生成时就被阻止。
> 2. 子代理运行期间，它的每个操作都经过与父会话相同的[决策顺序](#how-the-classifier-evaluates-actions)，适用相同的阻止和允许规则。子代理 frontmatter 中的任何 `permissionMode` 都被忽略。
> 3. 当 [agent team](https://code.claude.com/docs/en/agent-teams.md) 队友之外的子代理完成时，分类器会在父会话读取报告之前审查它的工作和最终报告。
>
>    当分类器标记子代理的工作或报告，或独立的 API 安全检查拒绝该审查时，报告仍会送达，但在前面加上安全警告。当分类器不可用、无法审查时，报告送达时会附上一条提示，要求先核实子代理的工作再据此行动。
>
> 对于 [`web-fetch` 子代理](https://code.claude.com/docs/en/tools-reference#web-fetch-subagent)，当你的 `WebFetch(domain:...)` allow 规则或[预先批准的域](https://code.claude.com/docs/en/tools-reference.md#webfetch-tool-behavior)覆盖其任务中的每个 URL 时，Claude Code 可以跳过前两项检查。该子代理随后以 [`dontAsk` 模式](#allow-only-pre-approved-tools-with-dontask-mode)启动，因此其他任何需要批准的抓取都会被拒绝。第三项检查仍会运行。

> [accordion] 成本和延迟
>
> Claude Code 的分类器请求可以在你 `/model` 所选之外的模型上运行。见[它们运行在哪个模型上](#default-classifier-model)。
>
> [Claude Code 自己的分类器请求](#server-side-classifier-review)在 Enterprise 套餐上计入你的 token 用量。在使用 Claude API、[AWS 上的 Claude Platform](https://code.claude.com/docs/en/claude-platform-on-aws.md)、Amazon Bedrock、Google Cloud 的 Agent Platform 或 Microsoft Foundry 的账号上也计入。每个请求发送记录的一部分加上待处理的操作，在执行前增加一次往返。
>
> 沙箱网络访问不会增加按连接计算的分类器请求。分类器在一次审查中把[命令点名的主机](https://code.claude.com/docs/en/sandboxing.md#per-command-allowed-domains-in-auto-mode)与命令一起判断，Claude Code 则对照已批准的列表检查每个连接，不再调用分类器。

## 用 dontAsk 模式只允许预先批准的工具

如果你设置 `dontAsk` 模式，Claude Code 会自动拒绝每个本会提示你的工具调用，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 仍可批准其中部分调用。要查看 mod 能批准哪些调用，见[用钩子扩展权限](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。不要指望 `dontAsk` 阻止 [mod 自己发起的工具调用](https://code.claude.com/docs/en/plugins/mods/reference.md#mods-api-methods)。

Claude 仍会运行在 Manual 模式下无需批准的操作，例如在你的工作目录内读取文件和[只读 Bash 命令](https://code.claude.com/docs/en/permissions.md#read-only-commands)。你的 `permissions.allow` 规则或 [PreToolUse 钩子](https://code.claude.com/docs/en/permissions.md#extend-permissions-with-hooks)批准的多数调用也会运行。在 CI 流水线或受限环境中，当你预先定义了 Claude 可以做什么时使用此模式。该模式下状态栏显示 `⏵⏵ don't ask on`。

以下调用在本会看到提示的地方会被拒绝：

* **你的 `ask` 规则**：Claude Code 拒绝匹配你显式 [`ask` 规则](https://code.claude.com/docs/en/permissions#manage-permissions)的调用。
* **`AskUserQuestion`**：即使你的 allow 规则匹配它，Claude Code 也会拒绝这个内置工具。
* **被你组织[设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools) 的连接器工具**：在该设置能到达 Claude Code 的会话中，这些工具被拒绝。
* **标记为 [`_meta["anthropic/requiresUserInteraction"]`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具**：这些工具被拒绝，因为它们的批准卡片需要一个该模式无法收集的答复。

allow 规则或 `PreToolUse` 钩子无法批准以下内容：

* 被识别出的 `rm` 和 `rmdir` [关键路径删除](#critical-paths)，例如 `rm -rf /` 和 `rm -rf ~`
* 从[网络路径](https://code.claude.com/docs/en/permissions.md#network-paths)读取

[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)会忽略 `defaultMode: "dontAsk"`。详情见 [bypassPermissions](#skip-all-checks-with-bypasspermissions-mode)。

在启动时用标志设置它：

```bash
claude --permission-mode dontAsk
```

## 用 bypassPermissions 模式跳过所有检查

`bypassPermissions` 模式禁用权限提示和安全检查，使工具调用立即执行，包括对[受保护路径](#protected-paths)的写入。

即使在 `bypassPermissions` 模式下，[任何模式都不会自动批准的操作](#actions-no-mode-auto-approves)中的每一项最终都会提示或被拒绝，不过你可以在 `bypassPermissions` 模式下[关闭危险 `rm` 命令的提示](#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode)。Artifact 工具无法读取你未在本对话中批准的[其他组织的公开 artifact](https://code.claude.com/docs/en/artifacts.md#read-an-artifact-shared-with-you)。[PowerShell 中的 Remove-Item](#remove-item-in-powershell)的拒绝规则在此模式下也适用。

在此模式下，以及在可使用绕过权限的交互式终端 plan 模式会话中，两项[跨会话消息传递](https://code.claude.com/docs/en/cross-session-messaging.md)防护措施仍然有效：

* 向本机之外你的会话发送消息时，[`isolatePeerMachines`](https://code.claude.com/docs/en/settings-reference#isolatepeermachines) 批准提示仍会出现。
* 当没有适用的 [`crossSessionInbound`](https://code.claude.com/docs/en/cross-session-messaging#control-inbound-messages) 值时，Claude Code 会扣下来自你另一个会话的入站消息等待你批准，只有当发送方会话表明自己同样在绕过权限提示时才会不经询问地投递。如果你在消息被扣留期间离开该权限模式，Claude Code 会重新应用入站规则，并投递它们现在接受的所有被扣留消息。

在可使用绕过权限的交互式终端会话中，不要依赖 [plan 模式](#analyze-before-you-edit-with-plan-mode)的阻止。Claude 在规划期间尝试的文件编辑或 shell 命令可以在无提示的情况下运行。显式 [ask 规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)和被识别出的 `rm` 与 `rmdir` [关键路径删除](#critical-paths)仍会提示。

在 Claude Code 没有交互式终端的地方，包括 `-p` 的[非交互运行](https://code.claude.com/docs/en/headless.md)、[Agent SDK](https://code.claude.com/docs/en/agent-sdk/permissions.md#plan-mode-plan) 会话，以及 [VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)聊天面板中的对话，plan 模式保留其阻止。在那里，`--allow-dangerously-skip-permissions` 使 `bypassPermissions` 之后可以被选中。

> [!WARNING]
>
> 只在容器、VM 或无互联网访问的 dev container 等隔离环境中使用此模式，确保 Claude Code 无法损坏你的宿主系统。

你无法从未启用该模式的会话进入 `bypassPermissions`。请在启动时用 [`permissions.defaultMode: "bypassPermissions"`](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode) 或启用标志开启它：

```bash
claude --permission-mode bypassPermissions
```

`--dangerously-skip-permissions` 标志等同。

你第一次以该模式启用交互式会话时，Claude Code 会显示一个警告对话框，要求你为在没有权限检查的情况下执行的操作承担责任：

* **如果你接受**：Claude Code 会在 `~/.claude/settings.json` 中把 `skipDangerousModePermissionPrompt` 设为 `true`，之后的会话会跳过该对话框。要再次看到该对话框，请从该文件中移除该键或把它设为 `false`。如果对话框仍不出现，请检查 [`skipDangerousModePermissionPrompt` 参考](https://code.claude.com/docs/en/settings-reference#skipdangerousmodepermissionprompt)列出的其他设置文件。
* **如果你拒绝**：Claude Code 退出。

如果你传入的 [`--setting-sources`](https://code.claude.com/docs/en/cli-reference#cli-flags) 不含 `user`，尽管你早先已接受，该对话框仍可能再次出现。要跳过它，请加上 `user`，例如 `--setting-sources user,project`。

在[非交互模式](https://code.claude.com/docs/en/headless.md)下不显示对话框。

[后台会话](https://code.claude.com/docs/en/agent-view.md)在你的接受记录于用户或托管设置时予以遵循：

* 在没有记录接受的情况下，`claude --bg --permission-mode bypassPermissions` 会被拒绝。请先在交互式会话中接受该对话框。
* 如果 `skipDangerousModePermissionPrompt` 只在 `.claude/settings.local.json` 中设置，后台会话会以[绕过请求被忽略](#bypass-permissions-ignored-in-a-background-session)的状态启动：

  * 由于 `--allow-dangerously-skip-permissions` 被忽略，`bypassPermissions` 被排除在其 `Shift+Tab` 循环之外。
  * 由于 `--permission-mode bypassPermissions` 或 `--dangerously-skip-permissions` 被忽略，会话改为以 Manual 模式启动。

  把 `"skipDangerousModePermissionPrompt": true` 加入 `~/.claude/settings.json`，然后启动新的后台会话。

在 Linux 和 macOS 上，Claude Code 在以 root 或通过 `sudo` 运行时拒绝以 `bypassPermissions` 模式启动：

```text
--dangerously-skip-permissions cannot be used with root/sudo privileges for security reasons
```

在可识别的沙箱内会自动跳过该检查。要在容器中自主运行，请使用 [dev container](https://code.claude.com/docs/en/devcontainer.md) 配置，它以非 root 用户运行 Claude Code。

[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)不会遵循你设置文件中的 `defaultMode: "bypassPermissions"` 或 `"dontAsk"`，因此仓库中签入的设置无法让云会话以绕过权限模式启动。该设置会被静默忽略，会话改为以模式下拉菜单中显示的权限模式启动。云会话提供哪些模式，见[切换权限模式](#switch-permission-modes)。

> [!WARNING]
>
> `bypassPermissions` 对提示注入或意外操作没有任何防护。若要在提示少得多的情况下获得后台安全检查，请改用 [auto 模式](#eliminate-prompts-with-auto-mode)。管理员可以在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中把 `permissions.disableBypassPermissionsMode` 设为 `"disable"` 来阻止此模式。

### 受限模式拒绝 bypassPermissions

Claude Code 在你用 [`--restricted`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动的会话中拒绝 `bypassPermissions`。`--restricted` 需要 Claude Code v2.1.248 或更高版本。如果你看到 `Error: bypassPermissions not supported in restricted mode`，请移除启用 `bypassPermissions` 的标志或设置，例如 `--dangerously-skip-permissions`。要保留 `bypassPermissions`，请改在不带 `--restricted` 或 [`CLAUDE_CODE_RESTRICTED`](https://code.claude.com/docs/en/env-vars#variables) 的情况下启动。

### 后台会话中绕过权限被忽略

这条通知表示[后台会话](https://code.claude.com/docs/en/agent-view.md)在用户或托管设置中找不到你对[绕过权限警告](#bypass-permissions-acceptance)的接受记录，因此忽略了启动时提出的绕过请求：

```text
Bypass permissions was requested at launch and ignored · if that was you, ~/.claude/settings.json needs "skipDangerousModePermissionPrompt": true
```

把 `"skipDangerousModePermissionPrompt": true` 加入 `~/.claude/settings.json`，然后启动新的后台会话。

### `claude agents` 显示交互式会话会跳过的绕过权限警告

如果 [`claude agents`](https://code.claude.com/docs/en/agent-view#dispatch-defaults) 显示了[绕过权限警告](#bypass-permissions-acceptance)，而你的交互式会话会跳过它，请检查 `skipDangerousModePermissionPrompt` 是否设在 `.claude/settings.local.json` 或某个 `--settings` 文件中。交互式会话把那里的该键视为你对警告的接受，而 `claude agents` 不这样认为。无论你是否在那里找到它，都请接受该警告，把该键加入 `~/.claude/settings.json`，也就是 `claude agents` 查找它的地方。

## 受保护路径

一小部分路径存放仓库状态和 Claude 自己的配置，因此每种模式对它们的写入都有自己的规则：

| 模式 | 受保护路径写入 |
| :- | :- |
| `default`、`acceptEdits` | 提示 |
| `plan` | 在可使用[绕过权限](#skip-all-checks-with-bypasspermissions-mode)的交互式终端会话中可被允许。否则，在规划期间 [auto 模式](#eliminate-prompts-with-auto-mode)可用时转给分类器，不可用时提示 |
| `auto` | 转给分类器，由它决定 |
| `dontAsk` | 拒绝 |
| `bypassPermissions` | 允许 |

在用 [`--restricted`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动的会话中（需要 Claude Code v2.1.248 或更高版本），分类器无法批准对受保护路径的写入。

在 [`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockwritesoutsideworkingdirectories) 开启时，Claude Code 在每种权限模式下都拒绝对设置文件的 `Write`、`Edit` 和 `NotebookEdit` 写入。

在把受保护路径写入转给分类器的模式中，当 [符号链接检查](https://code.claude.com/docs/en/permissions.md#symlinks)解析到受保护路径，而 Claude 请求的路径本身不受保护时，该写入会改为提示你。

设置文件中的 [`permissions.allow`](https://code.claude.com/docs/en/permissions#manage-permissions) 规则不会预先批准对受保护路径的写入。安全检查在 Claude Code 评估设置中的 allow 规则之前运行，因此 `~/.claude/settings.json` 或 `.claude/settings.json` 中的 `Edit(.claude/**)` 之类条目不会改变上表按模式给出的结果。在会提示的权限模式下，对项目 `.claude/` 文件夹或 `~/.claude/` 写入的提示可能提供以下会话范围内的选项之一：

* 对于项目的 `.claude/` 文件夹：**Yes, and allow Claude to edit files in this project's .claude folder for this session**（是，并允许 Claude 在本会话中编辑此项目 .claude 文件夹中的文件）
* 对于 `~/.claude/`：**Yes, and allow Claude to edit files in its \~/.claude folder for this session**（是，并允许 Claude 在本会话中编辑其 \~/.claude 文件夹中的文件）

受保护目录：

* `.git`
* `.config/git`
* `.vscode`
* `.idea`
* `.husky`
* `.cargo`
* `.devcontainer`
* `.yarn`
* `.mvn`
* `.claude`，但有少数例外，例如：
  * Claude 自己在 `.claude/worktrees/` 下的 git worktree
  * 当前会话自己在 `~/.claude/plans/` 或你所设 [`plansDirectory`](https://code.claude.com/docs/en/settings-reference#plansdirectory) 中的方案文件
  * [后台会话](https://code.claude.com/docs/en/agent-view.md#where-state-is-stored)自己在 `~/.claude/jobs/<id>/tmp/` 的暂存目录
  * 在未使用 `--restricted` 启动的会话中，位于项目[自动记忆](https://code.claude.com/docs/en/memory.md#storage-location)目录（例如 `~/.claude/projects/<project>/memory/`）的 Markdown 文件
  * 在未使用 `--restricted` 启动的会话中，位于[子代理记忆](https://code.claude.com/docs/en/sub-agents.md#enable-persistent-memory)目录（例如 `.claude/agent-memory/`）的 Markdown 文件
* 你用 [`--plugin-dir`](https://code.claude.com/docs/en/plugins/mods/create#change-a-mod-with-claude) 加载的目录，因为文件变化时 Claude Code 会从该目录重新加载并运行 mod 的代码
* `~/.claude/dev-mods/`，或 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars) 所指向目录中的 `dev-mods/`，Claude 在这里保存[为你编写的 mod](https://code.claude.com/docs/en/plugins/mods/create.md#ask-claude-for-a-mod)

受保护文件：

* `.gitconfig`、`.gitmodules`
* `.bashrc`、`.bash_profile`、`.bash_login`、`.bash_aliases`、`.bash_logout`、`.zshrc`、`.zprofile`、`.zshenv`、`.zlogin`、`.zlogout`、`.profile`、`.envrc`
* `.npmrc`、`.yarnrc`、`.yarnrc.yml`、`.pnp.cjs`、`.pnp.loader.mjs`、`.pnpmfile.cjs`、`bunfig.toml`、`.bunfig.toml`
* `.bazelrc`、`.bazelversion`、`.bazeliskrc`
* `.pre-commit-config.yaml`、`lefthook.yml`、`lefthook.yaml`、`.lefthook.yml`、`.lefthook.yaml`
* `gradle-wrapper.properties`、`maven-wrapper.properties`
* `.devcontainer.json`
* `.ripgreprc`、`pyrightconfig.json`
* `.mcp.json`、`.claude.json`
* `remote-settings.json`，即你组织[服务端托管设置](https://code.claude.com/docs/en/server-managed-settings.md)的已存储副本，以及 Claude Code 与之保存在一起的签名、同步和同意文件，位于 `~/.claude` 或 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars) 所指向的目录
* 你在启动会话时传给 [`--settings`](https://code.claude.com/docs/en/cli-reference#cli-flags)、`--mcp-config` 或 `--agents` 的文件
* 当你的用户、项目或本地[设置文件](https://code.claude.com/docs/en/settings.md#settings-files-and-who-they-affect)本身是符号链接（例如指向某个 dotfiles 仓库）时，它指向的那个文件。在把受保护路径写入转给分类器的模式中，对该文件的写入会改为提示你，即使匹配 allow 规则。如果该文件自身的路径也是某个设置文件的路径，例如另一个文件夹中的 `.claude/settings.json`，则该写入会像其他受保护路径写入一样交给分类器

## 关键路径

关键路径（critical path）是 Claude Code 保护其免遭 `rm` 和 `rmdir` 命令影响的目录，例如文件系统根目录、你的主目录和你的工作目录。Claude Code 在这些命令运行前检查它们，没有任何 [allow 规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)能批准目标被识别为关键路径的命令。该检查可能漏掉某些命令，因此它不能替代[沙箱](https://code.claude.com/docs/en/sandboxing.md)之类的操作系统控制。

关键路径删除是指目标被 Claude Code 识别为关键路径的 `rm` 或 `rmdir` 命令。返回 `"allow"` 的 [`PreToolUse` 钩子](https://code.claude.com/docs/en/permissions#extend-permissions-with-hooks)同样无法批准它。即使在跳过其他提示的权限模式下，allow 规则或 `PreToolUse` 钩子也无法批准它。

> [!WARNING]
>
> 检查漏掉的命令不会得到特殊处理，因此你会话中任何能批准 Bash 命令的机制都能在无提示的情况下批准它。这包括 allow 规则、`bypassPermissions` 模式和沙箱的 [auto-allow 模式](https://code.claude.com/docs/en/sandboxing.md#auto-allow-mode)。该检查只适用于 `rm` 和 `rmdir`，因此其他被批准的命令也能删除关键路径。

无论检查是否识别出某条命令，以下控制都适用：

* **Deny 规则**：匹配该命令的 [deny 规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)会阻止它，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 仍可批准[其中部分调用](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)
* **沙箱**：[沙箱](https://code.claude.com/docs/en/sandboxing.md)由操作系统限制 Bash 命令可写入哪些路径。沙箱中的命令仍能删除你的工作目录
* **严格沙箱模式**：默认情况下，沙箱中的命令可以[在沙箱之外重试](https://code.claude.com/docs/en/sandboxing.md#the-unsandboxed-retry-escape-hatch)，而 allow 规则或 `bypassPermissions` 模式可以在无提示的情况下批准该重试。[严格沙箱模式](https://code.claude.com/docs/en/sandboxing.md#turn-off-the-retry-with-strict-sandbox-mode)会关闭该重试

Claude Code 识别出的删除会怎样[取决于你的权限模式](#critical-path-removals-in-each-permission-mode)。`Remove-Item` 和 `cmd` 的删除内置命令有自己的检查，见 [PowerShell 中的 Remove-Item](#remove-item-in-powershell)。

### 哪些路径属于关键路径

当 `rm` 或 `rmdir` 的目标是以下任何一种时，Claude Code 将其视为关键路径：

* 文件系统根目录
* 顶层目录，即根目录的任何直接子目录，例如 `/usr`、`/etc` 或 `/data`
* 你的主目录。在 Windows 上，其 8.3 短名称也算，例如 `C:\Users\LONGNA~1`
* Windows 驱动器根目录及其顶层目录，例如 `C:\` 和 `C:\Windows`。`\\?\C:\` 和 `\\localhost\C$` 之类的写法算作 `C:\`
* 你的工作目录及其父目录
* 你的附加工作目录及其父目录，但仅当删除是其中一个目录下的 glob 时，例如 `rm -rf <dir>/*`。对目录本身执行 `rm -rf <dir>` 不会触发此检查

对于 `/mnt/c` 或 `/Volumes/USB` 之类的挂载驱动器路径，见[挂载驱动器提示](#the-mounted-drive-prompt)。

对主目录 8.3 短名称的检查，以及对 `\\?\C:\` 和 `\\localhost\C$` 写法的检查，需要 Claude Code v2.1.292 或更高版本。

### 其他算作关键路径的目标

Claude Code 还把以下 `rm` 和 `rmdir` 目标视为关键路径。最后一列说明每一项为何算数。

| 目标 | 示例 | 为何算数 |
| :- | :- | :- |
| 直接位于 shell 变量之下的 glob 或结尾斜杠 | `rm -rf "$DIR"/*` | 当变量为空时，该命令会变成从文件系统根目录删除 |
| 位于 `$1` 或 `$@` 之类位置参数之下、且命令中没有任何内容给它赋值的同一形式 | `rm -rf "$1"/*` | 该命令会展开为从根目录删除 |
| 一个 shell 变量后跟一个常见的顶层目录名，例如 `mnt`、`tmp`、`usr` 或 `Users` | `rm -rf "$TMPDIR/mnt"` | 当变量展开为空时，该命令会删除 `/mnt` |
| 同一命令从 `$(pwd)` 或 `$(git rev-parse --show-toplevel)` 之类打印目录的替换中赋值的变量 | `D=$(pwd); rm -rf "$D"` | 该值可能点名你的工作目录或仓库根目录 |
| 仅为命令替换输出的目标，且 `rm` 为递归 | `rm -rf "$(pwd)"` | Claude Code 无法在命令运行前检查该目标 |
| 关键路径之后的结尾命令替换 | `rm -rf ~/$(cmd)` | Claude Code 检查替换展开为空时会剩下的路径，此处是你的主目录 |
| 仅由反斜杠组成的目标 | `rm -rf "\\"` | Windows 上的 Git Bash 把单个反斜杠读作当前驱动器的根目录，因此该检查在所有平台上都适用 |
| 用 GUID 而非驱动器号指名卷的 Windows 路径 | `rm -rf '\\?\Volume{GUID}\work\build'` | 该路径没有说明它在哪个驱动器上，因此它可能是关键路径。需要 Claude Code v2.1.292 或更高版本 |
| 某些以 `/*` 或 `/*/` 结尾的目标 | `rm -rf logs/*/*`、`rm -rf logs/*/`、`cd logs && rm -rf a/*` | Claude Code 无法在命令运行前判断它们会触达哪些目录 |

要关闭对「仅为命令替换输出」的目标的检查，请在启动 Claude Code 的环境中设置 [`CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT=1`](https://code.claude.com/docs/en/env-vars#variables)。

### 嵌套命令和内联脚本中的删除

Claude Code 还会检查以下结构内部：

* **嵌套命令**：用 `(...)` 的子 shell、用 `{ ...; }` 的花括号组、用 `$(...)` 或反引号的命令替换，或用 `<(...)` 的进程替换。无论关键路径删除位于嵌套形式内部（如 `(rm -rf ~)` 或 `echo "$(rm -rf ~)"`），还是位于同一命令的其他地方，Claude Code 都能找到它。
* **内联脚本**：用 `-c` 传给 `sh`、`bash`、`zsh` 或类似 POSIX shell 的脚本，例如 `bash -c 'rm -rf ~'`。
  * 当脚本用双引号包裹时，调用方的 shell 会在内层 shell 收到脚本前展开其中的变量。在 `find . -name '*.tmp' -exec sh -c "rm -rf \"$1\"/*" _ {} \;` 中，该命令对每个匹配项展开为一次从文件系统根目录的删除，Claude Code 将其视为关键路径删除。
  * 用单引号包裹、把 `$1` 绑定到真实值的脚本，如 `sh -c 'rm -rf "$1"/*' _ {}`，则不会被标记。
  * 如果你看到 `This shell -c script runs rm and could not be checked`，请在批准前阅读该脚本。该命令算作[关键路径删除](#critical-path-removals-in-each-permission-mode)。

要关闭对在 `-c` 脚本中直接键入的关键路径（例如 `~`）的检查，请在启动 Claude Code 的环境中设置 [`CLAUDE_CODE_DISABLE_INLINE_SHELL_RM_PROMPT=1`](https://code.claude.com/docs/en/env-vars#variables)。

### 改写被标记的命令

如何改写命令使其通过检查，取决于它使用了[其他目标](#other-targets-that-count-as-critical-paths)中的哪一种：

* **变量（如 `$DIR`）之下的 glob 或结尾斜杠**：为每次展开加保护，使 shell 在变量未设置或为空时报错停止，例如 `rm -rf "${DIR:?}"/*`，或使用字面路径。所有展开都这样保护的删除会通过此检查，因此在 `bypassPermissions` 模式下它会无提示地运行，除非另有[关键路径](#critical-paths)检查将其标记。
* **通常已设置的变量（如 `$HOME`）之下的 glob 或结尾斜杠**：使用字面路径。
* **从打印目录的替换中赋值的变量**：使用字面路径。`"${D:?}"` 保护无法解除此检查，因为该变量并不为空。
* **仅为命令替换输出的目标**：先单独运行该替换，然后删除它打印出的字面路径。提示会告诉 Claude 这样做。

对于变量之下的 glob 或结尾斜杠，提示会点名被标记的 `rm`，并说明如何改写才能通过检查。

### `Dangerous rm operation not ruled out` 提示

完整的理由如下：

```text
Dangerous rm operation not ruled out — the shell may read this command differently than it was parsed
```

这一理由表示 shell 可能以不同于 Claude Code 的方式解读该命令，因此删除可能位于未被检查的部分，即使命令中并没有 `rm`。在 `auto` 或 `bypassPermissions` 模式下，带这句话的拒绝来自同一项检查：

```text
This command could not be checked for dangerous rm operations: the shell may read it differently than it was parsed.
```

你会得到与[你所在权限模式下](#critical-path-removals-in-each-permission-mode)关键路径删除相同的提示或拒绝，包括 `bypassPermissions`，不过你可以在 `bypassPermissions` 模式下[关闭该提示](#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode)。你无法用 `Bash` 或 `Bash(*)` allow 规则、沙箱 [auto-allow 模式](https://code.claude.com/docs/en/sandboxing.md#auto-allow-mode)，或返回 `"allow"` 的 `PreToolUse` 钩子批准该命令。请阅读该命令，然后批准提示，或在被拒绝后在你自己的 shell 中运行它。

### 挂载驱动器提示

在 macOS、Linux 和 WSL 上，当递归 `rm` 针对列出的[挂载驱动器路径](#paths-that-get-the-mounted-drive-prompt)（例如 `/mnt/c` 或 `/Volumes/USB/build`）时，会出现挂载驱动器提示。其理由为 `Dangerous rm operation on mounted drive path: <path>`。`/*` 目标无需递归标志也会得到该提示，因为 Claude Code 把 `rm /Volumes/USB/build/*` 读作删除 `/Volumes/USB/build`。

即使有针对 `rm` 的 allow 规则，Claude Code 也会把该命令当作[关键路径删除](#critical-paths)处理：[取决于你的权限模式](#critical-path-removals-in-each-permission-mode)，要么提示要么拒绝。批准该提示可让 `rm` 运行，或[关闭该提示](#turn-off-the-mounted-drive-prompt)。

#### 会得到挂载驱动器提示的路径

把递归 `rm` 或 `/*` 删除的目标与以下路径形式对照，其中 `<drive>`、`<name>` 等每个占位符代表恰好一个路径段：

| 位于 | 会得到提示的路径形式 | 示例 |
| :- | :- | :- |
| `/Volumes` | `/Volumes/<drive>`、`/Volumes/<drive>/<name>` | `/Volumes/USB`、`/Volumes/USB/build` |
| `/System/Volumes` | `/System/Volumes`、`/System/Volumes/<volume>`、`/System/Volumes/<volume>/<name>` | `/System/Volumes/Data` |
| `/media` | `/media/<user>`、`/media/<user>/<drive>`、`/media/<user>/<drive>/<name>` | `/media/alex` |
| `/run/media` | `/run/media`、`/run/media/<user>`、`/run/media/<user>/<drive>`、`/run/media/<user>/<drive>/<name>` | `/run/media/alex/USB/build` |
| `/mnt` | `/mnt/<name>`，以及在 WSL 的 `/mnt/c` 这类单字母挂载下的 `/mnt/<letter>/<name>` | `/mnt/data`、`/mnt/c/Users` |

对 `/Volumes`、`/media` 或 `/mnt` 本身执行递归或非递归 `rm` 时，你看到的是[关键路径](#which-paths-are-critical)理由 `Dangerous rm operation on critical path: <path>`。

相对目标从你的工作目录算起，因此在 `/Volumes/USB` 中工作时执行 `rm -rf build` 针对的是 `/Volumes/USB/build`，会得到该提示。

#### 关闭挂载驱动器提示

要让[其他原因引起的提示](#removals-that-still-prompt-with-the-mounted-drive-prompt-off)仍然保留、同时不再收到挂载驱动器提示，请在启动 Claude Code 时把 [`CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT=1`](https://code.claude.com/docs/en/env-vars#variables) 放在其环境中。例如，在[你的 shell](https://code.claude.com/docs/en/env-vars.md#set-variables-in-your-shell)中设置该变量并从那里启动 `claude`：

```bash
export CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT=1
claude
```

在以这种方式启动的会话中，对 `/Volumes/USB` 之类的整个驱动器以及[列出的其他路径](#paths-that-get-the-mounted-drive-prompt)，挂载驱动器提示会停止出现。如果你允许 `Bash(rm *)`、使用 Manual 模式并在 `/Volumes/USB` 中工作，那么 `rm -rf build` 会无提示地运行。

仍然显示 `Dangerous rm operation on mounted drive path` 的提示意味着该变量没有到达会话：

* **变量放在设置文件中**：无论哪种设置文件，Claude Code 都[忽略设置文件 `env` 块中的该变量](https://code.claude.com/docs/en/settings-reference#variables-claude-code-ignores-in-env)，因此请改在启动 `claude` 的地方设置它
* **会话启动时没有该变量**：请从已设置该变量的环境中重新启动 `claude`，因为运行中的会话不会接收它

#### 关闭挂载驱动器提示后仍会提示的删除

在 Manual 模式且有针对 `rm` 的 allow 规则时，对挂载驱动器路径执行 `rm` 仍可能提示，但不带 `Dangerous rm operation on mounted drive path` 理由：

* **目标在你的工作目录之外**：在 `/Volumes/USB/project` 中工作时执行 `rm -rf /Volumes/USB/other` 会提示。要停止该提示，请[把一个包含该目标的目录](https://code.claude.com/docs/en/permissions.md#working-directories)加入会话
* **目标含 `*`**：`rm -rf build/*` 会提示。批准该提示以运行命令，或让 Claude 逐个点名目标而不使用 `*`
* **目标是关键路径**：`/mnt` 本身和你的工作目录本身仍属[关键路径](#which-paths-are-critical)，因此对其中任何一个执行 `rm -rf` 都会提示。批准该提示即可让 `rm` 运行

### 各权限模式下的关键路径删除

Claude Code 对关键路径删除的处理取决于你的权限模式：

| 模式 | 结果 |
| :- | :- |
| `default`、`acceptEdits` | 请你批准 |
| `plan` | 请你批准。当[分类器在规划期间审查命令](#analyze-before-you-edit-with-plan-mode)且没有可用的绕过权限时，按 `auto` 模式处理 |
| `auto` | 在终端中请你批准，并带[时间限制](#time-limits-and-denials-in-auto-and-bypasspermissions-modes)。其他位置则拒绝 |
| `dontAsk` | 拒绝 |
| `bypassPermissions` | 在终端中，在时间限制结束前请你批准。其他位置见[各地会发生什么](#time-limits-and-denials-in-auto-and-bypasspermissions-modes) |

如果显式的 [ask 规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)匹配该命令，Claude Code 会改为询问你，即使在 `auto` 模式下也不设时间限制。在会询问的模式中，[`PermissionRequest` 钩子](https://code.claude.com/docs/en/hooks#permissionrequest)可以回答该提示。

要在 `bypassPermissions` 模式下无提示地运行这些删除，见[关闭关键路径删除提示](#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode)。

### auto 和 bypassPermissions 模式下的时间限制与拒绝

在 `auto` 和 `bypassPermissions` 模式下，关键路径删除的终端提示会显示两分钟倒计时：

* 如果倒计时在你回答前结束，Claude Code 会拒绝该命令并告诉 Claude 该怎么做，使无人值守的会话继续工作。
* 提示打开时按任意键可停止倒计时，让提示继续等待你的回答。
* 在一个会话中，三次这样的提示未获回答而超时后，Claude Code 不再显示它们，并立即拒绝之后的关键路径删除。发送新消息会重新开始计数。

该时间限制在 Claude Code v2.1.281 及更高版本中适用，终端之外的 `auto` 模式拒绝也是如此。

在终端之外，你不会得到该提示：

| 位置 | `auto` | `bypassPermissions` |
| :- | :- | :- |
| [VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)的聊天面板 | 拒绝 | 拒绝，除非 [`PermissionRequest` 钩子](https://code.claude.com/docs/en/hooks#permissionrequest)允许它 |
| [桌面应用](https://code.claude.com/docs/en/desktop.md) | 拒绝 | 拒绝，除非 `PermissionRequest` 钩子允许它 |
| [`-p` 运行](https://code.claude.com/docs/en/headless)或 [Agent SDK 会话](https://code.claude.com/docs/en/agent-sdk/permissions.md) | 拒绝 | 由你的 [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags) 或 [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/user-input#handle-tool-approval-requests)决定。两者都没有时，或在 [`--permission-prompts none`](https://code.claude.com/docs/en/headless#turn-off-permission-prompts-in-unattended-runs) 下，拒绝，除非 `PermissionRequest` 钩子允许它。若想改为无提示地运行这些删除，见[关闭关键路径删除提示](#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode) |

无论删除在哪里被拒绝，你都可以阅读完整命令并在自己的 shell 中运行它。

要改变各模式下的结果，把 [`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1`：

* **`bypassPermissions`**：终端提示没有时间限制，VS Code 聊天面板会询问你
* **`auto`**：由[分类器](#eliminate-prompts-with-auto-mode)决定，适用于终端、VS Code 聊天面板、`-p` 运行和 Agent SDK 会话

请在启动 Claude Code 的环境中设置它，例如你的 shell 或 SDK 的 `env` 选项，而不是在 Claude Code 设置文件中。对于聊天面板，请把它加入 VS Code 自己的用户 `settings.json` 中的 [`claudeCode.environmentVariables`](https://code.claude.com/docs/en/vs-code#extension-settings)，然后开始新对话：

```json
{
  "claudeCode.environmentVariables": [
    { "name": "CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT", "value": "1" }
  ]
}
```

### 在 bypassPermissions 模式下关闭关键路径删除提示

要在 `bypassPermissions` 模式下无提示地运行针对[关键路径](#critical-paths)的 Bash `rm` 和 `rmdir` 命令，请在启动 Claude Code 时把 [`CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1`](https://code.claude.com/docs/en/env-vars#variables) 放在其环境中。这需要 Claude Code v2.1.311 或更高版本。Claude Code 只从启动环境读取该变量，并[忽略设置文件 `env` 块中的它](https://code.claude.com/docs/en/settings-reference#variables-claude-code-ignores-in-env)。例如，在[你的 shell](https://code.claude.com/docs/en/env-vars.md#set-variables-in-your-shell)中设置它并从那里启动 `claude`：

> [tab] macOS、Linux、WSL
>
> ```bash
> export CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1
> claude --permission-mode bypassPermissions
> ```

> [tab] Windows PowerShell
>
> ```powershell
> $env:CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS = "1"
> claude --permission-mode bypassPermissions
> ```

> [tab] Windows CMD
>
> ```batch
> set CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1
> claude --permission-mode bypassPermissions
> ```

> [!WARNING]
>
> 设置该变量后，你会失去针对破坏性删除的安全提示：`rm -rf ~` 之类的命令可以在不询问你的情况下运行。只在你承受得起内容丢失的[隔离环境](#skip-all-checks-with-bypasspermissions-mode)中设置它。

删除只在 `bypassPermissions` 模式本身中无提示运行，在 plan 模式下不行，且只针对关键路径检查在 Bash 和 [Monitor](https://code.claude.com/docs/en/tools-reference.md#monitor-tool) 工具中标记的内容。这包括 Claude Code 无法完全解析的命令，它们也会无提示运行。

#### 关于关键路径删除提示的启动通知

要检查 `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS` 是否生效，请阅读 Claude Code 在启动时打印的那一行。在 `-p` 运行中，它位于 stderr。在 Agent SDK 应用中，传入 [`stderr` 选项](https://code.claude.com/docs/en/agent-sdk/typescript#options)以读取它。该行是以下之一：

* **`is set, so dangerous rm commands can run without a prompt`**：一旦托管设置和插件钩子加载完毕，删除就可以无提示运行。如果删除仍会收到提示或被拒绝，见[关键路径删除提示为何仍然开启](#why-the-critical-path-removal-prompt-stays-on)
* **`has no effect in this session`** 或 **`has no effect on dangerous rm commands in this session`**：删除在整个会话中保持通常的提示或拒绝。要改变这一点，请在[关键路径删除提示为何仍然开启](#why-the-critical-path-removal-prompt-stays-on)下找到你的情况
* **`has no effect while the Windows registry cannot be read for managed settings`**：删除保持通常的提示或拒绝；如果之后读取注册表成功，该变量无需重启即可生效。如果删除仍会收到提示或被拒绝，见[关键路径删除提示为何仍然开启](#why-the-critical-path-removal-prompt-stays-on)

缺少这一行并不意味着提示是开启的：没有 `stderr` 选项的 Agent SDK 应用看不到这一行，而删除仍可能无提示运行。除此之外，请确认你在启动环境中设置了该变量、会话[能进入 `bypassPermissions` 模式](#skip-all-checks-with-bypasspermissions-mode)，且 `claude` 不在另一个会话内部。有些会话[启动时没有该变量](#why-the-critical-path-removal-prompt-stays-on)。

如果你看到其中某一行却没有设置该变量，请找出它被设置的位置（例如你的 shell 配置文件）并移除它。

#### 关键路径删除提示为何仍然开启

如果 `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS` 没有效果，删除仍会得到[通常的提示或拒绝](#critical-path-removals-in-each-permission-mode)，请检查以下原因：

* **其他机制处理权限提示**：一个 [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags)，或一个没有 [`--permission-prompts none`](https://code.claude.com/docs/en/headless#turn-off-permission-prompts-in-unattended-runs) 的 Agent SDK [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/user-input)，一个带任意匹配器的 [`PermissionRequest` 钩子](https://code.claude.com/docs/en/hooks#permissionrequest)，或一个处理该事件的 [mod](https://code.claude.com/docs/en/plugins/mods/events.md#hook-the-settings-hook-events)。请移除该钩子、mod、工具或回调并重启 `claude`
* **[VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)的聊天面板或[桌面应用](https://code.claude.com/docs/en/desktop.md)运行该会话**：改为在终端中启动 `claude`，例如 IDE 的集成终端
* **有规则覆盖 Bash、Edit 或 Read**：一条针对这些工具之一的 [deny 或 ask 规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)，在启动时或 Claude Code 在会话期间读到它时起作用，即使你后来移除它。请移除该规则并重启 `claude`。要排除某个工具，请改用 [`--tools`](https://code.claude.com/docs/en/cli-reference#cli-flags) 而不是 deny 规则
* **[`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) 处于开启状态**：请从每个把它设为 `true` 的设置文件中移除该设置，然后重启 `claude`
* **`claude` 运行在另一个会话内部**：从会话的 Bash 工具或钩子启动的 `claude`，即使命令行上带该变量也是如此。请从你自己的 shell 启动 `claude`。不要把这一嵌套会话限制当作安全边界
* **`PreToolUse` 钩子对删除回答 `ask`**：更改该钩子的返回值
* **Claude Code 替你启动会话**：[后台会话](https://code.claude.com/docs/en/agent-view.md)、分屏面板中的 [agent team](https://code.claude.com/docs/en/agent-teams.md) 队友，以及 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 服务器创建的会话都在没有该变量的情况下启动。请从你自己的 shell 启动 `claude`
* **无法读取托管设置**：Claude Code 尚未成功读取你的[托管设置](https://code.claude.com/docs/en/managed-settings.md)来源。如果服务端托管设置持续加载失败，见[远程托管设置加载失败](https://code.claude.com/docs/en/errors.md#remote-managed-settings-failed-to-load)。对于注册表查询之外的任何其他失败，请让管理该来源的人修复它
* **无法查询 Windows 注册表**：在 Windows 和 WSL 中，该变量需要注册表给出答复，即使 [WSL 并不用它来读取设置](https://code.claude.com/docs/en/settings-reference.md#wslinheritswindowssettings)。在非英文 Windows、关闭互操作的 WSL，或运行在 WSL2 内核的容器中，该查询可能整个会话都失败。如果互操作已关闭，请打开它。否则，请自己运行这些删除

### PowerShell 中的 Remove-Item

当你启用 [PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)时，Claude Code 会给 `Remove-Item` 和 `cmd` 内置命令 `rd`、`rmdir`、`del`、`erase` 各自独立的检查，与 `rm` 的关键路径列表分开。对于 `Remove-Item`，结果取决于目标，第一条匹配的情况生效：

* **系统路径**：文件系统根目录及其顶层目录、驱动器根目录及其顶层目录，以及你的主目录。Claude Code 在每种模式下都拒绝该命令，且不询问你。
* **通配符**：裸 `*`，或以 `/*`、`\*` 结尾的任何目标，包括 `$dir/*` 之类位于 shell 变量之下的 glob。Claude Code 在每种模式下都拒绝该命令，不询问你，且是在[分类器](#eliminate-prompts-with-auto-mode)看到它之前。
* **你的工作目录或其父目录之一，带 `-Recurse`**：Claude Code 像处理任何在你权限模式下需要批准的命令那样处理它，因此在会询问的模式中询问你，在 `auto` 模式下交给分类器，在 `dontAsk` 模式下拒绝。`bypassPermissions` 模式跳过此检查。

当 Claude 通过 `cmd` 运行 `rd`、`rmdir`、`del` 和 `erase`（例如 `cmd /c rd /s /q C:\Users`）时，系统路径的情况同样适用。默认情况下，Claude Code 在每种模式下都拒绝这样的命令，且不询问你。这项 `cmd` 检查需要 Claude Code v2.1.283 或更高版本。

判断 `cmd` 目标时，Claude Code 把跟在字面文本之后的 PowerShell 变量视为空。这使 `cmd /c rd /s /q "C:\$name"` 成为对 `C:\` 的删除，因此它也会被拒绝。结尾通配符按它清空的文件夹计算，因此 `cmd /c del /q C:\*` 会被拒绝，而项目中的 `cmd /c del /q dist\*` 不会。

要关闭 `cmd` 检查，请在启动 Claude Code 的环境中设置 [`CLAUDE_CODE_DISABLE_POWERSHELL_CMD_RM_DENY=1`](https://code.claude.com/docs/en/env-vars#variables)。Claude Code 忽略设置文件 `env` 块中的该变量。对系统路径执行 `Remove-Item` 无论如何都仍会被拒绝。

## 另见

* [权限](https://code.claude.com/docs/en/permissions.md)：allow、ask 和 deny 规则；托管策略
* [配置 auto 模式](https://code.claude.com/docs/en/auto-mode-config.md)：告诉分类器你的组织信任哪些基础设施
* [钩子](https://code.claude.com/docs/en/hooks.md)：通过 `PreToolUse` 和 `PermissionRequest` 钩子实现自定义权限逻辑
* [安全](https://code.claude.com/docs/en/security.md)：防护措施和最佳实践
* [沙箱](https://code.claude.com/docs/en/sandboxing.md)：为 Bash 命令提供文件系统和网络隔离
* [非交互模式](https://code.claude.com/docs/en/headless.md)：用 `-p` 标志运行 Claude Code
