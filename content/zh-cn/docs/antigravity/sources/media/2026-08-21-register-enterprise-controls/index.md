---
title: "AI 动荡中 Google 将 Antigravity 纳入企业管控"
linkTitle: "Antigravity 企业管控"
date: 2026-08-21
originalTitle: "Google tethers Antigravity to enterprise controls amid AI shakeup"
sourceUrl: "https://www.theregister.com/ai-and-ml/2026/08/21/google-tethers-antigravity-to-enterprise-controls-amid-ai-shakeup/5290730"
altUrls: []
author: "Thomas Claburn"
publisher: "The Register"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [商业与规模, 安全, 开放与价格]
products: [antigravity]
dateNote: "页面 Published 标 2026-08-21 00:47 UTC；article:published_time 为 2026-08-20T23:47:16Z，两者不一致，date 取页面标注日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去文中的 `REG AD` 广告占位与 `MORE CONTEXT` 推荐列表。原文存为 original.md，已翻译。

**内容摘要**：The Register 报道，源自 DeepMind AI 研究组的 Google Antigravity 已被纳入 Gemini Enterprise 应用订阅体系，置于 Google Cloud 管控之下。Antigravity 可通过桌面应用 Antigravity 2.0、命令行 Antigravity CLI、SDK 和 Antigravity IDE 等入口使用。Google 工程高级总监 Scott Densmore 与集团产品经理 Damith Karunaratne 在博客中称，5 月宣布进入 Gemini Enterprise Agent Platform 后，企业客户要求增加安全、合规与治理控制并融入熟悉的开发工具；Antigravity 现可作为 VS Code、Visual Studio、JetBrains 和 Zed 的扩展使用。Gemini Enterprise 计费与成本管理支持项目级预算上限（用户和团队控制将在今年晚些时候推出）、token 池化和超额开关；管理员可设置工作区访问边界、完整审计日志、数据隐私，以及文件访问、终端命令确认或沙箱执行、浏览器访问与站点限制等控制。报道同时提到 Gemini 3.5 Pro 仍未发布而 Gemini 3.6 Flash 和 3.7 Flash 已出现，以及 Jeff Dean 与三位同事本月离职、DeepMind CEO Demis Hassabis 转任主席并由 Koray Kavukcuoglu 以 SVP 身份接任等 AI 组织变动。

**保留理由**：保留 Antigravity 接入 Gemini Enterprise 后的具体管理控制、计费机制与同期 Google AI 组织变动，补充官方企业公告之外的第三方报道视角。

---

Google 在 AI 动荡中将 Antigravity 绑定到企业管控

Google Antigravity 出自 DeepMind AI 研究组，如今已漂入 Gemini Enterprise 应用订阅的轨道，使这家「巧克力工厂」（译注：指 Google，原文为 "the Chocolate Factory"）的智能体开发平台置于 Google Cloud 管控的影响之下。

[Antigravity](https://antigravity.google) 是一个智能体 AI 编码助手，可通过多种入口访问，包括桌面应用（Antigravity 2.0）、命令行界面（Antigravity CLI）、软件开发工具包（Antigravity SDK），以及功能完整的集成开发环境（Antigravity IDE）。

Google 工程高级总监 Scott Densmore 和集团产品经理 Damith Karunaratne 在一篇[博客文章](https://cloud.google.com/blog/products/ai-machine-learning/expanding-google-antigravity-for-enterprise-customers)中表示，自 5 月宣布 Google Antigravity 进入 Gemini Enterprise Agent Platform 后，企业客户不断敦促 Google 整合更多安全、合规与治理控制，并让 Antigravity 可通过熟悉的开发工具使用。

因此，Antigravity 现可作为[其他 IDE 的扩展](https://antigravity.google/blog/antigravity-ide-extensions)使用，具体包括 Visual Studio Code、Visual Studio、JetBrains 或 Zed。

据 Densmore 和 Karunaratne 所说，把 Antigravity 加入符合条件的 Gemini Enterprise 订阅，应能让管理员更轻松地管理工具许可、发票和安全设置。

Gemini Enterprise 的计费与成本管理工具提供了设置项目级预算上限的方式，用户和团队级控制将在今年晚些时候推出。另有一套 token 池化机制，使个人用量差异不会导致已购买的 token 闲置不用。管理员还可以选择启用超额使用，并更全面地了解 token 用量、API 调用和其他开发者活动。

「管理员和 IT 团队可以在单一控制台中为工作区访问设定明确边界、启用完整审计日志并落实数据隐私，」Densmore 和 Karunaratne 说。

他们可以通过影响 Antigravity 智能体行为的控制项来实现这一点。例如，可以配置文件访问设置，拒绝访问智能体工作文件夹之外的所有文件。可以指示智能体在执行终端命令前总是先询问、在沙箱中执行该命令，或总是直接继续。还可以授予或拒绝智能体访问网络浏览器的权限，并将其限制在特定网站。

管理员可使用集中式审计日志，组织或许还能从 [Google Cloud 的数据隐私承诺](https://cloud.google.com/privacy)及其随附的 [Cloud Data Processing Addendum](https://cloud.google.com/terms/data-processing-addendum)中得到安心——后者篇幅仅有约 15,000 词。

鉴于 [Google 在追赶 AI 竞争对手方面的挣扎](https://www.bloomberg.com/news/articles/2026-04-21/google-struggles-to-gain-ground-in-ai-coding-as-rivals-advance)，可能还需要更多这样的打气——例如 Gemini 3.5 Pro 持续缺席：尽管 Gemini 3.6 Flash 和 3.7 Flash 已经出现，它仍未发布。

或许并非巧合的是，Google 首席科学家 Jeff Dean 与三位同事本月早些时候离开了公司；Google 曾经独立的 AI 实验室 DeepMind 的 CEO Demis Hassabis 转任主席，由 Koray Kavukcuoglu 接任——他将担任 SVP 而非 CEO——这释放出一个信号：在 Google 试图重振其 AI 研究之际，DeepMind 正被更紧地拴向母舰。

Google CEO Sundar Pichai 就此事发表的[公开信](https://blog.google/company-news/inside-google/message-ceo/next-chapter-ai-momentum/)充满了例行的乐观表态，但至少承认仍有工作要做。「我们致力于处在最前沿，并高度专注于我们需要改进的领域，」他说。 ®
