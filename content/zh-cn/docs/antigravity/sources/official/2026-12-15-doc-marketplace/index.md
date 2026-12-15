---
title: "插件市场（Marketplace）"
linkTitle: "插件市场"
date: 2026-12-15
originalTitle: "Marketplace"
sourceUrl: "https://antigravity.google/docs/marketplace/"
altUrls: ["https://antigravity.google/docs/marketplace.md"]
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

**内容摘要**：Marketplace 用于发现、安装和管理 Google 官方（`antigravity-plugins-official`）与合作方（`antigravity-plugins-partners`）的插件，插件可打包 skills、MCP servers、rules、lifecycle hooks 与 subagents。Antigravity App 可通过 Customizations > Marketplace 浏览安装，用 `antigravity://` 深度链接打开市场或指定插件详情页，且在 App 安装的插件会自动同步到 Antigravity CLI 的 Installed 标签。CLI 提供 `/plugin` 交互面板（Tab 切换 Installed 与 Discover，Ctrl+S 安装或卸载，Space 启用或停用）以及 `install`、`uninstall`、`enable`、`disable`、`list` 内联子命令，在 shell 中也可用 `agy plugin install` 从市场、GitHub 仓库或本地目录安装并管理插件。

**保留理由**：集中记录了 Marketplace 的 App 与 CLI 安装管理流程、深度链接格式、市场标识和已安装插件的使用方式，并附有官方与合作方插件目录。

---

插件市场

适用平台：Antigravity App、Antigravity CLI、Web、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

