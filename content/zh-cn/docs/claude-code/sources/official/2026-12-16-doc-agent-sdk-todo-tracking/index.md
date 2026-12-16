---
title: "文档：跟踪待办事项"
linkTitle: "待办事项跟踪"
date: 2026-12-16
originalTitle: "Track todos"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/todo-tracking"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [Agent 循环, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 默认只在 Claude Opus 4.7、Claude Sonnet 4.6、Claude Haiku 4.5 及更早模型上提供任务跟踪工具 `TodoWrite`、`TaskCreate`、`TaskGet`、`TaskUpdate`、`TaskList`，其他模型需通过 `allowedTools`/`allowed_tools`、`tools` 选项或设置 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` 才会启用；该默认集合适用于 Claude Code v2.1.268 及以后，TypeScript Agent SDK 自 v0.3.268 起内置。设置 `CLAUDE_CODE_ENABLE_TASKS=0` 时 Claude Code 提供 `TodoWrite` 而非四个 Task 工具。待办状态从 `pending` 到 `in_progress` 再到完成，可通过 `TaskUpdate` 设置 `status: "deleted"` 删除；Claude 通常为需要三步及以上不同动作的复杂多步任务创建待办，短小或单步请求可能跳过。应用读取助手消息中的 `tool_use` 块即可跟踪待办，`TaskCreate` 分配的任务 ID 需从携带 `tool_result` 的用户消息的 `tool_use_result` 字段读取。文档给出 TypeScript 和 Python 示例，分别演示监控任务变化（`maxTurns: 15`）和用 `TaskTracker` 类实时渲染进度（`maxTurns: 20`）。

**保留理由**：说明任务跟踪工具只在特定模型默认可用及如何按会话启用，列出待办生命周期与创建条件，并给出从 SDK 消息流读取 `TaskCreate`/`TaskUpdate` 及配对 `tool_use_result` 的示例。

---

> 在 Agent SDK 会话中跟踪待办事项（todo），并根据结构化工具调用在你的应用中渲染 Claude 的进度

