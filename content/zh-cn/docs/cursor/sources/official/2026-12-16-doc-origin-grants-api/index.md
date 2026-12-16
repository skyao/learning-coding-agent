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
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Origin Grants API 有六个端点，用于列出资源上直接持有的授权、upsert 主体持有的授权和删除授权，写入复用 Codebase permissions UI 的访问检查并记录相同的 `repository.access_changed` 与 `namespace.access_changed` 审计事件。每个授权把一个主体绑定到一个仓库或命名空间及一个权限：主体可为 `user`（`user_…` id）、`group`（`grp_…` publicId，注意不是 `g_…` id）或 `teamGroup`（内置 `members` 或 `admins`）；团队组授权是相应内置组每个成员在该资源上的下限，在仓库上删除后会回到命名空间下限。仓库权限用 `read`、`write`、`admin`，命名空间权限用 `PERMISSION_READ`、`PERMISSION_CONTRIBUTOR`、`PERMISSION_WRITE`、`PERMISSION_ADMIN`，自定义策略对应的 `custom` 或 `PERMISSION_CUSTOM` 会被 upsert 以 `InvalidArgument`（HTTP 400）拒绝。API 使用四个 scope：`repository:settings:read`、`repository:settings:write`、`namespace:settings:read`、`namespace:settings:write`，请求 `:write` 同时获得对应的 `:read`；列表消耗 1 point、写入消耗 5，且命名空间始终至少保留一名管理员，否则返回 `FailedPrecondition`（HTTP 400）。

**保留理由**：记录 Grants API 的六个端点、主体类型、两套权限阶梯、scope 与速率成本，以及自定义策略和保留管理员的限制。

---

Origin Grants API

> [!WARNING]
>
> Origin 处于 Early Beta（早期测试）阶段，可能会有变化。

一个授权（grant）把一个主体（principal）以一个权限绑定到一个仓库或命名空间。Grants API 可以列出资源上直接持有的授权、upsert（插入或更新）主体持有的授权并删除它，因此访问变更可以脚本化并作为代码审查。写入会复用 Codebase 权限界面背后的访问检查，并记录相同的 `repository.access_changed` 和 `namespace.access_changed` 审计事件。

六个端点位于 Origin API 参考的 [Grants](https://docs.grok.com/build/agents-window/api/origin#grants) 分组中：[列出仓库授权（List Repository Grants）](https://docs.grok.com/build/agents-window/api/origin#list-repository-grants)、[Upsert 仓库授权（Upsert Repository Grant）](https://docs.grok.com/build/agents-window/api/origin#upsert-repository-grant)、[删除仓库授权（Delete Repository Grant）](https://docs.grok.com/build/agents-window/api/origin#delete-repository-grant)、[列出命名空间授权（List Namespace Grants）](https://docs.grok.com/build/agents-window/api/origin#list-namespace-grants)、[Upsert 命名空间授权（Upsert Namespace Grant）](https://docs.grok.com/build/agents-window/api/origin#upsert-namespace-grant)和[删除命名空间授权（Delete Namespace Grant）](https://docs.grok.com/build/agents-window/api/origin#delete-namespace-grant)。它们共用 [Origin API](https://docs.grok.com/build/agents-window/api/origin) 基础 URL、[认证](https://docs.grok.com/build/agents-window/api/origin#authentication)、[分页](https://docs.grok.com/build/agents-window/api/origin#pagination)和[错误模型](https://docs.grok.com/build/agents-window/api/origin#errors)。本页介绍它们背后的概念。

## 主体

每个授权只指定一个主体。

| 主体 | 字段 | 标识对象 |
| --- | --- | --- |
| `user` | `user.id` | 一个 Grok Build 用户，由组织 API 使用的编码后 `user_…` id 标识。 |
| `group` | `group.id` | 一个 Grok Build 组，由其公开的 `grp_…` id 标识：可以是所有者团队拥有的组，也可以是该团队所在组织中的组，由 [Organization API](https://docs.grok.com/build/agents-window/account/organizations/organization-admin-api#organization-groups)的组路由以 `publicId` 返回。这些路由接受的 `g_…` `id` 是另一个标识符。 |
| `teamGroup` | `teamGroup.kind` | 所有者团队的内置组之一：`members`（所有团队成员）或 `admins`（团队管理员）。 |

团队组授权是该内置组每个成员在该资源上持有的下限。在命名空间上，它是该团队的命名空间下限。在仓库上，它是该团队的按仓库覆盖，删除后会使该仓库回到命名空间下限。

用户必须是所有者团队的活跃成员，或该团队所在组织的活跃成员。组必须是所有者团队拥有的组，或该团队所在组织中的活跃组；即使团队未关联到组织，团队自己的组也可以授予。写入端点对不存在的用户或组的应答，与对组织外部的用户或组的应答完全相同，因此响应绝不会确认某个主体是否存在。列表响应会省略那些不再解析到活跃用户、组或所有者团队的主体。

## 权限

仓库授权和命名空间授权使用不同的权限阶梯。两者都映射到 Codebase 权限界面提供的预设。

| 资源 | `permission` 取值 |
| --- | --- |
| 仓库 | `read`、`write`、`admin` |
| 命名空间 | `PERMISSION_READ`、`PERMISSION_CONTRIBUTOR`、`PERMISSION_WRITE`、`PERMISSION_ADMIN` |

`PERMISSION_READ`、`PERMISSION_CONTRIBUTOR` 和 `PERMISSION_WRITE` 授予命名空间内部仓库上的该级别权限。`PERMISSION_ADMIN` 管理命名空间本身。

对于持有自定义策略的授权，列表响应会报告 `custom`（仓库）或 `PERMISSION_CUSTOM`（命名空间）。upsert 端点会以 `InvalidArgument`（HTTP 400）拒绝这些值；自定义策略不在 grants API 范围内。

## Scope（权限范围）

四个 scope 覆盖 grants API，全部列在 [Scopes](https://docs.grok.com/build/agents-window/api/origin#scopes) 中：仓库授权使用 `repository:settings:read` 和 `repository:settings:write`，命名空间授权使用 `namespace:settings:read` 和 `namespace:settings:write`。

应用安装可以持有全部四个 scope，因此机器人可用安装访问令牌（installation access token）调用 grants API。Grok Build 用户凭据也可以使用。请求 `:write` scope 同时会授予匹配的 `:read` scope。列表端点消耗 1 point，写入消耗 5，记在[速率限制](https://docs.grok.com/build/agents-window/api/origin#rate-limits)的预算中。

## Upsert 与删除

Upsert 是一个 `POST`，用于创建或替换主体在该资源上持有的授权。每个主体在每个资源上持有一个授权，因此重复请求会保持同一个授权不变，而不同的 `permission` 会替换先前的授权。Delete 在请求体中指明主体并返回 `204 No Content`。

命名空间始终至少保留一名管理员。会使所有者失去最后一名管理员的 upsert 或 delete 会返回 `FailedPrecondition`（HTTP 400）。
