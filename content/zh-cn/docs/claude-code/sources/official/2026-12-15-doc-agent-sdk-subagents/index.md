---
title: "文档：SDK 中的子智能体（Subagents in the SDK）"
linkTitle: "SDK 子智能体"
date: 2026-12-15
originalTitle: "Subagents in the SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/subagents"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：子智能体是主智能体可以派生的独立智能体实例，用来隔离上下文、并行运行分析并应用专门指令。文档列出三种创建方式：在 query() 选项的 agents 参数中编程定义（推荐）、在 .claude/agents/ 中用 Markdown 文件定义，以及内置的 general-purpose 子智能体。AgentDefinition 配置包含 description、prompt、tools、disallowedTools、model、skills、memory、mcpServers、maxTurns、background 等字段，其中 skills 最多预加载前 32 个不同名称。默认子智能体在后台运行，也可以要求 Claude 等待，或从 Claude Code v2.1.302 起通过 subagent_type: "fork" 启动 fork。文档还说明子智能体的继承内容、检测与恢复方式、工具限制，以及深度、并发和花费上限。

**保留理由**：提供 AgentDefinition 字段、子智能体创建与调用、恢复、工具限制及深度/并发/花费上限的环境变量与选项细节。

---

SDK 中的子智能体（Subagents in the SDK）

> 定义并调用子智能体（subagents），以便在 Claude Agent SDK 应用中隔离上下文、并行运行任务并应用专门指令。

子智能体（Subagents）是独立于主 agent 的 agent 实例，你的主 agent 可以派生它们来处理聚焦的子任务。使用子智能体可以隔离上下文、并行运行多个分析，并应用专门指令，而无需把这些内容加入主 agent 的提示词。

## 概述

你可以通过三种方式创建子智能体：

