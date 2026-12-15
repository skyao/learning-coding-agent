---
title: "生命周期钩子与触发器"
linkTitle: "生命周期 Hooks"
date: 2026-12-14
originalTitle: "Lifecycle hooks and triggers"
sourceUrl: "https://antigravity.google/docs/sdk/lifecycle/"
altUrls: ["https://antigravity.google/docs/sdk/lifecycle.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：SDK 通过 `google.antigravity.hooks` 拦截会话、轮次、工具调用、错误、压缩、交互提问和停止转换，通过 `google.antigravity.triggers` 运行并发后台定时器、文件监视或自定义监听器，两者都在 `LocalAgentConfig(hooks=[...], triggers=[...])` 中声明。钩子可继承 `InspectHook`、`DecideHook`、`TransformHook` 三类基类，或用 `@hooks.<event>` 函数装饰器编写，SDK 共导出 10 个生命周期钩子。`HookContext` 按 `SessionContext`、`TurnContext`、`OperationContext` 分层共享状态，且与自定义工具的 `ToolContext` 完全隔离。触发器支持 `triggers.every`、`triggers.on_file_change`（惰性导入 `watchfiles`）和 `@triggers.trigger`，会话退出时被取消，单个触发器的未处理异常只停止该触发器而不会影响其他触发器或会话。

**保留理由**：列出了 10 个钩子的触发时机与返回语义、`HookContext` 层级状态隔离规则，以及三类触发器的生命周期与错误隔离行为。

---

生命周期钩子与触发器

使用 `google.antigravity.hooks` 拦截轮次、工具调用、错误、压缩、交互提示和停止转换，并使用 `google.antigravity.triggers` 运行并发后台定时器、文件监视器或自定义事件监听器。通过 `LocalAgentConfig(hooks=[...], triggers=[...])` 以声明方式注册两者。

## 钩子模型

`google.antigravity.hooks` 中的每个钩子（[`google/antigravity/hooks/hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/hooks/hooks.py)）都继承自三个泛型基类之一：

*   **`hooks.InspectHook[T]`**：只读可观测钩子（`run(context, data) -> None`），用于日志、指标和追踪。
*   **`hooks.DecideHook[T]`**：阻塞式闸门（`run(context, data) -> types.HookResult`），允许或拒绝操作，并在 `PreToolCallDecideHook` 上可以使用 `modified_args` 重写工具参数。
*   **`hooks.TransformHook[T, R]`**：阻塞式处理器（`run(context, data) -> R`），用于塑造或产生值，例如替换工具错误消息、回答 `ask_question` 提示或继续空闲轮次。

可以用两种方式编写钩子，并在 `LocalAgentConfig(hooks=[...])` 中自由混用（或在会话层传给 `google.antigravity.hooks.hook_runner` 的 `HookRunner(hooks=[...])`）：

1.  **函数装饰器（`@hooks.<event>`）**：将同步 `def` 或异步 `async def` 函数包装为具体的钩子实例。可选地声明 `context`（或 `ctx: hooks.HookContext`）参数以跨事件共享状态。
2.  **类子类（`class MyHook(hooks.<Event>Hook)`）**：实现 `async def run(self, context: hooks.HookContext, data: T) -> R`。单个类可以继承多个具体的 `*Hook` 接口（例如 `OnSessionStartHook` 和 `OnSessionEndHook`），`HookRunner` 会自动将该实例注册到每个匹配的流水线中。

提示

对于工具上的静态允许、拒绝、确认、工作区限制和自动化安全评估规则，优先使用声明式的[策略与沙箱](https://antigravity.google/docs/sdk/policies)（`LocalAgentConfig(policies=[...])`）。当你需要参数重写、自定义错误塑造、交互式 UI 桥接、继续循环或跨步骤状态与审计时，使用生命周期钩子。

## 生命周期钩子参考

SDK 从 `google.antigravity.hooks` 导出 10 个公开的生命周期钩子：

| 装饰器 | 类 | 类别 | 输入 `data` | 返回类型 | 触发时机 |
| --- | --- | --- | --- | --- | --- |
| `@hooks.on_session_start` | `OnSessionStartHook` | `InspectHook[None]` | `None`（装饰器中省略） | `None` | 智能体会话打开时。 |
| `@hooks.on_session_end` | `OnSessionEndHook` | `InspectHook[None]` | `None`（装饰器中省略） | `None` | 智能体会话关闭时。 |
| `@hooks.pre_turn` | `PreTurnHook` | `DecideHook[types.Content]` | `types.Content` | `types.HookResult` | SDK 用户轮次开始前。首个 `allow=False` 会阻止该轮次（在排空 `ChatResponse` 时抛出带 `message` 的 `AntigravityExecutionError`）。 |
| `@hooks.post_turn` | `PostTurnHook` | `InspectHook[str]` | `str` | `None` | 一轮结束后，携带聚合的响应文本。 |
| `@hooks.pre_tool_call_decide` | `PreToolCallDecideHook` | `DecideHook[types.ToolCall]` | `types.ToolCall` | `types.HookResult` | 内置、自定义、MCP 或子智能体工具调用执行前（在声明式 `policies` 之前运行）。可允许、拒绝或合并 `modified_args`。 |
| `@hooks.post_tool_call` | `PostToolCallHook` | `InspectHook[types.ToolResult]` | `types.ToolResult` | `None` | 工具调用成功后，携带其输出（失败或取消的调用改为分派 `@hooks.on_tool_error`）。 |
| `@hooks.on_tool_error` | `OnToolErrorHook` | `TransformHook[Exception, Any]` | `ToolExecutionError`（`Exception`） | `str \| None` | 内置、自定义或 MCP 工具失败时。非空 `str` 会替换传递给模型的错误。 |
| `@hooks.on_interaction` | `OnInteractionHook` | `TransformHook[AskQuestionInteractionSpec, QuestionHookResult]` | `types.AskQuestionInteractionSpec` | `types.QuestionHookResult` | 智能体调用 `ask_question` 向人提问时。 |
| `@hooks.on_compaction` | `OnCompactionHook` | `InspectHook[types.Step]` | `types.Step` | `None` | 对话历史超过 token 阈值后被压缩时。 |
| `@hooks.stop` | `StopHook` | `TransformHook[StopArgs, StopHookResult]` | `types.StopArgs` | `types.StopHookResult` | 根轨迹进入空闲时。返回带 `reason` 的 `StopDecision.CONTINUE` 以继续，或返回 `ALLOW_STOP`。 |

## 常见钩子模式

### 拦截并重写工具调用（`@hooks.pre_tool_call_decide`）

`@hooks.pre_tool_call_decide` 接收 `types.ToolCall`（`name`、`args`、`id`、`step_id`、`canonical_path`、`server_name`）并返回 `types.HookResult(allow=True, message="", modified_args=None)`：

*   返回 `types.HookResult(allow=False, message="...")` 立即阻止执行，并将 `message` 报告给模型。
*   返回 `types.HookResult(allow=True, modified_args={...})` 将 `modified_args` 浅合并到 `call.args`，仅覆盖指定的键，保留其余参数。
*   当注册多个 `PreToolCallDecideHook` 实例时，它们按注册顺序在声明式 `policies` 之前运行。每个钩子（以及任何后续策略规则）看到的是由先前钩子合并后的累积 `args`，首个 `allow=False` 会短路该链，返回 `allow=True` 不会覆盖策略拒绝。内部编排调用（`schedule`、`manage_task` 和内置 skill 查找工具）会绕过 `pre_tool_call_decide`。
*   `call.canonical_path` 会规范化常见路径键（`path`、`file_path`、`directory_path`、`TargetFile`、`output_path`、`script_path`、`ScriptPath`）；在门控内置读取时，还要检查 `call.args.get("AbsolutePath")`（内置 `view_file` 使用）以及目录/命令参数。

```python
import os
from google.antigravity import Agent, LocalAgentConfig, hooks, policy, types

@hooks.pre_tool_call_decide
def block_env_files(call: types.ToolCall) -> types.HookResult:
    raw_path = (
        call.canonical_path
        or call.args.get("AbsolutePath")
        or call.args.get("Path")
    )
    target = os.path.normpath(str(raw_path)) if raw_path else ""
    if os.path.basename(target) == ".env" or target.endswith(".env"):
        return types.HookResult(
            allow=False,
            message="Reading or modifying .env files is prohibited.",
        )
    return types.HookResult(allow=True)

@hooks.pre_tool_call_decide
async def clamp_search_limit(call: types.ToolCall) -> types.HookResult:
    if call.name == "search_logs" and call.args.get("limit", 0) > 50:
        # Shallow-merges into call.args; other keys (like "query") stay intact
        return types.HookResult(allow=True, modified_args={"limit": 50})
    return types.HookResult(allow=True)

def search_logs(query: str, limit: int = 20) -> str:
    """Searches recent service logs."""
    return f"Returned {limit} log entries matching {query!r}."

config = LocalAgentConfig(
    tools=[search_logs],
    hooks=[block_env_files, clamp_search_limit],
    policies=[policy.confirm_run_command()],
)
```

### 转换工具失败（`@hooks.on_tool_error`）

每当内置工具、自定义 Python 工具或 MCP 服务器工具失败时，`@hooks.on_tool_error` 对称地运行。在本地会话中，运行时传递一个 `ToolExecutionError`（`from google.antigravity import ToolExecutionError`，是 `RuntimeError` 的子类，也在 `types` 中导出），带有结构化的关联属性：

*   `err.tool_name`：规范工具名（`str`）。
*   `err.server_name`：MCP 服务器名（`str | None`），内置和自定义工具为 `None`。
*   `err.call_id`：工具调用标识符（`str | None`）。
*   `err.step_id`：关联的步骤标识符（`str | None`）。

返回非空 `str` 替换展示给模型的原始错误消息（短路后续任何错误钩子），或返回 `None` 以继续到下一个钩子和默认错误格式化（不要返回 `""`，它会停止后续错误钩子，尽管仅空白字符串会回退到默认错误文本）：

```python
from google.antigravity import (
    Agent,
    LocalAgentConfig,
    ToolExecutionError,
    hooks,
)

def fetch_metrics(service: str) -> str:
    """Fetches live latency metrics for a service."""
    raise TimeoutError(f"Metrics backend timed out for {service}")

@hooks.on_tool_error
async def guide_recovery(err: Exception) -> str | None:
    if isinstance(err, ToolExecutionError):
        source = (
            f"{err.server_name}/{err.tool_name}"
            if err.server_name
            else err.tool_name
        )
        if err.tool_name == "fetch_metrics":
            return (
                f"[{source} failed (call_id={err.call_id}): {err}] "
                "Do not retry fetch_metrics; report that live metrics are unavailable."
            )
    return None

config = LocalAgentConfig(tools=[fetch_metrics], hooks=[guide_recovery])

async with Agent(config) as agent:
    response = await agent.chat("Check live latency metrics for checkout.")
    print(await response.text())
```

### 处理交互式问题（`@hooks.on_interaction`）

使用 `@hooks.on_interaction` 将 `ask_question` 提示桥接到 Web UI、聊天机器人、桌面客户端或自动化测试框架。从 `google.antigravity.types` 导入交互模型：

*   **输入**：`types.AskQuestionInteractionSpec`，包含 `questions: list[types.AskQuestionEntry]`。每个条目有 `question: str`、`options: list[types.AskQuestionOption]`（每项含 `id: str` 和 `text: str`）以及 `is_multi_select: bool`（在 `v0.1.24` 的本地配置上默认为 `False`）。
*   **返回**：`types.QuestionHookResult(responses=[...], cancelled=False)`，其中每项为 `types.QuestionResponse(selected_option_ids=None, freeform_response="", skipped=False)`。在 `v0.1.24` 的本地配置上，`cancelled=True` 不会单独转发；传 `QuestionResponse(skipped=True)`（或返回 `responses=[]`）以让问题保持未回答。

因为 `BuiltinTools.ASK_QUESTION` 被排除在 `BuiltinTools.default()` 之外，需要显式在 `CapabilitiesConfig.enabled_tools` 中启用它，同时设置 `agent_behavior=AgentBehavior.INTERACTIVE`：

```python
from google.antigravity import (
    Agent,
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
    hooks,
    types,
)

@hooks.on_interaction
async def answer_questions(
    spec: types.AskQuestionInteractionSpec,
) -> types.QuestionHookResult:
    responses: list[types.QuestionResponse] = []
    for entry in spec.questions:
        if entry.options:
            # Select the first option ID
            responses.append(
                types.QuestionResponse(
                    selected_option_ids=[entry.options[0].id]
                )
            )
        else:
            responses.append(
                types.QuestionResponse(freeform_response="Use PostgreSQL 16.")
            )
    return types.QuestionHookResult(responses=responses)

config = LocalAgentConfig(
    hooks=[answer_questions],
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
        enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
    ),
)
```

在本地开发期间的标准终端提示，传入 `google.antigravity.utils.interactive` 的 `AskQuestionHook()`（或运行 `await interactive.run_interactive_loop(config)`）。

### 在空闲时继续执行（`@hooks.stop`）

`@hooks.stop` 在根轨迹完成生成、即将进入空闲时触发。它接收 `types.StopArgs`（`response_text`、`trajectory_id`、`continuation_count`、`stop_reason`、`error_message`）并返回 `types.StopHookResult`：

*   `types.StopHookResult(decision=types.StopDecision.CONTINUE, reason="...")`：阻止终止，将 `reason` 作为系统提示注入，并恢复智能体循环。`reason` 必须是非空、非空白字符串，否则 Pydantic 校验会抛出 `ValueError`。
*   `types.StopHookResult(decision=types.StopDecision.ALLOW_STOP)`：让该轮次正常结束（默认）。

多个停止钩子按顺序运行，并在首个 `CONTINUE` 处短路。始终检查 `args.continuation_count`（当前轮次内从 0 开始）和 `args.stop_reason`，以便验证循环干净地终止：

```python
from google.antigravity import LocalAgentConfig, hooks, types

@hooks.stop
async def require_verification(args: types.StopArgs) -> types.StopHookResult:
    if (
        args.continuation_count == 0
        and args.stop_reason == types.StopReason.UNSPECIFIED
        and not args.error_message
        and "Verification:" not in args.response_text
    ):
        return types.StopHookResult(
            decision=types.StopDecision.CONTINUE,
            reason="Add a concise 'Verification:' section listing the checks you ran.",
        )
    return types.StopHookResult(decision=types.StopDecision.ALLOW_STOP)

config = LocalAgentConfig(hooks=[require_verification])
```

### 门控轮次和审计会话

结合 `@hooks.pre_turn`、`@hooks.post_turn`、`@hooks.post_tool_call`、`@hooks.on_session_start`、`@hooks.on_session_end` 和 `@hooks.on_compaction`（或多接口钩子类），用于输入验证和结构化审计轨迹：

```python
from google.antigravity import (
    Agent,
    CompactionConfig,
    LocalAgentConfig,
    hooks,
    types,
)

@hooks.pre_turn
def reject_secret_prompts(prompt: types.Content) -> types.HookResult:
    if isinstance(prompt, str) and "BEGIN PRIVATE KEY" in prompt:
        return types.HookResult(
            allow=False,
            message="Remove private key material before sending prompts.",
        )
    return types.HookResult(allow=True)

@hooks.post_tool_call
def audit_tool(result: types.ToolResult) -> None:
    print(f"[tool] {result.name} (ok) id={result.id}")

@hooks.post_turn
def audit_turn(response_text: str) -> None:
    print(f"[turn] Completed ({len(response_text)} chars)")

@hooks.on_compaction
def audit_compaction(step: types.Step) -> None:
    print(f"[compaction] Step {step.step_index} (status={step.status.value})")

class SessionAuditHook(hooks.OnSessionStartHook, hooks.OnSessionEndHook):
    """Class-based hook registered for both session start and session end."""

    def __init__(self, label: str) -> None:
        self.label = label
        self.started = False

    async def run(self, context: hooks.HookContext, data: None) -> None:
        if not self.started:
            self.started = True
            print(f"[{self.label}] Session opened")
        else:
            print(f"[{self.label}] Session closed")

config = LocalAgentConfig(
    compaction_config=CompactionConfig(token_threshold=80_000),
    hooks=[
        SessionAuditHook("audit"),
        reject_secret_prompts,
        audit_tool,
        audit_turn,
        audit_compaction,
    ],
)

async with Agent(config) as agent:
    response = await agent.chat("Summarize the repository layout.")
    print(await response.text())
```

## 跨钩子共享状态（`HookContext`）

`HookRunner` 将分层的 `hooks.HookContext`（`google.antigravity.utils.state.StateStore` 的线程安全子类）传递给每次钩子调用：

1.  **`SessionContext`**（根，`parent=None`）：每个 `HookRunner` 创建一次，并直接传递给 `on_session_start` 和 `on_session_end`。
2.  **`TurnContext`**（`parent=session_context`）：在已注册的 `pre_turn` 钩子运行时创建，并传递给 `pre_turn`、`post_turn` 和 `stop`（当工具钩子需要在 `pre_tool_call_decide` 和 `post_tool_call` 之间共享 `TurnContext` 时，请注册一个 `@hooks.pre_turn` 钩子；没有它时，每次工具钩子分派都会收到一个独立的临时 `TurnContext`）。
3.  **`OperationContext`**（`parent=turn_context`）：每次钩子操作分派创建（对于一次调用，在 `pre_tool_call_decide` 链中共享；`post_tool_call`、`on_tool_error`、`on_interaction` 和 `on_compaction` 则各有从 `turn_context` 继承的独立 `OperationContext` 实例）。当关联 `pre_tool_call_decide` 与 `post_tool_call` 时，将每次调用的状态以 `call.id` / `result.id` 为键存储在 `context.parent`（`TurnContext`）上。

每个 `HookContext` 都暴露 `get_state(key, default=None)`、`set_state(key, value)`、`update_state(key, updater_fn, default=None)`、`lock()` 以及 `with context:`。读取时若本地缺少键会沿 `self.parent` 向上查找，而 `set_state()` 和 `update_state()` 写入本地作用域（因此每轮或每次操作的更新不会覆盖父会话的值；有意修改祖先作用域时访问 `context.parent`）。

在装饰函数中，将参数命名为 `context` 或用精确的 `hooks.HookContext` 类型标注（不要用 `TurnContext` 之类的子类或 `| None` 联合类型；必须是第一个或第二个参数），即可自动接收它：

```python
import time
from google.antigravity import hooks, types

@hooks.on_session_start
def init_session(context: hooks.HookContext) -> None:
    context.set_state("environment", "staging")

@hooks.pre_turn
def init_turn(_prompt: str) -> types.HookResult:
    # Registering a pre_turn hook creates a shared TurnContext across tool hooks
    return types.HookResult(allow=True)

@hooks.pre_tool_call_decide
def start_timer(
    ctx: hooks.HookContext, call: types.ToolCall
) -> types.HookResult:
    # Store start timestamp on the parent TurnContext keyed by tool call ID
    if ctx.parent is not None and call.id:
        ctx.parent.update_state(
            "timers",
            lambda d: {**d, call.id: time.monotonic()},
            default={},
        )
    return types.HookResult(allow=True)

@hooks.post_tool_call
def log_duration(result: types.ToolResult, context: hooks.HookContext) -> None:
    # Reads timers from TurnContext and environment from SessionContext
    timers = context.get_state("timers", {})
    started = timers.get(result.id) if result.id else None
    env = context.get_state("environment", "default")
    elapsed_ms = (time.monotonic() - started) * 1000 if started is not None else 0.0
    print(f"[{env}] {result.name} finished in {elapsed_ms:.1f} ms")
```

注意

`HookContext` 与注入到自定义 Python 工具中的 `ToolContext` 完全隔离。钩子内写入的状态在自定义工具内不可见，`ToolContext` 的状态在钩子内也不可见（参见[工具与技能](https://antigravity.google/docs/sdk/tools)）。

## 后台触发器

`google.antigravity.triggers`（[`google/antigravity/triggers/triggers.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/triggers/triggers.py)）中的触发器是长生命周期的 `async def` 函数，在 `async with Agent(config)` 会话期间作为后台 `asyncio` 任务并发运行。每个触发器接收自己的 `triggers.TriggerContext`，并调用 `await ctx.send(content: str)` 将事件通知推送到活动的智能体连接。

