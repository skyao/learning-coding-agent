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
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 有 Agents Window（桌面 app、cloud agents 和 Grok Dashboard）与 Grok Build TUI（`grok`）两个产品形态，各自有独立的登录、策略文件和网络主机。表格对照列出两者的登录方式、用户开通、团队锁定登录、托管策略、数据保证、沙箱与审批、审计与遥测以及网络主机配置位置。例如 Agents Window 使用 SSO（SAML 或 OIDC）、SCIM、MDM `AllowedTeamId` 策略、`permissions.json` 和 Privacy Mode，而 TUI 使用 `grok login`、`requirements.toml`、`/etc/grok/requirements.toml` 和 Zero Data Retention。

**保留理由**：用一张对照表厘清两个产品形态各自的控制项落点和对应的配置机制。
