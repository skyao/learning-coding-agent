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
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：组织可在内置角色之外定义自定义角色，角色有名称、级别（团队级或组织级）和一组 scopes；内置角色包括 Organization admin、Organization member、Team admin 和 Team member，不能编辑或删除，只能通过复制内置角色来创建自定义角色。只有组织管理员能创建、编辑、复制和删除角色，一个组织最多可有 500 个自定义角色；团队级角色可由团队管理员和组织管理员分配，组织级角色只能由组织管理员分配，单次最多更改 50 名成员。团队级角色支持 Manage cloud environments、Manage team secrets、Manage agent deployments、Manage apps、View Grok Bots、View member usage、View analytics 等 scopes，组织级角色支持 View groups、Manage groups、View usage、View audit logs 等 scopes。删除自定义角色会让持有该角色的成员变为 Member 且不可撤销，角色级别创建后不能更改；成员每团队只能持有一个角色，最后一名管理员不能被授予自定义角色，由分组到团队映射设置角色时团队角色不能在 dashboard 修改。

**保留理由**：记录了自定义角色的两级模型、内置角色边界、scope 列表、分配上限与最后管理员限制。

---

自定义角色（Custom roles）

自定义角色（custom roles）让[组织（Organization）](https://docs.grok.com/build/agents-window/enterprise/organizations)在内置角色之外定义自己的角色。自定义角色有名称、级别和一组 scope（作用域）：

* **团队级**角色在成员持有它的团队内生效。
* **组织级**角色作用于组织自身的页面。见[组织级角色](#organization-level-roles)。

当 **Team member**（团队成员）允许的权限太少而 **Team admin**（团队管理员）允许的权限太多时，使用自定义角色。例如，拥有 **View member usage**（查看成员用量）的角色可以让财务合作伙伴查看团队中每位成员的用量，而无需成为团队管理员。

## 谁管理自定义角色

| 任务 | 谁可以执行 | 位置 |
| --- | --- | --- |
| 创建、编辑、复制和删除角色 | 组织管理员 | 组织中的 **Members**（成员），然后 **Roles**（角色） |
| 给成员授予团队级角色 | 该团队的管理员和组织管理员 | 团队的 **Members** 页面 |
| 给成员授予组织级角色 | 组织管理员 | 组织的 **Members** 页面 |

角色属于组织。团队级角色在 **Roles** 列表中显示为 **Team · Every team**（团队 · 所有团队），组织中的每个团队都可以分配它。组织级角色显示为 **Organization**（组织）。

## 内置角色

**Roles** 列表以四个内置角色开头，每个都标记为 **Built-in**（内置）：

| 内置角色 | 作用 |
| --- | --- |
| Organization admin（组织管理员） | 配置组织及其中的每个团队。 |
| Organization member（组织成员） | 组织的普通成员。可在被加入的任何团队中工作。 |
| Team admin（团队管理员） | 配置团队：其成员、设置、用量和集成。 |
| Team member（团队成员） | 团队的普通成员。使用团队已设置的一切。 |

内置角色不能编辑或删除。要更改某个团队角色允许的权限，把 **Team member** 或 **Team admin** 复制为自定义角色，调整副本，再把副本分配给需要的人。

## 创建自定义角色

1. **打开 Roles**

   在 Grok Dashboard 中打开你的组织，选择 **Members**，然后选择 [**Roles**](https://grok.com/dashboard/organization/members/roles)。

2. **复制内置角色**

   在 **Team member** 或 **Team admin** 行上打开操作菜单，选择 **Duplicate**（复制）。**Create role**（创建角色）对话框会打开，名称已作为副本填好，**Level**（级别）设为 **Team**（团队），并已选中该内置角色的权限。

3. **命名角色**

   设置 **Name**（名称），需要的话再设置 **Description**（描述）。名称在组织内唯一。

4. **选择 scope**

   勾选该角色允许的 scope。见[支持的 scope](#supported-scopes)。

如果要从空角色开始，改为选择列表上方的 **Create role**。把 **Level** 设为 **Team**，然后使用 **Start from**（从以下开始）复制某个内置角色或另一个自定义角色的权限，或者跳过它自行勾选 scope。

* 内置角色的副本可能带有 scope 选择器中没有的权限。对话框会在 **Other permissions**（其他权限）下列出它们。它们会保留在角色上，但不会改变成员能做的事情。
* **Roles** 列表显示每个角色的级别、持有该角色的成员数量以及最后更新时间。打开角色可以查看每个 scope 是 **Allowed**（允许）还是 **Not allowed**（不允许）。
* 一个组织最多可以有 500 个自定义角色。

### 编辑或删除角色

在自定义角色行上打开操作菜单，选择 **Edit**（编辑）或 **Delete**（删除）。编辑会应用到所有持有该角色的人。

删除角色会让每个持有它的成员变为 Member（成员）。此操作无法撤销。

## 分配自定义角色

从团队的 [**Members**](https://grok.com/dashboard/members) 页面分配团队级角色。自定义角色会出现在每个角色菜单的 **Custom roles**（自定义角色）下，位于内置角色之后。

### 单名成员

在成员的 **Role**（角色）列中打开角色菜单，选择该自定义角色。

### 一次更改多名成员

1. **按角色筛选**

   打开 **Filter members**（筛选成员），在 **Role** 下勾选这些人当前持有的角色，例如 **Member**（成员）。列表会缩小到这些成员。自定义角色也在同一个筛选器中，因此你也可以列出所有持有某个自定义角色的人。

2. **选择成员**

   勾选每位成员旁边的复选框，或勾选表头中的复选框以选择本页所有人。当筛选匹配的成员多于本页显示的数量时，表头会提供选择全部成员的选项，例如 **Select all 32 members**（选择全部 32 名成员）。

3. **更改角色**

   选择 **Change role**（更改角色），在 **Custom roles** 下选择角色，然后选择 **Save**（保存）。

一次最多可以更改 50 名成员。如果某些成员无法更改，对话框会列出每个人及其原因，并更改其余成员。

> [!NOTE]
>
> 每名成员在每个团队中持有一个角色。给管理员授予自定义角色会替换其管理员角色，仪表盘会在你保存前给出警告。团队至少保留一名管理员，因此团队的最后一名管理员不能授予自定义角色。

当[分组到团队的映射（group-to-team mapping）](https://docs.grok.com/build/agents-window/enterprise/organization-groups#set-team-roles-from-mappings)为团队设置角色时，无法从仪表盘更改该团队的角色。

## 支持的 scope

这些 scope 用于团队级角色。组织级角色见[组织 scope](#organization-scopes)。

| Scope | 允许的操作 | 级别 |
| --- | --- | --- |
| Manage cloud environments（管理云环境） | 创建、编辑、重建和删除团队的云环境，包括其密钥。 | 团队 |
| Manage team secrets（管理团队密钥） | 创建、编辑和删除团队用于云智能体和应用的共享密钥。 | 团队 |
| Manage agent deployments（管理智能体部署） | 部署、停止、启动、更改和删除团队的托管智能体，包括其密钥和访问权限。 | 团队 |
| Manage apps（管理应用） | 在团队中发布、更改、共享和取消发布应用。 | 团队 |
| View Grok Bots（查看 Grok Bot） | 查看团队中的每个 Grok Bot、谁可以使用它以及它如何设置。 | 团队 |
| View member usage（查看成员用量） | 查看每位成员的用量和支出。 | 团队 |
| View analytics（查看分析） | 查看团队和每位成员的分析数据。 | 团队 |

拥有团队级角色的成员拥有团队成员（Member）的访问权限，并由该角色的 scope 改变：

* **View Grok Bots**、**View member usage** 和 **View analytics** 增加成员（Member）没有的访问权限。
* **Manage cloud environments**、**Manage team secrets**、**Manage agent deployments** 和 **Manage apps** 是成员（Member）默认拥有的访问权限。自定义角色只有包含某一项时才会保留它。内置的 **Team admin** 和 **Team member** 角色保留全部四项。

## 组织级角色

组织级角色让不是组织管理员的成员可以打开 Grok Dashboard 中的组织页面。它不改变该成员在团队中能做的事情，成员在团队中仍保留其团队角色。

### 组织 scope

| Scope | 允许的操作 | 级别 |
| --- | --- | --- |
| View groups（查看分组） | 打开 **Groups**（分组）并查看组织的分组及其成员。 | 组织 |
| Manage groups（管理分组） | 创建、编辑和删除分组及其成员。需与 **View groups** 搭配使用，后者用于打开 **Groups** 页面。 | 组织 |
| View usage（查看用量） | 打开 **Usage**（用量）并查看组织的用量和支出。 | 组织 |
| View audit logs（查看审计日志） | 打开 **Audit log**（审计日志）并阅读组织的审计日志。 | 组织 |

角色表单还提供少量其他组织 scope，例如 **Sync team memberships**（同步团队成员关系）和 **View model access**（查看模型访问权限）。[Organization API](https://docs.grok.com/build/agents-window/account/organizations/organization-admin-api) 密钥使用这些 scope。在角色上，它们不会为仪表盘增加任何内容。

### 创建并分配组织级角色

组织管理员在与团队级角色相同的 **Roles** 页面上创建组织级角色。选择 **Create role** 并将 **Level** 设为 **Organization**（组织），或者复制 **Organization member**。角色的级别在创建后不能更改。

要分配该角色，打开组织的 [**Members**](https://grok.com/dashboard/organization/members) 页面：

* 要更改一名成员，在 **Role** 列中选择该成员的角色，在 **Custom roles** 下选择角色，然后选择 **Save**。
* 要一次更改许多成员，打开 **Filter members** 按角色缩小列表，勾选成员，然后选择 **Change role**。当筛选匹配的成员多于本页显示的数量时，表头会提供 **Select all matching members**（选择所有匹配的成员）。一次最多可以更改 50 名成员。

成员在组织中持有一个角色。给组织管理员授予组织级角色会替换其管理员角色，仪表盘会在你保存前给出警告。组织的最后一名管理员不能授予自定义角色。

## 每位成员保留的内容

自定义角色绝不会剥夺成员身份的基本内容。无论成员持有哪种团队级角色，都会保留：

* 团队的 **Overview**（概览）页面，其中包含团队名称和本人成员身份。
* **My settings**（我的设置），用于自己的个人资料和设置。
* 自己的智能体对话和运行。
* 自己在 **Usage** 页面上的用量和支出。
* 自己的 API 密钥（在团队允许成员创建密钥的情况下）。密钥以该成员身份行事，因此它的权限不会超过成员角色所允许的范围。
* 团队的 **Members** 页面，用于查看团队中有谁。更改角色和移除成员仍由团队管理员负责。

无论成员持有哪种团队级角色，要离开团队，成员都需要请团队管理员将其移除。

无论成员持有哪种组织级角色，都会保留：

* 组织的 **Overview** 页面，其中列出其所属的团队。
* 组织的 **Members** 页面，用于查看组织中有谁。
* **My settings**。

每个组织级角色都包含 **View members**（查看成员）和 **View teams**（查看团队），因此角色表单不把它们作为复选框提供。

## 当角色不包含某个 scope 时

如果成员的角色缺少某项操作所需的 scope，该成员就无法执行该操作。Grok Build 会拒绝该操作。例如，角色缺少 **Manage cloud environments** 的成员在尝试编辑云环境、启动构建或更改环境的密钥时，会看到：

```text
Your role on this team doesn't include "Manage cloud environments".
```

查看类 scope 的工作方式相同。角色缺少某个查看 scope 的成员仍保留团队成员（Member）能看到的内容，需要该 scope 的页面会显示类似 `Your role on this team doesn't include "View Grok Bots".` 的消息。

在组织中，导航会省略角色无法打开的页面。角色不覆盖的操作也会以同样方式被拒绝：

```text
Your role in this organization doesn't include "Manage groups".
```

要给该成员访问权限，编辑角色使其包含该 scope，或为其分配拥有该 scope 的角色。

## 相关文档

* [组织](https://docs.grok.com/build/agents-window/enterprise/organizations)
* [成员、角色和席位类型](https://docs.grok.com/build/agents-window/account/teams/members)
* [组织分组](https://docs.grok.com/build/agents-window/enterprise/organization-groups)
* [身份和访问管理](https://docs.grok.com/build/agents-window/enterprise/identity-and-access-management)
