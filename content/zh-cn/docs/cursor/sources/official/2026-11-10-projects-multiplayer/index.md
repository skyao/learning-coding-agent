---
title: "Projects 支持多人协作"
linkTitle: "Projects 多人版"
date: 2026-11-10
originalTitle: "Cursor Projects is now multiplayer"
sourceUrl: "https://cursor.com/blog/projects-multiplayer"
author: "Aryaman Khandelwal"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [协作流程, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；产品示意图为脚本渲染，抽取后只剩重复的标签文字（Teammates、Coordinators、Agents、Shared context 等），按原文保留；产品演示为 Mux 视频播放器，写成一行视频占位并保留播放地址。

**内容摘要**：Projects 在 9 月发布后迎来升级：现在支持多人协作，可把队友邀请进同一个 Project，与所有 agent 一起规划、开发和交付。文章称多 agent 系统此前只服务单个人，而 Projects 是为整个团队构建的多 agent 系统。共享层包含需求文档、图表、技术方案、mockup 等，一次对话里做出的决定对所有 agent 可见；每位成员仍保有自己的 coordinator 与 worker 对话及本地上下文。共享任务板显示谁在做什么、各人的 agent 在处理什么以及每个任务对应的 PR。共享工作区还带来跨队友的 agent 间通信，可提前发现重叠并商定工作顺序。文中以 on-call 交接为例：接手轮值的工程师的 coordinator 已知在办事项、未处理的 issue、待交接的事件与需要关注的频道和 Linear 看板。功能以 beta 形式即日起向所有 Cursor 用户推出。

**保留理由**：记录了 Projects 从单人工具转为团队协作空间的具体设计（共享上下文层、共享任务板、跨人 agent 通信），并给出一手 on-call 交接场景，是多人多 agent 协作形态的资料。

---

Cursor Projects 现在支持多人协作

Aryaman Khandelwal

9 月我们[推出了 Projects](https://cursor.com/blog/projects)，让工程师通过一个 coordinator 指挥一支 agent 队伍来承接大规模工作。今天 Projects 迎来重大升级：它现在支持多人（multiplayer）。把队友邀请进一个 Project，你们就能和所有 agent 一起规划、构建和交付。此前的多 agent 系统只服务一个人。Projects 是为整个团队构建的多 agent 系统。

[视频：产品演示 1（Mux 播放 ID vV21zY7yo1viGho3YhIwEqyfkg601BlCJOxr0002KhzPnA）](https://stream.mux.com/vV21zY7yo1viGho3YhIwEqyfkg601BlCJOxr0002KhzPnA.m3u8)

## 多人协作的多 agent 工作区

### Cursor Projects

队友

工程师

设计师

PM

coordinators

coordinator

coordinator

coordinator

agents

共享上下文

计划（Plans）文档（Docs）设计（Designs）任务（Tasks）技能（Skills）记忆（Memories）

### Cursor Projects

队友

工程师

设计师

PM

coordinators

coordinator

coordinator

coordinator

agents

共享上下文

计划（Plans）文档（Docs）设计（Designs）任务（Tasks）技能（Skills）记忆（Memories）

### Cursor Projects

队友

工程师

设计师

PM

coordinators

coordinator

coordinator

coordinator

agents

共享上下文

计划（Plans）文档（Docs）设计（Designs）任务（Tasks）技能（Skills）记忆（Memories）

（译注：以上三段是脚本渲染的产品示意图，抽取后只剩重复的标签文字；原文中最后一行把各标签连在一起写成 "PlansDocsDesignsTasksSkillsMemories"。）

团队协作软件从不缺，但讽刺的是，面向编码 agent 的却没有。Projects 是第一个让软件团队与其所有 agent 并肩工作的工作区，拥有共享的上下文、记忆和文档。共享任务板显示谁在做什么、每个人的 agent 在处理什么，以及每个任务背后的 PR，让人和 agent 都能获得统一、最新的视图。

## 面向整个团队的统一上下文系统

今天，agent 的上下文按人隔离，新团队成员必须在让 agent 开始工作之前建立并维护上下文。在 Project 中，每位队友仍然有与自己 coordinator 和 worker agent 的一对一对话，各自拥有本地上下文。在此之上，Projects 增加了一个共享上下文系统，存放需求文档、图表、技术方案、mockup 等。共享层只建一次，并随团队工作增长。在一个对话里做出的决定，Project 中的每个 agent 都能访问。新队友被邀请进 Project 时，上下文已预先配置好且是最新的，省去了重复的准备工作。

我们在 on-call（值班）上看得最清楚。我们有几个团队现在把 on-call 轮值放在共享 Project 里运行。最近我们一位工程师从队友那里接手轮值时，他的 coordinator 先做了确认，然后从事情当前的状态直接接上。它已经知道哪些工作在推进中、哪些 issue 仍无人处理、哪些事件和笔记需要交接，以及要关注哪些频道、Linear 看板和线程。进行中的工作甚至可以直接交接：接任者的 agent 直接接手即可。

## 跨队友的 agent 间通信

共享工作区和共享上下文打开了队友之间 agent 与 agent 的通信。这让队友的 agent 能像人一样实时相互协调规划、为对方解除阻塞。

例如，如果一位工程师在产品页上加评论功能，而一位设计师正在重做该页面，他们的 coordinator 会早早发现重叠并同步，让评论直接建进新设计里，避免日后返工。或者，如果你的功能要读数据库，而队友正在改 schema，你们的 agent 会事先商定工作顺序，这样双方最后都不会撞上合并冲突。

## 开始使用

多人版 Projects 第一次把协作软件的精神带给 AI agent，为人团队和 agent 队伍提供一个共同工作的共享空间。它从今天起以 beta 形式向 Cursor 的所有用户推出。开始使用：从左侧导航创建一个 Project，然后邀请队友加入。