* **编程方式（Programmatically）**：使用 `query()` 选项中的 `agents` 参数。参见 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#agentdefinition) 和 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#agentdefinition) 参考文档
* **基于文件系统（Filesystem-based）**：在 `.claude/agents/` 目录中将 agent 定义为 markdown 文件。参见[将子智能体定义为文件](https://code.claude.com/docs/en/sub-agents.md)
* **内置通用型（Built-in general-purpose）**：Claude 可以随时通过 Agent 工具调用内置的 `general-purpose` 子智能体，无需你定义任何内容

本指南聚焦于编程方式，这是 SDK 应用推荐的方式。

## 使用子智能体的好处

因为子智能体是独立的 agent 实例，将工作委派给它们会带来四项好处：

* **上下文隔离（Context isolation）**：每个子智能体在自己的对话中运行，除非该子智能体是一个 [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)，否则对话从空白开始。无论哪种情况，中间的工具调用和结果都留在子智能体内部；只有最终消息返回给父级。一个 `research-assistant` 子智能体可以探索几十个文件，而其中任何内容都不会累积到主对话中。父级收到的是简洁摘要，而不是子智能体读取的每个文件。关于子智能体上下文中确切包含的内容，参见[子智能体继承什么](#what-subagents-inherit)。
* **并行化（Parallelization）**：多个子智能体可以并发运行，因此相互独立的子任务会在最慢的那个子任务所需的时间内完成，而不是所有任务时间之和。在代码审查期间，你可以同时运行 `style-checker`、`security-scanner` 和 `test-coverage` 子智能体，而不必按顺序运行。
* **专门指令和知识（Specialized instructions and knowledge）**：每个子智能体都可以有量身定制的系统提示词，带有特定专业知识、最佳实践和约束。一个 `database-migration` 子智能体可以具备关于 SQL 最佳实践、回滚策略和数据完整性检查的详细知识，而这些知识放在主 agent 的指令中只会成为不必要的噪音。
* **工具限制（Tool restrictions）**：子智能体可以限制为特定工具，从而降低意外操作的风险。一个 `doc-reviewer` 子智能体可能只能访问 Read 和 Grep 工具，确保它可以分析但绝不会意外修改你的文档文件。

## 创建子智能体

### 编程定义（推荐）

使用 `agents` 参数直接在代码中定义子智能体。Claude 通过 `Agent` 工具调用子智能体。

本页大多数示例只打印最终结果。要确认 Claude 确实委派给了子智能体而不是直接回答，参见[检测子智能体调用](#detect-subagent-invocation)。

此示例创建两个子智能体：一个具有只读访问权限的代码审查者，以及一个可以执行命令的测试运行器。

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition


async def main():
    async for message in query(
        prompt="Review the authentication module for security issues",
        options=ClaudeAgentOptions(
            # Auto-approve these tools
            allowed_tools=["Read", "Grep", "Glob", "Agent", "Bash(npm test *)"],
            agents={
                "code-reviewer": AgentDefinition(
                    # description tells Claude when to use this subagent
                    description="Expert code review specialist. Use for quality, security, and maintainability reviews.",
                    # prompt defines the subagent's behavior and expertise
                    prompt="""You are a code review specialist with expertise in security, performance, and best practices.

When reviewing code:
- Identify security vulnerabilities
- Check for performance issues
- Verify adherence to coding standards
- Suggest specific improvements

Be thorough but concise in your feedback.""",
                    # tools restricts what the subagent can do (read-only here)
                    tools=["Read", "Grep", "Glob"],
                    # model overrides the default model for this subagent
                    model="sonnet",
                ),
                "test-runner": AgentDefinition(
                    description="Runs and analyzes test suites. Use for test execution and coverage analysis.",
                    prompt="""You are a test execution specialist. Run tests and provide clear analysis of results.

Focus on:
- Running test commands
- Analyzing test output
- Identifying failing tests
- Suggesting fixes for failures""",
                    # Bash access lets this subagent run test commands
                    tools=["Bash", "Read", "Grep"],
                ),
            },
        ),
    ):
        if hasattr(message, "result"):
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Review the authentication module for security issues",
  options: {
    // Auto-approve these tools
    allowedTools: ["Read", "Grep", "Glob", "Agent", "Bash(npm test *)"],
    agents: {
      "code-reviewer": {
        // description tells Claude when to use this subagent
        description:
          "Expert code review specialist. Use for quality, security, and maintainability reviews.",
        // prompt defines the subagent's behavior and expertise
        prompt: `You are a code review specialist with expertise in security, performance, and best practices.

When reviewing code:
- Identify security vulnerabilities
- Check for performance issues
- Verify adherence to coding standards
- Suggest specific improvements

Be thorough but concise in your feedback.`,
        // tools restricts what the subagent can do (read-only here)
        tools: ["Read", "Grep", "Glob"],
        // model overrides the default model for this subagent
        model: "sonnet"
      },
      "test-runner": {
        description:
          "Runs and analyzes test suites. Use for test execution and coverage analysis.",
        prompt: `You are a test execution specialist. Run tests and provide clear analysis of results.

Focus on:
- Running test commands
- Analyzing test output
- Identifying failing tests
- Suggesting fixes for failures`,
        // Bash access lets this subagent run test commands
        tools: ["Bash", "Read", "Grep"]
      }
    }
  }
})) {
  if ("result" in message) console.log(message.result);
}
```

### AgentDefinition 配置

| 字段 | 类型 | 必填 | 描述 |
| :- | :- | :- | :- |
| `description` | `string` | 是 | 何时使用此 agent 的自然语言描述 |
| `prompt` | `string` | 是 | 定义该 agent 角色和行为的系统提示词 |
| `tools` | `string[]` | 否 | 此 agent 可用的工具名称数组；列出某个工具并不会[预先批准](https://code.claude.com/docs/en/agent-sdk/permissions.md#allow-and-deny-rules)它。如果省略，则继承[子智能体可用的每个工具](https://code.claude.com/docs/en/sub-agents.md#available-tools) |
| `disallowedTools` | `string[]` | 否 | 要从 agent 的工具集中移除的工具名称数组。也接受 MCP 服务器级模式：`mcp__server` 或 `mcp__server__*` 移除该服务器的所有工具，`mcp__*` 移除任何服务器的所有 MCP 工具 |
| `model` | `string` | 否 | 对此 agent 的模型覆盖。接受 `'fable'`、`'opus'`、`'sonnet'`、`'haiku'`、`'inherit'` 等别名或完整模型 ID。`'inherit'` 使用生成此 agent 的 agent 的模型。省略 `model` 时，Claude Code 按[子智能体模型顺序](https://code.claude.com/docs/en/sub-agents.md#choose-a-model)选择模型 |
| `skills` | `string[]` | 否 | 启动时要预加载到 agent 上下文中的技能名称列表。列表中最多预加载[前 32 个不同名称](https://code.claude.com/docs/en/sub-agents.md#preload-skills-into-subagents)。未列出的技能仍可通过 Skill 工具调用 |
| `memory` | `'user' \| 'project' \| 'local'` | 否 | 此 agent 的记忆来源 |
| `mcpServers` | `(string \| object)[]` | 否 | 要添加到此 agent 继承的任何服务器之中的 MCP 服务器，可通过名称或内联配置指定 |
| `initialPrompt` | `string` | 否 | 当此 agent 作为主线程 agent 运行时，自动提交为第一个用户回合。当该 agent 作为子智能体被调用时忽略 |
| `maxTurns` | `number` | 否 | agent 停止前允许的最大 agentic 回合数。当 agent 达到限制时，Claude Code 返回的输出会标记为部分结果，你可以[恢复该 agent](#resume-subagents)以继续。部分结果标记需要 Claude Code v2.1.246 或更高版本 |
| `autoCompactWindow` | `number` | 否 | 当此 agent 作为子智能体运行时，将其[自动压缩窗口](https://code.claude.com/docs/en/sub-agents.md#subagent-auto-compact-window)降低到 `100000` 或更多 token。需要 TypeScript Agent SDK v0.3.296 或更高版本。Python SDK 的 [`AgentDefinition`](https://code.claude.com/docs/en/agent-sdk/python#agentdefinition) 没有此字段 |
| `background` | `boolean` | 否 | 调用此 agent 时将其作为非阻塞的后台任务运行 |
| `omitClaudeMd` | `boolean` | 否 | 将用户、项目和本地 CLAUDE.md 文件排除在此 agent 的初始上下文之外；托管策略文件仍会加载。当该 agent 作为主线程 agent 运行时忽略。需要 TypeScript Agent SDK v0.3.271 或更高版本。Python SDK 的 [`AgentDefinition`](https://code.claude.com/docs/en/agent-sdk/python#agentdefinition) 没有此字段 |
| `effort` | `'low' \| 'medium' \| 'high' \| 'xhigh' \| 'max' \| number` | 否 | 此 agent 的推理努力级别 |
| `permissionMode` | `PermissionMode` | 否 | 此 agent 内工具执行的权限模式。[子智能体继承规则](https://code.claude.com/docs/en/agent-sdk/permissions.md#available-modes)决定它何时适用 |

在 Python SDK 中，像 `disallowedTools` 和 `mcpServers` 这样的多词字段名保留其 camelCase 拼写，以匹配传输格式，而不是遵循 Python 的 snake\_case 约定。详情参见 [`AgentDefinition` 参考](https://code.claude.com/docs/en/agent-sdk/python#agentdefinition)。

#### 选择 Claude 是否等待子智能体

默认情况下，你主 agent 派生的子智能体[在后台运行](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)。Agent 工具的结果带有 `status: "async_launched"`，报告会在稍后的回合中到达。

当 Claude 的下一步操作需要该报告时，它会等待：调用会阻塞并返回 `status: "completed"`。你可以在提示词中要求 Claude 等待，或在 agent 定义中将其保持在后台：

* **在提示词中**：要求 Claude 等待，例如「运行 test-runner agent 并等待它完成」
* **在定义中**：将 `background` 设为 `true` 以使该 agent 保持在后台

### 基于文件系统的定义（备选）

你也可以在 `.claude/agents/` 目录中将子智能体定义为 markdown 文件。有关这种方式的详情，参见 [Claude Code 子智能体文档](https://code.claude.com/docs/en/sub-agents.md)。编程定义的 agent 会覆盖同名的基于文件系统的 agent。

> [!NOTE]
>
> 当 Claude 调用 Agent 工具而未指定 `subagent_type` 时，它会得到内置的 `general-purpose` 子智能体，即使你没有定义任何自己的 agent，Claude 也可以派生它。设置 [`CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1`](https://code.claude.com/docs/en/env-vars) 会移除该默认值，此时这样的调用会失败并返回 [`subagent_type is required`](https://code.claude.com/docs/en/errors#subagent-type-is-required)。

## 子智能体继承什么

除非子智能体是一个 [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)，否则其上下文窗口从空白开始，没有父级对话，但也不是空的。你从父级传递给子智能体的唯一内容是 Agent 工具的提示词字符串，因此请把子智能体需要的任何文件路径、错误消息或决策直接写进该提示词。

拥有 [`SendMessage`](https://code.claude.com/docs/en/tools-reference) 工具的子智能体在启动时会得到当前会话中正在运行的其他具名 agent 的列表，因此它知道可以向哪些名称发送消息。Claude Code 会自动将该列表添加到子智能体的第一个回合中。[fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation) 不会得到该列表，因为它继承的是父级对话。

子智能体还会继承主会话的扩展思考（extended thinking）配置。

下表列出了非 fork 子智能体的上下文包含什么、不包含什么。

| 子智能体接收 | 子智能体不接收 |
| :- | :- |
| 自己的系统提示词（`AgentDefinition.prompt`）以及 Agent 工具的提示词 | 父级的对话历史或工具结果 |
| 项目 CLAUDE.md（通过 [`settingSources`](https://code.claude.com/docs/en/agent-sdk/claude-code-features#control-filesystem-settings-with-settingsources) 加载）。设置了 [`omitClaudeMd`](#agentdefinition-configuration) 的 agent 启动时不包含它 | 预加载的技能内容，除非列在 `AgentDefinition.skills` 中 |
| 工具定义（继承自父级，或 `tools` 中的子集，[后台运行时会被过滤](https://code.claude.com/docs/en/sub-agents.md#available-tools)） | 父级的系统提示词 |

> [!NOTE]
>
> 父级会收到子智能体的最终报告，但可能会在自己的回复中对其进行摘要。要在面向用户的回复中逐字保留子智能体输出，请在你传递给主 `query()` 调用的提示词或 `systemPrompt` 选项中包含这样做的指令。
>
> 在 v2.1.210 及更高版本中，Claude Code 在父级读取最终消息之前会[扫描最终消息中的指令形态模式](https://code.claude.com/docs/en/sub-agents.md#subagent-output-scanning)。扫描对三类模式区别对待：
>
> * **控制标签模仿（Control-tag imitation）**：Claude Code 会就地中和只有 harness 才会发出的标签，例如 `<system-reminder>` 块。它会在左尖括号后插入一个反斜杠，不删除任何内容。
> * **权限配置提及（Permission-configuration mentions）**：Claude Code 会原样保留对权限配置的引用，例如 `.claude/settings.json`、`bypassPermissions` 或 `--dangerously-skip-permissions`。
> * **回合标记（Turn markers）**：以 `Human:` 或 `Assistant:` 开头的行会在冒号前加上一个反斜杠，使该消息无法模仿对话回合边界。
>
> 对于控制标签或权限配置匹配，Claude Code 会在前面添加一行 `[harness: ...]` 标记，指明匹配到的模式；回合标记匹配不会添加该标记行。这就是扫描所做的全部修改：它从不删除或改写子智能体的文本。

导致子智能体提前结束的 API 错误（例如速率限制）绝不会作为其结果传递。关于前台和后台行为，参见[子智能体中的 API 错误](https://code.claude.com/docs/en/sub-agents.md#api-errors-in-subagents)。

## 调用子智能体

### 自动调用

Claude 会根据任务和每个子智能体的 `description` 自动决定何时调用子智能体。例如，一个描述为「用于查询调优的性能优化专家」的 `performance-optimizer` 子智能体适合处理关于优化查询的提示词。

编写清晰、具体的描述，以便 Claude 能将任务匹配到正确的子智能体。

### 显式调用

要请求特定的子智能体，在提示词中按其名称提及它：

```text
"Use the code-reviewer agent to check the authentication module"
```

### Fork 子智能体

[fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation) 是一种复制到目前为止的对话而不是重新开始的子智能体。从 Claude Code v2.1.302 起，Claude 可以在你的应用中无需任何配置就启动 fork，只需调用 Agent 工具并传入 `subagent_type: "fork"`。

要阻止 Claude 启动 fork，添加一条 [`Agent(fork)` 拒绝规则](https://code.claude.com/docs/en/agent-sdk/permissions#allow-and-deny-rules)：

```python Python
options = ClaudeAgentOptions(
    # Deny only the fork subagent type; other subagents still run
    disallowed_tools=["Agent(fork)"],
)
```

```typescript TypeScript
const options = {
  // Deny only the fork subagent type; other subagents still run
  disallowedTools: ["Agent(fork)"]
};
```

### 动态 agent 配置

你可以根据运行时条件动态创建 agent 定义。此示例创建一个具有不同严格程度的安全审查者，对严格审查使用能力更强的模型。

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition


# Factory function that returns an AgentDefinition
# This pattern lets you customize agents based on runtime conditions
def create_security_agent(security_level: str) -> AgentDefinition:
    is_strict = security_level == "strict"
    return AgentDefinition(
        description="Security code reviewer",
        # Customize the prompt based on strictness level
        prompt=f"You are a {'strict' if is_strict else 'balanced'} security reviewer...",
        tools=["Read", "Grep", "Glob"],
        # Key insight: use a more capable model for high-stakes reviews
        model="opus" if is_strict else "sonnet",
    )


async def main():
    # The agent is created at query time, so each request can use different settings
    async for message in query(
        prompt="Review this PR for security issues",
        options=ClaudeAgentOptions(
            allowed_tools=["Read", "Grep", "Glob", "Agent"],
            agents={
                # Call the factory with your desired configuration
                "security-reviewer": create_security_agent("strict")
            },
        ),
    ):
        if hasattr(message, "result"):
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query, type AgentDefinition } from "@anthropic-ai/claude-agent-sdk";

// Factory function that returns an AgentDefinition
// This pattern lets you customize agents based on runtime conditions
function createSecurityAgent(securityLevel: "basic" | "strict"): AgentDefinition {
  const isStrict = securityLevel === "strict";
  return {
    description: "Security code reviewer",
    // Customize the prompt based on strictness level
    prompt: `You are a ${isStrict ? "strict" : "balanced"} security reviewer...`,
    tools: ["Read", "Grep", "Glob"],
    // Key insight: use a more capable model for high-stakes reviews
    model: isStrict ? "opus" : "sonnet"
  };
}

// The agent is created at query time, so each request can use different settings
for await (const message of query({
  prompt: "Review this PR for security issues",
  options: {
    allowedTools: ["Read", "Grep", "Glob", "Agent"],
    agents: {
      // Call the factory with your desired configuration
      "security-reviewer": createSecurityAgent("strict")
    }
  }
})) {
  if ("result" in message) console.log(message.result);
}
```

