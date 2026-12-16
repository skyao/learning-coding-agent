---
title: "模型配额（/usage）"
linkTitle: "模型配额（/usage）"
date: 2026-12-16
originalTitle: "Model quotas (/usage)"
sourceUrl: "https://antigravity.google/docs/cli/commands/usage/"
altUrls: ["https://antigravity.google/docs/cli/commands/usage.md"]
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

**内容摘要**：Antigravity CLI 提供 /usage 命令（别名 /quota），运行后会从后端刷新模型配置与配额状态，并打开交互式 TUI 的 Models & Quota 面板。面板按模型组显示剩余配额，例如 Gemini Flash、Gemini Pro 以及 Claude 和 GPT 模型，同组模型共享一个每周限额和一个五小时限额。面板支持用 ↑/↓ 或 J/K、PgUp/PgDn、G/Shift+G 浏览，按 Esc 或 Q 关闭并返回提示符。在 Antigravity CLI v1.5.22 及以后，可在 shell 直接运行 agy usage 为每条配额限额打印模型组、限额、剩余量（百分比或计数）和重置时间，也可加 --json 或 --output-format（text、json、stream-json）供脚本使用。使用 Gemini API key 登录时 agy usage 不可用，需到 Google AI Studio 查看 key 用量；还可在 /config 的 Usage Indicators 中开启 Model quota 和 Quota reset time，让当前模型剩余配额和重置倒计时常驻状态栏。

**保留理由**：给出 /usage 面板按模型组划分的配额结构、按键操作，以及非交互式 agy usage 命令的版本要求、输出参数与 Gemini API key 登录时的限制。

---

模型配额（/usage）

适用于：Antigravity CLI

查看你当前的模型配额使用情况并刷新配置。

## 概述

Antigravity CLI 提供 `/usage` 命令（别名 `/quota`），帮助你监控资源消耗。运行时，该命令会从后端刷新你的模型配置和配额状态，并打开一个交互式 TUI 面板。

## 查看用量

要打开 **Models & Quota** 面板，请按以下步骤操作：

1.  在提示框中输入 `/usage`（或 `/quota`）。
2.  按 Enter。

```text
/usage
```

![Models & Quota 面板](images/img-01-8da84a.png)

### 交互式面板功能

该面板显示以下详细信息：

*   **模型配额**：每个模型组的剩余配额，例如 Gemini 模型（Gemini Flash 和 Gemini Pro）以及 Claude 和 GPT 模型。同一组中的模型共享一个每周限额和一个五小时限额。
*   **主动刷新**：打开此面板时，CLI 会自动触发对磁盘上和后端服务中配额的全新检查。

### 导航控件

使用以下键盘快捷键导航面板：

| 按键 | 操作 |
| --- | --- |
| ↑ / ↓（或 J / K） | 向上或向下滚动一行。 |
| PgUp / PgDn | 向上或向下滚动一页。 |
| G / Shift + G | 跳转到列表顶部或底部。 |
| Esc（或 Q） | 关闭面板并返回提示符。 |

## 从 shell 检查用量

在 Antigravity CLI `v1.5.22` 及更高版本中，运行 `agy usage` 即可检查配额，而无需启动交互式会话。它为每个配额限额打印一行，显示模型组、限额、剩余量（百分比或计数）以及重置时间：

```bash
agy usage
```

供脚本使用时，添加 `--json` 或 `--output-format`（`text`、`json` 或 `stream-json`）：

```bash
agy usage --json
```

这会产生与 `agy -p "/usage"` 相同的输出。使用 Gemini API key 登录时，`agy usage` 命令不可用。请改为在 [Google AI Studio](https://aistudio.google.com/usage) 中检查你的 key 用量。

提示

要在工作时让当前模型的剩余配额和重置倒计时在内置状态栏中保持可见，请在 `/config` 的 **Usage Indicators** 下开启 **Model quota** 和 **Quota reset time**。参见[内置用量指示器（Built-in usage indicators）](https://antigravity.google/docs/cli/statusline#built-in-usage-indicators)。

## 后续步骤

浏览以下指南，了解更多关于 CLI 命令和设置的信息：

*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查看所有可用的斜杠命令和键位绑定。
*   **[设置、渲染和键位绑定](https://antigravity.google/docs/settings?tab=cli)**：配置默认模型和 credit 使用偏好。
