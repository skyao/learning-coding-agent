---
title: "Claude Code 最佳实践"
linkTitle: "最佳实践"
date: 2026-12-02
originalTitle: "Best practices for Claude Code"
sourceUrl: "https://code.claude.com/docs/en/best-practices"
altUrls: ["https://www.anthropic.com/engineering/claude-code-best-practices"]
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。工程博客旧文「Claude Code best practices」的地址现重定向到这一页，按同一篇处理。原文存为 original.md。待翻译。

**内容摘要**：页面围绕四类问题组织：补充 Claude 看不到的信息（保持 CLAUDE.md 简短、按目录划定规则、把团队流程放进 skills、接入工具）、给 Claude 一个可运行的通过/失败检查、对不能有例外的规则做强制、调整默认值。核心区分是非确定性指令（提示词、CLAUDE.md、skills）与确定性指令（hooks、deny 规则、managed settings、沙箱）；CLAUDE.md 反复强调仍被忽略的行应改为 hook。检查可通过提示、/goal、Stop hook（退出码 2 阻止结束，连续阻止八次后放行）或 /code-review 的全新 subagent 实现。文中说明 subagent 的收益与成本（主要是 token）、用 haiku 模型和只读工具降低成本，并给出无人值守运行的五个检查问题、claude -p 脚本化、/loop 与 /schedule、git worktree 并行及 /batch 拆成 5 到 30 个单元。

**保留理由**：从使用侧总结 harness 提供的确定性机制与模型自主决策的边界，并列出 subagent 成本、无人值守运行、并行 worktree 的具体做法。
