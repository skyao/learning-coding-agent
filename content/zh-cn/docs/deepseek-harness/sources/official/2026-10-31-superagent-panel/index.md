---
title: "dsh-superagent 设计文档 005：面板"
linkTitle: "superagent 面板"
date: 2026-10-31
originalTitle: "005 Panel"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/005-panel.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [产品形态, 协作流程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 005 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。已翻译。

**内容摘要**：005 Panel 说明在 DeepSeek Harness Web 侧栏的 Superagent 面板。面板按三个问题组织：有什么需要我处理、系统是否健康、一项工作的历史。标签页为 Overview、Source、Trigger、Eval、Execution、Settings；设置分为 Sources、Eval、Execution、Prompts、Deployment 五组，Prompts 组可对比完整 prompt 并标记 Default updated。顶部搜索可按文本、id、飞书消息 id 或链接查找 Trigger，也可按 `#12` 或 GitHub URL 查 Thread。文末列出七条设计原则，如 Quiet by default、Honest state、One place per concept。

**保留理由**：提供 007 没有的人工监督界面的信息架构和设计原则，说明人在哪里介入（重试、停止、重新评估、暂停处理）。

---

005 面板

在 DeepSeek Harness Web 侧栏中打开 **Superagent** 来监督智能体。面板优先展示需要人处理的工作，然后是系统健康状况和历史。本文建立在 [000 Philosophy](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/000-philosophy.md) 到 [004 Prompts](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/004-prompts.md) 的基础上。

## 三个问题

打开面板会按以下顺序回答三个问题：

1. 现在有什么需要我？
2. 系统是否健康、是否在做正确的事？
3. 一项工作从 Trigger 经 Eval 到 Ticket 的历史是什么？

## 标签页

标签页跟随工作流：**Overview**、**Source**、**Trigger**、**Eval**、**Execution** 和 **Settings**。在仓库与账户 setup 成功之前，Overview 显示缺少什么，并链接到相关的设置。

| 标签页 | 显示内容 |
| --- | --- |
| Overview | 需要行动的 Ticket、系统问题、最近 24 小时的活动计数，以及 Executor 负载。每个块链接到其详细页面 |
| Source | Source 状态、setup 问题和非零计数。Filtered Trigger 和 dropped 消息覆盖与 Overview 相同的 24 小时窗口 |
| Trigger | 按 Subscribed、Evaluating、New Triggers in 24 h 或 All Threads 过滤的 Thread。每个 Thread 按最新在前显示其 Trigger、Decision 和 Subscription |
| Eval | 带原因和匹配规则的 Decision |
| Execution | Executor 状态、Pause processing，以及按 Open、Pending、Working、Waiting for a Trigger 或 Ended 过滤的 Ticket。Ticket 详情显示 action、授权、等待中的 Input、Subscription 和 Assignment |
| Settings | Sources、Eval、Execution、Prompts 和 Deployment。每组包含其保存历史 |

### 阅读单条记录

一条 dropped 消息链接到它的 Ticket，没有 Ticket 时链接到它的 Thread。Source 页面说明它的对话是消失了，还是 Source 停止接收它。

一个仍由 Executor 拥有的人工跟进会标记为 **Delivered to Ticket**，不经过 Eval。Thread 也显示交回原因和仅作上下文的 Subscription。**Evaluate again** 可以把该跟进送入 Eval，或重试一个没有有效判断的 Trigger：被其 Source 过滤的、Eval 不可用的，或一条既没有非 stop 的 Decision 也没有 Executor 确认的已投递消息。

Ticket 详情显示来源 Trigger、Decision 及原因、scope 和 Policy 版本。Assignment 和次要详情折叠在即时操作之下。**Retry** 可用于失败的 Input 投递，或在被阻塞或失败的 Report 之后等待人的 Ticket。已结束的 Ticket 显示结果，例如 **Pull request merged** 或 **Stopped by a person**。

## 设置分组

- **Sources：** 每个 Source 一张卡片，含其开关、字段和已验证的账户 facts。GitHub 还为新 Issue、pull request、评论和默认分支 CI 提供全接收（receive-all）开关。轮询与读取限制在 Advanced 下。
- **Eval：** Policy 版本和规则，随后是 **On each Source** 和 Eval 设置。每个 Source 标签页包含其允许列表、成员关系同步、准入表和 bot 列表。同步在启动时和点击 **Sync now** 时运行。准入表区分接收范围、发送者成员关系和消息是否点名智能体。Eval 设置选择接受模式、超时和评估模型。
- **Execution：** worker 模型、并发、目录根、prepare 命令和被阻止的命令。点击可用变量会把它插入 prepare 命令。
- **Prompts：** **Edit** 修改 team section、内置部件和 skill。**Full prompt** 显示拼装后的文本，并与已保存的文本或默认值对比。**History** 列出各版本。被编辑过的内置部件标记为已更改，并可重置；模板列出其必需的占位符。

  一次改变被覆盖默认值的升级会把它标记为 **Default updated**（默认内容已更新）。面板在团队文本上方对比新旧默认值。如果没有记录旧默认值，则改为把团队文本与新默认值对比。选择 **Keep my text** 或 **Use the new default**。被移除部件的覆盖列在标签栏下方，并在下次保存时丢弃。
- **Deployment：** 启动问题及 **Check again**、状态目录和机器限制。已保存的限制无需重启即生效。DeepSeek Harness Plugin Manager 暴露同一页面。

## 搜索

顶部搜索按文本、id、Feishu 消息 id 或存储的链接（例如 GitHub 评论 URL）查找 Trigger。原始消息中缺失的 Feishu 链接，只有在宿主于当前进程生命周期内读取它之后才可搜索。

搜索也按 `#12` 或 GitHub URL 之类的引用查找 Thread，并按标题或匹配的 Thread 查找 Ticket。

## 原则

1. **专注于重要的事。** 每个元素都回答三个问题之一，否则就移除。只有当一个数字会改变监督者的行为时才显示它。
2. **精确的定义。** 分类有可检查的定义、互斥且覆盖所有情况，就像 Ticket 阶段那样。标签说明一行在等谁、需要什么，而不是内部状态码。
3. **每个概念只在一处。** Source 状态属于 Source；Thread 和 Trigger 属于 Trigger；Decision 属于 Eval；Ticket 属于 Execution。设置按其配置的概念分组。Overview 汇总这些页面并链接到它们，而不是变成另一个详细视图。
4. **领域结构。** 面板使用领域术语。内部标识符只出现在折叠详情中，在能解析时用名字替换标识符。
5. **诚实的状态。** 一个计数等于它链接到的列表长度，且没有任何状态与其他事实矛盾。
6. **默认安静。** 健康状态不占额外空间。问题必须可操作；一次性的网络错误不算。需要人的行直接提供其操作。页面说明保持一句话，更多细节放进 (?) 提示。破坏性操作需要确认。
7. **一致的控件。** 使用 DeepSeek Harness 的设计 token 和控件行为。同一信息在整个面板中应看起来相同。每个设置块有一个保存栏，仅在存在改动、保存进行中或保存失败时可见。
