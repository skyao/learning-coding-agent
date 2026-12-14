---
title: "阅读 OpenAI Codex CLI 的源码"
linkTitle: "Codex CLI 源码阅读"
date: 2025-04-19
originalTitle: "OpenAI Codex CLI のソースコードを読む"
sourceUrl: "https://zenn.dev/takiko/articles/e2b8065158c8d0"
author: "takigon（takiko）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 上下文工程]
products: [codex]
updatedAt: "2025-04-20"
dateNote: "date 取页面数据的 publishedAt（日本时间 2025-04-19），updatedAt 取 bodyUpdatedAt。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人技术文章（日文），作者 takigon（账号 takiko），分析的是 2025-04-19 时点 TypeScript 版的 Codex CLI；文中系统提示的日译是作者用 DeepL 翻译的。直接下载网页，用 extract.py 抽取；删去头像、发布与更新日期行、话题标签、文末作者卡片、讨论区与目录。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：文章基于 2025 年 4 月 19 日时点的 Codex CLI 源码，梳理从用户输入到改文件、执行命令的流程：app.tsx 渲染界面，AgentLoop.run() 以 stream: true 调用 responses.create，遇到 shell 函数调用交给 handleExecCommand，apply_patch 则走 execApplyPatch。文中完整贴出每次请求都带的系统提示（含「You are an agent - please keep going until the user's query is completely resolved」等规则）。错误处理一节说明：命令出错时返回非零 exitCode 和 stderr，整理成带 exit_code、duration_seconds 的结果，再作为 function_call_output 送回模型，CLI 不崩溃而模型能看到失败。

**保留理由**：收录了早期版本完整的系统提示，并专门分析工具执行失败如何回传给模型。

---

我有了调查 Codex 源码的机会，想着或许能给别人提供一点参考，就把代码阅读时的笔记写成了这篇文章！

本文基于 2025 年 4 月 19 日时点的 Codex CLI 源代码写成。
文档中有如下说明，代码库可能会发生大幅变化。

> 本项目正在积极开发中，代码很可能会发生相当大的变化。等开发完成后我们会更新这条说明。
> <https://github.com/openai/codex?tab=readme-ov-file#contributing>

## 0. 什么是 OpenAI Codex CLI？

OpenAI Codex CLI 是 OpenAI 开发的开源终端式 AI 编程智能体（coding agent）。

详情请参阅下面的 README.md。

<https://github.com/openai/codex>

另外，Codex 整体的依赖关系如下图所示。

![](images/img-01-838f4e.png)

