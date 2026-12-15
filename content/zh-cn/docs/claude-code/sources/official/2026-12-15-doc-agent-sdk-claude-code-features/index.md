---
title: "文档：在 SDK 中使用 Claude Code 特性"
linkTitle: "SDK 中的 Claude Code"
date: 2026-12-15
originalTitle: "Use Claude Code features in the SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/claude-code-features"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Agent SDK 与 Claude Code 基于同一基础构建，SDK 智能体可使用相同的基于文件系统的特性：项目指令（CLAUDE.md 和规则）、技能、钩子等。`settingSources`（Python 为 `setting_sources`）控制加载哪些文件系统设置：`"project"`、`"user"`、`"local"`，省略时等同于三者全部加载，传入 `[]` 可禁用用户、项目和本地设置。某些输入不受 `settingSources` 控制仍会被读取，包括托管策略设置、全局 `~/.claude.json`、`~/.claude/projects/<project>/memory/` 下的自动记忆等；文档警告不要依赖默认 `query()` 选项做多租户隔离。技能按需加载，省略 `skills` 选项时已发现的用户和项目技能默认启用；钩子分文件系统钩子与通过 `query()` 传入回调的编程钩子，两者并行运行。

**保留理由**：梳理 SDK 复用 Claude Code 文件系统特性的配置方式，给出 settingSources 各来源加载位置、不受控制的输入清单以及技能与两种钩子的用法。

---

在 SDK 中使用 Claude Code 特性

> 将项目指令、技能、钩子和其他 Claude Code 特性加载到你的 SDK 智能体中。

Agent SDK 与 Claude Code 构建在同一基础之上，这意味着你的 SDK 智能体可以访问相同的基于文件系统的特性：项目指令（`CLAUDE.md` 和规则）、技能、钩子等。

