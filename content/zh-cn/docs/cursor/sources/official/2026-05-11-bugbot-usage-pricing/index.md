---
title: "Bugbot 转向按用量计费"
linkTitle: "Bugbot 按量计费"
date: 2026-05-11
originalTitle: "Updates to Bugbot for Teams and Individuals"
sourceUrl: "https://cursor.com/blog/may-2026-bugbot-changes"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [开放与价格, 功能更新]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行；原文存为 original.md。

**内容摘要**：Bugbot 对 Teams 和 Individual 计划从每席位每月 40 美元的订阅改为按用量计费，现有客户从 2026 年 6 月 8 日之后的下一计费周期开始生效。Teams 从按需支出中计费，Individuals 从包含用量中计费，平均每次 Bugbot 运行费用为 1.00 至 1.50 美元。新计费模式下用户可选择审查努力程度，也可用自定义逻辑让 Cursor 动态决定。默认力度下 80% 识别的 bug 在合并前被解决，高强度力度下发现的 bug 增多 35%，解决率保持 80%。

**保留理由**：记录了 Bugbot 计费模式与 effort level 等产品细节及价格数据。

---

面向 Teams 和 Individuals 的 Bugbot 更新

Bugbot 正从每席位每月 40 美元的订阅改为面向 Teams 和 Individual 计划的按用量计费。

对于现有客户，此变更将从**2026 年 6 月 8 日之后**的下一个计费续期开始生效。例如，如果你在 2026 年 5 月购买了年度订阅，这些变更要到 2027 年 5 月才会生效。

### 按用量计费

我们将移除 Bugbot 的席位费，并过渡为纯粹的按用量计费。对于 Teams，Bugbot 从按需支出（on-demand spend）中计费；对于 Individuals，从包含用量（included usage）中计费。

平均每次 Bugbot 运行费用为 1.00 至 1.50 美元，取决于 PR 的大小和复杂度。现有客户可以在 [Cursor 仪表盘](https://cursor.com/dashboard/bugbot?modal=migrate-bugbot)中提前切换到按用量计费。

### Bugbot 努力程度（effort levels）

采用按用量计费后，你现在可以选择 Bugbot 审查 PR 时使用的努力程度。用户可以配置 Bugbot 进行更长时间的思考和更深入的审查，或设置自定义逻辑，让 Cursor 动态决定审查努力程度。

默认努力程度保留 Bugbot 当前的工作方式：所识别出的 bug 中有 80% 在合并时已解决。从我们的内部运行来看，高努力程度的 Bugbot 发现的 bug 多 35%，而解决率保持在 80% 不变。

---

如有任何问题，请告诉我们！你可以查看这篇[帮助文章](https://cursor.com/help/account-and-billing/bugbot-usage-based-billing)，或发送邮件至 [hi@cursor.com](mailto:hi@cursor.com)。
