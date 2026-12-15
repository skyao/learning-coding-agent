---
title: "SDK 流式响应与多模态输入"
linkTitle: "流式与多模态"
date: 2026-12-15
originalTitle: "Streaming and multimodal"
sourceUrl: "https://antigravity.google/docs/sdk/streaming/"
altUrls: ["https://antigravity.google/docs/sdk/streaming.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`agent.chat()` 立即返回惰性、带缓冲的 `ChatResponse`，每个迭代器在共享缓冲区上维护独立游标，可分别或并发消费文本、思考过程、工具调用和统一事件流，并在回合结束后读取 `usage_metadata` 与 `stop_reason`。`agent.chat()` 支持通过 `from_file`、`from_bytes` 或类构造器附加 `Image`、`Document`、`Audio`、`Video` 媒体及内置斜杠命令，SDK 会按媒体类别校验 MIME 类型。自定义工具可直接或在列表、元组、字典中返回媒体对象，SDK 会在同一回合作为补充内容交给模型。默认开启的 `BuiltinTools.GENERATE_IMAGE` 将图像生成路由到 `gemini-3.1-flash-lite-image`。调用 `response.cancel()` 会中止后端回合并向消费者抛出 `AntigravityCancelledError`，需要先于 `asyncio.CancelledError` 捕获，会话仍可继续新回合。

**保留理由**：展开说明了 `ChatResponse` 多游标共享缓冲的流式机制、媒体附件的加载与 MIME 限制、工具回传媒体和回合取消的错误区分，是其他 SDK 页面未详述的流式与多模态接口细节。

---

流式与多模态

每次调用 `await agent.chat(prompt)` 都会发送你的提示词，并立即返回一个惰性、带缓冲的 `types.ChatResponse` 流。你可以一次性读取完整回复，实时流式读取文本增量、推理思考（thoughts）和工具调用，传入多模态附件（`Image`、`Document`、`Audio` 和 `Video`），生成图像，并干净地取消活动轮次。

## 消费 `ChatResponse` 流

`ChatResponse` 维护一个共享的内部块（chunk）缓冲区。`ChatResponse` 上的每个迭代器都在该缓冲区上创建一个独立游标，因此你可以顺序消费流（例如先思考后文本），或用 `asyncio.gather` 并发消费，而不会丢失事件。内部锁会串行化上游拉取，任何流错误都会被记录，并重新抛给每个到达缓冲区末尾的游标。

| 成员 | 返回类型 | 描述 |
| --- | --- | --- |
| `async for token in response` | `AsyncIterator[str]` | 流式产生增量对话文本增量（`types.Text.text`）。 |
| `await response.text()` | `str` | 排空该轮并返回拼接后的响应文本。 |
| `response.thoughts` | `AsyncIterator[str]` | 流式产生增量模型推理增量（`types.Thought.text`）。 |
| `response.tool_calls` | `AsyncIterator[types.ToolCall]` | 在工具分发时流式产生去重后的 `ToolCall` 对象（`name`、`args`、`id`、`step_id`、`canonical_path`、`server_name`）。 |
| `response.chunks` | `AsyncIterator[StreamChunk | ToolCall | ToolResult]` | 按到达顺序流式产生所有语义事件，包括 `types.Text`、`types.Thought`、`types.ToolCall` 和 `types.ToolResult`。 |
| `await response.resolve()` | `list[StreamChunk | ToolCall | ToolResult]` | 排空流并返回该轮产生的每个块组成的列表。 |
| `await response.structured_output()` | `Any | None` | 排空流，并在设置了 `response_schema` 时返回解析后的负载（见[结构化输出](https://antigravity.google/docs/sdk/structured-output)）。 |
| `await response.cancel()` | `None` | 在后端中止活动轮次（若已完成则为安全的无操作）。 |
| `response.usage_metadata` | `UsageMetadata | None` | 该轮中所有模型调用的累计 token 用量，在流结束时快照。 |
| `response.stop_reason` | `types.StopReason` | 该轮的终止停止原因（正常完成时为 `StopReason.UNSPECIFIED`；见[会话与上下文](https://antigravity.google/docs/sdk/sessions)）。 |

注意

`ChatResponse` 是惰性的：当你消费迭代器或 await `text()`、`resolve()` 或 `structured_output()` 时，执行才会推进。如果你在排空上一个响应前开始新的一轮，`Conversation.send()` 会自动先把上一轮排空进历史。

### 流式读取文本、思考与完整回复

直接迭代 `response` 获取实时文本 token，迭代 `response.thoughts` 获取内部推理增量，或在你只需要最终字符串时 await `response.text()`：

```python
from google.antigravity import Agent, LocalAgentConfig

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat(
        "Solve this riddle and explain your reasoning: I speak without a mouth "
        "and hear without ears. What am I?"
    )

    print("Thoughts:")
    async for thought in response.thoughts:
        print(thought, end="", flush=True)
    print("\n")

    print("Answer:")
    async for token in response:
        print(token, end="", flush=True)
    print()

    # Or collect the full reply in one call (also works after streaming because
    # all chunks are retained in the response buffer):
    full_text = await response.text()
```

先完整迭代 `response.thoughts` 会排空整轮的流，然后在 `async for token in response:` 中立即重放已缓冲的答案 token。要在思考和文本增量到达时实时显示，请迭代 `response.chunks`，或用 `asyncio.gather` 同时消费两个游标（如下所示）。

### 检查工具调用与统一块流

用 `response.tool_calls` 观察工具分发，或在你的 UI 需要跨所有事件类型的有序单一流时使用 `response.chunks`。`types.Text` 和 `types.Thought` 继承自 `types.StreamChunk`（冻结的 Pydantic 模型，带 `step_index: int` 和 `text: str`；`Thought` 还包含 `signature: bytes | None = None`）：

```python
from google.antigravity import Agent, LocalAgentConfig, types

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat("Summarize the top-level README.md file.")

    async for chunk in response.chunks:
        if isinstance(chunk, types.Thought):
            print(f"[thought step={chunk.step_index}] {chunk.text}", end="")
        elif isinstance(chunk, types.Text):
            print(chunk.text, end="", flush=True)
        elif isinstance(chunk, types.ToolCall):
            print(f"\n[tool call] {chunk.name}({chunk.args})")
        elif isinstance(chunk, types.ToolResult):
            print(f"\n[tool result] {chunk.name}: error={chunk.error}")
    print()
```

当你更愿意缓冲每个块以便后处理，而不是增量处理增量时，调用 `chunks = await response.resolve()`。

注意

在内置的 `Conversation.chat()` 管道中，`response.chunks` 从 `conversation.receive_chunks()` 产生 `types.Thought`、`types.Text` 和去重后的 `types.ToolCall` 事件。`types.ToolResult` 也属于 `ChatResponse.chunks` 联合类型，用于自定义块流；要检查标准 `Agent` 会话中的每个工具执行结果，请注册 `@hooks.post_tool_call`（见[生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle)）。

### 并发消费多个游标

由于 `.thoughts`、`.tool_calls` 和 `async for token in response` 在同一缓冲区上维护独立位置，你可以用 `asyncio.gather` 并行处理它们，让文本 token 和工具调用立即渲染，而不必等待另一个消费者先结束：

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig, types


async def consume_thoughts(response: types.ChatResponse) -> str:
    parts = [delta async for delta in response.thoughts]
    return "".join(parts)


async def consume_tools(response: types.ChatResponse) -> list[str]:
    return [str(call.name) async for call in response.tool_calls]


async def consume_text(response: types.ChatResponse) -> str:
    tokens: list[str] = []
    async for token in response:
        print(token, end="", flush=True)
        tokens.append(token)
    return "".join(tokens)


async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat("Read pyproject.toml and list the dependencies.")
    thoughts, tools_used, answer = await asyncio.gather(
        consume_thoughts(response),
        consume_tools(response),
        consume_text(response),
    )
    print(f"\nCalled tools: {tools_used} ({len(thoughts)} thought chars)")
```

### 读取回合 token 用量与停止原因

排空 `ChatResponse` 后，检查 `response.usage_metadata` 和 `response.stop_reason`，以记录每轮成本并验证该轮是正常完成还是遇到了执行限制。这两个属性都会快照到该 `ChatResponse`，因此同一代理的后续轮次不会覆盖它们：

```python
from google.antigravity import Agent, LocalAgentConfig, types

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat("Explain Python async generators in two sentences.")
    text = await response.text()

    if response.stop_reason != types.StopReason.UNSPECIFIED:
        print(f"Turn halted early: {response.stop_reason.value}")

    if usage := response.usage_metadata:
        print(
            f"Prompt: {usage.prompt_token_count} "
            f"(cached: {usage.cached_content_token_count}), "
            f"Candidates: {usage.candidates_token_count}, "
            f"Thoughts: {usage.thoughts_token_count}, "
            f"Total: {usage.total_token_count}"
        )
```

关于会话累计用量（`agent.conversation.total_usage`）和预算执行，见[会话与上下文](https://antigravity.google/docs/sdk/sessions)和[可观测性、评估与错误](https://antigravity.google/docs/sdk/observability)。

## 发送多模态提示词

`agent.chat(prompt)` 接受 `Content`，它可以是单个原始类型，或组合 `str`、`Image`、`Document`、`Audio`、`Video` 和 `types.SlashCommand` 的原始类型序列。四个媒体类和两个加载函数都直接从 `google.antigravity`（以及 `google.antigravity.types`）导出。

### 加载媒体附件

你可以用四种方式构造媒体原始类型：

*   **`from_file(path, description=None)`**：展开 `~`，从 `str` 或 `pathlib.Path` 读取字节，推断 MIME 类型，并返回匹配的 `Image`、`Document`、`Audio` 或 `Video` 实例。如果无法推断 MIME 类型或不受支持，则抛出 `ValueError`。
*   **`from_bytes(data, mime_type, description=None)`**：把原始 `bytes` 和 MIME 类型字符串（规范化为小写）解析为匹配的媒体类。
*   **`<Media>.from_file(path, description=None)`**：加载本地文件（展开 `~`）并强制使用特定媒体类，例如 `Image.from_file(...)` 或 `Document.from_file(...)`；如果文件的 MIME 类型属于其他类别，则抛出 `ValueError`。
*   **直接构造器**：实例化 `Image(data=..., mime_type=..., description=None)`（或 `Document`、`Audio`、`Video`），作为带已验证 `mime_type` 的冻结 Pydantic 模型。

```python
from google.antigravity import (
    Agent,
    Audio,
    Document,
    Image,
    LocalAgentConfig,
    Video,
    from_bytes,
    from_file,
)

async with Agent(LocalAgentConfig()) as agent:
    # Auto-detect media classes from file extensions (supports ~ expansion)
    spec = from_file("~/specs/architecture.pdf", description="System design PDF")
    diagram = Image.from_file("assets/topology.png", description="Network chart")

    # Build attachments from in-memory bytes
    metrics_csv = from_bytes(
        b"service,p99_ms\napi,42\nworker,118\n",
        mime_type="text/csv",
        description="Latency sample",
    )
    changelog = Document(
        data=b'{"version": "0.1.24", "breaking": false}',
        mime_type="application/json",
    )

    response = await agent.chat([
        "Compare the diagram and latency sample against the specification:",
        spec,
        diagram,
        metrics_csv,
        changelog,
    ])
    print(await response.text())

    # Send audio or video clips for transcription and analysis
    recording = Audio.from_file("recordings/standup.wav")
    walkthrough = Video.from_file("recordings/demo.mp4")
    summary = await agent.chat([
        "Summarize the action items from the standup and demo walkthrough:",
        recording,
        walkthrough,
    ])
    print(await summary.text())
```

提示

你也可以使用 `LiteRTAgentConfig` 搭配支持视觉的 LiteRT-LM 检查点（如 Gemma 4）和可选的 `vision_backend` 配置，完全离线地在设备上分析图像附件。见[本地模型](https://antigravity.google/docs/sdk/local-models)。

### 支持的 MIME 类型

SDK 会根据每个媒体类支持的类型集合验证每个附件的 MIME 类型：

| 媒体类 | 支持的 MIME 类型 |
| --- | --- |
| `Image` | `image/bmp`, `image/jpeg`, `image/png`, `image/webp` |
| `Document` | `application/pdf`, `application/json`, `text/css`, `text/csv`, `text/html`, `text/javascript`, `text/plain`, `text/rtf`, `text/xml` |
| `Audio` | `audio/aac`, `audio/flac`, `audio/l16`, `audio/m4a`, `audio/mp3`, `audio/mp4`, `audio/mpeg`, `audio/ogg`, `audio/opus`, `audio/vnd.wave`, `audio/wav`, `audio/wave`, `audio/webm`, `audio/x-wav` |
| `Video` | `video/3gpp`, `video/avi`, `video/mp4`, `video/mpeg`, `video/mpg`, `video/quicktime`, `video/webm`, `video/wmv`, `video/x-flv` |

## 从自定义工具返回多模态媒体

自定义 Python 工具可以直接返回 `Image`、`Document`、`Audio` 或 `Video` 实例，或与文本一起放在 `list`、`tuple` 或 `dict`（包括嵌套组合）中返回；嵌套在 Pydantic `BaseModel` 或 `dataclass` 返回值中的媒体不会被自动提取。SDK 会在同一回合把返回的媒体作为补充内容交给模型，因此模型可以检查工具产生的截图、图表或音频，而不需要后续的用户提示词：

```python
from google.antigravity import Agent, Image, LocalAgentConfig


def capture_chart(report_name: str) -> list[object]:
    """Loads a rendered PNG chart for visual inspection."""
    return [
        f"Loaded rendered chart for {report_name}.",
        Image.from_file(f"reports/{report_name}.png"),
    ]


config = LocalAgentConfig(tools=[capture_chart])

async with Agent(config) as agent:
    response = await agent.chat(
        "Call capture_chart for 'q4_latency' and describe any anomalies."
    )
    print(await response.text())
```

完整自定义工具类型、异步执行和 `ToolContext` 状态模式见[工具与技能](https://antigravity.google/docs/sdk/tools)。

## 用 `BuiltinTools.GENERATE_IMAGE` 生成图像

`BuiltinTools.GENERATE_IMAGE`（`"generate_image"`）包含在 `BuiltinTools.default()` 中，允许智能体合成图像并将其保存到磁盘（默认在 `app_data_dir` 下）。当你限制 `enabled_tools` 时，请显式包含 `BuiltinTools.GENERATE_IMAGE`。

默认情况下，`LocalAgentConfig` 把图像生成路由到 `gemini-3.1-flash-lite-image`（`google.antigravity.models` 中的 `DEFAULT_IMAGE_GENERATION_MODEL`）。要在保留默认文本模型的同时自定义图像模型，传入带 `types=[ModelType.IMAGE]` 和显式 `endpoint` 的 `ModelTarget`（`models` 中每个条目都必须有，因为简写端点不会自动填充到 `models` 条目中）：

```python
from google.antigravity import (
    Agent,
    BuiltinTools,
    CapabilitiesConfig,
    GeminiAPIEndpoint,
    LocalAgentConfig,
    ModelTarget,
    ModelType,
)

config = LocalAgentConfig(
    models=[
        ModelTarget(
            name="gemini-3.1-flash-lite-image",
            types=[ModelType.IMAGE],
            # Or use VertexEndpoint(...) on Gemini Enterprise (see Authentication)
            endpoint=GeminiAPIEndpoint(),
        ),
    ],
    capabilities=CapabilitiesConfig(
        enabled_tools=[BuiltinTools.GENERATE_IMAGE],
    ),
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Generate a 16:9 isometric diagram of an event-driven pipeline named "
        "'event_pipeline' and return the saved file path."
    )
    print(await response.text())
```

多模型路由、端点和认证选项见[模型与配置](https://antigravity.google/docs/sdk/models)。

## 取消进行中的轮次

从另一个协程调用 `await response.cancel()`（或 `await agent.conversation.cancel()`）以在后端中止活动轮次。如果该轮已经结束，`response.cancel()` 是安全的无操作。

当轮次被以编程方式中止时，`response` 的活动消费者会抛出 `types.AntigravityCancelledError`，它继承自 Python 内置的 `asyncio.CancelledError`。请始终在 `asyncio.CancelledError` **之前**捕获 `types.AntigravityCancelledError`，以便区分 SDK 轮次中止（此后智能体会话仍保持打开，可继续新轮次）与原生 `task.cancel()` 取消：

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig, types


async def stream_turn(response: types.ChatResponse) -> None:
    async for thought in response.thoughts:
        print(thought, end="", flush=True)
    async for token in response:
        print(token, end="", flush=True)


async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat(
        "Write an exhaustive guide to distributed consensus protocols."
    )
    render_task = asyncio.create_task(stream_turn(response))

    # Let streaming start, then abort the turn programmatically
    await asyncio.sleep(2.0)
    if not render_task.done():
        await response.cancel()

    try:
        await render_task
    except types.AntigravityCancelledError as err:
        print(f"\nTurn cancelled by client: {err}")
    except asyncio.CancelledError:
        print("\nPython consumer task cancelled via task.cancel()")

    # The session remains usable for subsequent turns
    follow_up = await agent.chat("Give a one-sentence summary of Raft instead.")
    print(await follow_up.text())
```

## 示例代码

在 GitHub 上的 SDK 仓库中浏览可运行脚本：

*   [`streaming.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/streaming.py)：实时流式输出 `response.thoughts` 和响应文本 token。
*   [`multimodal.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/multimodal.py)：图像、文档和音频输入，使用 `BuiltinTools.GENERATE_IMAGE` 生成图像，以及返回媒体的自定义工具。
*   [`multimodal_pipeline.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/multimodal_pipeline.py)：结合图像生成与多模态视觉分析的双代理管道。
*   [`cancellation.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/cancellation.py)：编程式 `response.cancel()` 配合 `AntigravityCancelledError` 与原生 `task.cancel()` 的对比。

## 下一步

*   [结构化输出](https://antigravity.google/docs/sdk/structured-output)：把智能体响应约束为 Pydantic 模型或 JSON Schema。
*   [会话与上下文](https://antigravity.google/docs/sdk/sessions)：使用 `Conversation` 步骤流、会话持久化、上下文压缩和执行预算。
*   [本地模型](https://antigravity.google/docs/sdk/local-models)：使用 `LiteRTAgentConfig` 在本地运行多模态视觉和流式处理。
*   [模型与配置](https://antigravity.google/docs/sdk/models)：配置 `ModelTarget`、`ModelType.IMAGE` 和推理强度（reasoning effort）。
