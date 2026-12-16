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
translation: 已翻译
collectedAt: 2026-12-16
tags: [开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity CLI 与订阅集成，用于查看和管理 AI Premium credits 与使用配额。CLI 状态栏右侧显示剩余 credit 数量（例如 `AI Credits: 42`），额度低于警告阈值时指示会高亮提醒。用户可通过 AI credits 命令打开额度面板查询用量，或购买 credits 和升级订阅；在 `settings.json` 中可配置 `useG1Credits` 字段。运行 `/config` 或 `/settings` 可把 **Use AI Credits** 设为 on，在套餐配额用尽后使用个人 credits，设为 off 则限制回退计费。

**保留理由**：记录了 CLI 状态栏额度提示、credits 面板和 `settings.json` 的 `useG1Credits` 开关，以及 Use AI Credits 的开启/关闭语义，补充主 Plans 页面没有的 CLI 侧配置项。

---

CLI AI 额度（CLI AI credits）

Antigravity CLI 与你的订阅集成，用于监控和管理你的 AI Premium credits 与使用配额。

关于基准配额、credits 消耗方式以及套餐资格的详细说明，请参阅 **[套餐（Plans）](https://antigravity.google/docs/plans)** 页面。

## 配额跟踪

你可以直接在 CLI 内监控当前配额和 credit 消耗：

*   **状态栏指示器（Statusline indicator）**：CLI 状态栏右侧显示你剩余的 credit 数量（例如 `AI Credits: 42`）。
*   **低配额警报**：当剩余 AI credits 低于警告阈值时，状态栏指示器会高亮，警告你即将达到限额。

## 斜杠命令与管理余额

你可以直接从 CLI 查询 credits 或购买额外配额：

*   **查询余额**：运行 **[AI credits 命令](https://antigravity.google/docs/cli/commands/credits)** 打开专用的 credits 面板。该面板显示详细的 credit 使用统计。
*   **管理 credits**：你可以购买 AI credits 或升级订阅，这会打开一个包含直接定价和订阅门户链接的面板。

## 设置配置

要控制何时以及如何使用 AI credits，你可以在 `settings.json` 文件中切换 credit 设置：

```json
{
    "useG1Credits": true
}
```

你也可以在 CLI 中以交互方式配置此选项：

*   **使用 AI credits 选项**：运行 `/config` 或 `/settings` 打开 CLI 设置面板。将 **Use AI Credits** 字段设为 **on**，允许 CLI 在套餐配额用尽时使用你的个人 credits；设为 **off** 则限制回退计费。了解更多，请参阅 **[套餐（Plans）](https://antigravity.google/docs/plans#overages)** 的超量使用（overages）章节。

## 另请参阅

浏览相关命令以监控你的用量和 credits：

*   **[AI credits 命令](https://antigravity.google/docs/cli/commands/credits)**：在 TUI 中以交互方式查看和管理你的 credits。
*   **[模型配额（Model quotas）命令](https://antigravity.google/docs/cli/commands/usage)**：监控特定于模型的 API 配额。
