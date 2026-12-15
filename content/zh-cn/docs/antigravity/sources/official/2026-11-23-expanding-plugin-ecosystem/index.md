---
title: "扩展 Antigravity 插件生态"
linkTitle: "扩展插件生态"
date: 2026-11-23
originalTitle: "Expanding the Antigravity plugin ecosystem"
sourceUrl: "https://antigravity.google/blog/plugin-ecosystem-momentum/"
altUrls: []
author: "Nohe"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（`div.content-section`）；删去页首分享按钮、文末下载引导与相关链接，图片下载到 `images/`。原文存为 original.md，已翻译。

**内容摘要**：文章盘点 Antigravity 插件市场上线后新增的第三方与 Google 官方插件，按可观测性与事故响应、应用基础设施与质量门禁、知识工作与媒体、Google 自研插件和 Science 分类介绍。第三方新增包括 Better Stack、Grafana Cloud、incident.io、Arize AX、Cloudflare、Clerk、Neo4j、SonarQube、Scandit SDK、TestMu AI、Spacefast、ClickUp、Docusign、Granola、invideo、Keenable SELECT、Tavily 和 Levels.fyi 等；其中 SonarQube 覆盖 40 多种语言和 7,500 多种问题类型。Google 自研新增 Gmail、Looker、Robotics（含 MuJoCo 仿真和实时 web sidecar）与 Elephant-Goldfish Model，原有单个 Science 插件扩展为含 Chemistry、Genomics、Science Overview、Scientific Literature、Structural Biology 的五个插件。插件可在 App 的 Customizations > Marketplace 或 CLI 用 `agy plugin install <plugin-name>` 安装，开发者可用 `agy plugin validate` 校验 bundle 并通过伙伴意向表申请上架。

**保留理由**：汇总插件市场新增合作方与 Google 官方插件的完整清单和安装/上架命令，是观察 Antigravity 扩展生态覆盖面的直接材料。

---

扩展 Antigravity 插件生态