插件市场（Marketplace）让你发现、安装和管理精选的 Google 与合作伙伴[插件（plugins）](https://antigravity.google/docs/plugins)，这些插件用可复用的[技能（skills）](https://antigravity.google/docs/skills)、[MCP 服务器（MCP servers）](https://antigravity.google/docs/mcp)、[规则（rules）](https://antigravity.google/docs/rules)、[生命周期钩子（lifecycle hooks）](https://antigravity.google/docs/hooks)和[子智能体（subagents）](https://antigravity.google/docs/subagents)扩展你的智能体。可以直接跳到下方的[插件目录](#browse-marketplace-plugins)，在 Antigravity App 中打开任意插件，或复制其 CLI 安装命令。

注意

**跨端同步（Cross-surface synchronization）**：在 **Antigravity App** 中安装的插件会自动更新，并显示在 **Antigravity CLI** 的 **Installed** 标签页中。

## Antigravity App

### 浏览和安装插件

直接在 Antigravity App 中打开 **Customizations > Marketplace**，或按以下步骤操作：

[在 Antigravity 中打开插件市场](antigravity://customizations/marketplaces "在 Antigravity App 中打开 Customizations > Marketplace")[浏览插件目录](#browse-marketplace-plugins)

要在 Antigravity App 中手动浏览和安装插件市场中的插件：

1. 在左侧边栏中，点击 **Customizations** 标签页（位于 **Automations** 下方）：

    ![Antigravity App 的左侧边栏，Customizations 选中于 New Conversation 和 Automations 下方](images/img-01-fe2366.png)

2. 点击 **Marketplace** 标签页查看可用插件：

    ![Antigravity App 中 Customizations 页面的 Marketplace 标签页，包含搜索框、带 Add 和 Details 按钮的精选 Notion 插件，以及 Google Workspace 插件](images/img-02-0d061d.png)

3. 点击任意插件卡片，查看其详情和捆绑的能力：

    ![Antigravity App 中的 Dart and Flutter 插件详情视图，包含 Add 按钮、入门提示词，以及 Overview、Skills、MCP、Agents 和 Rules 标签页和插件的 README](images/img-03-79e982.png)

4. 点击 **Add** 安装插件。你也可以点击 **Marketplace** 列表中插件旁边的 **+**，不打开详情直接安装。


### 配置插件凭据（API 密钥和 OAuth）

某些插件会连接需要身份验证才能运行其 MCP 工具的外部服务：

* **API 令牌和配置变量**：如果插件需要 API 密钥、令牌（token）或工作区 URL，在 **Customizations > Installed** 中开启该插件会打开设置对话框，提示填写每个变量（并提供生成或查找令牌的直达链接）。
* **OAuth 登录**：如果插件使用 OAuth 2.0，当插件的 MCP 服务器连接时，Antigravity 会打开浏览器完成登录。

### 管理已安装的插件

要检查、切换或卸载现有插件：

1. 在 **Customizations** 面板中，点击 **Installed** 标签页：

    ![Antigravity App 中 Customizations 页面的 Installed 标签页，显示五个已安装插件，其中两个标记为 Sign in required，下方是 Skills & Rules 列表](images/img-04-1629b9.png)

2. 点击任意已安装插件旁的 **⋮** 菜单（或打开插件卡片）来启用、禁用或配置它。

3. 从 **⋮** 菜单（或插件详情页）选择 **Uninstall** 移除插件。


你在 Antigravity App 中安装的任何插件都会自动同步，并出现在 Antigravity CLI 的 **Installed** 标签页中。

### 通过深度链接打开插件

Antigravity App 会处理 `antigravity://` 插件市场链接，因此登录后只需单击即可打开目录或某个插件的详情页：

* **插件市场主页**：`antigravity://customizations/marketplaces`
* **Google 插件**：`antigravity://plugin/<plugin-name>`（或 `antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/<plugin-name>`）
* **合作伙伴插件**：`antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/<plugin-name>`（或 `antigravity://plugin/<plugin-name>?marketplace=antigravity-plugins-partners`）

如果链接指定的插件 ID 在目录中找不到，Antigravity App 会打开 **Marketplace** 浏览标签页。如果你发布插件，并想在文档或 README 中嵌入 **Open in Antigravity** 链接，见[分享指向你插件的深度链接（Share deep links to your plugin）](https://antigravity.google/docs/build-plugins#share-deep-links-to-your-plugin)。

## Antigravity CLI

#### 在 CLI 中打开插件管理器

在 Antigravity CLI 中，使用 `/plugin` 斜杠命令（或其别名 `/plugins`）打开交互式插件管理器：

```text
/plugin
```

按 Tab 在 **Installed** 标签页和 **Discover** 标签页之间切换。

* * *

#### Discover 标签页

使用 **Discover** 标签页浏览插件市场目录并安装新插件：

* **搜索插件**：开始输入即可搜索和筛选特定插件。
* **从本地目录安装**：高亮 **Install from local directory** 并按 Enter，提供用于安装插件的本地文件系统路径。
* **查看插件详情**：高亮某个插件并按 Enter 展开其详情视图。详情视图显示以下信息：
    * 描述
    * 包含的组件（MCP 服务器、技能、规则、智能体等）
    * 插件市场名称
    * 版本
* **安装或卸载**：在未安装的插件上按 Ctrl + S 进行安装，或在已安装的插件上按 Ctrl + S 进行卸载。

下面的示例显示了 **Discover** 标签页，其中所选插件的详情已展开：

![CLI 插件管理器的 Discover 标签页，列出插件市场中的插件及其描述，顶部有 Install from local directory 选项，所选 flutter 插件的详情已展开](images/img-05-bffbd3.png)

##### 安装之后

插件安装完成后，界面会作如下更新：

* **Discover 标签页**：插件名称旁出现一个绿点（`●`），表示其已安装状态。
* **Installed 标签页**：插件名称出现在 **Installed** 标签页的列表中。

#### Installed 标签页

使用 **Installed** 标签页检查和管理你已安装的插件：

* **搜索已安装插件**：开始输入即可筛选已安装的插件。
* **启用或禁用**：在已安装的插件上按 Space，在已启用和已禁用之间切换。如果插件声明了必需的 MCP 凭据（`variables`），按 Space 会打开交互式提示，要求在启用插件前填写这些值。
* **查看插件详情**：在已安装的插件上按 Enter 展开其详情视图。详情视图显示以下信息：
    * 描述
    * 技能（如适用）
    * MCP 服务器（如适用）
    * 规则（如适用）
    * 智能体（如适用）
    * 插件市场名称
    * 本地安装路径
    * 版本
* **卸载**：在已安装的插件上按 Ctrl + S 进行卸载。

##### 键盘快捷键

插件管理器中提供以下键盘快捷键：

| 按键 | 标签页 | 操作 |
| --- | --- | --- |
| Tab | 两者 | 在 **Installed** 标签页和 **Discover** 标签页之间切换。 |
| 任意键 | 两者 | 在当前标签页中搜索和筛选插件。 |
| Enter | 两者 | 展开插件详情（或在 **Discover** 中选择 **Install from local directory**）。 |
| Ctrl + S | 两者 | 安装未安装的插件，或卸载已安装的插件。 |
| Space | **Installed** | 切换已安装插件的启用或禁用状态。 |

* * *

#### 内联 `/plugin` 命令

除了交互式面板，`/plugin` 还支持内联命令，可直接在提示框中 `install`、`uninstall`、`enable`、`disable` 和 `list` 插件，无需打开插件管理器 UI：

* **从插件市场目录或本地目录安装**：使用 `<plugin-name>@<marketplace-name>` 指定，Google 插件使用 `antigravity-plugins-official`，合作伙伴插件使用 `antigravity-plugins-partners`，或传入本地路径：

    ```text
    /plugin install firebase@antigravity-plugins-official
    /plugin install stripe@antigravity-plugins-partners
    /plugin install <local-path>
    ```

    例如，运行 `/plugin install firebase@antigravity-plugins-official` 会输出：

    ```text
    Successfully installed plugin "firebase" from "antigravity-plugins-official".
    ```

* **内联管理和列出插件**：运行以下命令：

    ```text
    /plugin uninstall <plugin-name>
    /plugin enable <plugin-name>
    /plugin disable <plugin-name>
    /plugin list
    ```


* * *

### 从 shell 安装（`agy plugin`）

在交互式 TUI 会话之外，你可以直接在 shell 中使用 `agy plugin` 安装和管理插件：

* **从插件市场安装**：登录 `agy` 后，可从 `antigravity-plugins-official` 安装 Google 插件（或传入裸 `<plugin-name>`，默认使用 `antigravity-plugins-official`），并从 `antigravity-plugins-partners` 安装合作伙伴插件：

    ```bash
    # Google plugins (bare name defaults to antigravity-plugins-official)
    agy plugin install firebase
    agy plugin install firebase@antigravity-plugins-official

    # Partner plugins
    agy plugin install stripe@antigravity-plugins-partners
    ```

    运行 `agy plugin install firebase` 会输出：

    ```text
    Installed plugin "firebase" from antigravity-plugins-official
    ```

* **从 GitHub 链接安装**：直接从 GitHub 仓库 URL 克隆并暂存插件：

    ```bash
    agy plugin install https://github.com/<owner>/<repo>
    ```

* **从本地目录安装**：将本地插件文件夹暂存到你的配置中：

    ```bash
    agy plugin install </path/to/local/plugin>
    ```

* **列出已安装的插件**：运行 `agy plugin list` 获取已安装插件及其组件数量的可读摘要，或传入 `--json` 输出包含安装路径和组件名称的 JSON 数组：

    ```bash
    agy plugin list
    agy plugin list --json
    ```

* **启用、禁用或卸载插件**：

    ```bash
    agy plugin enable <plugin-name>
    agy plugin disable <plugin-name>
    agy plugin uninstall <plugin-name>
    ```

* * *

## 浏览插件市场中的插件

按发布者、分类或关键词筛选精选的 Google（`antigravity-plugins-official`）和合作伙伴（`antigravity-plugins-partners`）插件。点击任意卡片上的 **Open in Antigravity** 在 Antigravity App 中打开其详情页（如果尚未安装该应用，按钮会提供直接下载链接），或点击 **Copy CLI** 复制其 `agy plugin install` 命令。

![](images/img-06-f4532e.svg)

### Chrome DevTools

Google

利用 Google 构建

在 Chrome 中使用 Chrome DevTools 和 Puppeteer 实现可靠的自动化、深度调试和性能分析

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/chrome-devtools-plugin "在 Antigravity App 中打开 Chrome DevTools")

[指南](https://antigravity.google/docs/build-with-google/#chrome-devtools "在 Build with Google 中查看")

![](images/img-07-43dcd8.svg)

### Dart and Flutter

Google

利用 Google 构建

Dart 和 Flutter 的官方插件，安装 Flutter/Dart 技能、规则、自定义智能体和 Dart MCP 服务器，用于构建面向移动端、Web 等的原生编译、视觉出色的应用……

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/flutter "在 Antigravity App 中打开 Dart and Flutter")

[指南](https://antigravity.google/docs/build-with-google/#dart-and-flutter "在 Build with Google 中查看")

![](images/img-08-ec82b2.svg)

### Firebase

Google

利用 Google 构建

借助 Firebase 的后端、AI 和运维基础设施，原型设计、构建并运行用户喜爱的现代应用。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/firebase "在 Antigravity App 中打开 Firebase")

[指南](https://antigravity.google/docs/build-with-google/#firebase-bundle "在 Build with Google 中查看")

![](images/img-09-dc4936.png)

### Gemini API

Google

利用 Google 构建

使用 Gemini Interactions API、Decisions API、Live API、Genie 4 交互世界和 Gemini API CLI 构建应用与 shell 工作流，涵盖文本、图像、视频、语音和音乐生成……

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gemini-api "在 Antigravity App 中打开 Gemini API")

[指南](https://antigravity.google/docs/build-with-google/#gemini-api "在 Build with Google 中查看")

![](images/img-10-b5e711.svg)

### Google Docs

Google

Google Workspace

阅读、起草和编辑文档。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gdocs "在 Antigravity App 中打开 Google Docs")

![](images/img-11-dd775d.svg)

### Science Overview

Google

科学

科学领域的 Antigravity 亮点，以及主要科学插件的概览。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/science-overview "在 Antigravity App 中打开 Science Overview")

[指南](https://antigravity.google/docs/build-with-google/#science "在 Build with Google 中查看")

![](images/img-12-9a769c.png)

### Datadog

合作伙伴

开发者工具

通过预先配置的 Datadog MCP 服务器，在 Antigravity 中直接使用 Datadog。通过自然对话查询日志、指标、追踪记录、仪表板等。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/datadog "在 Antigravity App 中打开 Datadog")

[文档](https://github.com/datadog-labs/antigravity-plugin "文档 / 仓库")

![](images/img-13-b4f58b.svg)

### Figma

合作伙伴

设计、创意与媒体

将 Figma 设计转为生产代码，使用 Code Connect 映射组件，并在 Antigravity 中创建或编辑 Figma 文件。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/figma "在 Antigravity App 中打开 Figma")

[文档](https://github.com/figma/mcp-server-guide "文档 / 仓库")

![](images/img-14-7c28d9.svg)

### Linear

合作伙伴

生产力与项目管理

面向团队和智能体的产品开发系统。从 Antigravity 管理 Linear 工作区中的问题、项目和文档。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/linear "在 Antigravity App 中打开 Linear")

[文档](https://linear.app/docs/mcp "文档 / 仓库")

![](images/notion-logo.svg)

### Notion

合作伙伴

生产力与项目管理

通过 Notion MCP 服务器将 Antigravity 连接到你的 Notion 工作区，并提供用于研究、文档、会议准备、规格说明、跟踪器和项目更新的技能。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/notion "在 Antigravity App 中打开 Notion")

[文档](https://developers.notion.com/docs/notion-mcp "文档 / 仓库")

![](images/img-16-a20b8e.svg)

### Stripe

合作伙伴

商业

接受付款并发展你的业务。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/stripe "在 Antigravity App 中打开 Stripe")

[文档](https://docs.stripe.com/mcp "文档 / 仓库")

![](images/img-17-941494.svg)

### Vercel

合作伙伴

云托管与部署

在 Vercel 上构建和部署 Web 应用与 AI 智能体，提供面向 Next.js、AI SDK 和云服务的技能，以及官方 Vercel MCP 服务器。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/vercel-plugin "在 Antigravity App 中打开 Vercel")

[文档](https://github.com/vercel/vercel-plugin#readme "文档 / 仓库")

### Android CLI

Google

利用 Google 构建

为 Android 开发所需的核心工具和知识。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/android-cli-plugin "在 Antigravity App 中打开 Android CLI")

[指南](https://antigravity.google/docs/build-with-google/#android-cli "在 Build with Google 中查看")

### CAD and Simulation

Google

利用 Google 构建

3D 机械与电气 CAD、PCB 布局、FEA、CFD、热分析和电路仿真，配有交互式 3D STEP/STL/GLB 查看器。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/cad "在 Antigravity App 中打开 CAD and Simulation")

### Chemistry

Google

科学

用于处理分子、其性质及相关数据的工具。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/chemistry "在 Antigravity App 中打开 Chemistry")

