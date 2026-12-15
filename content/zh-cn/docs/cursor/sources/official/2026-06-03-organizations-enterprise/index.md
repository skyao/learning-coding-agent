---
title: "Cursor Enterprise 推出 organizations"
linkTitle: "Enterprise 组织"
date: 2026-06-03
originalTitle: "Introducing organizations for Cursor Enterprise"
sourceUrl: "https://cursor.com/blog/organizations"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 功能更新, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor Enterprise 推出 organizations，作为公司身份、管理与成员关系的顶层容器，下辖 teams（部门或子公司运营单元，沿用原有 team 设置）和跨团队/团队内的 groups 轻量用户集合。管理员可在同一 dashboard 为不同团队设置独立预算、按用户群启用不同模型、建立 staging team 沙箱测试新功能，并查看全公司按 team、user、service account 或 cloud agent 汇总的 token 与支出分析；用户属于多个团队或 group 时取最宽松的设置。身份提供商和 SCIM 目录源只需在 organization 层级配置一次，成员可在 dashboard、API 或 CSV 中在团队间移动，加入团队后权限自动生效。该能力已向所有 Enterprise 客户正式开放。

**保留理由**：说明 organizations/teams/groups 三层结构、分团队预算与模型权限、统一用量分析及 SSO/SCIM 管理方式。

---

为 Cursor Enterprise 推出 organizations

大型企业通常由许多业务单元、子公司和职能部门组成。我们经常从客户那里听到，这些单元各自都需要自己的预算、安全、治理和功能控制。

为支持这些需求，我们推出 organizations（组织），这是一种新结构，让企业可以在一处管理多个 Cursor 团队。借助它，管理员可以为不同团队设置单独的预算、为不同用户群启用不同模型、创建沙箱环境测试新功能，并在同一仪表板上查看全公司的使用情况分析。

这些能力现已向所有 [Enterprise](https://cursor.com/enterprise) 客户正式开放。

## 结构如何工作

organization 是公司身份、管理和成员关系的顶层容器。这为管理员提供了一个查看和管理整个 Cursor 配置的位置。

organizations 之下是 teams（团队），即部门或子公司的运营单元。管理员以前在这一层级管理 Cursor。现在我们将该单元移到 organization 之下，以便你可以运行多个团队，每个团队拥有自己的安全、支出和功能设置。对于现有客户，你现有的团队设置会被保留。管理员可以在 organization 层级创建具有单独配置的新团队。

Groups（组）是轻量的用户集合，可以跨越团队或位于团队内部。它们让用户群拥有单独的模型访问权限、支出限制和 agent 权限，而无需建立全新团队。当用户属于多个团队或组时，最宽松的设置生效。

![一个 organization 包含多个 teams 的示意图，其中的用户 groups 跨越并位于这些团队之内](images/img-01-11d543.png)![一个 organization 包含多个 teams 的示意图，其中的用户 groups 跨越并位于这些团队之内](images/img-02-fe44ee.png)

在 Cursor，我们为不同部门创建了单独的团队。工程和产品团队拥有最宽松的网络访问权限，以及让 agent 自动运行命令的能力。销售、市场和财务团队有更严格的安全控制，尤其是在 agent 访问生产系统方面。

## 企业用例

以下是我们在 beta 中使用这些新能力的客户身上看到的几个常见模式。

**用沙箱测试新功能**

许多有严格安全审查要求的客户建立了一个 staging 团队，提前获得新 Cursor 功能。这些用户在沙箱环境中测试功能，然后再更广泛地推广到整个公司。

由于用户可以属于多个团队，工程师可以在生产团队中工作，同时保留测试团队的能力，而无需创建第二个 Cursor 账户。

> 「我们建立了一个单独的 staging 团队，在全公司工程师广泛使用之前试用新的 Cursor 功能。我们还有另一个团队，其中的 agent 可以自动运行命令而无需手动批准。在一个 organization 下保持这些环境相互独立，让我们能够快速行动并采用新能力，同时不牺牲控制。」

Wendy Tang

NVIDIA AI Solutions Engineering 团队资深软件工程师

**细分模型访问、预算和 agent 权限**

一些客户按职能细分模型访问和预算。工程、产品和设计职能的用户可以访问所有前沿模型，包括带有 fast mode 的更昂贵产品，并获得更高的月度预算。

市场和财务等非产品职能的用户模型访问受限、预算更低，并且对 agent 是否可以在无手动批准下运行命令有更严格限制。

[视频：演示（Mux 播放 ID km2dPomKEBfjhy8xLY6xAnViBc2LObMesTz3NRtoToM）](https://stream.mux.com/km2dPomKEBfjhy8xLY6xAnViBc2LObMesTz3NRtoToM.m3u8)

**查看每个团队的详细使用分析**

organization 仪表板将每个团队的[支出和 token 用量](https://cursor.com/docs/account/teams/analytics)汇总到一个视图中。可以按团队、用户、服务账户或云 agent 过滤，查看用量来自哪里。团队管理员保留自己团队的限定视图，这支持按业务单元或成本中心进行分摊（chargebacks）。

[视频：演示（Mux 播放 ID bQ6f5u6CE1efmDaG1Tcr8mxQVpB7Fjp9LRu18RSkBv00）](https://stream.mux.com/bQ6f5u6CE1efmDaG1Tcr8mxQVpB7Fjp9LRu18RSkBv00.m3u8)

### 大规模管理身份和成员关系

借助这一结构，客户在 organization 层级设置一次[身份提供商（identity provider）](https://cursor.com/docs/account/teams/sso)和 [SCIM 目录源](https://cursor.com/docs/account/teams/scim)。然后他们可以复用这些工具中的相同用户群，在 Cursor 中创建团队和组，确保成员关系始终同步。

管理员可以通过仪表板、[API](https://cursor.com/docs/account/organizations/organization-admin-api)或 CSV 在团队之间移动用户。当新用户加入团队时，设置和权限会自动生效。

## 下一步

我们将继续添加更好的策略控制、更轻松的入门、由 SCIM 驱动的分配，以及无需强迫每个工作流都拆成单独团队就能管理用户子集的更简单方式。

关于 organizations、teams 和 groups 如何工作的更多细节，请阅读[我们的文档](https://cursor.com/docs/enterprise/organizations)。如果你想了解更多或有疑问，请[联系我们的团队](https://cursor.com/contact-sales?source=organizations-blog)。
