---
title: "dsh-superagent 设计文档 007：架构"
linkTitle: "superagent 架构"
date: 2026-10-31
originalTitle: "007 Architecture"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/007-architecture.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [多智能体, Agent 循环, 协作流程, 扩展机制]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）中篇幅最长的一篇（约 7 万字符），讲 router-worker 架构。经 GitHub API 下载，原文存为 original.md；唯一的一级标题降为普通文本。已翻译。

**内容摘要**：文档 007 是实现的开发者指南，把领域模型到部署的概念映射到类、接口和文件。核心类包括 Runtime（组合根）、Engine、Policy、Store、Effects、Sources（`SourceKind` 与 `SourceRegistry`）、DshExecutor、MasterAssessor、Settings、Prompts、Sessions；状态存于单个 SQLite 文件 `orchestrator.sqlite`。DshExecutor 为每个 Ticket 提供一个 Session 和目录，`WorkerSlots` 限制并发；瞬时失败重试三次，失败轮次在 15、30、60 秒后收到继续消息。主 Session 使用 `dsh-superagent-router` 预设并有 14 个应用工具，每个 Executor 有 6 个应用工具，工作者不获得向人提问、改配置、调度其他 Session 等工具。MasterAssessor 让主 Session 评估主动候选，Policy 将评估结果转为引擎结论，非 auto 模式下只记录「会接受」。

**保留理由**：提供 router-worker 架构的实现细节，包括主 Session 与工作者的工具集、预设与等待限制、重试与并发控制、持久化表结构，同批其他资料没有这一层。

---

007 架构

这是实现部分的开发者指南。它把[001 领域模型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md)到[006 部署](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/006-deployment.md)中的概念映射到类、接口和文件。请先从 Runtime 和 Engine 读起，然后把模块表和测试表当作代码索引。

## 核心类与胶水层

核心类在小接口背后持有领域概念和外部边界。胶水层把工具参数、HTTP 请求、来源（Source）负载和 DeepSeek Harness 事件转换为对这些类的调用，再把结果转换为卡片、视图和消息。

```mermaid
flowchart TB
  plugins[Source plugins] -->|SourceContext| engine
  tools[Session tools] --> engine
  http[Management routes] --> engine
  engine[Engine] -->|Repositories| store[Store]
  engine -->|Policy| policy[Policy]
  engine -->|SourceScope| registry[SourceRegistry]
  engine -->|Assessor| assessor[MasterAssessor]
  engine -->|Executor| executor[DshExecutor]
  assessor -->|decide| engine
  engine -->|Outbox| outbox[Outbox]
  executor -->|assignmentStarted, inputsDelivered, report| engine
  settings[Settings] -->|policyChanged| engine
  assessor & executor & sessions[Sessions] & outbox -->|enqueue| effects[Effects]
  effects --> store
```

`Runtime`（`src/app/runtime.ts`）构造应用、提供依赖，并负责启动与关闭。`Engine` 构造自己的内部部件。执行器（Executor）和评估器会回调 Engine，所以 Runtime 交给它们的是 getter，而不是要求按某个循环顺序构造。

### Runtime

`Runtime` 是组合根；它不包含领域规则。它的构造函数锁定状态目录、打开 Store 并构建每个组件。如果构建失败，它会关闭 Store 并释放锁。

启动时注册管理路由并运行 Setup。Setup 完成后，它安装 Session 和 Executor 钩子、确保主 Session 存在、启动 Policy 同步、恢复被中断的分派（Assignment），并启动 Passes 和副作用。`ready` 标记启动完成。

关闭时取消轮次，等待 Passes、副作用和智能体结束，恢复进程环境，关闭 Store 并释放锁。来源插件通过窄接口 `SourceHost` 把 Runtime 作为 `orchestrator` 服务注入。

| 部件 | 模块 | 作用 |
| --- | --- | --- |
| Setup | `src/app/setup.ts` | 按工作者（worker）shell 运行 CLI 的方式探测这些 CLI，以解析仓库和账户，写入并应用工作者的环境与命令 shim，并保留 setup 问题；Settings 通过它检查变更过的账户，并通过它重启，从而再次运行 setup |
| Passes | `src/app/passes.ts` | 一次只运行一个 pass，每两秒一次，并在任何命令请求时运行：先处理到期的副作用，再执行 `Engine.evaluateDue`；来源的触发器（Trigger）通过它到达 Engine |
| Outbox | `src/app/outbox.ts` | Engine 的 `Outbox` 端口，也是回执的唯一写入者：`send` 在一个事务中保存消息的回执并排队它的 `reply` 副作用，该副作用的处理器通过 `SourceRegistry.send` 发送消息；当消息的来源关闭时它会等待，当会话已消失或无人监听时它会被丢弃 |
| Notices | `src/app/notices.ts` | 把领域事件和工作者的活动转换为主 Session 的消息。`eventNotice` 处理领域通知；`reportRelay` 立即转发问题、把普通进度留在其工单（Ticket）上，并转发其他报告（Report）；`followupRelay` 指出拥有人工跟进的那些工单。轮次进行期间到达的转接会在其下一步通过 DeepSeek Harness 收件箱一起投递 |

### Engine

`Engine`（`src/core/engine.ts`）是触发器、线程（Thread）、决策（Decision）、工单和分派的唯一写入者。它从 `src/core/ports.ts` 接收这些端口：`Repositories`、一个获取当前 Policy 的 getter、`SourceScope`、`Assessor`、`Executor` 和 `Outbox`。可选依赖是 `prepareTicket`、`now` 和 `emit`。

Engine 的所有方法都是同步的。每条命令都在一个事务中修改它的聚合。`evaluateDue` 为它修改的每个评估（Eval）或工单各用一个独立事务。端口在事务内排队外部工作；适配器在提交之后执行它。无效请求抛出 `UserError`。

Engine 暴露一个入口，并委托给五个内部部件。它负责每条命令的事务。跨部件的命令（例如 `attach`、`evaluateDue` 和 `policyChanged`）会按顺序调用这些部件。

每个部件都扩展 `EnginePart`（`src/core/part.ts`），后者提供选项和共享读取。部件之间的依赖关系单向流动：

| 部件 | 职责 | 依赖 |
| --- | --- | --- |
| `Intake` | 来源的触发器：连同其处置只存一次，记录到它的线程及其关联关系上，扇出给已订阅的工单，并且，除非它是到达某个工单的人的消息，否则在其主线程上排队等待评估 | Tickets |
| `Evals` | 线程的评估：批处理，准入的强度、参与者与依据及其对应的触发器（`primary`），从候选投递起算的截止时间及其因暂停而发生的移动，过期评估的重新排队，候选、重放与交回，Policy 变更时的重新排队，以及每次评估最终形成的决策：接受、停止、忽略或不可用 | Tickets |
| `Tickets` | 工单生命周期：从一次接受创建工单及其授权（Mandate）、订阅和第一个分派，它跟随的线程及其关闭（`followsDone`），附加的线程和为上下文而跟随的线程，输入（Input）与备注，恢复以及恢复所拒绝的消息，重试、重启、停止与结束，它丢弃的订阅，以及把 Policy 变更通知到受影响的工单 | Replies |
| `Assignments` | 执行器及其工作者报告的内容：分派开始、输入到达或未能到达、重启中断了分派，以及工作者带有向人提出的问题的报告 | Tickets、Replies |
| `Replies` | 通过 `Outbox` 进行的渠道写入：确认、回答、结果和关注消息，每一种都遵循允许它的规则 | 无 |

命令使用命令式名称，例如 `stopTicket`；适配器报告的事实使用过去时名称，例如 `assignmentStarted`。查询 `candidate` 使用名词。

调用方只会收到其角色对应的 Engine `Pick`：`EngineForSources`、`EngineForMainSession`、`EngineForPeople`、`EngineForSettings` 或 `EngineForExecutor`。

