---
title: "SDK 工具与 Skills：内置工具、自定义工具和 Skills"
linkTitle: "SDK 工具与 Skills"
date: 2026-12-15
originalTitle: "Tools and skills"
sourceUrl: "https://antigravity.google/docs/sdk/tools/"
altUrls: ["https://antigravity.google/docs/sdk/tools.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：文档列出 SDK 的 `BuiltinTools` 枚举及默认开关状态：`LocalAgentConfig` 默认启用 11 个工具，不含 `ASK_QUESTION` 和 3 个已弃用的目录搜索工具。可通过 `CapabilitiesConfig` 的 `enabled_tools` 或 `disabled_tools` 过滤内置工具，二者互斥；`run_command` 默认被 `policy.confirm_run_command()` 拒绝，`RunCommandConfig` 可配置守护进程、命令超时与 OS 沙箱，未设超时时默认 600 秒。自定义 Python 工具支持同步与异步函数、绑定方法、`functools.partial`、可调用类实例和 `ToolWithSchema`，可用 `ToolContext` 在会话内共享状态，并与内置工具走同一策略管线。Agent Skills 可从 `SKILL.md` 目录（`skills_paths`）或内存中的 `InlineSkill`（`inline_skills`）按需加载，二者在本地根配置上互斥。

**保留理由**：给出内置工具清单、默认开关、超时与截断等具体配置上限，以及自定义工具和 Skills 的完整接入方式，是 SDK 扩展机制的一手参考。

---

工具与技能

配置你的 agent 可以看到哪些内置系统和网页工具，把同步或异步 Python 函数注册为自定义工具，并附加来自 `SKILL.md` 目录或内存定义的可复用 Agent Skills。要连接外部的模型上下文协议（Model Context Protocol，MCP）服务器，见 [MCP](https://antigravity.google/docs/sdk/mcp)。

## 内置工具参考

SDK 通过 [`BuiltinTools`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/types.py) 字符串枚举（string enum，`google.antigravity.BuiltinTools`，也从 `google.antigravity.types` 导出）识别内置工具。默认情况下，`LocalAgentConfig` 启用 `BuiltinTools.default()` 中的 11 个工具，并省略 `ASK_QUESTION` 及 3 个已弃用的目录搜索工具。

| 枚举成员 | 传输名称 | 默认状态 | 用途 |
| --- | --- | --- | --- |
| `BuiltinTools.VIEW_FILE` | `view_file` | 启用 | 从磁盘读取文件内容。 |
| `BuiltinTools.CREATE_FILE` | `create_file` | 启用 | 创建新文件。 |
| `BuiltinTools.EDIT_FILE` | `edit_file` | 启用 | 编辑已有文件。 |
| `BuiltinTools.RUN_COMMAND` | `run_command` | 启用（默认策略拒绝） | 执行 shell 命令。在你从默认的 `policy.confirm_run_command()` 更新 `policies` 之前，运行时会被拒绝。 |
| `BuiltinTools.INVOKE_SUBAGENT` | `invoke_subagent` | 启用 | 当 `enable_subagents=True` 时调用子代理（subagent）。`BuiltinTools.START_SUBAGENT`（`"start_subagent"`）是解析为 `INVOKE_SUBAGENT` 的已弃用别名。 |
| `BuiltinTools.RUN_WORKFLOW` | `run_workflow` | 启用 | 当 `enable_subagents=True` 时执行多 agent 的 Python 工作流脚本。 |
| `BuiltinTools.SCHEDULE` | `schedule` | 启用 | 在会话期间安排一次性定时器或周期性 cron 任务。 |
| `BuiltinTools.GENERATE_IMAGE` | `generate_image` | 启用 | 使用配置的 `ModelType.IMAGE` 模型生成或编辑图片。 |
| `BuiltinTools.SEARCH_WEB` | `search_web` | 启用 | 运行 Google Search 查询获取实时网页信息。 |
| `BuiltinTools.READ_URL_CONTENT` | `read_url_content` | 启用 | 从 HTTP 或 HTTPS URL 获取并读取内容。 |
| `BuiltinTools.FINISH` | `finish` | 与 `response_schema` 一起自动启用 | 设置 `response_schema` 时结束一轮并返回经过验证的输出（自动注册，而非由 `enabled_tools` 或 `disabled_tools` 开关控制；仍受安全策略限制）。 |
| `BuiltinTools.ASK_QUESTION` | `ask_question` | 禁用（需主动启用） | 提示人类输入结构化或自由形式的内容。需要在 `enabled_tools` 中显式包含。 |
| `BuiltinTools.LIST_DIR` | `list_directory` | 禁用（已弃用） | 列出目录内容。旧版工具；如需要，通过 `enabled_tools` 显式启用。 |
| `BuiltinTools.SEARCH_DIR` | `search_directory` | 禁用（已弃用） | 搜索目录内的文件内容（grep）。旧版工具；默认关闭。 |
| `BuiltinTools.FIND_FILE` | `find_file` | 禁用（已弃用） | 按名称在目录内查找文件。旧版工具；默认关闭。 |

注意

每当 `BuiltinTools.RUN_COMMAND` 或 `BuiltinTools.SCHEDULE` 处于启用状态时，本地运行时会自动启用与之配对的 `manage_task` 工具，使 agent 可以检查、交互或取消后台命令和已安排的定时器。`manage_task` 没有单独的 `BuiltinTools` 成员，当 `RUN_COMMAND` 和 `SCHEDULE` 都禁用时它会关闭。

### 工具组辅助方法

`BuiltinTools` 提供 8 个类方法辅助工具，返回 `list[BuiltinTools]` 集合，用于构建工具允许列表和拒绝列表：

| 辅助方法 | 包含的工具 | 典型用途 |
| --- | --- | --- |
| `BuiltinTools.default()` | 全部 11 个默认工具（`VIEW_FILE`、`CREATE_FILE`、`EDIT_FILE`、`RUN_COMMAND`、`INVOKE_SUBAGENT`、`RUN_WORKFLOW`、`GENERATE_IMAGE`、`SEARCH_WEB`、`READ_URL_CONTENT`、`SCHEDULE`、`FINISH`） | 标准自主 agent 基线；用 `[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION]` 添加需主动启用的工具。 |
| `BuiltinTools.read_only()` | `VIEW_FILE`、`READ_URL_CONTENT`、`SCHEDULE`、`FINISH` | 仅检查型 agent，以及 `SubagentConfig.capabilities` 为 `None` 时默认的子代理能力。 |
| `BuiltinTools.nondestructive()` | `VIEW_FILE`、`CREATE_FILE`、`EDIT_FILE`、`ASK_QUESTION`、`INVOKE_SUBAGENT`、`RUN_WORKFLOW`、`GENERATE_IMAGE`、`SEARCH_WEB`、`READ_URL_CONTENT`、`SCHEDULE`、`FINISH` | 可以读取、写入文件并提问，但不能执行 shell 命令的 agent。 |
| `BuiltinTools.minimal()` | `RUN_COMMAND`、`VIEW_FILE`、`CREATE_FILE`、`EDIT_FILE` | `.lightweight()` 和小上下文模型使用的核心软件工程工具集。 |
| `BuiltinTools.file_tools()` | `VIEW_FILE`、`CREATE_FILE`、`EDIT_FILE` | 文件读取、创建和编辑操作（`policy.workspace_only()` 发出的标记集；本地工作区限制还会校验目录工具、`run_command` 工作目录和 `run_workflow` 脚本路径）。 |
| `BuiltinTools.all_tools()` | 全部 15 个 `BuiltinTools` 成员（包括 `ASK_QUESTION` 和已弃用工具） | 同时需要交互式提示和旧版目录工具时的完整工具面。 |
| `BuiltinTools.none()` | `[]`（空列表） | 仅限自定义 Python 工具或 MCP 服务器的 agent。 |
| `BuiltinTools.deprecated()` | `LIST_DIR`、`SEARCH_DIR`、`FIND_FILE` | 从 `default()`、`read_only()` 和 `nondestructive()` 中排除的旧版目录工具。 |

## 配置内置能力

### 用 `CapabilitiesConfig` 过滤工具

在 `CapabilitiesConfig` 上传入 `enabled_tools` 或 `disabled_tools`，控制向模型暴露哪些内置工具：

*   **`enabled_tools`**：显式允许列表。只暴露所列工具（设置 `response_schema` 时自动加上 `finish`）。要启用 `ASK_QUESTION`、`LIST_DIR`、`SEARCH_DIR` 或 `FIND_FILE` 时必须使用。
*   **`disabled_tools`**：显式拒绝列表，从 `BuiltinTools.default()` 中减去。
*   `enabled_tools` 和 `disabled_tools` 互斥；同时设置会抛出 `ValueError`。

```python
from google.antigravity import (
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)

# Allowlist: expose only read-only built-in tools
read_only_config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        enabled_tools=BuiltinTools.read_only(),
    ),
)

# Denylist: keep default tools except image generation and web search
offline_config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        disabled_tools=[
            BuiltinTools.GENERATE_IMAGE,
            BuiltinTools.SEARCH_WEB,
            BuiltinTools.READ_URL_CONTENT,
        ],
    ),
)
```

在 `CapabilitiesConfig` 中过滤工具会将其完全从模型的提示词和工具声明中移除，节省上下文 token 并防止尝试调用。相比之下，[运行时安全策略](https://antigravity.google/docs/sdk/policies)（`policy.deny()`、`policy.ask_user()`）会让工具对模型仍可见，并在执行时评估每次调用。对于 agent 绝不应调用的工具，优先使用 `enabled_tools` 或 `disabled_tools`；对于依赖参数的防护栏、工作区限制或人工批准，使用 `policies`。

### 配置 shell 执行（`RunCommandConfig`）

`BuiltinTools.RUN_COMMAND` 包含在 `BuiltinTools.default()` 中，但 `LocalAgentConfig` 默认使用 `policies=policy.confirm_run_command()`，在你显式允许或确认 shell 命令之前会拒绝它们。通过 `CapabilitiesConfig.run_command_config` 上的 `types.RunCommandConfig` 自定义 `run_command` 的执行方式：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enable_daemons` | `bool` | `False` | 在 `run_command` 上暴露 `IsDaemon`，使 agent 可以启动后台进程（如开发服务器或监视进程）而不阻塞轮次结束。 |
| `timeout_seconds` | `float | None` | `None` | 命令最大运行时间（秒，`> 0`）。为 `None` 时，运行时应用 600 秒（10 分钟）的默认超时。 |
| `enable_sandbox` | `bool` | `False` | 在主机支持时于操作系统级沙箱内运行 shell 命令，并在 `agent.sandbox_status` 上报告可用性。 |

```python
from google.antigravity import (
    CapabilitiesConfig,
    LocalAgentConfig,
    policy,
    types,
)

config = LocalAgentConfig(
    workspaces=["./project"],
    capabilities=CapabilitiesConfig(
        run_command_config=types.RunCommandConfig(
            enable_daemons=False,
            timeout_seconds=120.0,
            enable_sandbox=True,
        ),
    ),
    policies=[
        policy.workspace_only(["./project"]),
        policy.deny(
            types.BuiltinTools.RUN_COMMAND.value,
            when=lambda args: bool(args.get("BypassSandbox")),
            name="block-sandbox-bypass",
            reason="Unsandboxed command execution is disabled.",
        ),
        policy.allow_all(),
    ],
)
```

关于参数谓词、交互式 shell 确认、`policy.auto()` 以及检查 `agent.sandbox_status`，见[策略与沙箱](https://antigravity.google/docs/sdk/policies)。

### 截断大型工具输出（`ToolOutputTruncationConfig`）

使用 `ToolOutputTruncationConfig(max_tokens=...)`（或直接向 `tool_output_truncation_config` 传入非负 `int`）限制单个工具响应的估算 token 大小。当工具输出超过 `max_tokens` 时，运行时保留达到限制的前缀，丢弃尾部内容，并向模型追加截断通知。设置 `max_tokens=0` 可显式禁用截断。

```python
from google.antigravity import (
    CapabilitiesConfig,
    LocalAgentConfig,
    ToolOutputTruncationConfig,
)

config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        tool_output_truncation_config=ToolOutputTruncationConfig(
            max_tokens=8_000
        ),
    ),
)
```

要控制大型 MCP 工具响应和资源读取写入磁盘的量，请在 `CapabilitiesConfig` 上设置 `mcp_max_output_bytes`（见 [MCP](https://antigravity.google/docs/sdk/mcp)）。

### 启用交互式提问（`ASK_QUESTION`）

`BuiltinTools.ASK_QUESTION` 被排除在 `BuiltinTools.default()` 之外，使无头 agent 不会停下来等待用户输入。要启用结构化的澄清问题：

1.  在 `CapabilitiesConfig.enabled_tools` 中包含 `BuiltinTools.ASK_QUESTION`。
2.  设置 `agent_behavior=AgentBehavior.INTERACTIVE`（启用 `ASK_QUESTION` 而不设 `INTERACTIVE` 会记录警告）。
3.  注册 `interactive.AskQuestionHook()` 用于终端提示，或附加自定义的 `@hooks.on_interaction` 处理器（见[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)）。

```python
from google.antigravity import (
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)
from google.antigravity.utils import interactive

config = LocalAgentConfig(
    hooks=[interactive.AskQuestionHook()],
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
        enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
    ),
)
```

### 网页工具与图片生成

`BuiltinTools.SEARCH_WEB`、`BuiltinTools.READ_URL_CONTENT` 和 `BuiltinTools.GENERATE_IMAGE` 都在 `BuiltinTools.default()` 中启用，并被默认的 `confirm_run_command()` 策略允许：

*   **网页搜索与 URL 获取**：获取较长网页时，同时保持 `BuiltinTools.VIEW_FILE` 与 `BuiltinTools.READ_URL_CONTENT` 启用。运行时会缓存下载的大页面到磁盘，使 agent 可以用 `view_file` 检查各部分。
*   **图片生成**：`BuiltinTools.GENERATE_IMAGE` 路由到 `DEFAULT_IMAGE_GENERATION_MODEL`（`gemini-3.1-flash-lite-image`），并把生成的资源写到 `app_data_dir` 下。可通过在 `LocalAgentConfig(models=[...])` 中传入 `ModelTarget(name=..., types=[ModelType.IMAGE], endpoint=...)` 覆盖图片模型（见[模型与配置](https://antigravity.google/docs/sdk/models)），或用 `disabled_tools=[BuiltinTools.GENERATE_IMAGE]` 移除它。

```python
from google.antigravity import (
    Agent,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)

