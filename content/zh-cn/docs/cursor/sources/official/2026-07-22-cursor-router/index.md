---
title: "Cursor Router：面向团队的智能模型路由器"
linkTitle: "Cursor Router"
date: 2026-07-22
originalTitle: "Introducing Cursor Router"
sourceUrl: "https://cursor.com/blog/router"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [发布, 模型, 开放与价格, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。正文中的 Mux 演示视频改写为视频占位行（`stream.mux.com` 地址）。

**内容摘要**：Cursor 面向团队和企业推出智能模型路由器 Cursor Router，自动把每个请求路由到最适合任务的模型。其核心是一个在 600k+ 实时请求上训练、并在数百万请求的在线 A/B 测试中评估的请求分类器，按 query、上下文、任务复杂度和领域路由，并以用户满意度（AFC）为优化目标。Router 提供 Intelligence、Balance、Cost 三种模式；官方称 Auto Intelligence 在约 60% 更低成本下达到接近 Fable 的满意度，Auto Balance 在用户满意度上高于 Opus 4.8 且成本低约 36%。早期接入中三个高流量客户节省 30%–50%；单次提交成本为 Intelligence $6.76、Balance $4.63，而 Fable 5 为 $12.69、Opus 4.8 为 $7.34。Cursor Router 即日起面向 Teams 和 Enterprise 计划在桌面端、Web、iOS、CLI 和 SDK 上提供。

**保留理由**：提供 Cursor 模型路由的训练规模、三种模式、在线 A/B 评测指标与按 commit 计费的一手数据，是其他资料里没有的模型选择与成本机制细节。
