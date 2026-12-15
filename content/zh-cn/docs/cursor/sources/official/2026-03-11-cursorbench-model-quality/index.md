---
title: "用 CursorBench 比较模型质量"
linkTitle: "CursorBench 模型评测"
date: 2026-03-11
originalTitle: "How we compare model quality in Cursor"
sourceUrl: "https://cursor.com/blog/cursorbench"
author: "Naman Jain"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头链接到 MP4 的动图改写为视频占位行。

**内容摘要**：Cursor 介绍其线上与线下结合的模型评测流程：线下使用基于工程团队真实 Cursor 会话的内部评测集 CursorBench，线上面向真实流量做受控分析。CursorBench 通过 Cursor Blame 从提交代码追溯到原始 Agent 请求来收集任务，衡量正确性、代码质量、效率和交互行为，并用短描述和 agentic grader 评分。文章指出公开基准在对齐、评分和污染方面的局限，提到 OpenAI 因前沿模型可凭记忆复现 gold patch、近 60% 未解决题目测试有缺陷而停止报告 SWE-bench Verified。从初版到 CursorBench-3，问题规模按代码行数和平均文件数约翻倍，评测集每几个月刷新一次；文中还说明 2026 年 5 月已更新到问题更难的 CursorBench 3.1。

**保留理由**：提供了 CursorBench 的任务来源、评测维度、公开基准的局限分析，以及版本更新与规模变化的时间线。

---

用 CursorBench 比较模型质量

Naman Jain

[视频：页面开头的演示（原为 GIF，链接到 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-cursor-eval-og-r1.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-cursor-eval-og-r1.mp4)