| 角色 | 方法 | 作用 |
| --- | --- | --- |
| Sources | `receive(trigger)` | 把触发器只存一次，并回答 `stored`、`duplicate`，或在没有来源接收它时回答 `filtered`；把它扇出给订阅其线程的工单——在其中，人的消息会立即恢复已结束的工单，除非处理已暂停——并在其主线程上排队等待评估，除非它是到达某个工单的人的消息，那种消息归该工单处理 |
| Sources | `bindThread(ticketId, thread, own)` | 让一个开放工单跟随来源的某个线程，例如某个 pull request 的线程；如果该工单开启了该线程，则 `own` 为真；再次绑定一个已关闭的线程会让它重新开放。结束工单的是线程的关闭，而不是 `ready` 报告 |
| Sources | `threadClosed(thread, outcome, at)` | 一个线程关闭了：跟随它的每个开放工单记录这次关闭，并在它处理完所跟随的线程后结束（`followsDone`）：它开启的线程都已不开放，或者，当它没有开启任何线程时，它所跟随的每个线程都已关闭。它按这些关闭中最新的一个以 `merged` 或 `closed` 结束，除非关闭之后恢复的工作尚未报告 `ready`，或其执行器接管了一项人工跟进——它是在最新报告（`progress` 之外）之后或上一轮结束之后决定该跟进的——通过确认或回答它；此时 `dropped` 报告会按该关闭的方式结束它 |
| Main Session | `candidate(triggerId)` | 持有某个触发器的评估，按评估器所看到的样子 |
| Main Session | `candidateDelivered(evalId)` | 该评估的候选到达了主 Session：它的截止时间从现在起算 |
| Main Session | `decide(triggerId, outcome)` | 记录一次评估决策，或为明确请求记录一次直接决策。接受会原子地创建工单、授权、分派、订阅和确认。从卡片上忽略的推断候选会先记录 `ignoredFromCard`，再记录给出的理由。当 `followupOwners` 仍拥有一项人工跟进时，只允许停止 |
| Main Session | `attach(ticketId, triggerId, note?)` | 把一个触发器路由到该触发器指向的工单，该工单的执行器随后把它作为跟进进行决定，并结束持有它的评估，该评估的其他触发器等待新的评估；已结束的工单会按它的授权立即恢复，除非处理已暂停。执行器仍在决定的跟进会被拒绝，被路由回交回它的那个工单的跟进也会被拒绝 |
| Main Session | `requestStatus(ticketId)` | 向一个等待中的执行器 Session 询问其状态，并回答它是否询问了 |
| Main Session | `note(ticketId, text)` | 把来自其他工作的事实作为文本输入交给工单的执行器，这不授予任何权限 |
| Main Session、Executor | `reply(request)` | 为用途所指的渠道排队一条消息：`acknowledgement`、`answer`、`result` 或 `attention` |
| People | `stopTicket(ticketId, reason?)` | 人的停止，会撤回授权 |
| People | `retryTicket(ticketId)` | 结束某个工单停滞的分派——该工单在 `failed` 或 `blocked` 报告之后等待人的处理，或其输入投递失败（`canRetry`）——并启动一个新的分派 |
| People | `reevaluate(triggerId)` | 把一个已存储的触发器排队等待新的评估 |
| People | `unsubscribe(thread)` | 丢弃某个线程上的所有订阅，跟随它的工单不再跟随它；每个工单继续决定它在那里收到的跟进 |
| People | `dismiss(decisionId)` | 消除一个 `unavailable` 决策所显示的问题，该决策记录了这个问题 |
| Executor | `assignmentStarted(ticketId, assignmentId)` | 一个分派开始运行；它等待的输入会发出 |
| Executor | `inputsDelivered(ticketId, assignmentId, inputIds)` | 输入到达了分派的执行器 Session，在那里每个输入等待某一步来处理它 |
| Executor | `inputsRead(ticketId, inputIds)` | 执行器 Session 把携带这些输入的消息取入其历史（一个 `user/message` Session 事件），其模型从此拥有它们；此前认领过这些消息但被取消或失败的步骤不计入。只要之后出现一份报告或一轮结束，每个输入就算已读，重启之后也是如此，且其工单结束不会解除这一点；在读取记录之前投递的输入，在投递之后出现报告或一轮结束之后就算已读 |
| Executor | `turnEnded(ticketId, assignmentId)` | 执行器 Session 的一轮结束，报告之后也是如此，此时没有东西在后台为它运行，或它正交给一个人处理。一步此前取用的内容，它已经读过（`inputsRead`） |
| Executor | `deliveryFailed(ticketId, assignmentId, error)` | 投递输入失败；工单会显示这一点，直到一次投递成功、新的分派开始或工单结束 |
| Executor | `report(ticketId, report)` | 记录一份报告及其向人提出的问题；`dropped` 结束工单，`ready` 完成一个不跟随任何线程的工单，并按所跟随线程结束的方式结束一个已处理完这些线程的工单 |
| Executor | `markUnrelated(ticketId, thread, reason)` | 只丢弃该工单对某个附加线程的订阅（它发现该线程无关），并连同理由交回该工单在那里决定的跟进 |
| Executor | `followForContext(ticketId, thread)` | 让一个开放工单为上下文订阅一个相关线程：该线程的消息会到达工单，但不给它跟进强度，也不会恢复它 |
| Executor | `handback(ticketId, triggerId, reason)` | 记录该工单交回一个到达它的触发器，并带上其候选所携带的理由；如果没有其他工单决定它而该工单曾决定它，则把它排队等待新的评估；它回答是否排了队。一个工单对每个触发器只交回一次，并保留其订阅 |
| Executor | `assignmentInterrupted(ticketId, assignmentId)` | 宿主停止时有一个分派正在运行：工作中途被中断的分派，或在最新报告之后收到输入的分派，会带着一条恢复备注和投递给它但执行器 Session 未取用的输入重新开始，如同一次重试；自那以后已报告过的分派保留其 Session。DshExecutor 在启动时按最旧的工单优先报告每一个（`resume`），并再次排队一个等待中的启动 |
| Passes | `evaluateDue()` | 除非处理已暂停：启动那些排队触发器正在等待的线程的评估，每个线程一次，把期间排队的触发器作为一个批次；把已过截止时间的评估的触发器再次排队，连续两次，第三次记录为 `unavailable`；如果授权仍然有效，恢复暂停期间人的消息所到达的已结束工单。候选尚未到达主 Session 的评估不会过期。处理暂停期间，没有评估会过期；恢复之后，每个截止时间都向后移动暂停的时长 |
| Settings | `policyChanged(from, to, effects)` | 告诉每个活动工单这一变更以何种方式影响它（`src/policy.ts` 中的 `policyEffects`：它被接受时所依据的规则发生了改变或不再适用、它的请求者可能不再能启动工作，或主动工作不再被接受），并按新版本重启进行中的评估 |

Engine 把批处理、授权、扇出、恢复和关注生命周期规则保持为私有。几个共享谓词让这些规则保持一致：

- `waitsForPerson`（`src/core/model.ts`）：最新的分派报告了 `blocked` 或 `failed`，且此后没有人的消息到达。此条件为真时，自动输入和失败的启动会继续保持挂起。
- `followupOwners`：仍在其自己的线程上对收到的人工跟进负责的工单。一个工单可以是活动的，也可以是在没有人工停止的情况下已结束并等待恢复。交回该消息会结束这一所有权。
- `settled`：一个决策解决了该请求；停止、不可用、已路由和被拒绝的停止决策不计入。
- `ticketStage`（`src/core/stage.ts`）：实现[003 执行](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md)中的阶段表。

工单结束时，未读的跟进会回到评估，除非另一个工单仍拥有它们，或另一种处置已解决它们。已确认、已回答和已交回的消息被排除在外。对于没有确认处置的较旧记录，发件箱回执提供这一事实。最终报告也涵盖分派开始时就已等待的消息，包括恢复它的那条消息。停止工单的那条消息不会自动重新评估。

变更之后，Engine 从 `src/core/ports.ts` 中的 `DomainEvents` 发出一个事件：

`trigger.received`、`eval.started`、`decision.recorded`、`ticket.created`、`ticket.resumed`、`ticket.ended`、`assignment.started`、`assignment.ended`、`thread.subscribed`、`thread.unsubscribed`、`trigger.requeued` 或 `policy.changed`。

Runtime 把 `ticket.ended`、`trigger.requeued` 和 `thread.unsubscribed` 转换为通知。投递给工单的人的消息 `trigger.received` 会成为跟进转接。当一个工单以 merged 或 closed 结束时，`pullEndNotices` 使用一个稳定的 id 发送一条聊天通知。其他事件目前没有消费者。

### Model

`src/core/model.ts` 持有领域类型，`src/core/stage.ts` 持有工单阶段。一个决策把原因记录为 `reason`，即一组 `Reason`（`src/core/reasons.ts`）：每个都是一个 `code` 及其 `values`，对于批次中的某个触发器，还有它的 `triggerId`。

核心的代码，例如 `timeout`、`policyChanged`、`routed` 和 `startedTicket`，属于 `REASONS`，带有智能体通过 `reasonText` 读取的英文；准入或来源范围会给出自己的代码，例如 `not_a_member`；`said` 携带评估器或人写下的话。面板用 `reason.<code>` 为每个代码配词，来源过滤掉的触发器也以同样方式记录该来源的代码。

工单把每个事实只保存一次。当它没有 `ended` 时它处于开放状态，`ended` 记录它何时、由谁、为何以及以什么结果结束；它最后说的话是其最新的分派报告（`latestReport`）；它的执行器 Session 以它命名（`src/executor/dsh.ts` 中的 `workerSessionId`）。

它的字段是有类型的：`origin`，可接受的触发器——它给了其评估批次强度——以及该批次本身（`triggerId`、`triggerIds`）；`execution`，执行器所选择的内容（`name`、`directory` 和 `assignment`）；`delivery`，最后一次失败的输入投递（`error`、`at`），直到一次投递成功、新的分派开始或工单结束；以及 `follows`，来源让它跟随的线程，每个为 `{thread, own, closed?}`：工单开启该线程时 `own` 为真，关闭后 `closed` 带有 `at` 和 `outcome`。只有 Tickets 写入 `follows`；GitHub 来源用 `pullsOf` 和 `pullOf` 读取其 pull request（`src/sources/github-pull.ts`）。

携带触发器的输入会记录它是否由人写下，`waitsForPerson` 会读取这一点。线程还会在 `context` 中列出仅为上下文而跟随它的已订阅工单，并在 `expired` 中统计其排队触发器的评估连续过期的次数；一次评估记录它的 `primary` 触发器以及其候选何时被 `delivered`。

