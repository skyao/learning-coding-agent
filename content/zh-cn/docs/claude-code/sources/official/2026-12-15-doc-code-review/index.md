---
title: "文档：Claude Code 代码评审（Code Review）"
linkTitle: "Code Review 代码评审"
date: 2026-12-15
originalTitle: "Code Review"
sourceUrl: "https://code.claude.com/docs/en/code-review"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Code Review 使用多个 agent 在 Anthropic 基础设施上并行阅读 GitHub pull request 的变更及周边代码，查找逻辑错误、安全漏洞或失效边界等问题，并通过验证步骤在报告前对照代码过滤误报，结果按严重程度作为行内评论发布，附摘要和名为 Claude Code Review 的 check run。评审本身不批准也不阻止 pull request，只有仓库的 Claude Approvals 策略文件使用它时才计入审批。它面向 Team 和 Enterprise 计划，支持 GitHub、GitHub Enterprise Server 和带数据驻留的 GitHub Enterprise Cloud，但不适用于启用 Zero Data Retention 或 HIPAA 配置的组织，也不支持客户管理加密密钥（CMEK），且不覆盖 BAA。评审在 Anthropic 托管基础设施上分 Find、Verify、Rank、Post 四个阶段进行，默认关注正确性，提供 Quick、Standard（默认）、Deep 三档评审级别；评审期间对仓库只读、不推送提交，也不构建或运行代码。

**保留理由**：提供 Code Review 的定位、适用计划与限制、四阶段工作方式、三档评审级别、读写权限及与其他评审方式的对比表。
