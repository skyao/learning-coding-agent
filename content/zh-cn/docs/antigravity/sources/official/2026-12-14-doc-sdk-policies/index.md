---
title: "策略与沙箱（Policies and sandboxing）"
linkTitle: "策略与沙箱"
date: 2026-12-14
originalTitle: "Policies and sandboxing"
sourceUrl: "https://antigravity.google/docs/sdk/policies/"
altUrls: ["https://antigravity.google/docs/sdk/policies.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [安全, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：SDK 通过声明式策略控制智能体可运行的工具、对敏感操作要求人工确认，并用操作系统级沙箱限制 shell 命令。LocalAgentConfig、LiteRTAgentConfig 和 LocalOpenAIAgentConfig 默认使用 policy.confirm_run_command() 拒绝 run_command、允许其余工具，同时启用工作区路径约束并对 .env、写入 .git 等敏感操作要求确认。规则构建器 policy.allow、deny、ask_user 支持 when 谓词，可传入参数字典、Pydantic 模型或完整 ToolCall；预设包括 confirm_run_command、safe_defaults、workspace_only、deny_all、allow_all。policy.auto() 返回 AutoPolicy，对 run_command 和 read_url_content 做执行前安全评估，每个配置最多一条。策略按工具/服务器与决策的具体度分层评估，先匹配者生效，显式规则下未匹配调用按失败关闭处理。OS 级命令沙箱通过 RunCommandConfig 的 enable_sandbox（默认 False）开启，timeout_seconds 为 None 时使用默认 600 秒，并可用 agent.sandbox_status 检查沙箱可用状态。

**保留理由**：详细列出 SDK 策略规则构建器、预设、评估优先级与 OS 沙箱配置字段及失败处理方式，是其他资料页未展开的 SDK 侧安全机制。

---

策略与沙箱（Policies and sandboxing）

控制智能体可以运行哪些工具、对敏感操作要求人工确认，并用操作系统级沙箱限制 shell 命令。使用声明式策略为内置工具、自定义 Python 工具、[MCP 服务器](https://antigravity.google/docs/sdk/mcp)和[子智能体](https://antigravity.google/docs/sdk/subagents)提供运行时护栏，并将它们与 `RunCommandConfig(enable_sandbox=True)` 搭配使用以实现纵深防御。

## 默认安全姿态

`LocalAgentConfig`、`LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig` 自带保守的默认设置：

*   **默认拒绝 shell 命令**：`policies` 默认为 `policy.confirm_run_command()`，它会阻止 `run_command` 并批准所有其他已启用的工具（包括文件读取与编辑、网络工具、自定义 Python 工具、MCP 工具和子智能体）。
*   **工作区路径约束已启用**：工作区路径操作（文件和目录工具、`run_command` 工作目录以及 `run_workflow` 脚本路径）被限制在 `workspaces` 内（默认为 `[os.getcwd()]`，再加上 `app_data_dir`、配置的 `skills_paths` 和操作系统临时目录），并解析 `..` 和符号链接；工作区内的敏感文件（例如 `.env` 文件和写入 `.git`）需要确认（未提供批准处理器时，在默认 `confirm_run_command()` 下会自动拒绝）。对于 `@hooks.pre_tool_call_decide` 钩子和记录的 `Step.tool_calls`，`ToolCall.canonical_path` 也会折叠 `.` 和 `..` 段。
*   **启动安全防护**：如果写入工具或 MCP 服务器处于活动状态，而你传入空的 `policies=[]` 且未注册 `PreToolCallDecideHook`，进入 `async with Agent(config)` 时会抛出 `ValueError`。
*   **子智能体继承**：在根智能体上配置的策略也会对[子智能体](https://antigravity.google/docs/sdk/subagents)和[工作流](https://antigravity.google/docs/sdk/workflows)轨迹内做出的每一次工具调用强制执行。

### 移除工具与拒绝调用

你可以根据模型是否应该看到工具定义，在两个不同的层级限制工具：

| 机制 | 层级 | 模型可见 | 适用场景 |
| --- | --- | --- | --- |
| `CapabilitiesConfig.enabled_tools` / `disabled_tools` | 会话配置 | 否（从提示词中移除） | 智能体永远不需要的工具，节省上下文 token 并防止尝试调用。 |
| `policy.deny()` / `policy.ask_user()` | 运行时钩子求值 | 是（每次调用被拒绝或被设卡） | 对参数做条件检查、交互式确认，或返回有针对性的拒绝原因。 |

关于 `CapabilitiesConfig` 和 `BuiltinTools` 预设，参见[工具与技能](https://antigravity.google/docs/sdk/tools)。

## 导入

从顶层的 `google.antigravity.policy` 包导入策略构建器和预设：

```python
from google.antigravity import policy
```

`google.antigravity.policy` 导出 `allow`、`allow_all`、`ask_user`、`auto`、`AutoPolicy`、`confirm_run_command`、`Decision`、`deny`、`deny_all`、`Policy`、`safe_defaults` 和 `workspace_only`。

对于底层钩子接线和类型别名（`enforce`、`flatten_policies`、`Predicate` 和 `AskUserHandler`），从 `google.antigravity.hooks.policy` 导入：

```python
from google.antigravity.hooks.policy import (
    AskUserHandler,
    Predicate,
    enforce,
    flatten_policies,
)
```

将单个 `Policy` 实例或嵌套的策略列表传给 `LocalAgentConfig(policies=[...])`。SDK 会自动展平嵌套序列。

## 策略规则构建器

每条规则都会生成一个冻结的 `Policy` dataclass（`tool`、`decision`、`when`、`ask_user`、`name`、`reason`），其结果为 `Decision` 枚举（`Decision.APPROVE`、`Decision.DENY` 或 `Decision.ASK_USER`）：

| 构建器 | 签名 | 说明 |
| --- | --- | --- |
| `policy.allow` | `allow(tool, mcp_tools=None, *, when=None, name="")` | 批准匹配的调用（`Decision.APPROVE`）。对工具字符串返回 `Policy`，对 MCP 服务器配置返回 `list[Policy]`。 |
| `policy.deny` | `deny(tool, mcp_tools=None, *, when=None, name="", reason="")` | 阻止匹配的调用（`Decision.DENY`），并向模型返回 `reason`（或默认策略消息）。 |
| `policy.ask_user` | `ask_user(tool, mcp_tools=None, *, handler=None, when=None, name="", reason="")` | 在执行前提示 `handler`（`Decision.ASK_USER`）。当 `handler` 返回 `True` 时批准，返回 `False` 时拒绝（请提供非 `None` 的 `handler`；省略它在本地配置运行时自动拒绝，而在 `enforce()` 中会抛出 `ValueError`）。 |

`tool` 目标接受精确的内置工具名（例如 `types.BuiltinTools.VIEW_FILE.value` 或 `"run_command"`）、精确的自定义 Python 工具函数名、代表所有工具的 `"*"`，或 `types.BaseMcpServerConfig` 实例（用于服务器级的 `server/*` 或按工具的规则；不会解析通用 glob 或正则模式）。传入 `policies=[...]` 会替换默认的 `confirm_run_command()`；当存在显式规则但缺少全匹配通配项时，未匹配的工具调用按失败关闭（fail closed）处理（被拒绝）。

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig, policy, types

def approve_shell(tool_call: types.ToolCall, reason: str = "") -> bool:
    print(f"Confirm {tool_call.name}: {tool_call.args} ({reason})")
    return False

async def main() -> None:
    config = LocalAgentConfig(
        policies=[
            policy.deny_all(),
            policy.allow(types.BuiltinTools.VIEW_FILE.value),
            policy.allow(types.BuiltinTools.SEARCH_WEB.value),
            policy.ask_user(
                types.BuiltinTools.RUN_COMMAND.value,
                handler=approve_shell,
                name="confirm-shell",
                reason="Shell commands require explicit review.",
            ),
        ],
    )
    async with Agent(config) as agent:
        response = await agent.chat("Inspect the README in this directory.")
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

### MCP 服务器策略重载

`allow`、`deny` 和 `ask_user` 被重载为接受 MCP 服务器配置对象（`types.McpStdioServer` 或 `types.McpStreamableHttpServer`）以及可选的工具名称序列 `mcp_tools`（类型为 `list[str]` 或 `tuple[str, ...]`，不是单个字符串）：

*   省略 `mcp_tools` 会生成服务器级前缀规则（`"server_name/*"`）。
*   传入 `mcp_tools=["tool_a", "tool_b"]` 会生成特定规则（`"server_name/tool_a"`、`"server_name/tool_b"`）。

```python
from google.antigravity import LocalAgentConfig, policy, types

db_server = types.McpStdioServer(
    name="analytics_db",
    command="python3",
    args=["db_mcp_server.py"],
    force_all_tools_eager=True,  # Needed when deny_all() blocks view_file
)

config = LocalAgentConfig(
    mcp_servers=[db_server],
    policies=[
        policy.deny_all(),
        policy.allow(db_server),
        policy.deny(
            db_server,
            ["drop_table", "truncate_table"],
            reason="Destructive schema operations are blocked.",
        ),
        policy.ask_user(
            db_server,
            ["run_migration"],
            handler=my_approval_handler,
        ),
    ],
)
```

因为特定规则的优先级高于服务器前缀规则，尽管 `policy.allow(db_server)` 批准了 `analytics_db` 的其余部分，`drop_table` 仍会被拒绝，`run_migration` 仍需要确认。

### 使用 `when` 的条件谓词

传入 `when` 谓词可根据运行时调用参数来限制规则。谓词可以是同步函数或 `async` 函数，返回 `bool`，并支持三种参数风格：

1.  **参数字典（默认）**：未加注解或注解为 `dict` 时，接收 `tool_call.args` 作为 `dict[str, Any]`。
2.  **带类型的 Pydantic 模型**：用 `pydantic.BaseModel` 子类注解第一个参数，以便在检查字段之前验证并解析 `tool_call.args`。
3.  **完整的 `ToolCall`**：用 `types.ToolCall` 注解第一个参数，以检查 `name`、`args` 和 `server_name`（在本地智能体配置上，动态策略 `when` 和 `ask_user` 回调内部的 `canonical_path`、`id` 和 `step_id` 为 `None`；请直接从 `call.args` 规范化路径条目）。

```python
import os
import pydantic
from google.antigravity import LocalAgentConfig, policy, types

class RunCommandArgs(pydantic.BaseModel):
    command_line: str = pydantic.Field(
        validation_alias=pydantic.AliasChoices("command_line", "CommandLine")
    )

def blocks_destructive_rm(args: RunCommandArgs) -> bool:
    return "rm " in f"{args.command_line} "

async def touches_secret_file(call: types.ToolCall) -> bool:
    raw = (
        call.args.get("TargetFile")
        or call.args.get("AbsolutePath")
        or call.args.get("file_path")
        or call.args.get("path")
        or ""
    )
    path = os.path.normpath(str(raw)) if raw else ""
    return path.endswith((".env", ".pem", ".key"))

config = LocalAgentConfig(
    policies=[
        policy.allow(types.BuiltinTools.VIEW_FILE.value),
        policy.allow(types.BuiltinTools.EDIT_FILE.value),
        policy.allow(types.BuiltinTools.RUN_COMMAND.value),
        policy.allow(types.BuiltinTools.READ_URL_CONTENT.value),
        # Dict predicate (specific deny overrides the allow rule above)
        policy.deny(
            types.BuiltinTools.READ_URL_CONTENT.value,
            when=lambda args: "internal.example" in str(args.get("Url", "")),
            name="block-internal-urls",
        ),
        # Typed Pydantic predicate
        policy.deny(
            types.BuiltinTools.RUN_COMMAND.value,
            when=blocks_destructive_rm,
            name="block-rm",
            reason="File deletion commands are prohibited.",
        ),
        # Full ToolCall async predicate (normalizes TargetFile from call.args)
        policy.deny(
            types.BuiltinTools.EDIT_FILE.value,
            when=touches_secret_file,
            name="protect-secrets",
            reason="Credential files cannot be modified.",
        ),
    ],
)
```

失败关闭的谓词求值

如果 `when` 谓词或 `ask_user` 处理器抛出异常（包括解析意外参数时发生的 Pydantic 验证错误），策略求值会按失败关闭处理，拒绝该工具调用，而不是让它通过。

## 内置策略预设

使用内置预设函数来配置常见的安全姿态，而无需枚举每一个工具：

| 预设 | 返回值 | 行为 |
| --- | --- | --- |
| `policy.confirm_run_command(handler=None)` | `list[Policy]` | 本地智能体配置的默认值。用 `"*"` 允许所有工具，同时拒绝 `run_command`（当 `handler` 为 `None` 时）或在 `run_command` 上提示 `handler`（当提供时）。 |
| `policy.safe_defaults(handler)` | `list[Policy]` | 允许只读工具（`view_file`、`read_url_content`、`schedule`、`finish`，以及旧版 `list_directory`、`search_directory`、`find_file`），并对其他所有工具通过 `ask_user("*")` 提示 `handler`。 |
| `policy.workspace_only(workspaces)` | `list[Policy]` | 与 `policy.allow_all()` 组合时，保留原生的运行时工作区路径约束（传入 `config.workspaces`；该约束始终会在文件/目录工具、`run_command` 工作目录和 `run_workflow` 脚本上强制执行 `config.workspaces` 加上 `app_data_dir`、配置的技能路径和操作系统临时目录，并且本身不授予允许规则）。 |
| `policy.deny_all()` | `Policy` | 等价于 `deny("*", name="deny_all")`。将其与特定的 `allow()` 和 `ask_user()` 规则搭配使用，形成严格的允许列表姿态。 |
| `policy.allow_all()` | `Policy` | 等价于 `allow("*", name="allow_all")`。无需确认即可批准每一次工具调用，包括 `run_command`。 |

将 `allow_all()` 与 `workspace_only(workspaces)` 搭配使用

单独传入 `policies=[policy.allow_all()]` 除了允许 `run_command` 之外，还会禁用文件工具的自动工作区路径约束。要在允许自主工具和 shell 执行的同时，仍将 `view_file`、`create_file` 和 `edit_file` 限制在你的项目目录内，请同时组合这两个预设：

```python
workspaces = ["/abs/path/to/project"]
config = LocalAgentConfig(
    workspaces=workspaces,
    policies=[
        policy.workspace_only(workspaces),
        policy.allow_all(),
    ],
)
```

## 自动安全评估（`policy.auto`）

`policy.auto()` 返回一个 `AutoPolicy`，它会对执行与网络工具（`run_command` 和 `read_url_content`）运行工具调用前的安全评估，同时保持内置工作区路径约束有效，并且（当作为唯一策略使用时）无需提示即可允许未经评估的工作区和自定义工具：

```python
def auto(
    *,
    name: str = "auto",
    handler: AskUserHandler | None = None,
    model: str | None = None,
) -> AutoPolicy: ...
```

*   **无头模式（`handler=None`）**：被标记的工具调用会自动拒绝（`Decision.DENY`）。通过 `run_interactive_loop()` 启动时，无处理器的 `policy.auto()` 会升级为使用 `interactive.ask_user_handler` 进行提示。
*   **交互式或自定义审查（`handler=...`）**：被标记的调用会调用 `handler(tc, reason)`（`Decision.ASK_USER`），传入待处理的 `types.ToolCall` 和解释触发审查的安全风险的 `reason: str`。处理器可以是同步或异步，并接受 `(tc)` 或 `(tc, reason="")`。
*   **评估模型（`model=...`）**：可选地覆盖用于安全评估的 Gemini 模型标识符。留为 `None` 则使用运行时默认值。
*   **单规则约束**：每个配置最多包含一条 `policy.auto()` 规则；传入多个 `AutoPolicy` 规则会抛出 `ValueError`。单独使用时（`policies=[policy.auto(...)]`），原生工作区路径约束会自动保持活动，且未经评估的工具会被允许；如果将 `policy.auto()` 与其他显式规则（包括 `policy.workspace_only(workspaces)`）组合，还需包含通配回退规则，例如 `policy.allow_all()`（搭配 `policy.workspace_only(workspaces)`）或显式的 `allow()` 规则，以便未经评估的工具不会按失败关闭处理。

```python
from google.antigravity import Agent, LocalAgentConfig, policy, types
from google.antigravity.utils import interactive

workspaces = ["/abs/path/to/project"]

config = LocalAgentConfig(
    workspaces=workspaces,
    policies=[
        policy.auto(handler=interactive.ask_user_handler),
    ],
    hooks=[interactive.AskQuestionHook()],
    capabilities=types.CapabilitiesConfig(
        agent_behavior=types.AgentBehavior.INTERACTIVE,
        enabled_tools=[
            *types.BuiltinTools.default(),
            types.BuiltinTools.ASK_QUESTION,
        ],
    ),
)
```

## 策略评估优先级

无论规则在 `policies=[...]` 中出现的顺序如何，本地运行时会首先强制执行内置的工作区路径约束（除非被未搭配 `policy.workspace_only()` 的单独 `policy.allow_all()` 禁用），然后按目标具体度和安全结果对规则分组。在同一优先级层级内，规则按声明顺序求值，**第一条匹配的规则胜出**（短路求值）；当存在显式规则时，任何未匹配任何规则的调用都会被拒绝（失败关闭）：

| 优先级 | 范围 | 决策 | 示例 |
| --- | --- | --- | --- |
| 1（最高） | 具体工具或 `server/tool` | `DENY` | `policy.deny("run_command", when=...)`、`policy.deny(mcp_cfg, ["drop_table"])` |
| 2 | 具体工具或 `server/tool` | `ASK_USER` | `policy.ask_user("edit_file", handler=..., when=...)` |
| 3 | 具体工具或 `server/tool` | `APPROVE` | `policy.allow("view_file")`、`policy.allow(mcp_cfg, ["query"])` |
| 4 | MCP 服务器前缀（`server/*`） | `DENY` | `policy.deny(mcp_cfg)` |
| 5 | MCP 服务器前缀（`server/*`） | `ASK_USER` | `policy.ask_user(mcp_cfg, handler=...)` |
| 6 | MCP 服务器前缀（`server/*`） | `APPROVE` | `policy.allow(mcp_cfg)` |
| _自动_ | 被评估的执行/网络工具（`run_command`、`read_url_content`） | `DENY` / `ASK_USER` / `APPROVE` | `policy.auto(handler=...)`（在特定规则和服务器前缀规则之后运行；未经评估的工具继续进入全局通配规则，或在 `policy.auto()` 是唯一策略时被允许） |
| 7 | 全局通配（`*`） | `DENY` | `policy.deny_all()`、`policy.deny("*")` |
| 8 | 全局通配（`*`） | `ASK_USER` | `policy.ask_user("*", handler=...)` |
| 9（最低） | 全局通配（`*`） | `APPROVE` | `policy.allow_all()`、`policy.allow("*")` |

静态规则（没有 `when` 谓词且不是 `ASK_USER`）会直接在本地运行时内求值，无需任何 IPC 往返。动态规则（带有 `when`、`ask_user` 或 `AutoPolicy` 处理器的规则）会回调你的 Python 进程。

## 交互式批准与底层强制执行

### 终端确认实用工具

`google.antigravity.utils.interactive` 提供面向人机协同（human-in-the-loop）工作流的开发时终端辅助工具（会对显示的工具名和参数进行 ANSI 与控制字符净化）：

*   `await run_interactive_loop(config, agent_class=Agent)`：启动一个终端 REPL（输入 `exit`、`quit` 或按 Ctrl + C 停止），它会自动附加 `AskQuestionHook`、设置 `AgentBehavior.INTERACTIVE`（如果你希望智能体调用 `ask_question`，还需把 `BuiltinTools.ASK_QUESTION` 加入 `capabilities.enabled_tools`）、将无条件的 `deny("run_command")` 规则（包括默认的 `confirm_run_command()`）升级为 `ask_user("run_command", handler=ask_user_handler)`，并将无处理器的 `policy.auto()` 规则升级为使用 `ask_user_handler`。
*   `await ask_user_handler(tc: ToolCall, reason: str = "") -> bool`：内置的 `AskUserHandler`，会打印工具名、可选的安全 `reason` 和参数，然后使用非阻塞的 `async_input()` 提示 `Allow execution? (y/n) [n]:`。
*   `ToolConfirmationHook`：`PreToolCallDecideHook` 子类，你可以传入 `hooks=[ToolConfirmationHook()]`，直接通过[钩子](https://antigravity.google/docs/sdk/lifecycle)管线在每次工具调用时提示确认。

```python
import asyncio
from google.antigravity import LocalAgentConfig, policy
from google.antigravity.utils import interactive

config = LocalAgentConfig(
    policies=policy.safe_defaults(handler=interactive.ask_user_handler),
)

if __name__ == "__main__":
    asyncio.run(interactive.run_interactive_loop(config))
```

### 底层 `enforce()` 钩子工厂

当直接基于第 2 层（`Conversation` 和 `HookRunner`）而不是 `Agent` 构建时，使用 `google.antigravity.hooks.policy.enforce` 将策略列表转换为 `PreToolCallDecideHook`：

```python
from google.antigravity import policy
from google.antigravity.hooks.hook_runner import HookRunner
from google.antigravity.hooks.policy import enforce

policy_hook = enforce(
    [
        policy.deny_all(),
        policy.allow("view_file"),
        policy.ask_user("run_command", handler=my_approval_handler),
    ],
    # Required whenever any rule targets an MCP server ("server/*" or "server/tool"):
    mcp_servers=None,
)

hook_runner = HookRunner(hooks=[policy_hook])
```

`enforce()` 会在构造时验证每条 `ASK_USER` 规则都拥有非 `None` 的 `handler`，并且在存在 MCP 作用域规则时已提供 `mcp_servers`，否则抛出 `ValueError`。将 `enforce()` 用作允许列表时，请加入 `policy.deny_all()`（单独使用 `enforce()` 会允许未匹配的调用、忽略 `policy.auto()` 规则，并且不强制执行原生的 `workspace_only()` 路径检查）。

## 操作系统级命令沙箱

策略决定是否允许执行 `run_command`；操作系统级沙箱则限制已批准的 shell 命令可以访问主机文件系统中的哪些内容以及哪些系统接口。使用 `types.RunCommandConfig` 在 `CapabilitiesConfig.run_command_config` 上配置 `run_command` 行为（子智能体从根智能体继承 `enable_sandbox` 和 `enable_daemons`，而 `SubagentCapabilities.run_command_config` 可以覆盖每个子智能体的 `timeout_seconds`）：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enable_sandbox` | `bool` | `False` | 在宿主环境支持时，在操作系统级命令沙箱内执行 `run_command` 调用。 |
| `enable_daemons` | `bool` | `False` | 在 `run_command` 上暴露 `IsDaemon=True`，使智能体可以启动比单次命令调用存活更久的后台服务器或监视器。 |
| `timeout_seconds` | `float | None` | `None` | 命令最大运行时间（秒，`> 0`）。为 `None` 时使用运行时默认值 `600` 秒（10 分钟）。 |

### 在运行时验证沙箱强制执行

进入会话后检查 `agent.sandbox_status`（也即 `agent.conversation.sandbox_status`），以验证宿主如何强制执行命令沙箱：

*   **预检时不可用**：当宿主预检发现无法强制执行操作系统级沙箱时（例如没有非特权用户命名空间的 Linux，或没有进程安全环境的 Windows 版本），SDK 会记录一条启动警告并设置 `SandboxStatus(available=False, unavailable_reason="...")`。
*   **Linux、macOS 和 Windows 后端**：沙箱初始化失败（包括预检报告 `available=True` 但命名空间或挂载系统调用被阻止的受限容器）会使 `run_command` 调用失败，而不是静默地在无沙箱状态下执行。
*   **空操作平台**：使用空操作沙箱后端的平台会在没有操作系统沙箱的情况下执行 `run_command`。

使用 `policy.allow_all()` 时阻止 `BypassSandbox`

启用 `enable_sandbox=True` 会在 `run_command` 上暴露一个可选的 `BypassSandbox` 参数。每当将沙箱与 `policy.allow_all()` 搭配使用时，请为 `BypassSandbox` 添加一条显式的 `policy.deny()`（或 `policy.ask_user()`）规则。

以下配置启用了命令沙箱、验证 `sandbox_status`，并拒绝 `BypassSandbox` 请求：

```python
import asyncio
from google.antigravity import (
    Agent,
    CapabilitiesConfig,
    LocalAgentConfig,
    policy,
    types,
)

async def main() -> None:
    workspaces = ["/abs/path/to/project"]
    config = LocalAgentConfig(
        workspaces=workspaces,
        capabilities=CapabilitiesConfig(
            run_command_config=types.RunCommandConfig(
                enable_sandbox=True,
                timeout_seconds=120,
                enable_daemons=False,
            ),
        ),
        # Permit sandboxed commands while blocking BypassSandbox and confining paths
        policies=[
            policy.workspace_only(workspaces),
            policy.deny(
                types.BuiltinTools.RUN_COMMAND.value,
                when=lambda args: bool(args.get("BypassSandbox")),
                name="block-sandbox-bypass",
                reason="Unsandboxed command execution is disabled.",
            ),
            policy.allow_all(),
        ],
    )

    async with Agent(config) as agent:
        status = agent.sandbox_status
        if status is not None and not status.available:
            raise RuntimeError(
                f"OS sandbox unavailable: {status.unavailable_reason}"
            )

        response = await agent.chat("Run pytest and summarize any failures.")
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

在会话进入 `async with Agent(config)` 之前，或后端不报告沙箱状态时，`agent.sandbox_status` 返回 `None`。在不受信任的环境中，请将 `enable_sandbox=True` 与显式的 `policy.deny()`、`policy.ask_user()` 或 `policy.auto()` 规则组合使用，而不是仅依赖 `allow_all()`。

## 后续步骤

*   **[生命周期钩子与触发器](https://antigravity.google/docs/sdk/lifecycle)**：使用 `@hooks.pre_tool_call_decide` 改写工具参数，使用 `@hooks.post_tool_call` 审计结果，并处理 `ask_question` 提示。
*   **[工具与技能](https://antigravity.google/docs/sdk/tools)**：通过 `CapabilitiesConfig` 控制模型可见的内置工具和输出截断。
*   **[可观测性、评测与错误](https://antigravity.google/docs/sdk/observability)**：使用 OpenTelemetry 跟踪工具执行，并强制执行 token 与调用预算。
*   **[示例](https://antigravity.google/docs/sdk/examples)**：从 SDK 仓库运行 [`policies.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/policies.py)、[`sandboxing.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/sandboxing.py) 和 [`auto_policy_cli.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/auto_policy_cli.py)。