触发器的处置记录它通过扇出或附加到达的工单、人的重新排队、每个交回它的工单及其理由，以及每个其执行器确认或回答了它的工单。

授权的 `basis`（`MandateBasis`）记录准入如何接纳它的触发器。重新校验会读取接收的 `source`、`scope` 和 `row`，列出的 `sender`、匹配的 `rules`，以及 `via`：

| `via` | 接纳依据 |
| --- | --- |
| `addressed` | 一个被允许的发送者向智能体发言 |
| `followup` | 一条消息到达带有工单的线程 |
| `admission` | 一个准入表单元格；`observation` 标记一个推断候选 |
| `bot` | 一个被列出的机器人产生了一个推断候选 |

触发器和线程的 `meta` 属于来源。核心不解释它们。

### Policy

`src/policy.ts` 定义设置 schema、授权和评估规则。`settingsPolicy(settings, scope)` 每次使用时返回一个新的、无状态的 `Policy`：

- `version`、`paused` 和 `evalTimeoutMs` 描述它的当前状态。
- `gate(trigger, thread, tickets)` 返回准入强度和依据。
- `revalidate(mandate)` 检查现有授权是否仍然有效。
- `admitsInferred(rules)` 只允许在 auto 模式且匹配规则已启用时进行主动接受。

`assessmentOutcome(assessment, settings, strength)` 把模型的评估转换为 Engine 的结果。它要求对每条已启用规则都有判断、方向已确定、有一条匹配规则以及意图证据。在 auto 模式之外，推断出的接受会变成一条「会接受」记录。

`policyEffects(tickets, old, now, scope)` 指出变更影响哪些开放工单以及如何影响。`Engine.policyChanged` 只通知这些工单。`policyVersion` 对规则、接受模式和来源的 Policy 部分（包括机器人列表）做哈希。

### Store

`Store`（`src/app/store.ts`）拥有一个 SQLite 数据库。Runtime 在打开它之前获取目录锁，防止第二个进程迁移或写入同一份状态。

它的接口按用途分组：

- **领域仓储：** `atomic`，加上 `triggers`、`threads`、`tickets` 和 `decisions`，每个都有 `get`、`save` 和列表查询。建立索引的工作集是 `threads.active()`、`tickets.open()`、`tickets.active()` 和 `read.subscribedThreads`。
- **读取查询：** `read` 通过 `threadTriggers`、`triggerStats`、`search` 和 `droppedReplies` 之类的方法为视图、工具和来源轮询服务。这些方法从不写入。
- **来源元数据：** `threads.describe` 和 `threads.patchMeta` 更新来源拥有的线程元数据。
- **设置：** `settings`、`saveSettings`、`blockRevision` 和 `settingsHistory`。设置和提示词使用带编号的 `Versions`（`src/app/versions.ts`）。
- **发件箱回执：** `replyStatus` 和 `receipts`，只由 Outbox 写入。回执操作有 `get`、`waiting`、`behind`、`add`、`settle` 和 `withdraw`。`behind` 检查同一工单和会话的更早消息是否在等待且失败少于三次。被撤回的消息以 `channelGone` 或 `channelIgnored` 结算。读取查询通过 `failingReplies`、`droppedReplies` 和 `droppedSince` 暴露失败和丢弃的回复。
- **带类型的键值记录：** `get`、`set`、`delete` 和 `keys`，使用 `KV` 中的条目。

`afterCommit` 只在事务提交之后运行一个动作，绝不在回滚之后运行。Runtime 按存储时的形状读取记录；schema 11 迁移在启动时转换较旧但仍受支持的记录。

### Effects

`Effects`（`src/app/effects.ts`）是持久的副作用队列。命令在它的事务内调用 `enqueue(kind, key, payload)`；执行只在提交之后开始。

每个 kind/key 对有一行。入队同一个等待中的 key 会替换其负载并使其立即到期，而不改变队列顺序。`handle(kind, run, options)` 为每个 kind 注册一个处理器。它按最旧优先处理到期的行，直到并发上限。

失败会以指数退避重试。抛出 `Later` 会推迟工作而不计为失败，例如当没有可用的工作者槽位时。`start` 在 setup 之后开始处理，`drain` 在关闭期间停止处理并保留待处理的行，`pending`/`idle` 暴露队列状态。

| 种类 | 处理器 | 作用 | 并发 | 重试 |
| --- | --- | --- | --- | --- |
| `assessment` | MasterAssessor | 把评估的候选卡片引导进主 Session 的轮次，然后告诉 Engine 它已投递，从而启动评估的截止时间 | 4，暂停时为 0 | 2 秒起，倍增到 60 秒 |
| `launch` | DshExecutor | 启动一个待处理的分派：prepare 命令、执行器 Session、分派消息 | 空闲的工作者槽位，暂停时为 0 | 模型提供商或网络的瞬时失败在 5 秒后重跑，倍增到 300 秒，共三次；其他任何失败以及 prepare 命令失败都会使工单失败。因暂停或工作者槽位已满而挂起的会在 5 秒后重试 |
| `delivery` | DshExecutor | 按顺序把工单等待的输入交给其运行中的分派 | 4，暂停时为 0 | 2 秒起，倍增到 60 秒；等待工作者槽位的会在 2 秒后重试 |
| `relay` | Sessions | 把工作者的报告或问题、或人的跟进，引导进主 Session 的轮次 | 1，按队列顺序 | 2 秒起，倍增到 60 秒 |
| `notice` | Sessions | 向主 Session 注入通知而不唤醒它 | 1，按队列顺序 | 2 秒起，倍增到 60 秒 |
| `reply` | Outbox | 通过其来源为某个渠道发送消息，要排在其工单发往该会话、且尚未失败三次的更早消息之后；撤回消息会取消它 | 1，暂停时为 0 | 5 秒起，倍增到 300 秒；来源关闭或排在更早消息之后的会在 5 秒后重试 |

每个种类在其名称下有一条健康条目。当它的某个副作用连续失败三次时，它报告错误，但 `delivery` 例外，其失败显示在工单上。转接保持顺序，通知也是如此；失败的那条会挡住同种类中更晚的那些。

### Sources

来源通过 `SourceKind` 扩展宿主，`SourceKind` 定义在 `src/sources/kind.ts`。一个 kind 声明它的身份、标题、描述、配置 `schema` 和 `fields`、派生的 `facts` 以及 `health` 条目。可选行为包括 `scope`、一个 `channel`（`allowed`、`send`、`link`）、`threadContext`、`find`、`policy`、`environment` 和 `refreshLabels`。

`SourceRegistry`（`registry.ts`）拥有已注册的 kind 和已存储的实例，并实现 Engine 的 `SourceScope`。注册会在 `HealthBoard` 上认领健康条目；重复认领和保留的 `sync:` 名称会被拒绝。一个 SourceContext 只通过其注册所认领的条目写入，因此注销之后的报告不会产生任何效果。

注册表的配置方法包括 `kind`、`instances`、`instance`、`validate`、`validatePolicy`、`policyPart`、`channelAllowed`、`declarations`、`environments`、`find` 和 `scope`。`find` 询问每个支持搜索的 kind。

通用代码通过注册表访问来源行为。`send(message, commands)` 调用该 kind 的 Channel，并返回 `sent`、`gone`，或在该 kind 未安装时返回 `waiting`。`link` 解析其 Channel 链接。`threadContext` 把 kind 的读取器与其配置配对，或在 kind 没有读取器时返回空。无效的已存储配置会禁用该实例。

插件接收 `SourceHost`：注册表和 `context(kind)`。kind 本身使用更窄的 `SourceContext`，由 `src/app/source-context.ts` 中的 `sourceContextOf` 构建。

该上下文提供部署和命令、setup 就绪状态（`ready`、`configured`、`problem`）、配置、`receive`、`atomic` 以及带类型的 `state`。它还暴露线程读取和元数据写入、工单读取和绑定/关闭命令、触发器读取、通过 Outbox 的 `notify`，以及为已声明健康条目提供的 `report`。

### DshExecutor

`DshExecutor`（`src/executor/dsh.ts`）为每个工单提供一个 Session 和一个目录。`start` 和 `deliver` 分别入队 `launch` 和 `delivery` 副作用。`stop` 通过 `Store.afterCommit` 取消轮次，因此回滚的结束不会停止工作者。

`prepare(ticket, outcome)` 提供 Engine 的 `prepareTicket` 钩子：短名称、目录和 `ticketExecution` 分派文本。`workerSessionId(ticket.id)` 派生 Session id。

`WorkerSlots` 在启动或唤醒空闲工作者的投递之前预留容量。人的消息可以使用超出 `maxWorkers` 的一个槽位，唤醒优先于启动。`activeCount` 提供面板负载。

提供商和网络的瞬时失败会得到三次重试。启动使用副作用退避；失败的轮次会在 15、30 和 60 秒后收到继续消息。`inputMessage` 从当前工单状态渲染每个输入，`mandateInstructions` 为推断工作添加匹配规则的限制。

`install` 订阅 Session 事件；`dispose` 取消订阅。一轮结束通常报告 waiting，但在就绪之后或需要人工操作时例外。错误报告 failed。启动时，`resume` 通过 `assignmentInterrupted` 报告被中断的分派，并重新排队那些不等待人的待处理启动，最旧的工单优先。

