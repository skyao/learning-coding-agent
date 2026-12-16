---
title: "代表用户操作（Origin 应用用户令牌）"
linkTitle: "代表用户操作"
date: 2026-12-16
originalTitle: "Acting on behalf of users"
sourceUrl: "https://docs.grok.com/build/agents-window/api/origin/acting-as-users"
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

**内容摘要**：Origin Apps 使用 installation user token 代表安装所在命名空间的成员执行操作，每个请求受安装和用户共同持有的权限限制。使用前需工作区管理员批准 `namespace:user_tokens:write` scope，可选地让用户通过确认链接验证 Grok Build 身份并获得 EdDSA 签名、5 分钟后过期的 confirmation receipt，然后用 app JWT 调用 `POST /v1/origin/app/installations/{installationId}/user_access_tokens`，在 `userId` 与 `userEmail` 中二选一铸造令牌。令牌的 `expiresAt` 最长在铸造后 15 分钟且不晚于 app JWT 的 `exp`，没有 refresh token，每次铸造消耗 app JWT 速率限制中的 1 point。令牌可作为 Bearer 凭据调用 REST API，或作为 Git over HTTPS 密码（用户名 `x-access-token`）；单个令牌无法吊销，卸载或删除应用、关闭用户账户会使其在到期前失效（返回 401），移除 scope 或暂停安装会停止新铸造但已发令牌到 `expiresAt` 过期。

**保留理由**：记录应用代表用户访问 Origin 的授权 scope、身份确认回执、令牌铸造与有效期、速率成本及吊销边界。
