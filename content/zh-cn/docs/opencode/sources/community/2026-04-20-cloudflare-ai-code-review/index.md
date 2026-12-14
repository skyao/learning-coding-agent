---
title: "大规模编排 AI 代码评审：Cloudflare 的 OpenCode 实践"
linkTitle: "Cloudflare 评审实践"
date: 2026-04-20
originalTitle: "Orchestrating AI Code Review at scale"
sourceUrl: "https://blog.cloudflare.com/ai-code-review/"
altUrls: ["https://blog.cloudflare.com/zh-cn/ai-code-review/"]
author: "Ryan Skidmore"
publisher: "Cloudflare"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [多智能体, 协作流程, 扩展机制]
products: [opencode]
updatedAt: "2026-07-15"
---

{{< source-info >}}

**收录说明**：直接下载网页后抽取正文；Cloudflare 博客的图片是懒加载占位，已换回原始文件地址并下载到 `images/`；删去文末招聘段与标签列表。原文另有日文、韩文、繁体中文版本，收英文版。

**内容摘要**：Cloudflare 工程博客，2026 年 4 月 20 日发布（7 月 15 日更新）。系统在 GitLab CI 中以 OpenCode 为底层智能体：用 `Bun.spawn` 启动协调者进程，提示词经 stdin 传入以避开 `ARG_MAX`，输出为 JSONL；协调者通过一组插件（gitlab、cloudflare、codex、braintrust、agents-md、reviewer-config、telemetry）调用 `spawn_reviewers` 工具，最多并发 7 个专职评审（安全、性能、代码质量、文档、发布、工程 Codex 合规），再由协调者去重、重新归类、定级并只发一条结构化评论。按 diff 分 trivial、lite、full 三档，只有 full 档跑齐全部专职评审；模型按难度分级，协调者用 Claude Opus 4.7 或 GPT-5.4，重活子评审用 Claude Sonnet 4.6 与 GPT-5.3 Codex，文档类用 Kimi K2.5。2026 年 3 月 10 日至 4 月 9 日在 5,169 个仓库完成 131,246 次评审、覆盖 48,095 个 MR，中位耗时 3 分 39 秒，平均成本 1.19 美元、中位 0.98 美元、P99 4.45 美元。期间产出 159,103 条发现（平均每次 1.2 条），消耗约 1200 亿 token，缓存命中率 85.7%，人工覆盖（break glass）288 次，占 MR 的 0.6%。

**保留理由**：给出罕见的规模化生产数据——评审次数、成本分位数、按评审智能体的发现数与 token 拆分，以及利用 OpenCode 服务端架构与 SDK 做多会话编排、熔断与故障回退的具体工程做法。

---
