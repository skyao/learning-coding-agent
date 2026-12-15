---
title: "文档：处理会话（Agent SDK）"
linkTitle: "处理会话"
date: 2026-12-15
originalTitle: "Work with sessions"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/sessions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：会话是 SDK 在智能体工作期间累积的对话历史，包含提示词、每次工具调用及结果和每次回复，SDK 会自动将其写入磁盘，持久化的是对话而非文件系统。继续（continue）查找当前目录最近的会话；恢复（resume）需要传入特定会话 ID；分叉（fork）创建带原历史副本的新会话，原会话保持不变。Python 提供 `ClaudeSDKClient` 自动管理会话，TypeScript 通过 `continue: true` 拾取最近会话；实验性的 V2 会话 API 已在 TypeScript Agent SDK 0.3.142 中移除。会话 ID 可从结果消息的 `session_id` 字段获取，会话文件存放在 `~/.claude/projects/<encoded-cwd>/*.jsonl`，跨主机恢复可借助 `sessionStore` 适配器或移动会话文件。设置 `CLAUDE_CODE_PROJECT_DIR_NAME` 需要 TypeScript Agent SDK v0.3.234 或更高，或 Python Agent SDK v0.2.140 或更高；v2.1.223 之前只在当前项目目录及其 git worktrees 中查找会话。

**保留理由**：讲清会话持久化的边界，以及 continue、resume、fork 三种方式、自动管理接口、会话 ID 与文件位置和跨主机恢复的做法。

---

处理会话

> 会话如何持久化智能体的对话历史，以及何时使用继续（continue）、恢复（resume）和分叉（fork）返回到之前的运行。

会话是 SDK 在你的智能体工作期间累积的对话历史。它包含你的提示词、智能体所做的每次工具调用、每个工具结果以及每次回复。SDK 会自动将其写入磁盘，以便你稍后返回。

返回到一个会话意味着智能体拥有之前的完整上下文：它已经读取的文件、已经执行的分析、已经做出的决定。你可以提出后续问题、从中断中恢复，或者分叉出去尝试不同的方法。