### MasterAssessor

`MasterAssessor`（`src/app/assessment.ts`）让主 Session 评估主动候选。`request` 排队一个评估副作用；`release` 在其评估结束时丢弃缓存状态。

它的 `context`、`read` 和 `decide` 方法服务于 `orchestrator_eval`、`orchestrator_eval_read` 和 `orchestrator_eval_decide`。它们通过 `SourceRegistry.threadContext` 提供有界的线程上下文、仓储上下文和决策提交。没有上下文读取器的 kind 只提供触发器和批次。

`assessmentOutcome` 把模型的回答转换为 `Engine.decide` 所需的形式。Evals 会再次根据当前 Policy 检查推断出的接受。

### Settings

`Settings`（`src/app/settings.ts`）读写带修订号的设置块。`current` 和 `view` 读取它们；`save(block, value, revision, origin)` 校验一次保存；`pause(paused, origin)` 修改单独的 `paused` 设置。

每次保存都声明其来源：`panel`、`tool` 或 `sync`。只有 `panel` 可以修改执行环境或 `SETUP_FIELDS`（`src/deployment.ts`）中列出的字段。

Policy 版本变更会计算 `policyEffects`，记录通知了哪些工单，并调用 `Engine.policyChanged`。`syncable` 和 `sync(id)` 刷新来源的 Policy 部分。`refreshLabels(id)` 刷新显示名称。

### Prompts

`Prompts`（`src/app/prompts.ts`）把配置存储为 `Versions`。`current`、`version` 和 `history` 读取它们；`validate`、`preview` 和 `save(value, baseRevision, source)` 校验并保存它们。`compose` 和 `skills` 构建 Session 文本。

`builtInParts` 列出覆盖键、角色、默认文本和必需的模板占位符。每个覆盖存储团队的 `text` 和一个 `base`：其原始默认值的 `builtInBase` 键。保存会把该默认值保留在 `KV.prompts.builtIn` 下。`defaultChanged` 随后报告已更改的默认值、它们的旧文本（若可用）以及已移除的部件。

校验会从已保存的覆盖继承省略的 base，丢弃已保存在数据中的已移除部件，并拒绝空白文本或其他未知键。这使保存工具能够对它读取到的配置做往返读写。`environmentSection` 和 `policySection` 只用自身键替换一次模板值。没有覆盖的配置使用默认值。

### Sessions

`Sessions`（`src/app/sessions.ts`）为两种角色管理 DeepSeek Harness Session。`ensure` 用其角色的模型创建 Session。`install` 跟随智能体事件，并为受管理的 Session 注册提示词、技能和工具。

`prompt` 每个请求 id 只投递一次。`relay` 和 `notify` 入队由 `relay` 和 `notice` 副作用处理的主 Session 消息。`src/app/notices.ts` 定义它们的内容；`delivery` 检查消息是否到达。

每个模型请求都把 Session 绑定到当前的提示词修订。它使用过的修订会被持久保存：`promptVersion` 标识活动的那一个，`mayRead` 限制工作者可以查看哪些版本。注册按每个智能体一张映射表来跟踪。

`status` 和 `promptVersion` 为提示词页面服务。保存通过 `Prompts.save` 进行并通知主 Session。`modelRetry` 暴露模型预算重试状态。

### Glue

| 胶水层 | 转换内容 |
| --- | --- |
| `src/app/runtime.ts` | 组合根：用各部件使用的接口构建它们，注册路由和来源宿主，并启动和停止 dsh-superagent |
| `src/app/notices.ts` | 把领域事件和工作者的报告转换为给主 Session 的通知和转接 |
| `src/app/tools/main.ts`、`src/app/tools/executor.ts` | 把主 Session 和执行器 Session 的工具参数转换为核心类的调用，并把结果转换为卡片 |
| `src/app/http.ts`、`src/app/views/`、`src/app/api.ts` | 把 HTTP 请求转换为调用，把 Store 读取转换为面板的视图；`api.ts` 为面板标注每条路由的类型 |
| `src/app/resources.ts`、`src/app/links.ts`、`src/app/cards.ts` | 把资源名称转换为读取，把来源消息转换为链接，把记录转换为给模型的紧凑卡片 |
| `src/sources/github*.ts`、`src/sources/feishu*.ts`、`src/sources/poll.ts` | 把 GitHub 和 Feishu 负载转换为触发器和线程事实，把消息转换为 CLI 调用 |
| `src/deployment.ts`、`src/setup.ts`、`src/infra/` | setup 探测和问题、CLI 传输、智能体的进程环境 |

## 依赖规则

- **显式、窄小的依赖。** 每个类接收一个接口，接口命名它所使用的东西，多数是其他类的 `Pick` 类型：核心类使用 `ExecutorHost`、`AssessorHost`、`SessionsHost`、`SettingsHost`、`SetupHost`、`PassesHost` 和 `OutboxHost`，胶水层使用 `HttpHost`、`MainToolsHost`、`ExecutorToolsHost`、`ResourceHost`、`LinkHost` 和 `SourceContextDeps`，Engine 则作为调用它的那个角色的 `Pick`。Runtime 只在这种接口背后传递自身。来源插件注入 `orchestrator` 服务，其类型将其命名为 `SourceHost`：注册表和 `context(kind)`；其 kind 的代码只能看到自己的 `SourceContext`。
- **谁可以导入谁。** 除 Node 的哈希之外，`src/core` 不导入自身之外的任何东西，也不做 I/O。`src/sources` 不导入 `src/app` 的任何东西。面板只从宿主侧导入类型，以及 `src/admission.ts`、`src/limits.ts`、`src/setup.ts`、`src/navigation.ts`、`src/sources/host.ts`、`src/core/errors.ts`、`src/core/reasons.ts` 的普通值和 `src/app/api.ts` 的过滤列表。
- **每种状态一个写入者。** 每一类状态只有一个写入者，其他部分读取它或询问该写入者。

  | 状态 | 写入者 |
  | --- | --- |
  | 触发器、线程、决策、工单、分派 | Engine |
  | 来源的读取位置，以及它在其线程上保留的 meta（`label`、`url`、`facts` 及其自己的键） | 该来源，通过 `SourceContext` |
  | 设置及其历史 | Settings |
  | 提示词版本 | Prompts |
  | 副作用行 | Effects |
  | 发件箱回执 | Outbox：Engine 的消息和来源的 `notify` 都经过其 `send`，其 `reply` 副作用标记它们 |
  | 健康条目 | 在 `HealthBoard`（`src/infra/health.ts`）上认领它的部件，该表拒绝第二次认领：`runtime` 归 Runtime（Passes 通过它报告），`evals` 归每个 pass 之后的 Runtime，`models` 归 Sessions，每个副作用种类归 Effects，`worker` 归 DshExecutor，某个来源 kind 的条目归该 kind 的来源的 SourceRegistry，`sync:<id>` 归 Settings |

  来源只通过 `SourceContext.tickets.bindThread` 和 `threadClosed` 修改工单，这两个方法调用 Engine。
- **请求与事实。** 请求某事的方法以命令式动词及其对象命名，例如 `stopTicket` 或 `bindThread`，并且可能被拒绝；记录适配器做了什么的方法用过去时命名，例如 `assignmentStarted` 或 `deliveryFailed`。每个宿主按它需要的角色类型接收 Engine。
- **带类型的字段，以及来源之下的来源数据。** 代码读取工单和授权的带类型字段。来源不在工单上保留任何东西：工单跟随来源的哪些线程，是工单的 `follows`；来源保留的关于触发器或线程的内容在其 `meta` 中。
- **固定的拒绝。** 人或智能体可以引起的拒绝，是 `src/core/errors.ts` 中 `USER_ERRORS` 的 `UserError(code, values)`。管理 API 对 `missing` 代码回答 404，对其他代码回答 400，面板用其语言为每个代码配词。Setup 问题是 `SetupError` 代码（`src/setup.ts`），固定的健康文本是 `HealthCode`（`src/sources/host.ts`），以同样方式配词。

### 来源特定的依赖

一些通用模块仍然直接引用 GitHub 或 Feishu：

- Outbox 应用 Feishu 聊天字数限制。
- `src/app/links.ts` 解析 Feishu 消息链接和 `repliedTo`。它和 Runtime 用 `feishuSettings` 读取设置。
- `src/app/resources.ts` 读取 `feishu/` 和 `github/` 原文；`src/app/cards.ts` 用 `pullOf` 处理工单卡片。
- Runtime 为 merged 或 closed 的工单发送 `pullEndNotices`。
- 执行器工具用 `readPull` 和 `claimPull` 绑定报告的 pull request，使用 Runtime 暴露的 GitHub 上下文。
- MasterAssessor 用 `readRepositoryPath` 读取仓库文件。
- Sessions 和 Prompts 只为 GitHub 和 Feishu 注册内置技能。迁移会转换它们的 schema-10 记录。
- Setup 只探测 GitHub 和 Feishu 的账户字段（`SETUP_FIELDS`）。只有这些来源通过 `SourceContext.problem` 收到账户 setup 问题。

## 模块

