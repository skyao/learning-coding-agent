---
title: "Bugbot 提速超 3 倍并降价 22%"
linkTitle: "Bugbot 提速降价"
date: 2026-06-10
originalTitle: "Bugbot is now over 3x faster, 22% cheaper, and finds 10% more bugs"
sourceUrl: "https://cursor.com/blog/bugbot-updates-june-2026"
author: "Jason Smale, Yuri Volkov, Michael Zhao"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [功能更新, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Bugbot 运行速度提升超过 3 倍、成本降低 22%，每次审查多发现 10% 的 bug，90% 的运行在三分钟内完成。用户可在推送前用 /review 运行 Bugbot 与 Security Review，该命令与 GitHub、GitLab 上的 Bugbot 同步，相同 diff 不会重复审查，功能已在 Cursor 3.7+ 和 cursor.com/agents 提供，CLI 支持即将推出。Bugbot 还可配置为仅审查自上次审查以来的新增改动。性能提升来自 harness 改进和 Composer 2.5 训练进展，Bugbot 现由 Composer 2.5 驱动；若组织禁用该模型，会自动回退到下一个最佳可用模型。

**保留理由**：给出 Bugbot 提速降价的量化结果、/review 推送前审查工作流及 Composer 2.5 支持情况。
