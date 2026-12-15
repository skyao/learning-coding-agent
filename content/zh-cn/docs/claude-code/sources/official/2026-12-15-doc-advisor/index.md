---
title: "文档：用 advisor 工具升级难题决策"
linkTitle: "Advisor 工具"
date: 2026-12-15
originalTitle: "Escalate hard decisions with the advisor tool"
sourceUrl: "https://code.claude.com/docs/en/advisor"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：advisor 工具让 Claude 在任务关键时点咨询第二个通常更强的模型，例如确定方案前、反复卡在同一错误或宣布任务完成前。advisor 在 Anthropic 服务器端作为 server tool 运行，接收包含每次工具调用和结果的完整对话并返回指导，用户选择哪个模型担任 advisor，由 Claude 决定何时调用。可通过 /advisor 命令、设置中的 advisorModel 或 --advisor 标志配置，且 advisor 的能力排名必须不低于主模型。该工具处于实验阶段，需要 Anthropic API、Claude Platform on AWS 或 Claude Models on Google Cloud (Anthropic managed)，不支持 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry，在 AWS 或 Google Cloud 受管服务上需 Claude Code v2.1.300 或更高版本。每次调用按 advisor 模型费率额外计费，订阅计划计入用量限额；会话中开关 /advisor 不使主模型的 prompt cache 失效，但 advisor 自身每次调用都重新处理完整对话且不缓存。

**保留理由**：说明 advisor 工具的启用方式、主模型与 advisor 的配对规则、会话中的显示、计费与 prompt caching 影响，以及与其他多模型方案的对比。