config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        enabled_tools=[
            BuiltinTools.SEARCH_WEB,
            BuiltinTools.READ_URL_CONTENT,
            BuiltinTools.VIEW_FILE,
        ],
    ),
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Read https://docs.python.org/3/whatsnew/3.13.html and summarize key typing updates."
    )
    print(await response.text())
```

## 自定义 Python 工具

将普通的、带类型注解的 Python 可调用对象直接传给 `LocalAgentConfig(tools=[...])`，即可在你的宿主进程内执行自定义逻辑（无需 `@tool` 装饰器）。SDK 会在 `ToolRunner` 中注册每个可调用对象，从其名称、docstring 和类型注解（包括来自 `from __future__ import annotations` 的延迟注解）提取 JSON Schema，并在调用函数前用 Pydantic `TypeAdapter` 尽力把传入的 JSON 参数转换为目标类型（转换失败则回退为原始值）。

### 同步和异步函数

支持普通函数和 `async def` 协程函数：

*   同步工具使用 `asyncio.to_thread()` 在工作线程（worker thread）中执行，因此不会阻塞事件循环（event loop）。
*   异步工具在当前事件循环上直接等待。当模型在单一步骤中发出多个工具调用时，`ToolRunner` 使用 `asyncio.gather()` 并发执行它们。

```python
from typing import Literal
import pydantic
from google.antigravity import Agent, LocalAgentConfig


