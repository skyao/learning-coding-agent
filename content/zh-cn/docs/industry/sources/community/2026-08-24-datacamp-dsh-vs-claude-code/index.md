---
title: "DeepSeek Harness 与 Claude Code：同一模型下有什么不同"
linkTitle: "DataCamp：dsh 对 Claude Code"
date: 2026-08-24
originalTitle: "DeepSeek Harness vs. Claude Code: What Changes With the Same Model?"
sourceUrl: "https://www.datacamp.com/blog/deepseek-harness-vs-claude-code"
author: "Khalid Abdelaty"
publisher: "DataCamp（博客）"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, 扩展机制, 安全]
products: [deepseek-harness, claude-code]
reprintUrl: "https://web.archive.org/web/20260911113920id_/https://www.datacamp.com/blog/deepseek-harness-vs-claude-code"
dateNote: "date 取页面 JSON-LD 的 datePublished（2026-08-24T15:00:00Z）。原站拒绝自动访问（403），依据 Internet Archive 2026-09-11 11:39:20（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：在线教育平台 DataCamp 的博客，作者在 Windows 上用同一个模型、同一仓库和提示词分别运行 DeepSeek Harness 与 Claude Code，并比较两者的架构、权限与成本。原站对直接下载返回 403，经用户 2026-12-01 同意改用 Internet Archive 快照；快照的静态 HTML 不含正文，从页面内嵌的 __NEXT_DATA__ 数据按顺序取出正文、图片与 FAQ 块重建后抽取，删去目录、课程推广、作者简介和课程轮播；两段 Wistia 嵌入视频改为占位链接；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者在 Windows 上用同一个模型 Claude Sonnet 5，让 DeepSeek Harness 和 Claude Code 修复同一个 TypeScript 小库中的一行错误，十个测试里有三个失败。两者产出的补丁逐字节相同，原测试集均通过；Claude Code 报告用时 55.0 秒，Harness 为 125.4 秒。Harness 的 `workspace-write` 沙箱在 Windows 上无法启动，Web UI 三次请求批准，作者授予了 `danger-full-access`；Claude Code 使用 `accept-edits`。成本方面，Harness 这次运行按 Anthropic API 标价约 0.11 美元，Claude Code 显示 0.349 美元（使用订阅凭据），文中说二者来自不同计费系统，不能直接比较。作者还对比了两者的架构，并说明只做了一次计时试验，结论只是一个 Windows 案例。

**保留理由**：提供同一模型下两个 harness 的对照实测，包括补丁、用时、权限批准次数和成本，已收的基准资料多为不同模型或多 harness 打分，没有与 Claude Code 在同一模型下的单任务对照。另有对两者扩展单元、会话日志和模型支持范围的并列表格。
