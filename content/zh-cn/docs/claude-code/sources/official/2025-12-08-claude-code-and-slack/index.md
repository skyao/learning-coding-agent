---
title: "Claude Code 与 Slack"
linkTitle: "Claude Code 接入 Slack"
date: 2025-12-08
originalTitle: "Claude Code and Slack"
sourceUrl: "https://claude.com/resources/articles/claude-code-and-slack"
altUrls: ["https://claude.com/blog/claude-code-and-slack"]
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [协作流程, 产品形态, 功能更新]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。嵌入的视频写为占位行。原文存为 original.md。待翻译。

**内容摘要**：可直接从 Slack 向 Claude Code 委派任务，以 beta 研究预览形式推出。在 Slack 中 @Claude，Claude 会判断消息是否为编码任务，是则自动创建 Claude Code 会话，也可手动指定按编码任务处理。Claude 收集频道和线程中近期消息作为上下文，并根据已在 Claude Code on the web 认证的仓库自动选择运行任务的仓库。会话进行中 Claude 向 Slack 线程回报状态，完成后给出完整会话链接和直接打开 PR 的链接。使用需要已安装 Claude 的 Slack 应用，并具备 Claude Code on the web 的访问权限。

**保留理由**：说明 Slack 作为任务入口时，上下文收集、仓库选择和结果回传到 PR 的流程，属于协作流程与云端会话的结合。
