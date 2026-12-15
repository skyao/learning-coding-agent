---
title: "Codex 文档：子智能体"
linkTitle: "子智能体"
date: 2026-12-04
originalTitle: "Subagents"
sourceUrl: "https://learn.chatgpt.com/docs/agent-configuration/subagents"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 上下文工程]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：把 ChatGPT Work 改为 ChatGPT，新增自定义 agent 可选模型 `gpt-6.3-astra`，并更新父 agent 推理强度建议与示例中的模型选项；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：ChatGPT 和 Codex 可以并行生成专门的 agent 并在一次回复中汇总结果，适合代码库探索、多步骤功能实现等高度并行的任务；每个 subagent 各自做模型与工具工作，因此比单 agent 消耗更多 token。页面以 context pollution 和 context rot 解释其价值，建议并行处理读多写少的任务，并行写入需更谨慎。Codex 内置 `default`、`worker`、`explorer` 三个 agent，自定义 agent 以 TOML 文件放在 `~/.codex/agents/` 或 `.codex/agents/`，必须包含 `name`、`description`、`developer_instructions`，模型可选 `gpt-6.3-astra`、`gpt-6.2-sol`、`gpt-6-luna` 等。subagent 继承父会话的沙箱与审批设置，`agents.enabled` 默认为 `true`，CLI 用 `/subagents` 切换和查看 agent 线程。

**保留理由**：官方对子 agent 触发方式、线程管理、模型与推理强度选择、权限继承和自定义 agent 文件格式的完整说明。

---

子智能体

ChatGPT 和 Codex 可以通过并行生成专门的智能体，然后在一次回复中收集它们的结果，来运行子智能体（subagent）工作流程。这对于高度并行的复杂任务特别有帮助，例如代码库探索或实现多步骤功能计划。

在本地 Codex 客户端中，你还可以为不同任务定义具有不同模型配置和指令的自定义智能体（custom agent）。

## 可用性

<ContentModeSwitch group="codex-surface" id="web">

ChatGPT 向符合条件的账户提供子智能体工作流程和活动。

</ContentModeSwitch>

<a id="custom-agents"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

当前的 Codex 版本默认启用子智能体工作流程。子智能体活动会显示在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中。

</ContentModeSwitch>

因为每个子智能体各自进行模型与工具工作，子智能体工作流程比类似的单智能体运行消耗更多 token。

<ContentModeSwitch group="codex-surface" id="web">

请 ChatGPT 把独立的工作委托给子智能体。这些智能体在 ChatGPT 的托管环境中运行，对话会显示它们的活动和结果。在大多数智能等级下，需要明确要求委托。使用 Ultra 时，当并行智能体能显著提升速度或质量时，ChatGPT 可以主动委托工作。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

在应用内的对话中请 Codex 把工作中独立的部分委托给子智能体。当前的本地 Codex 版本会在你直接要求时，或在适用的 `AGENTS.md` 或技能（skill）指令要求时委托工作。应用会展示每个子智能体线程，让你可以检查其工作以及返回给主对话的摘要。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在交互式 CLI 会话中请 Codex 使用子智能体。Codex 也可以遵循要求委托的适用 `AGENTS.md` 或技能指令。在智能体线程运行期间，使用 `/subagents` 检查线程并在它们之间切换。主线程会把子智能体的结果汇总到最终回复中。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

在 IDE 对话中请 Codex 把工作中独立的部分委托给子智能体。Codex 也可以遵循要求委托的适用 `AGENTS.md` 或技能指令。当后台智能体界面可用时，活动的子智能体会显示在输入框上方。展开面板可以查看它们的状态、停止所有活动子智能体，或打开单个子智能体线程。

</ContentModeSwitch>

## 子智能体工作流程为什么有帮助

即使有大的上下文窗口，模型也有局限。如果你用嘈杂的中间输出（如探索笔记、测试日志、堆栈跟踪和命令输出）淹没主对话（你在其中定义需求、约束和决策），会话可能会随着时间变得不那么可靠。

这通常被描述为：

- **上下文污染（Context pollution）**：有用信息被嘈杂的中间输出掩盖。
- **上下文腐化（Context rot）**：随着对话被越来越不相关的细节填满，性能下降。