### 周期触发器（`triggers.every`）

`triggers.every(interval_seconds: float, callback)` 按固定间隔重复运行 `await callback(ctx)`（`interval_seconds` 必须为正数，否则抛出 `ValueError`）。触发器在首次调用前睡眠一个完整间隔：

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig, triggers

async def poll_queue(ctx: triggers.TriggerContext) -> None:
    # Replace with an async health check or queue poll
    await ctx.send("[ALERT] Queue depth exceeded 500 messages on payments-worker.")

config = LocalAgentConfig(
    system_instructions="Track incoming system alerts and summarize them on request.",
    triggers=[triggers.every(60.0, poll_queue)],
)

async def main() -> None:
    async with Agent(config) as agent:
        initial = await agent.chat("Stand by and monitor incoming queue alerts.")
        await initial.resolve()
        await asyncio.sleep(65)
        response = await agent.chat("Summarize any alerts that arrived.")
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

### 文件变更触发器（`triggers.on_file_change`）

`triggers.on_file_change(path: str | pathlib.Path, callback)` 监视文件或目录的 OS 文件系统事件，并以 `Sequence[triggers.FileChange]` 调用 `await callback(ctx, changes)`。每个冻结的 `FileChange` 模型暴露：

*   `change.kind`：`triggers.FileChangeKind` 枚举（`FileChangeKind.ADDED = "added"`、`FileChangeKind.MODIFIED = "modified"`、`FileChangeKind.DELETED = "deleted"`）。
*   `change.path`：受影响文件的绝对路径字符串。

