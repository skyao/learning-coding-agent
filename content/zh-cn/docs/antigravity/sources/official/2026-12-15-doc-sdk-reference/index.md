---
title: "SDK API 参考"
linkTitle: "API 参考"
date: 2026-12-15
originalTitle: "API reference"
sourceUrl: "https://antigravity.google/docs/sdk/reference/"
altUrls: ["https://antigravity.google/docs/sdk/reference.md"]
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

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`google-antigravity` Python SDK（`v0.1.24`，Python 3.10+，Apache-2.0）的公开类、函数、枚举、异常和环境变量逐模块参考。列出顶层 39 个导出符号，其中 `google.antigravity.types` 包含 73 个边界类型，`BuiltinTools.default()` 默认启用 11 个工具，并提供 `Agent`、各配置类、`ChatResponse`/`Conversation`、策略、钩子、触发器、`beta` 工作流等定义。默认文本模型为 `gemini-4-hydrogen`、默认图像生成模型为 `gemini-3.1-flash-lite-image`，运行时默认使用 8 次 API 重试和 4 次输出重试。

**保留理由**：提供 SDK 全部公开模块、导出符号、类型字段、默认值和环境变量的集中索引，是核对其他 SDK 资料中类名、方法签名与默认配置的官方依据。

---

API 参考

`google-antigravity` Python SDK（`v0.1.24`，Python 3.10+，Apache-2.0）中公开类、函数、枚举、异常和环境变量的逐模块参考。

## 包概览与顶层导出