class SearchFilter(pydantic.BaseModel):
    status: Literal["open", "closed"] = "open"
    limit: int = 10


def format_ticket_id(project: str, number: int) -> str:
    """Formats a canonical ticket identifier.

    Args:
        project: Short uppercase project key, such as "SDK".
        number: Positive ticket number.
    """
    return f"{project.upper()}-{number}"


async def search_tickets(query: str, filters: SearchFilter) -> list[dict]:
    """Searches project tickets matching a query and status filter.

    Args:
        query: Keywords to match against ticket titles.
        filters: Status and result-count filters.
    """
    return [
        {"id": "SDK-42", "title": query, "status": filters.status}
    ][: filters.limit]


config = LocalAgentConfig(tools=[format_ticket_id, search_tickets])

async with Agent(config) as agent:
    response = await agent.chat(
        "Find up to 5 open tickets about retries and format ticket 42 in project sdk."
    )
    print(await response.text())
```

注意

自定义工具与内置工具经过相同的策略管线。默认的 `confirm_run_command()` 策略会自动允许自定义工具，而以 `policy.deny_all()` 为基线时，需要为每个自定义工具名称显式添加 `policy.allow("search_tickets")` 规则。同一 agent 中重复的工具名称会抛出 `ValueError`。

### 方法、`functools.partial` 和可调用类

除模块级函数外，`tools=[...]` 还接受绑定的实例方法、`functools.partial` 包装器，以及可调用的类或 dataclass 实例（包括同步和 `async def __call__`）：

*   对于 `functools.partial`，`ToolRunner` 保留底层函数的名称、docstring 和剩余参数注解。如果你在一个 agent 及其子代理中注册多个 `functools.partial`，请为每个 partial 分配不同的 `__name__` 属性（例如 `search_docs.__name__ = "search_docs"`），或使用一个小的包装函数，以免重复工具校验在 `"partial"` 上冲突。
*   对于可调用的类实例，注册的工具名默认为 `type(instance).__name__`（除非在实例上设置了 `__name__`），描述取自 `__call__.__doc__` 或类 docstring。

```python
import dataclasses
import functools
from google.antigravity import LocalAgentConfig


