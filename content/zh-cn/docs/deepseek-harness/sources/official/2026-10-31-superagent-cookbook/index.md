---
title: "dsh-superagent 设计文档 008：Cookbook"
linkTitle: "superagent Cookbook"
date: 2026-10-31
originalTitle: "008 Cookbook"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/008-cookbook.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [协作流程, 扩展机制]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 008 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。已翻译。

**内容摘要**：008 Cookbook 以虚构的 `webhook` Source（读取假想的消息队列 CLI `hookq`）为例，分 11 步讲解如何给 dsh-superagent 增加一个 Source。步骤包括把事件映射到领域概念、用 zod 定义配置 schema 与 fields/facts/health、把消息翻译成 Trigger、定义 scope、实现回复用的 Channel、提供 Thread 上下文、定义 Policy 中本 Source 的部分、注册执行变量、写插件入口与轮询循环、注册插件（`tsdown.config.ts`、`package.json`、`cordis.patch.yml`）和测试。末尾给出 11 条检查清单。

**保留理由**：提供 007 没有的扩展接口用法，即新增 Source 所需实现的接口、插件注册方式和测试模式。

---

008 操作手册（Cookbook）

本实战手册（Cookbook）说明如何扩展 dsh-superagent。它使用 [001 Domain model](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md) 和 [002 Authorization](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/002-authorization.md) 中的术语，以及 [007 Architecture](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/007-architecture.md) 中的组件。

## 添加一个 Source

这个配方实现一个名为 `webhook` 的 Source 类型。它通过一个虚构的 CLI `hookq` 读取一个假想的消息队列，并把消息转换成 Trigger。其他所有接口都是 dsh-superagent 的一部分。

实现承担四项职责：翻译事件、定义接收与授权规则、提供回复与上下文，以及维护轮询循环。编号步骤按顺序搭建这些部分。

示例假定如下 CLI 契约：

- `hookq pull --after <n> --json` 打印位置 `n` 之后的消息，最旧的在前：`{"me": "<the agent's id on the queue>", "items": […], "next": <position>}`。一个条目有 `id`、`conversation`、`thread`（开启其 thread 的那条消息的 id，在该消息本身上没有）、带 `id` 和 `bot` 的 `sender`、`mentions_me`、`text`、`at` 和 `url`。
- `hookq reply --conversation <id> --to <message id> --key <key> --text <text>` 在一条消息下回复，每个 key 一次。对于已删除的对话，它在标准错误上以 `{"error": {"code": 410, "message": "…"}}` 失败。
- `hookq thread --conversation <id> --root <message id> --json`（可用 `--after <cursor>` 取更后的一页）打印一个 thread 的一页，最旧的在前：`{"items": […], "next": "<cursor>"}`，最后一页没有 `next`。

把类型及其插件入口放进 `src/sources/webhook.ts`，参照 `src/sources/github.ts`。如果 Source 变大，像 Feishu Source 那样把翻译、Channel 和轮询代码拆成独立模块。

### 1. 把事件映射到领域

写代码之前先选定稳定的映射。Trigger id、Thread id 和 Channel 地址会被持久化，之后改动它们会使已有记录断开。

| 概念 | 对 webhook 队列而言 |
| --- | --- |
| Trigger | 一条消息 |
| Thread | 一条消息及其在一个对话中的回复：`<conversation>:<id of the first message>` |
| Actor | 发送者在队列上的 id，即允许列表中所写的 |
| Channel 地址 | 回复所挂靠的对话与消息 |
| 接收范围 | 一个对话，在准入表中占自己的行 |

### 2. 配置：schema、fields、facts 与 health

模块导入下面各步骤用到的东西：

```ts
import type { Context } from '@deepseek-ai/cordis'
import { setTimeout as delay } from 'node:timers/promises'
import { z } from 'zod'
import { key, threadKey, type OutboundMessage, type Trigger } from '../core/index.ts'
import { CliError } from '../infra/commands.ts'
import { KV } from '../kv.ts'
import { health, sourceContext, type SourceContext } from './host.ts'
import type { SourceKind } from './kind.ts'
```

