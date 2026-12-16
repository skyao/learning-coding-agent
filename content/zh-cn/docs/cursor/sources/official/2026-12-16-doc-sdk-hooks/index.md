---
title: "Hooks（会话事件钩子）"
linkTitle: "Hooks"
date: 2026-12-16
originalTitle: "Hooks"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/hooks"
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

**内容摘要**：Hook 订阅选定的会话事件并在每个匹配事件记录后运行副作用，在服务进程内对 agent 的所有会话生效，不能改变轮次、提示词或回复；抛错的处理器会被记录并跳过。在 `bot/hooks/<name>.ts` 中以 `defineHook` 默认导出，`*.test.ts` 和 `*.spec.ts` 会被跳过，名称不能包含 `__`，空的 `events` 映射会警告并跳过。事件键可取 `message.received`、`turn.completed`、`turn.failed`、`summary`、`actions.requested`、`actions.completed`、`action.result`、`action.tool_retry` 或 `"*"`，其中 `turn.completed` 的数据包含 `usage` 的 `inputTokens`、`outputTokens` 等字段以及含 `totalUsd` 的 `cost`。同一会话的事件逐个派发，慢处理器只阻塞该会话后续事件而不阻塞模型；宿主重启不会把已记录事件重放给 hook。可用 `agent-sdk validate`、`agent-sdk info --json` 和 `agent-sdk run` 检查或查看 hook 日志。

**保留理由**：记录 hook 的订阅机制、可见事件与载荷字段、派发顺序、不阻塞模型的边界，以及校验和测试方式。

---

Hooks

Hook（钩子）订阅选定的会话事件，并可在每个匹配事件被记录后运行副作用。Hooks 在服务进程内为该 agent 的每个会话运行。它们不能更改轮次、提示词或回复。抛出异常的处理器会被记录并跳过。

