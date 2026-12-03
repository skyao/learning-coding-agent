---
title: "dsh-superagent 设计文档 002：授权"
linkTitle: "superagent 授权"
date: 2026-10-31
originalTitle: "002 Authorization"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/002-authorization.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [安全, 协作流程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 002 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。已翻译。

**内容摘要**：002 Authorization 说明谁能启动工作、工作范围多大：Trigger 走两条路径，Eval（经 gate 判定）或 Subscription 扇出（只作上下文，不授予新权限）。Strength 分 explicit、inferred、not admitted；每个 Source 的 Policy 带一张 admission table，按接收范围和三种单元格（名单内未 @、名单外 @、名单外未 @）决定为 explicit、inferred 或 ignore。accept mode 有 `off`、`observe`（默认）、`auto` 三档，Policy version 变化会丢弃运行中的 Eval 并向受影响的 Ticket 发 policy-changed Input。Mandate 只有 accept、人的 stop、再验证失败三种变更方式；Eval 超时重试两次，第三次超时记为 `unavailable`。

**保留理由**：提供 007 中未展开的授权与准入规则（admission table、accept mode、Mandate 再验证、跟进消息归属与交还）。这是 000 理念里"何时行动"的具体机制。

---

002 授权

授权决定谁可以启动工作，以及该工作可以包含什么。本文建立在 [001 领域模型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md) 之上。

宿主强制执行允许名单、规则和 Mandate。消息、评论和引用的文档是决策的输入；它们不能改变这些权限。

## Trigger 的两条路径

### Eval：决定是否启动工作

Source 记录一条消息是否针对智能体：`mention` 表示提及机器人或智能体账号，`direct` 表示直接消息。gate 检查发送者和 Source 的 Policy：

- 名单内的人向智能体发话，构成显式请求。
- 一个人在已有 Ticket 的 Thread 上跟进，遵循下面的规则。
- 其他人类消息按其接收范围使用准入表。
- Source 机器人名单上的机器人可以产生推断候选，绝不是显式请求。其他机器人不予准入。

### Subscription：继续已有的工作

订阅 Thread 上的每条消息都会作为上下文到达其订阅的 Ticket，包括来自机器人和 CI 的消息。这种投递绕过 gate，不授予新权限。每个 Ticket 仍受其 Mandate 限制。

一个人在某个 Ticket 自己的 Thread 上发的消息，归该 Ticket 的 Executor 决定。当主 Session 把一条消息附加到某个 Ticket 时，同样如此。消息由 Executor 拥有期间，它不经过 Eval，也得不到 Decision。每个 Executor 要么在 Ticket 范围内处理请求，要么将其交还，以便路由到别处。

只要 Ticket 还存活，所有权就继续存在，即使有人移除了它的 Subscription。它也包括一个不是被人停止而结束、且有消息在等待其恢复的已结束 Ticket。

主 Session 会收到跟进通知。消息由 Executor 拥有期间，主 Session 只能按该人的请求停止工作；接受、附加、忽略和重新排队都会被拒绝。停止仍要通过 gate，并带有下文描述的跟进强度。

### 交还与释放跟进消息

当一条消息要求超出 Ticket 范围的工作，或属于另一个 Ticket 时，Executor 交还它一次。Ticket 保留其 Subscription。如果附加的 Thread 不相关，Executor 交还它在那里拥有的消息。

一条消息只有在没有任何 Ticket 仍拥有它之后，才进入新的 Eval。它的候选包含各 Executor 的理由。gate 将其视为该 Thread 上的普通消息来判定，主 Session 可以接受它、把它附加到别处或忽略它。交还一条 Ticket 并不拥有的消息，例如机器人消息或人已经发给 Eval 的消息，不会排入任何东西。

当 Ticket 结束时，它释放其 Executor 未读取或未接手的跟进消息。这包括从未投递给 Executor 的消息，以及在其最后一次 Report 或轮次结束之后投递、且它既未确认、未回答也未交还的消息。每条被释放的消息在没有其他 Ticket 拥有它时进入 Eval。停止只结束被停止 Ticket 的工作。

被停止的 Ticket 不会再次把它的停止消息发给 Eval，除非另一个 Ticket 将其交还。停止它的主 Session 可以把消息的其余部分作为新工作接受。

人可以从面板把一条被拥有的跟进消息发给 Eval。如果主 Session 随后把它附加回一个存活的 Ticket，Executor 会再次收到它。当没有任何有效判定覆盖该消息时，面板也提供重新评估。

### 仅作上下文的订阅

Executor 可以跟进一个相关 Thread（例如另一个 Issue 或 pull request）以获取上下文。它的消息到达 Ticket，但不授予权限或跟进强度。那里的人类消息不会恢复已结束的 Ticket，除非主 Session 附加了来自该 Thread 的消息。主 Session 关于其他工作的说明也仅作上下文。

没有到达任何 Ticket 的人类消息，包括其 Ticket 被人停止的 Thread 上的消息，走 Eval 路径。机器人消息独立于它们向订阅 Ticket 的投递，走那条路径。

## 强度

| 强度 | 情形 |
| --- | --- |
| explicit | 名单上的人向智能体发话，或在已有 Ticket 的 Thread 上跟进；准入表中设为显式请求的单元格 |
| inferred | 名单外的人在已有 Ticket 的 Thread 上跟进，除非其准入表单元格为 explicit；准入表中设为推断候选的单元格；Source 机器人名单上的机器人发来的、向智能体发话或到达 Source 接收所有消息之处的消息 |
| not admitted | 任何其他机器人的消息、准入表忽略的一切，以及接受模式为 `off` 时的所有推断情形 |

对于名单外的人，显式准入单元格优先，即使在有 Ticket 的 Thread 上也如此，并且在所有接受模式下都有效。否则其跟进为推断，在 `off` 模式下不予准入。仅在上下文目的下跟进的 Thread 上的消息，使用准入表而不是跟进强度。

## 准入

每个 Source 的 Policy 都有一张准入表。它的行是接收范围：

- **Feishu：** 每个配置的聊天、机器人从中收到提及的其他聊天，以及直接消息。只有在 Feishu 卡片上将 **其他群** 设为 **仅 @** 时，才会接收其他聊天。
- **GitHub：** 新 Issue、新 pull request、评论以及默认分支的 CI。

一行最多有三个单元格。每个单元格决定一条消息成为显式请求、推断候选还是什么都不是：

| 单元格 | 选项 | 默认值 |
| --- | --- | --- |
| 名单内，未向智能体发话 | inferred、ignore | inferred |
| 名单外，向智能体发话 | explicit、inferred、ignore | ignore |
| 名单外，未向智能体发话 | inferred、ignore | ignore |

未发话消息的单元格仅在 Source 接收所有消息的地方可用，例如设为 **全部消息** 的 Feishu 聊天，或启用了全量接收开关的 GitHub 范围。CI 结果没有发送者，因此其行只提供最后一个单元格。机器人消息使用机器人名单，而不是这些单元格。

把名单外发话单元格设为 explicit，可让该范围内的任何人通过提及智能体来请求工作。这对专门的支持聊天很有用。推断候选仍取决于接受模式。跟进通常绕过此表，但显式单元格仍授予 explicit 强度。

准入表是 Policy 版本的一部分。削弱某个单元格不会立即停止在其下被接受的开放 Ticket。当这些 Ticket 在恢复前被再验证时，它可以撤销它们的 Mandate。

### 机器人与自动审查者

宿主将 GitHub App、以 `[bot]` 结尾的登录名和 Feishu 机器人识别为机器人。Source 可以列出诸如 `dependabot[bot]` 的机器人，它们的消息可以成为推断候选。它们必须向智能体发话，或在接收所有消息的范围内发帖。它们不能发出显式请求或停止 Ticket。

使用普通账号的自动审查者，在宿主看来算作人。其评论会到达订阅的 Ticket 并产生跟进通知。团队提示词文本必须把这类账号标明为自动审查者。

## 路由候选

主 Session 用 `orchestrator_route` 路由显式候选。一次调用可以包含多个接受、附加、停止或忽略决定。每一项独立处理：被拒绝的项或缺失的字段不会阻止其他项运行。

推断候选通常需要完整评估。有一个捷径：如果它的卡片明显不涉及任何已启用的规则，例如普通聊天或无关讨论，主 Session 可以直接忽略它。Decision 记录 `ignoredFromCard`，以区别于规则评估。主 Session 在其 Policy 提示词部分读取已启用的规则。

接受推断候选始终需要评估。直接接受会拒绝 gate 未作为 explicit 准入的 Trigger。

## 接受模式与规则

接受模式是 Policy 的一部分：

| 模式 | 效果 |
| --- | --- |
| `off` | 任何推断都不会成为候选，例如未发话的消息、机器人的消息或名单外人的跟进 |
| `observe`（默认） | 评估推断候选；正面评估记录为带「would accept」标记的忽略，不实际接受任何东西 |
| `auto` | 对推断候选的正面评估会接受它 |

显式请求在所有模式下都有效。从 `observe` 开始，在查看记录的 Decision 后切换到 `auto`。每次评估对每条已启用规则恰好判定一次，无论是否匹配。主动接受需要至少一条匹配的规则。

每条规则描述一种主动工作。Ticket 的 Mandate 记录匹配的规则，其 Executor 会收到这些规则的名称和指令。

对于该 Ticket，规则的过程和沟通要求覆盖默认值。静默规则可以抑制确认；审查规则可以指定所需的审查者和合并前的批准。适用于每个 Ticket 的要求则应放在团队提示词部分。

## Policy 版本

规则、接受模式和每个 Source 的 Policy 构成 Policy 版本。每个 Mandate 记录其被接受时所处的版本。

版本变化会丢弃正在运行的 Eval，并再次排队它们的 Trigger。它还会向每个受影响的存活 Ticket 发送 policy-changed Input。该 Input 说明：

- 某条匹配的规则发生了变化（包括其新文本），或不再适用；
- 请求者可能不再能启动工作；或
- 主动工作不再被接受，例如因为模式从 `auto` 改变。

未受影响的 Ticket 不会收到通知。该变化不会立即撤销存活 Ticket 的 Mandate。

Source 配置与 Policy 分离。它控制什么进入系统：读取哪些聊天，以及某个范围接收所有消息还是只接收提及。Mandate 记录其 Source 和接收范围。恢复需要 Source 仍然监听该 Thread，但不要求它仍然接收那里的每条消息。

回复会在其 Source 关闭时等待。如果 Source 不再监听其目的地，回复会被丢弃。

对 Executor 可以如何处理自己结果的限制（例如何时可以合并）不决定谁可以授权工作。它属于智能体的指令，而不属于 Policy。

## 恢复与停止

已结束的 Ticket 保留其 Mandate。人在其某个自己的 Thread 上发的消息可以恢复同一工作，无需新的 Eval 或 Decision，无论发送者是谁。机器人和 CI 不会唤醒已结束的 Ticket。Executor 决定请求是否符合范围，若不符合则结束该轮。

只有三种操作会改变 Mandate：接受创建它，人的停止撤回它，再验证失败撤销它。被人停止的 Ticket 保持结束，不再收到任何东西。在那里请求工作需要新的接受。

### 恢复前的再验证

Source 必须仍然监听原始 Thread。其余检查取决于 Mandate 的依据：

- 显式跟进 Mandate 通过。
- 推断 Mandate 需要 `auto` 模式，且其匹配的规则仍然启用。
- 由表格单元格准入的 Mandate，必须按今天的表格和发送者成员关系仍能获得至少其原始强度。因此，把发送者从名单中移除，可能撤销通过名单内发送者单元格接受的 Mandate。
- 机器人的 Mandate 要求该机器人仍在 Source 的机器人名单上。推断的表格 Mandate 和机器人 Mandate 还需要 `auto` 模式及已启用的匹配规则。
- 其他 Mandate 要求发送者仍在 Source 的允许名单上。

如果再验证失败，Ticket 保持结束，并且不接收任何等待中的消息。每条消息都被视为未到达任何 Ticket；如果没有其他 Ticket 拥有它，它就进入 Eval。主 Session 不会被告知它到达了某个 worker。这在处理暂停之后也同样适用。附加到该 Ticket 会被拒绝，进一步的工作需要新的接受。

- **人在 Thread 中说「停止」是普通 Trigger，** 由 Eval 决定停止。Executor 不能宣称有人要求它停止。
- **在面板中停止是命令。** 它直接作用于 Ticket，并记录为手动停止。
- **等待条件属于 Source。** 诸如「N 小时内没有指派人」的条件会是一个自行等待并再次检查的 Source；Eval 从不等待。

## 当 Eval 没有完成时

时限从候选到达主 Session 时开始。等待投递的时间不计入，未投递的候选永远不会过期。

过期的 Eval 会将其 Trigger 排队以再次尝试。连续两次重试后，第三次过期记录 `unavailable`。评估失败也记录 `unavailable`；之后的 Trigger 可以启动新的 Eval。Policy 变化或针对过时 Policy 做出的决定会记录 `unavailable`，并立即在当前版本下重新排队该批。

`evals` health 条目报告过去一小时内未解决的 unavailable Decision。`scripts/dsh-superagent status` 包含该错误。

只有当 unavailable Decision 少于 24 小时、仍是其 Thread 上最新的 Decision、未被驳回，且该 Thread 既未排队也未在评估时，面板才会请求人工关注。人可以再次评估该 Trigger 或忽略该问题。
