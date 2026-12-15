---
title: "在自有评测中运行 Grok Build"
linkTitle: "评测集成（Evals）"
date: 2026-12-15
originalTitle: "Run Grok Build in your evals"
sourceUrl: "https://docs.grok.com/build/agents-window/evals"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：使用 Grok Build SDK（`npm install @cursor/sdk`，并设置 `CURSOR_API_KEY`）可在自己的 eval harness 中运行 Grok Build 的 agent loop，评估 Grok 4.7 及其他目录内模型；Artificial Analysis 和 SWE-rebench 等基准作者已用它为自己的榜单打分。SDK 提供 Local（本地工作树）和 Cloud（隔离托管 VM，克隆仓库）两种运行时，`Agent.prompt()` 用于无状态单任务，也可通过 `Agent.create()` 流式读取 `SDKMessage` 事件、按步骤 delta 和带 model、duration、git 信息的 `RunResult`。同一 harness 只需更换 `model.id` 即可比较 `grok-4.7`、`composer-2.5`、`claude-opus-5`、`gemini-3.1-pro` 等模型，因为 agent loop、工具 schema、prompts 和流结构保持一致。云端每任务在独立 VM 运行可并行扩展，还支持内联配置 MCP 工具、具名子 agent、`run.cancel()` 取消与超时以及 `onStep`/`onDelta` 回调。计费、请求池与 Privacy Mode 规则与 IDE 和 Cloud Agents 相同，eval 流量在 usage dashboard 标注为 SDK；默认 API 速率限制面向开发工作负载，大规模榜单评测需联系支持提高限额。

**保留理由**：提供 SDK 评测的安装与 API 示例、Local/Cloud 运行时区别、跨模型对比方式，以及隐私和限流说明。

---

在自有评测中运行 Grok Build

