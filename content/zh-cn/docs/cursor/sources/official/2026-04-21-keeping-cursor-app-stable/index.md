---
title: "保持 Cursor 应用稳定"
linkTitle: "Cursor 应用稳定性"
date: 2026-04-21
originalTitle: "Keeping the Cursor app stable"
sourceUrl: "https://cursor.com/blog/app-stability"
author: "Andrew Chan & Kevin Nguyen"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 功能更新]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头链接到 MP4 的动图改写为视频占位行。

**内容摘要**：文章介绍 Cursor 应对应用崩溃和内存不足（OOM）的系统性做法，其桌面端基于 VS Code 与 Electron 的多进程架构。所有版本合计的每会话 OOM 率较 2 月下旬峰值下降 80%，每请求 OOM 率较 3 月 1 日下降 73%。团队通过遥测指标按版本计算会话和请求维度的崩溃率，并采取自上而下与自下而上两种排查方式，包括按功能开关做 A/B 测试、追踪超大消息负载、记录崩溃前行为面包屑、用 CDP 实时抓取崩溃栈并每日自动分析提 PR、用户可选发送堆快照以及持续堆分配采样。文章还区分了突发性和渐进性两类 OOM，并介绍了用 Bugbot 规则、skills、GC 替代手动资源管理、自动化性能测试和指标回滚来防止回归。

**保留理由**：提供了 Cursor 客户端崩溃观测、根因分析、内存优化和回归预防的具体系统与量化进展。

---

保持 Cursor 应用稳定

Andrew Chan & Kevin Nguyen

[视频：页面开头的演示（原为 GIF，链接到 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/oom-v2.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/oom-v2.mp4)

