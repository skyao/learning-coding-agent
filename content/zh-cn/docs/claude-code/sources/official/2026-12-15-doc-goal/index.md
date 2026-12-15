---
title: "文档：让 Claude 持续朝目标工作"
linkTitle: "Goal 目标"
date: 2026-12-15
originalTitle: "Keep Claude working toward a goal"
sourceUrl: "https://code.claude.com/docs/en/goal"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：/goal 命令设置完成条件后，Claude 在每轮结束后由模型检查条件是否满足，未满足则自动开始下一轮，直到确认完成、判定不可能、遇到须由用户修复的错误或执行 /goal clear。一个会话同时只能有一个目标，条件最长 4,000 个字符，无参数运行 /goal 可查看条件、已运行时间、已评估轮数、当前 token 消耗和最近评估理由。评估器是会话级 prompt-based Stop hook 的封装，使用配置的 small fast model，不调用工具，仅根据会话中已呈现的内容给出 Not yet met、Met 或 Impossible 裁决，评估 token 在主轮之外计费。后台任务运行时会推迟评估，默认等待 30 分钟后触发 check-in，之后等待时间翻倍直至首间隔的四倍（默认 1 小时后再每 2 小时），可用 CLAUDE_CODE_GOAL_CHECKIN_MINUTES 调整，设为 0 关闭 check-in 和自动重试。交互式会话在 Claude Code v2.1.269 或更高版本对其他错误最多自动重试三次后暂停，从 claude --resume 选择器恢复目标需 v2.1.239 或更高版本，设置 ANTHROPIC_DEFAULT_HAIKU_MODEL 可更换评估模型。

**保留理由**：说明 /goal 的设置、状态查看与清除，评估流程与所用模型、错误重试与后台工作 check-in 机制、计费、恢复要求与可用条件。

---

让 Claude 持续朝目标工作

> 用 /goal 设置完成条件，Claude 会持续工作，直到条件满足、模型判定其不可能完成，或一个须由你修复的错误清除了目标。