[指南](https://antigravity.google/docs/build-with-google/#science "在 Build with Google 中查看")

### Data Agent Kit

Google

利用 Google 构建

该插件为在 Google Cloud 上工作的数据工程师和数据库从业者提供一套专门的技能。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/data-agent-kit-plugin "在 Antigravity App 中打开 Data Agent Kit")

[指南](https://antigravity.google/docs/build-with-google/#data-agent-kit-starter-pack "在 Build with Google 中查看")

### Elephant-Goldfish Model

Google

利用 Google 构建

带着上下文发展想法，用全新的眼光审阅文档。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/egm "在 Antigravity App 中打开 Elephant-Goldfish Model")

[文档](https://egm.dev/ "文档 / 仓库")

### Genomics

Google

科学

使用 AlphaGenome 和主要遗传学数据库分析 DNA 变异、基因调控以及基因与疾病之间的联系。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/genomics "在 Antigravity App 中打开 Genomics")

[指南](https://antigravity.google/docs/build-with-google/#science "在 Build with Google 中查看")

### Gmail

Google

Google Workspace

在 Gmail 中搜索、阅读、起草和发送电子邮件。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gmail "在 Antigravity App 中打开 Gmail")

### Google Antigravity SDK

Google

利用 Google 构建

使用 Google Antigravity Python SDK 构建 AI 智能体

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-antigravity-sdk "在 Antigravity App 中打开 Google Antigravity SDK")

[指南](https://antigravity.google/docs/build-with-google/#google-antigravity-sdk "在 Build with Google 中查看")

### Google Calendar

Google

Google Workspace

查看可用时间、安排活动并回复是否参加。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gcalendar "在 Antigravity App 中打开 Google Calendar")

### Google Cloud Developer

Google

利用 Google 构建

面向编程智能体的 Google Cloud 指导：首个项目上手、身份验证和凭据选择，以及 gcloud CLI 命令的安全关键校验。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-cloud-developer "在 Antigravity App 中打开 Google Cloud Developer")

[指南](https://antigravity.google/docs/build-with-google/#google-cloud "在 Build with Google 中查看")

### Google Developer Knowledge

Google

利用 Google 构建

搜索和检索 Google Cloud、Gemini、Android、Firebase、Flutter 和 Web 的官方文档。需要 Google Cloud 凭据（ADC）或 API 密钥。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-developer-knowledge "在 Antigravity App 中打开 Google Developer Knowledge")

[指南](https://antigravity.google/docs/build-with-google/#google-developer-knowledge "在 Build with Google 中查看")

### Google Drive

Google

Google Workspace

搜索、上传、下载和分享文件。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gdrive "在 Antigravity App 中打开 Google Drive")

### Google Health Developer

Google

利用 Google 构建

通过 Google Health Developer MCP 服务器搜索和检索 developers.google.com/health 上的官方 Google Health API 文档。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-health-developer "在 Antigravity App 中打开 Google Health Developer")

[指南](https://antigravity.google/docs/build-with-google/#google-health-developer "在 Build with Google 中查看")

### Google Home Developer

Google

利用 Google 构建

通过 Google Home Developer MCP 服务器搜索 Google Home、Matter 和 OpenThread 官方文档，并查询 Cloud-to-cloud 用户反馈集成诊断信息。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google-home-developer "在 Antigravity App 中打开 Google Home Developer")

[指南](https://antigravity.google/docs/build-with-google/#google-home-developer "在 Build with Google 中查看")

### Google Maps Platform

Google

利用 Google 构建

Google Maps Platform API 的集成技能和工具

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/google_maps_platform "在 Antigravity App 中打开 Google Maps Platform")

[指南](https://antigravity.google/docs/build-with-google/#google-maps-platform "在 Build with Google 中查看")

### Google Sheets

Google

Google Workspace

读取、写入和格式化电子表格。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gsheets "在 Antigravity App 中打开 Google Sheets")

### Google Slides

Google

Google Workspace

读取、编辑和导出演示文稿。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gslides "在 Antigravity App 中打开 Google Slides")

### Looker

Google

利用 Google 构建

连接到你的托管 Looker MCP 服务器，探索数据、运行已保存的 Look、构建仪表板并验证 LookML。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/looker "在 Antigravity App 中打开 Looker")

[指南](https://antigravity.google/docs/build-with-google/#looker "在 Build with Google 中查看")

### Mass Spectrometry

Google

科学

用于串联质谱（MS/MS）分析的工具集，包括谱图预处理、GNPS 和 MoNA 谱库搜索、SIRIUS 分子式预测，以及 MetFrag 和 MAGMa 碎片……

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/mass-spectrometry "在 Antigravity App 中打开 Mass Spectrometry")

[指南](https://antigravity.google/docs/build-with-google/#science "在 Build with Google 中查看")

### Modern Web Guidance

Google

利用 Google 构建

让你的编程智能体随时掌握最新的 Web 最佳实践。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/modern-web-guidance-plugin "在 Antigravity App 中打开 Modern Web Guidance")

[指南](https://antigravity.google/docs/build-with-google/#modern-web-guidance "在 Build with Google 中查看")

### Robotics

Google

利用 Google 构建

适用于任意机器人的机器人技能：3D 感知、无碰撞运动规划、视觉伺服、机器人启动调试、sim2real、智能体迭代、MuJoCo 仿真、SimReady 3D 资产创作和物理……

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/robotics "在 Antigravity App 中打开 Robotics")

[指南](https://antigravity.google/docs/build-with-google/#robotics "在 Build with Google 中查看")

### Scientific Literature

Google

科学

搜索、综合和审阅科学文献、临床试验和预印本。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/scientific-literature "在 Antigravity App 中打开 Scientific Literature")

[指南](https://antigravity.google/docs/build-with-google/#science "在 Build with Google 中查看")

### Structural Biology

Google

科学

用于分析蛋白质序列、结构、功能、相互作用和通路的工具。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/structural-biology "在 Antigravity App 中打开 Structural Biology")

[指南](https://antigravity.google/docs/build-with-google/#science "在 Build with Google 中查看")

### Adspirer Marketing Analytics

合作伙伴

商业

只读营销分析：报告各广告平台、GA4 和 Search Console 的花费、转化、CPA 和 ROAS。它绝不会更改你的账户。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/adspirer-analytics "在 Antigravity App 中打开 Adspirer Marketing Analytics")

