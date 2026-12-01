---
title: "Pi Durable"
linkTitle: "Pi Durable"
date: 2026-10-01
originalTitle: "Pi Durable"
sourceUrl: "https://earendil.com/posts/pi-durable/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [发布, 运行环境, 多智能体]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil Engineering」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。页面中的终端回放组件由脚本渲染，改为指向回放数据文件的占位行，章节说明照录。原文存为 original.md。待翻译。

**内容摘要**：Pi Durable 是随 Pi 1.0 发布的实验性包，定位为可运行在任何有 JavaScript 运行时之处、可长时间运行、能经受崩溃并可多人共同操控的 harness 框架，不取代 Pi 编码智能体，与其共享 pi-ai 以及极简和可改造的原则。文章把 harness 定义为存储加并行运行多个对话的机制；全部源码（不含测试）约 15,000 行，约 150,000 tokens（GPT）或 250,000（Claude），存储后端占 3,000 行。其特性包括：内置 memory、SQLite、JSONL 存储；每一步是先存检查点的任务，崩溃后从检查点继续，`requestId` 使提交恰好一次；一个 harness 并发运行多个可分叉对话；扩展由系统提示段、工具、钩子和任务组成；压缩是与对话并行的后台任务，`reset()` 可交接到新上下文；应用状态存为与记录同一原子提交的文档；运行中可替换扩展；多个客户端可同时观看和操控。FAQ 称先用 TypeScript 因为最容易起步，不排除以后移植到 Rust。

**保留理由**：Pi Durable 的设计原理与取舍的完整一手说明（崩溃恢复语义、任务所有权树、与 Pi 编码智能体的关系），已收资料其他资料只一句带过。