```ts
const ConfigSchema = z.object({
  conversations: z.array(z.object({
    id: z.string().regex(/^[a-z0-9-]+$/),
    listen: z.enum(['mentions', 'all']),
  }).strict()).default([]),
  pollSeconds: z.number().int().min(10).max(3600).default(30),
}).strict()
export type WebhookConfig = z.infer<typeof ConfigSchema>

export const webhookKind: SourceKind<WebhookConfig> = {
  kind: 'webhook',
  title: { zh: 'Webhook 队列', en: 'Webhook queue' },
  description: { zh: '接收 webhook 队列里下列对话的消息。', en: 'Receives the messages of these conversations from the webhook queue.' },
  schema: ConfigSchema,
  fields: [
    { key: 'conversations', type: 'rows', label: { zh: '接收的对话', en: 'Conversations' }, columns: [
      { key: 'id', type: 'text', label: { zh: '对话', en: 'Conversation' }, pattern: '[a-z0-9-]+' },
      { key: 'listen', type: 'select', label: { zh: '接收', en: 'Receive' }, options: [
        { value: 'mentions', label: { zh: '仅 @', en: '@ only' } }, { value: 'all', label: { zh: '全部消息', en: 'All' } }] },
    ] },
    { key: 'pollSeconds', type: 'number', advanced: true, min: 10, max: 3600,
      label: { zh: '轮询间隔 / 秒', en: 'Polling interval / seconds' } },
  ],
  health: ['webhook'],
  // find, scope, channel, threadContext, policy and environment follow in the next steps.
}
```

- `kind` 是稳定的 Source id。它出现在 Trigger 的 `source`、Thread 键前缀、`source:webhook` 设置块和 Source Policy 中。
- `schema` 校验存储的配置并提供默认值。在操作员保存某个实例之前，注册表会用这些默认值创建一个已启用的实例。让默认值什么都接收不到；这个示例默认没有对话。
- `fields` 生成 Source 设置表单，无需自定义面板代码。`rows` 字段编辑以第一列为键的条目；`advanced` 隐藏不常用的设置。如果 Source 能把 id 解析为显示名，实现 `refreshLabels`。把这些名字保存在 `KV.sources.labels(kind)` 下。带 `choose` 和 `refresh` 的列随后可以提供它们。
- 可选的 `facts(deployment)` 显示由 setup 推导出的值，例如某个 CLI 背后的账户。setup 目前只检查 `SETUP_FIELDS` 中列出的 GitHub 和 Feishu 字段，因此这个示例不提供 facts。
- `health` 声明 Source 的健康条目，初始为 `starting`。注册会占用每个名字，并拒绝与 `runtime`、`reply`、`worker` 或 effect 类型等条目冲突。使用类型的名字，并把 `sync:<id>` 保留给 Policy 同步。一个 `error` 会让状态脚本以 2 退出，并让每小时检查通知操作员，因此只在可能需要人处理时才报告它。

### 3. 把消息翻译成 Trigger

在转换 CLI 响应之前先校验它们：

```ts
/** One message as `hookq pull` and `hookq thread` print it. */
const MessageSchema = z.looseObject({
  id: z.string().min(1), conversation: z.string().min(1), thread: z.string().optional(),
  sender: z.looseObject({ id: z.string(), bot: z.boolean().default(false) }), mentions_me: z.boolean().default(false),
  text: z.string(), at: z.string(), url: z.string().optional(),
})
type QueueMessage = z.infer<typeof MessageSchema>
/** The answer of `hookq pull`, whose items are read one by one, and of `hookq thread`. */
const PageSchema = z.looseObject({ me: z.string(), items: z.array(z.unknown()), next: z.number().int() })
const ThreadPageSchema = z.looseObject({ items: z.array(MessageSchema), next: z.string().optional() })
```

