---
title: "SDK 接入 MCP 服务器"
linkTitle: "SDK MCP"
date: 2026-12-15
originalTitle: "MCP"
sourceUrl: "https://antigravity.google/docs/sdk/mcp/"
altUrls: ["https://antigravity.google/docs/sdk/mcp.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：SDK 仅通过 Python 的 `mcp_servers=[...]` 配置 MCP 服务器，支持 `types.McpStdioServer`（`type="stdio"`）和 `types.McpStreamableHttpServer`（`type="http"`），不提供独立 SSE 服务器配置类，也不自动加载工作区的 `mcp_config.json`。默认按需懒加载工具模式，将工具模式写入 `<app_data_dir>/mcp/<server>/<tool>.json`，可设置 `force_all_tools_eager=True` 改为首轮全部加载。MCP 工具调用或资源读取超过 10240 字节（10 KiB）时，运行时会写入磁盘而非全部内联到上下文；可用 `CapabilitiesConfig.mcp_max_output_bytes` 调高上限，最大为 2**31 - 1。`timeout_seconds` 默认 300 秒，用于连接和列出工具的超时。

**保留理由**：说明 SDK 中 MCP 的两种传输、懒加载与急切加载切换、大输出落盘门槛和策略强制等实现细节，是产品 MCP 文档之外的编程接口约束。

---

MCP

将外部[模型上下文协议（Model Context Protocol, MCP）](https://modelcontextprotocol.io/)服务器连接到你的 Antigravity SDK 智能体，与内置工具和自定义 Python 函数一起使用。将一个或多个 `types.McpStdioServer` 或 `types.McpStreamableHttpServer` 条目传入 `LocalAgentConfig`（或本地模型配置 `LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig`）上的 `mcp_servers=[...]`。

注意

SDK 仅通过 Python 中的 `mcp_servers=[...]` 配置 MCP 服务器，并支持两种传输类：`types.McpStdioServer`（`type="stdio"`）和 `types.McpStreamableHttpServer`（`type="http"`）。它不提供单独的 SSE 服务器配置类，也不会自动加载工作区中的 `mcp_config.json` 文件。关于 Antigravity App、CLI 和 IDE 扩展中的 MCP 设置，请参阅产品的 [MCP 指南](https://antigravity.google/docs/mcp)。

## 连接 MCP 服务器

两个 MCP 配置类都从 `google.antigravity.types` 导出（定义为 `types.BaseMcpServerConfig` 的子类，联合类型别名为 `types.McpServerConfig = McpStdioServer | McpStreamableHttpServer`）。每个服务器都需要一个唯一的 `name`，匹配 `^[a-zA-Z0-9_-]+$`（仅字母、数字、下划线和连字符）。

### 本地 `stdio` 服务器（`McpStdioServer`）

当运行时应当生成并管理本地 MCP 服务器子进程并通过标准输入和输出通信时，请使用 `types.McpStdioServer`。`env` 中的环境变量会合并到所生成子进程的环境中，当 `async with Agent(config)` 会话退出时，子进程会自动关闭。

```python
import asyncio
import os
from google.antigravity import Agent, LocalAgentConfig, types

sqlite_server = types.McpStdioServer(
    name="sqlite_explorer",
    command="npx",
    args=["-y", "@example/sqlite-mcp-server"],
    env={"SQLITE_DB_PATH": os.path.abspath("./data/app.db")},
    timeout_seconds=30,
)

config = LocalAgentConfig(mcp_servers=[sqlite_server])


async def main() -> None:
    async with Agent(config) as agent:
        response = await agent.chat(
            "List the tables in the database and count active users."
        )
        print(await response.text())


if __name__ == "__main__":
    asyncio.run(main())
```

### 远程可流式 HTTP 服务器（`McpStreamableHttpServer`）

使用 `types.McpStreamableHttpServer` 通过可流式传输的 HTTP（Streamable HTTP）连接托管或本回环（loopback）的 MCP 服务。在 `headers` 中传入持有者令牌（bearer tokens）、API key 或自定义路由元数据，并用 `timeout_seconds` 限制服务器连接和工具列表等待的时间：

```python
import os
from google.antigravity import Agent, LocalAgentConfig, types

issue_tracker = types.McpStreamableHttpServer(
    name="issue-tracker",
    url="https://mcp.example.com/mcp",
    headers={
        "Authorization": f"Bearer {os.environ['ISSUE_TRACKER_TOKEN']}",
        "X-Client-Env": "production",
    },
    timeout_seconds=20,
)

config = LocalAgentConfig(mcp_servers=[issue_tracker])

async with Agent(config) as agent:
    response = await agent.chat("Summarize open P1 issues assigned to the SDK team.")
    print(await response.text())
```

只要每个服务器的 `name` 不同，你可以在同一个 `mcp_servers` 列表中组合多个 `McpStdioServer` 和 `McpStreamableHttpServer` 条目。

## 配置参考

### `types.McpStdioServer`

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `name` | `str` | 必填 | 唯一服务器标识符，匹配 `^[a-zA-Z0-9_-]+$`。 |
| `command` | `str` | 必填 | 用于启动子进程的可执行文件路径或命令名。 |
| `args` | `list[str]` | `[]` | 传给 `command` 的命令行参数。 |
| `env` | `dict[str, str] | None` | `None` | 合并到所生成子进程环境中的环境变量。 |
| `type` | `Literal["stdio"]` | `"stdio"` | 传输类型判别字段（固定为 `"stdio"`）。 |
| `timeout_seconds` | `int | None` | `None` | 连接服务器和列出其工具的可选超时秒数（为 `None` 时默认为 `300` 秒）。 |
| `enabled_tools` | `list[str] | None` | `None` | 要从该服务器暴露的工具名称显式允许列表。与 `disabled_tools` 互斥。 |
| `disabled_tools` | `list[str] | None` | `None` | 要从该服务器隐藏的工具名称显式拒绝列表。与 `enabled_tools` 互斥。 |
| `force_all_tools_eager` | `bool` | `False` | 为 `True` 时，将该服务器的所有活动工具声明急切加载到模型提示词中，而不是为按需加载编写逐工具的 schema。 |

### `types.McpStreamableHttpServer`

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `name` | `str` | 必填 | 唯一服务器标识符，匹配 `^[a-zA-Z0-9_-]+$`。 |
| `url` | `str` | 必填 | 可流式 HTTP 端点 URL（例如 `"https://example.com/mcp"`）。 |
| `headers` | `dict[str, str] | None` | `None` | 随连接请求发送的可选 HTTP 头（例如 `Authorization`）。 |
| `timeout` | `float` | `30.0` | HTTP 请求超时秒数（本地智能体配置不会转发此项；请改设 `timeout_seconds`）。 |
| `sse_read_timeout` | `float` | `300.0` | SSE 响应流的最大空闲等待秒数（本地智能体配置不会转发此项；请改设 `timeout_seconds`）。 |
| `terminate_on_close` | `bool` | `True` | 关闭时终止会话的标志（本地智能体配置不会转发此项）。 |
| `type` | `Literal["http"]` | `"http"` | 传输类型判别字段（固定为 `"http"`）。 |
| `timeout_seconds` | `int | None` | `None` | 连接服务器和列出其工具的可选超时秒数（为 `None` 时默认为 `300` 秒）。 |
| `enabled_tools` | `list[str] | None` | `None` | 要从该服务器暴露的工具名称显式允许列表。与 `disabled_tools` 互斥。 |
| `disabled_tools` | `list[str] | None` | `None` | 要从该服务器隐藏的工具名称显式拒绝列表。与 `enabled_tools` 互斥。 |
| `force_all_tools_eager` | `bool` | `False` | 为 `True` 时，将该服务器的所有活动工具声明急切加载到模型提示词中，而不是为按需加载编写逐工具的 schema。 |

## 过滤工具并控制加载

### 允许或拒绝服务器工具

默认情况下，MCP 服务器声明的所有工具都会暴露给智能体。为了减少上下文开销或在模型看到之前移除破坏性操作，请在服务器配置上设置 `enabled_tools` 或 `disabled_tools` 之一（同时设置两者会引发 `ValueError`）：

```python
from google.antigravity import types

# Expose only read operations from a broad repository server
repo_reader = types.McpStreamableHttpServer(
    name="repo_mcp",
    url="https://repo-mcp.example.com/mcp",
    enabled_tools=["get_file", "search_code", "list_commits"],
)

# Expose all tools except destructive operations on a local server
db_server = types.McpStdioServer(
    name="analytics_db",
    command="python3",
    args=["analytics_mcp.py"],
    disabled_tools=["drop_table", "truncate_table"],
)
```

### 懒加载 schema 与急切加载（`force_all_tools_eager`）

默认情况下（`force_all_tools_eager=False`），运行时会在提示词中列出活动的 MCP 工具名称，将每个工具的 JSON Schema 写入 `<app_data_dir>/mcp/<server>/<tool>.json` 以便用 `view_file` 按需读取，并通过 `call_mcp_tool` 分派懒调用（策略和钩子仍会将其视为未包装的 `name="<tool>"`、`server_name="<server>"`），从而避免庞大的工具目录使每一轮都变得臃肿。当服务器暴露的是一个小而聚焦的工具集、你希望在第 1 轮就完成绑定时，或者当 `BuiltinTools.VIEW_FILE` 被禁用（或被 `policy.deny_all()` 阻止）、使用了 `agent_behavior=AgentBehavior.MINIMAL`、或 `CustomSystemInstructions` 替换了默认提示词时，请设置 `force_all_tools_eager=True`：

```python
from google.antigravity import types

fast_lookup = types.McpStreamableHttpServer(
    name="feature_flags",
    url="https://flags.example.com/mcp",
    enabled_tools=["get_flag", "list_flags"],
    force_all_tools_eager=True,
)
```

### 控制大型 MCP 输出的溢出（`mcp_max_output_bytes`）

当一次 MCP 工具调用或资源读取返回超过 `10240` 字节（`10` KiB）时，运行时会将载荷写入磁盘上的文件，而不是将整个响应内联到对话上下文中。当 MCP 服务器返回较大的结构化响应且你希望它们保持内联时，请调高 `CapabilitiesConfig` 上的 `mcp_max_output_bytes`（最大为 `2**31 - 1` 的正整数），尤其是在你禁用了 `BuiltinTools.VIEW_FILE` 的情况下（禁用 `VIEW_FILE` 时应配合 `force_all_tools_eager=True`）：

```python
from google.antigravity import CapabilitiesConfig, LocalAgentConfig, types

config = LocalAgentConfig(
    mcp_servers=[
        types.McpStreamableHttpServer(
            name="docs_index",
            url="https://docs-mcp.example.com/mcp",
            force_all_tools_eager=True,
        )
    ],
    capabilities=CapabilitiesConfig(
        mcp_max_output_bytes=65_536,  # Inline MCP outputs up to 64 KiB
    ),
)
```

## 对 MCP 工具强制执行安全策略

`LocalAgentConfig` 默认为 `policies=policy.confirm_run_command()`，它会门控 `run_command` 并允许 MCP 工具调用。对于生产环境的智能体，请传入来自 `google.antigravity.policy`（或 `google.antigravity.hooks.policy`）的显式声明式策略。

策略构建器 `policy.allow()`、`policy.deny()` 和 `policy.ask_user()` 可直接接受任何 `McpStdioServer` 或 `McpStreamableHttpServer` 对象，外加可选的 `mcp_tools` 工具名称序列（`list[str]`，不能是裸 `str`）：

*   省略 `mcp_tools` 会创建服务器范围的通配规则（`"<server>/*"`）。
*   传入 `mcp_tools=["tool_a", "tool_b"]` 会创建特定的逐工具规则（`"<server>/tool_a"`、`"<server>/tool_b"`），其优先级高于服务器范围和全局通配规则。
*   你还可以附加 `when=` 谓词（检查 `args: dict`、Pydantic 模型或 `types.ToolCall`，其中 `call.server_name` 标识 MCP 服务器），以及在 `policy.deny()` 和 `policy.ask_user()` 上附加 `reason=` 消息。`LocalAgentConfig` 会自动展平嵌套的策略列表。

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig, policy, types


async def confirm_mutation(call: types.ToolCall) -> bool:
    answer = await asyncio.to_thread(
        input,
        f"Allow {call.server_name}/{call.name} with {call.args}? [y/N]: ",
    )
    return answer.strip().lower() == "y"


db_server = types.McpStdioServer(
    name="billing_db",
    command="python3",
    args=["billing_mcp.py"],
    # Eagerly load schemas since policy.deny_all() blocks view_file
    force_all_tools_eager=True,
)

config = LocalAgentConfig(
    mcp_servers=[db_server],
    policies=[
        policy.deny_all(),
        # Allow all tools on billing_db unless a more specific rule matches
        policy.allow(db_server),
        # Require confirmation for write queries
        policy.ask_user(
            db_server,
            ["update_invoice", "issue_refund"],
            handler=confirm_mutation,
        ),
        # Unconditionally block schema changes (specific deny beats server allow)
        policy.deny(
            db_server,
            ["drop_table"],
            reason="Schema deletion is blocked in this environment.",
        ),
    ],
)

async with Agent(config) as agent:
    response = await agent.chat("Look up unpaid invoices from this week.")
    print(await response.text())
```

警告

只要 `mcp_servers` 非空，`Agent` 启动守卫就会以 `ValueError` 拒绝显式为空的 `policies=[]`，除非你也注册了 `PreToolCallDecideHook`（即使所有内置工具都是只读的或已禁用）。请保留一个策略列表，例如 `[policy.deny_all(), policy.allow(server, [...])]` 或 `[policy.allow_all()]`。

关于完整的 9 级策略优先级规则、参数谓词和 `policy.auto()`，请参阅[策略与沙箱](https://antigravity.google/docs/sdk/policies)。

## 处理 MCP 错误并检查调用

*   **运行时工具错误**：当 MCP 工具在执行期间返回错误或超时时，运行时会用 `ToolExecutionError` 调用任何已注册的 `@hooks.on_tool_error` 钩子，其 `.tool_name` 是 MCP 工具名称，`.server_name` 与配置的服务器 `name` 匹配。返回非空字符串会替换发回模型的错误文本；返回 `None` 则保留默认消息。
*   **审计 MCP 调用**：在 `@hooks.pre_tool_call_decide` 和 `@hooks.post_tool_call` 中，检查 `call.server_name` 和 `result.server_name` 以区分 MCP 调用与内置工具和自定义 Python 工具（非 MCP 工具的 `server_name` 为 `None`）。
*   **启动与传输失败**：无法访问的 HTTP 端点、错误的命令或缓慢的初始化，在服务器于第一轮初始化时会快速失败，表现为 `AntigravityExecutionError`（可设置 `timeout_seconds` 以降低默认的 300 秒启动和工具列表超时）。请参阅[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)和[可观测性、评估与错误](https://antigravity.google/docs/sdk/observability)。

```python
from google.antigravity import ToolExecutionError, hooks


@hooks.on_tool_error
async def handle_mcp_error(err: Exception) -> str | None:
    if isinstance(err, ToolExecutionError) and err.server_name:
        return (
            f"MCP tool '{err.server_name}/{err.tool_name}' failed: {err}. "
            "Continue with cached data or report the outage to the user."
        )
    return None
```

## 相关示例与后续步骤

*   [`examples/getting_started/mcp_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/mcp_tools.py)：端到端的 `McpStdioServer`、`McpStreamableHttpServer`、`disabled_tools` 过滤以及重载的 `policy.allow` / `policy.deny` 规则。
*   **[工具与技能](https://antigravity.google/docs/sdk/tools)**：配置 `BuiltinTools`、进程内 Python 工具以及 `SKILL.md` 或 `InlineSkill` 定义。
*   **[策略与沙箱](https://antigravity.google/docs/sdk/policies)**：将 MCP 规则与工作区限制、谓词和交互式确认结合使用。
*   **[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)**：拦截、改写或审计 MCP 工具调用和错误。
