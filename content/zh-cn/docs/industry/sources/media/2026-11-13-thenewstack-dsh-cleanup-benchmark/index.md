---
title: "DeepSeek 的编程智能体太爱收拾了——基准测试因此惩罚了它"
linkTitle: "The New Stack：清理后台进程"
date: 2026-11-13
originalTitle: "DeepSeek’s coding agent is too tidy for its own good — and benchmarks are punishing it"
sourceUrl: "https://thenewstack.io/deepseek-harness-cleanup-benchmark/"
author: "Amanda Caswell"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 运行环境, Agent 循环]
products: [deepseek-harness, opencode, pi]
reprintUrl: "https://web.archive.org/web/20261129114109id_/https://thenewstack.io/deepseek-harness-cleanup-benchmark/"
dateNote: "发布时间 2026-11-13T17:56:30Z（页面元数据）。原站拒绝自动访问（403），依据 Internet Archive 2026-11-29 11:41:09（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：The New Stack 关于 Hugging Face Harness Leaderboard 上 DeepSeek Harness 表现的报道：DSH 结束时关闭后台进程，导致三项需要服务持续运行的 Terminal-Bench 任务失分，文章并给出榜单方法与其他 harness 的对比。原站直接下载返回 403，使用 Internet Archive 快照（gzip 解压后用 extract.py 抽取）；删去页首面包屑、署名行、文末作者简介与推广；图片下载到 images/。原文存为 original.md。已翻译。

**内容摘要**：Hugging Face 研究员 Joël Niklaus 将 DeepSeek Harness 加入其 Harness Leaderboard；报道称 DSH 在榜单五个计分评测中统计上并列第一，但在 Terminal-Bench 单独排第六，原因是任务结束时关闭后台进程，影响了三个需要后台进程持续运行的任务。在相同任务上 DSH 使用 DeepSeek-V4.1-Flash 和 GLM-5.3-Flash 的 36 次尝试仅通过 2 次，而 OpenCode、Pi 和 Hermes Agent 的 36 次全部通过；该行为使 DSH 分数降低 1.5 至 1.7 个百分点，在 DeepSeek-V4.1-Flash 高推理强度下超过其与榜首 1.3 个百分点的差距。榜单于 11 月 5 日发布，基于初始九种 harness 和三个开放模型的 28,849 次试验，DSH 的工程文档也说明本地 job registry 随 harness 进程结束而终止。

**保留理由**：提供 Harness Leaderboard 上 DSH 在 Terminal-Bench 的具体失分数据、对比 harness 成绩与关闭后台进程这一行为归因。

---

DeepSeek 的编码智能体太爱收拾了，这反而害了它——基准测试正在惩罚它

DeepSeek 的编码智能体在每项任务结束后都会继续收拾整理——而这个好习惯正悄悄拖累它在一个重要编码智能体基准上的表现。

![专题图片：DeepSeek 的编码智能体太爱收拾了，这反而害了它——基准测试正在惩罚它](images/img-01-b8076b.jpg)

DeepSeek 的开源编码智能体在一个重要基准上失分，原因是它有一种开发者通常视为良好实践的习惯：收拾自己留下的东西。

