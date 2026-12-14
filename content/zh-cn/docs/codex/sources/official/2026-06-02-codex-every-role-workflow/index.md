---
title: "面向每种角色、工具与工作流的 Codex"
linkTitle: "面向各角色的 Codex"
date: 2026-06-02
originalTitle: "Codex for every role, tool, and workflow"
sourceUrl: "https://openai.com/index/codex-for-every-role-tool-workflow/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [功能更新, 扩展机制, 产品形态, 商业与规模]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 7 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。已翻译。

**内容摘要**：OpenAI 称每周有超过 500 万人使用 Codex，非开发者约占 20%，增速是开发者的 3 倍以上。此次发布六个面向角色的插件，合计包含 62 个常用应用和 110 个 skills：数据分析、创意制作、销售、产品设计、公开市场投资和投资银行，之后还将推出企业财务、私募投资、营销策略、战略咨询和法务等。同时发布 Sites 预览，Codex 可创建并通过 URL 在工作区内分享交互式托管网站和应用，面向 Business 和 Enterprise 客户；并把 annotations 扩展到文档、表格和幻灯片。文中给出了 OpenAI 内部、Zapier 和 NVIDIA 的使用案例，Sites 合作伙伴包括 Vercel、Wix、Base44、Replit、Lovable、Figma、Webflow 和 Emergent。

**保留理由**：显示 Codex 从编码扩展到通用知识工作的官方发布，提供角色插件、Sites 和 annotations 的功能范围与用户结构数据。

---

面向每种角色、工具与工作流的 Codex

面向特定角色的新插件、Sites 和标注，帮助团队用 Codex 做更多事。

