---
title: "使用 Jules 构建：你的异步编码智能体"
linkTitle: "Jules 公测上线"
date: 2025-05-20
originalTitle: "Build with Jules, your asynchronous coding agent"
sourceUrl: "https://blog.google/innovation-and-ai/models-and-research/google-labs/jules/"
altUrls: []
author: "Kathy Korevec"
publisher: "Google"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态, 运行环境]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去网站导航、分享按钮、文末推荐与订阅区，图片下载到 `images/`；大动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：Google 的编码智能体 Jules 从 Google Labs 进入公开测试，向所有 Gemini 可用地区的用户开放且无需等待名单。Jules 将代码库克隆到 Google Cloud 虚拟机，读取完整项目上下文，执行写测试、构建功能、修 bug、升级依赖等任务，并异步在后台工作，完成后给出计划、推理和变更 diff。它使用 Gemini 2.5 Pro，支持 GitHub 集成、并行执行、修改计划和音频变更日志，且默认私有、不用私有代码训练。公测期间免费但有限额，未来计划引入收费。

**保留理由**：记录 Jules 的初始产品形态、云端虚拟机执行模型与 Gemini 2.5 Pro 配置，是理解其后来关停与数据导出安排的前史。

---
