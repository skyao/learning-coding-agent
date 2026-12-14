---
title: "编排 Claude Code 会话团队（agent teams）"
linkTitle: "Agent teams"
date: 2026-12-02
originalTitle: "Orchestrate teams of Claude Code sessions"
sourceUrl: "https://code.claude.com/docs/en/agent-teams"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [多智能体, Agent 循环, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Agent teams 是实验功能，默认关闭，需设置 CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1。一个会话担任 team lead，负责派生 teammate、分配任务并汇总结果；每个 teammate 是独立的 Claude Code 实例，有自己的上下文窗口，可互相直接发消息。架构含 team lead、teammates、共享任务列表和 mailbox（每个 agent 一个 JSON 文件），任务依赖自动解锁。与 subagent 的区别是 teammate 之间可直接通信、自行协调，token 成本更高；文档建议多数流程从 3-5 个 teammate 起步，每人 5-6 个任务。teammate 可复用 subagent 定义，权限模式沿用 lead 的；已知限制包括 in-process teammate 无法随 /resume 恢复、每会话只能有一个团队、不支持嵌套团队、split pane 需要 tmux 或 iTerm2。

**保留理由**：描述了 Claude Code 多智能体团队的角色、mailbox 与任务列表机制、权限继承和与 subagent 的取舍，是多智能体实现的直接资料。

---

编排由多个 Claude Code 会话组成的团队

> 把多个 Claude Code 实例作为一个团队协同起来，共享任务、在智能体之间传递消息，并进行集中管理。

> [!WARNING]
>
> Agent teams 是实验功能，默认关闭。在 [settings.json](https://code.claude.com/docs/en/settings.md) 或环境中设置 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 即可启用。Agent teams 在会话恢复、任务协调和关闭行为方面有[已知限制](#limitations)。

Agent teams 让你协调多个 Claude Code 实例协同工作。一个会话担任团队负责人（team lead），负责协调工作、分配任务并汇总结果。队友（teammate）各自独立工作，拥有自己的上下文窗口，并彼此直接通信。你也可以直接与任何队友对话，不必经过负责人。

在搭建团队之前，先确认是否有更轻量的方案可以完成任务。[子智能体](https://code.claude.com/docs/en/sub-agents.md)在单个会话内工作，而借助[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)，Claude 可以在你自己运行的多个会话之间传递发现。

## 何时使用 agent teams

对于并行探索能带来真正价值的任务，agent teams 最为有效。完整场景见[用例示例](#use-case-examples)。最强的用例是：

* **研究与审查**：多个队友可以同时调查问题的不同方面，然后分享并质疑彼此的发现
* **新模块或新功能**：每个队友可以各自负责互不干扰的一块
* **用竞争性假设调试**：队友并行验证不同理论，更快收敛到答案
* **跨层协调**：跨前端、后端和测试的改动，分别由不同的队友负责

Agent teams 会增加协调开销，并且比单个会话消耗多得多的 token。当队友能够独立操作时，它们效果最好。对于顺序任务、同一文件的编辑或依赖很多的工作，单个会话或[子智能体](https://code.claude.com/docs/en/sub-agents.md)更有效。

### 与子智能体对比

Agent teams 和[子智能体](https://code.claude.com/docs/en/sub-agents.md)都能让你并行工作，但运作方式不同。若要在没有团队的情况下让多个独立会话互相传递消息，见[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)。

![对比子智能体与 agent team 架构的示意图。子智能体由主智能体派生，完成工作后把结果报告回去。Agent teams 通过共享任务列表协调，队友之间直接通信。](images/img-01-0a4ed2.webp)

子智能体把结果报告回主智能体。在 agent teams 中，队友共享任务列表、认领工作，并彼此直接通信。

| | 子智能体 | Agent teams |
| :- | :- | :- |
| **上下文** | 有自己的上下文窗口；结果返回给调用方 | 有自己的上下文窗口；完全独立 |
| **通信** | 把结果返回给调用方。Claude 在派生时[命名](https://code.claude.com/docs/en/sub-agents.md#subagent-names)过的子智能体还可以[互相发消息](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup) | 队友之间直接发消息 |
| **协调** | 主智能体管理所有工作 | 通过消息自行协调，另有[具备 Task 工具的智能体](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)共享的任务列表 |
| **最适合** | 只关心结果的专注型任务 | 需要讨论与协作的复杂工作 |
| **token 成本** | 较低：结果经摘要返回主上下文 | 较高：每个队友都是独立的 Claude 实例 |

当你需要快速、专注并会回报结果的工作者时，使用子智能体。当队友需要分享发现、互相质疑并自行协调时，使用 agent teams。

## 启用 agent teams

Agent teams 默认关闭。把 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 环境变量设为 `1` 即可启用，可以在 shell 环境中设置，也可以通过 [settings.json](https://code.claude.com/docs/en/settings.md)：

```json settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

启用 agent teams 也会改变普通的委派行为。Claude 可能会自行[命名一个子智能体](https://code.claude.com/docs/en/sub-agents.md#subagent-names)，而在 agent teams 启用期间，Claude 命名的子智能体会作为队友启动，因此即使你没有要求，团队也可能形成。更多内容见 [Claude 如何启动 agent teams](#how-claude-starts-agent-teams)；要关闭该行为，见 [Claude 派生队友而不是子智能体](#claude-spawns-teammates-instead-of-subagents)。

派生队友还需要交互式会话。在使用 `-p` 标志的[非交互模式](https://code.claude.com/docs/en/headless.md)下，包括 Agent SDK 会话，Claude 不会派生队友，即使启用了 agent teams，Claude 命名的子智能体也会作为普通的[子智能体](https://code.claude.com/docs/en/sub-agents.md)运行。

## 启动你的第一个 agent team

启用 agent teams 后，用自然语言描述任务和你想要的队友。Claude 会派生出它们，并根据你的提示词协调工作。

下面这个示例之所以效果好，是因为三个角色彼此独立，可以各自探索问题而无需等待对方：

```text wrap
I'm designing a CLI tool that helps developers track TODO comments across
their codebase. Spawn three teammates to explore this from different angles:
one on UX, one on technical architecture, one playing devil's advocate.
```

接下来，Claude 会在[具备 Task 工具的会话](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)中填充[共享任务列表](https://code.claude.com/docs/en/interactive-mode.md#task-list)，为每个视角派生一名队友，让他们探索问题，并在结束时汇总发现。

Claude 有时可能改用[子智能体](https://code.claude.com/docs/en/sub-agents.md)而不创建团队。子智能体与队友出现在同一个智能体面板中，因此仅凭面板无法确认团队已经形成。如果 Claude 派生出的是子智能体，再问一次并明确要求一个 agent team。

负责人的终端在提示词输入框下方的智能体面板中列出队友。在面板中：

* **上下方向键**：选择一名队友
* **Enter**：打开所选队友的转录并直接给它发消息
* **Escape**：清除选择。当你正在查看某位队友的转录时，Escape 会打断该队友当前的回合

只要还有任何队友或子智能体在工作，处于空闲状态的队友行就会留在面板中，因此你可以选择它查看转录或再派工作。等到面板中所有智能体都空闲后，空闲行会在 30 秒后隐藏，并在该队友下一个回合时重新出现；隐藏期间队友仍在运行，也仍可寻址。

当同时空闲的队友超过三个时，前三行之外的行会折叠成一行，并显示折叠的队友数量，例如五个空闲时显示 `2 idle agents`。选中它并按 Enter 可展开折叠的行，按 Esc 可再次折叠。工作中的队友、失败的队友以及你正在查看的队友始终保留自己的行。

如果你希望每个队友各自占用一个分屏，见[选择显示模式](#choose-a-display-mode)。

## 控制你的 agent team

用自然语言告诉负责人你想要什么。它会根据你的指示处理团队协调、任务分配和委派。

### 选择显示模式

Agent teams 支持两种显示模式：

* **进程内（In-process）**：所有队友都在你的主终端内运行。在智能体面板中用上下方向键选择一名队友，然后按 Enter 查看并输入消息直接发给它。适用于任何终端。
* **分屏（Split panes）**：每个队友都有自己的窗格。你可以同时看到所有人的输出，并点击某个窗格直接交互。需要 tmux 或 iTerm2。

> [!NOTE]
>
> `tmux` 在某些操作系统上有已知限制，传统上在 macOS 上效果最好。在 iTerm2 中使用 `tmux -CC` 是建议的 `tmux` 入口方式。

在[启用](#enable-agent-teams) agent teams 后，按以下步骤给每个队友分配自己的窗格：

**1. 安装 tmux 或设置 iTerm2**

分屏模式需要 [tmux](https://github.com/tmux/tmux/wiki) 或带 [`it2` CLI](https://github.com/mkusaka/it2) 的 iTerm2。设置你将运行 Claude Code 的那一个：

* **tmux**：通过系统的包管理器安装。各平台的说明见 [tmux wiki](https://github.com/tmux/tmux/wiki/Installing)。
* **iTerm2**：安装 [`it2` CLI](https://github.com/mkusaka/it2)，然后在 **iTerm2 > Settings > General > Magic > Enable Python API** 中启用 Python API。

**2. 打开分屏**

在你修改 [`teammateMode`](https://code.claude.com/docs/en/settings-reference#teammatemode) 设置之前，队友都在进程内运行。

在 `~/.claude/settings.json` 中把它设为 `"auto"`：

```json
{
  "teammateMode": "auto"
}
```

使用 `"auto"` 时，如果你在 tmux 或 iTerm2 中运行 Claude Code，队友会在分屏中打开；在其他终端中则在进程内运行。

**3. 启动 Claude Code 并派生队友**

在 tmux 或 iTerm2 中运行 `claude`，然后让 Claude 派生队友。

如果 iTerm2 中出现 `it2` 的设置提示，选择 **Install it2 now**，以便在你的 iTerm2 窗口中打开窗格。

如果你在 tmux 和 iTerm2 之外运行 Claude Code，或窗格没有在你的 iTerm2 窗口中打开，再次修改 `teammateMode`：

* **在 tmux 和 iTerm2 之外**：安装 tmux 后，把 `teammateMode` 设为 `"tmux"`。窗格会在一个单独的 tmux 会话中打开。要观察它们，从 Claude Code 提示符处的 `View teammates` 行复制命令，并在第二个终端中运行该命令。
* **窗格没有在你的 iTerm2 窗口中打开**：把 `teammateMode` 设为 `"iterm2"`，使用 iTerm2 自己的窗格。这样只有在设置好 `it2` 并在 iTerm2 中运行 Claude Code 时，队友才会启动。

要为单个会话设置模式，把它作为标志传入：

```bash
claude --teammate-mode auto
```

`--teammate-mode` 标志是实验性的，不会出现在 `claude --help` 中。

### 指定队友和模型

Claude 根据你的任务决定派生多少名队友，你也可以明确指定：

```text wrap
Spawn 4 teammates to refactor these modules in parallel. Use Sonnet for
each teammate.
```

Claude Code 按以下顺序取第一个适用项，作为每位队友的模型：

1. 你的派生提示词为该队友指定的模型。
2. 对于从[子智能体定义](#use-subagent-definitions-for-teammates)派生的队友，取定义中的 `model`，其中 `inherit` 表示选择负责人的模型。
3. [`CLAUDE_CODE_SUBAGENT_MODEL`](https://code.claude.com/docs/en/model-config#environment-variables)，当其被设为 `inherit` 以外的任何值时。
4. 负责人当前的模型。

如果已安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 在其 [`agent.spawn`](https://code.claude.com/docs/en/plugins/mods/reference#subagents) 钩子中设置了模型，Claude Code 会使用该模型取代第一个来源。

如果你设置了 [`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`](https://code.claude.com/docs/en/sub-agents#run-every-subagent-on-one-model)，前两个来源不再适用。当 `CLAUDE_CODE_SUBAGENT_MODEL` 被设为 `inherit` 以外的任何值时，Claude Code 从它选择每位队友的模型，否则使用负责人当前的模型。需要 Claude Code v2.1.257 或更高版本。

在 v2.1.251 之前，`CLAUDE_CODE_SUBAGENT_MODEL` 在这个顺序中排在最前。

> [!NOTE]
>
> `teammateDefaultModel` 在 v2.1.234 中被移除；Claude Code 会忽略残留的值。请改为在提示词中指定模型。

Claude Code 会用它为队友选择的模型对照任何 [`availableModels`](https://code.claude.com/docs/en/model-config#restrict-model-selection) 允许列表。当允许列表阻止某个值时，Claude Code 会替换为另一个模型：

* **`opus` 这类系列别名**：在 Anthropic API 和 AWS 上的 Claude Platform 上，Claude Code 会用允许列表允许的该系列最新版本运行队友。在具备供应商特定模型 ID 的供应商上（[替换不生效](https://code.claude.com/docs/en/model-config.md#restrict-model-selection)），被阻止的别名会按下一项的规则像其他被阻止的值一样回退
* **任何其他被阻止的值，包括在替换不生效的供应商上的系列别名，或所属系列没有允许版本的别名**：Claude Code 改用负责人的模型运行队友。如果你设置了 `CLAUDE_CODE_SUBAGENT_MODEL`，Claude Code 会按同样的规则先尝试该模型

默认情况下，使用负责人模型的队友会继承负责人的 [effort 级别](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)。在分屏模式下，此行为从 v2.1.186 起适用；更早的版本不会把负责人的会话 effort 传给分屏队友。关于使用其他模型的队友，见[子智能体与队友的 effort 级别](https://code.claude.com/docs/en/model-config.md#effort-level-of-subagents-and-teammates)。

### 让队友先规划再实施

对于复杂或有风险的任务，你可以让队友先规划再实施。当负责人处于[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)时，Claude 派生的队友也会在计划模式下工作，直到它的计划就绪。先把负责人切换到计划模式，然后要求该队友：

```text wrap
Spawn an architect teammate to refactor the authentication module.
```

当该队友完成规划后，会向负责人发送一个计划审批请求。如果你在派生该队友之后没有改变它的权限模式，Claude Code 会在请求到达后立即批准该计划，无需负责人审查。批准后，队友退出计划模式并开始实施。Claude Code 会把负责人当前的[权限模式](#permissions)传给它，若该模式是计划模式则改为 Manual。

如果你在查看某个正在运行的进程内队友的会话时按下 [`Shift+Tab`](https://code.claude.com/docs/en/permission-modes#switch-permission-modes)，把它置于计划模式，那么这次运行的计划由负责人审查，而不是由 Claude Code 批准。系统不会要求你批准；负责人会批准它，或把它退回修改。

### 直接与队友对话

每个队友都是一个完整、独立的 Claude Code 会话。你可以直接给任何队友发消息，给出额外指示、追问或改变其做法。

* **进程内模式**：在智能体面板中用上下方向键选择一名队友，然后按 Enter 查看其会话并输入消息发送。选中队友后按 `x` 可停止它。按 Ctrl+T 切换任务列表。
* **分屏模式**：点击进入某个队友的窗格，直接与其会话交互。每个队友都有自己终端的完整视图。

当你正在查看某个进程内队友时，纯文本和[技能](https://code.claude.com/docs/en/skills.md)会发给该队友，内置命令则发往负责人的会话，并有以下保障：

* `/compact`、`/clear` 和 `/rewind` 作用于负责人的对话，因此从这个视图运行其中之一时，Claude Code 会先请你确认。
* `/model` 和 `/fast` 设置的是负责人的模型和快速模式，而不是队友的，因此不能从这个视图运行。会有通知告诉你原因。

队友的模型和快速模式在派生时就已固定。

### 分配和认领任务

共享任务列表协调整个团队的工作。负责人创建任务，队友推进它们。任务有三种状态：待处理、进行中和已完成。任务还可以依赖其他任务，在依赖完成之前会在任务列表中显示为受阻。队友不会自行认领受阻的任务，但你或负责人仍可以分配它。

[没有 Task 工具](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)的智能体通过消息协调，而不使用共享任务列表。

负责人可以明确分配任务，队友也可以自行认领：

* **负责人分配**：告诉负责人把哪个任务交给哪位队友
* **自行认领**：完成一个任务后，队友自行接下下一个未分配、未被阻塞的任务

任务认领使用文件锁，以防多个队友同时尝试认领同一任务时发生竞态。

### 关闭队友

要优雅地结束某个队友的会话，按名称引用它。例如，对于名为 researcher 的队友：

```text wrap
Ask the researcher teammate to shut down
```

负责人会发送关闭请求。队友可以批准并优雅退出，也可以拒绝并给出解释。

团队的共享目录会在会话结束时自动清理，因此没有单独的清理步骤。关于哪些目录会被删除、哪些会留在磁盘上，见[架构](#architecture)。

### 用钩子强制质量门

使用[钩子](https://code.claude.com/docs/en/hooks.md)在队友完成工作或任务创建、完成时强制执行规则：

* [`TeammateIdle`](https://code.claude.com/docs/en/hooks#teammateidle)：在队友即将进入空闲时运行。以退出码 2 退出可发送反馈并让队友继续工作。
* [`TaskCreated`](https://code.claude.com/docs/en/hooks#taskcreated)：在任务被创建时运行。以退出码 2 退出可阻止创建并发送反馈。
* [`TaskCompleted`](https://code.claude.com/docs/en/hooks#taskcompleted)：在任务被标记为完成时运行。以退出码 2 退出可阻止完成并发送反馈。

## Agent teams 如何工作

本节介绍 agent teams 背后的架构与机制。如果你想开始使用它们，见上文的[控制你的 agent team](#control-your-agent-team)。

### Claude 如何启动 agent teams

要启动团队，向 Claude 要队友。在 agent teams 启用期间，当 Claude 带 `name` 调用 [Agent 工具](https://code.claude.com/docs/en/tools-reference.md)时，它会启动一名队友，除非该调用是[分叉](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)，或在调用本身上传入了 `isolation`。Claude Code 不会请你确认这次启动。

Claude 也会自行命名普通子智能体，以便之后给它们发消息。这些调用遵循同样的规则，因此即使你没有要求，团队也可能形成。如果你想要的是子智能体，[关闭 agent teams](#claude-spawns-teammates-instead-of-subagents)。

### 架构

一个 agent team 由以下部分组成：

| 组件 | 作用 |
| :- | :- |
| **Team lead** | 派生队友并协调工作的主 Claude Code 会话 |
| **Teammates** | 各自处理所分配任务的独立 Claude Code 实例 |
| **Task list** | 队友认领并完成的共享工作项列表 |
| **Mailbox** | 智能体之间通信用的消息系统 |

每个智能体的信箱是 `~/.claude/teams/{team-name}/inboxes/{agent-name}.json` 下的一个 JSON 文件。Claude Code 在读取信箱文件时会校验每个条目。不符合消息格式的条目会被报告为错误并从文件中移除；有效消息仍会投递。

无论消息是纯文本还是计划审批、关闭请求这类结构化协议消息，只有写入收件人的信箱文件成功时，Claude Code 才会报告消息已发送。写入失败时（例如磁盘已满或信箱目录不可写），发送方智能体会收到错误，什么也不会发出。错误消息和恢复步骤见[无法写入队友的信箱](https://code.claude.com/docs/en/errors.md#failed-to-write-to-a-teammate-inbox)。

Claude Code 自动管理任务依赖：当某个队友完成了一个被其他任务依赖的任务时，它会解除这些依赖任务的阻塞，无需你采取任何操作。

团队和任务以会话派生的名称存储在本地。名称由 `session-` 加上会话 ID 的前八个字符组成：

* **团队配置**：`~/.claude/teams/{team-name}/config.json`。会话结束时，Claude Code 会删除团队配置目录。
* **任务列表**：`~/.claude/tasks/{team-name}/`。该目录在会话结束后仍留在磁盘上。要修改 [Claude Code 保留它的时长](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)，设置 [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#cleanupperioddays)。

Claude Code 会在会话启动时自动生成这两者，并随着队友加入、进入空闲或离开而更新。

团队配置保存会话 ID、tmux 窗格 ID 等运行时状态，因此不要手工编辑或预先编写它：你的改动会在下一次状态更新时被覆盖。

要定义可复用的队友角色，请改用[子智能体定义](#use-subagent-definitions-for-teammates)。

团队配置包含一个 `members` 数组，记录每个成员的名字和智能体 ID。负责人条目的智能体类型始终是 `team-lead`。队友条目携带负责人在派生它时指定的智能体类型，无论是[内置类型](https://code.claude.com/docs/en/sub-agents.md#built-in-subagents)还是[子智能体定义](#use-subagent-definitions-for-teammates)；负责人没有指定时该字段省略。队友可以读取这个文件来发现其他团队成员。

团队配置没有项目级的对应物。项目目录中 `.claude/teams/teams.json` 这样的文件不会被识别为配置；Claude 会把它当作普通文件。

### 为队友使用子智能体定义

在任一显示模式下派生队友时，你都可以引用项目、用户、托管或插件[子智能体作用域](https://code.claude.com/docs/en/sub-agents.md#choose-the-subagent-scope)中的[子智能体](https://code.claude.com/docs/en/sub-agents.md)类型。这样你可以一次性定义一个角色（例如 security-reviewer 或 test-runner），并在作为委派子智能体和作为 agent team 队友时复用。

要使用子智能体定义，在让 Claude 派生队友时点名它：

```text wrap
Spawn a teammate using the security-reviewer agent type to audit the auth module.
```

Claude Code 会读取你点名的子智能体定义，并把其中以下部分应用到队友。某部分若取决于队友的[显示模式](#choose-a-display-mode)，条目中会说明：

* **`tools`**：Claude Code 把队友限制在定义中 `tools` 列表的工具内；当定义启用了[持久记忆](https://code.claude.com/docs/en/sub-agents.md#enable-persistent-memory)时，还会加上 Read、Write 和 Edit。对于进程内队友，Claude Code 会在该列表中加上 `SendMessage`；在[具备 Task 工具的会话](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)中，还会加上 `TaskCreate`、`TaskGet`、`TaskList` 和 `TaskUpdate`。
* **`model`**：当你的派生提示词没有指定模型时，Claude Code 在两种显示模式下都使用定义中的 `model`。见 [Claude Code 如何选择队友的模型](#specify-teammates-and-models)。
* **`disallowedTools`**：对于进程内队友，Claude Code 会从队友的工具集中移除定义中 `disallowedTools` 列出的工具。即使列表点名了 `SendMessage` 和它添加的 Task 工具，这些工具仍然可用。
* **`effort`**：对于进程内队友，Claude Code 按 [frontmatter effort 规则](https://code.claude.com/docs/en/model-config.md#set-the-effort-level)应用定义中的 [`effort`](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields)。
* **`autoCompactWindow`**：对于进程内队友，Claude Code 按[该字段的规则](https://code.claude.com/docs/en/sub-agents.md#subagent-auto-compact-window)应用定义中的 [`autoCompactWindow`](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields)。分屏队友忽略该字段。需要 Claude Code v2.1.296 或更高版本。
* **正文**：对于进程内队友，Claude Code 会把定义的正文作为额外指令追加到其默认系统提示词。对于分屏队友，Claude Code 用该正文替代其默认系统提示词。
* **`skills`**：Claude Code 在两种显示模式下都不会把定义中的 `skills` 应用到队友。队友从你的项目和用户设置中加载技能。
* **`mcpServers`**：对于分屏队友，Claude Code 按[该字段的规则](https://code.claude.com/docs/en/sub-agents.md#scope-mcp-servers-to-a-subagent)应用定义中的 `mcpServers`，这些规则也涵盖以 `--agent` 启动的会话。进程内队友忽略该字段，从你的项目和用户设置中加载 MCP 服务器。

当 Claude 给一个已不再运行的进程内队友发消息时，Claude Code 会在同一会话中把它唤回，恢复为它保存的对话，并把该消息作为其下一条提示词。恢复会话之后，队友不会以这种方式被唤回，原因见[恢复限制](#limitations)。

对于被唤回的队友，只有当该定义来自项目的 `.claude/agents/` 目录或 `--add-dir` 目录，并且你已[信任智能体文件所在的文件夹](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)时，Claude Code 才会重新应用该定义。信任父文件夹不算数。在此之前，队友唤回时不会带上定义中的任何工具或指令，只保留 Claude Code 为每个进程内队友添加的工具。通知文本见[队友的智能体定义未被恢复](https://code.claude.com/docs/en/errors.md#teammate-agent-definition-not-restored)。

### 权限

要循环切换一个正在运行的队友的权限模式，按 [`Shift+Tab`](https://code.claude.com/docs/en/permission-modes#switch-permission-modes)，不过进程内队友也可能改为在负责人的模式下运行。对于分屏队友，在其窗格中按下。对于[进程内](#choose-a-display-mode)队友，在[查看其会话](#talk-to-teammates-directly)时按下，队友会在开始下一个回合时检查它的模式。

> [!NOTE]
>
> 不在[计划模式](#have-teammates-plan-before-implementing)下的进程内队友，在负责人处于 [`acceptEdits`](https://code.claude.com/docs/en/permission-modes#auto-approve-file-edits-with-acceptedits-mode)、[`auto`](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode) 或 [`bypassPermissions`](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode) 模式时，会以负责人的模式运行。把该队友切换到 Manual 不会改变这一点，即使它的状态栏显示 Manual。
>
> 要让它编辑前询问，在智能体面板中选中 `main` 行按 Enter，并把负责人也切换到 Manual 模式。这样负责人也会询问，任何其他处于 Manual 模式的队友也一样。

你无法在派生时设置每位队友各自的权限模式。新队友以负责人的模式启动，包括 `bypassPermissions` 模式，`--dangerously-skip-permissions` 会打开该模式。如果负责人处于 [`dontAsk` 模式](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)，队友会改为以 [Manual 模式](https://code.claude.com/docs/en/permission-modes.md#available-modes)启动。对于负责人处于 Manual 或 `dontAsk` 模式的分屏队友，这需要 Claude Code v2.1.317 或更高版本。

[进程内](#choose-a-display-mode)队友在负责人实时的允许和拒绝规则下运行，因此 [`--disallowedTools`](https://code.claude.com/docs/en/cli-reference#cli-flags)、`--tools` 和 `--allowedTools` 都对其生效。对于分屏队友，请逐一检查每个标志：

* **`--disallowedTools` 和 `--tools`**：队友以负责人的命令行拒绝规则和工具列表启动。需要 Claude Code v2.1.309 或更高版本。
* **`--allowedTools`**：Claude Code 不会把该标志传给分屏队友，因此仅用它允许的操作在那里不会被预先批准。要预先批准这些操作，在启动负责人时把规则放进 [`--settings`](https://code.claude.com/docs/en/settings#change-a-setting-for-one-session) 的 `permissions.allow` 中。例如在 shell 中运行 `claude --settings '{"permissions":{"allow":["Bash(npm *)"]}}'`。这些规则对负责人和该会话的每个分屏队友生效。

队友的权限提示会出现在负责人会话中，因此请在那里亲自批准。你不需要批准[队友的计划](#have-teammates-plan-before-implementing)。

#### 智能体之间的消息

队友或[你的其他 Claude Code 会话](https://code.claude.com/docs/en/cross-session-messaging.md#how-a-session-treats-an-incoming-message)用 `SendMessage` 发送的消息，不能代表你回答权限提示。

在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，分类器会对智能体之间的消息施加两项检查：

* 它把从另一个智能体转述的批准声明视为不可信输入，而不当作你的确认。
* 它会在 Claude Code 投递 `SendMessage` 消息之前进行审查，包括关闭请求这类结构化协议消息。被它阻止的消息不会被投递。在依赖这一审查之前，请检查[哪些消息会跳过它](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)。

### 上下文与通信

每个队友都有自己的上下文窗口。派生时，队友会加载与普通会话相同的项目上下文：CLAUDE.md、MCP 服务器和技能。如果你用 [`--setting-sources`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动负责人，队友会从同样受限的来源列表加载。在 v2.1.281 之前，[分屏](#choose-a-display-mode)队友会加载所有设置来源。

队友还会收到负责人给出的派生提示词。负责人的对话历史不会传递过去。

**队友如何共享信息：**

* **自动投递消息**：队友发送消息时，会自动投递给收件人。
* **空闲通知**：当队友完成并停止时，它会自动通知负责人，并在通知中包含最终答案。如果队友的回合因 API 错误结束，它会通知负责人该回合失败，并附上错误文本。
* **共享任务列表**：[具备 Task 工具的智能体](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)可以看到任务状态并认领可用的工作。
* **队友消息**：按名字向一位特定的队友发送消息。要联系所有人，需为每个收件人各发一条消息。

负责人在派生队友时会为每位队友分配名字，任何队友都可以用该名字给其他队友发消息。要获得可在后续提示词中引用的稳定名字，请在派生指令中告诉负责人每个队友叫什么。

### Token 用量

Agent teams 比单个会话消耗多得多的 token。每个队友都有自己的上下文窗口，token 用量随活跃队友数量增加。对于研究、审查和新功能开发，额外的 token 通常值得。对于日常任务，单个会话更具成本效益。使用指导见 [agent team 的 token 成本](https://code.claude.com/docs/en/costs.md#agent-team-token-costs)。

进程内队友的请求落在主对话的[缓存 TTL 分桶](https://code.claude.com/docs/en/prompt-caching.md#which-ttl-each-request-gets)之外，因此它的缓存默认保留五分钟，在 Claude 订阅上也是如此。要保留一小时，把 [`subagentPromptCacheTtl`](https://code.claude.com/docs/en/settings-reference#subagentpromptcachettl) 设为 `1h`。API 对 1 小时缓存的写入按更高费率计费。

## 用例示例

这些示例展示 agent teams 如何处理并行探索能带来价值的任务。

### 运行并行代码审查

单个审查者往往一次只倾向于某类问题。把审查标准拆成彼此独立的领域，意味着安全、性能和测试覆盖能同时得到充分关注。提示词为每位队友指定不同的视角，使他们的工作不重叠：

```text wrap
Spawn three teammates to review PR #142:
- One focused on security implications
- One checking performance impact
- One validating test coverage
Have them each review and report findings.
```

每位审查者面对同一个 PR，但应用不同的筛选角度。负责人在他们完成后汇总三方的发现。

### 用竞争性假设进行调查

当根因不明确时，单个智能体往往找到一个看似合理的解释就停止查找。提示词通过让队友明确相互对立来对抗这一点：每个人的工作不仅是调查自己的理论，还要质疑其他人的理论。

```text wrap
Users report the app exits after one message instead of staying connected.
Spawn 5 agent teammates to investigate different hypotheses. Have them talk to
each other to try to disprove each other's theories, like a scientific
debate. Update the findings doc with whatever consensus emerges.
```

辩论结构是这里的关键机制。顺序调查会受锚定效应影响：一旦某个理论被探索过，后续调查就会偏向它。

当多个独立调查者积极地试图推翻彼此的理论时，幸存下来的理论很可能就是真正的根因。

## 最佳实践

### 给队友足够的上下文

队友会自动加载项目上下文，包括 CLAUDE.md、MCP 服务器和技能，但它们不继承负责人的对话历史。详见[上下文与通信](#context-and-communication)。在派生提示词中包含任务相关的细节：

```text wrap
Spawn a security reviewer teammate with the prompt: "Review the authentication module
at src/auth/ for security vulnerabilities. Focus on token handling, session
management, and input validation. The app uses JWT tokens stored in
httpOnly cookies. Report any issues with severity ratings."
```

### 选择合适的团队规模

队友数量没有硬性上限，但有实际约束：

* **token 成本线性增长**：每个队友都有自己的上下文窗口，并独立消耗 token。详见 [agent team 的 token 成本](https://code.claude.com/docs/en/costs.md#agent-team-token-costs)。
* **协调开销增加**：队友越多，通信、任务协调就越多，冲突的可能性也越大
* **收益递减**：超过某个点之后，增加队友并不会按比例加快工作

多数流程从 3-5 名队友开始。这在并行工作与可控的协调之间取得平衡。如果你有 15 个独立任务，3 名队友是一个不错的起点。

只有在工作确实受益于队友同时推进时才扩大规模。三名专注的队友往往胜过五名分散的队友。

### 合理设定任务规模

* **太小**：协调开销超过收益
* **太大**：队友长时间工作而没有中间检查，浪费精力的风险上升
* **刚刚好**：自包含、能产出明确交付物的工作单元，例如一个函数、一个测试文件或一次审查

> [!TIP]
>
> 负责人会把工作拆成任务并自动分配给队友。如果它创建的任务不够多，请它把工作拆成更小的部分。每位队友有 5-6 个任务，能让所有人保持高效，也让负责人在有人卡住时重新分配工作。

### 等待队友完成

有时负责人会自己开始实施任务，而不是等待队友。如果你注意到这种情况：

```text wrap
Wait for your teammates to complete their tasks before proceeding
```

### 从研究和审查开始

如果你是 agent teams 的新手，先从边界清晰、不需要写代码的任务开始：审查 PR、研究一个库或调查一个 bug。这些任务能体现并行探索的价值，又不会带来并行实施时的协调难题。

### 避免文件冲突

两名队友编辑同一个文件会导致覆盖。请拆分工作，让每位队友拥有不同的文件集合。

### 监控并引导

检查队友的进展，纠正行不通的做法，并在发现陆续到来时加以汇总。让团队长时间无人看管会增加浪费精力的风险。

## 故障排查

### 队友没有出现

如果你让 Claude 派生队友后它们没有出现：

* 在进程内模式下，队友会出现在提示词输入框下方的智能体面板中。用上下方向键选择一个，然后按 Enter 查看。
* 空闲后消失的队友行只是被隐藏了，并未停止。整个面板都空闲 30 秒后，空闲行会隐藏，并在该队友下一个回合时重新出现。空闲队友超过三个时，多余的行会折叠为一行 `N idle agents`，按 Enter 可展开。按名字给队友发消息即可让隐藏的行回来。
* 检查你交给 Claude 的任务是否足够复杂，值得组建团队。Claude 会根据任务决定是否派生队友。
* 如果你明确要求分屏，确保 tmux 已安装并在 PATH 中可用：
  ```bash
  which tmux
  ```
* 对于 iTerm2，确认 `it2` CLI 已安装，且 iTerm2 偏好设置中的 Python API 已启用。

### Claude 派生队友而不是子智能体

agent teams 启用期间，Claude 在负责人会话中命名的子智能体会作为队友启动。Claude [可以自行命名子智能体](#how-claude-starts-agent-teams)，因此这可能在一次你从未视为团队工作的委派中发生。

要让被命名的子智能体重新作为子智能体启动，把 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 设为 `0` 来关闭 agent teams：

```json settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "0"
  }
}
```

你不需要启动新会话：保存时 Claude Code 会把设置文件中的 `env` 值重新应用到运行中的会话，并在 Claude 每次派生子智能体时重新读取该变量，因此 Claude 下一个命名的子智能体就会作为子智能体启动。

在用户级 `settings.json` 中把该变量设为 `0` 会覆盖 shell 导出。其他设置来源仍可能启用 agent teams：

* **优先级更高的设置文件**：项目设置、本地设置和 `--settings` 载荷在用户设置之后应用，因此其中任何一个把该变量设为 `1` 的 `env` 条目都会胜出。见[设置优先级](https://code.claude.com/docs/en/settings.md#settings-precedence)。
* **托管设置**：[托管设置](https://code.claude.com/docs/en/server-managed-settings.md)在所有其他来源之后应用。如果你的组织在那里启用了 agent teams，请让管理员修改该托管值。

改动之后，Claude 可能仍会命名子智能体，该名字仍可作为 [`SendMessage` 地址](https://code.claude.com/docs/en/sub-agents#resume-subagents)使用。每个子智能体完成时，Claude 会收到其结果。

### 权限提示过多

队友的权限请求会向上冒泡到负责人，这可能造成摩擦。在派生队友之前，在[权限设置](https://code.claude.com/docs/en/permissions.md)中预先批准常见操作，以减少打断。

### 智能体提前停止

队友可能在遇到错误后停止，而不是恢复。通过以下方式检查它们的输出：在进程内模式下于智能体面板中选择该队友并按 Enter，或在分屏模式下点击其窗格，然后：

* 直接给它们额外指示
* 派生一名替补队友继续工作

来自负责人或其他队友的消息会唤醒正在等待重试失败 API 请求的进程内队友，因此它会立即重试，而不必等满整个重试延迟。

负责人也可能提前停止，在任务真正完成之前就认为团队已经结束。如果出现这种情况，请它继续。

### 孤立的 tmux 会话

如果 Claude Code 会话结束后 tmux 会话仍然存在，它可能没有被完全清理。列出会话并结束团队创建的那个：

```bash
tmux ls
tmux kill-session -t <session-name>
```

## 限制

Agent teams 是实验性的。目前需要注意的限制：

* **进程内队友无法随会话恢复**：`/resume` 和 `/rewind` 不会恢复进程内队友。恢复会话后，负责人可能尝试给已不存在的队友发消息。如果发生这种情况，请负责人派生新的队友。
* **任务状态可能滞后**：队友有时未能把任务标记为完成，从而阻塞依赖它的任务。如果某个任务看起来卡住了，检查工作是否实际完成，并手动更新任务状态，或请负责人提醒该队友。
* **关闭可能很慢**：队友会先完成当前的请求或工具调用再关闭，这可能耗时。
* **每个会话一个团队**：一个会话恰好有一个团队，作用域为该会话。你无法创建额外的命名团队，也无法跨会话共用一个团队。
* **不支持嵌套团队**：队友不能派生自己的队友。只有负责人可以管理团队。
* **进程内队友不能有后台子智能体**：进程内队友自己的子智能体在前台运行，因为队友的后台工作无法比负责人的进程存活更久。当队友派生的子智能体定义设置了 `background: true` 时，Claude Code 会返回错误。队友的 `run_in_background: true` 请求也会失败，或者报错，或者静默地在前台运行。从主对话启动的子智能体遵循[后台默认值](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)。
* **负责人固定**：主会话在其生命周期内都是负责人。你不能把队友提升为负责人，也不能转移领导权。
* **派生时无法设置每位队友的权限模式**：队友以[权限](#permissions)一节所述的权限模式启动。
* **分屏需要 tmux 或 iTerm2**：默认的进程内模式适用于任何终端。

## 下一步

了解并行工作与委派的相关做法：

* **轻量委派**：[子智能体](https://code.claude.com/docs/en/sub-agents.md)在你的会话内派生辅助智能体进行研究或验证，更适合不需要智能体间协调的任务
* **在自己的会话之间传递消息**：[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)让 Claude 在你自行运行的会话之间传递发现
* **手动并行会话**：[Git worktree](https://code.claude.com/docs/en/worktrees.md)让你自己运行多个 Claude Code 会话，不进行自动的团队协调