当你省略 `settingSources` 时，`query()` 会读取与 Claude Code CLI 相同的文件系统设置：用户、项目和本地设置，CLAUDE.md 文件，以及 `.claude/` 技能、智能体和命令。要在不加载这些内容的情况下运行，请传入 `settingSources: []`。托管策略设置和全局 `~/.claude.json` 配置等输入仍然会被读取。更多信息请参阅 [`settingSources` 不控制哪些输入](#what-settingsources-does-not-control)。

## 用 settingSources 控制文件系统设置

设置源（setting sources）选项（Python 中的 [`setting_sources`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions)，TypeScript 中的 [`settingSources`](https://code.claude.com/docs/en/agent-sdk/typescript#settingsource)）控制 SDK 加载哪些基于文件系统的设置。传入显式列表以选择特定的来源，或传入空数组以禁用用户、项目和本地设置。

此示例通过将 `settingSources` 设为 `["user", "project"]`，同时加载用户级和项目级设置：

```python Python
from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage, ResultMessage
import asyncio


async def main():
    async for message in query(
        prompt="Help me refactor the auth module",
        options=ClaudeAgentOptions(
            # "user" loads from ~/.claude/, "project" loads from ./.claude/ in cwd.
            # Together they give the agent access to CLAUDE.md, skills, hooks, and
            # permissions from both locations.
            setting_sources=["user", "project"],
            allowed_tools=["Read", "Edit", "Bash"],
        ),
    ):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if hasattr(block, "text"):
                    print(block.text)
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(f"\nResult: {message.result}")


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Help me refactor the auth module",
  options: {
    // "user" loads from ~/.claude/, "project" loads from ./.claude/ in cwd.
    // Together they give the agent access to CLAUDE.md, skills, hooks, and
    // permissions from both locations.
    settingSources: ["user", "project"],
    allowedTools: ["Read", "Edit", "Bash"]
  }
})) {
  if (message.type === "assistant") {
    for (const block of message.message.content) {
      if (block.type === "text") console.log(block.text);
    }
  }
  if (message.type === "result" && message.subtype === "success") {
    console.log(`\nResult: ${message.result}`);
  }
}
```

运行后，助手的响应会打印到标准输出，并在运行完成时接着打印一行最终结果。

每个来源从特定位置加载设置，其中 `<cwd>` 是通过 `cwd` 选项传入的工作目录；若未设置，则为进程的当前目录。完整类型定义请参阅 [`SettingSource`](https://code.claude.com/docs/en/agent-sdk/typescript#settingsource)（TypeScript）或 [`SettingSource`](https://code.claude.com/docs/en/agent-sdk/python#settingsource)（Python）。

| 来源 | 加载的内容 | 位置 |
| :- | :- | :- |
| `"project"` | 项目 `settings.json` 和钩子；项目 CLAUDE.md 和 `.claude/rules/*.md`；项目技能、命令和子智能体 | `settings.json` 和钩子位于 `<cwd>/.claude/`。CLAUDE.md 和规则位于 `<cwd>` 及其[父目录](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)。技能、命令和子智能体位于 `<cwd>` 以及直到仓库根目录的每一级父目录。此外还包括通过 `additionalDirectories` 或 `add_dirs` 选项传入的每个目录下的 `.claude/skills/`、`.claude/commands/` 和 `.claude/agents/` 文件夹，SDK 会将其作为 [`--add-dir`](https://code.claude.com/docs/en/permissions#additional-directories-grant-file-access-not-configuration) 传给 Claude Code |
| `"user"` | 用户 `settings.json`；用户 CLAUDE.md 和 `~/.claude/rules/*.md`；用户技能、命令和子智能体 | `settings.json`、CLAUDE.md 和规则位于 `~/.claude/`；技能、命令和子智能体位于 `~/.claude/skills/`、`~/.claude/commands/` 和 `~/.claude/agents/` |
| `"local"` | CLAUDE.local.md、`.claude/settings.local.json` | `settings.local.json` 位于 `<cwd>/.claude/`；当 `<cwd>` 在 git 仓库内时，[也可从仓库根目录加载](https://code.claude.com/docs/en/settings.md#where-claude-code-keeps-the-local-file-in-a-git-repository)；CLAUDE.local.md 位于 `<cwd>` 及其父目录 |

省略 `settingSources` 等价于 `["user", "project", "local"]`。

`cwd` 选项决定 SDK 在哪里查找项目级输入。项目 `settings.json` 从 `<cwd>/.claude/` 加载，不会回退到父目录。

### settingSources 不控制哪些输入

`settingSources` 涵盖用户、项目和本地设置。有一些输入无论它的值是什么都会被读取：

| 输入 | 行为 | 禁用方式 |
| :- | :- | :- |
| 托管策略设置 | 端点托管的策略，例如 MDM plist、注册表策略或托管设置文件，会从主机加载。当会话使用符合条件的凭据进行身份验证时（例如组织 OAuth 登录、直接配置的 API key，或 `user_oauth` [Anthropic 配置文件](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials)），会在[符合条件的配置](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability)上获取[服务器托管设置（Server-managed settings）](https://code.claude.com/docs/en/server-managed-settings.md) | 端点策略：从主机移除托管设置文件、plist 或注册表策略。服务器托管设置：由你的 Claude 组织中的[所有者（Owner）](https://code.claude.com/docs/en/server-managed-settings.md#access-control)控制；无法从 SDK 中禁用 |
| `~/.claude.json` 全局配置 | 始终读取 | 在 `env` 中用 `CLAUDE_CONFIG_DIR` 重新定位 |
| `~/.claude/projects/<project>/memory/` 下的自动记忆（Auto memory） | 在会话启动时加载到系统提示词中。智能体使用标准的 `Write` 和 `Edit` 工具而非专用的记忆工具来写入新记忆，因此必须为智能体启用这些工具才能保存记忆 | 在设置中设 `autoMemoryEnabled: false`，或在 `env` 中设 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` |
| [claude.ai MCP 连接器](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai) | 当会话使用你的 claude.ai 登录凭据进行身份验证时加载。当 `CLAUDE_CODE_OAUTH_TOKEN` 保存的是来自 [`claude setup-token`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) 的 token 时不加载。传入 `mcpServers: {}` 不会抑制这些连接器 | 设置 `strictMcpConfig: true`、在设置中设 [`disableClaudeAiConnectors: true`](https://code.claude.com/docs/en/mcp#disable-claude-ai-connectors)，或在 `env` 中设 `ENABLE_CLAUDEAI_MCP_SERVERS=false` |
| `~/.claude/settings.json` 中的 [`sandbox.credentials`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials) `deny` 条目和文件 `mask` 条目 | 当[命令沙箱](https://code.claude.com/docs/en/sandboxing.md)运行时，即使 `settingSources` 排除了用户设置，Claude Code 仍会应用 `deny` 条目，并将 `credentials.files` 的 `mask` 条目作为限制保留。Claude Code 仅使用这些条目来收窄沙箱命令可以访问的范围 | 从 `~/.claude/settings.json` 中移除这些条目 |

> [!WARNING]
>
> 不要依赖默认的 `query()` 选项来实现多租户隔离。由于上述输入无论 `settingSources` 如何都会被读取，SDK 进程可能会读取主机级配置和按目录存储的记忆。对于多租户部署，请让每个租户运行在自己的文件系统中，并设置 `settingSources: []` 以及在 `env` 中设置 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`。[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)会在进程使用组织凭据进行身份验证时获取；文件系统隔离无法移除它们。请参阅[安全部署](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md)。

## 项目指令（CLAUDE.md 和规则）

`CLAUDE.md` 文件和 `.claude/rules/*.md` 文件为智能体提供关于项目的持久上下文：编码约定、构建命令、架构决策和指令。当 `settingSources` 包含 `"project"` 时（如 [`settingSources` 示例](#control-filesystem-settings-with-settingsources)所示），SDK 会在会话启动时将这些文件加载到上下文中。随后智能体会遵循你的项目约定，你无需在每个提示词中重复说明。

### CLAUDE.md 加载位置

| 层级 | 位置 | 加载时机 |
| :- | :- | :- |
| 项目（根目录） | `<cwd>/CLAUDE.md` 或 `<cwd>/.claude/CLAUDE.md` | `settingSources` 包含 `"project"` |
| 项目规则 | `<cwd>/.claude/rules/*.md` 以及父目录中的 `.claude/rules/*.md` | `settingSources` 包含 `"project"` |
| 项目（父目录） | `cwd` 之上各目录中的 `CLAUDE.md` 文件 | `settingSources` 包含 `"project"`，在会话启动时加载 |
| 项目（子目录） | `cwd` 子目录中的 `CLAUDE.md` 文件 | `settingSources` 包含 `"project"`，[按需](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)加载 |
| 本地 | `<cwd>/CLAUDE.local.md` 及父目录中的 `CLAUDE.local.md` | `settingSources` 包含 `"local"` |
| 用户 | `~/.claude/CLAUDE.md` | `settingSources` 包含 `"user"` |
| 用户规则 | `~/.claude/rules/*.md` | `settingSources` 包含 `"user"` |

所有层级都是累加的：如果项目级和用户级 CLAUDE.md 文件同时存在，智能体会同时看到两者。层级之间没有硬性的优先级规则；如果指令冲突，结果取决于 Claude 如何解释它们。请编写不冲突的规则，或在更具体的文件中明确说明优先级（「这些项目指令覆盖任何冲突的用户级默认设置」）。

> [!TIP]
>
> 你也可以不使用 CLAUDE.md 文件，直接通过 `systemPrompt` 注入上下文。请参阅[修改系统提示词](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts.md)。当你希望交互式 Claude Code 会话和 SDK 智能体共享相同的上下文时，请使用 CLAUDE.md。

关于如何组织和构建 CLAUDE.md 内容，请参阅[管理 Claude 的记忆](https://code.claude.com/docs/en/memory.md)。

## 技能

技能（Skills）是 Markdown 文件，为智能体提供专门知识和可调用的工作流。与每次会话都会加载的 `CLAUDE.md` 不同，技能按需加载。智能体在启动时收到技能描述，并在相关时加载完整内容。

技能通过 `settingSources` 从文件系统发现。当省略 `query()` 上的 `skills` 选项时，已发现的用户和项目技能会被启用，并且 Skill 工具可用，与 CLI 行为一致。要控制主智能体可以调用哪些技能，请将 `skills` 传为 `"all"`、技能名称列表或 `[]` 以禁用全部。如果你还传入 `tools` 列表，请包含 `"Skill"`，以便 Claude 能调用技能。

```python Python
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage
import asyncio


# Skills in .claude/skills/ are discovered automatically
# when settingSources includes "project"
async def main():
    async for message in query(
        prompt="Review this PR using our code review checklist",
        options=ClaudeAgentOptions(
            setting_sources=["user", "project"],
            skills="all",
            allowed_tools=["Read", "Grep", "Glob"],
        ),
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Skills in .claude/skills/ are discovered automatically
// when settingSources includes "project"
for await (const message of query({
  prompt: "Review this PR using our code review checklist",
  options: {
    settingSources: ["user", "project"],
    skills: "all",
    allowedTools: ["Read", "Grep", "Glob"]
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

> [!NOTE]
>
> 技能必须作为文件系统产物创建（`.claude/skills/<name>/SKILL.md`）。SDK 没有用于注册技能的编程 API。完整细节请参阅 [SDK 中的 Agent Skills](https://code.claude.com/docs/en/agent-sdk/skills.md)。

## 钩子

SDK 支持两种定义钩子（hooks）的方式，它们会并行运行：

* **文件系统钩子（Filesystem hooks）：** 在 `settings.json` 中定义的 shell 命令，当 `settingSources` 包含相关来源时加载。它们与你在[交互式 Claude Code 会话](https://code.claude.com/docs/en/hooks-guide.md)中配置的钩子相同。
* **编程钩子（Programmatic hooks）：** 直接传给 `query()` 的回调函数。它们在应用进程中运行，可以返回结构化的决策。请参阅[用钩子控制执行](https://code.claude.com/docs/en/agent-sdk/hooks.md)。

钩子回调接收工具输入并返回决策字典。对于 `PreToolUse`，返回 `{}` 表示不做决定，从而应用正常的[权限流程](https://code.claude.com/docs/en/agent-sdk/permissions.md#how-permissions-are-evaluated)。要阻止执行，请返回一个带有 `permissionDecision: "deny"` 和 `permissionDecisionReason` 的 `hookSpecificOutput` 对象。原因会作为工具结果发送给 Claude。完整的回调签名和返回类型请参阅[钩子指南](https://code.claude.com/docs/en/agent-sdk/hooks.md)。

```python Python
from claude_agent_sdk import query, ClaudeAgentOptions, HookMatcher, ResultMessage
import asyncio


# PreToolUse hook callback. Positional args:
#   input_data: HookInput dict with tool_name, tool_input, hook_event_name
#   tool_use_id: str | None, the ID of the tool call being intercepted
#   context: HookContext, reserved for future abort-signal support
async def audit_bash(input_data, tool_use_id, context):
    command = input_data.get("tool_input", {}).get("command", "")
    if "rm -rf" in command:
        return {
            "hookSpecificOutput": {
                "hookEventName": "PreToolUse",
                "permissionDecision": "deny",
                "permissionDecisionReason": "Destructive command blocked",
            }
        }
    return {}  # Empty dict: no decision, normal permissions apply


# Filesystem hooks from .claude/settings.json run automatically
# when settingSources loads them. You can also add programmatic hooks:
async def main():
    async for message in query(
        prompt="Refactor the auth module",
        options=ClaudeAgentOptions(
            setting_sources=["project"],  # Loads hooks from .claude/settings.json
            hooks={
                "PreToolUse": [
                    HookMatcher(matcher="Bash", hooks=[audit_bash]),
                ]
            },
        ),
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query, type HookInput, type HookJSONOutput } from "@anthropic-ai/claude-agent-sdk";

// PreToolUse hook callback. HookInput is a discriminated union on
// hook_event_name, so narrowing on it gives TypeScript the right
// tool_input shape for this event.
const auditBash = async (input: HookInput): Promise<HookJSONOutput> => {
  if (input.hook_event_name !== "PreToolUse") return {};
  const toolInput = input.tool_input as { command?: string };
  if (toolInput.command?.includes("rm -rf")) {
    return {
      hookSpecificOutput: {
        hookEventName: "PreToolUse",
        permissionDecision: "deny",
        permissionDecisionReason: "Destructive command blocked",
      },
    };
  }
  return {}; // Empty object: no decision, normal permissions apply
};

// Filesystem hooks from .claude/settings.json run automatically
// when settingSources loads them. You can also add programmatic hooks:
for await (const message of query({
  prompt: "Refactor the auth module",
  options: {
    settingSources: ["project"], // Loads hooks from .claude/settings.json
    hooks: {
      PreToolUse: [{ matcher: "Bash", hooks: [auditBash] }]
    }
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

### 何时使用哪种钩子类型

| 钩子类型 | 最适合 |
| :- | :- |
| **文件系统钩子**（`settings.json`） | 在 CLI 和 SDK 会话之间共享钩子。支持 `"command"`（shell 脚本）、`"http"`（向端点发送 POST）、`"mcp_tool"`（调用已连接的 MCP 服务器的工具）、`"prompt"`（由 LLM 评估提示词）和 `"agent"`（生成一个验证智能体）。这些钩子在主智能体及其生成的任何子智能体中都会触发。 |
| **编程钩子**（`query()` 中的回调） | 应用特定逻辑、结构化决策和进程内集成。这些钩子在子智能体内部也会触发。钩子输入（回调的第一个参数）携带 `agent_id` 和 `agent_type` 字段，用于标识是哪个智能体触发了钩子。 |

> [!NOTE]
>
> TypeScript SDK 支持比 Python 更多的钩子事件，包括 `SessionStart`、`SessionEnd`、`TeammateIdle` 和 `TaskCompleted`。完整的事件兼容性表请参阅[钩子指南](https://code.claude.com/docs/en/agent-sdk/hooks.md)。

关于编程钩子的完整细节，请参阅[用钩子控制执行](https://code.claude.com/docs/en/agent-sdk/hooks.md)。关于文件系统钩子语法，请参阅[钩子](https://code.claude.com/docs/en/hooks.md)。

## 选择合适的功能

Agent SDK 提供多种扩展智能体行为的方式。如果不确定该用哪一种，下表将常见目标映射到合适的方案。

| 你想做什么 | 使用 | SDK 接口 |
| :- | :- | :- |
| 设置智能体始终遵循的项目约定 | [CLAUDE.md](https://code.claude.com/docs/en/memory.md) | `settingSources: ["project"]` 会自动加载它 |
| 为智能体提供在相关时加载的参考材料 | [技能（Skills）](https://code.claude.com/docs/en/agent-sdk/skills.md) | `settingSources` + `skills` 选项 |
| 运行可复用的工作流（部署、评审、发布） | [用户可调用的技能](https://code.claude.com/docs/en/agent-sdk/skills.md) | `settingSources` + `skills` 选项 |
| 将隔离的子任务委派给全新的上下文（研究、评审） | [子智能体（Subagents）](https://code.claude.com/docs/en/agent-sdk/subagents.md) | `agents` 参数 + `allowedTools: ["Agent"]` |
| 通过共享任务列表和智能体间直接消息协调多个 Claude Code 实例 | [智能体团队（Agent teams）](https://code.claude.com/docs/en/agent-teams.md) | 不能通过 SDK 选项直接配置。智能体团队是 CLI 特性，由一个会话担任团队负责人，协调各个独立队友的工作 |
| 对工具调用运行确定性逻辑（审计、阻止、转换） | [钩子（Hooks）](https://code.claude.com/docs/en/agent-sdk/hooks.md) | 带回调的 `hooks` 参数，或通过 `settingSources` 加载的 shell 脚本 |
| 为 Claude 提供对某个外部服务的结构化工具访问 | [MCP](https://code.claude.com/docs/en/agent-sdk/mcp.md) | `mcpServers` 参数 |

你启用的每个功能都会增加智能体的上下文窗口占用。各功能的成本以及这些功能如何叠加，请参阅[扩展 Claude Code](https://code.claude.com/docs/en/features-overview.md#understand-context-costs)。

## 相关资源

* [扩展 Claude Code](https://code.claude.com/docs/en/features-overview.md)：所有扩展功能的概念概览，包含比较表和上下文成本分析
* [SDK 中的技能](https://code.claude.com/docs/en/agent-sdk/skills.md)：以编程方式使用技能的完整指南
* [子智能体](https://code.claude.com/docs/en/agent-sdk/subagents.md)：定义并调用用于隔离子任务的子智能体
* [钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md)：在关键执行点拦截并控制智能体行为
* [权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)：用模式、规则和回调控制工具访问
* [系统提示词](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts.md)：不使用 CLAUDE.md 文件注入上下文
