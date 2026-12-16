---
title: "Navan 借助 Cursor Cloud Agents 将一个月迁移缩短到一周"
linkTitle: "Navan 迁移缩至一周"
date: 2026-10-16
originalTitle: "Navan cuts a month-long migration down to a week, without freezing the codebase"
sourceUrl: "https://cursor.com/blog/navan"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [协作流程, 多智能体, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，抽取正文 prose 区域，删去导航、日期与阅读时长行、目录、Contact sales 按钮和侧栏客户数据卡片等网页元素；原文存为 original.md。

**内容摘要**：Navan 最近一次升级到 Spring Boot 4 的迁移涉及 8 个应用和 15 个库，在约一周内完成且没有冻结开发；两年前类似迁移耗时一个多月，一次糟糕的合并还让 master 分支锁了一天。Navan 用 Cursor Cloud Agents 让迁移计划一次制定后在自托管机器上对 8 个应用并行执行，智能体使用内部工具并启动浏览器点击验证改动。GitHub 相关工作跑在 Cursor 托管基础设施上，Snowflake 和 Slack 的内部 MCP 跑在 Navan 自托管机器上，Automations、Skills 和 Memories 也在其上运行。目前 Navan 约有 200 人活跃使用 Cloud Agents，相比 2026 年 4 月增长 10 倍；产品团队称 Cursor 能按既有设计生成智能体 prompt，一名工程师接手了此前需要 2 到 3 名工程师多个 sprint 的功能，并在接手两个陌生代码库时节省约两天上手时间。评审仍由人负责，工程师做最终判断并负责合并。

**保留理由**：提供 enterprise 团队使用 Cloud Agents、自托管机器、内部 MCP、浏览器验证和异步自动化的完整落地案例与量化收益，是现有资料里没有的客户实践细节。

---

Navan 将历时一个月的迁移缩短到一周，且无需冻结代码库

Navan 最近一次迁移涉及 8 个应用和 15 个库，在约一周内完成，且没有冻结开发。两年前，一次类似的迁移耗时一个多月，一次糟糕的合并还让 master 分支被锁了一整天。区别在于 Cursor 的 Cloud Agents：它让 Navan 可以一次性规划迁移，并在自己的自托管机器上对 8 个应用并行执行，而不是由一名工程师独自完成。

## 8 个应用的迁移一周完成，而非一个月

两年前，将 Navan 的代码库迁移到新的 Spring 版本花了高级资深软件工程师（Sr. Staff Software Engineer）Rahul Popuri 一个多月的时间。在此期间，不完整的推送和回滚让 master 分支被锁了一天。锁解除后干扰也没有结束：其他工程师几天后仍在追赶合入改动。更大的代价不是这次锁定本身，而是工程师把一个月的时间花在迁移上，而没有用于发布功能或修复 bug。

Navan 最近一次迁移到 Spring Boot 4 在约一周内完成，对进行中的开发干扰更小。借助 Cursor，Rahul 提前规划了升级，然后将每个组件委派给运行在 Navan 自托管机器上的 Cloud Agents，因此 8 个应用和 15 个库是同时推进的，而不是一个接一个。agent 使用了 Navan 的内部工具，并在同样的机器上启动浏览器点击走完流程，以验证它们的改动。

「过去，一次糟糕的合并就会让多条工作流停滞。这一次，我有八个应用同时推进，同时把对进行中开发的干扰降到最低。」

Rahul Popuri

高级资深软件工程师，Navan

Rahul 并不是在盯着单个任务运行。他同时在监控多个 agent 升级不同的应用，他说这种规模的并行工作即便在几个月前也是不可能实现的。

## Cloud Agents 承担真正的工作负载

Rahul 把几乎所有工作都搬到了 Cursor 的 Cloud Agents 上。GitHub 相关的工作运行在 Cursor 管理的基础设施上。用于 Snowflake 和 Slack 的内部 MCP 运行在 Navan 自己的自托管机器上，agent 也可以在那里启动浏览器来验证自己的改动。自动化（Automations）、技能（Skills）和记忆（Memories）构建在这套配置之上，因此评估循环和迁移可以异步持续进行，无需有人盯着。

这种模式此后扩展到了远超一名工程师的规模：Navan 现在约有 200 人活跃使用 Cursor 的 Cloud Agents，自 2026 年 4 月以来增长了 10 倍。

在使用 Cursor 之前，Navan 的工程师围绕之前的编程 agent 搭建了真正的基础设施，但它需要有人始终在一台桌面电脑上开着会话。这排除了 Navan 所需的并行、异步工作方式。

## 同样的杠杆效应也出现在产品团队

在产品侧，负责费用和账单的资深软件工程师 Elton Yang 从一段简单描述开始，构建用于费用和账单工作流的新 agent。Cursor 会遵循团队既有的设计模式并自行编写 agent 的提示词，这意味着测试当天就能开始，而不必先花数小时手写初始提示词。

「我们甚至不再需要自己写 agent 的提示词了。Cursor 遵循我们之前的设计，当天就能让一个 agent 工作起来。」

Elton Yang

资深软件工程师，Navan

这一转变改变了一个小团队能够承担的工作。在许多工程师离开 Navan 专属 AI agent 团队后，一名工程师接手了此前需要 2 到 3 名工程师跨多个 sprint 完成的功能工作。最明显的例子之一是手动关联银行：这一名工程师用 React 重建了一个 Angular 表单，并构建了连接它的后端，在任务需要时从仅后端工作扩展到全栈工作。这个由个人负责的工作流得以聚焦于新功能，而不是滑向纯粹的维护。

Cursor 也改变了为同事代班的样子。当 Elton 因同事休假而不得不接手两个他不太熟悉的代码库时，Cursor 为他完成了调查工作，在 Elton 打开任何一个文件之前就拉取了日志和数据库记录，并梳理出了问题。

「我对这两个代码库都不太熟悉。我说：『这是问题，帮我弄清楚。』它拉取了日志和数据库，然后像我已经在那个仓库里待了几个月一样带我走完了整个过程。」

Elton Yang

资深软件工程师，Navan

这在两个代码库上节省了大约两天的上手时间，也省去了从零学习它们带来的压力。

评审仍然由人负责。Elton 把 agent 当作结对程序员，而不是编程神谕：他在 agent 运行时观察其推理，并在一发现错误假设时就立即纠正。代码生成后，会和其他任何代码一样经历相同的人工和 AI 评审、测试与预发环境流程，复杂变更是先在生产环境之前于预发环境验证。agent 负责规划和执行工作，但工程师做出判断并负责最终合并。

---

如果你正在做过去需要整个团队并冻结代码库的迁移或并行工作流，请[联系我们](https://cursor.com/contact-sales?source=customers)开始 Cursor 试用。
