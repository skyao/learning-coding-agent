---
title: "文档：处理审批与用户输入"
linkTitle: "处理审批与用户输入"
date: 2026-12-15
originalTitle: "Handle approvals and user input"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/user-input"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档介绍如何通过 `canUseTool` 回调向用户展示 Claude 的工具使用审批请求和 `AskUserQuestion` 澄清问题，并暂停执行直到返回决定。回调接收工具名、输入与上下文，可返回允许、拒绝或修改后的输入；允许时可用 `updatedPermissions` 回写 `suggestions` 中的规则，在 v2.1.207 之前省略 `updatedInput` 的允许结果会被拒绝。若用户响应时间较长，可注册返回 `defer` 决定的 `PreToolUse` hook 让进程退出并在之后恢复会话。`AskUserQuestion` 的输入包含 `questions` 数组（`header` 最多 12 个字符、每题 2-4 个选项），限制为每次调用 1-4 个问题且子代理中不可用；TypeScript 还可用 `previewFormat` 生成 `markdown` 或 `html` 预览，其中 HTML 会拒绝 `<script>`、`<style>` 和 `<!DOCTYPE>`。此外还介绍了流式输入和自定义工具等其他获取用户输入的方式。

**保留理由**：说明用 `canUseTool` 回调处理工具审批和 `AskUserQuestion` 澄清问题的方式、返回格式与限制，并给出 Python/TypeScript 示例。

---

处理审批与用户输入

> 向用户展示 Claude 的审批请求和澄清问题，然后把用户的决定返回给 SDK。

Claude 在处理任务的过程中有时需要与用户确认。它可能需要获得删除文件的权限，或者需要询问新项目该使用哪个数据库。你的应用需要把这些请求展示给用户，以便 Claude 能根据用户的输入继续推进。

Claude 会在两种情况下请求用户输入：当它需要**使用工具的权限**（例如删除文件或运行命令）时，以及当它有**澄清问题**（通过 `AskUserQuestion` 工具）时。这两种情况都会触发你的 `canUseTool` 回调，该回调会暂停执行，直到你返回响应。这与普通的对话轮次不同——在普通轮次中，Claude 会结束回复并等待你的下一条消息。

对于澄清问题，Claude 会生成问题和选项。你的职责是将它们展示给用户并返回用户的选择。你不能在这一流程中添加自己的问题；如果你需要自己向用户提问，请在应用逻辑中另行处理。

