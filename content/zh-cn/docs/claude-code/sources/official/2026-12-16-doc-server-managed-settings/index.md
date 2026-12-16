---
title: "文档：配置服务器托管设置"
linkTitle: "服务器托管设置"
date: 2026-12-16
originalTitle: "Configure server-managed settings"
sourceUrl: "https://code.claude.com/docs/en/server-managed-settings"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 商业与规模]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Server-managed settings 让组织 Owner 在 claude.ai 控制台的 Organization settings > Claude Code > Managed settings 中集中配置 Claude Code，客户端在用户使用符合条件的凭据认证时自动获取。它适用于 Claude for Teams 和 Claude for Enterprise 客户，需要 Owner 或 Primary Owner 角色，并需要访问 `api.anthropic.com` 的网络。Claude Code 在启动时获取设置，并在活跃会话中每小时轮询更新；缓存设置在最后一次成功获取 24 小时后过期，部分键（如 `modelPricing`、`managedMcpServers` 及若干 `env` 变量）要等服务器确认为当前会话确认后才生效。Enterprise 计划可为同步自 SCIM 或自定义的群组分配各自配置，成员只收到其所在组中排名最高的一个配置且配置不合并；Team 计划统一应用于组织所有用户。当前限制包括不能通过它分发 `managed-mcp.json`，`policyHelper`、`wslInheritsWindowsSettings` 等 OS 级策略键不生效；文档强调这是客户端侧控制而非安全边界，未托管设备上的用户无需管理员权限即可绕过；可在托管设置中设 `forceRemoteSettingsRefresh: true`，让客户端在无法重新获取远程设置时启动即退出。

**保留理由**：说明服务器托管设置的适用计划与权限要求、控制台配置与群组下发流程、托管源之间的优先级和按键例外、获取缓存与安全审批对话框规则、失败关闭与平台可用性限制，以及作为客户端控制的安全边界分析。
