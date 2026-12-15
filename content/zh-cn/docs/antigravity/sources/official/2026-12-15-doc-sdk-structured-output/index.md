---
title: "SDK 结构化输出"
linkTitle: "结构化输出"
date: 2026-12-15
originalTitle: "Structured output"
sourceUrl: "https://antigravity.google/docs/sdk/structured-output/"
altUrls: ["https://antigravity.google/docs/sdk/structured-output.md"]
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

**内容摘要**：在 `LocalAgentConfig` 等配置上用 `response_schema` 指定输出结构，接受 Pydantic `BaseModel` 子类、JSON Schema 字典或 JSON 字符串，原始 dict 和 str 顶层必须是 JSON 对象。配置后 SDK 将模式序列化到 `CapabilitiesConfig.finish_tool_schema_json` 并绑定内置 `finish` 工具，会自动注册并要求该工具，不受 `enabled_tools` 或 `disabled_tools` 限制。结果通过 `await response.structured_output()` 或 `agent.conversation.get_last_structured_output()` 获取，返回反序列化的 Python 数据而非 Pydantic 实例。模型输出格式错误或未通过校验时默认最多自动重试 4 次，可用 `RetryConfig` 的 `ModelOutputRetryConfig.max_retries` 调整，耗尽后返回 `None`。

**保留理由**：给出 `response_schema` 的格式校验时机、`finish` 工具绑定与默认 4 次校验重试上限，是理解 SDK 结构化输出约束和失败降级行为的直接依据。

---

结构化输出

当下游代码需要经过校验、机器可读的 JSON 载荷而不是自由格式的散文时，在 `LocalAgentConfig`（或任何 `AgentConfig` 子类）上配置 `response_schema`。agent 仍可在该回合中跨多个步骤推理并调用工具，然后返回最终的结构化结果。

## 强制使用响应 schema

`response_schema` 接受三种格式（`dict[str, Any] | type[pydantic.BaseModel] | str | None`）：

| 格式 | 配置时校验 | 序列化方式 |
| --- | --- | --- |
| `pydantic.BaseModel` 子类 | 检查 `issubclass(schema, pydantic.BaseModel)` | 调用 `schema.model_json_schema()` 并序列化为 JSON。 |
| `dict[str, Any]` | 接受 JSON Schema 映射 | 用 `json.dumps(...)` 序列化字典。 |
| `str` | 用 `json.loads(...)` 解析，JSON 无效时抛出 `ValueError` | 按提供的内容原样发送经过校验的 JSON Schema 字符串。 |

传入任何其他类型（包括实例化的 `BaseModel` 对象而不是类）都会抛出 `ValueError`。原始 `dict` 和 `str` schema 必须定义顶层 JSON 对象（`"type": "object"`），后端在声明 `finish` 工具时于运行时强制执行这一点，而不是在 `LocalAgentConfig` 校验期间；请将顶层列表或标量值包装在具名对象属性内。

### Pydantic 模型

```python
import pydantic
from google.antigravity import Agent, LocalAgentConfig


class ActionItem(pydantic.BaseModel):
    """A single follow-up task extracted from meeting notes."""

    assignee: str
    task: str
    deadline: str


class MeetingSummary(pydantic.BaseModel):
    """Structured summary of a meeting."""

    summary: str
    action_items: list[ActionItem]


async def fetch_meeting_notes(meeting_id: str) -> str:
    """Returns raw unstructured notes for the requested meeting ID."""
    if meeting_id == "meeting-2026-05":
        return (
            "Reviewed release readiness. Alice will update integration tests "
            "by Monday. Bob will run final latency benchmarks tomorrow."
        )
    return "Meeting notes not found."


config = LocalAgentConfig(
    tools=[fetch_meeting_notes],
    response_schema=MeetingSummary,
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Fetch notes for 'meeting-2026-05' and extract the summary and action items."
    )
    payload = await response.structured_output()
    if payload is not None:
        result = MeetingSummary.model_validate(payload)
        for item in result.action_items:
            print(f"{item.assignee}: {item.task} (due {item.deadline})")
```

### JSON Schema 字典

