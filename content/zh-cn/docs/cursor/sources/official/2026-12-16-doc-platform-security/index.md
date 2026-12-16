---
title: "安全概览"
linkTitle: "安全概览"
date: 2026-12-16
originalTitle: "Security overview"
sourceUrl: "https://docs.grok.com/build/agents-window/security"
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

**内容摘要**：文档把 Grok Build 的访问控制按身份、凭据、会话、网络、OAuth 应用与可信签发者、工作负载、审计分层，回答“谁是谁、凭据能做什么、请求来自哪里、事后发生了什么”四个问题。大多数控制位于组织和团队 dashboard 的 Security 与 API Keys 页面，修改需要对应团队或组织的管理员角色。可信签发者由自己的身份提供商或后端签发短期 JWT，Grok Build 换取最长 1 小时有效的访问令牌，且仅在所属团队或组织内可用。审计日志记录支持的登录、凭据和安全设置事件，但可信身份的变更目前不会出现在审计日志中。

**保留理由**：汇总了各安全控制层的归属页面、管理员权限和审计覆盖边界。
