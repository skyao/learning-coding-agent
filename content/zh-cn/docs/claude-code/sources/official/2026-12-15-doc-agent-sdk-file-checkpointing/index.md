---
title: "文档：用检查点回退文件更改"
linkTitle: "文件检查点与回退"
date: 2026-12-15
originalTitle: "Rewind file changes with checkpointing"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/file-checkpointing"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档介绍 Agent SDK 的文件检查点功能：跟踪会话中通过 `Write`、`Edit` 和 `NotebookEdit` 工具所做的修改，并在修改前备份文件，使文件可回退到之前任意状态。每个启动一轮的 prompt 是一个检查点，其用户消息 UUID 作为恢复点；回退只恢复磁盘文件，不回退对话历史。回退时会删除 Claude 创建的文件并恢复被修改文件，跳过符号链接、硬链接等非普通文件等路径并计入 `skippedLinks`，该跳过行为需要 Claude Code v2.1.216 或更高版本。使用时需启用 `enable_file_checkpointing`/`enableFileCheckpointing` 并配置 `replay-user-messages` 以在流中获取 UUID，再通过 `rewindFiles()`/`rewind_files()`（可恢复会话后调用）或 CLI 的 `--rewind-files` 执行回退。限制包括 Bash 命令所做的更改、子代理编辑（前台 `context: fork` 技能除外）不会被跟踪，且检查点绑定原会话，只处理本地文件内容。

**保留理由**：提供文件检查点的启用选项、检查点 UUID 捕获与回退 API/CLI 用法，并列出不跟踪的改动类型和排错项。

---

用检查点回退文件更改

> 跟踪智能体会话期间的文件更改，并将文件恢复到之前的任意状态

