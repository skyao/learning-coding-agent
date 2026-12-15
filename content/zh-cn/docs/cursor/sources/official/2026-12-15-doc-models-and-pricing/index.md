---
title: "模型与定价"
linkTitle: "模型与定价"
date: 2026-12-15
originalTitle: "Models & pricing"
sourceUrl: "https://docs.grok.com/build/agents-window/models-and-pricing"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 模型, 商业与规模]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Grok Build 支持 Anthropic、Google、SpaceXSI 等前沿模型，并作为 The X Subscription 的一部分销售，付费计划的每周用量池在 Grok 与 Grok Build 间共享，覆盖 Grok 4.7、4.6、4.5 与 Composer 2.5，第三方模型不在池内。计划分为 Free、Plus、Premium、Super、Ultra、Teams 和 Enterprise，其中 Premium 为 4x Plus、Super 为 15x Plus、Ultra 为 50x Plus，Plus 仅支持自有模型且固定 Fast 关闭、effort 为 medium、Grok 4.7 使用 256k 上下文。页面列出各模型每百万 token 的输入、缓存写入、缓存读取与输出价格，以及旧模型价格和区域数据驻留加收 10% 的规则。Teams 和 Enterprise 对符合条件的第三方模型请求额外收取 $0.25/百万 token 的 Grok Build Token Rate，缓存读取价低于 $0.10/百万 token 的第三方模型豁免。Auto 分为 Cost、Balance、Intelligence 三种模式，个人计划仅有 Cost；旧版计划使用月度用量池与 on-demand，旧版请求制计划还提供加价 20% 的 Max Mode。

**保留理由**：提供完整计划对比、每周用量池与第三方模型定价表、充值与支出上限、团队计费、Token Rate 规则及各 Auto 模式计费方式的说明。

---

模型与定价

Grok Build 支持来自 Anthropic、Google、SpaceXSI 等的前沿模型。Grok Build 作为 [The X Subscription](/x-subscription/overview) 的一部分销售，这一个订阅涵盖 Grok、Grok Build 和 X。付费计划包含一定额度的每周用量池（weekly pool），用于包含的模型，并在 Grok 与 Grok Build 之间共享。第三方模型不包含在内；在 Premium 及以上计划中，你可以按 API 标价（API list price）使用它们，费用从预付费额度（prepaid credit）中扣除。

> [!NOTE]
>
> 你使用的是 Pro、Pro+、Ultra、Start，还是 Teams Standard 或 Premium 席位？那些是[旧版计划（legacy plans）](/build/agents-window/account/pricing/legacy-cursor-plans)。它们会保持原样继续工作，带有两个月度用量池和按需用量（on-demand usage）。

## 计划

