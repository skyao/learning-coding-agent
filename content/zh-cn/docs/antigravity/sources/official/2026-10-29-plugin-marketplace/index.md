---
title: "Antigravity 的 Plugin Marketplace"
linkTitle: "插件市场"
date: 2026-10-29
originalTitle: "Plugin Marketplace in Antigravity"
sourceUrl: "https://antigravity.google/blog/plugin-marketplace-in-antigravity/"
altUrls: []
author: "Nohe"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：推出 Plugin Marketplace，在 Antigravity App 与 Antigravity CLI 中集中发现和安装第三方及 Google 构建的插件。插件是带 plugin.json 清单的版本化自包含包，可打包 skills、MCP servers、rules、hooks 和 custom agents 五类扩展原语，并作为单个单元安装、更新、开关。Skills 使用 SKILL.md 并通过渐进披露按需加载；MCP 配置在 mcp_config.json，支持远程 Streamable HTTP 或本地 stdio、用户变量与 OAuth 2.0；hooks.json 包含 SessionStart、PreToolUse、PostToolUse、PreInvocation、PostInvocation、Stop 等触发点。首批伙伴包括 Atlassian、Canva、CrowdStrike、Databricks、Datadog、Dropbox、Figma、monday.com、Ping Identity、SentinelOne、Stripe、Unity，可用 agy plugin install <plugin-name> 安装。

**保留理由**：给出插件包组成（五类原语与具体文件名、钩子点）、首批 12 家伙伴清单和 CLI 安装/校验命令。

---

Antigravity 的 Plugin Marketplace

今天，我们推出 Antigravity 的 Plugin Marketplace，这是一个集中式目录，用于在 Antigravity App 和 Antigravity CLI 中发现和安装第三方及 Google 构建的插件。在此之前，把智能体连接到外部系统意味着要在各个仓库或本地配置文件中手动配置模型上下文协议（Model Context Protocol，MCP）端点、环境变量、领域技能和自定义子智能体。Plugin Marketplace 把这些原语打包成经过验证、可共享的包，你可以按类别浏览并一键安装。你无需再在多个浏览器标签页之间切换来查询工单、查看设计规范、查询生产日志或检查安全警报，而是可以给智能体直接、受限（scoped）地访问你团队已经在使用的系统。

随着 Antigravity 持续为构建者优化，我们推出这个市场，首批集成来自软件交付、企业运营、数据分析、设计、商业和安全等领域的合作伙伴。下面看看每个首发合作伙伴为你在 Antigravity 中的工作流带来什么。

## 插件由哪些组件构成？

Antigravity 插件是由 `plugin.json` 清单定义的、带版本的自包含包。插件无需在各个仓库中逐个配置工具和指令，而是将最多五类扩展原语打包在一起，作为单个单元安装、更新和开关。

### 技能（Skills）

技能（Skills）是模块化的包，包含领域知识、多步骤流程以及可选的辅助脚本，定义在 `SKILL.md` 文件中。工具让智能体获得对外部系统的原始访问能力，而技能则教会智能体如何可靠地为复杂工作流编排这些工具，例如事件分诊、模式迁移或设计到代码的转换。为了让智能体的上下文窗口保持聚焦，Antigravity 采用渐进披露（progressive disclosure）：启动时只加载每个技能的名称和简短描述，完整的指令、参考文档和脚本则在相关于你的提示词或通过 `/skill-name` 斜杠命令调用时按需拉入上下文。

### MCP 服务器（MCP servers）

模型上下文协议（Model Context Protocol，MCP）服务器配置（`mcp_config.json`）通过远程 Streamable HTTP 端点或本地标准输入/输出（`stdio`）进程，将智能体连接到外部 API、数据库和开发者工具。插件可以声明所需的用户变量（例如 API token 或工作区 URL）或 OAuth 2.0 认证流程，在设置时于 Antigravity UI 或 CLI 中提示你一次，并自动将工具可用性限定在插件的生命周期内。

### 规则（Rules）

规则（Rules）是 Markdown 指令（`rules/AGENTS.md` 或 `rules/*.md`），用于建立持久的防护栏、编码约定、API 使用约束和领域标准。打包在插件内的规则可以在插件启用期间始终保持生效，也可以在智能体判断它们与当前任务相关时动态加载，从而确保智能体遵循组织政策和合作伙伴最佳实践，例如查询成本限制、SDK 约定或只读运营模式。

### 钩子（Hooks）

生命周期钩子（`hooks.json`）在智能体执行循环的特定时点执行确定性的 shell 命令或脚本，包括 `SessionStart`、`PreToolUse`、`PostToolUse`、`PreInvocation`、`PostInvocation` 和 `Stop`。由于钩子在模型的推理循环之外运行，并通过标准输入和输出交换结构化 JSON，团队可以用它们来把关或阻止敏感工具调用、审计工具执行、在启动时注入工作区上下文，或要求 linter 和测试套件在智能体结束回合前通过。

### 自定义智能体（Custom agents）

