---
title: "文档：跟踪成本与用量"
linkTitle: "跟踪成本与用量"
date: 2026-12-15
originalTitle: "Track cost and usage"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/cost-tracking"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：文档说明如何跟踪 Agent SDK 的 token 用量和估算成本：`total_cost_usd` 与 `costUSD` 是客户端根据打包价格表（或 `modelPricing`）计算的估算值，不是权威账单数据；当响应 `usage` 报告 `inference_geo: "us"` 时，SDK 将 token 标价乘以 1.1（需要 TypeScript v0.3.239+ 或 Python v0.2.144+）。TypeScript 和 Python 都提供每条助手消息的分步用量与结果消息的累计 `total_cost_usd`、按模型拆分的 `modelUsage`/`model_usage`，并说明 `query()` 调用、步骤和会话三种范围。流式输入模式下每轮发出自己的结果消息，`usage` 只覆盖该轮主循环，而 `total_cost_usd` 和 `modelUsage` 是调用至今累计值；`/clear` 会重置累计，`maxBudgetUsd` 只计算当前调用自身花费。子代理 token 不计入 `usage` 但计入 `total_cost_usd` 与 `modelUsage`；助手消息的分步 `output_tokens` 只是占位值，应从结果消息读取，失败会话和崩溃后也有恢复总额的做法。最后说明缓存 token 字段，以及用 `ENABLE_PROMPT_CACHING_1H` 将默认 5 分钟 TTL 延长到 1 小时或按主对话/其他分别配置 TTL 的方法。

**保留理由**：给出各 SDK 的用量字段与作用域差异、子代理与失败会话的计费细节，以及提示缓存 token 和 TTL 配置方式。

---

跟踪成本与用量

> 了解如何用 Claude Agent SDK 跟踪 token 用量、估算成本并配置提示缓存（prompt caching）。

Claude Agent SDK 为每次与 Claude 的交互提供详细的 token 用量信息。本指南说明如何正确跟踪用量并理解成本报告，尤其是在处理并行工具使用和多步骤对话时。

完整 API 文档见 [TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md) 和 [Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md)。

