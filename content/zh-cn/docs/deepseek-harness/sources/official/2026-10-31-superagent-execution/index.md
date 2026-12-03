---
title: "dsh-superagent 设计文档 003：执行"
linkTitle: "superagent 执行"
date: 2026-10-31
originalTitle: "003 Execution"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [多智能体, Agent 循环, 运行环境]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 003 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。已翻译。

**内容摘要**：003 Execution 描述 Ticket 被接受后的执行、交付与恢复。Ticket 的 stage 由等待对象决定（person/delivery、answer、review、blocked/failed，working/queued，idle，working）；每个 Ticket 一个名为 `worker-<ticket id>` 的 Executor Session 和一个目录，worker preset 把前台 shell 命令 5 秒后转后台，后台工作每轮最多 30 分钟，prepare 命令限时十分钟。并发上限作用于 worker slot，另留一个额外 slot 给人的消息；执行变量均以 `DSH_SUPERAGENT_` 开头。合并由 Delivery requirements prompt 控制，默认仅在 additions 加 deletions 少于 200 行等条件下允许 auto-merge；失败恢复部分涵盖 HTTP 408/429/5xx 的三次退避重试、重启、stored work 与 Channel 退避（5 秒起，翻倍至 300）。

**保留理由**：提供 007 没有的 Ticket 阶段定义、worker slot 与后台任务规则、合并条件和各类失败与重启恢复的行为。

---

003 Execution

本文跟随一个已被接受的 Ticket，贯穿它的执行、交付与恢复。它建立在 [001 Domain model](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md) 和 [002 Authorization](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/002-authorization.md) 之上。

## Ticket 阶段

每个打开的 Ticket 只有一个阶段，由它在等待什么决定。从上到下读表格；第一个匹配的行生效。

| 阶段 | 条件 | 面板标签 |
| --- | --- | --- |
| person / delivery | 向 Executor Session 投递一个 Input 失败；2 秒后重试，随后延迟翻倍，最多到一分钟，成功、新的 Assignment 或 Ticket 结束会清除它 | 输入未投递（Input undelivered） |
| person / answer | 它有一个 Attention | 等待回答（Awaiting answer） |
| person / review | 最新的 Report 是 `ready` | 等待审阅（Awaiting review） |
| person / blocked, failed | 最新的 Report 是 `blocked` 或 `failed`，且此后没有任何人的消息到达该 Ticket | 已阻塞 · 已失败（Blocked · Failed） |
| working / queued | 没有 Assignment，或有一个待处理的 Assignment | 排队中（Queued） |
| idle | 最新的 Report 是 `waiting`，或 Assignment 已结束 | 等待触发（Waiting for a Trigger） |
| working | 其他所有情况 | 工作中（Working） |

`person` 阶段意味着没有人的输入，Ticket 无法继续。一条新的用户消息会把 `blocked` 或 `failed` 的 Ticket 释放给它的 Executor，于是它移到下一个匹配的阶段，通常是 `working`。

`idle` 的 Ticket 已经结束本轮，且没有悬而未决的问题。已订阅 Thread 上的一个 Trigger 可以让它继续。

## Executor

每个 Ticket 会得到一个名为 `worker-<ticket id>` 的 Executor Session，以及一个以该 Ticket 短名命名的目录。目录创建在配置的执行根目录下，默认是 `<stateDir>/work`。

Executor Session 以操作者的操作系统用户身份运行命令，无需批准。它的 `dsh-superagent-worker` preset 包含工作所需的工具，并会在 5 秒后把前台 shell 命令移到后台任务。这让 worker 能在下一步接新消息，而不必等一条长时间运行的命令结束。

主 Session 使用 `dsh-superagent-router`，具有相同的 5 秒 shell 和任务等待限制，以及一套更小的工具集用于路由。Session 保留创建时选定的 preset。Worker 子智能体使用 DeepSeek Harness 的 `standard` preset。

### 后台工作与 worker slot

当一轮结束时仍有 shell 任务或子智能体在运行，Ticket 会保留它的 worker slot 并保持 working。它不会被报告为 waiting，主 Session 也收不到 waiting 报告。一个完成的任务或子智能体会在同一个 slot 中用结果唤醒 Executor。一旦一轮结束时没有后台工作，Executor 会正常报告 waiting。

每轮结束后，后台工作最多有 30 分钟完成。到达该限制时，shell 任务会被杀掉，Ticket 被报告为 waiting。报告包含 Executor 最后说的话，以及哪些任务被杀掉或哪些子智能体仍活跃。子智能体被允许继续。Executor 在下一轮读取被杀掉任务的结果。

移交给人的操作会立即释放 slot，并让 Report 继续有效。这适用于 `ready` Report 或一个问题之后（除非此后又到达了另一个 Input），也适用于任何 `blocked` 或 `failed` Report 之后。

