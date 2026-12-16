---
title: "Google Workspace 账号启用 Antigravity 与 AI discovery hub"
linkTitle: "Workspace 账号启用"
date: 2026-12-15
originalTitle: "Simplify and manage Google Antigravity usage for Google Workspace accounts and explore Google AI in the new AI discovery hub"
sourceUrl: "https://workspaceupdates.googleblog.com/2026/12/simplify-and-manage-google-antigravity-usage-for-Google-Workspace-accounts-and-explore-Google-AI-in-the-new-AI-discovery-hub.html"
altUrls: []
author: "Paul Jiménez Vela"
publisher: "Google Workspace Updates"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [开放与价格]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：页面直接下载返回验证码，改用 Google Workspace Updates 的官方 Blogger feed 取得完整正文；图片从 feed 中的原图地址下载，原文存为 original.md。

**内容摘要**：符合条件的 Google Workspace 客户现在可以让团队直接用现有 Workspace 账号使用 Google Antigravity，无需单独创建 Google Cloud 项目，可用 Workspace 凭据登录桌面应用（2.41.1 或更高）、Antigravity CLI（1.5.31 或更高）或受支持的 IDE 扩展。管理员可在 Google Admin console 中开关 Antigravity 访问（符合条件组织默认开启，付费计费默认关闭），购买最多 200 席位的 Team plan（Standard 或 Premium）或启用按量预付额度；预付额度在组织内共享且余额为 $0 时自动停止付费使用，可选自动充值并设月上限，开发者也可从 Antigravity 发起升级请求。Google 同时推出 AI discovery hub，集中展示组织可用的 Google AI 应用、Workspace AI 功能和模型，超级管理员可在 Admin console 中查看组织视图。该更新从 2026-12-15 起向 Rapid Release 与 Scheduled Release 域全面推送（功能可见需 1–3 天），适用于 Business Starter/Standard/Plus 与 Enterprise Starter/Standard/Plus 等符合条件的直接在线计费客户，不向 Google Workspace for Education、Frontline、Essentials、Nonprofits 等提供。

**保留理由**：官方说明 Workspace 账号启用 Antigravity 的版本门槛、管理员开关与默认状态、Team plan 与预付额度的计费控制、升级请求流程和 AI discovery hub 的组织视图。

---