```ts
/** The Trigger of one queue message; the agent's own messages produce none. */
export function webhookTrigger(message: QueueMessage, me: string): Trigger | undefined {
  if (message.sender.id === me) return undefined
  const thread = `${message.conversation}:${message.thread ?? message.id}`
  return {
    id: key('webhook', message.id),
    source: 'webhook',
    threads: [{ source: 'webhook', id: thread }],
    actor: { source: 'webhook', id: message.sender.id },
    human: !message.sender.bot,
    ...(message.mentions_me ? { addressed: 'mention' as const } : {}),
    at: message.at,
    text: message.text,
    channel: { source: 'webhook', thread: `webhook:${thread}`,
      address: { conversation: message.conversation, message: message.id, ...(message.url ? { url: message.url } : {}) } },
    ...(message.url ? { url: message.url } : {}),
    meta: { conversation: message.conversation, messageId: message.id, root: message.thread ?? message.id },
  }
}
```

- **稳定的 id。** 通过 `key` 从队列 id 推导 Trigger id。`Engine.receive` 对已存储的 id 返回 `duplicate`，而重复的接受只会创建一个 Ticket。因此重读消息是安全的。要把编辑当作新事件，就把编辑版本包含进 id，就像 GitHub 用评论的 `updated_at` 那样。
- **Thread。** 第一个 Thread 是主 Thread，拥有该 Eval。额外的 Thread 增加关联（Correlation）上下文。Source 选择 id；其完整键是 `webhook:<id>`。
- **发送者。** 在 `actor` 中使用 Source 原生的 id。对 bot 和 CI 设置 `human: false`。名单中的 bot 只能成为推断出的候选。actor id 为空时（例如 CI），使用针对未列出、未点名发送者的准入单元格。仅当消息确实点名了智能体时，才把 `addressed` 设为 `mention` 或 `direct`；这会给允许名单中某个人的消息明确的强度。绝不要为智能体自己的消息产生 Trigger。
- **回复目的地与元数据。** `channel` 指明回复去哪里；`url` 链接到源消息。`channel.thread` 把消息分组以便有序投递：一个 Ticket 的后续消息会排在它更早的消息之后，直到更早的消息失败三次。其他 Ticket 不等待。把 Source 特有的字段放在 `meta` 中，例如接收对话和 Thread root。`meta` 和 `text` 都是不可信数据，不是授权。

智能体可以通过 `orchestrator_read trigger/<id>` 和 `thread/<key>` 读取新类型。它们暴露消息文本、处置和相邻的 Trigger。新类型不会自动获得内置 skill、用于原始服务记录的资源或 pull request 绑定。

文本搜索无需额外代码即可工作。当人们使用 Source 特有的引用（例如消息 id、URL 或 `#12`）时，实现 `find(query)`。返回这些引用所指的 Thread 键和搜索词：

```ts
  find: query => ({ threads: [], terms: [...new Set(query.match(/\bm[0-9]+\b/g) ?? [])] }),
```

这里查询中的队列消息 id（例如 `m42`）会搜索到它对应的 Trigger。

### 4. Source 接收什么：scope

```ts
  scope({ meta }, config) {
    const conversation = config.conversations.find(item => item.id === meta.conversation)
    if (!conversation) return { listened: false, reason: 'conversation_not_listed' }
    return { listened: true, observed: conversation.listen === 'all', row: conversation.id }
  },
```

Engine 通过 `SourceRegistry` 为每个到来的 Trigger 调用 `scope`。超出范围的消息以 filtered 连同原因存储，且不创建 Thread。把消息传给 `receive`，而不是在轮询循环中静默丢弃，这样面板才能解释过滤。

`observed: true` 表示 Source 接收该范围内未点名的消息，从而可以为它们做准入表决策。`row` 标识对应的准入行。

重新校验会用 Mandate 存储的元数据调用 `scope`。让它只依赖 `meta` 和配置。恢复需要 `listened`，而不是 `observed`。没有 `scope` 时，一个类型会接收它产生的每个 Trigger，但什么也不观察。

### 5. 回复：Channel

