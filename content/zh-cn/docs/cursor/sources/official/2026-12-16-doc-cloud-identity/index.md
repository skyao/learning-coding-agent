---
title: "OIDC 身份令牌"
linkTitle: "OIDC 令牌"
date: 2026-12-16
originalTitle: "OIDC tokens"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/identity"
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

**内容摘要**：云 agent 可从运行所在机器通过本地 Unix socket 铸造短期 OIDC JWT，用以来假定云角色或调用内部服务而无需存放长期凭证；socket 路径由 `CURSOR_AGENT_SOCKET` 给出，托管 VM 上恒为 `/run/cursor/api.sock`。请求为 `POST /v1/tokens/oidc`，必须带 `Content-Type: application/json`，请求体上限 4 KB；`aud` 必填且最长 512 字符，`nonce` 与 `sub_claim` 可选，`sub_claim` 目前支持 `team_id`、`organization_id`、`environment_id`，不支持的名称被拒绝，某项 claim 对该 agent 无值时铸造会失败。令牌有效期为 5 分钟且无刷新端点，签名算法为 RS256；验证方应使用 issuer `https://api.cursor.com` 和 JWKS `https://api.cursor.com/keys`，检查 `iss`、`aud`、`nbf`（`iat - 5`）、`exp`（`iat + 300`）等字段。自托管 worker 需在命令中加 `--identity-socket`（默认关闭）才提供同一 API，令牌带 `agent_runtime: self_hosted`，托管 VM 令牌带 `agent_runtime: managed`。池控制器可在 claim 响应中获得 claim token，同样有效 5 分钟，使用独立 issuer `https://api.cursor.com/self-hosted/claims`；每个被 claim 的 agent 每分钟最多铸造 30 个令牌，突发上限为托管 VM 5 个、自托管 worker 10 个，socket 最多同时接受 8 个连接。

**保留理由**：记录 OIDC 令牌铸造的本地接口、请求与 claim 约束、有效期与验证端点、自托管交换机、claim token 差异及速率限制。