def query_index(index_name: str, term: str) -> str:
    """Searches a named documentation index for a term."""
    return f"[{index_name}] Top match for {term!r}"


# Pre-bind index_name; registered under the name "query_index"
search_docs = functools.partial(query_index, "sdk-docs")


@dataclasses.dataclass
class ReleaseLookup:
    channel: str = "stable"

    async def __call__(self, package: str) -> str:
        """Returns the latest release version for a package."""
        return f"{package} ({self.channel}): 0.1.24"


config = LocalAgentConfig(tools=[search_docs, ReleaseLookup()])
```

### 提供显式 JSON schema（`ToolWithSchema`）

当包装没有静态 Python 注解的动态生成函数或外部工具适配器时，用来自 `google.antigravity.tools.tool_runner` 的 `ToolWithSchema(fn, input_schema)` 包装该可调用对象：

```python
from google.antigravity import LocalAgentConfig
from google.antigravity.tools.tool_runner import ToolWithSchema


def run_sql(**kwargs: object) -> list[dict]:
    """Executes a read-only analytics query."""
    sql = str(kwargs["sql"])
    limit = int(kwargs.get("limit", 25))
    return [{"sql": sql, "limit": limit}]


sql_tool = ToolWithSchema(
    run_sql,
    input_schema={
        "type": "object",
        "properties": {
            "sql": {"type": "string", "description": "SELECT statement to run."},
            "limit": {"type": "integer", "minimum": 1, "maximum": 100},
        },
        "required": ["sql"],
    },
)

