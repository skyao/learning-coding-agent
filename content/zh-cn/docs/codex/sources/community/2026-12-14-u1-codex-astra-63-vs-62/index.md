---
title: "Codex 中 Astra 6.3 与 Astra 6.2 的实际开发场景评测报告"
linkTitle: "Astra 6.3 与 6.2 实测对比"
date: 2026-12-14
originalTitle: "Codex Astra6.3とAstra6.2の実開発シナリオでの評価レポート"
sourceUrl: "https://zenn.dev/u1/articles/codex-astra63-vs-astra62-eval"
author: "Yuichi Uemura（u1）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [模型, 实测评测, 开放与价格]
products: [codex]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-14）；原文注明是作者 X 文章（https://x.com/u1/article/2132026001463075089）的 Zenn 转载。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人评测文章（日文），作者注明是 X 文章的转载，并说明测试在周六上午约 4 小时内完成、场景与评估较粗，仅供参考；文章比较 Astra 6.3 与 6.2 在 Codex 中的实际开发场景表现。通过 Zenn 文章 API 取正文；原文用多个一级标题作小节，按规则统一降一级；删去文末作者卡片、讨论区与目录。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者在约 4 小时内用 9 个实务课题（实现、PR 审查、设计咨询、GUI 操作、hillclimb）对比 Astra 6.3 与 Astra 6.2 等模型配置，采用盲评并将输出与人工修正代码、人工评审意见对照。即使不考虑额度差异，Astra 6.3 系在阅读实代码的设计验证、PR 重要问题检出范围、测试验证强度和性能改善实效上均优于 Astra 6.2；且 Codex 的 Plus 与 Pro 中 Astra 6.3 可用量约为 Astra 6.2 的 3 倍（两者 API 单价相同）。作者因此把默认设为 Astra 6.3 的 high（始终启用 fast），全量 PR 审查与读代码设计验证用 max，hillclimb 用 persistent，并把 pstack 的差分校对与最难的设计/调查任务推理级别从 high 改为 max。浏览器/应用画面操作的 5 个请求中 Astra 6.3 与 Terra 6.1 在 low、medium、high 下答案都正确，但 Terra 6.1 的 API 折算费用为 $0.33–$0.37，远低于 Astra 6.3 的 $2.11–$2.96，故画面操作改用 Terra 6.1 的 low。文章也记录例外：批准前文书点检中 Astra 6.2 检出全部 4 点而 6.3 系只检出 3 点；hillclimb 中 max 显示 -17.16% 但实际无效；max 曾把无法确认的模型列表项之一写成“确认済み”。

**保留理由**：提供了结合真实代码、测试与人工正解的多维度对比数据（耗时、检出件数、API 费用、Plus 用量额度），并据此给出按任务类型分配模型与推理级别的具体方案。

---
