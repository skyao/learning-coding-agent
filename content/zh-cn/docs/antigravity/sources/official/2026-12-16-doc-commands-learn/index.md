---
title: "/learn 命令"
linkTitle: "/learn 命令"
date: 2026-12-16
originalTitle: "Learn command (/learn)"
sourceUrl: "https://antigravity.google/docs/commands/learn/"
altUrls: ["https://antigravity.google/docs/commands/learn.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：/learn 命令在 App、CLI、VS Code、Visual Studio、Eclipse 的 IDE 扩展和 Antigravity IDE 中可用，用于把本次会话中的纠正、约束或多步操作总结为 rule 或 skill 并持久化。执行时 agent 会从近期消息中识别教训、判断属于 rule 还是 skill、优先更新已有文件而非新建，并先生成 learning_proposal.md 提案 artifact 供审查，只有明确批准后才写入。不带参数时反思最近会话，附带指令时直接捕获指定内容；若没有可复用内容则不提出改动。页面给出工作区与全局作用域下 rule 和 skill 的保存路径表，并提醒 rules/ 目录内的文件需要带有效 trigger 的 YAML frontmatter。

**保留理由**：说明 /learn 的提案审批流程、分类准则以及规则和技能在工作区与全局的具体保存路径和 frontmatter 要求。
