---
title: "Claude Opus 5.5 面向长上下文编码会话"
linkTitle: "Opus 5.5 长会话设计"
date: 2026-09-24
originalTitle: "Coding sessions are longer and use more context. Claude Opus 5.5 is built with that in mind."
sourceUrl: "https://claude.com/resources/articles/claude-opus-5-5-built-for-coding-sessions-that-use-more-context"
author: "Michael Segner"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 上下文工程, 开放与价格]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished；作者取自页面 JSON-LD。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去标题下的 Category、Product、Date、Reading time、Share 列表和页面尾部“Related articles”区块，一级标题降为普通文本，去掉链接文字里的“(opens in new tab)”，图片下载到 images/。原文存为 original.md。

**内容摘要**：文章介绍 Claude Opus 5.5 针对更长、更耗上下文的编码会话所做的定价、模型行为和 harness 调整；Anthropic 估计按 token 计费的典型工作负载下 Opus 5.5 的运行成本比 Opus 5 低约 40%。文中援引 2026 年 3 月至 9 月 Claude Code 使用数据：Claude 每次提示的工作时长增加 3.3 倍、每次提示的模型调用增加超过 40%、打断减少 68%，连接工具服务器或使用 skill 的可能性约翻倍，粘贴文本的可能性减少三分之一，每次请求的上下文增长 2.6 倍，输入与输出 token 比从 189:1 变为 324:1。按 token 计费时输入和输出 token 价格降低 20%，读取缓存 token 价格降低 60%，截至发布时 Opus 5.5 的缓存 token 价格是竞品模型的五分之一。Claude Code 一侧表示未命中缓存的输入减少超过 50%，并支持 Opus 5.5 和 Fable 5.1 会话中途更改 effort 级别而不重置缓存、API 与云客户设置一小时缓存有效期、fork 的子 agent 从父级缓存开始。文中还引用 Zeta Labs 的观察称 Opus 5.5 每个任务的轮次和工具调用少于 Opus 5，成本近半，最难任务完成数翻倍，并称其输出生成速度比 Opus 5 快 30% 以上。

**保留理由**：提供一组 Claude Code 使用趋势的官方统计和 Opus 5.5 的定价调整细节，并解释缓存机制、会话习惯与成本之间的关系。

---
