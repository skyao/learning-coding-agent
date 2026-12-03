---
title: "选择权限模式"
linkTitle: "权限模式"
date: 2026-12-02
originalTitle: "Choose a permission mode"
sourceUrl: "https://code.claude.com/docs/en/permission-modes"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [安全, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：权限模式决定 Claude 在会话中无需询问即可执行哪些操作，共六种：default（Manual）、acceptEdits、plan、auto、dontAsk 和 bypassPermissions。自 Claude Code v2.1.283 起，auto 是交互式终端和 VS Code 会话的内置起始模式；auto 模式由独立的分类器模型在动作执行前审查，默认分类器请求发往 Claude Sonnet 5，在支持的场景下也可由服务端代为审查。分类器连续拦截 3 次或累计拦截 20 次时，auto 模式暂停并恢复提示，这两个阈值不可配置。显式 ask 规则、`AskUserQuestion`、关键路径的 `rm` 删除等动作在任何模式（包括 bypassPermissions）下都不会被自动批准，各模式对 `.git`、`.claude` 等受保护路径的写入各有规则。

**保留理由**：完整列出各权限模式的批准范围、auto 模式分类器的决策顺序、回退阈值和受保护路径规则，是研究权限与审批机制的主要资料。
