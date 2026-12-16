---
title: "Origin Grants API"
linkTitle: "Origin 授权 API"
date: 2026-12-16
originalTitle: "Origin Grants API"
sourceUrl: "https://docs.grok.com/build/agents-window/api/origin/grants-api"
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

**内容摘要**：Origin Grants API 有六个端点，用于列出资源上直接持有的授权、upsert 主体持有的授权和删除授权，写入复用 Codebase permissions UI 的访问检查并记录相同的 `repository.access_changed` 与 `namespace.access_changed` 审计事件。每个授权把一个主体绑定到一个仓库或命名空间及一个权限：主体可为 `user`（`user_…` id）、`group`（`grp_…` publicId，注意不是 `g_…` id）或 `teamGroup`（内置 `members` 或 `admins`）；团队组授权是相应内置组每个成员在该资源上的下限，在仓库上删除后会回到命名空间下限。仓库权限用 `read`、`write`、`admin`，命名空间权限用 `PERMISSION_READ`、`PERMISSION_CONTRIBUTOR`、`PERMISSION_WRITE`、`PERMISSION_ADMIN`，自定义策略对应的 `custom` 或 `PERMISSION_CUSTOM` 会被 upsert 以 `InvalidArgument`（HTTP 400）拒绝。API 使用四个 scope：`repository:settings:read`、`repository:settings:write`、`namespace:settings:read`、`namespace:settings:write`，请求 `:write` 同时获得对应的 `:read`；列表消耗 1 point、写入消耗 5，且命名空间始终至少保留一名管理员，否则返回 `FailedPrecondition`（HTTP 400）。

**保留理由**：记录 Grants API 的六个端点、主体类型、两套权限阶梯、scope 与速率成本，以及自定义策略和保留管理员的限制。
