---
title: "语音模式"
linkTitle: "语音模式"
date: 2026-12-15
originalTitle: "Voice mode"
sourceUrl: "https://antigravity.google/docs/voice-mode/"
altUrls: ["https://antigravity.google/docs/voice-mode.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：介绍 Antigravity App 和 Antigravity CLI 的语音模式：由 Gemini Live 驱动，可与 agent 语音对话、在任务运行中引导或停止任务、语音回答权限提示和提问，并选择是否听取口头进度更新。CLI 的语音模式需要 Antigravity CLI 1.5.0 及以上；SSH 会话需在本机运行 agy mic-serve 并设置 ANTIGRAVITY_MIC。默认 agent 安静工作，开启口头更新后约每 30 秒播报一次；App 中语速可调 0.75x 到 2x，CLI 音量 0–100、语速 0.5–3。语音不能批准破坏性操作（如 rm、sudo 或 force-push 到 Git 远程），只能在屏幕上点击 Allow 批准但仍可语音拒绝。语音模式一次只能在一个对话中开启，App 仅限本地对话，CLI 的远程 agent 会话、print 模式和 Remote Agents 不支持；远程 CLI 会话暂不可用 /voice live 和听写。

**保留理由**：覆盖语音模式的入口与 App 和 CLI 差异、语音权限边界（破坏性操作不可语音批准）、进度间隔与语速等可调参数及平台限制，是了解该交互形态的唯一资料。
