---
title: "解除 harness 的束缚：前沿模型不再需要的反模式"
linkTitle: "解除 harness 束缚"
date: 2026-12-08
originalTitle: "Unhobbling agent harnesses"
sourceUrl: "https://claude.dev/blog/unhobbling-agent-harnesses/"
author: "Lance Martin"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 上下文工程]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本；图片下载到 images/。原文存为 original.md。

**内容摘要**：文章列出一组让前沿模型变慢、变贵的 harness 反模式：为旧模型补缺陷而加的验证仪式、逐次工具调用评审、推理脚手架、固定流程、窄工具、强制子 agent 委派、过小的 token 预算和强调语。作者用同一套 support-desk benchmark 逐项量化：让 Opus 5.5 在退款或升级后复查订单使每张工单成本上升约 23%，逐次工具调用评审上升约 89% 而无准确率收益，强制委派给专家 subagent 上升约 55%，「每张工单格外小心」上升约 11%。给 12 张工单 6,000 token 预算并显示倒计时，最后五张的解决率只有 41%，40,000 token 预算下为 100%。文章提到 Claude Code 在 Opus 5、Fable 5 上删掉超过 80% 的系统提示而无编码评测损失，并给出 `prompt-audit`、`harness-audit` 两个审计命令；植入 8 个反模式后逐个审计，每张工单成本平均降约 23%、准确率升约 0.8 个百分点。

**保留理由**：从「删结构」方向给出每类反模式的单变量成本实测和可直接运行的审计命令，与已收的 harness 设计文章（加结构一侧）互为反面证据。