这个问题是在 Hugging Face 的 harness 优化研究员 [Joël Niklaus](https://www.linkedin.com/in/joelniklaus/) 把 [DeepSeek Harness](https://huggingface.co/spaces/joelniklaus/harness-leaderboard) 加入他的编码智能体排行榜时浮现的，该排行榜比较十种 harness 运行相同底层模型的表现。

DeepSeek Harness 在该榜单五个计分评估中统计上并列第一，但仅在 Terminal-Bench 上它掉到第六，因为一项内置行为导致它在竞争对手完成的那些任务上失败。

> DeepSeek Harness 在该榜单五个计分评估中统计上并列第一，但仅在 Terminal-Bench 上它掉到第六……

「一个习惯解释了其中大部分差距，」[Niklaus 在 X 上写道](https://x.com/joelniklaus/status/2120540528886603949)，指的是该智能体较弱的 Terminal-Bench 表现。

## 一个爱整洁的习惯反而带来反效果

DeepSeek Harness 在任务结束时关闭后台进程，这对三个需要这些进程持续运行的 Terminal-Bench 任务来说是个问题。

Niklaus 发现，在使用 DeepSeek-V4.1-Flash 和 GLM-5.3-Flash 的 36 次尝试中，DeepSeek Harness 只通过了两次，而 OpenCode、Pi 以及 Nous Research 的 Hermes Agent 在相同任务上通过了全部 36 次。

> DeepSeek Harness 在 36 次尝试中只通过了两次……而 OpenCode、Pi 以及 Nous Research 的 Hermes Agent 在相同任务上通过了全部 36 次。

这种行为使 DeepSeek Harness 的分数降低了 1.5 到 1.7 个百分点。在 DeepSeek-V4.1-Flash 高推理强度下，这个幅度足以抵消 DeepSeek Harness 与榜首之间 1.3 个百分点的全部差距还有余。

[排行榜的更新日志](https://huggingface.co/spaces/joelniklaus/harness-leaderboard/blob/main/CHANGELOG.md)确认，这种关闭行为属于 DeepSeek Harness 本身，且结果保持不变。

DeepSeek 的[工程文档](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/jobs/jobs-local/README.md)将其本地作业注册表（local job registry）描述为一个有意设计为短生命周期的组件。文档称：「当作业应存在于 harness 进程中并随其消亡时选择它。」需要跨重启存活或跨进程运行的作业则要求使用不同的后端。

## 相同模型，不同结果

Niklaus 在 11 月 5 日发布了他的 [Harness Leaderboard](https://huggingface.co/spaces/joelniklaus/harness-leaderboard)，此前他使用三个开放模型 DeepSeek-V4.1-Flash、GLM-5.3-Flash 和 Flint，在最初的九种 harness 上运行了 28,849 次试验。

他在更换 harness 时保持模型、提供方和推理强度不变，结果差异很大。相对简单的基于 bash 的智能体 Mini-swe-agent 完成了 51.4% 的任务，而 OpenClaw 为 27.3%，不过另外几种 harness 在统计上与冠军并列。

成本的变化同样显著。Pi 以每个已解决任务 0.29 美元的价格达到 49.4% 的解决率，而在初始评估中 OpenCode 每个已解决任务花费 3.35 美元。Hugging Face 联合创始人 [Thomas Wolf](https://www.linkedin.com/in/thom-wolf/) [在 X 上](https://x.com/Thom_Wolf/status/2118863053001531676)将这些发现总结为「相同的开放模型，不同的 harness => 非常不同的结果。」

*The New Stack* 联系了 DeepSeek 请其对这些发现置评，但截至发稿时尚未收到回复。

## 编排不是保证

Y Combinator 总裁兼 CEO [Garry Tan](https://www.linkedin.com/in/garrytan/) 一直在使用 Claude Opus 5.5 和 GPT-6.1 Sol 运行[单独的评估](https://github.com/garrytan/g-harness-evals)。

「[各 harness 在成本上的差异大于在任务解决频率上的差异](https://github.com/garrytan/g-harness-evals?tab=readme-ov-file#what-we-found)，」研究人员写道。在多用户任务上，运行 Opus 5.5 的 OpenClaw 每个已解决任务的成本大约是其他 Opus harness 的两倍，主要原因是它在每次请求时都反复发送上下文。

该项目还测试了 Tan 的 gstack 工作流技能。在 46 次会话中，Opus 5.5 阅读了指令却从未遵循规定的步骤，而且这些尝试的成本大约翻倍。

研究人员指出，这些任务相对简单，因此尚不清楚遵循指令是否会改善结果。这些结果说明，有必要像测试模型一样仔细地测试 harness。

> 这些结果说明，有必要像测试模型一样仔细地测试 harness。
