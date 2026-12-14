---
title: "Agent 循环如何工作"
linkTitle: "Agent SDK：Agent 循环"
date: 2026-12-02
originalTitle: "How the agent loop works"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/agent-loop"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Agent SDK 运行与 Claude Code 相同的执行循环：Claude 收到提示、系统提示词、工具定义和历史后评估状态，请求工具调用，SDK 执行并把结果送回，重复到某次响应不含工具调用，再返回带文本、token 用量、费用和 session ID 的 ResultMessage。一个「修复 auth.ts 失败测试」的示例共四个 turn（三个带工具调用，一个纯文本收尾）。循环产出 SystemMessage、AssistantMessage、UserMessage、StreamEvent、ResultMessage 五类核心消息；内置工具分文件、搜索、执行、Web、Discovery、编排几类，只读工具可并发，Edit/Write/Bash 等改状态的工具顺序执行。可用 max_turns、max_budget_usd（含子 agent 开销）、effort、permission_mode（default、acceptEdits、plan、dontAsk、auto、bypassPermissions）控制循环；上下文随 turn 累积，接近自动压缩窗口时自动压缩，并提供 PreCompact hook、CLAUDE.md 摘要指令和会话 resume/fork。

**保留理由**：给出 Claude Code agent 循环的消息生命周期、工具并发规则、预算与权限控制、上下文压缩钩子等实现层面的细节。

---

Agent 循环（agent loop）如何工作

> 了解驱动你的 SDK 智能体的消息生命周期、工具执行、上下文窗口与架构。

Agent SDK 让你把 Claude Code 的自主智能体循环（agent loop）嵌入自己的应用。SDK 是一个独立软件包，让你以编程方式控制工具、权限、费用上限和输出。

