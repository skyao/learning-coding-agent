---
title: "OpenCode：全球最流行开源编程智能体背后的故事"
linkTitle: "公司背景"
date: 2026-01-13
originalTitle: "OpenCode: The background story on the most popular open source coding agent in the world"
sourceUrl: "https://techfundingnews.com/opencode-the-background-story-on-the-most-popular-open-source-coding-agent-in-the-world/"
altUrls: []
author: "Akansha Dimri"
publisher: "Tech Funding News"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [商业与规模, 开放与价格]
products: [opencode]
reprintUrl: "https://web.archive.org/web/20261107063122/https://techfundingnews.com/opencode-the-background-story-on-the-most-popular-open-source-coding-agent-in-the-world/"
dateNote: "date 取原文标注的发布时间；原站无法直接访问，存档依据 Wayback 快照（2026-11-07）。"
---

{{< source-info >}}

**收录说明**：原站对直接下载返回 403，按用户的长期授权改用 Wayback 快照（2026-11-07 06:31 UTC），正文取自 `.entry-content`；删去页首广告与文末推荐。`date` 取原文标注的发布时间。

**内容摘要**：2026 年 1 月 13 日发布。文章称 OpenCode 上线五个月达到 65 万月活用户和 5 万 GitHub star，通过托管模型的 OpenCode Zen 获得数百万美元年化收入，用户中包括 Cloudflare 等企业。CEO Jay V 与 CTO Frank Wang 在滑铁卢大学第一周结识，此前共同创办 Anomaly 与 SST，2021 年带 SST 进入 Y Combinator，SST 在 demo day 后融资 100 万美元、增长到 2.5 万 star 并于 2025 年实现盈利。团队在 SST 期间做终端界面，还推出完全为终端设计的咖啡订阅服务 Terminal，第一年销售额超过 10 万美元。OpenCode 于 6 月 19 日与 Dax Raad、Adam Elmore 一同发布，从第一天起就支持任意模型与提供商，团队同时维护 models.dev；Jay 称它是唯一无需注册或信用卡即可直接使用的主要编程智能体，项目有 500 名贡献者。

**保留理由**：把用户量、star、贡献者与 Zen 营收放在一起给出成组数字，并交代创始人从 SST、Terminal 到 OpenCode 的沿革，是官方文档与发布说明里没有的公司侧背景。

---

OpenCode 的 Jay V 及其团队如何打造出一款开发者工具，在五个月内从零增长到 650,000 月活用户——以及为什么 Cloudflare 等企业正在关注。

