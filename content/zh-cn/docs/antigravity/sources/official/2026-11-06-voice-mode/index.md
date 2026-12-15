---
title: "Antigravity 语音模式"
linkTitle: "语音模式"
date: 2026-11-06
originalTitle: "Voice mode in Antigravity"
sourceUrl: "https://antigravity.google/blog/antigravity-voice-mode/"
altUrls: []
author: "Nick Van der Auwermeulen"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 模型, 安全]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（`div.content-section`）；删去页首分享按钮、文末下载引导与相关链接，图片下载到 `images/`。原文存为 original.md，待翻译。

**内容摘要**：Antigravity 在 App 和 CLI 推出由 Gemini Live 驱动的语音模式，支持与 agent 实时双向语音对话、在任务运行中随时打断和口头批准权限请求。Gemini Live 直接听取语音而非转写文本，CLI 需 1.5.0 及以上版本；默认 agent 保持安静，仅在需要回答或输入时说话，说“keep me posted”后约每 30 秒更新一次，也可自定义间隔。它提供九种声音和 0.75x 到 2x 的语速，支持语音批准“仅本次”“本会话”等权限，但删除文件、提权命令、强推 Git 等破坏性操作不能在语音中批准，仍需在屏幕点击 Allow。语音模式限定在发起它的对话内，结束时仍有任务继续运行；CLI 用 `/voice live` 或 F6 启动，另有 `/voice speaker`、`/voice speed`、`/voice duplex on` 等命令，SSH 场景可通过 `agy mic-serve` 和 `ANTIGRAVITY_MIC` 使用本机麦克风。

**保留理由**：完整说明语音模式的交互方式、语音权限护栏（破坏性操作禁止语音批准）、声音/语速选项，以及 CLI 命令和 SSH 下的麦克风配置。