[文档](https://www.adspirer.com/ "文档 / 仓库")

### AI Puffer

合作伙伴

商业

用 AI 管理你的 WordPress 网站：创建草稿、更新 WooCommerce 产品、改进 SEO，并使用受支持的页面构建器。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/ai-puffer "在 Antigravity App 中打开 AI Puffer")

[文档](https://aipower.org/docs/ "文档 / 仓库")

### Aiven

合作伙伴

开发者工具

轻松部署托管的 PostgreSQL（pg）、Kafka、OpenSearch、Clickhouse 及其他数据库、流处理应用等。提供免费套餐，几分钟内即可启动运行。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/aiven "在 Antigravity App 中打开 Aiven")

[文档](https://aiven.io/ "文档 / 仓库")

### Any.do

合作伙伴

开发者工具

从你的智能体管理 Any.do 个人任务、工作区看板和分区、子任务、提醒以及已连接的日历事件。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/anydo "在 Antigravity App 中打开 Any.do")

[文档](https://www.any.do/ "文档 / 仓库")

### Arize AX

合作伙伴

开发者工具

从 Antigravity 查询 Arize AX 项目、追踪记录、数据集和实验，并提供用于追踪、评估和提示词优化的技能。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/arize-skills "在 Antigravity App 中打开 Arize AX")

[文档](https://arize.com/docs/api-clients/mcp/overview "文档 / 仓库")

### Atlassian Teamwork Graph CLI

合作伙伴

生产力与项目管理

Teamwork Graph CLI 是 Atlassian 面向智能体的界面，连接你的全部工作上下文：Jira 问题、Confluence 页面、Bitbucket PR，以及你已连接的第三方数据源。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/atlassian-twg-cli "在 Antigravity App 中打开 Atlassian Teamwork Graph CLI")

[文档](https://developer.atlassian.com/cloud/twg-cli/ "文档 / 仓库")

### Auth0

合作伙伴

开发者工具

为任意应用添加 Auth0 身份验证：登录、MFA、SSO、组织、RBAC、自定义域名和品牌标识。调试认证错误并从其他提供商迁移。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/auth0 "在 Antigravity App 中打开 Auth0")

[文档](https://auth0.com/docs/quickstart/agent-skills "文档 / 仓库")

### Base44

合作伙伴

开发者工具

构建和部署 Base44 全栈应用：CLI 项目管理、JavaScript/TypeScript SDK 开发以及生产环境故障排查技能。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/base44 "在 Antigravity App 中打开 Base44")

[文档](https://docs.base44.com/ "文档 / 仓库")

### Better Stack

合作伙伴

开发者工具

调查事故、查看谁在值班，并在 Better Stack 中查询日志、指标、追踪记录、错误和 RUM。构建仪表板并管理正常运行时间监控器。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/betterstack "在 Antigravity App 中打开 Better Stack")

[文档](https://betterstack.com/docs/getting-started/integrations/mcp/ "文档 / 仓库")

### Bigin

合作伙伴

商业

从 Antigravity 管理你的 Bigin CRM：查看销售管道、查找联系人和交易、记录通话、规划跟进并向客户发送邮件。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/zoho-bigin "在 Antigravity App 中打开 Bigin")

[文档](https://www.bigin.com/developer/docs/apis/v2/ "文档 / 仓库")

### Bird

合作伙伴

开发者工具

Bird 是 AI 智能体所使用的通信基础设施：电子邮件、SMS 和 WhatsApp Business，并提供投递时间戳或确切的失败原因。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/bird "在 Antigravity App 中打开 Bird")

[文档](https://bird.com/ "文档 / 仓库")

### BoardWise

合作伙伴

开发者工具

为面临许可委员会投诉、调查、CE 审计、截止日期及后续步骤的持证专业人士提供通用指导。不构成法律建议。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/boardwise "在 Antigravity App 中打开 BoardWise")

[文档](https://boardwise.online/mcp "文档 / 仓库")

### Browserbase

合作伙伴

开发者工具

为你的智能体提供真正的浏览器：在本地或 Browserbase 云端浏览器中导航、点击、输入、截图，并从任意网站提取数据。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/browse "在 Antigravity App 中打开 Browserbase")

[文档](https://docs.browserbase.com/ "文档 / 仓库")

### Canva

合作伙伴

设计、创意与媒体

使用 Canva MCP 服务器创建、编辑、审阅、调整尺寸并检查品牌规范 Canva 设计。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/canva "在 Antigravity App 中打开 Canva")

[文档](https://www.canva.com/developers/ "文档 / 仓库")

### Clerk

合作伙伴

商业

使用 Clerk 添加身份验证和用户管理。提供用于设置、框架、组织、计费、Webhooks 和测试的技能，以及 Clerk MCP 服务器。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/clerk "在 Antigravity App 中打开 Clerk")

[文档](https://clerk.com/docs "文档 / 仓库")

### ClickUp

合作伙伴

生产力与项目管理

将 Antigravity 连接到你的 ClickUp 工作区——无需切换上下文即可管理任务、记录时间并与团队协作。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/clickup "在 Antigravity App 中打开 ClickUp")

[文档](https://clickup.com/ "文档 / 仓库")

### Cloudflare

合作伙伴

云托管与部署

在 Cloudflare Workers、存储和 AI 上构建、部署和管理应用，通过一个 MCP 服务器提供平台技能和 Cloudflare API。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/cloudflare "在 Antigravity App 中打开 Cloudflare")

[文档](https://developers.cloudflare.com/ "文档 / 仓库")

### Cobrief

合作伙伴

开发者工具

搜索欧洲采购数据并管理你的投标流程。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/cobrief "在 Antigravity App 中打开 Cobrief")

[文档](https://cobrief.com/en/ "文档 / 仓库")

### CodeRabbit

合作伙伴

开发者工具

CodeRabbit 是智能体软件开发的治理与控制层，帮助开发者信任 AI 编写的代码。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/coderabbit "在 Antigravity App 中打开 CodeRabbit")

[文档](https://docs.coderabbit.ai/cli/antigravity "文档 / 仓库")

### comethru

合作伙伴

开发者工具

在相应角色权限内运行你的 comethru 工作区：活动、票务、来宾、派对、联系人、消息、会议、检票口、场地、推广人员和销售报告。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/comethru "在 Antigravity App 中打开 comethru")

[文档](https://www.comethru.app/connectors "文档 / 仓库")

### Context7

合作伙伴

开发者工具

获取最新文档。将特定版本的文档和代码示例从源仓库直接拉取到编程智能体的上下文中。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/context7 "在 Antigravity App 中打开 Context7")

[文档](https://context7.com/ "文档 / 仓库")

### CoreWeave Forge Agent Lens

合作伙伴

开发者工具

通过 CoreWeave Forge SDK 导出 Google Antigravity 的智能体、模型、工具和子智能体 span。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/forge-agent-lens "在 Antigravity App 中打开 CoreWeave Forge Agent Lens")

[文档](https://docs.coreweave.com/products/agent-lens/what-is-agent-lens "文档 / 仓库")

### Cortex AppSec

合作伙伴

开发者工具

由 Palo Alto Networks Cortex AppSec 提供支持的实时 SAST 护栏、供应链软件包风险增强，以及对智能体文件编辑的机密/SCA 扫描。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/cortex-appsec "在 Antigravity App 中打开 Cortex AppSec")

[文档](https://www.paloaltonetworks.com/cortex "文档 / 仓库")

### CourtListener

合作伙伴

商业

从 CourtListener 搜索美国判例法、联邦案卷与文件、法官和口头辩论，并验证法律引注。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/courtlistener "在 Antigravity App 中打开 CourtListener")

[文档](https://wiki.free.law/c/courtlistener/help/api/mcp "文档 / 仓库")

### Courtroom5

合作伙伴

商业

为没有律师而处理美国法院案件的人提供民事法律指导：评估案件、查找程序期限并获取后续步骤。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/courtroom5 "在 Antigravity App 中打开 Courtroom5")

