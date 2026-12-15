---
title: "将 Antigravity 带入 Gemini Enterprise：面向每位开发者的 agentic 工作流"
linkTitle: "Gemini 企业集成"
date: 2026-08-20
originalTitle: "Bringing Antigravity to Gemini Enterprise: Agentic workflows for every developer"
sourceUrl: "https://antigravity.google/blog/antigravity-enterprise/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [商业与规模, 安全, 开放与价格]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Antigravity 现包含在符合条件的 Gemini Enterprise 订阅中（Standard 和 Plus 许可），并与新的 IDE 扩展一同推出。所有产品界面原生支持 Workforce Identity Federation（WIF）与 Application Default Credentials（ADC），开发者可用现有企业身份登录。管理员可配置沙箱与策略限制、按项目/团队/个人的月度预算上限和共享 token 池、超额控制，以及一键开启的完整审计日志；agent 活动留在企业边界内，代码不用于训练基础模型。原文提到 AirAsia 团队用 Antigravity 生成超过 50% 的生产 QA 代码，并引用 Accenture、CGI、Cognizant、Deloitte 等合作方反馈。

**保留理由**：说明企业版订阅包含方式、WIF/ADC 登录、预算与审计治理控制，并给出 AirAsia 50% 生产 QA 代码的具体数据。

---

将 Antigravity 带入 Gemini Enterprise：面向每位开发者的智能体（agentic）工作流

当我们推出 Google Antigravity 时，我们的目标很简单：重新思考在 AI 智能体（agent）时代软件是如何构建的。我们希望超越基础的代码补全，为开发者提供能够研究代码库、运行本地构建、操控浏览器并执行端到端任务的自主智能体。

自从[在 Google I/O 上宣布 Antigravity 可在 Gemini Enterprise Agent Platform 上使用](https://antigravity.google/blog/google-antigravity-for-enterprises)以来，势头令人难以置信。工程团队正在把智能体投入关键生产系统——例如 AirAsia，其团队现在使用 Antigravity 生成超过 50% 的生产 QA 代码。

今天，我们迈出了将智能体式开发带给整个工程组织的下一个重大步骤：**Google Antigravity 现已包含在符合条件的 Gemini Enterprise 订阅中**，同时为你们喜爱的代码编辑器推出全新的 **IDE 扩展**。

## 消除开发者与智能体之间的摩擦

当开发者能够专注于解决问题，而不是许可证审批或界面限制时，智能体式编码才能发挥最佳效果。

通过将 Antigravity 打包进 Gemini Enterprise（Standard 和 Plus 许可），IT 和工程负责人现在可以通过单一订阅，为整个组织配备先进的智能体能力。

对开发者而言，这意味着无需等待单独的附加许可证或管理独立账户即可立即访问。对管理员而言，这意味着在一个地方获得统一的可见性、安全治理和成本管理。

为了让开发者轻松上手，所有产品界面都原生支持**劳动力身份联合（Workforce Identity Federation，WIF）**和**应用默认凭据（Application Default Credentials，ADC）**。工程师使用现有的企业身份登录，无需手动设置 API key 即可让智能体获得安全、经过身份验证的访问权限。

## 企业边界内的高自主性执行

赋予智能体运行终端命令、检查本地代码和操控浏览器的自主权，需要强大的护栏。Gemini Enterprise 中的 Antigravity 为管理员提供透明的控制手段，确保智能体安全运行：

- **可配置的沙箱与策略限制**：强制执行工作区沙箱化，并限制浏览器或 MCP（Model Context Protocol，模型上下文协议）服务器权限，使智能体严格在授权环境中执行。
- **细粒度预算上限与共享配额池**：在 Google Cloud Billing 中按项目、团队和个人设置月度预算阈值。共享 token 池可防止已购买的配额闲置，同时确保高需求团队在需要时拥有资源。
- **超额控制**：可选择开启带严格上限的超额用量，使活跃工作流不会在任务中途被切断。
- **集中审计日志与数据隐私**：通过一个开关即可启用完整审计日志，捕获提示词、智能体工具执行和生成的产物。所有智能体活动都严格留在你的企业边界内，受 Google Cloud 服务条款约束——你的代码绝不会被用于训练基础模型。

## 工程团队如何借助 Antigravity 扩展规模

以下是工程领导者和企业合作伙伴在整个软件交付生命周期中运用 Antigravity 的方式：

「在 AirAsia 以及整个集团，我们的核心就是赋能我们的员工。通过 Antigravity 2.0 把高度强大的 Gemini 模型直接带入我们的日常工作流，正是实现这一目标的途径。我们正在把最先进的 AI 能力交到全体员工手中，从软件工程到财务、市场、法务、人力资源等等。」

Nikunj Shanti
CTO

AirAsia Next

「在 Gemini Enterprise 中部署 Antigravity，让 Accenture 能够在安全、可信的 Google Cloud 基础上，为我们的工程师提供 Google DeepMind 的顶尖技术。抽象掉运营复杂性，确保我们的团队不必在开发者速度和企业级治理之间做选择。」

Chetna Sehgal
全球业务负责人（Global Practice Lead）

Accenture Google Business Group

「借助 Gemini Enterprise 以及 Antigravity 2.0、Antigravity CLI 等下一代开发者工具，我们看到了进一步嵌入智能体式 AI 的重大机会……引人注目的是，这些能力正在帮助我们的团队从编写代码演进为编排成果。」

Rakesh Aerath
总裁，亚太全球交付卓越中心（President, Asia Pacific Global Delivery Centers of Excellence）

CGI

「Antigravity 代表了我们在帮助企业快速现代化方面的重要进步，它将 Google 的智能体式工程能力与 Cognizant 的 AI 驱动交付引擎结合，把遗留复杂性转化为转型的跳板。」

Rajesh Varrier
总裁——全球运营与董事长（President – Global Operations & Chairman）

Cognizant India

「将 Google Antigravity 的自主能力直接嵌入 Gemini Enterprise 开发环境，使我们的内部团队和现场部署工程（Forward Deployed Engineering）团队能够自动化复杂任务……我们的团队可以放心地专注于编排高价值、安全且成本高效的成果。」

Faruk Muratovic
美国 AI 与工程战略负责人（US AI & Engineering Strategy Leader）

Deloitte

## 在你的组织中体验起飞

Google Antigravity in Gemini Enterprise 现已面向符合条件的 Gemini Enterprise Standard 和 Plus 客户提供。

- **面向开发者**：查看我们的 [Antigravity 文档](https://antigravity.google/docs/home)，并下载 IDE 扩展、CLI 或 Antigravity 2.0 应用，开始构建。
- **面向管理员**：访问[企业设置指南](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-overview)，在组织中启用 Antigravity。

## 相关公告

- [推出 Antigravity IDE 扩展](https://antigravity.google/blog/antigravity-ide-extensions)：了解如何在 VS Code、Visual Studio 2026、JetBrains、Zed 和 Xcode 中原生使用 Antigravity。
- [Antigravity IDE 扩展文档](https://antigravity.google/docs/ide/extensions)：探索所有 IDE 扩展的完整概览、安装指南和企业身份验证设置。
