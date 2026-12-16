---
title: "工具定义（defineTool）"
linkTitle: "工具定义"
date: 2026-12-16
originalTitle: "Tools"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/tools"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, Agent 循环]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：`bot/tools/` 下的每个文件定义一个工具，文件名即模型看到的名称；`execution` 默认 `"server"`，在服务宿主进程内执行，设为 `"agent"` 则把脚本复制到工作区运行。工具可声明 `outputSchema`（只向 MCP 客户端广告，不校验结果）、`effect`（"read"、"write"、"idempotent" 或输入谓词）与 `dryRunResult`，未声明 effect 的工具视为 write。读或幂等调用遇到瞬时错误时，Agent SDK 最多重试 3 次；写工具和未声明 effect 的工具只运行一次，MCP 工具在标注只读或同时设置 `idempotentHint: true` 与显式 `destructiveHint` 时也会重试。`timeArgs` 在带 `asOf` 的会话中要求指定参数为不晚于冻结时刻、带时区的绝对 ISO-8601 时刻。服务端工具可经 HTTP `POST /<slug>/v1/tools/<name>`、CLI `agent-sdk tool call` 或 `callTool()` 不经模型轮次直接调用，并受 `tools` 白名单约束。

**保留理由**：记录工具的执行位置、返回与结构化输出契约、dry-run 效果声明、重试规则、asOf 时间参数约束和直接调用接口。

---

工具

工具（tool）是模型可以调用的一种带类型的动作，例如调用 API、运行查询或写入文件。`bot/tools/` 中的每个文件定义一个工具，文件名就是模型看到的名称。服务端工具（server tool）运行在服务主机上，而 agent 工具（agent tool）以脚本形式紧邻 agent 运行。

## 定义服务端工具

默认情况下，`execute` 在服务宿主进程内运行，可完全访问 `process.env` 和你的 `bot/lib/` 代码。`execution: "server"` 是默认值。

一个工具需要文件名词符（slug，即面向模型的名称）、面向模型编写的 `description`、可选的 `inputSchema`，以及运行它的代码。使用 Zod schema 时，Agent SDK 会校验输入并推断其类型。使用纯 JSON Schema 时，`execute` 得到的是原始 JSON。

来自 `@grok/agent-sdk` 或 `@grok/agent-sdk/prompt` 的 `prompt` 会对模板字面量做去缩进，让多行描述、提醒或错误信息可以带缩进地写在 TypeScript 中。空行和相对缩进会保留。`prompt.lines` 返回相同的文本，形式为 `string[]`，每行一项。

```typescript
context: prompt.lines`
  Merged PR detected: ${pr.url} by ${author}.

  Call plan_deploy, then follow its nextStep.
`
```

```typescript
import { prompt } from "@grok/agent-sdk";
import { defineTool } from "@grok/agent-sdk/tools";
import { z } from "zod";

export default defineTool({
  description: prompt`
    Inspect a pull request before approval.
    Prefer this over guessing from the title alone.
  `,
  inputSchema: z.object({ prUrl: z.string().url() }),
  async execute({ prUrl }) {
    return { prUrl };
  },
});
```

### 工具上下文

`execute` 收到一个带有运行时访问器的 `ctx`：

