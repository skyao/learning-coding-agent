---
title: "OAuth 应用"
linkTitle: "OAuth 应用"
date: 2026-12-16
originalTitle: "OAuth applications"
sourceUrl: "https://docs.grok.com/build/agents-window/security/oauth-applications"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：OAuth 应用允许外部软件在用户于同意页批准一组 scopes 后代表用户调用 Grok Build，使用 OAuth 2.0 授权码流程加 PKCE；当前仅面向部分合作伙伴开放。团队管理员在 dashboard 的 OAuth Applications 页面注册应用，客户端 ID 以 `oauth_client_` 开头，每个应用最多 10 个重定向 URI，必须是绝对 HTTPS 地址，开发时 localhost 允许 HTTP。授权码 5 分钟内有效且只能使用一次，访问令牌有效 1 小时，刷新令牌在 90 天未成功刷新后失效且自同意起不超过 365 天，每次刷新都会签发新刷新令牌并使旧令牌作废。文档还列出授权、令牌刷新、内省和撤销端点及错误格式；禁用应用会撤销用户已授予的访问和已签发令牌，但 dashboard 的 Authorized apps 不列出 OAuth 应用，也没有按用户的控制。

**保留理由**：记录了 OAuth 应用的注册限制、scope 分组、令牌生命周期、端点与管理员管理动作。
