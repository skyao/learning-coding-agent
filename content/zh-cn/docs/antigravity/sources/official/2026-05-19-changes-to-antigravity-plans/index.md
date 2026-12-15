---
title: "Antigravity 方案变更"
linkTitle: "方案与价格调整"
date: 2026-05-19
originalTitle: "Changes to Antigravity plans"
sourceUrl: "https://antigravity.google/blog/changes-to-antigravity-plans/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [开放与价格]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：介绍 Antigravity 个人订阅方案调整：新增 $100/月的 Google AI Ultra 方案，并将最高档 AI Ultra 从 $250/月降至 $200/月，原有方案为 $20/月 Pro 和 $250/月 Ultra。Gemini Flash 与 Gemini Pro 的独立限额合并为按 API 定价扣减的共享限额，非 Gemini 模型因容量限制维持独立的固定限额。$100 Ultra 的限额为 Pro 的 5X，$200 Ultra 为 20X，促销期同样适用。基础 Google AI 方案移除 AI credits 并上调 Gemini 模型配额，AI credits 仅作超额机制；Ultra 订阅者可在 Antigravity App 领取 $100 奖励额度，截止 2026-05-25。

**保留理由**：给出官方价格与配额结构变化（新 $100 档、$250 降至 $200、5X/20X 倍率和共享池换算规则），以及 AI credits 机制和优惠截止日期。

---

Antigravity 方案变更

我们对 Google Antigravity 方案做出一系列变更，让你有更多选择，并能从订阅中获得更多价值。

## 企业版 Antigravity

Google Antigravity 现可通过 Gemini Enterprise Agent Platform 供 Google Cloud 客户使用。阅读完整的 [Google Antigravity 在 Gemini Enterprise 中的公告](https://antigravity.google/blog/google-antigravity-for-enterprises)。

其余公告仅适用于通过 Google AI 方案提供的个人层级。

## 新的 Google AI Ultra 层级

此前，Antigravity 用户有两种 Google AI 订阅选项：每月 $20 的 Google AI Pro 方案，提供用于实验的入门级配额；以及每月 $250 的 Google AI Ultra 方案，提供使用 Antigravity 作为日常主力工具的最高配额。

随着我们的构建者社区不断壮大，我们看到了一个机会，可以更好地支持正在积极扩大项目规模的开发者。

我们现在推出新的每月 $100 的 Google AI Ultra 方案，面向开发需求较轻且规律的用户，并将最高档 AI Ultra 方案的价格从每月 $250 降至 $200。

## Gemini 模型间的共享配额

到目前为止，用户对 Gemini Flash 和 Gemini Pro 模型有各自的速率限制。现在，我们将这些合并为单一速率限制，按 API 定价扣减，让你可以更多使用自己偏好的模型。例如，如果按 API 定价 Gemini Flash 比 Gemini Pro 便宜 8 倍，你可以使用 X tokens 的 Gemini Pro、8X tokens 的 Gemini Flash（假设输入、输出和缓存读取 token 的比例相同），或介于两者之间的任意线性组合。此前独立的速率限制强制某种特定的线性组合，而现在所有用量都从同一个共享池中扣减。

由于非 Gemini 模型的容量限制，它们仍维持单独的固定速率限制。

## 各层级统一的倍率

每月 $100 的 Ultra 方案速率限制相当于每月 $20 的 Pro 方案的 5X tokens 价值，每月 $200 的 Ultra 方案速率限制相当于每月 $20 的 Pro 方案的 20X tokens 价值。当我们拥有额外容量时，这一比例在促销期间同样适用。

## AI credits

Google 正在简化订阅，从基础 Google AI 方案中移除 AI credits。相应地，我们上调了 Antigravity 上 Gemini 模型的基础方案权益。AI credits 现在仅用作超额机制。在有限时间内，我们为新老 Google AI Ultra 订阅者提供 USD $100 的 Antigravity 奖励 AI credits，可在达到方案配额上限时使用——请在你的 Antigravity App 中领取。优惠于 2026 年 5 月 25 日到期。适用条款。

## 结语

让 Google Antigravity 更易获取、更可负担，对我们来说与产品进步同等重要。虽然我们很想提供更慷慨的配额，但 Antigravity 和 Gemini 前所未有的需求意味着我们必须将热情与现实的计算约束相平衡。最终，我们希望这些公告能给你所需的灵活性和清晰度，让你更专注于真正重要的事——体验起飞。