背景介绍见 Chroma 关于[上下文腐化](https://research.trychroma.com/context-rot)的文章。

子智能体工作流程通过把嘈杂的工作移出主线程来提供帮助：

- 让**主智能体**专注于需求、决策和最终输出。
- 并行运行专门的**子智能体**来进行探索、测试或日志分析。
- 从子智能体返回**摘要**，而不是原始的中间输出。

当工作可以独立并行运行时，它们还能节省时间，并且通过把更大规模的任务拆解成有边界的片段，使其更易处理。例如，Codex 可以把对一份数百万 token 文档的分析拆成更小的问题，并把提炼后的要点返回给主线程。

作为起点，对读多写少的任务（如探索、测试、分诊和摘要）使用并行智能体。对写多型并行工作流程要更加谨慎，因为智能体同时编辑代码可能产生冲突并增加协调开销。

## 核心术语

Codex 在子智能体工作流程中使用几个相关术语：

- **子智能体工作流程（Subagent workflow）**：Codex 运行并行智能体并合并其结果的工作流程。
- **子智能体（Subagent）**：Codex 为处理特定任务而启动的被委托智能体。
- **智能体线程（Agent thread）**：子智能体进行工作的线程。支持的客户端让你打开这些线程以检查进度或结果。

## 触发子智能体工作流程

<ContentModeSwitch group="codex-surface" id="web">

在大多数智能等级下，直接要求使用子智能体或并行智能体工作。Ultra 支持主动委托，因此 ChatGPT 可以在没有单独请求的情况下委托合适的独立工作。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

直接要求使用子智能体或并行智能体工作。当适用的项目或技能指令要求时，Codex 也可以委托工作。

</ContentModeSwitch>

实际上，手动触发意味着使用直接的指令，例如“生成两个智能体”“并行委托这项工作”或“每个要点用一个智能体”。子智能体工作流程比类似的单智能体运行消耗更多 token，因为每个子智能体各自进行模型与工具工作。

一个好的子智能体提示词应该说明如何划分工作、Codex 是否应该在继续之前等待所有智能体，以及要返回什么摘要或输出。

```text
Review this branch with parallel subagents. Spawn one subagent for security risks, one for test gaps, and one for maintainability. Wait for all three, then summarize the findings by category with file references.
```

## 选择模型与推理强度

不同的智能体需要不同的模型和推理设置。

<ContentModeSwitch group="codex-surface" id="web">

在 ChatGPT 中，在消息框中选择支持的模型和推理等级。可用的智能等级可能包括 **Light**、**Medium**、**High**、**Extra High** 和 **Max**，取决于所选模型。**Ultra** 仅向符合条件的账户和支持的模型提供。它使用最大推理强度，并让 ChatGPT 可以主动把合适的工作委托给子智能体。

在其他智能等级下，当你想并行委托工作时，请明确要求使用子智能体。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

如果你没有配置子智能体模型或 `model_reasoning_effort`，子智能体会继承父智能体的模型和推理强度。如果显式生成请求或某个 `[agents]` 默认值选择了模型但没有显式或已配置的推理强度，子智能体使用该模型的默认推理强度。为了在每个任务上平衡智能、速度和价格，可以在提示词中请求特定模型或推理强度，在 `config.toml` 中配置 `[agents]` 默认值，或在自定义智能体文件中直接设置 `model` 和 `model_reasoning_effort`。例如，使用 `gpt-6-luna` 进行快速扫描，或提高 Sol 的推理强度来应对要求更高的任务。

当你的[套餐和客户端](https://learn.chatgpt.com/docs/pricing#feature-availability)支持时，日常任务从 Sol 开始。否则，从你的模型选择器中选择一个模型。较轻量、成本较低的工作使用 `gpt-6-luna`。

### 模型选择

- **`gpt-6.3-astra`**：跨多个服务的复杂调查使用 Astra。
- **`gpt-6.2-sol`**：日常负责规划、使用工具和检查工作的智能体使用 Sol。
- **`gpt-6-luna`**：用于快速、范围窄、处理清晰、可重复或大批量工作的智能体。

### 推理强度（`model_reasoning_effort`）

当父智能体使用 GPT-6.3 Astra 或 GPT-6.2 Sol 时，其子智能体从相同的模型和推理强度开始。对需要更深入调查的子任务提高强度，对快速扫描降低强度。如果你显式选择 GPT-6 Luna，从 `high` 开始。

- **`ultra`**：当所选模型支持时，用于最深的推理。
- **`max`** 和 **`xhigh`**：当所选模型支持这些级别时，用于特别要求高的推理。
- **`high`**：当智能体需要追踪复杂逻辑、检查假设或处理边界情况时使用（例如负责评审或安全的智能体）。
- **`medium`**：平衡速度与深度。
- **`low`**：当任务直接且速度最重要时使用。

更高的推理强度会增加响应时间和 token 用量，但可以提升复杂工作的质量。详情见[模型](https://learn.chatgpt.com/docs/models)、[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

</ContentModeSwitch>

## 编排与线程控制

ChatGPT 或 Codex 负责跨智能体的编排，包括生成新的子智能体、路由后续指令、等待结果以及关闭智能体线程。

当许多智能体正在运行时，Codex 会等待所有请求的结果可用，然后返回一份汇总的回复。

<ContentModeSwitch group="codex-surface" id="web">

在大多数智能等级下，ChatGPT 在直接请求后生成智能体。使用 Ultra 时，当并行工作有用时，ChatGPT 也可以主动委托。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

当前的本地 Codex 版本会在直接请求或适用的项目或技能指令之后生成智能体。

</ContentModeSwitch>

要查看实际效果，可以在你的项目上尝试以下提示词：

```text
I would like to review the following points on the current PR (this branch vs main). Spawn one agent per point, wait for all of them, and summarize the result for each point.
1. Security issue
2. Code quality
3. Bugs
4. Race
5. Test flakiness
6. Maintainability of the code
```

## 管理子智能体

<ContentModeSwitch group="codex-surface" id="web">

打开 **Subagents** 查看只读的 **Active** 和 **Done** 列表。选择一个已完成的子智能体以检查其详情和结果。网页侧边栏报告子智能体活动，但不提供停止或引导单个子智能体的控制。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

- 从主线程中显示的活动打开一个子智能体线程，以检查其工作。
- 直接请 Codex 引导正在运行的子智能体、停止它，或关闭已完成的子智能体线程。

> 插图：Codex 桌面端对话显示两个子智能体在并行工作。

> 插图：Codex 桌面端 Subagents 面板，没有活动的子智能体，有三个已完成的审计。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

- 在 CLI 中使用 `/subagents` 在活动的智能体线程之间切换并检查正在进行的线程。
- 直接请 Codex 引导正在运行的子智能体、停止它，或关闭已完成的智能体线程。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

- 当后台智能体面板可用时，展开它以检查状态、停止活动子智能体，或打开一个子智能体线程。
- 直接请 Codex 引导正在运行的子智能体、停止它，或关闭已完成的子智能体线程。

</ContentModeSwitch>

## 审批与沙箱控制

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

子智能体继承你当前的沙箱策略。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

对于云端任务，ChatGPT 在其托管环境中运行子智能体，不提供本地 Codex 沙箱或审批模式控制。子智能体使用父对话可用的工具。网站和连接器权限保持按工具区分。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

子智能体继承输入框下方选择的权限模式。在请 Codex 委托工作之前，先为父回合选择权限模式。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在交互式 CLI 会话中，即使你正在查看主线程，审批请求也可能从非活动的智能体线程弹出。审批浮层会显示来源线程标签，你可以按 `o` 在批准、拒绝或回答请求之前打开该线程。

在非交互式流程中，或者当某次运行无法弹出新的审批时，需要新审批的操作会失败，Codex 会把错误抛回父工作流程。

子智能体继承父回合当前的沙箱与审批设置，包括通过 `/permissions` 或 `--yolo` 所做的更改。自定义智能体文件无法替换这些设置。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

子智能体继承输入框下方选择的权限模式。在请 Codex 委托工作之前，先为父回合选择权限模式。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

在父会话上设置沙箱和审批控制。自定义智能体指令可以要求智能体避免编辑，但它们不会创建单独的只读沙箱。

## 自定义智能体

Codex 内置以下智能体：

- `default`：通用后备智能体。
- `worker`：专注于执行、用于实现和修复的智能体。
- `explorer`：读多写少的代码库探索智能体。

要定义你自己的自定义智能体，在 `~/.codex/agents/` 下添加独立的 TOML 文件用于个人智能体，或者在 `.codex/agents/` 下添加用于项目范围的智能体。

每个文件定义一个自定义智能体。自定义智能体可以更改模型设置和指令，或禁用支持的能力。它们继承父级的权限、提供商和 MCP 服务器；自定义智能体文件不能覆盖这些设置。

每个独立的自定义智能体文件都必须定义：

- `name`
- `description`
- `developer_instructions`

如果自定义智能体文件设置了 `model` 或 `model_reasoning_effort`，文件中的值优先。在应用文件之前，Codex 会依次从显式生成值、对应的 `[agents]` 默认值、父级的值解析每项设置。如果显式生成请求或某个 `[agents]` 默认值选择了模型且两者都没有提供推理强度，Codex 使用该模型的默认强度。只设置 `model` 的自定义智能体文件会保留此前解析出的推理强度。如果所选模型不支持该强度，或者你想要不同的强度，请在文件中同样设置 `model_reasoning_effort`。技能从父级继承，自定义智能体可以用 `skills.config` 禁用单个技能。

### 全局设置

全局子智能体设置仍位于[配置](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence)中的 `[agents]` 下。

| 字段                                       | 类型    | 必填 | 用途                                                             |
| ------------------------------------------- | ------- | :------: | ------------------------------------------------------------------- |
| `agents.enabled`                            | boolean |    No    | 启用或禁用多智能体工具。                                |
| `agents.max_concurrent_threads_per_session` | number  |    No    | 限制同时打开的已生成智能体线程数，不包括主线程。 |
| `agents.default_subagent_model`             | string  |    No    | 设置已生成智能体的默认模型。                           |
| `agents.default_subagent_reasoning_effort`  | string  |    No    | 设置已生成智能体的默认推理强度。                |
| `agents.interrupt_message`                  | boolean |    No    | 当智能体回合被中断时记录一条模型可见的消息。   |

**注意：**

- `agents.enabled` 默认为 `true`。设置为 `false` 可禁用多智能体工具。
- 如果你不设置 `agents.max_concurrent_threads_per_session`，Codex 会选择默认值。现有配置可以继续使用 `agents.max_threads` 作为旧版别名。
- 显式生成值会覆盖 `agents.default_subagent_model` 和 `agents.default_subagent_reasoning_effort`。
- `agents.interrupt_message` 默认为 `true`。设置为 `false` 可从智能体上下文中省略模型可见的中断消息。
- 如果自定义智能体名称与内置智能体（如 `explorer`）匹配，你的自定义智能体优先。

### 自定义智能体文件结构

| 字段                    | 类型   | 必填 | 用途                                                         |
| ------------------------ | ------ | :------: | --------------------------------------------------------------- |
| `name`                   | string |   是    | Codex 在生成或引用该智能体时使用的智能体名称。 |
| `description`            | string |   是    | 面向人的说明，指导 Codex 何时应使用该智能体。     |
| `developer_instructions` | string |   是    | 定义智能体行为的核心指令。             |

使用 `model`、`model_reasoning_effort`、`model_reasoning_summary` 和 `model_verbosity` 自定义模型行为。它们接受的值见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

要减少自定义智能体的能力，把支持的功能键设为 `false`：`features.shell_tool`、`features.apps`、`features.plugins`、`features.memories` 或 `features.request_permissions_tool`。用 `skills.config` 禁用单个技能，或用 `skills.bundled.enabled = false` 禁用捆绑技能。设置 `skills.include_instructions = false` 可省略自动的技能指令块。托管要求仍然适用。

其他会话设置（包括 `sandbox_mode`、`approval_policy`、`model_provider` 和 `mcp_servers`）放在自定义智能体文件中时不会覆盖父配置。服务层级也遵循根会话的偏好。在父会话中配置 MCP 服务器，以便智能体可以使用它们。

Codex 通过 `name` 字段识别自定义智能体。让文件名与智能体名称匹配是最简单的约定，但 `name` 字段是唯一事实来源。

### 自定义智能体示例

最好的自定义智能体范围窄且有主见。给每个智能体清晰的工作、与其工作匹配的工具面，以及防止它漂移到相邻工作的指令。

reviewer 和 browser debugger 示例在应用或 CLI 中使用 Sol。对于你还要在 IDE 扩展中运行的自定义智能体，请选择在每个客户端中都有的 `model`。

#### 示例 1：PR 评审

这种模式把评审拆给三个专注的自定义智能体：

- `pr_explorer` 绘制代码库地图并收集证据。
- `reviewer` 查找正确性、安全和测试风险。
- `docs_researcher` 通过专用的 MCP 服务器检查框架或 API 文档。

项目配置（`.codex/config.toml`）：

```toml
[agents]
max_concurrent_threads_per_session = 8

[mcp_servers.openaiDeveloperDocs]
url = "https://developers.openai.com/mcp"
```

`.codex/agents/pr-explorer.toml`：

```toml
name = "pr_explorer"
description = "Read-only codebase explorer for gathering evidence before changes are proposed."
model = "gpt-6-luna"
model_reasoning_effort = "high"
developer_instructions = """
Stay in exploration mode.
Do not edit files.
Trace the real execution path, cite files and symbols, and avoid proposing fixes unless the parent agent asks for them.
Prefer fast search and targeted file reads over broad scans.
"""
```

`.codex/agents/reviewer.toml`：

```toml
name = "reviewer"
description = "PR reviewer focused on correctness, security, and missing tests."
model = "gpt-6.2-sol"
model_reasoning_effort = "medium"
developer_instructions = """
Review code like an owner.
Do not edit files.
Prioritize correctness, security, behavior regressions, and missing test coverage.
Lead with concrete findings, include reproduction steps when possible, and avoid style-only comments unless they hide a real bug.
"""
```

`.codex/agents/docs-researcher.toml`：

```toml
name = "docs_researcher"
description = "Documentation specialist that uses the docs MCP server to verify APIs and framework behavior."
model = "gpt-6-luna"
model_reasoning_effort = "high"
developer_instructions = """
Use the docs MCP server to confirm APIs, options, and version-specific behavior.
Return concise answers with links or exact references when available.
Do not make code changes.
"""

```

这种设置适合如下提示词：

```text
Review this branch against main. Have pr_explorer map the affected code paths, reviewer find real risks, and docs_researcher verify the framework APIs that the patch relies on.
```

#### 示例 2：前端集成调试

这种模式适用于 UI 回归、不稳定的浏览器流程，或跨越应用代码与运行中产品的集成缺陷。

项目配置（`.codex/config.toml`）：

```toml
[agents]
max_concurrent_threads_per_session = 6

[mcp_servers.chrome_devtools]
url = "http://localhost:3000/mcp"
startup_timeout_sec = 20
```

`.codex/agents/code-mapper.toml`：

```toml
name = "code_mapper"
description = "Read-only codebase explorer for locating the relevant frontend and backend code paths."
model = "gpt-6-luna"
model_reasoning_effort = "high"
developer_instructions = """
Map the code that owns the failing UI flow.
Do not edit files.
Identify entry points, state transitions, and likely files before the worker starts editing.
"""
```

`.codex/agents/browser-debugger.toml`：

```toml
name = "browser_debugger"
description = "UI debugger that uses browser tooling to reproduce issues and capture evidence."
model = "gpt-6.2-sol"
model_reasoning_effort = "medium"
developer_instructions = """
Reproduce the issue in the browser, capture exact steps, and report what the UI actually does.
Use browser tooling for screenshots, console output, and network evidence.
Do not edit application code.
"""
```

`.codex/agents/ui-fixer.toml`：

```toml
name = "ui_fixer"
description = "Implementation-focused agent for small, targeted fixes after the issue is understood."
model = "gpt-6-luna"
model_reasoning_effort = "high"
developer_instructions = """
Own the fix once the issue is reproduced.
Make the smallest defensible change, keep unrelated files untouched, and validate only the behavior you changed.
"""

[[skills.config]]
path = "/Users/me/.agents/skills/docs-editor/SKILL.md"
enabled = false
```

这种设置适合如下提示词：

```text
Investigate why the settings modal fails to save. Have browser_debugger reproduce it, code_mapper trace the responsible code path, and ui_fixer implement the smallest fix once the failure mode is clear.
```

</ContentModeSwitch>
