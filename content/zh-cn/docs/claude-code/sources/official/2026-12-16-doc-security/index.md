---
title: "文档：Claude Code 安全机制与最佳实践"
linkTitle: "安全机制与最佳实践"
date: 2026-12-16
originalTitle: "Security"
sourceUrl: "https://code.claude.com/docs/en/security"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 的权限架构由会话的权限模式决定：交互式终端和 VS Code 会话默认从 auto mode 启动，由单独的 classifier 模型审查并拦截其判定不安全的操作；Manual mode 从只读权限开始，编辑文件、运行测试或执行命令前会先询问用户。内置防护包括用 /sandbox 配置的文件系统与网络隔离的沙箱 Bash 工具、Manual 模式下的工作目录边界、allowlist 与 Accept Edits mode；针对提示注入还提供权限系统、网络命令批准、WebFetch 页面摘要模型、信任验证、fail-closed 匹配，以及 macOS Keychain、Linux 0600 文件和 Windows 用户目录继承权限等凭据存储方式。文档还说明 MCP 安全、Anthropic 托管 VM 中云会话的网络访问控制、GitHub 凭据代理与推送限制、审计日志，以及 Remote Control 在本地执行并通过 TLS 连接 Anthropic API 的方式，并提醒 Windows 上的 WebDAV 风险。文末列出处理敏感代码和团队安全的实践，以及通过 HackerOne 报告漏洞的流程。

**保留理由**：集中说明 Claude Code 的权限模式、内置防护、提示注入与数据隐私、云会话和 Remote Control 的安全边界，是理解其安全模型与责任划分的官方入口。
