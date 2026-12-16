---
title: "构建实时弹球赔率游戏"
linkTitle: "构建弹球赔率游戏"
date: 2026-12-16
originalTitle: "Build a live bouncing-ball odds game"
sourceUrl: "https://antigravity.google/docs/learn/build-live-bouncing-ball-odds-game/"
altUrls: ["https://antigravity.google/docs/learn/build-live-bouncing-ball-odds-game.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：这是一篇教程，示范从空文件夹用 `/plan` 和 `/browser` 构建 BounceOdds 弹球预测市场游戏。起始提示词要求零外部 npm 依赖、Node.js 20.19+、服务绑定 127.0.0.1:3000、以 Server-Sent Events 推送实时位置、股价从 $0.50 起并由 Momentum、Contrarian、Late Sniper 三个 bot 参与交易，以及单屏 Canvas UI 和 5-Slot Arcade 模式。`/plan` 在所有计划可用，`/browser` 的内置浏览器需 Antigravity App `v2.30.0+` 的个人账号，CLI 和企业账号需 Chrome `v144+`；教程还给出计划审批、单元测试、浏览器冒烟检查及故障排查步骤。

**保留理由**：提供完整可复用的 starter 提示词、计划验收要点表、扩展提示和故障排查，示范 `/plan` 先行审批与 `/browser` 定向验证的分工。