## 检测子智能体调用

Claude 通过 Agent 工具调用子智能体。要检测何时调用了子智能体，检查 `name` 为 `"Agent"` 的 `tool_use` 块。

来自子智能体上下文内部的消息包含 `parent_tool_use_id` 字段。在 TypeScript 中，子智能体产生的每条 assistant 和 user 消息还携带 [`agent_id`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkassistantmessage)：即该子智能体[任务事件](https://code.claude.com/docs/en/agent-sdk/typescript.md#sdktaskstartedmessage)的 `task_id`。当你[恢复该子智能体](#resume-subagents)时，`agent_id` 保持不变。`agent_id` 需要 TypeScript Agent SDK v0.3.292 或更高版本。

> [!NOTE]
>
> 该工具在 `tool_use` 块中显示为 `"Agent"`，但在 `system:init` 工具列表中显示为 `"Task"`。在 Claude Code v2.1.63 之前，`tool_use` 块也将其命名为 `"Task"`。为了让检测在各 SDK 版本间都有效，请同时匹配 `block.name` 中的这两个值。

消息结构在 SDK 之间有所不同。在 Python 中，你通过 `message.content` 直接访问内容块。在 TypeScript 中，`SDKAssistantMessage` 包装了 Claude API 消息，因此你通过 `message.message.content` 访问内容。

此示例遍历流式消息，在调用子智能体时以及后续消息源自该子智能体执行上下文内部时记录日志。TypeScript 版本还会记录每条携带 `agent_id` 的子智能体消息的 `agent_id`。

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition, ToolUseBlock


async def main():
    async for message in query(
        prompt="Use the code-reviewer agent to review this codebase",
        options=ClaudeAgentOptions(
            allowed_tools=["Read", "Glob", "Grep", "Agent"],
            agents={
                "code-reviewer": AgentDefinition(
                    description="Expert code reviewer.",
                    prompt="Analyze code quality and suggest improvements.",
                    tools=["Read", "Glob", "Grep"],
                )
            },
        ),
    ):
        # Check for subagent invocation. Match both names: older SDK
        # versions emitted "Task", current versions emit "Agent".
        if hasattr(message, "content") and message.content:
            for block in message.content:
                if isinstance(block, ToolUseBlock) and block.name in (
                    "Task",
                    "Agent",
                ):
                    print(f"Subagent invoked: {block.input.get('subagent_type')}")

        # Check if this message is from within a subagent's context
        if hasattr(message, "parent_tool_use_id") and message.parent_tool_use_id:
            print("  (running inside subagent)")

        if hasattr(message, "result"):
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Use the code-reviewer agent to review this codebase",
  options: {
    allowedTools: ["Read", "Glob", "Grep", "Agent"],
    agents: {
      "code-reviewer": {
        description: "Expert code reviewer.",
        prompt: "Analyze code quality and suggest improvements.",
        tools: ["Read", "Glob", "Grep"]
      }
    }
  }
})) {
  const msg = message as any;

  // Check for subagent invocation. Match both names: older SDK versions
  // emitted "Task", current versions emit "Agent".
  for (const block of msg.message?.content ?? []) {
    if (block.type === "tool_use" && (block.name === "Task" || block.name === "Agent")) {
      console.log(`Subagent invoked: ${block.input.subagent_type}`);
    }
  }

  // Check if this message is from within a subagent's context
  if (msg.parent_tool_use_id) {
    console.log("  (running inside subagent)");
    // On assistant and user messages, agent_id matches the task_id
    // on that subagent's task_started and other task events
    if (msg.agent_id) {
      console.log(`  agent_id: ${msg.agent_id}`);
    }
  }

  if ("result" in message) {
    console.log(message.result);
  }
}
```

## 恢复子智能体

你可以恢复子智能体，让它从上次中断处继续，而不是重新开始。恢复后的子智能体保留其完整的对话历史，包括所有先前的工具调用、结果和推理。

当子智能体在其 [`maxTurns`](#agentdefinition-configuration) 限制处停止时，Claude Code 会在 Agent 工具结果中将输出标记为部分结果，以便 Claude 知道该次运行尚未完成。

### 从代码中恢复子智能体

当子智能体完成时，Agent 工具结果包含一个文本块，其中有 `agentId: <id>`。内置的 [`Explore` 和 `Plan` agent](https://code.claude.com/docs/en/sub-agents#built-in-subagents) 可能不会将该 ID 写入该文本，因此当你需要恢复时，请使用自定义 agent 或 `general-purpose`。要以编程方式恢复子智能体：

1. **捕获会话 ID**：在第一次查询期间从消息中提取 `session_id`
2. **提取 agent ID**：从 Agent 工具结果文本中解析 `agentId`
3. **恢复会话**：在第二次查询的选项中传入 `resume: sessionId`，并在提示词中包含该 agent ID。每次 `query()` 调用默认都会启动新会话，你必须恢复同一个会话才能访问子智能体的对话记录。

> [!NOTE]
>
> 使用自定义 agent 时，在两次查询的 `agents` 参数中传入相同的 agent 定义。

下面的示例定义了一个自定义的 `endpoint-finder` agent。第一次查询运行它，并从 Agent 工具结果中捕获会话 ID 和 agent ID；然后第二次查询恢复该会话，以提出一个需要第一次分析上下文才能回答的后续问题。

```python Python
import asyncio
import re
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition, ToolResultBlock

