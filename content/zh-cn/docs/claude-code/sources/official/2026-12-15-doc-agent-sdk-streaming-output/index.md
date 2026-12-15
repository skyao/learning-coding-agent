---
title: "文档：实时流式响应（Stream responses in real-time）"
linkTitle: "实时流式输出"
date: 2026-12-15
originalTitle: "Stream responses in real-time"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/streaming-output"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：默认情况下，Agent SDK 在 Claude 生成完每个非空内容块后返回完整的 AssistantMessage；将 include_partial_messages（Python）或 includePartialMessages（TypeScript）设为 true 可启用部分消息流式输出。启用后 SDK 除常规消息外还会产出来自 Claude API 的原始 StreamEvent（Python）或 type 为 stream_event 的 SDKPartialAssistantMessage（TypeScript），需要自行提取并累积 text_delta 文本。流事件仅针对主会话发出，子智能体的 token 级增量不会转发，parent_tool_use_id 始终为 None/null。文档给出消息顺序、工具调用流式输入（input_json_delta）和流式 UI 示例，并说明流中断时仍会收到 message_stop：Claude Code v2.1.290 之前可能在未发出 message_stop 时结束回合，TypeScript Agent SDK v0.3.290 起、Python v0.2.164 起内置了 v2.1.290 或更高版本。已知限制中，结构化输出的 JSON 会以未校验的 input_json_delta 块流出。

**保留理由**：提供启用流式输出的选项、StreamEvent 事件结构、消息顺序、工具调用增量解析与断流处理等实现细节。

---

实时流式响应

> 在文本和工具调用流式到达时从 Agent SDK 获取实时响应

默认情况下，Agent SDK 会在 Claude 生成完每个非空内容块（例如一个文本块或一次工具调用）后产出一个完整的 `AssistantMessage`。要在文本和工具调用生成时接收增量更新，请启用部分消息流式输出。

