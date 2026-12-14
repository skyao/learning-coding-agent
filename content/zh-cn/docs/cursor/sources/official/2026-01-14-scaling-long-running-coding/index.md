---
title: "扩展长时间运行的自主编码"
linkTitle: "扩展长时自主编码"
date: 2026-01-14
originalTitle: "Scaling long-running autonomous coding"
sourceUrl: "https://cursor.com/blog/scaling-agents"
author: "Wilson Lin"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [多智能体, 上下文工程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：Wilson Lin 记录在单个项目上让数百个 agent 并发自主运行数周的研究，目标是完成通常需要人类团队数月的大型项目，期间写出超过一百万行代码、消耗数万亿 token。最初的做法是让地位平等的 agent 通过共享文件自我协调，靠加锁避免重复领任务，但锁被长时间持有甚至忘记释放，20 个 agent 会降到 2 到 3 个的吞吐量，换成乐观并发控制后仍存在无人承担难题的问题。随后改为 planner 与 worker 分工、每个循环结束由 judge 决定是否继续，解决了大部分协调问题。实测项目包括从零构建浏览器（运行近一周，超过 100 万行代码、1,000 个文件）、在 Cursor 代码库中把 Solid 原地迁移到 React（耗时三周多，+266K/−193K）、以及把某个视频渲染提速 25 倍。经验部分称 GPT-5.2 比 Opus 4.5 更适合长时间自主工作，GPT-5.2 作 planner 优于专为编码训练的 GPT-5.1-Codex；许多改进来自删减复杂度，且提示词比 harness 和模型更重要。

**保留理由**：Cursor 一手的大规模并发 agent 实测，给出浏览器、Solid→React 迁移等项目的具体规模与耗时，以及按角色挑选模型的结论，是后续 self-driving codebases 与长时 agent 产品化的证据起点。