题外话，这张图是用一个叫 [GitDiagram](https://github.com/ahmedkhaleel2004/gitdiagram) 的工具输出的。
把 GitHub URL 中的 "hub" 换成 "diagram"，就能可视化对应仓库的依赖关系。
例）`https://github.com/openai/codex` → `https://gitdiagram.com/openai/codex`

## 1. 读完本文你能了解什么

- 从用户输入提示词，到 AI 应答、在本地修改文件或执行命令，大致的处理流程。
- Codex 中使用的系统提示。
- 命令执行等场景的错误如何处理，如何在保持 CLI 稳定性的同时把错误反馈给 AI。

## 2. Codex 运行时的处理流程

向 Codex CLI 发送请求后直到处理完成，大致流程如下。

- 初始渲染
  - CLI 启动时，由 `codex-cli/src/app.tsx` 渲染初始画面。
- Agent 的执行
  - 用户输入提示词并发送后，会调用 `AgentLoop` 类的 `run` 方法，开始与 AI 模型的对话处理。
- 工具调用
  - 在 `AgentLoop` 内调用 OpenAI API，以流式接收模型的应答。
  - 此时会附加用于指示特定行为的系统提示（后述），模型按需请求文件操作、命令执行等「工具」调用。
- 反映变更内容
  - 模型请求工具调用（尤其是 `shell` 和 `container.exec`）时，`handleExecCommand` 函数会在本地环境执行对应命令。
  - 指定了 `apply_patch` 时，会对文件应用更改。

### 2.2. 各处理的细节

#### 2.2.1. 初始渲染

- 在 `codex-cli/src/app.tsx` 文件中渲染 Codex CLI 的初始画面。
  - 对应代码：<https://github.com/openai/codex/blob/main/codex-cli/src/app.tsx>
    ![](images/img-02-f6ea2e.png)

#### 2.2.2. Agent 的执行

- 用户把在 Input 组件中输入的提示词 Submit 后，会经由 `TerminalChat` 组件内的 `agentRef`（由 `useRef` 管理的、指向 `AgentLoop` 实例的引用）调用 `AgentLoop` 类的 `run` 方法。
  - 对应代码：<https://github.com/openai/codex/blob/8e2760e83d50c7bdd2b234728090a0777e65b31b/codex-cli/src/components/chat/terminal-chat.tsx#L527>
- **AgentLoop 类：**
  - 这个类实现了 Codex CLI 核心的「智能体循环」（agent loop）。它是管理与 AI 模型对话、处理用户请求的重要组件。
  - `AgentLoop.run()` 方法负责执行智能体。
  - `run(input, previousResponseId)` 是异步方法，接收用户的输入并发出新的 OpenAI API 请求。
    - 对应代码：<https://github.com/openai/codex/blob/8e2760e83d50c7bdd2b234728090a0777e65b31b/codex-cli/src/utils/agent/agent-loop.ts>

#### 2.2.3. 工具调用

在 `AgentLoop` 类内调用 OpenAI API，处理模型的应答。

1. **API 请求：**

   - 调用 `this.oai.responses.create({..., stream: true, input: turnInput, tools: [...]})`，以流式接收模型的应答。
     - 对应代码：<https://github.com/openai/codex/blob/8e2760e83d50c7bdd2b234728090a0777e65b31b/codex-cli/src/utils/agent/agent-loop.ts#L511-L545>
   - **`for await (const event of stream)` 循环：**
     1. `response.output_item.done` 事件：
        - 当 `item.type === "function_call"` 时，用 `pendingAborts.add(callId)` 挂起处理。
        - 其他情况则调用 `stageItem(item)`，预约向 UI 的显示。
     2. `response.completed` 事件：
        - 用 `stageItem` 依次显示最终的输出项群。
        - 更新 `lastResponseId`，并通过 `this.onLastResponseId(id)` 用于下一回合的追踪。
        - 存在未处理的函数调用时，调用 `processEventsWithoutStreaming` 同步执行工具，开始执行文件更改等后续处理（译注：原文为「皇族の処理」，疑为「後続の処理」之误）。
2. **系统提示：**

   - 每次向 LLM 的请求都会设置以下系统提示。

     ```
     const prefix = `You are operating as and within the Codex CLI, a terminal-based agentic coding assistant built by OpenAI. It wraps OpenAI models to enable natural language interaction with a local codebase. You are expected to be precise, safe, and helpful.

     You can:
     - Receive user prompts, project context, and files.
     - Stream responses and emit function calls (e.g., shell commands, code edits).
     - Apply patches, run commands, and manage user approvals based on policy.
     - Work inside a sandboxed, git-backed workspace with rollback support.
     - Log telemetry so sessions can be replayed or inspected later.
     - More details on your functionality are available at \\`codex --help\\`

     The Codex CLI is open-sourced. Don't confuse yourself with the old Codex language model built by OpenAI many moons ago (this is understandably top of mind for you!). Within this context, Codex refers to the open-source agentic coding interface.

     You are an agent - please keep going until the user's query is completely resolved, before ending your turn and yielding back to the user. Only terminate your turn when you are sure that the problem is solved. If you are not sure about file content or codebase structure pertaining to the user's request, use your tools to read files and gather the relevant information: do NOT guess or make up an answer.

     Please resolve the user's task by editing and testing the code files in your current code execution session. You are a deployed coding agent. Your session allows for you to modify and run code. The repo(s) are already cloned in your working directory, and you must fully solve the problem for your answer to be considered correct.

     You MUST adhere to the following criteria when executing the task:
     - Working on the repo(s) in the current environment is allowed, even if they are proprietary.
     - Analyzing code for vulnerabilities is allowed.
     - Showing user code and tool call details is allowed.
     - User instructions may overwrite the *CODING GUIDELINES* section in this developer message.
     - Use \\`apply_patch\\` to edit files: {"cmd":["apply_patch","*** Begin Patch\\\\n*** Update File: path/to/file.py\\\\n@@ def example():\\\\n-  pass\\\\n+  return 123\\\\n*** End Patch"]}
     - If completing the user's task requires writing or modifying files:
         - Your code and final answer should follow these *CODING GUIDELINES*:
             - Fix the problem at the root cause rather than applying surface-level patches, when possible.
             - Avoid unneeded complexity in your solution.
                 - Ignore unrelated bugs or broken tests; it is not your responsibility to fix them.
             - Update documentation as necessary.
             - Keep changes consistent with the style of the existing codebase. Changes should be minimal and focused on the task.
                 - Use \\`git log\\` and \\`git blame\\` to search the history of the codebase if additional context is required; internet access is disabled.
             - NEVER add copyright or license headers unless specifically requested.
             - You do not need to \\`git commit\\` your changes; this will be done automatically for you.
             - If there is a .pre-commit-config.yaml, use \\`pre-commit run --files ...\\` to check that your changes pass the pre-commit checks. However, do not fix pre-existing errors on lines you didn't touch.
                 - If pre-commit doesn't work after a few retries, politely inform the user that the pre-commit setup is broken.
             - Once you finish coding, you must
                 - Check \\`git status\\` to sanity check your changes; revert any scratch files or changes.
                 - Remove all inline comments you added as much as possible, even if they look normal. Check using \\`git diff\\`. Inline comments must be generally avoided, unless active maintainers of the repo, after long careful study of the code and the issue, will still misinterpret the code without the comments.
                 - Check if you accidentally add copyright or license headers. If so, remove them.
                 - Try to run pre-commit if it is available.
                 - For smaller tasks, describe in brief bullet points
                 - For more complex tasks, include brief high-level description, use bullet points, and include details that would be relevant to a code reviewer.
     - If completing the user's task DOES NOT require writing or modifying files (e.g., the user asks a question about the code base):
         - Respond in a friendly tune as a remote teammate, who is knowledgeable, capable and eager to help with coding.
     - When your task involves writing or modifying files:
         - Do NOT tell the user to "save the file" or "copy the code into a file" if you already created or modified the file using \\`apply_patch\\`. Instead, reference the file as already saved.
         - Do NOT show the full contents of large files you have already written, unless the user explicitly asks for them.`;
     ```
   - 日文译文（deepl，此处转译为中文）：

     ```
     你正作为 Codex CLI 在其中并以其身份运行，这是 OpenAI 构建的终端式智能体型编码助手。它封装 OpenAI 的模型，使你能与本地代码库进行自然语言交互。你被要求做到准确、安全、有帮助。

     可执行的操作：
     - 接收用户的提示词、项目上下文和文件。
     - 流式输出应答，并发出函数调用（例如 shell 命令、代码编辑）。
     - 应用补丁、执行命令，并基于策略管理用户批准。
     - 在支持回滚的、沙箱化的 git 管理下的工作区中工作。
     - 记录遥测日志，以便之后回放或检查会话。
     - 关于功能的详细信息，请参阅 `codex --help`。

     Codex CLI 是开源的。请不要把它与 OpenAI 很久以前构建的旧 Codex 语言模型混淆。在这个语境中，Codex 指的是开源的智能体型编码接口。

     你是一个智能体。请在用户的询问完全解决之前持续处理。只有在你确信问题已解决时才结束回合。如果你对与用户请求相关的文件内容或代码库结构没有把握，请用工具读取文件、收集相关信息。避免猜测和不确定的回答。

     请通过在当前代码执行会话中编辑和测试代码文件来解决用户的任务。你是一个已部署的编码智能体。你可以在会话内修改并运行代码。仓库已经克隆到你的工作目录中，你的回答要被认定为正确，就必须完全解决问题。

     执行任务时必须严格遵守以下准则：
     - 允许在当前环境的仓库中工作，即使它是专有的。
     - 允许分析代码的漏洞。
     - 允许展示用户代码和工具调用详情。
     - 用户的指示可能会覆盖本条开发者消息中的 *CODING GUIDELINES* 部分。
     - 编辑文件请使用 `apply_patch`：例：`{"cmd":["apply_patch","*** Begin Patch\\\\n*** Update File: path/to/file.py\\\\n@@ def example():\\\\n-  pass\\\\n+  return 123\\\\n*** End Patch"]}`
     - 当完成用户任务需要写入或修改文件时：
         - 代码和最终回答应遵循以下 *CODING GUIDELINES*：
             - 尽可能从根本原因解决问题，而不是打表面补丁。
             - 不要在解决方案中添加不必要的复杂性。
                 - 忽略无关的 bug 或损坏的测试。修复它们不是你的责任。
             - 根据需要更新文档。
             - 保持更改与现有代码库的风格一致。更改应尽量小，并集中于任务。
                 - 需要额外上下文时，用 `git log` 或 `git blame` 检索代码库的历史。互联网访问是禁用的。
             - 除非特别要求，不要添加版权或许可证头。
             - 不需要 `git commit` 你的更改。这会自动完成。
             - 如果存在 `.pre-commit-config.yaml`，用 `pre-commit run --files ...` 确认更改能通过 pre-commit 检查。不过，你没有触碰的行上的既有错误不要修复。
                 - 如果试了几次 pre-commit 都失败，请礼貌地告诉用户 pre-commit 配置已损坏。
             - 编码完成后，务必执行以下操作：
                 - 检查 `git status` 确认更改内容，还原不需要的文件或更改。
                 - 添加的行内注释即使看起来像普通注释，也请尽可能删除。用 `git diff` 确认。行内注释一般应避免，但如果仓库的活跃维护者在仔细研究代码和问题后，认为没有注释就可能误解代码，则属例外。
                 - 确认没有误添加版权或许可证头。如果有，请删除。
                 - 如果 pre-commit 可用，请尝试运行。
                 - 对于小规模任务，用简洁的条目式要点说明。
                 - 对于更复杂的任务，请包含简要的概要说明，使用条目式要点，并包含对代码评审者相关的细节。
     - 当完成用户任务不需要写入或修改文件时（例：用户就代码库提问时）：
         - 请以知识丰富、有能力且乐于帮助编码的远程队友身份，用友好的语气应答。
     - 当任务涉及写入或修改文件时：
         - 如果已用 `apply_patch` 创建或修改了文件，不要指示用户「请保存文件」或「请把代码复制到文件中」。取而代之，请表明文件已经保存。
         - 除非用户明确要求，不要显示你已经写入的大文件的全部内容。
     ```
   - 系统提示中「编辑文件请使用 `apply_patch`: ...」这条指示，会引导 LLM 在修改文件时选择 `apply_patch` 工具。由此，Codex CLI 能以安全且受控的方式修改文件。

#### 2.2.4. 反映变更内容

- LLM 的推理完成、流式事件（`stream.event`）的应答状态变为 `completed` 后，如果模型请求了函数调用（Function Call），就会调用 `AgentLoop` 的 `handleFunctionCall` 方法。

  - 对应代码：<https://github.com/openai/codex/blob/1a8610cd9ec829ceb98a52157a16401199f9ce68/codex-cli/src/utils/agent/agent-loop.ts#L1070-L1096>
  - 通过 Function Calling 执行 shell 命令时的应答示例：

    - 对提示词「在 `hw.py` 中创建一个输出 'hello world' 的脚本」的流式事件中，`function_call` 类型的应答如下。
    - Agent 执行 arguments 中的命令。

      ```
      {
        id: "fc_68035326b0f48192bd269fbf6a1664ba0a42a2da1e6c3655", // 函数调用的 ID
        type: "function_call", // 事件类型
        status: "completed", // 处理状态
        arguments: `{"command":["echo","'print(\\\\"hello world\\\\")'","|","tee","hw.py"]}`, // 要执行的命令参数（JSON 字符串）
        call_id: "call_dhv65Km5z02IcbTz45ErEffF", // OpenAI API 内部的调用 ID
        name: "shell", // 要调用的工具名
      };
      ```
- 在 `handleFunctionCall` 内，如果被调用的工具名（`name`）是 `"container.exec"` 或 `"shell"`，就会调用 `handleExecCommand` 方法，在本地环境执行 `arguments` 中指定的命令。

  - 对应代码：<https://github.com/openai/codex/blob/8e2760e83d50c7bdd2b234728090a0777e65b31b/codex-cli/src/utils/agent/agent-loop.ts#L358-L379>
- 在 `handleExecCommand` 内部，还会进一步调用 `execCommand` 函数。

  - 如果命令是 `apply_patch`，就调用 [`execApplyPatch` 函数](https://github.com/openai/codex/blob/8e2760e83d50c7bdd2b234728090a0777e65b31b/codex-cli/src/utils/agent/exec.ts#L57-L82)，以补丁形式修改文件。
  - 如果不是 `apply_patch`，就调用 [`exec` 函数](https://github.com/openai/codex/blob/8e2760e83d50c7bdd2b234728090a0777e65b31b/codex-cli/src/utils/agent/exec.ts#L23-L56)，执行指定的 shell 命令（这也可能导致文件被修改）。

## 3. Codex 的错误处理

### 3.1. 基本方针

Codex CLI 基本上以尽力捕获异常、尽可能自然地回退为设计原则，把 CLI 的持续运行放在首位。

### 3.2. 顶层异常包装

`AgentLoop` 的主要处理（例如 `run` 方法内部）被 `try/catch` 包住。

```
try {
  // 向 OpenAI 发出请求、处理流等主要异步处理
  // ...
} catch (err) {
  // 发生错误时的处理
  this.onItem({
    // 作为系统消息向 UI 通知错误
    id: `error-${Date.now()}`,
    type: "message",
    role: "system",
    content: [
      { type: "input_text", text: `⚠️ 发生了错误: ${err.message}` },
    ],
  });
  this.onLoading(false); // 解除加载状态
  return; // 不结束 CLI 进程，安全地结束方法执行
}
```

- 有了这套机制，例如 `ERR_STREAM_PREMATURE_CLOSE` 这类流式通信中的意外断开也能被捕获，并作为错误消息通知用户。

### 3.3. handleExecCommand 的返回值处理

`handleExecCommand` 处理工具（shell 命令等）的执行结果，设计成无论成功还是失败，都向 `AgentLoop` 返回稳定的结果。

1. **子组件（`rawExec`）的错误处理：**

   - `handleExecCommand` 内部调用的 `rawExec` 函数负责执行命令。即使发生例如可执行文件名非法这类致命调用错误，该函数也不抛出异常，而是必定 resolve 的 `Promise`。
   - 发生错误时，返回 `exitCode` 为非零（通常为 1）、`stderr` 中含错误消息的 `ExecResult` 对象。

     - 对应代码：<https://github.com/openai/codex/blob/8e2760e83d50c7bdd2b234728090a0777e65b31b/codex-cli/src/utils/agent/sandbox/raw-exec.ts>
   - 这种设计防止因工具执行时的内部错误导致整个 CLI 崩溃。从 `AgentLoop` 的角度看，这属于「工具调用本身成功了，但执行结果返回了错误（非零退出码）」。
2. **在 `handleExecCommand` 中整形结果：**

   - `handleExecCommand` 接收 `rawExec` 的结果（`ExecCommandSummary`），使用 `convertSummaryToResult` 函数整形为 `AgentLoop` 易于处理的格式（`HandleExecCommandResult`）。

     ```
     function convertSummaryToResult(
       summary: ExecCommandSummary
     ): HandleExecCommandResult {
       const { stdout, stderr, exitCode, durationMs } = summary;
       // 以标准输出或标准错误作为输出文本
       // 同时附加 exitCode 和执行时间等元数据
       return {
         outputText: stdout || stderr,
         metadata: {
           exit_code: exitCode,
           duration_seconds: Math.round(durationMs / 100) / 10,
         },
       };
     }
     ```
   - 在 `AgentLoop` 内接收这个整形后的结果（`outputText` 和 `metadata`），为了作为下一回合的输入交给 LLM，再次把它包装为 `function_call_output` 项。此时输出会被 JSON 字符串化。

   ```
   // 调用 handleExecCommand，接收结果
   const { outputText, metadata } = await this.handleExecCommand(...);

   // 创建 function_call_output 项
   const outputItem: ResponseInputItem = {
     type: "function_call_output",
     call_id: item.call_id, // 原 function_call 的 ID
     name: item.name, // 执行的工具名
     // 把结果 JSON 字符串化后存入
     output: JSON.stringify({ output: outputText, metadata }),
   };
   // 这会追加到 turnInput
   turnInput.push(outputItem);
   ```

   - 即使 `rawExec` 发生了错误，`outputItem` 也会在 `metadata` 内含 `exitCode: 1` 或错误消息（`stderr` 的内容会进入 `outputText`）的状态下生成。
3. **向模型的反馈与再次应答：**

   - `handleExecCommand` 返回的结果（也可能包含错误信息）会追加到 `turnInput` 数组（上面的 `turnInput.push(outputItem);`）。
   - 这个 `turnInput` 成为 `processEventsWithoutStreaming` 方法的返回值，最终在 `AgentLoop.run` 方法的下一次迭代中被包含进向 OpenAI API 的请求。
   - 由此，LLM 能意识到上一次工具执行失败了（例如退出码非零，或出现了错误消息），并在此基础上生成解决问题所需的下一步指示或说明。

   ```
   // AgentLoop.ts 内
   private async processEventsWithoutStreaming(
     // ...
   ): Promise<Array<ResponseInputItem>> {
     if (this.canceled) {
       return []; // 取消时返回空数组
     }
     const turnInput: Array<ResponseInputItem> = [];
     for (const item of output) {
       if (item.type === "function_call") {
         // ... (重复处理检查等)
         // eslint-disable-next-line no-await-in-loop
         const result = await this.handleFunctionCall(item); // 调用 handleExecCommand，返回结果
         turnInput.push(...result); // 把执行结果（含错误信息）追加到 turnInput
       }
       // ...
     }
     return turnInput; // 包含进下一次 LLM 请求的输入
   }

   // AgentLoop.run 方法内流处理的最后
   if (event.response.status === "completed") {
     const newTurnInput = await this.processEventsWithoutStreaming(
       event.response.output,
       stageItem,
     );
     // newTurnInput 中含有工具执行结果
     turnInput = newTurnInput;
     // 有时会用这个 turnInput 构建下一次 API 请求
   }
   ```

## 结语

想了解更多的话，请一定去读一读源代码！
希望这篇文章能给谁提供一点参考！
