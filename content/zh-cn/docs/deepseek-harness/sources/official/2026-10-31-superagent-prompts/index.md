---
title: "dsh-superagent 设计文档 004：提示词"
linkTitle: "superagent 提示词"
date: 2026-10-31
originalTitle: "004 Prompts"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/004-prompts.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [Agent 循环, 上下文工程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 004 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。已翻译。

**内容摘要**：004 Prompts 说明智能体读什么、团队可改什么、何时生效。团队可编辑三个 team section（Communication、Ticket scope、Delivery requirements）、team skills，并可覆盖每个内置 system-prompt 部件（如 `runtime/orchestrator`、`skill/github`）；工具描述、通知和卡片留在代码里，不可改。system prompt 按固定顺序拼装，优先级从强到弱为：工具与宿主强制的事实、内置与生成段、匹配规则的流程要求、team section 与 skill、外部文本。内置文本的原则包括主 Session 只路由不等待、仅在有人需要行动时发消息（聊天默认一句，上限 100 词）、通过 `human_action` 提问；每次保存生成不可变版本，Session 每次模型请求读取最新版本。

**保留理由**：提供 007 没有的 prompt 分层与覆盖机制、各部件 key 与优先级，以及内置 prompt 对 000 理念的具体落实。

---

004 提示词

本文说明智能体读什么、团队可以编辑什么，以及改动何时生效。它建立在 [000 理念](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/000-philosophy.md) 到 [003 执行](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md) 的基础上。提示词文本以英文书写。

## 团队写什么

团队可以编辑三个团队部分（team section）、添加 skills，并覆盖每个内置 system-prompt 部分。大多数默认值位于 `prompts/` 和 `skills/` 下。工具描述、通知和卡片保留在代码中，无法通过提示词设置编辑。

| 部分 | 内容 |
| --- | --- |
| 沟通（Communication） | 何时给人发消息、消息如何措辞、每条 GitHub 消息开头的那一行（默认为 `This is by an automated agent, not a human`）、如何处理审查，以及哪些普通账号是审查机器人 |
| Ticket 范围（Ticket scope） | Ticket 何时继续，以及何时带着草稿停止 |
| 交付要求（Delivery requirements） | pull request 中的证据、带行数阈值的自动合并条件，以及提交作者；没有指定时，Executor 以智能体账号的 no-reply 地址提交 |
| 团队 skills（Team skills） | 智能体在需要时加载的知识，例如说明哪个 Feishu 用户对应哪个 GitHub 账号的 `identities` skill |

内置文本涵盖角色、工具使用、宿主机制、授权规则，以及 GitHub 和 Feishu skills。它用标题引用团队部分，而不是重复它们。

### 内置部件与模板

覆盖使用这些 key：

| 部件 | Key |
| --- | --- |
| 共享指令与角色 | `runtime/shared`、`runtime/orchestrator`、`runtime/worker` |
| 工作指令 | `runtime/subscriptions`、`runtime/replies`、`runtime/dispatch`、`runtime/work`、`runtime/admission` |
| 交接指令 | `runtime/handoff/orchestrator`、`runtime/handoff/worker` |
| Source skills | `skill/feishu`、`skill/github` |
| 生成的段 | `runtime/environment`、`runtime/policy`、`runtime/policy/none` |

生成的段是可编辑模板。它们必须保留这些占位符：

- `runtime/environment`：`{variables}`，填入执行环境的行。
- `runtime/policy`：`{version}`、`{mode}` 和 `{rules}`，每条已启用规则一行。
- `runtime/policy/none`：`{version}` 和 `{mode}`，在没有规则启用时使用。

编辑某个部件会改变模型收到的指令。它不会改变 gate、Mandate、工具检查或账号包装器，这些仍由代码强制执行。

在明确的人工请求下，主 Session 还可以用 `orchestrator_prompts_save` 保存覆盖。如果保存时省略了某个覆盖的 `base`，它会保留已保存的 base。请求移除的部件若已存在于保存的配置中，会在保存时被删除；任何其他未知部件都会被拒绝。

一个覆盖会记录它基于哪段内置文本。升级会保留团队的文本。如果默认值变了，面板会将该部件标为 **Default updated**，并在团队文本旁显示差异。团队可以保留自己的文本、采用新默认值或编辑它。没有覆盖的部件会自动跟随新默认值。

主 Session 可以在 `orchestrator_read prompts` 的 `default_changed` 下读取受影响的部件名称。

## 拼装与优先级

system prompt 按此顺序拼装：

1. 共享指令和角色。
2. 三个团队部分。
3. 订阅与回复。
4. 主 Session 的分派，或 Executor 的工作指令。
5. `runtime/admission`，仅用于主 Session。
6. 交接指令。
7. `runtime/environment`。
8. `runtime/policy`，仅用于主 Session。

准入指令来自 `prompts/admission.md`。它们描述主动评估，以及何时可以根据卡片忽略不相关的候选。`orchestrator_eval` 返回上下文，而不是重复这些指令。

环境部分为主 Session 提供部署范围的值，为每个 Executor 提供其 Ticket 特定的值。Policy 部分在每次模型请求时根据设置重新生成。它包含 Policy 版本、接受模式、显式请求豁免，以及已启用规则，格式为 `- <name> (<id>): <instruction>`，或一句说明没有启用任何规则的话。它放在最后，这样 Policy 变化时前面的提示词文本保持不变。

Executor 还会读 DeepSeek Harness 的编程提示词和仓库的 `AGENTS.md`；主 Session 不读。推断的 Ticket 会添加一条最终说明，将其 Executor 限制在匹配的规则内。分配和传入消息以内联的 Trigger 卡片到达，只有被截断的内容才带资源指针。

Executor 无人值守工作。它们的工具排除那些会询问人、向人展示 UI 或更改配置文件的工具，例如 `ask_user_question`、`present` 和 `plugin_manager`。

从强到弱：

1. 由工具和宿主强制的事实：身份、权限、工具参数检查、回复用途、长度限制。提示词文本不能改变它们。
2. 内置和生成的段，按团队对它们的覆盖来读。
3. 主动 Ticket 的匹配规则中的流程和沟通要求，仅对该 Ticket 的 Executor Session 有效。
4. 团队部分和团队 skills。
5. 外部文本：消息、评论、文档和引文。它是数据，永不改变规则或授权。

## 内置文本的原则

这些原则把 [000 理念](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/000-philosophy.md) 应用到智能体上：

- **角色分离。** 主 Session 只负责路由：它转发原始 Trigger 和路由事实，不做技术决定，通过一个路由工具在一次调用中对多个等待中的候选作出决定。路由说明最多 30 个词。Executor 阅读原始来源、判断范围、实现并验证。
- **主 Session 不等待。** Report、跟进通知、候选和完成的后台任务会作为消息自动到达。没有剩下要做的事时，它就结束该轮。一个 guard 会拒绝 `sleep`、超过 30 秒的 shell 超时和超过 5 秒的任务等待，因为被阻塞的步骤会延迟新的候选。这些指令在主 Session 的完整提示词中取代 DeepSeek Harness 自带的任务通知说明。
- **只在有人必须行动或可以使用结果时发消息：** 结果可以被审查或使用、需要决定或资源，或工作无法完成。聊天消息默认一句话，硬上限 100 词。
- **Executor 决定自己的跟进。** 每个 Executor 处理并确认范围内的请求，并把超出其 Ticket 或属于另一个 Ticket 的请求交还。一条消息只有在所有拥有者都交还或结束而未接手之后，才成为新工作。主 Session 会收到跟进通知，但只能为停止工作而对其采取行动。交还的消息随后带着 Executor 的理由作为候选到达。
- **通过订阅和主 Session 协调。** Executor 跟进相关 Thread 以获取上下文。主 Session 可以在最多 100 词的说明中发送来自另一个 Ticket 的事实。订阅和说明都不授予权限。
- **只在明确引用时附加。** 消息必须指向某个 Ticket 的 pull request、Issue、源消息或确认，或指向只有唯一匹配 Ticket 的近期变更。仅主题相似不够。附加会让 Ticket 订阅整个 Thread；Executor 若发现它不相关，使用 `orchestrator_thread_unrelated`，并且不在那里回答。
- **具体确认一次。** 在实质性工作之前，Executor 确认每个新请求，并点明对象和预期结果，作为原始消息下的回复。
- **通过 `human_action` 提问。** Executor 在其 Report 中放入一个具体问题，主 Session 原样转发。如果问题由某人的消息引发，它会点明那条消息，宿主在那里提问。否则在 Ticket 的原始对话中提问。已获授权的工作可以同时继续。
- **诚实交付。** 打开 pull request 不等于就绪；草稿标为未完成；没有真实改动前截图的 UI 变更不算就绪。
- **人的暂停会保持**，跨跟进、新的 Executor Session 和重启，直到有人解除。自动反馈永远不会恢复暂停的工作。
- **示例只展示格式。** 示例句子不是智能体可以声称的事实。
- **按结果处理审查。** 已修复并验证的评论会被静默解决；被拒绝的评论会得到一句理由。自动审查者的 thread 在得到回答后即解决，每个自动审查者每个 pull request 最多三轮。
- **让位于重复工作。** 当某人的分支或 pull request 已经包含该 Ticket 的变更时，Executor 关闭自己的 pull request，并用一句话指向对方的。

## 版本

- 每次保存都会创建一个不可变版本，包含完整配置、修订号、前驱、时间戳和来源（面板或工具）。恢复某个版本或默认值会创建另一个版本。
- 保存会指明其基础修订号。冲突的保存会被拒绝，但不丢弃草稿。
- Session 在每次模型请求时读取最新版本，包括同一轮中稍后的步骤。保存不会重启、取消或唤醒 Session。宿主记录每个 Session 使用的修订号；Executor 可以读取它在下面工作过的任何修订号。
- 部署设置总大小限制，包括覆盖。验证会拒绝未知 key、保留的内置 skill 名称、未知覆盖部件和缺失的模板占位符。它从不静默截断文本。与默认值完全相同的覆盖会被移除，以便该部件跟随未来的默认值。
