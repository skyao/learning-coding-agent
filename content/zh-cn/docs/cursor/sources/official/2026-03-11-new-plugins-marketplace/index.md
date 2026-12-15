---
title: "Cursor Marketplace 新增 30 多个插件"
linkTitle: "Marketplace 新增插件"
date: 2026-03-11
originalTitle: "Over 30 new plugins join the Cursor Marketplace"
sourceUrl: "https://cursor.com/blog/new-plugins"
author: "Kevin Niparko"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 功能更新]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 在推出 Marketplace 一个月后，新增来自 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等合作伙伴的 30 多个插件。文章称插件把 MCP 与指导 Agent 使用该 MCP 的 skills 打包在一起，用户反馈这种组合比单独使用 MCP 更强。新插件覆盖基础设施和生产力两类场景，例如用 Datadog 查询日志指标、用 GitLab 管理 issue 和合并请求、用 Atlassian 与 monday.com 管理任务等。Teams 和 Enterprise 计划的管理员可创建团队市场来分发和管理私有插件，多数插件中的 MCP 也可被 Cursor Automations 调度的云 Agent 使用。

**保留理由**：记录了 Marketplace 新增插件的数量、合作伙伴名单、分类示例，以及团队市场和 Automations 集成信息。

---

30 多个新插件加入 Cursor Marketplace

Kevin Niparko

上个月，我们推出了 [Cursor Marketplace](https://cursor.com/blog/marketplace)，让 Cursor 更容易连接到你已有的工具和知识。

今天，我们新增了 30 多个新插件，来自 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com 和 PlanetScale 等合作伙伴。Cursor 现在可以读取、写入你的更多技术栈，并在其中执行操作。

![30 多个新插件加入 Cursor Marketplace](images/img-01-4a3613.png)![30 多个新插件加入 Cursor Marketplace](images/img-02-438e38.png)

你可以在 [Cursor Marketplace](https://cursor.com/marketplace) 上安装插件，也可以构建自己的插件并[与社区分享](https://cursor.com/marketplace/publish)。在 Teams 和 Enterprise 套餐中，管理员还可以创建[团队市场（team marketplaces）](https://cursor.com/docs/plugins#team-marketplaces)，用于分发和管理私有插件。

## 能更独立工作的智能体

我们发现，对智能体的成功来说，最重要的是能够访问正确的工具和上下文。插件通过把 MCP 等能力与指导智能体如何使用它的 skill 打包在一起，提供了这种访问。自 Cursor Marketplace 首次发布以来，用户反馈这种组合比单独使用 MCP 强大得多。

我们今天推出的插件覆盖整个开发工作流，让智能体能够更独立地工作。我们特别兴奋的两大类是基础设施和生产力工具。

### 基础设施

使用 [Datadog 插件](https://cursor.com/marketplace/datadog)，用自然语言查询日志、指标、追踪记录（traces）和仪表盘。

[视频：演示（Mux 播放 ID eUduxR499QXUAJWQRKMeUeajtj0068wDn00D6mz57g68U）](https://stream.mux.com/eUduxR499QXUAJWQRKMeUeajtj0068wDn00D6mz57g68U.m3u8)

使用 [GitLab 插件](https://cursor.com/marketplace/gitlab)查看和管理 issue、合并请求、流水线和仓库。

[视频：演示（Mux 播放 ID piyyQ7Ikjvu36mBgh6oESyx8skpCkvYoaot4ulBCnJA）](https://stream.mux.com/piyyQ7Ikjvu36mBgh6oESyx8skpCkvYoaot4ulBCnJA.m3u8)

使用 [PlanetScale 插件](https://cursor.com/marketplace/planetscale)发现并应用 schema 建议、改善查询性能，并用自然语言处理你的数据。

[视频：演示（Mux 播放 ID 7oGVIVrdqRX1gy5jM8dgW7AVLZSPzmx00pu02A7UMpn5g）](https://stream.mux.com/7oGVIVrdqRX1gy5jM8dgW7AVLZSPzmx00pu02A7UMpn5g.m3u8)

### 生产力

使用 [Atlassian 插件](https://cursor.com/marketplace/atlassian)搜索和管理 issue、生成状态报告，并把规格说明转化为待办列表（backlogs）。

[视频：演示（Mux 播放 ID 9HFnoAPpJ00cEjpLafCbErhghdbnnod4mV2DhfTHVMeU）](https://stream.mux.com/9HFnoAPpJ00cEjpLafCbErhghdbnnod4mV2DhfTHVMeU.m3u8)

使用 [Glean 插件](https://cursor.com/marketplace/glean)搜索公司知识，并查找项目负责人和利益相关者。

[视频：演示（Mux 播放 ID MRYGMXjqi02GoEXR6yYbkVfnh7rEAGj4cdxogpUNDXzk）](https://stream.mux.com/MRYGMXjqi02GoEXR6yYbkVfnh7rEAGj4cdxogpUNDXzk.m3u8)

使用 [monday.com 插件](https://cursor.com/marketplace/monday)访问和管理项目看板与任务。

[视频：演示（Mux 播放 ID lAD6cltRvM6iVB02PEutdHdsTqShY01EdWEQGy00194yto）](https://stream.mux.com/lAD6cltRvM6iVB02PEutdHdsTqShY01EdWEQGy00194yto.m3u8)

## 用于自动化的工具

大多数插件包含 MCP，云智能体（cloud agents）在手动启动或被自动调用时可以使用它们。你可以使用 [Cursor Automations](https://cursor.com/blog/automations) 构建始终在线的智能体，它们按计划运行或由事件触发。它们遵循你的自定义指令，并可以根据被配置要完成的任务，使用 Datadog MCP 等工具调查日志。

在 [cursor.com/marketplace](https://cursor.com/marketplace) 试用新插件，或在[文档](https://cursor.com/docs/plugins)中了解更多。
