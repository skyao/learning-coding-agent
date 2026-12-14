---
title: "管理会话"
linkTitle: "会话管理"
date: 2026-12-02
originalTitle: "Manage sessions"
sourceUrl: "https://code.claude.com/docs/en/sessions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [上下文工程, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：会话是与项目目录绑定的已保存对话，Claude Code 在工作时持续以 JSONL 形式保存到 `~/.claude/projects/<project>/<session-id>.jsonl`。恢复入口包括 `claude --continue`、`claude --resume`（可带名称、会话 ID 或转录文件路径）、`claude --from-pr <number>` 和会话内的 `/resume`；恢复时还原对话历史、模型、权限模式和进行中的目标，后台 Bash 和 monitor 任务不会恢复。`/branch` 或 `--fork-session` 复制对话得到分支，原会话保持不变；两个终端同时恢复同一会话会写入同一份转录，可能丢失消息。上下文管理命令为 `/clear`、`/compact` 和 `/context`，`/export` 导出对话文本，转录默认保留 30 天，可通过 `cleanupPeriodDays` 修改。

**保留理由**：说明会话持久化格式、恢复时还原的状态范围、分支机制和转录保留策略，用于研究会话状态与上下文管理的产品实现。

---

管理会话

> 命名、恢复、分支和切换 Claude Code 对话。涵盖 `--continue`、`--resume`、`--from-pr`、`/resume` 选择器、会话命名、导出转录，以及转录的存储位置。

