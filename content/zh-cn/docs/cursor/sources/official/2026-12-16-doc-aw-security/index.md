---
title: "Agent 安全与默认护栏"
linkTitle: "Agent 安全护栏"
date: 2026-12-16
originalTitle: "Agent security"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/security"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 通过护栏限制智能体行为，默认情况下敏感操作需要手动批准。读取文件和搜索代码无需批准，可用 `.cursorignore` 阻止智能体访问特定文件；修改工作区文件无需批准（配置文件除外），默认终端命令需要批准，可通过 Run Modes 配置从简单允许列表到 Auto-review 分类器，文档称这些是尽力而为的护栏而非硬安全边界。MCP 连接需要批准，之后每次工具调用仍需单独批准，可用 MCP allowlist 预先批准指定工具。默认设置下智能体只能向 GitHub、直接链接获取和网络搜索提供商发起网络请求；工作区信任（`security.workspace.trust.enabled`）默认禁用，启用后会对新工作区提示选择 normal 或 restricted 模式，组织可通过 MDM 强制执行。漏洞可发送邮件至 `security-reports@cursor.com`，Grok Build 会在 5 个工作日内确认。

**保留理由**：记录了文件读写、终端命令、MCP 与网络请求的默认审批边界，以及工作区信任开关和漏洞披露流程。
