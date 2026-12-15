---
title: "GPT-5-Codex 系统卡"
linkTitle: "GPT-5-Codex 系统卡"
date: 2025-09-15
originalTitle: "Addendum to GPT-5 system card: GPT-5-Codex"
sourceUrl: "https://cdn.openai.com/pdf/97cc5669-7a25-4e63-b15f-5fd5bdc4d149/gpt-5-codex-system-card.pdf"
altUrls: ["https://deploymentsafety.openai.com/gpt-5-codex"]
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 安全]
products: [codex]
dateNote: "date 取系统卡 PDF 封面日期。"
---

{{< source-info >}}

**收录说明**：从 Deployment Safety Hub 页面的「View PDF」链接下载官方系统卡 PDF，用 pdftotext -layout 抽取全文存为 original.md。删去页首的机构与日期行、每页页码，把编号章节标题转为 Markdown 标题，表格以文本对齐形式保留，图表未单独保存为图片。待翻译。

**内容摘要**：GPT-5-Codex 是面向 Codex 智能体编码优化的 GPT-5 版本，通过在多种环境中对真实编码任务进行强化学习训练，原文明确说明它不面向通用聊天应用。安全训练覆盖恶意任务与提示注入：恶意软件拒绝评测得分为 1（codex-1 为 0.98），编码环境中成功忽略提示注入的评测为 0.98；潜在后果包括数据外泄、植入后门等有害代码修改和数据破坏。产品层默认在 OpenAI 托管的隔离容器或本地 macOS Seatbelt、Linux seccomp 与 landlock 沙箱中运行，默认禁用网络访问并把文件编辑限制在当前工作区，用户可按项目配置网络 allowlist/denylist，或审批后在沙箱外以全权限运行。Preparedness 将生物与化学按 High 风险处理，网络安全虽强于前代但未达到 High 能力阈值，仍投入了额外监控和面向用户的安全操作指南等保障。

**保留理由**：该系列最早的一篇专用系统卡，提供后续模型沿用的 Codex 沙箱、默认断网与按项目网络策略等产品安全基线，以及恶意软件拒绝和提示注入专用评测结果。
