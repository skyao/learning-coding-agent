---
title: "运行模式（Run modes）"
linkTitle: "运行模式"
date: 2026-12-13
originalTitle: "Run modes"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/security/run-modes"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Run Modes 决定 agent 执行工具调用时何时停下来请求批准：Auto-review 让允许清单内的调用直接运行、shell 命令尽量放进沙箱、其余交给跑在 Grok Build 后端的分类器（可在本机做只读的 ReadFile、Grep、Glob、ListDir），另有确定性的 Allowlist 与全部自动的 Run Everything。分类器用小模型（目前 Gemini 3.5 Flash Lite，回退 Haiku），可用 `permissions.json` 的 `autoRun.allow_instructions` 与 `block_instructions` 写自然语言规则，团队 dashboard 配置优先于本机文件。沙箱默认给 workspace 读写、保护 `.git/config`、默认阻断网络；macOS 用 Seatbelt，Linux 用 Landlock 加 seccomp。Cloud Agents 不使用 Run Modes。

**保留理由**：一页讲清审批策略、沙箱与分类器三层如何叠加，以及 Auto-review 的分类器实现与失效时的降级路径，是 harness 权限模型最集中的说明。
