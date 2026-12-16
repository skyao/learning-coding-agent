---
title: "会话、事件与流式输出"
linkTitle: "会话与事件流"
date: 2026-12-16
originalTitle: "Sessions, events, and streaming"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/sessions"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [Agent 循环, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：会话保存一段对话、其工作区以及每条消息和工具调用的只追加记录，会话属于创建它的主体，其他调用方访问该会话路由会得到 `403`。标识符有用于续接渠道的 `continuationToken` 和用于流事件、检查状态或会话绑定工具调用的 `sessionId`，内置 HTTP API 在每次接受的跟进后轮换 token，过期 HTTP token 返回 `409`。会话分为等待跟进的 `chat`（处于 `session.waiting`）和以 `session.completed` 或 `session.failed` 结束的 `task`（发跟进返回 `409`）。繁忙会话在 HTTP playground、`POST /v1/session/:id` 和 MCP `ask` 下默认抢占，Slack 提及、DM 和告警监听则合并，也可在 `send()` 中传 `admission: "coalesce"`；`send()` 返回 `deliveryId`，可通过 `nudge.delivered` 的 `deliveryId` 或 `message.received` 的 `deliveryIds` 追踪投递，`ctx.steer()` 可向当前运行中的轮次插入消息。事件流是 NDJSON，每行含 `{ type, index, sessionId, turnId?, at, data }`，覆盖 `session.*`、`turn.*`、`summary`、`step.*`、`reasoning.*`、`message.*`、`actions.*`、`subagent.*` 和 `artifact.tagged` 等类型。

**保留理由**：记录会话标识符、chat/task 模式、繁忙会话的抢占与合并策略、跟进投递追踪和事件流格式。

---

会话、事件与流式输出

会话（session）保存一段对话、其工作区，以及每条消息和工具调用的只追加记录。

## 会话内容

每个会话还拥有一个渠道（channel）、一个经过鉴权的调用方、一个 NDJSON 事件流，以及可跨重启保留的状态。会话属于创建它的主体（principal）。其他调用方访问该会话的路由会得到 `403`。

## 会话标识符

| 标识符 | 用途 |
| - | - |
| `continuationToken` | 通过会话的渠道继续对话 |
| `sessionId` | 流式订阅事件、检查状态，或运行绑定到会话的工具调用 |

每个渠道自行选择其 token 格式，例如 Slack 讨论串或 `pr:owner/repo#1`。内置 HTTP API 返回一个不透明 token，并在每次接受跟进（follow-up）后轮换它，因此过期的 HTTP token 会返回 `409`。

## 会话模式

HTTP 会话、渠道 `send`、Slack 和 MCP `ask` 会创建 `chat` 会话，这类会话在 `session.waiting` 中等待跟进。Markdown 定时计划和发后不管（fire-and-forget）的调度会创建 `task` 会话，这类会话以 `session.completed` 或 `session.failed` 结束。向任务会话发送跟进会返回 `409`。

## 跟进

跟进会在空闲会话上立即开始一个轮次（turn）。在繁忙的会话上，具体行为由渠道决定。

| 路径 | 繁忙会话策略 |
| - | - |
| HTTP playground、`POST /v1/session/:id`、MCP `ask` | 抢占（默认）。中断正在运行的轮次，然后运行新消息 |
| Slack 提及、私信、告警监听 | 合并。正在运行的轮次可能会在工具边界处接取该跟进，其余跟进在轮次结束时合并为一个轮次 |

在 `send()` 上传入 `admission: "coalesce"`，即可从其他调用方使用 Slack 策略。

`POST /v1/session/:id/stop` 可在不发送消息的情况下中断一个轮次。事件流会记录 `turn.failed`，其 `status: "cancelled"`，会话可以接受另一条跟进。仅包含 `stop` 或 `@agent stop` 的 Slack 消息会对其讨论串执行相同操作，并清空待处理的合并跟进。

### 追踪哪条跟进到达了智能体

每次 `send()` 都会返回一个 `deliveryId`。你可以传入自己的 ID（例如 webhook 投递 ID），也可以省略它以获得新的 `dlv_…` ID。一条被合并的跟进会以以下两种方式之一到达智能体。

| 路径 | 事件 | 字段 |
| - | - | - |
| 被插入到正在运行的轮次（steer） | `nudge.delivered` | `data.deliveryId` |
| 回退到下一个轮次 | 该轮次的 `message.received` | `data.deliveryIds` |

`message.received` 按到达顺序列出其提示词携带的每次发送，因此一个轮次可以携带多个 ID。

```typescript
// In a route or channel hook: name the steer after the webhook delivery.
await send(`Incident ${incident.id} was acknowledged.`, {
  continuationToken: incident.id,
  admission: "coalesce",
  deliveryId: webhookId,
});

// In the channel's `events` map:
const steered = new Set<string>();
const prompted = new Set<string>();
const events: ChannelEventHandlers = {
  "nudge.delivered": async (event) => {
    if (event.data.deliveryId !== undefined) {
      steered.add(event.data.deliveryId);
    }
  },
  "message.received": async (event) => {
    for (const id of event.data.deliveryIds ?? []) {
      prompted.add(id);
    }
  },
};
```

