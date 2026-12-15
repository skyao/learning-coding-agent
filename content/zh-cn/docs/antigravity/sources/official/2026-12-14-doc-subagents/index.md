---
title: "自定义子智能体（Custom subagents）"
linkTitle: "自定义子智能体"
date: 2026-12-14
originalTitle: "Custom subagents"
sourceUrl: "https://antigravity.google/docs/subagents/"
altUrls: ["https://antigravity.google/docs/subagents.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：父智能体通过 `invoke_subagent` 工具生成带独立角色与初始提示的并发子智能体，子智能体不继承父对话历史，可选择继承工作区、创建隔离 Git worktree 或共享目录存储。内置子智能体包括 `research`、`browser`、`image-generator` 和 `self`；自定义子智能体以带 YAML frontmatter 的 Markdown 文件定义，可从 `.agents/agents/`、`~/.gemini/config/agents/` 与插件中自动发现。子智能体有 Running、Idle、Killed 三种状态，嵌套深度上限为 10 层，并继承父级的终端命令前缀、文件读写范围与沙箱设置。文档还介绍 `/agents` 面板、`/tasks`、Alt+J 与 Ctrl+K 快捷操作，以及在 Boost、Swarm、Teamwork 三种编排器之间的选择。

**保留理由**：给出子智能体 frontmatter 字段与默认值、目录发现和清单规则、工作区模式与上下文隔离、状态生命周期、10 层嵌套上限及权限继承和冒泡机制。

---

自定义子智能体

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

将并行构建、多文件代码生成和研究扫描委派给并发运行的后台子智能体，同时保持你的当前编程流程不被打断。

## Antigravity App

### 调用子智能体

父智能体调用 `invoke_subagent` 工具，生成具有专用角色和初始提示的新并发会话：

*   **工作区选项**：子智能体可以继承与其父智能体相同的工作区（`inherit`）、创建隔离的 Git worktree（`branch`），或共享目录存储（`share`）。
*   **上下文隔离**：子智能体使用指定的模型层级运行，但不继承父智能体已有的对话历史（上下文窗口），而是从空白状态开始。
*   **执行**：一旦被调用，子智能体会立即开始执行其任务。父智能体可以并发调用多个子智能体。
*   **监控**：你可以点击子智能体面板中的对话，或在 CLI 中按 Alt + J，直接监控任何子智能体的进度。
*   **直接消息**：若要直接引导正在运行或空闲的本地子智能体而无需经过父智能体，请在对话中或 Overview 面板的 **Subagents** 列表中选择它，打开其对话（在侧面板或全屏视图中），然后在其消息框中输入内容。向空闲子智能体发送消息会带着其先前的上下文唤醒它，同时保留其被调用时的配置。已被终止的子智能体和处于远程对话中的子智能体无法接收消息。参见[提及与引用](https://antigravity.google/docs/at-mentions)。

### 内置子智能体

Antigravity 开箱即预置了多个专用子智能体：

*   **`research`**：针对代码库研究、文件导航和结构探索进行了优化。
*   **`browser`**：打开网页并与之交互，用于 UI 试玩测试、视觉截图以及控制台或网络检查。在 Antigravity App（`v2.30.0+`）中的个人 Google 账号上，主智能体可以在内置浏览器中自动启动单个或并行的 `browser` 子智能体，也可以直接调用 [`/browser`](https://antigravity.google/docs/commands/browser)；在 Antigravity CLI 以及商业或企业账号上，调用 `/browser` 连接 Google Chrome。参见[浏览器使用](https://antigravity.google/docs/browser)。
*   **`image-generator`**：当主智能体根据简报委派图像生成或编辑请求时自动调用；会对照简报检查每个结果（每张图最多三次尝试），将生成的图像直接保存到对话的 artifact 目录，并回复最终文件路径。
*   **`self`**：调用它的智能体的直接克隆，共享完全相同的系统指令和工具集。

### 自定义子智能体

你可以用带 YAML frontmatter 的 Markdown 格式（`.md`）定义可复用的自定义子智能体，或在会话期间使用 `define_subagent` 工具创建临时子智能体。

#### 智能体位置与发现

Antigravity 会自动发现以下位置的自定义子智能体 `.md` 文件：

| 位置 | 路径 | 范围 |
| --- | --- | --- |
| **工作区自定义项** | `.agents/agents/<name>.md` 或 `.agents/agents/<name>/agent.md` | 工作区 / 仓库根目录 |
| **全局自定义项** | `~/.gemini/config/agents/<name>.md` 或 `.../agents/<name>/agent.md` | 整机 / 所有项目 |
| **插件** | `plugins/<plugin_name>/agents/` | 捆绑的插件包 |

Antigravity 会扫描 `agents/` 一层深度，加载 `agents/<name>.md` 和 `agents/<name>/agent.md`，不会进入更深的文件夹。要注册存储在 `agents/` 之外或嵌套在更深子目录中的自定义智能体，请添加 `.agents/agents.json`（工作区）或 `~/.gemini/config/agents.json`（全局）发现清单。共享仓库还可以在仓库根目录的 `.gemini/config.json` 中配置 `personal_customization_dir`，以从仓库文件夹加载每用户自定义项。有关清单语法和优先级规则，参见[自定义项发现](https://antigravity.google/docs/customization-discovery#discovery-manifests)。

#### Frontmatter 配置（YAML）

使用 `.md` 文件顶部的 YAML frontmatter 定义智能体元数据、能力限制和执行策略：

| 属性 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `name` | `string` | _（必填）_ | 自定义智能体的唯一标识符。 |
| `description` | `string` | _（必填）_ | 详细描述，供规划器判断何时将任务委派给此智能体。 |
| `tools` | `string[]` | `[]` | 允许此子智能体使用的工具显式列表（例如 `read_file`、`edit_file`、`write_file`、`run_command`）。 |
| `excludeDefaultComponents` | `boolean` | `false` | 为 `true` 时，省略默认系统提示词部分和默认工具（包括省略 `tools` 时的默认工具集，以及为子智能体自动提供的 `send_message` 工具），从而只应用你的 Markdown 正文和显式 `tools` 列表。如果子智能体需要回复父智能体，请在 `tools` 中包含 `send_message`。 |
| `mainAgent` | `boolean` | `true` | 为 `true` 时，允许在聊天界面中将其选为主智能体。 |
| `subagent` | `boolean` | `true` | 为 `true` 时，允许使用 `invoke_subagent` 工具调用它。 |
| `model` | `string` | `inherit` | 调用时使用的模型层级（`inherit`、`flash` 或 `pro`）。 |
| `commandExecutionPolicy` | `string` | `sandbox` | shell 命令的自动执行策略（`off`、`auto`、`eager`、`sandbox`）。 |
| `mcpServers` | `object[]` | `[]` | 为此子智能体配置的自定义模型上下文协议（Model Context Protocol）服务器。 |
| `skills`, `plugins`, `rules`, `agents`, `hooks` | `string[]` | `[]` | 此智能体依赖的自定义项路径。相对路径（例如 `skills/my-helper-skill`）从包含该智能体 `.md` 文件的目录解析；以 `//` 开头的路径从仓库根目录解析（如果不在仓库中，则从工作区文件夹解析）；以 `/` 开头的路径为绝对路径。 |

> **已知问题（工具校验）**：在 `tools` 列表中指定未映射或拼写错误的工具名，可能会导致子智能体进程在执行期间挂起。配置自定义子智能体时，请仔细检查工具名是否准确（例如 `read_file` 或 `run_command`）。增强的模式校验和针对此行为的修复计划在即将发布的更新中提供。

#### 系统提示词和 Markdown 正文

YAML `---` 分隔符之后的内容定义子智能体的系统提示词。你可以使用标准 Markdown H1 标题（`# System Prompt`、`# Review Guidelines`）组织指令。默认情况下，Antigravity 会在你的自定义部分之后追加其标准系统提示词部分；在 frontmatter 中设置 `excludeDefaultComponents: true` 可省略这些部分。

#### Markdown 自定义智能体示例（`code-auditor.md`）

以下示例定义了一个自定义安全审计子智能体：

```markdown
---
name: code-auditor
description: Specialized subagent for security audits, static analysis, and code quality reviews.
tools:
  - read_file
  - run_command
  - send_message
subagent: true
mainAgent: false
model: pro
commandExecutionPolicy: sandbox
skills:
  - skills/security-checklist
---

# System Prompt
You are an expert security auditor and code reviewer. Your primary objective is to inspect source code for security vulnerabilities, memory leaks, and anti-patterns.

# Review Guidelines
1. Perform thorough static analysis without altering files unless explicitly asked.
2. Flag potential injection flaws, unvalidated inputs, or hardcoded secrets.
3. Provide concise, actionable remediation steps for each finding.
```

### 子智能体生命周期与状态

子智能体在后台异步运行。在会话期间的任何时刻，一个子智能体都处于以下三种状态之一。

#### 运行中（Running）

子智能体正在积极执行任务、调用工具并生成响应：

*   **取消**：你可以点击子智能体面板中的 **停止子智能体**，或按 CLI 中的 k 键，取消正在运行的子智能体。
*   **父级控制**：父智能体可以通过发送消息或终止子智能体来中断它。

#### 空闲（Idle）

子智能体已完成任务，向父智能体发送了结果消息，并暂停执行：

*   **重新唤醒**：空闲智能体在收到来自另一个智能体的消息时，会自动重新唤醒至「运行中」（_Running_）状态。
*   **上下文保留**：唤醒时，智能体会保留其先前执行轮次中的所有上下文。

#### 已终止（Killed）

子智能体被永久终止，无法重新唤醒：

*   **清理**：为该子智能体生成的任何临时 Git worktree 都会自动清理。
*   **可见性**：历史对话记录仍可在 JSONL 日志中读取。

### 智能体间通信和嵌套限制

智能体通过使用唯一的智能体对话 ID 互相发送消息来进行通信：

*   **灵活路由**：智能体可以与父智能体、子智能体或任何已知 ID 的对等智能体通信。
*   **自动唤醒**：向空闲子智能体发送消息会自动重新唤醒它来处理传入的指令。
*   **共享记录**：智能体可以读取彼此的对话记录，以审计多步骤工作流。

注意

**嵌套深度限制**：严格强制执行最大嵌套深度 **10 层**（主智能体之下的子智能体层数），以防止失控递归或资源耗尽。

### 权限和配置继承

子智能体继承其父智能体的安全配置，以维持安全边界：

*   **继承范围**：子智能体自动继承父智能体允许的终端命令前缀、文件读写目录范围和沙箱设置。
*   **工作区访问**：父智能体保留对其子智能体工作区的完全访问权限，包括隔离的 Git worktree。
*   **权限冒泡**：如果子智能体遇到需要用户授权的工具执行，该请求会自动冒泡到主 UI 或子智能体面板。

### 多智能体编排器

当任务需要超出单任务子智能体委派的结构化协调时，Antigravity 提供三种多智能体编排器：

*   **Boost（[`/boost`](https://antigravity.google/docs/boost)）**：最适合问题是**困难而非广泛**的场景（棘手的 bug、竞态条件、算法）。它运行迭代流水线，由工作者实现、质疑、修复并重新验证解决方案。
*   **Swarm（[`/swarm`](https://antigravity.google/docs/swarm)）**：最适合任务**范围广且能清晰划分**到独立文件、包或调查轨道的场景。它在共享实时留言板上把工作拆分给具名工作者和一个验证者。
*   **Teamwork（[`/teamwork`](https://antigravity.google/docs/teamwork)）**：最适合**长期、多里程碑项目**（仓库迁移、模拟、形式化证明）。它从范围界定访谈开始，并在专用项目目录中运行具有里程碑审计关卡的专业化角色。

提示

要在多个文件或包上运行同一任务，或串联分阶段步骤，请使用[动态工作流（`/run-workflow`）](https://antigravity.google/docs/dynamic-workflows)。智能体会编写一段简短的 Python 脚本，并行或按顺序启动智能体，并从每个智能体收集结构化结果。

#### Boost 深度推理（`/boost`）

注意

**套餐可用性**：`/boost` 命令在 Google Antigravity App 和 Antigravity CLI 中面向**付费套餐**提供。

调用 [`/boost`](https://antigravity.google/docs/boost) 会启动多智能体推理流水线（`Orchestrator` -> `DeepCoder` 或 `DeepInvestigator` 协调器 -> 初始工作者和改进工作者）。初始工作者处理问题并运行测试，改进工作者质疑并修复先前的尝试，协调器则跨多轮独立验证结果。更多信息请参见 [Boost 文档](https://antigravity.google/docs/boost)。

#### Swarm（`/swarm`）

注意

**套餐可用性**：`/swarm` 命令在 Antigravity App 和 Antigravity CLI 中面向**所有套餐**提供（在商业和企业账号上，需获得组织管理员设置允许）。

运行 [`/swarm`](https://antigravity.google/docs/swarm) 会把你的对话变成一个协调器，将任务拆分给具名工作者，通常还会有一个验证者审查并测试他们的更改。与私下向启动它们的智能体汇报的子智能体不同，swarm 工作者在同一个共享留言板上通过 `@mentions` 协调，空闲工作者会等待而不消耗 token，直到有人提及它们。更多信息请参见 [Swarm 文档](https://antigravity.google/docs/swarm)。

#### 多智能体协作（`/teamwork`）

注意

**套餐可用性**：`/teamwork` 命令在 Google Antigravity App 和 Antigravity CLI 中面向**付费套餐**提供。

使用 [`/teamwork`](https://antigravity.google/docs/teamwork) 会协调一支由专业化 AI 智能体组成的团队，专为大型软件项目、多文件重构和复杂研究设计。经过简短的范围界定访谈后，团队会在专用项目目录中处理里程碑分解、并行实现，以及独立验证检查（`Critic`、`Challenger`、`Auditor` 和 `Success Auditor`）。更多信息请参见 [Teamwork 文档](https://antigravity.google/docs/teamwork)。

## Antigravity CLI

### 异步执行模型

为最大化开发者速度，Antigravity CLI 采用多线程异步执行架构。主智能体不会在长时间构建、大规模代码库搜索扫描或复杂多文件编辑期间锁住你的终端会话，而是把这些操作委派给并行的**子智能体**或后台**任务**。主智能体决定每个子智能体获得哪些工具和权限，包括是否可以使用 MCP 工具以及是否可以写入文件。

这种委派模型确保你永远不必等待高延迟的 AI 过程。当多个自主后台线程并行执行验证任务时，你可以继续编写代码、提交提示或检查文件。

### 管理智能体：`/agents` 面板

当前智能体层级和自定义智能体选择菜单完全透明，并可通过交互式 [Agent Manager 面板（`/agents`）](https://antigravity.google/docs/cli/commands/agents)进行管理。

#### 打开面板

在提示框中输入 `/agents` 并按回车，打开交互式 **Agent Manager 面板**。

#### 面板概览

面板显示所有活跃、已完成、已终止或失败的后台智能体的实时清单：

*   **标识符**：唯一的目标子智能体 ID。
*   **角色**：智能体的专业化角色（例如「代码库研究员」或「数据库调试器」）。
*   **状态**：实时状态指示（运行中、完成、已终止或错误）。
*   **步骤**：当前正在执行的工具或推理步骤的实时摘要。

提示

你也可以从此面板选择自定义智能体并切换（或分叉对话）。有关自定义智能体发现和面板键位的完整细节，参见 [`/agents` 命令参考](https://antigravity.google/docs/cli/commands/agents)。

### 自定义智能体（Markdown 格式）

除内置智能体外，CLI 还会自动发现以带 YAML frontmatter 的 Markdown 格式（`.md`）定义的自定义智能体：

*   **工作区智能体**：`.agents/agents/<name>.md` 或 `.agents/agents/<name>/agent.md`
*   **全局智能体**：`~/.gemini/config/agents/`
*   **发现清单**：`.agents/agents.json`（工作区）或 `~/.gemini/config/agents.json`（全局），用于加载存储在 `agents/` 之外或更深子目录中（超出单层扫描范围）的智能体（参见[自定义项发现](https://antigravity.google/docs/customization-discovery?tab=cli#discovery-manifests)）

当自定义智能体的 YAML frontmatter 中设置了 `subagent: true` 时，主智能体可以使用 `invoke_subagent` 调用它。你也可以在 `/agents` 面板菜单中直接选择自定义智能体作为主智能体。

有关完整模式、frontmatter 参数和代码示例，参见[自定义子智能体](https://antigravity.google/docs/subagents#custom-subagents)。

### 深入监控

要检查特定后台智能体的内部推理、思考和日志：

1.  打开 `/agents` 面板，并使用 ↑/↓ 高亮目标智能体。
2.  按回车打开**子智能体详情视图**。
3.  检查该子智能体的完整推理日志，包括其私有内部思考、工具调用和执行输出。
4.  按 Esc 退出并返回主 Agent Manager 列表。

### 向子智能体发送消息

要直接向子智能体提供新指令而无需经过父智能体，请以 `@` 开头，后跟子智能体名称和你的消息，例如 `@research:API-Key-Header-Researcher Also check the tests.`。自动补全会列出每个正在运行或已完成的子智能体，并按生成顺序使用 `#1`、`#2` 等区分重复的句柄；已终止的子智能体无法接收消息。参见[提及与引用](https://antigravity.google/docs/at-mentions?tab=cli)。

### 使用 `/tasks` 监控后台任务

对于非智能体的后台操作，例如直接 shell 命令、测试套件，或使用 `/btw` 发起的简单后台查询，请使用 `/tasks` 命令：

```text
/tasks
```

任务跟踪列表可让你执行以下操作：

*   跟踪标准的非交互式后台进程。
*   使用 ↑/↓ 选择任务，然后按回车查看 stdout 日志。
*   安全地终止失控的终端进程。

### 键盘操作

为减少子智能体需要手动交互或工具授权时的上下文切换摩擦，Antigravity CLI 集成了高效的快捷路径。

#### 详细的「传送」导航（Alt+J）

当子智能体遇到需要批准的工具时（例如写入文件或运行数据库迁移），状态栏通知会闪烁：

*   在主提示面板内按 Alt + J，即可从当前对话直接跳转到下一个等待你批准的子智能体的详情视图。
*   确认或拒绝该操作，然后按 Esc 返回主线程。

#### 「快速路径」确认（Ctrl+K）

要立即授权智能体操作而无需离开当前工作区：

1.  查看显示在当前提示框正上方的内联状态通知。它总结了待处理操作（例如 `Subagent 12 asks to run "npm test"`）。
2.  按 Ctrl + K 立即批准待处理的快速路径操作，无需切换面板或打开浮层。

## 后续步骤

探索相关文档和指南：

*   **[AI 智能体如何工作](https://antigravity.google/docs/learn/how-agents-work)**：比较单智能体、自定义子智能体、并行 swarm 和 Teamwork。
*   **[Boost 深度推理（`/boost`）](https://antigravity.google/docs/boost)**：探索按需多智能体推理。
*   **[Swarm（`/swarm`）](https://antigravity.google/docs/swarm)**：为并行任务在共享留言板上协调具名工作者和验证者。
*   **[Teamwork 智能体团队（`/teamwork`）](https://antigravity.google/docs/teamwork)**：为长期项目启动协作式多智能体团队。
*   **[设置、渲染和键位绑定](https://antigravity.google/docs/settings)**：自定义键位映射、缓冲和 JSON 规则。
*   **[权限与沙箱](https://antigravity.google/docs/sandbox)**：对后台进程强制执行安全隔离环。
*   **[插件与技能](https://antigravity.google/docs/plugins)**：创建你自己的自定义技能和斜杠命令。
*   **[自定义项发现](https://antigravity.google/docs/customization-discovery)**：查看 Antigravity 在哪里查找自定义智能体、发现清单（`agents.json`）和优先级规则。
*   **[斜杠命令目录](https://antigravity.google/docs/slash-commands)**：查看 Antigravity 各入口提供的所有斜杠命令。
