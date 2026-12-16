---
title: "Antigravity 推出 Looker 插件：通过托管 MCP 与 OAuth 连接"
linkTitle: "Looker 插件正式可用"
date: 2026-12-11
originalTitle: "Build and query Looker from Antigravity with new plugin"
sourceUrl: "https://cloud.google.com/blog/products/business-intelligence/build-and-query-looker-from-antigravity-with-new-plugin"
altUrls: []
author: "Mike DeAngelo, Minhaz Kazi"
publisher: "Google Cloud Blog"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首作者栏与推广块、页尾分类与相关文章，以及嵌入代码块残留的 Loading 和重复图片，图片下载到 `images/`。原文存为 original.md。

**内容摘要**：Google Cloud 宣布 Looker 插件已在 Antigravity Marketplace 正式可用。此前将智能体接入 Looker 需要在本地运行 MCP 服务器二进制、配置凭据、克隆 looker-skills 仓库并手动维护更新。新插件通过浏览器 OAuth 连接 Looker 托管 MCP 服务器并捆绑开源 looker-skills 技能，无需安装本地服务器。插件覆盖探索受治理数据、构建仪表盘、编写与校验 LookML、优化查询性能以及检查实例健康状况等工作流。

**保留理由**：官方说明了插件从本地 MCP 二进制和静态凭据迁移到托管 MCP 端点与 OAuth 的方案，并给出管理员启用 MCP 工具、注册 OAuth 客户端及安装插件的完整步骤。

---

用新插件从 Antigravity 构建和查询 Looker

许多数据团队希望使用 AI 智能体来回答业务问题、构建仪表盘和维护 LookML 项目。若不连接 Looker 的语义层，智能体只能猜测表结构并直接对仓库编写原始 SQL。这种方式绕过了受治理的 LookML 指标、连接和行级访问控制。两个询问同一指标的提示词很容易返回两个不同的数字。

将智能体连接到 Looker 解决了治理问题，但要在每个用户的机器上进行设置仍然太麻烦。此前，将智能体接入 Looker 需要四个单独的手动步骤：

1. 下载并在你的机器上运行本地 MCP 服务器二进制文件。
2. 在本地配置文件中配置 Looker 凭据（通常是静态 API Client ID 和 Client Secret）。
3. 克隆 looker-skills 仓库并在本地智能体配置中注册技能路径。
4. 随着新工具和技能发布，手动保持本地二进制和技能文件更新。