最近，我们推出了 [Antigravity 中的插件市场（Plugin Marketplace）](https://antigravity.google/blog/plugin-marketplace-in-antigravity)，其中的插件来自第三方合作伙伴和 Google 开发者平台。自那时起，合作伙伴和 Google 各团队一直在向市场添加新插件，显著扩展了 Antigravity 中可用的能力。

上方的展示重点介绍了自我们首次发布公告以来引入的最新新增内容。选择任意卡片即可在 Antigravity 中直接打开对应条目，或继续阅读以了解生态在哪些方面增长。

在这些近期新增内容中，出现了一些明确的主题，展示各组织如何扩展 Antigravity 以用于工程、运维和研究：

- **可观测性、事故响应和 AI 评估。** [Better Stack](#betterstack)、[Grafana Cloud](#grafana-cloud)、[incident.io](#incident-io) 和 [Arize AX](#arize-ax) 将日志、追踪（traces）、指标、值班安排和 LLM 评估流水线直接带入 agent 工作流。
- **应用基础设施、数据库和质量门禁。** [Cloudflare](#cloudflare)、[Clerk](#clerk)、[Neo4j](#neo4j)、[SonarQube](#sonarqube)、[Scandit SDK](#scandit-sdk)、[TestMu AI](#testmu-ai) 和 [Spacefast](#spacefast) 支持边缘部署、身份认证、图查询、覆盖 40 多种语言的静态安全分析、移动数据采集、云测试自动化和即时网站发布。
- **知识工作、会议和媒体工作流。** [ClickUp](#clickup)、[Docusign](#docusign)、[Granola](#granola)、[invideo](#invideo)、[Keenable SELECT](#keenable-select)、[Tavily](#tavily) 和 [Levels.fyi](#levels-fyi) 将 agent 连接到任务管理、电子签名工作流、会议记录、时间线视频编辑、实时 web 提取和薪酬基准。
- **Google 构建的插件和专用的 Science 分区。** [Gmail](#gmail) 与 [Docs](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gdocs)、[Sheets](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gsheets)、[Slides](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gslides)、[Drive](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gdrive) 和 [Calendar](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gcalendar) 一同加入 Google Workspace。[Looker](#looker)、含 MuJoCo 仿真和实时 3D sidecar 的 [Robotics](#robotics)，以及 [Elephant-Goldfish Model](#egm) 加入 Build with Google；我们的科学计算产品则扩展为一个专用的 Science 分区，涵盖 [Chemistry](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/chemistry)、[Genomics](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/genomics)、[Science Overview](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/science-overview)、[Scientific Literature](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/scientific-literature) 和 [Structural Biology](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/structural-biology)。

## 值得探索的新合作伙伴插件

以下是自发布以来添加到市场的一些最新插件的详细介绍。

![Arize AX 标志](images/img-01-efdea1.svg)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/arize-skills)

### Arize AX

直接从 Antigravity 查询 Arize AX 项目、追踪（traces）、数据集和实验，并附带用于追踪、评估和提示词优化的捆绑技能（skills）。

![Better Stack 标志](images/img-02-f63b27.svg)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/betterstack)

### Better Stack

调查事故、查看谁在值班，并在 Better Stack 中查询日志、指标、追踪、错误和真实用户监控，同时构建仪表板并管理正常运行时间监控器。

![Clerk 标志](images/img-03-2cfd92.svg)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/clerk)

### Clerk

使用 Clerk 添加身份认证和用户管理，将 Clerk MCP 服务器与涵盖框架设置、组织、计费、webhook 和测试的技能结合起来。

![ClickUp 标志](images/img-04-f582d6.svg)[生产力与项目管理 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/clickup)

### ClickUp

将 Antigravity 连接到你的 ClickUp 工作区，无需切换标签页即可管理任务、跟踪时间和协调团队更新。

![Cloudflare 标志](images/img-05-ad97d6.png)[云托管与部署 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/cloudflare)

### Cloudflare

通过平台技能和单个 MCP 服务器提供的 Cloudflare API，在 Cloudflare Workers、存储和 AI 上构建、部署和管理应用。

![Docusign 标志](images/img-06-96dd6f.svg)[生产力与项目管理 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/docusign)

### Docusign

使用开发者技能构建、测试和调试 Docusign 集成，涵盖身份认证、基于模板的签署、信封状态检查和故障排查。

![Grafana Cloud 标志](images/img-07-5dffe5.svg)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/grafana-cloud-mcp)

### Grafana Cloud

通过托管 MCP 服务器查询 Grafana Cloud 的指标、日志、追踪和性能剖析，管理仪表板、告警和事故，并检查交互式图表。

![Granola 标志](images/img-08-ba7f49.svg)[生产力与项目管理 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/granola)

### Granola

将 Antigravity 连接到你的 Granola 会议历史，让 agent 能把决策、行动项和对话上下文直接带入你的开发或规划工作流。

![incident.io 标志](images/img-09-6238e7.png)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/incident-io)

### incident.io

响应和调查事故，管理值班安排和升级流程，并编写由官方 incident.io MCP 服务器支持的 runbook 和技能。

![invideo 标志](images/img-10-e4fa3a.png)[设计、创意与媒体 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/invideo)

### invideo

将你的 agent 连接到 invideo 的视频编辑器，在真实时间线上直接裁剪、调色和混音，同时观看每次编辑生效。

![Keenable SELECT 标志](images/img-11-73ff26.png)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/keenable-select)

### Keenable SELECT

向实时 web 提问并得到结构化表格。Keenable SELECT 在一次调用中并行搜索、读取页面并提取所需字段。

![Levels.fyi 标志](images/img-12-45c9c3.png)[商业 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/levels-fyi)

### Levels.fyi

从 Levels.fyi 查询经过验证的薪酬数据和公司职级，以进行薪酬基准比较、比较报价并探索带有薪酬范围的职位。

![Neo4j 标志](images/img-13-007581.png)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/neo4j)