移交时，子智能体停止。Shell 任务（例如为审阅而提供的服务器）可以继续，直到 Assignment 结束。它们不占用 slot，也不受 30 分钟限制，包括在之后的轮次中。它们的完成不会唤醒 Executor；Executor 在下一轮读取结果。

人也可以直接在 Executor Session 中写入来启动一轮。它的后台工作遵循相同规则。

当 Assignment 结束时，它的 shell 任务会被杀掉，且不唤醒 Session。它的子智能体被释放，它们唤醒的任何完成轮次都会被丢弃。替换的 Assignment 及其等待的 Input 会在这次关闭完成后开始。

在 DeepSeek Harness 进程内停止或重启插件走相同的关闭路径。尚未进入 Session 历史的 Input 会被保留。关闭会为每个 worker 的后台工作等待最多 10 秒；进程重启会直接结束这些工作。在忙碌时被中断的 Assignment 会带着一条恢复说明重新开始。

Worker 子智能体（包括嵌套的）使用 DeepSeek Harness 的 `standard` preset，并具有 worker 的权限。它们只保留 worker 允许的工作工具，并在 Ticket 结束时失去这些工具。在 `standard` 下，shell 命令在 60 秒后移到后台。子智能体的任务在它结束时被杀掉。

### 准备 Ticket 目录

在第一次 Assignment 之前，如果 Ticket 目录不存在，prepare 命令会在执行根目录下用 `sh` 运行一次。它有十分钟完成。没有 prepare 命令时，worker 在一个空目录中启动。

命令失败会使 Ticket 失败并记录其输出。重试或某人在 Ticket 的某个 Thread 上发消息会再次尝试准备。典型的命令使用 `git worktree` 创建一个检出。当某个 pull request 分支的最后一段路径与 Ticket 的短名匹配时，该 pull request 属于该 Ticket。

### 并发

一个 Ticket 从一次启动开始时（包括准备阶段）就持有一个 worker slot，或从唤醒其 idle Executor 的那次投递开始持有。它在整个活跃轮次中也一直持有该 slot。

配置的并发上限作用于这些 slot，另外还有一个额外 slot 用于人的消息或状态请求。当普通 slot 已满时，这样的唤醒可以使用额外 slot，并在新启动之前占用下一个空闲 slot。因此新工作无法阻止人继续一个已有的 Ticket。

其他 Input（例如 CI 结果）会等待普通 slot。一次启动会在 `working / queued` 中等待，直到有 slot 空闲。启动是并发运行的，因此缓慢的 prepare 命令只延迟它自己的 Ticket。

### 执行变量

prepare 命令和 Executor 指令收到相同的执行变量。命令读取环境变量；Executor 在其提示词中读取它们的值和描述。都不包含凭据。

| 变量 | 注册者 | 值 |
| --- | --- | --- |
| `DSH_SUPERAGENT_DIR`、`DSH_SUPERAGENT_NAME`、`DSH_SUPERAGENT_TICKET` | Executor | Ticket 的目录、短名和 id |
| `DSH_SUPERAGENT_BLOCKED_COMMANDS` | Executor | Executor 不得运行的命令 |
| `DSH_SUPERAGENT_GITHUB_REPOSITORY` | GitHub | Source 监视的仓库，`owner/name` |
| `DSH_SUPERAGENT_GITHUB_ACCOUNT`、`DSH_SUPERAGENT_GITHUB_COMMIT_EMAIL` | GitHub | 智能体账户及其提交邮箱 |
| `DSH_SUPERAGENT_GITHUB_NUMBER`、`DSH_SUPERAGENT_GITHUB_PR_HEAD` | GitHub | 启动该 Ticket 的 Issue 或 pull request；当它是 pull request 时还有其 head ref |
| `DSH_SUPERAGENT_FEISHU_BOT`、`DSH_SUPERAGENT_FEISHU_CHAT` | Feishu | 机器人，以及启动该 Ticket 的会话 |

Ticket 特定的值来自它的目录和发起它的 Trigger。其他值来自当前部署设置。只有面板可以更改执行环境设置；发送到主 Session 的文本无法更改已配置的 shell 命令。

Worker 通过智能体账户的 `gh` 访问 GitHub，通过机器人的 `lark-cli` 访问 Feishu。被阻止的命令在按名称调用时失败。

这些包装器和目录建立的是默认值，不是安全边界。Worker 仍然可以通过绝对路径执行程序。

## 合并

自动合并由 **Delivery requirements** 提示词控制。宿主没有合并专用的决策逻辑。

默认情况下，Executor 绝不会以智能体账户身份启用自动合并：GitHub 会把合并归因于启用它的人。Delivery requirements 必须指定另一个账户的 CLI 来执行合并。没有指定时，由人来合并 pull request。

