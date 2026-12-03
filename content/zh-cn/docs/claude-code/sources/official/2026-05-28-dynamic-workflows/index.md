---
title: "Claude Code 中的动态工作流介绍"
linkTitle: "动态工作流"
date: 2026-05-28
originalTitle: "Introducing dynamic workflows in Claude Code"
sourceUrl: "https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [多智能体, 功能更新, Agent 循环, 开放与价格]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。待翻译。

**内容摘要**：动态工作流让 Claude 动态编写编排脚本，在单个会话中运行数十到数百个并行 subagent，并在结果交给用户前先检查。工作流启动时 Claude 根据提示词拆分子任务并分发给并行 subagent，不同 agent 从独立角度求解，另有 agent 尝试反驳，反复迭代直到答案收敛；进度持续保存，中断后可从断点继续，协调发生在对话之外。文中示例：Jarred Sumner 用它把 Bun 从 Zig 移植到 Rust，99.8% 的现有测试通过，约 75 万行 Rust，从首次提交到合并 11 天。可用 ultracode 设置（把 effort 设为 xhigh）或直接要求创建 workflow 来启动；比普通会话消耗显著更多用量，首次触发时需确认，管理员可通过托管设置禁用。现已正式可用，Max、Ultra、Team、Enterprise 默认开启，Pro 在 /config 中启用。

**保留理由**：说明大规模并行 subagent 编排的机制（动态规划、独立求解、对抗验证、进度持久化）与用量、权限控制，并有 Bun 重写这一规模化案例。
