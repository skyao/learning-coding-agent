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
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 通过护栏限制智能体行为，默认情况下敏感操作需要手动批准。读取文件和搜索代码无需批准，可用 `.cursorignore` 阻止智能体访问特定文件；修改工作区文件无需批准（配置文件除外），默认终端命令需要批准，可通过 Run Modes 配置从简单允许列表到 Auto-review 分类器，文档称这些是尽力而为的护栏而非硬安全边界。MCP 连接需要批准，之后每次工具调用仍需单独批准，可用 MCP allowlist 预先批准指定工具。默认设置下智能体只能向 GitHub、直接链接获取和网络搜索提供商发起网络请求；工作区信任（`security.workspace.trust.enabled`）默认禁用，启用后会对新工作区提示选择 normal 或 restricted 模式，组织可通过 MDM 强制执行。漏洞可发送邮件至 `security-reports@cursor.com`，Grok Build 会在 5 个工作日内确认。

**保留理由**：记录了文件读写、终端命令、MCP 与网络请求的默认审批边界，以及工作区信任开关和漏洞披露流程。

---

智能体安全

AI 可能因提示词注入（prompt injection）、幻觉和其他问题而出现意外行为。Grok Build 通过限制智能体行为的护栏（guardrails）保护用户。默认情况下，敏感操作需要你手动批准。

这些控制和行为是 Grok Build 的默认设置，它建议保持启用。

## 第一方工具调用

Grok Build 包含帮助智能体编写代码的工具：读取文件、编辑文件、运行终端命令、搜索网络等。

读取文件和搜索代码不需要批准。使用 [.cursorignore](https://docs.grok.com/build/agents-window/reference/ignore-file) 阻止智能体访问特定文件。可能暴露敏感数据的操作需要你显式批准。

智能体可以未经批准修改工作区文件，配置文件除外。更改会立即保存到磁盘。始终使用版本控制，以便你可以还原更改。配置文件（如工作区设置）需要先获得你的批准。

**警告：** 如果你启用了自动重新加载，智能体的更改可能会在你审查之前执行。

默认情况下，终端命令需要你批准。要让受信任的调用无需提示即可运行，请配置[运行模式（Run Modes）](https://docs.grok.com/build/agents-window/agent/security/run-modes)。它们从简单的允许列表到 **Auto-review** 分类器不等，并且是尽力而为的护栏，而非硬性安全边界。

## 第三方工具调用

你可以使用 [MCP](https://docs.grok.com/build/agents-window/mcp) 连接外部工具。所有 MCP 连接都需要你的批准。在你批准 MCP 连接后，每次工具调用在运行前仍需单独批准。你可以使用 [MCP 允许列表](https://docs.grok.com/build/agents-window/reference/permissions#mcp-allowlist-format)预先批准特定工具。

## 网络请求

攻击者可能利用网络请求窃取数据。Grok Build 的工具只向以下对象发起网络请求：

* GitHub
* 直接链接获取
* 网络搜索提供商

在默认设置下，智能体无法发起任意网络请求。

## 工作区信任

Grok Build 支持[工作区信任](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust)，但默认禁用。启用后，它会提示你为新工作区选择普通模式或受限模式。受限模式会破坏 AI 功能。对于不受信任的仓库，请改用基本文本编辑器。

要启用工作区信任：

1. 打开你的用户 settings.json 文件
2. 添加以下配置：

   ```json
   "security.workspace.trust.enabled": true
   ```

组织可以通过 MDM 解决方案强制执行此设置。

## 负责任披露

发现漏洞？发送邮件至 security-reports@cursor.com，附上详细信息和复现步骤。

Grok Build 会在 5 个工作日内确认漏洞报告。对于严重事件，它会通过电子邮件通知所有用户。
