---
title: "Harness engineering：在 agent 优先的世界里使用 Codex"
linkTitle: "Harness engineering"
date: 2026-02-11
originalTitle: "Harness engineering: leveraging Codex in an agent-first world"
sourceUrl: "https://openai.com/index/harness-engineering/"
author: "Ryan Lopopolo"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 上下文工程, 协作流程]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。待翻译。

**内容摘要**：OpenAI 一个团队用五个月构建并发布了一个内部 beta 产品，仓库中没有任何人工手写的代码，所有应用逻辑、测试、CI 配置、文档和内部工具都由 Codex 生成，估计只用了手写所需时间的约 1/10。仓库从 2025 年 8 月下旬的空仓库开始，五个月后约有一百万行代码、约 1,500 个已合并 PR，3 名工程师驱动 Codex，人均每天 3.5 个 PR，团队扩大到 7 人后吞吐量反而上升。文中总结的做法包括：把约 100 行的 AGENTS.md 当作目录而非百科，以结构化的 docs/ 目录作为系统记录；让应用 UI、日志、指标对 Codex 可读（Chrome DevTools Protocol、LogQL/PromQL）；用自定义 linter 和结构测试强制架构约束；采用极少阻塞合并的 merge 理念。单次 Codex 运行可连续处理单个任务六小时以上。

**保留理由**：官方对 agent-first 软件工程实践（仓库知识组织、agent 可读性、架构约束）的一手长文，是 Symphony 一文所引用的前作，别的篇没有这套完整的方法论。
