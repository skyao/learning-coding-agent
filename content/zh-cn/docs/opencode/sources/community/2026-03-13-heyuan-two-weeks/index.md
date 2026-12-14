---
title: "OpenCode 评测：开源编程智能体，两周实测"
linkTitle: "两周实测"
date: 2026-03-13
originalTitle: "OpenCode Review: Open Source AI Coding Agent, 2 Weeks In"
sourceUrl: "https://www.heyuan110.com/posts/ai/2026-03-13-opencode-ai-coding-agent-review/"
altUrls: []
author: "Bruce"
publisher: "heyuan110.com"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [实测评测, 运行环境, 安全]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载网页后抽取正文；删去文末的相关阅读与订阅区。

**内容摘要**：作者把 OpenCode 作为主力编程智能体使用两周后，于 2026 年 3 月 13 日写出这篇评测。文中数据：MIT 许可、121K GitHub star、支持 75 个以上模型提供商、内置 LSP（约 40 种语言）、客户端-服务端架构默认端口 4096、桌面端基于 Tauri。正面体验包括：改一个 TypeScript 接口签名后 LSP 捕获了 40 多个文件的下游类型错误，按任务切换模型顺畅，权限可按命令设置（如 `git status` 允许、`git push` 需确认）。问题包括：上下文约 100K token 后响应变慢且不再连贯，两周内 3 次生成的补丁无法干净应用并重试得越来越糟，许多配置项只在 GitHub issue 里有说明，跑 TypeScript LSP 时内存占用约 1.2GB（Claude Code 约 400MB）。作者还提到该客户端-服务端架构曾带来 CVSS 约 10 的未认证 RCE（issue #6355），据称已修复。

**保留理由**：给出两周实测过程与具体故障次数、内存占用的评测，并把 LSP 自纠错、按命令权限、模型自由度与 Claude Code、Aider 逐项对比，还记录了当时 Zen 起价 20 美元、余额低于 5 美元自动充值等价格细节。

---
