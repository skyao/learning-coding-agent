---
title: "文档：用技能扩展智能体（Extend agents with skills）"
linkTitle: "用技能扩展智能体"
date: 2026-12-15
originalTitle: "Extend agents with skills"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/skills"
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

**内容摘要**：Agent Skills 以包含指令和可选资源的 SKILL.md 文件存在，SDK 从由 settingSources/setting_sources 控制的文件系统位置加载，在启动时发现元数据、调用时加载完整内容。技能既能由 Claude 根据上下文自主调用，也能通过在提示词中发送 /<name> 直接调用，并可用 skills 选项传入技能名列表、"all" 或 [] 控制启用范围。默认 query() 选项会加载用户和项目来源，包括 ~/.claude/skills/、当前目录及仓库根目录之前各级的 .claude/skills/。会话开始时的 init 系统消息包含 skills 数组，slash_commands 字段列出可用命令；文档还介绍 /compact 和 /clear 命令、创建技能、预批准工具，以及技能名非法时的校验：TypeScript Agent SDK 0.3.221 起、Python Agent SDK 0.2.129 起在启动前拒绝。

**保留理由**：说明 SDK 会话中技能的加载、范围控制、初始化确认、斜杠命令分发与排查，以及创建技能和预批准工具的步骤。

---

用技能扩展智能体

> 控制 Claude 在 Claude Agent SDK 会话中可以调用哪些技能，按名称分发命令，并编写会被会话发现的技能

