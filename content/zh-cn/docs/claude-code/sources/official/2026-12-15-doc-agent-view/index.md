---
title: "文档：用 agent view 管理多个智能体"
linkTitle: "Agent view 多会话管理"
date: 2026-12-15
originalTitle: "Manage multiple agents with agent view"
sourceUrl: "https://code.claude.com/docs/en/agent-view"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 协作流程, 产品形态]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Agent view 处于 research preview，通过 `claude agents` 打开，把本机所有后台 Claude Code 会话集中在一屏，显示运行中、需要输入和已完成的会话；每个后台会话都是完整对话，脱离终端也能持续运行。在底部输入提示词并按 Enter 可派发新会话，按 Space 打开 peek 面板查看最近输出并回复，按 Enter 或 → 附加到完整会话，按 ← 或运行 /bg 可把现有会话转入后台，还可用 defaultToAgentsView 让 claude 默认打开 agent view。列表按状态分组为 Ready for review、Needs input、Working、Completed，支持 Ctrl+T 固定、Ctrl+X 两次删除、a:/s:/n:/o: 过滤器以及在派发输入框输入 /resume 恢复旧会话；行摘要是由 Haiku-class 模型生成的单行说明，会话活跃工作时最多每 15 秒更新一次。后台会话由单独的 supervisor 进程托管，关闭 agent view 后仍继续运行，已完成或等待下一条消息且未附加约一小时的会话会被停止进程以释放资源；派发或通过 `claude --bg` 启动的会话在编辑文件前会迁入 `.claude/worktrees/` 下的隔离 git worktree，也可用 `claude attach`、`claude logs`、`claude stop`、`claude respawn`、`claude agents --json` 等命令从 shell 管理。文档还覆盖权限模式与模型/effort/fast mode 默认值、配置与插件/MCP 传递、worktree 删除规则、supervisor 停止或计算机关机后的恢复、故障排查，以及后台会话同样消耗订阅配额、运行在本机等 limitations。

**保留理由**：详细说明了 agent view 的多会话监控与派发界面、键盘操作、后台 supervisor 托管、worktree 隔离和 shell 管理命令，并给出大量版本历史与限制信息。

---

用 agent view 管理多个智能体

> 在一块屏幕上派发（dispatch）并管理多个 Claude Code 会话。agent view 显示每个会话正在做什么，以及哪些会话需要你输入。

agent view 通过 `claude agents` 打开，是一个集中展示你所有后台会话（background session）的屏幕：哪些正在运行、哪些需要你输入、哪些已经完成。派发新会话，一眼就能看到它们的状态，而不必滚动翻看对话记录（transcript），并且只在某个会话需要你时介入。每个后台会话都是一个完整的 Claude Code 对话，无需附加终端也能持续运行，因此你可以随时打开它、回复并离开。

![终端中的 agent view。顶部一行统计等待输入、正在工作和已完成的会话数量。四个会话分别归在 Needs input、Working 和 Completed 组下。每一行显示会话的名称、最新状态或问题以及时间。底部是用于描述新任务的输入框和一行键盘操作提示。](images/img-01-9eaaa4.png)

当你有多个独立任务可以让 Claude 处理，而无需你盯着每一步时，可以使用 agent view。把修复 bug、审查拉取请求（pull request）和调查偶发失败的测试分别派发成三行，然后在另一个窗口继续工作，等某一行显示需要你或已有结果时再回来查看。

当你想更直接地在某个智能体的会话中工作时，附加（attach）到那一行以进入完整对话。

