---
title: "SDK Workflows：用 Python 编排多 agent 流程"
linkTitle: "SDK Workflows"
date: 2026-12-15
originalTitle: "Workflows"
sourceUrl: "https://antigravity.google/docs/sdk/workflows/"
altUrls: ["https://antigravity.google/docs/sdk/workflows.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`google.antigravity.beta.workflows` 允许在 Python 中直接表达多 agent 扇出、分阶段管道、程序化工具调用和多轮专家对话，通过 `await agent.beta.run_workflow(...)` 执行，与开放式子 agent 委派不同。该 API 位于 preview 的 `google.antigravity.beta` 命名空间，可能在稳定前随小版本变化；工作流可写成 `@workflows.define` 装饰的零参数函数或独立 `.py` 脚本，支持 `phase`、`log`、`agent`、`call_tool`、`parallel`、`pipeline`、`args` 和 `ToolError` 等原语。`agent` 支持单轮调用和可多次调用的多轮 `WorkflowAgent`，每轮都要求提供 schema，并可用 `type_name` 指向预定义 `SubagentConfig`；工作区模式有 `inherit`、`branch`、`share` 三种。编译后的工作流在隔离子进程中运行，宿主全局变量与闭包不可用，输入须经 `args` 传入；AST 校验禁止函数参数、空函数体、顶层 `return`、`yield` 和 `print()`；`call_tool` 仅支持一组固定内置工具（文件工具需绝对路径），自定义 Python 工具、MCP 工具和 `run_command` 不能通过它调用。

**保留理由**：给出 SDK 中确定性多 agent 编排的 Python 原语、AST 约束、工作区隔离模型和 `call_tool` 边界，是分析 SDK 侧多智能体流程设计的一手细节。

---

工作流（Workflows）

在 Python 中使用 `google.antigravity.beta.workflows` 和 `await agent.beta.run_workflow(...)`，编排多 agent 扇出（fan-out）、分阶段管道、程序化工具调用和多轮专家对话。与开放式[子 agent 委派](https://antigravity.google/docs/sdk/subagents)不同，工作流直接在 Python 代码中表达控制流，同时将单个推理步骤委派给受模式（schema）约束的 agent。

Beta API

动态工作流属于预览版 `google.antigravity.beta` 命名空间（`beta.workflows`、`agent.beta.run_workflow()`、`beta.WorkflowResult` 和 `beta.WorkflowProgress`）。Beta API 在稳定之前可能随小版本变化。在运行时使用 `beta.is_beta(obj)` 检查某个模块、类或方法是否被标记为 beta。

## 前置条件与导入

从 `google.antigravity.beta` 导入 `workflows`（或从顶层 `beta` 导出访问 `beta.workflows`）：

```python
from google.antigravity import Agent, LocalAgentConfig, beta
from google.antigravity.beta import workflows

assert beta.is_beta(workflows)
assert beta.is_beta(beta.WorkflowResult)
```

执行工作流需要 `CapabilitiesConfig` 上的两项能力，它们在 `LocalAgentConfig` 上默认都启用：

*   `enable_subagents=True`
*   `BuiltinTools.RUN_WORKFLOW` 包含在启用的内置工具中（禁用其中任意一项时调用 `agent.beta.run_workflow()` 会抛出 `ValueError`，任何自定义 `enabled_tools` 允许列表都必须包含 `BuiltinTools.RUN_WORKFLOW`）

你启用的[安全策略](https://antigravity.google/docs/sdk/policies)还必须允许 `run_workflow` 以及生成的 workflow agent 调用的任何工具（直接调用 `workflows.call_tool()` 运行的是由父 agent 的 `CapabilitiesConfig` 启用的固定内置工具子集，不会运行声明式 `policies` 或工具 hook）。默认的 `policy.confirm_run_command()` 策略允许 `run_workflow` 和文件工具，但阻止 `run_command`。

## 编写方式

你可以把工作流编写为用 `@workflows.define` 装饰的带类型 Python 函数，也可以编写为磁盘上的独立 `.py` 脚本文件。

### 装饰的 Python 函数（`@workflows.define`）

用 `@workflows.define`（或 `@beta.workflows.define`）装饰一个零参数的 `async def`（或 `def`）函数。在装饰时，SDK 提取函数体的 AST，去掉开头的文档字符串，将 `workflows.<primitive>`（以及 `beta.workflows.<primitive>`）引用重写为独立的工作流脚本原语，校验语法规则，并返回一个冻结的 `workflows.WorkflowDefinition` 数据类（`name`、`description`、`source`、`fn`）。这为你提供完整的 IDE 自动补全、静态类型检查，以及导入时的快速失败校验。

```python
import asyncio
import os
from google.antigravity import Agent, LocalAgentConfig, types
from google.antigravity.beta import workflows


@workflows.define
async def security_audit() -> None:
    """Reads target files, audits them in parallel, and synthesizes findings."""
    workflows.phase("Read and audit files")

    async def audit_file(path: str):
        content = await workflows.call_tool("read_file", Path=path)
        return await workflows.agent(
            f"Identify the primary security issue in `{path}` in one sentence:\n{content}",
            schema={"type": "string"},
            role=f"Audit {path.rsplit('/', 1)[-1]}",
            type_name="file_auditor",
        )

    findings = await workflows.parallel(workflows.args["paths"], audit_file)

    workflows.phase("Synthesize report")
    combined = "\n".join(str(item).strip() for item in findings)
    lead = workflows.agent(
        "You are the lead security reviewer.",
        role="Lead Reviewer",
        type_name="lead_synthesizer",
    )
    summary = await lead(
        f"Summarize these findings:\n{combined}",
        schema={
            "type": "object",
            "properties": {
                "total_issues": {"type": "integer"},
                "highest_severity": {"type": "string"},
                "summary": {"type": "string"},
            },
            "required": ["total_issues", "highest_severity", "summary"],
        },
    )
    remediation = await lead(
        "Propose a one-sentence fix for the highest-severity issue.",
        schema={"type": "string"},
    )
    workflows.log(
        f"{summary['total_issues']} issues "
        f"(highest={summary['highest_severity']}): {summary['summary']}"
    )
    workflows.log(f"Fix: {remediation}")


async def main() -> None:
    file_auditor = types.SubagentConfig(
        name="file_auditor",
        description="Audits a single code snippet for vulnerabilities.",
        system_instructions="Report the key vulnerability in one concise sentence.",
        capabilities=types.SubagentCapabilities(enabled_tools=[]),
    )
    lead_synthesizer = types.SubagentConfig(
        name="lead_synthesizer",
        description="Combines security findings across multiple turns.",
        system_instructions="Synthesize findings and match each turn's JSON schema.",
        capabilities=types.SubagentCapabilities(enabled_tools=[]),
    )

    config = LocalAgentConfig(
        workspaces=["./project"],
        subagents=[file_auditor, lead_synthesizer],
    )

    async with Agent(config) as agent:
        result = await agent.beta.run_workflow(
            security_audit,
            args={
                "paths": [
                    os.path.abspath("./project/auth.py"),
                    os.path.abspath("./project/db.py"),
                ]
            },
        )
        print(result.output)


if __name__ == "__main__":
    asyncio.run(main())
```

注意

`google.antigravity.beta.workflows` 上的原语函数是 `run_workflow` 引擎的编译期存根。在你的宿主 Python 进程中直接调用 `workflows.phase()`、`workflows.agent()` 或其他原语会抛出 `RuntimeError`。请始终通过 `await agent.beta.run_workflow(...)` 运行它们。由于编译后的脚本在隔离子进程中运行，宿主模块的全局变量和闭包不在作用域内（引用它们会抛出 `NameError`；通过 `args={...}` 传入输入），并且每个 `workflows.agent(...)` 回合或 `workflows.call_tool(...)` 协程都必须被 await，否则工作流会失败。

### 外部 `.py` 工作流脚本（`script_path`）

将可复用的工作流存储为独立的 `.py` 文件，并用 `script_path=`（接受 `str` 或 `os.PathLike[str]`）执行它们。在独立脚本文件中，运行时把 `phase`、`log`、`agent`、`call_tool`、`parallel`、`pipeline`、`args` 和 `ToolError` 直接注入为顶层全局变量（无需导入 `workflows.`），并且启用了顶层 `await`：

```python
# workflows/release_checklist.py
phase("Sequential verification")
checks = args.get("checks", ["unit_tests", "type_check", "lint"])

results = await pipeline(
    checks,
    lambda item: agent(
        f"Verify the '{item}' release gate and report status in one sentence.",
        schema={"type": "string"},
        role=f"Verify {item}",
    ),
)

for name, outcome in zip(checks, results):
    log(f"{name}: {str(outcome).strip()}")
```

通过传入 `script_path` 从你的宿主应用运行独立脚本：

```python
from google.antigravity import Agent, LocalAgentConfig

async with Agent(LocalAgentConfig(workspaces=["./project"])) as agent:
    result = await agent.beta.run_workflow(
        script_path="workflows/release_checklist.py",
        description="Run the sequential release verification checklist",
        args={"checks": ["unit_tests", "docs_links"]},
    )
    print(result.output)
```

相对 `script_path` 值会先在 `config.workspaces` 的每个目录中检查，然后相对于当前工作目录解析。SDK 在启动回合之前使用 `workflows.validate_workflow_source()` 读取并校验该文件，缺失时抛出 `FileNotFoundError`，无效时抛出 `workflows.WorkflowError`。

## 工作流原语参考

以下所有原语在 `@workflows.define` 函数中以 `workflows.<name>` 访问，在独立 `.py` 脚本中以裸 `<name>` 全局变量访问（[`google/antigravity/workflows.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/workflows.py)）。

| 原语 | 签名或类型 | 说明 |
| --- | --- | --- |
| `phase` | `phase(name: str) -> str` | 启动一个命名的工作流阶段，用于组织进度报告和输出日志。 |
| `log` | `log(*values: Any) -> None` | 向当前阶段和 `result.output` 追加一行进度或结果（至少需要 1 个值）。替代 `print()`。 |
| `agent` | `agent(prompt: str \| None = None, schema: Any = None, role: str \| None = None, type_name: str = "self", workspace: WorkspaceMode = "inherit") -> WorkflowAgent` | 直接 await 时生成单回合 agent（需要非空 `schema`），或者在赋值并用 `await handle(prompt, schema=...)` 调用时返回可复用的多轮 `WorkflowAgent` 句柄（每回合都需要 `schema`）。 |
| `call_tool` | `call_tool(name: str, **tool_args: Any) -> Coroutine[Any, Any, str]` | 直接从 Python 调用受支持的内置工具（`read_file`、`write_file`、`edit_file`、`search_web`、`invoke_subagent`、`send_message` 或 `manage_task`），不消耗模型回合，并返回其输出字符串。失败或工具不受支持或被禁用时抛出 `ToolError`。 |
| `parallel` | `parallel(items: Iterable[Any], fn: Callable[[Any], Awaitable[Any]]) -> Coroutine[Any, Any, list[Any]]` | 对 `items` 中的每个元素并发执行 `await fn(item)`，并按输入顺序返回结果。 |
| `pipeline` | `pipeline(items: Iterable[Any], fn: Callable[[Any], Awaitable[Any]]) -> Coroutine[Any, Any, list[Any]]` | 逐项顺序执行 `await fn(item)`，并返回收集到的结果列表。 |
| `args` | `dict[str, Any]` | 通过 `agent.beta.run_workflow(..., args={...})` 传入的 JSON 可序列化运行时参数字典。 |
| `ToolError` | `ToolError(tool: str, message: str)` | 当 `call_tool()` 失败或被拒绝时在工作流内抛出的异常（`WorkflowError` 的子类）。暴露 `.tool` 和 `.message`。 |

### 单回合与多回合 `WorkflowAgent` 句柄

`workflows.agent(...)` 支持两种执行模式，并配有所需的结构化输出模式、可选的专家 agent 类型和工作区隔离：

*   **单回合执行**：`await workflows.agent(prompt, schema={...}, role="...")` 运行一个任务并返回匹配 `schema` 的已解析 JSON 值（例如 `list[str]`、`dict` 或 `str`）。直接 await `workflows.agent(...)` 时始终需要非空 JSON Schema `dict`（或 JSON 字符串），例如 `{"type": "string"}`；省略 `schema` 会抛出 `ValueError("agent: schema is required")`。
*   **多回合对话**：绑定 `reviewer = workflows.agent("Standing instructions", role="Reviewer")` 而不 await 它，然后在多个回合中调用 `await reviewer(prompt, schema=...)`。agent 在多次调用之间保留对话历史；在每次单独的 `await reviewer(...)` 回合中传入非空 `schema`（在未设置默认 `schema` 时省略它会抛出 `ValueError("agent: schema is required")`）。
*   **指向声明的子 agent（`type_name`）**：默认为 `"self"`（克隆父 agent）。将 `type_name` 设为 `LocalAgentConfig(subagents=[...])` 中某个 `types.SubagentConfig` 的 `name`，以固定自定义的 `model`、`system_instructions`、`capabilities`、`tools` 或 `skills_config`（见[子 agent](https://antigravity.google/docs/sdk/subagents)）。当多个并行调用共享同一个 `type_name` 时，使用 `role` 作为进度日志中每次调用的可读标签。
*   **工作区隔离（`workspace: WorkspaceMode`）**：控制生成的 agent 如何访问你的工作区（`WorkspaceMode = Literal["inherit", "branch", "share"]`）：
    *   `"inherit"`（默认）：直接在父 agent 的现有工作区目录中运行。最适合只读分析或顺序编辑。
    *   `"branch"`：分叉出一个隔离的工作区副本（Git 仓库为 git worktree，非 Git 目录为目录副本）。分叉出的 worktree 在工作流结束时不会自动删除。
    *   `"share"`：创建一个独立的工作树，共享父级的底层 Git 仓库存储（需要 Git/VCS 仓库；在并行 agent 同时编辑或测试时有用）。创建的工作树在工作流完成后保留在磁盘上，以便你检查、集成或清理它们。

```python
from google.antigravity.beta import workflows


@workflows.define
async def patch_and_verify() -> None:
    workflows.phase("Explore variants in parallel")
    approaches = ["iterative", "memoized"]
    proposals = await workflows.parallel(
        approaches,
        lambda approach: workflows.agent(
            f"Prototype a {approach} fix and report benchmark output.",
            schema={
                "type": "object",
                "properties": {
                    "approach": {"type": "string"},
                    "passed": {"type": "boolean"},
                    "summary": {"type": "string"},
                },
                "required": ["approach", "passed", "summary"],
            },
            role=f"Try {approach}",
            workspace="branch",
        ),
    )

    workflows.phase("Compare results")
    judge = workflows.agent("Compare candidate patches objectively.", role="Judge")
    winner = await judge(
        f"Pick the strongest passing proposal: {proposals}",
        schema={"type": "string"},
    )
    rationale = await judge(
        "List any follow-up edge cases to test before merging.",
        schema={"type": "array", "items": {"type": "string"}},
    )
    workflows.log(f"Selected: {winner}")
    for item in rationale:
        workflows.log(f"- {item}")
```

### 直接工具调用与 `ToolError` 处理

使用 `await workflows.call_tool(name, **tool_args)` 直接从 Python 运行受支持的内置操作，无需花费模型调用，并捕获 `workflows.ToolError` 以优雅地处理缺失输入或不可用的工具：

```python
from google.antigravity.beta import workflows


@workflows.define
async def read_configs() -> None:
    workflows.phase("Load configuration files")
    for path in workflows.args.get("files", []):
        try:
            text = await workflows.call_tool("read_file", Path=path)
            workflows.log(f"Loaded {path} ({len(text)} chars)")
        except workflows.ToolError as err:
            workflows.log(f"Skipped {path} ({err.tool} failed: {err.message})")
```

注意

`workflows.call_tool()` 支持一组固定的内置工具，并受父 agent 的 `CapabilitiesConfig` 过滤：`"read_file"`（`BuiltinTools.VIEW_FILE`）、`"write_file"`（`BuiltinTools.CREATE_FILE`）、`"edit_file"`（`BuiltinTools.EDIT_FILE`）、`"search_web"`（`BuiltinTools.SEARCH_WEB`）、`"invoke_subagent"` 和 `"send_message"`（启用子 agent 时），以及 `"manage_task"`（`BuiltinTools.RUN_COMMAND` 或 `BuiltinTools.SCHEDULE`）。文件工具（`read_file`、`write_file` 和 `edit_file`）需要绝对路径 `Path` 参数（在 `args` 中传入之前或在 workflow 脚本内部用 `os.path.abspath(...)` 解析相对路径）。自定义 Python 工具、MCP 工具和 `run_command` 不能通过 `call_tool()` 调用（请改用 `workflows.agent(...)` 委派）。直接的 `call_tool()` 步骤绕过声明式 `policies` 和工具生命周期 hook，而 `run_workflow` 本身以及生成的 `workflows.agent(...)` agent 调用的每个工具都会强制执行你的策略和 hook。

## AST 校验规则与源辅助函数

`@workflows.define` 和 `agent.beta.run_workflow()` 都会在执行前根据 `run_workflow` AST 规则校验工作流源码，并在违反规则时抛出 `workflows.WorkflowError`：

| 结构 | 允许？ | 说明 |
| --- | --- | --- |
| 顶层 `await`、`for` / `while` 循环、`if` / `try` | 是 | 使用 `ast.PyCF_ALLOW_TOP_LEVEL_AWAIT` 编译。 |
| 嵌套的 `def` / `async def` 辅助函数和 `lambda` | 是 | 传给 `parallel()` 或 `pipeline()` 的嵌套辅助函数中允许 `return` 语句。 |
| `@workflows.define` 函数上的参数 | 否 | 抛出 `WorkflowError`。通过 `args={...}` 传入运行时输入并读取 `workflows.args`。 |
| 空函数体（或只有文档字符串的函数体） | 否 | 抛出 `WorkflowError`。 |
| 顶层 `return` 语句 | 否 | 抛出 `WorkflowError`。用 `workflows.log(...)` 输出最终结果。 |
| `yield` 或 `yield from`（顶层或嵌套） | 否 | 抛出 `WorkflowError`。 |
| `print(...)`（包括 `builtins.print(...)`） | 否 | 在脚本中任何位置（包括嵌套辅助函数）抛出 `WorkflowError`。使用 `workflows.log(...)`。 |

你也可以在测试或 CI 管道中直接运行校验和源码提取：

*   **`workflows.validate_workflow_source(source: str) -> None`**：解析并校验原始独立工作流脚本文本，在语法错误或不允许的 AST 节点时抛出 `workflows.WorkflowError`。
*   **`workflows.extract_workflow_source(fn_or_def: Callable[[], Any] \| WorkflowDefinition) -> str`**：提取、去除限定符、校验并返回零参数函数或 `WorkflowDefinition` 的独立 Python 源码（也存储在 `my_workflow.source` 上）。

```python
from google.antigravity.beta import workflows

# Validate an external workflow script in unit tests without starting an Agent
with open("workflows/release_checklist.py", encoding="utf-8") as f:
    workflows.validate_workflow_source(f.read())
```

## 执行工作流并检查结果

### `agent.beta.run_workflow()`

调用 `await agent.beta.run_workflow()` 执行装饰的工作流或独立脚本文件：

```python
result: beta.WorkflowResult = await agent.beta.run_workflow(
    workflow=None,      # WorkflowDefinition or zero-arg callable (mutually exclusive with script_path)
    script_path=None,   # str | os.PathLike[str] to a .py script (mutually exclusive with workflow)
    description="",     # Optional run label; defaults to workflow docstring or function/file name
    args=None,          # Optional JSON-serializable Mapping[str, Any] exposed as workflows.args
)
```

关键校验和错误行为：

*   必须严格提供 `workflow` 或 `script_path` 之一；同时提供或都不提供会抛出 `ValueError`。
*   `args` 必须是 JSON 可序列化的 `Mapping`（非映射抛出 `TypeError`；不可序列化的值或 `NaN`/`Infinity` 浮点数抛出 `ValueError`）。
*   对于装饰的函数，SDK 将提取的源码写入第一个可写工作区内的临时 `.py` 文件（只读挂载时回退到系统临时目录），并在调用完成时自动删除它。
*   如果 `run_workflow` 步骤以错误结束（或未被调用），`run_workflow()` 抛出 `ToolExecutionError`（`tool_name="run_workflow"`）。

### `beta.WorkflowResult` 与 `step.workflow_progress`

`agent.beta.run_workflow()` 返回 `beta.WorkflowResult` 实例。`WorkflowResult` 继承 `types.ChatResponse`，为你提供工作流专属属性以及所有标准回合响应访问器：

| 属性或方法 | 类型 | 说明 |
| --- | --- | --- |
| `result.output` | `str` | 工作流脚本产生的已格式化阶段、日志和执行输出。 |
| `result.response_text` | `str` | 总结已完成工作流回合的最终助手响应文本。 |
| `result.script_path` | `str` | 已执行的 `.py` 工作流脚本的解析后路径。 |
| `result.script` | `str` | 内联工作流脚本源码（当模型以内联源码调用 `run_workflow` 时填充）。 |
| `result.description` | `str` | 工作流运行使用的有效描述。 |
| `result.usage_metadata` | `UsageMetadata \| None` | 工作流回合累计的 token 用量快照（继承自 `ChatResponse`）。 |
| `result.stop_reason` | `StopReason` | 回合停止原因，例如预算或配额终止（继承自 `ChatResponse`）。 |
| `result.chunks` / `.thoughts` / `.tool_calls` | `AsyncIterator[...]` | 缓冲的流式游标，以及 `await result.text()`、`await result.resolve()` 和 `await result.structured_output()`（继承自 `ChatResponse`）。 |

你也可以直接检查 `agent.conversation.history` 中轨迹步骤上的工作流执行元数据（包括模型在 `agent.chat()` 期间自行调用 `run_workflow` 的回合）。每个 `run_workflow` 步骤都会用 `beta.WorkflowProgress` Pydantic 模型填充 `step.workflow_progress`，其中包含 `script_path`、`script`、`description` 和 `output`：

```python
import os
from google.antigravity import Agent, beta

# Reuse `config` (declaring `file_auditor` and `lead_synthesizer`) and `security_audit` from above
async with Agent(config) as agent:
    result: beta.WorkflowResult = await agent.beta.run_workflow(
        security_audit,
        args={
            "paths": [
                os.path.abspath("./project/auth.py"),
                os.path.abspath("./project/db.py"),
            ]
        },
    )

    print("Description:", result.description)
    print("Workflow log:\n", result.output)
    print("Assistant summary:", result.response_text)
    if result.usage_metadata:
        print("Total tokens:", result.usage_metadata.total_token_count)

    # Inspect step-level WorkflowProgress entries in conversation history
    for step in agent.conversation.history:
        if step.workflow_progress is not None:
            prog: beta.WorkflowProgress = step.workflow_progress
            print(
                f"Step {step.step_index} ({step.status.value}): "
                f"desc={prog.description!r} path={prog.script_path!r}"
            )
```

完整的 `ChatResponse` 游标和 `Conversation` 历史 API 请参阅[流式与多模态](https://antigravity.google/docs/sdk/streaming)和[会话与上下文](https://antigravity.google/docs/sdk/sessions)。

## 相关示例与后续步骤

*   [`examples/getting_started/workflows.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/workflows.py)：完整可运行示例，涵盖 `@workflows.define`、`call_tool`、`parallel`、结合 `SubagentConfig` 的多轮 `WorkflowAgent` 综合，以及使用 `pipeline` 的独立 `script_path` 执行。
*   **[子 agent](https://antigravity.google/docs/sdk/subagents)**：配置被 `type_name` 引用的 `types.SubagentConfig` 专家（模型、工具、能力和技能）。
*   **[工具与技能](https://antigravity.google/docs/sdk/tools)**：控制 `BuiltinTools.RUN_WORKFLOW`、`workflows.call_tool()` 使用的内置能力，以及生成的 workflow agent 可用的自定义工具。
*   **[策略与沙箱](https://antigravity.google/docs/sdk/policies)**：在 workflow 生成的 agent 和工具调用中强制执行运行时策略。