| 路径 | 职责 |
| --- | --- |
| `src/index.ts` | 主插件入口：读取机器设置，启动 Runtime，并给它提供保存来源账户时所用的重启 |
| `src/deployment.ts` | 插件的 `Config` 和 `Machine`；`resolveDeployment` 和 `resolveFeishuBot` 从来源设置中读取仓库和账户，每个 CLI 都按执行器 shell 的方式运行；`SETUP_FIELDS` 列出 setup 读取的来源字段。代码不指名任何个人、账户或组织 |
| `src/setup.ts` | Setup 问题：`SetupError`，带有代码、修复它的位置，以及日志、主 Session 和面板共享的英文文本 |
| `src/policy.ts` | Policy：按块划分的设置 schema、Policy 版本、准入和授权重新校验 |
| `src/admission.ts` | 准入表的值、每个单元格的选项和默认值，与面板共享 |
| `src/limits.ts` | 人设置的值所受的限制，设置 schema 会检查这些限制，面板的字段会提供它们 |
| `src/kv.ts` | `KV`：每一族 `kv` 记录及其键、值类型和所有者，以及 Store 和 `SourceContext.state` 接收的 `Key` 和 `Family` 类型 |
| `src/navigation.ts` | 一旦宿主的目录列出某个 DeepSeek Harness Session，就从面板打开它 |
| `src/core/model.ts` | 领域类型，其中包括带类型的工单和 `MandateBasis`，以及 `threadKey`、`ticketOutcome`、`reached`、`followupOwners`、`settled`、`waitsForPerson`、`liveTicket`、`runningAssignment`、`latestAssignment` 和 `latestReport` |
| `src/core/ports.ts` | 端口：`Repositories`、`Policy`、`SourceScope`、`Assessor`、`Executor`、`Outbox`，以及领域事件 |
| `src/core/engine.ts` | Engine，核心的入口，以及角色接口 `EngineForSources`、`EngineForMainSession`、`EngineForPeople`、`EngineForSettings` 和 `EngineForExecutor` |
| `src/core/part.ts` | `EnginePart`，Engine 各部件的基类，以及 `EngineOptions` |
| `src/core/intake.ts` | `Intake`：从来源到其工单的触发器，以及（除非人的消息已到达某个工单）到评估的触发器 |
| `src/core/evals.ts` | `Evals`：线程的评估及其决策 |
| `src/core/tickets.ts` | `Tickets`：工单生命周期、工单跟随的线程、订阅和输入 |
| `src/core/assignments.ts` | `Assignments`：执行器的事实及其工作者的报告 |
| `src/core/replies.ts` | `Replies`：Engine 的渠道写入 |
| `src/core/stage.ts` | `ticketStage` 和 `canRetry`：[003 执行](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md)中的工单阶段 |
| `src/core/errors.ts` | `UserError` 和 `USER_ERRORS` |
| `src/core/reasons.ts` | `Reason`、`REASONS` 和 `reasonText`：核心为何记录某个决策或搁置某个触发器，按代码区分 |
| `src/core/ids.ts` | `key`：由其输入派生的 id，相同输入得到相同 id |
| `src/core/memory.ts` | `MemoryRepositories`：内存中的 Store 仓储，遵循 Store 的顺序并带有其嵌套回滚，用于领域测试 |
| `src/core/index.ts` | 核心的导出 |
| `src/app/runtime.ts` | Runtime，组合根，带有启动和停止 |
| `src/app/setup.ts` | Setup，以及 `setupChanged`——一次保存是否改变了 setup 读取的字段 |
| `src/app/passes.ts` | Passes，pass 调度器 |
| `src/app/outbox.ts` | Outbox：Engine 的 `Outbox` 端口、回执以及发送它们的 `reply` 副作用 |
| `src/app/notices.ts` | 主 Session 的通知和转接：`eventNotice`、`reportRelay`、`resultRelay` 和 `followupRelay` |
| `src/app/store.ts` | Store，以及 `Receipt`——发件箱的一条消息 |
| `src/app/store-read.ts` | `storeReads`：Store 为视图、工具和来源轮询提供的读取查询，它们从不写入 |
| `src/app/migration.ts` | schema 11 迁移：从 schema 10 一步完成，把每条存储记录写成其当前形状 |
| `src/app/effects.ts` | Effects |
| `src/app/versions.ts` | `Versions`：以带编号的快照和指向当前快照的指针保存的记录，用于设置和提示词 |
| `src/app/cache.ts` | `TextCache`：保存在内存中且受大小限制的文本，最近最少使用的先被丢弃 |
| `src/app/settings.ts` | Settings |
| `src/app/settings-history.ts` | `policyHistory`：每个已保存的设置修订及其相对前一修订的变化 |
| `src/app/prompts.ts` | Prompts、`builtInParts`（团队可覆盖的内置部件）和 `promptParts`（角色提示词各节的顺序） |
| `src/app/context.ts` | 从 `prompts/` 读取的内置提示词文本，以及 Session 读取的转录条目 |
| `src/app/skill-files.ts` | 打包的文本：`promptFile`（把文件中每行一句的行连成段落）和捆绑的技能 |
| `src/app/sessions.ts` | Sessions |
| `src/app/delivery.ts` | `AgentDelivery`：每个请求 id 只向 DeepSeek Harness 智能体投递一次消息，跨恢复的 Session 也是如此 |
| `src/app/retry-health.ts` | `RetryHealth`：哪些 Session 正等待模型预算重试，用于 `models` 健康条目 |
| `src/app/role-models.ts` | 解析评估和执行器的模型，并用其角色的模型初始化新 Session |
| `src/app/assessment.ts` | MasterAssessor、评估 schema，以及 `orchestrator_eval` 回答的窗口 |
| `src/app/execution-environment.ts` | 执行环境：其变量、工单的值、目录根，以及提示词各节的行，`src/app/prompts.ts` 把它们填入其模板 |
| `src/app/source-context.ts` | `sourceContextOf`：每个来源 kind 的 `SourceContext` |
| `src/app/links.ts` | `sourceLink`（触发器消息的页面）和 `candidateCard` |
| `src/app/cards.ts` | 给模型的触发器、工单、线程和决策的紧凑卡片，工单卡片状态的封闭集合 `TICKET_STATES`，以及 `textPage` |
| `src/app/resources.ts` | `RESOURCES` 和 `readResource`：`orchestrator_read` 为每种角色读取的内容 |
| `src/app/tools/tool.ts` | `Tool` 类型、`readTool`（两种角色的 `orchestrator_read`）和 `AcknowledgementSchema` |
| `src/app/tools/main.ts` | 主 Session 的工具 |
| `src/app/tools/executor.ts` | 执行器 Session 的工具 |
| `src/app/http.ts` | `/orchestrator/api` 路由：同源检查、请求限制，以及每种失败对应一个状态码 |
| `src/app/api.ts` | `Api`：每条路由及其参数、查询、请求体和响应，以及列表的过滤器；它只导入类型，因此面板会打包它 |
| `src/app/views/text.ts` | 视图文本的两种形式：`preview`（单行纯文本）和 `markdown`（不含 HTML）；`plain` 和 `readable` |
| `src/app/views/records.ts` | 视图共享的行：触发器、工单、线程、决策和渠道链接，以及 `ownersOf`——一次请求读取的跟进所有者 |
| `src/app/views/tickets.ts` | 按阶段划分的工单列表、工单页面、授权依据事实和执行器负载 |
| `src/app/views/threads.ts` | 线程列表、线程时间线、搜索和决策列表 |
| `src/app/views/sources.ts` | 来源状态：每个来源实例的状态、它最后一天的计数，以及它在那一天过滤和丢弃的内容 |
| `src/app/views/settings.ts` | 设置页面的视图：每个块及其修订号、每个来源的设置及其 kind 的表单，以及执行环境 |
| `src/app/views/overview.ts` | 概览：需要人处理的工单、问题、最后一天的流程和执行器负载 |
| `src/executor/dsh.ts` | DshExecutor、`WorkerSlots`、`ticketExecution`、`inputMessage` 和 `mandateInstructions` |
| `src/executor/background.ts` | 工作者在 DeepSeek Harness 中的后台工作、其 Session 拥有的 shell 作业（`ctx.jobs`）及其子智能体（`ctx.subagents`）：`runningJobs`、`untilQuiet`、`killJobs`、`collectJobs`、`stopSubagents`、`stopBackground`、`until`，以及 `cancelled`——其子智能体被停止时取消了轮次的工作者 |
| `src/infra/commands.ts` | `Commands`，CLI 传输：`run`；`api` 和 `pages`，限于配置的仓库并经过校验；`lark` 作为机器人；`git`。`CliError` 携带命令输出所报告的代码，例如 GitHub HTTP 状态；不打印任何内容的命令以它的结束方式失败，绝不以其参数失败；`validItems` 跳过并统计列表中的格式错误项 |
| `src/infra/environment.ts` | 智能体的进程环境：命令 shim、git 配置和凭据助手、`runAsWorker`，以及环境和工单目录的检查 |
| `src/infra/paths.ts` | 包的根目录，即打包文件所在的位置 |
| `src/infra/text.ts` | 字数统计和聊天消息限制、`fill` 和 `sameName` |
| `src/infra/health.ts` | `HealthBoard`，每个部件的健康条目，各由其唯一的写入者认领 |
| `src/sources/kind.ts` | `SourceKind` 协议 |
| `src/sources/registry.ts` | `SourceRegistry` |
| `src/sources/host.ts` | `SourceHost`、`SourceContext`、`Health`、`health` 以及固定的健康文本 |
| `src/sources/poll.ts` | GitHub 和 Feishu 轮询共享的内容：`POLL_HORIZON_MS`、`polled`、`cursorAt`，以及把失败作为 `pollError` 留在其线程上的 `pollThreads` |
| `src/sources/github.ts` | GitHub kind 和插件入口，导出为 `./github-watch`：一轮通知轮询、开放工单的 pull request 及其 CI，以及已订阅的线程 |
| `src/sources/github-trigger.ts` | 作为触发器的 GitHub 评论、评审、Issue 正文和 CI 变化，以及 GitHub 地址 |
| `src/sources/github-pull.ts` | pull request 规则：工单跟随哪些 pull request（`claimPull`、`observePull`）、它向 Engine 报告的关闭，以及 `pullEndNotices`——工单以 merged 或 closed 结束时发出的聊天通知 |
| `src/sources/github-channel.ts` | GitHub 渠道：评论和评审线程回复，返回 `sent` 或 `gone` |
| `src/sources/github-read.ts` | CI 快照、仓库读取、`github/` 资源，以及 `githubThreadContext`：按页读取 Issue 或 pull request 的对话 |
| `src/sources/feishu.ts` | Feishu kind 和插件入口，导出为 `./feishu-watch` |
| `src/sources/feishu-trigger.ts` | 作为触发器的 Feishu 消息，对实时事件、历史页和话题页使用同一条规则 |
| `src/sources/feishu-loops.ts` | Feishu 循环：事件消费者、历史恢复、聊天名称，以及已订阅话题的轮询 |
| `src/sources/feishu-channel.ts` | Feishu 渠道：话题回复，返回 `sent` 或 `gone` |
| `src/sources/feishu-read.ts` | 触发器消息及其根、父级和话题的 `feishu/` 读取，以及 `feishuThreadContext`——把它们连同图片交给评估 |
| `src/sources/admission-context.ts` | 评估开始时的有界窗口：触发器线程的最初几页（通过其 kind 读取），以及触发器周围的消息 |
| `src/sources/feishu-image.ts` | 把 Feishu 消息中的图片读取为附件，供评估 Session 使用 |
| `src/client/index.tsx` | 客户端插件入口：侧边栏条目、主面板，以及 DeepSeek Harness 插件管理器中的页面 |
| `src/client/app.tsx` | 面板：页头、搜索、术语表、标签页和当前路由的页面 |
| `src/client/provider.tsx` | 每个页面从宿主读取的内容：文案、调用、导航、通知、状态轮询，以及 `restart`——dsh-superagent 重启时它会快速读取状态 |
| `src/client/api.ts` | 管理 API 的调用和轮询，由 `src/app/api.ts` 标注类型，以及评估状态的决策过滤器 |
| `src/client/route.ts` | 标签页、设置分组、`parseRoute` 读取的带类型路由，以及记录最后打开哪个设置分组的路由记忆 |
| `src/client/overview.tsx` | 概览 |
| `src/client/source.tsx`、`trigger.tsx`、`eval.tsx`、`execution.tsx` | 每个阶段一个文件：其状态，以及它有的设置 |
| `src/client/thread.tsx`、`ticket.tsx` | 记录页面：带时间线的线程，以及带授权、输入和分派的工单 |
| `src/client/settings.tsx` | 设置标签页：分组导航和屏幕上的分组 |
| `src/client/settings-kit.tsx` | 设置块的构件：各阶段分组共享的设置、`useBlockDraft`、字段（其中包括某个来源 kind 的字段）以及保存历史 |
| `src/client/prompts.tsx` | 提示词设置：页面拥有它读取的视图，其编辑器拥有草稿，Edit、Full prompt 和 History 标签页从它们渲染；内置部件的编辑器会显示已更改的默认值，并保留或丢弃覆盖 |
| `src/client/prompt-config.ts` | 按节划分的提示词配置、团队节、技能名称、内置部件（`part/<key>`，配合 `withOverride`）和提示词视图给出的部件标题，以及完整提示词的行级差异，均为纯函数 |
| `src/client/deployment.tsx` | 部署设置，也显示在 DeepSeek Harness 的插件管理器中 |
| `src/client/draft.tsx` | 设置草稿：`draftReducer`、它们的状态及其与更新已保存修订的合并、`saveBarText`、保存栏的一行文字，以及保存栏 |
| `src/client/controls.tsx` | DeepSeek Harness 控件的本地副本，遵循其标记、键盘行为和设计 token，因为打包产物不导入 `@deepseek-ai/dsh-client-ui-primitives`；它们不读取任何上下文 |
| `src/client/widgets.tsx` | 页面共享的小组件，它们读取面板的上下文：分节、页头、加载状态、时间、链接、需确认的操作、setup 检查和 Markdown |
| `src/client/rows.tsx` | 页面共享的行：工单、线程和决策、线程的 chip，以及连续自动消息的折叠 |
| `src/client/markdown.ts` | 报告和问题的 Markdown 子集，以及消息中的裸地址，表现为块和内联部分 |
| `src/client/text.ts` | 按键组织的文案，以及领域值、理由、发送者和时间的措辞 |
| `src/client/marks.ts` | 视图所分类状态的标记：工单或线程的阶段、来源的状态和决策的结果，各表现为一个点、图标、色调和标签 |
| `src/client/locales.ts` | 两种语言的全部文案，以及[001 领域模型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md)的术语表 |
| `src/client/client.css`、`css.d.ts` | 面板的样式表，以文本方式加载 |

