---
title: "Pi 文档：上下文压缩参考"
linkTitle: "上下文压缩"
date: 2026-10-16
originalTitle: "Compaction Reference"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/compaction.md"
altUrls: ["https://docs.pi.dev/latest/compaction"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [上下文工程]
products: [pi]
updatedAt: "提交 6fcb48670f（2026-10-16）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/compaction.md；文档站 docs.pi.dev/latest/compaction 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：参考文档说明 Pi 有两种摘要机制：压缩（compaction，上下文超过阈值或 `/compact` 触发）和分支摘要（`/tree` 切换分支时触发）。自动压缩条件为 `contextTokens > contextWindow - reserveTokens`，`reserveTokens` 默认 16384，`keepRecentTokens` 默认 20000，也可按模型覆盖（`compaction.modelOverrides`）。流程为向前累计估算 token 找切点、提取消息、调用 LLM 按结构化格式生成摘要（带上次摘要作迭代上下文）、追加 `CompactionEntry`（含 `firstKeptEntryId`）、重建上下文；不在工具结果处切分；单个用户消息跨度超出预算时生成两份摘要并合并。摘要格式含 Goal、Constraints & Preferences、Progress、Key Decisions、Next Steps，压缩摘要另有 Critical Context；序列化时省略 thinking 块，工具结果截断为 2000 字符；摘要请求关闭提示词缓存写入。扩展可通过 `session_before_compact`、`session_compact_failed`、`session_before_tree` 事件取消或自定义摘要。

**保留理由**：给出压缩的触发条件、默认值、切点规则、摘要格式和扩展钩子的权威参考，可核对「Pi 中的上下文压缩如何工作」一文的说法。
