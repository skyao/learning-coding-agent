---
title: "Pi 文档：虚拟模型"
linkTitle: "虚拟模型"
date: 2026-09-28
originalTitle: "Virtual Models"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/virtual-models.md"
altUrls: ["https://docs.pi.dev/latest/virtual-models"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [模型, 扩展机制]
products: [pi]
updatedAt: "提交 540e174c72（2026-09-28）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/virtual-models.md；文档站 docs.pi.dev/latest/virtual-models 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：虚拟模型（virtual model）是由扩展注册的可选模型，每次请求由路由器（router）映射到一个实际模型和思考等级，用户只需选择一个模型；它出现在 `/model`、`--model` 等处，可挂在任意 provider 下，如 `openai-codex/auto`。文档区分「选择」（记入 `model_change` 和 `thinking_level_change` 条目）与「分发」（记入每条 assistant 消息），provider 只收到实际模型；上下文用量和压缩按产生最新响应、或本次路由到的实际模型的限制计算。`route(request, ctx)` 在每次请求前运行，请求原因 `reason` 分 `user`、`continuation`、`retry`、`direct` 四类；对 `continuation` 返回 `previous`、对 `retry` 返回 `failed` 可保持提示词缓存有效，中途换模型会丢失缓存。路由器可返回 `state`，由 Pi 存在会话分支上，随分支和压缩保留；示例 `jev-router.ts` 先用 Jev 分类器选定的强模型规划并做首次编辑，再一次性切到更便宜的模型，接受一次缓存未命中。

**保留理由**：这是虚拟模型机制的完整接口说明，包括选择与分发的分离、缓存与重试语义、路由状态的存放，版本说明和 1.0 公告里只有一行带过。