自定义智能体（`agents/<agent-name>.md`）定义专业化的人设和子智能体，配备定制的系统提示词、精选的工具允许列表、模型选择和命令执行策略。打包在插件中的自定义智能体可以被选为专用工作流的主会话智能体，也可以由主智能体在后台启动，在隔离的上下文窗口中处理聚焦任务，例如安全态势审计、日志调查或代码评审。

## 值得探索的插件

![Atlassian 标志](images/img-01-f295f7.svg)生产力与项目管理

### Atlassian

Atlassian Teamwork Graph CLI 是 Atlassian 面向你全部工作上下文的智能体优先接口：Jira issue、Confluence 页面、Bitbucket PR，以及你连接的第三方数据源。

![Canva 标志](images/img-02-2c5780.svg)设计、创意与媒体

### Canva

使用 Canva MCP 服务器和设计技能，根据文本提示生成新的视觉设计，审查现有布局，自动调整素材尺寸以适配社交媒体和演示文稿格式，并根据组织的 Brand Kits 校验设计。

![CrowdStrike 标志](images/img-03-9e53dc.png)开发者工具

### CrowdStrike

通过 CrowdStrike MCP 服务器将 Antigravity 连接到 CrowdStrike Falcon 平台，使用自然语言提示分诊检测结果、调研威胁情报、排定漏洞优先级、调查身份等。

![Databricks 标志](images/img-04-c2ed1f.svg)商业

### Databricks

将 Antigravity 连接到你的 Databricks 环境，使智能体可以向 Genie 询问可信、由语义驱动的答案，对 SQL 仓库执行查询，并加速 notebook、应用和流水线开发，所有这些都通过 Unity Catalog 权限进行治理。

![Datadog 标志](images/img-05-294723.svg)开发者工具

### Datadog

搜索并基于你的 Datadog 数据采取行动。使用日志、追踪、监控器和事件调试生产问题，然后追踪问题回到你的代码并获得建议修复。

![Dropbox 标志](images/img-06-aef7df.png)生产力与项目管理

### Dropbox

将 Antigravity 连接到 Dropbox，搜索和整理文件与文件夹，检查元数据，并把文档转化为可操作的上下文，实现无缝协作。

![Figma 标志](images/img-07-efc16f.svg)设计、创意与媒体

### Figma

Figma MCP 服务器把 Figma 带入你的 AI 工作流。它为 AI 智能体提供从 Figma 文件生成代码所需的设计上下文，并让智能体把原生 Figma 内容写回画布。

![monday.com 标志](images/img-08-e7feb0.svg)生产力与项目管理

### monday.com

通过官方 monday.com MCP 服务器将 Antigravity 连接到你的 monday.com AI 工作区，在各类用例中更快、更智能地交付更好的成果。

![Ping Identity 标志](images/img-09-0888ca.svg)开发者工具

### Ping Identity

无需离开 Antigravity 即可配置和监控你的 PingOne 环境。该插件构建在 Ping Identity 的 AI 优先无头身份基础之上，结合了 PingOne 远程 MCP 服务器与捆绑的技能，使智能体可以检查应用、用户和登录策略，同时帮助你无缝地把身份能力构建进应用。

![SentinelOne 标志](images/img-10-5eab84.png)开发者工具

### SentinelOne

通过只读的 Purple AI MCP 服务器查询你的 SentinelOne Singularity Console，调查警报、对事件数据运行 PowerQueries、跟踪漏洞与错误配置，并在不离开 Antigravity 的情况下向 Purple AI 提问安全相关问题。

![Stripe 标志](images/img-11-09a43c.svg)商业

### Stripe

通过 Stripe MCP 服务器将 Antigravity 连接到你的 Stripe 账号，查询客户、付款和订阅，搜索 Stripe 文档，并构建或调试支付集成。

![Unity 标志](images/img-12-79545f.svg)开发者工具

### Unity

一键将 Unity 连接到 Antigravity，构建、模拟和管理实时 3D 开发工作流。

## 入门

Antigravity 的 Plugin Marketplace 今天起在 Antigravity App 和 Antigravity CLI 中陆续推出。要浏览目录并安装你的第一个插件，请在 Antigravity App 中打开**自定义（Customizations）**并浏览**市场（Marketplace）**标签页，或者在终端中直接使用 `agy plugin install <plugin-name>` 安装插件：

```
agy plugin install <plugin-name>
```

要了解如何为你的团队或社区构建和打包自己的插件，请查阅[插件文档](https://antigravity.google/docs/plugins)和[市场指南](https://antigravity.google/docs/marketplace)。在发布或分享插件之前，你可以校验其 `plugin.json` 清单和 MCP 服务器配置，并在终端中本地测试：

```
# Validate plugin.json and MCP server configurations
agy plugin validate ./<plugin-name>

# Install and test the plugin locally from your working directory
agy plugin install ./<plugin-name>

# Verify the plugin is installed and enabled
agy plugin list
```

如果你是技术合作伙伴，有兴趣在 Antigravity 的 Plugin Marketplace 中发布官方集成，请校验你的插件包，并通过[合作伙伴意向表](https://forms.gle/2EX5RFYPoJe1UgxR9)提交你的信息。