Agent Skills 用专门能力扩展 Claude，Claude 会在相关时调用这些技能。技能以 `SKILL.md` 文件的形式打包，包含指令、描述以及可选的辅助资源。本页还介绍 [Agent SDK 会话中的命令](#commands-in-agent-sdk-sessions)。

关于技能的更多信息（包括收益、架构和编写指南），见 [Agent Skills 概览](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)。

## 技能如何与 Agent SDK 配合工作

使用 Claude Agent SDK 时，技能具有以下特点：

* **定义为文件系统产物**：你在各自的目录中把每个技能创建为一个 `SKILL.md` 文件，例如 `.claude/skills/<name>/SKILL.md`
* **从文件系统加载**：SDK 从由 `settingSources`（TypeScript）或 `setting_sources`（Python）控制的文件系统位置加载技能
* **自动发现**：文件系统设置加载后，SDK 在启动时从用户和项目目录发现技能元数据，并在 Claude 调用该技能时加载完整内容
* **模型调用**：Claude 根据上下文自主选择何时使用它们
* **用户调用**：你在提示词中发送 `/<name>` 直接分发一个技能。见 [Agent SDK 会话中的命令](#commands-in-agent-sdk-sessions)
* **通过 `skills` 选项限定范围**：已发现的技能默认启用。传入技能名列表、`"all"` 或 `[]`，控制 Claude 可以调用哪些技能

与可以在 [`agents` 选项](https://code.claude.com/docs/en/agent-sdk/subagents#programmatic-definition-recommended)中定义的子 agent 不同，你把技能创建为磁盘上的文件。SDK 不提供以编程方式注册它们的 API。

> [!NOTE]
>
> 技能是通过文件系统设置来源发现的。使用默认的 `query()` 选项时，SDK 会加载用户和项目来源，因此 `~/.claude/skills/`、`<cwd>/.claude/skills/`，以及从 `<cwd>` 向上到仓库根目录之间各级父目录中的 `.claude/skills/` 里的技能都可用。项目来源还覆盖你通过 `additionalDirectories`（TypeScript）或 `add_dirs`（Python）传入的每个目录下的 `<dir>/.claude/skills/`，因为 SDK 会把这些目录以 [`--add-dir`](https://code.claude.com/docs/en/skills#skills-from-additional-directories) 传给 Claude Code。如果你显式设置 `settingSources`，要保留项目和附加目录技能需包含 `'project'`，要保留个人技能需包含 `'user'`；也可以使用 [`plugins` 选项](https://code.claude.com/docs/en/agent-sdk/plugins)从指定路径加载技能。

## 在 Agent SDK 中使用技能

在 `query()` 上设置 `skills` 选项，控制 Claude 在主对话中可以调用哪些技能。省略时，已发现的技能会被启用，Skill 工具可用，与 CLI 行为一致。传入 `"all"` 让 Claude 可以调用所有已发现的技能，传入技能名列表只允许这些技能，或传入 `[]` 让 Claude 无法调用任何技能。

例如，只让 Claude 调用两个具名技能：

```python Python
options = ClaudeAgentOptions(skills=["pdf", "docx"])
```

```typescript TypeScript
const options = { skills: ["pdf", "docx"] };
```

### 在会话中设置技能

设置 `skills` 时，SDK 会自动把你启用的技能加入 `allowedTools`。如果你还传入了显式的 `tools` 列表，请在该列表中包含 `"Skill"`，以便 Claude 可以调用技能。

配置完成后，Claude 会自动从文件系统发现技能，并在与用户请求相关时调用它们。

下面的示例在会话中启用所有已发现的技能，并预批准技能常用的工具。该示例把 `cwd` 设为进程的当前工作目录，因此请在一个包含 `.claude/skills/` 目录的项目内运行它（该目录位于当前目录或向上到仓库根目录之间的任意父目录均可）：

```python Python
import asyncio
import os

from claude_agent_sdk import query, ClaudeAgentOptions


async def main():
    options = ClaudeAgentOptions(
        cwd=os.getcwd(),  # .claude/skills/ here or in a parent directory
        setting_sources=["user", "project"],  # Load skills from filesystem
        skills="all",  # Let Claude invoke every discovered skill
        allowed_tools=["Read", "Write", "Bash"],
    )

    async for message in query(
        prompt="Help me process this PDF document", options=options
    ):
        print(message)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Help me process this PDF document",
  options: {
    cwd: process.cwd(), // .claude/skills/ here or in a parent directory
    settingSources: ["user", "project"], // Load skills from filesystem
    skills: "all", // Let Claude invoke every discovered skill
    allowedTools: ["Read", "Write", "Bash"]
  }
})) {
  console.log(message);
}
```

### 确认技能已加载

在流的开头附近，SDK 会产生一条子类型为 `init` 的系统消息。检查它的 `skills` 数组，确认在 Claude 开始工作前你的技能已经加载。该数组包含你用 `description` 或 `when_to_use` frontmatter 字段定义的可被用户调用的技能，以及[Claude Code 附带的内置技能](https://code.claude.com/docs/en/skills.md#bundled-skills)。

该数组只列出可被用户调用的技能。frontmatter 中带有 [`user-invocable: false`](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill) 的技能会加载并对 Claude 保持可用，但不会出现在数组中。无论技能是否在你的 `skills` 列表中，该数组列出的技能都相同。

### 只允许特定技能

要让 Claude 只调用特定技能，在 `skills` 列表中传入它们的名称：

* **你自己的技能**：技能的目录名
* **插件技能**：`plugin:skill`
* **`additionalDirectories` 或 `add_dirs` 中的名称冲突**：当这些目录中的某个技能与 enterprise、个人或项目技能，或更早添加的目录中的技能同名时，它会获得一个[带前缀的名称](https://code.claude.com/docs/en/skills.md#how-a-skill-gets-its-command-name)。用该名称列出它。例如在 `../api` 和 `../web` 中各有一个 `verify` 技能，按此顺序添加，且没有其他 `verify` 技能时，应把它们列为 `verify` 和 `web:verify`。需要 Claude Code v2.1.309 或更高版本

该列表只接受精确的技能名。如果某个条目无法作为精确名称生效，`query()` 会在会话开始前拒绝该列表。名称规则及每种 SDK 抛出的错误见[无效技能名错误](#invalid-skill-name-error)。

模型看不到未列出的技能，Skill 工具也会拒绝它们，但它们的文件仍留在磁盘上，并可通过 Read 和 Bash 访问。限制该列表不会限制子 agent，也不会限制[按名称分发](#dispatch-commands-by-name)。

要允许 Claude 调用所有已发现的技能，请传入 `skills: "all"`，而不是通配符。

## Agent SDK 会话中的命令

这一节是 SDK 的命令文档。命令是任何通过在提示词中发送 `/<name>` 来运行的东西。命令界面上的条目按其背后的东西不同：

* **内置命令**：执行编码在 SDK 所运行的 Claude Code 进程中的逻辑，例如 `/compact`
* **内置技能**：随 Claude Code 附带的提示词产物，例如 `/code-review`
* **你的技能**：你编写的提示词产物，每个是一个包含 `SKILL.md` 文件的目录。可被用户调用的技能，其名称会自动加入这个界面，因此分发你自己的 `/security-check` 与运行内置命令的方式相同
* **自定义命令文件**：行为相同的较旧产物形式，即 `.claude/commands/` 下的扁平 Markdown 文件，文件名成为命令名。技能是推荐的继任形式

默认情况下，你和 Claude 都可以调用任何技能。你可以通过技能的 [frontmatter](https://code.claude.com/docs/en/skills.md#control-who-invokes-a-skill)限制任一途径。命令和技能的定义见术语表中的 [Command](https://code.claude.com/docs/en/glossary.md#command) 和 [Skill](https://code.claude.com/docs/en/glossary.md#skill) 条目。所有内置命令见 [Commands in Claude Code](https://code.claude.com/docs/en/commands.md)，两种产物形式的完整指南见 [Extend Claude with skills](https://code.claude.com/docs/en/skills.md)。

### 发现可用命令

你可以通过 SDK 分发无需交互式终端即可工作的命令。`system/init` 消息在 `slash_commands` 字段中列出会话中可用的命令。需要交互式终端的命令（例如 `/theme` 和 `/terminal-setup`）不会出现在列表中。在会话开始时访问该字段：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Hello Claude",
  options: { maxTurns: 1 }
})) {
  if (message.type === "system" && message.subtype === "init") {
    console.log("Available commands:", message.slash_commands);
  }
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, SystemMessage


async def main():
    async for message in query(prompt="Hello Claude", options=ClaudeAgentOptions(max_turns=1)):
        if isinstance(message, SystemMessage) and message.subtype == "init":
            print("Available commands:", message.data["slash_commands"])


asyncio.run(main())
```

打印出的列表混合了内置命令、内置技能、你的可被用户调用的技能以及 `.claude/commands/` 文件：

```text
Available commands: ["clear", "compact", "context", "usage", "code-review", "verify", "security-check", ...]
```

frontmatter 中带有 [`user-invocable: false`](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill) 的技能不会出现在此列表或[确认技能已加载](#confirm-skills-loaded)中的 `skills` 数组里。配置了 [MCP 服务器](https://code.claude.com/docs/en/agent-sdk/mcp.md)的会话还可以把 [MCP 提示词作为命令](https://code.claude.com/docs/en/mcp.md#use-mcp-prompts-as-commands)暴露出来。

### 按名称分发命令

要运行命令，让提示词字符串以 `/<name>` 开头。分发不依赖 `skills` 选项。即使你的 `skills` 列表省略了某个技能，发送 `/<name>` 仍会运行该可被用户调用的技能。作用于对话历史的命令（例如 `/compact`）需要先有消息可供处理。

`/<name>` 既不匹配会话中的命令，也不匹配 Claude Code 的内置命令时，不会让查询失败。Claude Code 会把提示词作为普通消息发给 Claude，并附注该命令未运行，因此这次查询会消耗一轮模型调用并返回 Claude 的回复。在 v2.1.274 之前，不匹配任何命令的 `/<name>` 会直接返回 `Unknown command: /<name>` 作为结果，不消耗模型轮次。

`/<name>` 匹配 Claude Code 的内置命令但该命令在会话中不可用（例如 `/theme`）时，会直接返回 `/theme isn't available in this environment.` 作为结果，不消耗模型轮次。

> [!NOTE]
>
> 当命令达到 `maxTurns` / `max_turns` 限制时，查询以错误结果而不是 `success` 结束。错误结果的约定见[处理结果](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#handle-the-result)。如果你的命令可能触及该限制，请采取以下之一：
>
> * 把 `maxTurns` 设得足够高，让工作能完成。
> * 在 TypeScript 中用 `try`/`catch`，在 Python 中用 `try`/`except` 包裹 `query()` 循环。

### 用 `/compact` 压缩历史

`/compact` 命令通过总结较早的消息来减小对话历史的大小，同时保留重要上下文。压缩需要一段已有足够先前消息可总结的对话。下面示例先进行一段对话，然后压缩它，并读取报告结果的 `compact_boundary` 系统消息：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Compaction needs existing history, so have a conversation first
try {
  for await (const message of query({
    prompt: "Explain what this project does",
    options: { maxTurns: 2 }
  })) {
    if (message.type === "result" && message.subtype === "success") {
      console.log(message.result);
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result,
  // so the follow-up query below still runs.
  console.error(`Session ended with an error: ${error}`);
}

// Compact the same conversation
for await (const message of query({
  prompt: "/compact",
  options: { continue: true, maxTurns: 1 }
})) {
  if (message.type === "system" && message.subtype === "compact_boundary") {
    console.log("Compaction completed");
    console.log("Pre-compaction tokens:", message.compact_metadata.pre_tokens);
    console.log("Trigger:", message.compact_metadata.trigger);
    // Example output:
    // Compaction completed
    // Pre-compaction tokens: 1842
    // Trigger: manual
  }
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage, SystemMessage


async def main():
    # Compaction needs existing history, so have a conversation first
    try:
        async for message in query(
            prompt="Explain what this project does",
            options=ClaudeAgentOptions(max_turns=2),
        ):
            if isinstance(message, ResultMessage) and message.subtype == "success":
                print(message.result)
    except Exception as error:
        # A single-shot query() raises after yielding an error result,
        # so the follow-up query below still runs.
        print(f"Session ended with an error: {error}")

    # Compact the same conversation
    async for message in query(
        prompt="/compact",
        options=ClaudeAgentOptions(continue_conversation=True, max_turns=1),
    ):
        if isinstance(message, SystemMessage) and message.subtype == "compact_boundary":
            print("Compaction completed")
            print("Pre-compaction tokens:", message.data["compact_metadata"]["pre_tokens"])
            print("Trigger:", message.data["compact_metadata"]["trigger"])
            # Example output:
            # Compaction completed
            # Pre-compaction tokens: 1842
            # Trigger: manual


asyncio.run(main())
```

> [!NOTE]
>
> `compact_boundary` 消息只在压缩确实运行过时才到来。当继续的会话中有消息，但没有任何内容可供 `/compact` 总结时，这次运行仍以 `success` 结果结束而不是错误，也不会收到 `compact_boundary` 消息。此时结果文本会给出原因，例如会话中只有提示词而还没有 Claude 的回复时，为 `Not enough messages to compact.`。全新的一次性 `query()` 调用从空上下文开始，因此请在已有先前轮次的会话中使用这种模式，例如在[流式输入模式](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)下，或恢复会话时。

### 用 `/clear` 重置上下文

`/clear` 命令把对话重置为空上下文，使后续提示词开始时没有先前的对话历史。先前的对话仍保留在磁盘上。你可以把它的会话 ID 传给 [`resume` 选项](https://code.claude.com/docs/en/agent-sdk/sessions#resume-by-id)回到那段对话。

`/clear` 在[流式输入模式](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)下很有用，在那里你通过单个连接发送多条提示词。对于一次性调用，请改为启动一个新的 `query()`，它会从空上下文开始。

## 创建技能

把每个技能创建为一个包含 `SKILL.md` 文件的目录，文件中有 YAML frontmatter 和 Markdown 内容。`description` 字段决定 Claude 何时调用你的技能。

**示例目录结构**：

```text
.claude/skills/security-check/
└── SKILL.md
```

### 选择发现层级

把技能保存在两种最常见的[发现层级](https://code.claude.com/docs/en/skills.md#where-skills-live)之一：

* **项目技能**：`.claude/skills/`，仅在当前项目中可用
* **个人技能**：`~/.claude/skills/`，在你的所有项目中可用

如果你在 `.claude/commands/` 中有现有的自定义命令文件，它们仍然可用。`.claude/commands/deploy.md` 处的命令文件会创建 `/deploy`，其工作方式与 `.claude/skills/deploy/SKILL.md` 处的技能相同。如果命令文件和技能同名，参见[解决同名技能](https://code.claude.com/docs/en/skills.md#resolve-skills-that-share-a-name)了解哪个会运行。SDK 从与技能相同的两个范围加载 `.claude/commands/` 和 `~/.claude/commands/` 文件。两种产物形式的完整指南见 [Extend Claude with skills](https://code.claude.com/docs/en/skills.md)。

### 创建并分发你的第一个技能

要查看完整流程，创建 `.claude/skills/security-check/SKILL.md`：

```markdown
---
name: security-check
description: Run a security vulnerability scan
---

Analyze the codebase for security vulnerabilities including:
- SQL injection risks
- XSS vulnerabilities
- Exposed credentials
- Insecure configurations
```

文件存在后，该技能即可通过 SDK 使用。当请求匹配它的描述时 Claude 会调用它，你也可以直接分发它：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "/security-check",
  options: { maxTurns: 10 }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage


async def main():
    async for message in query(
        prompt="/security-check", options=ClaudeAgentOptions(max_turns=10)
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

一次成功的运行以 `success` 结果结束，其文本带有扫描发现。对一个预置了问题的简单 Express 应用，结果文本的开头如下：

```text
**Security scan of `app.js` — 4 findings (most severe first):**

1. **SQL Injection** (line 8) — `req.query.name` is concatenated directly into the SQL string. Trivially exploitable (`' OR '1'='1`, `'; DROP TABLE users;--`). **Fix:** use parameterized queries, e.g. `db.query("SELECT * FROM users WHERE name = ?", [req.query.name], cb)`.
...
```

技能的名称也会出现在 init 消息的 `slash_commands` 数组中。

> [!NOTE]
>
> Claude Code 包含内置的 `code-review` 和 `verify` 技能。如果你把 `.claude/commands/` 中的文件命名为其中之一（例如 `.claude/commands/code-review.md`），该文件的命令会遮蔽内置技能，且 `slash_commands` 中只列出该名称一次。

## 为技能预批准工具

> [!NOTE]
>
> 在 SDK 会话中，你可以用技能的 [`allowed-tools`](https://code.claude.com/docs/en/skills#pre-approve-tools-for-a-skill) frontmatter，或在查询配置中使用 `allowedTools` 选项（Python 中为 `allowed_tools`），为项目技能或个人技能预批准工具。如果你的组织在托管设置中设置了 [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedpermissionrulesonly)，Claude Code 会忽略这两者。从 claude.ai [同步的技能](https://code.claude.com/docs/en/skills.md#how-claude-code-handles-the-frontmatter-of-a-synced-skill)遵循它们自己的 frontmatter 规则。

技能以会话的工具运行。下面的示例用 `allowedTools`（Python 中为 `allowed_tools`）预批准 `Read`、`Grep` 和 `Glob`，使 Claude 在运行 [security-check 技能](#create-and-dispatch-your-first-skill)时无需停下来请求批准即可检查文件：

```python Python
import asyncio

from claude_agent_sdk import query, ClaudeAgentOptions

options = ClaudeAgentOptions(
    setting_sources=["user", "project"],  # Load skills from filesystem
    skills="all",
    allowed_tools=["Read", "Grep", "Glob"],
)


async def main():
    async for message in query(prompt="Check this project for security issues", options=options):
        print(message)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Check this project for security issues",
  options: {
    settingSources: ["user", "project"], // Load skills from filesystem
    skills: "all",
    allowedTools: ["Read", "Grep", "Glob"]
  }
})) {
  console.log(message);
}
```

在流中，技能调用表现为一次 Skill 工具使用，随后是对项目文件的 Read 调用。运行以 `success` 结果结束，其文本带有发现。

该列表是预批准所列工具，而不是限制其他工具。完整权限流程（包括权限模式和 `canUseTool` 回调）见[权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)。

## 故障排查

### 找不到技能

**检查 settingSources 配置**：SDK 通过 `user` 和 `project` 设置来源发现技能。如果你显式设置 `settingSources`/`setting_sources` 并省略了这些来源，SDK 不会加载技能：

```python Python
# Skills not loaded: setting_sources excludes user and project
options = ClaudeAgentOptions(setting_sources=[], skills="all")

# Skills loaded: user and project sources included
options = ClaudeAgentOptions(
    setting_sources=["user", "project"],
    skills="all",
)
```

```typescript TypeScript
// Skills not loaded: settingSources excludes user and project
const optionsWithoutSkills = {
  settingSources: [],
  skills: "all"
};

// Skills loaded: user and project sources included
const optionsWithSkills = {
  settingSources: ["user", "project"],
  skills: "all"
};
```

每个来源加载哪些技能目录见[文件系统来源表](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md#control-filesystem-settings-with-settingsources)。关于 `settingSources`/`setting_sources` 的更多细节，见 [TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md#settingsource)或 [Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md#settingsource)。

**检查工作目录**：SDK 从 `cwd` 选项中的 `.claude/skills/` 以及向上到仓库根目录的每一级父目录加载技能。确保 `cwd` 指向包含 `.claude/skills/` 的目录或其下层目录，且处于同一仓库内：

```python Python
# Ensure your cwd points to the directory containing .claude/skills/
options = ClaudeAgentOptions(
    cwd="/path/to/project",  # .claude/skills/ here or in a parent directory
    setting_sources=["user", "project"],  # Loads skills from these sources
    skills="all",
)
```

```typescript TypeScript
// Ensure your cwd points to the directory containing .claude/skills/
const options = {
  cwd: "/path/to/project", // .claude/skills/ here or in a parent directory
  settingSources: ["user", "project"], // Loads skills from these sources
  skills: "all"
};
```

完整模式见[在 Agent SDK 中使用技能](#use-skills-with-the-agent-sdk)。

**验证文件系统位置**：

```bash
# Check project skills
ls .claude/skills/*/SKILL.md

# Check personal skills
ls ~/.claude/skills/*/SKILL.md
```

### 技能未被使用

**检查 `skills` 选项**：如果你传入了 `skills` 列表，确认其中包含该技能的名称。当 Claude 试图调用未列出的技能时，Skill 工具会返回 `Skill <name> is not in this session's skills allowlist`。把该名称加入你的列表，或在提示词中发送 `/<name>` 直接分发该技能，后者无需列入列表即可工作。

**检查描述**：确保它具体并包含相关关键词。关于撰写有效描述的指南，见 [Agent Skills 最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#writing-effective-descriptions)。

### 无效技能名错误

当 `skills` 列表中的某个名称无法作为精确技能名生效时，`query()` 会在启动 Claude Code 进程之前拒绝该列表。会触发拒绝的名称包括：

* 空名称
* 包含括号、逗号或控制字符的名称
* 前后带空白字符的名称
* 通配符形式，例如单独的 `*` 或 `:*` 后缀

每种 SDK 以不同方式呈现拒绝：

> [tab] TypeScript
>
> TypeScript SDK 会抛出 `Error`，说明该条目违反了哪条规则。例如 `skills: ["docs:*"]` 抛出：
>
> ```text
> Invalid skill name "docs:*": wildcard-suffix names are not allowed; list each skill by its exact name.
> ```
>
> 空名称会报告 `Skill names must be non-empty strings.`
>
> 在 TypeScript Agent SDK 0.3.221 之前，SDK 不运行这项检查。

> [tab] Python
>
> Python SDK 会抛出 `ValueError`，说明该条目违反了哪条规则。例如 `skills=["docs:*"]` 抛出：
>
> ```text
> ValueError: Invalid skill name 'docs:*': wildcard-suffix names are not allowed; list each skill by its exact name.
> ```
>
> 空名称会报告 `Skill names must be non-empty strings`.
>
> 在 Python Agent SDK 0.2.129 之前，SDK 不运行这项检查。

### 其他排查

关于一般性的技能排查（例如 YAML 语法错误和调试），见 [Claude Code 技能排查一节](https://code.claude.com/docs/en/skills.md#troubleshooting)。

## 后续步骤

[Claude Code 技能指南](https://code.claude.com/docs/en/skills.md)深入介绍编写技能。其中的指南适用于 SDK 会话。可以从这些章节开始：

* [Frontmatter 参考](https://code.claude.com/docs/en/skills.md#frontmatter-reference)：每个支持的字段
* [向技能传递参数](https://code.claude.com/docs/en/skills.md#pass-arguments-to-skills)：`$ARGUMENTS`、`$0` 和 `$1`。[完整替换表](https://code.claude.com/docs/en/skills.md#available-string-substitutions)还给出了具名参数和 `${CLAUDE_*}` 变量
* [注入动态上下文](https://code.claude.com/docs/en/skills.md#inject-dynamic-context)：在 Claude 看到技能内容之前运行的 `` !`command` `` 行
* [选择技能的加载位置](https://code.claude.com/docs/en/skills.md#where-skills-live)：每个技能位置、插件命名空间，以及两个技能同名时运行哪一个

## 相关资源

* [Commands in Claude Code](https://code.claude.com/docs/en/commands.md)：完整的命令界面，包括每个内置命令
* [Agent Skills 概览](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)：概念概览、收益与架构
* [Agent Skills 最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)：编写有效技能的指南
* [Agent Skills cookbook](https://platform.claude.com/cookbook/skills-notebooks-01-skills-introduction)：示例技能与模板
* [SDK 中的子 agent](https://code.claude.com/docs/en/agent-sdk/subagents.md)：类似的基于文件系统的 agent，带编程选项
* [SDK 概览](https://code.claude.com/docs/en/agent-sdk/overview.md)：SDK 通用概念
* [TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md)：完整 API 文档
* [Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md)：完整 API 文档