要将 agent view 与子智能体（subagent）、智能体团队（agent teams）和 worktree 做比较，见[并行运行智能体](https://code.claude.com/docs/en/agents.md)。agent view 在你的机器上运行会话，并由你逐个派发；如果要让 Claude 从一段对话中启动并跟踪云端的并行会话，见 [Projects](https://code.claude.com/docs/en/claude-projects.md)。

> [!NOTE]
>
> agent view 处于研究预览版（research preview）。随着功能演进，界面和键盘快捷键可能发生变化。

## 快速开始

本演练涵盖 agent view 的核心循环：派发任务，在 Claude 工作时观察其所在行的更新，用 peek 面板（peek panel）查看并回复，以及附加到完整对话。你派发的会话在你关闭 agent view 后仍会继续运行，所以你可以离开再回来。

**1. 打开 agent view**

在你的 shell 中运行：

```bash
claude agents
```

如果你还没有为该目录接受[工作区信任对话框（workspace trust dialog）](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)，Claude Code 会在 agent view 打开之前显示它，与 `claude` 显示的对话框相同。接受后会为该工作区保存信任并继续。如果拒绝，Claude Code 会直接退出，不打开 agent view。

agent view 打开时底部有一个输入框，还有一张随着会话启动而逐渐填充的表格。按 `Esc` 返回 shell；如果你是通过在会话里按 `←` 将会话转入后台而打开 agent view 的，`Esc` 会改为返回那个对话。你离开期间会话继续运行，下次打开 agent view 时会再次出现。

**2. 派发会话**

输入描述任务的提示词（prompt）并按 `Enter`。一个新的后台会话会开始执行该任务，并显示为一行，表明它正在工作、在等你还是已完成。新会话使用 agent view 顶部标题栏显示的模型。它初始使用的[权限模式](#permission-mode-model-and-effort)取决于你打开 agent view 的方式。

你在这里输入的每个提示词都会启动一个属于它自己的新会话。再输入一个提示词并按 `Enter`，会在第一个会话旁边启动第二个会话，而不是给它发送后续消息。你可以用这种方式并行运行多个会话。

每个会话独立消耗你的订阅配额，因此在一次派发很多会话之前请先看[限制](#limitations)。

**3. 查看并回复**

用方向键选择一行并按 `Space` 打开 peek 面板。它显示该会话最近的输出，或者它正在等待回答的问题，而不是完整对话记录。输入回复并按 `Enter` 即可发送，无需离开 agent view。

**4. 附加与脱离**

需要查看完整对话时，在行上按 `Enter` 或 `→` 附加。该会话会接管终端，成为一个完整的交互式 Claude Code 会话。在空提示符上按 `←` 可以脱离（detach）并返回表格。

**5. 引入现有会话**

这一步需要一个正在运行的会话。如果你跟着前面的步骤操作，当前终端里并没有打开的会话，所以请先在另一个终端打开一个普通的 `claude` 会话并给它发一条消息。

要把你已打开的会话移入 agent view，在会话中运行 `/bg`，或者在空提示符上按 `←` 将其转入后台并一步打开 agent view。在还没有任何消息的新会话中，`/bg` 会先要求你发送一条消息，而 `←` 可以立即生效。会话会继续运行，并作为一行出现在你派发的会话旁边。

在普通的 `claude` 会话中，在空提示符上按 `←` 会打开 agent view，页脚的 `←` 提示会报告你的后台会话情况：

* **提示**：会话打开后的十秒内，页脚显示 `← for agents`
* **等待数**：当后台会话在等待你输入时，同一位置会显示它们的数量，例如 `← 2 agents`；等待超过 99 个时显示 `← 99+ agents`。终端处于焦点状态时该计数大约每十秒刷新一次，焦点恢复时立即刷新
* **完成数**：当后台会话成功完成且没有任何会话在等待你输入时，页脚会短暂显示完成了多少个，例如两个会话完成时显示 `← 2 done`

等待数在增加或减少时、以及后台会话成功完成时会短暂变色。如果你开启了 [`prefersReducedMotion`](https://code.claude.com/docs/en/settings-reference#prefersreducedmotion)，你将看不到颜色变化，也看不到 `done` 计数。在[屏幕阅读器模式（screen reader mode）](https://code.claude.com/docs/en/accessibility.md)下，`←` 提示及其计数会被隐藏。

### 默认打开 agent view

要让不带参数的 `claude` 打开 agent view 而不是新开一个对话，请打开一项 `/config` 设置。

**1. 开启设置**

在普通的 `claude` 会话中运行 `/config`，然后开启 **Open agents view by default**。要跳过菜单，直接设置 [`defaultToAgentsView`](https://code.claude.com/docs/en/settings-reference#defaulttoagentsview) 键：

```text
/config defaultToAgentsView=true
```

**2. 启动 Claude Code**

退出该会话，然后不带参数运行 `claude`：

```bash
claude
```

agent view 会取代新对话打开。

设置开启时，要启动普通会话，请传入一个提示词：`claude "fix the login test"`。要关闭该设置，请在普通会话中或从 agent view 附加进入的会话中运行 `/config defaultToAgentsView=false`。

## 用 agent view 监控会话

运行 `claude agents` 打开 agent view。它会接管整个终端，按状态分组列出所有会话，已固定的会话和需要你的会话排在最上面。每行显示会话名称、当前活动以及它的存在时长；时长从会话创建时算起，已完成会话的时长冻结在该次运行的耗时上。

名称会着色为该会话中通过 [`/color`](https://code.claude.com/docs/en/commands) 设置的颜色，包括你用 `←` 或 `/background` [将会话转入后台](#from-inside-a-session)的时候。

默认情况下，列表显示你启动过的所有后台会话，覆盖你的所有项目。在一个仓库中工作的会话和在另一个 worktree 中工作的会话都会出现在这里，无论你是从哪个目录打开 agent view 的。要把列表缩小到一个项目，请传入 `--cwd`：

```bash
claude agents --cwd ~/projects/my-app
```

这只显示在该目录下启动的会话。它仍会列出已[迁入 worktree](#how-file-edits-are-isolated) 到 `~/projects/my-app/.claude/worktrees/` 下的会话。

你在其他终端中打开的交互式会话，在你[将其转入后台](#from-inside-a-session)之前不会出现。一个会话生成的[子智能体](https://code.claude.com/docs/en/sub-agents.md)和[队友（teammates）](https://code.claude.com/docs/en/agent-teams.md)不会作为单独的行列出。

```text
Pinned
  ✽ clawd walk cycle          Drawing the walk-cycle sprite frames          3m

Ready for review
  ∙ jump physics              Opened PR with collision fix                 #2048  2h

Needs input
  ✻ power-up design           double jump or wall climb?                    1m

Working
  ✽ collision detection       Adding swept-AABB checks to CollisionSystem   2m
  ✢ playtest level 3          all checkpoints cleared ×12                in 4m

Completed
  ✻ title screen              menu, options, and credits done               9m
  ∙ sound effects             14 SFX exported to assets/audio               4h
  … 6 more
```

### 读取会话状态

每行开头有一个图标，其颜色和动画显示会话的状态：

| 状态 | 图标显示为 | 含义 |
| :- | :- | :- |
| Working | 动画 | Claude 正在主动运行工具或生成回复 |
| Needs input | 黄色 | Claude 正在等待只有你能提供的东西：问题的回答、权限决定，或另一个只有你能回答的提示，例如[沙箱](https://code.claude.com/docs/en/sandboxing.md)请求允许某个网络主机，或 MCP 服务器的[输入请求](https://code.claude.com/docs/en/mcp.md#respond-to-mcp-elicitation-requests)。需要附加终端的命令（例如 `/install-github-app` 或 `/mcp` 设置列表）也会[让无人附加的会话停在这里](#attach-to-a-session) |
| Idle | 变淡 | 会话无事可做，准备接收你的下一条提示 |
| Completed | 绿色 | 任务成功结束 |
| Failed | 红色 | 任务以错误结束 |
| Stopped | 灰色 | 你用 `Ctrl+X` 或 `claude stop` 停止了会话，[其进程被 Claude Code 之外的操作结束](#the-supervisor-process)，或[它在后台服务关闭期间结束](#sessions-show-as-failed-after-shutdown) |

此外，图标的形状也有自己的含义：

| 形状 | 含义 |
| :- | :- |
| `✻` 或动画 `✽` | 会话进程正在运行，或会话需要你的输入 |
| `∙` | 进程已退出。你仍可以查看该行；当你回复或按 `Enter` 时，Claude 会从保存的对话重新启动它 |
| `✢` | 处于两次迭代之间休眠的 [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) 会话。该行显示其运行次数和倒计时 |

行右缘可能出现的 `#N` 或 `!N` 标签是指向该会话[拉取请求或合并请求（pull request or merge request）](#pull-request-status)的链接，不属于状态图标。

agent view 打开期间，终端标签页标题会显示等待输入的数量：有会话需要输入时显示 `2 awaiting input · claude agents`，没有时显示 `claude agents`。

要从脚本或其他程序读取会话状态，请使用 [`claude agents --json`](#read-session-state-from-a-script)，而不是 `~/.claude/jobs/` 下的文件。

agent view 打开期间，当某个本地后台会话开始需要你输入、完成或失败时，Claude Code 还会通过你配置的[终端通知渠道](https://code.claude.com/docs/en/terminal-config.md#get-a-terminal-bell-or-notification)发送通知。按计划运行的会话，例如 [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) 会话，只在需要你输入时通知。通知使用与 Claude Code 其余部分相同的 [`preferredNotifChannel` 设置](https://code.claude.com/docs/en/settings-reference#preferrednotifchannel)，并以 `agent_needs_input` 或 `agent_completed` 类型触发 [`Notification` 钩子（hook）](https://code.claude.com/docs/en/hooks#notification)。

后台会话不需要打开任何终端就能继续工作。由单独的 [supervisor 进程（supervisor process）](#the-supervisor-process)运行它们，因此你可以关闭 agent view、关闭 shell，或启动新的交互式会话，你派发的工作仍会继续。

会话状态在自动更新和 supervisor 重启期间持久保存到磁盘。机器休眠时会话也会被保留。唤醒后其进程恢复，supervisor 会重新连接它们，而不是把这段时间间隔当作空闲。关机仍会停止正在运行的会话；如何恢复见[关机后会话显示为失败或已停止](#sessions-show-as-failed-after-shutdown)。

机器休眠时正在生成回复的会话，回来时可能无响应。当你打开一个已停止响应的会话时，supervisor 会重启其进程，会话会从中断处继续之前的回复。

### 行摘要

每行中的单行摘要由 [Haiku 级模型（Haiku-class model）](https://code.claude.com/docs/en/model-config.md)生成，这样无需打开对话记录，该行就能告诉你会话正在做什么、需要什么或产出了什么。会话正在活跃工作时，行文本最多每 15 秒根据会话自身最近的输出更新一次，且不发送模型请求；每轮（turn）结束时模型会写一份新的摘要。

正在工作的行显示会话自称正在做的事，被阻塞的行显示它正在问的问题。在一次较长的轮次中，模型还会每隔几分钟重写摘要，避免繁忙的行一直显示过时内容。摘要文本填满该行剩余的宽度；打开 [peek 面板](#peek-and-reply)可以读到被终端边缘裁掉的句子。

当列表[按目录分组](#organize-the-list)时，摘要以该会话状态的有色单词开头，例如 `Needs input · double jump or wall climb?`。在默认的状态分组中，组标题已经写明了状态，因此该行只显示摘要。

#### 行摘要的成本

轮次结束时的摘要和每次轮次中途的重写，都是通过你常规的提供商（provider）发出的一次简短请求，按与会话本身相同的[数据使用条款](https://code.claude.com/docs/en/data-usage.md)计费和处理。在第三方提供商或网关上，摘要使用你在 [`ANTHROPIC_DEFAULT_HAIKU_MODEL`](https://code.claude.com/docs/en/model-config#environment-variables) 中设置的模型。未设置时，它们使用你的提供商用于后台任务的模型：见 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#4-pin-model-versions)、[Google Cloud 的 Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md#5-pin-model-versions)、[Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md#4-pin-model-versions)，或你的[网关](https://code.claude.com/docs/en/llm-gateway-protocol.md#requests-and-defaults-by-connection-method)。

### 拉取请求状态

当会话[打开拉取请求](#how-file-edits-are-isolated)时，Claude Code 会在行的右缘加一个标签，链接到该拉取请求：

* 对于拉取请求，Claude Code 把标签写成 `#1234`；对于 GitLab 合并请求，写成 `!1234`。
* 即使 Claude Code 检测不到超链接支持（例如在 SSH 或 tmux 下），也会输出该链接。设置 [`FORCE_HYPERLINK=0`](https://code.claude.com/docs/en/env-vars) 可让标签渲染为纯文本。
* 你给会话发送后续消息后，在行恢复实时进度的同时，Claude Code 会保留该标签。

在已有拉取请求上工作的会话也会以同样方式链接到它。Claude Code 根据 Claude 运行的命令不同而以不同方式找到拉取请求：

* 当 Claude 用 `gh` 编辑、评论、关闭拉取请求或将其标记为就绪时，Claude Code 会链接该命令自身输出中提到的拉取请求。捕获的输出中没有提到任何拉取请求的 `gh` 命令不会建立链接；`gh pr merge` 是常见情况，因为它只把结果打印到交互式终端。
* 当 Claude 用 `gh pr checkout` 检出拉取请求或推送到某个分支时，Claude Code 会用 `gh pr view` 查找该分支，并链接其打开的拉取请求。
* Claude 推送时拉取请求不必已经存在：Claude Code 会在同一目录中随后最多五条 `git`、`gh`、`glab` 或 `curl` 命令执行后重试分支查找，因此推送之后创建的拉取请求（包括 Claude 通过 GitHub REST API 创建的）会在某次重试找到时建立链接。

当一个会话链接到多个拉取请求时，标签改为显示数量，例如 `3 PRs`，颜色取最需要关注的打开拉取请求的状态。打开 [peek 面板](#peek-and-reply)可以查看全部。

拉取请求编号按其状态着色：

| 颜色 | 拉取请求状态 |
| :- | :- |
| 黄色 | 等待检查或审查，或检查失败 |
| 绿色 | 检查通过且没有阻塞性的审查 |
| 紫色 | 已合并 |
| 灰色 | 草稿或已关闭 |

对于以拉取请求结束的任务，查看这个标签即可知道结果：当编号变绿时审查并合并该拉取请求。

### 查看与回复

在选中的行上按 `Space` 打开 peek 面板。它打开时显示被该行在终端边缘截断的句子，具体是哪一句取决于会话的状态：

* 正在等待你的会话：它正在问的确切问题，显示在回复输入框上方
* 已完成的会话：它的结果
* 正在工作的会话：完整的状态句子

接下来会列出链接到该会话的所有拉取请求。对于正在等待你或运行在安全模式下的会话，在其下方还会多出一行：

* 诸如 `waiting 3m` 的一行：会话已经等了你多久。行右缘的时长是另一个数字：它从会话启动时开始算
* `safe mode · customizations are off`：此会话在[你的自定义配置关闭](https://code.claude.com/docs/en/debug-your-config.md#test-against-a-clean-configuration)的情况下运行，因为你是从 shell 用 `claude --bg --safe-mode` 启动它的。你可以保持原样。若要在恢复自定义配置的情况下继续对话，请在 shell 中运行 [`claude stop <id>`](#manage-sessions-from-the-shell)，然后运行 [`claude --resume`](https://code.claude.com/docs/en/sessions#resume-a-session)，两者都在你的 shell 中执行

大多数时候 peek 面板已经够用，不需要打开完整对话记录。

在 peek 面板中输入回复并按 `Enter` 即可发送给该会话。在回复前加 `!` 可改为发送 Bash 命令。回复会发生什么取决于会话以及你发送的内容：

* 正在工作的会话：`/model`、`/effort`、`/rename` 和 `/usage` 会立即运行。其他回复会加入该会话的[消息队列](https://code.claude.com/docs/en/interactive-mode.md#queue-messages-while-claude-works)而不是打断回复，并在[排队输入生效的时机](https://code.claude.com/docs/en/interactive-mode.md#when-claude-code-sends-what-you-queued)生效。其他[命令](https://code.claude.com/docs/en/commands.md)会等到本轮结束，即使是你在会话自己的提示符下一输入就立即运行的那些
* 回复恰好是 `/stop`：立即停止该会话，而不是把它投递给会话，无论会话正在工作还是在等你
* [shell 作业（shell job）](#run-a-shell-command)：回复（包括 `/stop`）会作为键入输入送到该命令的终端

当会话正在等你时，从 peek 面板如何回答取决于它在等什么：

* 带预定义选项的问题：面板按编号列出选项。回复输入框为空时，按某个选项的编号将其填入，再按 `Enter` 发送；也可以改为输入你自己的回答
* 没有预定义选项的问题：输入你的回答。当空输入框显示建议回复时，按 `Tab` 将其填入，编辑后再发送
* 权限提示或其他对话框，例如[沙箱](https://code.claude.com/docs/en/sandboxing.md)提示或 MCP 服务器的[输入请求](https://code.claude.com/docs/en/mcp.md#respond-to-mcp-elicitation-requests)：回复并不能回答它。要在回复输入框为空时用 `→` 附加，才能回答该对话框

当 [`PermissionRequest`](https://code.claude.com/docs/en/hooks#permissionrequest) 或 [`PreToolUse`](https://code.claude.com/docs/en/hooks#pretooluse) 钩子返回的输出，对于会话正在请求的调用而言无法被 Claude Code 校验时，该行会在待处理请求的文本之前显示钩子事件和 `hook output invalid:` 及校验错误。如果钩子以其他方式失败，该行会说钩子失败。会话仍会等待同一个请求。

当某条回复无法投递时，错误消息会说明它是否已被保存。以 `!` 或 `/` 开头的回复永远不会被保存。Claude Code 会在你下次重启会话时把已保存的回复作为会话的下一条提示发送；其他回复需要重新发送。

如果开启了[语音听写（voice dictation）](https://code.claude.com/docs/en/voice-dictation.md)并处于[按住说话模式（hold mode）](https://code.claude.com/docs/en/voice-dictation.md#hold-to-record)，在回复输入框获得焦点时按住你的按住说话键，即可听写回复而不是键入。agent view 底部的派发输入框同样适用。

使用 `↑` 和 `↓` 可以在不关闭面板的情况下查看相邻会话，或用 `→` 附加。

### 附加到会话

在选中的行上按 `Enter` 或 `→` 即可附加。agent view 会被完整的交互式会话取代。附加时，Claude 会发布一段简短回顾，说明你离开期间发生了什么。

附加期间，[命令](https://code.claude.com/docs/en/commands.md)、键盘快捷键和各项功能都可以使用，但有下面的例外。后台会话中不会启动 [`/ship` 或 `/steward` 监视（watch）](https://code.claude.com/docs/en/ship-command-troubleshooting#a-session-setting-blocks-a-watch)。在 Linux 上，后台会话中无法使用 [`/desktop` 命令](https://code.claude.com/docs/en/desktop#coming-from-the-cli)。

> [!NOTE]
>
> 如果你向后台会话发送 [`/mcp`](https://code.claude.com/docs/en/mcp) 或 `/install-github-app`，而其行显示诸如 `open this session to manage MCP servers` 的文字，请在该行上按 `Enter` 附加。然后在会话的提示符下再次输入该命令。若不想附加就管理服务器，请从 [peek 面板](#peek-and-reply)发送 `/mcp reconnect <server>`、`/mcp enable <server>` 或 `/mcp disable <server>`。

已附加的会话始终以[全屏模式（fullscreen mode）](https://code.claude.com/docs/en/fullscreen.md)渲染，无论你的 `tui` 设置如何，因为后台会话没有可追加的终端回滚缓冲区。使用 `PgUp`、`PgDn` 或鼠标滚轮滚动，按 `Ctrl+O` 进入对话记录模式（transcript mode）。终端的原生滚动和 tmux 复制模式只显示当前视口，与运行任何全屏应用时相同。

在空提示符上按 `←`，或运行 `/exit`，即可脱离并返回 agent view，无论你是从 agent view 打开的会话，还是从 shell 用 `claude attach <id>` 打开的。

当 [`/btw` 叠加层（overlay）](https://code.claude.com/docs/en/interactive-mode#side-questions-with-%2Fbtw)打开时，`←` 也能脱离。需要 Claude Code v2.1.257 或更高版本。仍在回答的附带问题（side question）会在你离开期间继续运行。下次你附加时，叠加层会随之重新打开，或显示其答案。

`Ctrl+Z` 也能脱离，但会改为回到你开始的地方：如果你是从 agent view 附加的，就回到 agent view；如果你运行的是 `claude attach`，就回到 shell。当对话框拥有焦点且不响应 `←` 时，使用 `Ctrl+Z`。

附加期间 `Ctrl+C` 保留其标准的中断行为：它取消正在运行的回复或 `!` shell 命令，而不是脱离。在空提示符上按两次 `Ctrl+C` 会脱离。

脱离从不会停止后台会话：`←`、`Ctrl+Z`、`/exit`，以及连按两次 `Ctrl+C` 或两次 `Ctrl+D` 都会让它继续运行。如果你在 `/loop` 等待下一次迭代时脱离，循环会继续运行，该次迭代会按计划自动开始，无需你参与。若要在脱离前停止循环，见[停止循环](https://code.claude.com/docs/en/scheduled-tasks.md#stop-a-loop)。要从会话内部结束会话，运行 `/stop`。

#### 不离开终端切换会话

要在不离开终端的情况下切换会话，请在你于该终端启动的会话中，在空提示符上按 `←`。该会话移入后台，agent view 打开并选中它所在的行。

然后你可以打开另一个会话、返回或退出：

* 选择一行并按 `Enter` 打开该会话。
* 按 `Esc` 撤销切换并返回原对话。如果你看到 `Still starting`，稍等片刻后再按一次 `Esc`。
* 连按两次 `Ctrl+C` 退出到你的 shell。

如果你按 `←` 时有工具正在运行，Claude Code 最多等待大约十秒让它完成，然后移动会话，Claude 会在那里继续回复。再按一次 `←` 可立即移动会话。当前台[子智能体](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)正在运行或权限提示需要你回答时，Claude Code 会等得更久。

如果你看到 `Backgrounding cancelled`，按消息所说的去做，然后再次按 `←`。

会话移动时有些工作会停止：

* **Claude 在前台运行的 shell 命令**：它会停止，Claude 可能会在后台会话中重新运行它。若要让它继续运行，在 Claude Code 仍在等待时按 `Ctrl+B`，把它[转为后台命令](https://code.claude.com/docs/en/interactive-mode.md#background-bash-commands)。
* **前台子智能体**：如果在它们运行时再次按 `←`，它们会从头重新开始。
* **会话移动时你输入的提示词或 `!` shell 命令，或仍在等待[钩子](https://code.claude.com/docs/en/hooks.md)的提示词**：它会停止或不会被发送。要重新发送，打开该会话并在其提示符下按 `↑` 找回文本。

你可以在 `/config` 中用 [`leftArrowOpensAgents`](https://code.claude.com/docs/en/settings-reference#leftarrowopensagents) 设置关闭这个快捷键。

### 整理列表

agent view 对会话分组，让需要输入的会话排在最上面，`Ready for review` 和 `Needs input` 位于 `Working` 和 `Completed` 之上。这些组名与上面的[状态](#read-session-state)并非一一对应：当会话有一个需要审查或检查未通过的打开的拉取请求时，它会移入 `Ready for review`；而 `Completed` 把已完成、失败和已停止的会话归在一起。

按 `Ctrl+S` 可改为按目录分组。你的选择会跨运行保留。

在组内：

* 按 `Ctrl+T` 将会话固定到顶部，并在空闲时[保持其进程运行](#the-supervisor-process)
* 按 `Shift+↑` 或 `Shift+↓` 重新排列会话顺序
* 按 `Ctrl+R` 重命名会话
* 在组标题上按 `Enter` 折叠该组，但当[过滤器](#filter-sessions)处于激活状态时例外，此时每个组都保持展开
* 按 `Ctrl+X` 停止会话，并在两秒内再次按 `Ctrl+X` 将其从列表中删除，或按 `Esc` 关闭确认而不删除。即使停止尝试失败（例如因为[后台服务没有响应](#agent-view-says-the-background-service-did-not-respond)），第二次按下也会删除会话。这种情况下确认还会再保持激活两秒，而删除会自行结束该会话的进程

在组标题上按 `Ctrl+X`，确认后会删除该组中的每个会话，但 Claude Code [拒绝删除](#delete-a-session-after-claude-code-refuses)的除外。各会话的 worktree 会发生什么见[删除会话会移除什么](#what-deleting-a-session-removes)。对话记录保留在你的本地机器上，可通过 `claude --resume` 访问。

屏幕放不下的已完成会话会折叠成 `… N more` 一行。`Completed` 组填充活跃组之后剩下的垂直空间。在较矮的终端中，标题栏会压缩成单行摘要，以便正在工作或需要输入的会话保持可见。

#### 找回过去的会话

要找回一个会话，在[派发输入框](#dispatch-an-agent-from-agent-view)中输入 `/resume`。会打开一个选择器，列出你打开 agent view 所在仓库的过往会话，最新的在前，包括你从列表中删除的会话。已经有行的会话不会列出。按 `Enter` 将选中的会话恢复为后台会话，于是它作为一行重新加入列表。

在以下情况下 `/resume` 会失败并提示 `isn't available in agent view`：

* `/resume` 指定了一个 id 或搜索词
* 视图用 `--cwd` 限定了范围
* 视图是用 [`--safe-mode`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动的
* 视图是用 `--permission-mode` 或 `--settings` 这类标志打开的

如果你在 `/resume` 后面输入了任何内容，请去掉它重新输入。如果你用了上述某个标志，请在 shell 中不带该标志运行 `claude agents`，然后单独输入 `/resume`。

### 过滤会话

用以下过滤器之一作为派发输入的开头，即可在输入时缩小列表：

| 过滤器 | 显示内容 |
| :- | :- |
| `a:<name>` | 运行指定名称智能体的会话 |
| `s:<state>` | 处于给定状态的会话（例如 `s:working`），或属于给定组标题下的会话（例如 `Ready for review` 对应 `s:ready`）。`s:blocked` 列出所有正在等待你的会话 |
| `n:<text>` | 名称或第一条提示包含该文本的会话，例如 `n:login`。需要 Claude Code v2.1.287 或更高版本 |
| `o:<text>` | 结果包含该文本的会话，例如 `o:merged`。单独的 `o:` 列出每个已报告结果的会话 |
| 拉取或合并请求编号，例如 `#1234`，或其 URL | 正在处理该拉取或合并请求的会话 |
| 任何其他 URL | 第一条提示包含该 URL 的会话 |

要组合过滤器，以 `a:`、`s:`、`n:` 或 `o:` 开头并继续添加，用空格分隔。列表显示匹配全部条件的会话。例如 `s:blocked a:reviewer` 列出正在等待你的 `reviewer` 会话。

当过滤器激活时，你折叠的组会展开以显示匹配项，并选中其中一个匹配项，因此按 `Enter` 会打开它。清空输入即可移除过滤器，那些组会重新折叠。

### 键盘快捷键

在 agent view 中按 `?` 可就地查看快捷键。下表对它们做了汇总。

| 快捷键 | 操作 |
| :- | :- |
| `↑` / `↓` | 在行之间移动 |
| `PgUp` / `PgDn` | 一次向上或向下移动一屏的行 |
| `Home` / `End` | 跳到第一行或最后一行 |
| `Enter` | 附加到选中的会话；如果输入框中的文字不是[过滤器](#filter-sessions)，则提交它 |
| `Space` | 打开或关闭选中会话的 peek 面板 |
| `Shift+Enter` | 在派发输入框中插入换行，[与主提示框相同](https://code.claude.com/docs/en/terminal-config.md#enter-multiline-prompts) |
| `Ctrl+Enter` | 在 `?` 叠加层列出 `ctrl+enter to start and open` 的终端中，立即派发并附加 |
| `→` | 附加到选中的会话 |
| `Alt+1`..`Alt+9` | 附加到当前获焦会话所在目录中的第 1–9 个会话 |
| `Tab` | 输入为空时浏览所有子智能体。否则应用高亮的建议 |
| `Ctrl+S` | 在按状态和按目录分组之间切换 |
| `Ctrl+T` | 固定或取消固定选中的会话 |
| `Ctrl+F` | 按名称查找会话，使用 [`n:` 过滤器](#filter-sessions) |
| `Alt+↑` / `Alt+↓` | 跳到上一个或下一个组标题 |
| `Ctrl+R` | 重命名选中的会话 |
| `Ctrl+G` | 在你的 `$VISUAL` 或 `$EDITOR` 中打开派发提示词 |
| `Ctrl+J` | 在派发输入框中插入换行 |
| `Ctrl+X` | 停止会话；两秒内再按一次则删除 |
| `Shift+↑` / `Shift+↓` | 重新排列选中会话的顺序 |
| `Esc` | 关闭 peek 面板、清空输入或退出。在 Claude Code v2.1.323 或更高版本中，清空提示词需要按两次。如果你是通过按 `←` 将会话转入后台而打开 agent view 的，最后按的 `Esc` 会返回那个对话而不是退出。开启 [vim 编辑器模式（vim editor mode）](https://code.claude.com/docs/en/interactive-mode.md#vim-editor-mode)时，在输入框中按 `Esc` 会从 INSERT 模式切换到 NORMAL 模式并保留你的文本，与主提示框一致 |
| `Ctrl+Y` | 在派发输入框中恢复你上次清空、或因 `Ctrl+K`、`Ctrl+U`、`Ctrl+W` 而移除的文本。agent view 退出时，该文本会丢失 |
| `Ctrl+C` | 清空输入；按两次则退出。当屏幕上有文本被选中时，按该键会改为清除选区，清除前会先复制选区，除非[选中时已经复制](https://code.claude.com/docs/en/settings-reference.md#copyonselect) |
| `Ctrl+D` | 删除光标后的字符。在 Claude Code v2.1.311 或更高版本中，在空的派发输入框上按两次则退出 |
| `?` | 显示快捷键 |

在 [`Agents` 上下文](https://code.claude.com/docs/en/keybindings#agents-actions)中有对应操作的快捷键遵循你的 [`keybindings.json`](https://code.claude.com/docs/en/keybindings)。`Ctrl+G` 也是如此，它通过 `Chat` 上下文的 `chat:externalEditor` 绑定。

## 派发新智能体

你可以从 agent view 派发新的后台会话，把已有的交互式会话发送或复制到后台，或直接从 shell 启动一个。

### 从 agent view 派发智能体

在 agent view 底部的输入框中输入提示词并按 `Enter`，即可启动一个新的后台会话。会话会根据提示词自动命名；之后可以用 `Ctrl+R` 重命名。

自动名称是由 [Haiku 级模型](https://code.claude.com/docs/en/model-config.md)写出的短标签。如果你之后[重命名会话](https://code.claude.com/docs/en/sessions.md#name-your-sessions)，新名称会显示在它的行上。

在提示词中粘贴图片，即可随任务附带截图或示意图。

粘贴的文本超过 800 个字符或超过三行时，会折叠为 `[Pasted text #N]` 占位符，使输入保持在一行内；派发时会发送完整文本。若要在派发前查看或编辑折叠的文本，再次粘贴同一文本，占位符就会重新展开到输入框中。

在提示词前加前缀或提及某些部分，可以控制会话如何启动：

| 输入 | 效果 |
| :- | :- |
| `<agent-name> <prompt>` | 如果第一个词匹配某个自定义[子智能体](https://code.claude.com/docs/en/sub-agents.md)名称，则该子智能体作为会话的主智能体运行 |
| `@<agent-name>` | 在提示词任意位置提及自定义子智能体，使其作为主智能体运行 |
| `@<repo>` | 提及一个仓库，让会话在那里运行。哪些仓库会列出见[派发到特定目录](#dispatch-to-a-specific-directory) |
| `/<command>` | 提示可作为提示词派发的[技能（skill）](https://code.claude.com/docs/en/skills.md)和[命令](https://code.claude.com/docs/en/commands.md) |
| `! <command>` | 把 shell 命令作为后台作业运行，而不是启动 Claude 会话。该作业显示为一行，你可以附加、观察和脱离 |
| `#<number>` 或拉取或合并请求 URL | 如果已有会话正在处理该拉取或合并请求，Claude Code 会选择它的行而不是派发新会话 |

有一小部分命令直接在 agent view 自身中运行，而不是被派发：

* `/exit` 和 `/quit` 关闭 agent view
* `/logout` 将你登出
* `/model`、`/effort` 和 `/fast` 设置[你接下来派发的会话的初始值](#set-the-model-effort-and-fast-mode)。`/effort` 和 `/fast` 需要 Claude Code v2.1.299 或更高版本。
* `/login` 打开登录对话框，让你无需附加到会话即可重新登录
* 单独的 `/resume` 或其别名 `/continue` 会打开仓库过往会话的选择器，用来[找回一个会话](#bring-back-a-past-session)作为后台会话

技能、你自己的命令，以及 `/init` 这类会展开提示词的内置命令，都会作为第一条提示发送给新的后台会话。提示 `isn't available in agent view` 意味着你输入的内置命令没有运行。要运行它，[附加到会话](#attach-to-a-session)并在那里输入。你输入的所有内容会留在输入框中该提示旁边，方便你编辑。

把重复性任务打包成[技能](https://code.claude.com/docs/en/skills.md)后，你可以反复从 agent view 启动同一工作流，而不用重新输入提示词。

当同一个 `@name` 同时匹配某个子智能体和某个同级仓库时，子智能体优先。直接以第一个词匹配的规则同样适用，因此恰好以你某个子智能体名称开头的提示词会派发该子智能体，而不是把这个词当作普通文本。想明确指定时请使用 `@` 形式，或者用不同的词开头以避免匹配。

#### 派发到特定目录

新会话在你打开 agent view 的目录中运行。要指向其他目录，可使用以下任一方式：

* 在该目录中打开 `claude agents`。
* 在父目录中打开 `claude agents`，并在提示词中用 `@<repo>` 提及子仓库。输入 `@` 会列出这些目标：

  * 启动目录下一层的 Git 仓库
  * 你启动 agent view 的仓库中已注册、位于其目录树内的 [git worktree](https://code.claude.com/docs/en/worktrees.md)，例如 Claude 在 `.claude/worktrees/` 下创建的那些，标签显示其检出的分支
  * 列表中已有会话的任何目录

  名称中包含空格的目录不会列出。
* 从 shell 中 `cd` 到该目录并运行 `claude --bg "<prompt>"`。

当 agent view 按目录分组时，派发会把提示词发送到选中行所在的目录，因此你可以选中一个组并直接派发到其中，无需重新输入路径。

### 将会话发送或复制到后台

有两个命令把你当前所在会话的工作移到后台：`/background` 把当前对话发送到后台并释放你的终端，`/fork` 发送一份副本，而你留在原处继续工作。

#### 将会话发送到后台

运行 `/background` 或其别名 `/bg`，将当前对话移入后台会话。传入一个提示词（例如 `/bg run the test suite and fix any failures`）可以先给出一条额外的指令。如果你运行 `/bg` 时 Claude 正在回复，回复会在后台会话中继续。

> [!NOTE]
>
> 当 [`/ship` 或 `/steward` 监视](https://code.claude.com/docs/en/ship-command)开启时，`/bg` 会让会话留在前台并打印原因。见[监视期间的消息](https://code.claude.com/docs/en/ship-command-troubleshooting.md#messages-during-a-watch)。

如果你在退出会话时某些类型的后台工作正在运行（例如子智能体或工作流（workflow）），会出现 `Background work is running` 对话框警告这些工作会停止。选择 `Move to background and exit` 会以与 `/background` 相同的方式将会话转入后台并返回 shell。当 agent view 被[关闭](#turn-off-agent-view)时，不显示该选项。

如果列表上另一个后台会话已经使用了该对话的名称，Claude Code 会给新行的名称编号，例如 `my-session (2)`，并保持现有行的名称不变。要重命名新行，在 agent view 中选中它并按 `Ctrl+R`。

#### 用 /fork 复制会话

运行 `/fork` 将当前对话复制到一个新的后台会话，同时原会话继续运行。副本从那一刻之前对话中的全部内容开始；副本在哪里运行见下面的列表项。它还会继承模型、权限模式、努力程度（effort level），以及你在会话期间添加的任何目录或「不再询问」权限授权。副本作为独立的一行出现在 agent view 中。

分叉（fork）之后，两个对话相互独立：副本所做的任何事情都不会自行进入原对话，不过在启用了[跨会话消息传递（cross-session messaging）](https://code.claude.com/docs/en/cross-session-messaging.md)的会话中，任一方的 Claude 都可以显式地给对方发消息。

当 [agent view 被关闭](#turn-off-agent-view)时，`/fork` 会启动一个[分叉子智能体（forked subagent）](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)而不是复制会话。

##### 给副本提示词并打开其会话

传入提示词（例如 `/fork open a draft pull request with the work so far`），副本会立即开始处理它。不带提示词时，副本会等待第一条指令：在 `claude agents` 中选中它的行并按 `Space` 发送指令，或运行 `claude attach <id>`。等待期间，选中的行会显示 `space to send it a prompt`。

`/fork` 的确认信息是一行，显示副本的状态（例如 `session running`）、它在 agent view 中那一行的名称，以及用于 `claude attach` 的会话 ID。点击该名称可切换到副本：当前会话转入后台（与按 `←` 相同），agent view 打开副本的会话。

##### 副本在哪里运行

除了副本[就地编辑](#how-file-edits-are-isolated)的情况，Claude Code 会指示它在修改代码前创建自己的工作树（worktree）。在 git 仓库之外，只有从钩子创建的 worktree 中移出的副本才会收到该指示；没有 [`WorktreeCreate` 钩子](https://code.claude.com/docs/en/hooks#worktreecreate)时，副本就地编辑。无论隔离设置如何，从你的 worktree 移出的副本还会被告知永远不要编辑、在该 worktree 中运行命令或进入该 worktree。

副本在哪里启动取决于当前会话在哪里运行：

* 与任何被派发的会话一样，副本在编辑文件前[移入自己的工作树](#how-file-edits-are-isolated)。这种情况下确认信息不会提到副本在哪里运行。
* 当你的会话在启动后迁入了它关联的 [worktree](https://code.claude.com/docs/en/worktrees.md)时，副本会回到该会话移动之前所在的地方启动，并且除非它[就地编辑](#how-file-edits-are-isolated)，否则会在那里自己的工作树中进行代码修改。当你的 worktree 检出了某个分支时，该指示还会告诉任务基于你工作的副本把新分支建立在你的分支上，因为你的分支仍检出在你的 worktree 中。确认信息以 `runs in the origin tree` 结尾。
* 当你在一个拥有主工作树的仓库的关联 worktree 中启动会话时，副本会在该主工作树中启动，遵循同样的「拥有自己的工作树」规则，但没有分支指示。确认信息在这里也以 `runs in the origin tree` 结尾。
* 在裸仓库（bare repository）布局的 worktree 中启动的会话没有可返回的主工作树，因此副本留在原地，确认信息以 `edits this checkout` 结尾。当会话不在关联 worktree 中且[工作树隔离被关闭](#how-file-edits-are-isolated)时，也会出现同样的说明，因为此时副本会编辑你打开的文件。

##### 无法分叉的会话

用副本不会继承的启动标志启动的会话（例如替换了系统提示词或带有 `--tools` 允许列表）无法分叉；Claude Code 会直接说明，而不会制作不完整的副本。从 agent view 派发的会话可以正常分叉：副本以与其来源会话相同的[智能体定义](https://code.claude.com/docs/en/sub-agents.md)和追加指令启动。

#### 转入后台时什么会保留

将会话转入后台时，每种进行中的后台工作要么随之保留到后台会话，要么只在 Claude 于那里重新启动它时继续，要么停止：

* **随之保留**：正在运行的后台 shell 命令、已转入后台的子智能体，以及你用 [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) 创建的定时任务，会在后台会话中继续运行。子智能体会和它启动的所有内容一起移动，因此只有当那些工作全部也能移动时才会保留。
* **只在 Claude 重新启动时继续**：正在运行的[动态工作流（dynamic workflow）](https://code.claude.com/docs/en/workflows.md)。当你查看后台会话时如果该工作流没有继续，请[让 Claude 重新启动它](#dynamic-workflows-when-you-background)。
* **停止**：无法移到后台会话的工作，例如正在运行的[监视器（monitor）](https://code.claude.com/docs/en/tools-reference.md#monitor-tool)。有这类工作正在运行时，Claude Code 会显示 `Background this session?` 对话框，让你在它停止这些工作前确认。拥有监视器的后台子智能体会随监视器一起停止。

进入后台后，会话可以启动新的子智能体、监视器和后台命令，这些在之后的脱离和重新附加之间会继续运行。

原始启动时的配置标志会继续生效于后台会话，因此其 MCP 服务器、设置和后备模型（fallback model）保持有效：

* `--mcp-config` 和 `--strict-mcp-config`
* `--settings`
* `--setting-sources`
* `--add-dir`
* `--plugin-dir`
* `--fallback-model`
* `--allow-dangerously-skip-permissions`

你在会话期间用 [`/add-dir`](https://code.claude.com/docs/en/permissions#additional-directories-grant-file-access-not-configuration) 添加的目录也会保留。保留 `--allow-dangerously-skip-permissions` 让 `bypassPermissions` 在后台会话中仍可选择，但不会赋予任何新权限：使用该模式仍然需要你已经[接受了绕过权限免责声明](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)。

##### 转入后台时的动态工作流

如果你在将会话转入后台之后，某个[动态工作流](https://code.claude.com/docs/en/workflows.md)没有继续，请让 Claude [重新启动该工作流](https://code.claude.com/docs/en/workflows.md#resume-after-you-leave-the-session)。只有 Claude 在后台会话中重新启动它时运行才会继续，而且 Claude Code 可能先要求你批准这次重启。会话的对话中会显示一条通知，说明该工作流 `could not be resumed`。

当 Claude 重新启动工作流时，在你会话转入后台时仍在运行的任何子智能体都会重新开始并再次消耗 token。如果你在它们仍在运行时按 `←` 或运行 `/background`，`Background this session?` 对话框会说明有多少个。要先把它们跑完，选择 `Stay`。

### 从 shell 派发智能体

传入 `--bg` 或其长形式 `--background`，启动一个直接进入后台的会话：

```bash
claude --bg "investigate the flaky SettingsChangeDetector test"
```

提示词是位置参数，而不是 `-p` 的值。Claude Code 会在创建任何会话之前拒绝 `--bg` 与 `-p` 或 `--print` 的组合，因为 `--print` 从不启动 `claude agents` 附加的那种交互式会话。

如果你在尚未[信任](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)的目录中的终端里运行 `claude --bg`，会先出现工作区信任对话框，接受后会话才会启动。如果拒绝，Claude Code 直接退出，不启动会话。在无法显示对话框的地方（例如脚本中），命令改为以 [`Workspace not trusted`](https://code.claude.com/docs/en/errors#workspace-not-trusted-when-dispatching-a-background-session) 错误退出。

若要把你定义的特定[子智能体](https://code.claude.com/docs/en/sub-agents.md)（例如 `code-reviewer`）作为会话的主智能体运行，请将 `--bg` 与 `--agent` 结合使用：

```bash
claude --agent code-reviewer --bg "address review comments on PR 1234"
```

如果该名称不匹配你的任何子智能体，启动会失败：Claude Code 会打印 `no agent named` 警告，并且仍报告该会话已转入后台，但会话会立即以 `--agent '<name>' not found` 错误退出。

当后台会话之后恢复或重启时，Claude Code 会恢复该智能体及其工具限制；其系统提示词见[恢复的对话中的系统提示词标志](https://code.claude.com/docs/en/cli-reference.md#system-prompt-flags-in-resumed-conversations)。只要你已经[信任了该工作区](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)，它会先在会话自己的目录中查找该智能体，因此从另一个目录恢复会话时，项目范围的智能体仍会加载。如果该智能体已不存在，会话使用默认工具继续，其对话记录打开时会显示一条[指明该智能体的警告](https://code.claude.com/docs/en/errors.md#session-agent-no-longer-available)。

要在后台继续一个已有对话，请用 `--resume` 传入它的完整会话 ID：

```bash
claude --resume 1f0e2c9a-6d0b-4c11-9f39-2a77c1d4e8b5 --bg "pick up where you left off and finish the migration"
```

在 Claude Code v2.1.257 或更高版本中，Claude Code 会在相同 ID 下继续该会话，或者在新 ID 下启动一个副本，并打印一行 `note:` 解释为什么不能原地继续。会话原地继续时，`claude agents` 只为它显示一行。

当把 `--bg` 与 `--continue`、单独的 `--resume`，或带名称或文件路径的 `--resume` 组合使用时，Claude Code 总是启动这样的副本。要主动启动副本且不出现该说明，请添加 `--fork-session`。

传入 `--name` 可在 agent view 中设置会话的显示名称，而不是使用自动生成的名称：

```bash
claude --bg --name "flaky-test-fix" "investigate the flaky SettingsChangeDetector test"
```

转入后台后，Claude 会打印该会话的短 ID 以及管理它的命令。托管后台会话的服务尚未运行时，`--bg` 可能先在此输出上方打印 `Starting background service…`。传入 `--name` 时，名称显示在短 ID 之后：

```text
backgrounded · 7c5dcf5d · flaky-test-fix
  claude agents             list sessions
  claude attach 7c5dcf5d    open in this terminal
  claude logs 7c5dcf5d      show recent output
  claude stop 7c5dcf5d      stop this session
```

#### 包含 `--bg` 的提示词

提到 `--bg` 或 `--background` 的提示词会按原样投递，你发给后台会话的 `--bg` 回复也是如此。例如，下面的命令启动一个后台会话，第二个 `--bg` 是它的提示词的一部分：

```bash
claude --bg "find out why --bg sessions are slow to start on this machine"
```

Claude Code 只在标志可以出现的位置把整个参数读作该标志：在任何单独的 `--` 分隔符之前，且不在另一个标志等待其值的位置。请把标志放在最前面，如 `claude --bg "<prompt>"`。

当位置有歧义时（例如在一串组合的短标志之后），Claude Code 不启动任何东西。它改为以 [`Couldn't tell whether --bg is a flag or text here`](https://code.claude.com/docs/en/errors#couldnt-tell-whether-bg-is-a-flag-or-text) 退出。

#### 运行 shell 命令

要把 shell 命令作为后台作业运行而不是 Claude 会话，请传入 `--exec`。下面的例子把 `pytest -x` 作为后台作业运行：

```bash
claude --bg --exec 'pytest -x'
```

在 agent view 中，把 `!` 作为派发输入框的第一个字符即可派发同类作业：`!` 显示为前缀，其后的一切都是命令，按 `Enter` 启动作业。

该命令作为由 PTY 支撑的作业运行，并作为一行出现在 agent view 中，状态为其最新的一行输出。shell 作业代替 Claude 运行该命令，因此不会调用任何模型，输出也不会发送给任何会话。

要查看输出，可以附加到该行，按 `Space` 不附加地查看，或从 shell 运行 `claude logs <id>`。捕获的输出保留在内存中，不写入磁盘。该行及其输出在命令退出约五分钟后会自动清理，因此如果你需要结果，请在此之前读取。

### 文件编辑如何隔离

当你从 agent view 派发后台会话或用 `claude --bg` 启动一个会话时，会话在你的工作目录中启动。在编辑文件之前，Claude 会将会话移入 `.claude/worktrees/` 下一个隔离的 [git worktree](https://code.claude.com/docs/en/worktrees.md)，这样并行会话可以读取同一份检出，但各自写入自己的 worktree。会话进入其 worktree 后，Claude Code 会为该会话及其生成的任何子智能体[强制执行 worktree 隔离](https://code.claude.com/docs/en/worktrees.md#how-claude-code-enforces-isolation)。

在以下情况下 Claude 会跳过 worktree：

* 你用 `←` 或 `/background` 把已经打开的会话[移入后台](#from-inside-a-session)。该会话会继续在它原本工作的地方编辑文件
* 会话本身已经位于一个关联的 git worktree 中
* Claude 正在编辑的文件位于一个关联的 git worktree 中，例如会话或其子智能体用 `git worktree add` 创建的那个
* 工作目录不是 git 仓库，且没有配置 [`WorktreeCreate` 钩子](https://code.claude.com/docs/en/hooks#worktreecreate)
* 写入发生在工作目录之外

要为 git worktree 不实用的仓库关闭 worktree 隔离，请把 [`worktree.bgIsolation`](https://code.claude.com/docs/en/settings-reference#worktree-bgisolation) 设为 `"none"`。此后后台会话会直接编辑你的工作副本，不再先移入 worktree。把该设置加到项目的 `.claude/settings.json` 中：

```json
{
  "worktree": {
    "bgIsolation": "none"
  }
}
```

在 git 仓库之外，会话直接写入工作目录，彼此之间不隔离，因此请避免派发会编辑同一文件的并行会话。如果你使用其他版本控制系统，请配置 [`WorktreeCreate` 钩子](https://code.claude.com/docs/en/worktrees#non-git-version-control)，Claude 就会以与 git 相同的方式隔离编辑。

当该钩子在一个非 git 仓库的目录中失败时，Claude 会跳过该目录的隔离，直接原地编辑工作目录。在 git 仓库内，被 Claude 在编辑前移入 worktree 的会话在那次移动发生之前，不能在共享检出上使用 `Edit`、`Write` 或 `NotebookEdit` 工具。

要找到某个会话的 worktree 路径，请附加并检查其工作目录。

后台会话生成的[子智能体](https://code.claude.com/docs/en/sub-agents.md)会继承该会话的工作目录。一旦会话进入 worktree，子智能体的文件编辑就会落在该 worktree 中，而不是你的工作副本中。若要改为让子智能体拥有自己独立的 worktree，请在其 frontmatter 中设置 [`isolation: worktree`](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields)，或在生成它时传入 `isolation: "worktree"`。

当后台会话在 Claude 进入的 worktree 中做出了代码修改时，Claude Code 会指示 Claude 在完成前保存工作，使你在删除该会话及其 worktree 时工作仍能保留：

* **提交并推送**：Claude 不经询问即提交，并在仓库有远程时推送该分支。
* **草稿拉取请求**：任务需要时 Claude 会打开一个，并且 [`#N` 标签](#pull-request-status)会出现在该行上。
* **绝不**：推送到 `main` 或 `master`、强制推送，以及合并。
* **你的 git 指示优先**：如果任务、`CLAUDE.md` 或[记忆（memory）](https://code.claude.com/docs/en/memory.md)说明提交或推送由你负责，Claude 会把 git 交给你处理。

对于编辑并非由它自己隔离的检出的会话，在提交或切换分支前仍会询问。这适用于隔离设为 `"none"`、worktree 移动失败，或会话启动于一个已存在的 worktree 中的情况。

无论任务如何，Claude 都会以一份报告结束工作，说明它做了什么以及工作在哪里：一个路径、一个分支、一个拉取请求，或答案本身。

#### 删除会话会移除什么

在 [agent view](#organize-the-list)中连按两次 `Ctrl+X`，或用 [`claude rm`](#manage-sessions-from-the-shell) 删除会话。会话从列表中消失，除非 Claude Code [拒绝删除它](#delete-a-session-after-claude-code-refuses)。其对话记录留在你的机器上，可通过 `claude --resume` 访问。

Claude 为该会话创建的 worktree 会怎样：

* agent view 会移除它，包括未提交的更改，因此请先提交你想保留的内容。
* 当它有未提交的更改时，`claude rm` 会保留它以及会话行。

Claude Code 拒绝删除会话的一个原因是[其 worktree 中有未推送的提交](https://code.claude.com/docs/en/errors.md#worktree-has-commits-that-are-not-pushed-anywhere)。要保留那些提交，请在删除会话前推送它们。

无论你使用 agent view 还是 `claude rm`，有些 worktree 会留在磁盘上：

* 如果你自己创建了 worktree 并从其内部启动会话，该 worktree 会留在磁盘上，由你保留或移除。
* 如果 Claude 在你仓库内创建的 worktree 目录不再有它的 `.git` 文件，该目录会留在磁盘上由你移除。worktree 的分支仍留在仓库中，因此该分支上的提交会保留。
* 如果你看到 `worktree kept because session <id> also uses it`，说明另一个会话共享了该 worktree。你删除的会话会离开列表，而 worktree 连同其未提交的更改留在磁盘上。要移除该 worktree，请等另一个会话结束，提交并推送你想保留的内容，然后也删除那个会话。

##### Claude Code 拒绝后删除会话

当 Claude Code 因为会话的 worktree 而拒绝删除时，请按它显示的消息操作。如果消息提到未推送的提交，见 [Worktree 有未推送到任何地方的提交](https://code.claude.com/docs/en/errors.md#worktree-has-commits-that-are-not-pushed-anywhere)。

##### 解决 `Worktree not removed` 消息

`Worktree not removed` 消息表示 Claude Code 或你的 [`WorktreeRemove` 钩子](https://code.claude.com/docs/en/hooks#worktreeremove)没有完成移除该会话的 worktree。推送所有提交并复制出你想保留的文件，然后按消息操作。

##### 解决 `files that weren't checked against a repository` 消息

来自 `claude rm` 的这条消息表示 worktree 目录中仍有文件，而该目录不在任何 git 仓库内，或由 [`WorktreeCreate` 钩子](https://code.claude.com/docs/en/hooks#worktreecreate)管理。复制出你想保留的文件。

下表说明在有和没有 worktree 钩子时如何清空该目录：

| 你的情况 | 该怎么做 |
| :- | :- |
| 没有 `WorktreeCreate` 钩子管理该目录 | 要丢弃这些文件，在 agent view 中该会话的行上连按两次 `Ctrl+X`。或者你自己移除该目录，然后再次运行 `claude rm <id>` |
| 有 `WorktreeCreate` 钩子管理该目录，且你有 [`WorktreeRemove` 钩子](https://code.claude.com/docs/en/hooks#worktreeremove) | 要用你的钩子尝试移除该目录，在 agent view 中该会话的行上连按两次 `Ctrl+X`。或者你自己移除该目录，然后再次运行 `claude rm <id>` |
| 有 `WorktreeCreate` 钩子管理该目录，且你没有 `WorktreeRemove` 钩子 | 你自己移除该目录，然后再次运行 `claude rm <id>` |

### 设置模型、努力程度和快速模式

在 agent view 中，在[派发输入框](#dispatch-an-agent-from-agent-view)中输入 `/model`、`/effort` 或 `/fast` 并按 `Enter`，之后你派发的会话就会以你设置的值启动。你的选择只留在该 agent view 窗口中，不保存到设置文件。`/effort` 和 `/fast` 需要 Claude Code v2.1.299 或更高版本，后面不带任何内容输入的 `/model` 同样如此。

在命令后面给出值，或单独输入命令以从列表中选择：

* **模型**：`/model <name>`，例如 `/model opus`
* **[努力程度](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)**：`/effort` 搭配 `low`、`medium`、`high`、`xhigh` 或 `max`，例如 `/effort high`。要让会话在 [ultracode](https://code.claude.com/docs/en/workflows.md#let-claude-decide-with-ultracode) 下启动，请改为从 shell 用 [`claude agents --effort ultracode`](#dispatch-defaults) 打开 agent view；派发输入框不接受 `/effort ultracode`
* **快速模式（fast mode）**：`/fast on` 或 `/fast off`。先用 `/model` 选择[支持快速模式的模型](https://code.claude.com/docs/en/fast-mode.md)之一。你派发的会话只有在快速模式[对你可用](https://code.claude.com/docs/en/fast-mode.md#requirements)时才会以快速模式启动。要检查新会话是否获得快速模式，请读派发输入框下方的提示，而不是 agent view 的顶部标题栏。

要撤销某个选择，把值设为 `default`，例如 `/effort default`。

下面的例子先派发一个使用 Opus 的会话，再派发一个使用 Sonnet 的会话：

```text
/model opus
refactor auth
/model sonnet
run the test suite
```

每个后台会话可以使用不同的模型。要为单个会话覆盖模型：

* 从 shell 中，在 `claude --bg` 时传入 `--model`。
* 附加到正在运行的会话并运行 `/model` 进行切换。从选择器中选取或输入 `/model <name>` 会保存为新会话的默认值，除非你在选择器中按 `s` 进行仅限该会话的切换。仅限该会话的切换在会话被重新生成（respawn）后仍会保留。
* 派发一个在 frontmatter 中设置了 `model` 的[子智能体](https://code.claude.com/docs/en/sub-agents.md)，方法是以其名称开头提示词或提及 `@name`。当派发输入框中的 `/model` 选择生效时，子智能体的 `model` 不会被使用，因此请在那里输入 `/model default`。如果你是用 [`claude agents --model`](#dispatch-defaults) 启动的，子智能体的 `model` 同样不会被使用，所以请在 shell 中不带 `--model` 运行 `claude agents`。

### 权限模式、模型和努力程度

后台会话从你派发它的位置和方式取得其设置、提供商、权限模式、模型和努力程度。下面的小节介绍各个来源，以及 supervisor 重启会话时会保留什么。

#### 设置与提供商

后台会话从它运行的目录读取其[设置](https://code.claude.com/docs/en/settings.md)，就像你带着它继承的[配置标志](#what-carries-over-when-you-background)在该目录中启动 `claude` 一样。这包括项目设置中的 [`env` 值](https://code.claude.com/docs/en/settings-reference#env)，因此在那里设置的 `ANTHROPIC_MODEL` 或提供商变量会应用于该目录中的所有后台会话。

后台会话还使用你派发它所用 shell 的 `PATH` 运行，因此它运行的命令能找到与你的终端相同的工具。它还会保留该 shell 的云提供商选择（例如 `CLAUDE_CODE_USE_BEDROCK` 或 `CLAUDE_CODE_USE_VERTEX`），以及它的 `ANTHROPIC_DEFAULT_*_MODEL` 别名和你在那里导出的任何 [`CLAUDE_CODE_EXTRA_BODY`](https://code.claude.com/docs/en/env-vars) 覆盖。

#### LLM 网关

如果你通过 [LLM 网关（LLM gateway）](https://code.claude.com/docs/en/llm-gateway)路由 Claude Code，请把网关变量放在设置文件的 `env` 块中，而不是在 shell 中导出，这样后台会话会连同其他设置一起读取它们。[在设置文件中设置](https://code.claude.com/docs/en/llm-gateway-connect.md#set-in-a-settings-file)展示了该块以及凭据应使用的设置文件。

如果你改为只在 shell 中导出网关的 `ANTHROPIC_BASE_URL`，那么它连同你一起导出的 `ANTHROPIC_CUSTOM_HEADERS` 和凭据能到达后台会话的条件是：[supervisor](#the-supervisor-process) 本身是从导出了相同网关的 shell 启动的，并且仅限以下情况：

* 你用 `←` 或 `/background` 将自己的会话转入后台
* 你把会话派发到你当前所在的目录
* 你通过附加或回复来唤醒你当前所在目录中已停止的会话
* 你用 [`claude respawn`](#manage-sessions-from-the-shell) 重启你当前所在目录中的会话

Claude Code 会转发位于云提供商前面的网关。如果你派发所用的 shell 选择了该提供商并导出了其网关端点及认证绕过标志，Claude Code 会在适用于 `ANTHROPIC_BASE_URL` 的相同条件下，把端点与标志这一对转发给会话，连同 `ANTHROPIC_CUSTOM_HEADERS`。例如，导出 `CLAUDE_CODE_USE_VERTEX=1` 以及 `ANTHROPIC_VERTEX_BASE_URL` 和 `CLAUDE_CODE_SKIP_VERTEX_AUTH=1`，Claude Code 就会转发该端点与标志。

Claude Code 仅把转发的网关应用于该会话正在运行的进程，绝不写入磁盘。

#### 权限模式

* **用 `/bg` 或 `←` 转入后台**：Claude Code 保留会话当时所在的[权限模式](https://code.claude.com/docs/en/permissions.md)，因此你切换到 `acceptEdits` 或 `auto` 的会话在脱离后仍保持该模式
* **从在 shell 中启动的 `claude agents` 派发，或用 `claude --bg` 启动**：新会话以在该目录中新开一个 `claude` 会话的方式启动，除非你是从用[派发默认值](#dispatch-defaults)打开的 agent view 派发的。[会话以哪种权限模式启动](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in)列出了顺序

对于你从用 `←` 打开的 agent view 派发的会话，Claude Code 取以下第一项适用的权限模式：

1. 目标目录的 [`permissions.defaultMode`](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode)。`auto` 和 `bypassPermissions` [只从托管设置、`--settings` 文件或 `~/.claude/settings.json` 生效](https://code.claude.com/docs/en/settings-reference#permissions-defaultmode)。如果项目 `.claude/settings.json` 或 `.claude/settings.local.json` 中的 `defaultMode` 选择了比来源会话更具宽松性的模式，Claude Code 会拒绝它。

   例如，如果你从一个计划模式（plan mode）会话派发到一个 `.claude/settings.json` 把 `defaultMode` 设为 `acceptEdits` 的目录，新会话会以计划模式启动。如果你把该 `defaultMode` 移到 `~/.claude/settings.json`，新会话就会以 `acceptEdits` 模式启动。

2. 你来源会话的权限模式。

   如果该会话处于 `bypassPermissions` 模式，新会话可能改为以 Manual 模式启动，并显示通知 `Bypass permissions was requested at launch and ignored`。这发生在你对绕过权限免责声明的接受只存在于 `.claude/settings.local.json` 或 `--settings` 文件中时。继续使用 Manual 模式，或者[把该接受记录加到 `~/.claude/settings.json`](https://code.claude.com/docs/en/permission-modes#bypass-permissions-ignored-in-a-background-session)。

宽松程度依次为 plan，然后是 Manual 和 `dontAsk`，然后是 `acceptEdits` 和 auto（彼此都算比对方更宽松），最后是 `bypassPermissions`。

#### 派发默认值

要为你从 agent view 派发的每个会话设置默认值，请在打开它时传入 `--permission-mode`、`--model`、`--effort` 或 `--agent` 中的任意一个：

```bash
claude agents --permission-mode plan --model opus --effort high
```

这里的 `--effort` 接受与[顶级 `--effort` 标志](https://code.claude.com/docs/en/cli-reference#cli-flags)相同的值，包括 `ultracode`。

`--agent` 设置当派发提示词没有指定子智能体（既没有 `@name` 也没有作为第一个词）时使用的[子智能体](https://code.claude.com/docs/en/sub-agents.md)。若设置了 [`agent` 设置](https://code.claude.com/docs/en/settings-reference#agent)，默认使用它，否则使用内置的兜底 `claude` 智能体。在派发输入框中指定子智能体会覆盖这两者。

`claude agents` 还接受 `--dangerously-skip-permissions` 作为 `--permission-mode bypassPermissions` 的简写，以及 `--allow-dangerously-skip-permissions`，使 `bypassPermissions` 在每个被派发会话的 `Shift+Tab` 循环中可用，而不以该模式启动。两者都与[顶级 CLI 标志](https://code.claude.com/docs/en/cli-reference.md)一致。

传入 `--restricted` 会让从该视图派发的每个会话以[受限模式（restricted mode）](https://code.claude.com/docs/en/cli-reference.md#cli-flags)启动，如同每个会话都用顶级 `--restricted` 标志启动一样。需要 Claude Code v2.1.248 或更高版本。

以 `bypassPermissions` 模式启动的后台会话需要你已经[接受了绕过权限免责声明](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)，因为该模式让你未在旁观看的会话无需批准即可行动。当你之前尚未接受时，向 `claude agents` 传入 `--dangerously-skip-permissions` 或 `--permission-mode bypassPermissions` 会显示同一份免责声明，接受后会将 `bypassPermissions` 应用于你从该视图启动的会话。传入 `--allow-dangerously-skip-permissions` 也会显示同一份免责声明，接受后会使 `bypassPermissions` 在这些会话的 `Shift+Tab` 循环中可用，而不以该模式启动它们。

#### 重启后保留什么

你为后台会话选择的权限模式、模型和努力程度，以及它继承的[配置标志](#what-carries-over-when-you-background)，在 supervisor 之后[停止并重启](#the-supervisor-process)其进程时都会保留。你在会话中途用 `/model` 或 `/effort` 更改的模型或努力程度也会保留。

如果会话的努力程度来自你的设置而不是 `--effort` 或 `/effort`，Claude Code 每次为该会话启动进程时都会重新读取你的设置。你在 `settings.json` 中修改保存的努力程度后，该更改会到达你用 `←` 或 `/bg` 转入后台的会话及其之后的每次重启。保存的努力程度对应 [`effortLevel`](https://code.claude.com/docs/en/settings-reference#effortlevel) 键或 [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) 条目。

Claude Code 在重启后也会保留你通过 [`/rename`](https://code.claude.com/docs/en/commands) 或 `Ctrl+R` 设置的名称，因此你仍可运行 [`claude --resume <name>`](https://code.claude.com/docs/en/sessions#name-your-sessions) 来找到该会话。

你在附加期间用 [`Ctrl+S`](https://code.claude.com/docs/en/interactive-mode#general-controls) 暂存的提示词也会随会话保留。在会话进程被停止或重启后重新打开该会话，按 `Ctrl+S` 即可恢复暂存的文本。暂存中粘贴的内容不会在重启后保留。

### 设置、插件和 MCP 服务器

agent view 接受与 `claude` 相同的配置标志，用于加载设置、插件、MCP 服务器和额外目录。agent view 把 `--settings`、`--setting-sources` 和 `--plugin-dir` 应用于自身，并把所有配置标志传递给从它派发的会话，因此你以这种方式加载的插件或 MCP 服务器在这些会话中可用。

| 标志 | 效果 |
| :- | :- |
| [`--settings <file-or-json>`](https://code.claude.com/docs/en/settings) | 覆盖 agent view 和被派发会话的设置 |
| [`--setting-sources <sources>`](https://code.claude.com/docs/en/cli-reference#cli-flags) | 在 agent view 和被派发会话中只加载指定的设置来源 |
| [`--add-dir <path>`](https://code.claude.com/docs/en/permissions#additional-directories-grant-file-access-not-configuration) | 授予对额外目录的文件访问权限 |
| [`--plugin-dir <path>`](https://code.claude.com/docs/en/plugins/create#load-a-directory-or-archive-for-one-session) | 从本地目录加载插件 |
| [`--mcp-config <file-or-json>`](https://code.claude.com/docs/en/mcp) | 从配置文件或 JSON 字符串加载 MCP 服务器 |
| `--strict-mcp-config` | 跳过在 `.mcp.json` 等位置配置的 MCP 服务器，只加载你用 `--mcp-config` 传入的那些。在托管 MCP 文件下该标志的作用见 [使用 managed-mcp.json 的独占控制](https://code.claude.com/docs/en/managed-mcp.md#exclusive-control-with-managed-mcp-json) |

每个值重复一次 `--add-dir`、`--plugin-dir` 或 `--mcp-config`。`claude agents` 不支持空格分隔的形式，例如 `--add-dir a b c`。

`--settings`、`--setting-sources` 和 `--plugin-dir` 可以放在 `agents` 之前或之后。`--add-dir` 和 `--mcp-config` 要放在 `agents` 之后：如果你把其中任一个放在 `agents` 之前，[`claude agents --json`](#manage-sessions-from-the-shell) 会以 `unknown option` 错误失败。

下面的例子用一个设置覆盖和一个额外目录打开 agent view：

```bash
claude agents --settings ./ci-settings.json --add-dir ../shared-lib
```

`--settings` 接受文件路径或内联 JSON 字符串。文件路径必须指向一个存在的文件；如果不是，Claude Code 会以 `Settings file not found` 错误退出。

## 从 shell 管理会话

每个后台会话都有一个可在 shell 中使用的短 ID。用 `claude --bg` 启动会话时会打印该 ID，每个会话的 ID 就是它在 `~/.claude/jobs/` 下的目录名。这些命令适合编写脚本，或在你不想打开 agent view 时使用。

| 命令 | 用途 |
| :- | :- |
| `claude agents` | 打开 agent view |
| `claude agents --cwd <path>` | 打开 agent view，范围限定为在 `<path>` 下启动的会话 |
| `claude agents --json` | 将会话打印为 JSON 数组并退出。见[以 JSON 列出会话](#list-sessions-as-json) |
| `claude attach <id\|name>` | 在本终端中附加到某个会话 |
| `claude logs <id\|name>` | 打印会话的最近输出 |
| `claude stop <id>` | 停止会话。也接受 `claude kill` |
| `claude respawn <id>` | 重启一个会话（运行中或已停止），例如为了使用更新后的 Claude Code 可执行文件。有保存对话的会话会恢复它 |
| `claude respawn --all` | 重启所有正在运行的会话，例如一次性把所有会话迁移到更新后的 Claude Code 可执行文件上 |
| `claude rm <id>` | 从列表中移除会话，并在安全可删时移除 Claude 为它创建的 worktree。如果 Claude Code 因为 worktree 拒绝删除会话，见 [Claude Code 拒绝后删除会话](#delete-a-session-after-claude-code-refuses)。对话记录留在你的本地机器上，仍可通过 `claude --resume` 访问 |
| `claude rm <id> --discard-unpushed <commit>@<worktree-id>` | 在 Claude Code 因未推送的提交而拒绝后，再次尝试删除会话并丢弃其 worktree。从提供该命令的 `claude rm` 消息中复制命令；见 [Worktree 有未推送到任何地方的提交](https://code.claude.com/docs/en/errors.md#worktree-has-commits-that-are-not-pushed-anywhere)。需要 v2.1.260 或更高版本 |
| `claude rm <id> --force-remove-worktree <worktree-id>` | 在 Claude Code 因无法移除 worktree 而拒绝后，再次尝试删除会话并无论如何移除其 worktree 目录。从提供该命令的 `claude rm` 消息中复制命令；见[解决 `Worktree not removed` 消息](#resolve-a-worktree-not-removed-message)。需要 v2.1.268 或更高版本 |
| `claude daemon status` | 打印 [supervisor](#the-supervisor-process) 的状态、版本、套接字目录和 worker 数量 |
| `claude daemon logs` | 跟随 supervisor 的日志文件 [`~/.claude/daemon.log`](#where-state-is-stored)，新行到达时立即打印，直到你按 `Ctrl+C` |
| `claude daemon stop --any` | 停止 supervisor 进程及其托管的后台会话。传入 `--keep-workers` 可让后台会话继续运行，供[下一个 supervisor](#the-supervisor-process) 重新连接。下一次 `claude agents` 或 `claude --bg` 会启动一个新的 supervisor |

`claude attach` 和 `claude logs` 可以用会话名称的一部分代替 ID，例如 `claude logs "auth refactor"`。`claude attach` 只在会话进程正在运行时才能按名称打开会话，因此要重启已停止的会话请传入 ID。传入名称需要 Claude Code v2.1.290 或更高版本。

### 以 JSON 列出会话

`claude agents --json` 将活动会话打印为 JSON 数组并退出：包括每个存活的会话，以及仍在工作或阻塞的后台会话（即使其进程已退出）。添加 `--all` 可同时包含已完成的后台会话，添加 `--cwd <path>` 可将列表限制为在该目录下启动的会话。

每个条目描述一个会话：

| 字段 | 何时出现 | 说明 |
| :- | :- | :- |
| `cwd`, `kind`, `startedAt` | 始终 | 工作目录，`interactive` 或 `background`，以及 Unix 毫秒格式的开始时间 |
| `id` | 后台会话 | 短 ID，可用于 `claude attach`、`claude logs` 和 `claude stop` |
| `state` | 后台会话 | `working`、`blocked`、`done`、`failed` 或 `stopped` 之一。各值的含义见[从脚本读取会话状态](#read-session-state-from-a-script) |
| `pid`, `status` | 进程存活时 | 进程 ID，以及 `busy`、`waiting` 或 `idle` 之一 |
| `waitingFor` | 当 `status` 为 `waiting` 时 | 会话被什么阻塞：批准对应 `permission prompt`；Claude 的问题或 MCP 服务器的输入请求对应 `input needed`；还有 `sandbox request`、`worker request` 或 `dialog open` |
| `sessionId`, `name` | 已设置时 | `sessionId` 是完整会话 UUID，可用于 [`claude --resume`](https://code.claude.com/docs/en/sessions)。交互式会话的 `name` 是它的[默认显示名称](https://code.claude.com/docs/en/sessions.md#name-your-sessions)，直到你给会话命名或在其内接受计划 |

### 从脚本读取会话状态

`claude agents --json` 是从 Claude Code 之外读取会话状态的受支持方式，例如从状态栏、调度器，或另一个监督后台工作的 Claude 会话中读取。轮询 `claude agents --json --all`，它会持续列出进程已退出的会话，然后读取每个条目的 `state`、`status` 和 `waitingFor`。

| `state` | 含义 |
| :- | :- |
| `working` | 一轮正在运行，或会话处于它自行驱动的工作步骤之间，例如 [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) 的一次迭代，或在等待 CI。`status` 告诉你它的进程现在是否 `busy` |
| `blocked` | 会话正在等你：它提出的问题、权限或沙箱决定、只有你能清除的错误（例如登录过期），或者如果你启动时没给提示，它的第一条提示。当等待是存活进程中打开的提示时，`waitingFor` 会指出它 |
| `done` | 最后一轮完成了你要求的事，会话已准备好接收你的下一条提示，无论其进程是否仍然存活 |
| `failed`、`stopped` | 任务以错误结束，或会话被停止 |

完成了一轮、正在等待你下一条指令的会话状态是 `done`，而不是 `blocked`。`blocked` 始终表示会话需要你先提供某样东西才能继续。

`~/.claude/jobs/<id>/` 下的文件不是稳定接口。会话或其他程序写入 `state`、`detail`、`tempo` 或 `needs` 的值会在下一次更新时被替换。

如果你想让会话用自己的话报告进度，让它写自己的文件（例如放在 `$CLAUDE_JOB_DIR/tmp` 下），而不是编辑 `state.json`。

## 后台会话如何托管

Claude Code 把 agent view 中列出的每个会话都视为后台会话，无论你是否当前附加到它。相比之下，直接运行 `claude` 启动的会话与那个终端绑定，终端关闭时就会结束，除非你[把它发送到后台](#from-inside-a-session)。

要检查你处于哪种会话中，运行 [`/status`](https://code.claude.com/docs/en/commands)。在后台会话中，`Session kind` 行显示 `background job · attached` 或 `background job · unattended`，取决于是否有终端附加；在其他任何会话中显示 `interactive`。

### supervisor 进程

supervisor 是一项后台服务，运行你的后台会话，使你关闭 agent view 或终端后它们仍能继续工作。你第一次将会话转入后台或打开 agent view 时，Claude Code 会启动它。

每个会话都是 supervisor 下独立的 Claude Code 进程，该进程会发生什么取决于会话的状态：

* **正在工作、暂停在权限提示或其他对话框、或已附加**：进程保持运行。正在运行的子智能体、工作流或监视器算作正在工作，挂起的[会话范围定时任务（session-scoped scheduled task）](https://code.claude.com/docs/en/scheduled-tasks.md)（例如 `/loop` 唤醒）也是如此。
* **已完成或正在等待你的下一条消息，且约一小时未附加**：supervisor 停止该进程以释放资源。以向你提问来结束本轮的会话算作在等待你的下一条消息。对话留在磁盘上，下次你附加或回复时，会话会从停止处继续。用 `Ctrl+T` 固定会话可让其进程保持运行。
* **在 supervisor 运行时意外退出**：supervisor 可以重启该进程。结束一个你亲自用 `←` 或 `/background` 转入后台的会话（例如用 `kill`）会把它标记为已停止，而不是重启它。如果会话的行显示 `∙`，选中它并按 `Enter` 重启会话。因关机而结束的会话见[关机后会话显示为失败或已停止](#sessions-show-as-failed-after-shutdown)。
* **自动更新之后**：supervisor 会自行重启到新版本，并在后台把空闲会话迁移过去。正在工作、正在等你或已附加的会话不会被打断。
* **supervisor 本身停止**，例如其进程被 Claude Code 之外的操作结束：在 macOS 和 Linux 上，除非约一分钟内有新的 supervisor 连接，否则你的会话会停止。要启动一个，在你的 shell 中运行 `claude agents`。超过那一分钟后，见 [supervisor 停止后保持会话运行](#keep-sessions-running-after-the-supervisor-stops)。

当会话的进程停止或重启时，Claude 在其中启动的后台 shell 命令和后台子智能体会保留到它的下一个进程。动态工作流[只在 Claude 重新启动它时继续](#dynamic-workflows-when-you-background)。正在运行的监视器以及子智能体启动的 shell 命令会随进程停止。如果你删除该会话，它保留的一切都会停止。要改为让这一切随进程一起停止，请把 [`CLAUDE_CODE_DISABLE_BG_EXIT_HANDOFF`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1`。

supervisor 及其会话使用与你的交互式会话相同的已存储凭据进行身份验证。哪些设置和 shell 变量能到达会话（包括 `PATH`）见[设置与提供商](#settings-and-provider)。网关端点见 [LLM 网关](#llm-gateway)。

#### supervisor 停止后保持会话运行

如果 agent view 退出时打印以下通知，说明没有 [supervisor](#the-supervisor-process) 在运行：

```text
Background sessions still running will stop in about a minute. Run 'claude agents' to keep them.
```

在该分钟内于你的 shell 中运行 `claude agents`，即可启动新的 supervisor 并让你的会话继续运行。

如果先过了这一分钟，会话会停止，但其保存的对话仍留在磁盘上。要从保存的对话重启一个会话，请[附加](#attach-to-a-session)或[回复](#peek-and-reply)它以进行恢复，如[关机后会话显示为失败或已停止](#sessions-show-as-failed-after-shutdown)所述。

### 状态存储在哪里

会话状态存储在你的 Claude Code 配置目录下。如果你设置了 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars)，supervisor 会使用该目录而不是 `~/.claude`，并作为拥有自己会话的独立实例运行。

| 路径 | 内容 |
| :- | :- |
| `~/.claude/daemon.log` | supervisor 日志 |
| `~/.claude/daemon/roster.json` | 正在运行的后台会话列表，用于在重启后重新连接 |
| `~/.claude/jobs/<id>/state.json` | 每个会话的状态，显示在 agent view 中。请通过 [`claude agents --json`](#read-session-state-from-a-script) 读取，而不是解析该文件 |
| `~/.claude/jobs/<id>/tmp/` | 每个会话的暂存目录。Claude 在此处的 `Write` 和 `Edit` 调用不会提示权限。会话被删除时移除 |

每个后台会话都设置了 `CLAUDE_JOB_DIR` 环境变量，指向其 `~/.claude/jobs/<id>` 目录，因此会话运行的 shell 命令可以把临时文件写到 `$CLAUDE_JOB_DIR/tmp`，而不会与并行会话冲突。

若要不直接读取文件而检查这些状态，运行 `claude daemon status`。它会报告 supervisor 是否可达、其进程 ID 和版本、套接字目录，以及有多少后台会话存活。

当正在运行的 supervisor 版本与你调用的 `claude` 不同时，该命令还会发出警告，这发生在一次更新之后 supervisor 尚未重启到新版本时。警告会显示两个版本，并告诉你要运行 `claude daemon stop --any` 以使用新版本。

### 关闭 agent view

要完全关闭后台智能体和 agent view，把 [`disableAgentView` 设置](https://code.claude.com/docs/en/settings.md)设为 `true`，或设置 `CLAUDE_CODE_DISABLE_AGENT_VIEW` 环境变量。管理员可以通过[托管设置](https://code.claude.com/docs/en/managed-settings.md)强制执行。

## 故障排查

### `claude agents` 列出子智能体而不是打开 agent view

如果 `claude agents` 打印一个数量，后跟你配置的子智能体，然后退出，说明你的环境中 agent view 不可用。运行 `claude update` 安装最新版本。

如果更新后 agent view 仍无法打开，检查它是否已被某个设置或环境变量[关闭](#turn-off-agent-view)。

### agent view 打开后没有会话

在你派发第一个会话之前，agent view 会以空的章节标题（每个标题下有一段说明）代替会话列表，并在输入框上方显示一行说明。在底部输入框中输入提示词并按 `Enter` 派发你的第一个会话。

### 转入后台时显示 `Background this session?` 对话框

当你按 `←` 将会话转入后台时，出现 `Background this session?` 对话框意味着该会话有正在进行的后台工作会停止或被中断：

* **无法移动的工作**：会话有无法移到后台会话的工作，例如正在运行的[监视器](https://code.claude.com/docs/en/tools-reference.md#monitor-tool)。对话框会列出 Claude Code 将停止的后台工作，并单独统计会保留的任务数。
* **子智能体仍在运行的工作流**：某个[动态工作流](https://code.claude.com/docs/en/workflows.md)仍有子智能体在运行。如果你仍然转入后台，这些子智能体会停止，对话框会说明有多少个。当 Claude 在后台会话中[重新启动该工作流](#dynamic-workflows-when-you-background)时，它们会从头开始。
* **自动工件（artifact）回复**：Claude 正在[自行回复工件上的评论](https://code.claude.com/docs/en/artifacts.md#let-claude-reply-to-comments-on-its-own)。如果你仍然转入后台，这些回复会停止。

运行 `/tasks` 查看所有正在运行的内容，然后确认仍然转入后台，或选择 `Stay` 先让工作完成。哪些工作会保留、哪些会被 Claude Code 停止，见[转入后台时什么会保留](#what-carries-over-when-you-background)。

### 对话提示某个后台智能体 `was carried into this session and not resumed`

这条通知指明一个未在本会话中运行的后台[子智能体](https://code.claude.com/docs/en/sub-agents.md)。

Claude 会看到该通知并自行回复。如果你读完 Claude 的回复后仍需要那个子智能体的工作，请让 Claude 去做。

### 提示词因过短被拒绝

派发输入框期望的是任务描述，而不是对话式开场白。短于四个字符的提示词会以 `Too short` 提示被拒绝，以免一次误按就启动会话。描述你想让会话做什么，例如 `investigate the flaky checkout test`。

### 关机后会话显示为失败或已停止

关机或重启机器会停止正在运行的后台会话。正在等待你输入的会话在你回来后仍留在 `Needs input` 下。对于其他任何正在运行的会话，agent view 显示什么取决于它上次取得进展是多久之前：

* 48 小时内，会话显示为失败。附加或回复它，它就会从保存的对话重启。要恢复被中断的工作，给它发送一条要求继续的回复。
* 超过 48 小时，例如机器关机数天后，会话显示为已停止，并带 `ended while the background service was off`。

  要恢复该会话保存的对话，在该行上按 `Enter`，当页脚提示 `resume this session` 时再按一次 `Enter`。你也可以回复该会话，或运行 `claude attach <id>`。

当[对话记录清理（transcript cleanup）](https://code.claude.com/docs/en/settings-reference.md#cleanupperioddays)已经移除某个已停止会话保存的对话时，Claude Code 拒绝打开该行：消息会说没有可恢复的内容。`claude rm <id>` 会删除该行（除非 [Claude Code 拒绝](#what-deleting-a-session-removes)），而 `claude respawn <id>` 会重新运行其原始提示词。见[该会话保存的对话已不在磁盘上](https://code.claude.com/docs/en/errors.md#this-sessions-saved-conversation-is-no-longer-on-disk)。

### 打开会话时提示对话已经打开

这些消息意味着本机上另一个 Claude Code 进程打开了该已停止会话保存的对话，因此 agent view 和 `claude attach` 无法打开该会话：

* `Can't open — this session is running in another terminal`：另一个进程打开了该对话，例如一次 `claude -p` 运行，或你恢复它的某个终端。在该终端继续，或退出那个进程/让它结束，然后再次打开会话。
* `This conversation is already open in another running Claude session`：另一个后台会话打开了该对话。使用那个会话，或停止它，然后再次打开本会话。

Claude Code 会保存你在被拒绝的尝试中输入的回复（以 `!` 或 `/` 开头的除外），并在会话下次启动时发送它。

### 打开会话时提示没有保存的对话记录

当你打开一个从另一个对话[转入后台](#from-inside-a-session)、并在运行自己的轮次之前就停止的会话时，Claude Code 会恢复那个对话。如果 Claude Code 找不到该对话，它会拒绝打开会话：

* `claude attach` 打印 `This session has no saved transcript`。
* agent view 在会话列表下方显示 `restart this session fresh` 提示。

在同一行上再次按 `Enter` 以空对话重启该会话，或从 shell 运行 `claude respawn <id>`。

详细信息见[错误参考](https://code.claude.com/docs/en/errors.md#this-session-has-no-saved-transcript)。

### 终端宿主进程已死或会话停止响应

[supervisor](#the-supervisor-process) 在各自的宿主进程中运行每个后台会话的终端。当该进程死亡或停止响应时，Claude Code 会显示原因并提供重启选项；两种情况下对话都会保存，重启后会恢复它。[错误参考](https://code.claude.com/docs/en/errors.md#terminal-host-process-died)引用了完整消息。

Claude Code 从不重启运行[shell 命令](#run-a-shell-command)的行（无论是通过 `Enter` 还是 `claude attach`），因为那会再次运行该命令；该行的消息和 `claude attach` 都会说明该命令不会再次运行。

### 会话在启动前失败并带有 `possibly low memory` 说明

当后台会话的进程在完成启动之前退出且宿主内存不足时，该行的状态会指明退出，并加上 `possibly low memory — free some up and retry`。

> [!NOTE]
>
> 该说明是一个假设，不是已确认的原因。Claude Code 只在进程静默退出（未写入错误且未被信号停止）并且宿主在那一刻报告内存不足时添加它。如果进程退出前确实写入了错误，该行会改为显示那个错误。

释放宿主机上的内存，然后在该行上按 `Enter`；如果[页脚询问](#opening-a-session-says-it-has-no-saved-transcript)，再按一次。[supervisor](#the-supervisor-process) 会为该会话启动新进程。当内存持续不足时，supervisor 也会自行[停止空闲会话](#the-supervisor-process)以释放资源；如果停止其他会话没有释放出任何东西，它还会停止空闲的已固定会话。

### agent view 提示后台服务没有响应

如果附加、查看或 `claude logs` 报告后台服务没有响应，supervisor 进程很可能已经停滞。停止它，让下一次 `claude agents` 启动一个新的。要在重启期间保持后台会话运行，请传入 `--keep-workers`：

```bash
claude daemon stop --any --keep-workers
```

接下来，在你的 shell 中运行 `claude agents` 启动新的 supervisor。在 macOS 和 Linux 上，请在旧 supervisor 结束后约一分钟内执行，否则会话会[在没有 supervisor 的情况下停止](#the-supervisor-process)。如果你看到 `stopped` 但同样的错误再次出现，且你在 macOS 或 Linux 上使用低于 v2.1.300 的 Claude Code，请运行 `claude update`，然后重新运行这两条命令。

如果停止命令改为打印下面四条消息之一，说明旧进程没有被停止。在你的 shell 中按对应行所述操作，然后运行 `claude agents`：

| 消息包含 | 平台 | 操作 |
| :- | :- | :- |
| `could not be verified as the daemon, so it was not signalled` | 全部 | 查明哪个程序拥有该进程 ID。如果是你自己的 supervisor，停止它；其他程序不要动。然后删除 `~/.claude/daemon.lock`。 |
| `is still running after SIGKILL` | macOS、Linux | 等待进程退出。如果它一直不退出，重启计算机。 |
| `was not sent SIGKILL` | macOS、Linux | 再次运行停止命令。如果进程仍在，用 `ps -ww -o args= -p <pid>` 检查它：以 `daemon` 启动的 Claude Code 是 supervisor，因此运行 `kill -9 <pid>`。其他任何东西都不要动；如果之后 `claude agents` 无法启动 supervisor，删除 `~/.claude/daemon.lock`。 |
| `supervisor (pid=<pid>) is still running` | Windows | 用 `taskkill /PID <pid>` 结束该进程 |

### 后台会话显示 `Not logged in`

如果后台会话显示 [`Not logged in`](https://code.claude.com/docs/en/errors#not-logged-in) 而交互式会话正常认证，请确认你运行过 `/login` 或配置了 API 密钥，然后停止 [supervisor](#the-supervisor-process)：

```bash
claude daemon stop --any --keep-workers
```

在停止后[约一分钟内](#the-supervisor-process)，在你的 shell 中运行 `claude agents` 启动新的 supervisor。如果你用诸如 `CLAUDE_CODE_OAUTH_TOKEN` 的环境变量认证，请从设置了该变量的 shell 运行 `claude agents`。然后运行 [`claude respawn <id>`](#manage-sessions-from-the-shell) 重启该会话，并重新发送你的消息。

### 后台会话显示 `No LLM gateway`

如果后台会话显示 [`No LLM gateway`](https://code.claude.com/docs/en/errors#no-llm-gateway-opened-from-another-folder)，说明它没有拿到你的网关 `ANTHROPIC_BASE_URL`，所以其请求失败。Claude Code 没有转发它，是因为你从一个与消息所指文件夹不同的目录派发、唤醒或重启了该会话。

例如，在你用 [`@<repo>`](#dispatch-to-a-specific-directory)派发到某个仓库之后，或从另一个目录运行 `claude attach` 唤醒已停止会话之后，就会看到该消息。要将会你的网关交给该会话，请选择与你的网关设置位置相匹配的修复方式：

* **你在终端中导出了网关**：在已导出网关变量的终端中，`cd` 到消息所指的文件夹，并运行消息中的 [`claude respawn <id>`](#manage-sessions-from-the-shell) 命令。
  * 只有当 [supervisor](#the-supervisor-process) 本身是从导出了相同网关的 shell 启动时，网关才会到达该会话。如果不是，请从你运行 respawn 命令的终端重启 supervisor，如[派发失败并提示 `Could not resolve authentication method`](#dispatch-fails-with-could-not-resolve-authentication-method)所述，然后再次运行该命令。
* **你在一个设置里配置了网关的项目中使用了 agent view**：把 `ANTHROPIC_BASE_URL` 及其凭据放入[设置文件的 `env` 块](https://code.claude.com/docs/en/llm-gateway-connect#set-in-a-settings-file)。使用 `~/.claude/settings.json`，或会话自己项目中的 `.claude/settings.local.json`，两者都会被 respawn 的会话读取。然后在任意目录的 shell 中运行 [`claude respawn <id>`](#manage-sessions-from-the-shell)，让该会话通过网关重启。

### 在 macOS 上后台会话无法读取 Desktop、Documents 或 Downloads

在 macOS 上，后台会话宿主作为独立进程运行，并独立于你的终端请求访问受保护文件夹。如果后台会话在读取 `~/Desktop`、`~/Documents`、`~/Downloads` 或其他受保护位置时报告 `Operation not permitted`，请在 System Settings 的 Privacy & Security > Files and Folders 中授予访问权限，或为该条目启用 Full Disk Access。

在两个列表中，查找名为 Claude Code 的条目，或以 `claude` 二进制的路径或文件名命名的条目。该文件名可能是版本号，例如 `2.1.316`。如果 Claude Code 更新后 `Operation not permitted` 再次出现，请查找新条目，例如以新版本命名的条目。如果存在，请授予访问权限。

### 在 macOS 上后台会话无法访问本地网络主机

在 macOS 15 及更高版本上，一条在你的终端中能工作的命令，在缺少本地网络（Local Network）权限的后台会话中可能失败并报 `connect: no route to host`。如果 macOS 请求允许查找本地网络上的设备，请点击 **Allow**，然后让该会话重新运行命令。

### 附加后会话响应缓慢

当已完成或正在等待你下一条消息的会话约一小时未附加时，supervisor 会停止其进程以释放资源。附加会从它停止处启动一个新进程，并在进程重启期间立即切换到该会话。正在工作、暂停在权限提示或其他对话框、或[已固定](#organize-the-list)的会话不会以这种方式被停止，因此请用 `Ctrl+T` 固定会话以保持其响应性。

在进程启动期间，Claude Code 会显示该会话对话记录的末尾部分，格式与实时会话的渲染方式一致，包括 Markdown、高亮的代码块，以及作为变淡行显示的工具调用；其下方是变淡的提示区域，并带有 `Session is starting` 说明。实时会话一旦就绪就会替换它。

### `.claude/worktrees/` 越来越满

在 agent view 中删除会话会移除 Claude 为它创建的 worktree，但[部分 worktree 目录会留在磁盘上](#what-deleting-a-session-removes)。git 不再识别的目录不会出现在 `git worktree list` 中，所以请自行移除它们。

在项目目录中用 `git worktree list` 列出遗留条目，并用 `git worktree remove <path>` 逐个移除。如果 git 拒绝，见[清理子智能体和后台会话的 worktree](https://code.claude.com/docs/en/worktrees.md#clean-up-subagent-and-background-session-worktrees)。

## 限制

agent view 处于研究预览版，有以下限制：

* **有速率限制**：后台会话消耗你的订阅用量，与交互式会话相同，因此并行运行十个智能体消耗配额的速度大约是运行一个的十倍。
* **会话在本地**：后台会话在你的机器上运行。它们在休眠时保留，但如果机器关机就会停止。
* **在 agent view 中，Claude 创建的 worktree 会随会话一起删除**：删除在某个会话自己的 worktree 中编辑过文件的会话之前，请先提交更改。[部分 worktree 会留在磁盘上](#what-deleting-a-session-removes)。

## 相关资源

关于并行运行 Claude 的其他方式，以及在运行的会话之间传递发现，见：

* [并行运行智能体](https://code.claude.com/docs/en/agents.md)：比较 agent view 与子智能体、智能体团队和 worktree
* [跨会话消息传递](https://code.claude.com/docs/en/cross-session-messaging.md)：让你的会话互相传递发现
* [智能体团队](https://code.claude.com/docs/en/agent-teams.md)：协调多个互相发消息的会话
* [在云端使用 Claude Code](https://code.claude.com/docs/en/claude-code-on-the-web.md)：在托管云环境中运行会话而不是在本地
* [Projects](https://code.claude.com/docs/en/claude-projects.md)：让 Claude 从一段对话中协调云端并行会话，并告诉你哪些需要你

## 版本历史

agent view 在研究预览版期间演进很快。如果你使用的是较旧的 Claude Code 版本，本页中的某些行为可能有所不同；特别是，`claude agents` 会以 `unknown option` 错误拒绝它尚不支持的标志。下表列出每个标志和行为是何时加入的。

| 版本 | 变化 |
| - | - |
| v2.1.337 | 在你清空提示词或浏览提示词历史之后，按一次 `←` 即可打开 agent view。此前版本中，你需要按第二次来确认。 |
| v2.1.331 | [`/ship` 或 `/steward` 监视](https://code.claude.com/docs/en/ship-command-troubleshooting#a-session-setting-blocks-a-watch)不会在后台会话中启动。此前版本中可以在那里启动。 |
| v2.1.331 | 当 `/ship` 或 `/steward` 监视开启时，[`/background`](#send-the-session-to-the-background) 不会把会话移到后台。此前版本中，会话会移走且监视会结束。 |
| v2.1.323 | 在 agent view 的输入框中，[`Ctrl+Y`](#keyboard-shortcuts) 恢复已清空的文本。 |
| v2.1.299 | [派发输入框中的 `/effort` 和 `/fast`](#set-the-model-effort-and-fast-mode) 为接下来派发的会话设置努力程度和快速模式。不带值输入 `/model`、`/effort` 或 `/fast` 会打开选择器。 |
| v2.1.299 | Claude Code 只在任何单独的 `--` 分隔符之前、且在另一个标志的值之外，才把 `--bg` 和 `--background` [读作该标志](#from-your-shell)，并对有歧义的位置直接拒绝而不是猜测。此前版本中，包含 `--bg` 或 `--background` 的提示词或发给后台会话的回复可能被当作该标志，从而可能反复启动新的后台会话而不是投递文本。 |
| v2.1.296 | 在会话[转入后台](#switch-sessions-without-leaving-the-terminal)时你输入的提示词或 `!` shell 命令会被停止或保持未发送，其文本保留在提示词历史中。此前版本中，回复或命令会在你再也看不到的地方继续运行，而且紧接 `←` 之后发送的提示词可能在不可见的情况下运行两次。在 `SessionStart` 钩子仍在运行时输入的提示词会丢失：既不发送，也不进入提示词历史。 |
| v2.1.295 | 在[已附加的后台会话](#attach-to-a-session)的空闲提示符上按 `Ctrl+C` 不会影响[自行控制节奏的 `/loop`](https://code.claude.com/docs/en/scheduled-tasks#let-claude-choose-the-interval) 的待处理唤醒，因此按两次会脱离而循环继续运行。在该提示符上按 `Esc` 会[停止自行控制节奏的循环](https://code.claude.com/docs/en/scheduled-tasks.md#stop-a-loop)并显示 `Pending wakeup cancelled` 通知。此前版本中，第一次 `Ctrl+C` 可能在未说明的情况下结束自行控制节奏的循环，而且 `Esc` 无法停止随会话转入后台的循环。 |
| v2.1.295 | 在 macOS 和 Linux 上，当 `claude agents` 在没有 [supervisor](#keep-sessions-running-after-the-supervisor-stops) 运行时退出，它不会自行启动新的 supervisor。除非你再次运行 `claude agents`，正在运行的会话会在大约一分钟后停止，并且 agent view 退出时可以打印说明这一点的通知。此前版本中，退出的 `claude agents` 会启动新的 supervisor。 |
| v2.1.295 | 在 macOS 上使用原生安装器时，更新后一起重启的后台会话会从同一个 `~/.local/share/claude/ClaudeCode.app` 文件夹运行其宿主进程。此前版本中，这些进程可能改为从二进制文件自己的路径运行。macOS 可能把该路径列为单独的条目，因此[文件夹访问提示](#background-sessions-can’t-read-desktop-documents-or-downloads-on-macos)可能在更新后再次出现。 |
| v2.1.290 | [`claude attach` 和 `claude logs`](#manage-sessions-from-the-shell) 可以用会话名称的一部分代替 ID。 |
| v2.1.290 | 作为 [peek 回复](#peek-and-reply)发送给正在工作会话的 `/model`、`/effort`、`/rename` 和 `/usage` 会立即运行。 |
| v2.1.290 | 无法投递的 [peek 回复](#peek-and-reply)在以下情况下不再保存供下次重启使用：它以 `/` 开头，或在会话进程运行时回答带预定义选项的问题。 |
| v2.1.288 | `Ctrl+F` 按名称查找会话，`Alt+↑` / `Alt+↓` 在组标题之间跳转。这两种快捷键和 `Ctrl+R` 都可以[重新绑定](https://code.claude.com/docs/en/keybindings.md#agents-actions)。 |
| v2.1.287 | [`n:<text>` 过滤器](#filter-sessions)按名称或第一条提示查找会话。当任何过滤器激活时，你折叠的组会展开以显示匹配项，并选中第一个匹配项，因此 `Enter` 会打开它。 |
| v2.1.287 | 作为 [peek 回复](#peek-and-reply)发送的命令会等会话当前轮次结束时运行，包括在会话自己的提示符下一输入就立即运行的那些命令。恰好为 `/stop` 的回复会立即停止会话。 |
| v2.1.281 | [`--setting-sources`](https://code.claude.com/docs/en/cli-reference#cli-flags) 限制会[继续生效](#what-carries-over-when-you-background)于你用 `←` 或 `/bg` 转入后台的会话，以及你从 agent view 派发的会话。此前版本中，派生出的会话会加载每个设置来源。 |
| v2.1.281 | `claude --bg` 以及重启会话的命令会先检查会话目录的工作区信任。在该目录的终端中，如果你尚未接受信任，[会出现信任对话框](#from-your-shell)；在无法显示对话框的地方（例如脚本中），命令会以 [`Workspace not trusted`](https://code.claude.com/docs/en/errors#workspace-not-trusted-when-dispatching-a-background-session) 错误退出。 |
| v2.1.274 | 自动更新后，一个你已离开约一小时的 agent view 可以自行重启到新构建。重启时它会保留你打开它时使用的[派发默认值](#dispatch-defaults)：`--model`、`--effort`、`--permission-mode`、`--allow-dangerously-skip-permissions` 和 `--agent`。此前版本中，重启后的视图只保留 `--cwd` 以及 `--settings`、`--mcp-config` 等配置标志，因此之后派发的会话没有这些默认值。 |
| v2.1.274 | 当[删除被拒绝](#what-deleting-a-session-removes)是因为 git 或你的 `WorktreeRemove` 钩子无法移除 worktree 时，一个已检出的子模块如果经 Claude Code 验证其被跟踪文件没有未提交更改，就不会阻止「再次删除并无论如何移除该目录」的提议。已检出子模块内的未提交工作算作未提交更改，消息会指明该子模块。此前版本中，worktree 中任何子模块检出都会阻止该提议，消息会称 worktree 包含嵌套仓库。 |
| v2.1.268 | 当[删除被拒绝](#what-deleting-a-session-removes)是因为 git 或你的 `WorktreeRemove` 钩子无法移除 worktree 时，消息会指明原因，包括钩子如何结束及其 stderr 的开头。对于位于仓库 `.claude/worktrees/` 下、被跟踪文件没有未提交更改、内部没有嵌套仓库且没有其他会话记录指明它的关联 worktree，再次删除该会话会无论如何移除该目录，可以从 agent view 进行，也可以用 `claude rm <id> --force-remove-worktree <worktree-id>`。此前版本中，该行只显示 `worktree could not be removed (WorktreeRemove hook failed)` 或 git 的错误，钩子的 stderr 只写入调试日志，再次删除也会以同样方式被拒绝。 |
| v2.1.268 | 第一次按 `←` 显示 `Press ← again to open agents`（或在已附加会话中显示 `Press ← again to go back to agents`）之后，[至少一秒后到来的第一次按下](#switch-sessions-without-leaving-the-terminal)就会切换，即使中间的更快按下被忽略。此前版本中，每次被忽略的按下都会重新开始等待，因此以稳定节奏再次按 `←` 不会切换，直到你停顿超过一秒。 |
| v2.1.260 | 当你[将会话转入后台](#from-inside-a-session)时，你的其他会话的[智能体列表](https://code.claude.com/docs/en/cross-session-messaging.md#see-which-sessions-claude-can-reach)只显示该对话一次，作为它的后台会话，它们发给它的消息也不再到达你把它移出的那个终端。此前版本中，那个终端可能以该对话的名称继续列为第二个交互式会话，而且移动前曾给该对话发过消息的会话会继续投递到那个终端。 |
| v2.1.260 | 当[删除因未推送的提交被拒绝](#what-deleting-a-session-removes)时，消息会指明 worktree 的分支以及有多少个提交未推送，再次删除该会话会丢弃 worktree 及其提交。此前版本中，拒绝只提示 `worktree has commits that are not pushed anywhere`，再次删除也会以同样方式被拒绝，删除该会话需要推送提交或手动移除 worktree。 |
| v2.1.257 | 当 `/btw` 叠加层打开时，`←` 可以[从已附加会话脱离](#attach-to-a-session)，即使它正在回答，下次附加时叠加层会重新打开。此前版本中，叠加层打开时 `←` 不会脱离。 |
| v2.1.257 | 当你运行 [`claude --resume <session-id> --bg`](#from-your-shell) 时，Claude Code 会在它自己的 ID 下继续该会话，或在新 ID 下启动一个副本并打印一行 `note:` 解释原因。`--continue`、单独的 `--resume`，以及带名称或路径的 `--resume` 会启动副本并带同样的说明。此前版本中，`--resume` 与 `--bg` 一起使用总是会在新 ID 下启动副本且不做说明。 |
| v2.1.257 | 当你从用 `←` 打开的 agent view 派发会话时，Claude Code 会以目标目录通过 `permissions.defaultMode` 配置的[权限模式](#permission-mode)启动它。当该目录没有设置时，适用你来源会话的权限模式。此前版本中，被派发的会话总是以你来源会话的权限模式启动，覆盖了目录配置。 |
| v2.1.257 | agent view 中的 `Ctrl+S`、`Ctrl+T` 和 `Ctrl+G` 会[遵循你的 `keybindings.json`](#keyboard-shortcuts)：`Ctrl+S` 和 `Ctrl+T` 通过 `Agents` 上下文的 `agents:switchView` 和 `agents:togglePin` 操作，`Ctrl+G` 通过 `Chat` 上下文的 `chat:externalEditor` 绑定。此前版本中，agent view 忽略 `keybindings.json`，这些键是固定的。 |
| v2.1.257 | 启动[后台服务](#the-supervisor-process)能从两种失败原因中恢复。在 macOS 的 npm 安装中，自更新期间启动会[等待安装完成](https://code.claude.com/docs/en/errors.md#eacces-when-starting-a-background-session)，而不是运行 npm 替换二进制文件时放置的占位符。在 Windows 上，如果 `daemon.lock` 是机器上次启动之前写入的陈旧文件，或其记录的进程 ID 现在属于另一个进程，就会被替换。此前版本中，macOS 的启动会在安装窗口期间以 `Error: claude native binary not installed.` 失败，Windows 的锁文件会让每次启动都以 [`exited before it became reachable`](https://code.claude.com/docs/en/errors#background-service-exited-before-it-became-reachable) 失败，直到你删除 `~/.claude/daemon.lock`。 |
| v2.1.257 | 当另一个 Claude Code 进程正在下载 npm 更新时，你打开或派发后台会话，Claude Code 会在安装运行期间[继续等待最多两分钟](https://code.claude.com/docs/en/errors.md#eacces-when-starting-a-background-session)，然后失败并提示 `Claude Code is being updated by npm on this machine`。此前版本中，等待在十秒后停止，因此在下载仍在进行时打开会以 `Couldn't start the background service` 失败。 |
| v2.1.257 | 持有等待你批准的[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md#control-inbound-messages)的后台会话会在其 `Needs input` 行显示 `approve message from`，带上发送者的地址和发送者声称的名称。此前版本中，该行会移到 `Needs input`，但保留之前的文本，因此 `claude agents` 中没有任何内容指明等待的消息或发送者。 |
| v2.1.257 | 在已打开的后台会话中用 `Ctrl+S` 暂存的提示词[会随会话保留](#what-persists-across-restarts)，因此会话进程停止并再次启动后，按 `Ctrl+S` 可以恢复它。此前版本中，暂存只存在于运行中的进程里，当会话空闲到其进程被停止，或会话被停止后又重新打开时会丢失。 |
| v2.1.251 | 在尚未[迁入 worktree](#how-file-edits-are-isolated)的后台会话中，Claude 及其生成的子智能体可以编辑关联 git worktree 内的文件。 |
| v2.1.251 | Claude Code 会在与 `ANTHROPIC_BASE_URL` 相同的条件下，把从你派发所用 shell 导出的云提供商网关（例如 `ANTHROPIC_VERTEX_BASE_URL` 或 `ANTHROPIC_BEDROCK_BASE_URL` 及其认证绕过标志）转发给[会话的 worker](#llm-gateway)。此前版本中，如果你从一个仅通过此类网关认证的 shell 转入后台或派发，会话发出的每个请求都会失败，因为端点和标志从其环境中被丢弃。 |
| v2.1.251 | 当后台会话在另一个 Claude Code 进程正在刷新[插件市场（plugin marketplace）](https://code.claude.com/docs/en/plugins/overview.md)时启动，例如一个同级会话正在运行[市场自动更新](https://code.claude.com/docs/en/plugins/install.md#keep-plugins-updated)，Claude Code 会保持该市场的插件可用。此前版本中，这样的会话可能启动时缺少该市场的任何技能、智能体、钩子和 MCP 服务器，并在整个运行期间保持如此。 |
| v2.1.248 | [派发输入框](#keyboard-shortcuts)中的 `Shift+Enter` 插入换行，与主提示框一致；在 `?` 叠加层列出 `ctrl+enter to start and open` 的终端中，`Ctrl+Enter` 立即派发并附加。此前版本中，`Shift+Enter` 会派发并附加。 |
| v2.1.248 | 当 worktree 的提交已经位于你的 `origin` 远程默认分支的本地副本上，且你的主检出已检出该分支时，[删除会话](#what-deleting-a-session-removes)会成功；此前版本中，删除会以 `has commits that are not pushed anywhere` 被拒绝。 |
| v2.1.248 | 用 `←` 或 `/background` 转入后台的会话在运行期间会持有其 worktree 上的 [`git worktree lock`](https://code.claude.com/docs/en/worktrees#clean-up-subagent-and-background-session-worktrees)；此前版本中，转入后台会释放该锁，清理或 `git worktree remove` 可能在运行中的会话脚下移除 worktree。 |
| v2.1.248 | 一个没有在等待你输入的后台会话，如果在最后一次活动超过 48 小时后被发现已死亡（例如机器关机数天后），会[显示为已停止](#sessions-show-as-failed-after-shutdown)并带有 `ended while the background service was off`，在其上按 `Enter` 会在恢复其保存的对话前先询问。此前版本中，这样的会话会以新的失败状态重新出现并排序到列表顶部，一次 `Enter` 就会把几周前的对话拉到前台。 |
| v2.1.248 | 打开一个已停止的行，而其对话[你在另一个终端中恢复了](#opening-a-session-says-the-conversation-is-already-open)时，会被拒绝并提示 `Can't open — this session is running in another terminal`，该行会显示 `Open in a terminal` 而不是显示在 `Working` 下。此前版本中，打开该行会启动第二个进程写入同一个对话。 |
| v2.1.248 | 一个正在等待权限决定、同时 `PermissionRequest` 或 `PreToolUse` 钩子打印了无效应答的后台会话，会在其行上[指明钩子事件和 schema 错误](#peek-and-reply)。此前版本中，该行只显示待处理的请求。 |
| v2.1.248 | 在 Windows 上，当 `claude agents` 启动于一个被先前程序留在 win32-input-mode 的终端标签页时，它会响应键盘输入。此前版本中，Claude Code 不会解码这样的标签页发送的按键记录。 |
| v2.1.247 | 在 Linux 和 WSL 上，[终端宿主进程已死](#the-terminal-host-died-or-the-session-stopped-responding)的会话会在几秒内失败并给出原因。没有产生输出的打开会在约十秒后结束并提供重启选项，在该行上按 `Enter` 会带着其对话重启会话；`claude attach <id>` 会报告原因并退出。此前版本中，打开这样的会话会无限期显示 `opening… · esc to cancel`，`claude attach <id>` 会一直等待而不报告错误。 |
| v2.1.246 | 在 npm 安装中，当 `npm install -g @anthropic-ai/claude-code` 正在替换二进制文件而[后台服务](#the-supervisor-process)启动失败时，Claude Code 最多等待十秒让安装完成并重试，然后才报告 [`EACCES: permission denied`](https://code.claude.com/docs/en/errors#eacces-when-starting-a-background-session)。 |
| v2.1.246 | 当[后台服务](#the-supervisor-process)进程在打印错误后死亡时，Claude Code 会报告失败并[引用该服务的第一行错误](https://code.claude.com/docs/en/errors.md#background-service-exited-before-it-became-reachable)。 |
| v2.1.246 | 如果[后台服务](#the-supervisor-process)启动时你的机器休眠，Claude Code 会重试一次启动而不是失败。 |
| v2.1.246 | 对于一个新启动、仍然存活但接受连接缓慢的[后台服务](#the-supervisor-process)，Claude Code 等待约两分钟而不是 45 秒。 |
| v2.1.246 | [后台服务](#the-supervisor-process)从你的主目录启动，因此在 macOS 和 Linux 上，启动目录被删除或移动不再会阻止启动。 |
| v2.1.246 | `/fork` 会从一个本身以副本启动且此后没有记录新提示词的会话[复制完整对话](#copy-the-session-with-%2Ffork)：你附加过的 `/fork` 副本、经 `←` 或 `/background` 转入后台后重新附加的会话，或用 `claude --resume <id> --fork-session` 启动的会话。此前版本中，如果在这样的会话中、发送新提示词之前运行 `/fork`，Claude Code 会打印正常的确认信息，但以空对话启动副本。用 `←` 或 `/background` 把这样的会话转入后台也会以同样方式丢失对话。 |
| v2.1.246 | 当你打开一个刚刚派发、其 worker 进程仍在启动的会话时（例如在其行上按 `Enter`），Claude Code 会等待进程然后附加。此前版本中，如果你在进程仍在启动时按 `Enter`，Claude Code 可能以 [`Session <id> was stopped while the respawn was in flight`](https://code.claude.com/docs/en/errors#session-was-stopped-while-the-respawn-was-in-flight) 停止该会话。 |
| v2.1.246 | 当你将一个已命名的会话[转入后台](#from-inside-a-session)时，Claude Code 只列出它一次。此前版本中，你按 `←` 的那个终端可能在 `claude agents --json` 中以相同名称作为第二个会话出现。 |
| v2.1.246 | 当你再次将一个已命名的对话[转入后台](#from-inside-a-session)时，Claude Code 可以给新行的名称编号，例如 `my-session (2)`，现有行保持其名称。此前版本中，Claude Code 会在完全相同的名称下再添加一行。 |
| v2.1.239 | 开启 [vim 编辑器模式](https://code.claude.com/docs/en/interactive-mode.md#vim-editor-mode)时，在 agent view 的输入框中按 `Esc` 会从 INSERT 模式切换到 NORMAL 模式并保留你的文本，与主提示框一致。此前版本中，`Esc` 会清空输入。 |
| v2.1.233 | 对于链接到 GitLab 合并请求的会话，Claude Code 以 GitLab 的 `!1234` 引用语法书写该行的标签。你也可以把合并请求的 URL 粘贴到[派发输入框](#filter-sessions)以选中该会话。此前版本中，标签渲染为 `#1234`，而且粘贴的合并请求 URL 只有在会话的第一条提示包含该 URL 时才匹配。 |
| v2.1.227 | 当另一个存活的 Claude Code 会话正在该 worktree 目录中运行时，[删除会话](#what-deleting-a-session-removes)会保留该会话及其 worktree。agent view 在该行显示 `not deleted`，在页脚显示原因，`claude rm` 会打印 `kept <id>` 及原因，其中指明另一个会话的进程 ID。此前版本中，删除会话会在另一个会话仍在其中工作时移除 worktree。 |
| v2.1.225 | 在尚未信任的目录中运行 `claude agents`，会在 agent view 打开前显示与 `claude` 启动时相同的[工作区信任对话框](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)。接受会保存该工作区的信任；拒绝则退出且不打开 agent view。此前版本中，`claude agents` 不询问就打开，因此从它派发的会话会在一个从未被询问是否信任的目录中运行。当列表按目录分组时，将鼠标悬停在某行上会高亮该行而不改变[派发目标](#dispatch-to-a-specific-directory)；用方向键选择或点击行仍会改变目标。此前版本中，将鼠标移到另一个项目的会话上会悄悄改变下一次派发会话启动的目录。 |
| v2.1.221 | `/status` 会显示 `Session kind` 行：在后台会话中为 `background job · attached` 或 `background job · unattended`，取决于是否有终端附加；在其他任何会话中为 `interactive`。此前版本中，`/status` 不报告会话类型。`/fork`：Claude Code 指示[副本](#from-inside-a-session)将其工作与原会话隔离：副本在修改代码前创建自己的工作树，不进入原会话的 worktree，并在其任务基于原有工作时把新分支建立在原分支上。确切条件见所链接的章节。此前版本中，副本没有收到隔离指示，最终可能编辑原会话仍在使用的 worktree 或检出。开启 [vim 编辑器模式](https://code.claude.com/docs/en/interactive-mode.md#vim-editor-mode)时，用 `u` 撤销提示词使其回到空内容后立刻按 `←`，会要求与删除文本或浏览提示词历史相同的确认，并且只在第二次按下时切换；此前版本中该按下会立即切换。 |
| v2.1.219 | 开启 [vim 编辑器模式](https://code.claude.com/docs/en/interactive-mode.md#vim-editor-mode)时，在空提示符上按 `←` 会在 NORMAL 模式和 INSERT 模式下都能打开 agent view，页脚的 `←` 提示也会在 NORMAL 模式下显示；此前版本中该操作和提示仅限 INSERT 模式，而在 NORMAL 模式下在空提示符上按 `←` 没有作用。在 Claude Code 等待将会话转入后台时向输入框输入内容，会以 `Backgrounding cancelled — you have unsent text in the input. Send it or clear it, then press ← again.` 取消切换，从而不丢失已输入的草稿。 |
| v2.1.218 | 在清空提示词的删除操作或浏览提示词历史之后两秒内按 `←`，会显示 `Press ← again to open agents`（或在已附加会话中显示 `Press ← again to go back to agents`），并且只在至少一秒后的第二次按下时切换；此前版本中该按下会立即切换。粘贴或脚本化输入中出现的 `←` 不再触发切换。用 `←` 将前台会话转入后台时，列表上方会显示 `Your conversation moved to the background`，在 agent view 根级按 `Esc` 会返回那个对话而不是退出到 shell，连按两次 `Ctrl+C` 仍是退出方式；如果对话无法重新打开，Claude Code 会退出并为其打印一条 `claude --resume` 命令。在 Windows 上，附加后约半秒内按 `←` 会显示 `Ambiguous ←, press again to detach`，并在第二次按下时脱离。 |
| v2.1.217 | 即使 Claude Code 检测不到终端超链接支持（例如通过 SSH 或 tmux），会话行上的拉取请求徽章也会渲染为超链接；设置 [`FORCE_HYPERLINK=0`](https://code.claude.com/docs/en/env-vars) 可将其渲染为纯文本。此前版本中，未检测到支持时该徽章渲染为纯文本。 |
| v2.1.216 | `/fork`：[确认信息](#from-inside-a-session)为一行，显示副本的状态、它在 agent view 中那一行的名称以及用于 `claude attach` 的会话 ID，仅当副本运行在主工作树中或编辑你打开的检出时，才以 `runs in the origin tree` 或 `edits this checkout` 结尾。点击该名称会将当前会话转入后台，并在副本的会话中打开 agent view。确认信息不再重复副本继承的权限模式；较早版本会打印多行确认信息且没有可点击的名称。需要输入：在无人附加时运行 `/install-github-app` 和 `/mcp` 设置列表，会在 `Needs input` 下显示该会话，并在行上指明该命令，附加后重新运行该命令即可继续；从 v2.1.208 到 v2.1.215，它们在该状态下会被直接拒绝。`--agent` 恢复：恢复或重启一个[转入后台的 `--agent` 会话](#from-your-shell)时，会在其工作区受信任的前提下恢复该智能体的系统提示词和工具限制，并先在会话自己的目录中查找该智能体；智能体已不存在的会话会使用默认工具和系统提示词继续，并在打开时显示可见的警告，而不是悄悄回退到默认智能体。`Ctrl+X`：连按两次会删除会话，即使停止尝试失败也一样，而不是让失败的停止取消待处理的删除；并且 worker 进程已死亡的已删除会话不再在下次刷新时重新出现。worktree 删除：worktree 目录不属于任何 git 仓库的会话可以被删除；此前版本中，每次尝试删除这样的会话都会被拒绝。已经不存在的目录会立即清除。agent view 的连按两次会移除仍有文件的目录，对钩子创建的目录会运行你的 `WorktreeRemove` 钩子，除非另一个会话的记录也指明了它。`claude rm` 只要还有文件就保留这样的目录。 |
| v2.1.214 | 用 `←` 或 `/background` 转入后台且无事运行、处于空闲的会话，其进程会像其他任何空闲会话一样被停止，而不是无限期保持其进程和后台服务运行。已完成的会话可以在后台服务空闲后用 `claude rm` 或从 agent view 移除；一个从非 git 仓库目录（例如多仓库工作区文件夹）派发后进入 worktree 的会话，在 worktree 本身属于某个 git 仓库时可以从 agent view 删除，因为清理是基于 worktree 而不是会话被派发的目录来解析的；此前版本中这两种移除每次尝试都会被拒绝。重新打开已停止的会话会恢复其保存的对话，即使对话记录存储中的某个文件夹无法读取。 |
| v2.1.213 | 当有终端附加时，`/install-github-app`、[`/mcp`](https://code.claude.com/docs/en/mcp) 设置列表和 MCP 认证操作可以在后台会话中工作，只在无人附加时被拒绝，并提示你附加后再次运行该命令；从 v2.1.208 到 v2.1.212，即使有终端附加它们也会被拒绝。 |
| v2.1.212 | [交互式会话中的 `/fork`](#from-inside-a-session)会把对话复制到一个新的后台会话，同时原会话继续运行；`/fork` 较早的分叉子智能体行为移到了 `/subtask`。当 [agent view 被关闭](#turn-off-agent-view)时，`/fork` 保留分叉子智能体行为。 |
| v2.1.212 | [在 agent view 中输入单独的 `/resume`](#bring-back-a-past-session)会打开一个选择器，列出你打开 agent view 所在仓库的过往会话。 |
| v2.1.211 | 从会话运行所在目录通过附加或回复唤醒已停止的会话时，会按与全新派发相同的条件再次转发你 shell 的网关 `ANTHROPIC_BASE_URL`，因此通过网关 `ANTHROPIC_AUTH_TOKEN` 认证的会话会在网关上恢复，而不是报告 `Not logged in`。附加到一个在首次回复完成前从另一个对话转入后台的已停止会话，会被拒绝并提示 `This session has no saved transcript`，而不是在相同会话 id 下悄悄启动空白对话；此前从 agent view 打开同一行时，拒绝会显示在页脚中。从 Claude Code 之外结束 `←` 或 `/background` 会话的进程会把它标记为已停止，而不是由 supervisor 重启它；已经记录在磁盘上的停止会被尊重，除非你发送的某条回复仍在等待投递；崩溃后重启的会话会被告知它被重启过，而重启的 `←` 或 `/background` 会话不会恢复超过约一小时的中断回复。一条用于会话命名、却回答或拒绝了提示词而不是为其命名的回复（例如对于一条大部分是链接的提示词），会被丢弃，该行保留取自提示词文本的名称。删除 git 不再识别的 worktree 所属会话会成功，把 worktree 目录留在磁盘上并指明其路径，而不是每次尝试都被拒绝。被拒绝的删除会在会话行上显示原因，包括 worktree 无法移除时的底层 git 错误，而不是让该行悄悄重新出现。 |
| v2.1.210 | `claude attach` 在后台服务正在启动或重新连接时会等待，而不是以 `job not found` 或 `still starting` 错误失败；对附加期间已完成的会话报告为已退出；并在缓慢附加完成后应用期间所做的终端尺寸调整。提示框页脚的 `←` 需要输入计数会出现在每个提供商上，包括之前显示纯 `← for agents` 形式的第三方提供商。用 `←` 将会话转入后台会把 Claude 的任务列表带到后台会话，而不是丢弃它。你按 `←` 的那一行在选区移走后仍保持粗体、未变淡的名称。`claude agents --effort` 接受 `ultracode`，而不是悄悄丢弃它。 |
| v2.1.208 | 附加到一个进程已停止的会话时，在进程启动期间会显示其对话记录的最后几屏，而不是只有一条 `Session is starting` 说明。因后台服务不可达或发送失败而无法投递的回复会被保存，并在会话进程再次启动时作为会话的下一条提示发送；此前版本中，后台服务不可达时丢失的回复会被丢弃。自身二进制文件被更新替换的进程仍能启动 supervisor，从已安装的 `claude` 启动器或磁盘上的最新版本启动，而不是在 Claude Code 重启之前一直失败。运行较旧版本的 supervisor 绝不会把由较新版本启动的空闲会话重启到自己的较旧二进制文件上。删除会话会移除其 worktree，即使会话已将 worktree 移到另一个分支；并且当 worktree 有未推送到任何地方的提交或另一个会话声称拥有它时，会保留 worktree 及会话行，而不是销毁提交或让 worktree 成为孤儿。`/install-github-app` 和 `/mcp` 设置列表及其认证操作在后台会话中被拒绝，消息会指明替代方式；仅在 v2.1.208 中，`/model` 选择器也以同样方式被拒绝，而输入的 `/model <name>` 只切换该会话，不会同时保存你的默认模型。 |
| v2.1.207 | peek 面板打开时显示被该行截断的句子，例如正在等待你的会话的确切问题，并把被阻塞会话已等待多久显示为单独的 `waiting 3m` 一行，而不是把同一个时间戳加在状态句子和问题前面。在派发输入框中再次粘贴相同文本会展开折叠的 `[Pasted text #N]` 占位符，而不是再添加一个。通过接受计划而命名的后台会话会在其行上显示该名称。迁入 worktree 的后台会话在从 agent view 重启其进程时会保留其对话。 |
| v2.1.206 | 行摘要填满该行剩余的宽度，并且只在终端右缘截断，而不是在 64 列处截断。supervisor 重启到新的 Claude Code 版本后，会在后台把剩余的空闲后台会话重启到该版本，而不是每分钟只重启几个。用 `Ctrl+X` 或 `claude rm` 删除会话也会将其从 supervisor 的会话列表中清除，因此该行不再在 supervisor 重启后重新出现。在派发所用 shell 中导出的 `CLAUDE_CODE_EXTRA_BODY` 请求体覆盖会到达后台会话，而不是被忽略。 |
| v2.1.205 | 在普通 `claude` 会话中，提示框页脚的 `←` 提示会统计正在等待你的后台智能体，例如 `← 2 agents`。行摘要显示会话自己的一行报告（在 64 列处截断），而不是原始工具调用或 `done/total` 计数；按目录分组的行以有色的状态词开头。peek 面板打开时显示完整状态句子，对于正在等待你的会话，其确切问题显示在回复输入框上方。用 `gh` 编辑、评论、关闭拉取请求或将其标记为就绪的会话也会链接到它，而不仅是创建或检出拉取请求的会话；推送会链接拉取请求，即使本地分支名称不匹配；创建命令的输出超过内联限制的拉取请求也会被链接。没有可读文本的一轮会保持会话之前的状态，而不是把它翻回 `Working`。`claude attach` 会为正在重启的会话等待最多约 60 秒，并显示指明原因的状态行，而不是失败。 |
| v2.1.203 | 当 supervisor 共享该网关环境时，在派发所用 shell 中导出的网关 `ANTHROPIC_BASE_URL` 会到达从该 shell 派发到同一目录的会话，而不是在保留同时导出的 API 密钥的同时被丢弃。派发所用 shell 的 `PATH` 会应用于每个会话的 worker。在子智能体运行时按 `←` 会等待它们，而不是在十秒后重启它们。空列表始终显示各章节标题及每个标题下的说明。在派发输入框中输入 `@` 还会列出启动仓库中位于其目录树内的已注册 git worktree。从 `effortLevel` 设置继承的努力程度会跟随该设置之后的编辑，而不是在派发时固定。打开一个其对话已在另一个运行中的会话里打开的已停止会话，会被拒绝并给出消息，而不是让该行失败。在 agent view 中不可用的命令会把输入的文字留在输入框中。在 git 仓库之外失败的 `WorktreeCreate` 钩子不再阻止会话编辑文件。 |
| v2.1.202 | 在后台会话上用 `/rename` 或 `Ctrl+R` 设置的名称在 supervisor 停止并重启其进程时保留，而不是回退到会话派发时的名称。 |
| v2.1.200 | 较旧的 Claude Code 版本重写 `roster.json` 中的会话列表时会保留较新版本写入的字段，与现有对 `state.json` 的保证一致，因此由较新版本启动的会话在 supervisor 重启后仍能接受输入。当你打开一个已停止响应的会话时，supervisor 会重启其进程，会话会从中断处继续之前的回复。agent view 会把放在 `agents` 之后的 `--plugin-dir` 标志应用于派发输入框自身的子智能体和技能自动补全，以及被派发的会话。 |
| v2.1.199 | 在内存不足的宿主机上，进程在完成启动前退出的后台会话会在行状态中显示 `possibly low memory — free some up and retry`，而不是只有裸的退出原因。用 `←` 或 `/background` 将会话转入后台会把其 `/color` 带到新行。 |
| v2.1.198 | 当后台会话需要输入、完成或失败时，agent view 通过 `preferredNotifChannel` 发送通知，并以 `agent_needs_input` 或 `agent_completed` 类型触发 `Notification` 钩子。在 `claude attach <id>` 中，`←` 和 `/exit` 会返回 agent view 而不是退出到 shell；`Ctrl+Z` 返回 shell。 |
| v2.1.198 | 在 worktree 中隔离了工作的后台会话在完成时会提交、推送到自己隔离的分支（绝不推送到 `main` 或 `master`），并打开草稿拉取请求，而不是先询问。 |
| v2.1.198 | `/login` 在 agent view 中运行并打开登录对话框。`Background work is running` 退出对话框提供 `Move to background and exit`。退出交接还覆盖后台子智能体，它们会在下次唤醒时从对话记录恢复，而不是被报告为失败。`claude --bg` 与 `-p` 或 `--print` 组合会被拒绝并报错。 |
| v2.1.196 | 按一次 `←` 即可将前台会话转入后台；较早版本需要按两次，并带页脚提示和确认。传给 `claude agents` 的 `--dangerously-skip-permissions` 会显示绕过权限免责声明，而不是被悄悄丢弃。你从未命名的交互式会话在会话列表和 `claude agents --json` 中带有默认名称，例如 `my-app-3f`。后台 shell 命令会在会话进程被停止、重启或更新时保留下来，包括在 Windows 上；设置 `CLAUDE_CODE_DISABLE_BG_EXIT_HANDOFF=1` 可关闭该交接。重启时被误读为空的对话记录会以 `.orphaned-` 后缀重命名，而不是被删除。 |
| v2.1.195 | 在 Windows 上将会话转入后台时，进行中的后台工作也会保留。`Completed` 组填充剩余的垂直空间，标题栏在较矮的终端上会压缩。较旧的 Claude Code 版本不再丢弃较新会话的 `state.json` 字段，也不再对 `claude agents` 隐藏这些会话。附加到已停止会话会立即切换，而不是最多显示五秒空白屏。无法接受连接的 supervisor 会自行退出并释放其锁。 |
| v2.1.191 | 当 `claude --bg` 的 `--agent` 名称不匹配你的任何子智能体时，启动失败：会话会立即以 `--agent '<name>' not found` 错误退出，而不是使用默认智能体运行。 |
| v2.1.174 | 后台会话不再继承 supervisor 启动 shell 中的网关端点变量（例如 `ANTHROPIC_BASE_URL`）；supervisor 会向预热好的 worker 提供新的凭据快照，修复了虚假的 `Could not resolve authentication method` 错误。 |
| v2.1.172 | 派发输入框中的 `/model` 设置一个会话范围的派发模型覆盖。 |
| v2.1.161 | 行摘要为并行工作项显示 `done/total` 计数；peek 面板指出运行时间最长的并行工作项。 |
| v2.1.157 | `claude agents` 接受 `--agent`；被派发的会话遵循 `agent` 设置。 |
| v2.1.145 | peek 面板的回复输入框和派发输入框支持语音听写。 |
| v2.1.143 | 新增 `worktree.bgIsolation` 设置；`claude agents` 接受 `--allow-dangerously-skip-permissions`。 |
| v2.1.142 | `claude agents` 接受 `--permission-mode`、`--model`、`--effort`、`--dangerously-skip-permissions`、`--settings`、`--add-dir`、`--plugin-dir`、`--mcp-config` 和 `--strict-mcp-config`。 |
| v2.1.141 | `claude agents` 接受 `--cwd` 将列表限定到一个项目。 |
| v2.1.139 | agent view 作为研究预览版引入。 |