> [!NOTE]
>
> 以下情况在其他页面介绍：
>
> * **向运行中的会话发送消息**：见[向运行中的智能体发送消息](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)
> * **从 CLI 流式获取响应**：见[通过 CLI 使用 Agent SDK 流式获取响应](https://code.claude.com/docs/en/headless.md)

## 启用流式输出

要启用流式输出，在选项中把 `include_partial_messages`（Python）或 `includePartialMessages`（TypeScript）设为 `true`。这会让 SDK 除了常规的 `AssistantMessage` 和 `ResultMessage` 之外，还在原始 API 事件到达时产出包含它们的 `StreamEvent` 消息。

然后你的代码需要：

1. 检查每条消息的类型，区分 `StreamEvent` 和其他消息类型
2. 对于 `StreamEvent`，提取 `event` 字段并检查它的 `type`
3. 查找 `delta.type` 为 `text_delta` 的 `content_block_delta` 事件，其中包含实际的文本块

下面的示例启用流式输出，并在文本块到达时打印它们。注意嵌套的类型检查：先检查 `StreamEvent`，再检查 `content_block_delta`，然后检查 `text_delta`：

```python Python
from claude_agent_sdk import query, ClaudeAgentOptions
from claude_agent_sdk.types import StreamEvent
import asyncio


async def stream_response():
    options = ClaudeAgentOptions(
        include_partial_messages=True,
        allowed_tools=["Bash", "Read"],
    )

    async for message in query(prompt="List the files in my project", options=options):
        if isinstance(message, StreamEvent):
            event = message.event
            if event.get("type") == "content_block_delta":
                delta = event.get("delta", {})
                if delta.get("type") == "text_delta":
                    print(delta.get("text", ""), end="", flush=True)


asyncio.run(stream_response())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "List the files in my project",
  options: {
    includePartialMessages: true,
    allowedTools: ["Bash", "Read"]
  }
})) {
  if (message.type === "stream_event") {
    const event = message.event;
    if (event.type === "content_block_delta") {
      if (event.delta.type === "text_delta") {
        process.stdout.write(event.delta.text);
      }
    }
  }
}
```

## StreamEvent 参考

启用部分消息后，你会收到包装在对象中的原始 Claude API 流式事件。该类型在每个 SDK 中名称不同：

* **Python**：[`StreamEvent`](https://code.claude.com/docs/en/agent-sdk/python#streamevent)（从 `claude_agent_sdk.types` 导入）
* **TypeScript**：[`SDKPartialAssistantMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkpartialassistantmessage)，带 `type: 'stream_event'`

两者都包含原始 Claude API 事件，而不是累积后的文本。你需要自己提取并累积文本增量。

`parent_tool_use_id` 字段在 Python 中始终为 `None`，在 TypeScript 中始终为 `null`。流事件只为大会话发出；子 agent 的 token 级增量不会被转发。要把输出归属到子 agent，请使用完整消息，它们带有 `parent_tool_use_id`。见[检测子 agent 调用](https://code.claude.com/docs/en/agent-sdk/subagents.md#detect-subagent-invocation)。

Claude Code 会在本回合第一个非 ping 流事件上设置 `user_message_uuid`，并在本回合所回复的消息发生变化时再次设置，具体条件见 [`user_message_uuid`](https://code.claude.com/docs/en/agent-sdk/typescript#user_message_uuid)。Python 的 `StreamEvent` 不暴露该字段。

`event` 字段包含来自 [Claude API](https://platform.claude.com/docs/en/build-with-claude/streaming#event-types)的原始流式事件。常见事件类型包括：

| 事件类型 | 说明 |
| :- | :- |
| `message_start` | 新消息开始 |
| `content_block_start` | 新内容块（文本或工具使用）开始 |
| `content_block_delta` | 内容增量更新 |
| `content_block_stop` | 内容块结束 |
| `message_delta` | 消息级更新（停止原因、用量） |
| `message_stop` | 消息结束 |

## 消息流

Claude Code 在每个非空内容块完成时发出一个 `AssistantMessage`，因此包含一个文本块和一次工具调用的响应会产生两个 `AssistantMessage` 对象。每个对象只携带自己的内容块，两者共享相同的 message ID——TypeScript 中通过 `message.message.id` 读取，Python 中通过 `message.message_id` 读取。启用部分消息后，每个 `AssistantMessage` 都在该块的 `content_block_stop` 事件之前到达，你收到的消息顺序如下：

```text
StreamEvent (message_start)
StreamEvent (content_block_start) - text block
StreamEvent (content_block_delta) - text chunks...
AssistantMessage - complete text block
StreamEvent (content_block_stop)
StreamEvent (content_block_start) - tool_use block
StreamEvent (content_block_delta) - tool input chunks...
AssistantMessage - complete tool_use block
StreamEvent (content_block_stop)
StreamEvent (message_delta)
StreamEvent (message_stop)
... tool executes ...
... more streaming events for next turn ...
ResultMessage - final result
```

未启用部分消息时，你会收到除 `StreamEvent` 以外的所有消息类型。常见类型包括 `SystemMessage`（会话初始化）、`AssistantMessage`（完整内容块）、`ResultMessage`（最终结果），以及一条表示对话历史何时被压缩的压缩边界消息（TypeScript 中为 `SDKCompactBoundaryMessage`；Python 中为子类型为 `"compact_boundary"` 的 `SystemMessage`）。

### 处理被截断的流

如果流在消息中途被截断，你在回合结束前仍会收到该消息的 `message_stop`。流被截断的原因包括回合被打断、连接断开，以及回退到非流式请求。在那条 `message_stop` 之前，`content_block_stop` 和 `message_delta` 可能缺失：

* **`content_block_stop`**：如果当时有打开的内容块，它会到达，除非该块是一次工具调用。如果 `message_stop` 在工具调用的块仍然打开时到达，请把该调用的输入视为不完整。
* **`message_delta`**：在你打断回合时会到达，但在连接断开或回退到非流式后可能缺失，因此对于被截断的消息不要等待它。

在 Claude Code v2.1.290 之前，被截断的流可能在未发出 `message_stop` 的情况下结束回合，因此你根据流事件渲染的回复可能一直显示为进行中。TypeScript Agent SDK 从 v0.3.290 起内置 Claude Code v2.1.290 或更高版本，Python Agent SDK 从 v0.2.164 起也是如此。如果回合结束后回复仍显示为进行中，请更新 SDK。

## 流式传输工具调用

工具调用也会增量流式传输。你可以跟踪工具何时开始、在输入生成时接收输入，并查看它们何时完成。下面的示例跟踪当前正在调用的工具，并在 JSON 输入流式到达时累积它。它使用三种事件类型：

* `content_block_start`：工具开始
* 带 `input_json_delta` 的 `content_block_delta`：输入块到达
* `content_block_stop`：工具调用完成

```python Python
from claude_agent_sdk import query, ClaudeAgentOptions
from claude_agent_sdk.types import StreamEvent
import asyncio


async def stream_tool_calls():
    options = ClaudeAgentOptions(
        include_partial_messages=True,
        allowed_tools=["Read", "Bash"],
    )

    # Track the current tool and accumulate its input JSON
    current_tool = None
    tool_input = ""

    async for message in query(prompt="Read the README.md file", options=options):
        if isinstance(message, StreamEvent):
            event = message.event
            event_type = event.get("type")

            if event_type == "content_block_start":
                # New tool call is starting
                content_block = event.get("content_block", {})
                if content_block.get("type") == "tool_use":
                    current_tool = content_block.get("name")
                    tool_input = ""
                    print(f"Starting tool: {current_tool}")

            elif event_type == "content_block_delta":
                delta = event.get("delta", {})
                if delta.get("type") == "input_json_delta":
                    # Accumulate JSON input as it streams in
                    chunk = delta.get("partial_json", "")
                    tool_input += chunk
                    print(f"  Input chunk: {chunk}")

            elif event_type == "content_block_stop":
                # Tool call complete - show final input
                if current_tool:
                    print(f"Tool {current_tool} called with: {tool_input}")
                    current_tool = None


asyncio.run(stream_tool_calls())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Track the current tool and accumulate its input JSON
let currentTool: string | null = null;
let toolInput = "";

for await (const message of query({
  prompt: "Read the README.md file",
  options: {
    includePartialMessages: true,
    allowedTools: ["Read", "Bash"]
  }
})) {
  if (message.type === "stream_event") {
    const event = message.event;

    if (event.type === "content_block_start") {
      // New tool call is starting
      if (event.content_block.type === "tool_use") {
        currentTool = event.content_block.name;
        toolInput = "";
        console.log(`Starting tool: ${currentTool}`);
      }
    } else if (event.type === "content_block_delta") {
      if (event.delta.type === "input_json_delta") {
        // Accumulate JSON input as it streams in
        const chunk = event.delta.partial_json;
        toolInput += chunk;
        console.log(`  Input chunk: ${chunk}`);
      }
    } else if (event.type === "content_block_stop") {
      // Tool call complete - show final input
      if (currentTool) {
        console.log(`Tool ${currentTool} called with: ${toolInput}`);
        currentTool = null;
      }
    }
  }
}
```

## 构建流式 UI

这个示例把文本和工具流式传输组合成一个连贯的 UI。它跟踪智能体当前是否正在执行工具（使用 `in_tool` 标志），以便在工具运行时显示类似 `[Using Read...]` 的状态指示。不在工具中时文本正常流式输出，工具完成时触发一条 "done" 消息。这种模式适用于需要在多步骤智能体任务期间显示进度的聊天界面。

```python Python
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage
from claude_agent_sdk.types import StreamEvent
import asyncio
import sys


async def streaming_ui():
    options = ClaudeAgentOptions(
        include_partial_messages=True,
        allowed_tools=["Read", "Bash", "Grep"],
    )

    # Track whether we're currently in a tool call
    in_tool = False

    async for message in query(
        prompt="Find all TODO comments in the codebase", options=options
    ):
        if isinstance(message, StreamEvent):
            event = message.event
            event_type = event.get("type")

            if event_type == "content_block_start":
                content_block = event.get("content_block", {})
                if content_block.get("type") == "tool_use":
                    # Tool call is starting - show status indicator
                    tool_name = content_block.get("name")
                    print(f"\n[Using {tool_name}...]", end="", flush=True)
                    in_tool = True

            elif event_type == "content_block_delta":
                delta = event.get("delta", {})
                # Only stream text when not executing a tool
                if delta.get("type") == "text_delta" and not in_tool:
                    sys.stdout.write(delta.get("text", ""))
                    sys.stdout.flush()

            elif event_type == "content_block_stop":
                if in_tool:
                    # Tool call finished
                    print(" done", flush=True)
                    in_tool = False

        elif isinstance(message, ResultMessage):
            # Agent finished all work
            print(f"\n\n--- Complete ---")


asyncio.run(streaming_ui())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Track whether we're currently in a tool call
let inTool = false;

for await (const message of query({
  prompt: "Find all TODO comments in the codebase",
  options: {
    includePartialMessages: true,
    allowedTools: ["Read", "Bash", "Grep"]
  }
})) {
  if (message.type === "stream_event") {
    const event = message.event;

    if (event.type === "content_block_start") {
      if (event.content_block.type === "tool_use") {
        // Tool call is starting - show status indicator
        process.stdout.write(`\n[Using ${event.content_block.name}...]`);
        inTool = true;
      }
    } else if (event.type === "content_block_delta") {
      // Only stream text when not executing a tool
      if (event.delta.type === "text_delta" && !inTool) {
        process.stdout.write(event.delta.text);
      }
    } else if (event.type === "content_block_stop") {
      if (inTool) {
        // Tool call finished
        console.log(" done");
        inTool = false;
      }
    }
  } else if (message.type === "result") {
    // Agent finished all work
    console.log("\n\n--- Complete ---");
  }
}
```

## 已知限制

* **结构化输出**：启用部分消息后，JSON 以未校验的工具调用 `input_json_delta` 块流出，只有校验后的结果才会进入最终的 `ResultMessage.structured_output`。[识别 StructuredOutput 工具调用](https://code.claude.com/docs/en/agent-sdk/structured-outputs.md#recognize-the-structuredoutput-tool-call)介绍了该调用在你的流中如何呈现。

## 后续步骤

现在你已经可以实时流式传输文本和工具调用，可以探索以下相关主题：

* [向运行中的智能体发送消息](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)：打断 Claude 的响应或为消息附加图片
* [结构化输出](https://code.claude.com/docs/en/agent-sdk/structured-outputs.md)：从智能体获取带类型的 JSON 响应
* [权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)：控制智能体可以使用哪些工具
