---
title: "子智能体（Subagents）"
linkTitle: "SDK 子智能体"
date: 2026-12-14
originalTitle: "Subagents"
sourceUrl: "https://antigravity.google/docs/sdk/subagents/"
altUrls: ["https://antigravity.google/docs/sdk/subagents.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：SDK 中的子智能体把聚焦的子任务委派给运行在独立上下文窗口中的子智能体，并将提炼后的结果返回给父智能体。委托默认启用：LocalAgentConfig 上 CapabilitiesConfig.enable_subagents 默认为 True，BuiltinTools.INVOKE_SUBAGENT（wire 名 invoke_subagent）包含在 BuiltinTools.default() 中，未注册自定义 SubagentConfig 时可生成克隆父指令与工具访问权限的“self”子智能体。也可以用 types.SubagentConfig 定义静态专家子智能体，分别设置说明、能力、自定义 Python 工具、模型名和技能可见性；SubagentConfig.capabilities 为 None 时默认只给 BuiltinTools.read_only()。skills_config 支持继承、覆盖或禁用技能三种模式，CapabilitiesConfig.max_subagent_depth 默认为 None（只允许单层委托），可配置多级层级与 allowed_subagents 白名单。根智能体上的策略、生命周期钩子和 BudgetConfig 同样约束子智能体轨迹，Step 通过 depth、trajectory_id、parent_trajectory_id 携带层级元数据，trajectory_usages 按轨迹统计 token 用量。

**保留理由**：提供 SDK 编程接口下子智能体的具体配置参数、工具与技能隔离、多层级递归上限及轨迹与 token 统计方式，区别于 App 里的 Custom subagents 文档。

---

子智能体

将聚焦的子任务委派给在各自上下文窗口中运行的子智能体，并由它们向父智能体返回提炼后的结果。你可以依赖内置的动态自我委派（dynamic self-delegation），用 `types.SubagentConfig` 注册静态专家子智能体，为每个子智能体隔离自定义工具和技能，并构建递归深度有界的多级层级。

## 动态自我委派

子智能体委派在 `LocalAgentConfig` 上默认启用：`CapabilitiesConfig.enable_subagents` 默认为 `True`，并且 `BuiltinTools.INVOKE_SUBAGENT`（wire 名 `invoke_subagent`）包含在 `BuiltinTools.default()` 中。无需注册任何自定义 `SubagentConfig`，根智能体就能生成一个 `"self"` 子智能体，克隆父智能体的指令和工具访问权限，用于分担嘈杂的研究或多文件探索工作。

```python
from google.antigravity import Agent, LocalAgentConfig

# enable_subagents=True and BuiltinTools.INVOKE_SUBAGENT are active by default
config = LocalAgentConfig(workspaces=["./repo"])

async with Agent(config) as agent:
    response = await agent.chat(
        "Use a subagent to inspect all packages under src/ and summarize their dependencies."
    )
    print(await response.text())
```

注意

`BuiltinTools.START_SUBAGENT`（以及 `"start_subagent"` 工具名）保留为已弃用的别名，它会解析为 `BuiltinTools.INVOKE_SUBAGENT`（`"invoke_subagent"`）。在新的配置、策略和钩子中请使用 `BuiltinTools.INVOKE_SUBAGENT`。

### 禁用子智能体委派

在 `CapabilitiesConfig` 上设置 `enable_subagents=False`，可同时关闭 `invoke_subagent` 和 `run_workflow`（`.lightweight()` 和 `.eval()` 配置预设也会设置 `enable_subagents=False`）。若要仅禁用 `invoke_subagent` 而保持 `BuiltinTools.RUN_WORKFLOW` 可用，请传入 `disabled_tools=[BuiltinTools.INVOKE_SUBAGENT]`：

```python
from google.antigravity import (
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)

# Turn off all subagent and workflow spawning
no_subagents = LocalAgentConfig(
    capabilities=CapabilitiesConfig(enable_subagents=False),
)

# Disable ad-hoc invoke_subagent calls while keeping run_workflow available
workflows_only = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        disabled_tools=[BuiltinTools.INVOKE_SUBAGENT],
    ),
)
```

## 静态专家子智能体

用 `types.SubagentConfig` 定义专用子智能体，并将其传入 `LocalAgentConfig(subagents=[...])`。每个专家子智能体都可以定义自己的指令、内置能力、自定义 Python 工具、模型名和技能可见性。

```python
from google.antigravity import (
    Agent,
    BuiltinTools,
    LocalAgentConfig,
    types,
)

security_reviewer = types.SubagentConfig(
    name="security_reviewer",
    description="Audits Python files for injection, auth, and secret-handling bugs.",
    system_instructions=(
        "Inspect the requested files and report concrete vulnerabilities "
        "with file paths, line numbers, and remediation steps."
    ),
    capabilities=types.SubagentCapabilities(
        enabled_tools=[BuiltinTools.VIEW_FILE],
    ),
)

test_writer = types.SubagentConfig(
    name="test_writer",
    description="Creates and updates pytest unit tests for specified modules.",
    system_instructions="Write focused pytest tests covering edge cases.",
    capabilities=types.SubagentCapabilities(
        enabled_tools=BuiltinTools.file_tools(),
    ),
)

config = LocalAgentConfig(
    workspaces=["./project"],
    subagents=[security_reviewer, test_writer],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Ask security_reviewer to audit src/auth.py, then have test_writer add regression tests."
    )
    print(await response.text())
```

### `types.SubagentConfig` 参数

| 参数 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `name` | `str` | 必填 | 唯一标识符，供 `invoke_subagent`、`allowed_subagents` 和 `workflows.agent(type_name=...)` 使用（不要使用 `"self"`，它保留给内置的动态克隆子智能体）。 |
| `description` | `str` | 必填 | 简洁描述，告知委派智能体何时调用此子智能体。 |
| `system_instructions` | `str | SystemInstructions | None` | `None` | 可选的子智能体指令（`None` 继承根智能体的 `system_instructions`）。纯 `str` 和 `TemplatedSystemInstructions` 会追加到默认子智能体指令（或覆盖其身份部分）；`CustomSystemInstructions` 会替换默认的 `<identity>` 部分，同时保留其余内置子智能体运行时部分（参见[角色设定与指令](https://antigravity.google/docs/sdk/personas)）。 |
| `capabilities` | `SubagentCapabilities | None` | `None` | 内置工具、行为、委派和 shell 设置。为 `None` 时默认使用 `BuiltinTools.read_only()`。 |
| `tools` | `list[Callable[..., Any] | str] | None` | `[]` | 暴露给此子智能体的自定义 Python 工具可调用对象或已注册工具名。 |
| `model` | `str | None` | `None` | 可选的模型名覆盖（例如 `"gemini-4-hydrogen"`）。始终针对父智能体配置的端点执行。 |
| `skills_config` | `SubagentSkillsConfig | SubagentInheritSkillsConfig | SubagentNoneSkillsConfig | SubagentOverrideSkillsConfig | None` | `None` | 控制子智能体如何继承、覆盖或禁用技能。为 `None` 时继承父智能体的所有技能。 |

### `types.SubagentCapabilities` 参数

当 `SubagentConfig.capabilities` 保持为 `None` 时，子智能体只会获得 `BuiltinTools.read_only()`（`view_file`、`read_url_content`、`schedule` 和 `finish`），因此专家子智能体不会意外修改文件或执行命令。提供 `types.SubagentCapabilities` 实例可授予更多或更少的内置工具：

| 参数 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `agent_behavior` | `AgentBehavior` | `AgentBehavior.AUTONOMOUS` | 子智能体的执行模式（`AUTONOMOUS`、`INTERACTIVE` 或 `MINIMAL`）。 |
| `allowed_subagents` | `list[str] | None` | `None` | 启用嵌套委派时，此子智能体可以调用的已声明子智能体名称白名单（空列表 `[]` 的行为与 `None` 相同，允许所有已声明子智能体；省略 `INVOKE_SUBAGENT` 即可阻止委派）。当 `INVOKE_SUBAGENT` 和 `RUN_WORKFLOW` 被禁用或未包含在 `enabled_tools` 中时，不能设置此参数。 |
| `enabled_tools` | `list[BuiltinTools] | None` | `None` | 内置工具的显式白名单。与 `disabled_tools` 互斥。传入 `[]`（或 `BuiltinTools.none()`）可禁用所有内置工具。 |
| `disabled_tools` | `list[BuiltinTools] | None` | `None` | 从 `BuiltinTools.default()` 中减去的显式拒绝列表。与 `enabled_tools` 互斥。 |
| `run_command_config` | `RunCommandConfig | None` | `None` | 可选的按子智能体 `run_command` 配置。在本地智能体配置上，会覆盖按子智能体的 `timeout_seconds`（当 `run_command` 启用时），而 `enable_daemons` 和 `enable_sandbox` 继承自根智能体的 `CapabilitiesConfig.run_command_config`。 |

注意

省略 `capabilities`（`capabilities=None`）会让子智能体默认使用 `BuiltinTools.read_only()`，而传入空的 `types.SubagentCapabilities()`（`enabled_tools=None` 且 `disabled_tools=None`）则会启用 `BuiltinTools.default()`。请显式指定 `enabled_tools`，使每个专家子智能体的工具边界保持可预测。

## 限定范围的自定义工具和模型覆盖

### 将自定义工具限定到子智能体

传入 `SubagentConfig(tools=[...])` 的自定义 Python 工具会自动注册到会话的 `ToolRunner`，并且只暴露给该子智能体，除非你同时把它们加入根 `LocalAgentConfig(tools=[...])`。同样，仅注册在根智能体上的自定义工具对静态子智能体不可见，除非将其（作为可调用对象或其字符串名称）列在 `SubagentConfig.tools` 中。根智能体的 `mcp_servers` 会被动态 `"self"` 子智能体继承，而静态 `SubagentConfig` 专家子智能体与根 MCP 服务器隔离。

### 覆盖每个子智能体的模型

在 `SubagentConfig` 上设置 `model="<model-name>"`，可将专家子智能体路由到与父智能体不同的模型（例如将主协调模型与更轻量的专家模型配对）。与 `LocalAgentConfig.model` 不同，`SubagentConfig.model` 接受模型名字符串而不是 `ModelTarget`，并且始终使用父智能体的端点和凭据。

```python
from google.antigravity import Agent, BuiltinTools, LocalAgentConfig, types

def query_compliance_rules(rule_id: str) -> str:
    """Looks up internal compliance guidance for a rule ID."""
    return f"{rule_id}: Require parameterized SQL queries."

def publish_release_tag(tag: str) -> str:
    """Creates a release tag (root agent only)."""
    return f"Published {tag}"

compliance_checker = types.SubagentConfig(
    name="compliance_checker",
    description="Checks source files against compliance rules.",
    model="gemini-4-hydrogen",
    # Only compliance_checker sees query_compliance_rules;
    # it cannot see or call publish_release_tag.
    tools=[query_compliance_rules],
    capabilities=types.SubagentCapabilities(
        enabled_tools=[BuiltinTools.VIEW_FILE],
    ),
)

config = LocalAgentConfig(
    tools=[publish_release_tag],
    subagents=[compliance_checker],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Have compliance_checker verify rule SEC-101 across src/db/."
    )
    print(await response.text())
```

完整的自定义工具功能（包括 `async def` 函数、`ToolContext` 和媒体返回值）参见[工具与技能](https://antigravity.google/docs/sdk/tools)。

## 隔离子智能体技能（`skills_config`）

默认情况下（`skills_config=None`），每个子智能体都会继承父智能体上配置的所有技能。将 `types.SubagentConfig` 上的 `skills_config` 设置为以下三种模式配置之一（可直接设置，也可包装在 `types.SubagentSkillsConfig(inherit_config=..., override_config=..., none_config=...)` 中，后者最多接受一个字段）：

*   **`types.SubagentInheritSkillsConfig(skill_names=[], extra_skills_paths=[])`**：继承父智能体技能，可选择限制为 `skill_names` 白名单（空列表继承所有父智能体技能），并用 `extra_skills_paths` 中的额外 `SKILL.md` 目录进行扩展。
*   **`types.SubagentOverrideSkillsConfig(skills_paths=[], inline_skills=[])`**：用子智能体专用的 `skills_paths`（`list[str]`）或 `inline_skills`（`list[InlineSkill]`）完全替换父智能体技能。`skills_paths` 或 `inline_skills` 至少有一个必须非空，否则校验会抛出 `ValueError`。在本地智能体配置（`LocalAgentConfig`、`LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig`）上，仅支持文件系统 `skills_paths`；传入 `inline_skills` 会在会话启动时抛出 `ValueError`。注意参数名是复数形式 `skills_paths`。
*   **`types.SubagentNoneSkillsConfig()`**：禁用子智能体的所有技能和技能查找，使其提示保持精简。

```python
from google.antigravity import LocalAgentConfig, types

# 1. Inherit only a named subset of parent skills, plus an extra directory
security_auditor = types.SubagentConfig(
    name="security_auditor",
    description="Audits code using security review skills.",
    skills_config=types.SubagentInheritSkillsConfig(
        skill_names=["owasp-check"],
        extra_skills_paths=["./skills/security-extras"],
    ),
)

# 2. Replace parent skills with a dedicated subagent skill directory
style_reviewer = types.SubagentConfig(
    name="style_reviewer",
    description="Checks formatting and docstring rules with dedicated skills.",
    skills_config=types.SubagentOverrideSkillsConfig(
        skills_paths=["./skills/python-style"],
    ),
)

# 3. Disable all skills for a focused summarizer
summarizer = types.SubagentConfig(
    name="summarizer",
    description="Condenses audit reports without loading any skills.",
    skills_config=types.SubagentNoneSkillsConfig(),
)

config = LocalAgentConfig(
    skills_paths=["./skills/shared"],
    subagents=[security_auditor, style_reviewer, summarizer],
)
```

注意

在 `LocalAgentConfig`（以及本地模型配置 `LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig`）上，`SubagentOverrideSkillsConfig` 要求使用文件系统 `skills_paths`，如果填充了 `inline_skills` 则会抛出 `ValueError`。若要在本地附加内存中的 `InlineSkill` 对象并仅将其暴露给选定的子智能体，请在根 `LocalAgentConfig` 上配置 `inline_skills=[InlineSkill(...)]`，用 `SubagentInheritSkillsConfig(skill_names=[...])` 限制子智能体，并在不应看到这些技能的子智能体上使用 `SubagentNoneSkillsConfig()`。

## 多级层级

默认情况下，`CapabilitiesConfig.max_subagent_depth` 为 `None`，这会强制只允许单层委派（深度 `1`：根智能体可以生成子智能体，而这些子智能体不能再生成下一层子智能体）。要构建多层树，请组合以下配置：

1.  **在根智能体上配置 `CapabilitiesConfig(max_subagent_depth=N, allowed_subagents=[...])`**，其中 `N >= 1` 设置会话范围的递归上限，`allowed_subagents` 限制根智能体可直接调用的子智能体。
2.  **在每个委派给下一层的中间子智能体上配置 `SubagentCapabilities(enabled_tools=[..., BuiltinTools.INVOKE_SUBAGENT], allowed_subagents=[...])`**。
3.  **在 `LocalAgentConfig(subagents=[...])` 中进行顶层注册**，登记层级中每一层的每个子智能体。

```python
from google.antigravity import (
    Agent,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
    types,
)

# Leaf tier (cannot invoke further subagents)
fact_checker = types.SubagentConfig(
    name="fact_checker",
    description="Reads specific files to verify claims and line references.",
    capabilities=types.SubagentCapabilities(
        enabled_tools=[BuiltinTools.VIEW_FILE],
    ),
)

# Middle tier (can delegate only to fact_checker)
lead_researcher = types.SubagentConfig(
    name="lead_researcher",
    description="Investigates modules and delegates verification to fact_checker.",
    capabilities=types.SubagentCapabilities(
        enabled_tools=[
            BuiltinTools.VIEW_FILE,
            BuiltinTools.INVOKE_SUBAGENT,
        ],
        allowed_subagents=["fact_checker"],
    ),
)

# Root tier (can delegate only to lead_researcher; depth ceiling >= 2)
config = LocalAgentConfig(
    workspaces=["./project"],
    # Register every subagent in the tree, including leaf subagents
    subagents=[lead_researcher, fact_checker],
    capabilities=CapabilitiesConfig(
        max_subagent_depth=3,
        allowed_subagents=["lead_researcher"],
    ),
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Use lead_researcher to map the connection layer and verify timeout defaults."
    )
    print(await response.text())
```

警告

`CapabilitiesConfig.allowed_subagents` 或任何 `SubagentCapabilities.allowed_subagents` 中列出的每个名称都必须与根 `LocalAgentConfig(subagents=[...])` 列表中声明的 `SubagentConfig.name` 匹配，否则配置校验会抛出 `ValueError`（只要启用 `INVOKE_SUBAGENT`，内置 `"self"` 子智能体始终可调用；传入空列表 `[]` 的行为与 `None` 相同，并不会禁用委派；要禁用委派，请移除 `BuiltinTools.INVOKE_SUBAGENT` 或设置 `enable_subagents=False`）。在子智能体已禁用时配置 `max_subagent_depth` 或 `allowed_subagents` 也会抛出 `ValueError`。

## 策略继承、钩子和轨迹检查

### 继承的策略和生命周期钩子

子智能体不会定义单独的 `policies` 或 `hooks` 列表。根 `LocalAgentConfig` 上注册的安全策略和工具生命周期钩子（`@hooks.pre_tool_call_decide`、`@hooks.post_tool_call` 和 `@hooks.on_tool_error`）会同时约束 `invoke_subagent` 调用本身，以及子智能体轨迹内部的每一次内置工具、自定义工具或（对 `"self"` 子智能体而言）继承的 MCP 工具调用。会话级 `BudgetConfig` 上限和 OpenTelemetry span（`otel.get_otel_hooks()`）也覆盖子轨迹；参见[策略与沙箱](https://antigravity.google/docs/sdk/policies)、[生命周期钩子和触发器](https://antigravity.google/docs/sdk/lifecycle)以及[可观测性、评估和错误](https://antigravity.google/docs/sdk/observability)。

### 检查子智能体步骤和 token 用量

`agent.conversation.history` 中的每个 `types.Step` 都携带层级元数据：

*   `step.depth`：根智能体会话为 `0`（在报告深度的后端上，子智能体为 `>= 1`；在本地智能体配置上，所有步骤的 `step.depth` 都保持为 `0`，因此请检查 `bool(step.parent_trajectory_id)` 来识别子智能体步骤）。
*   `step.trajectory_id`：拥有该步骤的轨迹标识符。
*   `step.parent_trajectory_id`：生成该子智能体的父轨迹标识符，根步骤为 `""`。

在 token 统计方面，`agent.conversation.trajectory_usages` 返回以 `trajectory_id` 为键的 `dict[str, UsageMetadata]`（涵盖根轨迹和每个子智能体轨迹），而 `response.usage_metadata` 和 `agent.conversation.total_usage` 跟踪轮次和会话的汇总总量：

```python
from google.antigravity import Agent, LocalAgentConfig

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat(
        "Delegate a summary of README.md to a subagent and report the key points."
    )
    await response.text()

    # Inspect steps emitted inside child subagent trajectories
    for step in agent.conversation.history:
        if step.parent_trajectory_id and step.tool_calls:
            names = [tc.name for tc in step.tool_calls]
            print(
                f"traj={step.trajectory_id} "
                f"parent={step.parent_trajectory_id} tools={names}"
            )

    # Compare token usage per trajectory
    for traj_id, usage in agent.conversation.trajectory_usages.items():
        print(f"{traj_id}: {usage.total_token_count} total tokens")
```

## 选择多智能体模式

| 模式 | 控制流方式 | 最适合的场景 |
| --- | --- | --- |
| **声明式子智能体**（`subagents=[...]`、`invoke_subagent`） | 父模型在运行时决定何时调用以及调用哪个专家子智能体。 | 分解方式取决于智能体发现内容的开放式任务。 |
| **动态工作流**（`beta.workflows`、[工作流](https://antigravity.google/docs/sdk/workflows)） | Python 代码控制阶段、`parallel()` 扇出、`pipeline()` 阶段、`call_tool()` 和多轮 `WorkflowAgent` 循环（包括 `type_name="<subagent>"`）。 | 可重复的审计、扇出/扇入流水线，以及具有模式类型化中间输出的确定性多步编排。 |
| **对等 `Agent` 实例**（`asyncio.gather` 或响应式循环） | 你的宿主应用创建多个顶级 `Agent` 实例，并在它们之间路由消息。 | 多角色辩论、为每个智能体使用独立端点或安全策略，以及长时间运行的对等协调（参见 [`round_based_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/round_based_chat.py) 和 [`async_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/async_chat.py)）。 |

## 相关示例与后续步骤

*   [`examples/getting_started/subagents.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/subagents.py)：动态自我委派、带有隔离自定义工具的静态 `SubagentConfig`，以及 3 层的 `max_subagent_depth` 层级。
*   [`examples/deep_dives/round_based_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/round_based_chat.py) 和 [`examples/deep_dives/async_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/async_chat.py)：同步和完全异步的对等（peer-to-peer）多智能体循环。
*   **[工作流](https://antigravity.google/docs/sdk/workflows)**：使用 `beta.workflows` 从带类型的 Python 工作流代码中编排已注册的 `SubagentConfig` 专家子智能体。
*   **[工具与技能](https://antigravity.google/docs/sdk/tools)**：构建自定义工具，并编写 `SKILL.md` 或 `InlineSkill` 定义。
*   **[可观测性、评估和错误](https://antigravity.google/docs/sdk/observability)**：使用 OpenTelemetry 跟踪嵌套的子智能体执行，并检查轨迹用量。
