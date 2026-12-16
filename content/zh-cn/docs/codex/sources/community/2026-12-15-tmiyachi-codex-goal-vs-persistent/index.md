---
title: "从回合结束条件看 Codex goal 模式与 Persistent 模式的区别"
linkTitle: "goal 与 Persistent 模式"
date: 2026-12-15
originalTitle: "CodexのgoalモードとPersistentモードの違いを、ターンの終了条件から考える"
sourceUrl: "https://zenn.dev/tmiyachi/articles/codex-turn-loop-design"
author: "みやっち Toshimitsu Miyachi（tmiyachi）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [Agent 循环]
products: [codex]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-15）。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人分析文章（日文）；文章从回合的结束条件比较 Codex 的 goal 模式与 Persistent 模式，引用 OpenAI 的 agent loop 相关文章，文末链接到作者所在 AI Crew 的相关系列文章。通过 Zenn 文章 API 取正文；删去文末作者卡片、目录与评论区。原文存为 original.md（无图片）。已翻译。

**内容摘要**：文章解释 GPT-6.3 Astra 的 Codex 在持续作业中 `/goal` 与 `/persistent` 两种模式的区别：把收到指示到最终回答作为 1 个 turn，传统 goal 模式在模型给出中间回答后由外循环对照原目标发出新指示、跨 turn 继续，而 Persistent 模式在同一 turn 内围绕假设持续试错并完成修改与再测试。作者指出当前 ChatGPT 桌面应用在支持的模型上无论输入 `/goal` 还是 `/persistent` 都会启用持续模式，非支持模型时 `/goal` 使用传统方式；持续作业也不保证定时启动或 24 小时连续运行，按时的记录采集和异常通知应交给定期执行。文章以每小时向仓库发送订单（上午 10 点到次日 9 点共 24 次，凌晨 1 点时已检查的发送次数为 16 次、未送达 0 次、剩余 8 次，次日 9 点共 24 次、未送达 1 次）为例，说明把“未送达为零”作为结束条件会过早结束或永远无法结束，应把“观测完成”和“每个订单的接收状态判定（0 次为未送达、2 次以上为重复、读不到记录则保留判定）”分开。作者还以 120 件订单中 101 号缺失、102 号重复为例，指出即使续跑条件很精确，若负责验证的另一个 AI 不能直接读取原始订单列表与接收记录，仍会漏检。

**保留理由**：给出了对 `/goal` 与 `/persistent` 内循环/外循环机制差异的独立梳理，并用订单配送和 120 条记录的例子说明终止条件与验证输入设计的盲点，补充了官方操作说明之外的实践分析。

---
