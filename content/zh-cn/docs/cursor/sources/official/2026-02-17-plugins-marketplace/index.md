---
title: "Cursor 推出插件与插件市场"
linkTitle: "插件与 Marketplace"
date: 2026-02-17
originalTitle: "Extend Cursor with plugins"
sourceUrl: "https://cursor.com/blog/marketplace"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 扩展机制]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 宣布支持插件，插件可打包 MCP 服务器、skills、subagents、rules 和 hooks 等能力，让 Agent 连接外部工具并获取新知识。首批插件来自 Amplitude、AWS、Figma、Linear、Stripe 等合作伙伴，覆盖规划与设计、订阅与支付、服务与基础设施、数据与分析等产品开发生命周期。用户可以在 Cursor Marketplace 发现和安装预置插件，也可以创建并分享自己的插件。Cursor 还发布了内部工作流插件 Cursor Team Kit，并计划推出面向组织内部共享、带集中治理和安全控制的私有团队市场。

**保留理由**：说明插件的组成原语、首批合作伙伴与覆盖场景、发布渠道，以及私有团队市场的后续计划。

---

用插件扩展 Cursor

Cursor 现在支持插件，使智能体（agents）能够连接外部工具并学习新知识。插件打包了 MCP 服务器（MCP servers）、技能（skills）、子智能体（subagents）、规则（rules）和钩子（hooks）等能力，用自定义功能扩展智能体。

我们从一组经精心挑选的合作伙伴插件开始，合作伙伴包括 Amplitude、AWS、Figma、Linear 和 Stripe。这些插件覆盖产品开发生命周期，让 Cursor 能够部署服务、实现支付、运行高级测试等。

你可以在 [Cursor Marketplace](https://cursor.com/marketplace) 发现并安装预置插件，也可以创建自己的插件并[与社区分享](https://cursor.com/marketplace/publish)。

![覆盖整个开发生命周期的插件](images/img-01-98cabc.png)![覆盖整个开发生命周期的插件](images/img-02-00c4f7.png)

### 覆盖整个开发生命周期的插件

插件让 Cursor 能更有效地使用你的团队已经依赖的工具。这让你在生成代码的同一个地方编排整个产品开发生命周期。

#### **规划与设计**

通过 [Linear 插件](https://cursor.com/marketplace/linear)访问 issue、项目和文档。

[视频：演示（Mux 播放 ID llBTFuPgMZqBIeT701J2ZDaEuL7BB8AgHfUFijQiBnQo）](https://stream.mux.com/llBTFuPgMZqBIeT701J2ZDaEuL7BB8AgHfUFijQiBnQo.m3u8)

通过 [Figma 插件](https://cursor.com/marketplace/figma)把设计转化为代码。

[视频：演示（Mux 播放 ID a9n7P8X5zSi3UvUATisn01QwcaKvgiESgWp1eQo1Urf4）](https://stream.mux.com/a9n7P8X5zSi3UvUATisn01QwcaKvgiESgWp1eQo1Urf4.m3u8)

#### **订阅与支付**

通过 [Stripe 插件](https://cursor.com/marketplace/stripe)构建支付集成。

[视频：演示（Mux 播放 ID hgGPQA02l68UgX9RyeMABJ00HYEniaPaR02QMijVf9vepE）](https://stream.mux.com/hgGPQA02l68UgX9RyeMABJ00HYEniaPaR02QMijVf9vepE.m3u8)

> Stripe 插件让 Cursor 理解 Stripe 集成应该如何构建。它使用 Stripe 的 API 创建了产品、价格和支付链接，然后几乎立刻交付了一个可用的应用。这是构建和测试 Stripe 集成快得多的方式。

Gus Nguyen

Stripe 高级软件工程师

#### **服务与基础设施**

通过 [AWS](https://cursor.com/marketplace/aws)、[Cloudflare](https://cursor.com/marketplace/cloudflare) 和 [Vercel](https://cursor.com/marketplace/vercel) 插件在 Cursor 中部署和管理基础设施。

[视频：演示（Mux 播放 ID p902zXSj2QRoMQuOz88SyBDU01o00gt9cSoM1d82JNqGho）](https://stream.mux.com/p902zXSj2QRoMQuOz88SyBDU01o00gt9cSoM1d82JNqGho.m3u8)

> Cursor 现在了解我们的 React 最佳实践，并且可以直接从编辑器部署到预览或生产环境。

Elliot Dauber

Vercel 软件工程师

#### **数据与分析**

通过 [Databricks](https://cursor.com/marketplace/databricks)、[Snowflake](https://cursor.com/marketplace/snowflake)、[Amplitude](https://cursor.com/marketplace/amplitude) 和 [Hex](https://cursor.com/marketplace/hex) 插件查询生产数据并呈现洞察。

[视频：演示（Mux 播放 ID 81st8nCdZSQ00ppu9AhKAX33W00pjslP4NwIAJ4S6yEe00）](https://stream.mux.com/81st8nCdZSQ00ppu9AhKAX33W00pjslP4NwIAJ4S6yEe00.m3u8)

> 借助 Amplitude 插件，Cursor 可以引入丰富的行为上下文、分析增长仪表盘、综合客户反馈，并把这些洞察转化为具体建议。我甚至可以让 Cursor 立即起草一个 PR。

Frank Lee

Amplitude 首席产品经理

### 构建并分享你自己的插件

你也可以构建自己的插件并在 Cursor Marketplace 上分享。插件组合了一个或多个智能体用来执行任务的原语（primitive）：

- [技能（Skills）](https://cursor.com/docs/skills)：智能体可以发现并运行的领域特定提示词和代码
- [子智能体（Subagents）](https://cursor.com/docs/subagents)：让 Cursor 能够并行完成任务的专门化智能体
- [MCP 服务器（MCP servers）](https://cursor.com/docs/mcp)：将 Cursor 连接到外部工具或数据源的服务
- [钩子（Hooks）](https://cursor.com/docs/hooks)：让你观察和控制智能体行为的自定义脚本
- [规则（Rules）](https://cursor.com/docs/rules)：用于维护编码标准和偏好的系统级指令

我们正在接受[插件提交](https://cursor.com/marketplace/publish)，并期待看到社区构建的插件。我们还发布了一些 Cursor 自己构建的插件。看看 [Cursor Team Kit](https://cursor.com/marketplace/cursor/cursor-team-kit)，安装我们最喜欢的用于 CI、代码评审和测试的内部工作流。

### 即将推出

我们正在开发私有团队市场，让组织能够在内部共享插件，并带有集中治理和安全控制。

在我们的[文档](https://cursor.com/docs/plugins)中进一步了解插件。
