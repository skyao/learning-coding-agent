---
title: "Pi Durable"
linkTitle: "Pi Durable"
date: 2026-10-01
originalTitle: "Pi Durable"
sourceUrl: "https://earendil.com/posts/pi-durable/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [发布, 运行环境, 多智能体]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil Engineering」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。页面中的终端回放组件由脚本渲染，改为指向回放数据文件的占位行，章节说明照录。原文存为 original.md。已翻译。

**内容摘要**：Pi Durable 是随 Pi 1.0 发布的实验性包，定位为可运行在任何有 JavaScript 运行时之处、可长时间运行、能经受崩溃并可多人共同操控的 harness 框架，不取代 Pi 编码智能体，与其共享 pi-ai 以及极简和可改造的原则。文章把 harness 定义为存储加并行运行多个对话的机制；全部源码（不含测试）约 15,000 行，约 150,000 tokens（GPT）或 250,000（Claude），存储后端占 3,000 行。其特性包括：内置 memory、SQLite、JSONL 存储；每一步是先存检查点的任务，崩溃后从检查点继续，`requestId` 使提交恰好一次；一个 harness 并发运行多个可分叉对话；扩展由系统提示段、工具、钩子和任务组成；压缩是与对话并行的后台任务，`reset()` 可交接到新上下文；应用状态存为与记录同一原子提交的文档；运行中可替换扩展；多个客户端可同时观看和操控。FAQ 称先用 TypeScript 因为最容易起步，不排除以后移植到 Rust。

**保留理由**：Pi Durable 的设计原理与取舍的完整一手说明（崩溃恢复语义、任务所有权树、与 Pi 编码智能体的关系），已收资料其他资料只一句带过。

---

