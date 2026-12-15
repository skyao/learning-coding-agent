---
title: "用语义搜索改进 Agent"
linkTitle: "语义搜索"
date: 2025-11-06
originalTitle: "Improving agent with semantic search"
sourceUrl: "https://cursor.com/blog/semsearch"
author: "Stefan Heule, Emily Jia & Naman Jain"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 上下文工程, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 介绍其语义搜索能力：训练自有嵌入模型并构建索引流程，用于检索匹配自然语言查询的代码片段，并与 grep 等正则搜索工具配合使用。离线评测 Cursor Context Bench 显示，语义搜索在不同模型上带来平均 12.5%（6.5%–23.5%）的问答准确率提升。在线 A/B 测试中，启用语义搜索使代码保留率提升 0.3%，在 1,000 个文件及以上的大型代码库中提升 2.6%；未启用语义搜索时，不满意用户请求增加 2.2%。其嵌入模型以 agent 会话轨迹为训练数据，由 LLM 对每步最有用内容排序，再据此对齐模型的相似度评分。

**保留理由**：提供了语义搜索的离线评测与在线 A/B 测试数据，以及自定义嵌入模型的训练方式。

---
