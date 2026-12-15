---
title: "提高 Agent 用量额度"
linkTitle: "Agent 用量额度调整"
date: 2026-02-11
originalTitle: "Increased usage for agents"
sourceUrl: "https://cursor.com/blog/increased-agent-usage"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 功能更新, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 为所有个人套餐提高 Auto 和 Composer 1.5 的用量上限，并引入两个用量池：First-party models pool 在发布时包含显著更多的 Auto 与 Composer 1.5 用量，API 池按模型 API 价格计费且本次不变。Composer 1.5 的额度是 Composer 1 的 3 倍，2 月 16 日前限时提升到 6 倍；两个用量池随月度周期重置，适用于 Pro、Pro Plus 和 Ultra。编辑器新增用量页面分别监控两个池；个人套餐每月至少包含 $20 的 API 用量（更高档位更多）。Composer 1.5 在 Terminal-Bench 2.0 上得分高于 Sonnet 4.5，但低于最好的 frontier model。

**保留理由**：记录个人套餐双用量池的具体规则、限时额度倍数与 Composer 1.5 的基准成绩。

---

提高代理的用量

我们为所有个人套餐提高了 Auto 和 Composer 1.5 的额度上限。

现在有两个用量池（usage pool）：

- **第一方模型池（First-party models pool）：** 发布时，我们为 Auto 和 Composer 1.5 包含了显著更多的用量。
- **API：** 我们按模型的 API 价格收费（本次更新不变）。

Composer 1.5 现在的用量上限是 Composer 1 的 3 倍。在有限时间内（截至 2 月 16 日），我们将该上限提高到 6 倍。

## 从自动补全到代理

过去几个月里，我们看到了使用代理编程的重大转变。

开发者要求 Cursor 对整个代码库做出大胆的改动。我们希望 Cursor 支持日常的代理式编程（agentic coding），并且认识到开发者有不同的优先考虑。

一些人愿意始终为最新模型付费，另一些人则在速度、智能和可负担性之间寻找合适的平衡。通过引入两个用量池并提高第一方模型的额度，我们同时支持这两种取向。

## 面向代理式编程的新模式

训练我们自己的模型（如 Composer-1.5）使我们能够以可持续的方式包含显著更多的用量。

我们发现 Composer 1.5 是一个能力很强的模型，在 Terminal-Bench 2.0 上得分高于 Sonnet 4.5，但低于最好的前沿模型（frontier model）。[1](#fn-1)

![Composer 1.5 在 Terminal-Bench 2.0 上的基准测试结果](images/img-01-99cd68.png)![Composer 1.5 在 Terminal-Bench 2.0 上的基准测试结果](images/img-02-b8702d.png)

我们预计会继续寻找方式，提供越来越智能且具有成本效益的模型，与最新的前沿模型并存。

## 改进的用量可见性

为了进一步改进用量可见性，我们在编辑器中添加了一个新页面，你可以在其中通过两个不同的用量池监控你的上限：

- **第一方模型池：** 发布时，当选择 Auto 或 `composer-1.5` 时，我们包含了显著更多的用量。
- **API：** 个人套餐每月包含至少 $20 的用量（更高档位更多），并可按需支付额外用量。这些用量上限在本次更新中未变。

![显示两个用量池的用量设置页面](images/img-03-bc5461.png)![显示两个用量池的用量设置页面](images/img-04-964e85.png)

## 试用我们的最新模型

我们鼓励你使用更新后的用量上限试用 Composer 1.5。

两个用量池都会随你的月度用量周期重置。这些上限现已对所有个人套餐（Pro、Pro Plus 和 Ultra）生效。

---

1. Terminal-Bench 2.0 是一个由 Laude Institute 维护的、用于终端使用的代理评测基准。Anthropic 模型的得分使用 Claude Code harness（运行框架），OpenAI 模型的得分使用 Simple Codex harness。我们的 Cursor 分数使用官方 [Harbor 评测框架](https://github.com/laude-institute/harbor)（Terminal-Bench 2.0 指定的运行框架）在默认基准设置下计算。我们为每个模型-代理组合运行 2 次迭代并报告平均值。关于该基准的更多细节可在官方 [Terminal Bench 网站](https://www.tbench.ai/)找到。对于 Composer 1.5 之外的其他模型，我们取[官方排行榜](https://www.tbench.ai/leaderboard/terminal-bench/2.0)分数与在我们的基础设施上运行记录的分数之间的最大值。[↩](#fnref-1)