回调可以无限期保持待定。在你返回之前，执行会一直暂停。如果用户可能需要的响应时间长于你的进程能够合理保持运行的时间，可以注册一个返回 [`defer` 决定](https://code.claude.com/docs/en/hooks#defer-a-tool-call-for-later)的 [`PreToolUse` hook](https://code.claude.com/docs/en/agent-sdk/hooks)，而不是在回调中等待，这样进程可以退出，并在之后从已持久化的会话恢复。

本指南展示如何检测每种类型的请求并做出恰当的响应。

## 检测 Claude 何时需要输入

在查询选项中传入 `canUseTool` 回调。每当 Claude 需要用户输入时，该回调就会触发，并接收工具名和输入作为参数：

```python Python
from claude_agent_sdk import ClaudeAgentOptions


async def handle_tool_request(tool_name, input_data, context):
    # Prompt user and return allow or deny
    ...


options = ClaudeAgentOptions(can_use_tool=handle_tool_request)
```

```typescript TypeScript
import type { CanUseTool } from "@anthropic-ai/claude-agent-sdk";

const handleToolRequest: CanUseTool = async (toolName, input, options) => {
  // options includes { signal: AbortSignal, suggestions?: PermissionUpdate[] }
  // Prompt the user here, then return allow or deny
  return { behavior: "deny", message: "User declined" };
};

const options = { canUseTool: handleToolRequest };
```

回调会在两种情况下触发：

1. **工具需要审批**：Claude 发起了一次[权限流程](https://code.claude.com/docs/en/agent-sdk/permissions.md#how-permissions-are-evaluated)尚未批准或拒绝的调用。检查 `tool_name` 判断是哪个工具（例如 `"Bash"`、`"Write"`）。
2. **Claude 提问**：Claude 调用 `AskUserQuestion` 工具。检查 `tool_name == "AskUserQuestion"` 以便作不同处理。如果你指定了 `tools` 数组，需要在其中包含 `AskUserQuestion` 才能生效。更多信息见[处理澄清问题](#handle-clarifying-questions)。

> [!WARNING]
>
> **更早的步骤可能在 `canUseTool` 运行之前就允许或拒绝一次调用。**[权限评估流程](https://code.claude.com/docs/en/agent-sdk/permissions.md#how-permissions-are-evaluated)会在你的回调之前检查拒绝规则、权限模式和允许规则。
>
> 要检查不经过你回调就运行的调用（例如在[工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)内的文件读取），请使用 [`PreToolUse` hook](https://code.claude.com/docs/en/agent-sdk/hooks)，它可以允许、拒绝或修改这些调用。

你还可以使用 [`PermissionRequest` hook](https://code.claude.com/docs/en/agent-sdk/hooks#available-hooks)，在 Claude 等待审批时发送外部通知（Slack、邮件、推送）。

## 处理工具审批请求

一旦你在查询选项中传入了 `canUseTool` 回调，当 Claude 想要使用一个在权限流程中更早环节尚未批准的工具时，回调就会触发。在某些配置中（例如 `dontAsk` 模式），Claude Code 不会调用它；[权限如何被评估](https://code.claude.com/docs/en/agent-sdk/permissions.md#how-permissions-are-evaluated)的最后一步列出了这些情况，并说明了该调用转而会发生什么。

你的回调接收三个参数：

| 参数 | 说明 |
| - | - |
| `toolName` | Claude 想要使用的工具名称（例如 `"Bash"`、`"Write"`、`"Edit"`） |
| `input` | Claude 传给该工具的参数。内容因工具而异。 |
| `options`（TS）/ `context`（Python） | 附加上下文，包括可选的 `suggestions`（提议的 `PermissionUpdate` 条目，用于避免重复询问）以及一个取消信号。TypeScript 中 `signal` 是 `AbortSignal`；Python 中信号字段保留供未来使用。Python 见 [`ToolPermissionContext`](https://code.claude.com/docs/en/agent-sdk/python#toolpermissioncontext)。 |

`input` 对象包含特定于工具的参数。常见示例：

| 工具 | 输入字段 |
| - | - |
| `Bash` | `command`、`description`、`timeout` |
| `Write` | `file_path`、`content` |
| `Edit` | `file_path`、`old_string`、`new_string` |
| `Read` | `file_path`、`offset`、`limit` |

完整输入 schema 见 SDK 参考：[Python](https://code.claude.com/docs/en/agent-sdk/python.md#tool-input%2Foutput-types) | [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#tool-input-types)。

你可以向用户展示这些信息，让他们决定是允许还是拒绝该操作，然后返回相应的响应。

下面的示例要求 Claude 创建并删除一个测试文件。当 Claude 尝试进行每一项操作时，回调会把工具请求打印到终端，并提示用户选择 y/n 审批。

```python Python
import asyncio

from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query
from claude_agent_sdk.types import (
    HookMatcher,
    PermissionResultAllow,
    PermissionResultDeny,
    ToolPermissionContext,
)


async def can_use_tool(
    tool_name: str, input_data: dict, context: ToolPermissionContext
) -> PermissionResultAllow | PermissionResultDeny:
    # Display the tool request
    print(f"\nTool: {tool_name}")
    if tool_name == "Bash":
        print(f"Command: {input_data.get('command')}")
        if input_data.get("description"):
            print(f"Description: {input_data.get('description')}")
    else:
        print(f"Input: {input_data}")

    # Get user approval
    response = input("Allow this action? (y/n): ")

    # Return allow or deny based on user's response
    if response.lower() == "y":
        # Allow: tool executes with the original (or modified) input
        return PermissionResultAllow(updated_input=input_data)
    else:
        # Deny: tool doesn't execute, Claude sees the message
        return PermissionResultDeny(message="User denied this action")


# Required workaround: dummy hook keeps the stream open for can_use_tool
async def dummy_hook(input_data, tool_use_id, context):
    return {"continue_": True}


async def prompt_stream():
    yield {
        "type": "user",
        "message": {
            "role": "user",
            "content": "Create a test file in /tmp and then delete it",
        },
    }


async def main():
    async for message in query(
        prompt=prompt_stream(),
        options=ClaudeAgentOptions(
            can_use_tool=can_use_tool,
            hooks={"PreToolUse": [HookMatcher(matcher=None, hooks=[dummy_hook])]},
        ),
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";
import * as readline from "readline";

// Helper to prompt user for input in the terminal
function prompt(question: string): Promise<string> {
  const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
  });
  return new Promise((resolve) =>
    rl.question(question, (answer) => {
      rl.close();
      resolve(answer);
    })
  );
}

for await (const message of query({
  prompt: "Create a test file in /tmp and then delete it",
  options: {
    canUseTool: async (toolName, input) => {
      // Display the tool request
      console.log(`\nTool: ${toolName}`);
      if (toolName === "Bash") {
        console.log(`Command: ${input.command}`);
        if (input.description) console.log(`Description: ${input.description}`);
      } else {
        console.log(`Input: ${JSON.stringify(input, null, 2)}`);
      }

      // Get user approval
      const response = await prompt("Allow this action? (y/n): ");

      // Return allow or deny based on user's response
      if (response.toLowerCase() === "y") {
        // Allow: tool executes with the original (or modified) input
        return { behavior: "allow", updatedInput: input };
      } else {
        // Deny: tool doesn't execute, Claude sees the message
        return { behavior: "deny", message: "User denied this action" };
      }
    }
  }
})) {
  if ("result" in message) console.log(message.result);
}
```

这个示例使用了 `y/n` 流程，除 `y` 以外的任何输入都被视为拒绝。实际使用中，你可能会构建更丰富的 UI，让用户可以修改请求、提供反馈，或完全重定向 Claude。关于所有可用的响应方式，见[响应工具请求](#respond-to-tool-requests)。

### 响应工具请求

你的回调返回两种响应类型之一：

| 响应 | Python | TypeScript |
| - | - | - |
| **允许** | `PermissionResultAllow(updated_input=...)` | `{ behavior: "allow", updatedInput }` |
| **拒绝** | `PermissionResultDeny(message=...)` | `{ behavior: "deny", message }` |

允许时，除非你返回修改后的输入（TypeScript 中为 `updatedInput`，Python 中为 `updated_input`），否则工具会按 Claude 请求的输入运行。在 v2.1.207 之前，Claude Code 会拒绝省略 `updatedInput` 的允许结果，并以校验错误拒绝该工具调用。

拒绝时，请提供一条说明原因的消息。Claude 会看到这条消息，并可能调整它的做法。

除了允许或拒绝，你还可以修改工具的输入，或提供有助于 Claude 调整做法的上下文：

* **批准**：让工具按 Claude 的请求执行
* **带修改地批准**：在执行前修改输入（例如清理路径、添加约束）
* **批准并记住**：回传一条建议的权限规则，使匹配的调用下次跳过询问
* **拒绝**：阻止该工具并告诉 Claude 原因
* **建议替代方案**：阻止该工具，但引导 Claude 转向用户想要的方案
* **完全重定向**：使用[流式输入](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)向 Claude 发送一条全新的指令

下面代码片段中的 `ask_user` 和 `askUser` 辅助函数代表你的应用自己的提示 UI。

> [tab] 批准
>
> 用户原样批准该操作。将回调中的 `input` 不做改动地传回，工具就会完全按 Claude 的请求执行。
>
> ```python Python
> async def can_use_tool(tool_name, input_data, context):
>     print(f"Claude wants to use {tool_name}")
>     approved = await ask_user("Allow this action?")
>
>     if approved:
>         return PermissionResultAllow(updated_input=input_data)
>     return PermissionResultDeny(message="User declined")
> ```
>
> ```typescript TypeScript
> canUseTool: async (toolName, input) => {
>   console.log(`Claude wants to use ${toolName}`);
>   const approved = await askUser("Allow this action?");
>
>   if (approved) {
>     return { behavior: "allow", updatedInput: input };
>   }
>   return { behavior: "deny", message: "User declined" };
> };
> ```

> [tab] 带修改地批准
>
> 用户批准了，但想先修改请求。你可以在工具执行前更改输入。这适用于清理参数、添加约束或限定访问范围。
>
> ```python Python
> async def can_use_tool(tool_name, input_data, context):
>     if not await ask_user(f"Allow {tool_name}?"):
>         return PermissionResultDeny(message="User declined")
>
>     if tool_name == "Bash":
>         # User approved, but scope all commands to sandbox
>         sandboxed_input = {**input_data}
>         sandboxed_input["command"] = input_data["command"].replace(
>             "/tmp", "/tmp/sandbox"
>         )
>         return PermissionResultAllow(updated_input=sandboxed_input)
>     return PermissionResultAllow(updated_input=input_data)
> ```
>
> ```typescript TypeScript
> canUseTool: async (toolName, input) => {
>   if (!(await askUser(`Allow ${toolName}?`))) {
>     return { behavior: "deny", message: "User declined" };
>   }
>
>   if (toolName === "Bash") {
>     // User approved, but scope all commands to sandbox
>     const sandboxedInput = {
>       ...input,
>       command: (input.command as string).replace(/\/tmp/g, "/tmp/sandbox")
>     };
>     return { behavior: "allow", updatedInput: sandboxedInput };
>   }
>   return { behavior: "allow", updatedInput: input };
> };
> ```

> [tab] 批准并记住
>
> 用户批准了，并且不希望这类调用再次被询问。回调的第三个参数带有 `suggestions`，即现成的 [`PermissionUpdate`](https://code.claude.com/docs/en/agent-sdk/typescript#permissionupdate) 条目数组。在 `updatedPermissions` 中回传其中一条即可应用它。目标为 `localSettings` 的建议会把规则写入 `.claude/settings.local.json`，使后续会话对匹配的调用跳过询问。
>
> 在 TypeScript 中，对于选项带有 [`suppressAlwaysAllowRule: true`](https://code.claude.com/docs/en/agent-sdk/typescript#canusetool) 的请求，应跳过「始终允许」选项。该提示需要 Agent SDK v0.3.268 或更高版本，Python 的 `context` 不提供该字段。
>
> Python 示例需要 `claude-agent-sdk` 0.1.80 或更高版本。
>
> ```python Python
> async def can_use_tool(tool_name, input_data, context):
>     choice = await ask_user(f"Allow {tool_name}?", ["once", "always", "no"])
>
>     if choice == "always":
>         persist = [
>             s for s in context.suggestions if s.destination == "localSettings"
>         ]
>         return PermissionResultAllow(
>             updated_input=input_data, updated_permissions=persist
>         )
>     if choice == "once":
>         return PermissionResultAllow(updated_input=input_data)
>     return PermissionResultDeny(message="User declined")
> ```
>
> ```typescript TypeScript
> canUseTool: async (toolName, input, { suggestions = [] }) => {
>   const choice = await askUser(`Allow ${toolName}?`, ["once", "always", "no"]);
>
>   if (choice === "always") {
>     const persist = suggestions.filter(
>       (s) => s.destination === "localSettings"
>     );
>     return {
>       behavior: "allow",
>       updatedInput: input,
>       updatedPermissions: persist
>     };
>   }
>   if (choice === "once") {
>     return { behavior: "allow", updatedInput: input };
>   }
>   return { behavior: "deny", message: "User declined" };
> };
> ```

> [tab] 拒绝
>
> 用户不希望执行此操作。阻止该工具并提供一条说明原因的消息。Claude 会看到这条消息，并可能尝试不同的做法。
>
> ```python Python
> async def can_use_tool(tool_name, input_data, context):
>     approved = await ask_user(f"Allow {tool_name}?")
>
>     if not approved:
>         return PermissionResultDeny(message="User rejected this action")
>     return PermissionResultAllow(updated_input=input_data)
> ```
>
> ```typescript TypeScript
> canUseTool: async (toolName, input) => {
>   const approved = await askUser(`Allow ${toolName}?`);
>
>   if (!approved) {
>     return {
>       behavior: "deny",
>       message: "User rejected this action"
>     };
>   }
>   return { behavior: "allow", updatedInput: input };
> };
> ```

> [tab] 建议替代方案
>
> 用户不想要这个具体操作，但有别的想法。阻止该工具，并在消息中加入引导。Claude 会阅读这条消息，并根据你的反馈决定如何继续。
>
> ```python Python
> async def can_use_tool(tool_name, input_data, context):
>     if tool_name == "Bash" and input_data.get("command", "").startswith("rm "):
>         # User doesn't want to delete, suggest archiving instead
>         return PermissionResultDeny(
>             message="User doesn't want to delete files. They asked if you could compress them into an archive instead."
>         )
>     if not await ask_user(f"Allow {tool_name}?"):
>         return PermissionResultDeny(message="User declined")
>     return PermissionResultAllow(updated_input=input_data)
> ```
>
> ```typescript TypeScript
> canUseTool: async (toolName, input) => {
>   if (toolName === "Bash" && (input.command as string).startsWith("rm ")) {
>     // User doesn't want to delete, suggest archiving instead
>     return {
>       behavior: "deny",
>       message:
>         "User doesn't want to delete files. They asked if you could compress them into an archive instead."
>     };
>   }
>   if (!(await askUser(`Allow ${toolName}?`))) {
>     return { behavior: "deny", message: "User declined" };
>   }
>   return { behavior: "allow", updatedInput: input };
> };
> ```

> [tab] 完全重定向
>
> 如果需要彻底改变方向（而不仅仅是一点提示），请使用[流式输入](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)直接向 Claude 发送一条新指令。这会绕过当前的工具请求，给 Claude 一条全新的指令去遵循。

## 处理澄清问题

当 Claude 在处理有多种可行方案的任务时需要更多指引时，它会调用 `AskUserQuestion` 工具。这会以 `toolName` 为 `AskUserQuestion` 触发你的 `canUseTool` 回调。输入中包含 Claude 的问题，形式为多项选择选项；你把它们展示给用户并返回用户的选择。

> [!TIP]
>
> 澄清问题在 [`plan` 模式](https://code.claude.com/docs/en/agent-sdk/permissions#plan-mode-plan)下尤其常见，在该模式中 Claude 会先探索代码库并在提出方案前提问。这使得 plan 模式非常适合交互式工作流，你希望 Claude 在做改动前先收集需求。

以下步骤展示如何处理澄清问题：

**1. 传入 canUseTool 回调**

在查询选项中传入 `canUseTool` 回调。默认情况下 `AskUserQuestion` 可用。如果你指定了 `tools` 数组来限制 Claude 的能力（例如只带 `Read`、`Glob` 和 `Grep` 的只读 agent），请在该数组中包含 `AskUserQuestion`。否则 Claude 将无法提出澄清问题：

```python Python
async for message in query(
    prompt="Analyze this codebase",
    options=ClaudeAgentOptions(
        # Include AskUserQuestion in your tools list
        tools=["Read", "Glob", "Grep", "AskUserQuestion"],
        can_use_tool=can_use_tool,
    ),
):
    print(message)
```

```typescript TypeScript
for await (const message of query({
  prompt: "Analyze this codebase",
  options: {
    // Include AskUserQuestion in your tools list
    tools: ["Read", "Glob", "Grep", "AskUserQuestion"],
    canUseTool: async (toolName, input) => {
      // Placeholder that approves every call. The Detect AskUserQuestion step replaces it.
      return { behavior: "allow", updatedInput: input };
    }
  }
})) {
  console.log(message);
}
```

**2. 检测 AskUserQuestion**

在回调中检查 `toolName` 是否等于 `AskUserQuestion`，以便与其他工具区别处理：

```python Python
async def can_use_tool(tool_name: str, input_data: dict, context):
    if tool_name == "AskUserQuestion":
        # Your implementation to collect answers from the user
        return await handle_clarifying_questions(input_data)
    # Handle other tools normally
    return await prompt_for_approval(tool_name, input_data)
```

```typescript TypeScript
canUseTool: async (toolName, input) => {
  if (toolName === "AskUserQuestion") {
    // Your implementation to collect answers from the user
    return handleClarifyingQuestions(input);
  }
  // Handle other tools normally
  return promptForApproval(toolName, input);
};
```

**3. 解析问题输入**

输入以 `questions` 数组的形式包含 Claude 的问题。每个问题有 `question`（要展示的文本）、`options`（选项）和 `multiSelect`（是否允许多选）：

```json
{
  "questions": [
    {
      "question": "How should I format the output?",
      "header": "Format",
      "options": [
        { "label": "Summary", "description": "Brief overview" },
        { "label": "Detailed", "description": "Full explanation" }
      ],
      "multiSelect": false
    },
    {
      "question": "Which sections should I include?",
      "header": "Sections",
      "options": [
        { "label": "Introduction", "description": "Opening context" },
        { "label": "Conclusion", "description": "Final summary" }
      ],
      "multiSelect": true
    }
  ]
}
```

完整字段说明见[问题格式](#question-format)。

**4. 收集用户的回答**

把问题展示给用户并收集他们的选择。具体怎么做取决于你的应用：终端提示、Web 表单、移动端对话框等。

**5. 把回答返回给 Claude**

构建 `answers` 对象，它是一条记录，每个键是 `question` 文本，每个值是所选选项的 `label`：

| 来自问题对象 | 用作 |
| - | - |
| `question` 字段（例如 `"How should I format the output?"`） | 键 |
| 所选选项的 `label` 字段（例如 `"Summary"`） | 值 |

对于多选问题，传入标签数组或用 `", "` 连接它们。如果你[支持自由文本输入](#support-free-text-input)，请把用户的自定义文本作为值。

```python Python
return PermissionResultAllow(
    updated_input={
        "questions": input_data.get("questions", []),
        "answers": {
            "How should I format the output?": "Summary",
            "Which sections should I include?": ["Introduction", "Conclusion"],
        },
    }
)
```

```typescript TypeScript
return {
  behavior: "allow",
  updatedInput: {
    questions: input.questions,
    answers: {
      "How should I format the output?": "Summary",
      "Which sections should I include?": "Introduction, Conclusion"
    }
  }
};
```

### 问题格式

输入以 `questions` 数组的形式包含 Claude 生成的问题。每个问题有以下字段：

| 字段 | 说明 |
| - | - |
| `question` | 要展示的完整问题文本 |
| `header` | 问题的简短标签（最多 12 个字符） |
| `options` | 2-4 个选项的数组，每个都有 `label` 和 `description`。TypeScript 还可选 `preview`。见[选项预览](#option-previews-typescript)。 |
| `multiSelect` | 为 `true` 时，用户可以多选 |

你的回调接收到的结构：

```json
{
  "questions": [
    {
      "question": "How should I format the output?",
      "header": "Format",
      "options": [
        { "label": "Summary", "description": "Brief overview of key points" },
        { "label": "Detailed", "description": "Full explanation with examples" }
      ],
      "multiSelect": false
    }
  ]
}
```

#### 选项预览（TypeScript）

`toolConfig.askUserQuestion.previewFormat` 会为每个选项添加一个 `preview` 字段，使你的应用能在标签旁展示可视化模型。不设置该项时，Claude 不会生成预览，该字段也不存在。

| `previewFormat` | `preview` 包含 |
| :- | :- |
| 未设置（默认） | 字段不存在。Claude 不生成预览。 |
| `"markdown"` | ASCII 艺术字和围栏代码块 |
| `"html"` | 带样式的 `<div>` 片段（SDK 会在你的回调运行前拒绝 `<script>`、`<style>` 和 `<!DOCTYPE>`） |

该格式适用于会话中的所有问题。对于可视化对比有帮助的选项（布局选择、配色方案），Claude 会包含 `preview`；对于没有帮助的（是/否确认、纯文本选项），则省略。渲染前请检查是否为 `undefined`。

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Help me choose a card layout",
  options: {
    toolConfig: {
      askUserQuestion: { previewFormat: "html" }
    },
    canUseTool: async (toolName, input) => {
      // input.questions[].options[].preview is an HTML string or undefined
      return { behavior: "allow", updatedInput: input };
    }
  }
})) {
  // ...
}
```

带 HTML 预览的选项：

```json
{
  "label": "Compact",
  "description": "Title and metric value only",
  "preview": "<div style=\"padding:12px;border:1px solid #ddd;border-radius:8px\"><div style=\"font-size:12px;color:#666\">Active users</div><div style=\"font-size:28px;font-weight:600\">1,284</div></div>"
}
```

### 响应格式

返回一个 `answers` 对象，把每个问题的 `question` 字段映射到所选选项的 `label`：

| 字段 | 说明 |
| - | - |
| `questions` | 原样传回原始问题数组（工具处理所必需） |
| `answers` | 键为问题文本、值为所选标签的对象 |
| `response` | 可选的自由形式回复，用户用它代替回答结构化问题 |

对于多选问题，传入标签数组或用 `", "` 连接它们。对于每题的自由文本（例如「其他」选项），把用户的文本放进 `answers[question]`，见[支持自由文本输入](#support-free-text-input)。仅当你的 UI 允许用户关闭问题卡片并输入一条不属于任何具体问题的通用回复时，才设置 `response`。设置 `response` 时，Claude 收到的是「The user responded: …」，而不是逐题回答列表。

```jsonc
{
  "questions": [
    // ...
  ],
  "answers": {
    "How should I format the output?": "Summary",
    "Which sections should I include?": ["Introduction", "Conclusion"]
  }
}
```

#### 支持自由文本输入

Claude 的预定义选项并不总能覆盖用户想要的内容。要让用户输入自己的答案，可以在 Claude 的选项之后显示一个额外的「其他」选项，接受文本输入。把用户的自定义文本作为答案值（而不是「其他」这个词）。

完整实现见下方的[完整示例](#complete-example)。

### 完整示例

当 Claude 需要用户输入才能继续时，它会提出澄清问题。例如，当被要求帮忙决定移动应用的 tech stack 时，Claude 可能会询问跨平台还是原生、后端偏好或目标平台。这些问题帮助 Claude 做出符合用户偏好的决定，而不是靠猜测。

这个示例在终端应用中处理这些问题。每一步发生的事情如下：

1. **路由请求**：`canUseTool` 回调检查工具名是否为 `"AskUserQuestion"`，并交给专门的处理函数
2. **显示问题**：处理函数遍历 `questions` 数组，打印每个问题及编号选项
3. **收集输入**：用户可以输入数字选择选项，也可以直接输入自由文本（例如 "jquery"、"i don't know"）
4. **映射答案**：代码检查输入是数字（使用选项的 label）还是自由文本（直接使用文本）
5. **返回给 Claude**：响应同时包含原始的 `questions` 数组和 `answers` 映射

把 TypeScript 版本保存为 `ask.ts` 并用 `npx tsx ask.ts` 运行，或把 Python 版本保存为 `ask.py` 并用 `python ask.py` 运行。

```python Python
import asyncio

from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query
from claude_agent_sdk.types import HookMatcher, PermissionResultAllow


def parse_response(response: str, options: list) -> str:
    """Parse user input as option number(s) or free text."""
    try:
        indices = [int(s.strip()) - 1 for s in response.split(",")]
        labels = [options[i]["label"] for i in indices if 0 <= i < len(options)]
        return ", ".join(labels) if labels else response
    except ValueError:
        return response


async def handle_ask_user_question(input_data: dict) -> PermissionResultAllow:
    """Display Claude's questions and collect user answers."""
    answers = {}

    for q in input_data.get("questions", []):
        print(f"\n{q['header']}: {q['question']}")

        options = q["options"]
        for i, opt in enumerate(options):
            print(f"  {i + 1}. {opt['label']} - {opt['description']}")
        if q.get("multiSelect"):
            print("  (Enter numbers separated by commas, or type your own answer)")
        else:
            print("  (Enter a number, or type your own answer)")

        response = input("Your choice: ").strip()
        answers[q["question"]] = parse_response(response, options)

    return PermissionResultAllow(
        updated_input={
            "questions": input_data.get("questions", []),
            "answers": answers,
        }
    )


async def can_use_tool(
    tool_name: str, input_data: dict, context
) -> PermissionResultAllow:
    # Route AskUserQuestion to our question handler
    if tool_name == "AskUserQuestion":
        return await handle_ask_user_question(input_data)
    # Auto-approve other tools for this example
    return PermissionResultAllow(updated_input=input_data)


async def prompt_stream():
    yield {
        "type": "user",
        "message": {
            "role": "user",
            "content": "Help me decide on the tech stack for a new mobile app",
        },
    }


# Required workaround: dummy hook keeps the stream open for can_use_tool
async def dummy_hook(input_data, tool_use_id, context):
    return {"continue_": True}


async def main():
    async for message in query(
        prompt=prompt_stream(),
        options=ClaudeAgentOptions(
            can_use_tool=can_use_tool,
            hooks={"PreToolUse": [HookMatcher(matcher=None, hooks=[dummy_hook])]},
        ),
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";
import type { PermissionResult } from "@anthropic-ai/claude-agent-sdk";
import * as readline from "readline/promises";

// Helper to prompt user for input in the terminal
async function prompt(question: string): Promise<string> {
  const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
  const answer = await rl.question(question);
  rl.close();
  return answer;
}

// Parse user input as option number(s) or free text
function parseResponse(response: string, options: any[]): string {
  const indices = response.split(",").map((s) => parseInt(s.trim()) - 1);
  const labels = indices
    .filter((i) => !isNaN(i) && i >= 0 && i < options.length)
    .map((i) => options[i].label);
  return labels.length > 0 ? labels.join(", ") : response;
}

// Display Claude's questions and collect user answers
async function handleAskUserQuestion(input: any): Promise<PermissionResult> {
  const answers: Record<string, string> = {};

  for (const q of input.questions) {
    console.log(`\n${q.header}: ${q.question}`);

    const options = q.options;
    options.forEach((opt: any, i: number) => {
      console.log(`  ${i + 1}. ${opt.label} - ${opt.description}`);
    });
    if (q.multiSelect) {
      console.log("  (Enter numbers separated by commas, or type your own answer)");
    } else {
      console.log("  (Enter a number, or type your own answer)");
    }

    const response = (await prompt("Your choice: ")).trim();
    answers[q.question] = parseResponse(response, options);
  }

  // Return the answers to Claude (must include original questions)
  return {
    behavior: "allow",
    updatedInput: { questions: input.questions, answers }
  };
}

async function main() {
  for await (const message of query({
    prompt: "Help me decide on the tech stack for a new mobile app",
    options: {
      canUseTool: async (toolName, input) => {
        // Route AskUserQuestion to our question handler
        if (toolName === "AskUserQuestion") {
          return handleAskUserQuestion(input);
        }
        // Auto-approve other tools for this example
        return { behavior: "allow", updatedInput: input };
      }
    }
  })) {
    if ("result" in message) console.log(message.result);
  }
}

main();
```

## 限制

* **子 agent**：通过 Agent 工具生成的子 agent 目前无法使用 `AskUserQuestion`
* **问题限制**：每次 `AskUserQuestion` 调用支持 1-4 个问题，每个问题有 2-4 个选项

## 其他获取用户输入的方式

`canUseTool` 回调和 `AskUserQuestion` 工具覆盖了大多数审批和澄清场景，但 SDK 还提供其他从用户获取输入的方式：

### 流式输入

当你需要执行以下操作时，使用[流式输入](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)：

* **在任务中途打断 agent**：在 Claude 工作时发送取消信号或改变方向
* **提供额外上下文**：添加 Claude 需要的信息，无需等它提问
* **构建聊天界面**：让用户在长时间运行的操作期间发送后续消息

流式输入非常适合用户在整个执行过程中与 agent 交互的对话式 UI，而不仅仅是在审批检查点交互。

### 自定义工具

当你需要执行以下操作时，使用[自定义工具](https://code.claude.com/docs/en/agent-sdk/custom-tools.md)：

* **收集结构化输入**：构建超出 `AskUserQuestion` 多项选择格式的表单、向导或多步骤工作流
* **集成外部审批系统**：连接现有的工单、工作流或审批平台
* **实现领域特定的交互**：创建针对你应用需求定制的工具，例如代码审查界面或部署检查清单

自定义工具让你完全控制交互，但比使用内置的 `canUseTool` 回调需要更多实现工作。

## 相关资源

* [配置权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)：设置权限模式和规则
* [用 hook 控制执行](https://code.claude.com/docs/en/agent-sdk/hooks.md)：在 agent 生命周期的关键点运行自定义代码
* [TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md#canusetool)：完整的 canUseTool API 文档