使用 [Grok Build SDK](https://docs.grok.com/build/agents-window/sdk/typescript)，在你自己的评测框架（eval harness）中运行 Grok Build 的 agent 循环。驱动 Grok Build 编辑器、Grok Build TUI 和 Web 应用的同一个 agent 可以用 TypeScript 编写脚本，因此你可以在自己的基准测试中为 Grok 4.7（以及其他受支持的模型）打分。

[Artificial Analysis](https://x.com/ArtificialAnlys/status/2057277363789197561) 和 [SWE-rebench](https://swe-rebench.com/) 等基准测试作者已经使用它在自己的排行榜上为 Grok Build 打分。

## 为什么使用 SDK

评测框架需要一个稳定、可编程的 agent 接口：传入任务，得到对话记录和最终状态，并对结果打分。SDK 为你提供这些，无需通过 shell 调用 Grok Build TUI：

* **真实的 agent 循环。** 工具调用、文件编辑、终端命令和推理走与产品相同的代码路径。
* **Grok 优先，支持多模型。** 默认评测 Grok 4.7，但 Grok Build 目录中的任何模型都可通过同一 API 使用。
* **本地或沙箱化云端运行时。** 针对磁盘上的工作树运行以便快速迭代，或使用 Grok Build 托管的 VM 进行隔离的并行运行。
* **结构化的流和结果。** 类型化的 `SDKMessage` 事件、按步骤的 delta，以及包含模型、时长和 git 信息的最终 `RunResult`。

完整 API 范围见 [Grok Build SDK 参考](https://docs.grok.com/build/agents-window/sdk/typescript)。

## 设置

1. **安装 SDK**

   ```bash
   npm install @cursor/sdk
   ```

2. **获取 API 密钥**

   从 [Grok Dashboard → API Keys](https://grok.com/dashboard/api-keys) 生成密钥。[Team 设置](https://grok.com/dashboard/workspace-settings)中的服务账户密钥也可以使用。

   ```bash
   export CURSOR_API_KEY="your-key"
   ```

3. **选择运行时**

   | 运行时 | 作用 | 何时使用 |
   | :--- | :--- | :--- |
   | **本地（Local）** | 针对磁盘上的工作树运行 agent。 | 你可控检出内容、基于仓库的可复现任务。 |
   | **云端（Cloud）** | 在隔离的、由 Grok Build 托管的 VM 中运行，仓库会克隆进去。 | 并行运行、执行不可信代码，或本地没有仓库的评测框架。 |

## 评测 Grok 4.7

在本地工作树上针对 Grok 4.7 的单任务评测：

```typescript
import { Agent } from "@cursor/sdk";

const result = await Agent.prompt(
  "Implement the failing tests in tests/string_utils.test.ts. Do not modify the tests.",
  {
    apiKey: process.env.CURSOR_API_KEY!,
    model: { id: "grok-4.7" },
    local: { cwd: "/path/to/task/checkout" },
  },
);

console.log(result.status);     // "finished" | "error" | "cancelled"
console.log(result.result);     // final assistant text
console.log(result.durationMs); // wall-clock duration
```

`Agent.prompt()` 创建一个 agent、发送一条提示词、等待运行结束并释放。它是无状态评测任务的合适原语。

运行完成后，用你的框架已有的任何方式（测试运行器、评判模型、精确匹配检查器等）对工作树打分。

### 用流式事件获取对话记录

大多数框架需要完整对话记录，而不是最终文本。打开一个长生命周期的 agent 并流式读取 `SDKMessage` 事件：

```typescript
import { Agent, type SDKMessage } from "@cursor/sdk";

await using agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "grok-4.7" },
  local: { cwd: taskCwd },
});

const run = await agent.send(taskPrompt);
const transcript: SDKMessage[] = [];

for await (const event of run.stream()) {
  transcript.push(event);

  if (event.type === "assistant") {
    for (const block of event.message.content) {
      if (block.type === "text") process.stdout.write(block.text);
    }
  }
  if (event.type === "tool_call" && event.status === "completed") {
    console.log(`[tool] ${event.name}`);
  }
}

const final = await run.wait();
saveTranscript(transcript, final);
```

`run.stream()` 产出类型化事件，包括 assistant 文本、思考、工具调用（开始和完成）以及生命周期状态。最终元数据（模型、时长、git 信息）在流结束后从 `Run` 读取。完整事件 schema 见[流式事件](https://docs.grok.com/build/agents-window/sdk/typescript#stream-events)。

## 评测其他模型

相同的框架代码可以评测 Grok Build 目录中的任何模型。更换 `id`：

```typescript
const models = ["grok-4.7", "composer-2.5", "claude-opus-5", "gemini-3.1-pro"];

for (const id of models) {
  const result = await Agent.prompt(taskPrompt, {
    apiKey: process.env.CURSOR_API_KEY!,
    model: { id },
    local: { cwd: taskCwd },
  });

  recordScore(id, scoreTask(result));
}
```

agent 循环、工具 schema、提示词和流结构在不同模型间保持一致，因此你测量的是模型层面的差异，而不是框架漂移。用 [`Cursor.models.list()`](https://docs.grok.com/build/agents-window/sdk/typescript#cursormodelslist)列出受支持的 id。

## 并行运行任务（云端）

对于大型评测集，在隔离的云 VM 中运行每个任务。VM 克隆仓库、运行 agent，并将 git 结果回传给框架。

```typescript
import { Agent } from "@cursor/sdk";

async function runTask(task: EvalTask) {
  await using agent = await Agent.create({
    apiKey: process.env.CURSOR_API_KEY!,
    model: { id: "grok-4.7" },
    cloud: {
      repos: [{ url: task.repoUrl, startingRef: task.baseRef }],
    },
  });

  const run = await agent.send(task.prompt);
  const result = await run.wait();

  return {
    taskId: task.id,
    status: result.status,
    branch: result.git?.branches[0]?.branch,
    durationMs: result.durationMs,
  };
}

const results = await Promise.all(tasks.map(runTask));
```

每个 agent 在自己的 VM 中运行，因此你可以按速率限制和请求池允许的宽度并行。VM 行为、生命周期和产物处理见[云端 agents](https://docs.grok.com/build/agents-window/cloud-agent)。

## 每任务配置

SDK 提供评测框架通常需要的调节项：

* **自定义工具集。** 通过 `Agent.create()` 上的内联 [MCP 服务器](https://docs.grok.com/build/agents-window/sdk/typescript#mcp-servers)限制或扩展工具。
* **Subagents（子 agent）。** 定义主 agent 在任务期间可以派生的具名 [subagents](https://docs.grok.com/build/agents-window/sdk/typescript#subagents)。
* **取消和超时。** 调用 `run.cancel()` 强制执行实际耗时上限。状态变为 `"cancelled"`，部分输出仍可读取。
* **按步骤回调。** 使用 `agent.send()` 上的 `onStep` 和 `onDelta` 选项进行更细粒度的日志记录。

## 隐私与计费

SDK 运行遵循与 IDE 和 Cloud Agents 运行相同的定价、请求池和 Privacy Mode 规则。评测流量会被打上标签，因此会以 SDK 标签显示在你团队的[用量仪表板](https://grok.com/dashboard/usage)中。要让评测数据不进入模型训练，请为运行框架的账户或团队开启 [Privacy Mode](https://docs.grok.com/build/agents-window/help/security-and-privacy/privacy)。

## 更高的速率限制

> [!NOTE]
> 要大规模运行基准测试？
>
> 默认 API 速率限制面向开发工作负载调整，而不是完整的评测扫描。如果你要在公共排行榜上对 Grok Build 进行基准测试，或运行大型内部评测，请[联系 Grok 支持](https://docs.grok.com/build/agents-window/help#contact-support)以获取更高的限制。

## 后续步骤

* 浏览完整的 [Grok Build SDK 参考](https://docs.grok.com/build/agents-window/sdk/typescript)，了解每个选项、事件类型和错误类。
* 阅读 [Grok 4.7](https://docs.grok.com/build/agents-window/models/grok-4-7) 以及 Grok Build 的其余[模型](https://docs.grok.com/build/agents-window/models-and-pricing)。
* 探索[云端 agents](https://docs.grok.com/build/agents-window/cloud-agent)，进行沙箱化的并行运行。
