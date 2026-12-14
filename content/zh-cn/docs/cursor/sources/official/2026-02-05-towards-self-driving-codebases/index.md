---
title: "走向自驱动的代码库"
linkTitle: "自驱动的代码库"
date: 2026-02-05
originalTitle: "Towards self-driving codebases"
sourceUrl: "https://cursor.com/blog/self-driving-codebases"
author: "Wilson Lin"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [多智能体, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/；页面中的一段演示视频为 Mux 播放器，写成视频占位行并保留播放地址。

**内容摘要**：文章深入介绍支撑长时间自主编码研究的多 agent harness 是怎么搭起来的，起点是作者的个人项目：让单个 Opus 4.5 agent 写浏览器很快迷失方向，之后改用 GPT-5.1 与 GPT-5.2。系统先尝试共享文件加锁的自我协调，锁争用让 20 个 agent 只有 1 到 3 个的吞吐，随后依次演进为 planner/executor/worker/judge 分工、去掉独立 planner 的连续 executor，最终定型为递归 planner、只对单个任务负责的 worker，以及把工作写成交接（handoff）回传给 planner 的机制，并移除了 integrator 这一瓶颈。规模数据是峰值约每小时 1,000 次提交、一周内 1,000 万次工具调用，启动后无需人工干预。文章还讨论为吞吐量接受稳定的小错误率、磁盘成为编译瓶颈、指令与规格对结果的影响，以及提示词技巧（用约束代替指令、给具体数量范围），并总结反脆弱、以实证为准、显式为吞吐设计三条原则。

**保留理由**：全套 harness 的演进路径与失败模式（加锁、无层级、连续 executor 的病态行为、integrator 瓶颈）只在这篇里完整呈现，另有每小时千次提交、千万次工具调用的内部规模数字。
