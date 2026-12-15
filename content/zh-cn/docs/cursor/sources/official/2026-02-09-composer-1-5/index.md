---
title: "发布 Composer 1.5"
linkTitle: "Composer 1.5"
date: 2026-02-09
originalTitle: "Introducing Composer 1.5"
sourceUrl: "https://cursor.com/blog/composer-1-5"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 发布新一代编程模型 Composer 1.5，它在同一预训练模型上把强化学习规模扩大了 20 倍，后训练算力甚至超过基础模型的预训练算力。Composer 1.5 是思考模型，会生成思考 token 推理代码库并规划步骤，同时训练成在简单问题上少思考、快速响应，在困难问题上持续思考。模型还具备自我总结能力，在上下文耗尽时生成摘要以继续探索，并可通过递归多次触发。文中附有内部基准和 Terminal-Bench 2.0 的结果对比。

**保留理由**：记录了 Composer 1.5 的强化学习扩展方式、思考与自我总结机制，以及基准测试和评测脚注说明。

---
