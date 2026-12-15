---
title: "构建自动运行的 Agent"
linkTitle: "自动运行的 Agent"
date: 2026-03-05
originalTitle: "Build agents that run automatically"
sourceUrl: "https://cursor.com/blog/automations"
author: "Jack Pertschuk, Jon Kaplan & Josh Ma"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 运行环境, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 推出 Cursor Automations，可按计划或由 Slack 消息、新建 Linear issue、合并的 GitHub PR、PagerDuty 事件等触发器启动，也支持用 webhook 自定义事件。触发后 agent 在云沙盒中运行，使用已配置的 MCP 和模型并验证自身输出，还带有 memory 工具从历史运行中学习。文中列举 Cursor 内部实践：安全审查在每个 push 到 main 时运行并把高风险发现发到 Slack；agentic codeowners 按影响范围分类风险、自动批准低风险 PR 并为高风险 PR 分配最多两名评审；PagerDuty 触发的故障响应通过 Datadog MCP 调查日志并附上修复 PR。还描述了每周变更摘要、测试覆盖率、bug 报告分诊等日常任务，以及 Rippling 每两小时运行的 cron agent。

**保留理由**：提供 Cursor Automations 的触发方式、云沙盒与 memory 机制，以及 Cursor 内部多种自动化工作流的具体配置与运作细节。

---

构建自动运行的 Agent

Jack Pertschuk, Jon Kaplan & Josh Ma

[视频：演示（Mux 播放 ID 00QMZHDmPVrg00wxQglgnYXlXZ639VpcYzMR1g314vvvs）](https://stream.mux.com/00QMZHDmPVrg00wxQglgnYXlXZ639VpcYzMR1g314vvvs.m3u8)

我们推出 Cursor Automations，用于构建全天候运行的 agent。

这些 agent 按计划运行，或由事件触发，例如发送的 Slack 消息、新建的 Linear issue、合并的 GitHub PR 或 PagerDuty 事件。除了这些内置集成外，你还可以使用 webhook 配置自己的自定义事件。

> 我喜欢自动化既能解决立竿见影的小问题，也能处理更复杂的工作流。我可以在几秒钟内安排好那些显而易见的事情，但在需要时仍保有完全的灵活性，可以接住任何 webhook，或接入自定义 MCP。

Trent Haines

软件工程师，Decagon

## 升级软件工程流水线

随着编码 agent 的兴起，每位工程师都能产出多得多的代码。但代码审查、监控和维护还没有以同样程度提速。在 Cursor，我们一直使用自动化来帮助扩展开发生命周期中的这些其他环节。

调用时，自动化 agent 会启动一个云沙盒，使用你已配置的 MCP 和模型遵循你的指令，并验证自己的输出。agent 还能使用一个记忆工具（memory tool），让它从过去的运行中学习并随着重复而改进。

过去几周，我们在 Cursor 自己的代码库上运行了更多自动化 agent，从中浮现出两类自动化。

## 审查与监控

自动化非常适合审查变更。它们能够捕获并修复从风格小问题和格式不一致到安全漏洞和性能回归的各种问题。

事实上，[Bugbot](https://cursor.com/docs/bugbot) 在许多方面就是最初的自动化！它在 PR 打开或更新时运行，每天被触发数千次，自首次发布以来已捕获数百万个 bug。自动化让你可以针对不同目的自定义各种审查 agent。以下是我们 Cursor 内部使用的三个：

**安全审查（Security review）**

我们的安全审查自动化在每次推送到 main 时触发。这样，agent 可以运行更长时间以发现更细微的问题，而不会阻塞 PR。它会审计差异中的安全漏洞，跳过 PR 中已讨论过的问题，并将高风险发现发布到 Slack。该自动化已在 Cursor 捕获了多个漏洞和严重 bug。

![安全审查自动化](images/img-01-e0e5ba.png)

**agentic codeowners**

在每次 PR 打开或推送时，此自动化根据影响范围（blast radius）、复杂度和基础设施影响对风险进行分类。低风险 PR 会自动批准。较高风险的 PR 会根据贡献历史分配最多两名评审。决策会在 Slack 中汇总，并通过 MCP 记录到 Notion 数据库，以便我们审计 agent 的工作并调整指令。

**事件响应（Incident response）**

当由 PagerDuty 事件触发时，此自动化会启动一个 agent，该 agent 使用 Datadog MCP 调查日志，并在代码库中查找近期变更。然后，它会在 Slack 频道中向我们的值班工程师发送消息，附上相应的监控消息以及包含建议修复的 PR。这显著减少了我们的事件响应时间。

## 日常杂务

我们还发现自动化适用于日常任务和知识工作，这些工作需要在不同工具之间拼接信息。

**每周变更摘要**

此自动化每周在 Slack 发布摘要，总结过去七天内仓库中有意义的变更。agent 会突出显示主要合并的 PR、bug 修复、技术债务以及安全或依赖更新。

**测试覆盖率**

每天早上，一个自动化 agent 会审查最近合并的代码，并找出需要测试覆盖的区域。它会在添加测试时遵循现有约定，并仅在必要时更改生产行为。然后，agent 会在打开 PR 前运行相关测试目标。

**bug 报告分诊**

当 bug 报告进入某个 Slack 频道时，此自动化会检查是否重复，并使用 Linear MCP 创建一个 issue。随后 agent 在代码库中调查根本原因，尝试修复，并在原线程中回复摘要。

## Rippling 如何使用自动化

Cursor 之外的团队已经开始构建自动化。Rippling 的 Abhishek Singh 搭建了一个个人助理。他全天将会议记录、行动项、TODO 和 Loom 链接丢进一个 Slack 频道。一个 cron agent 每两小时运行一次，将其与他的 GitHub PR、Jira issue 和 Slack 提及一并读取，跨来源去重，然后发布一份整洁的仪表盘。

他还运行由 Slack 触发的自动化，用于从线程创建 Jira issue 以及总结 Confluence 中的讨论。Singh 和 Rippling 已将自动化的使用扩展到事件分诊、每周状态报告、值班交接等任务。最有用的自动化会在团队内共享。

> 自动化让我工作中重复的部分变得容易外包。通过构建自动化来汇总任务、处理文档更新和回复 Slack 消息，我可以专注于真正重要的事情。任何事都可以成为一个自动化！

Tim Fall

高级主任软件工程师，Rippling

## 创建你的软件的工厂

所有这些自动化都由云 agent 驱动，它们[使用自己的计算机](https://cursor.com/blog/agent-computer-use)来构建、测试和演示自己的工作。现在，你可以通过配置 agent 持续监控并改进你的代码库，来构建[创建你的软件的工厂](https://cursor.com/blog/third-era)。

> 我们使用 Cursor Automations 配合 Runlayer MCP 和插件构建了我们的软件工厂。我们比规模五倍于我们的团队行动更快，因为我们的 agent 拥有合适的工具、合适的上下文和合适的护栏。

Tal Peretz

联合创始人，Runlayer

在 [cursor.com/automations](https://cursor.com/automations) 创建自动化试试，或从[模板](https://cursor.com/marketplace#automations)开始。在[文档](https://cursor.com/docs/cloud-agent/automations)中了解更多。
