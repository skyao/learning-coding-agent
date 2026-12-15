---
title: "安全评审（Security Review）"
linkTitle: "安全评审"
date: 2026-12-15
originalTitle: "Security review"
sourceUrl: "https://docs.grok.com/build/agents-window/security-review"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Security Review 在 PR 合并前检查安全 bug、风险模式和漏洞；Security Reviewer agents 运行在 Automations 上，`/review-security` 或 `/review` skill 可在本地推送前从自己的 agent 运行同样评审（可用范围包括 Grok Build 3.7+、web app 和 legacy CLI `cursor-agent`）。支持 Origin、GitHub、GitLab、Bitbucket Cloud，不支持 Bitbucket Data Center 和 Azure DevOps Services；支持 Git 触发器和可单独开关的内置安全检查，并可写自定义威胁模型。威胁模型文件放在 `.grok/SECURITY_REVIEW.md` 或 `.grok/security_review/` 下的 Markdown（无对应文件时仍读取旧 `.grok_build/`），始终从 PR 目标分支尖端读取而非 PR 本身，单次评审所有文件合计最多 100,000 字符。保存 agent 前至少需启用一个工具或 MCP；计费走团队 usage pool 和共享团队 service account，指标为 Vulnerabilities found、Issues fixed 和 Resolution rate，是否修复由 LLM 审阅增量 diff 判断。

**保留理由**：记录 `/review-security` 与 `/review` 的版本门槛、威胁模型文件与 100,000 字符上限、源控制平台支持矩阵及团队计费和指标定义。

---