在本地 Slack 会话中，不带 `deliveryId` 的 `nudge.delivered` 事件来自一条新的 Slack 消息，而不是来自 `send()` 调用。

### 引导智能体自身正在运行的轮次

工具或渠道的 `events` 处理器可以通过 `ctx.steer(message, { deliveryId })` 向它所在的轮次添加一条消息。该消息经由 Grok Build SDK 的 `Run.steer` 送达，并像被插入的 `send()` 一样被记录，附带 `message.received` 和 `nudge.delivered`。它绝不会启动轮次、打开会话或将消息排队。它会解析为 `{ status: "steered", turnId, deliveryId }`；当上下文的轮次不再运行时解析为 `{ status: "no_turn" }`；当正在运行的轮次未接收该消息时解析为 `{ status: "not_delivered", reason }`。

## 流事件

每一行 NDJSON 都是一个 `{ type, index, sessionId, turnId?, at, data }` 信封。`index` 在单个会话内递增，`at` 是 ISO-8601 时间戳。

| 阶段 | 事件 | 它们告诉你什么 |
| - | - | - |
| 会话 | `session.started`, `session.waiting`, `session.completed`, `session.failed` | 创建、就绪状态和任务完成 |
| 输入 | `message.received`, `nudge.delivered` | 一条提示词被接受或到达了正在运行的轮次。两者都携带[投递 ID](#track-which-follow-up-reached-the-agent) |
| 轮次 | `turn.queued`, `turn.started`, `turn.completed`, `turn.failed` | 在 [`maxRunningTurns`](https://docs.grok.com/build/agents-window/agent-sdk/reference/agent-config#concurrency) 下的排队，然后是状态、结果和 token 用量 |
| 摘要 | `summary` | 上下文压缩状态（`running`、`completed` 或 `error`）以及可选的 `fallback` |
| 步骤 | `step.started`, `step.completed` | 模型步骤的边界和耗时 |
| 模型调用 | `model_call.completed` | 一次模型调用的 token 用量，在调用完成后立即给出。需要能报告每次调用用量的 Grok Build SDK |
| 推理 | `reasoning.appended`, `reasoning.completed` | 流式输出的推理块 |
| 回复 | `message.appended`, `message.completed` | 文本增量和已完成的助手消息 |
| 工具 | `actions.requested`, `actions.completed`, `action.result`, `action.tool_retry` | 工具名称、参数、输出和错误。`action.tool_retry` 标记一次在短暂失败后重试的读取操作 |
| 子智能体（Subagents） | `subagent.called`, `subagent.completed` | 委派的工作 |
| 产物（artifacts） | `artifact.tagged` | 一个[产物](https://docs.grok.com/build/agents-window/agent-sdk/reference/artifacts)被打了标签 |

`actions.requested` 和 `actions.completed` 括住每个模型步骤的工具批次，`action.result` 实时携带每次调用。读取 `turn.completed.data.usage` 获取 token 计数。[HTTP API](https://docs.grok.com/build/agents-window/agent-sdk/reference/http-api#stream-or-replay-session-events) 展示了如何跟踪流。

## 本地会话工作区

Agent SDK 会在第一个本地轮次之前创建工作区。

| 源路径 | 落盘为 |
| - | - |
| `skills/*` | `.cursor/skills/<name>/SKILL.md` |
| 智能体工具（`execution: "agent"`） | 系统提示词中列出的脚本 |
| `sandbox/workspace/**` | 种子文件 |
| 每次发送的 `workspaceFiles` | 轮次开始前写入的文件 |

在本地轮次中，Agent SDK 将 instructions 作为系统提示词发送；在云端轮次中，它将其包含在第一条用户消息中。不会以 `AGENTS.md` 的形式写入会话工作区。参见 [Instructions](https://docs.grok.com/build/agents-window/agent-sdk/reference/instructions)。

渠道可以为某个会话指定不同的目录，例如 PR worktree。[智能体配置](https://docs.grok.com/build/agents-window/agent-sdk/reference/agent-config#local-cwd) 说明了父目录会额外带来什么。

## 会话存储

本地会话状态位于 `--state-root` 下，在带 slug 的挂载点中存于以该 slug 命名的子目录。删除会话目录会将该会话从服务器中移除。

## 检查已保存的事件流

`agent-sdk session get --file <state-root>/traces/<sessionId>.ndjson`
以与 `run` 相同的 JSON 结构打印已保存 trace 的工具调用、回复和 token 用量。对于运行中服务器上的会话，`agent-sdk session get <sessionId> --view events` 会打印原始事件列表。playground 的 **Trace** 视图则显示时间线。

## 相关

* [HTTP API](https://docs.grok.com/build/agents-window/agent-sdk/reference/http-api)
* [Hooks](https://docs.grok.com/build/agents-window/agent-sdk/reference/hooks)
* [工具](https://docs.grok.com/build/agents-window/agent-sdk/reference/tools)
