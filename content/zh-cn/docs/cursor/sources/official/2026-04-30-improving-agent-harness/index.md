---
title: "持续改进 agent harness"
linkTitle: "改进 agent harness"
date: 2026-04-30
originalTitle: "Continually improving our agent harness"
sourceUrl: "https://cursor.com/blog/continually-improving-agent-harness"
author: "Stefan Heule"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [Agent 循环, 上下文工程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/；页面开头原为 GIF 的演示动图改为指向 MP4 的视频链接。

**内容摘要**：文章讲 Cursor 怎样持续改进 agent harness：从愿景形成假设、做实验，再用评测与真实使用的定性、定量信号迭代；拿到新模型的早期权限后，会用数周把 harness 调到贴合该模型的强项与怪癖。上下文上，2024 年末第一版 coding agent 依赖大量护栏（编辑后回显 lint 与类型错误、改写读文件请求、限制单轮工具调用）和静态上下文，如今大部分已移除，改为让 agent 按需拉取动态上下文。度量除公开基准与内部 CursorBench 外还做线上 A/B，并用代码「Keep Rate」和语言模型判断用户回复语义；工具错误被当作缺陷治理，按 InvalidArguments、UnexpectedEnvironment 等分类做异常检测，一次集中冲刺把意外工具错误降低一个数量级。

**保留理由**：harness 工程方法论的少有一手材料，含 Keep Rate 指标、错误分类体系、可靠性冲刺把意外工具错误降一个数量级等内部做法，其他资料没有。
