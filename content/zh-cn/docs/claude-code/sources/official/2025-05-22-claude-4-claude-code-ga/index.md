---
title: "Claude 4 发布，Claude Code 正式可用"
linkTitle: "Claude 4 与 Claude Code GA"
date: 2025-05-22
originalTitle: "Introducing Claude 4"
sourceUrl: "https://www.anthropic.com/news/claude-4"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [发布, 产品形态, 扩展机制, 模型]
products: [claude-code]
updatedAt: "2026-11-12"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。一张约 10 MB 的动图（Pokemon Red 导航笔记）改为指向原图的链接行。原文存为 original.md。待翻译。

**内容摘要**：Anthropic 发布 Claude Opus 4 和 Claude Sonnet 4，Opus 4 在 SWE-bench 上为 72.5%、Terminal-bench 为 43.2%，Sonnet 4 在 SWE-bench 上为 72.7%；定价 Opus 4 为每百万 token 15/75 美元，Sonnet 4 为 3/15 美元。两个模型支持扩展思考期间调用工具，并支持并行工具调用；给予本地文件访问时记忆能力显著提升，Opus 4 会创建记忆文件。相比 Sonnet 3.7，两者在易走捷径的 agent 任务上采取捷径或钻漏洞的概率低 65%。Claude Code 正式可用：提供 VS Code 和 JetBrains 的 beta 扩展，编辑直接显示在文件中；发布可扩展的 Claude Code SDK；Claude Code on GitHub 进入 beta，可在 PR 中标记 Claude Code 处理评审意见和 CI 错误，通过 /install-github-app 安装。

**保留理由**：记录 Claude Code 从研究预览到正式发布时新增的 IDE 集成、SDK 和 GitHub 后台任务三种交付形态，以及模型侧的并行工具调用与记忆文件能力。