```ts
  channel: {
    allowed: (address, config) => config.conversations.some(item => item.id === address.conversation),
    send: sendWebhook,
    link: address => ({ url: address.url ?? '',
      label: { zh: `Webhook 对话 ${address.conversation}`, en: `Webhook conversation ${address.conversation}` } }),
  },
```

```ts
export async function sendWebhook(host: Pick<SourceContext, 'commands'>, message: OutboundMessage): Promise<'sent' | 'gone'> {
  const { conversation, message: to } = message.channel.address
  if (!conversation || !to) throw new Error('Missing webhook reply target')
  try {
    await host.commands.run('hookq', ['reply', '--conversation', conversation, '--to', to, '--key', message.id,
      '--text', message.text])
    return 'sent'
  } catch (error) {
    if (error instanceof CliError && error.code === 410) return 'gone'
    throw error
  }
}
```

- **幂等发送。** Outbox 调用 `SourceRegistry.send`，后者调用 `channel.send`。Source 插件卸载期间消息会等待。一次发送可能在远端服务已收到之后失败，因此重试不得重复消息。用 `message.id` 作为幂等键：`hookq` 支持 `--key`；GitHub 存储一个隐藏的评论标记；Feishu 接受幂等键。
- **永久失败与可重试失败。** 成功时返回 `sent`，仅当投递永久不可能时（如示例中的 410）返回 `gone`。gone 的消息作为 dropped 保留，永不再入队；它出现在 `GET sources` 和 Source 页面上。其他失败要抛出，让 Outbox 在 5 秒后重试，并逐次翻倍到 300 秒。`CliError.code` 是 CLI 输出报告的代码。
- **允许的目的地。** `allowed(address, config)` 只检查保存的地址和当前配置。把每个必需的事实放进地址；例如 Feishu 记录聊天是否为直接聊天。不再被接收的目的地会被丢弃，而被禁用的 Source 会让消息等待。没有 `allowed` 时，Source 启用期间所有地址都被允许。
- **链接。** `link(address, links)` 返回面板通过 `SourceRegistry.link` 显示的 URL 和标签。

### 6. 供评估使用的 Thread 上下文

```ts
  threadContext: {
    messageId: trigger => String(trigger.meta.messageId ?? ''),
    // A queue thread is flat: its root, and the message a reply answers, are on its first page, as on GitHub.
    read: async (commands, trigger, _part, cursor) => {
      const page = ThreadPageSchema.parse(JSON.parse(await commands.run('hookq', ['thread', '--conversation',
        String(trigger.meta.conversation), '--root', String(trigger.meta.root), '--json', ...(cursor ? ['--after', cursor] : [])])))
      const messages = page.items.map(item => ({ id: item.id, from: item.sender.id, at: item.at, text: item.text,
        ...(item.sender.bot ? { bot: true as const } : {}), ...(item.url ? { url: item.url } : {}) }))
      return { messages, ...(page.next ? { next: page.next } : {}), body: { messages } }
    },
  },
```

主动评估需要 Trigger 周围的对话。`orchestrator_eval` 读取一个初始窗口；`orchestrator_eval_read` 扩展页、root 或父消息。实现可选的 `threadContext` 接口以提供这些读取：

- `read(commands, trigger, part, cursor, config)` 返回一个 `ContextPart`。它的 `messages` 使用 `ContextMessage`：`{id, from, at, text}` 加上适用的 `bot`、`deleted`、`reply_to`、`url`、`path` 和 `line` 字段。最后一页省略 `next`。`body` 是展示给评估 Session 的内容，这里是同样的消息。可选的 `status` 可以描述特殊结果，例如 Feishu 的 `chat_neighbours`。`part` 是 `thread`、`root` 或 `parent`。
- `messageId(trigger)` 在它们之中找到 Trigger 自己的消息。
- `images(text)` 和 `image(…)` 用于消息携带图片的类型，就像 Feishu 的那样；这个示例省略了它们。

没有 `threadContext` 的类型不会给评估提供 Thread 上下文；Trigger 自己的文本仍然可读。

