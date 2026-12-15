---
title: "SDK 可观测性、评估与错误处理"
linkTitle: "SDK 可观测性与评估"
date: 2026-12-15
originalTitle: "Observability, evals, and errors"
sourceUrl: "https://antigravity.google/docs/sdk/observability/"
altUrls: ["https://antigravity.google/docs/sdk/observability.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 实测评测]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：SDK 通过 `UsageMetadata` 在单轮、会话累计和按轨迹（根会话与各子 agent）三个粒度报告 token 消耗，字段区分提示词、缓存、输出和思考 token，并记录实际 `service_tier`。安装 `google-antigravity[otel]` extra 后可用 `otel.get_otel_hooks()` 注册 OpenTelemetry 追踪，span 按 `antigravity.session`、每轮 `invoke_agent <agent_name>`、子 agent `invoke_agent <subagent_name>`、`antigravity.step.<step_index>` 和 `execute_tool <tool_name>` 分层；文档注明 `v0.1.24` 中子 agent 的父 span 在完成时不会自动关闭，本地配置下工具函数内自建 span 也不自动继承 `execute_tool` 上下文。`AgentConfig` 的 `.eval()` 预设提供标准化评估配置：默认禁用 `GENERATE_IMAGE`、关闭子 agent、设置 `policies=[policy.allow_all()]`、启用守护进程命令、使用 `RetryConfig.benchmark()`（最多 `4,294,967,295` 次 API 重试）和文本模型 `ThinkingLevel.HIGH`。文档还给出异常层级（`AntigravityConnectionError`、`AntigravityExecutionError`、`AntigravityCancelledError`、`AntigravityValidationError`、`ToolExecutionError` 等）、捕获取消、超时和启动错误的方式，以及缺少运行时二进制、凭据、GPU 等常见问题的排查说明。

**保留理由**：集中给出 token 计量粒度、OpenTelemetry span 层级与已知版本问题、`.eval()` 基准配置和 SDK 异常分类，是构建生产监控与评测的官方参考。

---

可观测性、评估与错误

衡量每轮和每个子代理（subagent）的 token 消耗，导出分布式 OpenTelemetry 追踪，用 `.eval()` 配置标准化评估预设，并在生产应用中干净地处理 SDK 异常。

## Token 用量跟踪

SDK 通过 `UsageMetadata`（从 `google.antigravity` 和 `google.antigravity.types` 两处导出）以三种粒度报告 token 消耗：

*   **每轮（`response.usage_metadata`）**：该轮中所有模型调用的累计用量。在其流完成时快照到每个 `ChatResponse`（以及 `WorkflowResult`）上，因此后续轮次不会覆盖已保留的响应对象。`agent.conversation.last_turn_usage` 返回最近一轮的增量（若记录为零 token 则返回 `None`）。
*   **会话累计（`agent.conversation.total_usage`）**：活动会话中每一轮和每个子代理的累计总量。
*   **每条轨迹（`agent.conversation.trajectory_usages`）**：`dict[str, UsageMetadata]`，把根对话轨迹 ID 和每个派生的[子代理](https://antigravity.google/docs/sdk/subagents)轨迹 ID 映射到各自的累计用量。

注意

`Step.usage_metadata` 已弃用，因为单次模型调用可能产生多个步骤。请始终读取 `response.usage_metadata`、`agent.conversation.total_usage` 或 `agent.conversation.trajectory_usages`。

### `UsageMetadata` 字段

未报告时字段为 `None`，当模型明确记录该类别为零 token 时为 `0`：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `prompt_token_count` | `int | None` | 提示词中的输入 token（包括任何缓存 token）。 |
| `cached_content_token_count` | `int | None` | `prompt_token_count` 中由上下文缓存提供的部分。 |
| `candidates_token_count` | `int | None` | 生成的输出 token，不含思考 token。 |
| `thoughts_token_count` | `int | None` | 内部模型推理/思考消耗的 token。 |
| `total_token_count` | `int | None` | 提示词、候选和思考 token 之和。 |
| `service_tier` | `ServiceTier | None` | 实际生效的推理层级（`STANDARD`、`PRIORITY` 或 `FLEX`），可用于检测优先层级回退到 `STANDARD`（见[模型与配置](https://antigravity.google/docs/sdk/models)）。 |

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig, UsageMetadata


async def main() -> None:
    turn_usages: list[UsageMetadata] = []

    async with Agent(LocalAgentConfig()) as agent:
        for prompt in [
            "List the Python modules in this directory.",
            "Delegate a quick summary of the largest module to a subagent.",
        ]:
            response = await agent.chat(prompt)
            await response.text()
            if response.usage_metadata is not None:
                turn_usages.append(response.usage_metadata)
                print(
                    f"Turn total={response.usage_metadata.total_token_count} "
                    f"(thoughts={response.usage_metadata.thoughts_token_count}, "
                    f"cached={response.usage_metadata.cached_content_token_count})"
                )

        # Session and per-trajectory breakdown (root + each subagent)
        print("Session total:", agent.conversation.total_usage.total_token_count)
        for traj_id, usage in agent.conversation.trajectory_usages.items():
            print(f"  trajectory {traj_id}: {usage.total_token_count} tokens")

    # UsageMetadata arithmetic: +, -, scalar *, and built-in sum()
    combined = sum(turn_usages, start=UsageMetadata())
    delta = turn_usages[1] - turn_usages[0] if len(turn_usages) == 2 else UsageMetadata()
    buffered_estimate = combined * 1.2
    print("Combined:", combined.total_token_count)
    print("Turn 2 - Turn 1:", delta.total_token_count)
    print("1.2x buffer:", buffered_estimate.total_token_count)


if __name__ == "__main__":
    asyncio.run(main())
```

`UsageMetadata` 支持加法（`u1 + u2`）、减法（`u2 - u1` 和 `0 - u1`）、非负有限标量乘法（`u * 1.5` 和 `1.5 * u`，计数会取整），以及 `sum(items, start=UsageMetadata())`（或非空时的 `sum(items)`，因为 `0 + u` 返回 `u` 的副本）。当两个记录的非 `None` `service_tier` 值不同时，合并后的层级默认为 `ServiceTier.STANDARD`。

要对模型调用、工具调用或 token 执行主动限制，配置 `types.BudgetConfig`（见[会话与上下文](https://antigravity.google/docs/sdk/sessions)）。

## OpenTelemetry 追踪

安装可选的 `otel` extra，用 OpenTelemetry span 对智能体会话进行插桩：

```bash
pip install "google-antigravity[otel]"
```

这会安装 `opentelemetry-api` 和 `opentelemetry-sdk`。从 `google.antigravity.utils.otel` 用 `otel.get_otel_hooks(agent_name="Antigravity")` 注册追踪 hook 套件（每个 `Agent` 实例创建一个新列表）：

```python
import asyncio
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import (
    ConsoleSpanExporter,
    SimpleSpanProcessor,
)
from google.antigravity import Agent, LocalAgentConfig
from google.antigravity.utils import otel


def lookup_release(service: str) -> str:
    """Returns the currently deployed version of a service."""
    return f"{service}@2.4.1"


async def main() -> None:
    provider = TracerProvider()
    provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))
    trace.set_tracer_provider(provider)

    config = LocalAgentConfig(
        tools=[lookup_release],
        hooks=otel.get_otel_hooks(agent_name="ReleaseBot"),
    )

    async with Agent(config) as agent:
        response = await agent.chat("What version of billing-api is deployed?")
        print(await response.text())

    provider.shutdown()


if __name__ == "__main__":
    asyncio.run(main())
```

### Span 层级与属性

所有 span 都在追踪器名称 `"google-antigravity-sdk"` 下发出，并按以下层级嵌套：

| Span 名称 | 父级 | 属性和状态 |
| --- | --- | --- |
| `antigravity.session` | 根 | 覆盖完整的 `async with Agent(config)` 会话生命周期。 |
| `invoke_agent <agent_name>` | `antigravity.session` | 每轮一个。设置 `gen_ai.operation.name="invoke_agent"` 和 `gen_ai.agent.name`。 |
| `invoke_agent <subagent_name>` | `invoke_agent <agent_name>` | 在 `invoke_subagent` 开始时创建（名称从 `TypeName`、`Role` 或 `"subagent"` 解析），以便子子代理步骤以它为父级。设置 `gen_ai.operation.name="invoke_agent"`、`gen_ai.agent.name` 和 `antigravity.subagent.trajectory_id`。 |
| `antigravity.step.<step_index>` | 轮次或子代理 span | 设置 `antigravity.step.index`、`antigravity.step.trajectory_id`、`antigravity.step.type` 和 `antigravity.step.status`；在 `StepStatus.ERROR` 时设置 `StatusCode.ERROR`。 |
| `execute_tool <tool_name>` | 活动步骤 span | 设置 `gen_ai.operation.name="execute_tool"` 和 `gen_ai.tool.name`。记录异常，并在工具失败时设置 `StatusCode.ERROR`。 |

注意

*   由于 `OTelPreToolCallHook` 作为 `PreToolCallDecideHook` 运行，`execute_tool` span 的时长包含任何交互式用户确认等待时间。
*   在 `v0.1.24` 中，父级 `invoke_agent <subagent_name>` span 在子代理完成时不会自动关闭；并且在本地智能体配置上，hook 和工具分发在独立的异步任务中运行，因此在工具函数内部启动的自定义 span 不会自动继承 `execute_tool` span 的上下文。
*   对于生产服务，请把 `SimpleSpanProcessor(ConsoleSpanExporter())` 换成带 OTLP 导出器的 `BatchSpanProcessor`。

## 日志与调试诊断

SDK 在标准 Python `"google.antigravity"` 日志器层级下记录日志。可以直接配置它，或在任何 `AgentConfig` 子类上传入 `debug_config`：

```python
import logging
from google.antigravity import LocalAgentConfig
from google.antigravity.connections.connection import DebugConfig

# Option 1: Standard Python logging (for example, INFO in staging/production)
logging.basicConfig(level=logging.INFO)
logging.getLogger("google.antigravity").setLevel(logging.INFO)

# Option 2: Shorthand boolean enables DebugConfig() (sets logger level to DEBUG)
quick_debug = LocalAgentConfig(debug_config=True)

# Option 3: Explicit DebugConfig for fine-grained control
custom_debug = LocalAgentConfig(
    debug_config=DebugConfig(
        enable_server_side_tracing=True,
        logging_level=logging.INFO,
    ),
)
```

`DebugConfig` 在配置实例化时立即设置 `"google.antigravity"` 日志器级别（`logging_level` 接受 `int`、级别名称 `str`，或 `None` 以保持日志器级别不变；请配置标准 Python 日志处理器如 `logging.basicConfig()`，以便发出 `DEBUG` 和 `INFO` 记录）。`enable_server_side_tracing`（默认 `True`）在本地智能体配置（`LocalAgentConfig`、`LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig`）上会被忽略。把日志与 `@hooks.post_tool_call`、`@hooks.on_tool_error` 或 `@hooks.on_compaction` 结合，可获得结构化的应用审计记录（见[生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle)）。

## 评估与基准测试

在 `AgentConfig`（`LocalAgentConfig`、`LiteRTAgentConfig` 或 `LocalOpenAIAgentConfig`）上使用流式的 `.eval()` 预设，在标准化、自主的配置下对编码和智能体任务进行基准测试：

```python
def eval(
    self,
    thinking_level: ThinkingLevel | None = ThinkingLevel.HIGH,
) -> Self: ...
```

### `.eval()` 配置了什么

调用 `.eval()` 会返回配置的修改副本，并保留你在基础配置上显式设置的任何字段：

| 设置 | `.eval()` 默认值 | 覆盖行为 |
| --- | --- | --- |
| `capabilities.disabled_tools` | `[BuiltinTools.GENERATE_IMAGE]` | 若你显式设置了 `capabilities.enabled_tools` 则省略，或被你的 `disabled_tools` 替换。 |
| `capabilities.enable_subagents` | `False` | 若在 `capabilities` 上显式设置则保留。 |
| `capabilities.run_command_config` | `RunCommandConfig(enable_daemons=True)` | 与任何显式的 `RunCommandConfig` 字段（如 `enable_sandbox=True` 或 `timeout_seconds`）合并。 |
| `policies` | `[policy.allow_all()]` | 若你显式传入 `policies=[...]` 则保留。 |
| `retry_config` | `RetryConfig.benchmark()` | 若你显式传入 `retry_config=...` 则保留。对瞬时的 429/503 错误最多使用 `4,294,967,295` 次 API 重试（`initial_sleep_duration_ms=1000`），同时保留默认的模型输出验证重试。 |
| 文本模型 `thinking_level` | `ThinkingLevel.HIGH` | 应用于使用 `GeminiAPIEndpoint` 或 `VertexEndpoint` 的每个 `ModelType.TEXT` 目标。传入 `thinking_level=ThinkingLevel.EXTRA_HIGH`（或其他级别）以自定义。 |

在沙箱化、预配置或本地模型上使用 `.eval()`

*   由于 `.eval()` 设置 `policies=[policy.allow_all()]` 并允许守护进程命令，请在隔离的容器或 VM 内运行评估工具（evaluation harness），并考虑添加 `RunCommandConfig(enable_sandbox=True)` 以及拒绝 `BypassSandbox=True` 的策略规则（见[策略与沙箱化](https://antigravity.google/docs/sdk/policies)）。
*   如果文本 `ModelTarget` 已经设置了 `GeminiModelOptions(thinking_level=...)`，或者你在 `LiteRTAgentConfig` 或 `LocalOpenAIAgentConfig`（它们没有 Gemini/Vertex 的 `models` 列表）上调用 `.eval()`，除非传入 `thinking_level=None`（例如 `LiteRTAgentConfig(model_path=path).eval(thinking_level=None)`），`.eval()` 会抛出 `ValueError`。在 `LiteRTAgentConfig` 上，`.eval(thinking_level=None)` 会保留自动应用的 `.lightweight()` 默认值（`BuiltinTools.minimal()`、`AgentBehavior.MINIMAL` 和 `CompactionConfig(token_threshold=40960)`），同时添加 `enable_daemons=True`、`policy.allow_all()` 和 `RetryConfig.benchmark()`。

### 运行评估并检查轨迹

将 `.eval()` 与 `agent.conversation.history`、`response.stop_reason` 和 `response.usage_metadata` 搭配使用，对最终输出和中间动作评分：

```python
import asyncio
from google.antigravity import (
    Agent,
    CapabilitiesConfig,
    LocalAgentConfig,
    ThinkingLevel,
    types,
)


async def evaluate_task(workspace: str, task_prompt: str) -> dict[str, object]:
    config = LocalAgentConfig(
        workspaces=[workspace],
        capabilities=CapabilitiesConfig(
            run_command_config=types.RunCommandConfig(
                enable_sandbox=True,
                timeout_seconds=300,
            ),
        ),
        budget_config=types.BudgetConfig(max_model_calls=40),
    ).eval(thinking_level=ThinkingLevel.HIGH)

    async with Agent(config) as agent:
        response = await agent.chat(task_prompt)
        final_text = await response.text()

        tool_calls = [call.name async for call in response.tool_calls]
        steps = agent.conversation.history
        failed_steps = [
            (step.step_index, step.error)
            for step in steps
            if step.status == types.StepStatus.ERROR
        ]
        usage = agent.conversation.total_usage

        return {
            "conversation_id": agent.conversation_id,
            "stop_reason": response.stop_reason.value,
            "final_text": final_text,
            "step_count": len(steps),
            "compactions": len(agent.conversation.compaction_indices),
            "tool_calls": tool_calls,
            "failed_steps": failed_steps,
            "total_tokens": usage.total_token_count,
            "thought_tokens": usage.thoughts_token_count,
            "trajectory_tokens": {
                tid: u.total_token_count
                for tid, u in agent.conversation.trajectory_usages.items()
            },
        }


if __name__ == "__main__":
    result = asyncio.run(
        evaluate_task(
            "/abs/path/to/fixture_repo",
            "Run the test suite, fix any failing tests, and re-run to verify.",
        )
    )
    print(result)
```

`agent.conversation.history` 中的每个 `types.Step` 暴露 `id`、`step_index`、`trajectory_id`、`parent_trajectory_id`（子代理步骤非空）、`depth`（根对话为 `0`；在本地智能体配置上子代理步骤仍为 `0`，因此请用 `step.parent_trajectory_id` 筛选子代理轨迹）、`type`（`StepType`）、`source`（`StepSource`）、`target`（`StepTarget`）、`status`（`StepStatus`）、`content`、`thinking`、`tool_calls`、`error`、`is_complete_response`、`structured_output` 和 `workflow_progress`。

## 错误处理

### 异常层级

| 异常 | 导入路径 | 基类 | 额外属性 | 触发时机 |
| --- | --- | --- | --- | --- |
| `AntigravityConnectionError` | `google.antigravity.types` | `Exception` | 无 | 意外的 WebSocket 传输关闭/读取器失败，或不可重试的 HTTP `400`、`401` 或 `403` 系统错误步骤（包括在 `LocalOpenAIAgentConfig` 上）。 |
| `AntigravityExecutionError` | `google.antigravity.types` | `Exception` | 无 | 终止性代理循环错误（包括 `StopReason.QUOTA_EXHAUSTED`、其他终止性 HTTP 错误如 `404` 或耗尽的 `429`/`5xx` 重试，或 `@hooks.pre_turn` 拒绝），或本地运行时退出码非零。 |
| `AntigravityCancelledError` | `google.antigravity.types` | `asyncio.CancelledError` | 无 | 使用 `await response.cancel()` 或 `await agent.conversation.cancel()` 以编程方式中止活动轮次。 |
| `AntigravityValidationError` | `google.antigravity.types` | `Exception` | `message: str`、`errors: list[dict[str, Any]]` | 会话启动验证失败（例如缺少 `GEMINI_API_KEY` 或 Vertex 凭据、`models` 中的 `ModelTarget` 缺少 `endpoint`、`LocalOpenAIAgentConfig` 缺少 `base_url`，或不存在的 `LiteRTAgentConfig.model_path`）。 |
| `ToolExecutionError` | `google.antigravity`（以及 `types`） | `RuntimeError` | `tool_name: str`、`server_name: str | None`、`call_id: str | None`、`step_id: str | None` | 工具失败时交付给 `@hooks.on_tool_error`，以及在未调用 `run_workflow` 或它以 `StepStatus.ERROR` 结束时由 `await agent.beta.run_workflow(...)` 抛出。 |
| `RuntimeError` | 内置 | `Exception` | 标准 | 缺少 `localharness` 二进制文件或 `litert-lm` 依赖、本地子进程/WebSocket 启动或握手失败（例如缺少 `LocalOpenAIAgentConfig.model`），或在会话开始前访问 `agent.conversation`。 |
| `WorkflowError` | `google.antigravity.beta.workflows` | `Exception` | 无 | 工作流语法/AST 验证失败（`@workflows.define` 上有参数、顶层 `return`、任何 `yield` 或 `print()`）。 |
| `ToolError` | `google.antigravity.beta.workflows` | `WorkflowError` | `tool: str`、`message: str` | 在运行中的工作流脚本内，当 `await workflows.call_tool(...)` 失败或目标是不受支持或已禁用的工具时抛出。 |
| `pydantic.ValidationError` / `ValueError` | `pydantic` / 内置 | `ValueError` | 标准 | 无效的配置参数、空的 `chat()` 提示词、缺少安全策略，或互斥字段。 |

### 捕获 SDK 异常与取消

由于 `AntigravityCancelledError` 继承自 `asyncio.CancelledError`，请始终在 `asyncio.CancelledError` 之前捕获 `types.AntigravityCancelledError`，以便把以编程方式调用的 `response.cancel()` 与任务超时或取消分开处理：

```python
import asyncio
import pydantic
from google.antigravity import (
    Agent,
    LocalAgentConfig,
    ToolExecutionError,
    hooks,
    types,
)


@hooks.on_tool_error
def recover_tool_error(err: Exception) -> str | None:
    if isinstance(err, ToolExecutionError):
        print(
            f"Tool failed: name={err.tool_name} server={err.server_name} "
            f"call_id={err.call_id} step_id={err.step_id}: {err}"
        )
        # Return a non-empty string to replace the raw error sent to the model
        return f"Tool '{err.tool_name}' failed ({err}). Try an alternative approach."
    return None


async def run_safely(prompt: str) -> str | None:
    response: types.ChatResponse | None = None
    try:
        config = LocalAgentConfig(hooks=[recover_tool_error])
        async with asyncio.timeout(120), Agent(config) as agent:
            response = await agent.chat(prompt)
            return await response.text()
    except types.AntigravityCancelledError as err:
        print(f"Turn cancelled by caller: {err}")
    except (TimeoutError, asyncio.CancelledError):
        print("Session timed out or parent task was cancelled; runtime cleaned up.")
    except (types.AntigravityValidationError, pydantic.ValidationError, ValueError) as err:
        print(f"Invalid configuration or input: {err}")
    except types.AntigravityConnectionError as err:
        print(f"Backend connection error: {err}")
    except types.AntigravityExecutionError as err:
        if (
            response is not None
            and response.stop_reason == types.StopReason.QUOTA_EXHAUSTED
        ):
            print("Halted: model API quota exhausted.")
        else:
            print(f"Agent execution failed: {err}")
    except ToolExecutionError as err:
        print(f"Workflow or tool failure ({err.tool_name}): {err}")
    except RuntimeError as err:
        print(f"Runtime startup or handshake failure: {err}")
    return None
```

注意，`agent.chat()` 内正常的工具失败不会中止该轮：运行时会捕获它们，以 `ToolExecutionError` 调用任何 `@hooks.on_tool_error` hook（原始 Python 异常子类如 `ValueError` 不会越过运行时边界保留），并把错误消息回传给模型以便其自我修正。hook 模式见[生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle)，自定义 `RetryConfig` 见[模型与配置](https://antigravity.google/docs/sdk/models)。

当会话因 `asyncio.timeout()`、`asyncio.CancelledError` 或启动异常而退出时，`Agent.__aexit__` 会确定性地终止并回收本地运行时子进程，并关闭 stdio 管道和 WebSocket 传输。

## 故障排查

*   **从 GitHub 克隆后缺少运行时二进制文件**：克隆 `antigravity-sdk-python` 不包含编译好的 `localharness` 二进制文件。在虚拟环境中用 `pip install google-antigravity` 从 PyPI 安装平台 wheel。对于单独阶段存放该二进制文件的自定义部署，设置 `ANTIGRAVITY_HARNESS_PATH`（在环境中或在 `LocalAgentConfig(env={"ANTIGRAVITY_HARNESS_PATH": "/abs/path/to/localharness"})` 中）。
*   **缺少凭据（`AntigravityValidationError: A Gemini API key is required`）**：在 `os.environ` 中导出 `GEMINI_API_KEY`、传入 `LocalAgentConfig(api_key="...")`、用 `vertex=True` 启用 Gemini Enterprise（见[认证](https://antigravity.google/docs/sdk/authentication)），或切换到 `LiteRTAgentConfig` / `LocalOpenAIAgentConfig`。
*   **`app_data_dir` 拒绝相对路径或 `~` 路径**：`app_data_dir` 需要已展开的绝对路径（`os.path.abspath(os.path.expanduser("~/my-agent-data"))`）。相对路径和原始 `"~/..."` 字符串会引发验证错误。
*   **`LiteRTAgentConfig.model_path` 中未展开的 `~`**：`model_path` 不会自动展开波浪号。用 `os.path.expanduser("~/.litert-lm/models/gemma4-26b/model.litertlm")` 包裹路径。（相比之下，`workspaces` 和 `from_file()` 会展开 `~`。）
*   **`LiteRTAgentConfig` 出现缺少 GPU 警告或推理缓慢**：当 `backend="gpu"` 时，SDK 会检查 Metal（Apple Silicon）或 CUDA（Linux/Windows）。如果未检测到受支持的 GPU，而你确实希望回退到 CPU，请设置 `backend=LiteRTBackend.CPU`（或 `backend="cpu"`），或导出 `ANTIGRAVITY_ALLOW_CPU=1` 以消除硬件警告。见[本地模型](https://antigravity.google/docs/sdk/local-models)。
*   **无效的 `conversation_id`**：自定义 `conversation_id` 值必须至少 32 个字符长，并匹配 `^[a-zA-Z0-9-]+$`（仅字母、数字和连字符；下划线会引发验证错误）。
*   **`Write tools or MCP servers are enabled without a safety policy`**：除非限制 `capabilities=CapabilitiesConfig(enabled_tools=BuiltinTools.read_only())` 或附加 `PreToolCallDecideHook`，否则应避免 `policies=[]`。使用默认的 `confirm_run_command()` 或显式策略列表（见[策略与沙箱化](https://antigravity.google/docs/sdk/policies)）。

## 下一步

*   **[会话与上下文](https://antigravity.google/docs/sdk/sessions)**：配置 `BudgetConfig`、`CompactionConfig`、会话恢复和编程式取消。
*   **[生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle)**：用 `@hooks.on_tool_error` 拦截工具错误并构建自定义审计 hook。
*   **[API 参考](https://antigravity.google/docs/sdk/reference)**：查阅每个公共类、方法、枚举和环境变量。
*   **[示例](https://antigravity.google/docs/sdk/examples)**：运行 [`observability.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/observability.py)、[`observability_otel.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/observability_otel.py) 和 [`error_handler.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/error_handler.py)。