`src/sources/github.ts` 和 `src/sources/feishu.ts` 也是两个来源插件的入口，由 `tsdown.config.ts` 构建，并在 `package.json` 中导出为 `./github-watch` 和 `./feishu-watch`。打包产物的 `cordis.patch.yml` 插入这三个插件，其中 Feishu 处于禁用状态。

## 测试

| 测试 | 覆盖内容 |
| --- | --- |
| `tests/core-engine.spec.ts` | 内存仓储上的领域规则：接收、评估、扇出、恢复与停止、被中断的分派、暂停、Policy 变更、报告与结果、附加、回复、失败的投递和被消除的问题 |
| `tests/stage.spec.ts` | 工单阶段，逐行覆盖 |
| `tests/policy.spec.ts` | 来源范围、准入、准入表、授权重新校验、Policy 版本、设置迁移和评估结果 |
| `tests/registry.spec.ts` | `SourceRegistry`：实例、校验、Policy 部分、渠道和线程上下文 |
| `tests/sources.spec.ts` | `SourceContext` 上的 Feishu 和 GitHub 来源：翻译、轮询和读取位置、pull request 规则、健康 |
| `tests/commands.spec.ts` | 以部署账户身份进行的 CLI 调用、渠道的回答，以及限定仓库范围的 GitHub 调用 |
| `tests/feishu-read.spec.ts`、`tests/github-read.spec.ts` | Feishu 和 GitHub 读取 |
| `tests/admission-context.spec.ts`、`tests/feishu-image.spec.ts` | 评估的线程窗口，以及 Feishu 图片读取 |
| `tests/assessment.spec.ts` | MasterAssessor 为每次评估保留什么，以及何时放手 |
| `tests/background.spec.ts` | 等待工作者的 shell 作业和子智能体：唤醒它的结束，以及停止的宿主 |
| `tests/bundle-patch.spec.ts` | 打包产物的补丁（按 DeepSeek Harness 读取它的方式），以及它定义的分派 Session 的智能体预设 |
| `tests/effects.spec.ts` | 副作用队列：合并、限制、带退避的重试、健康和关闭 |
| `tests/passes.spec.ts` | Passes：一次一个 pass，在一个 pass 期间请求的会在它之后作为一个 pass 运行，以及失败的 pass 报告的运行时健康 |
| `tests/outbox.spec.ts` | 运行中 Runtime 上的 Outbox：处理暂停或其来源未安装时消息会等待 |
| `tests/cache.spec.ts` | `TextCache` |
| `tests/queue.spec.ts` | Runtime 通过副作用队列进行的工作，以及较早版本存储的内容 |
| `tests/followups.spec.ts` | 工单线程上的人的跟进：给主 Session 的通知、对它采取行动的工具、一次突发所付出的代价；工作者的交回和上下文跟随，以及主 Session 的备注 |
| `tests/health.spec.ts` | 每个部件一条健康条目，各由其自身的下一次成功清除 |
| `tests/delivery.spec.ts` | `AgentDelivery` |
| `tests/retry-health.spec.ts`、`tests/role-models.spec.ts` | 模型预算重试，以及两种角色的模型 |
| `tests/runtime.spec.ts` | 在模拟的 DeepSeek Harness 宿主上，通过工具和 HTTP 运行整个应用 |
| `tests/tools.spec.ts` | Session 的工具：`orchestrator_read` 为每种角色读取什么，以及其他主 Session 工具的形状和检查 |
| `tests/runtime-concurrency.spec.ts` | 重叠的工作：一轮期间的触发器，以及在投递和启动期间变化的工单 |
| `tests/http.spec.ts` | 同源和回环检查、每种失败的状态码、请求体限制、路径参数和查询 |
| `tests/settings.spec.ts` | 与模型或账户检查竞争的设置保存、一次保存跑赢的 Policy 同步，以及暂停、同步和块的拒绝 |
| `tests/views.spec.ts` | 管理视图从 Store 派生出的内容，例如被丢弃的消息属于哪个线程 |
| `tests/timeline.spec.ts` | 线程的各页和触发器按时间再按 id 的相邻项，每个收到的触发器的时间只有一种形式 |
| `tests/migration.spec.ts` | schema 11 迁移：每条存储记录处于其当前形状，以及拒绝更旧的 schema |
| `tests/store.spec.ts` | 仓储及其工作集（SQLite 与内存中一致）、kv 区域——`KV` 的每个键只出现在 `src/kv.ts` 和迁移中——设置历史与查询 |
| `tests/prompts.spec.ts` | 提示词校验、拼装和版本 |
| `tests/cards.spec.ts` | 内置文本必须陈述的规则，逐文件覆盖 |
| `tests/model-surface.spec.ts` | 模型读取的一切：工具、提示词、技能和输入，对照工具 schema、执行环境和术语表检查，并受每种角色的大小预算限制 |
| `tests/deployment.spec.ts`、`tests/environment.spec.ts`、`tests/index.spec.ts` | 插件配置和 setup、智能体的进程环境、插件入口 |
| `tests/service-script.spec.ts` | `scripts/dsh-superagent` 面对伪造的 `ps`、`tmux` 和 `dsh` |
| `tests/client.spec.tsx`、`tests/navigation.spec.ts`、`tests/controls.spec.tsx` | 客户端插件的注册和轮询、Session 导航和路由记忆、本地控件，以及面板的导入没有循环 |
| `tests/panel-overview.spec.tsx`、`panel-source.spec.tsx`、`panel-trigger.spec.tsx`、`panel-eval.spec.tsx`、`panel-execution.spec.tsx` | 面板的每个页面，面对按路由应答的伪造管理 API |
| `tests/panel-settings.spec.tsx`、`panel-prompts.spec.tsx`、`panel-deployment.spec.tsx`、`panel-panel.spec.tsx` | 设置分组、草稿和历史、提示词、部署页面，以及面板的搜索、术语表和路由记忆 |
| `tests/draft.spec.ts`、`tests/prompt-config.spec.ts`、`tests/markdown.spec.ts`、`tests/marks.spec.ts` | 草稿状态、合并和保存栏文字；按节的提示词配置和行级差异；Markdown 子集及其链接；视图所分类每个状态的标记 |
| `tests/locales.spec.ts`、`tests/styles.spec.ts` | 两种语言的文案、样式表 |
| `tests/class-docs.spec.ts` | `src` 中的每个类在其前面都有一个 JSDoc 块 |
| `tests/docs.spec.ts` | 带编号的文档只链接到更早的文档、每个本地链接都能解析、没有文档带合并冲突标记，且本文档的表格列出每个模块和每个测试 |