如果消息回复更早的消息，就加上 `repliesTo(trigger)`。它返回对应的 Trigger id，使后续通知和 worker Input 在已存储时能显示被回复的消息。例如，如果 `hookq` 提供 `reply_to`，而翻译把它存为 `meta.replyTo`：

```ts
  repliesTo: trigger => typeof trigger.meta.replyTo === 'string' ? key('webhook', trigger.meta.replyTo) : undefined,
```

### 7. 谁可以发起：Policy 中 Source 的部分

```ts
  policy: {
    schema: z.object({ allowed: z.array(z.object({ id: z.string().min(1), name: z.string().trim().max(100).optional() }).strict())
      .default([]) }).strict(),
    fields: [{ key: 'allowed', type: 'rows', label: { zh: '能发起工作的发送者', en: 'Senders who may originate work' }, columns: [
      { key: 'id', type: 'text', label: { zh: '发送者', en: 'Sender' } },
      { key: 'name', type: 'text', label: { zh: '名字', en: 'Name' }, optional: true }] }],
    explicit: { zh: '名单里的人在消息里 @ 智能体。', en: 'Someone on the list mentions the agent in a message.' },
    rows: stored => ConfigSchema.parse(stored).conversations.map(conversation => {
      const all = conversation.listen === 'all'
      return { id: conversation.id, label: conversation.id, note: all ? { zh: '全部消息', en: 'All' } : { zh: '仅 @', en: '@ only' },
        cells: { listedUnaddressed: all, unlistedAddressed: true, unlistedUnaddressed: all } }
    }),
  },
```

- `schema` 校验 Source Policy，包括 `allowed` 发送者 id。id 比较不区分大小写。准入表单独校验，并在各类型间共享。这个 Policy 部分保存在 `policy.sources.webhook`，并计入 Policy 版本。
- `fields` 在 **Eval → On each Source** 下生成表单，以 `allowed` 开头。`explicit` 解释如何点名智能体。可选的 `unnamed: {person, bot}` 为不透明 id（例如 Feishu 的 `ou_…`）提供显示标签；这个示例省略它，因为队列 id 就是可读的名字。
- `rows(config)` 列出准入范围及其可用的单元格。每个行 id 必须与 `scope` 返回的 `row` 匹配。未点名消息的单元格仅在 Source 观察这些消息的地方可用。没有 `rows` 的类型使用默认单元格。
- 可选的 `bots` 列出有资格成为推断候选的 bot，条目形状与 `allowed` 相同。没有它时，不接纳任何 bot。
- 可选的 `sync: {label, ready(part), run(host, part, signal)}` 在启动时和点击 **Sync now** 时刷新成员关系。Feishu 使用聊天成员关系。失败会出现在 `sync:<id>` 下，并在一分钟后重试，逐次翻倍到一小时，直到成功。

### 8. 给 Executor 的变量

```ts
  environment: {
    variables: [{ key: 'DSH_SUPERAGENT_WEBHOOK_CONVERSATION', description: {
      zh: '接下工单的 webhook 对话；工单不是从这个来源来的时为空',
      en: 'The webhook conversation that started the ticket; empty when the ticket did not start on this Source' } }],
    values: ({ trigger }) => ({
      DSH_SUPERAGENT_WEBHOOK_CONVERSATION: trigger?.source === 'webhook' ? String(trigger.meta.conversation ?? '') : '' }),
  },
```

即使 Source 被禁用，执行设置也会在 prepare 命令旁显示声明的 `variables`。启用时，`values` 使用部署、配置和来源 Trigger 提供 Ticket 特有的值。

prepare 命令读取环境变量；worker 在其指令中读取这些变量的值。使用 `DSH_SUPERAGENT_<KIND>_…` 前缀，对来自其他 Source 的 Ticket 返回空值，且绝不要包含凭据。

### 9. 插件入口及其循环

