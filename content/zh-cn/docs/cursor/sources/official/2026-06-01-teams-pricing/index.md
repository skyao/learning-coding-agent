---
title: "Teams 套餐定价调整"
linkTitle: "Teams 定价调整"
date: 2026-06-01
originalTitle: "Improvements to Teams Pricing"
sourceUrl: "https://cursor.com/blog/teams-pricing-june-2026"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 调整 Teams 定价，自 2026 年 7 月 1 日开始的续费周期生效、新客户立即适用。每个 Teams 席位拆成两个用量池：First-party models pool 覆盖 Auto 和 Composer 2.5，Third-Party API 单独计算第三方模型用量。Standard 席位月付 $40（年付折算 $32/席/月）但包含额度增加；新增 Premium 席位提供 5 倍于 Standard 的包含用量、价格为 3 倍（年付 $96/席/月，月付 $120/席/月），可混合购买，预计覆盖 99% 重度 agent 用户整月用量。Dashboard 按两个用量池显示接近限额的程度并推荐席位类型，管理员还可按美元阈值配置通过 Slack 或 email 发送的 spend alerts。

**保留理由**：给出 Teams 新席位价格、双用量池结构与额度倍数，以及实时用量展示和支出告警配置。

---

Teams 定价改进

我们正在提高 Teams 套餐的用量限制，推出 Premium 席位以支持使用 agent 最重的用户，并让管理员更容易预测和控制支出。

这些变更将立即对所有新客户生效，续费客户则从 **2026 年 7 月 1 日**开始的计费周期起生效。

### 通过第一方模型池（First-party models pool）提高限制

模型选择是成本最重要的决定因素。直到最近，获得前沿性能的唯一方式是支付前沿价格。[Composer 2.5](https://cursor.com/blog/composer-2-5) 以一小部分成本提供前沿性能。

![Cursor Bench 分数](images/img-01-b88082.png)![Cursor Bench 分数](images/img-02-36fbef.png)

现在每个 Teams 席位都将包含两个独立的包含用量池：

1. **第一方模型池**：为 Auto 和 Composer 2.5 提供慷慨的包含用量。
2. **第三方 API（Third-Party API）**：第三方模型消耗的用量。

对每月 $40 的 Standard 席位的这一改进将给每个用户显著更多用量，而成本不变。

### 通过面向重度用户的 Premium 席位提高成本可预测性

正如我们在最近的[开发者习惯报告（Developer Habits Report）](https://cursor.com/insights/developer-habits)中所示，任何团队中少数重度用户往往贡献了大部分支出和不可预测的按需成本。

![重度用户的成本可预测性](images/img-03-d1eee6.png)![重度用户的成本可预测性](images/img-04-117322.png)

为了给这些用户降低成本并提高可预测性，我们推出新的 Premium 席位：包含用量是 Standard 席位的 5 倍，而成本仅为 3 倍。Teams 可以自由混合席位类型。我们预计新 Premium 席位上的第一方模型池能覆盖 99% 用户整整一个月的重度 agent 用量。

**更新后的 Teams 席位：**

- **Standard：**现在包含更多总用量。年付方案每席位每月 $32；月付方案每席位每月 $40。
- **Premium：**Standard 的 5 倍用量。年付方案每席位每月 $96；月付方案每席位每月 $120。

### 实时用量可见性和更好的支出控制

Cursor 控制台（dashboard）现在向用户显示他们距离达到限额还有多近，并在第一方模型池和第三方 API 模型之间分开显示。当你的团队中的用户根据其使用行为会从某种特定席位类型中受益时，我们会给出建议，帮助你从套餐中获得最大价值。

![Teams 套餐的控制台用量可见性](images/img-05-51fb98.png)

我们还重建了支出告警（spend alerting）。管理员可以按美元阈值配置智能告警，并让它们在出现账单意外之前通过 Slack 或 email 发送给合适的人。

如有任何问题请告诉我们！你可以发邮件至 [hi@cursor.com](mailto:hi@cursor.com)。