在一个每家大型科技公司都在竞相打造专有 AI 编程助手的时代，Jay V 却押了相反的一注。作为 [OpenCode](https://opencode.ai/) 的 CEO，Jay 带领公司成为全球最流行的开源编程智能体——上线仅五个月就达到 650,000 月活用户和 50,000 个 GitHub star。该平台通过其托管模型服务 OpenCode Zen 产生数百万美元的年化收入，如今用户既包括 Cloudflare 等企业，也包括数十万名个人开发者。

但 Jay 打造 OpenCode 的道路揭示了一位多年来一直在有条不紊地为这一刻做准备的创始人。

### **滑铁卢大学的渊源**

Jay 与联合创始人兼 CTO Frank Wang 的合作始于他们在滑铁卢大学的第一周，这是加拿大顶尖的工程学院之一。两人共同创办了他们的第一家公司 Anomaly，Jay 任 CEO，Frank 任 CTO——这种分工后来证明非常持久。2021 年，他们带着下一家创业公司 Serverless Stack（SST）进入 Y Combinator，获得了 PayPal、LinkedIn、Yelp 和 YouTube 创始人的支持。

[SST](https://sst.dev/) 是一个用于构建云应用的开源框架，在 [demo day 之后](https://techcrunch.com/2021/07/23/serverless-stack-raises-1m-for-open-source-application-framework/)融资 100 万美元，并增长到 25,000 个 GitHub star，于 2025 年实现盈利。「我们很早就学到，开发者非常在意他们能够信任、修改并真正拥有的工具，」Jay 解释道。「SST 证明了开源基础设施工具存在巨大市场，但它也教会了我们如何打造开发者真正喜欢使用的产品。」

在 SST 的那些年里，团队做了一个看似不寻常的副业押注：构建基于终端的用户界面。他们为 SST 开发了 TUI（终端用户界面，Terminal User Interface），甚至推出了 [Terminal](https://www.terminal.shop/)，一个完全为终端设计的咖啡订阅服务，第一年销售额超过 100,000 美元。这些终端优先设计的实验后来证明很有先见之明。

### **读懂市场**

当 Claude Code 和类似的 AI 编程助手开始获得关注时，Jay 发现了一个战略空白。「我们看到两大趋势正在汇聚，」他说。「第一，AI 编程模型将爆发式增长，不再仅限于 Anthropic 或 OpenAI。第二，开发者将要求提供开源替代品，以对抗被锁定的专有工具。」

这一洞察促使 Jay 在 6 月 19 日与 Frank、Dax Raad（一位早期 SST 用户，2021 年加入并成为联合创始人）以及朋友 Adam Elmore 一起推出了 OpenCode。与 Cursor 或 Claude Code 不同，OpenCode 从第一天起就设计为可与每一种 AI 模型和提供商配合。为支持这一愿景，团队维护着 [models.dev](https://models.dev/)，这是可用 AI 模型的最大数据库。

「OpenCode 不是一款 AI 产品，」Jay 澄清道。「它是一款旨在使用 AI 的产品。这一区别很重要，因为我们并不是在押注某个单一模型或提供商获胜。我们押注的是开发者想要灵活性和控制权。」

### **零摩擦理念**

Jay 在消费产品方面的背景体现在 OpenCode 的入门体验中：它是唯一无需注册或提供信用卡信息即可立即使用的主要编程智能体。这种零摩擦方法呼应了 Terminal 在消费市场成功中获得的经验，并将其应用到开发者工具中。

「与大多数 CEO 相比，我更深入地参与产品和设计，」Jay 指出。「每一个重大决策——从我们的定价模式到我们的集成策略——都会经过我的办公桌。当你为开发者构建产品时，产品体验就是一切。」

这种灵活性超越了入门体验。竞争对手提供封闭源代码、难以配置的解决方案，而 OpenCode 的开源架构使其能够在众多环境中工作，并与现有工具集成。这促成了光谱两端的采用：测试新 AI 模型的个人开发者，以及像 Cloudflare 这样实施定制化工作流的财富 500 强（Fortune 500）企业。

### **在快节奏市场中的战略领导**

作为 CEO，Jay 的职责涵盖战略愿景、重大转型、融资，以及日益增多的企业销售。OpenCode 在上线数月内完成了一轮未披露金额的融资——这既验证了产品的吸引力，也验证了 Jay 向投资者阐述公司定位的能力。

凭借开源项目的 500 名贡献者以及通过 [OpenCode Zen](https://opencode.ai/zen) 不断扩大规模的收入，Jay 和 Frank 正在应对一种不同类型的增长挑战。「我们正处于一个拐点，」Jay 观察到。「早期的定位押注得到了回报——现在有数十个具有竞争力的 AI 模型，开发者对供应商锁定越来越持怀疑态度。但要在扩展到 650,000 名用户的同时保持我们的开源精神，需要持续的战略校准。」

Jay 和 Frank 之间的分工依然清晰而有效。Frank 负责基础设施、工程决策和企业实施，Jay 负责设定总体方向、在转型上做最终决定，并越来越多地把时间花在企业销售上——这认识到 OpenCode 的灵活性优势对大型组织最有价值。

### **开源优势**

Jay 和 Frank 关于开发者会选择开源工具而非专有替代品的论点，正在大规模实践中得到验证。「SST 的成功向我们表明开源是可以盈利的，」Jay 说。「但 OpenCode 的运作规模不同。我们看到，当你消除摩擦、提供真正的灵活性，并让开发者查看底层，采用可以呈爆发式增长。」

数字支持这一观点：五个月内达到 650,000 月活用户，是开发者工具领域最快的采用曲线之一。50,000 个 GitHub star 和 500 名贡献者表明社区积极参与，而不只是被动使用——开发者正在积极扩展和改进该平台。

对于 Jay 和 Frank 来说，从滑铁卢的第一周到领导全球最流行的开源编程智能体，这段旅程体现了一贯的理念：打造开发者真正想要的工具，将开源作为竞争优势，并始终不渝地专注于产品质量。随着 AI 编程助手成为软件开发的必备条件，他们对开放和灵活的押注正让 OpenCode 不仅成为一种替代方案，更成为未来数年开发者与 AI 模型协作方式的基础。

在一个许多初创公司追逐专有护城河的市场中，Jay、Frank 和 OpenCode 团队打造了不同的东西：一个价值恰恰因为拒绝锁定任何人而不断增长的平台。