> [!WARNING]
>
> `total_cost_usd` 和 `costUSD` 字段是客户端估算值，不是权威计费数据。除非有 [`modelPricing`](https://code.claude.com/docs/en/settings-reference#modelpricing) 表生效，否则 SDK 根据构建时打包的价格表在本地计算它们。在以下情况下，它们可能与你的实际账单有偏差：
>
> * 定价变化
> * 安装的 SDK 版本无法识别某个模型
> * 适用客户端无法建模的计费规则
>
> SDK 确实建模的一条计费规则是[数据驻留定价（data residency pricing）](https://platform.claude.com/docs/en/about-claude/pricing#data-residency-pricing)。当响应的 `usage` 报告 `inference_geo: "us"` 时，SDK 会将响应 token 的标价乘以 1.1。网络搜索这类按请求收取的费用不乘。需要 TypeScript Agent SDK v0.3.239 或更高版本，或 Python Agent SDK v0.2.144 或更高版本。
>
> 将这些字段用于开发洞察和大致预算。权威账单见[为你的组织管理成本](https://code.claude.com/docs/en/costs.md#manage-costs-for-your-organization)。不要根据这些字段向最终用户收费或触发财务决策。

## 理解 token 用量

TypeScript 和 Python SDK 暴露相同的用量数据，但字段名不同：

* **TypeScript** 在每条助手消息上提供按步骤的 token 明细（`message.message.id`、`message.message.usage`），在结果消息上通过 `modelUsage` 提供按模型的成本，以及结果消息上的累计总计。
* **Python** 在每条助手消息上以 `message.usage` 和 `message.message_id` 提供按步骤的 token 明细，在结果消息上通过 `model_usage` 提供按模型的成本，以及结果消息上的累计总计 `total_cost_usd`。

两个 SDK 使用相同的底层成本模型，暴露相同的粒度。区别在于字段命名以及按步骤用量嵌套的位置。

成本跟踪依赖于理解 SDK 如何界定用量数据的范围：

* **`query()` 调用**：对 SDK 的 `query()` 函数的一次调用。单次调用可以包含多个步骤：Claude 回应、使用工具、获得结果并再次回应。每次调用在末尾产生一条 [`result`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkresultmessage) 消息，例外是[流式输入模式](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)，在那种模式下，一次 `query()` 调用承载多个用户轮次，每个轮次发出自己的 `result` 消息。
* **步骤**：`query()` 调用中的单个请求/响应周期。每个步骤产生带有 token 用量的助手消息。
* **会话**：通过 `resume` 选项以会话 ID 关联的一系列 `query()` 调用。恢复调用的结果报告整个会话的支出，而不仅仅是该次调用自身的支出。关于总计如何结转，见[跨多次调用累计成本](#accumulate-costs-across-multiple-calls)。

下图展示了单次 `query()` 调用的消息流，其中每个步骤都报告 token 用量，末尾给出累计估算：

![示意图：一次查询产生两个步骤的消息。步骤 1 有四条共享相同 ID 和用量的助手消息（只计一次），步骤 2 有一条具有新 ID 的助手消息，最终结果消息显示估算的 total\_cost\_usd。](images/img-01-f3f9ec.svg)

**1. 每个步骤产生助手消息**

当 Claude 回应时，它会发送一条或多条助手消息。在 TypeScript 中，每条助手消息包含一个嵌套的 `BetaMessage`（通过 `message.message` 访问），其中有 `id` 和一个带有 token 计数（`input_tokens`、`output_tokens`）的 [`usage`](https://platform.claude.com/docs/en/api/messages) 对象。在 Python 中，`AssistantMessage` 数据类通过 `message.usage` 和 `message.message_id` 直接暴露相同的数据。当 Claude 在一轮中使用多个工具时，该轮中的所有消息共享相同的 ID，因此按 ID 去重以避免重复计数。

**2. 结果消息提供累计估算**

当 `query()` 调用完成时，SDK 发出带有 `total_cost_usd` 和累计 `usage` 的结果消息，在 TypeScript 中类型为 [`SDKResultMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkresultmessage)，在 Python 中为 [`ResultMessage`](https://code.claude.com/docs/en/agent-sdk/python#resultmessage)。如果你只需要估算总计，可以忽略按步骤用量，直接读取这一个值。

如果你进行多次独立的 `query()` 调用，每个结果只反映该次单独调用的成本。恢复会话的调用还会计入该会话此前的支出。

在流式输入模式下，每个轮次发出自己的结果消息。关于在该模式下如何读取调用总计，见[在流式输入模式下跟踪成本](#track-costs-in-streaming-input-mode)。

## 在流式输入模式下跟踪成本

在[流式输入模式](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)下，一次 `query()` 调用承载多个用户轮次，每个轮次发出自己的结果消息。结果字段的范围不同：

* **`usage`**：只覆盖该轮，并且在该轮内只覆盖主 agent 循环，不包括它运行的任何子代理。
* **`total_cost_usd` 和 `modelUsage`（Python 中为 `model_usage`）**：携带截至当时整个调用的累计总计，加上调用恢复会话时恢复的任何支出。

在你的应用从不发送 `/clear`、`/reset` 或 `/new` 的调用中，读取最新结果作为调用总计，而不是跨结果求和。

每次你的应用发送这三个命令之一时，累计总计会重新开始，而在 `query()` 调用内部没有其他操作会重置它们。有三个结果对你的记账很重要：

* **`/clear` 轮次自身的结果**：只覆盖自重置以来已运行的内容，并带有新的 `session_id`。
* **之后的每个结果**：从该次重置继续计数。
* **每次 `/clear` 之前的最后一个结果**：保存自上一次重置以来各轮的总计。

要计算整个调用的总计，请把每次 `/clear` 之前的最后一个结果加到该调用的最终结果上。其他每个结果（包括 `/clear` 轮次自身的那个）都会被更晚的结果取代。

在 TypeScript 中，SDK 还会在每次重置时发出一个 [`SDKConversationResetMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkconversationresetmessage)，因此你可以从流中检测重置。在 Python 中，SDK 同样发出 `ConversationResetMessage`。在 Python SDK v0.2.137 之前，Python 迭代器会丢弃该消息，因此在那些版本上，你需要根据应用发送的 `/clear` 轮次自行统计重置次数。

`maxBudgetUsd`（TypeScript）或 `max_budget_usd`（Python）只计算调用自身的支出：从恢复会话中恢复的总计不计入其中，`/clear` 会让预算重新开始。

## 获取一次查询的总成本

结果消息在 TypeScript 中类型为 [`SDKResultMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkresultmessage)，在 Python 中为 [`ResultMessage`](https://code.claude.com/docs/en/agent-sdk/python#resultmessage)，标志 `query()` 调用的 agent 循环结束。它包含 `total_cost_usd`，即该调用中所有步骤的累计估算成本。恢复会话的调用还会计入该会话此前的支出。读取该值时有两个注意事项：

* 在 Python 中该字段类型为可选，因此读取前先检查它不是 `None`。
* 成功和错误结果都会携带它，不过[会话崩溃](#recover-totals-after-a-session-crash)的最终结果可能携带清零后的值。

在流式输入模式下，按[在流式输入模式下跟踪成本](#track-costs-in-streaming-input-mode)中的说明读取调用总计。

当 agent 启动[子代理](https://code.claude.com/docs/en/agent-sdk/subagents.md)时，三个结果级字段的计数范围不同。使用 `modelUsage`（Python 中为 `model_usage`）进行整棵树（whole-tree）的 token 记账；一旦出现嵌套，`usage` 字段就会少计。

| 字段 | 子代理活动 |
| - | - |
| `usage` | 不包含。只计顶层 agent 循环，因此子代理内部消耗的 token 不会计入 |
| `total_cost_usd` | 包含。将子代理请求与顶层循环一起计算 |
| `modelUsage` / `model_usage` | 包含。将子代理请求与顶层循环一起计算，并按模型细分 |

在[单消息输入模式](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md#choose-single-shot-or-streaming-input)下，如果最终轮次结束时仍有后台子代理在运行，Claude Code 会等待它们，然后再发出结果。等待最长持续到[退出时的后台任务](https://code.claude.com/docs/en/headless.md#background-tasks-at-exit)中所述的上限。结果的 `total_cost_usd`、`duration_api_ms` 和 `modelUsage`（Python 中为 `model_usage`）包含该等待期间完成的工作。

以下示例遍历 `query()` 调用的消息流，并在 `result` 消息到达时打印总成本：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

try {
  for await (const message of query({ prompt: "Summarize this project" })) {
    if (message.type === "result") {
      console.log(`Total cost: $${message.total_cost_usd}`);
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result. If the
  // failure was an error result, it still carried total_cost_usd and the
  // branch above has already run; connection or process failures yield
  // no result message.
  console.error(`Session ended with an error: ${error}`);
}
```

```python Python
from claude_agent_sdk import query, ResultMessage
import asyncio


async def main():
    try:
        async for message in query(prompt="Summarize this project"):
            if isinstance(message, ResultMessage):
                print(f"Total cost: ${message.total_cost_usd or 0}")
    except Exception as error:
        # A single-shot query() raises after yielding an error result. If the
        # failure was an error result, the branch above has already run;
        # connection or process failures yield no result message.
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

要将子代理可以增加给 `total_cost_usd` 的数量限定住，可以在查询上设置[深度、并发和支出限制](https://code.claude.com/docs/en/agent-sdk/subagents.md#cap-subagent-depth-concurrency-and-spend)。

## 跟踪按步骤和按模型的用量

本节示例使用 TypeScript 字段名。在 Python 中，等价字段是用于按步骤用量的 [`AssistantMessage.usage`](https://code.claude.com/docs/en/agent-sdk/python#assistantmessage) 和 `AssistantMessage.message_id`，以及用于按模型明细的 [`ResultMessage.model_usage`](https://code.claude.com/docs/en/agent-sdk/python#resultmessage)。

### 跟踪按步骤用量

每条助手消息包含一个嵌套的 `BetaMessage`（通过 `message.message` 访问），其中有 `id` 和一个带有 token 计数的 `usage` 对象。当 Claude 并行使用工具时，多条消息共享相同的 `id` 且用量数据相同。跟踪你已计数过的 ID 并跳过重复项，以避免总计虚高。

> [!WARNING]
>
> 去重后的按步骤值对输入和缓存 token 是准确的。按步骤的 `output_tokens` 是占位值，因此[从结果消息读取输出 token](#read-output-tokens-from-the-result-message)。

以下示例累计所有步骤的输入 token，每个唯一的主循环消息 ID 只计数一次并跳过子代理消息，并从结果消息读取输出总计（覆盖主循环）：

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

const seenIds = new Set<string>();
let totalInputTokens = 0;
let resultOutputTokens = 0;

try {
  for await (const message of query({ prompt: "Summarize this project" })) {
    if (message.type === "assistant" && !message.parent_tool_use_id) {
      const msgId = message.message.id;

      // Parallel tool calls share the same ID, only count once
      if (!seenIds.has(msgId)) {
        seenIds.add(msgId);
        totalInputTokens += message.message.usage.input_tokens;
      }
    }
    if (message.type === "result") {
      // Per-step output_tokens is a placeholder; the result message
      // carries the accumulated output total.
      resultOutputTokens = message.usage.output_tokens;
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result, so the
  // input total below still reflects the steps that ran before the failure.
  console.error(`Session ended with an error: ${error}`);
}

console.log(`Steps: ${seenIds.size}`);
console.log(`Input tokens: ${totalInputTokens}`);
console.log(`Output tokens: ${resultOutputTokens}`);
```

### 按模型细分用量

结果消息包含 [`modelUsage`](https://code.claude.com/docs/en/agent-sdk/typescript#modelusage)，即模型名到按模型 token 计数和成本的映射。当你运行多个模型（例如子代理使用 Haiku，主 agent 使用 Opus）并想查看 token 流向时，这很有用。

每个条目的 `costBasis` 说明哪个价格表为该模型最新请求定价：`list` 表示标价，`managed` 表示某个 [`modelPricing`](https://code.claude.com/docs/en/settings-reference#modelpricing) 表，或 `unknown` 表示两者都不匹配该模型 ID。该字段需要 Claude Code v2.1.246 或更高版本。

以下示例运行一次查询，并打印所用每个模型的成本和 token 明细：

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

try {
  for await (const message of query({ prompt: "Summarize this project" })) {
    if (message.type !== "result") continue;

    for (const [modelName, usage] of Object.entries(message.modelUsage)) {
      console.log(`${modelName}: $${usage.costUSD.toFixed(4)}`);
      console.log(`  Input tokens: ${usage.inputTokens}`);
      console.log(`  Output tokens: ${usage.outputTokens}`);
      console.log(`  Cache read: ${usage.cacheReadInputTokens}`);
      console.log(`  Cache creation: ${usage.cacheCreationInputTokens}`);
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result. If the
  // failure was an error result, the per-model breakdown above has already
  // printed; connection or process failures yield no result message.
  console.error(`Session ended with an error: ${error}`);
}
```

## 跨多次调用累计成本

每次 `query()` 调用都会在其结果上返回 `total_cost_usd`。如何组合这些值取决于这些调用是否共享一个会话：

* **独立调用，没有 `resume` 或 `continue` 选项**：每个结果只覆盖其自身调用，因此你自己累加总计，如下方示例所示。
* **恢复同一会话的调用**：Claude Code 在进程正常退出时将会话总计保存到其[转录（transcript）](https://code.claude.com/docs/en/sessions.md#where-transcripts-are-stored)，并在之后调用恢复或分叉（fork）该会话时恢复它们。每个结果已经包含会话此前的支出。读取最新结果作为会话总计；对结果求和会重复计算恢复的支出。在 v2.1.277 之前，你通过 SDK 或 `claude -p` 恢复的会话从零开始总计，因此每次调用的结果只覆盖该次调用。

无论哪种方式，合并后的数字仍然是[客户端估算值](#estimates-not-billing)。

在流式输入模式下，按[在流式输入模式下跟踪成本](#track-costs-in-streaming-input-mode)中的说明读取每次调用的总计。对于以崩溃结束的调用，见[会话崩溃后恢复总计](#recover-totals-after-a-session-crash)。

以下示例依次运行两次 `query()` 调用，将每次调用的 `total_cost_usd` 加到累计总计中，并打印每次调用和合并后的成本：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Track cumulative cost across multiple query() calls
let totalSpend = 0;

const prompts = [
  "Read the files in src/ and summarize the architecture",
  "List all exported functions in src/auth.ts"
];

for (const prompt of prompts) {
  try {
    for await (const message of query({ prompt })) {
      if (message.type === "result") {
        totalSpend += message.total_cost_usd;
        console.log(`This call: $${message.total_cost_usd}`);
      }
    }
  } catch (error) {
    // A single-shot query() throws after yielding an error result. If the
    // failure was an error result, this call's cost was already counted;
    // connection or process failures yield no result message. Continue
    // with the next prompt.
    console.error(`Call failed: ${error}`);
  }
}

console.log(`Total spend: $${totalSpend.toFixed(4)}`);
```

```python Python
from claude_agent_sdk import query, ResultMessage
import asyncio


async def main():
    # Track cumulative cost across multiple query() calls
    total_spend = 0.0

    prompts = [
        "Read the files in src/ and summarize the architecture",
        "List all exported functions in src/auth.ts",
    ]

    for prompt in prompts:
        try:
            async for message in query(prompt=prompt):
                if isinstance(message, ResultMessage):
                    cost = message.total_cost_usd or 0
                    total_spend += cost
                    print(f"This call: ${cost}")
        except Exception as error:
            # A single-shot query() raises after yielding an error result. If
            # the failure was an error result, this call's cost was already
            # counted; connection or process failures yield no result message.
            # Continue with the next prompt.
            print(f"Call failed: {error}")

    print(f"Total spend: ${total_spend:.4f}")


asyncio.run(main())
```

## 处理错误、缓存和输出 token 计数

为准确跟踪成本，需要考虑助手消息上的占位输出计数、失败对话消耗的 token，以及缓存 token 的定价。

### 从结果消息读取输出 token

Claude Code 根据响应开始时 API 报告的用量构建每条助手消息，因此消息的 `output_tokens` 只是 API 在 `message_start` 时报告的计数，即响应生成之前。一次 API 响应可以产生多条助手消息，每一条都携带相同的占位值。

API 在响应结束时报告真实的输出计数，Claude Code 会将其添加到结果消息中。从结果的 `usage` 读取输出 token，或从 `modelUsage` 读取按模型明细。

### 跟踪失败对话的成本

成功和错误结果消息都包含 `usage` 和 `total_cost_usd`；在 Python 中这两个字段类型都是可选，因此读取前先检查它们不是 `None`。

如果对话中途失败，你仍消耗了到失败点为止的 token。从每条结果消息读取成本数据，无论其 `subtype` 是 `success` 还是某个错误子类型。在某些错误结果上，`usage` 报告的数值少于调用实际花费：

* **[会话崩溃](#recover-totals-after-a-session-crash)之后的 `error_during_execution`**：所有成本字段可能被清零。
* **`error_max_budget_usd`**：`usage` 不包含跨过预算的那次响应，而 `total_cost_usd` 和 `modelUsage` 包含它。

在可以选择时，使用 `total_cost_usd` 或 `modelUsage` 而不是 `usage` 进行记账。

### 会话崩溃后恢复总计

当 Claude Code 进程崩溃时，它会在单消息输入模式和流式输入模式下都发出一个最终的 `error_during_execution` 结果并退出。该结果可能携带清零的 `usage`、`total_cost_usd` 和 `modelUsage`，因此从它之前到达的内容恢复调用总计。步骤 1 在存在较早结果时恢复完整总计；步骤 2 的回退方案只恢复主循环的输入和缓存 token。

1. 使用崩溃前那一轮的结果。在流式输入模式下，它持有[在流式输入模式下跟踪成本](#track-costs-in-streaming-input-mode)中所述的累计总计。当该结果帮不上忙时，改走步骤 2：
   * 调用是单消息输入，因此不存在较早的结果。
   * 崩溃发生在第一轮。
   * 崩溃前一轮正是 `/clear` 本身，因此它的结果只覆盖重置。
2. 改为累加助手消息上的 `usage`，每次 API 响应只计一次，如[跟踪按步骤用量](#track-per-step-usage)示例所示。在单消息模式下累加所有消息；在流式输入模式下累加最后一个结果之后到达的消息。这能给出主循环的输入和缓存 token。子代理用量无法用这种方式恢复，输出 token 和美元成本也无法恢复，因为[按步骤的 `output_tokens` 是占位值](#read-output-tokens-from-the-result-message)。

### 跟踪缓存 token

Agent SDK 自动使用[提示缓存（prompt caching）](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)来降低重复内容的成本。你不需要自己配置缓存。用量对象包含两个额外的缓存跟踪字段：

* `cache_creation_input_tokens`：用于创建新缓存条目的 token（费率高于标准输入 token）。
* `cache_read_input_tokens`：从现有缓存条目读取的 token（按较低费率计费）。

将这些字段与 `input_tokens` 分开跟踪，以了解缓存节省。在 TypeScript 中，这些字段定义在 [`Usage`](https://code.claude.com/docs/en/agent-sdk/typescript#usage) 对象上。在 Python 中，它们作为键出现在 [`ResultMessage.usage`](https://code.claude.com/docs/en/agent-sdk/python#resultmessage) 字典中（例如 `message.usage.get("cache_read_input_tokens", 0)`）。

### 将提示缓存 TTL 延长到一小时

你自己的轮次属于[主对话 TTL 分桶](https://code.claude.com/docs/en/prompt-caching.md#which-ttl-each-request-gets)，与 Claude Code 内联运行的辅助请求一起。Claude Code 在该对话之外发出的请求（例如[子代理](https://code.claude.com/docs/en/agent-sdk/subagents.md)）有自己的[单独 TTL 控制](https://code.claude.com/docs/en/prompt-caching.md#choose-the-ttl-yourself)。

当你使用 API key 认证，或运行在 Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 或 [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) 上时，你自己轮次的缓存条目默认使用 5 分钟 TTL。如果你的工作负载针对相同的系统提示词和上下文运行许多短会话，且会话之间间隔超过 5 分钟，缓存会在会话之间过期，每个新会话都要支付完整输入价格。

要对缓存写入请求 1 小时 TTL，设置 [`ENABLE_PROMPT_CACHING_1H`](https://code.claude.com/docs/en/env-vars) 环境变量。你可以在 shell 或容器环境中导出它，或通过 `options.env` 传入。

以下示例为运行在 Amazon Bedrock 上的 agent 启用 1 小时 TTL。由于它设置了 `CLAUDE_CODE_USE_BEDROCK`，因此需要有效的 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md) AWS 凭证；没有凭证时查询会失败。

```python Python
from claude_agent_sdk import ClaudeAgentOptions, query
import asyncio


async def main():
    options = ClaudeAgentOptions(
        env={
            "CLAUDE_CODE_USE_BEDROCK": "1",
            "ENABLE_PROMPT_CACHING_1H": "1",
        },
    )

    async for message in query(prompt="Summarize this project", options=options):
        print(message)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const options = {
  env: {
    ...process.env,
    CLAUDE_CODE_USE_BEDROCK: "1",
    ENABLE_PROMPT_CACHING_1H: "1",
  },
};

for await (const message of query({ prompt: "Summarize this project", options })) {
  console.log(message);
}
```

使用 1 小时 TTL 的缓存写入按高于 5 分钟写入的费率计费，因此启用它会以更高的写入成本换取更多的缓存读取。详见[提示缓存定价](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)。在 Claude 订阅计划包含的用量内，你无需设置此变量即可为你自己的轮次以及 Claude Code 在其旁边发出的一些辅助请求获得 1 小时 TTL；而一旦你开始使用 [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)，Claude Code 会将这些轮次降为 5 分钟 TTL。

`ENABLE_PROMPT_CACHING_1H` 会为两个分桶中的每个请求请求 1 小时 TTL。要为每个分桶分别选择 TTL，请改用以下控制项。每项取 `5m` 或 `1h`，并优先于 `ENABLE_PROMPT_CACHING_1H`：

* 主对话：`CLAUDE_CODE_PROMPT_CACHE_TTL` [环境变量](https://code.claude.com/docs/en/env-vars.md)，或 [`promptCacheTtl`](https://code.claude.com/docs/en/settings-reference#promptcachettl) 设置
* 其他一切：`CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` 环境变量，或 [`subagentPromptCacheTtl`](https://code.claude.com/docs/en/settings-reference#subagentpromptcachettl) 设置

将 `promptCacheTtl` 设置为 `1h`，可以在你使用 usage credits 时为主对话保留 1 小时缓存。关于完整的优先顺序，见[自行选择 TTL](https://code.claude.com/docs/en/prompt-caching.md#choose-the-ttl-yourself)。

## 相关文档

* [TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md) - 完整 API 文档
* [SDK 概述](https://code.claude.com/docs/en/agent-sdk/overview.md) - SDK 入门
* [SDK 权限](https://code.claude.com/docs/en/agent-sdk/permissions.md) - 管理工具权限