```python
from google.antigravity import Agent, LocalAgentConfig

release_schema = {
    "type": "object",
    "properties": {
        "summary": {"type": "string"},
        "action_items": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "assignee": {"type": "string"},
                    "task": {"type": "string"},
                    "deadline": {"type": "string"},
                },
                "required": ["assignee", "task", "deadline"],
            },
        },
    },
    "required": ["summary", "action_items"],
}

config = LocalAgentConfig(response_schema=release_schema)

async with Agent(config) as agent:
    response = await agent.chat(
        "Alice updates docs by Friday; Bob cuts the release tag on Monday."
    )
    data = await response.structured_output()
    print(data)
```

### JSON Schema 字符串

```python
import json
from google.antigravity import Agent, LocalAgentConfig

# Useful when loading a .schema.json file from disk
schema_json = json.dumps({
    "type": "object",
    "properties": {
        "service": {"type": "string"},
        "healthy": {"type": "boolean"},
        "issues": {"type": "array", "items": {"type": "string"}},
    },
    "required": ["service", "healthy", "issues"],
})

config = LocalAgentConfig(response_schema=schema_json)

async with Agent(config) as agent:
    response = await agent.chat(
        "Status check: payments-api returned 200 OK with zero alerts."
    )
    data = await response.structured_output()
    print(data)
```

### `response_schema` 如何绑定到 `finish` 工具

用 `response_schema` 初始化 `Agent(config)` 时，SDK 将 schema 序列化到 `CapabilitiesConfig.finish_tool_schema_json`，并将其绑定到内置的 `finish` 工具（`BuiltinTools.FINISH`）。在回合期间，模型仍可调用读取、写入、搜索或自定义工具；完成任务时，它通过 `finish` 步骤（`types.StepType.FINISH`）提交符合 schema 的 JSON。

注意

