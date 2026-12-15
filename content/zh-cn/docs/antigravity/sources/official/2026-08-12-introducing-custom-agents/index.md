---
title: "推出自定义 agent"
linkTitle: "自定义 agent"
date: 2026-08-12
originalTitle: "Introducing custom agents"
sourceUrl: "https://antigravity.google/blog/introducing-custom-agents/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 多智能体]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：推出 Custom Agents，在 Antigravity 2.0 与 Antigravity CLI 中提供一等支持，Antigravity IDE 随后跟进。自定义 agent 是带 YAML frontmatter 的 Markdown 文件，存放在工作区的 .agents/agents/ 或用户级的 ~/.gemini/config/agents/，Markdown 正文编译进系统提示词。通过 mainAgent: true 与 subagent: true 实现执行对称性，既可被直接选作主 agent，也可作为 subagent 被协调者调用。新增 commandExecutionPolicy，设为 auto 时标准测试与编译命令可自动在后台执行，高风险命令仍需人工批准，同时可限定 tools 与 skills 子集。

**保留理由**：提供自定义 agent 的文件位置、frontmatter 字段（mainAgent/subagent/commandExecutionPolicy/model/permissionMode）与主/子对称执行机制。

---
