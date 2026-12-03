---
title: "Pi 文档：上下文压缩参考"
linkTitle: "上下文压缩"
date: 2026-10-16
originalTitle: "Compaction Reference"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/compaction.md"
altUrls: ["https://docs.pi.dev/latest/compaction"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [上下文工程]
products: [pi]
updatedAt: "提交 6fcb48670f（2026-10-16）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/compaction.md；文档站 docs.pi.dev/latest/compaction 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：参考文档说明 Pi 有两种摘要机制：压缩（compaction，上下文超过阈值或 `/compact` 触发）和分支摘要（`/tree` 切换分支时触发）。自动压缩条件为 `contextTokens > contextWindow - reserveTokens`，`reserveTokens` 默认 16384，`keepRecentTokens` 默认 20000，也可按模型覆盖（`compaction.modelOverrides`）。流程为向前累计估算 token 找切点、提取消息、调用 LLM 按结构化格式生成摘要（带上次摘要作迭代上下文）、追加 `CompactionEntry`（含 `firstKeptEntryId`）、重建上下文；不在工具结果处切分；单个用户消息跨度超出预算时生成两份摘要并合并。摘要格式含 Goal、Constraints & Preferences、Progress、Key Decisions、Next Steps，压缩摘要另有 Critical Context；序列化时省略 thinking 块，工具结果截断为 2000 字符；摘要请求关闭提示词缓存写入。扩展可通过 `session_before_compact`、`session_compact_failed`、`session_before_tree` 事件取消或自定义摘要。

**保留理由**：给出压缩的触发条件、默认值、切点规则、摘要格式和扩展钩子的权威参考，可核对「Pi 中的上下文压缩如何工作」一文的说法。

---

压缩参考

本参考说明自动压缩（compaction）、分支摘要（branch summarization）、持久化条目以及扩展钩子。用户工作流程见[会话与上下文](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sessions.md#manage-conversation-context)。

**源文件**（[pi](https://github.com/earendil-works/pi)）：
- [`packages/coding-agent/src/core/compaction/compaction.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/compaction.ts) - 自动压缩逻辑
- [`packages/coding-agent/src/core/compaction/branch-summarization.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts) - 分支摘要
- [`packages/coding-agent/src/core/compaction/utils.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/utils.ts) - 共享工具（文件跟踪、序列化）
- [`packages/coding-agent/src/core/session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts) - 条目类型（`CompactionEntry`、`BranchSummaryEntry`）
- [`packages/coding-agent/src/core/extensions/types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/extensions/types.ts) - 扩展事件类型

项目中的 TypeScript 定义，请查看 `node_modules/@earendil-works/pi-coding-agent/dist/`。

## 概述

Pi 有两种摘要机制：

| 机制 | 触发方式 | 用途 |
|-----------|---------|---------|
| 压缩（Compaction） | 上下文超过阈值，或 `/compact` | 摘要旧消息以释放上下文 |
| 分支摘要（Branch summarization） | `/tree` 导航 | 切换分支时保留上下文 |

两者使用密切相关的结构化格式，并累积跟踪文件操作。摘要请求会禁用提示词缓存写入，因为这些一次性提示词不太可能被复用。

## 压缩

### 触发时机

自动压缩在以下条件成立时触发：

```
contextTokens > contextWindow - reserveTokens
```

默认情况下，`reserveTokens` 为 16384 个 token（可在 `~/.pi/agent/settings.json` 或 `<project-dir>/.pi/settings.json` 中配置）。它只决定压缩何时开始。摘要请求使用模型的输出上限，必要时会调低，以使输入和输出都能放进上下文窗口。

在多轮智能体运行中，Pi 会在工具结束、其结果被追加之后，开始下一次助手响应之前，检查规范投影上下文。如果越过阈值，Pi 会在 `prepareNextTurn` 期间执行压缩，然后在 `turn_start` 之前执行现有的追赶式 steering 轮询。当已完成的工具批次终止本次运行、且没有排队消息需要另一次响应时，Pi 会跳过这个轮次间检查。Pi 还会在新用户提示词之前检查，并在底层运行结束后执行最后一次溢出恢复尝试。

提供商上下文溢出错误，或过早出现的最终 `stopReason: "length"`，可以选择一次「压缩并重试」的恢复尝试。带工具调用的长度响应会保留其合成的失败工具结果，并遵循常规的工具/队列调度器，而不是强制结束运行。

也可以用 `/compact [instructions]` 手动触发，其中可选的 instructions 用于聚焦摘要。

### 工作方式

1. **寻找切点（cut point）**：在已定稿的会话投影中向后遍历，累计 token 估算值，直到达到 `keepRecentTokens`（默认 20k，可在 `~/.pi/agent/settings.json` 或 `<project-dir>/.pi/settings.json` 中配置）
2. **提取消息**：收集从上一个保留边界（或会话起点）到切点之间的投影消息
3. **生成摘要**：调用 LLM 按结构化格式生成摘要；若存在上一次摘要，则将其作为迭代上下文传入
4. **追加条目**：保存包含摘要和 `firstKeptEntryId` 的 `CompactionEntry`
5. **重建上下文**：会话为下一次请求重建上下文，使用摘要加上从 `firstKeptEntryId` 开始的消息

```
Before compaction:

  entry:  0     1     2     3      4     5     6      7      8     9
        ┌─────┬─────┬─────┬──────┬─────┬─────┬──────┬──────┬─────┬─────┐
        │ hdr │ usr │ ass │ tool │ usr │ ass │ tool │ tool │ ass │ tool│
        └─────┴─────┴─────┴──────┴─────┴─────┴──────┴──────┴─────┴─────┘
                └────────┬───────┘ └──────────────┬──────────────┘
               messagesToSummarize            kept messages
                                   ↑
                          firstKeptEntryId (entry 4)

After compaction (new entry appended):

  entry:  0     1     2     3      4     5     6      7      8     9     10
        ┌─────┬─────┬─────┬──────┬─────┬─────┬──────┬──────┬─────┬─────┬─────┐
        │ hdr │ usr │ ass │ tool │ usr │ ass │ tool │ tool │ ass │ tool│ cmp │
        └─────┴─────┴─────┴──────┴─────┴─────┴──────┴──────┴─────┴─────┴─────┘
               └──────────┬──────┘ └──────────────────────┬───────────────────┘
                 not sent to LLM                    sent to LLM
                                                         ↑
                                              starts from firstKeptEntryId

What the LLM sees:

  ┌────────┬─────────┬─────┬─────┬──────┬──────┬─────┬──────┐
  │ system │ summary │ usr │ ass │ tool │ tool │ ass │ tool │
  └────────┴─────────┴─────┴─────┴──────┴──────┴─────┴──────┘
       ↑         ↑      └─────────────────┬────────────────┘
    prompt   from cmp          messages from firstKeptEntryId
```

在重复压缩时，被摘要的区间从上一次压缩的保留边界（`firstKeptEntryId`）开始，而不是从压缩条目本身开始；如果在路径中找不到该保留条目，则退回到上一次压缩之后的那个条目。保留零条目的压缩会把自身 ID 记为 `firstKeptEntryId`；重复压缩从该条目之后开始。这样可以把在上一次压缩中保留下来的消息也纳入下一轮摘要。Pi 还会在写入新的 `CompactionEntry` 之前，从重建并经过上下文编辑的会话投影重新计算 `tokensBefore`，因此 token 数反映的是被替换的实际压缩前上下文。被省略的原始条目仍然存储，但不影响切点选择、摘要、检查点或 token 估算。

### 溢出与长度恢复的顺序

恢复过程保留现有的生命周期和队列顺序。已完成的尝试对 `turn_end` 和 `agent_end` 仍然可见；随后运行后恢复会在全新重试之前修复持久化的模型上下文：

```text
persist final assistant response
→ extension/public turn_end
→ extension/public agent_end
→ append context_edit omissions for the selected attempt
→ for overflow/length: run session_before_compact and append compaction on success
→ start the retry as a fresh run
```

如果恢复压缩失败或被取消，Pi 会保留省略编辑，不追加压缩，也不安排内部重试。已有的排队工作仍由常规的 steering 和后续规则管理。`agent_before_settle` 在恢复处理之后看到修复后的投影。原始对话记录历史、导出、计费总额和历史搜索扩展仍然可以检查被省略的尝试。

### 拆分的用户消息跨度

一个用户消息跨度（user-message span）以一条用户消息开始，包含其后所有轮次，直到下一条用户消息。通常，压缩在用户消息边界处切分。

当一个用户消息跨度超出 `keepRecentTokens` 时，切点会落在该跨度内部的一条助手消息上。这就是拆分的用户消息跨度：

```
Split user-message span (one span exceeds budget):

  entry:  0     1     2      3     4      5      6     7      8
        ┌─────┬─────┬─────┬──────┬─────┬──────┬──────┬─────┬──────┐
        │ hdr │ usr │ ass │ tool │ ass │ tool │ tool │ ass │ tool │
        └─────┴─────┴─────┴──────┴─────┴──────┴──────┴─────┴──────┘
                ↑                                     ↑
         turnStartIndex = 1                  firstKeptEntryId = 7
                │                                     │
                └──── turnPrefixMessages (1-6) ───────┘
                                                      └── kept (7-8)

  isSplitTurn = true
  messagesToSummarize = []  (no earlier user-message spans)
  turnPrefixMessages = [usr, ass, tool, ass, tool, tool]
```

对于拆分的用户消息跨度，Pi 生成两份摘要并将它们合并：
1. **历史摘要**：先前的上下文（如果有）
2. **用户消息跨度前缀摘要**：拆分的用户消息跨度的前半部分

### 切点规则

有效的切点是：
- 用户消息
- 助手消息
- BashExecution 消息
- 自定义消息（custom_message、branch_summary）

绝不在工具结果处切分（它们必须与其工具调用留在一起）。

准备对象（Preparation）只有在上下文不可见的后缀中包含被省略的助手尝试、且没有其他未省略的、会产生上下文的条目时，才会把保留边界推进到该后缀。恢复产生的 `context_edit` 省略满足这条规则；本质上不可见上下文的元数据可以与它们并存。仅有元数据以及新追加的自定义消息不会移动切点。影响候选输入或被摘要前缀的替换编辑也会阻止推进，因为被省略的助手响应的是编辑前的输入；对最终会被省略的后缀条目的替换则仍然安全。这样，超出预算的已恢复输入可以被摘要，同时保留让被放弃的尝试保持省略的编辑，而不会因为记账操作而改变新模型输入是否被逐字保留。

### CompactionEntry 结构

定义于 [`session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts)：

```typescript
interface CompactionEntry<T = unknown> {
  type: "compaction";
  id: string;
  parentId: string | null;
  timestamp: string;
  summary: string;
  firstKeptEntryId: string;
  tokensBefore: number;
  usage?: Usage;       // LLM usage that generated the summary
  fromHook?: boolean;  // true if provided by extension (legacy field name)
  details?: T;         // implementation-specific data
}

// Default compaction uses this for details (from compaction.ts):
interface CompactionDetails {
  readFiles: string[];
  modifiedFiles: string[];
}
```

扩展可以在 `details` 中存储任何可 JSON 序列化的数据。默认压缩会跟踪文件操作，但自定义扩展实现可以使用自己的结构。生成的和扩展提供的摘要会在可用时存储其 LLM `usage`，以便会话总计包含摘要工作。

实现见 [`prepareCompaction()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/compaction.ts) 和 [`compact()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/compaction.ts)。若要进行直接的编程式摘要，`generateSummary()` 返回摘要文本，`generateSummaryWithUsage()` 返回 `{ text, usage }`。

## 分支摘要

### 触发时机

当你使用 `/tree` 导航到另一个分支时，Pi 会提议对你要离开的工作进行摘要。这会把左分支的上下文注入新分支。

### 工作方式

1. **寻找共同祖先**：旧位置和新位置共享的最深节点
2. **收集条目**：从旧叶子节点回溯到共同祖先
3. **按预算准备**：在 token 预算内包含消息（最新的优先）
4. **生成摘要**：调用 LLM，使用结构化格式
5. **追加条目**：在导航点保存 `BranchSummaryEntry`

```
Tree before navigation:

         ┌─ B ─ C ─ D (old leaf, being abandoned)
    A ───┤
         └─ E ─ F (target)

Common ancestor: A
Entries to summarize: B, C, D

After navigation with summary:

         ┌─ B ─ C ─ D
    A ───┤
         └─ E ─ F ─ [summary of B,C,D] (new leaf)
```

### 累积文件跟踪

默认压缩和分支摘要都会累积跟踪文件。两者都从被摘要消息的工具调用中提取文件操作。压缩还会携带上一次由 Pi 生成的压缩中的文件列表。分支摘要会携带其摘要条目中由 Pi 生成的分支摘要的文件列表。

因此，文件跟踪会在默认压缩和嵌套的默认分支摘要之间累积。Pi 不会自动携带 `fromHook` 字段为 `true` 的扩展生成摘要中的文件列表；扩展自行管理其 `details` 格式。

### BranchSummaryEntry 结构

定义于 [`session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts)：

```typescript
interface BranchSummaryEntry<T = unknown> {
  type: "branch_summary";
  id: string;
  parentId: string | null;
  timestamp: string;
  summary: string;
  fromId: string;      // Entry we navigated from
  usage?: Usage;       // LLM usage that generated the summary
  fromHook?: boolean;  // true if provided by extension (legacy field name)
  details?: T;         // implementation-specific data
}

// Default branch summarization uses this for details (from branch-summarization.ts):
interface BranchSummaryDetails {
  readFiles: string[];
  modifiedFiles: string[];
}
```

与压缩相同，扩展可以在 `details` 中存储自定义数据。

实现见 [`collectEntriesForBranchSummary()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts)、[`prepareBranchEntries()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts) 和 [`generateBranchSummary()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts)。

## 摘要格式

两种格式都包含 Goal、Constraints & Preferences、Progress、Key Decisions 和 Next Steps。压缩摘要还包含 Critical Context。分支摘要到 Next Steps 为止。相关时，Pi 会向任一格式追加文件列表。

压缩摘要使用以下格式：

```markdown
## Goal
[What the user is trying to accomplish]

## Constraints & Preferences
- [Requirements mentioned by user]

## Progress
### Done
- [x] [Completed tasks]

### In Progress
- [ ] [Current work]

### Blocked
- [Issues, if any]

## Key Decisions
- **[Decision]**: [Rationale]

## Next Steps
1. [What should happen next]

## Critical Context
- [Data needed to continue]

<read-files>
path/to/file1.ts
path/to/file2.ts
</read-files>

<modified-files>
path/to/changed.ts
</modified-files>
```

### 消息序列化

在摘要之前，消息通过 [`serializeConversation()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/utils.ts) 序列化为文本：

```
[User]: What they said
[Assistant]: Response text
[Assistant tool calls]: read(path="foo.ts"); edit(path="bar.ts", ...)
[Tool result]: Output from tool
```

这可以防止模型将其视为要继续的对话。

Thinking 块会被省略。提供商返回的是真实推理的摘要，而重放的 thinking 通常不是模型当前上下文的一部分，因此包含它可能使摘要请求比它所摘要的上下文更大。

工具结果在序列化期间会被截断到 2000 个字符。超出该限制的内容会替换为一个标记，指明截断了多少字符。这能让摘要请求保持在合理的 token 预算内，因为工具结果（尤其是来自 `read` 和 `bash` 的）通常是上下文体积的最大来源。

## 通过扩展自定义摘要

扩展可以拦截并自定义压缩和分支摘要。事件类型定义见 [`extensions/types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/extensions/types.ts)。

### session_before_compact

在自动压缩或 `/compact` 之前触发。可以取消或提供自定义摘要。类型文件中参见 `SessionBeforeCompactEvent` 和 `CompactionPreparation`。

```typescript
pi.on("session_before_compact", async (event, ctx) => {
  const { preparation, branchEntries, customInstructions, reason, willRetry, signal } = event;

  // preparation.messagesToSummarize - messages to summarize
  // preparation.turnPrefixMessages - user-message-span prefix (if isSplitTurn)
  // preparation.previousSummary - previous compaction summary
  // preparation.fileOps - extracted file operations
  // preparation.tokensBefore - context tokens before compaction
  // preparation.firstKeptEntryId - where kept messages start
  // preparation.settings - effective settings after applying model overrides

  // branchEntries - all entries on current branch (for custom state)
  // reason - "manual" (/compact), "threshold", or "overflow"
  // willRetry - whether the aborted turn is retried after compaction (overflow recovery)
  // signal - AbortSignal (pass to LLM calls)

  // Cancel:
  return { cancel: true };

  // Custom summary:
  return {
    compaction: {
      summary: "Your summary...",
      firstKeptEntryId: preparation.firstKeptEntryId,
      tokensBefore: preparation.tokensBefore,
      // usage: summaryResponse.usage, // Optional; included in session totals
      details: { /* custom data */ },
    }
  };
});
```

#### 将消息转换为文本

要用自己的模型生成摘要，请使用 `serializeConversation` 将消息转换为文本：

```typescript
import { convertToLlm, serializeConversation } from "@earendil-works/pi-coding-agent";

pi.on("session_before_compact", async (event, ctx) => {
  const { preparation } = event;
  
  // Convert AgentMessage[] to Message[], then serialize to text
  const conversationText = serializeConversation(
    convertToLlm(preparation.messagesToSummarize)
  );
  // Returns:
  // [User]: message text
  // [Assistant]: response text
  // [Assistant tool calls]: read(path="..."); bash(command="...")
  // [Tool result]: output text

  // Now send to your model for summarization
  const { summary, usage } = await myModel.summarize(conversationText);
  
  return {
    compaction: {
      summary,
      firstKeptEntryId: preparation.firstKeptEntryId,
      tokensBefore: preparation.tokensBefore,
      usage,
    }
  };
});
```

完整示例（使用另一个模型）见 [custom-compaction.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/extensions/custom-compaction.ts)。

### session_compact_failed

当手动或自动压缩失败或被中止时触发。这对需要把 `session_before_compact` 尝试与最终结果配对的遥测扩展很有用。

```typescript
pi.on("session_compact_failed", async (event, ctx) => {
  const { reason, errorMessage, aborted, willRetry, fromExtension } = event;
  // reason - "manual" (/compact), "threshold", or "overflow"
  // errorMessage - present for non-abort failures
  // aborted - true for canceled/aborted compactions
  // willRetry - whether the aborted turn would have retried after compaction
  // fromExtension - whether extension-provided compaction content was being used
});
```

### session_before_tree

在 `/tree` 导航之前触发。无论用户是否选择摘要都会触发。可以取消导航或提供自定义摘要。

```typescript
pi.on("session_before_tree", async (event, ctx) => {
  const { preparation, signal } = event;

  // preparation.targetId - where we're navigating to
  // preparation.oldLeafId - current position (being abandoned)
  // preparation.commonAncestorId - shared ancestor
  // preparation.entriesToSummarize - entries that would be summarized
  // preparation.userWantsSummary - whether user chose to summarize

  // Cancel navigation entirely:
  return { cancel: true };

  // Provide custom summary (only used if userWantsSummary is true):
  if (preparation.userWantsSummary) {
    return {
      summary: {
        summary: "Your summary...",
        // usage: summaryResponse.usage, // Optional; included in session totals
        details: { /* custom data */ },
      }
    };
  }
});
```

类型文件中参见 `SessionBeforeTreeEvent` 和 `TreePreparation`。

## 设置

在 `~/.pi/agent/settings.json` 或 `<project-dir>/.pi/settings.json` 中配置压缩：

```json
{
  "compaction": {
    "enabled": true,
    "reserveTokens": 16384,
    "keepRecentTokens": 20000
  }
}
```

| 设置 | 默认值 | 说明 |
|---------|---------|-------------|
| `enabled` | `true` | 启用自动压缩 |
| `reserveTokens` | `16384` | 低于此空闲上下文 token 数时开始自动压缩 |
| `keepRecentTokens` | `20000` | 保留（不摘要）的最近 token 数 |

用 `"enabled": false` 禁用自动压缩。你仍然可以用 `/compact` 手动压缩。

### 按模型覆盖

使用 `compaction.modelOverrides` 为不同模型调整 token 预算：

```json
{
  "compaction": {
    "reserveTokens": 16384,
    "keepRecentTokens": 20000,
    "modelOverrides": {
      "some-provider/big-model": {
        "reserveTokens": 400000
      }
    }
  }
}
```

对于上下文窗口为 1M 的模型，此覆盖会在超过 600K token 时触发压缩，并保留通常的 20000 个最近 token。其他模型保留通常的 16384 token 预留。

键是精确、区分大小写的 `provider/modelId` 值，包括模型 ID 中的任何斜杠。每个 `reserveTokens` 和 `keepRecentTokens` 值都独立回退：从模型覆盖到常规设置再到内置默认值。值必须是非负的安全整数。匹配的模型覆盖中的无效值在读取时会产生错误；只有省略的字段才会回退到常规设置。模型覆盖条目必须是对象。常规 token 设置无效时，即使活动模型有有效的覆盖，读取时也会产生错误。只有省略的常规值才使用内置默认值。`enabled` 仍是全局的，不按模型区分。

这些解析后的值用于手动压缩、所有自动阈值检查、溢出恢复以及扩展可见的 `preparation.settings`。模型切换会影响后续检查和压缩，但不会改变常规设置。已经进行中的压缩使用为该操作捕获的模型和设置。分支摘要设置不受影响。

覆盖在全局和项目设置中都有效。文件在查找前会递归合并，因此全局的特定模型值会胜过项目级的回退值；项目必须覆盖该模型条目才能改变它。详情见 [Settings](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md#per-model-compaction-overrides)。