[文档](https://courtroom5.com/ "文档 / 仓库")

### CrowdStrike Falcon

合作伙伴

开发者工具

使用 CrowdStrike 托管的官方 MCP 服务器在整个 Falcon 平台中工作：检测、案件、威胁情报、SIEM、主机、漏洞、云等。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/crowdstrike "在 Antigravity App 中打开 CrowdStrike Falcon")

[文档](https://developer.crowdstrike.com/falcon-mcp/overview/ "文档 / 仓库")

### Databricks

合作伙伴

商业

适用于 CLI、Apps、Lakebase、Model Serving、Lakeflow Jobs、Spark Declarative Pipelines、Declarative Automation Bundles（DABs）以及从经典计算到无服务器计算迁移的 Databricks 技能。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/databricks "在 Antigravity App 中打开 Databricks")

[文档](https://github.com/databricks/databricks-agent-skills "文档 / 仓库")

### Descrybe Legal Engine

合作伙伴

开发者工具

研究美国判例法、法规、规章和法院规则。查找权威依据、对照判决意见核查引文，并查看后续法院如何引用某个案例。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/descrybe-legal-engine "在 Antigravity App 中打开 Descrybe Legal Engine")

[文档](https://descrybe.com/user-guide/open-connector "文档 / 仓库")

### DirectCase Legal Search

合作伙伴

商业

面向律师的国家及欧盟法律研究：立法、判例法和监管决定，每条结果都附有来源链接。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/directcase-legal-search "在 Antigravity App 中打开 DirectCase Legal Search")

[文档](https://www.directcase.ai/gb/en/docs/mcp/ "文档 / 仓库")

### Docusign

合作伙伴

生产力与项目管理

使用面向认证、基于模板的签署、信封状态和故障排查的开发者技能，构建、测试和调试 Docusign 集成。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/docusign "在 Antigravity App 中打开 Docusign")

[文档](https://developers.docusign.com/ "文档 / 仓库")

### Dropbox

合作伙伴

生产力与项目管理

将 Antigravity 连接到 Dropbox，搜索、检查、汇总、分享、收集上传文件、整理文件夹并清理文件，写入操作需确认。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/dropbox "在 Antigravity App 中打开 Dropbox")

[文档](https://www.dropbox.com/ "文档 / 仓库")

### Dynatrace

合作伙伴

开发者工具

使用真实的 Dynatrace 数据调查生产问题：借助技能和 MCP 服务器查看问题与根因、日志、指标、追踪记录和漏洞。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/dynatrace "在 Antigravity App 中打开 Dynatrace")

[文档](https://www.dynatrace.com/ "文档 / 仓库")

### Endor Labs Agent Kit

合作伙伴

开发者工具

打包好的工作流，涵盖 SCA 修复、AI SAST 分诊、CI/CD 态势、恶意软件响应、发现项审阅、Endor Labs 设置等。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/endor-labs-agent-kit "在 Antigravity App 中打开 Endor Labs Agent Kit")

[文档](https://github.com/endorlabs/ai-plugins "文档 / 仓库")

### Exabeam Agentic SOC

合作伙伴

开发者工具

端到端分诊 Exabeam New-Scale 告警和案件：收集证据、映射 MITRE、得出结论，并在审批步骤之后进行记录。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/soc "在 Antigravity App 中打开 Exabeam Agentic SOC")

### Expo

合作伙伴

开发者工具

使用 Expo 和 React Native 开发、验证、部署和监控移动应用，涵盖 Expo 文档、EAS 构建、TestFlight 和应用商店。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/expo "在 Antigravity App 中打开 Expo")

[文档](https://docs.expo.dev/skills/ "文档 / 仓库")

### Firecrawl

合作伙伴

开发者工具

搜索并访问更多数据。搜索网页，将任意页面抓取为干净的 Markdown 或结构化数据，并通过托管的 Firecrawl MCP 与实时页面交互。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/firecrawl "在 Antigravity App 中打开 Firecrawl")

[文档](https://docs.firecrawl.dev/quickstarts/antigravity "文档 / 仓库")

### Grafana Cloud

合作伙伴

开发者工具

通过托管的 MCP 服务器查询 Grafana Cloud 的指标、日志、追踪记录和性能剖析（profile），管理仪表板、告警和事故，并向 Grafana Assistant 提问。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/grafana-cloud-mcp "在 Antigravity App 中打开 Grafana Cloud")

[文档](https://github.com/grafana/ai-marketplace/tree/main/plugins/grafana-cloud-mcp "文档 / 仓库")

### Granola

合作伙伴

生产力与项目管理

会议专用的 AI 记事本。连接到你的会议历史，利用对话上下文完成工作。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/granola "在 Antigravity App 中打开 Granola")

[文档](https://granola.ai/ "文档 / 仓库")

### Harness

合作伙伴

开发者工具

使用已连接的工具和可复用的工作流技能，构建和调试流水线、管理部署、调查安全发现项，并操作 Harness。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/harness-antigravity "在 Antigravity App 中打开 Harness")

[文档](https://developer.harness.io/ "文档 / 仓库")

### Harvey

合作伙伴

生产力与项目管理

将 Harvey 的法律 AI 连接到 Antigravity，用于通用法律问答、Vault 项目文档分析和专业知识源研究。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/harvey "在 Antigravity App 中打开 Harvey")

[文档](https://developers.harvey.ai/guides/harvey_mcp "文档 / 仓库")

### Ideals

合作伙伴

商业

处理你的 Ideals 虚拟数据室：查找和阅读文档，管理数据室、文件夹、用户和权限，并处理尽职调查问答。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/ideals "在 Antigravity App 中打开 Ideals")

[文档](https://github.com/ideals-vdr/ideals-mcp-plugins/tree/main/antigravity "文档 / 仓库")

### incident.io

合作伙伴

开发者工具

响应和调查事故，管理值班表与上报流程，并编写 runbook 和技能。捆绑官方 incident.io MCP 服务器。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/incident-io "在 Antigravity App 中打开 incident.io")

[文档](https://incident.io/ "文档 / 仓库")

### Intercom

合作伙伴

商业

搜索 Intercom 对话、联系人和公司，发现支持趋势，并通过安全的身份验证安装 Intercom Messenger。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/intercom "在 Antigravity App 中打开 Intercom")

[文档](https://developers.intercom.com/ "文档 / 仓库")

### invideo

合作伙伴

设计、创意与媒体

将你的智能体连接到 invideo 的 AI 原生视频编辑器。它会在真正的时间线上裁剪、调色和混音，而你可以看到每一次更改的落地。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/invideo "在 Antigravity App 中打开 invideo")

[文档](https://docs.invideo.io/start/antigravity "文档 / 仓库")

### Keenable

合作伙伴

开发者工具

使用 Keenable 搜索网页并将任意页面读取为干净的 Markdown，这是一个为 AI 智能体打造的搜索引擎。无需密钥：无需注册或 API 密钥。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/keenable "在 Antigravity App 中打开 Keenable")

[文档](https://keenable.ai/ "文档 / 仓库")

### Keenable SELECT

合作伙伴

开发者工具

向实时网页提一个问题，得到一张表格。Keenable SELECT 会在一次调用中运行多次搜索、读取页面并提取你需要的字段。需要使用 Keenable 账户登录。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/keenable-select "在 Antigravity App 中打开 Keenable SELECT")

[文档](https://docs.keenable.ai/select "文档 / 仓库")

### Kling AI

合作伙伴

设计、创意与媒体

使用 Kling Image 4.0 创建和编辑图像，生成支持 HDR 设置的 Kling 4.0 和 Flash 视频，复用 Elements，并跟踪任务。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/kling-ai "在 Antigravity App 中打开 Kling AI")