[会话（session）](https://code.claude.com/docs/en/glossary.md#session)是与项目目录绑定的已保存对话。Claude Code 在你工作时把它保存在本地，因此你可以从上次离开的地方恢复、分支出另一条路径来尝试不同做法，或在任务之间切换。

[桌面应用](https://code.claude.com/docs/en/desktop.md#work-in-parallel-with-sessions)、[claude.ai/code](https://code.claude.com/docs/en/claude-code-on-the-web.md) 和 [VS Code 扩展](https://code.claude.com/docs/en/vs-code.md#resume-past-conversations)各自维护自己的会话列表，桌面应用还可以[恢复 CLI 会话](https://code.claude.com/docs/en/desktop.md#coming-from-the-cli)。本页介绍 CLI。

## 恢复会话

会话会在你工作时持续保存到[本地转录文件](#export-and-locate-session-data)，因此退出或运行 `/clear` 之后你都能回到某个会话。可使用以下入口：

| 命令 | 作用 |
| :- | :- |
| `claude --continue` | 重新打开当前目录中最近的会话 |
| `claude --resume` | 打开[会话选择器](#use-the-session-picker) |
| `claude --resume <name>` | 直接恢复指定名称的会话 |
| `claude --resume <session-id>` | 恢复[该 ID 对应的会话](#resume-by-session-id-or-name) |
| `claude --resume <transcript-path>` | 恢复存储在该绝对路径的 `.jsonl` [转录文件](#where-transcripts-are-stored)中的会话 |
| `claude --from-pr <number>` | 打开会话选择器，筛选出与该拉取请求关联的会话 |
| `/resume` | 在活动会话内切换到另一个会话 |

### 恢复正在运行的后台会话

当你用 `claude --resume` 或 `/resume` 恢复的对话属于一个仍在运行的[后台会话（background session）](https://code.claude.com/docs/en/agent-view.md)时，Claude Code 会打开正在运行的会话本身。如果命令行带 `--bg`，恢复则改为一次[后台派发](https://code.claude.com/docs/en/agent-view.md#from-your-shell)。在 v2.1.285 之前，Claude Code 会拒绝，并提示你用 `claude attach <id>` 打开该会话，或先用 `claude stop <id>` 停止它。

* **从 shell 中**：`claude --resume <session>` 在同一终端对该会话运行 [`claude attach`](https://code.claude.com/docs/en/agent-view#attach-to-a-session)，而不是自行加载转录。你在命令行传入的提示词（如 `claude --resume <session> "check the tests too"`）会先作为该会话的下一轮发送，Claude Code 在附加之前打印 `Sent your prompt to the background session (<id>); opening it…`。在终端输入 `claude -p --resume <session> "prompt"` 效果相同，因此 `-p` 不会让这次运行保持非交互。

  当命令行包含以下任何一项时，Claude Code 不会打开该会话：

  * 被管道或重定向的输入或输出
  * 配置会话的标志，如 `--permission-mode`、`--model` 或 `--settings`
  * 读取输出的标志，如 `--output-format json` 或 `--json-schema`
  * 限制或回退本次运行的标志，如 `--max-turns` 或 `--max-budget-usd`

  出现上述任一情况，或[代理视图被关闭](https://code.claude.com/docs/en/agent-view.md#turn-off-agent-view)时，Claude Code 什么都不发送，以状态 1 退出，并打印该会话正在后台运行，以及可打开它的 `claude attach <id>` 命令；若无法确定 ID，则提示你去 `claude agents` 中查找。加上 `--fork-session` 可改为恢复该对话的副本。若想在自己拥有的会话中继续该对话本身并应用你的标志，可运行 `claude stop <id>`，然后重复该命令。

  以 `/` 或 `!` 开头的提示词不会发送；会话正在等待你回答某个问题时，任何提示词也不会发送。这两种情况下 Claude Code 都不会打开该会话，消息中会包含 `Your prompt was not sent to it` 及原因。
* **在会话内部**：`/resume` 把你当前的对话移到后台，并把这个终端附加到正在运行的会话，打印 `Opening "<title>", running in the background (<id>)`。在空提示符上按 `←` 可返回代理视图，那里也会列出你离开的对话。当前对话无法移到后台时（例如你已附加到某个后台会话，或会话持久化已关闭），`/resume` 会打印应运行的 `claude attach` 命令。

### 恢复的会话会还原什么

当 Claude Code 从转录中加载对话时，恢复的会话会连同其中保存的状态一起还原对话：

* 对话历史：消息、工具调用和结果。如果该会话被[压缩](https://code.claude.com/docs/en/context-window.md#what-survives-compaction)过，对话会从一个 `Conversation compacted` 行处打开。Claude 从上次压缩的摘要、该次压缩遗留的未摘要消息以及此后的每条消息继续。上次压缩已摘要的消息不会再次加载。
* 模型：使用 `claude --resume` 或 `--continue` 时，会话按它原先使用的模型继续，[恢复会话使用哪个模型](https://code.claude.com/docs/en/model-config.md#which-model-a-resumed-session-uses)中列出的情况除外。
* 权限模式（permission mode）：如果你在终端用 `claude --continue`、`claude --resume <session-id>` 或 `claude --resume <name>`（名称恰好匹配一个会话）恢复且不带 `-p`，Claude Code 会还原该会话当时所在的权限模式，[恢复时的权限模式](#permission-mode-on-resume)中列出的情况除外，该节也涵盖会话选择器、`/resume` 以及用 `claude -p` 恢复。传入 `--permission-mode` 或 `--dangerously-skip-permissions` 可覆盖还原的模式。
* 活动目标：会话结束时仍处于活动状态的[目标](https://code.claude.com/docs/en/goal.md#resume-with-an-active-goal)会延续。
* 会话级定时任务：会还原，有[例外](https://code.claude.com/docs/en/scheduled-tasks.md#limitations)。后台 Bash 和 monitor 任务不会还原。
* 后台工作：随上一个进程结束的[后台子代理（subagent）](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)、后台 Bash 命令或[工作流](https://code.claude.com/docs/en/workflows.md)会在恢复的转录中显示为一条未完成的说明。Claude Code 不会从这些说明开始一轮；Claude 会在你下一次输入提示词时读到它们。

#### 恢复时需要重新传入的标志

> [!NOTE]
>
> 在[后台会话](https://code.claude.com/docs/en/agent-view.md#what-persists-across-restarts)运行期间重新打开它，或在它停止后用 `--bg` 按完整会话 ID 恢复它时，不要重复传入启动标志。这两种情况下，会话会保留其标志。

对于其他任何 `claude --continue` 或 `claude --resume`，要重新传入[标志](https://code.claude.com/docs/en/cli-reference.md#cli-flags)（例如下列这些），因为 Claude Code 不会还原它们：

* **MCP 服务器**：`--mcp-config`
* **插件**：`--plugin-dir`
* **目录**：`--add-dir`，例如 `claude --continue --add-dir ../shared`。对用 `/add-dir` 添加的目录也要用 `--add-dir`。
* **额外设置**：`--settings`
* **回退模型**：`--fallback-model`
* **工具访问**：`--tools`、`--allowedTools`、`--disallowedTools`

关于 `--system-prompt` 和 `--append-system-prompt`，见[恢复对话中的系统提示词标志](https://code.claude.com/docs/en/cli-reference.md#system-prompt-flags-in-resumed-conversations)。

#### 恢复时的权限模式

Claude Code 以哪个权限模式启动恢复的会话，取决于你如何恢复。下列情况适用于 Claude Code 从转录加载对话的情形；如果你改为[打开仍在运行的后台会话](#resume-a-running-background-session)，该会话会保留它当前所在的权限模式。

* 终端：`claude --continue`、`claude --resume <session-id>` 或 `claude --resume <name>`（名称恰好匹配一个会话）且不带 `-p`。Claude Code 会还原该会话当时所在的权限模式，下表中列出的情况除外。传入 `--permission-mode` 或 `--dangerously-skip-permissions` 可覆盖还原的模式。
* 非交互：`claude -p --resume` 或 `claude -p --continue`。Claude Code 以新的 `claude -p` 运行会采用的权限模式启动本次运行，但以计划模式（plan mode）结束的会话在[下列条件](#resume-in-plan-mode-with-p)下仍以计划模式恢复。
* VS Code：扩展的对话面板。该表只涵盖以计划模式结束的对话；其余情况见[恢复过去的对话](https://code.claude.com/docs/en/vs-code.md#resume-past-conversations)。
* 启动时的会话选择器：你从[会话选择器](#use-the-session-picker)中选择的会话，无论你是单独用 `claude --resume`、`claude --from-pr` 打开它，还是用匹配多个会话的名称打开。Claude Code 以同一命令行启动新会话会采用的权限模式启动该会话，但以计划模式结束的会话以计划模式恢复。如果你传入 `--permission-mode`、`--dangerously-skip-permissions` 或 `--fork-session`，Claude Code 不会还原计划模式。不会还原其他任何已存储的权限模式。
* 会话内的 `/resume`，带或不带参数：你切换到的对话按当前会话所在的权限模式继续，但以计划模式结束的对话以计划模式恢复，即使你启动 Claude Code 时带了 `--permission-mode` 或 `--dangerously-skip-permissions`。如果该对话在本次 Claude Code 运行中此前已经打开过（例如你启动时所在的对话，或用 `/clear`、`/resume` 离开的对话），则改为按你当前的权限模式继续。

如果[拒绝规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)移除了 [`ExitPlanMode`](https://code.claude.com/docs/en/tools-reference) 工具，或 [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) 已开启，Claude 就无法提交计划供批准，因此 Claude Code 不会还原计划模式。会话以同一命令行启动新会话会采用的权限模式启动。使用 `/resume` 时，对话按你当前的权限模式继续。

在非交互和 VS Code 路径上还原计划模式需要 Claude Code v2.1.246 或更高版本。每一行给出会话结束时所处的权限模式、你通过终端、非交互和 VS Code 中的哪条路径恢复，以及 Claude Code 启动恢复会话时采用的权限模式。

| 会话结束于 | 恢复方式 | 恢复后的权限模式 |
| :- | :- | :- |
| `bypassPermissions` | 终端 | 新会话会采用的权限模式。要再次[绕过权限](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)，可在启动时用它的某个启动标志或[用户设置、`--settings` 或托管设置](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode)中的 `permissions.defaultMode: "bypassPermissions"` 启用 |
| `plan` | 终端 | 计划模式。使用 `--fork-session` 时为新会话会采用的权限模式 |
| `plan` | 终端，当拒绝规则移除 `ExitPlanMode` 或 `permissions.denyInsteadOfPrompting` 已开启 | 新会话会采用的权限模式 |
| `auto` | 终端 | `auto`，仅当你的账户仍满足 [auto 模式要求](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) |
| 手动 | 终端 | 当新会话会按[内置默认值](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in)以 auto 模式启动时为手动。当设置文件中的 `defaultMode` [生效](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in)时，Claude Code 改为以该模式启动恢复的会话 |
| `plan` | 非交互，在[下列条件](#resume-in-plan-mode-with-p)下 | 计划模式 |
| 任意模式 | 非交互，其他任何情况 | 新的 `claude -p` 运行会采用的权限模式 |
| `plan` | VS Code | 计划模式，[VS Code 页面上的例外](https://code.claude.com/docs/en/vs-code.md#resume-past-conversations)除外 |

##### 用 `-p` 恢复计划模式

`claude -p --resume` 或 `claude -p --continue` 运行只有在以下条件全部成立时才以计划模式恢复：

* 你传入 [`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags) 且不传 [`--permission-prompts none`](https://code.claude.com/docs/en/headless#turn-off-permission-prompts-in-unattended-runs)，以便 Claude Code 能提交计划供批准
* [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting) 未开启
* 你不传 `--permission-mode` 或 `--dangerously-skip-permissions`
* 你不传 `--fork-session`
* 本次运行不是通过[通道（channels）](https://code.claude.com/docs/en/channels.md)启动
* 没有[拒绝规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)移除 `ExitPlanMode` 工具

### 「Resume this conversation?」对话框

如果你在恢复会话时看到「Resume this conversation?」对话框，它的估算值是保存的对话本身会占用你 5 小时使用限额的份额。该估算不计入你已使用的部分。

在 Pro、Max 和 Ultra 套餐上，当你[长时间中断之后](https://code.claude.com/docs/en/prompt-caching.md#resuming-a-session)或在其他模型上恢复一段长对话时，该对话框可能出现。估算的使用量在你点击 **Resume** 后发送第一条消息时才产生，而不是在你选中它时。请根据你下一个任务是否仍需要这段保存的对话来选择：

* **Resume**：在保存的对话中继续工作。
* **Start a new conversation**：切换到不需要这段保存对话的工作。之后要重新打开它，在提示符处运行 [`/resume`](#use-the-session-picker)。该估算不适用于你在新对话中的第一条消息。如果该选项说明 Claude 可以查找这段对话，你在新对话中仍可引用早先的工作。

### 会话选择器的查找范围

Claude Code 按项目目录存储会话。默认情况下，会话选择器显示：

* 来自当前工作树（worktree）的会话，包括[后台会话](https://code.claude.com/docs/en/agent-view.md)，它们在列表中标记为 `bg`
* 在其他地方启动、但用 `/add-dir` 添加了当前目录的会话

用 `Ctrl+W` 扩大到该仓库的所有工作树，或用 `Ctrl+A` 扩大到本机上的每个项目。

#### `/loop`、`-p`、Agent SDK 和后台会话

第一条提示词是 [`/loop`](https://code.claude.com/docs/en/scheduled-tasks#run-a-prompt-repeatedly-with-%2Floop) 命令的会话不会出现在选择器中，`claude --continue` 也会跳过它们。之后在对话中运行 `/loop` 不会隐藏该会话。

Claude Code 会把用 [`claude -p`](https://code.claude.com/docs/en/headless) 或 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 创建的会话排除在会话选择器和 `claude --continue` 之外。你仍可把会话 ID 传给 `claude --resume <session-id>` 来恢复其中一个。运行 [`claude -p --continue`](https://code.claude.com/docs/en/headless#continue-conversations) 时，Claude Code 会包含 `-p`、SDK 和 `/loop` 会话。

`claude --continue` 会打开已结束的[后台会话](https://code.claude.com/docs/en/agent-view.md)，但不会打开仍在运行的；打开已结束的后台会话需要 Claude Code v2.1.257 或更高版本。如果你最近的对话是你[移到后台](https://code.claude.com/docs/en/agent-view.md#send-the-session-to-the-background)且仍在那里运行的会话，Claude Code 会以 `Your most recent conversation is running in the background` 及该会话的 ID 退出。从 [`claude agents`](https://code.claude.com/docs/en/agent-view#attach-to-a-session) 附加到该会话，或运行 `claude --resume` 选择另一个。

#### 其他工作树和项目中的会话

当你从同一仓库的另一个工作树中选择会话时，Claude Code 会在原位置恢复它；当该会话自己的工作树已不存在时，Claude Code 会[在当前目录中恢复它](https://code.claude.com/docs/en/worktrees.md#resume-a-worktree-session)。当你从无关的项目中选择会话时，Claude Code 改为把一条 `cd` 和恢复命令复制到你的剪贴板。如果该项目的目录已不存在，Claude Code 会在当前目录中恢复该会话，而不是复制一条会失败的 `cd` 命令。

用 [`/cd`](https://code.claude.com/docs/en/commands) 移动会话会把它迁移到新目录的项目存储中，因此之后它会出现在该目录的选择器里。

#### 按会话 ID 或名称恢复

你可以在任何目录运行 `claude --resume <session-id>`，因此可以恢复在其他地方启动或用 [`/cd`](https://code.claude.com/docs/en/commands) 移动过的会话。Claude Code 按以下顺序查找该 ID：

1. 当前项目目录及其 git 工作树
2. 本机上的其他每个项目

跨项目搜索只有在恰好一个其他项目存有包含该 ID 消息的转录时才解析出该 ID，因此手工复制的副本会使 Claude Code 报告未找到，而不是恢复任意一个副本。如果没有已存储的会话匹配该 ID，Claude Code 会报告 `No conversation found with session ID: <session-id>`。

按名称恢复会在当前仓库及其工作树范围内解析。两种形式都查找精确匹配并直接恢复，即使它位于不同的工作树：

| 命令 | 精确匹配 | 名称有歧义 |
| :- | :- | :- |
| `claude --resume <name>` | 直接恢复 | 打开会话选择器，并把该名称预填为搜索词 |
| `/resume <name>` | 直接恢复 | 报告错误；运行不带参数的 `/resume` 打开会话选择器 |

## 命名会话

给会话起描述性的名称，以便在会话选择器中找到它们并按名称恢复。当你有多个任务并行进行时，这一点最重要。

| 时机 | 如何设置名称 |
| :- | :- |
| 启动时 | `claude -n auth-refactor` |
| 会话期间 | `/rename auth-refactor`。名称也会显示在提示栏上 |
| 从会话选择器 | 高亮一个会话并按 `Ctrl+R` |
| 接受计划时 | 在[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)下接受计划会为该会话生成一个基于计划的标题，除非你已为它命名 |
| 从 claude.ai 或 Claude 应用 | 重命名[远程控制（Remote Control）会话](https://code.claude.com/docs/en/remote-control.md#connect-from-another-device)；Claude Code 会在 CLI 中应用同一名称。需要 Claude Code v2.1.221 或更高版本 |
| 从桌面应用 | 在[桌面应用](https://code.claude.com/docs/en/desktop.md#organize-and-find-sessions)中重命名会话 |

一旦你通过 CLI 路径或从 claude.ai 命名了会话，就可用 `claude --resume <name>` 或 `/resume <name>` 回到它；桌面应用的会话在[桌面应用](https://code.claude.com/docs/en/desktop.md#work-in-parallel-with-sessions)中恢复。关于名称跨工作树的解析行为，见[恢复会话](#resume-a-session)。

你没有命名的会话仍会得到 Claude Code 分配的两个标签。只有生成的标题可作为恢复句柄：

* 默认显示名：你从未命名的交互式会话在启动时仍会得到一个默认显示名。默认名由工作目录的名称加一个两字符后缀组成，例如 `my-app-3f`，用于在运行中会话的列表（如[代理视图](https://code.claude.com/docs/en/agent-view.md)和 `claude agents --json` 输出）中标识该会话。默认名不是恢复句柄。如果你把它传给 `claude --resume` 或 `/resume`，Claude Code 找不到该会话。
* 生成的标题：如果你没有命名会话，Claude Code 会为它生成一个会话标题。标题是你第一条提示词的简短摘要，由对小型/快速模型（通常是 Haiku 级模型）的后台请求生成。你直接从 shell 或脚本启动的 `claude -p` 运行不会得到标题。

  如果你把 [`CLAUDE_CODE_DISABLE_TERMINAL_TITLE`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1`，终端和 Agent SDK 会话不会得到该标题。

  接受计划会用一个基于计划的标题替换生成的标题。你可以把任一标题传给 `claude --resume` 或 `/resume`，Claude Code 解析它的方式与你设置的名称相同。

## 使用会话选择器

在会话内运行 `/resume`，或不带参数运行 `claude --resume`，可打开交互式会话选择器。使用这些键盘快捷键来导航、搜索和扩大列表：

| 快捷键 | 动作 |
| :- | :- |
| `↑` / `↓` 或 `k` / `j` | 在会话之间移动 |
| `Enter` | 恢复高亮的会话 |
| `Space` | 预览会话内容。在未把 `Ctrl+V` 捕获为粘贴的终端上，它也可用 |
| `Ctrl+R` | 重命名高亮的会话 |
| `/` 或 `Space`、`j`、`k` 以外的任意可打印字符 | 进入搜索模式并筛选会话。粘贴 GitHub、GitHub Enterprise、GitLab 或 Bitbucket 的拉取或合并请求 URL，可找到创建它的会话 |
| `Ctrl+A` | 显示本机所有项目的会话。再次按下返回当前仓库 |
| `Ctrl+W` | 显示当前仓库所有工作树的会话。再次按下返回当前工作树。仅在多工作树仓库中显示 |
| `Ctrl+B` | 筛选出当前 git 分支的会话。再次按下显示所有分支 |
| `Esc` | 退出会话选择器或搜索模式 |

每个会话的行按以下第一项存在的标签标注：你设置的名称、AI 生成的会话标题、对话摘要，或你的某条提示词。

用 `/branch` 或 `--fork-session` 创建的会话有各自的会话 ID，并作为单独的行出现。

## 分支会话

分支会创建迄今对话的副本并把你切换到其中，原会话保持不变。用它来尝试不同做法而不丢失你原本的路径。

在会话内运行带可选名称的 `/branch`：

```text
/branch try-streaming-approach
```

如果省略名称，Claude Code 按对话中的第一条提示词为新分支命名。

从命令行，把 `--continue` 或 `--resume` 与 `--fork-session` 结合使用：

```bash
claude --continue --fork-session
```

`/branch` 的确认会打印两个会话 ID：你现在所在的新分支和原始会话。原始会话在磁盘上不变，并保留在会话选择器中；用 `/resume <original-name>` 或把它的 ID 传给 `/resume` 回到它。

`/branch` 复制转录并让正在运行的 Claude Code 进程改为写入它。这一区别决定了分支继承什么：

| 状态 | `/branch` 之后 |
| :- | :- |
| 对话历史 | 复制到你运行 `/branch` 那一刻为止的对话到分支中 |
| 「允许本次会话」权限授予 | 延续；分支在同一进程中运行，因此你已有的授予仍然适用。如果你用 `--fork-session` 派生到单独的进程，新进程开始时没有这些授予，需在那里重新批准 |
| 进行中的[后台子代理](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)和[后台 Bash 命令](https://code.claude.com/docs/en/interactive-mode.md#background-bash-commands) | 继续运行。它们的输出出现在你切换进入的新分支中，而不在原始会话中 |
| [远程控制](https://code.claude.com/docs/en/remote-control.md)连接 | 保持连接。连接到该会话的手机或浏览器会跟随你进入分支，并在那里继续接收新消息 |

如果你在两个终端或两次 `claude -p` 运行中同时恢复同一会话，两者都会写入同一份转录。之后你恢复该会话时，可能缺少其中一个的消息。要保留两个对话，请在每条 `claude` 命令上加 `--fork-session`。关于单个会话内基于检查点的回退，见[检查点](https://code.claude.com/docs/en/checkpointing.md)。

## 在会话内管理上下文

这些命令在不离开会话的情况下控制上下文窗口中的内容：

* **`/clear`**：以空上下文重新开始。Claude Code 会保存先前的会话；用 `/resume` 恢复它，或在同一 Claude Code 进程中从[回退菜单的上一会话条目](https://code.claude.com/docs/en/checkpointing.md#rewind-past-a-cleared-conversation)恢复。不带参数时，新会话保留你用 `--name` 或 `/rename` 设置的名称，但不保留 AI 生成的会话标题。要改为给你正要离开的会话命名，请传入名称，例如 `/clear release-prep`；新会话随后以未命名状态开始
* **`/compact [instructions]`**：用摘要替换历史，可选地聚焦于你指定的内容
* **`/context`**：显示当前是什么在占用上下文

关于压缩如何与 CLAUDE.md、技能与规则交互，见[上下文窗口指南](https://code.claude.com/docs/en/context-window.md)。关于何时清除与何时压缩的策略，见[最佳实践](https://code.claude.com/docs/en/best-practices.md#keep-cost-and-context-down)。

## 导出与定位会话数据

运行 `/export` 会打开一个菜单，让你把当前对话复制到剪贴板或保存为纯文本文件。传入文件名可跳过菜单，直接写入该文件。在 v2.1.327 或更高版本上，该文件不能已存在。

### 从脚本访问对话

`/export` 生成供人阅读的渲染后转录。以下接口生成供脚本解析的结构化数据：一次运行的 JSON 结果、某个会话转录文件的路径，或事件的实时流。按触发脚本的方式选择：

* **运行一次 Claude 并捕获结果**：用 [`--output-format json` 或 `stream-json`](https://code.claude.com/docs/en/headless#get-structured-output) 调用 `claude -p`，以结构化 JSON 捕获一次非交互运行的结果、会话 ID、用量和成本。
* **向已有会话提问**：把会话 ID 传给 [`claude -p --resume`](https://code.claude.com/docs/en/headless#continue-conversations) 以发送后续提示词（如请求摘要），并捕获结构化响应。
* **对会话事件做出反应**：读取 [hooks](https://code.claude.com/docs/en/hooks.md#common-input-fields) 和[状态行命令](https://code.claude.com/docs/en/statusline.md#available-data)作为输入收到的 `transcript_path` 字段。`SessionEnd` hook 可以在会话结束时归档转录。
* **把 Claude 嵌入 TypeScript 或 Python 应用**：使用 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 以编程方式接收每条消息。

下面的示例使用第二个接口。它向已有会话发送后续提示词，并用 `jq` 读取答案：

```bash
claude -p --resume <session-id> --output-format json "summarize what we changed" | jq -r '.result'
```

### 转录的存储位置

默认情况下，Claude Code 把转录以 JSONL 保存在 `~/.claude/projects/<project>/<session-id>.jsonl`，其中 `<project>` 是你的工作目录路径，非字母数字字符替换为 `-`。对于转换后名称超过 200 个字符的工作目录，Claude Code 会把名称截断到 200 个字符并附加完整路径的哈希，使目录名保持在文件系统限制之内。

每一行是一个 JSON 对象：一条消息、一次工具使用或结果、一条 Claude Code 发给模型的请求记录，或一个元数据条目。该条目格式是 Claude Code 内部的，并会随版本变化，因此直接解析这些文件的脚本可能在任何版本更新时失效。要基于会话数据构建，请改用 `/export` 或[脚本接口](#access-conversations-from-scripts)。

位置、保留时间和写入行为是可配置的：

| 目的 | 设置项 | 位置 |
| - | - | - |
| 把存储移出 `~/.claude` | [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars) | 环境变量 |
| [自行命名 `<project>` 目录](#name-the-project-directory-yourself) | [`CLAUDE_CODE_PROJECT_DIR_NAME`](https://code.claude.com/docs/en/env-vars) | 环境变量 |
| 改变 30 天保留期 | [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#cleanupperioddays) | `settings.json` |
| 为 [Claude Desktop 和 Cowork 转录](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)设置期限 | [`desktopSessionCleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#desktopsessioncleanupperioddays) | 用户设置、托管设置或 `--settings` |
| 限制 `-p` 或 Agent SDK 会话的转录文件增长到多大 | [`CLAUDE_CODE_TRANSCRIPT_LOCAL_GC`](https://code.claude.com/docs/en/env-vars) | 环境变量 |
| 在所有模式下抑制转录写入 | [`CLAUDE_CODE_SKIP_PROMPT_HISTORY`](https://code.claude.com/docs/en/env-vars) | 环境变量 |
| 为一次非交互运行抑制写入 | [`--no-session-persistence`](https://code.claude.com/docs/en/cli-reference) | 与 `claude -p` 一起使用的 CLI 标志 |

### 删除会话数据

转录会按[保留清理规则](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)随时间过期。要更早删除某个项目的转录及相关状态，运行 [`claude purge`](https://code.claude.com/docs/en/claude-directory#clear-local-data)。如果你用 [`claude rm <id>`](https://code.claude.com/docs/en/agent-view#what-deleting-a-session-removes) 删除一个[后台会话](https://code.claude.com/docs/en/agent-view.md)，它的转录仍留在磁盘上，并可通过 `claude --resume` 使用。

### 自行命名项目目录

默认情况下，Claude Code 从完整的工作目录路径派生 `<project>` 名称。要自行选择名称，请在设置 `CLAUDE_CONFIG_DIR` 的同时设置 `CLAUDE_CODE_PROJECT_DIR_NAME`。Claude Code 随后会把该会话的转录和[自动记忆](https://code.claude.com/docs/en/memory.md#auto-memory)存放在你的名称下。这适合嵌入 Claude Code 并为每个会话提供独立配置目录的宿主。需要 Claude Code v2.1.234 或更高版本。

例如，这次启动把租户 A 的数据放在 `/srv/tenant-a` 下，并把其项目目录命名为 `work`：

```bash
CLAUDE_CONFIG_DIR=/srv/tenant-a CLAUDE_CODE_PROJECT_DIR_NAME=work claude
```

无论工作目录是什么，Claude Code 都会把该会话的转录写入 `/srv/tenant-a/projects/work/`，把其自动记忆写入 `/srv/tenant-a/projects/work/memory/`。

设置它时适用三条规则：

* **同时设置 `CLAUDE_CONFIG_DIR`**：该名称不随工作目录变化，因此在默认的 `~/.claude` 下它会将每个项目的转录和自动记忆合并到一个目录中。当 `CLAUDE_CONFIG_DIR` 未设置时，Claude Code 忽略 `CLAUDE_CODE_PROJECT_DIR_NAME`。
* **使用 1-64 个字母、数字、连字符或下划线**：不要使用 `con` 这类 Windows 设备名。Claude Code 会忽略其他任何值，改用派生的名称。
* **在启动 `claude` 的 shell 环境中设置它**：Claude Code 在启动时从该环境读取一次，因此设置文件中的 `env` 块无法设置它。

一旦你为某个配置目录的项目目录命了名，就保持用该名称启动。如果你用相同的 `CLAUDE_CONFIG_DIR` 启动 Claude Code 但不带 `CLAUDE_CODE_PROJECT_DIR_NAME`，它会再次读写派生的目录。存放在你的名称下的会话仍留在磁盘上：在[会话选择器](#use-the-session-picker)中按 `Ctrl+A` 可列出该配置目录下每个项目目录的会话（包括固定的那个），且无论你以哪种方式启动，[`claude --resume <session-id>`](#resume-a-session) 都能找到存储在任一名下的会话。

## 另见

这些页面涵盖相关的会话与并行机制：

* [工作树](https://code.claude.com/docs/en/worktrees.md)：在独立分支上运行隔离的并行会话
* [检查点](https://code.claude.com/docs/en/checkpointing.md)：把代码和对话回退到更早的位置
* [上下文窗口](https://code.claude.com/docs/en/context-window.md)：什么会占满上下文，什么会在压缩后保留
* [非交互模式](https://code.claude.com/docs/en/headless.md)：`claude -p` 下的会话行为