> [!NOTE]
>
> 会话持久化的是**对话**，而不是文件系统。要对智能体所做的文件更改拍快照并回滚，请使用[文件检查点（file checkpointing）](https://code.claude.com/docs/en/agent-sdk/file-checkpointing.md)。

本指南涵盖如何为你的应用选择合适的方法、自动跟踪会话的 SDK 接口、如何捕获会话 ID 并手动使用 `resume` 和 `fork`，以及跨主机恢复会话时需要了解的内容。

## 选择方法

你需要多少会话处理取决于应用的形态。当你发送多个应当共享上下文的提示词时，会话管理就会派上用场。在单次 `query()` 调用内，智能体已经会根据需要执行任意多轮，权限提示和 `AskUserQuestion` 会[在循环内处理](https://code.claude.com/docs/en/agent-sdk/user-input.md)（它们不会结束调用）。

| 你在构建什么 | 使用什么 |
| :- | :- |
| 一次性任务：单个提示词，无后续 | 不需要额外东西。一次 `query()` 调用即可处理。 |
| 单进程内的多轮聊天 | [`ClaudeSDKClient`（Python）或 `continue: true`（TypeScript）](#automatic-session-management)。SDK 为你跟踪会话，无需处理 ID。 |
| 进程重启后从上次中断处继续 | `continue_conversation=True`（Python）/ `continue: true`（TypeScript）。恢复该目录中最近的会话，无需 ID。 |
| 恢复某个特定的过去会话（不是最近的） | 捕获会话 ID 并传给 `resume`。 |
| 尝试另一种方法但不丢失原始会话 | 分叉会话。 |
| 无状态任务，不希望向磁盘写入任何内容 | 设置 [`persistSession: false`](https://code.claude.com/docs/en/agent-sdk/typescript#options)（仅 TypeScript）。会话只在调用期间存在于内存中。在 Python 中，改为在 `env` 选项中设置 [`CLAUDE_CODE_SKIP_PROMPT_HISTORY`](https://code.claude.com/docs/en/env-vars)以抑制对话记录写入。 |

### 继续、恢复和分叉

继续、恢复和分叉是你在 `query()` 上设置的选项字段（Python 中为 [`ClaudeAgentOptions`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions)，TypeScript 中为 [`Options`](https://code.claude.com/docs/en/agent-sdk/typescript#options)）。

**继续**和**恢复**都会拾取一个已有会话并在其上追加。区别在于它们如何找到该会话：

* **继续**找到当前目录中最近的会话。你不需要跟踪任何东西。当你的应用一次只运行一个对话时很适合。
* **恢复**接受特定的会话 ID。由你跟踪 ID。当你有多个会话（例如多用户应用中每个用户一个）或想回到不是最近的那个会话时，需要使用它。

**分叉**不同：它创建一个新会话，从原始会话历史的副本开始。原始会话保持不变。当你尝试不同方向但仍保留回头选项时使用分叉。

## 自动会话管理

两个 SDK 都提供接口，在调用之间为你跟踪会话状态，因此你不需要手动传递 ID。在单进程内的多轮对话中使用它们。

### Python：`ClaudeSDKClient`

[`ClaudeSDKClient`](https://code.claude.com/docs/en/agent-sdk/python#claudesdkclient)在内部处理会话 ID。每次调用 `client.query()` 都会自动继续同一个会话。调用 [`client.receive_response()`](https://code.claude.com/docs/en/agent-sdk/python#claudesdkclient)来遍历当前查询的消息。将 client 用作异步上下文管理器，连接设置和拆除会自动处理，或者手动调用 `connect()` 和 `disconnect()`。

这个示例对同一个 `client` 运行两个查询。第一个让智能体分析一个模块；第二个让它重构该模块。由于两个调用都通过同一个 client 实例，第二个查询拥有第一个的完整上下文，无需任何显式的 `resume` 或会话 ID：

```python Python
import asyncio
from claude_agent_sdk import (
    ClaudeSDKClient,
    ClaudeAgentOptions,
    AssistantMessage,
    ResultMessage,
    TextBlock,
)


def print_response(message):
    """Print only the human-readable parts of a message."""
    if isinstance(message, AssistantMessage):
        for block in message.content:
            if isinstance(block, TextBlock):
                print(block.text)
    elif isinstance(message, ResultMessage):
        cost = (
            f"${message.total_cost_usd:.4f}"
            if message.total_cost_usd is not None
            else "N/A"
        )
        print(f"[done: {message.subtype}, cost: {cost}]")


async def main():
    options = ClaudeAgentOptions(
        allowed_tools=["Read", "Edit", "Glob", "Grep"],
    )

    async with ClaudeSDKClient(options=options) as client:
        # First query: client captures the session ID internally
        await client.query("Analyze the auth module")
        async for message in client.receive_response():
            print_response(message)

        # Second query: automatically continues the same session
        await client.query("Now refactor it to use JWT")
        async for message in client.receive_response():
            print_response(message)


asyncio.run(main())
```

每个查询都会打印智能体的文本回复，随后是结果消息中的状态行，例如 `[done: success, cost: $0.0042]`。

关于何时使用 `ClaudeSDKClient` 而非独立的 `query()` 函数的详细信息，参见 [Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md#choosing-between-query-and-claudesdkclient)。

### TypeScript：`continue: true`

TypeScript SDK 没有像 Python 的 `ClaudeSDKClient` 那样持有会话的 client 对象。相反，在每次后续 `query()` 调用中传入 `continue: true`，SDK 就会拾取当前目录中最近的会话。无需跟踪 ID。

这个示例进行两次单独的 `query()` 调用。第一个创建新会话；第二个设置 `continue: true`，告诉 SDK 找到并恢复磁盘上最近的会话。智能体拥有第一次调用的完整上下文：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// First query: creates a new session
try {
  for await (const message of query({
    prompt: "Analyze the auth module",
    options: { allowedTools: ["Read", "Glob", "Grep"] }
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

// Second query: continue: true resumes the most recent session
for await (const message of query({
  prompt: "Now refactor it to use JWT",
  options: {
    continue: true,
    allowedTools: ["Read", "Edit", "Write", "Glob", "Grep"]
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

> [!NOTE]
>
> 实验性的 [V2 会话 API](https://code.claude.com/docs/en/agent-sdk/typescript-v2-preview.md)（提供带 `send` / `stream` 模式的 `createSession()`）已在 TypeScript Agent SDK 0.3.142 中移除。请改用本页介绍的 `query()` 函数和会话选项。

## 在 `query()` 中使用会话选项

### 捕获会话 ID

恢复和分叉需要会话 ID。从结果消息上的 `session_id` 字段读取它（Python 中为 [`ResultMessage`](https://code.claude.com/docs/en/agent-sdk/python#resultmessage)，TypeScript 中为 [`SDKResultMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkresultmessage)），无论成功还是出错，每条结果中都有这个字段。在 TypeScript 中，该 ID 也更早地作为 init `SystemMessage` 上的直接字段可用；在 Python 中它嵌套在 `SystemMessage.data` 中。

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage


async def main():
    session_id = None

    try:
        async for message in query(
            prompt="Analyze the auth module and suggest how to refactor it to use JWT",
            options=ClaudeAgentOptions(
                allowed_tools=["Read", "Glob", "Grep"],
            ),
        ):
            if isinstance(message, ResultMessage):
                session_id = message.session_id
                if message.subtype == "success":
                    print(message.result)
    except Exception as error:
        # A single-shot query() raises after yielding an error result. If the
        # failure was an error result, the loop above already captured session_id;
        # connection or process failures yield no result message, so session_id stays None.
        print(f"Session ended with an error: {error}")

    print(f"Session ID: {session_id}")
    return session_id


session_id = asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

let sessionId: string | undefined;

try {
  for await (const message of query({
    prompt: "Analyze the auth module and suggest how to refactor it to use JWT",
    options: { allowedTools: ["Read", "Glob", "Grep"] }
  })) {
    if (message.type === "result") {
      sessionId = message.session_id;
      if (message.subtype === "success") {
        console.log(message.result);
      }
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result. If the
  // failure was an error result, the loop above already captured sessionId;
  // connection or process failures yield no result message, so sessionId stays undefined.
  console.error(`Session ended with an error: ${error}`);
}

console.log(`Session ID: ${sessionId}`);
```

查询完成时，脚本会打印智能体的回复，随后是一行类似 `Session ID: 5b3f2c1a-8d4e-4f6b-9a7c-2e1d0f9b8a6c` 的内容。在接下来的小节中，你会把这个 ID 传给 `resume`。

### 按 ID 恢复

把会话 ID 传给 `resume`，返回那个特定的会话。智能体会带着该会话中断处的完整上下文继续。常见的恢复原因：

* **跟进已完成的任务。** 智能体已经分析过某些内容；现在你想让它基于该分析行事，而无需重新读取文件。
* **从限制中恢复。** 第一次运行以 `error_max_turns` 或 `error_max_budget_usd` 结束（参见[处理结果](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#handle-the-result)）；用更高的限制恢复。在单次 `query()` 调用中，SDK 在产出该错误结果后会抛出异常，所以请在恢复前捕获错误。
* **重启进程。** 你在关闭前捕获了 ID，想恢复该对话。

这个示例用后续提示词恢复[捕获会话 ID](#capture-the-session-id)中的会话。由于是恢复，智能体已经将之前的分析放在上下文中：

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

session_id = "..."  # The ID you captured in the previous example


async def main():
    # Earlier session analyzed the code; now build on that analysis
    async for message in query(
        prompt="Now implement the refactoring you suggested",
        options=ClaudeAgentOptions(
            resume=session_id,
            allowed_tools=["Read", "Edit", "Write", "Glob", "Grep"],
        ),
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const sessionId = "..."; // The ID you captured in the previous example

// Earlier session analyzed the code; now build on that analysis
for await (const message of query({
  prompt: "Now implement the refactoring you suggested",
  options: {
    resume: sessionId,
    allowedTools: ["Read", "Edit", "Write", "Glob", "Grep"]
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

你应该会看到一个基于之前分析继续的回复，而不是从头开始。这确认智能体恢复了会话且之前的上下文完好。

> [!TIP]
>
> Claude Code 将会话存储在 `~/.claude/projects/<encoded-cwd>/*.jsonl` 下。如果你设置了 `CLAUDE_CONFIG_DIR` 环境变量，请改为查看 `$CLAUDE_CONFIG_DIR/projects/`。
>
> 要找到你的会话目录，把绝对工作目录中的每个非字母数字字符替换为 `-`：`/Users/me/proj` 变成 `-Users-me-proj`。对于转换后名称超过 200 个字符的工作目录，Claude Code 会[截断名称并追加哈希](https://code.claude.com/docs/en/sessions.md#where-transcripts-are-stored)，因此当你列出 `projects/` 时匹配转换后名称的前 200 个字符。
>
> 如果你在 `CLAUDE_CONFIG_DIR` 旁边设置了 [`CLAUDE_CODE_PROJECT_DIR_NAME`](https://code.claude.com/docs/en/sessions#name-the-project-directory-yourself)，请改为在 `projects/` 下查看该名称。需要 TypeScript Agent SDK v0.3.234 或更高版本，或 Python Agent SDK v0.2.140 或更高版本。
>
> 你可以从任何工作目录恢复：
>
> * **跨目录查找**：Claude Code 会搜索当前项目目录之外以找到该 ID；关于确切的查找顺序以及如何处理重复副本，参见[恢复会话](https://code.claude.com/docs/en/sessions.md#where-the-session-picker-looks)。
> * **仅限同一台机器**：会话文件仍需存在于当前机器上。
>
> 在 v2.1.223 之前，查找范围限于当前项目目录及其 git 工作树；捆绑了较旧 CLI 的 SDK 版本仍如此表现。

要在跨机器或无服务器环境中恢复会话，请使用 [`SessionStore` 适配器](https://code.claude.com/docs/en/agent-sdk/session-storage)把对话记录镜像到共享存储。

### 分叉以探索替代方案

分叉创建一个新会话，从原始历史的副本开始，但从那一点起分岔。分叉有自己的会话 ID；原始会话的 ID 和历史保持不变。你最终得到两个可以分别恢复的独立会话。

> [!NOTE]
>
> 分叉分支的是对话历史，而不是文件系统。如果分叉的智能体编辑了文件，这些更改是真实的，并且对在同一目录中工作的任何会话可见。要分支并回滚文件更改，请使用[文件检查点](https://code.claude.com/docs/en/agent-sdk/file-checkpointing.md)。

这个示例基于[捕获会话 ID](#capture-the-session-id)：你已经在 `session_id` 中分析了 auth 模块，想探索 OAuth2 而不丢失以 JWT 为重点的线索。第一块分叉会话并捕获分叉的 ID（`forked_id`）；第二块恢复原始 `session_id` 以继续 JWT 路径。现在你有两个会话 ID 指向两个独立的历史：

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

session_id = "..."  # The ID you captured in the previous example


async def main():
    # Fork: branch from session_id into a new session
    forked_id = None
    try:
        async for message in query(
            prompt="Instead of JWT, outline how OAuth2 would work for the auth module",
            options=ClaudeAgentOptions(
                resume=session_id,
                fork_session=True,
                max_turns=5,
            ),
        ):
            if isinstance(message, ResultMessage):
                forked_id = message.session_id  # The fork's ID, distinct from session_id
                if message.subtype == "success":
                    print(message.result)
    except Exception as error:
        # A single-shot query() raises after yielding an error result. If the
        # failure was an error result, forked_id was already captured by the
        # loop above; connection or process failures yield no result message.
        print(f"Session ended with an error: {error}")

    print(f"Forked session: {forked_id}")

    # Original session is untouched; resuming it continues the JWT thread
    try:
        async for message in query(
            prompt="Continue with the JWT approach",
            options=ClaudeAgentOptions(resume=session_id),
        ):
            if isinstance(message, ResultMessage) and message.subtype == "success":
                print(message.result)
    except Exception as error:
        # A single-shot query() raises after yielding an error result.
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const sessionId = "..."; // The ID you captured in the previous example

// Fork: branch from sessionId into a new session
let forkedId: string | undefined;

try {
  for await (const message of query({
    prompt: "Instead of JWT, outline how OAuth2 would work for the auth module",
    options: {
      resume: sessionId,
      forkSession: true,
      maxTurns: 5
    }
  })) {
    if (message.type === "system" && message.subtype === "init") {
      forkedId = message.session_id; // The fork's ID, distinct from sessionId
    }
    if (message.type === "result" && message.subtype === "success") {
      console.log(message.result);
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result. If the
  // failure was an error result, forkedId was already captured by the loop
  // above; connection or process failures yield no result message.
  console.error(`Session ended with an error: ${error}`);
}

console.log(`Forked session: ${forkedId}`);

// Original session is untouched; resuming it continues the JWT thread
try {
  for await (const message of query({
    prompt: "Continue with the JWT approach",
    options: { resume: sessionId }
  })) {
    if (message.type === "result" && message.subtype === "success") {
      console.log(message.result);
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result.
  console.error(`Session ended with an error: ${error}`);
}
```

你应该会看到 `forkedId` 与原始会话 ID 不同。恢复原始会话仍然继续 JWT 线索，这确认分叉没有修改原始历史。

## 跨主机恢复

会话文件位于创建它们的机器本地。要在不同主机（CI 工作节点、临时容器、无服务器环境）上恢复会话，请传入会话存储或移动会话文件。你也可以把结果传入新会话：

* **传入会话存储。** 附加一个 [`sessionStore` / `session_store` 适配器](https://code.claude.com/docs/en/agent-sdk/session-storage)，让 SDK 把对话记录镜像到你的后端，另一台主机便可以恢复它们。存储查找键由工作目录推导，因此请从与原始运行匹配的 `cwd` 恢复。

* **移动会话文件。** 把第一次运行的 `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl` 持久化下来，并在新主机上调用 `resume` 之前将其恢复到 `~/.claude/projects/` 下的任意目录中。

  Claude Code 会搜索当前项目目录之外以找到该 ID；关于确切的查找顺序以及如何处理重复副本，参见[恢复会话](https://code.claude.com/docs/en/sessions.md#where-the-session-picker-looks)。在 v2.1.223 之前，查找范围限于当前项目目录及其 git 工作树；捆绑了较旧 CLI 的 SDK 版本仍如此表现。

* **不要依赖会话恢复。** 把你需要的结果（分析输出、决定、文件差异）捕获为应用状态，并将它们传入新会话的提示词。这通常比到处传输对话记录文件更稳健。

两个 SDK 都公开了用于枚举磁盘上的会话并读取其消息的函数：TypeScript 中的 [`listSessions()`](https://code.claude.com/docs/en/agent-sdk/typescript#listsessions) 和 [`getSessionMessages()`](https://code.claude.com/docs/en/agent-sdk/typescript#getsessionmessages)，Python 中的 [`list_sessions()`](https://code.claude.com/docs/en/agent-sdk/python#list_sessions) 和 [`get_session_messages()`](https://code.claude.com/docs/en/agent-sdk/python#get_session_messages)。用它们来构建自定义的会话选择器、清理逻辑或对话记录查看器。

两个 SDK 还公开了用于查找和修改单个会话的函数：Python 中的 [`get_session_info()`](https://code.claude.com/docs/en/agent-sdk/python#get_session_info)、[`rename_session()`](https://code.claude.com/docs/en/agent-sdk/python#rename_session) 和 [`tag_session()`](https://code.claude.com/docs/en/agent-sdk/python#tag_session)，以及 TypeScript 中的 [`getSessionInfo()`](https://code.claude.com/docs/en/agent-sdk/typescript#getsessioninfo)、[`renameSession()`](https://code.claude.com/docs/en/agent-sdk/typescript#renamesession) 和 [`tagSession()`](https://code.claude.com/docs/en/agent-sdk/typescript#tagsession)。用它们按标签组织会话，或为会话提供可读的标题。

## 相关资源

* [智能体循环如何工作](https://code.claude.com/docs/en/agent-sdk/agent-loop.md)：理解会话内的轮次、消息和上下文累积
* [文件检查点](https://code.claude.com/docs/en/agent-sdk/file-checkpointing.md)：对会话内智能体所做的文件更改拍快照并回滚
* [Python `ClaudeAgentOptions`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions)：Python 的完整会话选项参考
* [TypeScript `Options`](https://code.claude.com/docs/en/agent-sdk/typescript#options)：TypeScript 的完整会话选项参考
