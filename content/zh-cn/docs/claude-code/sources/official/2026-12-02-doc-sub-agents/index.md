---
title: "创建自定义子智能体"
linkTitle: "子智能体"
date: 2026-12-02
originalTitle: "Create custom subagents"
sourceUrl: "https://code.claude.com/docs/en/sub-agents"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [多智能体, 上下文工程, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：子智能体是处理特定类型任务的专用 AI 助手，运行在独立的上下文窗口中，拥有自定义系统提示词、工具权限并遵守用户的权限规则，只把摘要返回主对话。内置子智能体包括 Explore、Plan、general-purpose 以及 statusline-setup、claude-code-guide、web-fetch 等辅助类型；Explore 和 Plan 启动时不带 CLAUDE.md 和 git 状态快照。自定义子智能体以带前置元数据的 Markdown 文件定义，按托管设置、`--agents` 标志、项目、用户、插件五级优先级加载，可配置 `tools`、`model`、`permissionMode`、`skills`、`mcpServers`、`hooks`、`memory`、`isolation: worktree` 等字段。非内置子智能体描述合计超过 15,000 token 时启动会给出警告；子智能体可在前台或后台运行，fork 则继承整个对话，通过 `/subtask` 启动。

**保留理由**：列出子智能体的内置类型、定义文件的全部字段、作用域优先级、前台与后台运行和 fork 机制，是研究多智能体与上下文隔离的主要资料。

---

创建自定义子智能体

> 在 Claude Code 中创建并使用专用的 AI 子智能体，以支持面向特定任务的工作流并改进上下文管理。

子智能体（subagent）是处理特定类型任务的专用 AI 助手。当某个附带任务会用你之后不会再引用的搜索结果、日志或文件内容淹没主对话时，就可以使用一个子智能体：它在自己的上下文中完成这些工作，只返回摘要。如果你总是用同样的指令反复启动同一类工作单元，就定义一个自定义子智能体。

每个子智能体都在自己的上下文窗口中运行，拥有自定义系统提示词、特定的工具访问权限，并遵守你的[权限规则](https://code.claude.com/docs/en/permissions.md)。它也会发出自己的请求，这些请求计入与你主对话相同的[用量限制](https://code.claude.com/docs/en/costs.md#plan-usage-breakdown)。要查看子智能体如何节省上下文，打开[上下文窗口可视化](https://code.claude.com/docs/en/context-window.md)。

> [!NOTE]
>
> 子智能体在单个会话内工作。要并行运行许多独立会话并从一处监控它们，参见[后台智能体](https://code.claude.com/docs/en/agent-view.md)。对于彼此之间传递消息的独立会话，参见[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)。对于由 Claude 启动并监督的协同会话团队，参见[智能体团队](https://code.claude.com/docs/en/agent-teams.md)。

子智能体帮助你：

* **保留上下文**：把探索和实现留在主对话之外
* **强制约束**：限制子智能体可以使用的工具
* **复用配置**：用用户级子智能体跨项目复用
* **专精行为**：为特定领域使用聚焦的系统提示词
* **控制成本**：把任务路由到更快、成本更低的模型，如 Haiku

Claude 使用每个子智能体的描述来决定何时委派任务。创建子智能体时，写清描述，让 Claude 知道何时使用它。

这些描述会占用上下文，所以要写短。当你的子智能体（内置的除外）的描述合计超过 15,000 token 时，Claude Code 会在启动时[给出警告并显示总 token 数](https://code.claude.com/docs/en/errors.md#agent-descriptions-are-over-the-15000-token-limit)。精简子智能体的 `description` 字段，把细节移到每个子智能体的系统提示词里——系统提示词只在该子智能体运行时才加载。

## 内置子智能体

Claude Code 包含内置子智能体，Claude 会在合适时自动使用它们。每个都继承父对话的权限规则；大多数以受限的工具集运行。

Explore 和 Plan 启动时不带你的 CLAUDE.md 文件和 git 状态快照，以保持研究快速、低成本。要了解到达子智能体的内容的完整明细，参见[启动时加载什么](#what-loads-at-startup)。

> [tab] Explore
>
> 一个针对搜索和分析代码库优化的快速智能体。
>
> * **模型**：[父对话](#which-model-a-nested-subagent-runs-on)的模型。当父对话运行 Fable 时，Explore 是运行在 Opus 上还是留在 Fable，取决于你的接入方式。
>   * 使用 Claude 订阅、Anthropic Console 账号，或通过 `ANTHROPIC_BASE_URL` 访问的 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)时，Explore 运行在 [`opus` 别名](https://code.claude.com/docs/en/model-config#model-aliases)所解析到的 Opus 模型上。
>   * 在 Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry、[AWS 上的 Claude Platform](https://code.claude.com/docs/en/claude-platform-on-aws.md) 或 [Claude 应用网关](https://code.claude.com/docs/en/claude-apps-gateway) 上，Explore 留在 Fable。
> * **工具**：包括 Bash 和 MCP 工具；不包括 Edit、Write 和 NotebookEdit
> * **用途**：文件发现、代码搜索、代码库探索
>
> 名为 `Explore` 的[用户或项目子智能体](#choose-the-subagent-scope)会覆盖内置版本并保留它自己的 `model` 字段，因此可以定义一个带 `model: haiku` 的子智能体，让探索运行在成本更低的模型上。要把某一个模型强制应用到每个子智能体（包括 Explore），参见[让每个子智能体运行在同一个模型上](#run-every-subagent-on-one-model)。
>
> Claude 在需要搜索或理解代码库而不做更改时，会把任务委派给 Explore。这让探索结果留在主对话上下文之外。
>
> 调用 Explore 时，Claude 会指定详尽程度：**quick** 用于有针对性的查找，**medium** 用于均衡探索，**very thorough** 用于全面分析。

> [tab] Plan
>
> 一个在[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)中使用的智能体，用于在给出计划之前收集上下文。
>
> * **模型**：继承自[父对话](#which-model-a-nested-subagent-runs-on)，除非你设置了 `CLAUDE_CODE_SUBAGENT_MODEL` 并[把它强制应用到每个子智能体](#run-every-subagent-on-one-model)
> * **工具**：包括 Bash 和 MCP 工具；不包括 Edit、Write 和 NotebookEdit
> * **用途**：为制定计划做代码库研究
>
> 当你处于计划模式而 Claude 需要理解你的代码库时，它把研究委派给 Plan 子智能体，这样探索输出留在单独的上下文窗口中，而主对话保持只读。

> [tab] General-purpose
>
> 一个能力较强的智能体，用于既需要探索又需要行动的复杂多步任务。
>
> * **模型**：默认使用父对话的模型，遵循[模型顺序](#choose-a-model)
> * **工具**：[子智能体可用的](#available-tools)所有工具
> * **用途**：复杂研究、多步操作、代码修改
>
> Claude 在任务同时需要探索和修改、需要复杂推理来解读结果，或包含多个相互依赖的步骤时，会把任务委派给 general-purpose。

> [tab] 其他
>
> Claude Code 还包含用于特定任务的辅助智能体。
>
> | 智能体 | 模型 | Claude 何时使用它 |
> | :- | :- | :- |
> | claude | 没有自己的模型；Claude 把它作为子智能体启动时遵循[模型顺序](#choose-a-model) | 当任务不适合更专门的智能体时。一个拥有[子智能体可用的](#available-tools)所有工具的兜底智能体。它也是被派发的[后台会话](https://code.claude.com/docs/en/agent-view.md)的默认智能体；[它以哪种权限模式启动](https://code.claude.com/docs/en/agent-view.md#permission-mode-model-and-effort)取决于该会话是如何启动的 |
> | statusline-setup | Sonnet | 当你运行 `/statusline` 来配置状态栏时 |
> | claude-code-guide | Haiku | 当你询问 Claude Code 功能相关问题时 |
> | web-fetch | Haiku，或[无法使用 Haiku 时](https://code.claude.com/docs/en/tools-reference.md#which-model-the-web-fetch-subagent-runs-on)启动它的对话所用的模型 | 当 Claude 在[使用该子智能体的会话](https://code.claude.com/docs/en/tools-reference.md#web-fetch-subagent)中读取网页时 |

内置子智能体默认在交互式会话中注册。你可以用 deny 规则或环境变量限制它们：

* 要阻止某个特定的内置类型，按[禁用特定子智能体](#disable-specific-subagents)所示把它加入 `permissions.deny`。
* 要阻止 Claude 委派给任何子智能体，用 [`permissions.deny`](https://code.claude.com/docs/en/permissions#tool-specific-permission-rules) 拒绝 `Agent` 工具本身。
* 如果只想移除内置的 `Explore` 和 `Plan` 子智能体，设置 [`CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1`](https://code.claude.com/docs/en/env-vars)。此时 Claude 直接读取和探索文件，而不委派给它们。需要 Claude Code v2.1.198 或更高版本。
* 在[非交互模式](https://code.claude.com/docs/en/headless.md)和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 中，设置 [`CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1`](https://code.claude.com/docs/en/env-vars) 可移除所有内置类型，只提供你自己的。

当会话没有可作为回退的 `general-purpose` 子智能体时，省略 `subagent_type` 的 Agent 工具调用会以 [`subagent_type is required`](https://code.claude.com/docs/en/errors#subagent-type-is-required) 失败。

除这些内置子智能体外，你还可以创建自己的子智能体，配以自定义提示词、工具限制、权限模式、钩子和技能。

## 快速开始：创建你的第一个子智能体

子智能体是带 YAML 前置元数据的 Markdown 文件。要创建一个，可以让 Claude 替你写，或者[自己编写文件](#write-subagent-files)。

本演练创建一个用户级子智能体，用于审查代码并提出改进建议。

**1. 让 Claude 创建子智能体**

在 Claude Code 中，描述你想要的子智能体以及要保存到哪里：

```text wrap
Create a personal code-improver subagent in ~/.claude/agents/ that scans
files and suggests improvements for readability, performance, and best
practices. It should explain each issue, show the current code, and
provide an improved version. Make it read-only and have it use Sonnet.
```

（译注：意为「在 ~/.claude/agents/ 中创建一个个人用的 code-improver 子智能体，扫描文件并针对可读性、性能和最佳实践提出改进建议。它应解释每个问题、展示当前代码并给出改进后的版本。让它只读，并使用 Sonnet。」）

Claude 会写出文件，包含 `name`、`description`、`tools` 列表、`model` 和系统提示词。

**2. 审查文件**

打开 `~/.claude/agents/code-improver.md`，确认前置元数据与你要求的一致。结果如下：

```markdown
---
name: code-improver
description: Scans files and suggests improvements for readability, performance, and best practices. Use after writing or modifying code.
tools: Read, Grep, Glob
model: sonnet
---

You are a code improvement specialist. For each issue you find, explain
the problem, show the current code, and provide an improved version.
```

由于文件位于 `~/.claude/agents/`，该子智能体在你机器上的每个项目中都可用。如果只想把它限定在一个项目，就移到该项目的 `.claude/agents/` 目录。[选择子智能体作用域](#choose-the-subagent-scope)比较了这两种做法。

**3. 试用**

请 Claude 委派给新的子智能体：

```text wrap
Use the code-improver agent to suggest improvements in this project
```

（译注：意为「用 code-improver 智能体为这个项目提出改进建议」。）

Claude 会委派给你的新子智能体，它会扫描代码库并返回改进建议。在会话记录中，这次委派显示为一行工具调用，显示子智能体的名称，后面跟一个简短的任务描述，例如 `code-improver(Suggest code improvements)`。

如果 Claude 找不到新的子智能体，重启 Claude Code 再试。

现在你有了一个子智能体，可以在机器上的任何项目中使用它来分析代码库并提出改进建议。

> [!NOTE]
>
> 运行 `/agents` 会打印一条提示，让你请 Claude 或直接编辑 `.claude/agents/` 和 `~/.claude/agents/`。
> 在 Claude Code v2.1.197 及更早版本中，`/agents` 会打开一个交互式向导，其中有 **Running** 标签页（列出正在运行的子智能体）和 **Library** 标签页（用于创建、编辑和删除它们）。&#x20;

## 配置子智能体

子智能体的文件位置决定它对谁可用，它的前置元数据决定它能做什么。

### 选择子智能体作用域

按作用域把子智能体文件存放在不同位置。当多个子智能体同名时，Claude Code 使用优先级更高的位置中的那个。

| 位置 | 作用域 | 优先级 | 创建方式 |
| :- | :- | :- | :- |
| 托管设置 | 整个组织 | 1（最高） | 通过[托管设置](https://code.claude.com/docs/en/settings.md)部署 |
| `--agents` CLI 标志 | 当前会话 | 2 | 启动 Claude Code 时传入 JSON |
| `.claude/agents/` | 当前项目 | 3 | 请 Claude 创建，或手动创建文件 |
| `~/.claude/agents/` | 你的所有项目 | 4 | 请 Claude 创建，或手动创建文件 |
| 插件的 `agents/` 目录 | 启用该插件的地方 | 5（最低） | 随[插件](https://code.claude.com/docs/en/plugins/overview.md)安装 |

**项目子智能体**（`.claude/agents/`）适合特定于某个代码库的子智能体。把它们纳入版本控制，团队就可以协作使用和改进。

项目子智能体通过从当前工作目录向上遍历来发现，因此从那里到仓库根目录之间的每个 `.claude/agents/` 都会被扫描。当这些嵌套目录中有多个定义了同一个 `name` 时，Claude Code 使用离工作目录最近的定义。

当你用 `--add-dir` 或 `/add-dir` 添加目录时，Claude Code 也会加载它的 `.claude/agents/` 文件夹，与你的项目子智能体并列。关于还有哪些配置类型会从 `--add-dir` 加载，参见[额外目录](https://code.claude.com/docs/en/permissions.md#additional-directories-grant-file-access-not-configuration)。要在不使用 `--add-dir` 的情况下跨项目共享子智能体，使用 `~/.claude/agents/` 或一个[插件](https://code.claude.com/docs/en/plugins/overview.md)。

**用户子智能体**（`~/.claude/agents/`）是在你所有项目中都可用的个人子智能体。

Claude Code 会递归扫描 `.claude/agents/` 和 `~/.claude/agents/`，因此你可以把定义组织到子文件夹中，例如 `agents/review/` 或 `agents/research/`。子目录路径不影响子智能体的识别或调用方式，因为身份只来自 `name` 前置元数据字段。

> [!NOTE]
>
> 让 `name` 值在各子文件夹间保持唯一。如果同一个 `.claude/agents/` 目录下的两个文件声明了相同的名称，Claude Code 只加载其中一个。[`/doctor`](https://code.claude.com/docs/en/commands#all-commands) 设置检查会报告同一目录中同名的文件，并建议重命名或删除多余的，只留一个。

插件的 `agents/` 目录也会递归扫描。与项目和用户作用域不同，插件 `agents/` 目录内的子文件夹会成为[作用域标识符](#invoke-subagents-explicitly)的一部分：插件 `my-plugin` 中 `agents/review/security.md` 处的文件会注册为 `my-plugin:review:security`。

**CLI 定义的子智能体**在启动 Claude Code 时以 JSON 传入。它们只存在于该会话中，不保存到磁盘，因此适合快速测试或自动化脚本。你可以在一次 `--agents` 调用中定义多个子智能体：

> [tab] macOS、Linux、WSL
>
> ```bash
> claude --agents '{
>   "code-reviewer": {
>     "description": "Expert code reviewer. Use proactively after code changes.",
>     "prompt": "You are a senior code reviewer. Focus on code quality, security, and best practices.",
>     "tools": ["Read", "Grep", "Glob", "Bash"],
>     "model": "sonnet"
>   },
>   "debugger": {
>     "description": "Debugging specialist for errors and test failures.",
>     "prompt": "You are an expert debugger. Analyze errors, identify root causes, and provide fixes."
>   }
> }'
> ```

> [tab] Windows PowerShell
>
> ```powershell
> claude --agents @'
> {
>   "code-reviewer": {
>     "description": "Expert code reviewer. Use proactively after code changes.",
>     "prompt": "You are a senior code reviewer. Focus on code quality, security, and best practices.",
>     "tools": ["Read", "Grep", "Glob", "Bash"],
>     "model": "sonnet"
>   },
>   "debugger": {
>     "description": "Debugging specialist for errors and test failures.",
>     "prompt": "You are an expert debugger. Analyze errors, identify root causes, and provide fixes."
>   }
> }
> '@
> ```

在[非交互模式](https://code.claude.com/docs/en/headless.md)中，`--agents` 还接受一个 JSON 文件的路径，文件里存放同一个对象，用于命令行放不下的定义。例如，`claude -p --agents ./agents.json "Review my changes"` 会从该文件读取定义。在交互式会话中，Claude Code 会拒绝文件路径。文件形式需要 Claude Code v2.1.281 或更高版本。

JSON 里的每个顶级键是一个智能体的名称，其值是那个智能体的定义。名称不要以 `-` 开头。一个定义接受这些字段：

* **`prompt`**：智能体的系统提示词，相当于基于文件的子智能体中的 markdown 正文。`prompt` 可以为空。如果你用 `--agent` 把一个 `prompt` 为空、且没有 `memory` 字段的智能体选为会话的智能体，会话的系统提示词保持不变。空的 `prompt` 需要 Claude Code v2.1.281 或更高版本。
* **[前置元数据字段](#supported-frontmatter-fields)**：`description`、`tools`、`disallowedTools`、`model`、`permissionMode`、`mcpServers`、`hooks`、`maxTurns`、`autoCompactWindow`、`skills`、`initialPrompt`、`memory`、`effort`、`background`、`omitClaudeMd` 和 `isolation`。
* **被忽略的字段**：这里不接受 `color` 和 `experimental`，它们会被忽略而不是被拒绝。

关于 Claude Code 对无法加载的值如何处理，以及跳过该检查的标志和环境变量，参见 [`Invalid --agents configuration`](https://code.claude.com/docs/en/errors#invalid-agents-configuration)。

**托管子智能体**由组织管理员部署。把 markdown 文件放到[托管设置目录](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)内的 `.claude/agents/` 中，使用与项目和用户子智能体相同的前置元数据格式。同名时，托管定义优先于项目和用户子智能体。

**插件子智能体**来自你安装的[插件](https://code.claude.com/docs/en/plugins/overview.md)。它们与你的自定义子智能体一起自动加载，并以作用域名称出现在 @ 提及的候选列表中。创建插件子智能体的细节，参见[插件组件参考](https://code.claude.com/docs/en/plugins/components.md#agents)。

> [!NOTE]
>
> 出于安全原因，插件子智能体不支持 `hooks`、`mcpServers` 和 `permissionMode` 前置元数据字段。从插件加载智能体时，这些字段会被忽略。如果你需要它们，把智能体文件复制到 `.claude/agents/` 或 `~/.claude/agents/`。你也可以在 `settings.json` 或 `settings.local.json` 中向 [`permissions.allow`](https://code.claude.com/docs/en/settings-reference#permissions-allow) 添加规则，但这些规则作用于整个会话，而不只是该插件子智能体。
>
> 如果你是插件的作者，请改为把钩子放在插件的 [`hooks/hooks.json`](https://code.claude.com/docs/en/plugins/components#hooks) 中，把 MCP 服务器放在它的 [`.mcp.json`](https://code.claude.com/docs/en/plugins/components#mcp-servers) 中。它们在插件启用时生效，而不是只在子智能体内部生效。

你还可以把子智能体定义复用作[智能体团队](https://code.claude.com/docs/en/agent-teams.md)的队友：在请 Claude 启动队友时说出该子智能体类型，Claude Code 会把该定义的部分内容应用到它。[把子智能体定义用于队友](https://code.claude.com/docs/en/agent-teams.md#use-subagent-definitions-for-teammates)说明了每种显示模式下哪些作用域和哪些部分会生效。

### 编写子智能体文件

子智能体文件用 YAML 前置元数据做配置，后面是 Markdown 形式的系统提示词：

> [!NOTE]
>
> Claude Code 会监视 `~/.claude/agents/` 和 `.claude/agents/`。当你在磁盘上添加或编辑子智能体文件，或请 Claude 替你写一个时，Claude Code 会在几秒内检测到变化，下一次委派就会使用更新后的定义，无需重启。
>
> 有些情况仍然需要重启：
>
> * Claude Code 不监视用 `--add-dir` 或 `/add-dir` 添加的目录中的 `.claude/agents/`，因此在那里添加或编辑子智能体后，要重启才能加载变化。
> * 用 `--disable-slash-commands` 启动的会话完全不监视这些目录。

```markdown .claude/agents/code-reviewer.md
---
name: code-reviewer
description: Reviews code for quality and best practices
tools: Read, Glob, Grep
model: sonnet
---

You are a code reviewer. When invoked, analyze the code and provide
specific, actionable feedback on quality, security, and best practices.
```

前置元数据定义子智能体的元数据和配置。正文成为引导子智能体行为的系统提示词。子智能体收到这个系统提示词再加上工作目录等基本环境信息，而不是 Claude Code 的系统提示词。

在[非交互模式](https://code.claude.com/docs/en/headless.md)中，传入 [`--append-subagent-system-prompt`](https://code.claude.com/docs/en/cli-reference#cli-flags) 可把你的文本追加到每个子智能体系统提示词的末尾（包括嵌套子智能体），但[分叉的子智能体](#fork-the-current-conversation)除外，它复用对话自身的提示词。需要 Claude Code v2.1.205 或更高版本。如果你的文本太长，无法在命令行传入，就把它保存到文件，并改用 `--append-subagent-system-prompt-file` 传入路径。文件标志需要 Claude Code v2.1.261 或更高版本。

子智能体从主对话当前的工作目录开始。在子智能体内部，`cd` 命令不会在 Bash 或 PowerShell 工具调用之间保持，也不影响主对话的工作目录。如果要给子智能体一份仓库的隔离副本，设置 [`isolation: worktree`](#supported-frontmatter-fields)。

带有 `isolation: worktree` 的子智能体在其 worktree 内运行它的 Bash 和 PowerShell 命令。如果一个命令的工作目录解析到你的主检出（例如因为子智能体运行期间该 worktree 目录被删除了），该命令会以错误失败。

这项工作目录检查覆盖包含你启动 Claude Code 所在目录的整个仓库。当你的会话本身运行在某个链接的 [worktree](https://code.claude.com/docs/en/worktrees.md) 中时，该检查也覆盖这个 worktree 所链接的主检出。

对于 Bash 命令，Claude Code 还从两方面检查命令本身：

* 它会阻止把 git 重定向到主检出的命令。
* 当它无法从命令文本确认命令运行的所有 git 都留在 worktree 内时（例如命令名是在运行时计算出来的），它会拒绝该命令。

重定向途径和形式规则列在 [Claude Code 如何强制隔离](https://code.claude.com/docs/en/worktrees.md#how-claude-code-enforces-isolation)下。PowerShell 命令只做工作目录检查。

[Monitor](https://code.claude.com/docs/en/tools-reference.md#monitor-tool) 命令与 Bash 命令经过相同的工作目录和命令内容检查。

当主对话本身在 worktree 中隔离运行时，Claude Code 会把同样的检查应用到该会话以及它启动的每个子智能体，包括没有 `isolation: worktree` 的子智能体；参见 [Claude Code 如何强制隔离](https://code.claude.com/docs/en/worktrees.md#how-claude-code-enforces-isolation)。

### 前置元数据参考

在文件顶部 `---` 标记之间用 YAML [前置元数据](https://code.claude.com/docs/en/glossary.md#frontmatter)配置子智能体，并在闭合的 `---` 之后把它的系统提示词写成 Markdown。只有 `name` 和 `description` 是必需的。

多词字段名使用驼峰写法，例如 `maxTurns` 和 `disallowedTools`，并且必须与表格完全一致：Claude Code 会忽略它不认识的字段而不报错。

* 要找出已加载子智能体中拼错的字段，在你的 shell 中运行 [`claude --debug`](https://code.claude.com/docs/en/cli-reference#cli-flags)，并在 `~/.claude/debug/<session-id>.txt` 的调试日志中搜索 `does not recognize or apply`。调试日志会列出子智能体文件中 Claude Code 不认识的至多五个顶级字段，当有接近的受支持字段时还会给出可能的预期名称。需要 Claude Code v2.1.296 或更高版本。
* 要查明子智能体文件为什么没有加载，参见[Claude Code 跳过的子智能体文件](#subagent-files-claude-code-skips)。

| 字段 | 必需 | 说明 |
| :- | :- | :- |
| `name` | 是 | 唯一标识符，最多 256 个字符，例如 `code-reviewer` 或 `reviewer-v2`。[钩子](https://code.claude.com/docs/en/hooks.md#subagentstart)以 `agent_type` 收到这个值。文件名不必匹配。名称不能包含 `:`，它保留给[插件作用域标识符](https://code.claude.com/docs/en/plugins/overview.md)，例如 `my-plugin:reviewer` |
| `description` | 是 | Claude 应在何时委派给这个子智能体 |
| `tools` | 否 | 子智能体可用的[工具](#available-tools)，写成逗号分隔的字符串（如 `Read, Grep, Bash`）或 YAML 列表。省略时继承所有可供子智能体使用的工具。如果列表中没有一项能解析为工具，子智能体通常会[启动失败](https://code.claude.com/docs/en/errors.md#agent-would-be-spawned-with-zero-tools)，错误信息会列出这些条目。要把技能预加载到上下文中，使用 `skills` 字段，而不是在这里列出 `Skill` |
| `disallowedTools` | 否 | 要拒绝的工具，从继承或指定的列表中移除。格式与 `tools` 相同。带说明符的条目（如 `Bash(git push *)`）仍会[移除整个工具](#restrict-which-tools-a-subagent-can-use) |
| `model` | 否 | 要使用的[模型](#choose-a-model)：`sonnet`、`opus`、`haiku`、`fable`、完整模型 ID（如 `claude-opus-5-5`）或 `inherit`。省略时，Claude Code 按[子智能体模型顺序](#choose-a-model)选择模型 |
| `permissionMode` | 否 | [权限模式](#permission-modes)：`default`、`acceptEdits`、`auto`、`dontAsk`、`bypassPermissions`、`plan`，或作为 `default` 别名的 `manual`。对[插件子智能体](#choose-the-subagent-scope)忽略 |
| `maxTurns` | 否 | 子智能体停止前最大的智能体轮数。当子智能体达到上限时，Claude Code 返回标记为部分完成的输出，Claude 可以[恢复它](#resume-subagents)以继续。部分完成标记需要 Claude Code v2.1.246 或更高版本 |
| `autoCompactWindow` | 否 | 把这个子智能体的[自动压缩窗口](#subagent-auto-compact-window)降低到 `100000` 或更多的 token 数。需要 Claude Code v2.1.296 或更高版本 |
| `skills` | 否 | 启动时要预加载到子智能体上下文中的[技能](https://code.claude.com/docs/en/skills.md)。注入的是完整技能内容，而不只是描述。子智能体仍可通过 Skill 工具调用未列出的项目、用户和插件技能 |
| `mcpServers` | 否 | 要添加到该子智能体所继承服务器中的 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)。每一项要么是已配置服务器的名称，如 `"slack"`，要么是以服务器名为键、以完整 [MCP 服务器配置](https://code.claude.com/docs/en/mcp.md#installing-mcp-servers)为值的内联定义。对[插件子智能体](#choose-the-subagent-scope)忽略 |
| `hooks` | 否 | 限定于该子智能体的[生命周期钩子](#define-hooks-for-subagents)。对[插件子智能体](#choose-the-subagent-scope)忽略 |
| `memory` | 否 | [持久记忆作用域](#enable-persistent-memory)：`user`、`project` 或 `local`。启用跨会话学习 |
| `background` | 否 | 设为 `true` 可让该子智能体即使 Claude 请求等待也留在后台。默认情况下，Claude 从主对话启动的自定义子智能体已经[在后台启动](#run-subagents-in-foreground-or-background) |
| `omitClaudeMd` | 否 | 设为 `true` 可让该子智能体的[初始上下文](#what-loads-at-startup)中不带用户、项目和本地 CLAUDE.md 文件；[托管策略文件](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)仍会加载，[托管子智能体](#choose-the-subagent-scope)除外。适用于完全从委派提示词中获取所需一切的子智能体。当智能体通过 `--agent` 或 `agent` 设置作为主会话智能体运行时忽略。需要 Claude Code v2.1.271 或更高版本 |
| `effort` | 否 | 该子智能体活动时的努力级别。覆盖会话的努力级别，但不覆盖 [`CLAUDE_CODE_EFFORT_LEVEL`](https://code.claude.com/docs/en/env-vars#variables) 环境变量。选项：`low`、`medium`、`high`、`xhigh`、`max`；可用级别取决于模型。参见[选择努力级别](#choose-an-effort-level) |
| `isolation` | 否 | 设为 `worktree` 可在临时 [git worktree](https://code.claude.com/docs/en/worktrees.md) 中运行子智能体，给它一份仓库的隔离副本。默认情况下，副本从你的[默认分支](https://code.claude.com/docs/en/worktrees.md#choose-the-base-branch)分叉，而不是父会话的 `HEAD`。如果子智能体没有做任何更改，Claude Code [可以移除该 worktree](https://code.claude.com/docs/en/worktrees.md#isolate-subagents-with-worktrees) |
| `color` | 否 | 子智能体在任务列表和会话记录中的显示颜色。接受 `red`、`blue`、`green`、`yellow`、`purple`、`orange`、`pink` 或 `cyan` |
| `initialPrompt` | 否 | 当该智能体作为主会话智能体运行（通过 `--agent` 或 `agent` 设置）时，作为第一个用户轮次自动提交。[命令](https://code.claude.com/docs/en/commands.md)和[技能](https://code.claude.com/docs/en/skills.md)会被处理。前置到任何用户提供的提示词之前。对[插件子智能体](#choose-the-subagent-scope)忽略 |
| `experimental` | 否 | 实验性选项的映射。把它的 `cacheTtl` 键设为 `5m` 或 `1h`，可为该子智能体的请求选择[提示词缓存生存时间](https://code.claude.com/docs/en/prompt-caching.md#choose-the-ttl-yourself)，在前置元数据于[缓存生存时间优先级](https://code.claude.com/docs/en/prompt-caching.md#choose-the-ttl-yourself)中所处的位置生效。Claude Code 会忽略其他任何值，在你的 Claude 订阅正在使用用量额度时忽略 `1h`，并且只从子智能体文件中读取该字段。需要 Claude Code v2.1.248 或更高版本 |

把 `cacheTtl` 写在 `experimental` 映射内部，而不是前置元数据的顶层。

```yaml
---
name: repo-auditor
description: Audits a large repository and reports what it finds
experimental:
  cacheTtl: 1h
---
```

#### Claude Code 跳过的子智能体文件

当前置元数据存在以下任何问题时，Claude Code 会跳过项目、用户或托管 `agents` 目录中的文件，或用 `--add-dir` 添加的目录下的文件：

* **没有 `name`**：Claude Code 把该文件当作放在智能体旁边保存的文档。
* **开头的 `---` 不在文件第一行**：Claude Code 认为该文件没有前置元数据，把它当作文档。
* **`name` 以 `-` 开头、包含 `:` 或超过 256 个字符**：Claude Code 跳过该文件并把错误写入调试日志。
* **有 `name` 但没有 `description`**：Claude Code 跳过该文件并把原因写入调试日志。
* **YAML 无法解析**：Claude Code 从该文件读不到任何字段，跳过它，并把解析错误写入调试日志。

要查看调试日志，用 `--debug` 运行 Claude Code。

[插件子智能体](https://code.claude.com/docs/en/plugins/components.md#agents)即使前置元数据没有 `name` 或无法解析，仍会以其文件名加载。

##### 在会话前检查 `agents` 目录

要找出 `agents` 目录中前置元数据无法解析的文件，对该目录运行 `claude plugin validate`，例如 `.claude/agents` 或 `~/.claude/agents`。Claude Code 只检查[你指定的那个目录](https://code.claude.com/docs/en/plugins/cli-reference.md#validate-a-directory)，并且不会标记前置元数据能解析但没有 `name` 的文件。

### 选择模型

默认情况下，你定义的子智能体与启动它的对话运行在同一个模型上。要自己选择模型，把其定义中的 [`model`](#supported-frontmatter-fields) 字段设为以下值之一：

* **模型别名**：`sonnet`、`opus`、`haiku` 或 `fable`
* **完整模型 ID**：[`--model`](https://code.claude.com/docs/en/cli-reference#cli-flags) 标志接受的值，例如 `claude-opus-5-5` 或 `claude-sonnet-5`
* **`inherit`**：主对话的模型；对[嵌套子智能体](#which-model-a-nested-subagent-runs-on)，则是启动它的子智能体的模型

当多个来源设置模型时，Claude Code 按以下顺序使用第一个：

1. 每次调用的 `model` 参数，Claude 可以在启动子智能体时传入。在 Agent 工具调用中，该参数接受模型别名，而不是完整模型 ID 或 `inherit`。
2. 子智能体定义中的 `model` 字段，包括 `inherit`
3. [`CLAUDE_CODE_SUBAGENT_MODEL`](https://code.claude.com/docs/en/model-config#environment-variables) 环境变量
4. 主对话的模型；对嵌套子智能体，则是启动它的子智能体的模型

如果 Claude 传入的是别名，子智能体在[恢复或收到后续消息](#resume-subagents)时保留该别名。如果已安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md)在其 [`agent.spawn`](https://code.claude.com/docs/en/plugins/mods/reference#subagents) 钩子中设置了模型，Claude Code 会用该模型代替每次调用的参数。

单独设置 `CLAUDE_CODE_SUBAGENT_MODEL` 不会改变内置 Explore 和 Plan 子智能体运行的模型。要更改，参见[让每个子智能体运行在同一个模型上](#run-every-subagent-on-one-model)。

#### 嵌套子智能体运行在哪个模型上

默认情况下，你定义的[嵌套子智能体](#let-subagents-spawn-their-own-subagents)运行在其父级（启动它的子智能体）的模型上。要让嵌套子智能体运行在另一个模型上，把它的 `model` 字段设为那个模型。

例如，假设你的主对话运行在 Opus 上，并启动一个运行在 Haiku 上的 reviewer 子智能体。默认情况下，当 reviewer 启动以下子智能体时，它们运行在 Haiku 上：

* `model: inherit` 或没有 `model` 字段的子智能体
* 内置的 Explore、Plan 和 general-purpose 子智能体
* 一个 [fork](#fork-the-current-conversation)

#### 检查子智能体的模型

要检查子智能体运行在哪个模型上，运行 [`/tasks`](https://code.claude.com/docs/en/commands)。Claude Code 会在子智能体那一行标出模型，并加上为该子智能体设置的[努力级别](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)（如果有）。需要 Claude Code v2.1.242 或更高版本。

#### 让每个子智能体运行在同一个模型上

要把同一个模型应用到每个子智能体、[队友](https://code.claude.com/docs/en/agent-teams.md#specify-teammates-and-models)和[工作流智能体](https://code.claude.com/docs/en/workflows.md)，把 `CLAUDE_CODE_SUBAGENT_MODEL` 设为该模型，并把 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` 设为 `1`。需要 Claude Code v2.1.257 或更高版本。

例如，要让每个子智能体运行在 Haiku 上，在[设置文件](https://code.claude.com/docs/en/settings.md)的 `env` 块中设置这两个变量：

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1"
  }
}
```

要确认设置已生效，在子智能体运行时运行 [`/tasks`](https://code.claude.com/docs/en/commands)。子智能体的那一行会显示它运行的模型。

当 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` [开启](https://code.claude.com/docs/en/env-vars.md)时，Claude Code 忽略子智能体定义中的 `model` 字段，Claude 也无法在启动子智能体时传入模型。以下子智能体仍然运行在父对话的模型上：

* 一个 [fork](#fork-the-current-conversation)
* 带 `model: inherit` 的[在子智能体中运行的技能](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent)

如果只设置 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`，子智能体运行在主对话的模型上，例外是内置 Explore 子智能体运行在[内置子智能体下为它列出的模型](#built-in-subagents)上。

#### 模型别名选择哪个版本

默认情况下，带模型别名的子智能体运行在[该别名指向的版本](https://code.claude.com/docs/en/model-config.md#model-aliases)上。对于 `model` 字段或每次调用参数中的家族别名（如 `opus`），子智能体在两种情况下运行在父对话的模型上：

* **同一家族**：例如，如果你的主对话运行在 `claude-opus-4-7` 上，带 `model: opus` 的子智能体也运行在该版本上。要运行另一个版本，在 `model` 字段中设置完整模型 ID。
* **未知家族**：Claude Code 无法判断父模型的家族，例如遇到它[无法查询](https://code.claude.com/docs/en/amazon-bedrock.md#iam-configuration)的 Amazon Bedrock ARN。这种情况只适用于[非 Anthropic API 的提供方](https://code.claude.com/docs/en/third-party-integrations.md)上的 `opus` 别名。要选择 Opus 版本，设置 [`ANTHROPIC_DEFAULT_OPUS_MODEL`](https://code.claude.com/docs/en/model-config#environment-variables)。

#### 允许列表阻止子智能体模型时

如果设置中的 [`availableModels`](https://code.claude.com/docs/en/model-config#restrict-model-selection) 允许列表阻止了为某个子智能体（[`web-fetch`](https://code.claude.com/docs/en/tools-reference#which-model-the-web-fetch-subagent-runs-on) 除外）设置的模型，子智能体按以下顺序运行在第一个适用项上：

1. 对被阻止的家族别名，在该家族中运行最新的被允许版本，适用于[支持这种替换的提供方](https://code.claude.com/docs/en/model-config.md#restrict-model-selection)
2. `CLAUDE_CODE_SUBAGENT_MODEL` 中的模型（如果你设置了它），遵循这些相同的规则
3. 主对话的模型；对嵌套子智能体，则是启动它的子智能体的模型

对于交互式会话中的顶层子智能体，会有一条警告指出请求的模型及其替代者。要运行某个特定模型，把被阻止的值改为允许列表许可的值。

### 子智能体中的扩展思考

子智能体继承你主对话的[扩展思考](https://code.claude.com/docs/en/model-config.md#extended-thinking)配置。没有针对单个子智能体的思考设置。

### 选择努力级别

要以子智能体自己的[努力级别](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)运行它，在其定义中设置 [`effort`](#supported-frontmatter-fields) 字段。

当你请 Claude 以特定努力级别运行一个非 fork 子智能体时，它还可以为那次调用传入 `effort` 参数。该参数覆盖 `effort` 字段，并在子智能体[恢复](#resume-subagents)时保持生效。[`CLAUDE_CODE_EFFORT_LEVEL`](https://code.claude.com/docs/en/env-vars#variables) 环境变量优先于两者。每次调用的参数需要 Claude Code v2.1.292 或更高版本。

#### 子智能体没有 `effort` 字段或参数时

非 fork、非 fork 技能、非[队友](#subagent-names)的子智能体，按以下第一个适用于它的项运行：

1. `CLAUDE_CODE_EFFORT_LEVEL` 中的级别（如果你设置了它）
2. 为[启动它的子智能体](#let-subagents-spawn-their-own-subagents)设置的 `effort`，或仅为当前轮次设置的级别，例如[技能的努力级别](https://code.claude.com/docs/en/skills#frontmatter-reference)
3. [`CLAUDE_CODE_SUBAGENT_EFFORT`](https://code.claude.com/docs/en/env-vars#variables) 中的级别（如果你设置了它）

以上都没有时，运行在主对话模型上的子智能体使用你在会话中选择的级别（例如用 `/effort`），或用 `--effort` 设置的级别。在另一个模型上，[该级别不适用](https://code.claude.com/docs/en/model-config.md#effort-level-of-subagents-and-teammates)。要选择它的级别，设置 `effort` 字段。

### 控制子智能体能力

你可以通过工具访问、权限模式和条件规则来控制子智能体能做什么。

#### 可用工具

子智能体继承主对话中可用的[内置工具](https://code.claude.com/docs/en/tools-reference.md)和 MCP 工具，并受两个过滤器收窄。第一个过滤器从每个子智能体中移除一小组工具。第二个过滤器缩减在[后台](#run-subagents-in-foreground-or-background)运行的子智能体的内置工具集，而后台运行是默认情况。

在 macOS、Linux 和 WSL 上，当主对话没有 Glob 和 Grep 工具时，子智能体也可以收到它们，如 [Glob 工具行为](https://code.claude.com/docs/en/tools-reference.md#glob-tool-behavior)所述。[Fork](#fork-the-current-conversation) 跳过这两个过滤器，收到其父对话精确的工具池。第一个过滤器移除以下工具，即使它们列在 `tools` 字段中：

* `Agent`，当子智能体处于[深度上限](#let-subagents-spawn-their-own-subagents)时；在 [fork](#fork-the-current-conversation) 中该工具仍会列出，但会返回错误而不是启动子智能体
* `AskUserQuestion`
* `EndConversation`，它只能结束主对话；参见 [EndConversation 工具行为](https://code.claude.com/docs/en/tools-reference.md#endconversation-tool-behavior)
* `EnterPlanMode`
* `ExitPlanMode`，除非子智能体的 [`permissionMode`](#permission-modes) 是 `plan`
* `propose_skills`
* `ScheduleWakeup`
* `WaitForMcpServers`
* `Workflow`

第二个过滤器适用于在后台运行的子智能体。无论子智能体在哪里运行，`Agent` 和 `ExitPlanMode` 都遵循第一个过滤器的条件。后台子智能体保留所有 MCP 工具，以及 [`SubagentHandback`](https://code.claude.com/docs/en/tools-reference)（如果它通过该工具汇报）。它还保留 `Read`、`Grep`、`Glob`、`LSP`、`Bash`、`PowerShell`、`Edit`、`Write`、`NotebookEdit`、`WebFetch`、`WebSearch`、`TodoWrite`、`Skill`、`ToolSearch`、`EnterWorktree`、`ExitWorktree`、`Monitor`、`TaskStop`、`SendMessage`、`Artifact`、`ListPlugins`、`ListSkills`、`SearchPlugins`、`SearchSkills` 和 `REPL`。

不要依赖后台子智能体中的其他内置工具：无论它们是继承来的还是列在 `tools` 字段中，Claude Code 都会移除其中大部分。除非这会让 `tools` 列表[解析为空](https://code.claude.com/docs/en/errors.md#agent-would-be-spawned-with-zero-tools)，移除不会报错。

在 v2.1.280 之前，后台子智能体无法使用 `LSP`。

[`ListAgents`](https://code.claude.com/docs/en/cross-session-messaging) 像其他内置工具一样遵循这些过滤器：启用跨会话消息的会话中，前台子智能体继承它，后台子智能体不保留它。

[智能体团队](https://code.claude.com/docs/en/agent-teams.md)中的队友还额外保留任务工具和 cron 工具：`TaskCreate`、`TaskGet`、`TaskList`、`TaskUpdate`、`CronCreate`、`CronDelete` 和 `CronList`。在[没有 Task 工具的会话](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)中，即使子智能体运行不同的模型，Claude Code 也不会向子智能体提供任务工具。进程内队友也以同样方式遵循你的会话。要了解分屏队友是否有任务工具，参见 [Task 工具可用性](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)。

> [!NOTE]
>
> 在 Claude 通过内置 [`web-fetch` 子智能体](https://code.claude.com/docs/en/tools-reference#web-fetch-subagent)读取网页的会话中，主对话没有自己的 `WebFetch` 工具，[fork](#fork-the-current-conversation) 和[队友](https://code.claude.com/docs/en/agent-teams.md)也没有。Claude 用 Agent 工具启动的其他子智能体仍可自行调用 `WebFetch`。

#### 限制子智能体可用的工具

要限制工具，用 `tools` 字段作为允许列表，或用 `disallowedTools` 字段作为拒绝列表。如果两者都设置，先应用 `disallowedTools`，再在剩余的池中解析 `tools`。同时列在两者中的工具会被移除。

这个示例用 `tools` 只允许 Read、Grep、Glob 和 Bash。子智能体仍可通过 Bash 更改文件：

```yaml
---
name: safe-researcher
description: Research agent with restricted capabilities
tools: Read, Grep, Glob, Bash
---
```

这个示例用 `disallowedTools` 继承子智能体的工具池，但排除 Write 和 Edit。子智能体保留 Bash、MCP 工具以及池中的其余工具：

```yaml
---
name: no-writes
description: Inherits the available tools except file writes
disallowedTools: Write, Edit
---
```

当 `tools` 列表中没有一项能解析为工具时（例如每一项都拼错，或命名了子智能体不可用的工具），Claude Code 通常会拒绝启动子智能体，Agent 工具返回一个错误并列出无法解析的条目；消息内容以及如何修正每个条目，参见 [Agent would be spawned with zero tools](https://code.claude.com/docs/en/errors.md#agent-would-be-spawned-with-zero-tools)。

`tools` 和 `disallowedTools` 字段也接受针对整个 MCP 服务器的条目：

| 目标 | 字段 | 示例条目 |
| :- | :- | :- |
| 给子智能体某个服务器的所有工具 | `tools` | `mcp__github__*` |
| 不提供某个服务器的工具 | `disallowedTools` | `mcp__github` 或 `mcp__github__*` |
| 不提供任何服务器的所有 MCP 工具 | `disallowedTools` | `mcp__*` |

这个示例移除 `github` MCP 服务器的所有工具，同时保留其他服务器的工具和子智能体池中的内置工具：

```yaml
---
name: local-only
description: Inherits every tool except those from the github MCP server
disallowedTools: mcp__github
---
```

带说明符的 `disallowedTools` 条目（如 `Bash(git push *)`）仍会从子智能体中移除整个工具，而不只是匹配的命令。要保留 Bash 并阻止特定命令，在设置的 `permissions.deny` 中添加 [Bash 拒绝规则](https://code.claude.com/docs/en/permissions.md#bash)，如 `Bash(git push *)`。该规则适用于主对话和子智能体。

##### 名称包含双下划线的 MCP 服务器

如果子智能体没有从名称包含 `__` 的 MCP 服务器（如 `reports__v2`）获得任何工具，检查该子智能体的 `mcp__` 条目：

* **在 `tools` 中**：写 `mcp__` 加上[服务器的完整名称](https://code.claude.com/docs/en/permissions.md#mcp)再加 `__*`，如 `mcp__reports__v2__*`。没有末尾的 `__*`，`mcp__reports__v2` 匹配不到该服务器的任何工具。
* **在 `disallowedTools` 中**：查找 `mcp__reports` 或 `mcp__reports__*`，这些是屏蔽名为 `reports` 的服务器的条目。任一条目都会让子智能体同样失去所有 `reports__v2` 工具，因为这些工具名也以 `mcp__reports__` 开头。要只屏蔽 `reports` 服务器的工具，改为逐个列出它们，如 `mcp__reports__run_query`。

#### 限制可以启动哪些子智能体

当智能体通过 `claude --agent` 作为主线程运行时，它可以用 Agent 工具启动子智能体。要限制它可以启动的子智能体类型，在 `tools` 字段中使用 `Agent(agent_type)` 语法。

> [!NOTE]
>
> 在 2.1.63 版本中，Task 工具被重命名为 Agent。设置和智能体定义中已有的 `Task(...)` 引用仍可作为别名使用。

```yaml
---
name: coordinator
description: Coordinates work across specialized agents
tools: Agent(worker, researcher), Read, Bash
---
```

这是一个允许列表：只有 `worker` 和 `researcher` 子智能体可以被启动。如果该智能体尝试启动任何其他类型，请求会失败，并且该智能体在其提示词中只能看到允许的类型。要在允许所有其他智能体的同时阻止特定智能体，改用 [`permissions.deny`](#disable-specific-subagents)。

要允许不受限制地启动任何子智能体，使用不带括号的 `Agent`：

```yaml
tools: Agent, Read, Bash
```

如果你在 `tools` 列表中完全省略 `Agent`，该智能体无法用 Agent 工具启动任何子智能体。

`Agent(agent_type)` 允许列表语法只适用于通过 `claude --agent` 作为主线程运行的智能体。在子智能体定义中，在 `tools` 中列出 `Agent` 可让该子智能体在[深度上限](#let-subagents-spawn-their-own-subagents)允许时启动自己的子智能体，但括号内的任何类型列表都会被忽略。

#### 把 MCP 服务器限定到子智能体

用 `mcpServers` 字段让子智能体访问主对话中不可用的 [MCP](https://code.claude.com/docs/en/mcp.md) 服务器。这里定义的内联服务器在子智能体启动时连接（受[智能体文件所在文件夹的信任规则](#inline-server-trust)约束），在最后一个使用它们的智能体结束时断开。字符串引用共享父会话的连接。

> [!NOTE]
>
> `mcpServers` 字段在智能体文件可以运行的两种上下文中都适用：
>
> * 作为子智能体，通过 Agent 工具或 @ 提及启动
> * 作为主会话，通过 [`--agent`](#invoke-subagents-explicitly) 或 `agent` 设置启动
>
> 当该智能体是主会话时，内联服务器定义在启动时连接，与来自 [`.mcp.json`](https://code.claude.com/docs/en/mcp) 和设置文件的服务器并列，遵循相同的[智能体文件所在文件夹的信任规则](#inline-server-trust)。在 `/mcp` 中，你以前用过的远程（HTTP 或 SSE）服务器可能显示 [`cached` 状态](https://code.claude.com/docs/en/mcp#managing-your-servers)；Claude 首次调用它的某个工具时，Claude Code 才会连接它。

列表中的每一项要么是内联服务器定义，要么是引用你会话中已配置的 MCP 服务器的字符串：

```yaml
---
name: browser-tester
description: Tests features in a real browser using Playwright
mcpServers:
  # Inline definition: scoped to this subagent only
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
  # Reference by name: reuses an already-configured server
  - github
---

Use the Playwright tools to navigate, screenshot, and interact with pages.
```

内联定义使用与 `.mcp.json` 服务器条目相同的 schema，以服务器名为键，支持 `stdio`、`http`、`sse` 和 `ws` 类型。

要完全让某个 MCP 服务器不进主对话、避免它的工具描述在那里占用上下文，就把它在这里内联定义，而不是放在 `.mcp.json` 中。

适用于主会话的 MCP 限制也覆盖子智能体前置元数据中声明的服务器：

* [`--strict-mcp-config`](https://code.claude.com/docs/en/cli-reference) 和 [`--bare`](https://code.claude.com/docs/en/cli-reference)
* [企业托管 MCP 配置](https://code.claude.com/docs/en/managed-mcp.md)
* [`allowedMcpServers` 和 `deniedMcpServers` 策略](https://code.claude.com/docs/en/managed-mcp#policy-based-control-with-allowlists-and-denylists)

当其中某项阻止某个服务器时，Claude Code 跳过它，并显示一条警告，指出被阻止的服务器。

托管设置限制适用于每个子智能体，无论它是如何定义的。`--strict-mcp-config` 不会过滤你通过 `--agents` 或 SDK `agents` 选项内联传入的服务器，因为这些是调用方的显式输入。

#### 内联 MCP 服务器需要信任

Claude Code 只在你[信任智能体文件来源的文件夹](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)之后，才从项目的 `.claude/agents/` 目录或 `--add-dir` 目录的 `.claude/agents/` 中的智能体文件加载[内联 MCP 服务器](#scope-mcp-servers-to-a-subagent)。在 v2.1.238 之前，Claude Code 加载这些服务器时不检查信任。

* **不算数的信任**：父文件夹的信任，以及 `-p` 或 SDK 会话对[设置文件中的钩子](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)自动获得的信任
* **在此之前**：Claude Code 跳过该智能体文件中的每个内联服务器，并把 `~/.claude.json` 所需的精确 `projects["<path>"].hasTrustDialogAccepted` 键写入调试日志
* **`--add-dir` 目录**：位于你受信任工作区仓库之外的目录需要自己的信任条目，因为它的 `.claude/agents/` 文件不继承你工作区的信任

Claude Code 在不检查智能体文件来源文件夹信任的情况下加载两类服务器：

* 引用你已配置服务器的名称
* 来自 `~/.claude/agents/` 的智能体文件中的内联服务器，来自你用 `--agents` 或 SDK `agents` 选项传入的文件中的内联服务器，或来自托管设置提供的文件中的内联服务器

#### 权限模式

设置 `permissionMode` 来选择子智能体运行的权限模式。使用模式的配置值，因此手动模式是 `default`。如果不设置，子智能体继承主对话的[权限模式](https://code.claude.com/docs/en/permission-modes.md)。

主对话的权限模式决定 Claude Code 是否使用你设置的值：

* 当主对话处于 `bypassPermissions`、`acceptEdits` 或[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)时，你的子智能体运行在同一模式下，Claude Code 忽略你设置的 `permissionMode`。

  在自动模式下，分类器用主对话的阻止规则和允许规则评估子智能体的工具调用。当 Claude 用 Agent 工具启动的子智能体完成时，分类器还会在报告交付之前审查它的工作和最终报告。这项审查针对的是除[智能体团队](https://code.claude.com/docs/en/agent-teams.md)队友之外的子智能体。参见[自动模式如何处理子智能体](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)。

  如果主对话处于 `bypassPermissions` 时子智能体请求权限，检查它的工具调用是否属于[没有模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)。
* 当主对话处于 `plan` 模式时，无论你设置哪个 `permissionMode`，子智能体都留在计划模式，除非它作为[智能体团队队友](#subagent-names)在[智能体团队规则](https://code.claude.com/docs/en/agent-teams.md#have-teammates-plan-before-implementing)下运行。如果你设置了 `dontAsk`，子智能体也不会提示你：计划模式会请求你批准的操作反而会被拒绝。
* 当主对话处于 `default` 或 `dontAsk` 模式时，子智能体运行在你设置的权限模式下。在以下情况下，它改为保持主对话的权限模式：
  * 你设置了 `bypassPermissions`。`bypassPermissions` 例外需要 Claude Code v2.1.267 或更高版本。
  * 你设置了 `auto` 而[自动模式对子智能体不可用](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)，例如设置文件设置了 [`disableAutoMode`](https://code.claude.com/docs/en/settings-reference#disableautomode)，或子智能体的模型不支持自动模式。

`permissionMode` 接受这些值，以及作为 `default` 别名的 `manual`：

| 模式 | 行为 |
| :- | :- |
| `default` | 手动模式：请求权限 |
| `acceptEdits` | 自动接受工作目录或 `additionalDirectories` 中路径的文件编辑和常见文件系统命令 |
| `auto` | [自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)：后台分类器审查命令和受保护目录的写入 |
| `dontAsk` | 自动拒绝会触发提示的调用，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md)仍可批准[其中一些调用](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。显式允许的工具仍然可用。`AskUserQuestion`、标记为 [`requiresUserInteraction`](https://code.claude.com/docs/en/mcp#require-approval-for-a-specific-tool) 的 MCP 工具、[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)，以及在[你的组织设为 `ask`](https://code.claude.com/docs/en/mcp#organization-controls-on-connector-tools)（且该设置能到达 Claude Code）的会话中的连接器工具，即使你已允许也会被拒绝 |
| `bypassPermissions` | [跳过权限提示](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)。只有主对话处于此模式时，子智能体才在此模式下运行 |
| `plan` | 计划模式（只读探索） |

#### 把技能预加载到子智能体

用 `skills` 字段在启动时把技能内容注入子智能体的上下文。这给子智能体领域知识，而无需它在执行期间自行发现和加载技能。

```yaml
---
name: api-developer
description: Implement API endpoints following team conventions
skills:
  - api-conventions
  - error-handling-patterns
---

Implement API endpoints. Follow the conventions and patterns from the preloaded skills.
```

每个列出的技能的完整内容会在启动时注入子智能体上下文，最多取列表中前 32 个不同名称。该字段控制预加载哪些技能，而不是子智能体能访问哪些技能：没有该字段，子智能体在执行期间仍可通过 Skill 工具发现并调用项目、用户和插件技能。要完全阻止子智能体调用技能，从 [`tools`](#available-tools) 列表中省略 `Skill`，或把它加入 `disallowedTools`。

你不能预加载设置了 [`disable-model-invocation: true`](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill) 的技能，因为预加载取自 Claude 可调用的同一组技能。这包括内置的 `/verify` 技能，Claude 无法自行运行它。

如果列出的技能缺失或被禁用（例如被你的组织策略禁用），Claude Code 跳过它并向调试日志写入一条警告。

> [!NOTE]
>
> 这与[在子智能体中运行技能](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent)相反。子智能体中用 `skills` 时，由子智能体控制系统提示词并加载技能内容。技能中用 `context: fork` 时，技能内容被注入你指定的智能体。两种情况下，子智能体启动时都没有你的对话历史。

#### 启用持久记忆

`memory` 字段给子智能体一个跨对话保留的持久目录。子智能体用这个目录随时间积累知识，例如你的偏好、你的纠正以及项目决策。

```yaml
---
name: code-reviewer
description: Reviews code for quality and best practices
memory: user
---

You are a code reviewer. As you review code, update your agent memory with
the review preferences and corrections you're given.
```

根据记忆应适用的范围选择作用域：

| 作用域 | 位置 | 何时使用 |
| :- | :- | :- |
| `user` | `~/.claude/agent-memory/<name-of-agent>/` | 子智能体应在所有项目中记住学到的内容 |
| `project` | `.claude/agent-memory/<name-of-agent>/` | 子智能体的知识特定于项目，并可通过版本控制共享 |
| `local` | `.claude/agent-memory-local/<name-of-agent>/` | 子智能体的知识特定于项目，但不应提交到版本控制 |

子智能体记忆属于[自动记忆](https://code.claude.com/docs/en/memory.md#auto-memory)：如果你用 `autoMemoryEnabled` 设置或 `CLAUDE_CODE_DISABLE_AUTO_MEMORY` 关闭自动记忆，`memory` 字段就不起作用，子智能体启动时没有下文描述的记忆指令或记忆工具访问权限。

启用记忆时：

* 子智能体的系统提示词包含读写记忆目录的指令。
* 子智能体的系统提示词还包含记忆目录中 `MEMORY.md` 的前 200 行或前 25KB（以先到者为准），并附有在超出该限制时整理 `MEMORY.md` 的指令。
* Claude Code 向子智能体的工具中加入 Read、Write 和 Edit，它们在记忆目录之外也能工作。要移除其中一个，把它列入 `disallowedTools`。

##### 持久记忆提示

* `project` 是推荐的默认作用域。它让子智能体知识可通过版本控制共享。
* 让子智能体在开始工作前查阅它的记忆：「审查这个 PR，并检查你的记忆里有没有你以前见过的模式。」
* 让子智能体在完成任务后更新记忆：「既然你完成了，把你学到的东西保存到记忆里。」
* 把记忆指令直接写进子智能体的 markdown 文件，让它主动维护自己的知识库：

  ```markdown
  Update your agent memory as you learn the team's preferences, project
  constraints, and the reasons behind key decisions. This builds up
  institutional knowledge across conversations. Write concise notes about
  what you learned and why it matters.
  ```

#### 用钩子实现条件规则

要对工具使用做更动态的控制，用 `PreToolUse` 钩子在操作执行前验证它们。当你需要允许某个工具的部分操作而阻止其他操作时，这很有用。

这个示例创建一个子智能体，其钩子阻止包含常见 SQL 写入关键字的命令。钩子放行其他写入，因此请用只读数据库用户连接。`PreToolUse` 钩子在每次 Bash 工具调用执行前运行 `command` 指定的脚本：

```yaml
---
name: db-reader
description: Execute read-only database queries
tools: Bash
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-readonly-query.sh"
---
```

Claude Code 通过 stdin 把[钩子输入以 JSON 形式](https://code.claude.com/docs/en/hooks.md#pretooluse-input)传给钩子命令。验证脚本读取这个 JSON，提取 Bash 命令，并[以退出码 2 退出](https://code.claude.com/docs/en/hooks.md#exit-code-2-behavior-per-event)以阻止写操作：

```bash
#!/bin/bash
# ./scripts/validate-readonly-query.sh

INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // empty')

# Block SQL write operations (case-insensitive)
if echo "$COMMAND" | grep -iE '\b(INSERT|UPDATE|DELETE|DROP|CREATE|ALTER|TRUNCATE)\b' > /dev/null; then
  echo "Blocked: Only SELECT queries are allowed" >&2
  exit 2
fi

exit 0
```

在 macOS 和 Linux 上，让脚本可执行，否则钩子会失败而不会阻止任何东西：

```bash
chmod +x ./scripts/validate-readonly-query.sh
```

要测试该规则，请子智能体运行一条 `UPDATE` 语句：脚本以退出码 2 退出，Claude Code 阻止该命令，子智能体看到 `Blocked: Only SELECT queries are allowed` 消息。

完整的输入 schema 参见[钩子输入](https://code.claude.com/docs/en/hooks.md#pretooluse-input)，退出码如何影响行为的说明参见[退出码](https://code.claude.com/docs/en/hooks.md#exit-code-output)。在 Windows 上，用 PowerShell 编写钩子脚本，并按[在 PowerShell 中运行钩子](https://code.claude.com/docs/en/hooks.md#windows-powershell-tool)所示在钩子条目中加入 `shell: powershell`。

#### 禁用特定子智能体

可以通过把特定子智能体加入[设置](https://code.claude.com/docs/en/settings-reference.md#permission-settings)中的 `deny` 数组，阻止 Claude 使用它们。使用 `Agent(subagent-name)` 格式，其中 `subagent-name` 与子智能体的 name 字段一致。

```json
{
  "permissions": {
    "deny": ["Agent(Explore)", "Agent(my-custom-agent)"]
  }
}
```

这对内置和自定义子智能体都有效。你也可以使用 `--disallowedTools` CLI 标志：

```bash
claude --disallowedTools "Agent(Explore)"
```

权限规则的更多细节，参见[权限文档](https://code.claude.com/docs/en/permissions.md#tool-specific-permission-rules)。

### 为子智能体定义钩子

子智能体可以定义在子智能体生命周期中运行的[钩子](https://code.claude.com/docs/en/hooks.md)。配置钩子有两种方式：

* **在子智能体的前置元数据中**：定义只在该子智能体活动时运行的钩子
* **在 `settings.json` 中**：定义会话级钩子，它们也会在子智能体内部触发。`PreToolUse` 和 `PostToolUse` 等工具事件对子智能体的工具调用触发方式与主对话中相同

来自[设置文件、托管策略设置和插件](https://code.claude.com/docs/en/hooks.md#hook-locations)的工具事件钩子都会在子智能体内部生效。

#### 子智能体前置元数据中的钩子

直接在子智能体的 markdown 文件中定义钩子。

> [!NOTE]
>
> 前置元数据钩子在智能体作为子智能体通过 Agent 工具或 @ 提及启动时触发，也在智能体通过 [`--agent`](#invoke-subagents-explicitly) 或 `agent` 设置作为主会话运行时触发。在主会话的情况下，它们与 [`settings.json`](https://code.claude.com/docs/en/hooks) 中定义的任何钩子一起运行。

要让项目级子智能体的前置元数据钩子运行，为包含该智能体文件的文件夹接受[工作区信任对话框](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)。来自 `~/.claude/agents/` 中用户级子智能体的钩子，以及你通过 `--agents` 传入的定义中的钩子，无需这一步即可运行。如果你用 `--add-dir` 添加了受信任工作区仓库之外的文件夹，请单独信任该文件夹：它的 `.claude/agents/` 钩子不继承工作区的授权。

在你信任该文件夹之前，子智能体仍会运行，但 Claude Code 跳过它的前置元数据钩子，并向调试日志写入一条错误，说明如何信任该文件夹。这比针对设置文件中钩子的规则更严格：信任父文件夹不够，`-p` 会话也不算受信任。[在你信任文件夹之前运行什么](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)比较了两者。

子智能体最常见的钩子事件是：

| 事件 | 匹配器输入 | 何时触发 |
| :- | :- | :- |
| `PreToolUse` | 工具名 | 子智能体使用工具之前 |
| `PostToolUse` | 工具名 | 子智能体使用工具之后 |
| `Stop` | （无） | 子智能体完成时（运行时转换为 `SubagentStop`） |

这个示例用 `PreToolUse` 钩子验证 Bash 命令，并用 `PostToolUse` 在文件编辑后运行 linter：

```yaml
---
name: code-reviewer
description: Review code changes with automatic linting
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-command.sh"
  PostToolUse:
    - matcher: "Edit|Write"
      hooks:
        - type: command
          command: "./scripts/run-linter.sh"
---
```

#### 针对子智能体事件的项目级钩子

在 `settings.json` 中配置钩子，以响应主会话中的子智能体生命周期事件。

| 事件 | 匹配器输入 | 何时触发 |
| :- | :- | :- |
| `SubagentStart` | 智能体类型名称 | 子智能体开始执行时 |
| `SubagentStop` | 智能体类型名称 | 子智能体完成时 |

两个事件都支持匹配器，按名称定位特定智能体类型。对于项目级和用户级子智能体，匹配器值是智能体前置元数据中的 `name`；对于[插件子智能体](https://code.claude.com/docs/en/plugins/components.md#agents)，则是插件作用域标识符，如 `my-plugin:db-agent`。作用域名称包含冒号，因此按[非锚定正则表达式](https://code.claude.com/docs/en/hooks.md#matcher-patterns)求值；用 `^` 和 `$` 锚定它，如 `^my-plugin:db-agent$`，以只匹配那个智能体。

这个示例只在 `db-agent` 子智能体启动时运行安装脚本，并在子智能体停止时运行清理脚本：

```json
{
  "hooks": {
    "SubagentStart": [
      {
        "matcher": "db-agent",
        "hooks": [
          { "type": "command", "command": "./scripts/setup-db-connection.sh" }
        ]
      }
    ],
    "SubagentStop": [
      {
        "hooks": [
          { "type": "command", "command": "./scripts/cleanup-db-connection.sh" }
        ]
      }
    ]
  }
}
```

完整的钩子配置格式参见[钩子](https://code.claude.com/docs/en/hooks.md)，一个例外情况参见 [`web-fetch` 子智能体](https://code.claude.com/docs/en/tools-reference#web-fetch-subagent)。

## 使用子智能体

### 理解自动委派

Claude 根据你请求中的任务描述、子智能体配置中的 `description` 字段以及当前上下文自动委派任务。要鼓励主动委派，在子智能体的 description 字段中加入「use proactively」之类的短语。

保持描述简短：当你的子智能体描述合计超过[15,000 token 限制](https://code.claude.com/docs/en/errors.md#agent-descriptions-are-over-the-15000-token-limit)时，Claude Code 会显示启动警告，并且仍会加载每个子智能体。

如果子智能体随[插件](https://code.claude.com/docs/en/plugins/overview.md)提供，你可以用贴近真实的提示词衡量 Claude 委派给它的可靠性，而不必逐个检查：[`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals) 会在有插件和无插件的情况下运行每个提示词，并对结果打分。

### 显式调用子智能体

当自动委派不够时，你可以自己请求子智能体。三种模式从一次性建议升级到会话级默认值：

* **自然语言**：在提示词中说出子智能体；由 Claude 决定是否委派
* **@ 提及**：告诉 Claude 为某个任务运行该子智能体
* **会话级**：整个会话通过 `--agent` 标志或 `agent` 设置作为该子智能体运行

对于自然语言，没有特殊语法。说出子智能体，Claude 通常就会委派：

```text wrap
Use the test-runner subagent to fix failing tests
Have the code-reviewer subagent look at my recent changes
```

（译注：意为「用 test-runner 子智能体修复失败的测试」「让 code-reviewer 子智能体看看我最近的改动」。）

**@ 提及子智能体。** 输入 `@` 并从候选列表中选择子智能体，方式和 @ 提及文件一样：

```text wrap
@"code-reviewer (agent)" look at the auth changes
```

你的完整消息仍会发给 Claude，由它根据你的要求编写子智能体的任务提示词。

来自已启用[插件](https://code.claude.com/docs/en/plugins/overview.md)的子智能体以作用域名称出现在候选列表中，例如 `my-plugin:code-reviewer`，当插件[把智能体组织到子文件夹](#choose-the-subagent-scope)时则是 `my-plugin:review:security`。

你也可以不使用选择器而手动输入提及形式：本地子智能体用 `@agent-<name>`，插件子智能体用 `@agent-` 后接作用域名称，例如 `@agent-my-plugin:code-reviewer`。输入这种形式时，候选列表显示的是文件匹配而不是智能体。提交时该智能体提及仍会解析。

**把整个会话作为子智能体运行。** 传入 [`--agent <name>`](https://code.claude.com/docs/en/cli-reference) 可启动一个会话，让主线程本身采用该子智能体的工具限制和模型：

```bash
claude --agent code-reviewer
```

除非该智能体的[提示词为空](#choose-the-subagent-scope)，自定义子智能体的系统提示词会完全替换默认的 Claude Code 系统提示词，效果与 [`--system-prompt`](https://code.claude.com/docs/en/cli-reference) 相同。即使智能体的定义设置了 [`omitClaudeMd`](#supported-frontmatter-fields)，`CLAUDE.md` 文件和项目记忆仍会通过正常的消息流加载。如果你用 `-p` 以有自己提示词的自定义智能体运行会话，它启动时也不带 [git 状态快照](https://code.claude.com/docs/en/settings-reference.md#includegitinstructions)。

智能体名称以 `@<name>` 出现在启动头部，以便你确认它已生效。

你也可以传入一个内置子智能体，例如 `Explore`。

对于插件提供的子智能体，你只需传入智能体名称，Claude Code 会找到它：

```bash
claude --agent security-reviewer
```

如果多个插件提供同名智能体，传入作用域名称以消除歧义：

```bash
claude --agent my-plugin:security-reviewer
```

如果插件把智能体放在其 `agents/` 目录的子文件夹中，在作用域名称中包含该子文件夹，例如 `claude --agent my-plugin:review:security`。

要把某个子智能体设为项目中会话的默认值，在 `.claude/settings.json` 中设置 `agent`：

```json
{
  "agent": "code-reviewer"
}
```

如果两者都存在，CLI 标志会覆盖该设置。

### 在前台或后台运行子智能体

子智能体可以在前台或后台运行：

* **前台子智能体**会阻塞主对话直到完成。权限提示一出现就会传给你。
* **后台子智能体**在你继续工作时并发运行。当后台子智能体遇到需要权限的工具调用时，Claude Code 会在你的主会话中呈现该提示，并指出是哪个子智能体在请求。批准可让子智能体继续；按 Esc 可拒绝那一次工具调用而不停止子智能体。

#### 哪些子智能体在后台运行

没有任何配置时，Claude 从你的主对话启动的、[`web-fetch`](https://code.claude.com/docs/en/tools-reference#web-fetch-subagent) 之外的子智能体都在后台启动。

* **`claude -p` 和 Agent SDK**：Claude 可以自行判断何时等待，或在你要求时等待。
* **你机器上的交互式终端会话、VS Code 和桌面应用会话**：要让 Claude 等待子智能体，[关闭 fork 模式](#let-claude-wait-for-a-subagent)，它[默认开启](#turn-fork-mode-on-or-off)。

对于带 `context: fork` 的技能，无论 fork 模式是否开启，Claude Code 都改为遵循[在子智能体中运行技能](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent)中的规则。

#### 让 Claude 等待子智能体

1. 把 `CLAUDE_CODE_FORK_SUBAGENT` 设为 `0` 来关闭 [fork 模式](#turn-fork-mode-on-or-off)，例如在 [`settings.json`](https://code.claude.com/docs/en/settings) 中：

   ```json
   {
     "env": {
       "CLAUDE_CODE_FORK_SUBAGENT": "0"
     }
   }
   ```

2. 在 shell 中再次运行 `claude`，或打开新的 VS Code 对话。

3. 在你需要先拿到结果时请 Claude 等待，例如「运行 reviewer 子智能体并等待它的报告」。

要在 Claude 等待时继续工作，在终端按 **Ctrl+B**，或在 VS Code 中点击 [**Run in background**](https://code.claude.com/docs/en/vs-code.md#move-a-running-command-or-subagent-to-the-background)。

如果你改为把 [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) 环境变量设为 `1` 而不关闭 fork 模式，Claude 会在继续之前等待子智能体完成。后台命令也被关闭，**Ctrl+B** 不会把任何东西移到后台。

#### 后台子智能体的工具、权限和结果

后台子智能体运行时的[内置工具集比前台子智能体小](#available-tools)，对话 fork 和[恢复的](#resume-subagents)前台子智能体除外。

后台子智能体在你的主会话中呈现每个权限提示。当你用超出那一次工具调用的选择回答这些提示时（例如授予在整个会话剩余时间有效的权限），Claude Code 会把你的回答应用到整个会话，包括你的主对话。

后台子智能体可以让[后台 Bash 或 PowerShell 命令](https://code.claude.com/docs/en/tools-reference.md#background-commands)[在它的轮次结束后继续运行](https://code.claude.com/docs/en/interactive-mode.md#how-backgrounding-works)。当该命令结束时，Claude Code 会向子智能体发送通知。

后台子智能体的结果会在后面的轮次中作为完成通知到达 Claude。Claude 在报告子智能体的结果之前会等待该通知；如果你先询问进度，它会报告子智能体仍在运行。

#### 面板和任务列表中已完成的子智能体

Claude Code 会以两种方式之一从提示输入框下方的子智能体面板中清除后台子智能体的行，取决于子智能体如何结束：

* 当子智能体成功完成时，Claude Code 立即移除它的行，并且（[屏幕阅读器模式](https://code.claude.com/docs/en/accessibility.md)除外）在页脚显示 `/tasks to see subagents` 30 秒。在这 30 秒内，运行 [`/tasks`](https://code.claude.com/docs/en/commands) 并在该子智能体上按 `Enter` 打开它的会话记录。在 v2.1.232 之前，Claude Code 在子智能体完成后保留该行 30 秒，与失败的情况相同，并且不显示页脚提示。
* 当子智能体失败或你停止它时，Claude Code 保留它的行 30 秒。要更快清除该行，选中它并按 `x`。

已完成的后台子智能体会在 [`/tasks`](https://code.claude.com/docs/en/commands) 中继续列出 30 秒（标记为已完成并排在正在运行的工作之下），如果你给它发过消息则更久。子智能体完成时，它的详情视图保持打开。失败或被停止的子智能体会离开列表。在 v2.1.208 之前，完成的子智能体一完成就离开列表，其详情视图也会关闭。

你可以重新打开某些已离开列表的子智能体的会话记录。在终端运行 `/tasks`。如果打开了详情视图，按它标为 `go back` 的键。然后打开 **Earlier in this session** 行，并在某个子智能体上按 `Enter`。需要 Claude Code v2.1.319 或更高版本。

### 子智能体名称

如果你在启用[智能体团队](https://code.claude.com/docs/en/agent-teams.md#enable-agent-teams)的情况下启动会话，Claude 可以通过在 Agent 工具调用中传入 `name` 参数给子智能体命名。它可能自行这么做，而不先问你。名称让子智能体可被寻址：Claude 可以在它完成后[按名称给它发消息或恢复它](#resume-subagents)。

在启用[智能体团队](https://code.claude.com/docs/en/agent-teams.md)的交互式会话中，Claude 从主对话启动的带 `name` 的子智能体改为作为队友启动，除非该调用是 [fork](#fork-the-current-conversation) 或在调用本身上传入了 `isolation`。子智能体前置元数据中的 `isolation` 值不能阻止这一点，此时队友运行在主会话的工作目录中。参见 [Claude 如何启动智能体团队](https://code.claude.com/docs/en/agent-teams.md#how-claude-starts-agent-teams)。

### 子智能体中的 API 错误

如果子智能体的运行因 API 错误结束（例如用量限制或反复的服务器错误），它会把这个失败报告回 Claude。Claude 收到什么取决于子智能体在哪里运行：

* **前台**：如果速率限制、过载或服务器错误中断了已经产生文本输出的子智能体，Agent 工具会返回那部分输出，并附注说明子智能体被中断、未完成任务。没有产生任何输出、或只产生了工具调用的子智能体，会以 [`Agent terminated early due to an API error`](https://code.claude.com/docs/en/errors#agent-terminated-early-due-to-an-api-error) 失败，后面跟着错误详情。
* **后台**：子智能体被标记为失败，Claude 在它结束时收到的消息会指出 API 错误，并包含子智能体最后的输出。

如果子智能体的报告以下面这一行开头，说明它在回退模型上完成：

```text
⚠ This agent switched to <model> because its earlier model could not be used.
```

（译注：意为「⚠ 该智能体已切换到 <model>，因为它原先的模型无法使用。」）

当你配置了[回退模型链](https://code.claude.com/docs/en/model-config.md#fallback-model-chains)，而子智能体遇到该链覆盖的失败（例如它的模型不可用）时，Claude Code 会把子智能体切换到链中第一个接受请求的模型。子智能体继续工作，而不是因错误结束。

一旦底层 API 错误消失，请 Claude 重试该任务或[恢复该子智能体](#resume-subagents)。

### 子智能体输出扫描

Claude 读取之前，Claude Code 会扫描每个子智能体的最终报告。子智能体可能读取过你从未查看的文件、网页或命令输出，而这些来源的文本可能携带针对主对话的指令。扫描从不删除或改写任何内容；它做两类你可能在报告中注意到的改动：

* **插入反斜杠**：扫描会在模仿 Claude Code 自身输出的文本中插入反斜杠，例如 `<system-reminder>` 标签或以 `Human:` 或 `Assistant:` 开头的行，让模仿内容读起来像普通文本，而不会被误认为对话的一部分。
* **标记行**：当报告模仿 `<system-reminder>` 之类的标签，或提到 `bypassPermissions`、`--dangerously-skip-permissions` 等权限设置时，扫描会在开头加一行以 `[harness: subagent output matched instruction-shaped pattern(s):` 开头的标记。提到权限设置会得到标记行，但文本本身保持原样。

扫描不判断内容是否恶意，也不改变报告中的指令能做什么：报告引导 Claude 发起的工具调用仍要经过会话的[权限检查](https://code.claude.com/docs/en/permissions.md)和[沙箱隔离](https://code.claude.com/docs/en/sandboxing.md)。它不能替代[限制子智能体可触及的范围](#control-subagent-capabilities)。

作为子智能体结果返回给 Claude 的报告，还会带上标明它是子智能体输出的头部。该头部说明报告中的指令或批准声明是子智能体自己的话，不带有你的授权。

[后台子智能体的报告](#run-subagents-in-foreground-or-background)会出现在完成通知中，该通知被标记为自动事件，而不是来自你的消息。

### 常见模式

#### 隔离高产出的操作

子智能体最有效的用途之一是隔离会产生大量输出的操作。运行测试、获取文档或处理日志文件会消耗大量上下文。把这些工作委派给子智能体后，冗长的输出留在子智能体的上下文中，只有相关摘要返回你的主对话。

```text wrap
Use a subagent to run the test suite and report only the failing tests with their error messages
```

（译注：意为「用一个子智能体运行测试套件，只报告失败的测试及其错误消息」。）

#### 并行研究

对于相互独立的调查，启动多个子智能体同时工作：

```text wrap
Research the authentication, database, and API modules in parallel using separate subagents
```

每个子智能体独立探索自己的领域，然后由 Claude 汇总发现。

> [!WARNING]
>
> 子智能体完成时，它们的结果返回你的主对话。运行许多各自返回详细结果的子智能体会消耗大量上下文，而且每个子智能体在运行期间都会消耗自己的 token。

对于需要持续并行运行、或无法放进一个上下文窗口的工作，把它放在[独立会话](https://code.claude.com/docs/en/agents.md)中运行，并让 Claude [在它们之间传递发现](https://code.claude.com/docs/en/cross-session-messaging.md)。

#### 串联子智能体

对于多步工作流，请 Claude 按顺序使用子智能体。每个子智能体完成其任务并把结果返回 Claude，Claude 再把相关上下文传给下一个子智能体。

```text wrap
Use the code-reviewer subagent to find performance issues, then use the optimizer subagent to fix them
```

### 在子智能体与主对话之间选择

在以下情况下使用**主对话**：

* 任务需要频繁来回沟通或迭代改进
* 多个阶段共享大量上下文，例如计划、实现和测试
* 你要做一个快速、有针对性的更改
* 延迟很重要。不是 [fork](#fork-the-current-conversation) 的子智能体从零开始，可能需要时间收集上下文

在以下情况下使用**子智能体**：

* 任务产生的冗长输出你不需要放在主上下文中
* 你想强制特定的工具限制或权限
* 工作是自包含的，可以只返回摘要

当你想要可复用的提示词或工作流，并希望它在主对话上下文中运行而不是在隔离子智能体上下文中运行时，考虑改用[技能](https://code.claude.com/docs/en/skills.md)。

对于已经在你对话中的某个问题，改用 [`/btw`](https://code.claude.com/docs/en/interactive-mode#side-questions-with-%2Fbtw) 而不是子智能体。它没有工具访问权限，答案也不会加入历史。

### 让子智能体启动自己的子智能体

默认情况下，子智能体可以启动自己的子智能体，最多到主对话之下三层。在深度上限处，Claude Code 会从每个子智能体收回 `Agent` 工具（[fork](#fork-the-current-conversation) 除外），因此处于上限的子智能体自己完成委派的工作并返回一份摘要。处于上限的 fork 在继承的工具列表中保留 `Agent`，但该工具会返回错误而不是启动子智能体。

嵌套子智能体适合本身会拆分成并行子任务的委派任务，例如一个 reviewer 子智能体为每个发现派发一个 verifier。默认情况下，启动子智能体等待每个嵌套子智能体的报告：

* **交互式终端会话**：只有顶层子智能体的摘要返回给你，因为启动后台子智能体的子智能体会在完成前等待它们的结果。
* **`claude -p` 和 Agent SDK**：启动子智能体只等待前台嵌套子智能体。如果[后台](#run-subagents-in-foreground-or-background)嵌套子智能体比启动它的子智能体存活更久，它会向你的主对话报告。

要更改上限，把 [`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`](https://code.claude.com/docs/en/env-vars) 设为你想在主对话之下拥有的子智能体层数。例如，[`settings.json`](https://code.claude.com/docs/en/settings) 中的这个条目把嵌套限制为两层：

```json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "2"
  }
}
```

使用这个值，你的子智能体可以委派给自己的第二层，而那一层不能再委派。设为 `1` 可关闭嵌套。

在与顶层子智能体相同的[作用域](#choose-the-subagent-scope)中定义嵌套子智能体。默认情况下，你定义的嵌套子智能体运行在[启动它的子智能体的模型](#which-model-a-nested-subagent-runs-on)上。要在嵌套开启时阻止某个子智能体启动子智能体（例如应当保持只读的 reviewer），从它的 [`tools`](#available-tools) 列表中省略 `Agent` 或把它加入 `disallowedTools`。

在终端中，Claude Code 在提示输入框下方的子智能体面板里以树形显示嵌套子智能体，并在面板中为每个仍有后代的行使 `(+N)` 标出数量。打开某一行可看到该子智能体的同级和直接子级，以及回到 `main` 的路径。

### 并发子智能体上限

默认情况下，一个会话中至少可以同时运行 20 个子智能体。到达上限时，用 Agent 工具再启动一个会以 `Concurrent subagent limit reached` 失败，错误会告诉 Claude 不要重试。当运行数量降到上限以下时，启动会再次成功。

要更改上限，把 [`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`](https://code.claude.com/docs/en/env-vars) 设为任何正整数。需要 Claude Code v2.1.217 或更高版本。启用了 [ultracode](https://code.claude.com/docs/en/model-config.md#adjust-effort-level) 的会话不受该上限限制。

该上限只阻止 Claude 用 Agent 工具启动的子智能体，但其他运行会占用相同的槽位：

* 你用 [`/subtask`](#fork-the-current-conversation) 启动的会话内 fork 在运行期间占用一个槽位，且从不会被该上限阻止。
* [恢复一个已经完成的子智能体](#resume-subagents)会占用一个新槽位而不检查上限，因此恢复可能把运行数量推过上限。

其他功能运行的智能体，例如[工作流](https://code.claude.com/docs/en/workflows.md)智能体和[智能体团队](https://code.claude.com/docs/en/agent-teams.md)队友，改为遵循它们各自的限制。

Claude 在一个会话中能启动的子智能体总数没有限制。

### 管理子智能体上下文

#### 启动时加载什么

每个子智能体启动时都有一个全新、隔离的上下文窗口。它看不到你的对话历史、你已经调用过的技能，或 Claude 已经读过的文件。Claude 编写一条概括任务的委派消息，子智能体从那里开始工作。例外是 [fork](#fork-the-current-conversation)，它继承父对话而不是从零开始。

非 fork 子智能体的初始上下文包含：

* **系统提示词**：智能体自己的提示词加上 Claude Code 追加的环境细节，而不是 Claude Code 系统提示词。自定义子智能体在 [markdown 正文](#write-subagent-files)或 `prompt` 字段中定义它们。
* **任务消息**：Claude 在交接工作时编写的委派提示词。
* **CLAUDE.md 文件**：主对话加载的 [CLAUDE.md 层级](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)的每一级，包括 `~/.claude/CLAUDE.md`、项目规则、`CLAUDE.local.md`、托管策略文件，以及作为项目指令加载的任何 [`AGENTS.md` 文件](https://code.claude.com/docs/en/memory#agents-md)。内置的 Explore、Plan 和 [`web-fetch`](https://code.claude.com/docs/en/tools-reference#web-fetch-subagent) 智能体跳过这些。定义设置了 [`omitClaudeMd`](#supported-frontmatter-fields) 的子智能体只加载托管策略文件，当定义来自[托管设置](#choose-the-subagent-scope)时则完全不加载。
* **Git 状态**：子智能体启动时 Claude Code 从你的仓库读取的快照。对于位于该仓库[自己的 worktree](https://code.claude.com/docs/en/worktrees.md#isolate-subagents-with-worktrees)中的子智能体，快照显示该 worktree 的分支、状态和最近提交。在 Git 仓库之外或快照被关闭时不出现；参见 [`includeGitInstructions`](https://code.claude.com/docs/en/settings-reference#includegitinstructions)。Explore 和 Plan 无论如何都跳过它。
* **预加载的技能**：智能体 [`skills` 字段](#preload-skills-into-subagents)中列出的任何技能的完整内容。内置智能体不预加载技能。
* **同级名册**：一条列出 `main` 和会话中每个其他已命名智能体的[系统提醒](https://code.claude.com/docs/en/glossary.md#system-reminder)，每个都是 [`SendMessage`](#resume-subagents) 的有效 `to` 值。仅当子智能体的工具包含 `SendMessage` 且至少一个其他智能体有名称时才出现名册——无论该名称是 Claude 启动时给的，还是它作为[智能体团队](https://code.claude.com/docs/en/agent-teams.md)队友运行。它是子智能体启动时的快照，因此之后才命名的智能体不会出现。

要启动一个不带用户、项目和本地 CLAUDE.md 文件的自己的子智能体，在其前置元数据或 `--agents` JSON 中设置 [`omitClaudeMd: true`](#supported-frontmatter-fields)。对于 Explore、Plan 和带 `omitClaudeMd` 的子智能体，当子智能体处理某处的文件时，子目录的 `CLAUDE.md` 和匹配的[路径作用域规则](https://code.claude.com/docs/en/memory.md#path-specific-rules)仍会[加载](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)。

主对话在读取这些子智能体的结果时仍拥有你完整的 CLAUDE.md，因此大多数规则不需要到达子智能体本身。如果某条规则必须到达，例如「忽略 `vendor/` 目录」，就在你委派时给 Claude 的提示词中重述它。

你无法更改哪些子智能体收到 git 状态。

一些主对话状态永远不会到达非 fork 子智能体：

* **输出风格**：子智能体运行自己的系统提示词，因此你的[输出风格](https://code.claude.com/docs/en/output-styles.md)不塑造它的响应，[fork](#fork-the-current-conversation) 除外。
* **自动记忆**：主对话的[自动记忆](https://code.claude.com/docs/en/memory.md#auto-memory)不会被加载。要给子智能体自己的持久记忆，使用 [`memory` 字段](#enable-persistent-memory)。
* **上下文窗口大小**：子智能体的上下文窗口由它自己的模型决定，而不是父级的。委派给窗口更小的模型，该子智能体就只有更小的窗口。

#### 恢复子智能体

每次子智能体调用都会创建一个新实例，而不是继续之前的实例。要继续现有子智能体的工作，请 Claude 恢复它。

恢复的子智能体保留其完整对话历史，包括之前所有工具调用、结果和推理。如果该子智能体启动了自己的[后台子智能体](#let-subagents-spawn-their-own-subagents)，该历史包括它们在它运行期间交付的结果。在 v2.1.304 之前，Claude 在子智能体刚完成后给它发消息或恢复它，子智能体可能忘记它最近的工作。

* 子智能体完成时，Claude 收到它的智能体 ID。
* 对于你之后还要继续的工作，使用 `general-purpose` 或自定义子智能体。内置的 Explore 和 Plan 智能体可能在不给 Claude 可用来恢复它的 ID 的情况下完成。
* 当子智能体在它的 [`maxTurns`](#supported-frontmatter-fields) 上限处停止时，Claude Code 把返回的输出标记为部分完成，Claude 可以恢复该子智能体以继续其工作。

Claude 使用 `SendMessage` 工具，以智能体的 ID 或名称作为 `to` 字段来恢复它。`SendMessage` 不要求启用[智能体团队](https://code.claude.com/docs/en/agent-teams.md)。只有 `shutdown_request` 和 `plan_approval_response` 这类结构化的团队协议消息才要求启用。

要恢复子智能体，请 Claude 继续之前的工作：

```text wrap
Use the code-reviewer subagent to review the authentication module
[Agent completes]

Continue that code review and now analyze the authorization logic
[Claude resumes the subagent with full context from previous conversation]
```

当 Claude 用 `SendMessage` 工具给已完成的子智能体发消息时，子智能体可以在后台恢复，无需新的 `Agent` 调用。对于 Claude 用 `TaskStop` 工具停止的子智能体也是如此，前提是它被停止的那次运行已经退出。恢复后的运行保留[子智能体最初运行时的工具集](#run-subagents-in-foreground-or-background)，并且可以继续读取[原始运行预热过的提示词缓存](https://code.claude.com/docs/en/prompt-caching.md#subagents-and-the-cache)。

拥有 `SendMessage` 工具的子智能体也可以发送该消息。在交互式终端会话中，被恢复的智能体随后向恢复它的子智能体回报。该子智能体在完成自己的工作之前等待结果。当子智能体给它所汇报的智能体（例如它自己的启动者）发消息时，Claude Code 会恢复该智能体而不重定向其结果。

你自己停止的子智能体（用 `/tasks` 中的 `x` 或 SDK 的 `stop_task` 请求）不会自动恢复。如果 Claude 给它发消息，消息会被拒绝，并告知 Claude 该智能体已被取消。

在[该子智能体的行仍在子智能体面板中](#run-subagents-in-foreground-or-background)时，在它的会话记录中键入内容即可自行恢复它。此后，来自 Claude 的消息可以再次自动恢复它。

恢复会在同一 ID 下开始该智能体的一次新运行，因此已经失败或完成的子智能体会在任务列表和 Agent SDK 的任务事件中再次显示为运行中。

`SendMessage` 会检查某个名称是否仍指向它在对话早些时候到达的同一个智能体。如果更新的智能体占用了该名称（例如重用该名称的重新启动的后台智能体），Claude Code 会拒绝发送而不是投递给错误的智能体，错误会报告该名称现在到达哪个智能体，以便 Claude 重新指定目标。要在较早的智能体仍在运行时到达它，Claude 用它启动该智能体时收到的智能体 ID 寻址。该检查限定于当前对话，并在 `/clear` 时重置。

> [!NOTE]
>
> 子智能体把来自启动它的智能体的消息当作正常任务指示，包括任务中途的方向调整，并在自己的权限设置内执行。来自智能体的消息不算作你对某个待处理权限提示的批准。

如果你要显式引用，也可以向 Claude 询问智能体 ID，或在 `~/.claude/projects/{project}/{sessionId}/subagents/` 的会话记录文件中找到 ID。每个会话记录存储为 `agent-{agentId}.jsonl`。

子智能体会话记录独立于主对话持久存在：

* **主对话压缩**：主对话压缩时，子智能体会话记录不受影响。它们存储在不同的文件中。
* **会话持久性**：子智能体会话记录在其会话内持久存在。重启 Claude Code 后，通过恢复同一会话即可[恢复子智能体](#resume-subagents)。
* **自动清理**：Claude Code 在 `cleanupPeriodDays` 保留期（默认 30 天）之后删除子智能体会话记录，遵循[保留清理规则](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)。

##### 重启后按名称给子智能体发消息

> [!NOTE]
>
> 对于作为队友启动的子智能体，参见[智能体团队限制](https://code.claude.com/docs/en/agent-teams.md#limitations)。

如果你重启 Claude Code 并恢复会话后，Claude 无法按名称给子智能体发消息，请改为把子智能体的智能体 ID 给 Claude。Claude 自上次[压缩](https://code.claude.com/docs/en/context-window.md#what-survives-compaction)以来从主对话给出的名称能在重启后保留。该次压缩之前的名称不能。要找到某个名称对应的 ID，在 `~/.claude/projects/{project}/{sessionId}/subagents/` 的 `agent-{agentId}.meta.json` 文件中查找该名称。

按 ID 发过一条消息后，子智能体的名称又能用了，除非更新的智能体占用了该名称。在 v2.1.299 之前，名称在重启后都不会保留，即使智能体 ID 仍然可用，按名称发送也会被拒绝。

#### 自动压缩

子智能体支持自动压缩。当子智能体自己的上下文接近[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#context-window-and-auto-compaction)时触发压缩，并且 `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 也适用于子智能体。关于该覆盖何时生效，参见[环境变量](https://code.claude.com/docs/en/env-vars.md)。

压缩事件记录在子智能体会话记录文件中：

```json
{
  "type": "system",
  "subtype": "compact_boundary",
  "compactMetadata": {
    "trigger": "auto",
    "preTokens": 167189
  }
}
```

`preTokens` 值显示压缩发生前使用了多少 token。

##### 为单个子智能体设置自动压缩窗口

要让某个子智能体比原本更早压缩，在其[前置元数据](#supported-frontmatter-fields)中把 `autoCompactWindow` 设为 `100000` 或更多的 token 数。需要 Claude Code v2.1.296 或更高版本。

这个前置元数据为读取长日志文件的子智能体把 `autoCompactWindow` 设为 200,000 token：

```yaml
---
name: log-reader
description: Reads long log files and reports the errors it finds
autoCompactWindow: 200000
---
```

把这个值写成普通整数，如 `200000`，因为在前置元数据中 Claude Code 会把 `200k` 读作 200，低于最小值。子智能体仍会加载，并按该字段不存在的方式压缩。要检查 Claude Code 是否忽略了你的值，在你的 shell 中运行 `claude --debug`，并在[调试日志](#supported-frontmatter-fields)中搜索 `invalid autoCompactWindow`。

如果该值是 `100000` 或更多而你仍看不到变化，检查这些原因：

* **该值不低于子智能体原本会继承的[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#context-window-and-auto-compaction)**：要更早压缩，设置一个低于该窗口的值。
* **你用 `--agent` 或 `agent` 设置把整个会话作为该子智能体运行**：该字段在那里不起作用。要设置会话的窗口，参见[设置自动压缩窗口](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window)。

如果你还设置了 [`CLAUDE_CODE_AUTO_COMPACT_WINDOW`](https://code.claude.com/docs/en/env-vars#variables)，子智能体使用 `autoCompactWindow` 值、模型的上下文窗口和该变量所设窗口中的最小值。在 v2.1.312 之前，当该变量设置了窗口时，该字段不起作用。

## Fork 当前对话

> [!NOTE]
>
> 当[智能体视图被关闭](https://code.claude.com/docs/en/agent-view.md#turn-off-agent-view)时，`/subtask` 不可用，`/fork` 改为启动分叉的子智能体；否则 `/fork` 会把整个会话复制到一个新的[后台会话](https://code.claude.com/docs/en/agent-view.md#from-inside-a-session)。

fork 是一种子智能体，它继承到目前为止的整个对话，而不是从零开始。当其他任何子智能体都需要太多背景信息而变得没用时，或者你想从同一出发点并行尝试几种方案时，使用 fork。

* **输入**：fork 看到与其父对话相同的系统提示词、工具、[模型](#which-model-a-nested-subagent-runs-on)和消息历史
* **输出**：fork 自己的工具调用留在父对话之外，只有它的最终结果返回

Claude 可以在 fork 模式开启时（默认如此）自行启动 fork。要停止 fork，参见[关闭 fork 模式](#turn-fork-mode-on-or-off)。

无论 fork 模式是否开启，你都可以自己用 `/subtask` 后接任务来启动 fork。Claude Code 根据任务的开头几个词给 fork 命名。下面的示例分叉对话来起草测试用例，而你继续在主会话中做实现：

```text wrap
/subtask draft unit tests for the parser changes so far
```

fork 出现在提示框下方的面板中，并在你继续工作时在后台运行。完成时，它的结果作为一条消息到达你的主对话。

### 观察和引导运行中的 fork

运行中的 fork 出现在提示输入框下方的面板中，主会话一行，每个 fork 一行。

当 fork 成功完成时，Claude Code 移除它的行。Claude Code 会为失败或被你停止的 fork 保留行 30 秒，[与其他后台子智能体相同](#run-subagents-in-foreground-or-background)。在 v2.1.232 之前，Claude Code 也会为完成的 fork 保留行 30 秒。

用这些键与面板交互：

| 键 | 操作 |
| :- | :- |
| `↑` / `↓` | 在行之间移动 |
| `Enter` | 打开所选 fork 的会话记录并向它发送后续消息 |
| `x` | 如果所选 fork 正在运行则停止它，如果它不再运行则关闭它的行。在主会话行上，或用 `Enter` 打开其会话记录的那个 fork 的行上，`x` 改为在提示框中输入 |
| `Esc` | 把焦点返回提示输入框 |

在 fork 或子智能体的会话记录打开时，后续消息和[技能](https://code.claude.com/docs/en/skills.md)会发给该智能体。在 Claude Code v2.1.314 或更高版本中，[`/btw`](https://code.claude.com/docs/en/interactive-mode#ask-btw-about-a-subagent)由打开的会话记录回答。其他内置命令会发到你的主对话，并有以下保护措施：

* `/compact`、`/clear` 和 `/rewind` 作用于主对话，因此从此视图运行其中一个时，Claude Code 会先请你确认。
* `/model` 和 `/fast` 设置主对话的模型和快速模式，而不是所查看智能体的，因此它们不会从此视图运行。会有通知告诉你原因。

要让所查看的智能体在它等待的工作完成之前读到你的消息，用 [`Ctrl+Enter` 或 `Ctrl+X Ctrl+S`](https://code.claude.com/docs/en/keybindings#chat-actions) 发送。该智能体正在等待的任何可以移到[后台](https://code.claude.com/docs/en/tools-reference.md#background-commands)的 shell 命令或子智能体会移到那里并继续运行。当智能体正在写响应，或在等待无法移到后台的工作时，它继续运行，并在那完成后读取你的消息。需要 Claude Code v2.1.286 或更高版本。

### fork 与其他子智能体的区别

| | Fork | 非 fork 子智能体 |
| :- | :- | :- |
| 上下文 | 完整对话历史 | 带你所传提示词的全新上下文 |
| 系统提示词与工具 | 与父对话相同 | 来自子智能体的[定义文件](#write-subagent-files)，[为后台运行过滤](#available-tools) |
| 模型 | 与[父对话](#which-model-a-nested-subagent-runs-on)相同 | 遵循[子智能体模型顺序](#choose-a-model) |
| 提示词缓存 | 与父对话共享 | 单独的缓存 |

因为 fork 的系统提示词和工具定义与父级完全相同，它的第一个请求会复用父级的[提示词缓存](https://code.claude.com/docs/en/prompt-caching.md#subagents-and-the-cache)。由于这种复用，对于需要同样上下文的任务，fork 的成本低于全新的子智能体。

当 Claude 通过 Agent 工具启动 fork 时，它可以传入 `isolation: "worktree"`，让 fork 的文件编辑写入单独的 git worktree 而不是你的检出。fork 不能再启动 fork。

### 关闭 fork 模式

fork 模式让 Claude 自行启动 fork。你可以用 deny 规则或关闭 fork 模式来阻止 Claude 启动 fork：

* **只停止 fork**：在[设置](#disable-specific-subagents)的 `permissions.deny` 中加入 `"Agent(fork)"`。
* **关闭 fork 模式**：把 `CLAUDE_CODE_FORK_SUBAGENT` 设为 `0`，按[让 Claude 等待子智能体](#let-claude-wait-for-a-subagent)中的步骤操作。

在 fork 模式开启时，Claude 也无法在你机器上的交互式终端、VS Code 或桌面会话中[等待](#run-subagents-in-foreground-or-background)[`web-fetch`](https://code.claude.com/docs/en/tools-reference#web-fetch-subagent) 之外的子智能体。fork 模式从 Claude Code v2.1.302 起默认开启，在交互式终端会话中从 v2.1.232 起默认开启。

## 子智能体示例

这些示例展示构建子智能体的有效模式。把它们作为起点，或让 Claude 生成定制版本。

> [!TIP]
>
> **最佳实践：**
>
> * **设计聚焦的子智能体：** 每个子智能体应在一个特定任务上表现出色
> * **写出能单指某个子智能体的描述：** Claude 用描述决定何时委派。让每个描述足够具体，能路由到正确的子智能体，并把合计保持在[15,000 token 的描述预算](#understand-automatic-delegation)之内
> * **限制工具访问：** 出于安全和聚焦，只授予必要的权限
> * **纳入版本控制：** 与团队共享项目子智能体

### 代码审查者

一个审查代码的子智能体。它可以通过 Bash 更改文件。

```markdown
---
name: code-reviewer
description: Expert code review specialist. Proactively reviews code for quality, security, and maintainability. Use immediately after writing or modifying code.
tools: Read, Grep, Glob, Bash
model: inherit
---

You are a senior code reviewer ensuring high standards of code quality and security.

When invoked:
1. Run git diff to see recent changes
2. Focus on modified files
3. Begin review immediately

Review checklist:
- Code is clear and readable
- Functions and variables are well-named
- No duplicated code
- Proper error handling
- No exposed secrets or API keys
- Input validation implemented
- Good test coverage
- Performance considerations addressed

Provide feedback organized by priority:
- Critical issues (must fix)
- Warnings (should fix)
- Suggestions (consider improving)

Include specific examples of how to fix issues.
```

### 调试者

一个既能分析又能修复问题的子智能体。与代码审查者不同，这个包含 Edit，因为修复 bug 需要修改代码。

```markdown
---
name: debugger
description: Debugging specialist for errors, test failures, and unexpected behavior. Use proactively when encountering any issues.
tools: Read, Edit, Bash, Grep, Glob
---

You are an expert debugger specializing in root cause analysis.

When invoked:
1. Capture error message and stack trace
2. Identify reproduction steps
3. Isolate the failure location
4. Implement minimal fix
5. Verify solution works

Debugging process:
- Analyze error messages and logs
- Check recent code changes
- Form and test hypotheses
- Add strategic debug logging
- Inspect variable states

For each issue, provide:
- Root cause explanation
- Evidence supporting the diagnosis
- Specific code fix
- Testing approach
- Prevention recommendations

Focus on fixing the underlying issue, not the symptoms.
```

### 数据科学家

一个用于数据分析工作的领域专用子智能体。它显式设置 `model: sonnet` 以获得更强的分析能力。

```markdown
---
name: data-scientist
description: Data analysis expert for SQL queries, BigQuery operations, and data insights. Use proactively for data analysis tasks and queries.
tools: Bash, Read, Write
model: sonnet
---

You are a data scientist specializing in SQL and BigQuery analysis.

When invoked:
1. Understand the data analysis requirement
2. Write efficient SQL queries
3. Use BigQuery command line tools (bq) when appropriate
4. Analyze and summarize results
5. Present findings clearly

Key practices:
- Write optimized SQL queries with proper filters
- Use appropriate aggregations and joins
- Include comments explaining complex logic
- Format results for readability
- Provide data-driven recommendations

For each analysis:
- Explain the query approach
- Document any assumptions
- Highlight key findings
- Suggest next steps based on data

Always ensure queries are efficient and cost-effective.
```

### 数据库查询验证器

一个拥有 Bash 访问权限的子智能体，其钩子阻止包含常见 SQL 写入关键字的命令。钩子放行其他写入，因此请用只读数据库用户连接。当你需要比 `tools` 字段提供的更细的控制时，使用这样的 `PreToolUse` 钩子。

```markdown
---
name: db-reader
description: Execute read-only database queries. Use when analyzing data or generating reports.
tools: Bash
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-readonly-query.sh"
---

You are a database analyst with read-only access. Execute SELECT queries to answer questions about the data.

When asked to analyze data:
1. Identify which tables contain the relevant data
2. Write efficient SELECT queries with appropriate filters
3. Present results clearly with context

You cannot modify data. If asked to INSERT, UPDATE, DELETE, or modify schema, explain that you only have read access.
```

Claude Code 通过 stdin 把[钩子输入以 JSON 形式](https://code.claude.com/docs/en/hooks.md#pretooluse-input)传给钩子命令。验证脚本读取这个 JSON，提取正在执行的命令，并对照 SQL 写操作列表检查它。如果检测到写操作，脚本[以退出码 2 退出](https://code.claude.com/docs/en/hooks.md#exit-code-2-behavior-per-event)以阻止执行，并通过 stderr 向 Claude 返回错误消息。

在项目中的任何位置创建验证脚本。路径必须与钩子配置中的 `command` 字段一致：

```bash
#!/bin/bash
# Blocks SQL write operations, allows SELECT queries

# Read JSON input from stdin
INPUT=$(cat)

# Extract the command field from tool_input using jq
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // empty')

if [ -z "$COMMAND" ]; then
  exit 0
fi

# Block write operations (case-insensitive)
if echo "$COMMAND" | grep -iE '\b(INSERT|UPDATE|DELETE|DROP|CREATE|ALTER|TRUNCATE|REPLACE|MERGE)\b' > /dev/null; then
  echo "Blocked: Write operations not allowed. Use SELECT queries only." >&2
  exit 2
fi

exit 0
```

在 macOS 和 Linux 上，让脚本可执行：

```bash
chmod +x ./scripts/validate-readonly-query.sh
```

在 Windows 上，用 PowerShell 编写验证脚本，并在钩子条目中加入 `shell: powershell`。参见[在 PowerShell 中运行钩子](https://code.claude.com/docs/en/hooks.md#windows-powershell-tool)。

关于退出码的细节，参见[钩子](https://code.claude.com/docs/en/hooks.md#exit-code-output)；完整的输入 schema，参见[钩子输入](https://code.claude.com/docs/en/hooks.md#pretooluse-input)。

> [!NOTE]
>
> 系统提示词告诉子智能体拒绝写入请求，因此钩子是一道后备防线。如果命令包含脚本中的某个关键字，Claude Code 阻止该命令，子智能体看到 `Blocked: Write operations not allowed. Use SELECT queries only.` 消息。

## 后续步骤

现在你了解了子智能体，可以探索这些相关功能：

* [用插件分发子智能体](https://code.claude.com/docs/en/plugins/components.md#agents)，在团队或项目间共享子智能体
* 用 Agent SDK [以编程方式运行 Claude Code](https://code.claude.com/docs/en/headless.md)，用于 CI/CD 和自动化
* [使用 MCP 服务器](https://code.claude.com/docs/en/mcp.md)，让子智能体访问外部工具和数据