```ts
export const name = 'dsh-superagent-webhook'
export const inject = ['orchestrator']
export function apply(ctx: Context): void {
  ctx.effect(() => ctx.orchestrator.sources.register(webhookKind), 'webhook: source kind')
  ctx.effect(() => {
    const source = sourceContext(ctx.orchestrator, webhookKind)
    const controller = new AbortController()
    // DSH ends its process on an unhandled rejection, so a failure that escapes the loop becomes the Source's health.
    const running = watch(source, controller.signal)
      .catch((error: unknown) => { source.report('webhook', { state: 'error', detail: String(error) }) })
    return async () => { controller.abort(); await running }
  })
}
```

插件注入 `orchestrator`。它的第一个 effect 注册类型，并在释放时注销它。第二个用一个 `SourceContext` 运行轮询循环。释放会中止循环并等待其完成，包括在应用停止或重启期间。

```ts
async function watch(ctx: SourceContext, signal: AbortSignal): Promise<void> {
  await ctx.ready
  // Setup restarts dsh-superagent once it resolves the accounts; until then the Source reads nothing.
  if (!ctx.configured()) { ctx.report('webhook', health('paused', 'setupPending')); return }
  let failures = 0
  while (!signal.aborted) {
    const config = ctx.config<WebhookConfig>('webhook')
    if (!config) ctx.report('webhook', health('paused', 'sourceOff'))
    else {
      const at = new Date().toISOString()
      try {
        const { read, unreadable } = await pollQueue(ctx, signal)
        failures = 0
        ctx.report('webhook', { state: 'ready', detail: `${read} messages, ${unreadable} unreadable`, at })
      } catch (error) {
        failures += 1
        // One network failure is retried on the next round; three in a row need a person.
        if (!signal.aborted && failures >= 3) {
          ctx.report('webhook', health('error', 'pollFailures', { count: String(failures), error: String(error) }))
        }
      }
    }
    await delay((config?.pollSeconds ?? 30) * 1000, undefined, { signal }).catch(() => {})
  }
}

/** Read the queue after the cursor, take in each message, then move the cursor past them. */
export async function pollQueue(ctx: SourceContext, signal: AbortSignal): Promise<{ read: number; unreadable: number }> {
  const after = ctx.state.get(KV.webhook.cursor) ?? 0
  const output = await ctx.commands.withSignal(signal).run('hookq', ['pull', '--after', String(after), '--json'])
  const page = PageSchema.parse(JSON.parse(output))
  let unreadable = 0
  for (const item of page.items) {
    if (signal.aborted) throw new Error('The webhook Source stopped during the read')
    const message = MessageSchema.safeParse(item)
    if (!message.success) { unreadable++; continue }
    const trigger = webhookTrigger(message.data, page.me)
    if (!trigger) continue
    await ctx.receive(trigger)
    const conversation = { label: { zh: '对话', en: 'Conversation' }, value: message.data.conversation }
    for (const ref of trigger.threads) ctx.threads.describe(threadKey(ref), { facts: { conversation } })
  }
  ctx.state.set(KV.webhook.cursor, page.next)
  return { read: page.items.length, unreadable }
}
```


- **setup 与开关。** 等待 `ctx.ready`，并在 `ctx.configured()` 为 false 时不读取任何东西。每轮都读取 `ctx.config(kind)`：Source 关闭时它为 undefined。
- **游标。** 用 `KV`（`src/kv.ts`）中的类型化条目把读取位置存进 `ctx.state`，例如 `webhook: {cursor: record<number>('webhook-cursor')}`。`tests/store.spec.ts` 要求键字面量只出现在该注册表中。外部包可以用导出的 `record` 和 `family` 定义键。把值设为 `undefined` 会删除记录；`ctx.atomic` 把写入分组到一个事务中。