Claude Code 默认只在[模型可用性](#model-availability)下列出的模型上提供[任务跟踪工具](https://code.claude.com/docs/en/tools-reference.md#task-tool-availability)。较新的模型无需书面待办列表即可跟踪多步工作，因此在那些模型上，你不需要本页的任何内容，Claude 就能完成多步任务。

在具备任务跟踪工具的会话中，Claude 会维护一份书面待办列表，并在工作时更新每个条目的状态。你会以结构化工具调用的形式在消息流中看到每次变更。只有当你的应用读取这些工具调用时（无论是记录任务活动还是渲染自己的进度显示），才让会话启用这些工具。

## 模型可用性

> [!NOTE]
>
> 默认情况下，以下工具只在 Claude Opus 4.7、Claude Sonnet 4.6、Claude Haiku 4.5 及更早模型上可用。在其他所有模型上（包括 Claude Code 无法识别的模型 ID），除非主动启用，否则它们不可用：
>
> * `TodoWrite`
> * `TaskCreate`
> * `TaskGet`
> * `TaskUpdate`
> * `TaskList`
>
> 凡这些工具可用的地方，Claude Code 会提供四个 Task 工具；如果你设置 `CLAUDE_CODE_ENABLE_TASKS=0`，则改为提供 `TodoWrite`。
>
> 这套默认设置适用于 Claude Code v2.1.268 及更高版本，TypeScript Agent SDK 自 v0.3.268 起内置该版本。

在默认没有这些工具的模型上，除非让会话启用它们，否则你在消息流中看不到它们的 `tool_use` 块。Agent SDK 通过其内置的 Claude Code 二进制文件应用这些默认设置。如果你把 `pathToClaudeCodeExecutable`（TypeScript）或 `cli_path`（Python）指向你自己的 Claude Code 安装，就会得到该安装在其自身默认设置下提供的工具。要查看正在运行的会话中的确切工具集，请[检查哪些工具可用](https://code.claude.com/docs/en/tools-reference.md#check-which-tools-are-available)。要让会话启用这些工具，执行以下任一操作：

* 在 [`allowedTools`](https://code.claude.com/docs/en/agent-sdk/permissions#allow-and-deny-rules)（TypeScript）或 `allowed_tools`（Python）选项中指定其中一个工具
* 在 `tools` 选项中列出这些工具，该选项会把会话的内置工具限制为它列出的那些。把你想要的工具与你使用的其他内置工具一起列出
* 在 `env` 选项中设置 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`，如本页的示例所示。在 TypeScript 中，`env` 会替换子进程环境，因此展开 `...process.env` 以保留继承的变量。在 Python 中，`env` 会合并到继承环境之上

## 待办生命周期

Claude 让每个待办经历可预测的生命周期：

1. **创建**：Claude 识别出任务时，把该待办添加为 `pending`
2. **激活**：Claude 开始工作时，把该待办设为 `in_progress`
3. **完成**：任务成功结束时，Claude 将其标记为已完成
4. **移除**：Claude 通过在 `TaskUpdate` 调用中设置 `status: "deleted"`，删除不再需要的待办

## Claude 何时创建待办

在[具备任务跟踪工具的会话](#model-availability)中，Claude 会为大多数多步工作创建待办，例如：

* **复杂多步任务**：需要三个或更多不同动作
* **用户提供的任务列表**：提到了多个条目
* **较长的操作**：能从进度跟踪中受益
* **明确请求**：用户要求组织待办时

Claude 可能对非常短或单步的请求跳过待办。

## 示例

在运行这些示例之前，按[快速开始](https://code.claude.com/docs/en/agent-sdk/quickstart.md)安装 Claude Agent SDK。本页的每个示例都共享相同的权限设置和退出行为：

* **权限模式**：示例提示词要求 Claude 在项目上做真实工作，因此每个示例都设置 `permissionMode: "acceptEdits"`（TypeScript）或 `permission_mode="acceptEdits"`（Python），以自动批准这些工作产生的文件编辑。替代选项见[权限模式](https://code.claude.com/docs/en/agent-sdk/permissions.md#permission-modes)。
* **轮次上限**：每个示例一直运行到智能体结束并产出最终结果消息。如果会话先达到轮次上限，该结果消息的 subtype 为 `error_max_turns`。检查 `subtype` 以检测这种结束。
* **错误处理**：这些示例使用单次 `query()` 调用。在产出 `error_max_turns` 结果后，`query()` 会抛出包含 `Reached maximum number of turns` 的错误。每个示例把循环包在 try 块中，以便在这种情况下干净退出。关于结果子类型，见[处理结果](https://code.claude.com/docs/en/agent-sdk/agent-loop.md#handle-the-result)。

> [!NOTE]
>
> 任务系统消息——其中包括 [`SDKTaskNotificationMessage`](https://code.claude.com/docs/en/agent-sdk/typescript#sdktasknotificationmessage)（TypeScript）或 [`TaskNotificationMessage`](https://code.claude.com/docs/en/agent-sdk/python#tasknotificationmessage)（Python）——用于报告后台任务，例如转入后台的命令和子代理。在消息流中，你会以助手消息中的 `tool_use` 块看到待办活动。

### 监控待办变化

以下示例监视助手流中的 `TaskCreate` 和 `TaskUpdate` `tool_use` 块，为每个新任务的 subject 打印一行 `+`，并为每次状态变化打印一行包含任务 ID 和新状态的更新。当你想要任务活动的日志而不是渲染显示时，使用这种形式。`+` 行不包含分配的 ID，因此该日志无法把更新匹配回其创建操作。要保留这种对应关系，请像[实时显示进度](#display-progress-in-real-time)那样捕获 ID。

流式传输的 `tool_use` 输入是模型输出的原始形态。Claude Code 在执行前会修复一些近似但不正确的键名，把 `id` 或 `task_id` 映射为 `taskId`，把 `active_form` 映射为 `activeForm`，但这种修复不会反映在流中。请像本页的两个示例那样防御性地读取 `TaskUpdate` 输入字段，而不是假定规范名称总是存在。

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

try {
  for await (const message of query({
    prompt: "Create a static website with a home page, an about page, and a shared stylesheet, and track progress with todos",
    // Keeps the Task tools on models where Claude Code otherwise doesn't provide them.
    options: { maxTurns: 15, permissionMode: "acceptEdits", env: { ...process.env, CLAUDE_CODE_ENABLE_TODO_TOOLS: "1" } },
  })) {
    if (message.type !== "assistant") continue;
    for (const block of message.message.content) {
      if (block.type !== "tool_use") continue;
      if (block.name === "TaskCreate") {
        const input = block.input as { subject: string };
        console.log(`+ ${input.subject}`);
      } else if (block.name === "TaskUpdate") {
        const input = block.input as {
          taskId?: string;
          id?: string;
          task_id?: string;
          status?: string;
        };
        const taskId = input.taskId ?? input.id ?? input.task_id;
        if (taskId && input.status) console.log(`  ${taskId} -> ${input.status}`);
      }
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result.
  console.log(`Session ended with an error: ${error}`);
}
```

```python Python
import asyncio

from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage, ToolUseBlock

async def main():
    try:
        async for message in query(
            prompt="Create a static website with a home page, an about page, and a shared stylesheet, and track progress with todos",
            # Keeps the Task tools on models where Claude Code otherwise doesn't provide them.
            options=ClaudeAgentOptions(max_turns=15, permission_mode="acceptEdits", env={"CLAUDE_CODE_ENABLE_TODO_TOOLS": "1"}),
        ):
            if not isinstance(message, AssistantMessage):
                continue
            for block in message.content:
                if not isinstance(block, ToolUseBlock):
                    continue
                if block.name == "TaskCreate":
                    print(f"+ {block.input.get('subject', '')}")
                elif block.name == "TaskUpdate" and block.input.get("status"):
                    task_id = (
                        block.input.get("taskId")
                        or block.input.get("id")
                        or block.input.get("task_id")
                    )
                    if task_id:
                        print(f"  {task_id} -> {block.input['status']}")
    except Exception as error:
        # A single-shot query() raises after yielding an error result.
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

### 实时显示进度

以下示例监视助手流中的 `TaskCreate` 和 `TaskUpdate` `tool_use` 块，在一个 `TaskTracker` 类中维护以任务 ID 为键的任务映射，并在每次变化时重新渲染进度摘要。摘要统计已完成和进行中的任务数，并用每个活动项的 `activeForm` 标签替代其 `subject` 显示。当你的应用维护进度显示而不是记录每个事件时，使用这种形式。

分配的任务 ID 不在 `TaskCreate` 输入中。Claude Code 会在携带 `tool_result` 块的用户消息上，通过 `tool_use_result` 字段传递每个工具的结构化输出。对于 `TaskCreate`，该对象在 TypeScript 中记录于 [Tool Output Types](https://code.claude.com/docs/en/agent-sdk/typescript.md#tool-output-types) 下的 `TaskCreateOutput`，在 Python 中该字段是相同形态的普通 dict。追踪器通过 `tool_use_id` 将每个 `tool_result` 块与其 `tool_use` 调用配对，并从配对消息的 `tool_use_result` 中读取 `task.id`。Claude 可以用 `TaskList` 读回列表，用 `TaskGet` 读取单个任务的完整详情。

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

type Task = { subject: string; activeForm?: string; status: string };

class TaskTracker {
  private tasks = new Map<string, Task>();
  private pendingCreates = new Map<string, { subject: string; activeForm?: string }>();

  displayProgress() {
    if (this.tasks.size === 0) {
      console.log("\nProgress: no open tasks\n");
      return;
    }

    const items = [...this.tasks.values()];
    const completed = items.filter((t) => t.status === "completed").length;
    const inProgress = items.filter((t) => t.status === "in_progress").length;

    console.log(`\nProgress: ${completed}/${this.tasks.size} completed`);
    console.log(`Currently working on: ${inProgress} task(s)\n`);

    for (const [id, task] of this.tasks) {
      const icon =
        task.status === "completed" ? "✅" : task.status === "in_progress" ? "🔧" : "❌";
      const text = task.status === "in_progress" && task.activeForm ? task.activeForm : task.subject;
      console.log(`${id}. ${icon} ${text}`);
    }
  }

  handleToolUse(block: { id: string; name: string; input: unknown }) {
    if (block.name === "TaskCreate") {
      const input = block.input as { subject: string; activeForm?: string; active_form?: string };
      this.pendingCreates.set(block.id, {
        subject: input.subject,
        activeForm: input.activeForm ?? input.active_form,
      });
    } else if (block.name === "TaskUpdate") {
      const input = block.input as {
        taskId?: string;
        id?: string;
        task_id?: string;
        status?: string;
        activeForm?: string;
        active_form?: string;
      };
      const taskId = input.taskId ?? input.id ?? input.task_id;
      if (!taskId) return;
      if (input.status === "deleted") {
        this.tasks.delete(taskId);
        this.displayProgress();
        return;
      }
      const task = this.tasks.get(taskId);
      if (!task) return;
      if (input.status) task.status = input.status;
      const active = input.activeForm ?? input.active_form;
      if (active) task.activeForm = active;
      this.displayProgress();
    }
  }

  handleToolResult(block: { tool_use_id: string; is_error?: boolean }, result: unknown) {
    const create = this.pendingCreates.get(block.tool_use_id);
    if (!create) return;
    this.pendingCreates.delete(block.tool_use_id);
    if (block.is_error) return;
    // The result's user message carries the tool's structured output as
    // tool_use_result; for TaskCreate that's TaskCreateOutput,
    // { task: { id, subject } }.
    const out = result as { task?: { id: string } };
    if (!out?.task?.id) return;
    this.tasks.set(out.task.id, { ...create, status: "pending" });
    this.displayProgress();
  }

  async trackQuery(prompt: string) {
    try {
      for await (const message of query({
        prompt,
        options: { maxTurns: 20, permissionMode: "acceptEdits", env: { ...process.env, CLAUDE_CODE_ENABLE_TODO_TOOLS: "1" } },
      })) {
        if (message.type === "assistant") {
          for (const block of message.message.content) {
            if (block.type === "tool_use") this.handleToolUse(block);
          }
        }
        if (message.type === "user" && Array.isArray(message.message.content)) {
          for (const block of message.message.content) {
            if (block.type === "tool_result") this.handleToolResult(block, message.tool_use_result);
          }
        }
      }
    } catch (error) {
      // A single-shot query() throws after yielding an error result,
      // such as when the maxTurns limit is hit.
      console.log(`Session ended with an error: ${error}`);
    }
  }
}

// Usage
const tracker = new TaskTracker();
await tracker.trackQuery("Build a complete authentication system with todos");
```

```python Python
import asyncio

from claude_agent_sdk import (
    query,
    ClaudeAgentOptions,
    AssistantMessage,
    UserMessage,
    ToolUseBlock,
    ToolResultBlock,
)


class TaskTracker:
    def __init__(self):
        self.tasks: dict[str, dict] = {}
        self.pending_creates: dict[str, dict] = {}

    def display_progress(self):
        if not self.tasks:
            print("\nProgress: no open tasks\n")
            return

        completed = len([t for t in self.tasks.values() if t["status"] == "completed"])
        in_progress = len([t for t in self.tasks.values() if t["status"] == "in_progress"])

        print(f"\nProgress: {completed}/{len(self.tasks)} completed")
        print(f"Currently working on: {in_progress} task(s)\n")

        for task_id, task in self.tasks.items():
            icon = (
                "✅"
                if task["status"] == "completed"
                else "🔧"
                if task["status"] == "in_progress"
                else "❌"
            )
            text = (
                task["activeForm"]
                if task["status"] == "in_progress" and task.get("activeForm")
                else task["subject"]
            )
            print(f"{task_id}. {icon} {text}")

    def handle_tool_use(self, block: ToolUseBlock):
        if block.name == "TaskCreate":
            self.pending_creates[block.id] = {
                "subject": block.input.get("subject", ""),
                "activeForm": block.input.get("activeForm") or block.input.get("active_form"),
            }
        elif block.name == "TaskUpdate":
            task_id = (
                block.input.get("taskId")
                or block.input.get("id")
                or block.input.get("task_id")
            )
            if not task_id:
                return
            if block.input.get("status") == "deleted":
                self.tasks.pop(task_id, None)
                self.display_progress()
                return
            task = self.tasks.get(task_id)
            if not task:
                return
            if block.input.get("status"):
                task["status"] = block.input["status"]
            active = block.input.get("activeForm") or block.input.get("active_form")
            if active:
                task["activeForm"] = active
            self.display_progress()

    def handle_tool_result(self, block: ToolResultBlock, tool_use_result):
        create = self.pending_creates.pop(block.tool_use_id, None)
        if create is None or block.is_error:
            return
        # The result's user message carries the tool's structured output as
        # tool_use_result; for TaskCreate that's {"task": {"id": ..., "subject": ...}}.
        task = (tool_use_result or {}).get("task") or {}
        if not task.get("id"):
            return
        self.tasks[task["id"]] = {**create, "status": "pending"}
        self.display_progress()

    async def track_query(self, prompt: str):
        try:
            async for message in query(
                prompt=prompt,
                options=ClaudeAgentOptions(
                    max_turns=20,
                    permission_mode="acceptEdits",
                    env={"CLAUDE_CODE_ENABLE_TODO_TOOLS": "1"},
                ),
            ):
                if isinstance(message, AssistantMessage):
                    for block in message.content:
                        if isinstance(block, ToolUseBlock):
                            self.handle_tool_use(block)
                if isinstance(message, UserMessage) and isinstance(message.content, list):
                    for block in message.content:
                        if isinstance(block, ToolResultBlock):
                            self.handle_tool_result(block, message.tool_use_result)
        except Exception as error:
            # A single-shot query() raises after yielding an error result,
            # such as when the max_turns limit is hit.
            print(f"Session ended with an error: {error}")


# Usage
async def main():
    tracker = TaskTracker()
    await tracker.track_query("Build a complete authentication system with todos")


asyncio.run(main())
```

## 相关文档

* [Agent SDK 参考 - TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md)：TypeScript SDK 的选项、类型和工具模式（schema），包括 Task 工具输入和输出类型
* [Agent SDK 参考 - Python](https://code.claude.com/docs/en/agent-sdk/python.md)：Python SDK 的选项、类型和工具文档
* [向运行中的智能体发送消息](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md)：用流式输入替代这些示例使用的单次调用
* [为 Claude 提供自定义工具](https://code.claude.com/docs/en/agent-sdk/custom-tools.md)：用 SDK 的进程内 MCP 服务器定义你自己的工具