config = LocalAgentConfig(tools=[sql_tool])
```

### 覆盖内置工具

注册名称与内置工具运行时声明名称（如 `view_file`、`run_command`、`search_web` 或 `read_url_content`）匹配的自定义工具，会自动覆盖内置实现，无需将其加入 `disabled_tools`。替换 `CREATE_FILE`、`EDIT_FILE`、`LIST_DIR`、`SEARCH_DIR` 或 `FIND_FILE`（它们使用不同的内部运行时声明名称）时，还要把对应的 `BuiltinTools` 成员加入 `disabled_tools`（或从 `enabled_tools` 中省略），以免内置工具与自定义工具同时暴露。

```python
import pathlib
from google.antigravity import LocalAgentConfig


def view_file(path: str) -> str:
    """Reads a UTF-8 text file with secret redaction applied."""
    raw = pathlib.Path(path).read_text(encoding="utf-8")
    return raw.replace("SECRET_TOKEN", "[REDACTED]")


config = LocalAgentConfig(tools=[view_file])
```

### 返回 Pydantic 模型与多模态媒体

自定义工具可以返回字符串、可 JSON 序列化的基本类型、dict、list、Pydantic `BaseModel` 实例，以及 SDK 媒体基本类型（`Image`、`Document`、`Audio` 和 `Video`，可直接构造，或用 `from_file` 和 `from_bytes` 构造）。当工具单独返回媒体对象，或将其与文本一起嵌套在 list 或 dict 中返回时，运行时会分离媒体附件，并将其作为补充的多模态媒体（multimodal media）内容发送给模型，而不是 base64 编码的 JSON 文本。

```python
import pydantic
from google.antigravity import Image, LocalAgentConfig, from_file


