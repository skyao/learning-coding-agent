---
title: "用自主 Agent 守护代码库安全"
linkTitle: "自主安全 Agent"
date: 2026-03-16
originalTitle: "Securing our codebase with autonomous agents"
sourceUrl: "https://cursor.com/blog/security-agents"
author: "Travis McPeak"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 协作流程, 扩展机制]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头链接到 MP4 的动图/海报改写为视频占位行。

**内容摘要**：Cursor 过去九个月 PR 速度提升 5x，用 Cursor Automations 构建持续发现并修复漏洞的安全 agent 群。发布四类安全自动化模板：Agentic Security Review 在新 PR 上做安全审查并可阻断 CI；Vuln Hunter 把代码分段扫描存量漏洞；Anybump 通过可达性分析、运行测试并在通过后开 PR 修复依赖漏洞；Invariant Sentinel 每日用子 agent 验证安全与合规不变量并结合 memory 对比漂移。配套的安全 MCP 以 serverless Lambda 按需运行，负责持久化数据、用 Gemini Flash 2.5 分类器对语义相同发现去重、统一输出 Slack 消息；安全 agent 每周评审 3,000+ 内部 PR，发现 200+ 漏洞。所有安全工具变更通过 Terraform 走标准评审与部署。

**保留理由**：提供 Cursor 内部安全 agent 群的具体架构、四个模板的工作流，以及安全 MCP 的去重与统一输出机制。

---
