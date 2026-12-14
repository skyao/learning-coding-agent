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
collectedAt: 2026-12-04
tags: [多智能体, 上下文工程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：ChatGPT Work 和 Codex 可以并行生成专门的 agent 并在一次回复中汇总结果，适合代码库探索、多步骤功能实现等高度并行的任务；每个 subagent 各自做模型与工具工作，因此比单 agent 消耗更多 token。页面以 context pollution 和 context rot 解释其价值，建议并行处理读多写少的任务，并行写入需更谨慎。Codex 内置 `default`、`worker`、`explorer` 三个 agent，自定义 agent 以 TOML 文件放在 `~/.codex/agents/` 或 `.codex/agents/`，必须包含 `name`、`description`、`developer_instructions`。subagent 继承父会话的沙箱与审批设置，`agents.enabled` 默认为 `true`，CLI 用 `/subagents` 切换和查看 agent 线程。

**保留理由**：官方对子 agent 触发方式、线程管理、模型与推理强度选择、权限继承和自定义 agent 文件格式的完整说明。

---

子智能体

ChatGPT Work 和 Codex 可以通过并行启动专门的智能体（agent），然后在一份回复中收集它们的结果，来运行子智能体（subagent）工作流。这对高度并行的复杂任务尤其有帮助，例如代码库探索，或实现一个多步骤的功能计划。

在本地 Codex 客户端中，你还可以为不同任务定义具有不同模型配置和指令的自定义智能体（custom agent）。

## 可用性

<ContentModeSwitch group="codex-surface" id="web">

ChatGPT Work 向符合条件的账号开放子智能体工作流及其活动。

</ContentModeSwitch>

<a id="custom-agents"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

当前的 Codex 版本默认启用子智能体工作流。子智能体的活动会显示在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中。

</ContentModeSwitch>

由于每个子智能体都要完成自己的模型和工具工作，子智能体工作流消耗的 token 比相当的单智能体运行更多。

<ContentModeSwitch group="codex-surface" id="web">

在 ChatGPT Work 中，可以让 ChatGPT 把独立的工作委派给子智能体。这些智能体在 ChatGPT 的托管环境中运行，聊天中会显示它们的活动和结果。在大多数智能等级（intelligence level）下，需要显式请求委派。使用 Ultra 时，当并行智能体确实能显著提升速度或质量，ChatGPT 可以主动委派工作。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

可以在 app 聊天中让 Codex 把工作中相互独立的部分委派给子智能体。当前的本地 Codex 版本会在你直接要求时，或在适用的 `AGENTS.md` 或技能（skill）指令要求委派时进行委派。app 会呈现每个子智能体线程，让你查看它的工作以及返回给主聊天的摘要。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

可以在交互式 CLI 会话中让 Codex 使用子智能体。Codex 也可以遵循要求委派的适用 `AGENTS.md` 或技能指令。使用 `/subagents` 可以在智能体线程运行时查看它们并在其间切换。主线程会把子智能体的结果汇总到自己的最终回复中。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

可以在 IDE 聊天中让 Codex 把工作中相互独立的部分委派给子智能体。Codex 也可以遵循要求委派的适用 `AGENTS.md` 或技能指令。当后台智能体界面可用时，活动的子智能体会显示在输入框上方。展开面板可以查看它们的状态、停止所有活动的子智能体，或打开某个子智能体线程。

</ContentModeSwitch>

## 为什么子智能体工作流有帮助

即使上下文窗口很大，模型也有极限。如果你把嘈杂的中间输出（例如探索笔记、测试日志、堆栈跟踪和命令输出）灌进主聊天（你在这里定义需求、约束和决策），会话随时间推移可能变得不那么可靠。

这通常被描述为：

- **上下文污染（context pollution）**：有用的信息被嘈杂的中间输出掩埋。
- **上下文腐化（context rot）**：随着聊天中充满相关性更低的细节，性能逐渐下降。

背景资料见 Chroma 关于[上下文腐化](https://research.trychroma.com/context-rot)的文章。

子智能体工作流把嘈杂的工作移出主线程，从而有所帮助：

- 让**主智能体**专注于需求、决策和最终输出。
- 并行运行专门的**子智能体**来做探索、测试或日志分析。
- 返回子智能体的**摘要**，而不是原始的中间输出。

当工作可以独立并行推进时，它们还能节省时间；它们把规模更大的任务拆成有边界的片段，让这些任务更易处理。例如，Codex 可以把对数百万 token 文档的分析拆成更小的问题，再把提炼出的要点返回给主线程。

作为起点，对读多写少的任务（如探索、测试、分诊和总结）使用并行智能体。对并行写入较重的工作流要更谨慎，因为同时修改代码的智能体可能造成冲突并增加协调开销。

## 核心术语

Codex 在子智能体工作流中使用几个相关术语：

- **子智能体工作流**：Codex 运行并行智能体并合并其结果的流程。
- **子智能体**：Codex 为处理特定任务而启动的委派智能体。
- **智能体线程**：子智能体在其中完成工作的线程。受支持的客户端允许你打开这些线程查看进度或结果。

## 触发子智能体工作流

<ContentModeSwitch group="codex-surface" id="web">

在大多数智能等级下，直接要求使用子智能体或并行智能体工作。Ultra 启用了主动委派，因此 ChatGPT 无需单独请求即可委派合适的独立工作。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

直接要求使用子智能体或并行智能体工作。当适用的项目或技能指令要求时，Codex 也可以进行委派。

</ContentModeSwitch>

在实践中，手动触发意味着使用直接指令，例如「spawn two agents」「delegate this work in parallel」或「use one agent per point」。子智能体工作流消耗的 token 比相当的单智能体运行更多，因为每个子智能体都要完成自己的模型和工具工作。

一个好的子智能体提示词应当说明如何划分工作、Codex 是否应等待所有智能体完成后继续，以及要返回什么摘要或输出。

```text
Review this branch with parallel subagents. Spawn one subagent for security risks, one for test gaps, and one for maintainability. Wait for all three, then summarize the findings by category with file references.
```

## 选择模型与推理强度

不同的智能体需要不同的模型和推理设置。

<ContentModeSwitch group="codex-surface" id="web">

在 ChatGPT Work 中，从输入框选择模型和智能等级。可用的智能等级可能包括 **Light**、**Medium**、**High**、**Extra High** 和 **Max**，具体取决于所选模型。**Ultra** 只对符合条件的账号和受支持的模型开放。它使用最大推理强度，并允许 ChatGPT 主动把合适的工作委派给子智能体。

在其他智能等级下，如果想并行委派工作，需要显式要求子智能体。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

如果你没有配置子智能体模型或 `model_reasoning_effort`，子智能体会继承父智能体的模型和推理强度。如果显式的启动请求或 `[agents]` 默认值选定了一个模型，但没有给出显式或配置的推理强度，子智能体就使用该模型的默认推理强度。要为每项任务在智能、速度和价格之间取得平衡，可以在提示词中指定模型或推理强度，在 `config.toml` 中配置 `[agents]` 默认值，或直接在自定义智能体文件中设置 `model` 和 `model_reasoning_effort`。例如，用 `gpt-6-luna` 做快速扫描，或为更严苛的任务提高 Sol 的推理强度。

如果你的[计划与客户端](https://learn.chatgpt.com/docs/pricing#feature-availability)支持，日常任务可以先用 Sol。否则，从你的模型选择器中选择一个模型。较轻、低成本的工作可以用 `gpt-6-luna`。

### 模型选择

- **`gpt-6.2-sol`**：日常智能体用 Sol，它们会做计划、使用工具并检查自己的工作。
- **`gpt-6-luna`**：用于处理清晰、可重复或高量工作的快速、范围狭窄的智能体。

### 推理强度（`model_reasoning_effort`）

当父智能体使用 GPT-6.2 Astra 或 GPT-6.2 Sol 时，子智能体可以先用相同的模型和推理强度。需要更深入调查的子任务可以提高强度，快速扫描可以降低强度。如果你显式选择 GPT-6 Luna，可以从 `high` 开始。对 GPT-6 Astra，可以从 `low` 开始。

- **`ultra`**：在所选模型支持时，用于最深入的推理。
- **`max`** 和 **`xhigh`**：在所选模型支持这些级别时，用于格外严苛的推理。
- **`high`**：用于智能体需要追踪复杂逻辑、检查假设或处理边缘情况的任务（例如审查或安全方向的智能体）。
- **`medium`**：平衡速度与深度。
- **`low`**：用于任务直截了当、最看重速度的情况。

更高的推理强度会增加响应时间和 token 用量，但对复杂工作可以提升质量。详情见[模型](https://learn.chatgpt.com/docs/models)、[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

</ContentModeSwitch>

## 编排与线程控制

ChatGPT 或 Codex 负责跨智能体的编排，包括启动新的子智能体、转交后续指令、等待结果以及关闭智能体线程。

当许多智能体在运行时，Codex 会等到所有请求的结果都可用，然后返回一份汇总回复。

<ContentModeSwitch group="codex-surface" id="web">

在大多数智能等级下，ChatGPT 在收到直接请求后启动智能体。使用 Ultra 时，当并行工作有用，ChatGPT 也可以主动委派。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

当前的本地 Codex 版本在收到直接请求或适用的项目或技能指令后启动智能体。

</ContentModeSwitch>

想看实际效果，可以在你的项目上试试下面的提示词：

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

打开 **Subagents** 可以看到只读的 **Active** 和 **Done** 列表。选择一个已完成的子智能体，查看其详情和结果。网页版侧边栏会报告子智能体的活动，但不提供停止或引导单个子智能体的控件。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

- 从主线程显示的活动打开某个子智能体线程，查看它的工作。
- 直接让 Codex 引导正在运行的子智能体、停止它，或关闭已完成的子智能体线程。

> 插图：Codex 桌面应用聊天，显示两个子智能体在并行工作。

> 插图：Codex 桌面应用的 Subagents 面板，没有活动的子智能体，有三项已完成的审计。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

- 在 CLI 中使用 `/subagents` 在活动的智能体线程之间切换，并查看正在进行的线程。
- 直接让 Codex 引导正在运行的子智能体、停止它，或关闭已完成的智能体线程。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

- 当后台智能体面板可用时，展开它以查看状态、停止活动的子智能体，或打开某个子智能体线程。
- 直接让 Codex 引导正在运行的子智能体、停止它，或关闭已完成的子智能体线程。

</ContentModeSwitch>

## 审批与沙箱控制

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

子智能体继承你当前的沙箱策略。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

ChatGPT Work 在其托管环境中运行子智能体，不提供本地 Codex 沙箱或审批模式控制。子智能体使用父聊天可用的工具。网站和连接器的权限仍然因工具而异。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

子智能体继承在输入框下方选择的权限模式。在让 Codex 委派工作之前，先为父回合选择好权限模式。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在交互式 CLI 会话中，即使你正在看主线程，审批请求也可能来自不活跃的智能体线程。审批浮层会显示来源线程的标签，你可以按 `o` 打开该线程，然后再批准、拒绝或回答该请求。

在非交互式流程中，或者当某次运行无法呈现新的审批时，需要新批准的操作会失败，Codex 会把错误反馈给父工作流。

子智能体继承父回合当前的沙箱与审批设置，包括通过 `/permissions` 或 `--yolo` 所做的更改。自定义智能体文件无法替换这些设置。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

子智能体继承在输入框下方选择的权限模式。在让 Codex 委派工作之前，先为父回合选择好权限模式。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

在父会话上设置沙箱和审批控制。自定义智能体指令可以要求智能体避免编辑，但不会创造独立的只读沙箱。

## 自定义智能体

Codex 自带内置智能体：

- `default`：通用的兜底智能体。
- `worker`：专注于实现与修复的执行型智能体。
- `explorer`：读操作为主的代码库探索智能体。

要定义自己的自定义智能体，可以把独立的 TOML 文件放在 `~/.codex/agents/`（个人智能体）或 `.codex/agents/`（项目范围的智能体）下。

每个文件定义一个自定义智能体。自定义智能体可以更改模型设置和指令，或禁用受支持的能力。它们继承父级的权限、提供方（provider）和 MCP 服务器；自定义智能体文件无法覆盖这些设置。

每个独立的自定义智能体文件都必须定义：

- `name`
- `description`
- `developer_instructions`

如果自定义智能体文件设置了 `model` 或 `model_reasoning_effort`，以文件中的值为准。在应用该文件之前，Codex 会依次按显式启动值、对应的 `[agents]` 默认值、父级的值来解析各项设置。如果显式启动请求或 `[agents]` 默认值选定了一个模型，而两者都没有提供推理强度，Codex 就使用该模型的默认强度。只设置 `model` 的自定义智能体文件会保留此前解析出的强度。如果所选模型不支持该强度，或你想要不同的强度，也要在文件里设置 `model_reasoning_effort`。技能从父级继承，自定义智能体可以用 `skills.config` 禁用个别技能。

### 全局设置

全局的子智能体设置仍位于[配置](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence)中的 `[agents]` 下。

| 字段                                        | 类型    | 必需     | 用途                                                         |
| ------------------------------------------- | ------- | :------: | ----------------------------------------------------------- |
| `agents.enabled`                            | boolean |    否    | 启用或禁用多智能体工具。                                     |
| `agents.max_concurrent_threads_per_session` | number  |    否    | 限制同时打开的已启动智能体线程数，不含主线程。               |
| `agents.default_subagent_model`             | string  |    否    | 设置已启动智能体的默认模型。                                 |
| `agents.default_subagent_reasoning_effort`  | string  |    否    | 设置已启动智能体的默认推理强度。                             |
| `agents.interrupt_message`                  | boolean |    否    | 智能体回合被中断时，记录一条模型可见的消息。                 |

**说明：**

- `agents.enabled` 默认为 `true`。设为 `false` 可禁用多智能体工具。
- 如果不设置 `agents.max_concurrent_threads_per_session`，Codex 会选择默认值。已有配置可以继续把 `agents.max_threads` 当作旧版别名使用。
- 显式启动值会覆盖 `agents.default_subagent_model` 和 `agents.default_subagent_reasoning_effort`。
- `agents.interrupt_message` 默认为 `true`。设为 `false` 可把模型可见的中断消息从智能体上下文中省略。
- 如果自定义智能体的名称与内置智能体（如 `explorer`）相同，以你的自定义智能体为准。

### 自定义智能体文件格式

| 字段                     | 类型   | 必需 | 用途                                                     |
| ------------------------ | ------ | :--: | -------------------------------------------------------- |
| `name`                   | string |  是  | Codex 在启动或指代该智能体时使用的名称。                 |
| `description`            | string |  是  | 面向人的说明，指出 Codex 应在何时使用该智能体。          |
| `developer_instructions` | string |  是  | 定义智能体行为的核心指令。                               |

使用 `model`、`model_reasoning_effort`、`model_reasoning_summary` 和 `model_verbosity` 自定义模型行为。它们可接受的值见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

要削减自定义智能体的能力，可以把受支持的功能键设为 `false`：`features.shell_tool`、`features.apps`、`features.plugins`、`features.memories` 或 `features.request_permissions_tool`。用 `skills.config` 禁用个别技能，或用 `skills.bundled.enabled = false` 禁用捆绑技能。设置 `skills.include_instructions = false` 可省略自动的技能指令块。托管的要求（managed requirements）仍然生效。

其他会话设置，包括 `sandbox_mode`、`approval_policy`、`model_provider` 和 `mcp_servers`，放在自定义智能体文件里不会覆盖父配置。服务层级（service tier）同样遵循根会话的偏好。把 MCP 服务器配置在父会话中，智能体才能使用它们。

Codex 通过 `name` 字段识别自定义智能体。让文件名与智能体名称一致是最简单的约定，但 `name` 字段才是判断依据。

### 自定义智能体示例

最好的自定义智能体范围狭窄且有主见。给每个智能体一件明确的职责、与该职责匹配的工具面，以及防止它漂移到相邻工作的指令。

reviewer 和 browser debugger 示例在 app 或 CLI 中使用 Sol。对于你还要在 IDE 扩展中运行的自定义智能体，请选择一个在每个客户端都可用的 `model`，例如 `gpt-6.1-sol`。

#### 示例 1：PR 审查

这个模式把审查拆成三个专注的自定义智能体：

- `pr_explorer` 梳理代码库并收集证据。
- `reviewer` 查找正确性、安全和测试风险。
- `docs_researcher` 通过专用 MCP 服务器核对框架或 API 文档。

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

这套设置很适合这样的提示词：

```text
Review this branch against main. Have pr_explorer map the affected code paths, reviewer find real risks, and docs_researcher verify the framework APIs that the patch relies on.
```

#### 示例 2：前端集成调试

这个模式适合 UI 回归、不稳定的浏览器流程，或跨越应用代码和运行中产品的集成缺陷。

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

这套设置很适合这样的提示词：

```text
Investigate why the settings modal fails to save. Have browser_debugger reproduce it, code_mapper trace the responsible code path, and ui_fixer implement the smallest fix once the failure mode is clear.
```

</ContentModeSwitch>