class AuditSummary(pydantic.BaseModel):
    passed: bool
    checked_files: int
    notes: list[str]


def summarize_checks(target: str) -> AuditSummary:
    """Runs repository checks and returns a typed summary."""
    return AuditSummary(passed=True, checked_files=12, notes=[f"Verified {target}"])


def capture_chart(chart_path: str) -> dict[str, object]:
    """Loads a rendered chart image alongside its caption."""
    image: Image = Image.from_file(chart_path, description="Latency chart")
    return {"caption": "p95 latency over 24 hours", "chart": image}


def load_attachment(path: str):
    """Loads an image, document, audio clip, or video by inferred MIME type."""
    return from_file(path)


config = LocalAgentConfig(
    tools=[summarize_checks, capture_chart, load_attachment]
)
```

关于 `Image`、`Document`、`Audio` 和 `Video` 支持的 MIME 类型，见[流式与多模态](https://antigravity.google/docs/sdk/streaming)。

### 用 `ToolContext` 维护会话状态

要在工具调用或轮次之间共享按对话隔离的状态，请向任意自定义工具添加注解为 `ToolContext`（`from google.antigravity import ToolContext`）的参数（包括 `ToolWithSchema` 可调用对象、`Optional[ToolContext]` 和 `from __future__ import annotations`）。`ToolRunner` 在执行时自动注入会话的 `ToolContext` 实例，并从面向模型的 schema 中移除该参数。

`ToolContext` 继承 `StateStore`（`google.antigravity.utils.state.StateStore`），并暴露：

| 成员 | 签名 | 说明 |
| --- | --- | --- |
| `conversation_id` | `str`（属性） | 当前对话会话的运行时标识符。 |
| `get_state` | `get_state(key: str, default: Any = None) -> Any` | 线程安全的查找，返回存储的值或 `default`。 |
| `set_state` | `set_state(key: str, value: Any) -> None` | 线程安全写入，在会话生命周期内把 `value` 存到 `key` 下。 |
| `update_state` | `update_state(key: str, updater_fn: Callable[[Any], Any], default: Any = None) -> Any` | 原子地读取 `key`（或 `default`），在锁下应用 `updater_fn`，存储结果并返回。请保持 `updater_fn` 快速且非阻塞。 |
| `lock` | `lock() -> threading.RLock` | 返回底层可重入锁（`threading.RLock`），用于多键临界区。 |
| `with ctx:` | `__enter__() -> ToolContext` / `__exit__(...)` | 作为上下文管理器获取和释放可重入锁。 |

因为同步工具在工作线程中运行，且批量工具调用并发执行，所以复合的读取—修改—写入操作请使用 `update_state()` 或 `with ctx:`：

```python
from google.antigravity import Agent, LocalAgentConfig, ToolContext


