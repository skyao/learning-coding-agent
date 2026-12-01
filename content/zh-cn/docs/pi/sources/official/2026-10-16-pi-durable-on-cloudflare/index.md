---
title: "在 Cloudflare 上运行 Pi Durable"
linkTitle: "Durable on Cloudflare"
date: 2026-10-16
originalTitle: "Pi Durable on Cloudflare"
sourceUrl: "https://earendil.com/posts/pi-durable-on-cloudflare/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [运行环境, 产品形态]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil Engineering」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。原文存为 original.md。待翻译。

**内容摘要**：文章演示用 Pi Durable 在 Cloudflare Durable Objects 上构建多人聊天智能体：每个会话对应一个以 SQLite 存储的 Durable Object，可在空闲时休眠、由 alarm 唤醒。内容包括：用 `openDurableObjectSqliteStorage(ctx.storage)` 打开存储，并用 Pi Durable 的一致性测试套件（conformance suite）验证自定义后端；构造函数中用 `blockConcurrencyWhile` 初始化 harness；同一会话内可创建独立对话或从已提交条目分叉，用 request ID 回执避免重复创建；通过 `watchEvents` 向客户端推送原子快照和后续事件；休眠后按保存的 WebSocket 附件重开事件流，并把 Pi 任务的截止时间映射到 Durable Object 唯一的 alarm（至少一次语义，处理需幂等）；`search_history` 工具委托给一个拥有独立对话、可重放的子智能体，只搜索其他对话。本地运行需要 Node.js 22.19 以上、pnpm 11 和 OpenAI API key，示例明确没有身份验证。

**保留理由**：这是 Pi Durable 的第一个完整部署案例，展示存储适配、休眠恢复、alarm 映射和子智能体的具体写法，补足公告里只讲概念的部分。