现在每周有超过 500 万人使用 Codex。Codex 最初是软件开发工具，但它在越来越多类型的工作中都变得有用。非开发者——包括分析师、营销人员、运营人员、设计师、研究人员、投资者和银行家——[约占 Codex 整体用户的 20%⁠](https://openai.com/index/codex-for-knowledge-work/)，并且增长速度是开发者的 3 倍以上。

今天，我们推出用 Codex 做更多工作的新方式：让 Codex 适配你的角色和工具的插件，帮你在原处完善成果的标注，以及创建可通过 URL 与工作区共享的交互式网站和应用的功能预览。

在 OpenAI 内部，非技术团队用 Codex 构建内部应用、准备高管材料、创建看板，并把创意简报变成符合品牌和设计约束的作品。在 Zapier，团队用 Codex 从 Slack、Google Docs 和 Coda 等工具中提取知识，再把这些上下文变成事后复盘、事故响应计划和功能工单。在 NVIDIA，研究人员正在用 Codex 加速实验工作流，从寻找研究想法到为机器学习基础设施编写脚本。

[视频：以 Sites 为主的简短产品视频：从一个请求或源文件开始，创建一个有用的交互式 Site，在 Codex 中完善它，然后打开分享流程。](https://vimeo.com/1197556456)

## 让 Codex 按你团队的方式工作

当 Codex 按你团队的方式工作时——连接到你使用的工具，随时能创建你需要的材料——它才最有用。

插件帮助 Codex 与你团队已经在用的工具、上下文和工作流配合。今天，我们推出六个面向特定角色的新插件，让 Codex 适用于更多类型的知识工作，无需写代码：

- 每个面向特定角色的插件都打包了相关的应用、技能（skills）、指令和工作流。它们合计包含 62 个常用应用和 110 个技能。
- [**数据分析插件**](https://chatgpt.com/plugins/share/32687761205248ae9b517f3d30ad8dd1)帮助分析师和业务团队用数据回答问题。他们可以探索产品和业务数据、解释关键指标为何变化，并使用 Snowflake、Databricks Genie、Hex 和 Tableau 等工具创建报告和看板，更多工具即将推出。
- [**创意制作插件**](https://chatgpt.com/plugins/share/a826391706e14c90816f2ceba9cc8b49)帮助营销和创意团队把一份简报变成可供评审的素材。团队可以制作营销活动板、制作并完善展示广告变体，并使用 Figma、Canva、Shutterstock、Picsart 和 Fal 等工具产出产品生活场景照或可直接用于电商的图片集。
- [**销售插件**](https://chatgpt.com/plugins/share/22ec24462a4a410bba1c56c099f6101c)帮助销售团队把客户上下文带入推动交易前进的工作中。销售团队可以使用 Salesforce、HubSpot、Slack、Outreach、Clay、Rox 和 Actively 等工具，找到高优先级账户和信号、为客户会议做准备、完成跟进、更新客户记录、制定成交计划，并评审有风险的交易。
- [**产品设计插件**](https://chatgpt.com/plugins/share/37f657dbc41f408d9b05b52d30b8b527)是为把早期想法变成团队可以评审的原型而打造的。团队可以探索产品方向、审计用户流程、从实时 URL 制作原型，并让静态截图变得可交互，成果可以在 Figma 和 Canva 等工具中继续推进。
- [**公开市场投资插件**](https://chatgpt.com/plugins/share/8f2f2fb7215f4688a0853afd038f2a1a)帮助投资者理解市场和公司信息。他们可以使用 Moody's、Daloopa、Datasite、FactSet、LSEG、S&P、PitchBook 和 Hebbia 的信息，审阅财报、比较公司、跟踪信号，并评估一个投资论点是在增强还是减弱。
- [**投资银行插件**](https://chatgpt.com/plugins/share/479468a8d5224cb2976c0fe6c6e599b5)帮助银行家把研究和尽职调查变成可直接交付客户的材料。他们可以准备推介材料、分析可比公司和交易，并利用可信数据把尽职调查变成建议。

[视频](https://vimeo.com/1197516977)

[视频](https://vimeo.com/1197581295)

[视频](https://vimeo.com/1197517927)

[视频](https://vimeo.com/1197581296)

[视频](https://vimeo.com/1197581297)

插件开箱即用。团队也可以让它们适配自己的工作流，或者为自己的系统和流程构建并分享自定义插件。

更多面向特定角色的插件即将推出，包括企业财务、私募投资、营销策略、战略咨询和法务。而这只是开始：我们正在朝着一个开放生态努力，让合作伙伴可以直接在 Codex 和 ChatGPT 中创建和部署自己的插件。

![](images/img-01-239f39.png)

![](images/img-02-3b251d.png)

![](images/img-03-dd50cb.png)

![](images/img-04-b8f855.png)

![](images/img-05-12bb59.png)

![](images/img-06-7e009f.png)

![](images/img-07-f95ad6.png)

![](images/img-08-77d114.png)

![](images/img-09-10a5f7.png)

![](images/img-10-775196.png)

![](images/img-11-5defd1.png)

![](images/img-12-376536.png)

![](images/img-13-fa6d1b.png)

![](images/img-14-cf56a4.png)

![](images/img-15-7d83e9.png)

![](images/img-06-7e009f.png)

![](images/img-07-f95ad6.png)

![](images/img-08-77d114.png)

![](images/img-09-10a5f7.png)

![](images/img-10-775196.png)

![](images/img-11-5defd1.png)

![](images/img-12-376536.png)

![](images/img-13-fa6d1b.png)

![](images/img-14-cf56a4.png)

![](images/img-15-7d83e9.png)

![](images/img-16-15fd88.png)

![](images/img-17-dd817b.png)

![](images/img-18-14ff3f.png)

![](images/img-19-60628f.png)

![](images/img-08-77d114.png)

![](images/img-11-5defd1.png)

![](images/img-12-376536.png)

![](images/img-13-fa6d1b.png)

![](images/img-14-cf56a4.png)

![](images/img-15-7d83e9.png)

![](images/img-16-15fd88.png)

![](images/img-17-dd817b.png)

![](images/img-18-14ff3f.png)

![](images/img-19-60628f.png)

![](images/img-01-239f39.png)

![](images/img-02-3b251d.png)

![](images/img-03-dd50cb.png)

![](images/img-04-b8f855.png)

![](images/img-05-12bb59.png)

![](images/img-13-fa6d1b.png)

![](images/img-16-15fd88.png)

![](images/img-17-dd817b.png)

![](images/img-18-14ff3f.png)

![](images/img-19-60628f.png)

![](images/img-01-239f39.png)

![](images/img-02-3b251d.png)

![](images/img-03-dd50cb.png)

![](images/img-04-b8f855.png)

![](images/img-05-12bb59.png)

![](images/img-06-7e009f.png)

![](images/img-07-f95ad6.png)

![](images/img-08-77d114.png)

![](images/img-09-10a5f7.png)

![](images/img-10-775196.png)

![](images/img-18-14ff3f.png)

![](images/img-01-239f39.png)

![](images/img-07-f95ad6.png)

![](images/img-13-fa6d1b.png)

![](images/img-19-60628f.png)

![](images/img-06-7e009f.png)

![](images/img-12-376536.png)

![](images/img-18-14ff3f.png)

![](images/img-05-12bb59.png)

![](images/img-11-5defd1.png)

![](images/img-17-dd817b.png)

![](images/img-04-b8f855.png)

![](images/img-10-775196.png)

![](images/img-16-15fd88.png)

![](images/img-03-dd50cb.png)

![](images/img-09-10a5f7.png)

![](images/img-15-7d83e9.png)

![](images/img-02-3b251d.png)

![](images/img-08-77d114.png)

![](images/img-14-cf56a4.png)

![](images/img-08-77d114.png)

![](images/img-20-e3ef49.png)

![](images/img-21-d8ce65.png)

![](images/img-22-1ab4ec.png)

![](images/img-23-6a1bae.png)

![](images/img-24-9e3181.png)

![](images/img-20-e3ef49.png)

![](images/img-21-d8ce65.png)

![](images/img-22-1ab4ec.png)

![](images/img-23-6a1bae.png)

![](images/img-24-9e3181.png)

![](images/img-20-e3ef49.png)

![](images/img-21-d8ce65.png)

![](images/img-22-1ab4ec.png)

![](images/img-23-6a1bae.png)

![](images/img-24-9e3181.png)

![](images/img-25-f65a4a.png)

![](images/img-26-29870a.png)

![](images/img-27-5029f6.png)

![](images/img-28-0ddf8c.png)

![](images/img-29-259c98.png)

![](images/img-25-f65a4a.png)

![](images/img-26-29870a.png)

![](images/img-27-5029f6.png)

![](images/img-28-0ddf8c.png)

![](images/img-29-259c98.png)

![](images/img-25-f65a4a.png)

![](images/img-26-29870a.png)

![](images/img-27-5029f6.png)

![](images/img-28-0ddf8c.png)

![](images/img-29-259c98.png)

![](images/img-30-277705.png)

![](images/img-31-0147af.png)

![](images/img-32-9b2953.png)

![](images/img-33-154e35.png)

![](images/img-34-addfe5.png)

![](images/img-30-277705.png)

![](images/img-31-0147af.png)

![](images/img-32-9b2953.png)

![](images/img-33-154e35.png)

![](images/img-34-addfe5.png)

![](images/img-30-277705.png)

![](images/img-31-0147af.png)

![](images/img-32-9b2953.png)

![](images/img-33-154e35.png)

![](images/img-34-addfe5.png)

![](images/img-35-76d693.png)

![](images/img-36-2c36dd.png)

![](images/img-37-b1bead.png)

![](images/img-38-1abfb1.png)

![](images/img-39-0199aa.png)

![](images/img-35-76d693.png)

![](images/img-36-2c36dd.png)

![](images/img-37-b1bead.png)

![](images/img-38-1abfb1.png)

![](images/img-39-0199aa.png)

![](images/img-35-76d693.png)

![](images/img-36-2c36dd.png)

![](images/img-37-b1bead.png)

![](images/img-38-1abfb1.png)

![](images/img-39-0199aa.png)

![](images/img-20-e3ef49.png)

![](images/img-26-29870a.png)

![](images/img-32-9b2953.png)

![](images/img-38-1abfb1.png)

![](images/img-25-f65a4a.png)

![](images/img-31-0147af.png)

![](images/img-37-b1bead.png)

![](images/img-24-9e3181.png)

![](images/img-30-277705.png)

![](images/img-36-2c36dd.png)

![](images/img-23-6a1bae.png)

![](images/img-29-259c98.png)

![](images/img-35-76d693.png)

![](images/img-22-1ab4ec.png)

![](images/img-28-0ddf8c.png)

![](images/img-34-addfe5.png)

![](images/img-21-d8ce65.png)

![](images/img-27-5029f6.png)

![](images/img-33-154e35.png)

![](images/img-39-0199aa.png)

![](images/img-40-c6b76b.png)

![](images/img-41-3d8516.png)

![](images/img-42-3662f7.png)

![](images/img-43-349f1c.png)

![](images/img-44-855197.png)

![](images/img-40-c6b76b.png)

![](images/img-41-3d8516.png)

![](images/img-42-3662f7.png)

![](images/img-43-349f1c.png)

![](images/img-44-855197.png)

![](images/img-40-c6b76b.png)

![](images/img-41-3d8516.png)

![](images/img-42-3662f7.png)

![](images/img-43-349f1c.png)

![](images/img-44-855197.png)

![](images/img-45-ef54c1.png)

![](images/img-46-dffb25.png)

![](images/img-47-3a4996.png)

![](images/img-48-565d47.png)

![](images/img-49-ddf055.png)

![](images/img-45-ef54c1.png)

![](images/img-46-dffb25.png)

![](images/img-47-3a4996.png)

![](images/img-48-565d47.png)

![](images/img-49-ddf055.png)

![](images/img-45-ef54c1.png)

![](images/img-46-dffb25.png)

![](images/img-47-3a4996.png)

![](images/img-48-565d47.png)

![](images/img-49-ddf055.png)

![](images/img-50-a953f2.png)

![](images/img-51-c83aca.png)

![](images/img-52-447503.png)

![](images/img-53-cd0255.png)

![](images/img-54-91b203.png)

![](images/img-50-a953f2.png)

![](images/img-51-c83aca.png)

![](images/img-52-447503.png)

![](images/img-53-cd0255.png)

![](images/img-54-91b203.png)

![](images/img-50-a953f2.png)

![](images/img-51-c83aca.png)

![](images/img-52-447503.png)

![](images/img-53-cd0255.png)

![](images/img-54-91b203.png)

![](images/img-55-166e6c.png)

![](images/img-56-1f8636.png)

![](images/img-57-e53231.png)

![](images/img-58-a037c7.png)

![](images/img-59-fdaad2.png)

![](images/img-55-166e6c.png)

![](images/img-56-1f8636.png)

![](images/img-57-e53231.png)

![](images/img-58-a037c7.png)

![](images/img-59-fdaad2.png)

![](images/img-55-166e6c.png)

![](images/img-56-1f8636.png)

![](images/img-57-e53231.png)

![](images/img-58-a037c7.png)

![](images/img-59-fdaad2.png)

![](images/img-40-c6b76b.png)

![](images/img-46-dffb25.png)

![](images/img-52-447503.png)

![](images/img-58-a037c7.png)

![](images/img-45-ef54c1.png)

![](images/img-51-c83aca.png)

![](images/img-57-e53231.png)

![](images/img-44-855197.png)

![](images/img-50-a953f2.png)

![](images/img-56-1f8636.png)

![](images/img-43-349f1c.png)

![](images/img-49-ddf055.png)

![](images/img-55-166e6c.png)

![](images/img-42-3662f7.png)

![](images/img-48-565d47.png)

![](images/img-54-91b203.png)

![](images/img-41-3d8516.png)

![](images/img-47-3a4996.png)

![](images/img-53-cd0255.png)

![](images/img-59-fdaad2.png)

## 用 Sites 分享你的工作

从面向商业和企业客户的预览版开始，Codex 现在可以创建并分享交互式的托管网站和应用。

Sites 是一种新的画布，承载你的想法。Codex 可以把你的想法、分析和计划变成看板、规划器、评审工作区、项目板、图库和轻量工具。今天，Sites 可以通过 URL 与工作区中的任何人共享，给团队一个共同的地方去探索工作、贡献意见、跟踪进展，并一起做决定。

让 Codex 为一场即将到来的客户复盘创建一个 site，它就会生成一个交互式网页，包含该账户相关的产品更新、未决问题、使用趋势和下一步。让它从一份财务模型构建一个情景规划器，领导者就能比较不同假设，而不是翻阅文档里的一个个工作表。让它把发布材料变成一个活的中心，团队可以在那里找到最新的信息传达、里程碑、负责人和决策。然后让 Codex 随着细节变化保持 site 更新。

团队不必再让工作去适应单个工具或文件的局限，而是可以创建契合工作的 site。而且 site 不是静态的。它们还能帮助跟踪重大项目的进展、指导客服代表，或者充当团队创意简报的存储库。

我们还在与 Vercel、Wix、Base44、Replit、Lovable、Figma、Webflow 和 Emergent 等早期合作伙伴合作，共同构建 sites 合作伙伴生态。

## 用标注完善你的工作

开发者已经在 Codex 中用标注来完善代码、Markdown 文件和 Codex 创建的网站。借助标注，你指向想要完善的确切部分，告诉 Codex 需要改什么。这种工作方式现在扩展到你所创建的内容，比如文档、表格和幻灯片。

在 site 中选中导航栏，让 Codex 更新字体。在投资论点上高亮一句论断，问 Codex 它出自哪里。在幻灯片上标出一个图表，要求换成更清晰的标签。Codex 会把更新聚焦在你选中的部分，这样你就能在不推倒重来、也不返工你已经满意的部分的情况下完善工作。标注让 Codex 在初稿之后更有用，因为那时工作还需要判断、反馈和迭代。

[视频](https://vimeo.com/1197553037)

## 可用性与上手

面向特定角色的插件正在受支持地区的 Codex 中推出。你可以从 Codex 插件目录安装它们，Codex 会帮你完成设置。Codex 也能帮你自定义插件。对于 Business 和 Enterprise 工作区，[管理员可以控制](https://help.openai.com/articles/20001256)工作区设置中的底层应用权限。

Sites 正通过 Codex 应用向 Business 和 Enterprise 团队推出预览版。[Enterprise 管理员可以在管理员设置中启用 sites](https://developers.openai.com/codex/sites#get-started-with-sites)。

浏览更多关于团队如何使用 Codex 的故事，或者联系我们的团队开始使用。

## 作者

OpenAI
