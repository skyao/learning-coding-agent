---
title: "面向 token 亿万富翁的极限 harness 工程：100 万行代码、每天 10 亿 token、0% 人写代码、0% 人工评审"
linkTitle: "访谈 Harness Engineering"
date: 2026-04-07
originalTitle: "Extreme Harness Engineering for Token Billionaires: 1M LOC, 1B toks/day, 0% human code, 0% human review — Ryan Lopopolo, OpenAI Frontier & Symphony"
sourceUrl: "https://www.latent.space/p/harness-eng"
altUrls: ["https://latent.space/p/harness-eng/"]
author: "Ryan Lopopolo；主持 swyx、Vibhu"
publisher: "Latent Space（播客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 上下文工程, 多智能体, 协作流程]
products: [codex]
dateNote: "date 取页面 JSON-LD 的 datePublished。节目页本身是完整文字稿。"
---

{{< source-info >}}

**收录说明**：Latent Space 播客节目页，嘉宾 Ryan Lopopolo（OpenAI，Harness engineering 一文的作者），主持 swyx 与 Vibhu。节目页本身是完整文字稿（有转写错字），直接下载网页，用 extract.py 抽取；删去 YouTube 嵌入（改为视频链接行）和正文中的赞助位。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：Ryan 介绍他所在团队五个月里不手写一行代码、全部由 Codex 完成内部产品，仓库超过一百万行。他谈到的做法包括：模型做不到时把任务拆成更小的构件；模型能用后台 shell 后，团队把构建时间压到一分钟以内；人工评审大多移到合并之后；用 skills、文档和质量评分把非功能性要求写进上下文，并对 MCP 有保留（会注入大量 token、干扰自动压缩）。他还介绍了用 Elixir 写的参考实现 Symphony，用来编排大量 Codex agent，规范以「ghost library」的形式分发，由 agent 在本地重建。

**保留理由**：Harness engineering 与 Symphony 两篇官方文章作者本人的长访谈，补充了构建时限、模型代际变化与自动合并边界等细节。
