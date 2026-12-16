---
title: "按产品形态划分的控制项"
linkTitle: "按形态划分的控制项"
date: 2026-12-16
originalTitle: "Controls by surface"
sourceUrl: "https://docs.grok.com/build/agents-window/enterprise/controls-by-surface"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 有 Agents Window（桌面 app、cloud agents 和 Grok Dashboard）与 Grok Build TUI（`grok`）两个产品形态，各自有独立的登录、策略文件和网络主机。表格对照列出两者的登录方式、用户开通、团队锁定登录、托管策略、数据保证、沙箱与审批、审计与遥测以及网络主机配置位置。例如 Agents Window 使用 SSO（SAML 或 OIDC）、SCIM、MDM `AllowedTeamId` 策略、`permissions.json` 和 Privacy Mode，而 TUI 使用 `grok login`、`requirements.toml`、`/etc/grok/requirements.toml` 和 Zero Data Retention。

**保留理由**：用一张对照表厘清两个产品形态各自的控制项落点和对应的配置机制。

---

按产品形态划分的控制项

Grok Build 有两个产品形态（surface）：Agents Window（桌面应用、云智能体和 Grok Dashboard）与 Grok Build TUI（`grok`）。它们各自有独立的登录、策略文件和网络主机。下表列出每个控制项在每个产品形态中的位置。要部署 Grok Build TUI，见[企业部署（Enterprise Deployments）](https://docs.grok.com/build/enterprise)。

| 控制项 | Agents Window | Grok Build TUI |
| --- | --- | --- |
| 登录 | Grok Build 账号，支持 [SSO（SAML 或 OIDC）](https://docs.grok.com/build/agents-window/account/teams/sso) | [`grok login`](https://docs.grok.com/build/enterprise#authentication)：浏览器 OIDC、设备码、企业 OIDC、外部认证提供商或 API 密钥 |
| 用户开通 | [SCIM](https://docs.grok.com/build/agents-window/account/teams/scim) 和[组织组](https://docs.grok.com/build/agents-window/enterprise/organization-groups) | 通过你的身份提供商 |
| 将登录限制在你的团队 | MDM `AllowedTeamId` 策略（[身份与访问](https://docs.grok.com/build/agents-window/enterprise/identity-and-access-management#mdm-policies)） | `requirements.toml` 中的 [`force_login_team_uuid`](https://docs.grok.com/build/enterprise#restricting-login-methods) |
| 托管策略 | [MDM 策略和 `permissions.json`](https://docs.grok.com/build/agents-window/enterprise/deployment-patterns) | [`/etc/grok/requirements.toml`](https://docs.grok.com/build/enterprise#system-level-policy-for-mdm-and-managed-deployments) |
| 数据保证 | [Privacy Mode](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance#privacy-mode-enforcement) | [零数据保留（Zero Data Retention）](https://docs.grok.com/build/enterprise#zero-data-retention) |
| 沙箱与审批 | [运行模式和沙箱](https://docs.grok.com/build/agents-window/enterprise/llm-safety-and-controls)，从仪表盘强制执行 | [沙箱](https://docs.grok.com/build/features/sandbox)和[权限](https://docs.grok.com/build/features/permissions)，固定于 `requirements.toml` |
| 审计与遥测 | [审计日志](https://docs.grok.com/build/agents-window/enterprise/compliance-and-monitoring#audit-logs)和 [OpenTelemetry 导出](https://docs.grok.com/build/agents-window/enterprise/opentelemetry-export) | `~/.grok/` 中的本地会话历史 |
| 网络主机 | [合并的网络允许列表](https://docs.grok.com/build/agents-window/enterprise/network-configuration#combined-network-allowlist) | [网络要求](https://docs.grok.com/build/enterprise#network-requirements)，以及同一份合并允许列表 |
