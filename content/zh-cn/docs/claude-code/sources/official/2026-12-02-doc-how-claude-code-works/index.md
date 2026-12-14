---
title: "Claude Code 如何工作"
linkTitle: "工作原理"
date: 2026-12-02
originalTitle: "How Claude Code works"
sourceUrl: "https://code.claude.com/docs/en/how-claude-code-works"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 运行环境, 上下文工程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Claude Code 的 agentic loop 分三个阶段：收集上下文、采取行动、验证结果，由推理的模型和执行的工具驱动，Claude Code 是提供工具并管理上下文的外层 harness。内置工具分文件操作、搜索、执行、Web 和代码智能五类。执行环境有本地、云端（Anthropic 托管 VM 或自托管）和 Remote Control 三种；接口包括终端、桌面应用、IDE 扩展、claude.ai/code 和 CI/CD。会话以 JSONL 存在 ~/.claude/projects/，支持 resume 和 fork；MEMORY.md 前 200 行或 25KB 在会话启动时加载。上下文接近自动压缩窗口时压缩，可用 CLAUDE.md 或 /compact 指定保留内容，反复撑满时停止自动压缩；skills 按需加载，subagent 用独立窗口只回传摘要。安全机制是检查点和四种权限模式（Auto、Manual、Accept edits、Plan）。

**保留理由**：概述 Claude Code 的 agent 循环、工具分类、执行环境、会话与上下文管理和权限模式，是理解整体架构的入口资料。

---

Claude Code 如何工作

> 了解 agent 循环、内置工具，以及 Claude Code 如何与你的项目交互。

Claude Code 是一个运行在终端中的 agentic 助手。它擅长编码，但也能帮你做任何可以在命令行完成的事：写文档、运行构建、搜索文件、研究主题等等。

