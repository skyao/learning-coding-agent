---
title: "自定义角色"
linkTitle: "自定义角色"
date: 2026-12-16
originalTitle: "Custom roles"
sourceUrl: "https://docs.grok.com/build/agents-window/enterprise/custom-roles"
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

**内容摘要**：组织可在内置角色之外定义自定义角色，角色有名称、级别（团队级或组织级）和一组 scopes；内置角色包括 Organization admin、Organization member、Team admin 和 Team member，不能编辑或删除，只能通过复制内置角色来创建自定义角色。只有组织管理员能创建、编辑、复制和删除角色，一个组织最多可有 500 个自定义角色；团队级角色可由团队管理员和组织管理员分配，组织级角色只能由组织管理员分配，单次最多更改 50 名成员。团队级角色支持 Manage cloud environments、Manage team secrets、Manage agent deployments、Manage apps、View Grok Bots、View member usage、View analytics 等 scopes，组织级角色支持 View groups、Manage groups、View usage、View audit logs 等 scopes。删除自定义角色会让持有该角色的成员变为 Member 且不可撤销，角色级别创建后不能更改；成员每团队只能持有一个角色，最后一名管理员不能被授予自定义角色，由分组到团队映射设置角色时团队角色不能在 dashboard 修改。

**保留理由**：记录了自定义角色的两级模型、内置角色边界、scope 列表、分配上限与最后管理员限制。
