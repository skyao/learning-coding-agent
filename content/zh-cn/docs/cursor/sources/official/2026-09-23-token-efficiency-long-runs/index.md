---
title: "提升长任务的 token 效率"
linkTitle: "token 效率"
date: 2026-09-23
originalTitle: "Improved token efficiency for longer agent runs"
sourceUrl: "https://cursor.com/blog/improved-token-efficiency"
author: "Jediah Katz"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [上下文工程, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。开头演示 GIF 写成一行视频占位并保留 MP4 原地址；图表为脚本渲染，正文中留下重复的小标题与图例文字。

**内容摘要**：Cursor 称过去几个月对 agent harness 做了多项效率改造，在质量不降的前提下把用户的 token 成本降低 7%。具体包括：随着模型变强，把系统提示词裁掉约 66%；把多数使用率低于 20% 会话的内置工具改为按需加载，使静态上下文里的工具描述 token 减少 60%（此前对 MCP 工具做同样处理时，调用过 MCP 的会话总 token 减少 46.9%）。缓存方面，自 GPT-5.6 起 OpenAI API 支持显式缓存断点，Cursor 在稳定层之后、增长的对话之前设置断点，并把易变内容移入「phantom user message」，冷缓存未命中率降低 20%。文件读取改为每十行才标一次行号，缓存读取 token 减少 1.6%。此外删去鼓励使用子 agent 的提示，并收紧子 agent 的选模型逻辑，只在用户或 harness 指示时才换模型。

**保留理由**：逐项列出了 harness 层面的 token 优化手段及各自的量化收益，包括缓存断点用法与行号策略这类实现细节，是理解上下文工程成本结构的一手材料。