符合条件的 Google Workspace 客户现在可以让其团队使用现有的 Workspace 账号使用 [Google Antigravity](https://antigravity.google/)，无需单独的 Google Cloud 项目。Antigravity 是 Google 的智能体开发平台，旨在帮助技术团队用 AI 智能体编码。通过此更新，开发者获得了直接在工作账号上使用 AI 智能体构建的路径，无需切换到个人账号或请管理员设置云基础设施。

为了让组织中的每个人都能更容易地与其他 Google AI 工具一起找到并启动 Antigravity，我们还推出了 [AI discovery hub](https://workspace.google.com/discover/ai)。AI discovery hub 将组织中用户可用的 Google AI 应用、Workspace AI 功能和 AI 模型汇集在一处。

**使用 Workspace 账号登录并在几分钟内开始**

符合条件的组织（直接在线计费的 Google Workspace Business 和 Enterprise 客户 —— 参见[按量付费资格](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console#pay-as-you-go-eligibility)及下方的可用性部分）可以直接为其现有 Workspace 账号启用 Antigravity：

- **使用现有 Workspace 凭据：** 开发者可以使用 Antigravity 桌面应用（版本 2.41.1 或更高）、Antigravity CLI（版本 1.5.31 或更高）或受支持的 IDE 扩展，以 Workspace 账号登录。
- **简单设置和集中式管理员控制：** 管理员可以启用付费的 Gemini for business 计划（详见下文），无需创建单独的 Google Cloud 项目或配置 Cloud IAM 权限。Workspace 订阅、Gemini for business 计划、订阅支付方式，以及[开启或关闭 Antigravity 访问](https://admin.google.com/ac/managedsettings/923893674115/codeassist)仍留在 [Google Admin console](https://admin.google.com/) 中，而按量付费的预付额度、用量和组织范围的 Antigravity 开发者控制则在 Gemini 新的[管理控制台](https://gemini.admin.google.com/)中管理。
- **数据保护和更新后的条款：** 根据[更新后的条款](https://antigravity.google/terms/)和 [Google 隐私权政策](https://antigravity.google/privacy)，Antigravity 作为附加 Google 服务向符合条件的 Workspace 客户提供。未经明确许可，你的 Workspace 内容不会用于训练基础 Gemini 模型。我们正在努力尽快带来完整的 Google Cloud 条款和额外的企业合规控制。

**灵活、可选的计划与可预测的计费**

组织可以选择适合其团队需求的访问模式：

- **灵活的使用计划：** 管理员可以为最多 200 个席位选择通过 [Team plan（Standard 或 Premium）](https://antigravity.google/pricing/?tab=business)启用 Gemini for business，启用可选择加入的按量付费预付额度并计入组织现有的备案支付方式，或将 Team plan 与预付额度结合以获得额外容量和第三方模型使用。第三方模型默认关闭，且在所有计划中仅通过按量付费预付额度计费（Business Starter 或 Enterprise Starter 不可用）。
- **按量付费预付额度的可预测支出控制：** 对于按量付费预付额度，当组织范围的共享余额达到 $0 时，付费使用会自动停止，并提示开发者请其管理员添加额度。管理员可以开启可选的自动充值并设置每月上限。
- **用户升级请求：** 对于符合条件的客户，如果某个组织尚未启用 Team plan 或按量付费，或者开发者需要更多用量，开发者可以从 Antigravity 发起升级请求以通知其超级管理员。请求会通过电子邮件发送，其中包含直接的设置链接，使管理员更容易评估 Antigravity 需求，并在 [Google Admin console](https://admin.google.com/) 中购买 Team plan 或在 Gemini 的[管理控制台](https://gemini.admin.google.com/)中添加预付额度。

![](images/img-01-6ecd20.png)

*管理员可以从 Gemini 的[管理控制台](https://gemini.admin.google.com/)管理 Antigravity 开发者控制、按量付费预付额度和用量*

**AI discovery hub：Google AI 的一站式入口**

除了 Antigravity，[AI discovery hub](https://workspace.google.com/discover/ai) 还为用户和超级管理员提供一个地方，用于发现、了解和打开其 Workspace 账号中包含的 Google AI 工具。

**探索并启动用于工作账号的 AI 工具**

借助 [AI discovery hub](https://workspace.google.com/discover/ai)，用户可以在一个页面中查看其工作账号已就绪的内容：

- **启动已启用的 AI 应用：** 直接从 hub 打开其账号已开启的 AI 应用。根据组织的计划和设置，这可能包括 [Antigravity](https://antigravity.google/)、[Gemini](https://gemini.google/about/)、[Gemini for business](https://enterprise.gemini.google.com/) 和 [Gemini Notebook](https://workspace.google.com/products/gemini-notebook/)。
- **发现 Workspace AI 功能：** 浏览 Workspace 应用中可用的 AI 功能，例如 Google Docs 中的「帮我写（Help me write）」、Google Meet 中的实时语音翻译（Live speech translation）以及 Google Drive 中的音频概览（Audio Overviews），并提供快速使用提示和打开各应用的直接链接。
- **查看可用的 AI 模型：** 查看一个精选的 Google AI 模型，并展开列表以查看组织启用的其他 Google 和第三方模型。用户还可以看到哪些应用允许他们选择特定模型，而 Workspace 应用会自动选择 AI 模型。
- **了解工具可用性：** 快速查看 AI 工具何时可以使用。例如，用户会看到 Workspace 智能功能是否在其个人设置中关闭（并提示开启）。

**在 Google Admin console 中获得组织范围视图**

对于符合条件的直接 Workspace 组织中的超级管理员，AI discovery hub 还在 [Google Admin console](https://admin.google.com/ac/discover/ai) 中提供组织视图：

- **查看组织内活跃的 AI 工具：** 在一个地方查看哪些 AI 应用、Workspace AI 功能和 AI 模型在你的组织中处于活跃状态。
- **在 Admin 视图和 Personal 视图之间切换：** 在 [Google Admin console](https://admin.google.com/) 中的组织 Admin 视图和你自己的 [Personal 视图](https://workspace.google.com/discover/ai)之间无缝切换。
- **直接跳转到管理设置：** 直接导航到 [Google Admin console](https://admin.google.com/) 或 Gemini 的[管理控制台](https://gemini.admin.google.com/)中的相关设置，以管理访问权限、启用服务或添加预付额度。AI discovery hub 反映你现有的组织设置，不会改变你当前的管理员控制、用户权益或计费。

### 入门

- **管理员：**

- **Google Antigravity：** Antigravity 访问（作为附加 Google 服务）对符合条件的 Workspace 组织**默认开启**，组织单位或群组可以在 [Google Admin console](https://admin.google.com/) 中[开启或关闭](https://admin.google.com/ac/managedsettings/923893674115/codeassist)免费和付费访问。付费计费**默认关闭**——除非管理员购买 Team plan 或添加预付额度，否则不会产生费用。要开始使用 **Team plan（Standard 或 Premium）**，现有 Workspace 客户可以在 [Google Admin console](https://admin.google.com/) 中购买并分配席位。要启用**按量付费预付额度**或管理组织范围的 Antigravity 开发者控制，请直接打开 Gemini 的[管理控制台](https://gemini.admin.google.com/)，或从 Google Admin console 打开。预付额度在组织内共享，Gemini 管理控制台中的 Antigravity 开发者控制适用于整个组织。用户升级请求**默认开启**，组织单位或群组可以在 [Google Admin console](https://admin.google.com/) 中开启或关闭。了解有关[设置 Google Antigravity 和管理预付额度](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/set-up-antigravity)的更多信息。
- **AI discovery hub：** 无需操作即可启用 AI discovery hub。符合条件的直接 Workspace 组织中的超级管理员可以在 [Google Admin console](https://admin.google.com/ac/discover/ai) 中打开它，或通过 [Personal 视图](https://workspace.google.com/discover/ai)打开。现有的 Workspace AI 应用、功能和模型设置继续在 [Google Admin console](https://admin.google.com/) 中管理（Antigravity 开发者控制和按量付费预付额度在 Gemini 的[管理控制台](https://gemini.admin.google.com/)中管理）。

- **开发者和最终用户：**

- **Google Antigravity：** 下载或更新 Antigravity 桌面应用（版本 2.41.1 或更高）、CLI（版本 1.5.31 或更高）或受支持的 IDE 扩展，并使用你的 Workspace 账号登录（在应用内接受 Antigravity 服务条款），或从 [AI discovery hub](https://workspace.google.com/discover/ai) 启动 Antigravity。在符合条件的组织中，如果尚未启用付费访问，你可以在 Antigravity 中直接请求升级以通知你的 Workspace 超级管理员。访问 [Google Antigravity 文档](https://antigravity.google/docs/getting-started/)。
- **AI discovery hub：** 使用你的 Workspace 账号登录并访问 [AI discovery hub](https://workspace.google.com/discover/ai) 以查看你可用的 AI 应用、Workspace 功能和模型。访问帮助中心以[了解更多关于在 AI discovery hub 中探索 Google AI 工具](https://knowledge.workspace.google.com/p/ai-hub)的内容。

### 推出节奏

[Rapid Release 和 Scheduled Release 域：](https://support.google.com/a/answer/172177)从 2026 年 12 月 15 日开始全面推出（功能可见需 1-3 天）

### 可用性

面向符合条件的 Google Workspace 客户提供：

- **Business：** Business Starter、Standard 和 Plus
- **Enterprise：** Enterprise Starter、Standard 和 Plus

**功能资格详情：**

- **Google Antigravity：** 面向采用自动在线计费的直接客户提供（按量付费预付额度不包括经销商计费、按月开票和 Workspace 免费试用账号）。Team 计划支持最多 200 个席位；需要超过 200 个席位的组织可以[联系销售](https://cloud.google.com/contact/gemini)以寻找合适的解决方案，包括按量付费和企业选项。详情参见[按量付费资格](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console#pay-as-you-go-eligibility)和 [Team 计划](https://antigravity.google/pricing/?tab=business)。
- **AI discovery hub：** 拥有已验证域名的直接付费客户同时获得 Personal 视图和超级管理员 Admin 视图。经销商客户以及 @gmail.com 上的付费 Google Workspace 账号获得只读的最终用户视图（启动时不包含 Admin 视图或 Google Antigravity）。

**目前不适用于（Antigravity for Workspace 和 AI discovery hub）：** Google Workspace for Education、Frontline、Essentials 和 Nonprofits。

**此外，以下情况目前不适用于 AI discovery hub：** 未验证的域名、独立的 Team 计划、没有符合条件的 Workspace 计划的云托管 Gemini Enterprise 账号、仅 Cloud Identity 账号以及个人 Google 账号（个人 Google 账号和独立的 Team 计划仍在此 Workspace 集成之外单独支持 Antigravity）。

### 资源

- Google Workspace 管理员帮助：[设置 Google Antigravity](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/set-up-antigravity)
- Google Workspace 管理员帮助：[按量付费资格](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console#pay-as-you-go-eligibility)
- Google Workspace 管理员帮助：[关于管理控制台](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console)
- Google Cloud 文档：[管理预付额度和自动充值](https://docs.cloud.google.com/gemini-enterprise/client/team/admin/manage-billing#prepaid-credits)
- Antigravity 文档：[开始使用 Antigravity](https://antigravity.google/docs/getting-started/)
- [Google Antigravity](https://antigravity.google/)
- [AI discovery hub](https://workspace.google.com/discover/ai)
- Google Workspace 帮助：[在 AI discovery hub 中探索 Google AI 工具](https://knowledge.workspace.google.com/p/ai-hub)
- [Google Admin console 中的 AI discovery hub](https://admin.google.com/ac/discover/ai)
- Gemini 的[管理控制台](https://gemini.admin.google.com/)
