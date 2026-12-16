---
title: "避免夜间无人值守翻车：Claude Code 与 Codex 的预算上限与强制停止设计"
linkTitle: "夜间无人值守预算与强制停止"
date: 2026-12-16
originalTitle: "Claude Code/Codexを夜間放置して痛い目を見ないための予算上限と強制停止の設計"
sourceUrl: "https://zenn.dev/doi_doi/articles/9f51eb0ce577af"
author: "doi（doi_doi）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [开放与价格, 安全]
products: [claude-code, codex]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-16）。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人技术文章（日文）；文章面向 Claude Code 与 Codex 一类可无人值守运行的编程智能体，讨论预算上限、STOP 文件与 PAUSED 状态的防护设计，附 Python 标准库实现例与常见失败对策。通过 Zenn 文章 API 取正文；提示框还原为引用块，文末链接卡片还原为链接，删去作者卡片与目录。原文存为 original.md（无图片）。已翻译。

**内容摘要**：文章针对 Claude Code 或 Codex 夜间无人值守自律循环可能反复重试、推高 API 费用的风险，主张在运行循环外部设置物理停止机制，而非只靠自然语言提示。作者提出三层设计：每步开始前用“当前累计费用＋下一步预估费用”做事前拦截（预估采用过去步骤最大成本，初次使用保守固定值），并同时设置累计 token 上限及 API 提供方侧的额度上限；使用 `run/STOP` 共享停止文件让所有 worker 和定期任务在每步前检查，且只允许自动清理 `owner` 为 `"automation"` 的文件；达到上限或连续出错时不停留在异常崩溃，而是保存状态、释放锁、通知人类并进入 `PAUSED` 待机，避免 cron 或监控自动重启导致再次暴走。文章给出仅使用 Python 3.11 以上标准库的示例，包括预算 30.00 日元、每步 15.75 日元时在开始下一步前判定 `15.75 + 15.75 > 30.00` 并保存 `paused` 状态，以及事后统计、子进程超时过长、停止后自动重启这三类常见失败。

**保留理由**：提供了可直接套用到夜间无人值守运行的预算事前拦截、共享 STOP 文件和 PAUSED 状态迁移设计，以及仅依赖 Python 标准库的可运行示例和常见失败清单，补充了运行成本与中断控制的实践细节。

---