只有在每个覆盖到的 Trigger 都已存储之后才推进游标。被中断的一轮会让游标保持不变；稳定的 id 使重放安全。对于时间戳游标，`src/sources/poll.ts` 中的 `cursorAt(started)` 会减去五秒，以照顾远端的迟到写入。
- **Thread 元数据。** 接收一个 Trigger 之后，调用 `ctx.threads.describe(key, {label, url, facts})` 填充其显示信息。`ctx.threads.patch(key, meta)` 委托给 `threads.patchMeta`，设置 Source 拥有的键，或在值为 `undefined` 时移除它们。两者都忽略不存在的 Thread，包括被过滤 Trigger 的 Thread。
- **逐条目错误。** 统计格式错误的条目并继续，而不是让整批失败。`src/infra/commands.ts` 中的 `validItems(item, list, tally)` 支持这种模式。对于独立轮询的 Thread，使用 `src/sources/poll.ts` 的 `pollThreads`；它把每个失败记录为 `pollError`。它的 `polled` 谓词保留活跃订阅，以及最后一个 Trigger 与 Ticket 结束中较晚者之后两周的窗口。
- **健康。** 只通过 `ctx.report` 写已声明的条目。`health(state, code, values)` 提供固定消息，例如 `setupPending`、`sourceOff` 和 `pollFailures`。在报告 `error` 之前先统计连续失败次数。
- **中止。** 把 signal 传给 `ctx.commands.withSignal(signal)` 和 `delay`，并在条目之间检查它，这样停止或重启会立即结束循环。

这个示例不发送 Source 发起的通知。需要它们的 Source 调用 `ctx.notify`；Outbox 像其他回复一样投递它们。

它也不把 Thread 绑定到 Ticket 完成。仅当 Source 的 Thread 生命周期决定工作是否完成时（如 GitHub pull request 那样），才使用 `ctx.tickets.bindThread` 和 `threadClosed`。Ticket 何时结束仍由 Engine 决定。

### 10. 注册插件

在 `tsdown.config.ts` 中把模块构建为独立入口：

```ts
entry: { index: 'src/index.ts', 'github-watch': 'src/sources/github.ts', 'feishu-watch': 'src/sources/feishu.ts',
  'webhook-watch': 'src/sources/webhook.ts' },
```

然后在 `package.json` 中把构建产物导出：在 `exports` 中加入 `"./webhook-watch": "./lib/webhook-watch.js"`，并把插件加入 bundle 的 `cordis.patch.yml` 的 `insert` 列表，设为禁用，就像 Feishu 那样：

```yaml
    - id: dsh-superagent-webhook
      name: dsh-superagent/webhook-watch
      disabled: true
```

在某个 profile 的 `cordis.patch.yml` 中用 `id: dsh-superagent-webhook` 和 `disabled: false` 启用插件。构建并重启。新的 Source 会出现在 Sources 设置和 **Eval → On each Source** 下。

把它的模块和测试加入 [007 Architecture](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/007-architecture.md) 的模块表与测试表。`tests/docs.spec.ts` 检查两个索引都完整。

### 11. 测试

参照 `tests/sources.spec.ts` 的模式创建 `tests/webhook.spec.ts`：临时目录中的真实 Store、带 `HealthBoard` 的 `SourceRegistry`、带替身端口的 Engine，以及来自 `sourceContextOf` 的 `SourceContext`。

通过监视 `Commands.run` 来 mock CLI 调用。也要监视 `withSignal`，因为它通常会返回一个新的 `Commands` 实例。

