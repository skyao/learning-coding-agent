---
title: "HTTP secrets"
linkTitle: "HTTP secrets"
date: 2026-12-16
originalTitle: "HTTP secrets"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/http-secrets"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：HTTP secret 将 API token 等 HTTP 凭据保存在 Cloud Agent VM 之外，VM 内环境变量只保存形如 `cursor-http-secret-<26 base32 characters>` 的占位符，egress proxy 在请求发往精确匹配的目标主机时将其替换为真实凭据。支持 Bearer、Basic 和 Custom header 三种方案，创建后 scheme 与 host 不可修改，当前仅向早期访问团队推出。egress proxy 只为配置了 HTTP secret 规则的主机终止 TLS，使用 VM 信任库中的托管 CA，证书固定（pin）的客户端会校验失败。它适用于所有网络访问模式，但在 allowlist 模式下不会扩大出站允许列表；仅支持托管 Linux Cloud Agent，Windows VM、环境构建和 Dockerfile 构建不接收规则，运行中的 agent 需重新启动才能获取变更。

**保留理由**：记录了 HTTP secret 的代理注入机制、认证方案与校验规则，以及网络模式、TLS 拦截和适用范围的限制。
