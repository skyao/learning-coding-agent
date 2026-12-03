---
title: "在 Cloudflare 上运行 Pi Durable"
linkTitle: "Durable on Cloudflare"
date: 2026-10-16
originalTitle: "Pi Durable on Cloudflare"
sourceUrl: "https://earendil.com/posts/pi-durable-on-cloudflare/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [运行环境, 产品形态]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil Engineering」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。原文存为 original.md。已翻译。

**内容摘要**：文章演示用 Pi Durable 在 Cloudflare Durable Objects 上构建多人聊天智能体：每个会话对应一个以 SQLite 存储的 Durable Object，可在空闲时休眠、由 alarm 唤醒。内容包括：用 `openDurableObjectSqliteStorage(ctx.storage)` 打开存储，并用 Pi Durable 的一致性测试套件（conformance suite）验证自定义后端；构造函数中用 `blockConcurrencyWhile` 初始化 harness；同一会话内可创建独立对话或从已提交条目分叉，用 request ID 回执避免重复创建；通过 `watchEvents` 向客户端推送原子快照和后续事件；休眠后按保存的 WebSocket 附件重开事件流，并把 Pi 任务的截止时间映射到 Durable Object 唯一的 alarm（至少一次语义，处理需幂等）；`search_history` 工具委托给一个拥有独立对话、可重放的子智能体，只搜索其他对话。本地运行需要 Node.js 22.19 以上、pnpm 11 和 OpenAI API key，示例明确没有身份验证。

**保留理由**：这是 Pi Durable 的第一个完整部署案例，展示存储适配、休眠恢复、alarm 映射和子智能体的具体写法，补足公告里只讲概念的部分。

---

许多 AI 智能体响应用户请求或其他外部事件，完成工作后就长时间空闲。让机器全天候运行会浪费算力，并很快变得昂贵。