```ts
function host(overrides: Partial<SourceContextDeps> = {}) {
  const store = new Store(join(mkdtempSync(join(tmpdir(), 'webhook-')), 'db.sqlite'))
  store.saveSettings(SettingsSchema.parse({
    sources: { webhook: { enabled: true, config: { conversations: [{ id: 'ops', listen: 'mentions' }] } } },
    policy: { sources: { webhook: { allowed: [{ id: 'alice' }] } } },
  }))
  // The registry claims the kind's health entries on the board, where the test reads them.
  const board = new HealthBoard()
  const sources = new SourceRegistry(() => store.settings(), board)
  sources.register(webhookKind)
  const engine = new Engine({ repo: store, scope: sources, policy: () => settingsPolicy(store.settings(), sources),
    assessor: { request: vi.fn() }, executor: { start: vi.fn(), deliver: vi.fn(), stop: vi.fn() },
    outbox: { send: vi.fn(), status: () => undefined, withdraw: vi.fn() } })
  const commands = new Commands(() => testDeployment(), {}, new AbortController().signal)
  const receive = vi.fn((trigger: Trigger) => { const result = engine.receive(trigger); engine.evaluateDue(); return result })
  // The Source's own notices go to the outbox, which keeps their receipts and sends nothing here.
  const deps: SourceContextDeps = { store, engine, outbox: { send: message => { store.receipts.add(message) } }, commands, sources,
    deployment: testDeployment(), ready: Promise.resolve(), configured: () => true, receive, ...overrides }
  return { ...deps, store, engine, commands, receive, health: board.all, ctx: sourceContextOf(deps, webhookKind) }
}
/** The queue as `hookq` answers it. */
function queue(h: ReturnType<typeof host>, answer: () => unknown) {
  vi.spyOn(h.commands, 'withSignal').mockReturnValue(h.commands)
  return vi.spyOn(h.commands, 'run').mockImplementation(async () => JSON.stringify(answer()))
}

it('takes in what the queue holds after the cursor, once, and moves the cursor after it', async () => {
  const h = host()
  queue(h, () => ({ me: 'agent', items: [message('m1'), { id: 'broken' }, message('m2', { conversation: 'elsewhere' })], next: 3 }))
  expect(await pollQueue(h.ctx, new AbortController().signal)).toEqual({ read: 3, unreadable: 1 })
  expect(await h.receive.mock.results[0]!.value).toBe('stored')
  expect(await h.receive.mock.results[1]!.value).toBe('filtered')
  expect(h.store.get(KV.webhook.cursor)).toBe(3)
  // An allowed sender who mentions the agent makes an explicit request.
  expect(h.engine.candidate(key('webhook', 'm1'))?.strength).toBe('explicit')
  await pollQueue(h.ctx, new AbortController().signal)
  expect(await h.receive.mock.results[2]!.value).toBe('duplicate')
  h.store.close()
})
```

`message(id, fields)` 构建一个队列条目。至少覆盖：

- 翻译：稳定的 id、Thread、actor、`human` 和 `addressed`，以及智能体自己的消息不产生 Trigger；
- 一轮：Trigger 只存一次，一个在范围外被 `filtered`，游标在它们之后推进，允许的发送者的点名被评估为 `explicit`；
- 被提前中断的一轮，它保持游标不变；
- `send`：`sent`、仅对 410 返回 `gone`、对其他失败抛出，CLI 的错误由 `commandError` 构建；
- Thread 上下文：一页的消息和下一页的游标，如 `tests/registry.spec.ts` 通过 `SourceRegistry.threadContext` 读取某个类型的 Thread 那样；
- 插件：`apply` 注册类型并在 setup 等待期间报告 `setupPending`，其 disposer 注销类型，逃出循环的失败成为 Source 的健康状态而不是未处理的 rejection；
- Policy 中 Source 的部分及其准入行，如 `tests/registry.spec.ts` 和 `tests/policy.spec.ts` 检查 Feishu Source 那样。

### 检查清单

1. 映射 Trigger、Thread、actor、Channel 地址和接收范围。
2. 编写类型：`schema`、`fields`、`health`，如果 setup 会推导出任何值，再加 `facts`。
3. 用稳定的 id 把事件翻译成 Trigger，并丢弃智能体自己的消息。
4. 在 `scope` 中只根据 `meta` 决定 Source 接收什么。
5. 给它一个 Channel，其 `send` 对每条消息只投递一次，且仅当对话永远无法收到时才返回 `gone`。
6. 如果它能读取 Thread，就给评估提供其 Thread 上下文。
7. 给它 Policy 的一部分，包含 `allowed` 和准入行。
8. 注册它的执行环境变量。
9. 编写插件入口和一个循环：等待 setup、跟随开关、在 `receive` 之后推进游标、逐条目保留错误、报告健康状态并在中止时停止；在 `KV` 中命名游标。
10. 添加构建入口、导出和 `cordis.patch.yml` 的 insert，并在 007 的表中列出模块及其测试。
11. 像 `tests/sources.spec.ts` 测试其他 Source 那样测试它。
