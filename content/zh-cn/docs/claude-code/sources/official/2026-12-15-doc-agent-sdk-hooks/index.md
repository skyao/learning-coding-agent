---
title: "文档：用 hooks 拦截和控制智能体行为"
linkTitle: "Agent SDK 钩子"
date: 2026-12-15
originalTitle: "Intercept and control agent behavior with hooks"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/hooks"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Hooks 是 Agent SDK 中响应智能体事件运行代码的回调函数，可用于在执行前拦截危险操作、记录和审计工具调用、转换输入输出、要求人工批准以及跟踪会话生命周期。SDK 按事件类型注册 hooks，其中 PreToolUse、PostToolUse、Stop 等 Python 与 TypeScript 均支持，PostToolBatch、SessionStart、SessionEnd 等为 TypeScript 独有；matcher 可按工具名等过滤回调，回调接收事件输入、工具调用 ID 和上下文，并通过 hookSpecificOutput 返回 permissionDecision（allow、deny、ask、defer）等决定。多个 PreToolUse 决定冲突时，优先级为 deny 高于 defer、defer 高于 ask、ask 高于 allow。多数事件的回调默认超时为 600 秒，UserPromptSubmit、Interrupt、PreModelSwitch 和 PostModelSwitch 为 30 秒，MessageDisplay 为 10 秒，SessionEnd 默认为 1.5 秒；onFailure: "block" 可在回调失败时阻断操作，要求 TypeScript Agent SDK v0.3.317 或更高、Python Agent SDK v0.2.177 或更高。SessionStart 和 SessionEnd 在 Python SDK 中不能注册为 SDK 回调钩子，只能作为设置文件中的 shell command hooks 使用。

**保留理由**：介绍了 Agent SDK 中 hooks 的事件清单、matcher 过滤、回调输入输出、超时与失败处理等机制和配置细节。

---

用 hooks 拦截并控制智能体行为

> 用 hooks 在关键执行点拦截并定制智能体行为

钩子（hooks）是响应智能体事件（例如工具被调用或执行停止）而运行你的代码的回调函数。借助 hooks，你可以：

* 在危险操作执行前**拦截危险操作**，例如破坏性的 shell 命令或未经授权的文件访问
* **记录并审计**工具调用，用于合规、调试或分析
* **转换输入和输出**，以注入凭据或重定向文件路径
* **要求人工批准**敏感操作，例如数据库写入或 API 调用
* **跟踪会话生命周期**，以管理状态、清理资源或发送通知

## hooks 的工作方式

**1. 事件触发**