今天，Earendil 和 Pi 社区[发布了 Pi 1.0](https://earendil.com/posts/pi-1-0/)。这体现了我们的信念：经过无数小时的加固、维护和积极开发，Pi 如今已是一个扎实的基础，可以在这之上构建。Pi 也在继续演进。与 Pi 1.0 一同，我们还发布了一个实验性的新包，名为 Pi Durable。Pi Durable 专为可运行在任何地方、可长时间运行、持久且可改造的智能体而打造。我们希望你也加入这场乐趣，帮我们把它做成有史以来最好的持久化 harness。

## 为什么要有 Pi Durable？

Pi 这个编码智能体是为运行在你的（远程）机器上、终端里、由一个人驱动而构建的。如果进程死了，你看看发生了什么，然后叫它继续。这是 Pi 1.0 专注并擅长的事，而且这一点不会改变。

在 Earendil，我们希望把这项技术带给每个人，以最适合他们需求的形式。为此，我们需要一个能运行在任何地方、可以从不同界面访问、支持无限长的对话、能经受灾难性的内部与外部故障、并让多个人操控同一批智能体的 harness。

Pi Durable 就是那个 harness。它不取代 Pi 编码智能体。它是一个用于构建任何智能体应用的框架，编码智能体也包括在内。它不仅与 Pi 编码智能体共享代码（如 pi-ai），也共享它的原则：极简与可改造。

它还让我们能在这个领域探索各种设计，而不打扰 Pi 编码智能体。我们在 Pi Durable 上构建智能体应用时学到的经验，一旦证明有价值，就会回流到 Pi 编码智能体。

## 什么是 harness？

每个人对 harness 都有自己的定义。我们[之前写过这个话题](https://earendil.com/posts/what-is-a-harness/)，不过让我们重新介绍 Pi Durable 语境下 harness 的概念。

harness 是存储，加上并行运行一个或多个大语言模型对话所需的机制。它提供那些模型所调用的工具，以及工具运行所在的执行环境。

对话（conversation）是你与智能体之间的一次交互，记录为一份对话记录（transcript）。智能体是大语言模型连同它的设置（例如思考层级）以及它能调用的工具。

工具通过执行环境完成工作，执行环境可以是你的笔记本电脑、一台远程 VM，或一个内存中的沙箱。智能体拿到哪些工具、哪个执行环境，由每个对话自行决定。

harness 运行的一切，从调用模型到执行工具，都是一个任务（task）。

和 Pi 里的一切一样，Pi Durable 的构建方式让你的智能体能理解它。全部源码（不含测试）约 15,000 行，用 GPT 计约 150,000 tokens，用 Claude 计约 250,000 tokens。这是最坏情况。要在 Pi Durable 上构建，你的智能体很少需要全部代码；仅存储后端就有 3,000 行，通常可以跳过。

现在让我们带你简单游览一下 Pi Durable，说明我们构建了什么，以及为什么构建它。

## 可在任何地方长时间运行

我们希望智能体能长时间运行，并且能运行在任何地方；这里的「任何地方」目前指任何有 JavaScript 运行时的地方。

在 Pi Durable 中，harness 打开在一个存储后端之上。Pi Durable 自带 memory、SQLite 和 JSONL 存储，另有一套一致性测试套件和基准测试，供你自己的后端使用。SQLite 和 JSONL 存储的代码不使用 Node API，因此只需一个小适配器，它就能运行在 Bun 上，或运行在 Cloudflare Durable Object 内。存储接口很小，容易基于你手头的任何东西实现，比如一个键值存储或 Postgres。同一时间由一个进程拥有一个存储，其他客户端附着到那个进程。

在 SQLite 上，harness 只在内存中保留工作集：活动的记录、进行中的任务和待处理的提交。其余一切都留在磁盘上，直到需要时才读取。活动记录天然受模型上下文窗口的限制，因为压缩（compaction）会在旧消息溢出之前把它们摘要掉。因此，即便是含数万条消息的对话，也能舒适地装进内存。

需要文件或 shell 的工具从执行环境获得它们。Pi Durable 自带一个 Node 执行环境，让工具能访问你的本地文件。与存储一样，执行环境的接口也很小、很容易实现，因此你也可以把远程执行环境暴露给你的工具。这样 harness 可以运行在一台机器上，而它的工具运行在另一台上。你的 `env` 函数为每次工具调用构建执行环境，依据是对话的工作目录，所以每个对话都能在不同的地方运行。

```
import { BACKGROUND_CONTEXT } from "@earendil-works/chord/context";
import { createModels } from "@earendil-works/pi-ai/models";
import { openaiProvider } from "@earendil-works/pi-ai/providers/openai";
import { createRegistry, Harness } from "@earendil-works/pi-durable";
import { NodeExecutionEnv } from "@earendil-works/pi-durable/env/node";
import {
    openNodeSqliteStorage,
} from "@earendil-works/pi-durable/storage/sqlite/node";
import { CodingTools } from "@earendil-works/pi-durable/tools";

const context = BACKGROUND_CONTEXT; // every call takes a context for cancellation
const models = createModels();
models.setProvider(openaiProvider());

const registry = createRegistry();
registry.install(CodingTools); // read, write, edit, bash

const env = ({ cwd }: { cwd?: string }) =>
    new NodeExecutionEnv({ cwd: cwd ?? process.cwd() });
const harness = await Harness.open(
    await openNodeSqliteStorage("./agent.sqlite"),
    { models, registry, env },
    context,
);
// The root conversation: created on first use, and the same one after every
// restart.
const root = await harness.root(context, {
    agent: {
        model: { provider: "openai", modelId: "gpt-6.1-sol" },
        cwd: "/work/repo",
    },
});
```

## 经受崩溃

我们希望智能体能经受自己的进程死亡——无论是笔记本休眠、容器被重新部署，还是机器内存耗尽——并从上次中断的地方继续。

在 Pi Durable 中，一次运行的每一步都是一个任务，任务在继续前进之前先存储一个检查点（checkpoint）。如果进程死了，新进程打开同一个存储，找到未完成的任务，并让每个任务从它最后的检查点继续。被切断的模型请求会再次发送；部分回答留在记录中，标记为已中止。被切断的工具调用如果重跑是安全的就重跑；否则告知模型该调用被中断了。Pi Durable 没有内置的子智能体，但用几行代码就能构建，如下面的 triage 工具所示。子智能体运行在自己的对话中，因此也会从上次中断的地方继续；一个可以安全重跑的子智能体工具会再次找到它的子智能体，并等待它的答案。排队中的消息仍然在队列里。`requestId` 让一次提交恰好执行一次，因此崩溃后重试的客户端会拿回原本的提交，而不是被问两次。

```
const job = {
    type: "input",
    content: "Fix the flaky login test",
    requestId: "job-42",
} as const;
await root.submit(job, context);
// The process dies here, in the middle of a tool call.

// A new process opens the same storage.
const harness = await Harness.open(
    await openNodeSqliteStorage("./agent.sqlite"),
    { models, registry, env },
    context,
);
harness.resume(); // continue the interrupted run
const root = await harness.root(context);
// the same submission, answered
const settled = await (await root.submit(job, context)).wait(context);
```

## 同时运行多个对话

我们希望一个 harness 能同时运行多个对话，不让一个阻塞另一个。

在 Pi Durable 中，一个 harness 并发运行你需要的任意多个对话，全部享有相同的保证。一个对话可以全新开始，也可以在记录的任意位置分叉（fork）另一个对话，并看到父对话截至该点的历史，而无需复制它。

想想一个 Slack 频道，你的智能体在那里回答任何人的提及。然后有人开了一个话题串（thread）。频道可以是一个对话，话题串则是它在被回复的那条消息处的分叉。两者同时运行，互不阻塞。

```
const channel = await harness.root(context);
const question = await channel.submit(
    { type: "input", content: "@agent why did the deploy fail?" },
    context,
);
const answered = await question.wait(context);

// Someone replies to the agent's answer in a thread. Every conversation names
// its owner, which decides what an abort reaches (more on that under Tasks).
// The thread has none.
const thread = await channel.fork(
    answered.answer!,
    { ownership: { kind: "ownerless" } },
    context,
);

// Both conversations work at the same time.
const inThread = await thread.submit(
    { type: "input", content: "@agent can we roll it back?" },
    context,
);
const inChannel = await channel.submit(
    { type: "input", content: "@agent who is on call today?" },
    context,
);
await Promise.all([inThread.wait(context), inChannel.wait(context)]);
```

每个对话还存储自己的智能体：模型、思考层级、选中的扩展以及其中哪些工具处于活动状态、额外指令，以及它执行环境中的工作目录。主智能体旁边的一个审阅者可以使用更便宜的模型、只读工具和它自己的检出目录。

## 扩展

我们希望智能体能做的一切都是可插拔的，而每一个插进来的部件都参与持久性。

在 Pi Durable 中，扩展（extension）是一个具名捆绑，包含系统提示段、工具、钩子和任务。应用在注册表（registry）中安装扩展。每个对话选择它使用哪些扩展和工具，并且只存储它们的名字。

### 系统提示段

系统提示在每次请求之前由该对话各扩展的段重建，因此改变了的段会被下一次请求取到。Pi Durable 在记录中变化发生的那个位置记下变化的内容，因此重启或分叉看到的正是模型当时看到的内容。在支持对话中途更改系统提示和工具的模型上，只发送变化的部分，因此提示缓存保持有效。

```
import { defineExtension, section } from "@earendil-works/pi-durable";

const ProjectContext = defineExtension({
    name: "project-context",
    sections: [
        // Read from the conversation's execution environment. The files can be
        // loaded and watched in the background; every request renders the
        // latest state.
        section("agents_md", (input) => agentsMd.latest(input.env)),
        section("skills", (input) => skills.latest(input.env)),
    ],
});
```

### 工具

每次工具调用都作为它自己的持久任务运行，它的意图在运行之前就被存储。崩溃之后，工具只有在声明重跑安全时才重跑。否则告知模型该调用被中断，并附上截至当时已存储的输出，由模型决定怎么办。每个对话也可以拿到自己的工具集，比如前面那个 Slack 话题串，它可以搜索但不能部署。

```
import { Type } from "@earendil-works/pi-ai";
import { defineTool } from "@earendil-works/pi-durable";

const searchIssues = defineTool({
    name: "search_issues",
    description: "Search the issue tracker",
    parameters: Type.Object({ query: Type.String() }),
    replay: "safe", // only reads, so a rerun after a crash is fine
    execute: async (args, api) => {
        // streamed to every client watching
        api.output(`searching for ${args.query}\n`);
        return {
            content: [{ type: "text", text: await tracker.search(args.query) }],
        };
    },
});

const deploy = defineTool({
    name: "deploy",
    description: "Deploy a version to production",
    parameters: Type.Object({ version: Type.String() }),
    // No replay: a deploy interrupted by a crash is reported to the model,
    // never repeated.
    execute: async (args) => ({
        content: [{ type: "text", text: await ci.deploy(args.version) }],
    }),
});

registry.install(defineExtension({ name: "ops", tools: [searchIssues, deploy] }));

// The thread may search, but not deploy.
await thread.configure({ tools: { remove: [deploy] } }, context);
```

一个工具会拿到本次调用的 harness API：它可以提交（commit）条目和文档、启动任务和对话，并与其他对话交谈。这使得子智能体只需要几行代码。一个工具创建一个它拥有的对话，给它一个更小的模型和自己的指令，然后等待它的答案。子智能体和任何其他对话一样，因此能经受崩溃、计算自己的开销，UI 可以在该调用之下显示它。

```
import type { AssistantMessage } from "@earendil-works/pi-ai";
import { AssistantEntry, configure } from "@earendil-works/pi-durable";

const triage = defineTool({
    name: "triage",
    description: "Label an incoming issue as bug, feature, or question",
    parameters: Type.Object({ issue: Type.String() }),
    // a rerun after a crash finds the same subagent and the same submission
    replay: "safe",
    execute: async (args, api, context) => {
        const child = await api.commit(async (tx) => {
            const existing = (
                await tx.scanConversations({ ownerTaskId: api.taskId }, 1)
            ).items[0];
            if (existing !== undefined) return existing.id;
            // Owned by this call, so aborting the call aborts the subagent.
            const created = await tx.createConversation({
                ownership: { kind: "task", taskId: api.taskId },
            });
            // It starts as a copy of this conversation's agent. Make it a small
            // model without tools.
            await configure(tx, created.id, {
                model: { provider: "openai", modelId: "gpt-6-luna" },
                tools: [],
                instructions: "Answer with one word: bug, feature, or question.",
            });
            return created.id;
        }, context);
        // lets a UI show the subagent under the call
        await api.details({ conversationId: child }, context);
        const subagent = await api.conversation(child, context);
        const request = {
            type: "input",
            content: args.issue,
            requestId: `triage:${api.taskId}`,
        } as const;
        const settled = await (
            await subagent!.submit(request, context)
        ).wait(context);
        // The answer is an entry in the subagent's transcript. Read it and take
        // its text.
        const entry = await api.commit(
            (tx) => tx.entry(AssistantEntry, settled.answer!),
            context,
        );
        const message = entry?.model?.[0] as AssistantMessage;
        const text = message.content
            .flatMap((content) => (content.type === "text" ? [content.text] : []))
            .join("");
        return { content: [{ type: "text", text }] };
    },
});
```

扩展还可以改变其他扩展的工具。后一个扩展中同名的工具会替换前一个，例如一个在 Python virtualenv 里运行的 bash。wrap 会装饰胜出的那个工具，无论装饰它的扩展在何处被选中。

```
import { wrapTool } from "@earendil-works/pi-durable";
import { createBashTool } from "@earendil-works/pi-durable/tools";

// Times every bash call, whichever bash the conversation ends up with.
const Timing = defineExtension({
    name: "timing",
    wraps: [
        wrapTool(createBashTool(), (bash) => ({
            ...bash,
            execute: async (args, api, context) => {
                const start = Date.now();
                try {
                    return await bash.execute(args, api, context);
                } finally {
                    metrics.record("bash", Date.now() - start);
                }
            },
        })),
    ],
});
```

### 钩子

钩子（hook）让扩展介入任务，包括内置的生成模型响应、调用工具或执行压缩的任务。它们可以在请求发给模型之前改写请求，阻止或改写工具调用，替换结果，让一次运行继续，或自己写摘要。钩子在崩溃后可能再次运行，因此做决定的钩子会把决定存进 memo：一个随任务存储的小值，首次写入生效。

```
import { hook, ToolTask } from "@earendil-works/pi-durable";

const Approval = defineExtension({
    name: "approval",
    hooks: [
        hook(ToolTask, {
            beforeTool: async (call, api, context) => {
                if (call.name !== "deploy") return undefined;
                // After a restart, the hook finds the stored answer instead of
                // asking again.
                let approved = await api.memo<boolean>(
                    "approval:deploy",
                    context,
                );
                approved ??= await api.memo(
                    "approval:deploy",
                    await askInSlack(call),
                    context,
                );
                return approved
                    ? undefined
                    : { block: "Nobody approved the deploy." };
            },
        }),
    ],
});
```

多个扩展可以钩住同一件事。它们的钩子按对话选择扩展的顺序组成链运行，每个钩子定义它的链如何运行。`beforeTool` 沿链向下传递改写后的参数，第一次阻止即停止。`afterTool` 沿链向下传递结果。`onYield` 在第一个让运行继续的钩子处停止。像 `afterResponse` 这样的观察者总是让所有钩子都运行。抛异常的钩子会被报告，链继续，但在 `beforeTool` 中，抛异常会阻止该调用。

### 任务

harness 用内置任务运行对话：每个模型请求一个，每次工具调用一个，压缩一个。扩展带来自己的任务，并拿到同样的机制：每一步之后的检查点、能经受重启的定时器，以及等待其他任务。

一个把账单拆分到几张卡上的结账流程，会同时向每张卡扣款。如果一张卡被拒，其他付款会被中止并自行退款：

```
import { defineTask, type TaskId } from "@earendil-works/pi-durable";

const Payment = defineTask<{ card: string }, { phase: "charge" }, string>({
    name: "shop.payment",
    version: 1,
    initial: () => ({ phase: "charge" }),
    phases: {
        charge: async (task, runtime, context) => {
            // The key makes the charge idempotent: if a crash reruns this
            // phase, the card is only charged once.
            const charge = await bank.charge(
                task.input.card,
                `payment-${task.id}`,
            );
            await runtime.commit(
                () => ({
                    status: "terminal",
                    outcome: charge.ok
                        ? { status: "completed", result: charge.receipt }
                        : { status: "failed", error: { message: charge.error } },
                }),
                context,
            );
        },
    },
    // Another payment failed, or the checkout was cancelled: undo this one.
    abort: async (task, runtime, context) => {
        await bank.refund(`payment-${task.id}`);
        await runtime.commit(
            () => ({ status: "terminal", outcome: { status: "aborted" } }),
            context,
        );
    },
});

type CheckoutState =
    | { phase: "pay" }
    | { phase: "decide"; payments: TaskId<string>[] };
const Checkout = defineTask<{ cards: string[] }, CheckoutState, string>({
    name: "shop.checkout",
    version: 1,
    initial: () => ({ phase: "pay" }),
    phases: {
        pay: async (task, runtime, context) => {
            await runtime.commit(async (tx) => {
                const payments: TaskId<string>[] = [];
                for (const card of task.input.cards) {
                    payments.push(
                        await tx.createTask(Payment, { card }, {
                            ownership: { kind: "task", taskId: task.id },
                        }),
                    );
                }
                // Run no code until every payment is done. The first failed
                // payment aborts the others.
                return {
                    status: "waiting",
                    checkpoint: { phase: "decide", payments },
                    on: payments,
                    policy: "failFast",
                };
            }, context);
        },
        decide: async (task, runtime, context) => {
            const outcomes = await runtime.outcomes(
                task.state.checkpoint.payments,
                context,
            );
            const paid = outcomes.every(
                (outcome) => outcome.status === "completed",
            );
            await runtime.commit(
                () => ({
                    status: "terminal",
                    outcome: paid
                        ? { status: "completed", result: "Order placed." }
                        : {
                            status: "failed",
                            error: { message: "A payment failed." },
                        },
                }),
                context,
            );
        },
    },
    abort: (_task, runtime, context) =>
        runtime.commit(
            () => ({ status: "terminal", outcome: { status: "aborted" } }),
            context,
        ),
});

// The agent starts a checkout with a tool.
const checkout = defineTool({
    name: "checkout",
    description: "Pay for the cart, split across several cards",
    parameters: Type.Object({ cards: Type.Array(Type.String()) }),
    execute: async (args, api, context) => {
        // Owned by this call: aborting the call aborts the checkout and refunds
        // its payments.
        const owner = {
            ownership: { kind: "task", taskId: api.taskId },
        } as const;
        const id = await api.createTask(
            Checkout,
            { cards: args.cards },
            owner,
            context,
        );
        const { outcome } = (await api.waitForTask(id, context)).state;
        const text =
            outcome.status === "completed" ? outcome.result : outcome.status;
        return { content: [{ type: "text", text }] };
    },
});

registry.install(defineExtension({
    name: "shop",
    tools: [checkout],
    tasks: [Payment, Checkout],
}));
```

任务与对话构成一棵所有权树。中止一个任务会自底向上中止它所拥有的东西，因此每个任务先清理自己的副作用，而一个任务只有在它拥有的工作完成后才结束。子智能体是同样的模式：一个由启动它的那个工具调用所拥有的对话。

任务默认是前台的：它们是对话当前工作的一部分。只有它们完成了，对话才空闲；中止对话（例如用户按下 Esc）会中止它们以及它们拥有的一切。后台任务属于对话，但不属于它的当前工作。它运行时对话就进入空闲，一次普通的中止会放过它以及它拥有的一切。这适合一个应当比启动它的那个回合活得更久的子智能体，或一个明天触发的提醒。中止任务本身，或用 `{ background: true }` 中止对话，仍然会停止它。

```
// Part of the current work: Esc aborts it, and the conversation waits for it.
await api.createTask(
    Checkout,
    input,
    { ownership: { kind: "task", taskId: api.taskId } },
    context,
);

// Side work: the conversation goes idle while it runs, and Esc leaves it alone.
await api.createTask(
    Reminder,
    input,
    { ownership: { kind: "conversation" }, background: true },
    context,
);
```

## 压缩

我们希望长对话能一直进行下去，而不必让智能体停下来做摘要。

在 Pi Durable 中，压缩是一个和其他任务一样的任务，它在对话继续进行的同时运行。当上下文接近模型的限制时，一个后台压缩任务会摘要较旧的消息，摘要被放在下一个回合边界处。只有当接下来的请求否则就放不下时，对话才等待摘要。如果提供方仍以请求过长拒绝，harness 会压缩并重试一次。你也可以随时用自己的指令手动压缩。较旧的消息始终留在存储中。

```
const harness = await Harness.open(storage, {
    models,
    registry,
    settings: {
        compaction: {
            // past contextWindow - reserveTokens, the next request waits for a
            // summary
            reserveTokens: 16384,
            // this far before that, a summary starts in the background
            backgroundTokens: 32768,
        },
    },
}, context);

// Manual, also while the agent is working.
await root.compact("Keep the names of the failing tests", context);
```

`reset()` 更进一步：它开启一个新的上下文，可选择从一份交接说明（handoff note）开始，工具也可以通过返回 `control: { handoff }` 请求同样的效果。因为什么都不删除，第二个工具仍然可以搜索交接之前的一切。构建一个向自己交接、之后再查东西的智能体，需要的就这些。

```
const handoff = defineTool({
    name: "handoff",
    description:
        "Start over from a handoff note. " +
        "Older messages stay searchable with search_history.",
    parameters: Type.Object({ note: Type.String() }),
    execute: async (args, api, context) => {
        // Queued behind the handoff, so it starts the next run in the new
        // context.
        const self = await api.conversation(api.conversationId, context);
        await self!.submit(
            {
                type: "input",
                content: "Continue.",
                requestId: `handoff:${api.taskId}`,
            },
            context,
        );
        // Ends this run and starts a new context from the note, like
        // reset(note).
        return {
            content: [{ type: "text", text: "Handing off." }],
            control: { handoff: args.note },
        };
    },
});

const searchHistory = defineTool({
    name: "search_history",
    description: "Search older messages, including those before a handoff",
    parameters: Type.Object({ text: Type.String() }),
    replay: "safe",
    execute: async (args, api, context) => {
        // Tools read records through a transaction too. One that writes
        // nothing stores nothing.
        const page = await api.commit(
            (tx) => tx.scanEntries({ conversationId: api.conversationId }, 200),
            context,
        );
        const hits = page.items.filter((entry) =>
            JSON.stringify(entry.model ?? []).includes(args.text),
        );
        const text = hits.map((entry) => JSON.stringify(entry.model)).join("\n");
        return { content: [{ type: "text", text }] };
    },
});
```

## 持久的应用状态

我们希望构建在智能体之上的应用状态，像对话本身一样持久。

在 Pi Durable 中，应用状态（例如待办清单、计划、工单，或对话运行所在的沙箱）存放在文档（document）里。文档是带类型的 JSON，存储在记录旁边，并在同一批原子提交中更改，因此状态永远不会与产生它的记录不一致。每个文档说明分叉从什么开始：父文档在分叉点的值、它的当前值，或一个全新的值。

```
import { defineDoc } from "@earendil-works/pi-durable";

const Todos = defineDoc<{ items: string[] }>({
    kind: "app.todos",
    version: 1,
    scope: "conversation",
    history: "rewindable",
    fork: "asOf", // a fork starts with the todos its parent had at the fork entry
    initial: () => ({ items: [] }),
});

const Todo = defineExtension({
    name: "todo",
    tools: [
        defineTool({
            name: "todo",
            description: "Add an item to your todo list",
            parameters: Type.Object({ item: Type.String() }),
            execute: async (args, api, context) => {
                await api.commit(async (tx) => {
                    const todos = await tx.doc(Todos, api.conversationId);
                    todos.items.push(args.item);
                }, context);
                const text = `Added ${args.item}`;
                return { content: [{ type: "text", text }] };
            },
        }),
    ],
    // The model sees the list before every request.
    sections: [
        section("todos", async (input, context) => {
            const todos = await input.read.snapshot(
                Todos,
                input.conversationId,
                context,
            );
            return todos?.items.join("\n") || undefined;
        }),
    ],
});

// A UI subscribes to the committed value.
const todos = await harness.documentState(Todos, channel.id, context);
todos?.subscribe((value) => renderTodos(value?.items ?? []));
```

## 可改造

我们希望更改运行中的智能体的代码，而不停止它。

在 Pi Durable 中，注册表可以在对话运行时更改。以已安装的名字安装一个扩展，会一步替换掉它。已经在运行的工具调用用它启动时的代码跑完；下一次调用使用新代码。对话存储扩展和工具的名字，从不存储代码，因此重启之后它们会采用新进程安装的东西。

```
// The extension's file changed on disk.
// same name "ops": replaces the installed one
registry.install(await loadExtension("./ops.ts"));
```

## 多人协作

我们希望许多人和客户端同时与同一批对话协作：观看它们、中途加入、操控它们。

在 Pi Durable 中，UI 需要的一切都是已提交的状态，因此任意数量的客户端都可以附着到 harness 中的任意对话。客户端先拿到当前视图：记录、正在流式输出的回答、运行中的工具及其输出、排队的消息、智能体，以及用量。之后它只拿到变化的部分。中途加入或重连的客户端从当前视图开始。任何客户端都可以操控一个运行中的对话，或排入一条后续消息。

```
// A second client joins the thread while the agent is working.
const view = await thread.viewState(context);
render(view.value);
view.subscribe((value) => render(value));

// And steers it. The message joins the running work after the current tool
// calls.
await thread.submit(
    { type: "input", content: "Check the staging logs first", whenBusy: "steer" },
    context,
);
```

对于远程客户端，`thread.watch()` 交付每次提交的精确操作，小到可以通过套接字发送。如果你更喜欢编码智能体那套熟悉的事件，`watchEvents()` 把提交转换成那些事件，代价是线上传输的字节更多。

## 试用

你今天就可以试用 Pi Durable。Pi Durable 是实验性的，API 仍可能变化。把你的智能体指向 Pi 检出目录中的 `packages/durable`，让它读 [README](https://github.com/earendil-works/pi/blob/main/packages/durable/README.md)、三十多个[示例](https://github.com/earendil-works/pi/tree/main/packages/durable/test/examples)、[Pi Durable 上的小型编码智能体](https://github.com/earendil-works/pi/tree/v1.0.0/packages/coding-agent/src/experimental/durable)，或这个漂亮的[度假规划智能体](https://github.com/earendil-works/pi/tree/v1.0.0/packages/coding-agent/src/experimental/vacation)，然后开始构建。

这个度假规划器约 1,300 行 TypeScript，大部分是 TUI。如果它看起来像一个编码智能体，那只是因为它从 Pi 编码智能体借用了 TUI 组件。

[终端录像：asciinema 回放，章节见下](https://earendil.com/static/posts/pi-durable/vacation.cast.json)

1. 一个带 TUI 的度假规划器，构建在 Pi Durable 上。
2. 一个子智能体并行运行三次搜索，每次都是一个持久任务。
3. 与此同时，主智能体可以自由聊天。
4. 进程死亡。天气和博物馆已完成，火车还没有。
5. 已重启。`search` 可以安全重跑：只有火车再次运行。
6. 切换到子智能体并操控它。
7. 回到主智能体：提问、压缩、操控，全都在它工作时进行。
8. 报告作为一条消息到达；主智能体把它变成一份计划。

要从 Pi 检出目录运行这两个演示：

```
git checkout v1.0.0
npm install && npm run build
node packages/coding-agent/src/experimental/durable/main.ts
node packages/coding-agent/src/experimental/vacation/main.ts
```

要在你自己的项目中构建在 Pi Durable 之上：

```
npm install @earendil-works/pi-durable @earendil-works/pi-ai @earendil-works/chord
```

在接下来的几周里，我们会更多地谈论 Pi Durable，并向你展示我们用它构建的、帮助我们工作的小型智能体工具，比如一个 Slack 机器人或一个 GitHub triage 机器人。我们还不想提前泄露。随着我们自己使用 Pi Durable（就像我们使用 Pi 一样），还会有更多内容。

## 常见问题

### 为什么又是 TypeScript？

因为它是启动这件事最容易的方式。但如今大家都知道，把一切移植到 Rust 或汇编语言非常容易。我们未来不排除这么做，但目前我们专注在 TypeScript。