AGENTS = {
    "endpoint-finder": AgentDefinition(
        description="Locates and catalogs API endpoints in a codebase.",
        prompt="You find and document API endpoints. Report each endpoint's path, method, and handler.",
        tools=["Read", "Grep", "Glob"],
    )
}


def extract_agent_id(block: ToolResultBlock) -> str | None:
    """Extract agentId from an Agent tool result's text content."""
    parts = block.content if isinstance(block.content, list) else [{"text": block.content}]
    for part in parts:
        if match := re.search(r"agentId:\s*([\w-]+)", part.get("text") or ""):
            return match.group(1)
    return None


async def main():
    agent_id = None
    session_id = None

    # First invocation - run the endpoint-finder subagent
    try:
        async for message in query(
            prompt="Use the endpoint-finder agent to find all API endpoints in this codebase",
            options=ClaudeAgentOptions(allowed_tools=["Read", "Grep", "Glob", "Agent"], agents=AGENTS),
        ):
            # Capture session_id from ResultMessage (needed to resume this session)
            if hasattr(message, "session_id"):
                session_id = message.session_id
            # Search tool results for the agentId trailer
            for block in getattr(message, "content", None) or []:
                if isinstance(block, ToolResultBlock):
                    agent_id = extract_agent_id(block) or agent_id
            # Print the final result
            if hasattr(message, "result"):
                print(message.result)
    except Exception as error:
        # A single-shot query() raises after yielding an error result,
        # so session_id and agent_id have already been captured by the loop above.
        print(f"Session ended with an error: {error}")

    # Second invocation - resume and ask follow-up
    if agent_id and session_id:
        async for message in query(
            prompt=f"Resume agent {agent_id} and list the top 3 most complex endpoints",
            options=ClaudeAgentOptions(
                allowed_tools=["Read", "Grep", "Glob", "Agent"], agents=AGENTS, resume=session_id
            ),
        ):
            if hasattr(message, "result"):
                print(message.result)
    else:
        print("No agentId found in the first query, so there is no subagent to resume.")


