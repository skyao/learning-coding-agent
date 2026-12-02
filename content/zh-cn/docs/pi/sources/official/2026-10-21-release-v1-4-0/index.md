---
title: "Pi 1.4.0 版本说明"
linkTitle: "1.4.0 版本说明"
date: 2026-10-21
originalTitle: "v1.4.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.4.0"
altUrls: ["https://pi.dev/changelog/releases/1.4.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.4.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v1.4.0 的新功能包括：codemode `models.classify()` 的 `images` 支持 TypeSafe 的 Jev 与 Cloudflare 的 Clef 模型（`typesafe`、`cloudflare-workers-ai`、OpenRouter）；由 schema 生成的 `models.json` 完整参考文档；compaction 与分支摘要不再使用固定输出上限而改用模型自身的输出限制，`compaction.reserveTokens` 只决定何时触发 compaction，`generateSummary()` 与 `generateSummaryWithUsage()` 因此忽略 `reserveTokens` 参数；codemode 在两个 worker 都忙时最多等待 60 秒而非立即失败，`PI_CODEMODE_MAX_WORKERS` 可调高上限；支持 Rex 终端。变更还包括 provider 归属头改由 pi-ai 客户端身份统一提供，扩展的 `before_provider_headers` 不再看到 OpenRouter、NVIDIA NIM、OpenCode 的归属头（返回 `null` 仍可移除），以及若干默认模型更新。修复项涉及 `/compact <instructions>` 在被拆分的 turn 上忽略指令、输出被截断后恢复导致孤立工具结果、`grep` 工具改为 `rg --no-config`、仅含空白的工具输出致请求 400、Copilot 请求体过大时改为压缩重试，以及 OpenAI Responses 删除工具后丢失 prompt cache。

**保留理由**：集中记录了 compaction 摘要预算策略、并行脚本与子智能体的 worker 调度、会话恢复与扩展工具激活、工具输出边界情况等设计细节。
