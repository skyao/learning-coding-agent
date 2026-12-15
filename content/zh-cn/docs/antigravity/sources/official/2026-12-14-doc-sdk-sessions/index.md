---
title: "会话与上下文"
linkTitle: "SDK 会话上下文"
date: 2026-12-14
originalTitle: "Sessions and context"
sourceUrl: "https://antigravity.google/docs/sdk/sessions/"
altUrls: ["https://antigravity.google/docs/sdk/sessions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [上下文工程, Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：SDK 通过 Layer 2 `Conversation` API、`save_dir` 与 `conversation_id` 持久化、`app_data_dir` 隔离、`CompactionConfig` 自动压缩和 `types.BudgetConfig` 执行预算管理多轮状态。`Conversation` 默认把内存 `history` 限制为 10,000 条 `Step`，自定义 `conversation_id` 需至少 32 个字符且仅含 ASCII 字母、数字和连字符。`SessionContinuationMode` 提供 `RESUME`、`CREATE_OR_RESUME`、`CREATE_ONLY` 三种重连语义，`app_data_dir` 必须为绝对路径，默认 `~/.gemini/antigravity`。`BudgetConfig` 可限制模型调用、工具调用和 token 预算，`BudgetScope` 分 `LIFETIME` 与 `FORWARD_LOOKING`，超限以 `StopReason.MAX_*_EXCEEDED` 干净停止。

**保留理由**：给出了会话持久化与恢复的校验规则、压缩阈值与默认值、`BudgetConfig` 各字段及 `StopReason` 语义，属于概览页没有的操作细节。

---

会话与上下文

使用第二层（Layer 2）`Conversation` API、基于磁盘的会话持久化（`save_dir` 与 `conversation_id`）、隔离的应用数据目录（`app_data_dir`）、自动上下文压缩（`CompactionConfig`）以及执行预算（`types.BudgetConfig`），在智能体生命周期内管理多轮状态。

## 使用 `Conversation` API

每个已启动的 `Agent` 都拥有一个 Layer 2 `Conversation`，可通过 `agent.conversation` 访问（在进入 `async with Agent(config)` 之前访问会抛出 `RuntimeError`）。大多数应用使用 `agent.chat()` 发送轮次，然后使用 `agent.conversation` 检查步骤历史、按轨迹统计的 token 用量、压缩事件或底层步骤流。

```python
from google.antigravity import Agent, LocalAgentConfig, types

async with Agent(LocalAgentConfig()) as agent:
    # Low-level send + step-by-step trajectory streaming
    await agent.conversation.send("List the main modules in this project.")
    async for step in agent.conversation.receive_steps():
        if (
            step.source == types.StepSource.MODEL
            and step.type == types.StepType.TEXT_RESPONSE
            and step.is_complete_response
        ):
            print(step.content)

    print(f"Turns: {agent.conversation.turn_count}")
    print(f"Recorded steps: {len(agent.conversation.history)}")
    print(f"Total tokens: {agent.conversation.total_usage.total_token_count}")
```

### 独立的 `Conversation.create(strategy)`

当你需要直接进行 Layer 2 会话控制、而不使用第一层（Layer 1）`Agent` 封装时，可使用 `Conversation.create(strategy)` 异步上下文管理器和 `ConnectionStrategy`（例如 `LocalConnectionStrategy`）直接打开一个 `Conversation`：

```python
from google.antigravity import GeminiAPIEndpoint, ModelTarget, ModelType, policy
from google.antigravity.connections.local import LocalConnectionStrategy
from google.antigravity.conversation.conversation import Conversation
from google.antigravity.models import DEFAULT_MODEL

strategy = LocalConnectionStrategy(
    workspaces=["."],
    models=[
        ModelTarget(
            name=DEFAULT_MODEL,
            types=[ModelType.TEXT],
            endpoint=GeminiAPIEndpoint(),
        ),
    ],
    policies=policy.confirm_run_command(),
)

async with Conversation.create(strategy) as conversation:
    response = await conversation.chat("Summarize README.md.")
    print(await response.text())
    print(f"Session ID: {conversation.conversation_id}")
```

注意

`Conversation.create(strategy)` 负责管理 strategy 生命周期，并记录历史、用量和压缩索引；而 `LocalAgentConfig` 和 `Agent` 额外提供默认模型与安全策略接线、声明式策略校验、批量 hook 注册、MCP 服务器桥接、`ToolContext` 注入以及 `TriggerRunner` 启动。除非你直接管理 `ConnectionStrategy`，否则优先使用 `agent.conversation`。

### `Conversation` 的方法和属性

`Conversation(conn, *, max_history_size=10_000, history=None)` 默认将其内存中的 `history` 缓冲区上限设为 **10,000** 条 `Step` 条目；随着新步骤到达，会裁剪最旧的条目（并相应平移轮次与压缩索引）。

| 成员 | 签名 / 类型 | 说明 |
| --- | --- | --- |
| `Conversation.create` | `async with Conversation.create(strategy) as conv` | 类方法异步上下文管理器，进入 `strategy`、建立连接，并返回一个以任何已恢复历史初始化的 `Conversation`。 |
| `chat(prompt=None, **kwargs)` | `async -> types.ChatResponse` | 调用 `send(prompt, **kwargs)` 并返回惰性流式的 `ChatResponse`（见[流式与多模态](https://antigravity.google/docs/sdk/streaming)）。 |
| `send(prompt, **kwargs)` | `async -> None` | 发送一个 `Content` 提示词。如果上一轮仍在进行，会先把剩余步骤排入历史（或等待 `wait_for_idle()`）。 |
| `receive_steps()` | `AsyncIterator[types.Step]` | 在 `Step` 对象到达时逐个产出，将每个追加到 `history`，并在该轮空闲后退出（并发调用会抛出 `RuntimeError`）。 |
| `receive_chunks()` | `AsyncIterator[StreamChunk | ToolCall]` | 包装 `receive_steps()`，产出实时的 `types.Thought`、`types.Text` 以及去重后的 `types.ToolCall` 事件。 |
| `get_last_structured_output()` | `-> Any | None` | 返回最近一个根 `FINISH` 步骤解析出的结构化输出，或 `None`（见[结构化输出](https://antigravity.google/docs/sdk/structured-output)）。 |
| `history` | `list[types.Step]` | 按到达顺序累积步骤的浅拷贝（最多 `max_history_size` 条，默认 `10_000`）。 |
| `clear_history()` | `-> None` | 清除已记录的步骤、轮次索引、压缩索引和缓存的轮次输出以回收内存，但不关闭会话。 |
| `compaction_indices` | `list[int]` | `history` 中已完成的、`depth == 0` 的 `COMPACTION` 步骤的位置（本地会话中有活跃子智能体时，还应检查 `not step.parent_trajectory_id` 以限定为根压缩）。 |
| `turn_count` | `int` | 当前历史窗口内记录的 `send()` 调用次数。 |
| `last_response` | `str` | 最近一个 `is_complete_response=True` 步骤的 `content`，或 `""`。 |
| `last_turn_usage` | `UsageMetadata | None` | 最近一轮的 token 用量增量；若为零或不可用则为 `None`。 |
| `total_usage` | `UsageMetadata` | 会话中所有轮次的累计 token 用量。 |
| `trajectory_usages` | `dict[str, UsageMetadata]` | 按 `trajectory_id` 索引的累计 token 用量（根对话加上每个子智能体轨迹）。 |
| `conversation_id` | `str` | 连接报告的活跃对话标识符（在本地会话上为 `""`，在收到某轮的第一个实时步骤之前 `agent.conversation_id` 为 `None`）。 |
| `sandbox_status` | `SandboxStatus | None` | 握手时报告的 OS 命令沙箱可用性（见[策略与沙箱](https://antigravity.google/docs/sdk/policies)）。 |
| `connection` | `Connection` | 供高级集成使用的底层 Layer 3 传输。 |
| `is_idle` | `bool` | 当没有正在执行的轮次且会话可以接收输入时为 `True`。 |
| `wait_for_idle()` | `async -> None` | 阻塞等待当前活跃轮次完成、会话变为空闲。 |
| `wait_for_wakeup(timeout=300.0)` | `async -> bool` | 委托给 `Connection.wait_for_wakeup(timeout)`。在支持后台唤醒的自定义 `Connection` 实现上最多阻塞 `timeout` 秒（唤醒时返回 `True`，超时返回 `False`）；在本地连接（`LocalAgentConfig`、`LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig`）上立即返回 `False`，不阻塞。 |
| `cancel()` | `async -> None` | 取消当前正在进行的轮次。 |
| `disconnect()` | `async -> None` | 关闭底层连接传输并释放后台资源。 |

### `Step` 结构与枚举

`conversation.history` 中的每一项（或 `receive_steps()` 产出的每一项）都是一个 `types.Step` 模型，用于捕获根智能体或嵌套子智能体中的单条轨迹事件：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `str` | 步骤标识符（未设置时为 `""`）。 |
| `step_index` | `int` | 步骤在其轨迹内的从零开始的索引。 |
| `trajectory_id` | `str` | 发出该步骤的轨迹标识符（对根智能体匹配 `conversation_id` 或 `"main"`；每个子智能体唯一）。 |
| `parent_trajectory_id` | `str` | 子智能体步骤的父轨迹标识符（根步骤为 `""`）。 |
| `depth` | `int` | 嵌套深度（默认为 `0`；本地 harness 步骤不会为[子智能体](https://antigravity.google/docs/sdk/subagents)填充 `depth`，因此应检查 `bool(step.parent_trajectory_id)` 来识别子智能体步骤）。 |
| `type` | `types.StepType` | `TEXT_RESPONSE`、`TOOL_CALL`、`SYSTEM_MESSAGE`、`COMPACTION`、`FINISH`、`THINKING` 或 `UNKNOWN`。 |
| `source` | `types.StepSource` | `SYSTEM`、`USER`、`MODEL` 或 `UNKNOWN`。 |
| `target` | `types.StepTarget` | `USER`（`"TARGET_USER"`）、`ENVIRONMENT`（`"TARGET_ENVIRONMENT"`）、`UNSPECIFIED`（`"TARGET_UNSPECIFIED"`）或 `UNKNOWN`。 |
| `status` | `types.StepStatus` | `ACTIVE`、`DONE`、`WAITING_FOR_USER`、`ERROR`、`CANCELED` 或 `UNKNOWN`。 |
| `content` / `content_delta` | `str` | 该步骤的完整文本内容或增量文本增量。 |
| `thinking` / `thinking_delta` | `str` | 该步骤的完整推理文本或增量推理增量。 |
| `tool_calls` | `list[types.ToolCall]` | 与该步骤关联的工具调用。 |
| `error` | `str` | 当 `status` 为 `StepStatus.ERROR` 时的错误消息。 |
| `is_complete_response` | `bool | None` | 当该步骤携带最终响应消息时为 `True`。 |
| `structured_output` | `Any | None` | 配置 `response_schema` 时在 `StepType.FINISH` 步骤上提取的已解析 JSON 载荷。 |
| `workflow_progress` | `beta.WorkflowProgress | None` | `run_workflow` 步骤的进度元数据（见[工作流](https://antigravity.google/docs/sdk/workflows)）。 |

注意

`Step.usage_metadata` 已弃用，因为 token 用量是按每次模型调用而非按步骤报告的。单轮用量请读取 `response.usage_metadata`，会话统计请读取 `conversation.last_turn_usage`、`conversation.total_usage` 和 `conversation.trajectory_usages`。

## 持久化与恢复会话

默认情况下，当 `save_dir` 为 `None` 时，SDK 会在操作系统临时目录中创建一个新的按会话划分的临时目录（`antigravity_*`），该目录在会话退出时不会自动删除。要在进程重启之间保留对话轨迹，请将 `save_dir` 设为持久目录，并在重新连接时传入相同的 `conversation_id`：

```python
from google.antigravity import Agent, LocalAgentConfig, types

save_dir = "./agent_sessions"

# Session 1: Create a persisted conversation and record its ID
async with Agent(LocalAgentConfig(save_dir=save_dir)) as agent:
    response = await agent.chat(
        "We are migrating the billing service from REST to gRPC."
    )
    print(await response.text())
    saved_id = agent.conversation_id
    print(f"Saved conversation ID: {saved_id}")

# Session 2: Resume the saved trajectory in a later process
resume_config = LocalAgentConfig(
    save_dir=save_dir,
    conversation_id=saved_id,
    session_continuation_mode=types.SessionContinuationMode.RESUME,
)

async with Agent(resume_config) as agent:
    response = await agent.chat("Which service and protocol are we migrating?")
    print(await response.text())
```

### 自定义对话 ID

你可以从初始会话中捕获运行时分配的 `agent.conversation_id`，也可以在 `LocalAgentConfig` 上提供自己的确定性 `conversation_id`。自定义 ID 会在构建配置时校验，并且必须：

*   至少 **32 个字符**长（`len(conversation_id) >= 32`）。
*   仅包含 ASCII 字母、数字和连字符（`^[a-zA-Z0-9-]+$`）。下划线和空格会抛出 `ValueError`。

```python
config = LocalAgentConfig(
    save_dir="./agent_sessions",
    conversation_id="customer-42-session-2026-11-18-0001",
    session_continuation_mode=types.SessionContinuationMode.CREATE_OR_RESUME,
)
```

### 使用 `SessionContinuationMode` 控制重连

设置 `session_continuation_mode`（`types.SessionContinuationMode | None`，默认 `None`）以强制严格的创建或恢复语义：

| 模式 | 值 | 行为 |
| --- | --- | --- |
| `SessionContinuationMode.RESUME` | `"resume"` | 恢复 `save_dir` 中已有的会话；若不存在匹配会话则失败（包括 `save_dir` 为 `None` 的情况：此时从新的临时目录开始并抛出 `RuntimeError`）。需要 `conversation_id`（省略会抛出 `ValueError`）。 |
| `SessionContinuationMode.CREATE_OR_RESUME` | `"create_or_resume"` | 若 `conversation_id` 已在 `save_dir` 中存在则恢复该会话，否则创建一个新会话。 |
| `SessionContinuationMode.CREATE_ONLY` | `"create_only"` | 创建全新会话；若具有相同 `conversation_id` 的会话已存在则失败。 |

省略 `session_continuation_mode`（为 `None`）时，提供 `save_dir` 和已存在的 `conversation_id` 会在存在已保存会话时恢复它，否则创建它。

## 使用 `app_data_dir` 隔离应用数据

`save_dir` 存储序列化的会话轨迹，而 `app_data_dir` 控制本地运行时写入按对话划分的 `brain/<conversation_id>/` 产物（例如 `/plan` 文档和报告）、临时文件以及生成或上传的媒体的位置。

*   **默认值**：`~/.gemini/antigravity`（当 `app_data_dir` 为 `None` 时自动解析）。
*   **校验**：`app_data_dir` 必须是**绝对路径**（`os.path.isabs(app_data_dir)`）。相对路径和未展开的 `~` 字符串（例如 `"~/my-agent-data"`）会抛出 `ValueError`；请先用 `pathlib.Path(...).expanduser().resolve()` 展开用户目录或相对路径。

覆盖 `app_data_dir` 以按租户、测试运行或沙箱任务隔离产物（设置 `AgentBehavior.INTERACTIVE`，以便智能体收到内置的 `brain/<conversation_id>/` 产物目录说明）：

```python
import pathlib
import tempfile
from google.antigravity import (
    Agent,
    AgentBehavior,
    CapabilitiesConfig,
    LocalAgentConfig,
)

app_data = pathlib.Path(tempfile.mkdtemp(prefix="agent_appdata_")).resolve()

config = LocalAgentConfig(
    app_data_dir=str(app_data),
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
    ),
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Create an artifact named 'audit_summary.md' outlining key checks."
    )
    print(await response.text())

    artifact = app_data / "brain" / str(agent.conversation_id) / "audit_summary.md"
    if artifact.exists():
        print(f"Artifact stored at: {artifact}")
```

## 配置上下文压缩

冗长的多轮和工具密集型会话会累积大轨迹。在 `compaction_config` 上配置 `CompactionConfig(token_threshold: int | None = None)`，以便在活跃上下文超过 `token_threshold`（必须 `> 0`）后自动摘要较早的对话轮次，同时按原样保留最近的轮次，并将上下文与延迟控制在目标范围内。

*   当 `compaction_config` 为 `None`（或 `token_threshold` 为 `None`）时，运行时应用其内置默认阈值。
*   对配置实例调用 `.lightweight()`（例如 `LocalAgentConfig().lightweight()`）会返回一个设置了 `CompactionConfig(token_threshold=65536)` 的副本，除非你提供了显式的 `compaction_config`。
*   除非覆盖 `compaction_config`，`LiteRTAgentConfig` 会根据其默认的 65,536-token KV 缓存容量自动推导出 `CompactionConfig(token_threshold=40960)`（预留 16,384 个输出 token 和 8,192-token 安全缓冲区）。见[本地模型](https://antigravity.google/docs/sdk/local-models)。

注意

`CapabilitiesConfig.compaction_threshold` 已弃用并会发出弃用警告。请改为直接在 `LocalAgentConfig`（或另一个 `AgentConfig` 子类）上传入 `compaction_config=CompactionConfig(token_threshold=...)`。

你既可以通过 `@hooks.on_compaction` 实时观察压缩事件（它会收到表示本次压缩的 `types.Step`），也可以在轮次结束后通过 `agent.conversation.compaction_indices` 查看。即使被压缩的步骤离开了模型的活跃提示词窗口，它们仍保留在 `agent.conversation.history` 中，供审计和转录使用：

```python
from google.antigravity import (
    Agent,
    CompactionConfig,
    LocalAgentConfig,
    hooks,
    types,
)

@hooks.on_compaction
async def on_compacted(step: types.Step) -> None:
    print(f"Context compacted at trajectory step {step.step_index}")

config = LocalAgentConfig(
    compaction_config=CompactionConfig(token_threshold=50_000),
    hooks=[on_compacted],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Inspect each package directory and compile an architecture overview."
    )
    print(await response.text())

    # History indices of completed compaction steps (filter out subagent steps if any)
    for idx in agent.conversation.compaction_indices:
        compaction_step = agent.conversation.history[idx]
        if not compaction_step.parent_trajectory_id:
            print(
                f"History[{idx}]: {compaction_step.type.value} ({compaction_step.status.value})"
            )
```

关于注册基于类的 `OnCompactionHook` 处理器以及将压缩与其他会话 hook 结合使用，见[生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle)。

## 强制执行预算并处理停止原因

在 `LocalAgentConfig` 上传入 `budget_config=types.BudgetConfig(...)`，以限制根对话及所有派生出的子智能体合计的模型调用、工具执行和 token 开销。所有数值限制默认都是 `None`（无限制），指定时必须 `>= 1`；你可以同时设置任意组合的限制。

| 字段 | 类型 | 默认值 | 统计内容 |
| --- | --- | --- | --- |
| `max_model_calls` | `int | None` | `None` | `scope` 内模型调用（推理或生成调用）的最大次数。 |
| `max_tool_calls` | `int | None` | `None` | `scope` 内内置工具、自定义工具和 MCP 工具的调用最大次数。 |
| `max_input_tokens` | `int | None` | `None` | `scope` 内各模型调用累计的**净未缓存**输入 token 上限（`prompt_token_count - cached_content_token_count`）。 |
| `max_output_tokens` | `int | None` | `None` | `scope` 内累计输出 token 上限（`candidates_token_count + thoughts_token_count`）。 |
| `max_total_tokens` | `int | None` | `None` | `scope` 内累计总净 token 上限（净未缓存输入 token 加输出 token）。 |
| `scope` | `types.BudgetScope` | `BudgetScope.LIFETIME` | 限制是作用于从第 0 步开始的累计开销（`LIFETIME`），还是仅作用于配置或恢复之后的新开销（`FORWARD_LOOKING`）。 |

全部五个数值预算限制都会在每次调用后评估；一旦累计用量达到任一已配置限制，待处理的工具调用会被拒绝，后续模型调用会以相应的 `StopReason` 停止。

### 为恢复的会话选择 `BudgetScope`

`types.BudgetScope` 控制恢复已持久化的对话时如何评估计数器：

*   **`BudgetScope.LIFETIME`**（`"LIFETIME"`，默认）：统计从对话开始（第 0 步）起的所有调用和 token，包括从 `save_dir` 恢复的先前会话。
*   **`BudgetScope.FORWARD_LOOKING`**（`"FORWARD_LOOKING"`）：仅统计当前会话开始或恢复之后消耗的增量，使你能够在已有轨迹之上授予新的每次运行额度。

```python
from google.antigravity import Agent, LocalAgentConfig, types

save_dir = "./agent_sessions"

# Initial session with a tight lifetime budget
initial_config = LocalAgentConfig(
    save_dir=save_dir,
    budget_config=types.BudgetConfig(
        max_model_calls=5,
        max_tool_calls=10,
        max_total_tokens=25_000,
    ),
)

async with Agent(initial_config) as agent:
    res = await agent.chat("Analyze failing unit tests in tests/.")
    print(await res.text())
    print(f"Stop reason: {res.stop_reason.value}")
    conv_id = agent.conversation_id

# Resume later with a fresh forward-looking budget for follow-up work
resumed_config = LocalAgentConfig(
    save_dir=save_dir,
    conversation_id=conv_id,
    session_continuation_mode=types.SessionContinuationMode.RESUME,
    budget_config=types.BudgetConfig(
        max_model_calls=3,
        max_output_tokens=4_000,
        scope=types.BudgetScope.FORWARD_LOOKING,
    ),
)

async with Agent(resumed_config) as agent:
    follow_up = await agent.chat("Propose the smallest fix for the top failure.")
    try:
        text = await follow_up.text()
        if follow_up.stop_reason != types.StopReason.UNSPECIFIED:
            print(f"Budget stop: {follow_up.stop_reason.value}")
        else:
            print(text)
    except types.AntigravityExecutionError as err:
        print(f"Stopped ({follow_up.stop_reason.value}): {err}")
```

### `StopReason` 参考

预算耗尽（`MAX_*_EXCEEDED`）会干净地停止该轮，而不是抛出异常。请排空 `ChatResponse`（例如使用 `await response.text()` 或 `await response.resolve()`）并检查 `response.stop_reason`。相比之下，`StopReason.QUOTA_EXHAUSTED` 伴随终止性的后端配额失败，在排空响应时会抛出 `types.AntigravityExecutionError`，但 `response.stop_reason` 仍会被填充以便在处理程序中检查：

| `types.StopReason` 成员 | 值 | 含义 |
| --- | --- | --- |
| `StopReason.UNSPECIFIED` | `"UNSPECIFIED"` | 默认值，表示正常完成该轮，没有遇到预算或配额中止。 |
| `StopReason.MAX_MODEL_CALLS_EXCEEDED` | `"MAX_MODEL_CALLS_EXCEEDED"` | 会话已达到或超过 `BudgetConfig.max_model_calls`。 |
| `StopReason.MAX_TOOL_CALLS_EXCEEDED` | `"MAX_TOOL_CALLS_EXCEEDED"` | 会话已达到或超过 `BudgetConfig.max_tool_calls`。 |
| `StopReason.MAX_INPUT_TOKENS_EXCEEDED` | `"MAX_INPUT_TOKENS_EXCEEDED"` | 净未缓存输入 token 已达到或超过 `BudgetConfig.max_input_tokens`。 |
| `StopReason.MAX_OUTPUT_TOKENS_EXCEEDED` | `"MAX_OUTPUT_TOKENS_EXCEEDED"` | 累计输出 token（candidates 加 thoughts）已达到或超过 `BudgetConfig.max_output_tokens`。 |
| `StopReason.MAX_TOTAL_TOKENS_EXCEEDED` | `"MAX_TOTAL_TOKENS_EXCEEDED"` | 累计净 token（未缓存输入加输出）已达到或超过 `BudgetConfig.max_total_tokens`。 |
| `StopReason.QUOTA_EXHAUSTED` | `"QUOTA_EXHAUSTED"` | 该轮期间后端模型 API 配额耗尽（排空时抛出 `AntigravityExecutionError`）。 |

## 示例代码

浏览 GitHub 上 SDK 仓库中的可运行脚本：

*   [`persistence.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persistence.py)：将 `agent.conversation_id` 与 `save_dir` 一同保存，并在新的 `Agent` 实例中恢复上下文。
*   [`app_data_dir_override.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/app_data_dir_override.py)：将 `brain/` 产物和会话媒体定向到自定义的绝对路径 `app_data_dir`。
*   [`compaction.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/compaction.py)：使用 `CompactionConfig` 配置滑动窗口轨迹压缩。
*   [`budget_limits.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/budget_limits.py)：全部五个 `BudgetConfig` 限制、`StopReason` 处理，以及恢复会话上的 `BudgetScope.FORWARD_LOOKING`。

## 下一步

*   [生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle)：为会话开始/结束、压缩、轮次和后台触发器挂接 hook。
*   [可观测性、评估与错误](https://antigravity.google/docs/sdk/observability)：审计跨轨迹的 token 用量、导出 OpenTelemetry span，并处理 SDK 异常。
*   [流式与多模态](https://antigravity.google/docs/sdk/streaming)：流式传输轮次分块，并使用 `AntigravityCancelledError` 取消活跃轮次。
*   [API 参考](https://antigravity.google/docs/sdk/reference)：`google.antigravity` 的完整类、方法和枚举参考。