### Neo4j

编写 Cypher 查询、设计图数据模型、配置驱动、运行导入、构建 GraphRAG 流水线、执行图算法，并管理 Aura 实例。

![Scandit SDK 标志](images/img-14-ea7f75.svg)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/scandit-sdk)

### Scandit SDK

集成 Scandit Data Capture SDK，并获得针对条码扫描、ID 采集和智能标签采集的实施指南与技能。

![SonarQube 标志](images/img-15-48eb54.svg)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/sonarqube)

### SonarQube

在 agent 编码循环内强制执行代码质量和安全验证，包含密钥扫描、质量门禁，以及覆盖 40 多种语言、超过 7,500 种问题类型的检查。

![Spacefast 标志](images/img-16-e1844a.svg)[云托管与部署 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/spacefast)

### Spacefast

在聊天中把想法变成网站、仪表板、报告或轻量 web 工具，或使用 Spacefast 将现有资产发布到可分享的 URL。

![Tavily 标志](images/img-17-db0fad.svg)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/tavily)

### Tavily

通过 Tavily 的托管 MCP 服务器和捆绑技能添加 web 搜索、内容提取、站点爬取、URL 发现和深度研究能力。

![TestMu AI 标志](images/img-18-052395.svg)[开发者工具 ↗](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/testmu-ai)

### TestMu AI

使用 Kane CLI 和 Rook CLI 工作流在 TestMu AI 云上运行、调试和分诊浏览器、移动端和 AI agent 测试。

## 新的 Google 自研插件

除第三方合作伙伴外，Google 各团队还在 Workspace、分析、机器人、文档评审和科学计算方面推出了新插件：

![Gmail 标志](images/img-19-12ac00.svg)[Google Workspace ↗](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gmail)

### Gmail

直接从 Antigravity 中搜索、阅读、起草和发送 Gmail 电子邮件，使 Google Workspace 分区与 Docs、Sheets、Slides、Drive 和 Calendar 一同更加完整。

![Looker 标志](images/img-20-b60bfa.svg)[使用 Google 构建 ↗](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/looker)

### Looker

连接到你的托管 Looker MCP 服务器，以探索数据、运行已保存的 Look、构建仪表板并验证 LookML。

![Robotics 标志](images/img-21-b0b57c.svg)[使用 Google 构建 ↗](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/robotics)

### Robotics

将 3D 感知、无碰撞运动规划、视觉伺服、sim2real 工作流、MuJoCo 仿真以及实时 MuJoCo Studio 3D web sidecar 带入你的机器人项目。

![Elephant-Goldfish Model 标志](images/img-22-d7efae.svg)[使用 Google 构建 ↗](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/egm)

### Elephant-Goldfish Model

在完整项目上下文中开发规格说明和设计文档，然后以全新的视角评审它们，以发现偏差和盲点。

此外，发布时唯一的 Science 插件已成长为专用的 **Science** 分区，包含五个专注的插件：[**Chemistry**](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/chemistry)（RDKit、ChEMBL 和 PubChem）、[**Genomics**](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/genomics)（AlphaGenome 和遗传学数据库）、[**Science Overview**](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/science-overview)、[**Scientific Literature**](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/scientific-literature)（论文、临床试验和 FDA 记录）以及 [**Structural Biology**](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/structural-biology)（AlphaFold 和蛋白质数据库）。

## 探索或发布你自己的插件

上述所有插件现已在 Antigravity App 的 **Customizations** > **Marketplace** 中，以及 Antigravity CLI 中上线：

```
agy plugin install <plugin-name>
```

如果你正在为你的团队构建插件，或想在市场中列出官方集成，请阅读[插件文档](https://antigravity.google/docs/plugins)和[市场指南](https://antigravity.google/docs/marketplace)，用 `agy plugin validate` 在本地验证你的捆绑包（bundle），并通过[合作伙伴意向表](https://forms.gle/2EX5RFYPoJe1UgxR9)提交你的详细信息。
