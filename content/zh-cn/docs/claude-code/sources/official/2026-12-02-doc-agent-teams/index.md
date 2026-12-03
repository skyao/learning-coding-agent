---
title: "编排 Claude Code 会话团队（agent teams）"
linkTitle: "Agent teams"
date: 2026-12-02
originalTitle: "Orchestrate teams of Claude Code sessions"
sourceUrl: "https://code.claude.com/docs/en/agent-teams"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [多智能体, Agent 循环, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Agent teams 是实验功能，默认关闭，需设置 CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1。一个会话担任 team lead，负责派生 teammate、分配任务并汇总结果；每个 teammate 是独立的 Claude Code 实例，有自己的上下文窗口，可互相直接发消息。架构含 team lead、teammates、共享任务列表和 mailbox（每个 agent 一个 JSON 文件），任务依赖自动解锁。与 subagent 的区别是 teammate 之间可直接通信、自行协调，token 成本更高；文档建议多数流程从 3-5 个 teammate 起步，每人 5-6 个任务。teammate 可复用 subagent 定义，权限模式沿用 lead 的；已知限制包括 in-process teammate 无法随 /resume 恢复、每会话只能有一个团队、不支持嵌套团队、split pane 需要 tmux 或 iTerm2。

**保留理由**：描述了 Claude Code 多智能体团队的角色、mailbox 与任务列表机制、权限继承和与 subagent 的取舍，是多智能体实现的直接资料。