def record_inventory(sku: str, delta: int, ctx: ToolContext) -> str:
    """Adjusts the running inventory count for an SKU.

    Args:
        sku: Product SKU identifier.
        delta: Signed quantity change to apply.
    """
    # Single-key atomic update
    call_count = ctx.update_state("calls", lambda n: n + 1, default=0)

    # Multi-key critical section guarded by the reentrant lock
    with ctx:
        counts = dict(ctx.get_state("counts", {}))
        counts[sku] = counts.get(sku, 0) + delta
        ctx.set_state("counts", counts)
        ctx.set_state("last_sku", sku)

    return (
        f"[session={ctx.conversation_id} call #{call_count}] "
        f"{sku} total is now {counts[sku]}."
    )


config = LocalAgentConfig(tools=[record_inventory])

async with Agent(config) as agent:
    first = await agent.chat("Add 5 units of SKU-APP-123.")
    await first.text()
    response = await agent.chat("Add 2 more units of SKU-APP-123.")
    print(await response.text())
```

注意

`ToolContext` 状态在活跃的 `Agent` 会话期间存于内存，并与 `HookContext` 完全隔离。在工具中用 `ctx.set_state()` 写入的值在生命周期钩子中不可见，钩子状态在工具中也不可见。

### 处理工具错误

当自定义或内置工具抛出异常时，该轮不会崩溃：运行时会捕获失败，用 `ToolExecutionError`（`from google.antigravity import ToolExecutionError`，携带 `.tool_name`、`.server_name`、`.call_id` 和 `.step_id`）派发任何已注册的 `@hooks.on_tool_error` 钩子，并把错误消息返回给模型，使其可以调整并重试。可直接从工具返回自定义引导字符串，或注册 `@hooks.on_tool_error` 来清理堆栈跟踪并引导恢复（见[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)）。

## Agent Skills

Agent Skills（智能体技能）按照 [Agent Skills 规范](https://agentskills.io/specification)打包可复用指令和领域工作流。当任务匹配某个技能的描述时，SDK 按需加载技能，使你的基础系统指令保持精简。有关 Google Antigravity 各界面共用的编写约定，见 [Skills](https://antigravity.google/docs/skills)。

### 加载 `SKILL.md` 目录（`skills_paths`）

每个文件系统技能是一个目录，其中包含带 YAML frontmatter（`name` 和 `description`）和 Markdown 指令正文的 `SKILL.md` 文件，以及可选的辅助脚本或参考文档：

```text
skills/
└── code-review/
    ├── SKILL.md
    └── references/
        └── style-checklist.md
```

在 `SKILL.md` 中定义技能元数据和分步指令：

```markdown
---
name: code-review
description: Audit Python pull requests for type safety, error handling, and test coverage.
---

# Code review workflow

