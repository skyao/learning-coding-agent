---
title: "ChatGPT Codex：缺失的使用手册"
linkTitle: "Latent Space 谈 Codex"
date: 2025-05-16
originalTitle: "ChatGPT Codex: The Missing Manual"
sourceUrl: "https://www.latent.space/p/codex"
altUrls: ["https://latent.space/p/codex/"]
author: "Josh、Alexander（OpenAI Codex 团队）；主持 Alessio、swyx"
publisher: "Latent Space（播客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [产品形态, 运行环境, 上下文工程]
products: [codex]
dateNote: "date 取页面 JSON-LD 的 datePublished（美国太平洋时间）。节目页本身是完整文字稿。"
---

{{< source-info >}}

**收录说明**：Latent Space 播客节目页，与 OpenAI Codex 团队的 Josh、Alexander 对谈，录于 ChatGPT 中的 Codex 研究预览发布当天；页首「Best Practices」是主持方的总结。节目页本身是完整文字稿（有转写错字），直接下载网页，用 extract.py 抽取；删去页首大会推广、YouTube 嵌入（改为视频链接行）和正文中的赞助位。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：页首列出主持方总结的最佳实践：写模块化代码、用 linter、formatter 和 commit hook 给机器更快的反馈、研究预览期放开用（每小时最多 60 个实例）、维护分层的 AGENTS.md、选用有类型的语言。访谈中嘉宾介绍 codex-1 是 o3 的微调版，产品思路是让 agent 拥有自己的计算机，起源于 CLI 的 full auto 模式和把 CLI 放进 CI 自动修测试的实验。任务目前上限一小时，运行时断网，环境脚本主要用于安装依赖；嘉宾还解释了 AGENTS.md 为何不直接用 README。

**保留理由**：发布当天的团队对谈，给出官方公告没有的运行限制和 AGENTS.md 的设计考虑。
