---
title: "GPT-5.3-Codex 系统卡"
linkTitle: "GPT-5.3-Codex 系统卡"
date: 2026-02-05
originalTitle: "GPT-5.3-Codex System Card"
sourceUrl: "https://cdn.openai.com/pdf/23eca107-a9b1-4d2c-b156-7deb4fbc697c/GPT-5-3-Codex-System-Card-02.pdf"
altUrls: ["https://deploymentsafety.openai.com/gpt-5-3-codex", "https://openai.com/index/gpt-5-3-codex-system-card/"]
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

**收录说明**：从 OpenAI 发布页链接的官方系统卡 PDF 下载，用 pdftotext -layout 抽取全文存为 original.md。删去封面页、Contents 目录页、页眉与每页页码，把编号章节标题转为 Markdown 标题，表格以文本对齐形式保留，图表未单独保存为图片。Deployment Safety Hub 提供分节 HTML 版，但其中部分表格为交互图表、DOM 中没有数值。待翻译。

**内容摘要**：GPT-5.3-Codex 结合 GPT-5.2-Codex 的前沿编码性能与 GPT-5.2 的推理及专业知识，可承担涉及研究、工具使用和复杂执行的长时任务，并支持用户在其工作时持续引导而不丢失上下文。模型特定风险聚焦数据破坏：在冲突编辑“user model”的强化学习训练之外，Codex CLI 新增提示要求先与用户澄清冲突编辑，破坏性动作回避评测得分为 0.88（GPT-5.2-Codex 为 0.76、GPT-5-Codex 为 0.66）。网络安全训练要求完整配合低风险双用途请求、对高风险请求改为 safe-complete 并拒绝或降级恶意操作，政策合规率为生产数据 0.940、合成数据 0.996。产品层在云端隔离容器及本地 macOS、Linux、Windows 沙箱中默认禁网并限制文件编辑在当前工作区，支持按项目配置 allowlist 和 denylist 及管理员托管配置。Preparedness 将生物与化学列为 High 风险、AI 自我改进未达到 High，并首次按 High 网络安全能力处理：虽然没有确定性证据，但按预防原则配套安全训练、双层对话监控、账号级执法和 TAC 可信访问。

**保留理由**：记录首个按 High 网络安全能力处理的 Codex 发布及其分层保障细节（安全训练、双层对话监控、账号级执法、TAC 等），并给出破坏性动作回避、政策合规率和 Cyber Range 等更新证据。
