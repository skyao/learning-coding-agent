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
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 运行环境, Agent 循环]
products: [deepseek-harness, opencode, pi]
reprintUrl: "https://web.archive.org/web/20261129114109id_/https://thenewstack.io/deepseek-harness-cleanup-benchmark/"
dateNote: "发布时间 2026-11-13T17:56:30Z（页面元数据）。原站拒绝自动访问（403），依据 Internet Archive 2026-11-29 11:41:09（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：The New Stack 关于 Hugging Face Harness Leaderboard 上 DeepSeek Harness 表现的报道：DSH 结束时关闭后台进程，导致三项需要服务持续运行的 Terminal-Bench 任务失分，文章并给出榜单方法与其他 harness 的对比。原站直接下载返回 403，使用 Internet Archive 快照（gzip 解压后用 extract.py 抽取）；删去页首面包屑、署名行、文末作者简介与推广；图片下载到 images/。原文存为 original.md。待翻译。

**内容摘要**：Hugging Face 研究员 Joël Niklaus 将 DeepSeek Harness 加入其 Harness Leaderboard；报道称 DSH 在榜单五个计分评测中统计上并列第一，但在 Terminal-Bench 单独排第六，原因是任务结束时关闭后台进程，影响了三个需要后台进程持续运行的任务。在相同任务上 DSH 使用 DeepSeek-V4.1-Flash 和 GLM-5.3-Flash 的 36 次尝试仅通过 2 次，而 OpenCode、Pi 和 Hermes Agent 的 36 次全部通过；该行为使 DSH 分数降低 1.5 至 1.7 个百分点，在 DeepSeek-V4.1-Flash 高推理强度下超过其与榜首 1.3 个百分点的差距。榜单于 11 月 5 日发布，基于初始九种 harness 和三个开放模型的 28,849 次试验，DSH 的工程文档也说明本地 job registry 随 harness 进程结束而终止。

**保留理由**：提供 Harness Leaderboard 上 DSH 在 Terminal-Bench 的具体失分数据、对比 harness 成绩与关闭后台进程这一行为归因。

---
