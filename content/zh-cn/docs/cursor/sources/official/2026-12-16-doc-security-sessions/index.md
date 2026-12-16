---
title: "会话管理"
linkTitle: "会话管理"
date: 2026-12-16
originalTitle: "Session management"
sourceUrl: "https://docs.grok.com/build/agents-window/security/sessions"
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

**内容摘要**：会话是用户在一个客户端（浏览器、桌面 app、TUI 或移动 app）上的一次登录，用户可在 dashboard 的 Active Sessions 或 Sessions 查看并撤销自己的会话，撤销只让该客户端退出而不影响其他会话。Sign out everywhere 可一次结束账户上的所有会话，并提供 Keep this browser signed in 和 Also revoke my personal API keys 两个选项，但不影响授权应用、服务账号持有的密钥和可信身份。团队和组织管理员可在 Security 页面的 Member sessions 查看和撤销成员会话；撤销某个会话不会移除成员或改变角色，也不会阻止再次登录，移除团队成员才会结束其账户上的所有会话（除非仍属于同一组织下的其他团队），并记入 `credentials_revoked` 审计事件。自动化可使用团队或组织 API key 的 View member sign-ins 和 Sign members out 权限。

**保留理由**：记录了会话查看与撤销的作用范围，以及成员会话管理、批量登出和撤销操作不覆盖的内容。