TypeScript 和 Python 两个 SDK 都内置了原生的 Claude Code 二进制文件，因此大多数安装无需另外安装 Claude Code。需要另行安装的情形见[快速入门的安装说明](https://code.claude.com/docs/en/agent-sdk/quickstart.md)。

当你启动一个智能体时，SDK 运行的是[驱动 Claude Code 的同一个执行循环](https://code.claude.com/docs/en/how-claude-code-works.md#the-agentic-loop)：Claude 评估你的提示，调用工具采取行动，接收结果，如此重复直到任务完成。本页说明这个循环内部发生了什么，以便你高效地构建、调试和优化智能体。

## 循环概览

每个智能体会话都遵循相同的周期：

![Agent 循环示意图：你的提示进入智能体循环，Claude 在其中评估，并要么请求工具调用（其结果反馈回另一次评估），要么返回最终答案](images/img-01-e2e7f8.svg)

1. **接收提示。** Claude 收到你的提示，以及系统提示词、工具定义和对话历史。SDK 产出一条 [`SystemMessage`](#message-types)，其 `subtype` 为 `"init"`，包含会话元数据。
2. **评估并响应。** Claude 评估当前状态并决定如何推进。它可能以文本回复、请求一次或多次工具调用，或两者兼有。SDK 产出一条或多条 [`AssistantMessage`](#message-types) 对象，每个内容块一条，例如一个文本块或一个工具调用请求。
3. **执行工具。** SDK 运行每个请求的工具并收集结果。每一组工具结果都反馈给 Claude 供下一次决策。你可以用[钩子（hook）](https://code.claude.com/docs/en/agent-sdk/hooks.md)在工具调用运行前拦截、修改或阻止它们。
4. **重复。** 第 2 步和第 3 步作为一个周期重复。Claude 持续调用工具并处理结果，直到它产生一个不含工具调用的响应。
5. **返回结果。** SDK 产出一条带文本响应的最终 [`AssistantMessage`](#message-types)（不含工具调用），随后是一条 [`ResultMessage`](#message-types)，含最终文本、token 用量、费用和会话 ID。

像「这里有哪些文件？」这样的简单问题可能花两到三个 [turn](#turns-and-messages)：一到两次调用 `Glob`，然后一次回复结果。像「重构 auth 模块并更新测试」这样的复杂任务，则可能在许多 turn 中串联几十次工具调用，Claude 在每次结果后做出调整。

## turn 与消息

turn 是循环中的一趟：Claude 产生输出，如果输出包含工具调用，SDK 执行它们并把结果自动送回 Claude。这个过程不会把控制权交回你的代码。turn 会持续到 Claude 产生不含工具调用的输出为止，此时循环结束并交付最终结果。

设想一下提示「Fix the failing tests in auth.ts」的完整会话会是什么样。

首先，SDK 把你的提示发给 Claude，并产出一条带会话元数据的 [`SystemMessage`](#message-types)。然后循环开始：

1. **第 1 个 turn：** Claude 调用 `Bash` 运行 `npm test`。SDK 产出一条带工具调用的 [`AssistantMessage`](#message-types)，执行该命令，然后产出一条带输出（三个失败）的 [`UserMessage`](#message-types)。
2. **第 2 个 turn：** Claude 对 `auth.ts` 和 `auth.test.ts` 调用 `Read`。SDK 为每次调用产出一条 `AssistantMessage`，并返回文件内容。
3. **第 3 个 turn：** Claude 调用 `Edit` 修复 `auth.ts`，然后调用 `Bash` 重新运行 `npm test`。三个测试全部通过。SDK 为每次调用产出一条 `AssistantMessage`。
4. **最后一个 turn：** Claude 产生一个纯文本、不含工具调用的响应：「已修复 auth 的 bug，现在三个测试都通过了。」SDK 产出一条带这段文本的最终 `AssistantMessage`，然后产出一条 [`ResultMessage`](#message-types)，含同样的文本以及费用和用量。

这就是四个 turn：三个带工具调用，一个最终的纯文本响应。

你可以用 `max_turns` / `maxTurns` 给循环设上限。每个带工具调用的 turn 计一个，外加最终纯文本响应的一个。若没有这个额外的 turn，运行会以 subtype 为 `error_max_turns` 的 `ResultMessage` 结束，且没有最终响应。例如，在上面这个循环里设 `max_turns=2`，会在编辑步骤之前就停下。你也可以用 `max_budget_usd` / `maxBudgetUsd` 按花费阈值来限制 turn 数。

不设限制时，循环会一直运行到 Claude 自己结束，这对范围明确的任务没问题，但对开放式提示（「改进这个代码库」）可能会跑很久。为生产环境的智能体设一个预算是个不错的默认做法。选项参考见下文[turn 与预算](#turns-and-budget)。

## 消息类型

循环运行时，SDK 产出消息流。每条消息都带一个类型，告诉你它来自循环的哪个阶段。五种核心类型是：

* **`SystemMessage`：** 会话生命周期事件。`subtype` 字段区分它们：

  * `"init"`：该次运行的会话元数据。当 `SessionStart` 或 `Setup` hook 在会话启动期间运行时，其 [hook 生命周期消息](https://code.claude.com/docs/en/agent-sdk/typescript.md#sdkhookstartedmessage)先于 `init` 消息到达
  * `"compact_boundary"`：在[压缩](#automatic-compaction)之后触发
  * `"informational"`：循环发出的纯文本状态横幅
  * `"worker_shutting_down"`：宿主正在退出，或 Remote Control 已断开

  在 TypeScript 中，除 `"init"` 之外的每种 subtype 在 [`SDKMessage` 联合类型](https://code.claude.com/docs/en/agent-sdk/typescript#sdkmessage)里都是独立的类型，而不是 `SDKSystemMessage` 的 subtype。
* **`AssistantMessage`：** Claude 响应中每个内容块都会发一条，包括最终的纯文本响应。每条携带单个内容块，例如文本或工具调用，同一次响应产生的多条消息共享一个消息 ID。
* **`UserMessage`：** 每次工具执行后发出，携带发回 Claude 的工具结果内容。你中途流式输入的任何用户输入也会产生它。
* **`StreamEvent`：** 仅在启用部分消息时发出。包含原始 API 流式事件（文本增量、工具输入块）。见[流式响应](https://code.claude.com/docs/en/agent-sdk/streaming-output.md)。
* **`ResultMessage`：** 标记智能体循环的结束。包含最终文本结果、token 用量、费用和会话 ID。检查 `subtype` 字段以判断任务是成功还是触及了限制。少数尾随系统事件（如 `prompt_suggestion`）可能在其后到达，因此要迭代到流结束，而不是在拿到结果时就中断。见[处理结果](#handle-the-result)。

这五种类型覆盖了整个智能体循环的生命周期。两个 SDK 还会产出速率限制状态、任务通知之类的可观测性事件，但这些事件不是驱动循环所必需的。完整列表见 [Python 消息类型参考](https://code.claude.com/docs/en/agent-sdk/python.md#message-types)与 [TypeScript 消息类型参考](https://code.claude.com/docs/en/agent-sdk/typescript.md#message-types)。

### 处理消息

处理哪些消息取决于你在构建什么：

* **只要最终结果：** 处理 `ResultMessage`，获取输出、费用，以及任务是成功还是触及了限制。
* **进度更新：** 处理 `AssistantMessage`，查看 Claude 每个 turn 在做什么，包括它调用了哪些工具。
* **实时流式传输：** 启用部分消息（Python 中是 `include_partial_messages`，TypeScript 中是 `includePartialMessages`），以获得实时的 `StreamEvent` 消息。见[实时流式响应](https://code.claude.com/docs/en/agent-sdk/streaming-output.md)。

如何检查消息类型取决于 SDK：

* **Python：** 用 `isinstance()` 对照从 `claude_agent_sdk` 导入的类来检查消息类型（例如 `isinstance(message, ResultMessage)`）。
* **TypeScript：** 检查 `type` 字符串字段（例如 `message.type === "result"`）。`AssistantMessage` 和 `UserMessage` 把原始 API 消息包在 `.message` 字段里，因此内容块位于 `message.message.content`，而不是 `message.content`。

> [accordion] 示例：检查消息类型并处理结果
>
> ```python Python
> import asyncio
> from claude_agent_sdk import query, AssistantMessage, ResultMessage, TextBlock, ToolUseBlock
>
>
> async def main():
>     try:
>         async for message in query(prompt="Summarize this project"):
>             if isinstance(message, AssistantMessage):
>                 # Each AssistantMessage carries one content block
>                 for block in message.content:
>                     if isinstance(block, TextBlock):
>                         print(f"Claude: {block.text}")
>                     elif isinstance(block, ToolUseBlock):
>                         print(f"Tool call: {block.name}")
>             if isinstance(message, ResultMessage):
>                 if message.subtype == "success":
>                     print(message.result)
>                 else:
>                     print(f"Stopped: {message.subtype}")
>     except Exception as error:
>         # A single-shot query() raises after yielding an error result. If the
>         # failure was an error result, the error subtype branches above have
>         # already run; connection or process failures yield no result message.
>         print(f"Session ended with an error: {error}")
>
>
> asyncio.run(main())
> ```
>
> ```typescript TypeScript
> import { query } from "@anthropic-ai/claude-agent-sdk";
>
> try {
>   for await (const message of query({ prompt: "Summarize this project" })) {
>     if (message.type === "assistant") {
>       // Each assistant message carries one content block
>       for (const block of message.message.content) {
>         if (block.type === "text") {
>           console.log(`Claude: ${block.text}`);
>         } else if (block.type === "tool_use") {
>           console.log(`Tool call: ${block.name}`);
>         }
>       }
>     }
>     if (message.type === "result") {
>       if (message.subtype === "success") {
>         console.log(message.result);
>       } else {
>         console.log(`Stopped: ${message.subtype}`);
>       }
>     }
>   }
> } catch (error) {
>   // A single-shot query() throws after yielding an error result. If the
>   // failure was an error result, the error subtype branches above have
>   // already run; connection or process failures yield no result message.
>   console.log(`Session ended with an error: ${error}`);
> }
> ```

## 工具执行

工具让智能体能够采取行动。没有工具，Claude 只能用文本回复。有了工具，Claude 可以读取文件、运行命令、搜索代码，并与外部服务交互。

### 内置工具

SDK 包含驱动 Claude Code 的同一批工具：

| 类别 | 工具 | 作用 |
| :- | :- | :- |
| **文件操作** | `Read`、`Edit`、`Write` | 读取、修改和创建文件 |
| **搜索** | `Glob`、`Grep` | 按模式查找文件，用正则搜索内容 |
| **执行** | `Bash` | 运行 shell 命令、脚本、git 操作 |
| **Web** | `WebSearch`、`WebFetch` | 搜索网络，抓取并解析页面 |
| **发现（Discovery）** | `ToolSearch` | 按需动态查找和加载工具，而不是预先加载全部工具 |
| **编排** | `Agent`、`Skill`、`AskUserQuestion`、`TaskCreate`、`TaskUpdate` | 派生子智能体、调用 skill、询问用户、跟踪任务 |

在[拿不到任务跟踪工具的模型](https://code.claude.com/docs/en/agent-sdk/todo-tracking.md#model-availability)上，Claude Code 只在你主动启用时才提供 `TaskCreate` 和 `TaskUpdate`。

除内置工具外，你还可以：

* 用 [MCP server](https://code.claude.com/docs/en/agent-sdk/mcp.md) **连接外部服务**（数据库、浏览器、API）
* 用[自定义工具处理器](https://code.claude.com/docs/en/agent-sdk/custom-tools.md) **定义自定义工具**
* 通过[设置来源](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md) **加载项目 skill**，获得可复用的工作流

### 工具权限

Claude 根据任务决定调用哪些工具，但那些调用是否允许执行由你控制。用这些选项自动批准工具、阻止工具并设置权限模式：

* **`allowed_tools` / `allowedTools`** 自动批准所列工具。允许工具列表中含 `["Read", "Glob", "Grep"]` 的智能体运行这些工具时无需提示，但存在例外，例如从[网络路径](https://code.claude.com/docs/en/permissions.md#network-paths)读取。未列出的工具仍然可用，对它们需要批准的调用会落到权限模式和 `canUseTool`。
* **`disallowed_tools` / `disallowedTools`** 阻止所列工具，无论其他设置如何。工具运行前规则检查的顺序见[权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)。
* **`permission_mode` / `permissionMode`** 控制你想要多少人工作监督。SDK 按固定顺序结合当前模式与你的允许、拒绝规则进行评估，见[权限如何评估](https://code.claude.com/docs/en/agent-sdk/permissions.md#how-permissions-are-evaluated)。可用模式见[权限模式](#permission-mode)。

你还可以用 `"Bash(npm *)"` 这样的规则限定单个工具，以自动批准特定命令。完整的规则语法见[权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)。

工具被拒绝时，Claude 会收到一条拒绝消息作为工具结果，通常它会尝试另一种方法，或报告无法继续。

### 并行工具执行

当 Claude 在单个 turn 中请求多个工具调用时，两个 SDK 都可让它们并发或顺序运行，取决于工具。只读工具（如 `Read`、`Glob`、`Grep`，以及标记为只读的 MCP 工具）可以并发运行。修改状态的工具（如 `Edit`、`Write`、`Bash`）顺序运行以避免冲突。

自定义工具默认顺序执行。要为自定义工具启用并行执行，请在其注解中设置 `readOnlyHint`。[TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#tool) 和 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#tool) 两个 SDK 都使用 MCP SDK 中的这个字段名。

## 控制循环的运行方式

你可以限制循环运行多少个 turn、花费多少、Claude 推理多深，以及工具在运行前是否需要批准。这些都是 [`ClaudeAgentOptions`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions)（Python）/ [`Options`](https://code.claude.com/docs/en/agent-sdk/typescript#options)（TypeScript）上的字段。

### turn 与预算

| 选项 | 控制什么 | 默认值 |
| :- | :- | :- |
| 最大 turn 数（`max_turns` / `maxTurns`） | [turn](#turns-and-messages)的最大数量 | 无限制 |
| 最大预算（`max_budget_usd` / `maxBudgetUsd`） | 循环停止时的估算花费 | 无限制 |

任一限制被触及时，SDK 返回一条 `ResultMessage`，带对应的错误 subtype（`error_max_turns` 或 `error_max_budget_usd`）。如何检查这些 subtype 见[处理结果](#handle-the-result)，语法见 [`ClaudeAgentOptions`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions) / [`Options`](https://code.claude.com/docs/en/agent-sdk/typescript#options)。

预算上限涵盖[子智能体](https://code.claude.com/docs/en/agent-sdk/subagents.md)：它们的花费计入总额。一旦花费达到上限，再派生子智能体会以 `Budget limit reached` 失败，Claude Code 会停止仍在运行的后台子智能体。这些上限强制行为需要 Claude Code v2.1.217 或更高版本。

使用[流式输入](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)时，某个 turn 因达到最大 turn 数上限而结束时，仍在排队的消息会继续排队。Claude Code 不会把它加入该 turn 的最后一次模型调用。它会为这条消息开启一个新的 turn，最大 turn 数在该 turn 重新开始计数。预算总额继续跨消息累积，一旦花费达到 `maxBudgetUsd`，同一对话中之后的消息会以 `error_max_budget_usd` 结果结束。执行一次 [`/clear`](https://code.claude.com/docs/en/agent-sdk/cost-tracking) 会重新开始计算预算。

#### 预算余量

Claude Code 在模型响应到达后才将花费与 `max_budget_usd` / `maxBudgetUsd` 上限比较，因为每次响应的费用来自 API 随该响应返回的 token 用量。触及上限的那次响应仍会完成，并计入 [`total_cost_usd`](https://code.claude.com/docs/en/agent-sdk/cost-tracking#get-the-total-cost-of-a-query)。因此花费可能超出上限，最多超出这一次响应的费用，外加当时仍在运行的子智能体在停止前所花的费用。设定上限时请为这部分留出余量。

### effort 等级

`effort` 选项控制 Claude 投入多少推理。较低的 effort 等级每个 turn 使用更少 token，并降低成本。并非所有模型都支持 effort 参数。哪些模型支持见 [effort](https://platform.claude.com/docs/en/build-with-claude/effort)。

| 等级 | 行为 | 适合 |
| :- | :- | :- |
| `"low"` | 最少推理，响应快 | 文件查找、列出目录 |
| `"medium"` | 均衡推理 | 日常编辑、标准任务 |
| `"high"` | 详尽分析 | 重构、调试 |
| `"xhigh"` | 扩展的推理深度 | [支持它的模型](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)上的编码与智能体任务 |
| `"max"` | 最大推理深度 | 需要深入分析的多步问题 |

如果你不设置 `effort`，Claude Code 会自行确定 effort 等级，顺序如[调整 effort 等级](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)所述。

> [!NOTE]
>
> `effort` 在每次响应内部以延迟和 token 成本换取推理深度。[扩展思考](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)会在输出中产生 `thinking` 块，[Python](https://code.claude.com/docs/en/agent-sdk/python.md#thinkingconfig)或 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#thinkingconfig) 的 `ThinkingConfig` 上的 `display` 字段控制你是否收到其文本。

对于做简单、范围明确任务（如列出文件或运行单次 grep）的智能体，使用较低的 effort 以降低成本和延迟。在 [session](https://code.claude.com/docs/en/sub-agents.md#choose-an-effort-level) 的顶层 `query()` 选项中设置 `effort`，或用 [`AgentDefinition`](https://code.claude.com/docs/en/agent-sdk/subagents#agentdefinition-configuration) 上的 `effort` 字段按子智能体设置，以覆盖会话级别。

### 权限模式

权限模式选项（Python 中是 `permission_mode`，TypeScript 中是 `permissionMode`）控制智能体在使用工具前是否请求批准：

| 模式 | 行为 | 用途 |
| :- | :- | :- |
| `"default"` | 需要批准且未被允许规则覆盖的工具调用会触发你的 `canUseTool` 回调；没有回调则拒绝 | 带自定义批准回调的交互式应用 |
| `"acceptEdits"` | 自动批准你的[工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)内的文件编辑和常见文件系统命令（`mkdir`、`touch`、`mv`、`cp` 等）；其他 Bash 命令遵循默认规则 | 你信任 Claude 的编辑并想要更快的迭代，例如原型阶段或在隔离目录中工作时 |
| `"plan"` | Claude 探索并规划。用 Claude 的文件工具所做的编辑即使匹配允许规则也会进入你的 `canUseTool` 回调 | 你希望 Claude 先产出计划，例如代码审查时或大型改动之前 |
| `"dontAsk"` | 从不提示。经[权限规则](https://code.claude.com/docs/en/settings-reference.md#permission-settings)预先批准的工具会运行，在 `default` 模式下无需批准即可运行的调用（例如读取工作目录内的文件）也会运行。其他本会提示的调用一律拒绝，不过你安装的 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 仍可批准[其中部分调用](https://code.claude.com/docs/en/permissions.md#precedence-among-rules-hooks-and-mods)。少数调用，例如[从网络路径读取](https://code.claude.com/docs/en/permissions.md#network-paths)，即使你已允许也会被拒绝。列表见[不询问模式](https://code.claude.com/docs/en/agent-sdk/permissions.md#don’t-ask-mode-dontask) | 无人可批准调用的无头智能体 |
| `"auto"` | 用模型分类器审查 shell 命令和网络请求等操作，对它审查的每个操作决定放行或阻止。可用性和决策顺序见[auto 模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) | 仍希望对工具使用保留安全护栏的自主智能体 |
| `"bypassPermissions"` | 不经批准直接运行工具调用，包括调用你未列入 `allowedTools` 的工具。少数调用仍会进入你的 `canUseTool` 回调，列在[绕过权限模式](https://code.claude.com/docs/en/agent-sdk/permissions.md#bypass-permissions-mode-bypasspermissions)下。在 TypeScript SDK 中，还要求 `options` 里的 `allowDangerouslySkipPermissions: true`。在 Unix 上以 root 运行时不能使用。仅在智能体的操作无法影响你在意系统的隔离环境中使用 | CI、容器或其他隔离环境 |

对于交互式应用，使用 `"default"` 并提供工具批准回调来呈现批准提示。对于在开发机上编辑文件的智能体，使用 `"acceptEdits"`。把 `"bypassPermissions"` 留给 CI、容器或其他隔离环境。完整细节见[权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)。

### 模型

设置 `model` 选项以选择运行会话的模型。更多信息见[选择模型](https://code.claude.com/docs/en/agent-sdk/configuration.md#choose-a-model)。

## 上下文窗口

上下文窗口是 Claude 在会话期间可用的信息总量。它在会话内的 turn 之间不会重置。所有内容都会累积：系统提示词、工具定义、对话历史、工具输入和工具输出。在 turn 之间保持不变的内容（系统提示词、工具定义、CLAUDE.md）会自动进行[提示词缓存（prompt caching）](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)，降低重复前缀的成本和延迟。自定义系统提示词或 `append` 文本如何影响跨会话的缓存复用，见[修改系统提示词](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts.md#improve-prompt-caching-across-users-and-machines)。

### 什么占用上下文

以下是各组成部分在 SDK 中如何影响上下文：

| 来源 | 何时加载 | 影响 |
| :- | :- | :- |
| **系统提示词** | 每次请求 | 少量固定开销，始终存在 |
| **CLAUDE.md 文件** | 会话启动时，通过 [`settingSources`](https://code.claude.com/docs/en/agent-sdk/claude-code-features) | 每次请求都含完整内容（但会提示词缓存） |
| **工具定义** | 像 Bash、Read、Edit 这样的核心内置工具每次请求都加载；MCP 工具和其他内置工具按需加载，[工具搜索](https://code.claude.com/docs/en/agent-sdk/mcp.md#mcp-tool-search)默认推迟它们 | 在[配置工具搜索](https://code.claude.com/docs/en/agent-sdk/tool-search.md#configure-tool-search)所列情形下，每个 schema 都预先加载 |
| **对话历史** | 随 turn 累积 | 每个 turn 增长：提示、响应、工具输入、工具输出 |
| **skill 描述** | 会话启动时，通过设置来源 | 简短摘要；完整内容仅在调用时加载 |

大量的工具输出会占用可观的上下文。读取一个大文件或运行输出冗长的命令，单在某个 turn 里就可能用掉数千 token。上下文跨 turn 累积，因此工具调用多的长会话会比短会话积累多得多的上下文。

### 自动压缩

当对话接近[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#default-auto-compact-thresholds)时，SDK 会自动压缩它，将较早的历史总结以腾出空间，并保留你最近的交流和关键决策。发生此事时，SDK 在流中发出一条 `type: "system"`、`subtype: "compact_boundary"` 的消息。在 Python 中这是一个 `SystemMessage`，在 TypeScript 中它是单独的 `SDKCompactBoundaryMessage` 类型。

压缩用摘要替换较早的消息，因此对话早期的一些具体指示可能不会被保留。持久性的规则应写进 CLAUDE.md（通过 [`settingSources`](https://code.claude.com/docs/en/agent-sdk/claude-code-features) 加载），而不是放在初始提示里，因为 CLAUDE.md 的内容每次请求都会重新注入。

你可以用几种方式自定义压缩行为：

* **CLAUDE.md 中的总结指示：** 压缩器像读取其他上下文一样读取你的 CLAUDE.md，因此你可以写一个章节，告诉它总结时要保留什么。压缩器按意图匹配，所以章节标题的形式不限。
* **`PreCompact` 钩子：** 在压缩发生前运行自定义逻辑，例如归档完整转录。该 hook 接收 `trigger` 字段（`manual` 或 `auto`）。见[钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md)。
* **手动压缩：** 把 `/compact` 作为提示字符串发送，按需触发压缩。以这种方式发送的命令是普通的 SDK 输入。见[按名称分派命令](https://code.claude.com/docs/en/agent-sdk/skills.md#dispatch-commands-by-name)。

> [accordion] 示例：CLAUDE.md 中的总结指示
>
> 在项目的 CLAUDE.md 中加一个章节，告诉压缩器要保留什么。标题名称没有特殊含义；用任何清晰的标签即可。
>
> ```markdown CLAUDE.md
> # Summary instructions
>
> When summarizing this conversation, always preserve:
> - The current task objective and acceptance criteria
> - File paths that have been read or modified
> - Test results and error messages
> - Decisions made and the reasoning behind them
> ```

### 保持上下文高效

给长时间运行的智能体的几点策略：

* **用子智能体处理子任务。** 子智能体只返回其最终响应，因此你主智能体的上下文只增加一段摘要，而不是子任务的转录。
* **审慎选择工具。** 每个工具定义都占用上下文空间。用 [`AgentDefinition`](https://code.claude.com/docs/en/agent-sdk/subagents#agentdefinition-configuration) 上的 `tools` 字段把子智能体限定在所需的最小集合。
* **留意 MCP server 的开销。** [MCP 工具搜索](https://code.claude.com/docs/en/agent-sdk/mcp.md#mcp-tool-search)默认推迟 MCP 工具的 schema 并按需加载。当工具搜索关闭或回退到预先加载时，每个 MCP server 都会把其全部工具 schema 加入每次请求，因此几个工具很多的服务就可能智能体还没开始干活就占用大量上下文。回退适用的配置见[配置工具搜索](https://code.claude.com/docs/en/agent-sdk/tool-search.md#configure-tool-search)。
* **日常任务用较低的 effort。** 对只需读文件或列目录的智能体把 [effort](#effort-level) 设为 `"low"`。这会减少 token 用量和成本。

各特性上下文开销的详细分解见[理解上下文开销](https://code.claude.com/docs/en/features-overview.md#understand-context-costs)。

## 会话与连续性

与 SDK 的每次交互都会创建或继续一个会话。从 `ResultMessage.session_id`（两个 SDK 都有）捕获会话 ID 以便稍后恢复。TypeScript SDK 还把它作为 init `SystemMessage` 上的直接字段暴露；Python 中它嵌套在 `SystemMessage.data` 里。

恢复时，之前 turn 的完整上下文会被还原：读取过的文件、做过的分析、采取过的操作。你也可以分叉一个会话，切换到另一种做法而不修改原会话。

恢复、继续和分叉模式的完整指南见[会话管理](https://code.claude.com/docs/en/agent-sdk/sessions.md)。要在无状态容器或无服务器主机之间恢复会话，请传入 [`session_store` / `sessionStore` 适配器](https://code.claude.com/docs/en/agent-sdk/session-storage)，让 SDK 把转录镜像到你自己的后端，另一台主机便可恢复它们。Claude Code 子进程仍会先写入本地磁盘。哪份副本在全新会话与从存储恢复的运行中存活，以及如何让本地副本保持临时，见[双写架构](https://code.claude.com/docs/en/agent-sdk/session-storage.md#dual-write-architecture)。

> [!NOTE]
>
> 在 Python 中，`ClaudeSDKClient` 在多次调用间自动处理会话 ID。细节见 [Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md#choosing-between-query-and-claudesdkclient)。

## 处理结果

循环结束时，`ResultMessage` 告诉你发生了什么，并给出输出。`subtype` 字段（两个 SDK 都有）是检查终止状态的主要方式。

| 结果 subtype | 发生了什么 | `result` 字段可用？ |
| :- | :- | :-: |
| `success` | Claude 正常完成任务 | 是 |
| `error_max_turns` | 完成前触及 `maxTurns` 限制 | 否 |
| `error_max_budget_usd` | 完成前触及 `maxBudgetUsd` 限制 | 否 |
| `error_during_execution` | 错误中断了循环（例如请求被取消） | 否 |
| `error_max_structured_output_retries` | 在配置的重试上限内未产出有效的结构化输出：每次尝试都未通过校验，或模型回退撤回了已完成的输出且没有成功的重试 | 否 |

`result` 字段保存最终文本输出，只在 `success` 变体上存在，所以读取前务必先检查 subtype。

所有结果 subtype 都带 `total_cost_usd`、`usage`、`num_turns` 和 `session_id`，因此即使在错误之后你也可以跟踪费用并恢复。为这些情况做好防护：

* 会话崩溃后，最终结果是 `error_during_execution`，其费用字段可能被清零，`stop_reason` 为 `null`，且进程在发出它之后退出。见[会话崩溃后恢复总计](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md#recover-totals-after-a-session-crash)。
* 在 Python 中，`total_cost_usd`、`usage` 和 `model_usage` 类型为可选，因此读取前要检查它们不是 `None`。

`usage` 字段只覆盖主智能体循环。整棵树的 token 与费用统计请用 `modelUsage`，Python 中是 `model_usage`。如何解读 `usage` 各字段见[跟踪费用与用量](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md)。

> [!NOTE]
>
> 当查询以错误结果结束时：
>
> * 单次调用的 `query()` 会先产出最终结果消息，然后抛出包含失败文本的错误，例如 `Reached maximum number of turns`。这个抛出是有意为之。如果你的代码需要在它之后继续，请把循环包在 try 块中。底层的 Claude Code 进程也会以非零代码退出。
> * 流式输入会话会保持存活，你可以继续发送消息，但会话崩溃除外——那会发出最终的 `error_during_execution` 结果并退出进程。
> * 在 TypeScript 中，流式输入会话里对 `query()` 的循环在最后一次响应以错误结果结束时抛出。如果你的代码需要在它之后继续，请把循环包在 try 块中。

结果还包含一个 `stop_reason` 字段（TypeScript 中为 `string | null`，Python 中为 `str | None`），表示模型在最后一个 turn 为什么停止生成。常见值有 `end_turn`（模型正常结束）、`max_tokens`（触及输出 token 限制）和 `refusal`（模型拒绝了请求）。在循环产生的错误结果上，`stop_reason` 携带循环结束前最后一次助手响应的值；会话崩溃后 Claude Code 合成的那条结果则携带 `null`。

要检测拒绝，请检查 `stop_reason === "refusal"`（TypeScript）或 `stop_reason == "refusal"`（Python）。完整类型见 [`SDKResultMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkresultmessage)（TypeScript）或 [`ResultMessage`](https://code.claude.com/docs/en/agent-sdk/python#resultmessage)（Python）。

## 钩子

[钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md)是在循环特定位置触发的回调：工具运行前、工具返回后、智能体结束时，等等。一些常用的 hook 如下：

| 钩子 | 何时触发 | 常见用途 |
| :- | :- | :- |
| `PreToolUse` | 工具执行前 | 校验输入，阻止危险命令 |
| `PostToolUse` | 工具返回后 | 审计输出，触发副作用 |
| `UserPromptSubmit` | 发送提示时 | 向提示注入额外上下文 |
| `Stop` | 智能体结束时 | 校验结果，保存会话状态 |
| `SubagentStart` / `SubagentStop` | 子智能体派生或完成时 | 跟踪并汇总并行任务结果 |
| `PreCompact` | 上下文压缩前 | 在总结前归档完整转录 |

钩子在你的应用进程中运行，不在智能体的上下文窗口内，因此不占用上下文。钩子还能短路循环：拒绝某次工具调用的 `PreToolUse` 钩子 会阻止它执行，Claude 转而收到拒绝消息。

两个 SDK 都支持上述所有事件。TypeScript SDK 还包含 Python 尚不支持的其他事件。完整事件列表、各 SDK 的可用情况和完整回调 API 见[用 hook 控制执行](https://code.claude.com/docs/en/agent-sdk/hooks.md)。

## 综合示例

这个示例把本页的关键概念组合成一个修复失败测试的智能体。它为智能体配置了允许工具（自动批准，使智能体自主运行）、项目设置，以及 turn 数和推理 effort 上的安全限制。循环运行时，它捕获会话 ID 以便日后恢复，处理最终结果，并打印总费用。

由于单次调用的 `query()` 在产出错误结果后会抛出，循环被包在 try 块中，使脚本在触及限制时能干净退出。

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

async def run_agent():
    session_id = None

    try:
        async for message in query(
            prompt="Find and fix the bug causing test failures in the auth module",
            options=ClaudeAgentOptions(
                allowed_tools=[
                    "Read",
                    "Edit",
                    "Bash",
                    "Glob",
                    "Grep",
                ],  # Listing tools here auto-approves them (no prompting)
                setting_sources=[
                    "project"
                ],  # Load CLAUDE.md, skills, hooks from current directory
                max_turns=30,  # Prevent runaway sessions
                effort="high",  # Thorough reasoning for complex debugging
            ),
        ):
            # Handle the final result
            if isinstance(message, ResultMessage):
                session_id = message.session_id  # Save for potential resumption

                if message.subtype == "success":
                    print(f"Done: {message.result}")
                elif message.subtype == "error_max_turns":
                    # Agent ran out of turns. Resume with a higher limit.
                    print(f"Hit turn limit. Resume session {session_id} to continue.")
                elif message.subtype == "error_max_budget_usd":
                    print("Hit budget limit.")
                else:
                    print(f"Stopped: {message.subtype}")
                if message.total_cost_usd is not None:
                    print(f"Cost: ${message.total_cost_usd:.4f}")
    except Exception as error:
        # A single-shot query() raises after yielding an error result. If the
        # failure was an error result, the error subtype branches above have
        # already run; connection or process failures yield no result message.
        print(f"Session ended with an error: {error}")

asyncio.run(run_agent())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

let sessionId: string | undefined;

try {
  for await (const message of query({
    prompt: "Find and fix the bug causing test failures in the auth module",
    options: {
      allowedTools: ["Read", "Edit", "Bash", "Glob", "Grep"], // Listing tools here auto-approves them (no prompting)
      settingSources: ["project"], // Load CLAUDE.md, skills, hooks from current directory
      maxTurns: 30, // Prevent runaway sessions
      effort: "high" // Thorough reasoning for complex debugging
    }
  })) {
    // Save the session ID to resume later if needed
    if (message.type === "system" && message.subtype === "init") {
      sessionId = message.session_id;
    }

    // Handle the final result
    if (message.type === "result") {
      if (message.subtype === "success") {
        console.log(`Done: ${message.result}`);
      } else if (message.subtype === "error_max_turns") {
        // Agent ran out of turns. Resume with a higher limit.
        console.log(`Hit turn limit. Resume session ${sessionId} to continue.`);
      } else if (message.subtype === "error_max_budget_usd") {
        console.log("Hit budget limit.");
      } else {
        console.log(`Stopped: ${message.subtype}`);
      }
      console.log(`Cost: $${message.total_cost_usd.toFixed(4)}`);
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result. If the
  // failure was an error result, the error subtype branches above have
  // already run; connection or process failures yield no result message.
  console.log(`Session ended with an error: ${error}`);
}
```

当智能体成功完成时，示例会打印一行 `Done:`，带智能体对修复的总结，然后打印一行类似 `Cost: $0.0312` 的内容。

## 后续步骤

现在你已了解循环，接下来去哪里取决于你在构建什么：

* **还没运行过智能体？** 从[快速入门](https://code.claude.com/docs/en/agent-sdk/quickstart.md)开始，安装 SDK 并观看一个完整示例端到端运行。
* **准备接入你的项目？** [加载 CLAUDE.md、skill 和文件系统钩子](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md)，让智能体自动遵循项目约定。
* **在构建交互式 UI？** 启用[流式传输](https://code.claude.com/docs/en/agent-sdk/streaming-output.md)，以便在循环运行时显示实时文本和工具调用。
* **需要对智能体能做什么有更紧的控制？** 用[权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)锁定工具访问，并用[钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md)在工具调用执行前审计、阻止或转换它们。
* **运行长时间或昂贵的任务？** 把孤立的工作交给[子智能体](https://code.claude.com/docs/en/agent-sdk/subagents.md)，让主上下文保持精简。
* **作为服务部署？** 容器和无服务器指引见[托管 Agent SDK](https://code.claude.com/docs/en/agent-sdk/hosting.md)，要将会话持久化到你自己的后端见[会话存储](https://code.claude.com/docs/en/agent-sdk/session-storage.md)。

关于智能体循环更广泛的概念图景（非 SDK 专属），见 [Claude Code 如何工作](https://code.claude.com/docs/en/how-claude-code-works.md)。关于在 Claude Code 中设计循环的实用指南，从基于 turn 到基于目标和主动式循环，见博客文章[循环工程：循环入门](https://claude.com/blog/getting-started-with-loops)。
