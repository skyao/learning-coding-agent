---
title: "文档：定时运行提示词"
linkTitle: "定时任务"
date: 2026-12-15
originalTitle: "Run prompts on a schedule"
sourceUrl: "https://code.claude.com/docs/en/scheduled-tasks"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：会话级定时任务让 Claude 在 Claude Code 会话内按间隔自动重跑提示词，可用 /loop 和 cron 调度工具反复执行、轮询状态或设置一次性提醒。提供间隔和提示词时如 /loop 5m check the deploy 按固定 cron 运行，只提供提示词时 Claude 在 1 分钟到 1 小时之间动态选择延迟，不带参数则运行内置维护提示词或项目/用户目录下的 loop.md。固定间隔转换为 cron 表达式，支持 s、m、h、d 单位，秒向上取整到分钟；每个任务有 8 字符 ID，一个会话最多 50 个任务，定期任务创建 30 天后过期，v2.1.330 之前为 7 天。调度器每秒检查到期任务，定期任务最多延后 30 分钟，整点或半点的一次性任务最多提前 90 秒运行，设置 CLAUDE_CODE_DISABLE_CRON=1 可禁用调度器。与 Cloud 和 Desktop 定时任务相比，/loop 需要会话打开且最小间隔 1 分钟，而 Cloud 任务最小间隔 1 小时且不要求本机开启。

**保留理由**：说明会话级定时任务的 /loop 用法、loop.md 自定义、jitter 与过期规则、cron 表达式、禁用方式，以及与 Cloud/Desktop 调度选项的对比。

---

按计划运行提示词

> 使用 /loop 和 cron 调度工具在 Claude Code 会话内反复运行提示词、轮询状态或设置一次性提醒。

会话级定时任务让 Claude 在 Claude Code 会话内按间隔自动重新运行提示词。用它们轮询部署、照看 PR、回头检查长时间运行的构建，或在会话稍后提醒你自己做某件事。