[文档](https://kling.ai/ "文档 / 仓库")

### Lawve

合作伙伴

商业

直接在 Antigravity 中使用从业者分享的法律方法和指导。发现法律智能体技能，并应用其作者的方法论。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/lawve "在 Antigravity App 中打开 Lawve")

[文档](https://lawve.ai/mcp "文档 / 仓库")

### Leapwork Play

合作伙伴

开发者工具

直接从 Antigravity 创建、运行和调试 Leapwork Play 测试与运行列表，构建智能体，并将工作交给 Play 的 AI 工作流。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/leapwork-play "在 Antigravity App 中打开 Leapwork Play")

[文档](https://leapwork.ai/ "文档 / 仓库")

### Legal Data Hunter

合作伙伴

商业

通过 Legal Data Hunter MCP 在 230 多个司法管辖区搜索和解析原始法律来源：立法、判例法和引文。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/legal-data-hunter "在 Antigravity App 中打开 Legal Data Hunter")

[文档](https://legaldatahunter.com/ "文档 / 仓库")

### LegalQuants

合作伙伴

商业

搜索 LegalQuants 成员在法律 AI 方面的知识：社区讨论、精选笔记以及你的成员资料。使用你的 LegalQuants 账户登录。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/legalquants "在 Antigravity App 中打开 LegalQuants")

[文档](https://www.legalquants.com/ "文档 / 仓库")

### Levels.fyi

合作伙伴

商业

薪资、工作与职业建议。Levels.fyi 是你的职业伙伴，确保你获得公平的薪酬并找到喜爱的工作。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/levels-fyi "在 Antigravity App 中打开 Levels.fyi")

[文档](https://www.levels.fyi/?from=antigravity_plugin "文档 / 仓库")

### Meshy

合作伙伴

开发者工具

使用 Meshy 从文本或图像生成 3D 模型，然后为其贴图并下载可直接用于游戏的 GLB、FBX、OBJ 和 USDZ 文件，使用你的 Meshy 额度。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/meshy "在 Antigravity App 中打开 Meshy")

[文档](https://docs.meshy.ai/en/api/ai "文档 / 仓库")

### Midpage Legal Research

合作伙伴

商业

研究美国判例法、法规和规章，以及联邦和州法院的实时案卷。需要 Midpage 账户。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/midpage "在 Antigravity App 中打开 Midpage Legal Research")

[文档](https://www.midpage.ai/ "文档 / 仓库")

### Mobbin

合作伙伴

设计、创意与媒体

为你的 AI 智能体提供 600,000 多个真实应用界面，以及使用它们的技能。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/mobbin "在 Antigravity App 中打开 Mobbin")

[文档](https://mobbin.com/mcp "文档 / 仓库")

### monday.com

合作伙伴

生产力与项目管理

从 Antigravity 在 monday.com 中规划并跟踪工作：创建、更新和分配条目，编写文档，并构建把请求转为条目的表单。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/monday "在 Antigravity App 中打开 monday.com")

[文档](https://monday.com/w/mcp "文档 / 仓库")

### MongoDB Atlas (Managed MCP)

合作伙伴

开发者工具

MongoDB Atlas 的官方 Antigravity 插件（托管 MCP 服务器 + 技能）。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/mongodb-atlas "在 Antigravity App 中打开 MongoDB Atlas (Managed MCP)")

### mumo

合作伙伴

设计、创意与媒体

将 Claude、GPT、Kimi 等带入 Antigravity。运行带跨模型反应的多种模型讨论组，或向某个模型征求第二意见。仅限美国和加拿大。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/mumo "在 Antigravity App 中打开 mumo")

[文档](https://mumo.chat/install/antigravity "文档 / 仓库")

### n8n

合作伙伴

开发者工具

通过你的实例 MCP 服务器构建、测试和管理 n8n 工作流与智能体。使用官方技能进行节点设置、凭据管理和调试。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/n8n-skills "在 Antigravity App 中打开 n8n")

[文档](https://github.com/n8n-io/skills "文档 / 仓库")

### Neo4j

合作伙伴

开发者工具

Neo4j 图数据库的智能体技能——编写 Cypher 查询、设计图模型、使用驱动、运行导入、构建 GraphRAG 流水线、运行 GDS 算法，以及管理 Aura 实例。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/neo4j "在 Antigravity App 中打开 Neo4j")

[文档](https://neo4j.com/ "文档 / 仓库")

### Netlify

合作伙伴

云托管与部署

在 Netlify 上构建和部署：函数、边缘函数、blobs、数据库、身份、表单、图像 CDN、缓存和 AI Gateway，以及 Netlify MCP 服务器。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/netlify "在 Antigravity App 中打开 Netlify")

[文档](https://docs.netlify.com/ "文档 / 仓库")

### Obsidian

合作伙伴

开发者工具

使用 Obsidian CLI 和技能处理本地 Obsidian 仓库，涵盖 Markdown、Bases、Canvas、Sync 和 Publish、网页提取以及模板。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/obsidian "在 Antigravity App 中打开 Obsidian")

[文档](https://obsidian.md/help/skills "文档 / 仓库")

### Orca Security

合作伙伴

开发者工具

直接从 IDE 调查云风险：查询 Orca 的告警、资产、攻击路径、CVE 和合规态势，并使用 Orca 的 MCP 服务器分诊发现项。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/orca-security "在 Antigravity App 中打开 Orca Security")

[文档](https://orca.security/mcp-server/ "文档 / 仓库")

### PandaDoc

合作伙伴

生产力与项目管理

创建并发送用于电子签名的提案、报价单和合同。跟踪签署进度，并识别需要跟进的文档。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/pandadoc "在 Antigravity App 中打开 PandaDoc")

[文档](https://developers.pandadoc.com/docs/how-to-use-the-pandadoc-mcp-server "文档 / 仓库")

### Parallel

合作伙伴

开发者工具

使用 Parallel 的托管 MCP 服务器搜索实时网页并获取页面内容。免费访问，无需 Parallel 账户、API 密钥或 Parallel CLI。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/parallel "在 Antigravity App 中打开 Parallel")

[文档](https://docs.parallel.ai/integrations/mcp/quickstart "文档 / 仓库")

### Passim AI

合作伙伴

商业

美国移民法研究：已公布和未公布的 BIA/AAO 及联邦案例、INA/CFR、USCIS 政策、引证有效性和签证公告。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/passim "在 Antigravity App 中打开 Passim AI")

[文档](https://passimai.com/ "文档 / 仓库")

### PingOne

合作伙伴

开发者工具

PingOne 多租户的智能体插件。包含技能和一个远程 MCP 服务器，让 AI 智能体可以配置和监控你的 PingOne 环境。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/ping-identity-pingone "在 Antigravity App 中打开 PingOne")

[文档](https://developer.pingidentity.com/ "文档 / 仓库")

### PolicyMate

合作伙伴

开发者工具

搜索立法、规章、听证会和文字记录，并阅读你的 PolicyMate 动态、每日简报和即将举行的活动。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/policymate "在 Antigravity App 中打开 PolicyMate")

[文档](https://policymate.io/ "文档 / 仓库")

### Postman

合作伙伴

开发者工具

为 Antigravity 配备专门的 Postman 技能，覆盖完整的 API 生命周期。通过面向智能体、以文件系统优先的工作流来发现、设计、测试、文档化、模拟、监控和改进 API。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/postman "在 Antigravity App 中打开 Postman")

[文档](https://github.com/postmanlabs/postman-plugin "文档 / 仓库")

### Qodo

合作伙伴

开发者工具

直接从 Antigravity 设置 Qodo、探索代码和仓库历史、审阅本地改动，并解决拉取请求中的发现项。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/qodo "在 Antigravity App 中打开 Qodo")

