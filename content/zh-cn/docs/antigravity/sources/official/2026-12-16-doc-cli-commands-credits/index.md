---
title: "AI 额度命令（/credits）"
linkTitle: "AI 额度命令 /credits"
date: 2026-12-16
originalTitle: "AI credits command (/credits)"
sourceUrl: "https://antigravity.google/docs/cli/commands/credits/"
altUrls: ["https://antigravity.google/docs/cli/commands/credits.md"]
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

**内容摘要**：`/credits` 是 Antigravity CLI 的斜杠命令，在 TUI 中打开面板，交互式查看和管理 AI Premium 额度。面板显示当前额度余额、当前计费周期内的消耗摘要，以及购买更多额度或升级套餐的快捷链接；按 Esc 可关闭面板返回主提示框。命令用法是在输入框中输入 `/credits` 并回车。

**保留理由**：给出 `/credits` 面板的具体展示内容（活跃余额、计费周期消耗摘要、快捷链接）和关闭方式。

---

AI 额度命令（/credits）

适用于：Antigravity CLI

交互式查看和管理你的 AI Premium 额度（AI Premium credits）。

## 概述

`/credits` 命令在 TUI 中打开一个专用面板，显示你当前的 AI Premium 额度余额、消耗历史记录，以及用于管理订阅或购买额外额度的链接。

有关额度如何跟踪、低额度提醒以及设置配置的详情，请参阅概念说明 **[AI 额度指南](https://antigravity.google/docs/cli/credits)**。

## 使用额度命令

要查看你的额度状态，请按照以下步骤操作：

1.  在提示词框中输入 `/credits`。
2.  按 Enter。

```text
/credits
```

额度面板显示以下详情：

*   **活跃余额**：你剩余的 AI Premium 额度。
*   **用量摘要**：当前计费周期内消耗的额度的明细。
*   **快捷链接**：购买更多额度或升级计划的操作（会打开相关网页门户）。

按 Esc 关闭面板并返回主提示词框。

## 后续步骤

探索以下指南，进一步了解配额和额度：

*   **[AI 额度指南](https://antigravity.google/docs/cli/credits)**：了解额度消耗、提醒和设置。
*   **[模型配额命令](https://antigravity.google/docs/cli/commands/usage)**：监控特定模型的 API 配额。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查看所有可用的斜杠命令。
