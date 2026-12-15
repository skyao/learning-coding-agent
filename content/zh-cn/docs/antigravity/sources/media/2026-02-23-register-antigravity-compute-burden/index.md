---
title: "Google Antigravity 在算力重负下跌落"
linkTitle: "Antigravity 封号风波"
date: 2026-02-23
originalTitle: "Google Antigravity falls to Earth under compute burden"
sourceUrl: "https://www.theregister.com/software/2026/02/23/google-antigravity-falls-to-earth-under-compute-burden/4676154"
altUrls: []
author: "Thomas Claburn"
publisher: "The Register"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [开放与价格, 商业与规模, 安全]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去文中的 `REG AD` 广告占位与 `MORE CONTEXT` 推荐列表。原文存为 original.md，已翻译。

**内容摘要**：The Register 报道，每月支付 250 美元 AI Ultra 订阅的用户以及更低消费用户发现，因将 Antigravity 与 OpenClaw、OpenCode 等第三方智能体工具配合使用，账户被暂停。过去几周 Google 以违反服务条款为由切断客户访问，常常没有预警；问题在于第三方封装或 harness 依赖 Google AI 时，其软件并未按重度自主使用定价或配置。Windsurf 联合创始人、现 DeepMind 工程师 Varun Mohan 称封禁源于恶意使用，Antigravity 后端遭大量滥用导致服务质量下降，Google 已封禁 Antigravity 的使用而非其他 Google 服务，并计划让部分不知情用户回归。受影响开发者认为在限额内使用已付费额度不算恶意，且服务条款未明确禁止 OpenClaw 集成；报道将此与 Anthropic 防止订阅账号经第三方服务套利的措施相比较，并认为 Google 免费层与非明确配额使 token 过于易得。

**保留理由**：保留 2026 年 2 月 Antigravity 封禁第三方 harness 用户事件的订阅价格、当事方说法与开发者反应，是资料中少见的开放与价格争议记录。

---

Google Antigravity 在算力重负下跌落

每月支付 250 美元订阅 AI Ultra 的 Google 客户以及消费不那么高的用户惊讶地发现，他们因为将公司的 Antigravity 智能体开发应用和 Gemini 服务与 OpenClaw、OpenCode 等第三方智能体工具配合使用，账户被暂停。

过去几周，Google 一直在以违反服务条款为由切断客户访问，而且往往没有预警。Google 的问题在于，当第三方智能体封装或 harness 在底层依赖 Google AI 时，公司的软件在定价或资源配置上并不一定适合高强度的自主使用。

许多订阅这些 AI 服务的软件开发者在多个[讨论](https://discuss.ai.google.dev/t/account-restricted-without-warning-google-ai-ultra-oauth-via-openclaw/122778/4) [主题](https://discuss.ai.google.dev/t/250-mo-ultra-subscriber-banned-without-warning-the-openclaw-mass-ban-wave-shows-a-systemic-failure-in-googles-developer-support/123015/23)中表达了惊讶，声称他们并不知道自己的行为违反了合同协议，而这些协议他们很可能实际上并未读过。

Windsurf 联合创始人、现 DeepMind 工程师 Varun Mohan 表示，账户封禁源于恶意使用，尽管客户认为这是对他们行为的错误定性。

「我们看到 Antigravity 后端的恶意使用大幅增加，严重降低了我们用户的服务质量，」他在周日的[一条社交媒体帖子](https://x.com/_mohansolo/status/2025766889205739899?s=20)中解释道。

「我们需要找到一条路径，快速切断那些未按预期使用产品的用户的访问。我们理解其中一部分用户并不知道这违反了我们的[服务条款]，我们会为他们提供回归的路径，但我们的容量有限，并且希望对我们的实际用户公平。」

Mohan 随后澄清，Google 封禁的是 Antigravity 的使用，而不是其他 Google 服务。

「将 Antigravity 后端用作其他产品的代理并非预期用途，这些群体中的用户已经压垮了我们的算力，」他解释道。「我们会确保让人们回来，但需要迅速行动，以确保为使用产品的人提供良好体验。」

*The Register* 请 Google 提供恶意使用的示例。我们尚未收到回复。

不满的客户表示怀疑，认为将 Antigravity 和 Gemini CLI 与 OpenClaw 之类的第三方封装或 harness 配合使用，是否能被正当地定性为恶意。

「用户为配额付费，在限额内使用配额，然后被封禁，」AI 工程师 Mohan Prakash 在一条社交媒体[帖子](https://x.com/mohanp_ai/status/2025801195567112203?s=20)中说。「这不是恶意，这是在用你卖给他们的产品。真正的问题在于[服务条款]没有明确禁止 OpenClaw 集成，所以用户以为这是允许的。如果你不想要 harness 集成，就像 Anthropic 那样返回错误——这种使用模式不被允许。无预警封禁付费客户，失去信任的速度比失去容量的速度还快。」

Google 的账户清理行动紧随 [Anthropic 采取的类似措施](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access/)，后者旨在防止用户将订阅账户（而不是其成本更高的 API）连接到第三方服务，以进行 token 价格套利。

看起来 Google 通过免费层账户和不明确的配额让机器学习模型 token 变得过于容易获得。结果，当开发者通过第三方软件运行其 AI 服务时，公司没有为带来的算力需求或成本做好准备。

这印证了许多人[已经观察到的](https://www.wheresyoured.at/why-everybody-is-losing-money-on-ai/)现象——AI 公司正以远低于成本的价格出售 token 来获取市场份额，希望他们能比竞争对手花更多钱，直到竞争对手消失，然后他们就能提高价格。 ®
