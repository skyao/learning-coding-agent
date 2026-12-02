---
title: "Pi 1.6.0–1.6.1 版本说明"
linkTitle: "1.6.0–1.6.1 版本说明"
date: 2026-11-20
originalTitle: "v1.6.0, v1.6.1"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.6.0"
altUrls: ["https://github.com/earendil-works/pi/releases/tag/v1.6.1", "https://pi.dev/changelog/releases/1.6.0", "https://pi.dev/changelog/releases/1.6.1"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
updatedAt: "v1.6.1（2026-11-25）"
dateNote: "date 取 v1.6.0 的 GitHub Release 发布时间（UTC）；更新日期为本页最后一个版本的发布时间。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.6.0、v1.6.1 的说明正文，按版本先后合为一篇，每个版本一节并注明各自的发布日期和地址；pi.dev/changelog 各版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v1.6.0 的新功能是 GPT-6.2 Astra 与 GPT-6.2 Sol，在 `openai`、`azure`、`openai-codex` 上可用，两者拒绝 `none` 与 `minimal` 推理强度因而没有 `off` 思考级别，GPT-6.2 Sol 成为这三个 provider 的默认模型。其破坏性变更是扩展组件的 `render()` 现在返回 `readonly string[]`，`Container` 在子组件未变时返回同一缓存数组，原地修改渲染输出的扩展须先复制。其他变更包括 find 工具的路径模式改为相对搜索目录（`src/*.ts` 不再匹配 `pkg/src/a.ts`，需用 `**/src/*.ts`）、Anthropic 消息线程对任何 baseUrl 在 api.anthropic.com 的 provider 默认开启、llama.cpp 扩展默认端口改为 9931、新增 OpenAI 丢弃推理项时的会话提示，以及更新 `undici` 修复安全公告。v1.6.1 新增 codemode `models.classify()` 可调用的 GitHub Copilot `gpt-6-luna-decisions` 与 Radius 决策模型，结果含 `responseId`；破坏性变更是 `showCacheMissNotices` 被拆为 `notices.cacheMisses`、`notices.cacheWarming`、`notices.compactionCosts`、`notices.reasoningDrops` 四项（旧值自动迁移，`getShowCacheMissNotices()` 等 API 移除）；还新增 `blockedKind`、bash 工具的 `full_output_error`，`after_provider_response` 对 4xx/5xx 与重试也触发，并修复了 Codex 上思考级别变更与 GPT-6.2 系统提示的缓存命中问题。

**保留理由**：记录了 prompt cache 失效的可观测性设计、扩展渲染契约、find/grep 工具语义、工具输出截断落盘失败的反馈，以及 provider 响应钩子的扩展点。