把事件视为只读。后续订阅者看到同一个对象。对于任何必须在模型之前运行或必须让回合失败的事情，hook 不是合适的层面。见 [Hook 边界](#hook-boundaries)。

`defineHook` 与 [Agents Window hooks](https://docs.grok.com/build/agents-window/hooks) 无关，后者是可以观察、阻止或修改 agent 循环的 `.cursor/hooks.json` 脚本。后者仍然在本地会话工作区内运行。

## 编写 hook

使用 `@grok/agent-sdk/hooks` 中的 `defineHook` 编写 `bot/hooks/<name>.ts`。这个 hook 计量 token 并在失败时寻呼：

```typescript
// bot/hooks/usage.ts
import { metrics } from "@opentelemetry/api";
import { defineHook } from "@grok/agent-sdk/hooks";

const meter = metrics.getMeter("acme");
const inputTokens = meter.createCounter("acme.tokens.input");
const turnFailed = meter.createCounter("acme.turn.failed");

export default defineHook({
  events: {
    async "turn.completed"(event, ctx) {
      if (ctx.session.purpose === "eval" || event.data.usage === undefined) {
        return;
      }
      inputTokens.add(event.data.usage.inputTokens);
    },
    async "turn.failed"(event, ctx) {
      const pagerUrl = process.env.PAGER_WEBHOOK_URL;
      if (
        pagerUrl === undefined ||
        ctx.session.purpose === "eval" ||
        event.data.status === "cancelled"
      ) {
        return;
      }
      turnFailed.add(1, { channel: ctx.channel.id });
      await fetch(pagerUrl, {
        method: "POST",
        headers: { "content-type": "application/json" },
        body: JSON.stringify({
          agent: ctx.agent.name,
          session: ctx.session.id,
          message: event.data.message,
        }),
        signal: AbortSignal.timeout(5_000),
      });
    },
  },
});
```

`bot/hooks/` 下的任何模块都是 hook，名称由路径去掉扩展名得到。`*.test.ts` 和 `*.spec.ts` 会被跳过。默认导出必须是 `defineHook(...)`，名称不能包含 `__`，空的 `events` 映射会被跳过并给出警告。`agent-sdk validate` 会报告这三种情况。扩展把它的 hooks 挂载为 `<ns>__<name>`，`disableHook()` 会移除其中一个。见[调整已挂载的扩展](https://docs.grok.com/build/agents-window/agent-sdk/reference/extensions#adjust-a-mounted-extension)。

`agent-sdk init` 会脚手架生成 `bot/hooks/memory.ts`。删除它即可退出日志（journal）。见[记忆（Memory）](https://docs.grok.com/build/agents-window/agent-sdk/reference/memory)。

在处理器内读取托管密钥，而不是在模块作用域读取。见[添加出站与密钥](https://docs.grok.com/build/agents-window/agent-sdk/deployment#add-egress-and-secrets)。为出站调用设置超时，因为卡住的请求会阻塞该会话后续的处理器。

## 事件与载荷

键是来自[事件词汇表](https://docs.grok.com/build/agents-window/agent-sdk/reference/sessions#stream-events)的事件类型，或用于每个事件的 `"*"`。带类型的键会收窄 `event.data`，`"*"` 处理器会收到联合类型，因此需要按 `event.type` 分支，每个事件都带有 `{ type, index, sessionId, turnId?, at, data }`。当你想要最终文本时，跳过 `*.appended` 增量。

| 事件 | `event.data` |
| - | - |
| `message.received` | `{ text }` |
| `turn.completed` | `{ result?, usage?, cost? }`。`usage` 含有 `inputTokens`、`outputTokens`、`cacheReadTokens`、`cacheWriteTokens` 以及可选的 `reasoningTokens`。`cost` 含有 `totalUsd` 以及计价所依据的 `model` |
| `turn.failed` | `{ message, status?, code? }`。`status` 存在时为 `"error"` 或 `"cancelled"`。`code` 是运行器（runner）的稳定错误码（如 Grok Build SDK 的 `RunError.code`），在失败提供了错误码时出现 |
| `summary` | `{ status, fallback? }`。`status` 为 `"running"`、`"completed"` 或 `"error"`，当压缩保存的是裁剪后的转录而不是模型摘要时，`fallback` 为 `true` |
| `actions.requested` | `{ calls: [{ callId, toolName, args?, parentCallId? }], parentCallId? }`。每个模型步骤一个信封。`parentCallId` 标记子 agent 的工作 |
| `actions.completed` | `{ results: [{ callId, toolName, output?, isError, stubbed?, parentCallId? }], parentCallId? }`。当该批次中每个调用都有结果时发出 |
| `action.result` | `{ callId, toolName, output?, isError, stubbed?, parentCallId? }`。每次调用的实时信封。`stubbed` 表示试运行会话在不实际执行的情况下回答了一次写入 |
| `action.tool_retry` | `{ callId, toolName, attempt, reason, connection? }`。一次读取在短暂故障后再次运行。`attempt` 是将要执行的尝试 |

这些类型是 `SessionEvent`、`SessionEventType` 和 `HookContext`，从 `@grok/agent-sdk` 导出。

## 处理器上下文

| 成员 | 说明 |
| - | - |
| `ctx.session` | 只读的会话信息：`id`、`channelId`、`mode`（`chat` 或 `task`）、`purpose`（`live` 或 `eval`）、`auth`，以及设置时的 `title` 和 `sdkAgentId` |
| `ctx.agent` | 事件所属 agent 的 `{ name }` |
| `ctx.channel` | `{ id, continuationToken }`。当会话无法接受后续消息时，token 为 `null` |
| `ctx.host.kv` | 持久 JSON，由该 agent 的每个会话共享。按会话状态请用 `ctx.session.id` 作为键前缀 |
| `ctx.host.files` | 持久文件，绑定到本会话。传入 `{ scope: "deployment" }` 获取 agent 范围的文件 |
| `ctx.host.mcp`、`ctx.host.github`、`ctx.host.slack` | 工具获得的相同共享客户端 |
| `ctx.host.reminders` | 按会话的[提醒](https://docs.grok.com/build/agents-window/agent-sdk/reference/schedules#reminders) |
| `ctx.artifacts` | 绑定到会话的[产物（artifacts）](https://docs.grok.com/build/agents-window/agent-sdk/reference/artifacts)门面。`tag` 填充 `sessionId` 和 `turnId` |
| `ctx.stateRoot` | 本地状态根的绝对路径。托管部署被替换时它会重置。把派生状态保存在 `kv` 或 `files` 中 |

## Hook 派发

hook 在事件被记录后运行。它从不延迟模型。

| 规则 | 会发生什么 |
| - | - |
| 同一会话 | 事件一次派发一个 |
| 评估会话 | 同一流会触发。当 `ctx.session.purpose === "eval"` 时跳过计量或寻呼 |
| 宿主重启 | 已记录的事件不会重放到 hooks，因此镜像不需要去重 |
| 慢处理器 | 阻塞该会话上下一个事件的处理器，而不阻塞模型。保持处理器简短，把慢的工作排入队列 |

## Hook 边界

| 你想…… | 改用…… |
| - | - |
| 在模型运行前添加上下文 | 频道的 `send` 消息以及 `workspaceFiles`、`instructions.md`、skills 或 `sandbox/workspace/` 种子文件 |
| 在 Slack 上回复、评论 PR 或发布任何其他投递 | 频道的 `events` 映射，或 Slack 和 GitHub 包 |
| 展示 PR 进度（merge-box 检查、固定横幅） | `githubChannel({ progress: { commitStatus, banner } })`。见 [GitHub agent](https://docs.grok.com/build/agents-window/agent-sdk/guides/github) |
| 根据行为把关变更 | [评估（Evals）](https://docs.grok.com/build/agents-window/agent-sdk/evals) |
| 为审计、指标或转录镜像观察每个会话 | hook |

要对回合的决定（例如标签或工单）执行操作，让模型用一个编写的[工具](https://docs.grok.com/build/agents-window/agent-sdk/reference/tools)记录该决定。然后 `turn.completed` hook 读取记录的决定，并通过 `ctx.host` 执行操作。

## 测试 hook

hook 定义是一个普通对象，因此单元测试可以直接用事件和桩 `HookContext` 调用 `hook.events["turn.completed"]`。发现过程会跳过 `*.test.ts`，因此测试可以放在 hook 旁边。

| 命令 | 报告内容 |
| - | - |
| `agent-sdk validate --dir .` | 发现错误和空处理器警告 |
| `agent-sdk info --dir . --json` | `agents[].hooks` 下已加载的 hooks |
| `agent-sdk run --dir . --message "…"` | stderr 上的服务日志，包括 `hook "<name>" handler for <event> threw: …` |

在托管环境中，用 [`agent-sdk logs`](https://docs.grok.com/build/agents-window/agent-sdk/reference/cli#follow-logs) 读取同一日志。

见[会话](https://docs.grok.com/build/agents-window/agent-sdk/reference/sessions#stream-events)、[OpenTelemetry](https://docs.grok.com/build/agents-window/agent-sdk/guides/opentelemetry)和[频道](https://docs.grok.com/build/agents-window/agent-sdk/reference/channels#events)。