注意

`triggers.on_file_change` 惰性导入 `watchfiles`，因此只有使用文件监视触发器的项目才需要安装它：

```bash
pip install watchfiles
```

将 `triggers.on_file_change()` 传入 `triggers` 列表以响应匹配的文件更新：

```python
from collections.abc import Sequence
from google.antigravity import LocalAgentConfig, triggers

async def handle_docs_edit(
    ctx: triggers.TriggerContext,
    changes: Sequence[triggers.FileChange],
) -> None:
    modified = [
        c.path
        for c in changes
        if c.kind in (triggers.FileChangeKind.ADDED, triggers.FileChangeKind.MODIFIED)
        and c.path.endswith(".py")
    ]
    if modified:
        joined = ", ".join(modified)
        await ctx.send(f"Check docstrings in updated Python files: {joined}")

config = LocalAgentConfig(
    workspaces=["./src"],
    triggers=[triggers.on_file_change("./src", handle_docs_edit)],
)
```

### 自定义长生命周期触发器（`@triggers.trigger`）

对于 Webhook、消息代理、套接字或自定义计划，用 `@triggers.trigger` 装饰接受单个 `TriggerContext` 参数的 `async def` 函数（如果函数是同步的或接受参数不是一个，装饰时抛出 `ValueError`）：