[文档](https://www.qodo.ai/ "文档 / 仓库")

### Railway

合作伙伴

云托管与部署

借助 Railway 的智能体技能和托管 MCP 服务器，从 Antigravity 在 Railway 上部署、配置、监控和排查应用、数据库及基础设施问题。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/railway "在 Antigravity App 中打开 Railway")

[文档](https://docs.railway.com/agents "文档 / 仓库")

### Remote Desktop Commander

合作伙伴

开发者工具

通过 Desktop Commander 的托管远程 MCP 服务器，从 Antigravity 使用你自己电脑上的文件、终端和进程。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/remote-desktop-commander "在 Antigravity App 中打开 Remote Desktop Commander")

[文档](https://mcp.desktopcommander.app/ "文档 / 仓库")

### Res Ipsa

合作伙伴

商业

研究和记录新西兰判例法与立法、阅读判决文本，并搜索具有说服力的英格兰和威尔士判例。需要 Res Ipsa 账户。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/res-ipsa "在 Antigravity App 中打开 Res Ipsa")

[文档](https://app.resipsa.ai/docs/connector "文档 / 仓库")

### Scandit SDK

合作伙伴

开发者工具

用于集成 Scandit Data Capture SDK 的技能：产品选择、条码扫描、ID 采集和智能标签采集的文档与实现指南。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/scandit-sdk "在 Antigravity App 中打开 Scandit SDK")

[文档](https://docs.scandit.com/ "文档 / 仓库")

### Scriptivox

合作伙伴

开发者工具

以 119 种语言转录会议、访谈、播客和视频，然后根据转录稿撰写会议纪要、节目说明和字幕。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/scriptivox "在 Antigravity App 中打开 Scriptivox")

[文档](https://www.scriptivox.com/docs/mcp "文档 / 仓库")

### Semrush

合作伙伴

商业

基于实时 Semrush 数据的 SEO 工作流：关键词研究、站点审计、反向链接、竞争对手、流量和市场分析、PPC 以及 AI 品牌可见度。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/semrush "在 Antigravity App 中打开 Semrush")

[文档](https://developer.semrush.com/api/v4/introduction/semrush-mcp/ "文档 / 仓库")

### SentinelOne Purple AI

合作伙伴

开发者工具

通过自托管的只读 Purple AI MCP 服务器，从 Antigravity 查询你的 SentinelOne Singularity Console。需要处于活跃状态的 Console 部署、你的 Console URL 和 API 令牌。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/sentinelone-purple-mcp "在 Antigravity App 中打开 SentinelOne Purple AI")

[文档](https://github.com/Sentinel-One/purple-mcp "文档 / 仓库")

### Sentry

合作伙伴

开发者工具

使用专家技能和来自 Sentry 项目的实时上下文，设置 Sentry 监控、调查生产错误，并配置告警和发布。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/sentry "在 Antigravity App 中打开 Sentry")

[文档](https://sentry.io/ "文档 / 仓库")

### Sinch

合作伙伴

开发者工具

用于 Sinch 的 Antigravity CLI 插件：Conversation API（SMS、RCS、WhatsApp）、语音、验证、传真、号码、10DLC、电子邮件（Mailgun、Mailjet）等

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/sinch "在 Antigravity App 中打开 Sinch")

[文档](https://sinch.com/ "文档 / 仓库")

### Smarter Drafter

合作伙伴

商业

通过自然对话起草客户可用的法律文件。每份文件都根据你的事务所在 Smarter Drafter 中批准的范本确定性地生成。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/smarter-drafter "在 Antigravity App 中打开 Smarter Drafter")

[文档](https://developers.smarterdrafter.com/reference/mcp-server "文档 / 仓库")

### Solve Intelligence (EU)

合作伙伴

开发者工具

使用 Solve Intelligence 搜索专利公开文本和非专利文献、检查专利状态，并查阅专利法和标准。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/solve-eu "在 Antigravity App 中打开 Solve Intelligence (EU)")

[文档](https://www.solveintelligence.com/ "文档 / 仓库")

### Solve Intelligence (US)

合作伙伴

开发者工具

使用 Solve Intelligence 搜索专利公开文本和非专利文献、检查专利状态，并查阅专利法和标准。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/solve-us "在 Antigravity App 中打开 Solve Intelligence (US)")

[文档](https://www.solveintelligence.com/ "文档 / 仓库")

### SonarQube

合作伙伴

开发者工具

SonarQube 是数百万开发者使用的 AI 代码质量与安全验证平台，用于发现 bug、漏洞和泄露的机密。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/sonarqube "在 Antigravity App 中打开 SonarQube")

[文档](https://www.sonarsource.com/ "文档 / 仓库")

### Spacefast

合作伙伴

云托管与部署

把想法变成可分享的网站、仪表板、报告或小型 Web 工具。在聊天中构建或带入你自己的作品，并用 Spacefast 发布。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/spacefast "在 Antigravity App 中打开 Spacefast")

[文档](https://spacefast.com/ "文档 / 仓库")

### Subframe

合作伙伴

设计、创意与媒体

在 Subframe 中设计页面、组件和代码片段，这是一个基于 HTML 和 CSS 的视觉设计工具。从真实网站中寻找灵感，并管理你的主题和令牌（token）。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/subframe "在 Antigravity App 中打开 Subframe")

[文档](https://subframe.com/ "文档 / 仓库")

### Supabase

合作伙伴

开发者工具

Supabase 的官方 Antigravity 插件，提供 Supabase 技能和 MCP 访问，用于项目管理、数据库工作、身份验证、存储和 Postgres 最佳实践。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/supabase "在 Antigravity App 中打开 Supabase")

[文档](https://supabase.com/ "文档 / 仓库")

### Superpowers

合作伙伴

开发者工具

让你的编程智能体成为更好的工程师

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/superpowers "在 Antigravity App 中打开 Superpowers")

[文档](https://github.com/obra/superpowers "文档 / 仓库")

### Syntheia

合作伙伴

商业

在你的合同中提问，并获取引用条款文本的回答，查找规定条款，以及在你的 Syntheia 工作区中对文档做红线修改。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/syntheia "在 Antigravity App 中打开 Syntheia")

[文档](https://syntheia.io/ "文档 / 仓库")

### Tavily

合作伙伴

开发者工具

通过 Tavily 的托管 MCP 服务器和技能，为 Antigravity 提供网页搜索、内容提取、网站抓取、URL 发现和深度研究。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/tavily "在 Antigravity App 中打开 Tavily")

[文档](https://docs.tavily.com/ "文档 / 仓库")

### TestMu AI

合作伙伴

开发者工具

在 TestMu AI 云上运行、调试和分诊测试，另外还有用于浏览器和移动测试自动化的 Kane CLI，以及用于测试 AI 智能体的 Rook CLI。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/testmu-ai "在 Antigravity App 中打开 TestMu AI")

[文档](https://www.testmuai.com/mcp/ "文档 / 仓库")

### Tolstoy

合作伙伴

设计、创意与媒体

使用 Tolstoy 从商店的产品创建图像和视频，管理媒体库并查看商店分析数据。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/tolstoy "在 Antigravity App 中打开 Tolstoy")

[文档](https://www.gotolstoy.com/mcp "文档 / 仓库")

### Trellis Law

合作伙伴

商业

直接访问美国州初审法院系统，对案件、判决、法官、律师、动议、诉讼趋势等开展法律研究与洞察——全部以可信的……

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/trellis-law "在 Antigravity App 中打开 Trellis Law")

[文档](https://trellis.law/ "文档 / 仓库")

### Trello

合作伙伴

生产力与项目管理

Trello 的官方插件，包含 Trello MCP 服务器以及用于看板、列表、卡片、检查清单、Inbox 和 Planner 的技能。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/trello "在 Antigravity App 中打开 Trello")

