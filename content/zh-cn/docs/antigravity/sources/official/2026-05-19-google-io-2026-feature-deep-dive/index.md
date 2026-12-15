---
title: "子智能体、hooks、定时任务、agent 管理与语音等功能详解"
linkTitle: "I/O 2026 功能详解"
date: 2026-05-19
originalTitle: "Subagents, hooks, scheduled tasks, agent management, voice, and much more"
sourceUrl: "https://antigravity.google/blog/google-io-2026-feature-deep-dive/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [功能更新, 多智能体, 扩展机制]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：详解 Antigravity 2.0 与 CLI 的新能力：subagent 现可模块化、专用或为空白状态，支持并行与工作区隔离，并继承主 agent 的工具配置与安全权限；异步任务管理把长任务放到后台，子智能体也可作为异步后台任务运行。Hooks 可在工具执行前后、模型调用前后及 agent 循环停止条件执行本地 shell 脚本，分全局与工作区级（工作区优先），以 JSON 文件存储。project 作为管理单位控制设置、可用资源与权限，另有 standalone agent 与原生 Git worktree（主 agent 可为隔离子智能体自动创建并清理 worktree）。定时任务按 cron 触发，当前固定使用 Gemini 3.5 Flash；语音输入用 Gemini Audio 模型实时转写。

**保留理由**：提供 subagent 继承权限、后台任务轮询机制、hooks 触发点、project 权限层级与 worktree 自动清理等具体机制。

---