`tests/fixtures/` 保存多个测试共享的内容：`host.ts`（一个模拟的 DeepSeek Harness 宿主）；`panel-server.ts` 和 `panel.tsx`（伪造的管理 API 和围绕页面的面板）；`deployment.ts`（一个解析后的部署）；`git.ts`（测试启动的每个 git 的环境，不指名任何仓库）；以及 `async.ts`。

## 持久化

一个 SQLite 文件，`<stateDir>/orchestrator.sqlite`，只有 Store 打开它。

| 表 | 保存内容 | 写入者 |
| --- | --- | --- |
| `trigger` | 每个触发器，其时间 `at` 为 `Date#toISOString` 给出的唯一形式，在 Engine 收到它时设置，因此时间可以按文本比较 | Engine |
| `disposition` | 每个触发器去了哪里：`filtered` 及来源的理由代码、它的评估和决策、它通过扇出或附加到达的工单、它是否被重新排队、交回它的工单及其理由，以及其执行器确认或回答了它的工单 | Engine |
| `trigger_thread` | 每个触发器位于哪些线程，及其时间和是否由人写下，因此读取线程的触发器时无需扫描所有触发器，按时间再按 id 排序：线程时间线的一页从 `<at>|<id>` 游标继续，时间相同的触发器不会被跳过 | Store，随每个触发器一起写入 |
| `thread` | 线程：订阅、仅为上下文跟随它的工单、排队的触发器、进行中的评估、其过期次数和 `meta`；生成的列 `active`（在触发器排队或评估运行时设置）和 `subscribed`（在工单订阅它时为其来源） | Engine；来源写入 `meta` |
| `ticket` | 工单及其授权、来源、执行、分派、渠道、输入和它们跟随的线程；生成的列 `open`（在它尚未结束时设置）和 `active`（在输入未投递或最新分派处于待处理或运行中时设置） | Engine |
| `decision` | 决策，按线程 | Engine |
| `effect` | 副作用队列：按 kind 和 key 保存负载、其顺序、失败尝试及最后的错误，以及它何时到期 | Effects；schema 11 迁移会排队较早版本为主 Session 保留的内容 |
| `outbox` | 发往某个渠道的每条消息的回执，按 id，带有它所属的工单及其 `status`（`pending`、`sent` 或 `dropped`），保留它是为了同一个 id 绝不会被排队两次；对于被丢弃的消息，还记录何时与为何，表现为生成的列 `dropped`（时间）和理由代码。等待中的消息有一个 `reply` 副作用，由它持有其尝试次数 | Outbox |
| `kv` | 其他所有记录，按 key | 命名它的部件 |

生成列由其行的 JSON 计算，在其集合之外为空，并且每个都有覆盖其集合的索引，因此一轮只读取活动的工作。早于某一列的数据库会在 Store 打开它时获得该列。

`KV`（`src/kv.ts`）定义每条键值记录的所有者、键和类型。所有读取者和写入者都使用这些条目；只有迁移代码会指名较旧的键。

| 记录 | 键或内容 |
| --- | --- |
| Schema | 当前 schema 版本 |
| 设置版本 | `settings-revision`、`settings-version:<n>`、`settings-block-revision:<block>`；快照包含保存来源、Policy 版本和受影响的工单 |
| 提示词版本 | `prompt-revision`、`prompt-version:<n>` |
| 主 Session | `master-id` |
| Session 提示词历史 | `session-prompts:<session id>` |
| 来源状态 | 读取位置，例如 `github-cursor:<number>`、PR CI 指纹和已见到的 Feishu 话题消息；键以 kind 或 `thread-` 加线程键开头 |
| 显示名称 | `source-labels:<source id>` |

消除状态存储在其决策上。输入文本在读取时从工单渲染，因此两者都不需要单独的键值记录。

读取缓存使用有界的内存 `TextCache` 实例，重启后丢失。一个 Session 若在翻页读取来源原文或提示词预览，重启后必须从偏移 0 重新读取。在接收之后解析的 Feishu 链接也以同样方式缓存；基于链接的搜索只有在当前进程生命周期内读取过该链接之后才能找到它们。

目前没有东西删除旧记录，因此以下内容会无界增长：`trigger`、`disposition` 和 `decision` 行；已结束的工单及其线程；发件箱的回执；以及 `kv` 中每个已保存的设置修订和提示词版本、每个 Session 曾在其下工作的提示词修订，以及来源按线程和按 Issue 或 pull request 保存的记录。

`SCHEMA_VERSION` 只增不减。版本更新的数据库拒绝启动；`src/app/migration.ts` 在启动时一次性升级预发布 schema 10 的数据库，并拒绝更旧的数据库。

## 面向模型的接口

### 主 Session 工具

主 Session 有 14 个应用工具：

| 用途 | 工具 |
| --- | --- |
| 读取与路由 | `orchestrator_read`、`orchestrator_route` |
| 管理工单 | `orchestrator_ticket_retry`、`orchestrator_ticket_request_status`、`orchestrator_ticket_note` |
| 重新评估 | `orchestrator_trigger_requeue` |
| 评估主动工作 | `orchestrator_eval`、`orchestrator_eval_read`、`orchestrator_eval_decide` |
| 沟通与取消订阅 | `orchestrator_reply`、`orchestrator_thread_unsubscribe` |
| 配置 | `orchestrator_settings_save`、`orchestrator_policy_sync`、`orchestrator_prompts_save` |

`orchestrator_route` 按顺序接受 1–20 个决策。每个接受、附加、停止或忽略都作为独立的 Engine 命令运行。它还允许直接从卡片上忽略一个推断候选。`orchestrator_ticket_note` 把事实作为上下文发送，而不是作为权限。

设置保存可选择 `policy`、`eval`、`executor`、`pause` 或 `source`；最后一种还会指明其来源 id。带 `preview: true` 的提示词保存会拼装文本但不保存。

主 Session 还有 DeepSeek Harness 的 `skill`、`bash`、`read`、`read_image`、`job_output`、`job_list` 和 `job_kill`。避免读取代码是一条提示词规则，而不是工具限制。

### 预设与等待限制

新的主 Session 使用 `dsh-superagent-router`（`ROUTER_PRESET`）。shell 命令和作业等待在 5 秒后返回。如果 Web UI 在第一轮之前选择了另一个预设，`Sessions` 会恢复这个预设，对工作者则恢复 `WORKER_PRESET`。

