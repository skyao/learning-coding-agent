---
title: "CLI AI credits"
linkTitle: "CLI AI 额度"
date: 2026-12-16
originalTitle: "CLI AI credits"
sourceUrl: "https://antigravity.google/docs/cli/credits/"
altUrls: ["https://antigravity.google/docs/cli/credits.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity CLI 与订阅集成，用于查看和管理 AI Premium credits 与使用配额。CLI 状态栏右侧显示剩余 credit 数量（例如 `AI Credits: 42`），额度低于警告阈值时指示会高亮提醒。用户可通过 AI credits 命令打开额度面板查询用量，或购买 credits 和升级订阅；在 `settings.json` 中可配置 `useG1Credits` 字段。运行 `/config` 或 `/settings` 可把 **Use AI Credits** 设为 on，在套餐配额用尽后使用个人 credits，设为 off 则限制回退计费。

**保留理由**：记录了 CLI 状态栏额度提示、credits 面板和 `settings.json` 的 `useG1Credits` 开关，以及 Use AI Credits 的开启/关闭语义，补充主 Plans 页面没有的 CLI 侧配置项。
