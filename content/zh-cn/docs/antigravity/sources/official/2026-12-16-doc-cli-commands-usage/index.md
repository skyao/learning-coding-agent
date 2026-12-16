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
translation: 待翻译
collectedAt: 2026-12-16
tags: [开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity CLI 提供 /usage 命令（别名 /quota），运行后会从后端刷新模型配置与配额状态，并打开交互式 TUI 的 Models & Quota 面板。面板按模型组显示剩余配额，例如 Gemini Flash、Gemini Pro 以及 Claude 和 GPT 模型，同组模型共享一个每周限额和一个五小时限额。面板支持用 ↑/↓ 或 J/K、PgUp/PgDn、G/Shift+G 浏览，按 Esc 或 Q 关闭并返回提示符。在 Antigravity CLI v1.5.22 及以后，可在 shell 直接运行 agy usage 为每条配额限额打印模型组、限额、剩余量（百分比或计数）和重置时间，也可加 --json 或 --output-format（text、json、stream-json）供脚本使用。使用 Gemini API key 登录时 agy usage 不可用，需到 Google AI Studio 查看 key 用量；还可在 /config 的 Usage Indicators 中开启 Model quota 和 Quota reset time，让当前模型剩余配额和重置倒计时常驻状态栏。

**保留理由**：给出 /usage 面板按模型组划分的配额结构、按键操作，以及非交互式 agy usage 命令的版本要求、输出参数与 Gemini API key 登录时的限制。
