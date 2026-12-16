---
title: "Antigravity Python SDK 示例"
linkTitle: "SDK 示例"
date: 2026-12-16
originalTitle: "Examples"
sourceUrl: "https://antigravity.google/docs/sdk/examples/"
altUrls: ["https://antigravity.google/docs/sdk/examples.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Google Antigravity 官方 Python SDK 仓库的 examples 目录包含 38 个可独立运行的脚本，其中 `examples/getting_started/` 有 28 个单功能示例，`examples/deep_dives/` 有 10 个多功能应用。运行前需创建 Python 3.10+ 虚拟环境、安装 PyPI 上的 `google-antigravity`、设置 `GEMINI_API_KEY` 并克隆仓库；仓库不含编译好的 `localharness` 二进制，因此必须先通过 pip 安装而不是仅把仓库根目录加入 `PYTHONPATH`。部分示例有额外依赖，如 OpenTelemetry 需要 `google-antigravity[otel]`，本地模型需要 `litert-lm` 与 `.litertlm` 检查点，`vertex.py` 需要 `VERTEX_API_KEY` 或 `GOOGLE_CLOUD_PROJECT` 加 ADC，`on_file_change` 需要 `watchfiles`。文档按主题用表格列出各脚本演示的 API 与配置，覆盖工具、Skills、MCP、子 agent、`@beta.workflows.define` 工作流、策略与沙箱、10 个生命周期 hook 装饰器、触发器、可观测性，以及可安装为 skill 的 `google-antigravity-sdk`。

**保留理由**：按主题整理了全部 38 个官方示例脚本的名称、演示 API、对应指南和运行要求（含 pip 安装 localharness 与可选依赖），是 SDK 能力清单和可直接运行代码入口的对照表。

---

示例

官方 [`google-antigravity/antigravity-sdk-python` 示例目录](https://github.com/google-antigravity/antigravity-sdk-python/tree/main/examples)提供 38 个自包含、可运行的 Python 脚本：`examples/getting_started/` 中有 28 个聚焦单一功能的脚本，`examples/deep_dives/` 中有 10 个多功能应用。

## 前提条件与设置

创建一个 Python 3.10+ 虚拟环境，从 PyPI 安装 `google-antigravity`，导出你的 Gemini API 密钥，并克隆仓库以运行示例脚本：

```bash
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install the PyPI platform wheel (includes the compiled runtime binary)
pip install google-antigravity
export GEMINI_API_KEY="your_api_key_here"

# Clone the repository and run an example
git clone https://github.com/google-antigravity/antigravity-sdk-python.git
cd antigravity-sdk-python
python3 examples/getting_started/hello_world.py
```

在 Windows PowerShell 上，运行 `$env:GEMINI_API_KEY = "your_api_key_here"`。

在运行克隆的示例前先从 PyPI 安装

仓库不包含编译好的 `localharness` 二进制。请始终在活动的虚拟环境中运行 `pip install google-antigravity`，而不是仅将克隆的仓库根目录加入 `PYTHONPATH`。其他认证设置参见[快速开始](https://antigravity.google/docs/sdk/quickstart)和[认证](https://antigravity.google/docs/sdk/authentication)。

少量示例使用可选包或凭据：

*   **OpenTelemetry 追踪（`observability_otel.py`）**：`pip install "google-antigravity[otel]"`
*   **本地设备端模型（`local_models.py`）**：`pip install litert-lm` 以及导入的 `.litertlm` 检查点（或运行中的 Ollama 或 LM Studio 服务器；无需 `GEMINI_API_KEY`）
*   **Gemini Enterprise（`vertex.py`）**：`VERTEX_API_KEY`（Express Mode）或 `GOOGLE_CLOUD_PROJECT` 加 `gcloud auth application-default login`（Standard Mode）
*   **文件系统变更触发器（`triggers.on_file_change`）**：使用操作系统文件监视扩展 `triggers.py` 时需 `pip install watchfiles`（`triggers.py` 本身仅需核心依赖即可运行）

## 为 AI 编程智能体安装 SDK skill

该仓库还包含一个可复用的 [`google-antigravity-sdk` skill](https://github.com/google-antigravity/antigravity-sdk-python/tree/main/skills/google-antigravity-sdk)，其中含有参考指南和起始模式，使 AI 编程智能体（包括 Antigravity App、Antigravity CLI 以及其他兼容 `SKILL.md` 的工具）能够准确搭建和调试 SDK 代码。

使用 `skills` CLI 安装：

```bash
# List available skills in the repository
npx skills add Google-Antigravity/antigravity-sdk-python --list

# Install the google-antigravity-sdk skill globally
npx skills add Google-Antigravity/antigravity-sdk-python --skill google-antigravity-sdk --global
```

或使用 Context7 CLI 安装：

```bash
npx ctx7 skills install /Google-Antigravity/antigravity-sdk-python google-antigravity-sdk
```

你也可以按 `agent_skills.py` 中所示，使用 `LocalAgentConfig(skills_paths=[...])` 将 `skills/google-antigravity-sdk` 的本地检出直接加载到 SDK 智能体中。

## 入门示例（`examples/getting_started/`）

每个脚本隔离展示一项 SDK 能力，可直接用 `python3 examples/getting_started/<script>.py` 运行。

### 核心基础、认证与模型

| 脚本 | 演示内容 | 指南 | 要求 |
| --- | --- | --- | --- |
| [`hello_world.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hello_world.py) | 最小 `Agent` 和 `LocalAgentConfig` 生命周期、单轮 `chat()` 以及可选模型覆盖。 | [快速开始](https://antigravity.google/docs/sdk/quickstart) | `GEMINI_API_KEY` |
| [`vertex.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/vertex.py) | Express Mode（`vertex=True, api_key=...`）和 Standard Mode（`project`、`location`、ADC）下的 Gemini Enterprise（原 Vertex AI）认证。 | [认证](https://antigravity.google/docs/sdk/authentication) | `VERTEX_API_KEY` 或 `GOOGLE_CLOUD_PROJECT` + ADC |
| [`prioritized_inference.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/prioritized_inference.py) | 在 `ModelTarget` 上配置 `GeminiModelOptions(service_tier=ServiceTier.PRIORITY)`，并检查 `usage_metadata.service_tier` 以判断是否回退。 | [模型与配置](https://antigravity.google/docs/sdk/models) | `GEMINI_API_KEY` |
| [`local_models.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/local_models.py) | 使用 `LiteRTAgentConfig`（Gemma 4 26B，自动轻量化）和 `LocalOpenAIAgentConfig(...).lightweight()`（Ollama、LM Studio）离线执行，包括 `--dry_run`。 | [本地模型](https://antigravity.google/docs/sdk/local-models) | `litert-lm` + `.litertlm` 模型，或本地 OpenAI 兼容服务器（无需 API 密钥） |
| [`persona_config.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persona_config.py) | 使用 `TemplatedSystemInstructions` 自定义身份和提示区段，对比用 `CustomSystemInstructions` 完整替换提示。 | [角色与指令](https://antigravity.google/docs/sdk/personas) | `GEMINI_API_KEY`（使用 `skills/google-antigravity-sdk`） |
| [`slash_commands.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/slash_commands.py) | 在交互模式下使用 `types.SlashCommand(name=types.BuiltinSlashCommandName.PLAN)` 以编程方式发送 `/plan` 命令来生成计划 artifact。 | [角色与指令](https://antigravity.google/docs/sdk/personas) | `GEMINI_API_KEY` |

### 流式输出、多模态、结构化输出与会话

| 脚本 | 演示内容 | 指南 | 要求 |
| --- | --- | --- | --- |
| [`streaming.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/streaming.py) | 实时响应 token 流式输出（`async for token in response`）和推理增量流式输出（`response.thoughts`）。 | [流式与多模态](https://antigravity.google/docs/sdk/streaming) | `GEMINI_API_KEY` |
| [`multimodal.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/multimodal.py) | 传入 `Image`、`Document` 和 `Audio` 附件，使用 `BuiltinTools.GENERATE_IMAGE` 生成图像，并从自定义工具返回 `Image` 媒体。 | [流式与多模态](https://antigravity.google/docs/sdk/streaming) | `GEMINI_API_KEY`（使用 `examples/resources/`） |
| [`structured_output.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/structured_output.py) | 使用 `response_schema` 强制 Pydantic V2 输出模式，并使用 `await response.structured_output()` 读取解析后的负载。 | [结构化输出](https://antigravity.google/docs/sdk/structured-output) | `GEMINI_API_KEY` |
| [`persistence.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persistence.py) | 使用 `save_dir` 保存会话轨迹，读取 `agent.conversation_id`，并在新的 `Agent` 实例中恢复上下文。 | [会话与上下文](https://antigravity.google/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`app_data_dir_override.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/app_data_dir_override.py) | 将生成的 artifact、临时文件和媒体存储重定向到自定义绝对路径 `app_data_dir`。 | [会话与上下文](https://antigravity.google/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`compaction.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/compaction.py) | 使用 `CompactionConfig(token_threshold=...)` 配置滑动窗口轨迹压缩阈值。 | [会话与上下文](https://antigravity.google/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`budget_limits.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/budget_limits.py) | 限制 `max_model_calls`、`max_tool_calls`、`max_input_tokens`、`max_output_tokens` 和 `max_total_tokens`，检查 `StopReason`，并用 `BudgetScope.FORWARD_LOOKING` 恢复。 | [会话与上下文](https://antigravity.google/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`cancellation.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/cancellation.py) | 用 `await response.cancel()` 对比 `task.cancel()` 中止回合，并在 `asyncio.CancelledError` 之前捕获 `types.AntigravityCancelledError`。 | [会话与上下文](https://antigravity.google/docs/sdk/sessions) | `GEMINI_API_KEY` |

### 工具、技能、MCP、子智能体与工作流

| 脚本 | 演示内容 | 指南 | 要求 |
| --- | --- | --- | --- |
| [`custom_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/custom_tools.py) | 将 Python 函数注册为工具，并使用注入的 `ToolContext` 跨回合持久化会话状态。 | [工具与技能](https://antigravity.google/docs/sdk/tools) | `GEMINI_API_KEY` |
| [`web_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/web_tools.py) | 启用并调用 `BuiltinTools.SEARCH_WEB` 和 `BuiltinTools.READ_URL_CONTENT`。 | [工具与技能](https://antigravity.google/docs/sdk/tools) | `GEMINI_API_KEY` |
| [`agent_skills.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/agent_skills.py) | 使用 `LocalAgentConfig(skills_paths=[...])` 将文件系统 `SKILL.md` 技能加载到智能体中。 | [工具与技能](https://antigravity.google/docs/sdk/tools) | `GEMINI_API_KEY`（使用 `skills/google-antigravity-sdk`） |
| [`mcp_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/mcp_tools.py) | 连接本地 stdio 和 Streamable HTTP MCP 服务器（`McpStdioServer`、`McpStreamableHttpServer`），用 `disabled_tools` 过滤工具，并为每个工具限定 MCP 安全策略。 | [MCP](https://antigravity.google/docs/sdk/mcp) | `GEMINI_API_KEY`（使用 `examples/resources/mcp_server.py`） |
| [`subagents.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/subagents.py) | 动态自委托、带隔离工具的静态 `SubagentConfig`，以及使用 `max_subagent_depth` 和 `allowed_subagents` 的三层嵌套委托。 | [子智能体](https://antigravity.google/docs/sdk/subagents) | `GEMINI_API_KEY`（使用 `examples/resources/`） |
| [`workflows.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/workflows.py) | 使用 `@beta.workflows.define`（`phase`、`call_tool`、`parallel`、`args`、多轮 `WorkflowAgent`、`log`）的确定性多智能体工作流、`.py` `pipeline` 脚本以及 `agent.beta.run_workflow()`。 | [工作流](https://antigravity.google/docs/sdk/workflows) | `GEMINI_API_KEY` |

### 安全、生命周期 hook、触发器与可观测性

| 脚本 | 演示内容 | 指南 | 要求 |
| --- | --- | --- | --- |
| [`policies.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/policies.py) | 默认拒绝规则、`allow`、`deny`、`ask_user`、带类型的 Pydantic `when` 谓词，以及阻止自定义工具。 | [策略与沙箱](https://antigravity.google/docs/sdk/policies) | `GEMINI_API_KEY` |
| [`autonomous_shell.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/autonomous_shell.py) | 通过 `policies=[policy.allow_all()]` 选择启用无人值守的 `run_command` 执行。 | [策略与沙箱](https://antigravity.google/docs/sdk/policies) | `GEMINI_API_KEY` |
| [`sandboxing.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/sandboxing.py) | 使用 `RunCommandConfig(enable_sandbox=True)` 将 `run_command` 限制在操作系统级命令沙箱内，并验证被阻止的工作区外写入。 | [策略与沙箱](https://antigravity.google/docs/sdk/policies) | `GEMINI_API_KEY`（主机需支持操作系统沙箱以执行阻止探测） |
| [`human_in_the_loop.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/human_in_the_loop.py) | 在终端中使用 `interactive.AskQuestionHook` 和 `AgentBehavior.INTERACTIVE` 处理交互式智能体问题（在 `enabled_tools` 中配合 `BuiltinTools.ASK_QUESTION` 使用）。 | [生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle) | `GEMINI_API_KEY`，交互式终端 |
| [`hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hooks.py) | 接入全部 10 个生命周期 hook 装饰器（`on_session_start`、`on_session_end`、`pre_turn`、`post_turn`、`pre_tool_call_decide`、`post_tool_call`、`on_tool_error`、`on_interaction`、`on_compaction` 和 `stop` 续行）。 | [生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle) | `GEMINI_API_KEY` |
| [`triggers.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/triggers.py) | 运行周期性 `every()` 触发器和自定义 `@triggers.trigger` 任务，用 `ctx.send()` 推送后台告警。 | [生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle) | `GEMINI_API_KEY`（仅在添加 `on_file_change` 时需要 `watchfiles`） |
| [`observability.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/observability.py) | 启用 `"google.antigravity"` 调试日志、用 `@hooks.post_tool_call` 审计工具结果，并检查 `UsageMetadata`（包括 thinking token）。 | [可观测性、评估与错误](https://antigravity.google/docs/sdk/observability) | `GEMINI_API_KEY` |
| [`error_handler.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/error_handler.py) | 用 `@hooks.on_tool_error`（`ToolExecutionError`）塑造工具失败消息，并捕获 `AntigravityValidationError` 和 `AntigravityConnectionError`。 | [可观测性、评估与错误](https://antigravity.google/docs/sdk/observability) | `GEMINI_API_KEY` |

## 深入示例（`examples/deep_dives/`）

这些多功能示例将 hook、策略、自定义工具、MCP 服务器、多模态流水线和并发智能体组合成完整工作流：

| 脚本 | 演示内容 | 主要指南 | 要求 |
| --- | --- | --- | --- |
| [`interactive_cli.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/interactive_cli.py) | 端到端交互式终端智能体，带自定义工具、本地 stdio MCP 服务器、`policy.ask_user`、`AskQuestionHook`、流式输出和 token 用量报告。 | [策略与沙箱](https://antigravity.google/docs/sdk/policies)、[MCP](https://antigravity.google/docs/sdk/mcp) | `GEMINI_API_KEY`，交互式终端（使用 `examples/resources/mcp_server.py`） |
| [`auto_policy_cli.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/auto_policy_cli.py) | 由 `policy.auto(handler=..., model=...)` 驱动的交互式和脚本化 CLI，在确认被标记的调用前显示安全评估推理。 | [策略与沙箱](https://antigravity.google/docs/sdk/policies) | `GEMINI_API_KEY`（支持 `--prompt` 和 `--auto_confirm` 标志） |
| [`agent_middleware.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/agent_middleware.py) | 将 `PreToolCallDecideHook`、`PostToolCallHook` 和 `OnToolErrorHook` 组合为透明中间件，用于限流、审计日志和错误恢复。 | [生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle) | `GEMINI_API_KEY` |
| [`host_tool_hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/host_tool_hooks.py) | 基于装饰器注册会话、回合、内置/自定义/子智能体工具、压缩和交互 hook，并记录详细的步骤和事件负载日志。 | [生命周期 hook 与触发器](https://antigravity.google/docs/sdk/lifecycle) | `GEMINI_API_KEY` |
| [`observability_otel.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/observability_otel.py) | 使用 `otel.get_otel_hooks()` 配置 OpenTelemetry `TracerProvider` 和 `ConsoleSpanExporter`，覆盖自定义工具调用和委托的子智能体。 | [可观测性、评估与错误](https://antigravity.google/docs/sdk/observability) | `GEMINI_API_KEY`, `pip install "google-antigravity[otel]"` |
| [`round_based_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/round_based_chat.py) | 同步的多智能体讨论室，使用 `asyncio.gather` 运行并行回合、周期性 `every()` 触发器，以及自定义的 `pass_turn()` 弃权工具。 | [子智能体](https://antigravity.google/docs/sdk/subagents)、[工具与技能](https://antigravity.google/docs/sdk/tools) | `GEMINI_API_KEY` |
| [`async_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/async_chat.py) | 异步点对点多智能体聊天，使用独立的智能体循环、`asyncio.Condition` 唤醒和没有固定回合的自定义工具。 | [子智能体](https://antigravity.google/docs/sdk/subagents)、[会话与上下文](https://antigravity.google/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`multimodal_pipeline.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/multimodal_pipeline.py) | 双智能体生成器与判别器流水线，使用 `generate_image` 生成图像，并将原始 `Image` 字节传给第二个智能体进行盲视觉检查。 | [流式与多模态](https://antigravity.google/docs/sdk/streaming) | `GEMINI_API_KEY` |
| [`doc_maintenance_agent.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/doc_maintenance_agent.py) | 自主文档维护智能体，读取源文件并通过条件 `when` 策略将写入限制在目标目录中的 `.md` 文件。 | [策略与沙箱](https://antigravity.google/docs/sdk/policies)、[工具与技能](https://antigravity.google/docs/sdk/tools) | `GEMINI_API_KEY` |
| [`docstring_maintenance_agent.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/docstring_maintenance_agent.py) | 自主 Python docstring 审计智能体，通过 `CapabilitiesConfig` 禁用 `create_file` 和 `run_command`，并将 `edit_file` 限制为 `.py` 文件。 | [策略与沙箱](https://antigravity.google/docs/sdk/policies)、[工具与技能](https://antigravity.google/docs/sdk/tools) | `GEMINI_API_KEY` |

## 共享示例素材（`examples/resources/`）

若干示例从 [`examples/resources/`](https://github.com/google-antigravity/antigravity-sdk-python/tree/main/examples/resources) 加载固定素材，包括 `mcp_server.py`（`mcp_tools.py`、`subagents.py` 和 `interactive_cli.py` 使用的本地示例 MCP 服务器）以及示例输入（`multimodal.py` 使用的 `example_image.png` 和 `sample_audio.wav`，以及 `multimodal.py` 和 `subagents.py` 使用的 `sample_doc.txt`）。在本地运行这些示例时，请将此文件夹与示例脚本放在一起。