配置 `response_schema` 会自动注册并要求 `finish` 工具，不受 `enabled_tools`（包括 `BuiltinTools.minimal()`）或 `disabled_tools` 影响。不过，声明式安全策略仍然适用于 `"finish"`：不要添加 `policy.deny("finish")`，并且在使用 `policy.deny_all()` 允许列表时始终包含 `policy.allow(BuiltinTools.FINISH.value)`。见[策略与沙箱](https://antigravity.google/docs/sdk/policies)和[工具与 skills](https://antigravity.google/docs/sdk/tools)。

## 获取并校验结构化载荷

SDK 为解析后的 JSON 值提供两个访问器：

*   **`await response.structured_output() -> Any | None`**：如果 `ChatResponse` 流尚未结束，则将其排空；重新抛出任何流错误或取消错误；返回该回合快照的解析后 JSON 对象（通常是 `dict`），如果没有产生结构化的 finish 载荷（例如[预算限制](https://antigravity.google/docs/sdk/sessions)提前结束了回合），则返回 `None`。
*   **`agent.conversation.get_last_structured_output() -> Any | None`**：`Conversation` 上的同步访问器，返回最近一次完成的根 `FINISH` 步骤的解析后结构化输出；如果回合尚未完成或未产生载荷，则返回 `None`。每次新的 `send()` 或 `chat()` 调用都会重置这个值，直到下一个 finish 步骤到达。

由于这两个方法都返回解码后的 Python 数据（与你的 JSON Schema 匹配的 `dict`），而不是 Pydantic 实例，请调用 `Model.model_validate(payload)` 来构造类型化的 Pydantic 模型：

```python
payload = await response.structured_output()
if payload is None:
    # Fall back to text and inspect stop_reason if the turn ended without one
    print(f"No structured payload (stop_reason={response.stop_reason.value})")
    print(await response.text())
else:
    typed = MeetingSummary.model_validate(payload)
    # Also accessible synchronously on the conversation until the next turn:
    assert agent.conversation.get_last_structured_output() == payload
```

## 调整自动 schema 校验重试

如果模型发出格式错误的工具调用或未通过 `response_schema` 校验的载荷，运行时默认会自动提示模型修正输出，最多重试 **4 次**。如果耗尽 `max_retries` 后校验仍然失败，`await response.structured_output()` 返回 `None`。

用 `RetryConfig(model_output_retry=ModelOutputRetryConfig(max_retries=...))` 覆盖此限制，其中 `max_retries` 是 `>= 0` 的整数（或用 `None` 保持后端默认值）。设置 `max_retries=0` 可快速失败而不进行校验重试，或为深层嵌套的 schema 提高该值：

```python
from google.antigravity import (
    Agent,
    LocalAgentConfig,
    ModelOutputRetryConfig,
    RetryConfig,
)

config = LocalAgentConfig(
    response_schema=MeetingSummary,
    retry_config=RetryConfig(
        model_output_retry=ModelOutputRetryConfig(
            max_retries=2,  # Reduce from the default of 4 retries
        ),
    ),
)

async with Agent(config) as agent:
    response = await agent.chat("Extract action items from README.md.")
    data = await response.structured_output()
```

你可以将 `model_output_retry` 与 `ModelAPIRetryConfig` 结合使用，以处理短暂的网络和速率限制退避；见[模型与配置](https://antigravity.google/docs/sdk/models)。

## 与流式传输和多模态输入结合

`response_schema` 在同一回合中可与流式游标（streaming cursor）和多模态 `Content` 输入一起使用。

### 在读取结构化输出前流式读取推理内容

所有 `ChatResponse` 游标共享同一个回合缓冲区，因此你可以实时流式读取 `response.thoughts`、`response.tool_calls` 或 `async for token in response`，然后在同一个响应上调用 `await response.structured_output()`，无需重新运行该回合：

```python
import pydantic
from google.antigravity import Agent, LocalAgentConfig


class CodeAudit(pydantic.BaseModel):
    severity: str
    findings: list[str]
    recommended_fix: str


config = LocalAgentConfig(response_schema=CodeAudit)

async with Agent(config) as agent:
    response = await agent.chat("Audit src/auth.py for token handling issues.")

    async for thought in response.thoughts:
        print(thought, end="", flush=True)

    async for token in response:
        print(token, end="", flush=True)

    payload = await response.structured_output()
    if payload is not None:
        audit = CodeAudit.model_validate(payload)
        print(f"\nSeverity: {audit.severity} ({len(audit.findings)} findings)")
```

注意，按顺序排空 `response.thoughts` 会在重放任何缓冲的文本 token 之前先完成整个回合（使用 `response.chunks` 或 `asyncio.gather` 来并发流式读取多个游标；见[流式传输与多模态](https://antigravity.google/docs/sdk/streaming)），并且当模型直接通过 `finish` 提交结果而不发出单独的文本回复时，`response.text()` 可能为空。

### 从图像和文档中提取类型化数据

将 `response_schema` 与 `Content` 列表中的 `from_file`、`Image`、`Document`、`Audio` 或 `Video` 附件搭配使用，从非结构化文件中提取类型化记录：

```python
import pydantic
from google.antigravity import (
    Agent,
    Document,
    Image,
    LocalAgentConfig,
    from_file,
)


class LineItem(pydantic.BaseModel):
    description: str
    quantity: int
    unit_price: float


class InvoiceRecord(pydantic.BaseModel):
    vendor: str
    invoice_date: str
    currency: str
    items: list[LineItem]
    total: float


config = LocalAgentConfig(response_schema=InvoiceRecord)

async with Agent(config) as agent:
    invoice_pdf = from_file("invoices/inv-2048.pdf")
    receipt_photo = Image.from_file("invoices/receipt-2048.png")
    notes = Document.from_file("invoices/po-notes.txt")

    response = await agent.chat([
        "Extract the invoice fields and verify line items against the receipt and notes:",
        invoice_pdf,
        receipt_photo,
        notes,
    ])

    payload = await response.structured_output()
    if payload is not None:
        record = InvoiceRecord.model_validate(payload)
        print(f"{record.vendor}: {record.total} {record.currency}")
```

完整的 `ChatResponse` 流式 API、并发消费游标、四类媒体各自支持的 MIME 类型、图像生成和回合取消，见[流式传输与多模态](https://antigravity.google/docs/sdk/streaming)。

## 示例代码

在 GitHub 上的 SDK 仓库中探索可运行示例：

*   [`structured_output.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/structured_output.py)：在调用自定义异步工具的 agent 上强制使用嵌套的 Pydantic `response_schema`。

## 后续步骤

*   [流式传输与多模态](https://antigravity.google/docs/sdk/streaming)：`ChatResponse` 流、媒体加载器、支持的 MIME 类型和取消的完整参考。
*   [会话与上下文](https://antigravity.google/docs/sdk/sessions)：检查 `conversation.history` 中的 `Step.structured_output`、持久化会话并配置预算。
*   [模型与配置](https://antigravity.google/docs/sdk/models)：配置 `RetryConfig`、`ModelAPIRetryConfig` 和 `ThinkingLevel`。
*   [工具与 skills](https://antigravity.google/docs/sdk/tools)：在结构化输出的同时配置 `BuiltinTools` 和自定义 Python 工具。