默认指令只允许对为该 Ticket 打开的 pull request 启用自动合并，并且要满足：它已就绪、所需批准覆盖 head commit、新增行数加删除行数少于 200 行。在推送另一个修订之前，Executor 会撤销自动合并。

没有正文的审阅（例如批准）也会作为 Trigger 到达，并可以唤醒一个正在等待审阅的 Executor。这些指令约束的是智能体，不是 GitHub 的合并规则。要强制批准，请在分支保护中要求批准并驳回过时的批准。省略合并 CLI 或删除自动合并段落即可要求手动合并。

## Ticket 如何结束

- **没有 pull request 的 ready：** 一个 `ready` Report 会以 completed 结束该 Ticket。
- **无事可做：** Executor 若发现没有人需要处理的工作（例如请求无法复现或已被取代），会报告 `dropped`。Ticket 会在没有消息的情况下结束，除非有匹配的规则要求一条消息；之后某人在其 Thread 上发消息会恢复它。

### Pull request

Ticket 在 Executor 报告某个 pull request 后，会跟随它最初来自的那个 pull request。它也会跟随从其分支打开的每个 pull request，只要 Executor 报告了它或 GitHub Source 发现了它。重新打开的 pull request 会再次被跟随。

当该 Ticket 打开的 pull request 都不再处于打开状态时，Ticket 就完成了。如果它没有打开任何 pull request，则它跟随的所有 pull request 都必须关闭。然后它以最后一次相关关闭的结果结束，并保留它的 Subscription，允许之后的人类评论恢复它。

当恢复、重试或恢复中的工作尚未完成时，一次关闭不会结束 Ticket。如果 Executor 确认或回答了一个它负责的 follow-up，但此后尚未做出非进展的 Report，或在读取该消息后尚未结束一轮，它也会等待。之后的 `ready` Report 在满足同样的 pull request 完成规则后结束 Ticket。

Chat Channel 会收到一条关于 pull request 结果的最终通知。GitHub 已经在 pull request 本身上显示了结果。移除 Ticket 对某个 pull request 的 Subscription 也会让它停止跟随该 pull request。

因此，「等待审阅」意味着有一个带 pull request 的 `ready` Report。

### Follow-up 与上下文 Thread

Executor 在自己的 Ticket 的 Thread 上决定如何处理人类的 follow-up。它处理范围内的请求，并把超出其范围或属于另一个 Ticket 的请求交回。一旦没有 Executor 拥有该消息，它便成为主 Session 的候选。主 Session 否则只能应人的要求停止工作来对该 follow-up 采取行动。

一个 Input 在 Session 将其纳入某个步骤并随后报告或结束一轮之后，才算已读。当 Ticket 结束时，未被确认、回答或交回未读消息会返回 Eval，如 [002 Authorization](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/002-authorization.md) 所述。已读但未采取行动的消息（例如感谢）不会返回。

仅为上下文而跟随的 Thread 仍会投递消息，但不会让 Ticket 拥有人类 follow-up 的所有权，也不会恢复已结束的 Ticket。这些消息可以独立评估。

Source 会在一个活跃 Ticket 订阅期间轮询已订阅的 Thread，并在最后一次 Trigger 与订阅的 Ticket 结束两者中较晚者之后的两周内继续轮询。之后，消息只通过普通入口到达：GitHub 通知或 Feishu 实时事件。

## 失败与恢复

### Executor 被阻塞或失败

当 Executor Session 报告 `blocked` 或 `failed`，或启动失败或出错（记录为 `failed`），Ticket 不接受任何自动 Input。

模型 provider 或网络的暂时性失败、HTTP 408、429 或 5xx，或连接被拒绝、重置或超时（译注：原文为 "A passing failure"），会先重试三次，退避时间递增：一次启动会重新运行，一轮失败了的 worker 会被要求继续；失败的 prepare 命令不会重试。

一旦失败，CI 和机器人消息会被记录在它上面，但不会被投递，也不会唤醒 Session。

它的工具仍然可用，因此人可以直接在 Session 中继续。

失败的启动不会自行重试。

人的消息、之后既不是 `blocked` 也不是 `failed` 的 Report，或一次重试，会结束该保持状态。

它由已存储的 Report 和 Input 推导出来，因此重启后仍保持。

### 重试

在一个打开的 Ticket 处于 `person / delivery`、`person / blocked` 或 `person / failed` 时可用：一个新的 Assignment 会重新启动它的 worker 并接收等待中的 Input，这是对每种情况的补救。

一旦人的消息到达了被阻塞或失败的 Ticket，Executor 就拥有了该消息，因此 Ticket 显示为 working，或在失败的启动重新开始时显示为 queued，且不提供重试，除非投递该消息失败。