我们的许多用户整天都在使用 Cursor，这意味着即使罕见的崩溃也可能造成极大的干扰。与此同时，随着用户数量增加，以及我们发布了[子代理（subagents）](https://cursor.com/docs/subagents)、[即时 grep（instant grep）](https://cursor.com/blog/fast-regex-search)、[浏览器使用（browser use）](https://cursor.com/docs/agent/tools/browser) 等越来越有雄心的功能，保持应用稳定的挑战也在增大。

这些崩溃大多是由应用内存不足（out of memory，OOM）引起的。在过去几个月里，我们实现了多套系统：让我们能够观测崩溃和内存压力，为热点路径（hot paths）提供高置信度的修复和优化，并设置护栏以便在回归发布前将其捕获。

将所有版本的 Cursor 应用汇总后，我们的每会话 OOM 率自 2 月下旬的峰值以来下降了 80%，而每请求 OOM 率自 3 月 1 日以来下降了 73%。本文详细介绍我们为此构建的系统。

![每会话 OOM 率随时间变化，显示自 2 月下旬以来下降了 80%](images/img-02-d9c2e3.png)![每会话 OOM 率随时间变化，显示自 2 月下旬以来下降了 80%](images/img-03-79f2e9.png)

## 检测与衡量不稳定性

我们的桌面应用基于 Visual Studio Code 和 Electron 的开源基础构建，采用多进程架构。这意味着崩溃可能发生在渲染进程（renderer processes）——为编辑器和新的智能体窗口（agents window）提供支持——或者工具进程（utility processes）——为扩展、存储和智能体功能提供支持——中。

渲染进程崩溃最为严重，因为它们会完全阻止用户使用编辑器。我们发现这些崩溃大多由触及 V8 内存限制引起，也是我们最近工作的重点。扩展崩溃也可能破坏语言服务等重要功能，但通常能够恢复，对用户的干扰没有那么严重。

每一次致命崩溃都会由我们的遥测（telemetry）上报，并附带上下文，例如受影响的进程、崩溃类型、设备和应用元数据，以及可获取的小型转储（minidumps）和堆栈跟踪（stack traces）。

基于这些崩溃事件，我们构建了指标，可以按应用版本细分，按每会话或每请求计算比率：前者大致反映有多少会话经历了崩溃，后者反映受影响会话的崩溃问题有多严重。这些仪表盘会在崩溃事件发生后几分钟内更新，因此我们能够紧密跟踪新版本的发布，并快速发现潜在的回归。

![OOM 崩溃随时间变化，显示自 3 月 1 日以来下降了 73%](images/img-04-4a63fe.png)![OOM 崩溃随时间变化，显示自 3 月 1 日以来下降了 73%](images/img-05-0021d2.png)

## 双管齐下的调试策略

我们采用双管齐下的策略来调试应用崩溃和内存不足问题。

### 自上而下

第一种是自上而下的调查，聚焦于内存消耗最大的功能。如果某个功能已知内存密集，我们可以将崩溃指标关联到我们的实验平台 Statsig 中对应的功能开关（feature flag），然后对其进行 A/B 测试，以衡量它对崩溃率的贡献。

我们还可以跟踪与崩溃高度相关、且在开发中可能更容易观察的代理指标（proxy metrics）。其中一个指标是超大消息负载（oversize message payloads）。由于我们的应用采用多进程架构，数据会通过进程间通道（inter-process channels）和持久化层（persistence layer）在编辑器、扩展和智能体之间不断传递。我们对两者都进行了埋点（instrument），以跟踪超过某个阈值的消息——这类消息与内存问题高度相关——并附加调用栈（callstacks），以便将每条消息追溯到它在应用代码中的来源。

为了还原特定崩溃瞬间发生的事情，我们为并行智能体使用、工具调用和终端等功能添加面包屑（breadcrumbs，附加到错误上的特殊元数据日志），这样每个崩溃事件都会携带其发生前活动的记录。

### 自下而上

在自下而上的调查中，我们将单个崩溃事件追溯到其根本原因。第一步是捕获进程终止瞬间发生的事情。我们在主进程中运行一个崩溃监视服务（crash watcher service），它使用 Chrome DevTools Protocol（CDP）实时检测内存不足错误并捕获崩溃栈（crash stacks），同时我们[向上游修补了 Electron](https://github.com/electron/electron/pull/50043)，使得无需重量级的 CDP 机制也能获取这些堆栈。这些崩溃栈会输入一个每天运行的[自动化（automation）](https://cursor.com/blog/automations)，它会详细分析每个堆栈，为有高置信度修复方案的堆栈创建包含优化的 PR，并逐版本验证问题是否解决。

为了了解内存如何在会话过程中累积，我们查看堆快照（heap snapshots）。当我们检测到 Cursor 使用过多内存时，会提示用户捕获并发送一份堆快照。这些快照可能包含敏感信息，例如打开的编辑器或聊天内容，因此发送完全由用户主动选择（opt-in）。但它们对于将内存压力的累积追溯到特定对象和持有者（retainers）非常有价值，因此对于选择参与的用户，我们心怀感激。

![Cursor 中显示内存持有者的堆快照工具](images/img-06-b520b0.png)![Cursor 中显示内存持有者的堆快照工具](images/img-07-a78cb4.png)

为了了解整个用户群体的内存使用模式，我们以低采样率持续进行堆分配剖析（heap allocation profiling）。我们按应用版本汇总这些数据，构建按调用栈划分的内存压力明细。这让我们能够鸟瞰各个应用会话的内存压力，甚至可以比较不同版本之间的差异，以了解较新应用版本中某个分配路径（allocation path）相比之前版本是改善了还是退化了，以及变化幅度有多大。

## 有针对性的缓解措施

通过这两种调查方法，我们发现崩溃通常符合两种模式之一。

第一种是急性 OOM（acute OOM），内存突然飙升，进程随即终止。这类问题通常通过崩溃栈发现，很少出现在堆转储（heap dumps）或持续剖析（continuous profiles）中。一个非常常见的原因是某个功能一次加载了过多数据——这可能是因为我们的应用大量处理用户工作区的内容，因此经常从磁盘或通过 IPC（进程间通信）加载完整的文件内容。我们看到某些用户工作区可能包含应用难以承受的巨大文件，因此添加紧急关停开关（killswitches），或将大型数据块（blobs）的处理拆分成多个块，变得至关重要。

第二种是缓慢而持续的 OOM（slow-and-steady OOM），内存会在会话过程中逐渐攀升，直到将进程推向极限。当手动管理的状态没有被正确释放，或者我们通过游离的强引用（strong references）泄漏资源时，就会发生这种情况。它们会稳定地出现在堆转储中，可以通过追踪持有者并清理长生命周期对象的生命周期来修复。我们已经向 VSCode 上游提交了[几处泄漏](https://github.com/microsoft/vscode/pull/259442/changes) [修复](https://github.com/microsoft/vscode/pull/259349)，并正在寻求添加更多修复。

扩展崩溃也可能由内存不足引起，我们部分通过进程隔离（process isolation）来缓解这一问题。粗略地说，通过让扩展在各自隔离的进程中运行，我们防止某个扩展中的崩溃或长任务影响另一个扩展的功能。这类似于 Chrome 将各个标签页彼此隔离的方式，代价是略微增加系统内存占用。

## 防止回归，保持快速

修复应用崩溃通常比防止新崩溃被引入更直接，因为修复是有针对性的。预防需要让每位开发者都意识到自己对稳定性的影响，同时又不牺牲我们借助智能体获得的开发速度，这意味着需要在流程和工具两方面进行投入。

我们采取的一些做法包括：

- 针对我们遇到的每一类主要 OOM 或应用崩溃设置 [Bugbot 规则（Bugbot rules）](https://cursor.com/docs/bugbot)
- 通过[技能（Skills）](https://cursor.com/docs/skills)让我们能够借助智能体式的计算机使用（agentic computer use）轻松地对应用进行压力测试
- 消除容易用错的设计（footguns），例如用垃圾回收（garbage collection）替代手动管理的资源以避免泄漏
- 在每次代码变更后运行的传统自动化性能测试
- 通过指标回归时自动回滚等方法，为检测闭环

## 面向新一代软件的稳定性

[智能体式软件开发（Agentic software development）](https://cursor.com/blog/third-era)让发布新功能变得前所未有地容易，也让引入性能问题和缺陷变得同样容易。与此同时，实现应用稳定性仍然需要同样的软件工程基本功，但这些基本功要通过修复和预防问题的智能体式策略，为新一代软件演进。

如果没有团队成员 Albert Slepak、Alexey Kozy、Noredeen Al-Zubir 和 Paul Russo 的关键贡献，我们迄今取得的进展将无从谈起。

构建高质量软件一直很难，而现在它比以往任何时候都更重要。如果你对此充满热情，[我们很乐意听到你的声音](https://cursor.com/careers)。
