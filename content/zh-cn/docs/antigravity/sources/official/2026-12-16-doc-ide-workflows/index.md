---
title: "工作流（Workflows）"
linkTitle: "工作流"
date: 2026-12-16
originalTitle: "Workflows"
sourceUrl: "https://antigravity.google/docs/ide/workflows/"
altUrls: ["https://antigravity.google/docs/ide/workflows.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity IDE 的工作流（Workflows）：将一系列步骤保存为 Markdown 文件，通过 /workflow-name 斜杠命令调用，引导 agent 完成部署服务、响应 PR 评论等重复任务；规则在提示层提供持久上下文，工作流则在轨迹层提供结构化步骤序列。在编辑器 Agent 面板的 … 菜单打开 Customizations 面板，进入 Workflows 后可创建全局（+ Global）或当前工作区（+ Workspace）工作流，工作流可互相调用，每个文件包含标题、描述和步骤，长度上限为 12,000 字符。页面顶部提示工作流已弃用、新工作流系统正在推出，现有工作流暂时可用，迁移到 Agent skills 需手动操作，自动化迁移命令 /migrate-workflows 仅在 Antigravity App 2.12.0 及以上可用。还提到可以让 agent 根据对话历史自动生成工作流。

**保留理由**：记录了工作流的定义方式、12,000 字符上限、全局与工作区作用域，以及工作流已弃用并迁移到 Agent skills 的现状和 /migrate-workflows 的版本限制。
