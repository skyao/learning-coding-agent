---
title: "Build with Google 插件包"
linkTitle: "Google 插件包"
date: 2026-12-15
originalTitle: "Build with Google"
sourceUrl: "https://antigravity.google/docs/build-with-google/"
altUrls: ["https://antigravity.google/docs/build-with-google.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：页面介绍 Antigravity 与 Google 各团队合作的官方插件包：它们发布在 `antigravity-plugins-official` 市场，预配置 skills、MCP servers、rules 和 custom agents，按 Cloud & Data、AI & Science、Web & Chrome、Mobile & Maps 等分类列出。包含 Firebase、Gemini API、Chrome DevTools、Modern Web Guidance、Android CLI、Dart and Flutter、Google Cloud Developer、Data Agent Kit、Looker、Google Developer Knowledge、Google Antigravity SDK、Google Maps Platform、Google Home Developer、Science、Robotics、Google Health Developer，以及 Google Workspace 系列（Docs、Sheets、Slides、Drive、Calendar、Gmail）。可通过插件卡片的 Open in Antigravity 深度链接、Marketplace 的 Build with Google 栏或 CLI `/plugin` 启用，并可用 `agy plugin install gdocs` 在终端安装，在 Customizations > Installed 中管理。

**保留理由**：汇总了官方 Google 插件包的完整清单、每个包包含的组件与关键能力以及启用方式，是 Marketplace 中 Google 官方插件的一手总览。

---

Build with Google

Antigravity App 和 Antigravity CLI 让使用流行的 Google 技术栈进行构建变得简单直接。我们与 Google 各团队合作创建了精选插件，这些插件打包了为特定生态系统预配置的 skills、MCP 服务器（MCP server）、rules 和自定义 agents。

你无需逐个搜索工具，可以直接在 Antigravity App 中打开下方任一插件，或在终端中用一条命令安装。

## 如何启用

你可以在 Antigravity App 和 Antigravity CLI 中通过 [Marketplace](https://antigravity.google/docs/marketplace) 安装和管理 Build with Google 插件：

*   **直接深度链接（deep link）**：点击下方任一插件包卡片上的 **Open in Antigravity**，直接跳转到它在 Antigravity App 中的详情页；或点击配套的 CLI 按钮复制其 `agy plugin install` 命令。
*   **浏览并安装**：点击左侧边栏的 **Customizations**，打开 **Marketplace** 标签页，浏览 **Build with Google** 栏（或在 Antigravity CLI 中运行 `/plugin`）。
*   **管理已安装的插件**：打开 **Customizations** > **Installed**，可随时启用、禁用、配置或卸载插件。

[在 Antigravity 中打开 Marketplace](antigravity://customizations/marketplaces "在 Antigravity App 中打开 Customizations > Marketplace")[浏览所有 Google 插件](https://antigravity.google/docs/marketplace/?source=google#browse-marketplace-plugins)

* * *

## 可用的插件包

以下官方 Google 插件发布在 Antigravity Marketplace（`antigravity-plugins-official`）中，供 Antigravity App 和 Antigravity CLI 使用：

![](images/img-01-ec82b2.svg)

云端与数据（Cloud & Data）

### Firebase 插件包

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/firebase "在 Antigravity App 中打开 Firebase Bundle")

将你的 AI 编程智能体变成专门的 Firebase 专家，能够编写代码、配置 Firebase Security Rules 并管理线上资源。

#### 包含内容

*   Agent skills、自定义安全规则 agent，以及面向 Firestore、Authentication、App Hosting 和 Firebase AI Logic 的 MCP 集成。

#### 关键能力

*   **采取行动：** 初始化服务、管理 Authentication 用户、部署并审计 Firebase Security Rules，以及直接处理 Cloud Firestore 数据。
*   **保持最新：** 使用官方且能识别版本的指导，引导你的 agent 完成 Firebase 设置、AI Logic 集成和 App Hosting 部署。
*   **提高准确性：** 访问项目的环境和 schema，生成有依据的配置和规则。

示例提示词：「为我的数据模型编写并审计 Firestore 安全规则」

[Firebase Agent Skills 指南](https://firebase.google.com/docs/ai-assistance/agent-skills)

![](images/img-02-dc4936.png)

AI 与科学（AI & Science）

### Gemini API

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gemini-api "在 Antigravity App 中打开 Gemini API")

使用 Gemini Interactions API、Live API 和官方 Google GenAI SDK，在文本、图像、视频和实时音频方面构建应用和 shell 工作流。

#### 包含内容

*   官方 Gemini API agent skills，涵盖当前模型 ID、Interactions API、Live API 多模态流式传输和结构化工具调用。

#### 关键能力

*   **当前 SDK 模式：** 编写符合惯用法的 Google GenAI SDK 代码，包含结构化输出、函数调用和有状态的多轮交互。
*   **实时多模态工作流：** 使用 Gemini Live API 和非阻塞工具执行构建低延迟的语音和视频 agent。

示例提示词：「使用 Gemini Live API 和非阻塞函数调用创建一个实时语音 agent」

[Gemini API 文档](https://aistudio.google.com/docs)

![](images/img-03-f4532e.svg)

Web 与 Chrome（Web & Chrome）

### Chrome DevTools

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/chrome-devtools-plugin "在 Antigravity App 中打开 Chrome DevTools")

使用 Chrome DevTools 和 Puppeteer 在 Chrome 中实现可靠的自动化、深入调试和性能分析。

#### 包含内容

*   Chrome DevTools MCP 服务器和 agent skills，用于实时浏览器检查、网络追踪和 Puppeteer 自动化。

#### 关键能力

*   调试可访问性问题、审计 Core Web Vitals（LCP、CLS 和 INP）、执行视觉检查，并诊断运行时错误或内存泄漏。

[Chrome DevTools MCP 仓库](https://github.com/ChromeDevTools/chrome-devtools-mcp)

![](images/img-04-988c2d.svg)

Web 与 Chrome

### Modern Web Guidance

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/modern-web-guidance-plugin "在 Antigravity App 中打开 Modern Web Guidance")

让你的编程 agent 跟得上最新的 Web 平台特性和 Chrome 最佳实践。

#### 包含内容

*   面向现代 HTML、CSS、JavaScript、Baseline API 和 Manifest V3 Chrome 扩展的常青、经专家审核的 skills。

#### 关键能力

*   使用原生对话框、popover、View Transitions 和现代布局原语，构建可访问、高性能且安全的 Web 体验。

示例提示词：「审计此项目的现代 Web 最佳实践和现代化机会」

[Modern Web Guidance 文档](https://developer.chrome.com/docs/modern-web-guidance)

![](images/img-05-002dad.png)

移动与地图（Mobile & Maps）

### Android CLI

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/android-cli-plugin "在 Antigravity App 中打开 Android CLI")

开发、运行和验证 Android 应用所需的核心工具和知识。

#### 包含内容

*   Android CLI 集成和精选 Android skills，涵盖 edge-to-edge 自适应 UI、测试框架、Play 合规检查以及 R8 优化。

#### 关键能力

*   搭建新的 Android 项目并构建自适应的 Compose 布局。
*   使用自然语言在已连接的设备或 Android 虚拟设备上部署和测试应用。
*   分析 R8 规则，并迁移到当前的 AndroidX 库和 Gradle 插件。

示例提示词：「使用 empty-activity 模板创建一个名为 MyFirstApp 的新 Android 项目」

[Android Agent 工具](https://developer.android.com/tools/agents)

![](images/img-06-43dcd8.svg)

移动与地图

### Dart and Flutter

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/flutter "在 Antigravity App 中打开 Dart and Flutter")

官方 Dart 和 Flutter 插件，用于从单一代码库构建面向移动、Web、桌面和嵌入式设备的原生编译应用。

#### 包含内容

*   Flutter 和 Dart skills、rules、自定义可访问性 agent，以及用于检查和驱动运行中的 Dart 或 Flutter 应用的 Dart MCP 服务器。

#### 关键能力

*   **实时工具集成：** 运行静态分析、使用 pub 管理包、格式化代码、修复布局溢出并执行 widget 测试。
*   **多平台与可访问 UI：** 构建跨移动、Web 和桌面的自适应布局，并运行自动化 Flutter 可访问性审计。

示例提示词：「构建一个响应式 Flutter 布局，适配移动、平板和桌面形态因素」

[Flutter Agentic 工具](https://docs.flutter.dev/ai/create-with-ai)

![](images/img-07-b29a0d.svg)

云端与数据

### Google Cloud Developer

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-cloud-developer "在 Antigravity App 中打开 Google Cloud Developer")

为你的编程 agent 配备 Google Cloud 知识和流程，直接从 Antigravity 设计、部署和管理云基础设施。

#### 包含内容

*   Google Cloud 入门、IAM/ADC 身份验证和 gcloud CLI 安全 skills，并与 Google Developer Knowledge MCP 服务器打包在一起。

#### 关键能力

*   **云原生部署：** 编写跨 Cloud Run、GKE、Cloud SQL、Firestore、Spanner、AlloyDB 和 BigQuery 的服务架构、容器定义、Terraform 配置和客户端集成。
*   **引导式设置与 gcloud 验证：** 简化项目开通、Application Default Credentials、IAM 角色以及经过安全检查的 gcloud CLI 命令。

示例提示词：「帮我设置一个新的 Google Cloud 项目、关联结算并配置本地身份验证。」

[Google Cloud Agent Skills](https://github.com/google/skills/tree/main/plugins/cloud/google-cloud-developer)

![](images/img-08-1dd802.svg)

云端与数据

### Data Agent Kit Starter Pack

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/data-agent-kit-plugin "在 Antigravity App 中打开 Data Agent Kit Starter Pack")

面向在 Google Cloud 上构建端到端分析、ETL 和 AI 工作流的数据工程师的专用 skills 和工具套件。

#### 包含内容

*   面向 BigQuery SQL 与 ML、dbt 转换、Apache Spark、Dataflow、Spanner、AlloyDB、Cloud SQL、Bigtable 和工作流编排的领域 skills。
*   Notebook、Streamlit 仪表板和语义建模指导。

#### 关键能力

*   **端到端数据管道：** 用自然语言架构跨 Cloud Storage、dbt、Spark、Dataflow 和 BigQuery 的摄取与转换管道。
*   **SQL、ML 与故障排查：** 编写优化的 BigQuery SQL、构建 PySpark ML notebook、探索数据集血缘，并诊断失败的管道作业。

示例提示词：「创建一个 PySpark notebook，在 BigQuery 表 my\_transactions 上训练分布式 Random Forest 模型」

[Data Agent Kit 仓库](https://github.com/GoogleCloudPlatform/data-agent-kit-plugin)

![](images/img-09-97a6b9.svg)

云端与数据

### Looker

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/looker "在 Antigravity App 中打开 Looker")

连接到你的托管 Looker MCP 服务器，探索语义数据模型、运行已保存的 Looks、构建仪表板并验证 LookML。

#### 包含内容

*   托管 Looker MCP 服务器配置，以及 Looker 分析和 LookML 编写 skills。

#### 关键能力

*   **对话式 BI 与 LookML：** 检查 Looker 模型和 explore、查询受治理的指标、构建仪表板并审计实例健康状况，无需离开工作区。

示例提示词：「列出我的实例中可用的 Looker 模型和 explore」

[Looker 文档](https://cloud.google.com/looker/docs)

![](images/img-10-cded69.svg)

云端与数据

### Google Developer Knowledge

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-developer-knowledge "在 Antigravity App 中打开 Google Developer Knowledge")

搜索并获取 Google Cloud、Gemini、Android、Firebase、Flutter、Google Maps Platform、Web 和 Antigravity 的官方最新文档。

#### 包含内容

*   Google Developer Knowledge MCP 服务器和基于官方 Google 开发者文档的检索 skill。

#### 关键能力

*   **实时 API 与 CLI 验证：** 在生成代码前核对当前 SDK 签名、IAM 角色、gcloud 标志和架构指南。

示例提示词：「搜索官方 Google 文档，了解如何用 Gemini API 实现结构化输出」

[Developer Knowledge 文档](https://developers.google.com/knowledge/mcp)

![](images/img-11-ce7019.png)

AI 与科学

### Google Antigravity SDK

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-antigravity-sdk "在 Antigravity App 中打开 Google Antigravity SDK")

使用 Antigravity Python SDK 构建自主的、使用工具的 AI agents。

#### 包含内容

*   面向 Antigravity Python SDK（google-antigravity）的 agent skill，包含架构参考、快速入门示例和配置指南。

#### 关键能力

*   **构建并保护自定义 agents：** 搭建 Python agent、配置模型、注册自定义工具和 MCP 服务器，并编写声明式安全策略。
*   **高级编排：** 实现生命周期 hooks、多 agent 委派、结构化输出、多模态输入和 token 用量可观测性。

[Antigravity SDK 文档](https://antigravity.google/docs/sdk/overview)

![](images/img-12-57b8f7.png)

移动与地图

### Google Maps Platform

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google_maps_platform "在 Antigravity App 中打开 Google Maps Platform")

使用 Google Maps Platform 跨 Web、Android、iOS 和后端服务设计、构建和部署位置感知体验。

#### 包含内容

*   覆盖 Maps（2D/3D、Street View、Styling、Clustering）、Places、Address Validation、Geocoding、Routes & ETA、Geofencing 和 Environmental API 的 agent skills。

#### 关键能力

*   **丰富的位置功能：** 为交互式地图、地点搜索、路线优化、热力图以及空气质量、太阳能或天气洞察生成可用于生产的代码。
*   **引导式密钥设置：** 快速制作原型，并遵循引导式最佳实践，在发布到生产前限制 API 密钥。

[Maps Agent Skills 仓库](https://github.com/googlemaps/agent-skills)

![](images/img-13-88a87e.svg)

移动与地图

### Google Home Developer

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-home-developer "在 Antigravity App 中打开 Google Home Developer")

搜索官方 Google Home、Matter 和 OpenThread 文档，并查询 Cloud-to-cloud 集成诊断信息。

#### 包含内容

*   Google Home Developer MCP 服务器，涵盖 Google Home API、Matter 调试（commissioning）、Thread 网络和智能家居 trait。

#### 关键能力

*   实现 Matter 设备调试、Cloud-to-cloud SYNC/EXECUTE 意图和 OpenThread Border Router 配置，并带有有依据的参考。

示例提示词：「如何在 Android 上使用 Google Home API 调试 Matter 设备并读取其 OnOff trait？」

[Google Home Developer MCP](https://developers.home.google.com/mcp/developer)

![](images/img-14-dd775d.svg)

AI 与科学

### Science

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/science-overview "在 Antigravity App 中打开 Science")

用于计算研究工作流的精选 agent skills、科学数据库和交互式查看器集合。

#### 包含内容

*   Science Overview 插件，以及面向 Genomics、Structural Biology、Scientific Literature 和 Chemistry 的专用领域插件。

领域插件：

[Genomics](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/genomics "在 Antigravity App 中打开 Genomics")[Structural Biology](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/structural-biology "在 Antigravity App 中打开 Structural Biology")[Scientific Literature](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/scientific-literature "在 Antigravity App 中打开 Scientific Literature")[Chemistry](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/chemistry "在 Antigravity App 中打开 Chemistry")

#### 关键能力

*   使用 AlphaGenome 分析 DNA 变异、使用 AlphaFold 检查 3D 蛋白质结构、运行 RDKit 化学信息学并搜索 PubMed、临床试验和预印本。

[Science Skills 仓库](https://github.com/google-deepmind/science-skills)

![](images/img-15-c8dbb0.svg)

AI 与科学

### Robotics

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/robotics "在 Antigravity App 中打开 Robotics")

用于 3D 感知、无碰撞运动规划、视觉伺服、MuJoCo 仿真和 sim-to-real 迁移的机器人学 skills。

#### 包含内容

*   精选机器人和 MuJoCo 仿真 skills、SimReady 3D 资产审计工作流，以及交互式 MuJoCo Studio 3D Web sidecar。

#### 关键能力

*   规划无碰撞关节轨迹、在 MuJoCo Playground 中训练强化学习运动策略、审计物理模型并运行视觉伺服循环。

示例提示词：「在 MuJoCo 中规划一条无碰撞的关节轨迹」

![](images/img-10-cded69.svg)

AI 与科学

### Google Health Developer

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-health-developer "在 Antigravity App 中打开 Google Health Developer")

通过 Google Health Developer MCP 服务器搜索并获取官方 Google Health API 文档。

#### 包含内容

*   Google Health Developer MCP 服务器，用于有依据地查找端点、OAuth 作用域、数据类型和 webhook 订阅。

#### 关键能力

*   依据当前 API 规范实现健康和保健集成，包括睡眠阶段、心率指标、OAuth 授权和 webhook 更新。

示例提示词：「Google Health API 使用哪些 OAuth 作用域，每个作用域对应哪些数据类型？」

[Google Health Developer MCP](https://developers.google.com/health/mcp)

* * *

Google Workspace 插件

使用官方 Google Workspace 插件将你的 agent 连接到文档、电子表格、演示文稿、文件、日历和收件箱——点击下方任一插件在 Antigravity App 中打开其详情页，或在终端中用 `agy plugin install <id>` 安装（例如 `agy plugin install gdocs`）：

[![](images/img-16-b5e711.svg)Google Docs](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gdocs "在 Antigravity App 中打开 Google Docs")

[![](images/img-17-2dfbbd.svg)Google Sheets](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gsheets "在 Antigravity App 中打开 Google Sheets")

[![](images/img-18-9818a7.svg)Google Slides](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gslides "在 Antigravity App 中打开 Google Slides")

[![](images/img-19-e8e167.svg)Google Drive](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gdrive "在 Antigravity App 中打开 Google Drive")

[![](images/img-20-f33aac.svg)Google Calendar](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gcalendar "在 Antigravity App 中打开 Google Calendar")

[![](images/img-21-05c4b7.svg)Gmail](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gmail "在 Antigravity App 中打开 Gmail")

在搜索 Google 开发者文档？

插件包为你的 agent 配备特定技术栈的能力。要让 agent 对任何 Google 开发者产品的回答都以当前文档为依据，将它们与 [Google Developer Knowledge 插件](https://developers.google.com/knowledge/mcp)搭配使用，该插件使用你的 Google 凭据连接，让 agent 可以搜索并阅读 Android、Firebase、Google Cloud、Google Maps Platform、Antigravity 及其他 Google 开发者产品的官方文档。详情和示例提示词见 MCP 指南中的[搜索 Google 开发者文档](https://antigravity.google/docs/mcp#example-search-google-developer-docs)。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-developer-knowledge "在 Antigravity App 中打开 Google Developer Knowledge")

* * *

## 后续步骤

[

Marketplace

插件市场

直接在 Antigravity 中搜索、筛选并打开所有精选的 Google 和合作伙伴插件。

](https://antigravity.google/docs/marketplace/#browse-marketplace-plugins)[

集成

模型上下文协议（Model Context Protocol，MCP）

将自定义 MCP 服务器和外部工具连接到你的 agent 工作区。

](https://antigravity.google/docs/mcp)[

Python SDK

Antigravity SDK

使用 Antigravity Python SDK 构建自定义的编程式 agent。

](https://antigravity.google/docs/sdk/overview)