asyncio.run(main())
```

```typescript TypeScript
import { query, type SDKMessage } from "@anthropic-ai/claude-agent-sdk";

const agents = {
  "endpoint-finder": {
    description: "Locates and catalogs API endpoints in a codebase.",
    prompt: "You find and document API endpoints. Report each endpoint's path, method, and handler.",
    tools: ["Read", "Grep", "Glob"]
  }
};

// Stringify content to search for agentId without traversing nested block types
function extractAgentId(message: SDKMessage): string | undefined {
  if (message.type !== "assistant" && message.type !== "user") return undefined;
  const content = JSON.stringify(message.message.content);
  const match = content.match(/agentId:\s*([\w-]+)/);
  return match?.[1];
}

let agentId: string | undefined;
let sessionId: string | undefined;

// First invocation - run the endpoint-finder subagent
try {
  for await (const message of query({
    prompt: "Use the endpoint-finder agent to find all API endpoints in this codebase",
    options: { allowedTools: ["Read", "Grep", "Glob", "Agent"], agents }
  })) {
    // Capture session_id from ResultMessage (needed to resume this session)
    if ("session_id" in message) sessionId = message.session_id;
    // Search message content for the agentId (appears in Agent tool results)
    const extractedId = extractAgentId(message);
    if (extractedId) agentId = extractedId;
    // Print the final result
    if ("result" in message) console.log(message.result);
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result,
  // so sessionId and agentId have already been captured by the loop above.
  console.error(`Session ended with an error: ${error}`);
}

// Second invocation - resume and ask follow-up
if (agentId && sessionId) {
  for await (const message of query({
    prompt: `Resume agent ${agentId} and list the top 3 most complex endpoints`,
    options: { allowedTools: ["Read", "Grep", "Glob", "Agent"], agents, resume: sessionId }
  })) {
    if ("result" in message) console.log(message.result);
  }
} else {
  console.log("No agentId found in the first query, so there is no subagent to resume.");
}
```

子智能体的对话记录存储在单独的文件中，与主对话独立持久化。关于压缩行为和 `cleanupPeriodDays` 清理周期，参见[在 Claude Code 中恢复子智能体](https://code.claude.com/docs/en/sub-agents.md#resume-subagents)。

## 工具限制

使用 `tools` 字段限制子智能体可以做什么：

* **省略 `tools`**：子智能体获得[子智能体可用的每个工具](https://code.claude.com/docs/en/sub-agents.md#available-tools)
* **列出工具**：子智能体获得这些工具。启用 [`memory`](https://code.claude.com/docs/en/sub-agents#enable-persistent-memory) 时，它还会获得 Read、Write 和 Edit。对于不应编辑文件的代码审查者，列出 `["Read", "Grep", "Glob"]`

此示例创建一个只读分析 agent，它可以检查代码，但不能修改文件或运行命令。

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition


async def main():
    async for message in query(
        prompt="Analyze the architecture of this codebase",
        options=ClaudeAgentOptions(
            allowed_tools=["Read", "Grep", "Glob", "Agent"],
            agents={
                "code-analyzer": AgentDefinition(
                    description="Static code analysis and architecture review",
                    prompt="""You are a code architecture analyst. Analyze code structure,
identify patterns, and suggest improvements without making changes.""",
                    # Read-only tools: no Edit, Write, or Bash access
                    tools=["Read", "Grep", "Glob"],
                )
            },
        ),
    ):
        if hasattr(message, "result"):
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Analyze the architecture of this codebase",
  options: {
    allowedTools: ["Read", "Grep", "Glob", "Agent"],
    agents: {
      "code-analyzer": {
        description: "Static code analysis and architecture review",
        prompt: `You are a code architecture analyst. Analyze code structure,
identify patterns, and suggest improvements without making changes.`,
        // Read-only tools: no Edit, Write, or Bash access
        tools: ["Read", "Grep", "Glob"]
      }
    }
  }
})) {
  if ("result" in message) console.log(message.result);
}
```

### 常用工具组合

| 用例 | 工具 | 描述 |
| :- | :- | :- |
| 只读分析 | `Read`、`Grep`、`Glob` | 可以检查代码，但不能修改或执行 |
| 测试执行 | `Bash`、`Read`、`Grep` | 可以运行命令并分析输出 |
| 代码修改 | `Read`、`Edit`、`Write`、`Grep`、`Glob` | 完整的读写访问权限，但不能执行命令 |
| 完全访问 | 所有工具 | 继承子智能体可用的工具（省略 `tools` 字段） |

## 限制子智能体深度、并发和花费

> [!NOTE]
>
> 本节描述 TypeScript SDK v0.3.219 和 Python SDK v0.2.127 及更高版本，这些版本捆绑了 Claude Code v2.1.219 或更高版本。在更早的版本中，其中一些限制缺失或默认值不同，因此在依赖它们来约束运行之前请先升级。[环境变量参考](https://code.claude.com/docs/en/env-vars.md)和[回合与预算](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#turns-and-budget)记录了每个变量是在哪个 Claude Code 版本中加入的，以及花费上限对子智能体的执行情况。

Claude 会自行决定何时派生（spawn）子智能体以及派生多少个。每个子智能体都会发起自己的 API 请求，这些请求计入查询的 `total_cost_usd`，并且一个子智能体可以派生子智能体，因此一个提示词可以发展成一棵 agent 树。

你可以通过三种方式限制这种增长：子智能体嵌套的深度、同时运行的数量，以及整个查询的花费。通过 [`env`](https://code.claude.com/docs/en/agent-sdk/typescript#options) 选项将深度和并发限制设置为环境变量，将花费限制设置为查询选项：

| 限制 | 设置方式 | 默认值 | 达到限制时 Claude Code 的行为 |
| :- | :- | :- | :- |
| 深度 | [`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`](https://code.claude.com/docs/en/env-vars) | 主 agent 下方 `3` 层子智能体。`1` 会阻止你的子智能体派生任何自己的子智能体 | 让最底层的子智能体无法再派生，因此它自己完成所委派的工作。参见[嵌套子智能体](https://code.claude.com/docs/en/sub-agents.md#let-subagents-spawn-their-own-subagents) |
| 并发 | [`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`](https://code.claude.com/docs/en/env-vars) | 至少同时运行 `20` 个子智能体，计算 Claude 通过 Agent 工具派生的每个子智能体 | 拒绝再派生一个子智能体，返回 `Concurrent subagent limit reached`，直到运行中的数量降到限制以下。启用了 [ultracode](https://code.claude.com/docs/en/model-config.md#adjust-effort-level) 的会话可豁免。参见[并发子智能体限制](https://code.claude.com/docs/en/sub-agents.md#concurrent-subagent-limit) |
| 花费 | TypeScript 中的 `maxBudgetUsd`，Python 中的 `max_budget_usd` | 无限制。计算调用自身花费，包括子智能体请求 | 拒绝派生更多子智能体，返回 `Budget limit reached`，并停止仍在运行的后台子智能体。达到上限的回合以 `error_max_budget_usd` 结果子类型结束。关于这些上限在整个会话中的行为，参见[回合与预算](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#turns-and-budget) |

两个 SDK 对 `env` 选项的处理方式不同：TypeScript SDK 用它替换子进程环境，因此请把 `process.env` 展开进去以保留 `PATH` 等变量，而 Python SDK 将其合并到继承的环境中。此示例关闭嵌套、最多同时允许五个子智能体，并在预估花费达到 \$5 时停止查询：

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage


async def main():
    try:
        async for message in query(
            prompt="Audit every service in this repo for unhandled promise rejections",
            options=ClaudeAgentOptions(
                allowed_tools=["Read", "Grep", "Glob", "Agent"],
                # env is merged on top of the inherited environment
                env={
                    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",
                    "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "5",
                },
                max_budget_usd=5.0,
            ),
        ):
            if isinstance(message, ResultMessage):
                print(f"{message.subtype}: ${message.total_cost_usd}")
    except Exception as error:
        # A single-shot query() raises after yielding an error result,
        # so the budget-capped result has already been printed above.
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

try {
  for await (const message of query({
    prompt: "Audit every service in this repo for unhandled promise rejections",
    options: {
      allowedTools: ["Read", "Grep", "Glob", "Agent"],
      // env replaces the subprocess environment, so spread process.env to keep PATH
      env: {
        ...process.env,
        CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH: "1",
        CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS: "5",
      },
      maxBudgetUsd: 5,
    },
  })) {
    if (message.type === "result") {
      console.log(`${message.subtype}: $${message.total_cost_usd}`);
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result,
  // so the budget-capped result has already been logged above.
  console.error(`Session ended with an error: ${error}`);
}
```

你会看到什么，取决于查询触达了哪个限制（如果有的话）：

* **在花费上限之下**：你看到 `success` 和预估费用。
* **当回合达到花费上限时**：你看到 `error_max_budget_usd`，花费为 `5` 或更高，然后你的错误处理器运行。
* **达到并发限制时**：你在消息流中看到一个 `tool_result` 块，携带 `Concurrent subagent limit reached`。Claude 收到作为 Agent 工具结果的同一个块。

### 配合子智能体运行 Opus 5

Claude Opus 5 比更早的模型更倾向于委派给子智能体，因此[深度、并发和花费限制](#cap-subagent-depth-concurrency-and-spend)在运行 Opus 5 的查询中最重要。[Opus 5 提示指南](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5#controlling-subagent-spawning)中有一条你可以加入任何提示词的委派指令。Claude Code 是否自行添加指令，取决于你使用哪种[系统提示词](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts.md#how-system-prompts-work)：

* **`claude_code` 预设**：当模型为 Opus 5 时，Claude Code 会在其系统提示词中添加一行，告诉 Claude 除非被要求，否则不要调用 Agent 工具。Agent 工具仍然可用。
* **自定义提示词，或不提供 `systemPrompt`**：Claude Code 不会构建其系统提示词，因此该行不存在。请将提示指南中的委派指令添加到自己的提示词中。

两条指令都只是引导 Claude，因此也要设置限制。无论 Claude 如何决定委派，Claude Code 都会强制执行这些限制。

## 用动态工作流扩展规模

子智能体非常适合每回合少量委派任务。对于需要协调数十到数百个 agent 的运行，请使用 `Workflow` 工具，它将编排移入一个脚本，由运行时在对话上下文之外执行。关于工作流与逐回合子智能体委派有何不同，参见[动态工作流](https://code.claude.com/docs/en/workflows.md)。

`Workflow` 工具在 TypeScript Agent SDK v0.3.149 及更高版本中可用。将 `Workflow` 加入 `allowedTools` 即可自动批准工作流运行。工具输入和输出 schema 列在 [TypeScript 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md#workflow)中。

## 故障排查

### Claude 没有委派给子智能体

如果 Claude 直接完成任务而不是委派给你的子智能体：

* **使用显式提示**：在提示词中按名称提及子智能体，例如「使用 code-reviewer agent 检查 authentication 模块」
* **编写清晰的描述**：准确说明何时使用该子智能体，以便 Claude 能适当地匹配任务

### 基于文件系统的 agent 未加载

Claude Code 会监视 `~/.claude/agents/` 和 `.claude/agents/`，并在几秒内发现新增或编辑的 agent 文件，无需重启。如果某个定义始终没有出现，请排查以下原因：

* **新建的 `agents` 目录**：在 Claude Code v2.1.329 之前，如果你在会话中途创建了 `agents` 目录，请重启会话。
* **无效的 frontmatter 或重复的 `name`**：检查文件的 YAML，以及是否已有 agent 使用了该 `name`。
* **`--disable-slash-commands`**：使用此标志启动的会话不会监视这些目录，并且总是需要重启才能加载新文件。
* **位于已添加目录中的文件**：Claude Code 会从通过 `add_dirs`（Python）或 `additionalDirectories`（TypeScript）选项，或 CLI 的 `--add-dir` 或 `/add-dir` 添加的目录中加载 `.claude/agents/`，但不会监视它们，因此其中的新增或编辑文件需要重启会话。
* **同名的编程定义 agent**：传递给 `query()` 的 `agents` 会覆盖同名的基于文件系统的 agent。

关于文件格式，参见[如何编写子智能体文件](https://code.claude.com/docs/en/sub-agents.md#write-subagent-files)。

## 相关文档

* [Claude Code 子智能体](https://code.claude.com/docs/en/sub-agents.md)：子智能体文档，包括基于文件系统的定义
* [动态工作流](https://code.claude.com/docs/en/workflows.md)：从脚本编排许多子智能体，用于单个对话难以承载的大规模任务
* [SDK 概览](https://code.claude.com/docs/en/agent-sdk/overview.md)：Claude Agent SDK 入门