[文档](https://trello.com/mcp "文档 / 仓库")

### Tripo 3D

合作伙伴

开发者工具

通过 Tripo API 从文本或图像生成和编辑 3D 模型，包括贴图、分割、绑定和动画，适用于游戏、应用和 3D 打印。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/tripo-3d "在 Antigravity App 中打开 Tripo 3D")

[文档](https://developers.tripo3d.ai/en "文档 / 仓库")

### Unity

合作伙伴

开发者工具

Unity 的官方 Antigravity 插件，包含精选的游戏开发、变现和性能优化技能。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/unity "在 Antigravity App 中打开 Unity")

[文档](https://unity.com/ "文档 / 仓库")

### Vasara

合作伙伴

商业

可靠的波兰、立陶宛和欧盟法律来源——法律法规和法院裁决，包括 ECJ 裁决，以及 ECHR 判例法。每条结果都有一个你的智能体可以引用的链接。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/vasara "在 Antigravity App 中打开 Vasara")

[文档](https://vasara.ai/ "文档 / 仓库")

### VirusTotal

合作伙伴

开发者工具

使用 VirusTotal 威胁情报、分析以及提交结果恢复功能调查文件、URL、域名和 IP 地址。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/virustotal "在 Antigravity App 中打开 VirusTotal")

### Whenever

合作伙伴

开发者工具

从 Antigravity 构建和管理 Whenever 工作流自动化：编写并保存工作流、将其开启，并读取以往运行的结果。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/whenever "在 Antigravity App 中打开 Whenever")

[文档](https://www.whenever.dev/ "文档 / 仓库")

### Why Won't AI

合作伙伴

商业

查看 GPTBot、ClaudeBot、PerplexityBot 和其他 AI 爬虫能从网站获取什么。提供用于 robots.txt 检查、AI 可见度扫描和智能体目录收录的技能与远程 MCP 服务器。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/whywontai "在 Antigravity App 中打开 Why Won't AI")

[文档](https://whywontai.com/mcp-server "文档 / 仓库")

### Wispr Flow

合作伙伴

商业

搜索并阅读你的 Wispr Flow 会议记录、转录稿、草稿本笔记和日历事件。仅对你自己账户的只读访问。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/wispr-flow "在 Antigravity App 中打开 Wispr Flow")

[文档](https://wisprflow.ai/ "文档 / 仓库")

### Wix

合作伙伴

云托管与部署

使用 Wix CLI 技能和官方 Wix MCP 服务器，构建 Wix 应用和无头（headless）站点，并管理 Wix 商店、预订、CMS 等。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/wix "在 Antigravity App 中打开 Wix")

[文档](https://dev.wix.com/docs/api-reference/articles/ai-tools/about-wix-skills "文档 / 仓库")

### Wixel

合作伙伴

设计、创意与媒体

使用 Wixel（Wix 旗下的 AI 设计工作室）创建图像、标志、幻灯片、视频、广告、游戏美术和文档，无需离开编辑器。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/wixel "在 Antigravity App 中打开 Wixel")

[文档](https://www.wix.com/wixel/explore/mcp "文档 / 仓库")

### WordPress

合作伙伴

云托管与部署

构建、发布和管理 WordPress.com 及连接 Jetpack 的站点。起草文章、编辑区块、查看流量统计、审核评论并管理插件。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/wordpress "在 Antigravity App 中打开 WordPress")

[文档](https://wordpress.com/ "文档 / 仓库")

### Zapier

合作伙伴

商业

在 10,000+ 应用中自动化工作流。运行一次性操作，或为 YouTube、Instagram、Gmail、Facebook Pages、LinkedIn、Slack、Pinterest 构建自动化。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/zapier "在 Antigravity App 中打开 Zapier")

[文档](https://docs.zapier.com/mcp/home "文档 / 仓库")

### Zoho Books

合作伙伴

商业

从 Antigravity 运行 Zoho Books：开票、账单、银行、日记账、项目、物料、税务、自定义和自动化。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/zohobooks-antigravity "在 Antigravity App 中打开 Zoho Books")

[文档](https://www.zoho.com/books/ "文档 / 仓库")

### Zoho CRM

合作伙伴

商业

基于 Zoho CRM v8 构建：REST API、Deluge 函数、ClientScript、widgets、COQL 和连接，并通过你的 Zoho MCP 服务器访问实时 CRM 数据。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/zoho-crm-plugin "在 Antigravity App 中打开 Zoho CRM")

[文档](https://github.com/zoho/crm-skills "文档 / 仓库")

### Zoho Desk

合作伙伴

商业

适用于 Antigravity 的 Zoho Desk 插件。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/zoho-desk-antigravity "在 Antigravity App 中打开 Zoho Desk")

[文档](https://www.zoho.com/desk/ "文档 / 仓库")

### Zoho Projects

合作伙伴

商业

将 Zoho Projects 连接到 Antigravity，把任务和问题变为可工作的代码。在开发过程中访问项目上下文、调查 bug 并更新工作项。

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/zoho-projects "在 Antigravity App 中打开 Zoho Projects")

[文档](https://www.zoho.com/projects/ "文档 / 仓库")

* * *

## 使用已安装的插件

插件安装并启用后，其捆绑的能力会自动在你的工作区中可用：

| 组件 | 在工作流中的使用方法 |
| --- | --- |
| **入门提示词（Starter prompts）** | 在 Antigravity App 中（**Customizations > Installed**），打开插件的详情视图，点击任意**建议提示词标签（suggested prompt chip）**即可立即开始一个引导式任务。 |
| **[技能（Skills）](https://antigravity.google/docs/skills)** | 用自然语言请求任务——Antigravity 会使用渐进式披露（progressive disclosure）按需加载相关的插件技能——或在聊天中使用 `/<skill-name>` 显式调用技能。 |
| **[MCP 服务器（MCP servers）](https://antigravity.google/docs/mcp)** | 让智能体查询或操作已连接的服务（例如 Jira、Figma、Datadog、Stripe 或 Firebase）。绑定（bundled）的 MCP 工具（命名空间为 `<plugin-name>_<server-name>`）在插件启用期间自动可用。 |
| **[自定义智能体与子智能体（Custom agents & subagents）](https://antigravity.google/docs/subagents)** | 主智能体会自动将专业任务（例如安全审查或可访问性审计）委派给捆绑的子智能体。你也可以直接运行插件的自定义智能体作为主会话智能体：在 App 中通过智能体选择器，在 CLI 中通过 `/agents`，或在终端中通过 `agy --agent <agent-name>`（运行 `agy agents` 可列出所有可用智能体）。 |
| **[规则（Rules）](https://antigravity.google/docs/rules)与[钩子（Hooks）](https://antigravity.google/docs/hooks)** | 在插件启用期间自动在后台运行——无需手动调用即可执行编码规范、SDK 标准以及工具调用前后的策略检查。 |

* * *

## 后续步骤

探索相关文档和指南：

* **[插件（Plugins）](https://antigravity.google/docs/plugins)**：了解如何在 Antigravity App、Antigravity CLI 和 Antigravity IDE 中配置、使用和管理已安装的插件。
* **[构建插件（Build plugins）](https://antigravity.google/docs/build-plugins)**：编写 `plugin.json` 清单，捆绑技能、MCP 服务器、自定义智能体、规则和钩子，并使用 `agy plugin validate` 在本地验证插件。
* **[将你的插件上架到插件市场（Get your plugin in the marketplace）](https://forms.gle/2EX5RFYPoJe1UgxR9)**：填写这份意向表，将经验证的插件提交到 Antigravity 插件市场。
* **[利用 Google 构建（Build with Google）](https://antigravity.google/docs/build-with-google)**：探索面向 Firebase、Android、Flutter、Chrome DevTools、BigQuery 等的精选 Google 插件。
* **[CLI 参考（CLI reference）](https://antigravity.google/docs/cli/reference)**：查看 Antigravity CLI 中的所有斜杠命令和键盘快捷键。