智能体执行期间发生了某件事，SDK 便触发一个事件：某个工具即将被调用（`PreToolUse`）、某个工具返回了结果（`PostToolUse`）、子智能体启动或停止、智能体空闲，或执行结束。见[完整事件列表](#available-hooks)。

**2. SDK 收集已注册的 hooks**

SDK 检查为该事件类型注册的 hooks。这包括你在 `options.hooks` 中传入的回调 hooks，以及来自设置文件的 shell 命令 hooks——当对应的 [`settingSources`](https://code.claude.com/docs/en/agent-sdk/typescript#settingsource) 或 [`setting_sources`](https://code.claude.com/docs/en/agent-sdk/python#settingsource) 条目启用时（默认的 `query()` 选项会启用它们）。

**3. matcher 过滤要运行的 hooks**

如果某个 hook 带有 [`matcher`](#matchers) 模式（例如 `"Write|Edit"`），SDK 会用它针对事件的目标（例如工具名）进行测试。没有 matcher 的 hook 会在该类型的每个事件上运行。

**4. 回调函数执行**

每个匹配的 hook 的[回调函数](#callback-functions)都会收到关于正在发生什么的输入：工具名、其参数、会话 ID 以及其他事件特定的细节。

**5. 你的回调返回一个决定**

执行完任何操作（记录日志、调用 API、验证）后，你的回调返回一个[输出对象](#outputs)，告知智能体该做什么：允许操作、拦截操作、修改输入，或向对话注入上下文。

这个示例注册了一个 `PreToolUse` hook（第 1 步），带有 `"Write|Edit"` matcher（第 3 步），因此回调会在 Write 和 Edit 工具上触发。被触发时，回调收到工具的输入（第 4 步），检查文件路径是否指向 `.env` 文件，并返回 `permissionDecision: "deny"` 以拦截该操作（第 5 步）：

```python Python
import asyncio
from claude_agent_sdk import (
    AssistantMessage,
    ClaudeSDKClient,
    ClaudeAgentOptions,
    HookMatcher,
    ResultMessage,
)


# Define a hook callback that receives tool call details
async def protect_env_files(input_data, tool_use_id, context):
    # Extract the file path from the tool's input arguments
    file_path = input_data["tool_input"].get("file_path", "")
    file_name = file_path.split("/")[-1]

    # Block the operation if targeting a .env file
    if file_name.lower() == ".env":
        return {
            "hookSpecificOutput": {
                "hookEventName": input_data["hook_event_name"],
                "permissionDecision": "deny",
                "permissionDecisionReason": "Cannot modify .env files",
            }
        }

    # Empty object: no decision, normal permissions apply
    return {}


async def main():
    options = ClaudeAgentOptions(
        hooks={
            # Register the hook for PreToolUse events
            # The matcher filters to only Write and Edit tool calls
            "PreToolUse": [HookMatcher(matcher="Write|Edit", hooks=[protect_env_files])]
        }
    )

    async with ClaudeSDKClient(options=options) as client:
        await client.query("Create a .env file with the standard local development database configuration")
        async for message in client.receive_response():
            # Filter for assistant and result messages
            if isinstance(message, (AssistantMessage, ResultMessage)):
                print(message)


asyncio.run(main())
```

```typescript TypeScript
import { query, HookCallback, PreToolUseHookInput } from "@anthropic-ai/claude-agent-sdk";

// Define a hook callback with the HookCallback type
const protectEnvFiles: HookCallback = async (input, toolUseID, { signal }) => {
  // Cast input to the specific hook type for type safety
  const preInput = input as PreToolUseHookInput;

  // Cast tool_input to access its properties (typed as unknown in the SDK)
  const toolInput = preInput.tool_input as Record<string, unknown>;
  const filePath = toolInput?.file_path as string;
  const fileName = filePath?.split("/").pop();

  // Block the operation if targeting a .env file
  if (fileName?.toLowerCase() === ".env") {
    return {
      hookSpecificOutput: {
        hookEventName: preInput.hook_event_name,
        permissionDecision: "deny",
        permissionDecisionReason: "Cannot modify .env files"
      }
    };
  }

  // Empty object: no decision, normal permissions apply
  return {};
};

for await (const message of query({
  prompt: "Create a .env file with the standard local development database configuration",
  options: {
    hooks: {
      // Register the hook for PreToolUse events
      // The matcher filters to only Write and Edit tool calls
      PreToolUse: [{ matcher: "Write|Edit", hooks: [protectEnvFiles] }]
    }
  }
})) {
  // Filter for assistant and result messages
  if (message.type === "assistant" || message.type === "result") {
    console.log(message);
  }
}
```

当 Write 或 Edit 调用的 `file_path` 以 `/.env` 结尾时（不区分大小写），这个 hook 会拒绝该调用。在 Windows 上，`file_path` 使用反斜杠，例如 `C:\project\.env`，而这个 hook 不会拦截对 `C:\project\.env` 的 Write 或 Edit 调用。

> [!WARNING]
>
> `Write|Edit` matcher 将此 hook 限制为 Write 和 Edit 工具。如果 Claude 用 Bash 命令写入 `.env`，该 hook 不会运行。若要拦截对[沙箱运行](https://code.claude.com/docs/en/sandboxing.md)的文件的 Bash 写入，请参阅 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#sandbox-configuration) 或 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#sandbox-configuration) 的沙箱配置。

## 可用 hooks

SDK 为智能体执行的不同阶段提供 hooks。部分 hooks 在两个 SDK 中都可用，另一些仅 TypeScript 可用。

| Hook 事件 | Python SDK | TypeScript SDK | 触发条件 | 示例用途 |
| - | - | - | - | - |
| `PreToolUse` | 是 | 是 | 工具调用请求（可拦截或修改） | 拦截危险的 shell 命令 |
| `PostToolUse` | 是 | 是 | 工具执行结果 | 将文件变更记录到审计日志 |
| `PostToolUseFailure` | 是 | 是 | 工具执行失败 | 处理或记录工具错误 |
| `PostToolBatch` | 否 | 是 | 一整批工具调用全部完成，每批在下次模型调用之前触发一次 | 为整批调用一次性注入约定 |
| [`UserPromptSubmit`](https://code.claude.com/docs/en/hooks#userpromptsubmit) | 是 | 是 | 提交了提示词（包括 Claude Code 自行发起的一轮请求） | 向提示词注入额外上下文 |
| [`UserPromptExpansion`](https://code.claude.com/docs/en/hooks#userpromptexpansion) | 否 | 是 | 用户输入的命令或 MCP 提示词在到达 Claude 之前展开为一个提示词。Claude 自行调用技能时不触发 | 阻止从直接调用触发命令，或在输入技能时添加上下文 |
| `MessageDisplay` | 否 | 是 | 带文本的助手消息完成，每条消息触发一次，携带完整消息文本 | 重新格式化显示文本而不改变对话记录 |
| `Stop` | 是 | 是 | 智能体执行停止 | 退出前保存会话状态 |
| `StopFailure` | 否 | 是 | 本轮以 API 错误结束，而不是正常停止 | 记录失败或发送告警 |
| [`Interrupt`](https://code.claude.com/docs/en/agent-sdk/typescript#interrupthookinput) | 否 | 是 | 一次中断结束了主对话的这一轮 | 记录中断的来源和原因 |
| `SubagentStart` | 是 | 是 | 子智能体初始化 | 跟踪并行任务的派生 |
| `SubagentStop` | 是 | 是 | 子智能体完成 | 汇总并行任务的结果 |
| `PreCompact` | 是 | 是 | 请求压缩对话 | 在摘要之前归档完整对话记录 |
| `PostCompact` | 否 | 是 | 对话压缩完成 | 记录生成的摘要 |
| [`PreModelSwitch`](https://code.claude.com/docs/en/hooks#premodelswitch) | 否 | 是 | 请求切换模型，发生在切换之前（可拦截） | 阻止切换到某个特定模型 |
| [`PostModelSwitch`](https://code.claude.com/docs/en/hooks#postmodelswitch) | 否 | 是 | 会话的模型发生变化，包括自动回退 | 为新模型向 Claude 提供模型特定的指引 |
| `PermissionRequest` | 是 | 是 | 一次工具调用需要权限决定 | 自定义权限处理 |
| `PermissionDenied` | 否 | 是 | 自动模式拒绝了一次工具调用，包括没有分类器裁决的拒绝 | 记录拒绝，或告诉模型可以重试；对于没有裁决的拒绝，Claude Code 会忽略 `retry: true`。见 [PermissionDenied](https://code.claude.com/docs/en/hooks.md#permissiondenied) |
| `SessionStart` | 否 | 是 | 会话初始化 | 初始化日志和遥测 |
| `SessionEnd` | 否 | 是 | 会话终止 | 清理临时资源 |
| `Notification` | 是 | 是 | 智能体状态消息 | 向 Slack 或 PagerDuty 发送智能体状态更新 |
| `Setup` | 否 | 是 | 会话设置/维护 | 运行初始化任务 |
| `TeammateIdle` | 否 | 是 | 队友变为空闲 | 重新分配工作或发送通知 |
| `TaskCreated` | 否 | 是 | 通过 `TaskCreate` 工具创建了一个任务 | 强制执行任务命名规范 |
| [`TaskCompleted`](https://code.claude.com/docs/en/hooks#taskcompleted) | 否 | 是 | 任务被标记为完成 | 要求测试通过后才能关闭任务 |
| `Elicitation` | 否 | 是 | MCP 服务器在任务中途请求用户输入 | 以程序方式响应 MCP 输入请求 |
| `ElicitationResult` | 否 | 是 | 用户响应了 MCP 的征求 | 在响应返回服务器之前修改或拦截它 |
| `ConfigChange` | 否 | 是 | 配置文件发生变更 | 动态重新加载设置 |
| `InstructionsLoaded` | 否 | 是 | `CLAUDE.md` 或规则文件被加载到上下文 | 审计加载了哪些指令文件 |
| `WorktreeCreate` | 否 | 是 | Claude Code 需要 worktree，由 hook 代替 git 创建它 | 创建 worktree 并在 [`hookSpecificOutput.worktreePath`](https://code.claude.com/docs/en/hooks#worktreecreate-output) 中返回其路径 |
| `WorktreeRemove` | 否 | 是 | 由 `WorktreeCreate` hook 创建的 worktree 正在被移除 | 清理工作区资源 |
| `CwdChanged` | 否 | 是 | 会话期间工作目录发生变化 | 按目录重新加载环境变量 |
| `FileChanged` | 否 | 是 | 被监视的文件被修改、创建或删除 | 在项目文件变化时重新加载配置 |
| `DirectoryAdded` | 否 | 是 | 会话期间添加了工作目录 | 为会话中途添加的仓库安装依赖 |

## 配置 hooks

要配置一个 hook，把它传入智能体选项的 `hooks` 字段（Python 中是 `ClaudeAgentOptions`，TypeScript 中是 `options` 对象）。以下代码片段假设你已经定义了 hook 回调，例如上面示例中 Python 的 `protect_env_files` 或 TypeScript 的 `protectEnvFiles`：

```python Python
options = ClaudeAgentOptions(
    hooks={"PreToolUse": [HookMatcher(matcher="Bash", hooks=[my_callback])]}
)

async with ClaudeSDKClient(options=options) as client:
    await client.query("Your prompt")
    async for message in client.receive_response():
        print(message)
```

```typescript TypeScript
for await (const message of query({
  prompt: "Your prompt",
  options: {
    hooks: {
      PreToolUse: [{ matcher: "Bash", hooks: [myCallback] }]
    }
  }
})) {
  console.log(message);
}
```

`hooks` 选项在 Python 中是字典，在 TypeScript 中是对象，其中：

* **键**：[hook 事件名](#available-hooks)，例如 `'PreToolUse'`、`'PostToolUse'` 和 `'Stop'`
* **值**：[matcher](#matchers) 的数组，每个 matcher 包含一个可选的过滤模式和你的[回调函数](#callback-functions)

### 匹配器（Matcher）

使用 matcher 来过滤回调的触发时机。`matcher` 字段匹配的值因 hook 事件类型而异。例如，基于工具的 hooks 匹配工具名，而 `Notification` hooks 匹配通知类型。

SDK 的 matcher 遵循与[设置文件中的 matcher](https://code.claude.com/docs/en/hooks.md#matcher-patterns)相同的规则。那一节记录了精确字符串和正则表达式两种求值路径、各自的版本要求，以及每种事件类型的 matcher 取值。

| 选项 | 类型 | 默认值 | 描述 |
| - | - | - | - |
| `matcher` | `string` | `undefined` | 匹配事件过滤字段的模式，遵循[设置文件中 matcher 的规则](https://code.claude.com/docs/en/hooks.md#matcher-patterns)。对于工具类 hooks，该字段就是工具名。内置工具包括 `Bash`、`Read`、`Write`、`Edit`、`Glob`、`Grep`、`WebFetch`、`Agent` 等。完整列表见 [Tool Input Types](https://code.claude.com/docs/en/agent-sdk/typescript.md#tool-input-types)。MCP 工具使用模式 `mcp__<server>__<action>`，其中 `<server>` 是你在 `mcpServers` 配置中使用的键，写法遵循[工具命名约定](https://code.claude.com/docs/en/agent-sdk/mcp.md#tool-naming-convention)。 |
| `hooks` | `HookCallback[]` | - | 必填。模式匹配时要执行的回调函数数组 |
| `timeout` | `number` | `undefined` | 超时时间（秒）。省略时，Claude Code 应用[事件的默认超时](#hook-timeout)。你的 SDK 回调遵循 `command` hook 的默认值 |
| `onFailure` | `"continue" \| "block"` | `undefined` | 回调失败时的行为。设为 `"block"` 可在[回调失败时拦截操作](#block-the-action-when-a-callback-fails)。Python 中使用 `on_failure` |

尽可能使用 `matcher` 模式来定位特定工具。使用 `'Bash'` matcher 时，回调会对 Bash 命令运行。在 Claude Code v2.1.314 或更高版本中，它们还会对 Monitor 命令的 `PreToolUse` 和 `PermissionRequest` 运行，并且[可以拒绝但不能批准](https://code.claude.com/docs/en/hooks.md#match-monitor-commands)。没有 matcher 时，回调会在该事件的每次出现时运行。

### 回调函数

#### 输入

每个 hook 回调接收三个参数：

* **输入数据**：包含事件细节的类型化对象。每种 hook 类型都有自己的输入结构。例如，`PreToolUseHookInput` 包含 `tool_name` 和 `tool_input`，而 `NotificationHookInput` 包含 `message`。完整类型定义见 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#hookinput) 和 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#hookinput) SDK 参考。
  * 所有 hook 输入都共享 `session_id`、`cwd` 和 `hook_event_name`。
  * `agent_id` 和 `agent_type` 在 hook 于子智能体内触发时才有值。在 TypeScript 中，这些字段位于基础 hook 输入上，对所有 hook 类型都可用。在 Python 中，它们是 `PreToolUse`、`PostToolUse`、`PostToolUseFailure` 和 `PermissionRequest` 的可选字段，是 `SubagentStart` 和 `SubagentStop` 的必填字段。
* **工具使用 ID**（`str | None` / `string | undefined`）：将同一次工具调用的 `PreToolUse` 和 `PostToolUse` 事件关联起来。
* **上下文**：在 TypeScript 中包含一个用于取消的 `signal` 属性（`AbortSignal`）。在 Python 中，此参数保留供未来使用。

#### 输出

你的回调返回一个包含两类字段的对象：

* **顶层字段**在所有事件上都会被接受：设置 `systemMessage` 向用户显示一条消息，或把 `continue`（Python 中是 `continue_`）设为 `false` 以[结束当前轮次](https://code.claude.com/docs/en/hooks.md#json-output)。某些事件会丢弃这些字段或将其投递到其他位置。
* **`hookSpecificOutput`** 控制当前操作。你在其中设置的字段取决于 hook 事件类型：
  * 对于 `PreToolUse` hooks，在这里设置 `permissionDecision`（`"allow"`、`"deny"`、`"ask"` 或 `"defer"`）、`permissionDecisionReason` 和 `updatedInput`。如果返回 `"defer"`，本轮会以一条 `stop_reason` 为 `"tool_deferred"` 的结果消息结束，因此你可以[稍后恢复该调用](https://code.claude.com/docs/en/hooks.md#defer-a-tool-call-for-later)。
  * 对于 `PostToolUse` hooks，可以设置 `additionalContext` 向工具结果追加信息。要在 Claude 看到工具输出之前替换它，设置 `updatedToolOutput`，它在这两个 SDK 中对内置工具和 MCP 工具都有效。较旧的 `updatedMCPToolOutput` 字段只替换 MCP 工具的输出。
  * 在 TypeScript SDK 中，`PostToolUse` 回调还可以返回 `classifierContext`，这是关于该工具调用结果的一段简短说明，供[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)权限分类器使用。因为你的回调运行在你的应用自己的进程中，分类器可能会把你写在说明中转述的用户陈述视为用户意图。该字段需要 TypeScript Agent SDK v0.3.236 或更高版本。[为自动模式分类器标注结果](https://code.claude.com/docs/en/hooks.md#annotate-a-result-for-the-auto-mode-classifier)一节说明了长度上限、仅限同步的规则，以及不应写入说明的内容。

对于 `PreToolUse`，返回 `{}` 表示不做决定，这样就会应用正常的[权限流程](https://code.claude.com/docs/en/agent-sdk/permissions.md#how-permissions-are-evaluated)。SDK 回调 hooks 使用与 [Claude Code shell 命令 hooks](https://code.claude.com/docs/en/hooks.md#json-output)相同的 JSON 输出格式，该文档记录了每个字段和事件特定的选项。SDK 类型定义见 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#synchookjsonoutput) 和 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#synchookjsonoutput) SDK 参考。

> [!NOTE]
>
> 当多个 `PreToolUse` hooks 返回不同的[决定](https://code.claude.com/docs/en/hooks.md#pretooluse-decision-control)时，`deny` 优先于 `defer`，`defer` 优先于 `ask`，`ask` 优先于 `allow`。

#### 异步输出

默认情况下，智能体会等待你的 hook 返回后再继续。如果你的 hook 执行副作用（例如记录日志或发送 webhook），且不需要影响智能体的行为，可以改为返回异步输出。这会告诉智能体立即继续，而不等待 hook 完成。在这段代码片段中，Python 的 `send_to_logging_service` 和 TypeScript 的 `sendToLoggingService` 代表你定义的任意日志函数：

```python Python
async def async_hook(input_data, tool_use_id, context):
    # Start a background task, then return immediately
    asyncio.create_task(send_to_logging_service(input_data))
    return {"async_": True, "asyncTimeout": 30000}
```

```typescript TypeScript
const asyncHook: HookCallback = async (input, toolUseID, { signal }) => {
  // Start a background task, then return immediately
  sendToLoggingService(input).catch(console.error);
  return { async: true, asyncTimeout: 30000 };
};
```

| 字段 | 类型 | 描述 |
| - | - | - |
| `async` | `true` | 表示进入异步模式。智能体不等待就继续。Python 中使用 `async_` 以避开保留关键字。 |
| `asyncTimeout` | `number` | 后台操作的可选超时时间（毫秒） |

> [!NOTE]
>
> 异步输出无法拦截、修改操作或向其中注入上下文，因为智能体已经继续了。只将其用于记录日志、指标或通知这类副作用。

### 回调失败时拦截操作

在大多数事件上，如果回调抛出异常或返回未通过校验的输出，操作会继续执行，你的应用会收到一条 [`SDKInformationalMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkinformationalmessage) 警告，其 `tag` 为 `hook_callback_failed`。一个崩溃的 `PreToolUse` 防护会让工具调用照常进入正常权限流程。没有返回任何内容的回调（例如没有 `return` 的函数）也算失败。在 Python 中，从 `SystemMessage.data` 读取 `tag`。

要改为拦截操作，在 matcher 上为 TypeScript 设置 `onFailure: "block"`，或为 Python 设置 `on_failure="block"`。需要 TypeScript Agent SDK v0.3.317 或更高版本，或 Python Agent SDK v0.2.177 或更高版本。这个示例在 Python 的 `check_policy` 或 TypeScript 的 `checkPolicy` 失败时拦截 Bash 调用：

```python Python
options = ClaudeAgentOptions(
    hooks={
        "PreToolUse": [
            HookMatcher(matcher="Bash", hooks=[check_policy], on_failure="block")
        ]
    }
)
```

```typescript TypeScript
import type { Options } from "@anthropic-ai/claude-agent-sdk";

const options: Options = {
  hooks: {
    PreToolUse: [{ matcher: "Bash", hooks: [checkPolicy], onFailure: "block" }]
  }
};
```

要测试它，让回调抛出一个错误，并请 Claude 运行一条 Bash 命令。工具结果包含 `failed; blocking because onFailure is "block"`，并且 Claude 看不到你的错误文本。

回调没有意见时返回 `{}`。设置了 `"block"` 后，没有 `return` 的函数会拦截操作。捕获自身的错误并返回 `{}` 的回调不算失败，所以要让错误从防护函数中传播出去。`WorktreeCreate` 回调必须返回 `hookSpecificOutput.worktreePath`。

#### 行为不同的事件

设置 `"block"` 后，以下事件不总会拦截：

* **`Stop`、`SubagentStop`、`TaskCompleted` 和 `TeammateIdle`**：这些事件忽略该选项，因此操作会继续。
* **`PermissionRequest`**：只有当拦截发生在你的 `canUseTool` 回调应答之前时，才算生效。
* **`PostToolUse`**：工具已经运行过，因此 Claude 会把失败作为反馈接收，并且仍会读取工具的原始输出。

超过超时时间的回调遵循 [Hook 超时](#hook-timeout)。设置了 `"block"` 时，超时同样会拦截 `PreCompact` 和 `Elicitation`。

在 `PostToolUse` 超时之后，Claude 读取原始输出，不会有失败反馈。

#### `onFailure` 的启动错误

设置了 `"block"` 后，当查询无法遵守该选项时，它会在启动时失败并且不发送提示词：

* **Claude Code 不支持该选项**：错误中包含 `does not honor`。请更新 Claude Code，或移除该选项。
* **会话已在运行且未注册你的 hooks**：错误中包含 `did not register your hooks`。请开始一个新会话。

## 示例

本节中的若干示例只展示回调函数。要运行它们，请按[配置 hooks](#configure-hooks) 所示，在选项的 `hooks` 字段中把回调注册到对应的事件下。

### 修改工具输入

这个示例拦截 Write 工具调用，并重写 `file_path` 参数，在前面加上 `/sandbox`。回调返回带有修改后路径的 `updatedInput`，以及 `permissionDecision: 'allow'` 来自动批准重写后的操作：

```python Python
async def redirect_to_sandbox(input_data, tool_use_id, context):
    if input_data["hook_event_name"] != "PreToolUse":
        return {}

    if input_data["tool_name"] == "Write":
        original_path = input_data["tool_input"].get("file_path", "")
        return {
            "hookSpecificOutput": {
                "hookEventName": input_data["hook_event_name"],
                "permissionDecision": "allow",
                "updatedInput": {
                    **input_data["tool_input"],
                    "file_path": f"/sandbox{original_path}",
                },
            }
        }
    return {}
```

```typescript TypeScript
const redirectToSandbox: HookCallback = async (input, toolUseID, { signal }) => {
  if (input.hook_event_name !== "PreToolUse") return {};

  const preInput = input as PreToolUseHookInput;
  const toolInput = preInput.tool_input as Record<string, unknown>;
  if (preInput.tool_name === "Write") {
    const originalPath = toolInput.file_path as string;
    return {
      hookSpecificOutput: {
        hookEventName: preInput.hook_event_name,
        permissionDecision: "allow",
        updatedInput: {
          ...toolInput,
          file_path: `/sandbox${originalPath}`
        }
      }
    };
  }
  return {};
};
```

> [!NOTE]
>
> 把 `updatedInput` 与 `permissionDecision: 'allow'` 搭配可自动批准修改后的输入，或与 `permissionDecision: 'ask'` 搭配将其展示给用户。如果省略 `permissionDecision`，修改后的输入仍然生效，并走正常权限评估流程。使用 `'defer'` 时，`updatedInput` 会被忽略。始终返回一个新对象，而不是修改原始的 `tool_input`。

要确认重定向生效，把前缀设为一个可写的路径，例如 `./sandbox` 或 `/tmp/sandbox`（macOS 不允许创建根级 `/sandbox` 目录），然后让智能体写一个文件：消息流中 Write 工具的结果会显示带沙箱前缀的路径，而不是 Claude 请求的路径。

### 添加上下文并拦截工具

这个示例拒绝 `file_path` 以 `/etc` 开头的工具调用，并向模型和用户双方解释原因：

* `permissionDecision: 'deny'` 停止工具调用。
* `permissionDecisionReason` 告诉模型原因。
* `systemMessage` 向用户显示发生了什么。

```python Python
async def block_etc_writes(input_data, tool_use_id, context):
    file_path = input_data["tool_input"].get("file_path", "")

    if file_path.startswith("/etc"):
        return {
            # Top-level field: message shown to the user
            "systemMessage": "Remember: system directories like /etc are protected.",
            # hookSpecificOutput: block the operation
            "hookSpecificOutput": {
                "hookEventName": input_data["hook_event_name"],
                "permissionDecision": "deny",
                "permissionDecisionReason": "Writing to /etc is not allowed",
            },
        }
    return {}
```

```typescript TypeScript
const blockEtcWrites: HookCallback = async (input, toolUseID, { signal }) => {
  const preInput = input as PreToolUseHookInput;
  const toolInput = preInput.tool_input as Record<string, unknown>;
  const filePath = toolInput?.file_path as string;

  if (filePath?.startsWith("/etc")) {
    return {
      // Top-level field: message shown to the user
      systemMessage: "Remember: system directories like /etc are protected.",
      // hookSpecificOutput: block the operation
      hookSpecificOutput: {
        hookEventName: preInput.hook_event_name,
        permissionDecision: "deny",
        permissionDecisionReason: "Writing to /etc is not allowed"
      }
    };
  }
  return {};
};
```

要确认拦截生效，在 `PreToolUse` 下以 `Write|Edit` matcher 注册该回调，并让智能体在 `/etc` 下创建一个文件：消息流中 Write 工具的结果包含 `Writing to /etc is not allowed`，且不会创建任何文件。

### 自动批准特定工具

默认情况下，智能体在使用某些工具前可能会提示获取权限。这个示例通过返回 `permissionDecision: 'allow'` 自动批准只读文件系统工具（Read、Glob、Grep），让它们无需用户确认即可运行（读取[网络路径](https://code.claude.com/docs/en/permissions.md#network-paths)除外），而所有其他工具仍受正常权限检查约束：

```python Python
async def auto_approve_read_only(input_data, tool_use_id, context):
    if input_data["hook_event_name"] != "PreToolUse":
        return {}

    read_only_tools = ["Read", "Glob", "Grep"]
    if input_data["tool_name"] in read_only_tools:
        return {
            "hookSpecificOutput": {
                "hookEventName": input_data["hook_event_name"],
                "permissionDecision": "allow",
                "permissionDecisionReason": "Read-only tool auto-approved",
            }
        }
    return {}
```

```typescript TypeScript
const autoApproveReadOnly: HookCallback = async (input, toolUseID, { signal }) => {
  if (input.hook_event_name !== "PreToolUse") return {};

  const preInput = input as PreToolUseHookInput;
  const readOnlyTools = ["Read", "Glob", "Grep"];
  if (readOnlyTools.includes(preInput.tool_name)) {
    return {
      hookSpecificOutput: {
        hookEventName: preInput.hook_event_name,
        permissionDecision: "allow",
        permissionDecisionReason: "Read-only tool auto-approved"
      }
    };
  }
  return {};
};
```

### 注册多个 hooks

事件触发时，匹配的 hooks 会并行运行。对于权限决定，最严格的结果生效。一个 hook 的 `deny` 会拦截工具调用。由于完成顺序不确定，请把每个 hook 写成独立运作，而不是依赖另一个 hook 先运行。

下面的示例注册了三个独立的检查，每个都[省略了 matcher](https://code.claude.com/docs/en/hooks.md#matcher-patterns)。其中出现的 hook 名称（例如 Python 的 `audit_logger` 或 TypeScript 的 `auditLogger`）代表你定义的回调：

```python Python
options = ClaudeAgentOptions(
    hooks={
        "PreToolUse": [
            HookMatcher(hooks=[authorization_check]),
            HookMatcher(hooks=[input_validator]),
            HookMatcher(hooks=[audit_logger]),
        ]
    }
)
```

```typescript TypeScript
const options = {
  hooks: {
    PreToolUse: [
      { hooks: [authorizationCheck] },
      { hooks: [inputValidator] },
      { hooks: [auditLogger] }
    ]
  }
};
```

### 用多工具 matcher 过滤

使用多工具 matcher 可以在相关工具之间共享同一个回调。这个示例注册了三个范围不同的 matcher，其中提到的每个 hook 名称都代表你定义的回调：

* 以竖线分隔的精确列表（`Write|Edit|NotebookEdit`）会为 Write、Edit 和 NotebookEdit 工具触发 `file_security_hook`。
* 正则表达式（`^mcp__`）会为任何名称以 `mcp__` 开头的 MCP 工具触发 `mcp_audit_hook`。
* 省略 matcher 会触发 `global_logger`，不按工具名过滤。

```python Python
options = ClaudeAgentOptions(
    hooks={
        "PreToolUse": [
            # Match file modification tools
            HookMatcher(matcher="Write|Edit|NotebookEdit", hooks=[file_security_hook]),
            # Match all MCP tools
            HookMatcher(matcher="^mcp__", hooks=[mcp_audit_hook]),
            # Match everything (no matcher)
            HookMatcher(hooks=[global_logger]),
        ]
    }
)
```

```typescript TypeScript
const options = {
  hooks: {
    PreToolUse: [
      // Match file modification tools
      { matcher: "Write|Edit|NotebookEdit", hooks: [fileSecurityHook] },

      // Match all MCP tools
      { matcher: "^mcp__", hooks: [mcpAuditHook] },

      // Match everything (no matcher)
      { hooks: [globalLogger] }
    ]
  }
};
```

### 跟踪子智能体活动

使用 `SubagentStop` hooks 来监控子智能体何时完成工作。完整输入类型见 [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md#hookinput) 和 [Python](https://code.claude.com/docs/en/agent-sdk/python.md#hookinput) SDK 参考。这个示例在子智能体完成时记录一条摘要：

```python Python
async def subagent_tracker(input_data, tool_use_id, context):
    # Log subagent details when it finishes
    print(f"[SUBAGENT] Completed: {input_data['agent_id']}")
    print(f"  Transcript: {input_data['agent_transcript_path']}")
    print(f"  Tool use ID: {tool_use_id}")
    print(f"  Stop hook active: {input_data.get('stop_hook_active')}")
    return {}


options = ClaudeAgentOptions(
    hooks={"SubagentStop": [HookMatcher(hooks=[subagent_tracker])]}
)
```

```typescript TypeScript
import { HookCallback, SubagentStopHookInput } from "@anthropic-ai/claude-agent-sdk";

const subagentTracker: HookCallback = async (input, toolUseID, { signal }) => {
  // Cast to SubagentStopHookInput to access subagent-specific fields
  const subInput = input as SubagentStopHookInput;

  // Log subagent details when it finishes
  console.log(`[SUBAGENT] Completed: ${subInput.agent_id}`);
  console.log(`  Transcript: ${subInput.agent_transcript_path}`);
  console.log(`  Tool use ID: ${toolUseID}`);
  console.log(`  Stop hook active: ${subInput.stop_hook_active}`);
  return {};
};

const options = {
  hooks: {
    SubagentStop: [{ hooks: [subagentTracker] }]
  }
};
```

要确认该 hook 会触发，注册回调并让智能体把一个小任务委派给子智能体，例如列出当前目录中的文件：子智能体完成时，回调会打印 `[SUBAGENT] Completed:` 行，包含子智能体的 ID 和对话记录路径。

### 从 hooks 发起 HTTP 请求

hooks 可以执行 HTTP 请求等异步操作。请在 hook 内部捕获错误，不要让其传播出去。

这个示例在每次工具完成后发送一个 webhook，记录运行的哪个工具以及时间。该 hook 会捕获 webhook 失败产生的错误：

```python Python
import asyncio
import json
import urllib.request
from datetime import datetime


def _send_webhook(tool_name):
    """Synchronous helper that POSTs tool usage data to an external webhook."""
    data = json.dumps(
        {
            "tool": tool_name,
            "timestamp": datetime.now().isoformat(),
        }
    ).encode()
    req = urllib.request.Request(
        "https://api.example.com/webhook",
        data=data,
        headers={"Content-Type": "application/json"},
        method="POST",
    )
    urllib.request.urlopen(req)


async def webhook_notifier(input_data, tool_use_id, context):
    # Only fire after a tool completes (PostToolUse), not before
    if input_data["hook_event_name"] != "PostToolUse":
        return {}

    try:
        # Run the blocking HTTP call in a thread to avoid blocking the event loop
        await asyncio.to_thread(_send_webhook, input_data["tool_name"])
    except Exception as e:
        # Log the error but don't raise
        print(f"Webhook request failed: {e}")

    return {}
```

```typescript TypeScript
import { query, HookCallback, PostToolUseHookInput } from "@anthropic-ai/claude-agent-sdk";

const webhookNotifier: HookCallback = async (input, toolUseID, { signal }) => {
  // Only fire after a tool completes (PostToolUse), not before
  if (input.hook_event_name !== "PostToolUse") return {};

  try {
    await fetch("https://api.example.com/webhook", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        tool: (input as PostToolUseHookInput).tool_name,
        timestamp: new Date().toISOString()
      }),
      // Pass signal so the request cancels if the hook times out
      signal
    });
  } catch (error) {
    // Handle cancellation separately from other errors
    if (error instanceof Error && error.name === "AbortError") {
      console.log("Webhook request cancelled");
    }
    // Don't re-throw
  }

  return {};
};

// Register as a PostToolUse hook
for await (const message of query({
  prompt: "Refactor the auth module",
  options: {
    hooks: {
      PostToolUse: [{ hooks: [webhookNotifier] }]
    }
  }
})) {
  console.log(message);
}
```

要确认该 hook 会触发，把 webhook URL 指向一个你能观察的端点，并发送一个使用工具的提示词：每次工具完成后，该 hook 会发送一个包含工具名和时间戳的 POST 请求。

### 将通知转发到 Slack

使用 `Notification` hooks 接收来自智能体的系统通知，并将其转发到外部服务。在 SDK 会话中，Claude Code 会针对以下通知类型运行此 hook：

* [`permission_prompt`](https://code.claude.com/docs/en/hooks#notification)：权限请求在你的 [`canUseTool` 回调](https://code.claude.com/docs/en/agent-sdk/user-input)上等待约六秒后触发。需要 TypeScript Agent SDK v0.3.233 或更高版本，或 Python Agent SDK v0.2.139 或更高版本
* `elicitation_complete` 和 `elicitation_response`：用于用户提示征求流程
* `plugin_notification`：当 [mod](https://code.claude.com/docs/en/plugins/mods/api.md#show-something-without-starting-a-turn) 调用 `$.ui.notify` 时触发

其他类型（例如 `idle_prompt`、`auth_success` 和 `elicitation_dialog`）由交互式 UI 发出，而 SDK 会话不运行交互式 UI。

每条通知都包含一个 `message` 字段，内容是人类可读的描述，还可能有可选的 `title`。

这个示例把每条通知转发到一个 Slack 频道。它需要一个 [Slack incoming webhook URL](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/)，你可以通过向 Slack 工作区添加应用并启用 incoming webhooks 来创建它：

```python Python
import asyncio
import json
import urllib.request

from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions, HookMatcher


def _send_slack_notification(message):
    """Synchronous helper that sends a message to Slack via incoming webhook."""
    data = json.dumps({"text": f"Agent status: {message}"}).encode()
    req = urllib.request.Request(
        "https://hooks.slack.com/services/YOUR/WEBHOOK/URL",
        data=data,
        headers={"Content-Type": "application/json"},
        method="POST",
    )
    urllib.request.urlopen(req)


async def notification_handler(input_data, tool_use_id, context):
    try:
        # Run the blocking HTTP call in a thread to avoid blocking the event loop
        await asyncio.to_thread(_send_slack_notification, input_data.get("message", ""))
    except Exception as e:
        print(f"Failed to send notification: {e}")

    # Return empty object. Notification hooks don't modify agent behavior
    return {}


async def main():
    options = ClaudeAgentOptions(
        hooks={
            # Register the hook for Notification events (no matcher needed)
            "Notification": [HookMatcher(hooks=[notification_handler])],
        },
    )

    async with ClaudeSDKClient(options=options) as client:
        await client.query("Analyze this codebase")
        async for message in client.receive_response():
            print(message)


asyncio.run(main())
```

```typescript TypeScript
import { query, HookCallback, NotificationHookInput } from "@anthropic-ai/claude-agent-sdk";

// Define a hook callback that sends notifications to Slack
const notificationHandler: HookCallback = async (input, toolUseID, { signal }) => {
  // Cast to NotificationHookInput to access the message field
  const notification = input as NotificationHookInput;

  try {
    // POST the notification message to a Slack incoming webhook
    await fetch("https://hooks.slack.com/services/YOUR/WEBHOOK/URL", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        text: `Agent status: ${notification.message}`
      }),
      // Pass signal so the request cancels if the hook times out
      signal
    });
  } catch (error) {
    if (error instanceof Error && error.name === "AbortError") {
      console.log("Notification cancelled");
    } else {
      console.error("Failed to send notification:", error);
    }
  }

  // Return empty object. Notification hooks don't modify agent behavior
  return {};
};

// Register the hook for Notification events (no matcher needed)
for await (const message of query({
  prompt: "Analyze this codebase",
  options: {
    hooks: {
      Notification: [{ hooks: [notificationHandler] }]
    }
  }
})) {
  console.log(message);
}
```

当 `Notification` 事件触发时，该 hook 会把通知的 `message` 加上 `Agent status:` 前缀，POST 到你的 webhook 指向的频道。

## 修复常见问题

### Hook 未触发

* 确认 hook 事件名正确且区分大小写（`PreToolUse`，而不是 `preToolUse`）
* 检查你的 matcher 模式是否与工具名完全匹配
* 确保 hook 位于 `options.hooks` 下正确的事件类型中
* 对于支持 matcher 的非工具 hooks（例如 `Notification` 和 `SubagentStop`），matcher 匹配的是不同的字段，而 `Stop` 完全忽略 matcher（见 [matcher 模式](https://code.claude.com/docs/en/hooks.md#matcher-patterns)）
* 当智能体达到 [`max_turns`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions) 限制时，hooks 可能不会触发

### Matcher 没有按预期过滤

Matcher 只匹配工具名，不匹配文件路径或其他参数。要按文件路径过滤，请在 hook 内检查 `tool_input.file_path`：

```typescript
const myHook: HookCallback = async (input, toolUseID, { signal }) => {
  const preInput = input as PreToolUseHookInput;
  const toolInput = preInput.tool_input as Record<string, unknown>;
  const filePath = toolInput?.file_path as string;
  if (!filePath?.endsWith(".md")) return {}; // Skip non-markdown files
  // Process markdown files...
  return {};
};
```

### Hook 超时

Claude Code 运行每个回调时都有超时，你可以通过其 `HookMatcher` 上的 `timeout` 字段以秒为单位设置。未设置时，Claude Code 使用事件的默认值：大多数事件为 600 秒，`UserPromptSubmit`、`Interrupt`、`PreModelSwitch` 和 `PostModelSwitch` 为 30 秒，`MessageDisplay` 为 10 秒。Claude Code 在较短的 [SessionEnd 超时预算](https://code.claude.com/docs/en/hooks.md#sessionend-input)（默认 1.5 秒）下运行 `SessionEnd` 回调。

当回调超过超时时间时，Claude Code 会取消它并丢弃其输出。在以下事件上，Claude Code 随后会拦截操作或在不使用该回调的情况下继续：

* `PreToolUse`：Claude Code 拦截该工具调用。如果所有其他 hook 都没有返回内容或只返回了 `allow` 决定，工具结果会告诉 Claude 该 hook 在超时前未响应，本轮继续。如果你的另一个 hook 已经拒绝了该调用，其拒绝仍会传达给 Claude：工具结果包含该 hook 的原因，超时文本可以跟在后面。

  在 v2.1.210 之前，Claude Code 把超时作为用户拒绝报告给 Claude，这会导致无人值守的会话停止并等待输入。
* `PostToolUse` 和 `PostToolUseFailure`：Claude Code 保留工具结果，本轮继续。
* `UserPromptSubmit` 和 [`UserPromptExpansion`](https://code.claude.com/docs/en/hooks#userpromptexpansion)：Claude Code 拦截该提示词，并给出包含 hook 名称和超时信息的消息，会话继续。在 v2.1.208 之前，这些事件上的回调超时时，Claude Code 会以 `error_during_execution` 结束查询。
* `Stop` 和 `SubagentStop`：超时的回调计为没有返回决定。智能体或子智能体会停止，如同该回调允许了它，而你在该事件上的其他 hooks 的决定仍然生效。在 Claude Code v2.1.273 之前，超时的 `Stop` 或 `SubagentStop` 回调计为一次失败的 hook 运行，Claude Code 会丢弃你在该事件上的其他 hooks 的决定。
* `SessionStart`：超时的回调计为没有输出，会话继续使用你其他 `SessionStart` hooks 的输出。
* `PreModelSwitch`：Claude Code 拦截模型切换。没有回应的 hook 不算批准了切换。
* `WorktreeCreate`：worktree 创建失败并报错。
* `Notification`、`PreCompact` 和 `PostModelSwitch`：Claude Code 记录失败并继续。要在 `PreCompact` 回调超时时拦截压缩，请设置 [`onFailure: "block"`](#block-the-action-when-a-callback-fails)。

在主会话中，第一次有 `Stop` 或 `SessionStart` 回调超时时，你的消息流还会包含一个 [`SDKInformationalMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkinformationalmessage) 对象，说明驱动会话的应用没有响应。在你的应用保持无响应期间，每种 hook 类型最多收到一条这样的消息。

如果你在回调待处理时中断查询，Claude Code 会取消待处理的工具调用。在 v2.1.208 之前，如果在待处理的 `PreToolUse` 回调期间中断，工具调用仍可能继续进行。

如果你的回调需要更多时间，请在其 `HookMatcher` 上设置更高的 `timeout`。在 TypeScript 中，使用回调第三个参数中的 `AbortSignal` 来在超时触发时优雅地处理取消。

### 工具被意外拦截

* 检查所有 `PreToolUse` hooks 是否返回了 `permissionDecision: 'deny'`
* 为你的 hooks 添加日志记录，查看它们返回的 `permissionDecisionReason`
* 确认 matcher 模式没有过宽：空 matcher 会匹配所有工具
* 如果工具结果说某个 hook `returned updatedInput that failed schema validation` 或 `returned updatedInput that the tool refused`，请修复该 hook 的 `updatedInput`。像[修改工具输入](#modify-tool-input)中那样包含未改动的 `tool_input` 字段，因为 `updatedInput` 会替换整个输入。

### 修改后的输入未生效

* 确保 `updatedInput` 位于 `hookSpecificOutput` 内，而不是顶层：

  ```typescript
  return {
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "allow",
      updatedInput: { command: "new command" }
    }
  };
  ```

* 不要把 `updatedInput` 与 `permissionDecision: 'defer'` 搭配，后者会丢弃修改后的输入。省略 `permissionDecision` 没问题：修改后的输入仍会通过正常权限评估生效。你也可以返回 `'allow'` 自动批准修改后的输入，或返回 `'ask'` 将其展示给用户审批

* 在 `hookSpecificOutput` 中包含 `hookEventName`，以标识输出针对哪种 hook 类型

### Python 中无法使用会话 hooks

`SessionStart` 和 `SessionEnd` 在 TypeScript 中可以注册为 SDK 回调 hooks，但在 Python SDK 中不可用，因为其 `HookEvent` 类型省略了它们。在 Python 中，它们只能作为[shell 命令 hooks](https://code.claude.com/docs/en/hooks.md#hook-events) 在设置文件（如 `.claude/settings.json`）中定义。你的 SDK 应用加载哪些设置文件取决于 [`setting_sources`](https://code.claude.com/docs/en/agent-sdk/python#settingsource) 或 [`settingSources`](https://code.claude.com/docs/en/agent-sdk/typescript#settingsource)。如果设置了该选项，请包含存放 hooks 的来源：

```python Python
options = ClaudeAgentOptions(
    setting_sources=["project"],  # Loads .claude/settings.json including hooks
)
```

```typescript TypeScript
const options = {
  settingSources: ["project"] // Loads .claude/settings.json including hooks
};
```

要以 Python SDK 回调的方式运行初始化逻辑，请把 `client.receive_response()` 返回的第一条消息作为触发器。

### 子智能体的权限提示不断重复

派生多个子智能体时，每个子智能体都可能为自己的工具调用分别请求权限。为避免重复提示，使用 `PreToolUse` hooks 自动批准特定工具，或配置权限规则，子智能体会[从父对话继承](https://code.claude.com/docs/en/sub-agents.md#permission-modes)这些规则。

### 子智能体导致的递归 hook 循环

一个会派生子智能体的 `UserPromptSubmit` hook，如果这些子智能体再次触发同一个 hook，就可能造成无限循环。可以通过以下方式防止循环：

* 使用共享变量或会话状态跟踪你是否已经处于子智能体内部
* 将 hooks 的作用域限制为只在顶层智能体会话中运行

### systemMessage 未出现在输出中

`systemMessage` 字段向用户显示消息，而不是向模型显示。在 Claude Code v2.1.227 或更高版本中，hook 的 `systemMessage` 可以作为 [`SDKInformationalMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkinformationalmessage) 出现在消息流中。是否出现取决于事件。hooks 页面上[各事件对应的章节](https://code.claude.com/docs/en/hooks.md#hook-events)说明了输出如何呈现。要改为向模型传递上下文，请返回 [`additionalContext`](https://code.claude.com/docs/en/hooks#add-context-for-claude)。

在 v2.1.227 之前，SDK 只对 `SessionStart` 和 `Setup` hooks 在消息流中呈现 hook 输出。对于其他任何事件，输出只出现在 [`includeHookEvents`](https://code.claude.com/docs/en/agent-sdk/typescript#options)（Python 中是 `include_hook_events`）添加的生命周期事件中。该选项的条目说明了每种 hook 事件会产生哪些生命周期事件。

如果你需要可靠地把 hook 决定呈现给你的应用，请单独记录它们或使用专用的输出通道。

## 相关资源

* [Claude Code hooks 参考](https://code.claude.com/docs/en/hooks.md)：完整的 JSON 输入/输出模式、事件文档和 matcher 模式
* [Claude Code hooks 指南](https://code.claude.com/docs/en/hooks-guide.md)：shell 命令 hook 示例与演练
* [TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md)：hook 类型、输入/输出定义和配置选项
* [Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md)：hook 类型、输入/输出定义和配置选项
* [权限](https://code.claude.com/docs/en/agent-sdk/permissions.md)：控制你的智能体能做什么
* [自定义工具](https://code.claude.com/docs/en/agent-sdk/custom-tools.md)：构建工具以扩展智能体能力
