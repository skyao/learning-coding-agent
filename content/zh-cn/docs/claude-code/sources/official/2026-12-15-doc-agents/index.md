---
title: "文档：并行运行 agents"
linkTitle: "并行运行 agents"
date: 2026-12-15
originalTitle: "Run agents in parallel"
sourceUrl: "https://code.claude.com/docs/en/agents"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 产品形态]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 提供五种同时处理多个任务的方式：subagents、agent view、agent teams、dynamic workflows 和 projects，它们在用户参与程度以及工作在本地还是云端运行上不同。Subagents 在单个会话内委派侧任务并在自己的上下文完成后返回摘要；agent view 用 claude agents 打开一个屏幕分派和监控后台会话，属于研究预览；agent teams 由 lead 管理共享任务列表和会话间消息，处于实验阶段且默认禁用。Projects 是 claude.ai/code 或桌面 app 中的持续对话，Claude 在其中启动称为 threads 的并行会话，在 Pro、Max、Ultra、Team 和 Enterprise 计划上处于公开测试；dynamic workflows 用脚本运行许多 subagents 并交叉核对结果。Worktrees、cross-session messaging 和 /batch 是支持这些方式的辅助工具，其中 /batch 会把一个大改动拆给 5 到 30 个 worktree 隔离的 subagents。

**保留理由**：对比 Claude Code 五种并行工作方式的能力与适用场景、协调者和文件隔离方式，并说明如何查看运行中的工作及相关辅助工具。

---

并行运行智能体

> 比较 Claude Code 同时承担多个任务的方式：子智能体（subagents）、智能体视图（agent view）、智能体团队（agent teams）、动态工作流（dynamic workflows）和项目（projects）。