从 [PyPI](https://pypi.org/project/google-antigravity/) 安装（平台 wheel 覆盖 macOS `arm64`/`x86_64`、Linux `manylinux_2_17` 与 `musllinux_1_1` 的 `aarch64`/`x86_64`，以及 Windows `amd64`/`arm64`）：

```bash
pip install google-antigravity
pip install "google-antigravity[otel]"  # Optional OpenTelemetry tracing hooks
```

### 公开模块

| 模块 | 内容 | 指南 |
| --- | --- | --- |
| `google.antigravity` | `Agent`、agent 配置、模型类型、系统指令、媒体辅助函数、`CapabilitiesConfig`、`BuiltinTools`、`CompactionConfig`、`InlineSkill`、`ToolContext`、`UsageMetadata`、`SandboxStatus`、`ToolExecutionError`、`beta`。 | [概览](https://antigravity.google/docs/sdk/overview)、[快速开始](https://antigravity.google/docs/sdk/quickstart) |
| `google.antigravity.models` | `DEFAULT_MODEL`、`DEFAULT_IMAGE_GENERATION_MODEL`、端点、选项、`ThinkingLevel`、`ServiceTier`、`ModelTarget`、`ModelType`。 | [认证](https://antigravity.google/docs/sdk/authentication)、[模型与配置](https://antigravity.google/docs/sdk/models) |
| `google.antigravity.types` | 完整的 Pydantic V2 边界类型库（全部 73 个配置、响应、步骤、工具、MCP、子智能体、预算、交互、停止、多模态和错误类型）。 | [结构化输出](https://antigravity.google/docs/sdk/structured-output)、[会话与上下文](https://antigravity.google/docs/sdk/sessions) |
| `google.antigravity.policy` | 策略构建器、预设、`Policy`、`AutoPolicy` 与 `Decision`（以及 `google.antigravity.hooks.policy` 中的 `enforce`、`flatten_policies`、`Predicate`、`AskUserHandler`）。 | [策略与沙箱](https://antigravity.google/docs/sdk/policies) |
| `google.antigravity.hooks` | 生命周期钩子基类、10 个钩子类与装饰器、`HookContext`、`policy`（以及 `google.antigravity.hooks.hook_runner` 中的 `HookRunner`）。 | [生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle) |
| `google.antigravity.triggers` | `trigger`、`Trigger`、`TriggerContext`、`every`、`on_file_change`、`FileChange`、`FileChangeKind`（以及 `google.antigravity.triggers.trigger_runner` 中的 `TriggerRunner`）。 | [生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle) |
| `google.antigravity.tools` | `ToolContext`（`tools.tool_context`）、`ToolRunner` 与 `ToolWithSchema`（`tools.tool_runner`）。 | [工具与技能](https://antigravity.google/docs/sdk/tools) |
| `google.antigravity.conversation.conversation` | `Conversation` 有状态的 Layer 2 会话 API。 | [会话与上下文](https://antigravity.google/docs/sdk/sessions) |
| `google.antigravity.connections.connection` | `AgentConfig`、`Connection`、`ConnectionStrategy`、`DebugConfig`、`resolve_active_tools`。 | [模型与配置](https://antigravity.google/docs/sdk/models) |
| `google.antigravity.connections.local` | `LocalAgentConfig`、`LiteRTAgentConfig`、`LiteRTBackend`、`LocalOpenAIAgentConfig`、`LocalConnection`、`LocalConnectionStrategy`、`LocalConnectionStep`、`callable_to_tool_proto`，以及结构化的内置工具结果模型（`ToolOutput`）。 | [本地模型](https://antigravity.google/docs/sdk/local-models)、[工具与技能](https://antigravity.google/docs/sdk/tools) |
| `google.antigravity.beta` | `beta` 装饰器、`BetaNamespace`、`is_beta`、`workflows`、`WorkflowResult`、`WorkflowProgress`。 | [工作流](https://antigravity.google/docs/sdk/workflows) |
| `google.antigravity.utils` | `utils.interactive`（终端 REPL 与审批钩子）、`utils.otel`（OpenTelemetry 钩子）、`utils.state`（`StateStore`）。 | [策略与沙箱](https://antigravity.google/docs/sdk/policies)、[可观测性、评估与错误](https://antigravity.google/docs/sdk/observability) |

### 顶层 `google.antigravity.__all__`

根包通过 `from google.antigravity import ...` 直接导出 39 个符号：

*   **入口与配置**：`Agent`、`AgentConfig`、`LocalAgentConfig`、`LiteRTAgentConfig`、`LiteRTBackend`、`LocalOpenAIAgentConfig`
*   **模型、端点与重试**：`ModelTarget`、`ModelType`、`ModelEndpoint`、`GeminiAPIEndpoint`、`VertexEndpoint`、`GeminiModelOptions`、`ThinkingLevel`、`ServiceTier`、`RetryConfig`、`ModelAPIRetryConfig`、`ModelOutputRetryConfig`
*   **能力、技能与上下文**：`CapabilitiesConfig`、`BuiltinTools`、`AgentBehavior`、`CompactionConfig`、`ToolOutputTruncationConfig`、`InlineSkill`、`ToolContext`
*   **系统指令**：`SystemInstructions`、`TemplatedSystemInstructions`、`SystemInstructionSection`、`CustomSystemInstructions`
*   **多模态内容**：`Content`、`Image`、`Document`、`Audio`、`Video`、`from_file`、`from_bytes`
*   **遥测、状态、错误与 beta**：`UsageMetadata`、`SandboxStatus`、`ToolExecutionError`、`beta`

子模块（`types`、`policy`、`hooks`、`triggers`、`beta`、`models`）也可以通过 `from google.antigravity import types, policy, hooks, triggers, beta, models` 导入。

## `Agent`

`google.antigravity.Agent(config: AgentConfig)` 是 Layer 1 异步上下文管理器入口。它深拷贝声明式配置（对 `tools`、`hooks`、`triggers` 和 `policies` 保留对象标识），校验安全策略，启动连接策略与触发器，并接好 `ToolContext`。

| 成员 | 签名或类型 | 描述 |
| --- | --- | --- |
| `__aenter__` / `__aexit__` | `async with Agent(config) as agent:` | 启动并干净地拆除会话、子进程、WebSocket 传输和后台触发器。如果在没有策略或 `PreToolCallDecideHook` 的情况下启用了写工具或 MCP 服务器，则抛出 `ValueError`。 |
| `chat` | `async chat(prompt: Content) -> ChatResponse` | 发送非空文本或多模态提示词，并立即返回惰性流式 `ChatResponse`。对 `None`、空字符串/空白字符串或空序列抛出 `ValueError`。 |
| `beta.run_workflow` | `async beta.run_workflow(workflow=None, script_path=None, description="", args=None) -> WorkflowResult` | _（Beta）_ 执行 `@beta.workflows.define` 函数（`workflow`）或 `.py` 文件（`script_path`），可选传入可 JSON 序列化的 `args: Mapping[str, Any]`。需要 `enable_subagents=True` 且 `BuiltinTools.RUN_WORKFLOW` 启用。 |
| `is_started` | `bool` | 当 agent 会话拥有活跃的 `Conversation` 时为 `True`。 |
| `conversation` | `Conversation` | 活跃的 Layer 2 `Conversation`。在进入 `async with Agent(config)` 之前抛出 `RuntimeError`。 |
| `conversation_id` | `str \| None` | 运行时分配的会话 ID（收到某个回合的第一个实时步骤后填充），或在回合运行前为 `None`。 |
| `sandbox_status` | `SandboxStatus \| None` | 启动时报告的 OS 命令沙箱状态，或在启动前/未报告时为 `None`。 |

## Agent 配置类

### 通用字段（`AgentConfig` 与本地配置）

`LocalAgentConfig`、`LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig` 接受仅关键字参数，并共享以下基础选项（参见[模型与配置](https://antigravity.google/docs/sdk/models)）：

| 参数 | 类型 | 本地配置默认值 | 描述 |
| --- | --- | --- | --- |
| `system_instructions` | `str \| SystemInstructions \| None` | `None` | 纯 `str`（作为模板化段落追加）、`TemplatedSystemInstructions`，或 `CustomSystemInstructions`（完全替换）。 |
| `capabilities` | `CapabilitiesConfig` | `CapabilitiesConfig()` | 内置工具选择、`agent_behavior`、子智能体深度/允许列表、`run_command_config`、输出截断和 MCP 字节上限。（基础抽象类 `AgentConfig` 默认为 `BuiltinTools.read_only()`。） |
| `tools` | `list[Callable[..., Any] \| str]` | `[]` | 自定义 Python 可调用对象（同步、异步、`functools.partial`、可调用类/dataclass，或 `ToolWithSchema`）。根 agent 与子智能体之间名称相同但可调用对象不同的情况会抛出 `ValueError`。 |
| `policies` | `Sequence[Policy \| Sequence[Policy]]` | `policy.confirm_run_command()` | 声明式工具策略。嵌套列表会自动展平。 |
| `hooks` | `list[Hook]` | `[]` | 由类型路由的装饰函数或 `Hook` 子类实例。 |
| `triggers` | `list[Trigger]` | `[]` | 为会话启动的长生命周期后台异步触发器可调用对象。 |
| `mcp_servers` | `list[McpServerConfig]` | `[]` | `McpStdioServer` 与 `McpStreamableHttpServer` 配置。 |
| `subagents` | `list[SubagentConfig]` | `[]` | 可供 `invoke_subagent` 和 `workflows.agent(type_name=...)` 使用的静态子智能体定义。 |
| `workspaces` | `list[str]` | `[os.getcwd()]` | 工作区目录。展开 `~`，规范化 `file://` URI，并相对 `os.getcwd()` 解析相对路径。 |
| `env` | `dict[str, str] \| None` | `None` | 本地运行时子进程与 `run_command` 执行的环境变量覆盖。 |
| `conversation_id` | `str \| None` | `None` | 要创建或恢复的会话 ID。必须 `>= 32` 个字符并匹配 `^[a-zA-Z0-9-]+$`。 |
| `session_continuation_mode` | `SessionContinuationMode \| None` | `None` | `RESUME`（需要 `conversation_id`）、`CREATE_OR_RESUME` 或 `CREATE_ONLY`。 |
| `save_dir` | `str \| None` | `None` | 持久化会话轨迹的目录（当为 `None` 时自动创建临时 `antigravity_*` 目录）。 |
| `app_data_dir` | `str \| None` | `None` | 覆盖默认 `~/.gemini/antigravity` 存储（用于产物、草稿文件和媒体）的绝对路径。拒绝相对路径和未展开 `~` 的路径。 |
| `response_schema` | `dict[str, Any] \| type[BaseModel] \| str \| None` | `None` | 通过 `finish` 强制结构化输出的 Pydantic `BaseModel` 子类、JSON Schema `dict` 或 JSON `str`。 |
| `skills_paths` | `list[str]` | `[]` | 包含 `SKILL.md` 文件或技能子文件夹的目录。在本地配置上与 `inline_skills` 互斥。 |
| `inline_skills` | `list[InlineSkill]` | `[]` | 内存中的技能定义。在本地配置上与 `skills_paths` 互斥。 |
| `retry_config` | `RetryConfig \| None` | `None` | API 指数退避与模型输出重试设置。 |
| `budget_config` | `BudgetConfig \| None` | `None` | 调用与 token 预算上限（`LIFETIME` 或 `FORWARD_LOOKING`）。 |
| `compaction_config` | `CompactionConfig \| None` | `None` | 上下文压缩（compaction）token 上限（`token_threshold`）。 |
| `debug_config` | `DebugConfig \| bool \| dict \| None` | `None` | 启用 `"google.antigravity"` 日志级别与后端追踪（`True` 会构造 `DebugConfig()`）。 |

### `LocalAgentConfig` 参数

Cloud Gemini API 与 Gemini Enterprise（原 Vertex AI）配置（`google.antigravity.LocalAgentConfig`）。额外增加以下关键字参数：

| 参数 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `model` | `str \| ModelTarget \| None` | `None` | 简写文本模型名称或 `ModelTarget`。回退到 `DEFAULT_MODEL`（`"gemini-4-hydrogen"`）。 |
| `models` | `list[ModelTarget] \| None` | `None` | 显式模型目标列表。合并优先级：`models` > `model` > 默认值（`TEXT` 用 `DEFAULT_MODEL`，`IMAGE` 用 `DEFAULT_IMAGE_GENERATION_MODEL`）。 |
| `api_key` | `str \| None` | `None` | Gemini Developer API（默认）或 Gemini Enterprise Express Mode（当 `vertex=True` 时）的 API 密钥。 |
| `vertex` | `bool \| None` | `None` | 路由到 Gemini Enterprise（`VertexEndpoint`）。当 `GOOGLE_GENAI_USE_VERTEXAI` 或 `GOOGLE_GENAI_USE_ENTERPRISE` 为 `"true"` 或 `"1"` 时自动设为 `True`。 |
| `project` | `str \| None` | `None` | Gemini Enterprise Standard Mode（ADC）的 Google Cloud 项目 ID。回退到 `GOOGLE_CLOUD_PROJECT`。 |
| `location` | `str \| None` | `None` | Gemini Enterprise Standard Mode 的 Google Cloud 区域（例如 `"us-central1"`）。回退到 `GOOGLE_CLOUD_LOCATION`。 |

### `LiteRTAgentConfig` 与 `LiteRTBackend`

托管式端侧推理配置（`google.antigravity.LiteRTAgentConfig`；图像视觉需要 `litert-lm` `>= 0.19.1`；参见[本地模型](https://antigravity.google/docs/sdk/local-models)）。会自动应用 `.lightweight()` 预设，并派生 `CompactionConfig(token_threshold=40960)`。

| 参数 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `model_path` | `str` | _（必填）_ | `.litertlm` 检查点的绝对路径（对 `~` 使用 `os.path.expanduser()`）。 |
| `backend` | `LiteRTBackend \| str` | `LiteRTBackend.GPU` | 硬件后端：`LiteRTBackend.CPU`（`"cpu"`）、`LiteRTBackend.GPU`（`"gpu"`）或 `LiteRTBackend.NPU`（`"npu"`）。 |
| `enable_speculative_decoding` | `bool` | `False` | 启用多 token 预测推测解码。 |
| `cache_dir` | `str \| None` | `None` | 引擎编译缓存的可写目录。 |
| `audio_backend` | `LiteRTBackend \| str \| None` | `None` | 音频处理的硬件后端覆盖。 |
| `vision_backend` | `LiteRTBackend \| str \| None` | `None` | 图像/视觉处理的硬件后端覆盖（为 `None` 时从 `litert_lm.ModelInfo` 自动检测）。 |
| `port` | `int` | `0` | 本地回环服务器端口（`0` 选择临时端口）。 |
| `download_if_missing` | `bool` | `False` | 用于自动下载权重的保留标志（在 `v0.1.24` 中当前未强制执行；`model_path` 必须在磁盘上存在，否则启动时抛出 `AntigravityValidationError`）。 |

### `LocalOpenAIAgentConfig` 参数

用于 Ollama、LM Studio 或 vLLM 等外部 OpenAI 兼容服务器的配置（`google.antigravity.LocalOpenAIAgentConfig`；对于小上下文模型请显式调用 `.lightweight()`）：

| 参数 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `model` | `str \| ModelTarget \| None` | `None` | 外部端点提供的模型标识符（例如 `"gemma-4-26B-A4B-it"`）。 |
| `base_url` | `str \| None` | `None` | 非空基础 URL（例如 `"http://localhost:11434/v1"`）。如果为空且未在 `model.endpoint.base_url` 上设置，启动时抛出 `AntigravityValidationError`。 |

### `AgentConfig` 预设方法与 `DebugConfig`

| 符号 | 签名 / 字段 | 描述 |
| --- | --- | --- |
| `config.lightweight()` | `lightweight() -> Self` | 返回一个副本，其中 `enabled_tools=BuiltinTools.minimal()`、`agent_behavior=AgentBehavior.MINIMAL`、`enable_subagents=False`、`compaction_config=CompactionConfig(token_threshold=65536)`（`LiteRTAgentConfig` 上为 `40960`），并保留调用方覆盖项。 |
| `config.eval(...)` | `eval(thinking_level: ThinkingLevel \| None = ThinkingLevel.HIGH) -> Self` | 返回基准测试预设副本，其中 `disabled_tools=[BuiltinTools.GENERATE_IMAGE]`、`enable_subagents=False`、`RunCommandConfig(enable_daemons=True)`、`policies=[policy.allow_all()]`、`retry_config=RetryConfig.benchmark()`，并对文本 Gemini/Vertex 模型设置 `thinking_level`，同时保留调用方显式字段（包括 `LiteRTAgentConfig` 自动应用的轻量默认值）。在本地或预配置目标上请传 `thinking_level=None`。 |
| `config.create_strategy(...)` | `create_strategy(*, tool_runner, hook_runner) -> ConnectionStrategy` | 为该配置实例化 Layer 3 `ConnectionStrategy`。 |
| `DebugConfig` | `enable_server_side_tracing: bool = True`，`logging_level: int \| str \| None = logging.DEBUG`，`apply_logging() -> None` | 从 `google.antigravity.connections.connection` 导入。设置 `google.antigravity` Python 日志器级别（需附加标准 logging handler 才能显示输出；`enable_server_side_tracing` 对本地 agent 配置没有效果）。 |

## 模型、端点与重试

定义在 `google.antigravity.models` 中，并从 `google.antigravity` 与 `google.antigravity.types` 重新导出（常量 `DEFAULT_MODEL` 和 `DEFAULT_IMAGE_GENERATION_MODEL` 位于 `google.antigravity.models`）。参见[认证](https://antigravity.google/docs/sdk/authentication)与[模型与配置](https://antigravity.google/docs/sdk/models)。

| 符号 | 定义 / 字段 | 描述 |
| --- | --- | --- |
| `DEFAULT_MODEL` | `"gemini-4-hydrogen"` | `LocalAgentConfig` 上的默认文本生成模型。 |
| `DEFAULT_IMAGE_GENERATION_MODEL` | `"gemini-3.1-flash-lite-image"` | `LocalAgentConfig` 上的默认图像生成模型。 |
| `ModelTarget` | `name: str \| None = None`，`types: list[ModelType] = [ModelType.TEXT]`，`endpoint: ModelEndpoint \| None = None` | 将模型名称与模态关联到认证端点。 |
| `ModelType` | `TEXT = "text"`，`IMAGE = "image"` | 模型用途判别枚举。 |
| `ModelEndpoint` | `base_url: str \| None = None`，`http_headers: dict[str, str] \| None = None`，`validate_endpoint() -> None` | 模型端点的抽象基类。 |
| `GeminiAPIEndpoint` | `api_key: str \| None = None`，`options: GeminiModelOptions \| None = None`，`base_url=None`，`http_headers=None` | Gemini Developer API 端点（除非设置了 `base_url`，否则需要 `api_key` 或 `GEMINI_API_KEY`）。 |
| `VertexEndpoint` | `project: str \| None = None`，`location: str \| None = None`，`api_key: str \| None = None`，`options: GeminiModelOptions \| None = None`，`base_url=None`，`http_headers=None` | Gemini Enterprise（Vertex AI）端点。支持 Express Mode（`api_key`）、Standard Mode（`project` + `location` 配合 ADC），或自定义 `base_url` 代理（当 `base_url` 未设置时 `api_key` 与 `project`/`location` 互斥）。 |
| `GeminiModelOptions` | `thinking_level: ThinkingLevel \| None = None`，`service_tier: ServiceTier \| None = None`，`max_output_tokens: int \| None = None` | Gemini 生成选项（`max_output_tokens` 在 `(0, 2^31 - 1]` 内；使用模型注册的输出上限，或回退到 `65535`）。 |
| `ThinkingLevel` | `MINIMAL = "minimal"`，`LOW = "low"`，`MEDIUM = "medium"`，`HIGH = "high"`，`EXTRA_HIGH = "xhigh"` | 支持思考的 Gemini 模型的推理深度枚举。 |
| `ServiceTier` | `STANDARD = "standard"`，`PRIORITY = "priority"`，`FLEX = "flex"` | 推理计算层级枚举。 |
| `RetryConfig` | `api_retry: ModelAPIRetryConfig \| None = None`，`model_output_retry: ModelOutputRetryConfig \| None = None`，`RetryConfig.benchmark() -> RetryConfig` | 组合重试配置。`benchmark()` 设置 `max_retries=4294967295` 和 `initial_sleep_duration_ms=1000`。运行时默认值：8 次 API 重试（`4000` ms 初始休眠、`2.0` 乘数、`0.4` 抖动）和 4 次输出重试。 |
| `ModelAPIRetryConfig` | `max_retries: int \| None = None`，`initial_sleep_duration_ms: int \| None = None`，`exponential_multiplier: float \| None = None`，`jitter_range: float \| None = None` | 针对瞬态 API 错误的指数退避设置（非负）。 |
| `ModelOutputRetryConfig` | `max_retries: int \| None = None` | 对格式错误的工具调用或 `response_schema` 校验失败的重试上限（`>= 0`）。 |

## 响应、流式输出与会话

参见[流式与多模态](https://antigravity.google/docs/sdk/streaming)、[结构化输出](https://antigravity.google/docs/sdk/structured-output)和[会话与上下文](https://antigravity.google/docs/sdk/sessions)。

### `ChatResponse` 与流式块（`google.antigravity.types`）

`ChatResponse` 上的每个流式迭代器都返回共享缓冲区上的独立游标（可顺序消费，也可用 `asyncio.gather` 并发消费）：

| 成员 | 签名或类型 | 描述 |
| --- | --- | --- |
| `__aiter__` | `async for token in response: ...`（`AsyncIterator[str]`） | 流式输出对话 `Text.text` 增量。 |
| `thoughts` | `AsyncIterator[str]` | 流式输出模型内部推理 `Thought.text` 增量。 |
| `tool_calls` | `AsyncIterator[ToolCall]` | 实时流式输出去重后的 `ToolCall` 分发。 |
| `chunks` | `AsyncIterator[StreamChunk \| ToolCall \| ToolResult]` | 未过滤的条目流（`Agent.chat()` 和 `Conversation.chat()` 发出 `Text`、`Thought` 和 `ToolCall` 条目；使用 `@hooks.post_tool_call` 检查 `ToolResult`）。 |
| `text()` | `async text() -> str` | 排空流并返回拼接后的响应文本。 |
| `resolve()` | `async resolve() -> list[StreamChunk \| ToolCall \| ToolResult]` | 排空流并返回所有缓冲条目。 |
| `structured_output()` | `async structured_output() -> Any \| None` | 排空流（重新抛出任何流错误），并返回解析后的根回合 `response_schema` 载荷，或 `None`。 |
| `cancel()` | `async cancel() -> None` | 在后端中止当前回合（如果已完成则为无操作），向消费者抛出 `AntigravityCancelledError`。 |
| `usage_metadata` | `UsageMetadata \| None` | 每回合累积的 token 使用量（完成时快照）。 |
| `stop_reason` | `StopReason` | 每回合停止原因（完成时快照）。 |

块与遥测模型：

*   `StreamChunk(step_index: int)`（冻结基类）、`Text(step_index: int, text: str)`、`Thought(step_index: int, text: str, signature: bytes | None = None)`。
*   `ToolCall(name: BuiltinTools | str, args: dict[str, Any] = {}, id: str | None = None, step_id: str | None = None, canonical_path: str | None = None, server_name: str | None = None)`。
*   `ToolResult(name: BuiltinTools | str, id: str | None = None, step_id: str | None = None, result: Any = None, error: str | None = None, exception: Exception | None = None, server_name: str | None = None)`。
*   `UsageMetadata(prompt_token_count=None, cached_content_token_count=None, candidates_token_count=None, thoughts_token_count=None, total_token_count=None, service_tier=None)`：支持 `+`、`-`、标量 `*` 和 `sum()`。
*   `SandboxStatus(available: bool, unavailable_reason: str | None = None)`。

### `Conversation`（`google.antigravity.conversation.conversation`）

可通过 `agent.conversation` 访问，或使用 `async with Conversation.create(strategy) as conversation:` 独立使用（构造函数 `Conversation(conn, *, max_history_size=10_000, history=None)`）：

| 成员 | 签名或类型 | 描述 |
| --- | --- | --- |
| `create` | `async with Conversation.create(strategy) as conv:` | 进入 `ConnectionStrategy` 的上下文管理器，产出用任何恢复历史初始化的 `Conversation`。 |
| `chat` | `async chat(prompt: Content \| None = None, **kwargs) -> ChatResponse` | 发送 `prompt`（先排空任何未消费的上一回合）并返回 `ChatResponse`。 |
| `send` | `async send(prompt: Content \| None, **kwargs) -> None` | 底层非阻塞提示词发送。 |
| `receive_steps` | `receive_steps() -> AsyncIterator[Step]` | 产出并记录 `Step` 更新，直到回合变为空闲。 |
| `receive_chunks` | `receive_chunks() -> AsyncIterator[StreamChunk \| ToolCall]` | 为当前活跃回合产出语义化的 `Thought`、`Text` 和去重后的 `ToolCall` 块。 |
| `get_last_structured_output` | `get_last_structured_output() -> Any \| None` | 返回最近一次根 `FINISH` 步骤解析出的结构化输出，或 `None`。 |
| `clear_history` | `clear_history() -> None` | 清空内存中的步骤历史、回合索引和压缩索引，不关闭会话。 |
| `history` | `list[Step]` | 所有回合已记录步骤的副本（最多 `max_history_size`；`0` 禁用裁剪）。 |
| `last_response` | `str` | 最近一个 `is_complete_response=True` 的步骤内容，或 `""`。 |
| `turn_count` | `int` | 历史中记录的 `send()` 调用次数。 |
| `compaction_indices` | `list[int]` | `history` 中已完成（`StepStatus.DONE`）且 `depth == 0` 的 `StepType.COMPACTION` 步骤索引（在本地配置上还要检查 `not step.parent_trajectory_id` 以排除子智能体压缩）。 |
| `total_usage` / `last_turn_usage` / `trajectory_usages` | `UsageMetadata` / `UsageMetadata \| None` / `dict[str, UsageMetadata]` | 会话累计使用量、上一回合增量，以及按轨迹累计使用量映射。 |
| `conversation_id` / `sandbox_status` / `is_idle` / `connection` | `str` / `SandboxStatus \| None` / `bool` / `Connection` | 会话 ID、OS 沙箱状态、空闲状态和底层 Layer 3 `Connection`。 |
| `cancel` / `wait_for_idle` / `wait_for_wakeup` / `disconnect` | `async cancel()`，`async wait_for_idle()`，`async wait_for_wakeup(timeout=300.0) -> bool`，`async disconnect()` | 回合取消、空闲/唤醒同步和传输关闭。 |

### `Step` 与步骤枚举（`google.antigravity.types`）

*   `Step` 字段：`id: str = ""`、`step_index: int = 0`、`trajectory_id: str = ""`、`parent_trajectory_id: str = ""`（子智能体步骤非空）、`depth: int = 0`（在本地 agent 配置上子智能体步骤保持 `0`；使用 `parent_trajectory_id` 过滤子智能体步骤）、`type: StepType = UNKNOWN`、`source: StepSource = UNKNOWN`、`target: StepTarget = UNKNOWN`、`status: StepStatus = UNKNOWN`、`content: str = ""`、`content_delta: str = ""`、`thinking: str = ""`、`thinking_delta: str = ""`、`tool_calls: list[ToolCall] = []`、`error: str = ""`、`is_complete_response: bool | None = None`、`structured_output: Any | None = None`、`workflow_progress: WorkflowProgress | None = None`、`usage_metadata: UsageMetadata | None = None` _（已弃用）_。（`connections.local` 中的 `LocalConnectionStep` 继承 `Step` 并增加 `http_code: int = 0`。）
*   `StepType`：`TEXT_RESPONSE`、`TOOL_CALL`、`SYSTEM_MESSAGE`、`COMPACTION`、`FINISH`、`THINKING`、`UNKNOWN`。
*   `StepSource`：`SYSTEM`、`USER`、`MODEL`、`UNKNOWN`。
*   `StepTarget`：`USER`（`"TARGET_USER"`）、`ENVIRONMENT`（`"TARGET_ENVIRONMENT"`）、`UNSPECIFIED`（`"TARGET_UNSPECIFIED"`）、`UNKNOWN`（`"UNKNOWN"`）。
*   `StepStatus`：`ACTIVE`、`DONE`、`WAITING_FOR_USER`、`ERROR`、`CANCELED`、`UNKNOWN`。

## 边界类型（`google.antigravity.types`）

### 能力与 `BuiltinTools`

*   `CapabilitiesConfig`：`enable_subagents: bool = True`、`agent_behavior: AgentBehavior = AgentBehavior.AUTONOMOUS`、`enabled_tools: list[BuiltinTools] | None = None`、`disabled_tools: list[BuiltinTools] | None = None`（互斥）、`finish_tool_schema_json: str | None = None`、`max_subagent_depth: int | None = None`（`>= 1`，默认 `1`）、`allowed_subagents: list[str] | None = None`、`run_command_config: RunCommandConfig | None = None`、`tool_output_truncation_config: ToolOutputTruncationConfig | int | None = None`、`mcp_max_output_bytes: int | None = None`（`(0, 2^31 - 1]`，运行时默认 `10240`）、`compaction_threshold: int | None = None` _（已弃用；使用 `CompactionConfig`）_。
*   `RunCommandConfig(enable_daemons: bool = False, timeout_seconds: float | None = None, enable_sandbox: bool = False)`（默认超时 `600` 秒）。
*   `ToolOutputTruncationConfig(max_tokens: int)`（`0 <= max_tokens <= 2^31 - 1`；保留前缀，截断尾部；`0` 禁用）。
*   `BuiltinTools`（`str, Enum`）：
    *   默认启用（`BuiltinTools.default()`，11 个成员）：`VIEW_FILE`（`"view_file"`）、`CREATE_FILE`（`"create_file"`）、`EDIT_FILE`（`"edit_file"`）、`RUN_COMMAND`（`"run_command"`）、`INVOKE_SUBAGENT`（`"invoke_subagent"`；`START_SUBAGENT` / `"start_subagent"` 是已弃用的别名）、`RUN_WORKFLOW`（`"run_workflow"`）、`GENERATE_IMAGE`（`"generate_image"`）、`SEARCH_WEB`（`"search_web"`）、`READ_URL_CONTENT`（`"read_url_content"`）、`SCHEDULE`（`"schedule"`）、`FINISH`（`"finish"`）。只要 `RUN_COMMAND` 或 `SCHEDULE` 处于启用状态，运行时还会自动启用 `manage_task`。
    *   仅按需启用（加入 `enabled_tools`）：`ASK_QUESTION`（`"ask_question"`），以及旧版 `BuiltinTools.deprecated()` 成员 `LIST_DIR`（`"list_directory"`）、`SEARCH_DIR`（`"search_directory"`）、`FIND_FILE`（`"find_file"`）。
    *   类方法集合：`default()`、`read_only()`（`VIEW_FILE`、`READ_URL_CONTENT`、`SCHEDULE`、`FINISH`）、`nondestructive()`（除 `RUN_COMMAND` 外的所有非弃用成员）、`minimal()`（`RUN_COMMAND`、`VIEW_FILE`、`CREATE_FILE`、`EDIT_FILE`）、`file_tools()`（`VIEW_FILE`、`CREATE_FILE`、`EDIT_FILE`）、`deprecated()`、`all_tools()`、`none()`。

### 指令、行为与斜杠命令

*   `TemplatedSystemInstructions(identity: str | None = None, sections: list[SystemInstructionSection] = [])` 与 `SystemInstructionSection(content: str, title: str = "user_system_instructions")`（参见[人设与指令](https://antigravity.google/docs/sdk/personas)）。
*   `CustomSystemInstructions(text: str, title: str | None = None)`：替换所有默认系统指令；可选 `title` 渲染为 `<title>` 而不是 `<System>`。
*   `SystemInstructions = CustomSystemInstructions | TemplatedSystemInstructions`。
*   `AgentBehavior`：`AUTONOMOUS = "autonomous"`、`INTERACTIVE = "interactive"`、`MINIMAL = "minimal"`。
*   `SlashCommand(name: BuiltinSlashCommandName)`（冻结）与 `BuiltinSlashCommandName`：`PLAN = "plan"`。

### 多模态内容

*   `ContentPrimitive = str | Image | Document | Audio | Video | SlashCommand` 与 `Content = ContentPrimitive | Sequence[ContentPrimitive]`。
*   `Image`、`Document`、`Audio`、`Video`：冻结模型，包含 `data: bytes`、`mime_type: str`（去除首尾空白，大小写不敏感校验）、`description: str | None = None`，以及类方法 `from_file(path: str | Path, description: str | None = None)`。
    *   `Image`：`image/bmp`、`image/jpeg`、`image/png`、`image/webp`。
    *   `Document`：`application/pdf`、`application/json`、`text/css`、`text/csv`、`text/html`、`text/javascript`、`text/plain`、`text/rtf`、`text/xml`。
    *   `Audio`：`audio/wav`、`audio/x-wav`、`audio/wave`、`audio/vnd.wave`、`audio/mp3`、`audio/mp4`、`audio/webm`、`audio/aac`、`audio/ogg`、`audio/flac`、`audio/opus`、`audio/mpeg`、`audio/m4a`、`audio/l16`。
    *   `Video`：`video/3gpp`、`video/avi`、`video/mp4`、`video/mpeg`、`video/mpg`、`video/quicktime`、`video/webm`、`video/wmv`、`video/x-flv`。
*   `from_file(path: str | Path, description: str | None = None) -> Image | Document | Audio | Video`（展开 `~` 并推断 MIME 类型）与 `from_bytes(data: bytes, mime_type: str, description: str | None = None) -> Image | Document | Audio | Video`。

### 技能、MCP 服务器与子智能体

*   `InlineSkill(name: str, description: str, content: str, allowed_tools: list[str] = [], dependent_tools: list[str] = [], dependent_skills: list[str] = [], metadata: dict[str, str] = {})`（参见[工具与技能](https://antigravity.google/docs/sdk/tools)）。
*   `BaseMcpServerConfig`：`name: str`（模式 `^[a-zA-Z0-9_-]+$`）、`timeout_seconds: int | None = None`（适用于 `McpStdioServer` 和 `McpStreamableHttpServer`；连接/发现默认 `300` 秒，每次工具调用默认 `180` 秒）、`enabled_tools: list[str] | None = None`、`disabled_tools: list[str] | None = None`（互斥）、`force_all_tools_eager: bool = False`（参见 [MCP](https://antigravity.google/docs/sdk/mcp)）。
    *   `McpStdioServer(name, command: str, args: list[str] = [], env: dict[str, str] | None = None, type: Literal["stdio"] = "stdio", ...)`
    *   `McpStreamableHttpServer(name, url: str, headers: dict[str, str] | None = None, timeout: float = 30.0, sse_read_timeout: float = 300.0, terminate_on_close: bool = True, type: Literal["http"] = "http", ...)`（本地 agent 配置遵循 `timeout_seconds`，忽略 `timeout`、`sse_read_timeout` 和 `terminate_on_close`）
    *   `McpServerConfig = McpStdioServer | McpStreamableHttpServer`
*   `SubagentConfig(name: str, description: str, system_instructions: str | SystemInstructions | None = None, capabilities: SubagentCapabilities | None = None, tools: list[Callable[..., Any] | str] | None = [], model: str | None = None, skills_config: SubagentSkillsConfig | SubagentInheritSkillsConfig | SubagentNoneSkillsConfig | SubagentOverrideSkillsConfig | None = None)`（参见[子智能体](https://antigravity.google/docs/sdk/subagents)）。当 `capabilities` 为 `None` 时默认为只读工具。`model` 覆盖父 agent 端点上的模型名称。
*   `SubagentCapabilities(agent_behavior: AgentBehavior = AUTONOMOUS, allowed_subagents: list[str] | None = None, enabled_tools: list[BuiltinTools] | None = None, disabled_tools: list[BuiltinTools] | None = None, run_command_config: RunCommandConfig | None = None)`（在本地配置上，`run_command_config` 覆盖每个子智能体的 `timeout_seconds`，而 `enable_sandbox` 和 `enable_daemons` 继承自根配置）。
*   子智能体技能：`SubagentSkillsConfig(inherit_config=None, none_config=None, override_config=None)`（最多设置一个）、`SubagentInheritSkillsConfig(skill_names: list[str] = [], extra_skills_paths: list[str] = [])`、`SubagentNoneSkillsConfig()`、`SubagentOverrideSkillsConfig(skills_paths: list[str] = [], inline_skills: list[InlineSkill] = [])`（至少有一个非空；在 `LocalAgentConfig`、`LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig` 上仅支持 `skills_paths`，非空 `inline_skills` 会抛出 `ValueError`）。

### 会话、压缩、预算、钩子载荷与错误

*   `SessionContinuationMode`：`RESUME = "resume"`、`CREATE_OR_RESUME = "create_or_resume"`、`CREATE_ONLY = "create_only"`。
*   `CompactionConfig(token_threshold: int | None = None)`（`> 0`）。
*   `BudgetConfig(max_model_calls: int | None = None, max_tool_calls: int | None = None, max_input_tokens: int | None = None, max_output_tokens: int | None = None, max_total_tokens: int | None = None, scope: BudgetScope = BudgetScope.LIFETIME)`（所有上限 `>= 1`；`max_input_tokens` 和 `max_total_tokens` 计量净未缓存输入 token）。
*   `BudgetScope`：`LIFETIME = "LIFETIME"`、`FORWARD_LOOKING = "FORWARD_LOOKING"`。
*   `StopReason`：`UNSPECIFIED`、`MAX_MODEL_CALLS_EXCEEDED`、`MAX_TOOL_CALLS_EXCEEDED`、`MAX_INPUT_TOKENS_EXCEEDED`、`MAX_OUTPUT_TOKENS_EXCEEDED`、`MAX_TOTAL_TOKENS_EXCEEDED`、`QUOTA_EXHAUSTED`。
*   钩子载荷：
    *   `HookResult(allow: bool = True, message: str = "", modified_args: dict[str, Any] | None = None)`
    *   `AskQuestionInteractionSpec(questions: list[AskQuestionEntry])`、`AskQuestionEntry(question: str, options: list[AskQuestionOption], is_multi_select: bool = False)`、`AskQuestionOption(id: str, text: str)`
    *   `QuestionHookResult(responses: list[QuestionResponse], cancelled: bool = False)`、`QuestionResponse(selected_option_ids: list[str] | None = None, freeform_response: str = "", skipped: bool = False)`
    *   `StopArgs(response_text: str = "", trajectory_id: str = "", continuation_count: int = 0, stop_reason: StopReason = UNSPECIFIED, error_message: str = "")`、`StopHookResult(decision: StopDecision = ALLOW_STOP, reason: str = "")`（`CONTINUE` 时要求非空 `reason`）、`StopDecision`（`ALLOW_STOP`、`CONTINUE`）。
*   异常：`AntigravityConnectionError`、`AntigravityExecutionError`、`AntigravityCancelledError`（继承 `asyncio.CancelledError`）、`AntigravityValidationError(message, errors=None)`、`ToolExecutionError(message, tool_name, server_name=None, call_id=None, step_id=None)`（继承 `RuntimeError`）。参见[可观测性、评估与错误](https://antigravity.google/docs/sdk/observability#error-handling)。

## 策略（`google.antigravity.policy`）

参见[策略与沙箱](https://antigravity.google/docs/sdk/policies)了解求值优先级与示例。

*   **类型**：`Decision`（`APPROVE`、`DENY`、`ASK_USER`）、`Policy(tool, decision, when=None, ask_user=None, name="", reason="")`、`AutoPolicy(ask_user=None, name="auto", model=None)`。
*   **构建器**：`allow(tool, mcp_tools=None, *, when=None, name="")`、`deny(tool, mcp_tools=None, *, when=None, name="", reason="")`、`ask_user(tool, mcp_tools=None, *, handler=None, when=None, name="", reason="")`。
*   **预设**：`confirm_run_command(handler=None)`、`safe_defaults(handler)`、`workspace_only(workspaces)`、`allow_all()`、`deny_all()`、`auto(*, name="auto", handler=None, model=None)`。
*   **`google.antigravity.hooks.policy` 中的其他导出**：`enforce(policies, *, mcp_servers=None) -> PreToolCallDecideHook`、`flatten_policies(policies) -> list[Policy]`、`Predicate`、`AskUserHandler`。

## 钩子（`google.antigravity.hooks`）

参见[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)。装饰器接受同步或异步可调用对象，当参数名为 `context` 或类型为 `HookContext` 时注入 `HookContext`。基类：`InspectHook[T]`、`DecideHook[T]`、`TransformHook[T, R]`。上下文层级（继承 `StateStore`）：`HookContext`（`google.antigravity.hooks.hooks` 中的 `SessionContext` -> `TurnContext` -> `OperationContext`）。运行器：`HookRunner(hooks=None, ...)`，位于 `google.antigravity.hooks.hook_runner`。

| 装饰器 | 类 | 类别 | 输入 `data` | 返回 |
| --- | --- | --- | --- | --- |
| `@on_session_start` | `OnSessionStartHook` | `InspectHook` | `None`（`.run()` 时为 `None`） | `None` |
| `@on_session_end` | `OnSessionEndHook` | `InspectHook` | `None`（`.run()` 时为 `None`） | `None` |
| `@pre_turn` | `PreTurnHook` | `DecideHook` | `Content` | `HookResult` |
| `@post_turn` | `PostTurnHook` | `InspectHook` | `str` | `None` |
| `@pre_tool_call_decide` | `PreToolCallDecideHook` | `DecideHook` | `ToolCall` | `HookResult`（可选 `modified_args`） |
| `@post_tool_call` | `PostToolCallHook` | `InspectHook` | `ToolResult` | `None` |
| `@on_tool_error` | `OnToolErrorHook` | `TransformHook` | `Exception`（`ToolExecutionError`） | `str \| None` |
| `@on_interaction` | `OnInteractionHook` | `TransformHook` | `AskQuestionInteractionSpec` | `QuestionHookResult` |
| `@on_compaction` | `OnCompactionHook` | `InspectHook` | `Step` | `None` |
| `@stop` | `StopHook` | `TransformHook` | `StopArgs` | `StopHookResult` |

## 触发器（`google.antigravity.triggers`）

参见[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)。

| 符号 | 签名 / 字段 | 描述 |
| --- | --- | --- |
| `@trigger` | `trigger(func: Callable[[TriggerContext], Awaitable[None]])` | 校验单参数 `async def` 触发器并标记 `__is_trigger__ = True`。 |
| `Trigger` | `Callable[[TriggerContext], Awaitable[None]]` | 触发器可调用对象类型别名。 |
| `TriggerContext` | `async send(content: str) -> None` | 将通知推送到活跃 agent 连接的每触发器句柄。 |
| `every` | `every(interval_seconds: float, callback) -> Trigger` | 每隔 `interval_seconds`（`> 0`）重复调用 `await callback(ctx)`。 |
| `on_file_change` | `on_file_change(path: str \| Path, callback) -> Trigger` | 监视 `path` 并调用 `await callback(ctx, changes: Sequence[FileChange])`。惰性导入 `watchfiles`（需另行安装）。 |
| `FileChange` / `FileChangeKind` | `FileChange(kind: FileChangeKind, path: str)`；`ADDED = "added"`、`MODIFIED = "modified"`、`DELETED = "deleted"` | `on_file_change` 发出的冻结变更记录。 |
| `TriggerRunner` | `TriggerRunner(triggers, connection)`（`start()`、`stop()`、`is_running`、`async with`） | 从 `google.antigravity.triggers.trigger_runner` 导入，用于 Layer 2 会话。 |

## 工具与结构化工具输出

参见[工具与技能](https://antigravity.google/docs/sdk/tools)。

*   `ToolContext`（`google.antigravity.ToolContext` / `google.antigravity.tools.tool_context`）：自动注入到任何类型标注为 `ToolContext` 的自定义工具参数（包括 `Optional`、`Union`、`Annotated` 和延迟字符串注解），并从面向模型的 schema 中剥离。暴露 `conversation_id: str` 并继承线程安全的 `StateStore` 方法（独立于 `HookContext`）。
*   `ToolWithSchema(fn: Callable[..., Any], input_schema: dict[str, Any])`（`google.antigravity.tools.tool_runner`）：用显式 JSON Schema 包装可调用对象，同时保留元数据和 `ToolContext` 注入。
*   `ToolRunner(tools=None)`（`google.antigravity.tools.tool_runner`）：Layer 2 注册表，提供 `register(tool, name=None)`、`unregister(name)`、`set_context(ctx)`、`get_public_callable(tool_name)`、`async execute(tool_name, **kwargs)`、`async process_tool_calls(tool_calls) -> list[ToolResult]`、`tool_names` 和 `tools`。
*   结构化内置工具输出（`google.antigravity.connections.local`）：`RunCommandResult(output="")`、`ListDirectoryEntry(name="", is_directory=False, file_size=0)`、`ListDirectoryResult(entries=[])`、`SearchDirectoryResult(num_results=0)`、`FindFileResult(output="")`、`EditFileResult(summary="")`、`GenerateImageResult(image_name="", aspect_ratio="", output_path="")`、`SearchWebResult(summary="")`、`ReadUrlContentResult(title="", summary="", content_path="")`、`TextResult(text="")`，以及它们的联合类型 `ToolOutput`。

## Beta 命名空间与工作流（`google.antigravity.beta`）

实验性 API 位于 `google.antigravity.beta` 以及 `.beta` 类/实例访问器下，可能在次版本之间变化。参见[工作流](https://antigravity.google/docs/sdk/workflows)。

*   **命名空间辅助**：`@beta`（或 `@beta("CustomName")`）、`BetaNamespace`、`is_beta(obj) -> bool`。
*   **工作流结果**：`beta.WorkflowResult`（继承 `ChatResponse`；增加 `script_path: str`、`script: str`、`description: str`、`output: str`、`response_text: str`）与 `beta.WorkflowProgress(script_path="", script="", description="", output="")`。
*   **`google.antigravity.beta.workflows`**：
    *   撰写与校验：`@workflows.define(fn) -> WorkflowDefinition(name, description, source, fn)`（无参函数；禁止顶层 `return`、任何 `yield` 和 `print()`）、`extract_workflow_source(fn_or_def) -> str`、`validate_workflow_source(source: str) -> None`、`WorkspaceMode = Literal["inherit", "branch", "share"]`、`WorkflowError`、`ToolError(tool: str, message: str)`。
    *   工作流脚本原语（编译期类型存根；在工作流运行之外直接调用会抛出 `RuntimeError`）：
        *   `workflows.phase(name: str) -> str`
        *   `workflows.log(*values: Any) -> None`
        *   `workflows.agent(prompt: str | None = None, schema: Any = None, role: str | None = None, type_name: str = "self", workspace: WorkspaceMode = "inherit") -> WorkflowAgent`（单回合可直接 await，或多回合绑定并调用 `await handle(prompt: str, schema: Any = None)`）
        *   `await workflows.call_tool(name: str, **tool_args: Any) -> str`
        *   `await workflows.parallel(items: Iterable[Any], fn: Callable[[Any], Awaitable[Any]]) -> list[Any]`
        *   `await workflows.pipeline(items: Iterable[Any], fn: Callable[[Any], Awaitable[Any]]) -> list[Any]`
        *   `workflows.args: dict[str, Any]`（由 `agent.beta.run_workflow(..., args={...})` 填充）

## 工具类（`google.antigravity.utils`）

*   **`google.antigravity.utils.interactive`**（开发 CLI 辅助）：`async run_interactive_loop(config: AgentConfig, agent_class: type[Agent] = Agent) -> None`、`AskQuestionHook`（`OnInteractionHook`）、`ToolConfirmationHook`（`PreToolCallDecideHook`）、`async ask_user_handler(tc: ToolCall, reason: str = "") -> bool`、`async async_input(prompt: str = "") -> str`、`Spinner(message: str = "Thinking...")`。
*   **`google.antigravity.utils.otel`**（需要 `google-antigravity[otel]`）：`get_otel_hooks(agent_name: str = "Antigravity") -> list[Hook]`，以及各个钩子类 `OTelSessionStartHook`、`OTelSessionEndHook`、`OTelPreTurnHook(agent_name="Antigravity")`、`OTelPostTurnHook`、`OTelPreStepHook`、`OTelPostStepHook`、`OTelPreToolCallHook`、`OTelPostToolCallHook`、`OTelOnToolErrorHook`。
*   **`google.antigravity.utils.state`**：`StateStore(parent: StateStore | None = None)`，带有受 `threading.RLock` 保护的 `get_state(key, default=None)`、`set_state(key, value)`、`update_state(key, updater_fn, default=None)`、`lock() -> RLock`，以及 `with store:` 上下文管理器协议。

## 环境变量

`LocalAgentConfig`、`GeminiAPIEndpoint` 和 `VertexEndpoint` 上的显式关键字参数始终优先于环境变量：

| 变量 | 使用方 | 描述 |
| --- | --- | --- |
| `GEMINI_API_KEY` | `GeminiAPIEndpoint`、`LocalAgentConfig` | 默认 Gemini Developer API 后端的 API 密钥（从 `os.environ` 校验，而不是 `config.env`；当设置了 `GeminiAPIEndpoint(base_url=...)` 但没有 `api_key` 时，运行时也由 `localharness` 要求）。 |
| `GOOGLE_GEMINI_BASE_URL` | `LocalConnectionStrategy` | 当 `endpoint.base_url` 未设置时 `GeminiAPIEndpoint` 的回退基础 URL（也从 `config.env` 读取；仍然需要 `api_key` 或 `GEMINI_API_KEY`）。 |
| `GOOGLE_GENAI_USE_VERTEXAI` | `LocalAgentConfig` | 设为 `"True"` 或 `"1"`（不区分大小写）以默认启用 Gemini Enterprise（`vertex=True`）。 |
| `GOOGLE_GENAI_USE_ENTERPRISE` | `LocalAgentConfig` | `GOOGLE_GENAI_USE_VERTEXAI` 的别名（`"True"` 或 `"1"` 启用 `vertex=True`）。 |
| `GOOGLE_CLOUD_PROJECT` | `VertexEndpoint` | Standard Mode 的默认 Google Cloud 项目 ID（设置 `api_key` 或 `base_url` 时忽略）。 |
| `GOOGLE_CLOUD_LOCATION` | `VertexEndpoint` | Standard Mode 的默认 Google Cloud 区域（设置 `api_key` 或 `base_url` 时忽略）。 |
| `ANTIGRAVITY_HARNESS_PATH` | `LocalConnectionStrategy` | `localharness` 运行时二进制的绝对路径覆盖（也可通过 `LocalAgentConfig(env=...)` 生效）。 |
| `ANTIGRAVITY_ALLOW_CPU` | `LiteRTConnectionStrategy` | 设为 `"1"` 以在缺少已验证的 Metal 或 CUDA 加速的主机上运行 `LiteRTAgentConfig` 时抑制启动警告。 |