文件检查点（file checkpointing）跟踪智能体会话期间通过 [Write](https://code.claude.com/docs/en/tools-reference.md#write-tool-behavior)、[Edit](https://code.claude.com/docs/en/tools-reference.md#edit-tool-behavior) 和 [NotebookEdit](https://code.claude.com/docs/en/tools-reference.md#notebookedit-tool-behavior) 工具所做的文件修改，使你可以把文件回退到之前的任意状态。要观看回退如何恢复文件，请跳到[交互式示例](#try-it-out)。

> [!WARNING]
>
> `rewindFiles()` 不会撤销 `sed -i` 或其他 Bash 命令对文件所做的操作，除非主对话中已有 Write 或 Edit 之类的工具修改过该文件。[子智能体（Subagent）](https://code.claude.com/docs/en/agent-sdk/subagents.md)的编辑不会被跟踪，而在前台运行的[带 `context: fork` 的技能](https://code.claude.com/docs/en/skills#run-skills-in-a-subagent)所做的编辑会被跟踪。

## 检查点工作原理

启用文件检查点后，SDK 会在通过 Write、Edit 或 NotebookEdit 工具修改文件之前创建备份。每个启动一轮的提示词都是一个检查点，其用户消息的 UUID 即恢复点。

> [!NOTE]
>
> 文件回退会把磁盘上的文件恢复到之前的状态，但不会回退对话本身。调用 `rewindFiles()`（TypeScript）或 `rewind_files()`（Python）后，对话历史和上下文保持不变。

回退到某个检查点时，Claude Code 会删除它创建的文件，并将它修改过的文件恢复为该时刻的内容。Claude Code 会跳过被跟踪路径中属于符号链接、硬链接或其他非普通文件的路径，也会跳过父目录已不再指向检查点时刻位置、或其备份无法安全读取的被跟踪文件。[`RewindFilesResult`](https://code.claude.com/docs/en/agent-sdk/typescript#rewindfilesresult) 会在其 `skippedLinks` 字段中统计每个被跳过的路径。跳过行为需要 Claude Code v2.1.216 或更高版本；在 v2.1.216 之前，回退会通过被跟踪路径上的链接进行写入和删除。

## 实现检查点

要使用文件检查点，请在选项中启用它，从响应流中捕获检查点 UUID，然后在需要恢复时调用 `rewindFiles()`（TypeScript）或 `rewind_files()`（Python）。

本节示例使用提示词 "Refactor the authentication module"。请在包含认证模块的项目中运行它们，或者在提示词中改成你项目中存在的文件，以便观察文件变化并看到回退将其恢复。

这个示例启用检查点，从响应流捕获检查点 UUID 和会话 ID，随后在稍后恢复会话以回退文件。示例中带编号的注释与后面的步骤相对应。

```python Python
import asyncio
from claude_agent_sdk import (
    ClaudeSDKClient,
    ClaudeAgentOptions,
    UserMessage,
    ResultMessage,
)


async def main():
    # Step 1: Enable checkpointing
    options = ClaudeAgentOptions(
        enable_file_checkpointing=True,
        permission_mode="acceptEdits",  # Auto-accept file edits without prompting
        extra_args={
            "replay-user-messages": None
        },  # Required to receive checkpoint UUIDs in the response stream
    )

    checkpoint_id = None
    session_id = None

    # Run the query and capture checkpoint UUID and session ID
    async with ClaudeSDKClient(options) as client:
        await client.query("Refactor the authentication module")

        # Step 2: Capture checkpoint UUID from the first user message
        async for message in client.receive_response():
            if isinstance(message, UserMessage) and message.uuid and not checkpoint_id:
                checkpoint_id = message.uuid
            if isinstance(message, ResultMessage) and not session_id:
                session_id = message.session_id

    # Step 3: Later, rewind by resuming the session with an empty prompt
    if checkpoint_id and session_id:
        async with ClaudeSDKClient(
            ClaudeAgentOptions(enable_file_checkpointing=True, resume=session_id)
        ) as client:
            await client.query("")  # Empty prompt to open the connection
            async for message in client.receive_response():
                await client.rewind_files(checkpoint_id)
                break
        print(f"Rewound to checkpoint: {checkpoint_id}")


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

async function main() {
  // Step 1: Enable checkpointing
  const opts = {
    enableFileCheckpointing: true,
    permissionMode: "acceptEdits" as const, // Auto-accept file edits without prompting
    extraArgs: { "replay-user-messages": null } // Required to receive checkpoint UUIDs in the response stream
  };

  const response = query({
    prompt: "Refactor the authentication module",
    options: opts
  });

  let checkpointId: string | undefined;
  let sessionId: string | undefined;

  // Step 2: Capture checkpoint UUID from the first user message
  try {
    for await (const message of response) {
      if (message.type === "user" && message.uuid && !checkpointId) {
        checkpointId = message.uuid;
      }
      if ("session_id" in message && !sessionId) {
        sessionId = message.session_id;
      }
    }
  } catch (error) {
    // A single-shot query() throws after yielding an error result. If the
    // failure was an error result, sessionId and checkpointId were already
    // captured by the loop above; connection or process failures yield no
    // result message.
    console.error(`Session ended with an error: ${error}`);
  }

  // Step 3: Later, rewind by resuming the session with an empty prompt
  if (checkpointId && sessionId) {
    const rewindQuery = query({
      prompt: "", // Empty prompt to open the connection
      options: { ...opts, resume: sessionId }
    });

    for await (const msg of rewindQuery) {
      await rewindQuery.rewindFiles(checkpointId);
      break;
    }
    console.log(`Rewound to checkpoint: ${checkpointId}`);
  }
}

main();
```

**1. 启用检查点**

配置 SDK 选项以启用检查点并接收检查点 UUID：

| 选项 | Python | TypeScript | 说明 |
| - | - | - | - |
| 启用检查点 | `enable_file_checkpointing=True` | `enableFileCheckpointing: true` | 跟踪文件更改以便回退 |
| 接收检查点 UUID | `extra_args={"replay-user-messages": None}` | `extraArgs: { 'replay-user-messages': null }` | 在流中获取用户消息 UUID 所必需 |

[实现检查点](#implement-checkpointing)下的主示例还将权限模式设置为 `acceptEdits`，这样无需提示即可批准智能体的文件编辑。更多信息请参阅[权限模式](https://code.claude.com/docs/en/agent-sdk/permissions.md#permission-modes)。

**2. 捕获检查点 UUID 和会话 ID**

设置 `replay-user-messages` 选项后，每个启动一轮的提示词对应的用户消息都有一个 UUID，作为检查点。携带工具结果的用户消息也有 UUID，但它不是检查点。

在大多数用例中，捕获第一条用户消息的 UUID（`message.uuid`）；回退到它即可将受跟踪的文件恢复到初始状态。要存储多个检查点并回退到中间状态，请参阅[多个恢复点](#multiple-restore-points)。

捕获会话 ID（`message.session_id`）是可选的；仅当你想在流结束后稍后再回退时才需要它。如果你在仍在处理消息时立即调用 `rewindFiles()`（如[在风险操作前创建检查点](#checkpoint-before-risky-operations)中的示例所示），可以跳过捕获会话 ID。

**3. 回退文件**

要在流结束后回退，请用空提示词恢复会话，并用你的检查点 UUID 调用 `rewind_files()`（Python）或 `rewindFiles()`（TypeScript）。还应在恢复会话的选项上启用检查点，并从响应循环内部调用回退。你也可以在流进行期间回退。该模式请参阅[在风险操作前创建检查点](#checkpoint-before-risky-operations)。

如果捕获了会话 ID 和检查点 ID，你也可以从 CLI 回退。该命令需要 `claude` 可执行文件，它来自[安装 Claude Code](https://code.claude.com/docs/en/setup.md)。SDK 会为你启用检查点，但直接运行 `claude -p` 时，必须设置 `CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING` 环境变量：

```bash
CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING=true claude -p --resume <session-id> --rewind-files <checkpoint-uuid>
```

`--rewind-files` 标志不会出现在 `claude --help` 输出中，但 CLI 会如所示接受它。回退成功时，命令会打印 `Files rewound to state at message <checkpoint-uuid>`，然后在不发送提示词的情况下退出。

## 常见模式

这些模式展示了根据你的用例捕获和使用检查点 UUID 的不同方式。

### 在风险操作前创建检查点

此模式只保留最近的检查点 UUID，并在每个启动一轮的提示词处更新它。如果处理过程中出错，你可以立即回退到上一个安全状态并跳出循环。

运行此示例前，请将 `your_revert_condition`（Python）或 `yourRevertCondition`（TypeScript）替换为你自己的检查，例如错误检测或验证失败；示例中并未定义这个占位符。

```python Python
import asyncio
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions, UserMessage


async def main():
    options = ClaudeAgentOptions(
        enable_file_checkpointing=True,
        permission_mode="acceptEdits",
        extra_args={"replay-user-messages": None},
    )

    safe_checkpoint = None

    async with ClaudeSDKClient(options) as client:
        await client.query("Refactor the authentication module")

        async for message in client.receive_response():
            # Update checkpoint at each prompt you send; a tool result isn't one
            # This overwrites the previous checkpoint. Only keep the latest
            if (
                isinstance(message, UserMessage)
                and message.uuid
                and message.tool_use_result is None
                and message.parent_tool_use_id is None
            ):
                safe_checkpoint = message.uuid

            # Decide when to revert based on your own logic
            # For example: error detection, validation failure, or user input
            if your_revert_condition and safe_checkpoint:
                await client.rewind_files(safe_checkpoint)
                # Exit the loop after rewinding, files are restored
                break


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

async function main() {
  const response = query({
    prompt: "Refactor the authentication module",
    options: {
      enableFileCheckpointing: true,
      permissionMode: "acceptEdits" as const,
      extraArgs: { "replay-user-messages": null }
    }
  });

  let safeCheckpoint: string | undefined;

  for await (const message of response) {
    // Update checkpoint at each prompt you send; a tool result isn't one
    // This overwrites the previous checkpoint. Only keep the latest
    if (message.type === "user" && "isReplay" in message && message.isReplay && message.uuid) {
      safeCheckpoint = message.uuid;
    }

    // Decide when to revert based on your own logic
    // For example: error detection, validation failure, or user input
    if (yourRevertCondition && safeCheckpoint) {
      await response.rewindFiles(safeCheckpoint);
      // Exit the loop after rewinding, files are restored
      break;
    }
  }
}

main();
```

### 多个恢复点

如果 Claude 在多个提示词之间做了更改，你可能希望回退到某个特定点，而不是一直回退到最初。例如，如果第一个提示词重构了一个文件，第二个提示词添加了测试，回退到第二个提示词的检查点即可保留重构并撤销测试。

此模式将每个检查点 UUID 连同元数据存储在一个数组中。会话完成后，你可以回退到任意之前的检查点：

```python Python
import asyncio
from dataclasses import dataclass
from datetime import datetime
from claude_agent_sdk import (
    ClaudeSDKClient,
    ClaudeAgentOptions,
    UserMessage,
    ResultMessage,
)


# Store checkpoint metadata for better tracking
@dataclass
class Checkpoint:
    id: str
    description: str
    timestamp: datetime


async def main():
    options = ClaudeAgentOptions(
        enable_file_checkpointing=True,
        permission_mode="acceptEdits",
        extra_args={"replay-user-messages": None},
    )

    checkpoints = []
    session_id = None

    async with ClaudeSDKClient(options) as client:
        await client.query("Refactor the authentication module")

        async for message in client.receive_response():
            if (
                isinstance(message, UserMessage)
                and message.uuid
                and message.tool_use_result is None
                and message.parent_tool_use_id is None
            ):
                checkpoints.append(
                    Checkpoint(
                        id=message.uuid,
                        description=f"After turn {len(checkpoints) + 1}",
                        timestamp=datetime.now(),
                    )
                )
            if isinstance(message, ResultMessage) and not session_id:
                session_id = message.session_id

    # Later: rewind to any checkpoint by resuming the session
    if checkpoints and session_id:
        target = checkpoints[0]  # Pick any checkpoint
        async with ClaudeSDKClient(
            ClaudeAgentOptions(enable_file_checkpointing=True, resume=session_id)
        ) as client:
            await client.query("")  # Empty prompt to open the connection
            async for message in client.receive_response():
                await client.rewind_files(target.id)
                break
        print(f"Rewound to: {target.description}")


asyncio.run(main())
```

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Store checkpoint metadata for better tracking
interface Checkpoint {
  id: string;
  description: string;
  timestamp: Date;
}

async function main() {
  const opts = {
    enableFileCheckpointing: true,
    permissionMode: "acceptEdits" as const,
    extraArgs: { "replay-user-messages": null }
  };

  const response = query({
    prompt: "Refactor the authentication module",
    options: opts
  });

  const checkpoints: Checkpoint[] = [];
  let sessionId: string | undefined;

  try {
    for await (const message of response) {
      if (message.type === "user" && "isReplay" in message && message.isReplay && message.uuid) {
        checkpoints.push({
          id: message.uuid,
          description: `After turn ${checkpoints.length + 1}`,
          timestamp: new Date()
        });
      }
      if ("session_id" in message && !sessionId) {
        sessionId = message.session_id;
      }
    }
  } catch (error) {
    // A single-shot query() throws after yielding an error result. If the
    // failure was an error result, sessionId and the checkpoints array were
    // already populated by the loop above; connection or process failures
    // yield no result message.
    console.error(`Session ended with an error: ${error}`);
  }

  // Later: rewind to any checkpoint by resuming the session
  if (checkpoints.length > 0 && sessionId) {
    const target = checkpoints[0]; // Pick any checkpoint
    const rewindQuery = query({
      prompt: "", // Empty prompt to open the connection
      options: { ...opts, resume: sessionId }
    });

    for await (const msg of rewindQuery) {
      await rewindQuery.rewindFiles(target.id);
      break;
    }
    console.log(`Rewound to: ${target.description}`);
  }
}

main();
```

## 试用一下

这个完整示例会创建一个小型工具文件，让智能体添加文档注释，向你展示更改，然后询问你是否要回退。

开始之前，请确保已[安装 Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/quickstart.md)。

**1. 创建测试文件**

新建名为 `utils.py`（Python）或 `utils.ts`（TypeScript）的文件，并粘贴以下代码：

```python utils.py
def add(a, b):
    return a + b


def subtract(a, b):
    return a - b


def multiply(a, b):
    return a * b


def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```

```typescript utils.ts
export function add(a: number, b: number): number {
  return a + b;
}

export function subtract(a: number, b: number): number {
  return a - b;
}

export function multiply(a: number, b: number): number {
  return a * b;
}

export function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }
  return a / b;
}
```

**2. 运行交互式示例**

在同一目录下新建名为 `try_checkpointing.py`（Python）或 `try_checkpointing.ts`（TypeScript）的文件，并粘贴以下代码。

此脚本会让 Claude 为你的工具文件添加文档注释，然后让你选择是否回退并恢复原始内容。

```python try_checkpointing.py
import asyncio
from claude_agent_sdk import (
    ClaudeSDKClient,
    ClaudeAgentOptions,
    UserMessage,
    ResultMessage,
)


async def main():
    # Configure the SDK with checkpointing enabled
    # - enable_file_checkpointing: Track file changes for rewinding
    # - permission_mode: Auto-accept file edits without prompting
    # - extra_args: Required to receive user message UUIDs in the stream
    options = ClaudeAgentOptions(
        enable_file_checkpointing=True,
        permission_mode="acceptEdits",
        extra_args={"replay-user-messages": None},
    )

    checkpoint_id = None  # Store the user message UUID for rewinding
    session_id = None  # Store the session ID for resuming

    print("Running agent to add doc comments to utils.py...\n")

    # Run the agent and capture checkpoint data from the response stream
    async with ClaudeSDKClient(options) as client:
        await client.query("Add doc comments to utils.py")

        async for message in client.receive_response():
            # Capture the first user message UUID - this is our restore point
            if isinstance(message, UserMessage) and message.uuid and not checkpoint_id:
                checkpoint_id = message.uuid
            # Capture the session ID so we can resume later
            if isinstance(message, ResultMessage):
                session_id = message.session_id

    print("Done! Open utils.py to see the added doc comments.\n")

    # Ask the user if they want to rewind the changes
    if checkpoint_id and session_id:
        response = input("Rewind to remove the doc comments? (y/n): ")

        if response.lower() == "y":
            # Resume the session with an empty prompt, then rewind
            async with ClaudeSDKClient(
                ClaudeAgentOptions(enable_file_checkpointing=True, resume=session_id)
            ) as client:
                await client.query("")  # Empty prompt opens the connection
                async for message in client.receive_response():
                    await client.rewind_files(checkpoint_id)  # Restore files
                    break

            print(
                "\n✓ File restored! Open utils.py to verify the doc comments are gone."
            )
        else:
            print("\nKept the modified file.")


asyncio.run(main())
```

```typescript try_checkpointing.ts
import { query } from "@anthropic-ai/claude-agent-sdk";
import * as readline from "readline";

async function main() {
  // Configure the SDK with checkpointing enabled
  // - enableFileCheckpointing: Track file changes for rewinding
  // - permissionMode: Auto-accept file edits without prompting
  // - extraArgs: Required to receive user message UUIDs in the stream
  const opts = {
    enableFileCheckpointing: true,
    permissionMode: "acceptEdits" as const,
    extraArgs: { "replay-user-messages": null }
  };

  let sessionId: string | undefined; // Store the session ID for resuming
  let checkpointId: string | undefined; // Store the user message UUID for rewinding

  console.log("Running agent to add doc comments to utils.ts...\n");

  // Run the agent and capture checkpoint data from the response stream
  const response = query({
    prompt: "Add doc comments to utils.ts",
    options: opts
  });

  try {
    for await (const message of response) {
      // Capture the first user message UUID - this is our restore point
      if (message.type === "user" && message.uuid && !checkpointId) {
        checkpointId = message.uuid;
      }
      // Capture the session ID so we can resume later
      if ("session_id" in message) {
        sessionId = message.session_id;
      }
    }
  } catch (error) {
    // A single-shot query() throws after yielding an error result. If the
    // failure was an error result, checkpointId and sessionId were already
    // captured by the loop above; connection or process failures yield no
    // result message.
    console.error(`Session ended with an error: ${error}`);
  }

  console.log("Done! Open utils.ts to see the added doc comments.\n");

  // Ask the user if they want to rewind the changes
  if (checkpointId && sessionId) {
    const rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout
    });

    const answer = await new Promise<string>((resolve) => {
      rl.question("Rewind to remove the doc comments? (y/n): ", resolve);
    });
    rl.close();

    if (answer.toLowerCase() === "y") {
      // Resume the session with an empty prompt, then rewind
      const rewindQuery = query({
        prompt: "", // Empty prompt opens the connection
        options: { ...opts, resume: sessionId }
      });

      for await (const msg of rewindQuery) {
        await rewindQuery.rewindFiles(checkpointId); // Restore files
        break;
      }

      console.log("\n✓ File restored! Open utils.ts to verify the doc comments are gone.");
    } else {
      console.log("\nKept the modified file.");
    }
  }
}

main();
```

**3. 运行示例**

在与工具文件相同的目录下运行脚本。

> [!TIP]
>
> 在运行脚本之前，请在 IDE 或编辑器中打开你的工具文件（`utils.py` 或 `utils.ts`）。你会看到文件在智能体添加文档注释时实时更新，然后在你选择回退时恢复为原始内容。

> [tab] Python
>
> ```bash
> python try_checkpointing.py
> ```

> [tab] TypeScript
>
> ```bash
> npx tsx try_checkpointing.ts
> ```

你会看到智能体添加文档注释，然后询问你是否要回退。如果选择是，文件会恢复为原始状态。

## 限制

文件检查点有以下限制：

| 限制 | 说明 |
| - | - |
| Bash 命令的更改 | 回退不会撤销 Bash 命令所做的更改，但主对话已使用 Write 或 Edit 等工具编辑过的文件除外 |
| 子智能体的编辑 | [子智能体](https://code.claude.com/docs/en/agent-sdk/subagents.md)所做的编辑不会被跟踪，但在前台运行的带 `context: fork` 的技能除外。回退只会恢复主对话已编辑过的文件中的这些更改；其余请用 git 恢复 |
| 同一会话 | 检查点与创建它的会话绑定 |
| 仅文件内容 | 创建、移动或删除目录不会因回退而被撤销 |
| 本地文件 | 远程或网络文件不会被跟踪 |

## 排错

### 无法识别检查点选项

如果 `enableFileCheckpointing` 或 `rewindFiles()` 不可用，你可能使用的是较旧的 SDK 版本。

**解决方法**：更新到最新 SDK 版本：

* **Python**：`pip install --upgrade claude-agent-sdk`
* **TypeScript**：`npm install @anthropic-ai/claude-agent-sdk@latest`

### 用户消息没有 UUID

如果 `message.uuid` 为 `undefined` 或缺失，说明你没有收到检查点 UUID。

**原因**：未设置 `replay-user-messages` 选项。

**解决方法**：在选项中添加 `extra_args={"replay-user-messages": None}`（Python）或 `extraArgs: { 'replay-user-messages': null }`（TypeScript）。

### “未找到此消息的文件检查点”错误

当指定用户消息 UUID 的检查点数据不存在时，会出现此错误。

**常见原因**：

* 原会话未启用文件检查点（`enable_file_checkpointing` 或 `enableFileCheckpointing` 未设为 `true`）
* 在尝试恢复并回退之前，会话未正确完成
* UUID 来自携带工具结果的用户消息，而那不是检查点

**解决方法**：确保原会话设置了 `enable_file_checkpointing=True`（Python）或 `enableFileCheckpointing: true`（TypeScript），然后采用示例中的模式：捕获第一条用户消息 UUID，完整完成会话，再用空提示词恢复并调用一次 `rewindFiles()`。

### “未启用文件回退”错误

当你尝试在未启用检查点的情况下进行非交互式回退时，会出现此错误：例如运行裸 `claude -p` 并带 `--rewind-files`，或运行一个未在选项中启用检查点的 SDK 会话（包括恢复的会话）。只有执行回退的会话启用了 `enable_file_checkpointing`（Python）或 `enableFileCheckpointing`（TypeScript）时，SDK 才会在内部设置 `CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING` 环境变量；裸 CLI 从不设置它。

**解决方法**：对于裸 CLI，请在运行命令时设置环境变量：

```bash
CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING=true claude -p --resume <session-id> --rewind-files <checkpoint-uuid>
```

对于 SDK，请在恢复的会话上设置 `enable_file_checkpointing=True`（Python）或 `enableFileCheckpointing: true`（TypeScript），如本页示例所示。

### “ProcessTransport 尚未准备好写入”错误

当你结束遍历响应后才调用 `rewindFiles()` 或 `rewind_files()` 时，会出现此错误。循环完成时，与 CLI 进程的连接会关闭。

**解决方法**：用空提示词恢复会话，然后在新查询上调用回退。[实现检查点](#implement-checkpointing)下的主示例在标有 Step 3 的注释处展示了两种语言中的恢复并回退调用。

## 后续步骤

* **[会话（Sessions）](https://code.claude.com/docs/en/agent-sdk/sessions.md)**：了解如何恢复会话，这是在流结束后回退所必需的。涵盖会话 ID、恢复对话以及会话分叉。
* **[权限（Permissions）](https://code.claude.com/docs/en/agent-sdk/permissions.md)**：配置 Claude 可以使用哪些工具以及文件修改如何获得批准。如果你想更好地控制编辑何时发生，这会很有用。
* **[TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md)**：完整的 API 参考，包括 `query()` 的所有选项和 `rewindFiles()` 方法。
* **[Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md)**：完整的 API 参考，包括 `ClaudeAgentOptions` 的所有选项和 `rewind_files()` 方法。