Looker 插件现已在 Antigravity Marketplace 正式可用。只需一次安装，插件就会通过基于浏览器的 OAuth 将 Antigravity 连接到你的托管 [Looker MCP 服务器](https://cloud.google.com/looker/docs/mcp)，并从开源 [looker-skills](https://github.com/looker-open-source/looker-skills) 仓库加载专用的 Looker 技能（skills）。

### **通过托管 MCP 和 OAuth 实现零二进制设置**

Looker 插件通过结合 Looker 与 Antigravity 的三项能力，消除了本地设置和凭据管理的开销。

首先，Looker 托管实例现在在 https://<your-looker-domain>/mcp 提供一个托管 MCP 服务器端点。由于 MCP 服务器直接通过 HTTPS 在 Looker 实例上运行，因此你的笔记本电脑上无需安装和维护本地服务器二进制。

其次，插件使用基于浏览器的 OAuth 而非静态 API 密钥。用户在浏览器中使用自己的 Looker 凭据进行身份验证，每个查询或 LookML 操作都在其现有的 Looker 角色和权限下执行。

第三，插件将来自开源 looker-skills 仓库的兼容 MCP 的技能与 MCP 服务器配置捆绑在一起。MCP 工具模式会告诉智能体 API 调用接受哪些参数，例如 query 或 update\_project\_file。捆绑的技能教会智能体如何协同使用这些工具：如何组织 LookML 视图和 explores，何时使用 refinements 而不是扩展视图，如何在提交和在 Looker 中部署更改之前先在开发模式（dev mode）中验证模型，以及如何诊断慢查询。

### **使用 Looker 插件可以做什么**

一旦插件启用并已针对你的 Looker 实例完成身份验证，Antigravity 会结合 [Looker MCP 服务器工具](https://cloud.google.com/looker/docs/admin-panel-platform-mcp)与捆绑的领域技能来处理五个核心工作流：

1. 通过发现模型、explores、维度、度量、过滤器和参数来探索受治理的数据，然后查询语义模型，而不是编写未经验证的 SQL。
2. 通过执行已保存的 Looks、创建新的 Looks，以及组装或更新仪表盘和仪表盘过滤器，运行和构建用户定义的内容。
3. 通过切换到开发模式、检查和编辑项目文件、验证模型以及运行 LookML 数据测试，编写并验证 LookML。
4. 使用捆绑的 looker-performance-optimizer 技能调整查询和 LookML 性能，审计慢 explores、连接关系、缓存策略、datagroups 和持久派生表（PDT）。
5. 通过运行内置 MCP 诊断来检查实例健康，包括 pulse 检查、使用情况分析和未使用内容清理。

例如，你可以让 Antigravity：

- 「列出我的 Looker 实例中可用的模型和 explores，然后显示过去两个季度按地区划分的月度收入。」
- 「切换到开发模式，在 orders 视图中添加毛利率度量，并在提交前验证 LookML 项目。」
- 「分析为什么高管销售仪表盘很慢，并建议为底层 explore 更新缓存 datagroup 或 PDT。」

### **配置 OAuth 并安装插件**

将你的 Looker 实例连接到 Antigravity 需要三个步骤：由 Looker 管理员完成的两个一次性任务（启用托管 MCP 工具和注册 OAuth 客户端），随后在 Antigravity 中安装插件。

首先，在你的实例上启用托管 MCP 工具。默认情况下，Looker 托管 MCP 服务器上的所有工具均被禁用。在 Looker **Admin** 面板中，前往 **Platform > MCP** 并启用你希望 Antigravity 用户访问的工具（参见 [MCP 管理设置指南](https://cloud.google.com/looker/docs/admin-panel-platform-mcp)）。

其次，如果你的 Looker 实例尚未将 Antigravity 注册为 OAuth 客户端应用，Looker 管理员可以使用 Looker API Explorer 进行注册：

1. 在你的 Looker 实例中，打开 **Admin > API > Use API Explorer**（或导航到 `https://<your-looker-domain>/extensions/marketplace_extension_api_explorer::api-explorer/4.0/methods/Auth/register_oauth_client_app`）。
2. 选择 `register_oauth_client_app`（`POST /api/4.0/oauth_client_apps/{client_guid}`）的 **Run It** 标签页。
3. 在 `client_guid` 字段中输入 `antigravity`，将以下 JSON 负载粘贴到 body 字段，勾选确认框，然后点击 Run：

```json
{
"redirect\_uri": "https://antigravity.google/oauth-callback",
"display\_name": "antigravity",
"description": "antigravity",
"enabled": true
}
```

一旦 OAuth 客户端在你的实例上注册，任何已授权的 Looker 用户都可以在 Antigravity 中安装该插件：

1. 打开 Antigravity 并导航到 **Customizations > Plugins**（或在 CLI 中运行 `/plugin`）。
2. 在 Agent Marketplace 中搜索 **Looker** 并点击 **Add**。
3. 当提示输入 **Looker Instance FQDN** 时，输入你的 Looker 实例的完全限定域名（例如 `mycompany.cloud.looker.com`，不带 `https://`）。
4. 完成浏览器 OAuth 登录提示，使用你的 Looker 凭据授权 Antigravity。

![Antigravity Marketplace 中的 Looker 插件](images/img-01-f66b6b.png)

Antigravity Marketplace 中的 Looker 插件捆绑了到托管 Looker MCP 服务器的预配置连接，以及用于 LookML 开发、查询、仪表盘构建和性能优化的专用技能。

### 入门

要开始从 Antigravity 构建和查询 Looker，请按照上面的说明操作，并尝试以下任一方式：

1. 在登录后立即尝试一个首次运行提示词以验证连接，例如「显示我有权访问的 Looker 项目和模型」或「对我的 Looker 实例运行一次 pulse 检查。」
2. 浏览 GitHub 上的开源 [looker-skills 仓库](https://github.com/looker-open-source/looker-skills)以查看捆绑的技能以及额外的 Looker 技能（例如架构、自定义可视化和 CLI 工作流），或提交反馈和 issue。
3. 阅读 [Looker 托管 MCP 服务器文档](https://cloud.google.com/looker/docs/mcp)了解 Looker 托管实例。如果你运行客户托管的 Looker 实例（无法使用 Looker 托管 MCP 服务器），请改为遵循 [MCP Toolbox for Databases 的 Looker 指南](https://cloud.google.com/looker/docs/connect-ide-to-looker-using-mcp-toolbox)。
