---
title: "Pi 中的上下文压缩如何工作"
linkTitle: "压缩如何工作"
date: 2026-08-13
originalTitle: "How Compaction Works in Pi"
sourceUrl: "https://earendil.com/posts/compaction-in-pi/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [上下文工程]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil Engineering」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。原文存为 original.md。待翻译。

**内容摘要**：文章讲 Pi 的压缩（compaction）：上下文超过窗口时只能新开会话或压缩，实践中压缩用一次 LLM 请求总结历史。Pi 在一轮结束后检查自动压缩，遇到上下文溢出错误时也可在轮中压缩，也可用 `/compact` 手动触发；默认保留约 20 thousand tokens 的近期消息（约 5 到 20 轮），之前的内容被序列化后总结。压缩请求是独立请求，系统提示词为 "you are a context summarization assistant"，要求包含目标、进展和关键决策的结构化摘要，可换用别的模型。摘要以纯文本存为会话中的 compaction 条目，便于换模型；压缩会破坏提示词缓存，因为前缀被改变。

**保留理由**：给出 Pi 压缩的触发时机、保留量和提示词设计，和官方压缩参考文档相互印证，并说明压缩与缓存的冲突。