`/goal` 命令设置一个完成条件，Claude 会持续朝它工作，无需你一步步提示。每轮结束后，模型检查条件是否成立。如果模型判定尚未满足，Claude 会开始下一轮，而不是将控制权交还给你。一旦条件满足、模型判定条件无法满足，或某轮因[须由你修复的错误](#errors-you-have-to-fix-clear-the-goal)而失败，目标会自动清除。

对具有可验证结束状态的重要工作使用目标：

* 将模块迁移到新 API，直到所有调用点都能编译且测试通过
* 实现设计文档，直到所有验收标准成立
* 将大文件拆分为聚焦的模块，直到每个模块都不超过大小预算
* 处理带标签的 issue 积压，直到队列为空

## 比较保持会话运行的方式

有三种方法可以让当前会话在各提示词之间保持运行。根据什么应启动下一轮来选择：

| 方法 | 下一轮启动时机 | 停止时机 |
| :- | :- | :- |
| `/goal` | 上一轮结束，或在交互式会话中，[空闲检查（idle check-in）](#background-work-defers-evaluation)或[自动重试](#other-errors-retry-or-pause-the-goal)到期 | 模型确认条件满足或判定不可能完成，或某轮因[须由你修复的错误](#errors-you-have-to-fix-clear-the-goal)失败，或你运行 [`/goal clear`](#clear-a-goal) |
| [`/loop`](https://code.claude.com/docs/en/scheduled-tasks#run-a-prompt-repeatedly-with-%2Floop) | 一个时间间隔过去 | 你停止它，或[循环自行结束](https://code.claude.com/docs/en/scheduled-tasks.md#stop-a-loop) |
| [Stop hook](https://code.claude.com/docs/en/hooks-guide.md#prompt-based-hooks) | 上一轮结束 | 你自己的脚本或提示词决定 |

`/goal` 和 Stop hook 都会在每轮结束后触发。`/goal` 是会话范围的快捷方式：你输入一个条件，它只在当前会话中生效。Stop hook 位于你的设置文件中，适用于其范围内的每个会话，可以运行脚本进行确定性检查，也可以运行提示词进行模型评估的检查。

[自动模式（Auto mode）](https://code.claude.com/docs/en/auto-mode-config.md) 自身只在单个轮次内批准工具调用，但不会启动新一轮。Claude 在判定工作完成时就会停止。`/goal` 添加一个单独的评估器，在每轮结束后检查你的条件，因此完成与否由一个新的模型而不是完成工作的那个模型决定。两者互补：自动模式消除逐个工具的提示，`/goal` 消除逐轮的提示。

> [!TIP]
>
> 上述方法让当前会话保持运行。你也可以安排独立于任何打开会话运行的工作，例如夜间测试或早间分流。云定时任务和 Desktop scheduled tasks 的调度选项见[调度选项](https://code.claude.com/docs/en/scheduled-tasks.md#compare-scheduling-options)。

## 使用 `/goal`

每个会话只能有一个目标处于活动状态。同一个命令根据参数设置、检查或清除它。

### 设置目标

运行 `/goal`，后跟你要满足的条件。如果已有目标处于活动状态，新目标会替换它。

```text
/goal all tests in test/auth pass and the lint step is clean
```

设置目标会立即启动一轮，并以条件本身作为指令。你不需要发送单独的提示词。目标处于活动状态时，`◎ /goal active` 指示器显示目标已经运行了多久。

目标不会改变你的权限模式。要让目标轮次在无人值守下运行，请在[自动模式](https://code.claude.com/docs/en/auto-mode-config.md)中运行 `/goal`。在[手动模式（Manual mode）](https://code.claude.com/docs/en/permission-modes.md)中，对于你的设置尚未允许的工具调用（例如上面的测试命令），Claude 仍会先询问。

目标处于活动状态时，转录会显示评估器返回的每个裁决，你可以按 Ctrl+O 查看其背后的理由。状态视图还会显示最近的理由，让你看到 Claude 接下来在朝什么工作。

### 编写有效的条件

[评估器](#how-evaluation-works)根据 Claude 在对话中已经呈现的内容判断你的条件。它不会运行命令或独立读取文件，因此请把条件写成 Claude 自己的输出能够证明的事情。「`test/auth` 中的所有测试都通过」可行，因为 Claude 会运行测试，结果会出现在转录中供评估器阅读。

一个在多个轮次中都能站得住的条件通常包含：

* **一个可衡量的结束状态**：测试结果、构建退出码、文件数量、空队列
* **明确说明的检查方式**：Claude 应如何证明它，例如「`npm test` 退出码为 0」或「`git status` 干净」
* **重要的约束**：在达成过程中不得改变的任何东西，例如「不修改其他测试文件」

条件最长可达 4,000 个字符。

要限制目标运行多久，请在条件中包含轮次或时间条款，例如 `or stop after 20 turns`。Claude 每轮都会针对该条款报告进度，评估器会根据对话进行判断。

### 查看状态

不带参数运行 `/goal` 查看当前状态。

```text
/goal
```

如果有目标处于活动状态，状态会显示：

* 条件
* 已运行多久
* 已评估的轮数
* 当前 token 消耗
* 评估器最近的理由

轮数和最近的理由在第一次评估运行后出现。

如果没有目标处于活动状态，但本会话早先已达成过一个目标，状态会显示已达成的条件及其持续时间、轮数和 token 消耗。

### 清除目标

运行 `/goal clear` 在目标解决前移除活动目标。

```text
/goal clear
```

Claude 会打印 `Goal cleared:` 及条件以确认，如果没有活动目标则打印 `No goal set`。

`stop`、`off`、`reset`、`none` 和 `cancel` 可作为 `clear` 的别名。运行 `/clear` 开始新对话也会移除任何活动目标。

### 带着活动目标恢复

会话结束时仍然活动的目标，在你用 `--continue`、`--resume` 或[会话选择器](https://code.claude.com/docs/en/sessions.md#use-the-session-picker) [恢复会话](https://code.claude.com/docs/en/sessions.md#resume-a-session)时会回来。从 `claude --resume` 选择器恢复需要 Claude Code v2.1.239 或更高版本。

目标的轮数和计时器会重置。

### 非交互式运行

`/goal` 在[非交互模式](https://code.claude.com/docs/en/headless.md)、[桌面应用](https://code.claude.com/docs/en/desktop.md)中以及通过 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 都可用。

要在一次调用中运行目标的循环，请像下面这条命令那样使用 `-p` 标志，它同时添加了[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)以便 Claude 可以编辑文件：

```bash
claude -p "/goal CHANGELOG.md has an entry for every PR merged this week" --permission-mode auto
```

默认文本输出下，Claude 的最终响应会在循环结束时打印，因此运行很多轮的目标可能看起来卡住了。添加 `--output-format stream-json --verbose` 以随循环运行输出每条消息。

用 Ctrl+C 中断进程，可在非交互式目标解决前停止它。

## 评估如何工作

`/goal` 是会话范围的[基于提示词的 Stop hook（prompt-based Stop hook）](https://code.claude.com/docs/en/hooks.md#prompt-based-hooks)的封装。每次 Claude 结束一轮时，Claude Code 会将条件和到目前为止的对话发送给你配置的[小型快速模型（small fast model）](https://code.claude.com/docs/en/model-config.md)。模型返回三种裁决之一，每个裁决附简短理由：

* **尚未满足（Not yet met）**：Claude 继续工作，并将该理由作为下一轮的指导。
* **已满足（Met）**：Claude Code 清除目标，并在转录中记录一条已达成条目。
* **不可能（Impossible）**：评估器判定该条件永远无法满足。Claude Code 清除目标，并在转录中记录一条失败条目及理由。你不需要自己清除它。

如果 Claude 不断回应评估器却没有取得进展（连续几轮未使用工具），Claude Code 会停止循环、打印警告，并在目标仍然设置的情况下将控制权交还给你。评估会在你下一条提示词后恢复。[hooks 指南](https://code.claude.com/docs/en/hooks-guide.md#stop-hook-hits-the-block-cap)解释了底层机制。

### 当一轮失败时

当某一轮失败时，如果错误属于须由你修复的错误，Claude Code 会清除目标。其他任何错误之后，目标保持设置。

#### 须由你修复的错误会清除目标

如果某一轮因在你修复前不会消失的错误而失败，Claude Code 会清除目标并打印指明原因的警告。警告以 `Goal cleared after an unrecoverable error` 开头，以 `Run /goal again to continue` 结尾。修复原因后，用 `/goal <condition>` [再次设置目标](#set-a-goal)。会清除目标的失败包括：

* 认证失败（当 Claude Code 管理自己的凭据时）。当主机为你管理凭据（例如桌面应用或[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)）时，Claude Code 会让目标保持活动，因为主机会自行恢复访问。
* 磁盘太满导致 Claude Code 无法续订你的 claude.ai 登录（当 Claude Code 管理自己的凭据时）。警告会显示 `(disk full)`。[释放存放 Claude Code 配置目录的磁盘空间](https://code.claude.com/docs/en/errors.md#could-not-refresh-your-login-disk-full)。
* 信用余额耗尽
* [自动压缩（auto-compaction）](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window)无法清除的上下文溢出
* 模型不可用

#### 其他错误会重试或暂停目标

其他任何失败之后，目标保持设置。在 Claude Code v2.1.269 或更高版本的交互式会话中，Claude Code 还会打印一行指明原因的文字，并自行重试或等待你：

* **重试（Retry）**：在通常会自行消失的失败之后（例如服务器过载或连接断开），一条以 `Goal still active` 开头的通知会显示下一次尝试前的等待时间。自动重试三次后，目标改为暂停。
* **暂停（Pause）**：在重试只会重复的失败之后（例如 API 速率限制、claude.ai [用量限制](https://code.claude.com/docs/en/errors.md#youve-hit-your-session-limit)或结束了该轮的 hook），一条以 `Goal paused` 开头的通知会指明原因。如果会话正在[等待用量限制重置后自动继续](https://code.claude.com/docs/en/interactive-mode.md#wait-for-a-usage-limit-to-reset)，Claude 届时会恢复朝目标的工作。

你可以随时发送消息立即开始下一轮。要关闭自动重试，将 [`CLAUDE_CODE_GOAL_CHECKIN_MINUTES`](https://code.claude.com/docs/en/env-vars) 设为 `0`，这也会关闭[检查（check-in）](#background-work-defers-evaluation)。

### 后台工作会推迟评估

如果一轮结束时子 agent 或后台 shell 命令仍在运行，Claude Code 会跳过该轮的评估。它会在下一个结束时没有后台工作在运行的轮次末尾进行评估。后台工作完成后，Claude Code 会将结果作为新一轮交付给 Claude，因此你无需提示。

一旦后台工作让目标等待了 30 分钟，就会到期一次检查。在检查中，Claude Code 列出正在运行的任务，并要求 Claude 阅读它们的输出，如果它们在推进就继续等待，并修复或停止任何卡住的任务。第一次检查之后，Claude Code 会让每次后续检查前的等待时间翻倍，最多达到首间隔的四倍：默认情况下，第一次检查后 1 小时，之后每 2 小时。Claude Code 以下列两种方式之一交付到期的检查（包括第一次）：

* **当一轮结束时**：Claude Code 在下一个结束时工作仍在运行的轮次末尾交付检查。在非交互式会话中（例如使用 `-p` 启动的会话），这是 Claude Code 交付检查的唯一方式。
* **当会话空闲时**：在交互式会话中，Claude Code 也会自行启动一轮来交付检查，而不是等待你的下一条提示词。如果后台工作已经停止却没有报告结果，Claude Code 会要求 Claude 继续朝目标工作。在你的提示词之间，Claude Code 每个目标最多启动三次空闲检查。在第三次空闲检查中，Claude Code 会说明空闲检查将暂停，直到你发送另一条提示词。在 v2.1.246 之前，空闲检查没有上限。空闲检查需要 Claude Code v2.1.236 或更高版本。

在 v2.1.239 之前，只有空闲检查会这样退避；在轮次结束时交付的检查会以第一个间隔反复出现。

要更改第一个间隔，设置 [`CLAUDE_CODE_GOAL_CHECKIN_MINUTES`](https://code.claude.com/docs/en/env-vars)。Claude Code 会用你的值替换 30 分钟间隔，并据此缩放后续间隔。将其设为 `0` 可关闭检查和[自动重试](#other-errors-retry-or-pause-the-goal)。

检查需要 Claude Code v2.1.234 或更高版本。

### 评估模型和成本

要在其他模型上评估，设置 [`ANTHROPIC_DEFAULT_HAIKU_MODEL`](https://code.claude.com/docs/en/model-config#environment-variables)。

> [!WARNING]
>
> Claude Code 在它使用小型快速模型的所有地方都会读取 `ANTHROPIC_DEFAULT_HAIKU_MODEL`，不只是用于 `/goal` 评估。设置它时，Claude Code 还会将 [`haiku` 别名](https://code.claude.com/docs/en/model-config#model-aliases)解析为该模型，并在该模型上运行会话标题生成和其他一些后台任务。

评估器运行在你的会话所配置的提供商上。它不调用工具，因此只能判断 Claude 已经在对话中呈现的内容。

> [!NOTE]
>
> 评估 token 会在主轮次消耗之外额外计费。

## 要求

Claude Code 在[与设置文件中的 hooks 相同的工作区信任规则](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)下提供 `/goal`，因为评估器是 hooks 系统的一部分。当应用设置优先级后 [`disableAllHooks`](https://code.claude.com/docs/en/hooks#disable-or-remove-hooks) 为 `true`，或在托管设置中设置了 [`allowManagedHooksOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedhooksonly) 时，`/goal` 也不可用。

## 另见

* [使用 `/loop` 重复运行提示词](https://code.claude.com/docs/en/scheduled-tasks#run-a-prompt-repeatedly-with-%2Floop)：按时间间隔重复运行，而不是朝条件工作
* [基于提示词的 hooks](https://code.claude.com/docs/en/hooks-guide.md#prompt-based-hooks)：需要自定义评估逻辑时编写你自己的 Stop hook
* [自动模式](https://code.claude.com/docs/en/auto-mode-config.md)：自动批准工具调用，使每个目标轮次无人值守运行
* [调度比较](https://code.claude.com/docs/en/scheduled-tasks.md#compare-scheduling-options)：独立于任何打开会话按计划运行工作
