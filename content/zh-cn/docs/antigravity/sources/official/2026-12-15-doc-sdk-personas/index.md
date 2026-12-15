---
title: "SDK 人设、行为模式与交互"
linkTitle: "人设与系统指令"
date: 2026-12-15
originalTitle: "Personas and instructions"
sourceUrl: "https://antigravity.google/docs/sdk/personas/"
altUrls: ["https://antigravity.google/docs/sdk/personas.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`system_instructions` 支持纯字符串、`TemplatedSystemInstructions` 和 `CustomSystemInstructions`：字符串自动包装成单个 `user_system_instructions` 段并保留默认脚手架，模板式可覆盖身份并追加命名段落，自定义式替换整个系统提示词并移除全部内置脚手架与环境上下文。`AgentBehavior` 提供默认的 `AUTONOMOUS`、协作并启用规划模式和内置斜杠命令的 `INTERACTIVE`，以及面向小上下文模型的 `MINIMAL`。可通过 `types.SlashCommand` 程序化调用 `/plan`，让代理在 `app_data_dir` 生成 Markdown 实施计划并暂停等待审核。`ask_question` 工具需要显式加入 `BuiltinTools.ASK_QUESTION`、使用 `INTERACTIVE` 模式并注册交互钩子，例如 `AskQuestionHook`、`@hooks.on_interaction` 或 `run_interactive_loop()`。子 agent 的 `CustomSystemInstructions` 只替换默认 `<identity>` 段，保留其余内置子 agent 运行时段落。

**保留理由**：对比了系统指令各格式对默认脚手架的保留或替换差异，并列出 `AgentBehavior` 模式、`/plan` 调用和 `ask_question` 的启用条件，是 SDK 自定义人设与交互流程的配置依据。

---

人设与指令

通过自定义 `system_instructions`、选择 `AgentBehavior` 模式、调用 `/plan` 等内置斜杠命令以及处理交互式澄清问题，来配置 Antigravity SDK agent 的行为。相同的 `system_instructions` 选项适用于 `LocalAgentConfig`、`LiteRTAgentConfig`、`LocalOpenAIAgentConfig` 以及静态的 `types.SubagentConfig` 定义。

## 选择系统指令格式

将 `system_instructions` 作为普通 `str`、`TemplatedSystemInstructions` 实例或 `CustomSystemInstructions` 实例传入（联合类型为 `SystemInstructions = CustomSystemInstructions | TemplatedSystemInstructions`）。所有指令类都从 `google.antigravity` 和 `google.antigravity.types` 导出。

| 格式 | 默认脚手架 | 身份覆盖 | 命名段落 | 何时使用 |
| --- | --- | --- | --- | --- |
| `str` | 保留 | 使用默认值 | 自动包装到一个 `user_system_instructions` 段落 | 快速的单块规则或领域上下文。 |
| `TemplatedSystemInstructions` | 保留 | 可选的 `identity` | 零个或多个 `SystemInstructionSection` 项 | 推荐用于需要自定义人设和结构化指南的生产 agent。 |
| `CustomSystemInstructions` | 完全替换 | 在 `text` 中手动设置 | 在 `text` 中手动设置（可选外层 `title` 标签） | 需要对系统提示词中每个 token 完全控制的高级场景。 |

### 普通字符串简写

当你传入普通 `str` 时，SDK 会自动将其规范化为 `TemplatedSystemInstructions(sections=[SystemInstructionSection(content=...)])`，默认段落标题为 `"user_system_instructions"`。agent 会保留其默认的运行时指令、工作区上下文、技能发现指南和工具使用约定。

```python
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    system_instructions=(
        "Focus on Python 3.10+ type safety. Prefer concise explanations and "
        "cite exact file paths and line numbers for every finding."
    ),
)

async with Agent(config) as agent:
    response = await agent.chat("Review src/parser.py for typing issues.")
    print(await response.text())
```

### 模板化系统指令

当你希望用 `identity` 覆盖 agent 的人设并追加一个或多个命名 `SystemInstructionSection` 块，同时保持默认脚手架完整时，请使用 `TemplatedSystemInstructions`。

*   `TemplatedSystemInstructions(identity: str | None = None, sections: list[SystemInstructionSection] = [])`
*   `SystemInstructionSection(content: str, title: str = "user_system_instructions")`

不同的段落标题有助于组织领域规则、输出约定以及针对特定[自定义或内置工具](https://antigravity.google/docs/sdk/tools)的指南：

```python
from google.antigravity import (
    Agent,
    LocalAgentConfig,
    SystemInstructionSection,
    TemplatedSystemInstructions,
)


def check_style_guide(language: str) -> str:
    """Returns style guide rules for the specified programming language."""
    if language.lower() == "python":
        return "Use snake_case for functions and variables, CamelCase for classes."
    return "No language-specific rules configured."


instructions = TemplatedSystemInstructions(
    identity=(
        "You are a senior code quality reviewer. Review changes for "
        "readability, maintainability, and adherence to project style rules."
    ),
    sections=[
        SystemInstructionSection(
            title="review_criteria",
            content=(
                "- Prioritize correctness and clarity over micro-optimizations.\n"
                "- Require descriptive function and variable names."
            ),
        ),
        SystemInstructionSection(
            title="tool_guidance",
            content=(
                "Always call `check_style_guide` before commenting on naming "
                "or formatting conventions."
            ),
        ),
    ],
)

config = LocalAgentConfig(
    system_instructions=instructions,
    tools=[check_style_guide],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Review this Python function: `def COMPUTE_TOTAL(X): return X * 2`"
    )
    print(await response.text())
```

### 自定义系统指令

仅当你需要替换整个默认系统提示词时，才使用 `CustomSystemInstructions(text: str, title: str | None = None)`。

*   `text`：直接发送给运行时的原始系统提示词正文。
*   `title`：可选的段标签名称（默认 `None`）。当设为非空字符串时，运行时会用 `<title>...</title>` 标签渲染 `text`（将 `title` 中的空格替换为下划线，例如 `"My Agent"` 变为 `<My_Agent>`），而不是默认的通用 `<System>` 包装。

注意

`CustomSystemInstructions` 会移除所有内置脚手架和动态环境上下文，包括活动工作区路径、应用数据存储路径、技能发现指令、子 agent 协调规则以及默认的安全和工具协议。如果你的 agent 依赖其中任何上下文，请自行组装并注入到 `text` 中。

```python
import os
import sys
from google.antigravity import Agent, CustomSystemInstructions, LocalAgentConfig

workspace = os.getcwd()
prompt_text = f"""
<identity>
You are a security-focused code auditor. Report concrete vulnerabilities with
file paths, severity ratings, and minimal remediation diffs.
</identity>

<environment>
Operating system: {sys.platform}
Workspace root: {workspace}
</environment>

<rules>
- Never modify files or execute destructive commands.
- Quote the relevant lines before recommending a fix.
</rules>
""".strip()

config = LocalAgentConfig(
    system_instructions=CustomSystemInstructions(
        text=prompt_text,
        title="auditor_system_prompt",
    ),
)

async with Agent(config) as agent:
    response = await agent.chat("Audit this snippet: `eval(user_input)`")
    print(await response.text())
```

### 子 agent 指令

使用 `types.SubagentConfig` 配置的静态子 agent 接受相同的 `system_instructions: str | SystemInstructions | None` 字段：

*   `None` 继承根 agent 的 `system_instructions`。
*   普通 `str` 和 `TemplatedSystemInstructions` 会追加到子 agent 的默认指令中（或覆盖其身份）。
*   `CustomSystemInstructions` 替换子 agent 默认的 `<identity>` 段落，同时保留其余内置子 agent 运行时段落（不同于根级别的 `CustomSystemInstructions`，后者会替换整个系统提示词）。

```python
from google.antigravity import (
    LocalAgentConfig,
    SystemInstructionSection,
    TemplatedSystemInstructions,
    types,
)

reviewer = types.SubagentConfig(
    name="security_reviewer",
    description="Audits diffs for injection, auth, and secret-handling issues.",
    system_instructions=TemplatedSystemInstructions(
        identity="You are an application security specialist.",
        sections=[
            SystemInstructionSection(
                title="scope",
                content="Report high-confidence security findings only.",
            ),
        ],
    ),
)

config = LocalAgentConfig(subagents=[reviewer])
```

关于子 agent 工具作用域、模型覆盖和技能继承，参见[子 agent（Subagents）](https://antigravity.google/docs/sdk/subagents)。

## 使用 `AgentBehavior` 控制交互风格

在 `CapabilitiesConfig(agent_behavior=...)` 上设置 `AgentBehavior`（或对静态子 agent 使用 `types.SubagentCapabilities(agent_behavior=...)`），以调整运行时如何组织规划、自主性和提示词大小。

| 枚举成员 | 值 | 默认 | 行为 |
| --- | --- | --- | --- |
| `AgentBehavior.AUTONOMOUS` | `"autonomous"` | 是 | 非交互式执行。指示 agent 端到端地解决任务，不等待人类输入。 |
| `AgentBehavior.INTERACTIVE` | `"interactive"` | 否 | 协作式执行。指示 agent 呈现计划、检查假设并跨轮次与用户协作；启用规划模式和内置斜杠命令。 |
| `AgentBehavior.MINIMAL` | `"minimal"` | 否 | 面向小上下文和设备端模型的紧凑提示词配置。将默认指令精简为核心身份、准则和沟通风格。 |

```python
from google.antigravity import (
    AgentBehavior,
    CapabilitiesConfig,
    LocalAgentConfig,
)

config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
    ),
)
```

提示

在配置实例上调用 `.lightweight()`（例如 `LocalAgentConfig().lightweight()`）会返回一个副本，自动设置 `AgentBehavior.MINIMAL`，同时启用 `BuiltinTools.minimal()`、禁用子 agent，并采用紧凑的压缩阈值。`LiteRTAgentConfig` 会自动应用这些轻量级默认值。参见[模型与配置（Models and configuration）](https://antigravity.google/docs/sdk/models)和[本地模型（Local models）](https://antigravity.google/docs/sdk/local-models)。

## 以编程方式运行内置斜杠命令

你可以将结构化的 `types.SlashCommand` 部分前置到提示词序列中，以触发内置脚手架命令，而无需依赖原始字符串解析。`SlashCommand` 和 `BuiltinSlashCommandName` 都从 `google.antigravity.types` 导出：

*   `types.BuiltinSlashCommandName.PLAN`（`"plan"`）：指示 agent 检查任务，在 `app_data_dir` 下生成结构化的 Markdown 实施计划产物，并在实施前暂停等待审查。
*   `types.SlashCommand(name: BuiltinSlashCommandName)`：不可变的 `Content` 原语，与文本或媒体附件一起包含在提示词列表中。

将 `SlashCommand(name=BuiltinSlashCommandName.PLAN)` 与 `AgentBehavior.INTERACTIVE` 以及允许文件操作的政策配对，使 agent 能够将计划产物写入 `app_data_dir`（必须是绝对路径；参见[会话与上下文（Sessions and context）](https://antigravity.google/docs/sdk/sessions)）：

```python
import pathlib
import tempfile
from google.antigravity import (
    Agent,
    AgentBehavior,
    CapabilitiesConfig,
    LocalAgentConfig,
    policy,
    types,
)

with tempfile.TemporaryDirectory() as tmpdir:
    config = LocalAgentConfig(
        workspaces=[tmpdir],
        app_data_dir=tmpdir,
        policies=[policy.allow_all()],
        capabilities=CapabilitiesConfig(
            agent_behavior=AgentBehavior.INTERACTIVE,
        ),
    )

    async with Agent(config) as agent:
        prompt = [
            types.SlashCommand(name=types.BuiltinSlashCommandName.PLAN),
            "Build a CLI utility that validates CSV files against a schema.",
        ]
        response = await agent.chat(prompt)
        print(await response.text())

        # Inspect generated Markdown plan artifacts in app_data_dir
        for plan_path in pathlib.Path(tmpdir).rglob("*.md"):
            print(f"Generated plan artifact: {plan_path}")
```

## 设置人在环路（human-in-the-loop）问题

当提示词存在歧义时，交互式 agent 可以在轮次中途暂停，使用 `ask_question` 工具向用户提出结构化的多选题或自由格式问题。启用此流程需要三个部分：

*   **选择启用 `BuiltinTools.ASK_QUESTION`**：`BuiltinTools.ASK_QUESTION` 不包含在 `BuiltinTools.default()` 中。请用 `enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION]` 显式添加它，以便运行时向模型暴露 `ask_question`。
*   **使用 `AgentBehavior.INTERACTIVE`**：配置 `CapabilitiesConfig(agent_behavior=AgentBehavior.INTERACTIVE)`，让 agent 进行协作而不是静默猜测。
*   **注册交互钩子**：为终端提示附加 `interactive.AskQuestionHook()`，为 web 或应用 UI 实现自定义 `@hooks.on_interaction` 处理器，或使用 `interactive.run_interactive_loop()` 启动会话。

注意

仅设置 `agent_behavior=AgentBehavior.INTERACTIVE`（或调用 `run_interactive_loop()`）并不会启用 `ask_question`。当你希望模型调用 `ask_question` 时，请始终在 `CapabilitiesConfig.enabled_tools` 中包含 `BuiltinTools.ASK_QUESTION`。

### 使用 `AskQuestionHook` 在终端中提示

`AskQuestionHook`（来自 `google.antigravity.utils.interactive`）在终端中渲染传入的问题，并将用户的选择返回给活动轮次：

```python
import sys
from google.antigravity import (
    Agent,
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)
from google.antigravity.utils import interactive

config = LocalAgentConfig(
    system_instructions=(
        "When a request is underspecified, call `ask_question` to clarify "
        "requirements before making changes."
    ),
    hooks=[interactive.AskQuestionHook()],
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
        enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
    ),
)

async with Agent(config) as agent:
    response = await agent.chat("Set up testing for this project.")
    async for token in response:
        sys.stdout.write(token)
        sys.stdout.flush()
    print()
```

### 运行交互式开发 REPL

对于本地原型开发，`run_interactive_loop(config, agent_class=Agent)` 会启动一个多轮终端 REPL，它会自动附加 `AskQuestionHook`、设置 `AgentBehavior.INTERACTIVE`，并将默认的 `confirm_run_command()` 拒绝规则升级为交互式确认提示。请在 `enabled_tools` 中包含 `BuiltinTools.ASK_QUESTION`，以便 agent 在会话期间提出结构化问题：

```python
from google.antigravity import (
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)
from google.antigravity.utils.interactive import run_interactive_loop

config = LocalAgentConfig(
    system_instructions="Collaborate with the user and clarify ambiguous goals.",
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
        enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
    ),
)

await run_interactive_loop(config)
```

### 以编程方式处理问题

在非终端应用中，注册一个接受 `types.AskQuestionInteractionSpec` 并返回 `types.QuestionHookResult` 的 `@hooks.on_interaction` 钩子：

```python
from google.antigravity import hooks, types


@hooks.on_interaction
async def answer_questions(
    spec: types.AskQuestionInteractionSpec,
) -> types.QuestionHookResult:
    responses: list[types.QuestionResponse] = []
    for entry in spec.questions:
        # Route entry.question and entry.options to your UI or workflow
        if entry.options:
            responses.append(
                types.QuestionResponse(
                    selected_option_ids=[entry.options[0].id],
                )
            )
        else:
            responses.append(
                types.QuestionResponse(freeform_response="Use pytest.")
            )
    return types.QuestionHookResult(responses=responses)
```

完整的工具组配置参见[工具与技能（Tools and skills）](https://antigravity.google/docs/sdk/tools)。完整的 `on_interaction` 钩子接口和生命周期阶段参见[生命周期钩子与触发器（Lifecycle hooks and triggers）](https://antigravity.google/docs/sdk/lifecycle)。

## 示例代码

在 GitHub 上的 SDK 仓库中探索可运行的脚本：

*   [`persona_config.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persona_config.py)：带自定义段落的模板化系统指令，以及完整的 `CustomSystemInstructions` 覆盖。
*   [`slash_commands.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/slash_commands.py)：使用 `types.SlashCommand` 和 `AgentBehavior.INTERACTIVE` 以编程方式执行 `/plan`。
*   [`human_in_the_loop.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/human_in_the_loop.py)：使用 `AskQuestionHook` 的交互式澄清提示（如前面所示，将 `BuiltinTools.ASK_QUESTION` 添加到 `enabled_tools`）。

## 后续步骤

*   [流式传输与多模态（Streaming and multimodal）](https://antigravity.google/docs/sdk/streaming)：流式返回响应 token 和思考过程，附加媒体，并取消进行中的轮次。
*   [工具与技能（Tools and skills）](https://antigravity.google/docs/sdk/tools)：配置 `BuiltinTools`、自定义 Python 工具和 Agent Skills。
*   [生命周期钩子与触发器（Lifecycle hooks and triggers）](https://antigravity.google/docs/sdk/lifecycle)：使用钩子拦截交互、轮次和工具调用。
*   [策略与沙箱（Policies and sandboxing）](https://antigravity.google/docs/sdk/policies)：将交互式 agent 与 `ask_user` 批准规则和命令沙箱配对。