| 计划 | 包含的用量 | 第三方模型 |
| :--- | :--- | :--- |
| **Free** | 有限 | 不可用 |
| **Plus** | 基础 | 不可用 |
| **Premium** | 4x Plus | 按 API 标价，从预付费额度扣除 |
| **Super** | 15x Plus | 按 API 标价，从预付费额度扣除 |
| **Ultra** | 50x Plus | 按 API 标价，从预付费额度扣除 |
| **Teams** | 与席位的层级匹配 | 按 API 标价加上符合条件的模型上的 [Grok Build Token Rate](#grok-build-token-rate) |
| **Enterprise** | 池化 | 按 API 标价加上符合条件的模型上的 Grok Build Token Rate |

每月和每年的价格（不含税）见 [The X Subscription 定价](/x-subscription/pricing)。

* **Free。** 用量有限的 Agent 和 Chat。
* **Plus。** 使用 Grok Build 自有模型（Grok 4.7、Grok 4.6、Grok 4.5 和 Composer 2.5）的 Agent，采用固定设置：Fast 关闭、effort 为 medium，且 Grok 4.7 使用 256k 上下文窗口。还包含 Grok Chat、Voice、Imagine、Build 和 Grok API 访问。不包含 Auto、Cloud Agents、Automations、Bugbot、Origin、第三方模型或你自己的 API 密钥。
* **Premium。** 包含 Plus 的一切，用量为 4 倍。新增 Cloud Agents 和 Automations、在 [Origin](/build/agents-window/origin) 上的代码托管、使用 [Bugbot](/build/agents-window/bugbot) 的代码评审、按 API 标价使用的第三方模型，以及 Grok Bot。
* **Super。** 包含 Premium 的一切，用量为 15x Plus，并在高峰时段享有优先模型访问。
* **Ultra。** 包含 Super 的一切，用量为 50x Plus，并最早获得新产品和新模型。

Premium 适合新的 Agent 用户，Super 适合每天使用 Agent 的用户，Ultra 适合运行多个智能体或 Automations 的高级用户。完整功能对比（包括 Grok 和 X 的权益）见 [grok.com/pricing](https://grok.com/pricing)。

## 包含的用量

每个付费计划都为包含的模型提供一个用量池。该池在你的订阅内的所有使用之间共享：编辑器中的 Agent、Grok Build TUI、Cloud Agents、Grok Bot 以及 Grok 应用。它每周刷新，所以某一天用量很大也不会耗尽你整月的额度。

不同模型从池中扣减的速率不同。你剩余的用量和下次重置日期显示在编辑器设置中，以及 [grok.com/dashboard](https://grok.com/dashboard) 的 **Usage** 下。

### 包含的模型

该池涵盖 Grok 4.7、Grok 4.6、Grok 4.5 和 Composer 2.5。在 Teams 和 Enterprise 计划上，[Grok Build Router](/build/agents-window/cursor-router) 会根据你的优化模式，为每个 Balance 或 Intelligence 请求在包含的模型和第三方模型之间做选择；路由到第三方模型时按[第三方用量](#third-party-models)计费。

* Composer 2.5（SpaceXSI）：输入 $0.5/M，缓存写入 -，缓存读取 $0.2/M，输出 $2.5/M

* Composer 2.5 (Fast)（SpaceXSI）：输入 $3/M，缓存写入 -，缓存读取 $0.5/M，输出 $15/M

* Grok 4.5（SpaceXSI）：输入 $2/M，缓存写入 -，缓存读取 $0.5/M，输出 $6/M

* Grok 4.5 (Fast)（SpaceXSI）：输入 $4/M，缓存写入 -，缓存读取 $1/M，输出 $18/M

* Grok 4.6（SpaceXSI）：输入 $2/M，缓存写入 -，缓存读取 $0.5/M，输出 $6/M

* Grok 4.6 (Fast)（SpaceXSI）：输入 $4/M，缓存写入 -，缓存读取 $1/M，输出 $12/M

* Grok 4.7（SpaceXSI）：输入 $2/M，缓存写入 -，缓存读取 $0.5/M，输出 $6/M

* Grok 4.7 (Fast)（SpaceXSI）：输入 $4/M，缓存写入 -，缓存读取 $1/M，输出 $12/M

* Grok 4.7 500k（SpaceXSI）：输入 $4/M，缓存写入 -，缓存读取 $1/M，输出 $12/M

* Grok 4.7 500k (Fast)（SpaceXSI）：输入 $6/M，缓存写入 -，缓存读取 $1.5/M，输出 $18/M

这些费率适用于你购买超出每周用量池的额外用量时。

## 第三方模型

像 Claude 和 Gemini 这样的第三方模型不属于包含的用量池。在 Premium 及以上计划中，它们可在 Grok Build 中以模型的 API 标价从第一次请求起使用，费用从你的[预付费额度](#top-ups-and-spending-caps)中扣除。Plus 和 Free 不包含第三方模型。

### 模型定价

所有价格均按每百万 token 计：

* Claude Fable 5.2（Anthropic）：输入 $8/M，缓存写入 $10/M，缓存读取 $0.2/M，输出 $40/M

* Claude Haiku 5.5（Anthropic）：输入 $0.1/M，缓存写入 $0.125/M，缓存读取 $0.01/M，输出 $0.5/M

* Claude Opus 5.5（Anthropic）：输入 $4/M，缓存写入 $5/M，缓存读取 $0.2/M，输出 $20/M

* Claude Sonnet 5.5（Anthropic）：输入 $2/M，缓存写入 $2.5/M，缓存读取 $0.1/M，输出 $10/M

* Gemini 3.1 Pro（Google）：输入 $2/M，缓存写入 -，缓存读取 $0.2/M，输出 $12/M

* Gemini 3.8 Flash（Google）：输入 $0.75/M，缓存写入 -，缓存读取 $0.075/M，输出 $3.75/M

* Gemini 4 Argon（Google）：输入 $4/M，缓存写入 -，缓存读取 $0.2/M，输出 $20/M

* Gemini 4 Carbon（Google）：输入 $4/M，缓存写入 -，缓存读取 $0.2/M，输出 $20/M

* Gemini 4 Hydrogen（Google）：输入 $1.5/M，缓存写入 -，缓存读取 $0.075/M，输出 $7.5/M

* Gemini 4 Neon（Google）：输入 $3/M，缓存写入 -，缓存读取 $0.15/M，输出 $15/M

* GPT-6 Astra（OpenAI）：输入 $10/M，缓存写入 $12.5/M，缓存读取 $1/M，输出 $50/M

* GPT-6 Luna（OpenAI）：输入 $0.1/M，缓存写入 $0.125/M，缓存读取 $0.01/M，输出 $0.5/M

* GPT-6 Sol（OpenAI）：输入 $2/M，缓存写入 $2.5/M，缓存读取 $0.2/M，输出 $10/M

* GPT-6.1 Sol（OpenAI）：输入 $2/M，缓存写入 $2.5/M，缓存读取 $0.1/M，输出 $10/M

* GPT-6.1 Terra（OpenAI）：输入 $1/M，缓存写入 $1.25/M，缓存读取 $0.05/M，输出 $5/M

* GPT-6.2 Astra（OpenAI）：输入 $8/M，缓存写入 $10/M，缓存读取 $0.4/M，输出 $40/M

* GPT-6.2 Sol（OpenAI）：输入 $2/M，缓存写入 $2.5/M，缓存读取 $0.1/M，输出 $10/M

* GPT-6.3 Astra（OpenAI）：输入 $8/M，缓存写入 $10/M，缓存读取 $0.4/M，输出 $40/M

* Muse Ember 1.1（Meta）：输入免费，缓存写入 -，缓存读取免费，输出免费

* Muse Wonder（Meta）：输入 $4/M，缓存写入 -，缓存读取 $0.2/M，输出 $20/M

选择加入区域数据驻留（regional data residency）会对符合条件的模型的定价加收 10%。关于支持的区域、模型、功能和数据驻留政策的详情，见[隐私与数据治理（Privacy and Data Governance）](/build/agents-window/enterprise/privacy-and-data-governance)。

### 较旧的模型

这些第三方模型不再出现在模型列表中。有些已退役，有些你仍然可以在模型选择器（model picker）中选择。你仍然可以选择的模型会按这些费率计费，方式与上面的模型相同。所有价格均按每百万 token 计：

* Claude 4 Sonnet（Anthropic）：输入 $3/M，缓存写入 $3.75/M，缓存读取 $0.3/M，输出 $15/M

* Claude 4 Sonnet 1M（Anthropic）：输入 $6/M，缓存写入 $7.5/M，缓存读取 $0.6/M，输出 $22.5/M

* Claude 4.5 Haiku（Anthropic）：输入 $1/M，缓存写入 $1.25/M，缓存读取 $0.1/M，输出 $5/M

* Claude 4.5 Opus（Anthropic）：输入 $5/M，缓存写入 $6.25/M，缓存读取 $0.5/M，输出 $25/M

* Claude 4.5 Sonnet（Anthropic）：输入 $3/M，缓存写入 $3.75/M，缓存读取 $0.3/M，输出 $15/M

* Claude 4.6 Opus（Anthropic）：输入 $5/M，缓存写入 $6.25/M，缓存读取 $0.5/M，输出 $25/M

* Claude 4.6 Sonnet（Anthropic）：输入 $3/M，缓存写入 $3.75/M，缓存读取 $0.3/M，输出 $15/M

* Claude 4.7 Opus（Anthropic）：输入 $5/M，缓存写入 $6.25/M，缓存读取 $0.5/M，输出 $25/M

* Claude Fable 5（Anthropic）：输入 $10/M，缓存写入 $12.5/M，缓存读取 $1/M，输出 $50/M

* Claude Fable 5.1（Anthropic）：输入 $10/M，缓存写入 $12.5/M，缓存读取 $0.25/M，输出 $50/M

* Claude Opus 4.7 (fast mode)（Anthropic）：输入 $30/M，缓存写入 $37.5/M，缓存读取 $3/M，输出 $150/M

* Claude Opus 4.8（Anthropic）：输入 $5/M，缓存写入 $6.25/M，缓存读取 $0.5/M，输出 $25/M

* Claude Opus 5（Anthropic）：输入 $5/M，缓存写入 $6.25/M，缓存读取 $0.5/M，输出 $25/M

* Claude Sonnet 5（Anthropic）：输入 $2/M，缓存写入 $2.5/M，缓存读取 $0.2/M，输出 $10/M

* DeepSeek V4.1 Flash 1017（DeepSeek）：输入 $0.3/M，缓存写入 -，缓存读取 $0.006/M，输出 $1.2/M

* Gemini 2.5 Flash（Google）：输入 $0.3/M，缓存写入 -，缓存读取 $0.03/M，输出 $2.5/M

* Gemini 3 Flash（Google）：输入 $0.5/M，缓存写入 -，缓存读取 $0.05/M，输出 $3/M

* Gemini 3 Pro（Google）：输入 $2/M，缓存写入 -，缓存读取 $0.2/M，输出 $12/M

* Gemini 3 Pro Image Preview（Google）：输入 $2/M，缓存写入 -，缓存读取 $0.2/M，输出 $12/M

* Gemini 3.5 Flash（Google）：输入 $1.5/M，缓存写入 -，缓存读取 $0.15/M，输出 $9/M

* Gemini 3.5 Flash Lite（Google）：输入 $0.3/M，缓存写入 -，缓存读取 $0.03/M，输出 $2.5/M

* Gemini 3.6 Flash（Google）：输入 $1.5/M，缓存写入 -，缓存读取 $0.15/M，输出 $7.5/M

* Gemini 3.7 Flash（Google）：输入 $0.75/M，缓存写入 -，缓存读取 $0.075/M，输出 $3.75/M

* GLM 5.2（Z.ai）：输入 $1.4/M，缓存写入 -，缓存读取 $0.26/M，输出 $4.4/M

* GLM 5.3（Z.ai）：输入 $1.4/M，缓存写入 -，缓存读取 $0.26/M，输出 $4.4/M

* GLM 5.3 Flash（Z.ai）：输入 $0.15/M，缓存写入 -，缓存读取 $0.029/M，输出 $0.5/M

* Kimi K2.7 Code（Moonshot）：输入 $0.95/M，缓存写入 -，缓存读取 $0.19/M，输出 $4/M

* Kimi K3（Moonshot）：输入 $3/M，缓存写入 -，缓存读取 $0.3/M，输出 $15/M

* Muse Spark 1.3（Meta）：输入 $1.25/M，缓存写入 -，缓存读取 $0.15/M，输出 $4.25/M

## 充值与支出上限

充值（top-up）为你的订阅添加预付费额度。额度用于支付两类额外用量：

* Grok Build 中的**第三方模型**，从第一次请求起按 API 标价计费。
* **超出每周用量池的包含模型**，按上表中的费率计费。

你可以按需购买额度，或者开启 **Auto Top-up**，在余额低于你设定的阈值时自动补充。**每月额外用量上限（monthly additional usage limit）** 限制你每月可消费的付费额外用量，无论你持有多少额度。这三项都可以在 [grok.com/dashboard/billing](https://grok.com/dashboard/billing) 的 **Additional usage credits** 下管理。在 Teams 中，管理员管理一个共享的预付费余额和整个团队共用的一个上限。

### 达到上限时会发生什么？

当你的每周用量池用完时，你可以：

* **等待重置。** 你的用量池每周刷新。
* **使用预付费额度。** 通过充值或 Auto Top-up，按相同的每模型费率继续工作。
* **升级计划。** 升级到更高层级以获得更大的每周用量池。

请求的质量或速度永远不会被降级。关于如何查看用量以及限额通知含义，见[用量与限制](/build/agents-window/help/models-and-usage/usage-limits)。

## Teams

Teams 按席位定价。每位成员获得一个 Premium、Super 或 Ultra 席位，价格和每周用量与对应的个人计划相同，你可以在一个团队中混合使用不同层级的席位。Plus 不适用于团队。

团队计划增加了集中计费和管理、用于内部规则、技能和插件的团队市场（team marketplace）、用量分析、团队范围的隐私模式强制执行、自定义 Chat 数据保留，以及 SAML/OIDC SSO。Enterprise 增加了跨 Grok 和 Grok Build 的池化用量、发票、SCIM、细粒度支出控制，以及高级安全控制。

Grok Build 向任何乐意自助服务的客户推荐 Teams，向需要优先支持、池化用量、发票、SCIM 或高级安全控制的客户推荐 [Enterprise](https://cursor.com/contact-sales?source=docs-models-pricing)。在[团队定价](/build/agents-window/account/teams/pricing)中了解更多。

## Grok Build token 费率

在 Teams 和 Enterprise 计划上，符合条件的第三方模型请求会包含每百万 token $0.25 的 Grok Build Token Rate。此费率适用于额外用量和自带密钥（BYOK）用量的模型 API 定价之上。个人计划无需支付。

当你直接选择符合条件的第三方模型时，以及当 Grok Build Router（Balance 或 Intelligence）路由到某个第三方模型时，都会适用此费率。它适用于输入 token、输出 token 和缓存 token。

Grok Build Token Rate 不适用于包含的模型（包括 Grok 和 Composer），也不适用于 Cost 模式请求。

Grok Build Token Rate 也不适用于这样的第三方模型：其在所有定价层级的缓存读取价格都严格低于每百万 token $0.10。当你使用自己的 API 密钥时，此项豁免同样适用。

## Auto 模式

Auto 有三种模式：Cost、Balance 和 Intelligence。关于这些模式如何工作，见 [Grok Build Router](/build/agents-window/cursor-router)。

Cost 模式（经典 Auto）按包含模型请求计费，无论由哪个模型提供服务，都从你的每周用量池中扣减。在开启 Grok Build Router 的 Teams 和 Enterprise 上，Balance 和 Intelligence 按所路由模型的标价计费：路由到包含模型时从每周用量池扣减，路由到第三方模型时属于第三方用量，从预付费额度中支付。个人计划只有 Cost 模式。每模型费率见[模型定价](#model-pricing)。在 Teams 和 Enterprise 上，Balance 或 Intelligence 路由到第三方模型时，除非该模型在所有定价层级的缓存读取价格都严格低于每百万 token $0.10，否则还会产生 [Grok Build Token Rate](#grok-build-token-rate)。Cost 模式不会。

## 旧版计划

Hobby、Start、Pro、Pro+、Ultra 以及 Teams Standard 和 Premium 席位继续为现有客户保留。它们包含两个月度用量池，包含的模型（Included Models）和其他模型（Other Models），并使用按需用量而不是充值。关于它们如何工作以及如何对应到 The X Subscription，见[旧版计划](/build/agents-window/account/pricing/legacy-cursor-plans)。

## 旧版按请求计费

### Max 模式

Max Mode 仅在旧版按请求计费的计划上提供。它把模型的上下文窗口扩展到默认限制之外，并按模型 API 费率加收 20% 计费。详情见[旧版计划上的 Max Mode](/build/agents-window/help/ai-features/max-mode)。

## 常见问题

**我的每周用量池与 Grok 共享吗？**

是的。Grok Chat、Imagine、Voice、Grok Bot 和 Grok Build 都从同一个包含模型每周用量池中扣减。各产品的用量费率不同。Grok API 单独计费，不从该池中扣减。

**我可以在 Plus 上使用第三方模型吗？**

不可以。Plus 仅包含 Grok Build 自有模型（Grok 4.7、Grok 4.6、Grok 4.5 和 Composer 2.5），采用固定设置。升级到 Premium 或更高层级才能使用第三方模型（按 API 标价从预付费额度中计费），并选择 Fast 模式和 effort 级别。

**哪些模型可以免除 Grok Build Token Rate？**

在 Teams 和 Enterprise 上，在所有定价层级的缓存读取价格都严格低于每百万 token $0.10 的第三方模型可以豁免，包括使用你自己的 API 密钥时。包含的模型和 Cost 模式请求也可豁免。个人计划无需支付该费率。

**模型托管在哪里？**

模型由模型提供商、可信合作伙伴或 Grok Build 托管。详情见[子处理者（sub-processors）](https://trust.cursor.com/subprocessors)列表。

**在哪里可以找到定价条款？**

关于企业定价详情、计费条款和费用计算，见[定价政策（Pricing Policy）](https://cursor.com/terms/pricing)。