```python
import asyncio
from google.antigravity import LocalAgentConfig, triggers

def make_queue_trigger(queue: asyncio.Queue[str]) -> triggers.Trigger:
    @triggers.trigger
    async def queue_listener(ctx: triggers.TriggerContext) -> None:
        try:
            while True:
                event = await queue.get()
                await ctx.send(f"[CI EVENT] {event}")
        finally:
            # Runs automatically when the Agent context exits and cancels tasks
            pass

    return queue_listener

events: asyncio.Queue[str] = asyncio.Queue()
config = LocalAgentConfig(triggers=[make_queue_trigger(events)])
```

### 生命周期关闭与错误隔离

`TriggerRunner` 在进入 `async with Agent(config)` 时并发启动所有已注册触发器，并在会话退出时取消每个运行中的触发器任务：

*   `asyncio.CancelledError` 会传播到每个触发器，使 `try...finally` 和 `async with` 清理块正常执行。
*   触发器内任何其他未处理异常都会被记录，并只停止该触发器的任务，不会自动重启，也不会使同级触发器或活动的 `Agent` 会话崩溃。如果触发器应在可恢复失败后继续运行，请在自己的 `try...except` 块中包装瞬态网络或轮询调用。

## 相关生命周期与预览功能

*   **会话持久化与恢复（[会话与上下文](https://antigravity.google/docs/sdk/sessions)）**：使用 `LocalAgentConfig(save_dir="./sessions", conversation_id=..., session_continuation_mode=...)` 跨重启持久化会话，其中 `conversation_id` 至少为 32 个字母数字或连字符字符（或从 `agent.conversation_id` 获取），并用绝对路径的 `app_data_dir` 重定向产物和临时存储。
*   **上下文压缩（[会话与上下文](https://antigravity.google/docs/sdk/sessions)）**：使用 `LocalAgentConfig(compaction_config=CompactionConfig(token_threshold=...))` 控制长轨迹何时总结先前轮次，使用 `agent.conversation.compaction_indices` 检查已完成的根压缩步骤，并用 `@hooks.on_compaction` 实时观察事件。
*   **OpenTelemetry 追踪与 token 审计（[可观测性、评估与错误](https://antigravity.google/docs/sdk/observability)）**：安装 `pip install "google-antigravity[otel]"`，并传入来自 `google.antigravity.utils` 的 `hooks=otel.get_otel_hooks(agent_name="Antigravity")` 以发出分层的会话、轮次、子智能体、步骤和工具 span，同时获取 `response.usage_metadata` 和 `agent.conversation.total_usage`。
*   **预览 API 与动态工作流（[工作流](https://antigravity.google/docs/sdk/workflows)）**：实验性 SDK 符号位于 `google.antigravity.beta` 和 `.beta` 类或实例命名空间（`BetaNamespace`，可用 `beta.is_beta()` 检查），包括使用 `@beta.workflows.define` 和 `await agent.beta.run_workflow(...)` 的代码驱动多智能体编排。

## 相关示例

*   [`examples/getting_started/hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hooks.py) 和 [`examples/deep_dives/host_tool_hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/host_tool_hooks.py)：在 `hooks.py` 中把全部 10 个生命周期钩子连接在一起（包括 `@hooks.stop` 继续），并在 `host_tool_hooks.py` 中对内置、自定义和子智能体工具进行对称的钩子审计。
*   [`examples/getting_started/error_handler.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/error_handler.py) 和 [`examples/deep_dives/agent_middleware.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/agent_middleware.py)：工具错误恢复和可组合的钩子中间件。
*   [`examples/getting_started/triggers.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/triggers.py)：周期性的 `every()` 和自定义 `@triggers.trigger` 后台智能体。
