---
title: "Google Antigravity 现在好用了吗？"
linkTitle: "Antigravity 评测"
date: 2026-11-18
originalTitle: "Wait, is Google Antigravity *good* now?"
sourceUrl: "https://seroter.com/2026/11/18/wait-is-google-antigravity-good-now/"
altUrls: []
author: "Richard Seroter"
publisher: "Richard Seroter's Architecture Musings"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 功能更新, 开放与价格]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（`div.entry-content`）；删去文末分享、点赞与评论区域，图片下载到 `images/`。作者在文首声明自己在 Google 工作，日常同时使用内部版和公开版的 Antigravity。原文存为 original.md，待翻译。

**内容摘要**：作者回顾 Antigravity 一年来的变化：从最初的 agent 化 VS Code 分支，到 2026 年 5 月改为以桌面 App 和 CLI 为主的 Antigravity 2.0，再到 2026 年 11 月认为其在关键领域追上竞品并有若干创新。他称过去 90 天（2026-08-19 至 2026-11-17）Antigravity 各产品面共发布 150 个版本化发布和 900 多个公开 changelog 条目，对比同期 Claude Code 约 84 个 CLI 发布、Devin 约 58 个跟踪发布、OpenCode 约 65 个 tagged 发布、OpenAI Codex 约 40 个发布事件。补齐的能力包括插件/skill/MCP 市场、手动上下文压缩（并把自动上下文检查点从 256k 提升到 512k tokens）、生命周期 hooks、AGENTS.md 与目录级规则、auto 权限模式、本地终端远程控制、`/btw` 侧问和浏览器使用、JSON 流式输出与 API key 认证。作者称相对独特的功能包括运行在持久云 VM 的 Remote Agents、Gemini 4 Argon/Carbon/Hydrogen/Orchestrator 与 Claude Sonnet 5.5/Opus 5.5、`/swarm` 共享看板多 agent、动态 Python 工作流、Gemini Live 全双工语音、子 agent 私信、生成式 UI，以及桌面/IDE/CLI/IDE 扩展/SDK 的覆盖面和免费层。企业能力包括 Gemini Enterprise Standard/Plus 席位捆绑或按量付费、多厂商前沿模型治理、池化配额与每用户上限、细粒度 harness/browser/MCP/插件护栏；仍缺 OS 级桌面电脑操作、自主 PR 合并和聊天工具内触发，以及自动记忆整合。

**保留理由**：这篇由 Google 员工撰写、声明使用个人 Pro 订阅的评测，横向对比了同期主要竞品的发布节奏，并系统列出 Antigravity 的补齐项、独有功能、企业治理和仍存差距，可作为产品进展的时间线参照。