Pi Durable 是一个为长期运行的智能体设计的 harness。请阅读[公告](https://earendil.com/posts/pi-durable/)，它详细解释了其概念和存储模型。而 Cloudflare Durable Objects 提供了一种有状态对象，它在空闲时关闭，在有请求、WebSocket 消息或 alarm 到达时重新启动。

本文将构建一个聊天智能体：它把每个会话存储在各自的 Durable Object 中，每个会话管理多个对话，能在休眠后存活，为计划任务唤醒，并使用子智能体跨对话搜索。

界面我们会走 90 年代风格，但要做成多人模式，因为现在是 2026 年：多个参与者连接到同一个聊天会话。

[视频：多人演示](https://earendil.com/static/posts/pi-durable-on-cloudflare/multiplayer.mp4)

用 Pi Durable 构建的多人聊天智能体。对话事件和应用定义的在线状态更新共用同一组 WebSocket。

## 每个 Durable Object 一个 Pi 会话
一个 Pi Durable harness 的作用域是一个会话。这自然映射到由会话 ID 寻址的一个 Durable Object 实例。其 SQLite 支持的存储持久化会话数据，Durable Object 可以在空闲时休眠，其 alarm 可以为待处理工作唤醒它。

```
React client
    │ PartySocket
    ▼
Worker
    │ route by session ID
    ▼
SQLite-backed Durable Object instance
    ├── Hibernatable WebSockets
    ├── embedded SQLite database
    │       └── conversations and tasks
    └── Pi Durable Harness ──▶ Model provider
```

Worker 创建一个会话 ID，并返回一个可共享的 URL，客户端通过 WebSocket 连接到它。打开同一会话 URL 的每个人都会到达同一个对象。不同的会话 ID 寻址不同的对象，状态相互隔离。

## 把 Pi 会话数据持久化到 Durable Object 存储
Pi Durable 不对会话存储位置做任何假设。如果内置的内存、JSONL 或 SQLite 支持不完全符合你的需要，你可以自带存储后端。SQLite 实现定义了一个运行时中立的异步数据库接口，包含一个 Node.js 适配器，以及一个通过 `ctx.storage.sql` 使用同步存储 `SqlStorage` API 的 Cloudflare Durable Objects 适配器。

```
await openDurableObjectSqliteStorage(ctx.storage)
```

如果你的实现需要自己编写 SQLite 适配器或使用不同的存储后端，请用 Pi Durable 的一致性测试套件（conformance suite）检查其行为是否正确。它适用于任何兼容 Vitest 或 Jest 的测试运行器。对 Durable Object，请配合 [Cloudflare Workers Vitest 集成](https://developers.cloudflare.com/workers/testing/vitest-integration/) 使用：

```
registerStorageConformance(
  { describe, expect, it },
  "Cloudflare Durable Object SQLite",
  async (use) => {
    const stub = env.SESSIONS.get(env.SESSIONS.newUniqueId());
    await runInDurableObject(stub, async (_instance, state) => {
      await use(await openDurableObjectSqliteStorage(state.storage));
    });
  },
);
```

## 在 Durable Object 启动时打开 Pi
harness 随 `Session` Durable Object 一起初始化。Cloudflare 在对象每次启动时都会运行构造函数：首次创建时，以及休眠或被驱逐后、有请求、alarm 或 WebSocket 消息到达时。所有事件都会保留到初始化完成。

```
export class Session extends DurableObject<Env> {
  #harness!: Harness;

  constructor(ctx: DurableObjectState, env: Env) {
    super(ctx, env);
    void ctx.blockConcurrencyWhile(() => this.#initialize());
  }

  async #initialize(): Promise<void> {
    const storage = await openDurableObjectSqliteStorage(this.ctx.storage);
    const chatOptions = createChatHarnessOptions((timestamp) =>
      this.#setAlarmNoLaterThan(timestamp),
    );
    const harness = await Harness.open(
      storage,
      {
        ...chatOptions,
        onReport: (error) => reportError("Harness background task failed",
 error),
      },
      BACKGROUND_CONTEXT,
    );

    // A storage error closes the harness. Reset the object so the next event reopens it.
    void harness.closed.then((end) => {
      if (end.reason === "failed") this.ctx.abort("Harness failed");
    });

    try {
      this.#harness = harness;
      await this.#restoreEventStreams();
      await this.#refreshAlarm();
    } catch (error) {
      await harness.close(BACKGROUND_CONTEXT);
      throw error;
    }
  }
}
```

这是 harness 的最小集成。完整实现还会向客户端流式推送实时任务活动，并在创建子智能体对话时通知它们。

## 在一个共享会话中运行多个对话
会话是持久化边界，但它不是一份巨大的对话记录。聊天参与者可以在同一会话内创建独立对话，或从已提交的用户或助手条目分叉。

[视频：对话分叉演示](https://earendil.com/static/posts/pi-durable-on-cloudflare/fork.mp4)

一个会话可以包含相互独立的对话和分叉，它们共享截至所选消息的历史。

为避免重复创建（例如在 WebSocket 连接断开之后），harness 会在创建对话的同一次提交中存储一个带 request ID 的回执：

```
const conversationId = await this.#harness.commit(async (tx) => {
  const doc = await tx.doc(ConversationCommandReceipts, requestId, null);
  if (doc.receipt !== undefined) return doc.receipt.conversationId;

  const conversation = await tx.createConversation({ ownership: { kind: "ownerless" } });
  doc.receipt = { command: "conversation.create", conversationId: conversation.id };
  return conversation.id;
}, BACKGROUND_CONTEXT);
```

创建分叉类似，只是它会接收父对话截至所选条目的历史：

```
const fork = await tx.forkConversation(parentConversationId, entryId, {
  ownership: { kind: "ownerless" },
});
```

当聊天参与者发送消息时，会话会用其显示名标注该消息，并作为后续提示词提交。

```
const conversation = await this.#harness.conversation(conversationId, BACKGROUND_CONTEXT);
await conversation?.submit(
  {
    type: "input",
    content: attributedPrompt(username, content),
    requestId,
    whenBusy: "followUp",
  },
  BACKGROUND_CONTEXT,
);
```

如果多人同时发送消息，而模型或工具正在运行，这些消息会进入 Pi 的持久化收件箱，并按顺序得到回答。

### 流式传输持久化对话状态
对每个已连接的客户端，会话会为所选对话打开 Pi 的事件流。流以一个原子快照开始，然后发出已提交对话记录变更、流式输出、工具、压缩、重置和收件箱变更的事件。

```
const stream = await watchEvents(
  this.#harness,
  conversationId,
  BACKGROUND_CONTEXT,
);

socket.serializeAttachment({ username, conversationId });
socket.send(JSON.stringify({
  type: "conversation.events",
  conversationId,
  events: [stream.snapshot],
}));

stream.start((events) => {
  socket.send(JSON.stringify({
    type: "conversation.events",
    conversationId,
    events,
  }));
});
```

React 客户端用这些事件更新其当前所选对话的状态，并使用单独的会话快照填充侧边栏。

## 休眠后恢复，为工作唤醒
持久化消息只是持久性的一部分。应用还必须重建实时视图、恢复被中断的 Pi 任务，并在未来的截止时间唤醒。

对象休眠时，Cloudflare 保持 WebSocket 打开。每个 socket 存储参与者的名字和所选对话，因此当对象醒来时，它会重新打开匹配的 Pi 事件流。如果连接断开，客户端会以相同的 request ID 重发服务器尚未确认的任何内容，因此不会有东西运行两次。

恢复实时视图后，会话会检查持久化的任务集。未来的截止时间会被投射到 Durable Object 的 alarm 上。对于可以立即运行的任务，`waitForTask()` 启用 Pi 的调度器并监视其完成，之后会话重新计算下一次 alarm。

### 把 Pi 的截止时间映射到 Durable Object 的 alarm
这个智能体被赋予一个 `schedule` 工具，让它稍后行动，例如几分钟后检查天气。在幕后，这会被转换成一个持久化的 Pi 任务，休眠到任务截止时间。

[视频：计划任务演示](https://earendil.com/static/posts/pi-durable-on-cloudflare/schedule.mp4)

计划指令会被持久化，之后通过 Durable Object 的 alarm 恢复。

Pi 可以跟踪任意数量的截止时间，但一个 Durable Object 只有一个 alarm。如果新计划任务的截止时间更早，它会把 alarm 提前。对象每次醒来，都会根据 Pi 的任务重建 alarm。仍在进行中的工作会得到一个短恢复 alarm，这样被驱逐的对象会回来完成它：

```
override async alarm(): Promise<void> {
  await this.#refreshAlarm();
}

#refreshAlarm(): Promise<void> {
  return this.#serializeAlarmUpdate(async () => {
    const { tasks } = await this.#harness.inspect(BACKGROUND_CONTEXT);
    const now = Date.now();
    let nextAlarm: number | undefined;
    const tasksToResume: TaskId[] = [];

    for (const task of tasks) {
      if (task.state.kind === "blocked") continue;
      const scheduled = scheduledDeadline(task);
      const waitsForFuture =
        scheduled !== undefined && scheduled > now && !task.record.abortRequested;
      const deadline = waitsForFuture ? scheduled : now + RECOVERY_ALARM_DELAY_MS;
      nextAlarm = nextAlarm === undefined ? deadline : Math.min(nextAlarm, deadline);
      if (!waitsForFuture) tasksToResume.push(task.record.id);
    }

    await this.#replaceAlarm(nextAlarm);
    // waitForTask starts the scheduler, so persist its recovery alarm first.
    for (const taskId of tasksToResume) this.#refreshAlarmWhenTaskSettles(taskId);
  });
}
```

由于 alarm 是至少一次执行，处理程序必须是幂等的。`#refreshAlarm()` 会从存储的任务重新计算一切，而稳定的 schedule request ID 会防止指令被提交两次。

## 用持久化子智能体搜索对话历史
当一个会话中有多个对话时，参与者可能会问及所选对话上下文之外的内容。`search_history` 工具不是把每一份对话记录都载入父对话，而是把检索委托给子智能体。在 Pi Durable 中，子智能体是一个由创建它的工具任务所拥有的普通对话。

它搜索顶层对话中的用户和助手消息，包括发起搜索的对话中更早的消息。它不能搜索自己的对话或先前搜索创建的消息，从而防止生成的搜索结果成为未来搜索的证据。

```
Parent conversation
    │ search_history(question)
    ▼
Durable tool task
    │ owns
    ▼
Child conversation
    │ search_conversations
    ▼
Final answer returned to parent
```

[视频：对话搜索演示](https://earendil.com/static/posts/pi-durable-on-cloudflare/search.mp4)

子智能体获得自己的对话，并在会话内搜索所有其他对话。

该工具被标记为可重放安全（replay-safe），因此如果 Durable Object 在调用中途被驱逐，Pi 会在下次启动时重新运行它，而不是报告为中断：

```
const childId = await api.commit(async (tx) => {
  // Reuse the original child if this tool task is replayed.
  const existing = (
    await tx.scanConversations(
      { ownerTaskId: api.taskId },
      1,
    )
  ).items[0];

  if (existing !== undefined) return existing.id;

  const child = await tx.createConversation({
    ownership: {
      kind: "task",
      taskId: api.taskId,
    },
  });

  await configure(tx, child.id, {
    extensions: [conversationSearchExtension],
    tools: [searchConversationsTool],
  });

  return child.id;
}, context);

// Let the interface link from the parent tool call to its subagent.
await api.details({ conversationId: childId }, context);

const child = await api.conversation(childId, context);
if (child === undefined) {
  throw new Error(`Search conversation ${childId} is missing`);
}

const submission = await child.submit(
  {
    type: "input",
    content:
      `Answer this question using search_conversations: ${question}\n\n` +
      "Try a few relevant terms. Reply briefly, cite conversation IDs, " +
      "and say so if nothing relevant was found.",
    requestId: `search-history:${api.taskId}`,
  },
  context,
);

const settled = await submission.wait(context);
if (settled.status !== "done" || settled.type !== "input") {
  throw new Error(`History search did not answer: ${settled.status}`);
}

const answer = await api.commit(
  (tx) => tx.entry(AssistantEntry, settled.answer),
  context,
);

return {
  output: [{
    type: "text",
    text: messageText(answer?.model?.[0]),
  }],
  details: { conversationId: childId },
};
```

所有权赋予子对话一个持久身份。如果工具被中断并重放，它会找到原始任务创建的对话并继续。

在这个示例实现中，`search_conversations` 工具——唯一交给子智能体的工具——有意使用简单的子串搜索。原始匹配结果和中间工具调用都隔离在子智能体对话中。父对话只收到最终答案。

## 本地运行
你需要 Node.js 22.19 或更新版本、pnpm 11，以及一个 OpenAI API key。克隆示例仓库，安装依赖，并复制示例环境文件：

```
git clone https://github.com/earendil-works/pi-durable-cloudflare.git
cd pi-durable-cloudflare
pnpm install
cp .dev.vars.example .dev.vars
OPENAI_API_KEY=your-key
pnpm dev
```

创建一个会话，在第二个浏览器中打开其 URL，然后试试这个序列：

1. 在第一个对话中，说：「我们决定用 PostgreSQL 作为事件存储。」
2. 创建另一个对话。
3. 问：「我们关于事件存储决定了什么？」
4. 从侧边栏打开搜索子智能体，检查它的搜索。
5. 让智能体两分钟后检查天气，然后关闭浏览器，在截止时间之后回来。

注意，该演示有意不设身份验证。

## 用 Pi Durable 构建
这个示例刻意做得很小，但它展示了 Pi Durable 的关键能力：持久化会话、可插拔存储、长时间运行与计划工作，以及子智能体。

开始用 Pi Durable 构建你的智能体吧。我们很想听听你的想法以及你如何使用它。

- [示例仓库](https://github.com/earendil-works/pi-durable-cloudflare)
- [推出 Pi Durable](https://earendil.com/posts/pi-durable/)
- [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/)
- [Durable Object alarm](https://developers.cloudflare.com/durable-objects/api/alarms/)
- [WebSocket 休眠](https://developers.cloudflare.com/durable-objects/best-practices/websockets/)