Claude Code 有五种同时处理多个任务的方式：[子智能体](https://code.claude.com/docs/en/sub-agents.md)、[智能体视图](https://code.claude.com/docs/en/agent-view.md)、[智能体团队](https://code.claude.com/docs/en/agent-teams.md)、[动态工作流](https://code.claude.com/docs/en/workflows.md)和[项目](https://code.claude.com/docs/en/claude-projects.md)。它们的区别在于你需要参与多深（从亲自引导每个对话，到让 Claude 协调一组 worker），以及工作在你的机器上还是云端运行。

| 方式 | 提供的能力 | 适用场景 |
| :- | :- | :- |
| [子智能体（Subagents）](https://code.claude.com/docs/en/sub-agents.md) | 单个会话内的委托 worker，在自己的上下文中完成一项侧任务并返回摘要 | 某项侧任务会用你不会再查看的搜索结果、日志或文件内容淹没主对话 |
| [智能体视图（Agent view）](https://code.claude.com/docs/en/agent-view.md) | 一个用于分派和监控后台运行会话的屏幕，用 `claude agents` 打开。研究预览 | 你有若干独立任务，想交给后台、一眼查看状态，并只在某个任务需要你时介入 |
| [智能体团队（Agent teams）](https://code.claude.com/docs/en/agent-teams.md) | 多个协调的会话，共享任务列表和智能体间消息，由 lead 管理。实验性且默认禁用 | 你希望 Claude 把项目拆成若干部分、分配任务并让 worker 保持同步 |
| [项目（Projects）](https://code.claude.com/docs/en/claude-projects.md) | 一个位于 claude.ai/code 或桌面应用中的持续对话。Claude 启动称为 threads 的并行会话，为每个会话提供项目说明，并告诉你哪些需要你。Threads 在云端运行，或在你要求时通过 Remote Control 在你的电脑上运行。在 Pro、Max、Ultra、Team 和 Enterprise 上处于公开测试 | 工作跨越数天或数周、包含许多任务，应在你关机时继续运行，并且你宁愿描述一次，而不是逐个分派和跟踪每个会话 |
| [动态工作流（Dynamic workflows）](https://code.claude.com/docs/en/workflows.md) | 运行许多子智能体并交叉核对其结果的脚本，适用于大到无法逐轮协调或需要多轮处理的工作 | 一项工作超出少量子智能体的规模，或者你希望发现互相验证：全代码库审计、500 个文件的迁移、交叉核对的研究，或从多个角度起草的计划 |

在每种方式中，worker 都是 Claude 会话。要引入其他工具，请把它作为 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)暴露给 Claude。

还有三种工具支持这类工作，但它们本身不是运行智能体的方式：

* [工作树（Worktrees）](https://code.claude.com/docs/en/worktrees.md) 为每个会话提供单独的 git 检出，因此并行会话各自编辑自己副本中的文件。用于你亲自运行的会话。你从智能体视图分派的会话在编辑文件前[会移入自己的工作树](https://code.claude.com/docs/en/agent-view.md#how-file-edits-are-isolated)，你启动的子智能体也可以各有一个工作树。
* [跨会话消息（Cross-session messaging）](https://code.claude.com/docs/en/cross-session-messaging.md) 让 Claude 列出本机、另一台机器或[云端](https://code.claude.com/docs/en/claude-code-on-the-web.md)的其他 Claude Code 会话并向它们发送消息，因此你亲自运行的会话之间可以传递发现和状态。
* [`/batch`](https://code.claude.com/docs/en/commands) 是一个[技能](https://code.claude.com/docs/en/skills.md)，它让 Claude 把一项大改动拆给 5 到 30 个按工作树隔离的子智能体。它是子智能体和工作树的打包用法，而不是另一种独立的协调风格。

还有几项功能也能在你不逐步驱动的情况下运行 Claude，但它们解决的是与跨智能体拆分工作不同的问题：

* [后台 bash 命令](https://code.claude.com/docs/en/interactive-mode.md#background-bash-commands)在运行单个 shell 命令时不阻塞对话。它不会启动智能体。
* [分叉的子智能体（forked subagent）](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)是继承你完整对话上下文而不是从头开始的子智能体。它是启动子智能体的一种方式，不是单独的界面。用 `/subtask` 启动一个。在开启[分叉模式](https://code.claude.com/docs/en/sub-agents.md#turn-fork-mode-on-or-off)时，Claude 也会自行启动一个。要把整个会话复制到一个与之并行运行的新[后台会话](https://code.claude.com/docs/en/agent-view.md#from-inside-a-session)，请使用 `/fork`。在[关闭智能体视图](https://code.claude.com/docs/en/agent-view.md#turn-off-agent-view)时，分叉子智能体的命令改为 `/fork`，且 `/subtask` 不可用。
* [云端定时任务](https://code.claude.com/docs/en/routines.md)按计划在云端运行会话，而不是在你的机器上并行运行。

> [!NOTE]
>
> 同时运行多个会话或子智能体会成倍增加 token 用量。有关用量和速率限制的细节，请参阅[成本](https://code.claude.com/docs/en/costs.md)。

## 选择方式

合适的方式取决于谁协调工作、worker 是否需要通信，以及它们是否编辑相同的文件：

* **谁协调工作？**
  * Claude 在一个对话内委派并收集结果：[子智能体](https://code.claude.com/docs/en/sub-agents.md)
  * 你交出独立任务并在稍后查看：[智能体视图](https://code.claude.com/docs/en/agent-view.md)
  * Claude 规划、分配并监督一组 worker：[智能体团队](https://code.claude.com/docs/en/agent-teams.md)，实验性且默认禁用
  * 由脚本而不是 Claude 逐轮的判断来掌握计划：[动态工作流](https://code.claude.com/docs/en/workflows.md)。参见[工作流与子智能体、技能的比较](https://code.claude.com/docs/en/workflows.md#when-to-use-a-workflow)
* **worker 需要互相交谈吗？** Claude 可以在你亲自运行的会话之间（包括你从智能体视图分派的会话）通过[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)传递发现。子智能体把结果回报给启动它们的对话，智能体视图会话只向你回报结果。智能体团队中的队友直接互相发消息，并且当它们[拥有 Task 工具](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)时共享任务列表。
* **任务是否触及相同的文件？** 用[工作树](https://code.claude.com/docs/en/worktrees.md)隔离工作。子智能体和你亲自运行的会话可以各自使用单独的工作树。智能体团队不会用工作树隔离队友，因此请[划分工作](https://code.claude.com/docs/en/agent-teams.md#avoid-file-conflicts)，让每个队友拥有不同的文件集合。

## 查看运行中的工作

查看运行中工作的命令取决于你使用的方式：

* 对于后台会话，`claude agents` 打开[智能体视图](https://code.claude.com/docs/en/agent-view.md)：一个显示每个会话、其状态以及哪些需要你输入的屏幕。
* 对于当前会话中[具名](https://code.claude.com/docs/en/sub-agents.md#subagent-names)的后台子智能体，输入 `@` 及其名称的首字母可查看状态。要[创建和编辑自定义子智能体](https://code.claude.com/docs/en/sub-agents.md#configure-subagents)，请询问 Claude 或编辑 `.claude/agents/` 或 `~/.claude/agents/` 中的文件。
* 对于当前会话后台运行的任何内容，`/tasks` 列出每一项，并让你查看、附加到或停止它。列表也包括已完成的子智能体。
* 对于动态工作流，`/workflows` 列出运行中和已完成的运行、每个运行所处的阶段，以及已完成多少个智能体。

所有会话的桌面视图，请参阅[桌面应用中的并行会话](https://code.claude.com/docs/en/desktop.md#work-in-parallel-with-sessions)。

## 了解更多

以下各指南介绍一种方式的设置和配置：

* [创建自定义子智能体](https://code.claude.com/docs/en/sub-agents.md)：定义可复用的专家，并控制它们可以使用哪些工具。
* [使用智能体视图管理智能体](https://code.claude.com/docs/en/agent-view.md)：分派会话、观察其状态，并在某个会话需要你时附加。
* [编排智能体团队](https://code.claude.com/docs/en/agent-teams.md)：设置 lead 和队友、分配任务并审查他们的工作。
* [编排动态工作流](https://code.claude.com/docs/en/workflows.md)：运行捆绑的工作流，或让 Claude 编写一个运行许多子智能体并互相验证发现的流程。
* [使用工作树运行并行会话](https://code.claude.com/docs/en/worktrees.md)：在隔离的检出中启动 Claude、控制复制进来的内容，并在之后清理。
