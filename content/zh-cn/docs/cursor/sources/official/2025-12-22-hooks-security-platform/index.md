---
title: "面向安全和平台团队的 Hooks"
linkTitle: "Hooks 安全生态"
date: 2025-12-22
originalTitle: "Hooks for security and platform teams"
sourceUrl: "https://cursor.com/blog/hooks-partners"
author: "Michael Feldstein, Michael Scherr & Travis McPeak"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 介绍 hooks 能力及生态合作伙伴：hooks 可在 agent 循环的特定阶段前后运行自定义脚本，用于观察、阻止或修改行为。合作伙伴覆盖 MCP 治理、代码安全、依赖扫描、agent 安全与密钥管理，包括 MintMCP、Oasis Security、Runlayer、Corridor、Semgrep、Endor Labs、Snyk 和 1Password。文中逐家说明其接入方式，例如 MintMCP 使用 beforeMCPExecution 和 afterMCPExecution hooks、Endor Labs 拦截包安装、1Password 在执行 shell 命令前校验所需环境文件是否已挂载。文末提供企业部署联系入口和 hooks 集成提交表单。

**保留理由**：列出了 hooks 的合作伙伴名单、各自覆盖的安全场景和使用的 hook 方式。

---