重试会结束当前 Assignment，并在相同的 Executor Session、目录、分支和 pull request 中启动一个新的。

Executor 模型只在创建 Session 时应用；已有 Session 保留它的模型。

### 重启

正在运行的 Assignment 会以「host restarted」结束，新的 Assignment 会带着一条恢复说明开始，该说明告诉 Executor 在重复任何外部操作之前检查它的目录、git 历史和 GitHub，最旧的 Ticket 优先。

处于 waiting、ready、blocked 或 failed 的 Assignment 保持原样，除非在该 Report 之后有 Input 到达，那样它们也会重新开始。

Session、目录、Subscription、待处理消息和下面存储的工作都能在重启后存活，每个 Executor Session 取入其历史的消息记录也是如此：一个步骤在认领消息之后、调用模型之前取入消息；被重启中断的轮次取入的消息，在随后出现 Report 或一轮结束时计为已读，而一个步骤已认领但被取消或错误中断、尚未进入历史的消息计为未读。

重试或重启会把投递给它所替换的 Assignment、但该 Executor Session 未取入的消息再次交给新的 Assignment，这些消息可能被取消或中断的步骤丢弃；仍留在 Session 中等待的一份副本（由重启保留或跨崩溃持久化）会在新 Assignment 的第一条消息之前取出，因此新的投递是唯一的副本。

### 存储的工作

dsh-superagent 在做出决定之后要做的事情（例如把候选、follow-up 或报告转发给主 Session、启动 Assignment 或投递 Input）会先被存储，然后再执行。

转发或投递失败（例如无法到达其 Session）会在 2 秒后重试，随后延迟翻倍，最多到一分钟；一次启动失败会使它的 Ticket 失败，除非该失败是上面所说的暂时性失败。

每类工作只在连续三次失败后，才在概览的系统问题中报告错误；失败的 Input 投递则改为显示在它的 Ticket 上。

发往主 Session 的转发保持顺序，通知也是如此；一次失败的转发会挡住同类的后续转发。

### Source 失败

GitHub Source 会分别读取每个 Issue、pull request 和 Thread：一次失败的读取会把错误保留在其 Thread 上，在下次轮询时再次读取，并计入 Source 的一次错误；默认在连续三次轮询失败后报告该错误；任何一次成功轮询都会重置计数。

当智能体失去对私有仓库的访问时，GitHub 也会返回 404，因此 404 会被重试。

一个已通知的 Issue 或 pull request，如果其读取持续失败，会在首次失败读取后一天被丢弃，GitHub 报告它已删除时则立即丢弃；此后它不再使轮询失败，其 Thread 保留错误，Source 的状态会标出它。

它的读取位置保持在原处，因此之后的某次通知或对其 Thread 的轮询会读到失败读取所遗漏的内容。

Feishu 事件消费者会报告每一次失败，对已订阅主题的轮询则把每次失败保留在其 Thread 上。

GitHub 列表或 Feishu 页面中格式错误的条目会被跳过，Source 的状态会对其计数。

### Channel 失败

发出的消息作为存储的工作被保存并发送，从 5 秒开始按退避重试，翻倍至 300。

一个 Ticket 发往一个会话的消息按入队顺序发出，因此它的确认会先于之后的回答或结果：当同一 Ticket 发往同一会话的较早消息尚未发出时，一条消息会等待，直到该较早消息连续失败三次并显示为问题。

其他 Ticket 的消息以及不属于任何 Ticket 的消息不会为它等待。

有失败尝试的消息在发出或被撤回之前是一个系统问题。

只有当消息的 Source 不再监听该会话，或 Source 回答该会话永远无法收到它时，消息才会被丢弃；当它的 Source 关闭时，它会等待。

Source 会为 GitHub 上已删除的 Issue 或锁定的会话，以及 Feishu 上被撤回或 Feishu 不再找到的消息，给出这样的回答。

对已不存在的审阅评论的回复会转而发到该 pull request 的会话。

被丢弃的消息会保留记录，包括丢弃的时间和原因以及它所属的 Ticket，因此它绝不会再次入队；被丢弃的确认读作已丢弃，而不是已发送。

### 暂停处理

停止分发、新的 Eval、Eval 超时、Input 投递和回复；已经在进行的启动会等到处理恢复。

Source 继续记录 Trigger，正在运行的 Executor 轮次不会被打断。

人发给已结束 Ticket 的消息会等待：暂停后的第一轮处理会恢复该 Ticket，前提是它的 Mandate 在当时的 Policy 下仍然成立。

进行中的 Eval 不会在暂停期间过期；它的截止时间按暂停的时长向后顺延。

### 无效配置

一个被其类型拒绝的已存储 Source 配置会禁用该 Source 实例。