本指南介绍核心架构、内置能力，以及[高效工作的技巧](#work-effectively-with-claude-code)。分步走查见[常见工作流](https://code.claude.com/docs/en/common-workflows.md)。skills、MCP 和 hooks 等扩展功能见[扩展 Claude Code](https://code.claude.com/docs/en/features-overview.md)。

## agent 循环（agentic loop）

当你给 Claude 一个任务时，它会经历三个阶段：**收集上下文**、**采取行动**和**验证结果**。这些阶段相互交融。Claude 全程使用工具——无论是搜索文件以理解你的代码、编辑以做出改动，还是运行测试以检查自己的工作。

![agent 循环示意图：你的 prompt 引出 Claude 收集上下文、采取行动、验证结果，并重复直到任务完成。你可以在任何时候打断。](images/img-01-a81ff4.svg)

循环会随你的要求而调整。一个关于代码库的问题可能只需要收集上下文。修复一个 bug 会反复经历全部三个阶段。一次重构可能涉及大量验证。Claude 根据上一步学到的东西决定每一步需要什么，把几十个动作串联起来，并沿途纠偏。

你也参与在这个循环中。你可以在任何时候打断，把 Claude 引向另一个方向、提供额外上下文，或让它尝试不同的方法。

agent 循环由两个组件驱动：负责推理的[模型](#models)和负责行动的[工具](#tools)。Claude Code 是模型外围的一层，负责提供工具并管理模型所看到的上下文。这层外围就是术语 agent 运行框架（agentic harness）所指的内容。

### 模型（Models）

Claude Code 使用 Claude 模型来理解你的代码并对任务进行推理。Claude 能读取任何语言的代码，理解各组件如何连接，并弄清楚实现你的目标需要改什么。对于复杂任务，它把工作拆成步骤、逐一执行，并根据所学到的东西进行调整。

[多个模型](https://code.claude.com/docs/en/model-config.md)可用，各有不同的取舍。Sonnet 能很好地处理大多数编码任务。Opus 为复杂的架构决策提供更强的推理。在会话中用 `/model` 切换，或以 `claude --model <name>` 启动。

当本指南说「Claude 选择」或「Claude 决定」时，指的是模型在做推理。

### 工具（Tools）

工具是让 Claude Code 具备 agent 能力的东西。没有工具，Claude 只能用文本回应。有了工具，Claude 就能行动：读取你的代码、编辑文件、运行命令、搜索网络，并与外部服务交互。每次工具使用都会返回信息，反馈回循环中，为 Claude 的下一个决定提供依据。

内置工具大致分为五类，每一类代表一种不同的能动性。

| 类别 | Claude 能做什么 |
| - | - |
| **文件操作** | 读取文件、编辑代码、创建新文件、重命名和重组 |
| **搜索** | 按模式查找文件、用正则搜索内容、探索代码库 |
| **执行** | 运行 shell 命令、启动服务器、运行测试、使用 git |
| **Web** | 搜索网络、获取文档、查询错误消息 |
| **代码智能** | 在编辑后查看类型错误和警告、跳转到定义、查找引用（需要[代码智能插件](https://code.claude.com/docs/en/plugins/code-intelligence.md)） |

这些是主要能力。Claude 还有用于生成子 agent、向你提问以及其他编排任务的工具。完整列表见[ Claude 可用的工具](https://code.claude.com/docs/en/tools-reference.md)。

Claude 根据你的 prompt 和沿途学到的东西选择使用哪些工具。当你说「修复失败的测试」时，Claude 可能会：

1. 运行测试套件，看看什么失败了
2. 读取错误输出
3. 搜索相关的源文件
4. 读取这些文件以理解代码
5. 编辑文件以修复问题
6. 再次运行测试以验证

每次工具使用都给 Claude 提供新信息，为其下一步提供依据。这就是运转中的 agent 循环。

**扩展基础能力：** 内置工具是基础。你可以用 [skills](https://code.claude.com/docs/en/skills.md) 扩展 Claude 所知的内容，用 [MCP](https://code.claude.com/docs/en/mcp.md) 连接外部服务，用 [hooks](https://code.claude.com/docs/en/hooks.md) 自动化工作流，并把任务分派给[子 agent](https://code.claude.com/docs/en/sub-agents.md)。这些扩展构成核心 agent 循环之上的一层。关于如何为你的需求选择合适的扩展，见[扩展 Claude Code](https://code.claude.com/docs/en/features-overview.md)。

## Claude 能访问什么

当你在一个目录中运行 `claude` 时，Claude Code 可以访问：

* **你的项目。** 你所在目录及子目录中的文件，以及经你许可的其他位置的文件。
* **你的终端。** 你能运行的任何命令：构建工具、git、包管理器、系统工具、脚本。只要你能从命令行做到，Claude 也能。
* **你的 git 状态。** 当前分支、未提交的改动，以及最近的提交历史。
* **你的 [CLAUDE.md](https://code.claude.com/docs/en/memory.md)。** 一个 Markdown 文件，你可以在其中存放 Claude 每个会话都应了解的项目专属说明、约定和上下文。如果你的仓库为其他编程 agent 准备了 AGENTS.md，Claude [可以读取它](https://code.claude.com/docs/en/memory.md#agents-md)来代替 CLAUDE.md。
* **[自动记忆（auto memory）](https://code.claude.com/docs/en/memory.md#auto-memory)。** Claude 在你工作时自动保存的心得，例如你的偏好。在开启自动记忆时，MEMORY.md 的前 200 行或 25KB（以先到者为准）会在会话启动时加载。
* **你配置的扩展。** 用于外部服务的 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)、用于工作流的 [skills](https://code.claude.com/docs/en/skills.md)、用于分派工作的[子 agent](https://code.claude.com/docs/en/sub-agents.md)，以及用于浏览器交互的 [Chrome 中的 Claude](https://code.claude.com/docs/en/chrome.md)。

因为 Claude 能看到你的整个项目，它就能在整个项目中工作。当你让 Claude「修复认证的 bug」时，它会搜索相关文件、读取多个文件以理解上下文、在它们之间做协同编辑、运行测试以验证修复，并在你要求时提交改动。这与只能看到当前文件的行内代码助手不同。

## 环境与接口

你在哪里使用 Claude Code，[agent 循环](#the-agentic-loop)、[工具](#tools)和能力都是相同的。变化的是代码在哪里执行，以及你如何与它交互。

### 执行环境

Claude Code 运行在三种环境中，每种在代码执行位置上都有不同的取舍。

| 环境 | 代码在哪里运行 | 使用场景 |
| - | - | - |
| **本地** | 你的机器 | 默认。完全访问你的文件、工具和环境 |
| **云端** | Anthropic 托管的 VM，或你的组织运营的[自托管环境](https://code.claude.com/docs/en/self-hosted-environments) | 分派任务，处理本地没有的仓库 |
| **Remote Control** | 你的机器，从浏览器控制 | 使用 web UI，而执行和你的文件都留在本地 |

### 接口

你可以通过终端、[桌面应用](https://code.claude.com/docs/en/desktop.md)、[IDE 扩展](https://code.claude.com/docs/en/vs-code.md)、[claude.ai/code](https://claude.ai/code)、[Remote Control](https://code.claude.com/docs/en/remote-control.md) 和 [CI/CD 流水线](https://code.claude.com/docs/en/github-actions.md)访问 Claude Code。接口决定了你如何看待和与 Claude 交互，但底层的 agent 循环是相同的。列表见[在各处使用 Claude Code](https://code.claude.com/docs/en/overview.md#use-claude-code-everywhere)。

## 使用会话

Claude Code 会在你工作时把对话保存在本地。每条消息、每次工具使用和结果都会写入 `~/.claude/projects/` 下的一个纯文本 JSONL 文件，这支持[回退](#undo-changes-with-checkpoints)、[恢复和分叉](#resume-or-fork-sessions)会话。Claude Code 还会对 Claude 编辑的文件做快照。关于路径、保留期限以及如何清除这些数据，见 [`~/.claude` 中的应用数据](https://code.claude.com/docs/en/claude-directory#application-data)。

**会话相互独立。** 每个新会话都从全新的上下文窗口开始，不带之前会话的对话历史。Claude 可以使用[自动记忆](https://code.claude.com/docs/en/memory.md#auto-memory)在会话之间保留心得，你也可以在 [CLAUDE.md](https://code.claude.com/docs/en/memory.md) 中添加自己的持久说明。

### 跨分支工作

每个 Claude Code 对话都是一个与当前目录绑定的会话。`/resume` 选择器默认显示当前 worktree 的会话，并有快捷键可以把列表扩展到其他 worktree 或项目。选择器的完整快捷键列表以及名称解析方式，见[管理会话](https://code.claude.com/docs/en/sessions.md#use-the-session-picker)。

Claude 看到的是你当前分支的文件。当你切换分支时，Claude 看到新分支的文件，但你的对话历史保持不变。

由于会话与目录绑定，你可以使用 [git worktree](https://code.claude.com/docs/en/worktrees.md) 运行并行的 Claude 会话，它会为各个分支创建单独的目录。

### 恢复或分叉会话

用 `claude --continue` 或 `claude --resume` 恢复会话，会在同一会话 ID 下重新打开它，并把新消息追加到现有对话中。用 `--fork-session` 或 `/branch` 分叉，会把历史复制到一个新会话 ID，原会话保持不变。

![会话连续性示意图：恢复会延续同一会话，分叉会以新 ID 创建一个新分支。](images/img-02-5c41ec.svg)

关于恢复标志、`/resume` 选择器、命名，以及同一个会话在两个终端中打开时会发生什么，见[管理会话](https://code.claude.com/docs/en/sessions.md)。

### 上下文窗口

Claude 的上下文窗口存放你的对话历史、文件内容、命令输出、[CLAUDE.md](https://code.claude.com/docs/en/memory.md)、[自动记忆](https://code.claude.com/docs/en/memory.md#auto-memory)、已加载的 skills 和系统说明。随着你工作，上下文会逐渐填满。Claude 会自动压缩，但对话早期的说明可能会丢失。把持久规则放进 CLAUDE.md，并运行 `/context` 查看是什么在占用空间。

关于什么内容在何时加载的交互式走查，见[探索上下文窗口](https://code.claude.com/docs/en/context-window.md)。

#### Claude Code 自行添加的上下文

如果 Claude 遵循了某条你没有写过的规则，例如给提交加上 `Co-Authored-By` 尾注，这条规则可能来自[系统提醒（system reminder）](https://code.claude.com/docs/en/glossary.md#system-reminder)。随着你工作，Claude Code 会在你的消息之外向对话添加它自己的上下文：

* 你的 CLAUDE.md 文件
* 你的[输出风格](https://code.claude.com/docs/en/output-styles.md)的说明
* 一条提示，说明 Claude 先前编辑过的文件此后在磁盘上发生了变化
* 提交和 pull request 的署名行

要更改或移除署名行，设置 [`attribution`](https://code.claude.com/docs/en/settings-reference#attribution)。要移除 Claude Code 内置的提交和 pull request 说明，把 [`includeGitInstructions`](https://code.claude.com/docs/en/settings-reference#includegitinstructions) 设为 `false`。其他开关见[关闭你的 agent 替换的上下文](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts.md#turn-off-the-context-your-agent-replaces)。

#### 上下文填满时

当接近[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#context-window-and-auto-compaction)时，Claude Code 会自动管理上下文。它把对话压缩成一份摘要。摘要会保留你的请求和关键代码片段，但对话早期的详细说明可能会丢失。请把持久规则放进 CLAUDE.md。

要控制压缩期间保留什么，在 CLAUDE.md 中添加「Compact Instructions」小节，或运行带焦点的 `/compact`（例如 `/compact focus on the API changes`）。

如果单个文件或工具输出太大，以致每次摘要后上下文立刻又填满，Claude Code 会在几次尝试后停止自动压缩，并显示错误而不是陷入循环。恢复步骤见[自动压缩因 thrashing 错误而停止](https://code.claude.com/docs/en/troubleshooting.md#auto-compaction-stops-with-a-thrashing-error)。

运行 `/context` 查看是什么在占用空间。MCP 工具定义默认被推迟，通过[工具搜索](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search)按需加载，因此在 Claude 使用某个具体工具之前，只有工具名称和服务器说明会占用上下文。

#### 用 skills 和子 agent 管理上下文

除压缩之外，你还可以用其他功能控制什么内容加载进上下文。

[Skills](https://code.claude.com/docs/en/skills.md) 按需加载。Claude 在会话启动时看到 skill 描述，但完整内容只在使用某个 skill 时加载。对于你手动调用的 skills，设置 `disable-model-invocation: true`，让描述在你需要之前不进入上下文。对于不是你写的 skills，使用 [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) 从设置中做同样的事。

[子 agent](https://code.claude.com/docs/en/sub-agents.md)在自己的上下文窗口中工作。子 agent 会全新开始，除非它是一个[分叉](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)，后者以到目前为止的对话副本开始。无论哪种方式，子 agent 的工具调用都不会进入你的上下文，子 agent 完成时 Claude 会收到一份摘要。

各项功能的开销见[上下文开销](https://code.claude.com/docs/en/features-overview.md#understand-context-costs)，管理上下文的技巧见[减少 token 用量](https://code.claude.com/docs/en/costs.md#reduce-token-usage)。

## 用检查点和权限保持安全

Claude 有两种安全机制：检查点让你撤销文件改动，权限控制 Claude 无需询问就能做什么。

### 用检查点撤销改动

Claude Code 会对 Claude 编辑的文件做快照，以便你恢复这些文件。见[检查点的限制](https://code.claude.com/docs/en/checkpointing.md#limitations)。如果出了问题，按两次 `Esc` 回退到先前的状态，或让 Claude 撤销。

检查点独立于 git，并在你恢复对话时仍然可用。它们只覆盖文件改动，恢复时会[跳过符号链接和硬链接文件](https://code.claude.com/docs/en/checkpointing.md#symlinked-and-hard-linked-paths-not-restored)。影响远程系统的操作（数据库、API、部署）无法创建检查点。这些由你的权限模式和权限规则控制。

### 控制 Claude 能做什么

选择一个权限模式，设定 Claude 在无需询问你的情况下能做什么。按 `Shift+Tab` 循环切换权限模式：

* **Auto（自动）**：分类器在后台审阅大多数操作，并阻止有风险的操作，而不是询问你。在 Claude Code v2.1.283 或更高版本中，它是交互式终端和 VS Code 会话[内置的起始权限模式](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in)。在更早的版本中，它只在 Pro、Max、Ultra 和 Team 方案上是内置的起始权限模式。
* **Manual（手动）**：Claude 在编辑文件和运行 shell 命令前询问
* **Accept edits（接受编辑）**：Claude 编辑文件并运行 `mkdir` 和 `mv` 等常见文件系统命令时无需询问；在云会话之外，对其他非只读命令仍会询问
* **Plan（计划）**：Claude 进行探索并提出计划，而不编辑你的源文件

你也可以在 `.claude/settings.json` 中允许特定命令，这样 Claude 就不必每次都询问。这适用于 `npm test` 或 `git status` 等可信命令。设置的范围可以从组织级政策一直到个人偏好。详情见[权限](https://code.claude.com/docs/en/permissions.md)。

***

## 高效使用 Claude Code

这些技巧帮你从 Claude Code 获得更好的结果。关于具体 prompt、验证，以及那些值得强制执行而非靠 prompt 说服的规则，见[最佳实践](https://code.claude.com/docs/en/best-practices.md)。

### 向 Claude Code 求助

Claude Code 可以教你如何使用它。问「我该如何设置 hooks？」或「组织我的 CLAUDE.md 的最佳方式是什么？」之类的问题，Claude 会为你解答。

内置命令也会引导你完成设置：

* `/init` 为你的项目生成一份入门 CLAUDE.md
* `/doctor` 运行设置检查，诊断安装和配置问题，并能修复它们

### 这是一场对话

Claude Code 是对话式的，所以先说你要什么，然后逐步细化：

```text
Fix the login bug
```

\[Claude 展开调查，尝试某种做法]

```text
That's not quite right. The issue is in the session handling.
```

\[Claude 调整做法]

当第一次尝试不对时，你不必从头开始。你迭代就是了。

#### 打断并引导

你可以在任何时候把 Claude 引向别处，而不必重新开始。做以下任一项：

* **按 `Esc`** 立即停止 Claude。正在运行的工具调用会被取消，Claude 等待你的下一条指令。如果你有排队的消息，Claude Code 会[接下来发送它们](https://code.claude.com/docs/en/interactive-mode.md#queue-messages-while-claude-works)。
* **输入一条纠正并按 `Enter`**，而无需停止 Claude。该消息会作为排队消息显示在对话中。如果 Claude 正在运行工具调用，它会在这些调用一结束就读取该消息（在同一回合内），并在下一步之前调整。[在 Claude 工作时排队消息](https://code.claude.com/docs/en/interactive-mode.md#queue-messages-while-claude-works)说明了其他排队条目何时会被发送。

### 分派，而不是口述

想想把工作交给一位能干的同事。给出上下文和方向，然后相信 Claude 能弄清楚细节：

```text
The checkout flow is broken for users with expired cards.
The relevant code is in src/payments/. Can you investigate and fix it?
```

你不需要指定读哪些文件或运行哪些命令。Claude 会自己弄清楚。

## 接下来

> [card] [用功能扩展](https://code.claude.com/docs/en/features-overview.md)
>
> 添加 skills 和 MCP 连接

> [card] [常见工作流](https://code.claude.com/docs/en/common-workflows.md)
>
> 典型任务的分步指南