> [!NOTE]
>
> 以下情况在其他页面介绍：
>
> * **在事件发生时作出反应而非轮询**：参见 [Channels](https://code.claude.com/docs/en/channels.md)。你的 CI 可以把失败直接推入会话。
> * **让会话一轮接一轮地朝某个条件推进，而不是按间隔运行**：参见 [`/goal`](https://code.claude.com/docs/en/goal)。

任务是会话级的。当你用 `--resume` 或 `--continue` 恢复时，Claude Code 会恢复尚未[过期](#recurring-task-expiry)的任务，[限制](#limitations)下列出的任务除外。对于独立于任何会话存活的调度，请创建[云端定时任务](https://code.claude.com/docs/en/routines.md)、设置[桌面端定时任务](https://code.claude.com/docs/en/desktop-scheduled-tasks.md)，或使用 [GitHub Actions](https://code.claude.com/docs/en/github-actions.md)。

## 比较调度选项

Claude Code 提供三种安排重复或一次性工作的方式：

| | [Cloud](https://code.claude.com/docs/en/routines.md) | [Desktop](https://code.claude.com/docs/en/desktop-scheduled-tasks.md) | [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) |
| :- | :- | :- | :- |
| 运行于 | 云端，默认由 Anthropic 管理 | 你的机器 | 你的机器 |
| 要求机器开启 | 否 | 是 | 是 |
| 要求会话打开 | 否 | 否 | 是 |
| 跨重启持久 | 是 | 是 | 在 `--resume` 时恢复，有[例外](https://code.claude.com/docs/en/scheduled-tasks.md#limitations) |
| 访问本地文件 | 否（全新克隆） | 是 | 是 |
| MCP 服务器 | 按任务配置的连接器 | [配置文件](https://code.claude.com/docs/en/mcp.md)和连接器 | 继承自会话 |
| 权限提示 | 默认[自动模式](https://code.claude.com/docs/en/routines.md#permission-prompts-during-a-run) | 可按任务配置 | 继承自会话 |
| 可自定义计划 | 是 | 是 | 是 |
| 最小间隔 | 1 小时 | Claude 设置时为 1 分钟，[表单中为 1 小时](https://code.claude.com/docs/en/desktop-scheduled-tasks.md#schedule-options) | 1 分钟 |

> [!TIP]
>
> 对于应在没有你的机器时可靠运行的工作，请使用**云端任务**。需要访问本地文件和工具时使用**桌面端任务**。会话期间快速轮询使用 **`/loop`**。

## 用 /loop 反复运行提示词

`/loop` [随附技能（bundled skill）](https://code.claude.com/docs/en/commands.md)是在会话保持打开时反复运行提示词的最快方式。间隔和提示词都是可选的，你提供什么决定了循环的行为。

| 你提供的内容 | 示例 | 会发生什么 |
| :- | :- | :- |
| 间隔和提示词 | `/loop 5m check the deploy` | 你的提示词按[固定计划](#run-on-a-fixed-interval)运行 |
| 仅提示词 | `/loop check the deploy` | 你的提示词每次迭代以 [Claude 选择的间隔](#let-claude-choose-the-interval)运行 |
| 仅间隔或什么都不提供 | `/loop` | 运行[内置维护提示词](#run-the-built-in-maintenance-prompt)，若有 `loop.md` 则运行它 |

你也可以传入一个技能作为提示词，例如 `/loop 20m /review-pr 1234`，以在每次迭代重新运行该技能。计划触发只会运行 [Claude 被允许自行调用](https://code.claude.com/docs/en/skills.md#control-who-invokes-a-skill)的技能。以下内容会作为纯文本到达 Claude 而不执行：

* 内置命令，如 `/permissions`、`/model` 或 `/clear`
* 标记了 [`disable-model-invocation: true`](https://code.claude.com/docs/en/skills#frontmatter-reference) 的技能，包括随附的 `/verify` 技能
* 被 [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) 设置或 `Skill` [拒绝规则](https://code.claude.com/docs/en/skills.md#restrict-claude’s-skill-access)对 Claude 隐藏的技能
* [MCP 提示词](https://code.claude.com/docs/en/mcp.md#use-mcp-prompts-as-commands)，例如 `/mcp__github__list_prs`

### 按固定间隔运行

当你提供间隔时，Claude 会将其转换为 cron 表达式、调度该作业，并确认节奏和作业 ID。

```text
/loop 5m check if the deployment finished and tell me what happened
```

间隔可以作为一个裸 token 放在提示词前面，如 `30m`，也可以作为子句放在后面，如 `every 2 hours`。支持的单位有 `s`（秒）、`m`（分）、`h`（小时）和 `d`（天）。

由于 cron 的粒度是一分钟，秒会向上取整到最近的分钟。无法干净映射到 cron 步长的间隔（例如 `7m` 或 `90m`）会取整到最近的可映射间隔，Claude 会告诉你它选择了什么。

### 让 Claude 选择间隔

当你省略间隔时，Claude 会动态选择一个间隔，而不是按固定 cron 计划运行。每次迭代后，它会根据观察到的内容在 1 分钟到 1 小时之间选择延迟：构建即将完成或 PR 活跃时等待较短，没有待处理事项时等待较长。所选延迟及其原因会在每次迭代结束时打印。

下面的示例检查 CI 和审阅评论，在 PR 安静下来后 Claude 会在迭代之间等待更久：

```text
/loop check whether CI passed and address any review comments
```

在 [Monitor 工具可用](https://code.claude.com/docs/en/tools-reference.md#monitor-tool)的会话中，当你要求动态 `/loop` 计划时，Claude 可能会直接使用它。Monitor 运行一个后台脚本并将每行输出流式返回，从而完全避免轮询，通常比按间隔重新运行提示词更省 token、更及时。

动态调度的循环会出现在你的[定时任务列表](#manage-scheduled-tasks)中，因此你可以让 Claude 列出或取消它。列表会将其待执行唤醒显示为一次性任务，因此安排在 `:00` 或 `:30` 的唤醒可能[稍微提前运行](#when-a-one-shot-task-runs-early)。该循环[在启动 30 天后过期](#recurring-task-expiry)。

> [!NOTE]
>
> 动态选择的间隔和[内置维护提示词](#run-the-built-in-maintenance-prompt)在所有 provider 上以及关闭[特性标志拉取（feature-flag fetching）](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)时都能工作。在 Amazon Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform 和 Microsoft Foundry 上，或关闭拉取时，两者都需要 Claude Code v2.1.248 或更高版本。

### 运行内置维护提示词

当你省略提示词时，Claude 使用内置维护提示词而不是你提供的提示词。每次迭代它会依次处理以下事项：

* 继续对话中任何未完成的工作
* 照看当前分支的 pull request：审阅评论、失败的 CI 运行、合并冲突
* 没有其他待处理事项时，运行清理性质的检查，例如查找 bug 或简化

每次运行在推送或删除任何内容之前，都会经过你所在会话的[权限检查](https://code.claude.com/docs/en/permissions.md)。

单独的 `/loop` 会以[动态选择的间隔](#let-claude-choose-the-interval)运行此提示词：

```text
/loop
```

添加间隔，例如 `/loop 15m`，即可改为按固定计划运行它。要用你自己的默认提示词替换内置提示词，参见[用 loop.md 自定义默认提示词](#customize-the-default-prompt-with-loop-md)。

### 用 loop.md 自定义默认提示词

创建一个 `loop.md` 文件，用你自己的指令替换[内置维护提示词](#run-the-built-in-maintenance-prompt)。它为单独的 `/loop` 定义单个默认提示词，而不是单独的定时任务列表；当你在命令行提供提示词时，Claude Code 会忽略它。若要同时调度其他提示词，请使用 `/loop <prompt>` 或[直接让 Claude 处理](#manage-scheduled-tasks)。

Claude 会在两个位置查找该文件，并使用它找到的第一个。

| 路径 | 作用域 |
| :- | :- |
| `.claude/loop.md` | 项目级。两个文件都存在时优先使用。 |
| `~/.claude/loop.md` | 用户级。适用于任何未定义自己文件的项目。 |

用纯 Markdown 编写 `loop.md` 文件，如下例所示，它让发布分支保持健康：

```markdown
Check the `release/next` PR. If CI is red, pull the failing job log,
diagnose, and push a minimal fix. If new review comments have arrived,
address each one and resolve the thread. If everything is green and
quiet, say so in one line.
```

对 `loop.md` 的编辑会在下一次迭代生效，因此你可以在循环运行时改进指令。两个位置都不存在 `loop.md` 时，循环回退到内置维护提示词。保持文件简洁：超过 25,000 字节的内容会被截断。

### 停止循环

* **[自主节奏循环](#let-claude-choose-the-interval)**：循环在等待下一次迭代时，在空提示词上按 `Esc` 即可停止。你也可以在 Claude 空闲时按 `Ctrl+C` 停止它，但你已附加的[后台会话](#detach-without-stopping-a-loop)除外。出现 `Pending wakeup cancelled` 提示即确认循环不会再触发。
* **[固定间隔循环](#run-on-a-fixed-interval)**：要停止诸如 `/loop 5m` 的循环，请让 Claude 取消它，例如 `cancel the deploy check loop`。`Esc` 和 `Ctrl+C` 都不会停止它，也不会停止任何你[直接让 Claude 调度](#manage-scheduled-tasks)的任务。未取消的循环会在你启动它[30 天后结束](#recurring-task-expiry)。

在[自主节奏模式](#let-claude-choose-the-interval)中，Claude 还可以在任务完成后自行结束循环。Claude 调用 [`ScheduleWakeup` 工具](https://code.claude.com/docs/en/tools-reference)并传入 `stop: true`，立即取消待执行唤醒。

当某次迭代结束而 Claude 没有调度下一次迭代时，自主节奏循环也可能停止。若要在约 20 分钟后额外迭代一次，参见 [`CLAUDE_CODE_LOOP_KEEPALIVE`](https://code.claude.com/docs/en/env-vars#variables)。

#### 脱离而不停止循环

当你[已附加到后台会话](https://code.claude.com/docs/en/agent-view.md#attach-to-a-session)且 Claude 空闲时，在空提示词上连按两次 `Ctrl+C` 以脱离。正在那里等待下一次迭代的自主节奏循环会继续运行，该次迭代会按计划启动。若想改为停止循环，请在脱离前按 `Esc`。用 `Ctrl+C` 脱离而不停止循环需要 Claude Code v2.1.295 或更高版本。

## 设置一次性提醒

对于一次性提醒，用自然语言描述你想要什么，而不要使用 `/loop`。Claude 会调度一个运行后自行删除的单次触发任务。

```text
remind me at 3pm to push the release branch
```

```text
in 45 minutes, check whether the integration tests passed
```

Claude 使用 cron 表达式将触发时间固定到具体的分钟和小时，并确认何时触发。

## 管理会话级定时任务

用自然语言让 Claude 列出或取消任务，或直接引用底层工具。

```text
what scheduled tasks do I have?
```

```text
cancel the deploy check job
```

这些是 Claude 使用的底层工具：

| 工具 | 用途 |
| :- | :- |
| `CronCreate` | 调度一个新任务。接受 5 字段 cron 表达式、要运行的提示词，以及它是重复还是一次性触发。 |
| `CronList` | 列出定时任务及其 ID、计划、[下一次运行时间](#jitter)和提示词。 |
| `CronDelete` | 按 ID 取消任务。 |

每个定时任务都有一个 8 字符 ID，你可以传给 `CronDelete`。一个会话一次最多可容纳 50 个定时任务。

## 会话级定时任务的运行方式

调度器每秒检查一次到期任务，并以低优先级将它们入队。定时提示词会在你的轮次之间触发，而不是在 Claude 响应过程中触发。如果任务到期时 Claude 正忙，提示词会等到当前轮次结束。

所有时间都按你的本地时区解释。`0 9 * * *` 这样的 cron 表达式表示你运行 Claude Code 的当地上午 9 点。

### 抖动

定时任务的实际运行时间可能与计划时间不同。如果每个会话的任务都严格按计划运行，许多任务会在同一时刻调用 API，因此 Claude Code 会偏移每个任务的运行时间。重复任务会延后运行，但每隔五分钟运行的任务（写作 `*/5 * * * *`）除外。安排在整点或半点的一次性任务会稍微提前运行。

要查看任务下次何时到期，请阅读终端中 Claude 的 `CronCreate` 调用下方那一行。该行在计划之后显示该时间，例如 `next run 10:21 AM`。要稍后再检查，[让 Claude 列出你的任务](#manage-scheduled-tasks)，并查看 `CronList` 调用下方行中的 `next run`。这些行中的下次运行时间需要 Claude Code v2.1.299 或更高版本。

#### 重复任务延后多久运行

除非每隔五分钟运行，否则重复任务的每次运行最多延后到距下一次运行间隔的一半，且最多延后 30 分钟。你的任务属于以下三种情况之一：

* **均匀间隔运行**：间隔相等的任务（例如每小时、每天或每 10 分钟）每次运行的延后分钟数相同，会话空闲时也是如此。
* **不均匀间隔运行**：间隔不均的任务（例如每小时安排在 `:00` 和 `:15`）在每次运行时可能延后不同的分钟数。
* **每隔五分钟**：写作 `*/5 * * * *` 的任务不会被延后。恰好在上次运行五分钟后运行会在五分钟的[提示词缓存](https://code.claude.com/docs/en/prompt-caching.md#which-ttl-each-request-gets)过期之后开始，因此每次运行会提前 15 秒启动。

下表显示常见计划的每次运行何时开始。

| 计划 | 每次运行何时开始 |
| :- | :- |
| 每隔 5 分钟，写作 `*/5 * * * *`，即 `/loop 5m` 创建的计划 | 上一次运行后 4 分 45 秒 |
| 每隔 10 分钟 | 延后 0 到 5 分钟 |
| 每隔 30 分钟 | 延后 0 到 15 分钟 |
| 每小时或更少（例如每天） | 延后 0 到 30 分钟 |

例如，`7,37 * * * *` 将任务安排在 `:07` 和 `:37`，两者相隔 30 分钟，因此其延迟在 0 到 15 分钟之间。如果此任务的延迟是 14 分钟，则它每小时在 `:21` 和 `:51` 运行。将计划改到其他分钟会移动运行时间，并且仍会在其上叠加延迟。

#### 一次性任务何时提前运行

安排在 `:00` 或 `:30` 的一次性任务最多提前 90 秒运行。Claude Code 不会偏移安排在其他分钟的一次性任务，因此时间重要时，请把它安排在非整点和非半点：用 `3 9 * * *` 而不是 `0 9 * * *`。

### 重复任务过期

重复任务在创建 30 天后自动过期。该任务会最后触发一次，然后自行删除。这限定了被遗忘的循环最长能运行多久。在 v2.1.330 之前，上限为 7 天，那些版本上用 `CronCreate` 创建的重复任务会保留该上限。

如果你需要重复任务持续更久，请在它过期前取消并重新创建，或使用[云端定时任务](https://code.claude.com/docs/en/routines.md)或[桌面端定时任务](https://code.claude.com/docs/en/desktop-scheduled-tasks.md)以获得持久的调度。

## Cron 表达式参考

`CronCreate` 接受标准 5 字段 cron 表达式：`minute hour day-of-month month day-of-week`。所有字段都支持通配符（`*`）、单值（`5`）、步长（`*/15`）、范围（`1-5`）和逗号分隔列表（`1,15,30`）。

| 示例 | 含义 |
| :- | :- |
| `*/5 * * * *` | 每隔 5 分钟 |
| `0 * * * *` | 每小时整点 |
| `7 * * * *` | 每小时的第 7 分钟 |
| `0 9 * * *` | 当地时间每天上午 9 点 |
| `0 9 * * 1-5` | 当地时间工作日上午 9 点 |
| `30 14 15 3 *` | 当地时间 3 月 15 日下午 2:30 |

星期字段用 `0` 或 `7` 表示星期日，直到 `6` 表示星期六。不支持 `L`、`W`、`?` 等扩展语法，也不支持 `MON` 或 `JAN` 等名称别名。

当同时约束了月内日期和星期时，只要任一字段匹配，该日期就匹配。这遵循标准 vixie-cron 语义。

## 禁用会话级定时任务

在你的环境中设置 `CLAUDE_CODE_DISABLE_CRON=1` 可完全禁用调度器。`CronCreate` 和 `/loop` 会变得不可用，任何已调度的任务会停止触发。当项目的 `.claude/scheduled_tasks.json` 文件保存有任务时，`CronList` 和 `CronDelete` 仍然可用，因此你仍可让 Claude 列出或取消它们。禁用 flags 的完整列表见[环境变量](https://code.claude.com/docs/en/env-vars.md)。

## 限制

会话级调度有固有约束：

* 任务仅在 Claude Code 正在运行且空闲时触发。关闭终端或让会话退出会停止触发。[将会话转入后台](https://code.claude.com/docs/en/agent-view.md#from-inside-a-session)会把 `/loop` 任务带到后台会话中，后者在无终端的情况下继续运行。
* 错过的触发不会补跑。如果任务的计划时间在 Claude 忙于长时间请求时过去，它会在 Claude 空闲时触发一次，而不是每个错过的间隔都触发一次。
* 在[后台会话](https://code.claude.com/docs/en/agent-view.md#from-inside-a-session)中，如果下一次唤醒到期时会话的进程未运行（例如崩溃之后），[自主节奏循环](#let-claude-choose-the-interval)会停止。进程再次启动时，记录会显示[唤醒不会触发的通知](https://code.claude.com/docs/en/errors.md#restarted-after-its-next-loop-wakeup-was-due)。要继续循环，请[回复该会话](https://code.claude.com/docs/en/agent-view.md#peek-and-reply)并让 Claude 保持其运行。
* 当你用 `claude --resume` 或 `claude --continue` 恢复时，Claude Code 会恢复用 `CronCreate` 调度的任务，但[已过期](#seven-day-expiry)的重复任务和时间已过的一次性任务除外。如果你在轮次之间选择 `Exit and stop tasks` 退出，也会丢失会话级任务。恢复后，重新运行你之前的 `/loop` 命令以重启[自主节奏循环](#let-claude-choose-the-interval)或其他你丢失的循环。
* 恢复的重复任务不会补跑会话未运行期间错过的运行。它的下一次运行是恢复后第一个到期的运行，并且该次运行也会应用[抖动](#jitter)。
* 当你用 `claude --resume` 或 `claude --continue` 恢复时，Claude Code 不会重启会话结束时正在运行的后台 Bash 命令和监视器。如果你仍需要某个，请让 Claude 重新启动它。
* 关闭[特性标志拉取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)时，Claude Code 会把你要求在会话间保留的任务保存在项目的 `.claude/scheduled_tasks.json` 文件中。当 `.claude` 目录或该文件是符号链接时，Claude Code 会返回错误。要在另一个文件夹（例如新的 worktree）中运行已保存的任务，请在那里重新创建它。

对于需要无人值守运行的 cron 驱动自动化：

* [云端定时任务](https://code.claude.com/docs/en/routines.md)：在云端按计划、通过 API 调用或根据 GitHub 事件运行
* [GitHub Actions](https://code.claude.com/docs/en/github-actions.md)：在 CI 中使用 `schedule` 触发器
* [桌面端定时任务](https://code.claude.com/docs/en/desktop-scheduled-tasks.md)：在你的机器上本地运行