`src/app/sessions.ts` 中的 `noWait` 守卫会拒绝以下情况：主 Session 的 shell 命令在命令位置调用 `sleep`、shell 的 `timeoutMs` 超过 30 秒，以及 `job_output` 等待超过 5 秒。报告和作业结果会自动到达，因此等待只会延迟到来的候选。

`standard` 上现有的主 Session 也需要为前台命令和作业等待显式设置超时；否则该预设的默认值会分别让步骤保持 60 秒和 30 秒。宿主通过 `presetForSession` 判断当前预设，回退到 Session 投影或头部，如果无法读取该值则假定为 `standard`。

### 执行器工具

每个执行器有六个应用工具：

| 工具 | 用途 |
| --- | --- |
| `orchestrator_read` | 读取其自身工单可用的资源 |
| `orchestrator_ack` | 确认一个请求 |
| `orchestrator_report` | 报告进度或结果，按 pull request 规则绑定一个 pull request |
| `orchestrator_thread_unrelated` | 丢弃一个无关的附加线程，交回其拥有的跟进，并告诉主 Session 原因 |
| `orchestrator_thread_follow` | 为上下文订阅一个相关线程，并告诉主 Session |
| `orchestrator_trigger_handback` | 连同其候选所携带的理由，交回一条消息一次 |

如果另一个工单仍拥有该消息，或本工单从未拥有它，交回会返回 `queued: false`。例如，一条机器人消息独立地进入了评估。

工作者预设在 `cordis.patch.yml` 中定义，并通过 `WORKER_PRESET` 选择。`src/app/sessions.ts` 中的 `WORK_TOOLS` 保留可用的文件、搜索、shell、作业、web、技能、待办和子智能体工具。工作者不会获得用于向人提问或展示、更改配置、在工作者槽位之外调度工作、启动或向其他 Session 发消息，或编辑外部文档的工具。工单结束后，工具调用会被拒绝。

### 结果形状与评估上下文

路由结果使用 `{decision?, reason, ticket?}`。`orchestrator_route` 返回 `{results}`，保持条目顺序，并为每个条目添加 `trigger_id` 和 `kind`。无效或被拒绝的条目返回 `refused` 和一个理由，而不会中止整个批次。

设置和提示词保存返回已保存的配置。Policy 同步返回来源、允许列表大小，以及 `added` 和 `removed` 名称。

`orchestrator_eval` 返回上下文而不是指令。评估指令位于 `runtime/admission`（`prompts/admission.md`），规则位于 `runtime/policy`。其上下文包括：

- 触发器文本，最多 4,000 个字符，带有图片 id 和批次中的其他触发器。
- 最多八个 `related_tickets`，开放的在前，以及 `tickets_total`。
- 评估的 `policy_version`。
- 一个线程窗口：前五条消息以及触发器两侧各五条。消息使用 `{id, from, at, text}`，通常限制为 400 个字符，两侧紧邻的两条为 1,200 个字符。被截断的消息包含 `chars`；图片引用使用 `images`。
- 其他已加载消息，作为 50 个字符的 `{id, from, preview}` 存根。`orchestrator_eval_read` 按 id 展开它们。

工单卡片使用 `src/app/cards.ts` 中封闭的 `TICKET_STATES` 集合：一个开放阶段，例如 `person/review` 或 `working/queued`，或一个已结束的结果。确认最多 100 词，无论通过接受、评估还是 `orchestrator_ack` 提交。

### 读取资源

`src/app/resources.ts` 中的 `RESOURCES` 定义资源并生成工具的 `resource` 描述。

| 资源 | 内容 |
| --- | --- |
| `tickets`、`triggers`、`threads`、`decisions` | 分页列表，形式为 `{items, next_offset}`；活动列表最新的在前 |
| `decision/<id>` | 一个决策 |
| `thread/<key>` | 标签、工单、最近的决策和一页触发器 |
| `trigger/<id>` | 消息文本、被回复的触发器和相邻消息，不包括 CI 运行 |
| `ticket/<id>` | 相关 id、来源批次触发器、线程，以及分派和输入的最初几页 |
| 工单子资源 | `/assignments`、`/inputs`、`/assignment`、`/result`、`/report/<assignment id>`、`/transcript`、`/message/<n>`、`/input/<id>` |
| `settings`、`settings/<block>` | 修订号和摘要，或一个可保存的完整块 |
| `prompts`、`prompts/<revision>`、`prompts/current`、`prompts/defaults`、`prompt-preview/<id>` | 提示词配置和拼装后的文本 |
| `models`、`models/<provider>` | 可用的模型 |
| `feishu/<trigger id>/…`、`github/…` | 来源原文记录，在来源技能中描述 |

工单的线程对仅上下文的跟随标记为 `context`，对来源绑定标记为 `bound`。分派页面最新的在前，并包含报告预览。用 `next_offset` 继续列表。`/input/<id>` 接受输入的名称或 id。`settings` 完整包含小型的块，并概括 Policy 和来源块。

来源资源包括消息邻域、`github/pulls/<n>/thread/<comment id>` 和 `github/commits/<sha>/checks`。

原文的消息以一种紧凑形状读取，`{id, from, at, text, reply_to?, path?, line?, url?}`，而不是按 GitHub 或 Feishu 记录它们的方式。

执行器 Session 只读取它自己的工单、其线程、到达它的或它的请求所持有的触发器、它曾在其下工作的提示词版本和原文，其页面会略去它无法读取的内容的 id，以及决策和其他工单。

页面显示的每个 id 都通过这些资源之一读取，因此 Session 从一个对象走到下一个；没有任何读取所依据的哈希——例如评估的 id 或 Policy 版本——会出现在页面上。

文本页默认 4,000 个 UTF-16 代码单元，最多 8,000 个；列表默认 20 项，最多 50 项。

较早版本的名称 `event/`、`task/` 和 `observation/` 仍然可以解析。

### 投递给 Session 的消息

这些消息会被引导进主 Session 的轮次：

| 消息 | 内容 |
| --- | --- |
| Candidate | 批次触发器卡片、线程、`related_tickets`、`tickets_total`、`delivered_to`、来自 Issue/PR 链接的所引用工单、`handed_back` 理由和下一步操作 |
| `follow_up` | 一条消息按执行器所看到的样子、`replies_to`、接收的工单，以及提醒：执行器决定它，而主 Session 只能停止工作 |
| `worker_report` | 工单卡片、原始触发器、状态和最多 600 个字符的摘要；被截断时有 `chars` 和读取指针 |
| `worker_attention` | 携带问题的工单卡片 |

其他通知会在不唤醒主 Session 的情况下注入：`ticket_ended`、`settings_saved`、提示词保存、触发器重新排队、被丢弃的订阅和上下文跟随。设置通知会指出块、更改的路径和 `read: settings/<block>`。对于主 Session 自己执行的保存、重新排队、取消订阅或附加，它不会收到多余的通知。

工作者以内联方式接收分派和输入。第一条消息包括标题、最多 1,500 个字符的分派文本和来源触发器卡片。输入携带最多 600 个字符的触发器卡片和 `replies_to`，或纯输入文本。读取指针只出现在被截断的内容上。

### 仅面板操作

没有用于以下操作的工具：消除一个不可用的决策、重新运行 setup、刷新来源显示名称，或把执行器拥有的人工跟进发送到评估。最后一个操作被 `orchestrator_trigger_requeue` 有意拒绝。其他面板操作都有等价的工具。

大多数内置指令位于 `prompts/*.md`，每行一句，由 `promptFile` 连接。来源技能位于 `skills/dsh-superagent-*/SKILL.md`。工具描述和固定通知（例如重启恢复备注）保留在代码中。评估指令只位于 `prompts/admission.md`。

`tests/model-surface.spec.ts` 检查这些表面是否发生偏移。[004 提示词](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/004-prompts.md)说明了团队可编辑的部分。

## 配置重新加载

除 `stateDir` 外，每个插件配置键都是易变的。面板的部署设置和 DeepSeek Harness 的插件管理器通过 DeepSeek Harness 的配置表单编辑它们；宿主写入 `cordis.patch.yml` 并就地更新值，dsh-superagent 在使用每个限制时读取它，因此更改无需重启即可生效。

如果一次设置保存改变了 setup 读取的来源字段（例如账户的 CLI），以及在 setup 等待期间的任何保存，都会重启 dsh-superagent。DeepSeek Harness 的设置服务在重启期间不提供该条目，因此 dsh-superagent 在自己的重启之后会请求它再次读取该条目，打开的表单会重新变为可编辑。

## 用真实数据审查变更

把 `DSH_HOME` 指向一个临时目录，并在那里创建一个新 profile。从备份复制数据库，禁用每个来源，暂停处理并移除主 Session id。给 GitHub 和 Feishu 的 CLI 提供只读的替代程序。

## 待解问题

- 信任：哪些触发器字段可信，例如来源的参与者（actor）和线程成员关系，哪些不可信，例如正文和引语。
- 部署隔离：把智能体的 profile 放在它自己固定版本的 DeepSeek Harness 安装上，这样在其他地方升级 DeepSeek Harness 不会破坏它。