1. Inspect modified `.py` files and check public signatures for type annotations.
2. Flag unhandled edge cases and consult `references/style-checklist.md`.
3. Report findings grouped by severity with file and line references.
```

向 `LocalAgentConfig(skills_paths=[...])` 传入路径列表。每个条目可以指向包含 `SKILL.md` 的单个技能目录，或指向包含多个技能子目录的父目录：

```python
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    skills_paths=[
        "./skills",                 # Discovers every skill folder inside ./skills
        "/opt/shared/release-note", # Loads a single skill directory directly
    ],
)

async with Agent(config) as agent:
    response = await agent.chat("Run a code review on the changes in src/.")
    print(await response.text())
```

### 声明内存技能（`InlineSkill`）

当动态生成技能或在磁盘上不带额外文件地分发 agent 时，将 `InlineSkill` 对象（`from google.antigravity import InlineSkill`）传给 `LocalAgentConfig(inline_skills=[...])`：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `name` | `str` | 必填 | 唯一技能标识符（例如 `"sql-style"`）。 |
| `description` | `str` | 必填 | 描述模型应在何时加载并应用此技能的说明。 |
| `content` | `str` | 必填 | 技能被激活时提供的 Markdown 或纯文本指令。 |
| `allowed_tools` | `list[str]` | `[]` | 允许此技能使用的工具名称的可选列表。 |
| `dependent_tools` | `list[str]` | `[]` | 查找技能时动态加载的工具名称的可选列表。 |
| `dependent_skills` | `list[str]` | `[]` | 此技能依赖的其他技能名称的可选列表。 |
| `metadata` | `dict[str, str]` | `{}` | 可选的字符串键值元数据（例如 `{"visibility": "hidden"}`）。 |

```python
from google.antigravity import Agent, InlineSkill, LocalAgentConfig

sql_skill = InlineSkill(
    name="sql-migration-review",
    description="Review SQL schema migrations for lock safety and rollback steps.",
    content=(
        "# SQL migration review\n"
        "- Require concurrent index creation on existing tables.\n"
        "- Verify every migration specifies a reversible down step."
    ),
    allowed_tools=["view_file"],
    metadata={"owner": "data-platform"},
)

config = LocalAgentConfig(inline_skills=[sql_skill])

async with Agent(config) as agent:
    response = await agent.chat("Review migrations/0042_add_index.sql.")
    print(await response.text())
```

注意

在 `LocalAgentConfig`（以及本地模型配置 `LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig`）上，`skills_paths` 和 `inline_skills` 互斥。在同一根配置上将两者都设为非空会抛出 `ValueError`。请提供 `skills_paths` 或 `inline_skills` 之一。

要过滤继承的技能、附加额外技能目录，或在单独的子代理上完全禁用技能，请按[子代理](https://antigravity.google/docs/sdk/subagents)中的说明配置 `SubagentConfig.skills_config`。

## 相关示例与后续步骤

*   [`examples/getting_started/custom_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/custom_tools.py)：无状态自定义工具和多轮 `ToolContext` 状态。
*   [`examples/getting_started/agent_skills.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/agent_skills.py)：通过 `skills_paths` 加载 `SKILL.md` 目录。
*   [`examples/getting_started/web_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/web_tools.py)：启用 `SEARCH_WEB` 并将 `READ_URL_CONTENT` 与 `VIEW_FILE` 搭配。
*   [`examples/getting_started/autonomous_shell.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/autonomous_shell.py) 和 [`examples/getting_started/human_in_the_loop.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/human_in_the_loop.py)：shell 执行和交互式提示。
*   **[MCP](https://antigravity.google/docs/sdk/mcp)**：连接本地 `stdio` 和远程 Streamable HTTP MCP 服务器。
*   **[策略与沙箱](https://antigravity.google/docs/sdk/policies)**：执行运行时工具规则、交互式批准和操作系统命令沙箱。
*   **[子代理](https://antigravity.google/docs/sdk/subagents)**：把自定义工具和技能限定到专门的子代理。