**注意：** CursorBench 随 agent 能力演进而持续更新。当前生产版本为 [CursorBench 3.1](https://cursor.com/cursorbench)；查看该页面获取最新排行榜。

开发者正要求编程智能体承担耗时更长、更复杂、跨越多个文件、工具和步骤的任务。随着这些请求的范围扩大，衡量 agent 表现的评测（eval）也需要随之演进。

在 Cursor，我们采用线上与线下相结合的混合评测流程，让我们对模型质量的认知与开发者的实际工作保持一致。

线下部分使用 CursorBench，这是我们内部的评测集，基于工程团队真实的 Cursor 会话构建。由于任务来自实际的 Cursor 使用而非公开仓库，CursorBench 比公开基准（benchmark）更能区分不同模型，也更贴合开发者的真实结果。

我们构建 CursorBench 是为了衡量 agent 表现的多个维度，包括解决方案正确性、代码质量、效率和交互行为。本文聚焦于解决方案正确性的结果，但在实践中，我们从所有这些维度评估 agent。

> **更新，2026 年 5 月：** 此后我们已将 CursorBench 更新到 3.1，问题更难。由于问题分布发生了变化，CursorBench 3.1 的分数可能与本文中的数字和图表不同，应在同一评测版本内进行比较。

![散点图，展示各模型在 CursorBench 上的完成 token 数与得分存在很大差异](images/img-02-0117e2.png)![散点图，展示各模型在 CursorBench 上的完成 token 数与得分存在很大差异](images/img-03-5fc1cc.png)

该图绘制了 CursorBench 正确性分数与完成 token 中位数的关系，以体现影响可用性的计算/延迟权衡。右上角代表理想的 agent 质量，即性能最高、成本最低。

我们用对真实流量的受控分析来补充 CursorBench。这些线上评测能捕捉线下评测集遗漏的回归，例如 agent 的输出在评分器看来正确，但对使用产品的开发者来说体验更差。

这一线上线下循环共同作用，使我们对模型质量的认知在工作流变化时仍立足于生产实际，并让我们能在 Cursor 中打造尽可能最佳的 agent 体验。

### 公开基准的局限

一个好的基准需要能区分在实践中表现不同的模型，同时与开发者实际体验这些模型的方式保持一致。公开的线下评测在这两方面都力不从心。

第一个问题是对齐（alignment）。随着开发者用 agent 承担日益复杂和多样的工作，静态或未对齐的基准最终测试的完全是错误的东西。例如，大多数 SWE 基准仍然聚焦于修 bug 的任务。同样，Terminal-Bench 强调宽泛的谜题式任务，比如从棋盘局面中找出最佳棋步。我们发现，这些任务与开发者要求 agent 完成的编程工作并不一致。

第二个问题是评分（grading）。许多公开基准任务假定只有一小组正确答案，但大多数开发者请求的限定并不充分，可以容纳许多有效做法。结果，基准往往会惩罚其他正确的做法，或者附加人为的要求来消除限定不足。两者都无法准确评估真实表现。

第三个问题是污染（contamination）。SWE-bench Verified、Pro 和 Multilingual 都从公开仓库抽取任务，而这些仓库最终会进入模型训练数据，从而抬高分数。OpenAI [最近](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) 发现前沿模型能够凭记忆复现标准补丁（gold patch），并且近 60% 未解决问题的测试存在缺陷，之后完全停止报告 SWE-bench Verified 结果。

结果是，在前沿水平上，这些基准无法再区分对开发者效用迥异的模型。

### 构建 CursorBench

我们使用 [Cursor Blame](https://cursor.com/docs/integrations/cursor-blame) 为 CursorBench 收集任务，它能将已提交的代码追溯回产生它的 agent 请求。这自然形成了开发者查询与标准答案（ground-truth）解决方案的配对。许多任务来自我们内部的代码库和受控来源，这降低了模型在训练中见过它们的风险。我们每隔几个月刷新一次评测集，以跟踪开发者使用 agent 方式的变化。

从初版到当前版本 CursorBench-3，我们正确性评测中的问题规模无论在代码行数还是平均文件数上都大约翻了一倍。CursorBench-3 的任务所涉及的代码行数远多于 SWE-bench Verified、Pro 或 Multilingual 中的任务。虽然代码行数不是衡量难度的完美指标，但该指标的增长反映了我们把更具挑战性的任务纳入 CursorBench 的方式，例如处理包含 monorepo（单一仓库）的多工作区环境、排查生产日志以及执行长时间运行的实验。

![CursorBench 各版本编辑规模分布，显示问题规模从初版到 CursorBench Edit-v3 大约翻了一倍](images/img-04-be066d.png)![CursorBench 各版本编辑规模分布，显示问题规模从初版到 CursorBench Edit-v3 大约翻了一倍](images/img-05-23a8b9.png)

CursorBench 任务也与开发者与 agent 交流时不充分限定、常常含糊的方式相一致。我们的任务描述有意保持简短，与公开基准中源自详细 GitHub issue 的描述形成对比，并且我们使用 agentic grader（智能体评分器）来可靠地评分。

![CursorBench 与公开基准任务特征的对比：gold patch 代码行数与任务描述长度](images/img-06-53a318.png)![CursorBench 与公开基准任务特征的对比：gold patch 代码行数与任务描述长度](images/img-07-3577be.png)

### CursorBench 在模型之间展现出更大的区分度

任务复杂度和规格说明上的这些差异对基准的实用性有着实际影响。在前沿水平上，公开基准日益饱和，而 CursorBench 能在模型之间产生更大的区分度，在某些情况下，像 Haiku 这样的模型能够追平或超过 GPT-5。CursorBench 能可靠地区分被开发者体验为有实质差异的模型。

![与公开基准相比，CursorBench 在前沿水平上能在模型之间产生更大的区分度](images/img-08-d01ebe.png)![与公开基准相比，CursorBench 在前沿水平上能在模型之间产生更大的区分度](images/img-09-8f7832.png)

### CursorBench 分数与线上评测一致

线上评估衡量的是对我们 agent 的改进是否真的在实践中帮助了开发者。我们跟踪一组 agent 结果的高层代理指标（proxy），包括交互和输出质量信号，并寻找它们之间一致的变动，而不是针对任何单一指标进行优化。综合这些指标，我们能够捕捉到这样的回归：agent 的输出在线下评分器下得分很好，但实际上对开发者并不好用。

我们使用受控的线上实验来归因影响。例如，在迭代[语义搜索与检索](https://cursor.com/blog/semsearch)时，我们做了一次消融实验，完全移除语义搜索工具。这让我们能精确定位语义搜索最重要的场景，例如在较大代码库中基于仓库作答的问题回答。

根据我们线上评估指标的衡量，CursorBench 的排名也更贴近开发者对 Cursor 中模型质量的体验。

![与公开基准相比，CursorBench 排名更贴近开发者实际体验到的模型质量](images/img-10-252cbb.png)![与公开基准相比，CursorBench 排名更贴近开发者实际体验到的模型质量](images/img-11-f37a7e.png)

### 下一代评测集

虽然 CursorBench-3 的任务比公开基准上的任务更长，但它们仍会在单个会话内解决。我们预计，在未来一年里，绝大多数开发工作将转向在自己计算机上运行的长时运行 agent，我们计划相应调整 CursorBench。这样做需要找到让评分更便宜的方法、解决与外部服务交互的任务的可复现性问题，并弥合线下评估与开发者体验之间的差距。

线上线下循环为我们提供了我们认为正确的基础，我们计划在此基础上继续建设并分享更多内容。

*如果你有兴趣研究编程未来相关的深层技术问题，欢迎通过 [hiring@cursor.com](mailto:hiring@cursor.com) 联系我们。*