| 成员 | 说明 |
| - | - |
| `ctx.toolCallId` | 调用 ID，与 `actions.requested` / `action.result` 流事件对应 |
| `ctx.session` | 只读会话信息：id、channel、mode、auth |
| `ctx.approvedBy` | 批准 `needsApproval` 调用的人的 auth，结构与 `ctx.session.auth` 相同。在 Slack 上，`attributes.user_id` 是点击 Approve 的人。调用无需批准时未设置 |
| `ctx.workspaceDir` | 会话的工作区目录 |
| `ctx.stateRoot` | agent 的持久状态根目录，跨所有会话共享 |
| `ctx.host` | 共享的宿主服务（见下文） |
| `ctx.send(channelId, message, options?)` | 在任意频道上启动或恢复会话。`auth` 默认为本次调用的会话主体 |
| `ctx.getSession(channelId, sessionId)` | 在某个频道上查找会话 |
| `ctx.artifacts` | 绑定会话的 [artifacts](https://docs.grok.com/build/agents-window/agent-sdk/reference/artifacts) 门面：`tag` 会自动填入会话 |

`ctx.host` 有 `mcp`、`github`、`slack`、`kv`、`files` 和 `reminders`。自定义指标使用 [OpenTelemetry](https://docs.grok.com/build/agents-window/agent-sdk/guides/opentelemetry) API。

### 返回值

`execute` 可以返回字符串、类 JSON 值，或 `{ content: [...], isError? }`。请使用对象字面量或 `type` 别名，因为返回 `interface` 会因没有索引签名而无法通过类型检查。如果 `execute` 抛出异常，模型会收到该错误，轮次继续进行。

### 声明结构化输出

当 MCP 客户端需要结构化结果契约时，设置 `outputSchema`。可使用 Zod schema 或纯 JSON Schema：

```typescript
const Weather = z.object({
  city: z.string(),
  temperatureF: z.number(),
});

export default defineTool({
  description: "Read the current weather.",
  inputSchema: z.object({ city: z.string() }),
  outputSchema: Weather,
  async execute({ city }) {
    return { city, temperatureF: 72 };
  },
});
```

Agent SDK 会向外声明该 schema，但不会按它校验结果。普通对象会填入 MCP 的 `structuredContent`。使用信封（envelope）时必须在 `content` 和 `isError` 旁设置 `structuredContent`。

### 控制 dry-run 效果

将 `effect` 设为 `"read"`、`"write"`、`"idempotent"`，或一个针对已校验输入的谓词。dry-run 会话会运行读操作，并对写操作和幂等调用做 stub 处理。未声明 `effect` 的工具视为写操作。`"idempotent"` 可以改变会话之外的东西，而用相同参数重复调用不会产生进一步效果。

```typescript
export default defineTool({
  description: "Publish a release.",
  inputSchema: z.object({ version: z.string() }),
  effect: "write",
  dryRunResult: ({ version }) => ({ published: false, version }),
  async execute({ version }) {
    return publishRelease(version);
  },
});
```

设置 `dryRunResult`，让被 stub 的写操作返回真实的形状。不设置时，写操作返回 "Operation acknowledged."。Trace 会将结果标记为已 stub。

### 重试瞬时的读调用或幂等调用

读调用或幂等调用因瞬时错误失败时，Agent SDK 会在模型看到错误之前最多重试 3 次。它只运行一次写操作和未声明 effect 的工具。当 MCP 工具的注解标明其为只读，或该工具同时设置了 `idempotentHint: true` 与显式 `destructiveHint` 时，Agent SDK 会重试该 MCP 工具。如果调用仍然失败，工具错误就是最后一次尝试的消息。

### 在 `asOf` 下约束时间参数

`timeArgs` 列出携带时间约束的输入字段。在带 `asOf` 创建的会话中，每个被命名的参数都必须是带时区的绝对 ISO-8601 时刻，且不晚于该冻结时刻。缺失、相对时间或更晚的值会被拒绝。不带 `asOf` 的会话会忽略它。

```typescript
export default defineTool({
  description: "Query telemetry between two instants.",
  inputSchema: z.object({ since: z.string(), until: z.string() }),
  effect: "read",
  timeArgs: ["since", "until"],
  async execute({ since, until }) {
    return queryTelemetry(since, until);
  },
});
```

`timeArgs` 中的每个名称都必须存在于输入 schema 中。否则带 `asOf` 的会话会拒绝启动，因为拼写错误的名称不会检查任何东西。

## 定义 agent 工具

当工具必须紧邻检出（checkout）运行时，设置 `execution: "agent"`。脚本从 stdin 接收 JSON，并把结果打印到 stdout。

```typescript
export default defineTool({
  description: "Echo a message from the agent workspace.",
  execution: "agent",
  inputSchema: z.object({ message: z.string() }),
  script: `#!/usr/bin/env bash
set -euo pipefail
python3 -c 'import json,sys; print(json.load(sys.stdin)["message"])'
`,
});
```

Agent SDK 会把脚本复制到工作区，并在系统提示词中列出它们。

## 以名称形式声明的 MCP 连接工具

在连接上设置 `advertiseTools: true`，按名称暴露其 MCP 工具。当凭据取决于调用方时，添加按会话的 `auth`。模型调用和[直接工具调用](#call-a-tool-without-a-model-turn)使用相同的已暴露名称。完整契约见 [MCP 连接](https://docs.grok.com/build/agents-window/agent-sdk/reference/connections#advertise-tools)。

## 不经过模型轮次调用工具

你可以直接调用任何服务端工具，传入自己的输入，且不经过模型轮次。校验和执行与模型发起的调用相同，且不需要 Grok Build API key。

通过 HTTP 调用，使用与会话 API 相同的认证链：

```bash
curl -X POST http://127.0.0.1:3000/<slug>/v1/tools/inspect_pr \
  -H 'content-type: application/json' \
  -d '{"input":{"prUrl":"https://github.com/acme/checkout/pull/42"}}'
# {"ok":true,"toolName":"inspect_pr","callId":"tool_inspect_pr_…",
#  "isError":false,"result":{…},"durationMs":12}
```

从 CLI 调用。不带 `--url` 时，这会启动一个临时服务器：

```text
agent-sdk tool call inspect_pr --dir . \
  --input '{"prUrl":"https://github.com/acme/checkout/pull/42"}'
```

内置文件工具也以相同方式运行：`Read`、`Write`、`StrReplace`、`LS`、`Grep`、`Glob` 和 `Delete`，作用于 agent 的 `fs` 树或会话工作区。你的 `tools` 白名单会生效，结果是工具自身的结果，与轮次中工具调用事件携带的结果相同。读取操作返回 `{ "status": "success", "value": { "content": "…" } }`。

```bash
curl -X POST http://127.0.0.1:3000/<slug>/v1/tools/Read \
  -H 'content-type: application/json' \
  -d '{"input":{"path":"README.md"},"sessionId":"<session>"}'
```

以编程方式，`callTool(toolName, input, options?)` 可在 serve 句柄、频道路由处理器和 `onStart` 参数中，以及定时 `run` 处理器中使用，因此频道可以把确定性调用与模型轮次混合起来：

```typescript
const outcome = await handle.callTool("inspect_pr", {
  prUrl: "https://github.com/acme/checkout/pull/42",
});
// { toolName, callId, isError, result, durationMs }
```

省略两个标识符时，调用会在一个临时工作区上运行，该工作区在调用返回时被删除。传入 `sessionId`（HTTP 请求体、`--session` 或 `options.sessionId`）或 `continuationToken`（即 `/v1/sessions` 列出的 `<channelId>:<key>` 形式）来绑定调用。两者互斥。

| 规则 | 会发生什么 |
| - | - |
| 已存在的 `sessionId`，或映射到已存在会话的 token | 会话工作区、所有者检查与事件记录 |
| 没有匹配会话的 token | 临时工作区；该 token 的频道 id 和 key 作为调用身份 |
| 会话忙碌，`effect: "read"`（或标记为只读的已声明 MCP 工具） | 与轮次并行运行，读取该轮次留下的工作区状态；记录在各自的 `turnId` 下 |
| 会话忙碌，写、幂等或未声明 | 返回 `409 session_busy`，直到轮次结束 |
| 会话工作区无法创建、读操作 | 临时工作区；结果带 `scratchWorkspace: true` |
| 会话工作区无法创建、写操作 | `500 workspace_unavailable` |

| 错误 | 何时出现 |
| - | - |
| `404 unknown_tool` | 名称不是可调用的服务端工具；响应会列出可用名称 |
| `400 tool_not_callable` | agent 执行型工具不能在宿主机上运行 |
| `400 invalid_tool_input` | Zod 在 `execute` 之前拒绝了输入。纯 JSON Schema 会不经校验直接转发 |
| `400 invalid_continuation_token` | token 格式错误，或与 `sessionId` 一起传入 |
| `404 session_not_found` | `sessionId` 不存在 |
| `409 session_busy` | 模型轮次运行期间发起写 effect 调用 |
| `500 workspace_unavailable` | 会话工作区无法创建时发起写 effect 调用 |
| `isError: true` | 工具主体抛出异常；与模型会看到的是同一信封 |

另见 [MCP 连接](https://docs.grok.com/build/agents-window/agent-sdk/reference/connections)、[扩展](https://docs.grok.com/build/agents-window/agent-sdk/reference/extensions)和[评测（Evals）](https://docs.grok.com/build/agents-window/agent-sdk/evals)。
