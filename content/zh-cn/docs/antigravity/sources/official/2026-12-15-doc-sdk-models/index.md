---
title: "SDK 模型配置：默认模型、路由、重试与预设"
linkTitle: "SDK 模型与配置"
date: 2026-12-15
originalTitle: "Models and configuration"
sourceUrl: "https://antigravity.google/docs/sdk/models/"
altUrls: ["https://antigravity.google/docs/sdk/models.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`LocalAgentConfig()` 无模型参数时默认提供两个目标：`DEFAULT_MODEL` 为 `"gemini-4-hydrogen"`（文本），`DEFAULT_IMAGE_GENERATION_MODEL` 为 `"gemini-3.1-flash-lite-image"`（图像）。最终模型列表按显式 `models`、简写 `model`、按缺失 `ModelType` 补默认的顺序合并，同一类型多个条目时先出现的生效。`GeminiModelOptions` 可控制 `thinking_level`（MINIMAL、LOW、MEDIUM、HIGH、EXTRA_HIGH）、`service_tier`（STANDARD、PRIORITY、FLEX，PRIORITY 超限时可回退到 STANDARD）和 `max_output_tokens`（未设时的回退默认值为 `65,535`，可设范围 `1` 到 `2,147,483,647`）。默认重试为模型 API `8` 次（共 `9` 次尝试，初始等待 `4,000` ms，指数倍率 `2.0`）和模型输出校验 `4` 次；`.lightweight()` 与 `.eval()` 返回修改后的配置副本，会调整内置工具、agent 行为、子 agent、命令执行、策略、重试、压缩阈值和思考级别等。文档还完整列出 `LocalAgentConfig` 各关键字字段的默认值，包括 `api_key`、`vertex`、`workspaces`、`capabilities`、`policies`、`session_continuation_mode`、`compaction_config`、`budget_config` 和 `retry_config` 等。

**保留理由**：给出 SDK 默认模型 ID、模型合并优先级、thinking level/服务层级/输出上限与重试参数的具体数值，以及 `.lightweight()`/`.eval()` 预设对照和 `LocalAgentConfig` 字段参考。

---

模型与配置

配置驱动你的 agent 的模型，调整推理强度（reasoning effort）、服务层级（service tier）、输出 token 上限和重试，并通过 `LocalAgentConfig` 及其流式预设自定义运行时行为。`LocalAgentConfig` 上的所有字段都以关键字参数传入，并在构造时用 Pydantic 校验。

## 默认模型与合并优先级

当你创建不带模型参数的 `LocalAgentConfig()` 时，SDK 会填充 `google.antigravity.models` 中定义的两个默认目标：

| 常量 | 默认模型 ID | `ModelType` | 用途 |
| --- | --- | --- | --- |
| **`DEFAULT_MODEL`** | `"gemini-4-hydrogen"` | `ModelType.TEXT` (`"text"`) | 主 agent 的推理、对话和工具编排。 |
| **`DEFAULT_IMAGE_GENERATION_MODEL`** | `"gemini-3.1-flash-lite-image"` | `ModelType.IMAGE` (`"image"`) | 调用 `BuiltinTools.GENERATE_IMAGE` 时生成图像。 |

你可以直接从 `google.antigravity.models` 检查或导入这两个常量。当 `LocalAgentConfig` 解析其最终目标列表时，它按严格的优先级顺序合并来源：

1.  **显式 `models`**（`list[ModelTarget]`）：最先添加，完全按配置原样。
2.  **简写 `model`**（`str` 或 `ModelTarget`）：追加在 `models` 之后。如果某个 `ModelTarget` 省略了 `endpoint`，它会继承由 `vertex`、`api_key`、`project` 和 `location` 构建的简写端点。
3.  **按缺失的 `ModelType` 补默认值**：只有当此前没有条目覆盖 `ModelType.TEXT` 时才添加 `DEFAULT_MODEL`；只有当此前没有条目覆盖 `ModelType.IMAGE` 时才添加 `DEFAULT_IMAGE_GENERATION_MODEL`。当多个条目声明相同的 `ModelType` 时，第一个匹配的条目生效。

* * *

## 选择与路由模型

### 用 `model` 覆盖文本模型

向 `model` 传入模型 ID 字符串，可替换默认的 `ModelType.TEXT` 模型，同时继承你的顶层认证设置，并为 `ModelType.IMAGE` 保留 `DEFAULT_IMAGE_GENERATION_MODEL`：

```python
from google.antigravity import LocalAgentConfig

config = LocalAgentConfig(
    model="gemini-4-hydrogen",
)
```

当你想要附加 `GeminiModelOptions` 或自定义端点，而不想构建完整的 `models` 列表时，也可以向 `model` 传入单个 `ModelTarget`：

```python
from google.antigravity import (
    GeminiAPIEndpoint,
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ThinkingLevel,
)

config = LocalAgentConfig(
    model=ModelTarget(
        name="gemini-4-hydrogen",
        endpoint=GeminiAPIEndpoint(
            options=GeminiModelOptions(thinking_level=ThinkingLevel.HIGH),
        ),
    ),
)
```

### 用 `ModelTarget` 路由多种模态

使用 `models` 搭配 `ModelTarget(name, types, endpoint)` 和 `ModelType`，为文本推理（`ModelType.TEXT`）和图像生成（`ModelType.IMAGE`）配置不同的模型 ID。`ModelTarget.types` 默认为 `[ModelType.TEXT]`，并且 `models` 中的每个 `ModelTarget` 都必须指定有效的 `endpoint`（`GeminiAPIEndpoint` 或 `VertexEndpoint`）。在本地会话中，运行时根据第一个 `ModelType.TEXT` 目标的端点构建其 API 客户端（在图像生成请求中共享其后端、凭据、`base_url`、请求头和选项，同时使用第一个 `ModelType.IMAGE` 目标的 `name`）：

```python
from google.antigravity import (
    GeminiAPIEndpoint,
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ModelType,
    ThinkingLevel,
)

config = LocalAgentConfig(
    models=[
        ModelTarget(
            name="gemini-4-hydrogen",
            types=[ModelType.TEXT],
            endpoint=GeminiAPIEndpoint(
                options=GeminiModelOptions(thinking_level=ThinkingLevel.HIGH),
            ),
        ),
        ModelTarget(
            name="gemini-3.1-flash-lite-image",
            types=[ModelType.IMAGE],
            endpoint=GeminiAPIEndpoint(),
        ),
    ],
)
```

要为特定子代理（运行在父 agent 的端点上）分配不同的模型 ID，请在 `SubagentConfig` 上设置 `model`。见[子代理（Subagents）](https://antigravity.google/docs/sdk/subagents)。

* * *

## Gemini 模型选项

将 `GeminiModelOptions` 附加到 `GeminiAPIEndpoint(options=...)` 或 `VertexEndpoint(options=...)`，以控制思考深度、推理服务层级和每步输出 token 上限。

| 字段 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| **`thinking_level`** | `ThinkingLevel` 或 `None` | `None`（模型默认） | 回复之前执行的扩展推理量。 |
| **`service_tier`** | `ServiceTier` 或 `None` | `None`（后端默认） | 计算队列优先级和速率限制回退层级。 |
| **`max_output_tokens`** | `int` 或 `None` | `None`（回退默认值 `65,535`） | 每个模型步骤的最大输出 token 数（`0 < n <= 2,147,483,647`）。 |

### 思考级别

`ThinkingLevel` 调整具备思考能力的 Gemini 模型在输出文本或工具调用之前执行多少推理（见 [Gemini 思考级别指南](https://aistudio.google.com/docs/thinking#thinking-levels)）：

| 枚举成员 | 传输值 | 典型用途 |
| --- | --- | --- |
| `ThinkingLevel.MINIMAL` | `"minimal"` | 面向简单查找和路由的最低延迟。 |
| `ThinkingLevel.LOW` | `"low"` | 面向快速交互回合的轻量推理。 |
| `ThinkingLevel.MEDIUM` | `"medium"` | 面向日常编码任务的延迟与深度平衡。 |
| `ThinkingLevel.HIGH` | `"high"` | 深度多步规划、调试和 `.eval()` 基准测试。 |
| `ThinkingLevel.EXTRA_HIGH` | `"xhigh"` | 面向受支持模型上最难任务的最高推理预算。 |

### 服务层级与动态回退

`ServiceTier` 为模型端点选择推理处理队列：

*   **`ServiceTier.STANDARD`**（`"standard"`）：标准按需处理。
*   **`ServiceTier.PRIORITY`**（`"priority"`）：高优先级计算队列，提供低且可预测的延迟（按 Priority 层级费率计费；见 [Gemini 优先推理](https://ai.google.dev/gemini-api/docs/priority-inference)）。
*   **`ServiceTier.FLEX`**（`"flex"`）：面向对延迟不敏感的批处理或后台工作负载的灵活处理层级。

当 `ServiceTier.PRIORITY` 上的流量超过动态速率限制时，后端可以自动在 `ServiceTier.STANDARD`（按标准费率计费）上处理溢出的请求，而不是以 HTTP `429` 或 `503` 失败。在一个回合完成后检查 `response.usage_metadata.service_tier`，可以查看是哪个层级处理了请求（见 [`prioritized_inference.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/prioritized_inference.py)）：

```python
import asyncio
from google.antigravity import (
    Agent,
    GeminiAPIEndpoint,
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ServiceTier,
    ThinkingLevel,
)


async def main() -> None:
    config = LocalAgentConfig(
        model=ModelTarget(
            name="gemini-4-hydrogen",
            endpoint=GeminiAPIEndpoint(
                options=GeminiModelOptions(
                    thinking_level=ThinkingLevel.MEDIUM,
                    service_tier=ServiceTier.PRIORITY,
                    max_output_tokens=100_000,
                ),
            ),
        ),
    )

    async with Agent(config) as agent:
        response = await agent.chat("Audit the error handling in this package.")
        text = await response.text()
        print(text)

        usage = response.usage_metadata
        if usage and usage.service_tier == ServiceTier.STANDARD:
            print("Note: request fell back from PRIORITY to STANDARD tier.")


asyncio.run(main())
```

### 最大输出 token 数

当 `max_output_tokens` 为 `None` 时，本地运行时在已知模型已注册输出上限时使用该上限，否则默认每步 `65,535` 个输出 token（`gemini-4-hydrogen` 也是如此）。将 `max_output_tokens` 设为任意正 32 位有符号整数（`1` 到 `2,147,483,647`），可以降低每步输出上限，或在支持更大输出上限的模型上允许超过 64k token 的解码。

* * *

## 重试与退避配置

当省略 `retry_config` 时，运行时会自动重试临时的模型 API 失败和格式错误的模型输出：

*   **API 重试（`ModelAPIRetryConfig`）**：默认 `8` 次重试（共 `9` 次尝试），初始休眠 `4,000` ms，指数倍率 `2.0`，抖动范围 `0.4`（上限 4 分钟），用于 HTTP `429` 速率限制、`5xx` 响应和连接断开等临时错误。支持 `max_retries`（`0` 到 `4,294,967,295`；传 `0` 以快速失败）、`initial_sleep_duration_ms`（用 `> 0` 覆盖 `4,000` ms 默认值）、`exponential_multiplier`（用 `> 0.0` 覆盖 `2.0` 默认值，例如用 `1.0` 实现恒定退避）和 `jitter_range`（`>= 0.0`）。
*   **模型输出重试（`ModelOutputRetryConfig`）**：当模型发出格式错误的工具调用或违反已配置的 `response_schema` 时，默认重试 `4` 次。支持 `max_retries`（`0` 到 `4,294,967,295`）。
*   **基准测试预设（`RetryConfig.benchmark()`）**：配置 `ModelAPIRetryConfig(max_retries=4_294_967_295, initial_sleep_duration_ms=1000)`（最大 `uint32`，`2^32 - 1`），使临时的 `429` 和 `503` 限流不会中止长时间的评估或负载测试运行，同时让 `model_output_retry` 保持标准运行时默认值。

```python
from google.antigravity import (
    LocalAgentConfig,
    ModelAPIRetryConfig,
    ModelOutputRetryConfig,
    RetryConfig,
)

# Custom retry policy for production services
service_config = LocalAgentConfig(
    retry_config=RetryConfig(
        api_retry=ModelAPIRetryConfig(
            max_retries=5,
            initial_sleep_duration_ms=1000,
            exponential_multiplier=2.0,
            jitter_range=0.1,
        ),
        model_output_retry=ModelOutputRetryConfig(max_retries=2),
    ),
)

# High-resilience preset for evaluation suites
benchmark_config = LocalAgentConfig(
    retry_config=RetryConfig.benchmark(),
)
```

* * *

## 流式配置预设

每个 `AgentConfig` 子类都提供 `.lightweight()` 和 `.eval()`。这两个方法都返回配置的一个修改副本，并保留你在原始实例上显式传入的任何字段。

| 设置 | `.lightweight()` | `.eval(thinking_level=ThinkingLevel.HIGH)` |
| --- | --- | --- |
| **内置工具** | `enabled_tools=BuiltinTools.minimal()`（`run_command`、`view_file`、`create_file`、`edit_file`） | `disabled_tools=[BuiltinTools.GENERATE_IMAGE]`（如果你设置了 `enabled_tools` 则跳过） |
| **Agent 行为** | `AgentBehavior.MINIMAL`（精简的提示词脚手架） | 不变（默认 `AgentBehavior.AUTONOMOUS`） |
| **子代理** | `enable_subagents=False` | `enable_subagents=False` |
| **命令执行** | 不变 | `run_command_config=RunCommandConfig(enable_daemons=True)`（与你的 `run_command_config` 合并） |
| **策略** | 不变（默认 `policy.confirm_run_command()`） | `policies=[policy.allow_all()]` |
| **重试** | 不变 | `retry_config=RetryConfig.benchmark()` |
| **压缩** | `CompactionConfig(token_threshold=65536)`（`LiteRTAgentConfig` 上为 `40960`） | 不变 |
| **思考级别** | 不变 | `ModelType.TEXT` 的 Gemini 和 Vertex 目标上的 `ThinkingLevel.HIGH` |

```python
from google.antigravity import (
    CompactionConfig,
    LocalAgentConfig,
    LocalOpenAIAgentConfig,
    ThinkingLevel,
)

# Small-context preset with a custom compaction override preserved
local_config = LocalOpenAIAgentConfig(
    model="gemma4:26b",
    base_url="http://localhost:11434/v1",
    compaction_config=CompactionConfig(token_threshold=32768),
).lightweight()

# Standardized evaluation preset (autonomous tools, benchmark retries, HIGH thinking)
eval_config = LocalAgentConfig(
    workspaces=["/tmp/eval-task"],
).eval()

# Override the eval thinking level, or pass None to keep existing ModelTarget options
medium_eval_config = LocalAgentConfig().eval(
    thinking_level=ThinkingLevel.MEDIUM
)
```

预设提示

*   `LiteRTAgentConfig` 在初始化时会自动应用 `.lightweight()`（`token_threshold=40960`），因此你不需要在它上面链式调用 `.lightweight()`。
*   对 `.lightweight()` 而言，如果你显式设置了 `disabled_tools` 而没有设置 `enabled_tools`，这些工具会从 `BuiltinTools.minimal()` 中移除。
*   如果 `thinking_level` 不为 `None` 且配置没有 Gemini 或 Vertex 的 `ModelType.TEXT` 目标（例如 `LiteRTAgentConfig` 或 `LocalOpenAIAgentConfig`），或者某个文本 `ModelTarget` 已经设置了 `thinking_level`，`.eval()` 会抛出 `ValueError`。这两种情况下都请传入 `.eval(thinking_level=None)`。
*   因为 `.eval()` 会设置 `policies=[policy.allow_all()]`，所以请在隔离的容器、沙盒或临时评估工作区中运行它。见[可观测性、评估与错误](https://antigravity.google/docs/sdk/observability)和[策略与沙盒](https://antigravity.google/docs/sdk/policies)。

* * *

## `LocalAgentConfig` 字段参考

`LocalAgentConfig` 上的所有参数都是仅限关键字参数：

| 字段 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| **`model`** | `str`、`ModelTarget` 或 `None` | `None` | 简写模型覆盖。在 `models` 之后、`DEFAULT_MODEL`（`"gemini-4-hydrogen"`）之前合并。 |
| **`models`** | `list[ModelTarget]` 或 `None` | 默认文本 + 图像目标 | 显式 `ModelTarget` 列表，在 `ModelType.TEXT` 和 `ModelType.IMAGE` 上具有最高合并优先级。 |
| **`api_key`** | `str` 或 `None` | `None` | 用于 Gemini Developer API（回退到 `GEMINI_API_KEY`）或 Gemini Enterprise Express Mode（`vertex=True`）的 API 密钥。见[认证](https://antigravity.google/docs/sdk/authentication)。 |
| **`vertex`** | `bool` 或 `None` | `None` | 为 `True` 时将简写模型路由到 `VertexEndpoint`。如果 `GOOGLE_GENAI_USE_VERTEXAI` 或 `GOOGLE_GENAI_USE_ENTERPRISE` 为 `"true"` 或 `"1"`，会自动设为 `True`。见[认证](https://antigravity.google/docs/sdk/authentication)。 |
| **`project`** | `str` 或 `None` | `None` | 用于 Gemini Enterprise Standard Mode 的 Google Cloud 项目 ID（回退到 `GOOGLE_CLOUD_PROJECT`；与 `api_key` 互斥）。见[认证](https://antigravity.google/docs/sdk/authentication)。 |
| **`location`** | `str` 或 `None` | `None` | 用于 Gemini Enterprise Standard Mode 的 Google Cloud 区域（回退到 `GOOGLE_CLOUD_LOCATION`；与 `api_key` 互斥）。见[认证](https://antigravity.google/docs/sdk/authentication)。 |
| **`system_instructions`** | `str`、`SystemInstructions` 或 `None` | `None` | 纯字符串（包装为 `TemplatedSystemInstructions`）、`TemplatedSystemInstructions`，或完全替换用的 `CustomSystemInstructions`。见[角色与指令](https://antigravity.google/docs/sdk/personas)。 |
| **`workspaces`** | `list[str]` 或 `None` | `[os.getcwd()]` | agent 可访问的工作区目录。展开 `~` 并将相对路径解析为绝对路径；文件工具默认被限制在这些目录内。 |
| **`env`** | `dict[str, str]` 或 `None` | `None` | 环境变量覆盖，合并到 `os.environ` 上，供 `localharness` 子进程和 `run_command` 执行使用（也会查询 `ANTIGRAVITY_HARNESS_PATH` 和 `GOOGLE_GEMINI_BASE_URL`）。 |
| **`app_data_dir`** | `str` 或 `None` | `None`（`~/.gemini/antigravity`） | 运行时数据、`brain/` 产物、暂存文件和生成媒体的根目录。必须是绝对路径；未展开的 `~` 或相对路径会抛出 `ValueError`（请使用 `os.path.expanduser()` 或 `pathlib.Path.resolve()`）。见[会话与上下文](https://antigravity.google/docs/sdk/sessions)。 |
| **`capabilities`** | `CapabilitiesConfig` 或 `None` | `CapabilitiesConfig()` | 控制可见的内置工具（`enabled_tools` 或 `disabled_tools`）、`agent_behavior`、`enable_subagents`、`max_subagent_depth`、`allowed_subagents`、`run_command_config`、`tool_output_truncation_config` 和 `mcp_max_output_bytes`。见[工具与技能](https://antigravity.google/docs/sdk/tools)。 |
| **`policies`** | `Sequence[Policy]`、嵌套 `Sequence` 或 `None` | `policy.confirm_run_command()` | 声明式工具执行策略（嵌套列表会自动展平）。默认允许标准工具并拒绝 `run_command`。当写工具或 MCP 服务器处于活动状态却没有 `PreToolCallDecideHook` 时传入 `policies=[]`，会在启动时抛出 `ValueError`。见[策略与沙盒](https://antigravity.google/docs/sdk/policies)。 |
| **`hooks`** | `list[Hook]` 或 `None` | `[]` | 生命周期钩子（`InspectHook`、`DecideHook`、`TransformHook`），用于会话、回合、工具、错误、交互、压缩和停止拦截。见[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)。 |
| **`triggers`** | `list[Trigger]` 或 `None` | `[]` | 后台异步触发器（例如 `triggers.every()` 和 `triggers.on_file_change()`），在会话期间发送主动提示。见[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)。 |
| **`tools`** | `list[Callable[..., Any]]` 或 `None` | `[]` | 作为工具暴露的自定义同步或异步 Python 函数、可调用对象或 `ToolWithSchema` 包装器（可选自动注入 `ToolContext`）。见[工具与技能](https://antigravity.google/docs/sdk/tools)。 |
| **`mcp_servers`** | `list[McpServerConfig]` 或 `None` | `[]` | 外部 `McpStdioServer` 和 `McpStreamableHttpServer` 定义。见 [MCP](https://antigravity.google/docs/sdk/mcp)。 |
| **`subagents`** | `list[SubagentConfig]` 或 `None` | `[]` | 静态子代理定义，包含专用指令、能力、工具、模型覆盖和技能配置。见[子代理](https://antigravity.google/docs/sdk/subagents)。 |
| **`skills_paths`** | `list[str]` 或 `None` | `[]` | 包含 `SKILL.md` 目录的文件系统路径。与 `inline_skills` 互斥（两者同时使用会抛出 `ValueError`）。见[工具与技能](https://antigravity.google/docs/sdk/tools)。 |
| **`inline_skills`** | `list[InlineSkill]` 或 `None` | `[]` | 不使用文件系统目录传入的内存中 `InlineSkill` 定义。与 `skills_paths` 互斥。见[工具与技能](https://antigravity.google/docs/sdk/tools)。 |
| **`response_schema`** | `dict[str, Any]`、`type[BaseModel]`、`str` 或 `None` | `None` | 约束 agent 最终输出的 Pydantic `BaseModel` 子类、JSON Schema 字典或 JSON 字符串（用 `await response.structured_output()` 读取）。见[结构化输出](https://antigravity.google/docs/sdk/structured-output)。 |
| **`save_dir`** | `str` 或 `None` | `None`（临时目录） | 用于跨运行持久化对话轨迹的目录。当为 `None` 时，SDK 会创建临时目录 `antigravity_*`。见[会话与上下文](https://antigravity.google/docs/sdk/sessions)。 |
| **`conversation_id`** | `str` 或 `None` | `None` | 用于创建或恢复已保存对话的会话标识符。设置时至少为 `32` 个字符并匹配 `^[a-zA-Z0-9-]+$`。当 `session_continuation_mode` 为 `RESUME` 时必需。见[会话与上下文](https://antigravity.google/docs/sdk/sessions)。 |
| **`session_continuation_mode`** | `SessionContinuationMode` 或 `None` | `None` | 会话恢复策略（来自 `google.antigravity.types` 的 `RESUME`、`CREATE_OR_RESUME` 或 `CREATE_ONLY`）。见[会话与上下文](https://antigravity.google/docs/sdk/sessions)。 |
| **`compaction_config`** | `CompactionConfig` 或 `None` | `None`（后端默认） | 设置 `CompactionConfig(token_threshold=...)` 以自动压缩历史（替代已弃用的 `CapabilitiesConfig.compaction_threshold`）。见[会话与上下文](https://antigravity.google/docs/sdk/sessions)。 |
| **`budget_config`** | `BudgetConfig` 或 `None` | `None` | 对模型调用、工具调用以及输入、输出或总 token 数施加上限（`BudgetScope.LIFETIME` 或 `FORWARD_LOOKING`）。见[会话与上下文](https://antigravity.google/docs/sdk/sessions)。 |
| **`retry_config`** | `RetryConfig` 或 `None` | `None`（8 次 API / 4 次输出重试） | 覆盖 API 退避重试（`ModelAPIRetryConfig`）和输出校验重试（`ModelOutputRetryConfig`）。 |
| **`debug_config`** | `DebugConfig`、`bool`、`dict` 或 `None` | `None` | 配置客户端 SDK 日志（`google.antigravity` 日志记录器级别，`debug_config=True` 时默认 `logging.DEBUG`；附加标准 Python 日志处理器（如 `logging.basicConfig()`）以输出内容，而 `enable_server_side_tracing` 在本地配置上不使用）。传入 `debug_config=True` 或来自 `google.antigravity.connections.connection` 的 `DebugConfig`。见[可观测性、评估与错误](https://antigravity.google/docs/sdk/observability)。 |

`LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig` 从 `BaseLocalAgentConfig` 继承相同的核心运行时字段，并用本地后端参数替换 Gemini/Vertex 模型和认证简写。见[本地模型](https://antigravity.google/docs/sdk/local-models)和 [API 参考](https://antigravity.google/docs/sdk/reference)。
