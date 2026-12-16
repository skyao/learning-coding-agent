---
title: "状态栏自定义"
linkTitle: "状态栏自定义"
date: 2026-12-16
originalTitle: "Status line customization"
sourceUrl: "https://antigravity.google/docs/cli/statusline/"
altUrls: ["https://antigravity.google/docs/cli/statusline.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：状态栏位于 Antigravity CLI 的 TUI 提示面板底部，显示当前 agent 周期、工作区环境、上下文 token 窗口用量和后台任务等信息。未配置自定义脚本时，可通过 `/config` 中的 Usage Indicators 开启内置指标，设置写入 `~/.gemini/antigravity-cli/settings.json` 的 `usageIndicators`，可选 `context`、`quota`、`reset`。自定义状态栏在 `statusLine` 配置块中指定命令，CLI 在每次状态变化时通过 `sh -c`（Windows 为 `cmd /c`）运行命令，把会话状态 JSON 从标准输入传入，并显示标准输出。CLI 最多每 300 ms 运行一次脚本、超过 5 秒的运行会被停止，连续 30 次失败后会在本会话停止运行脚本。文档还列出可用的 JSON 字段，以及 OSC 9;4 终端进度条在哪些终端自动启用和如何用 `AGY_CLI_OSC94` 覆盖。

**保留理由**：完整列出 `statusLine` 配置项、传给脚本的 JSON 字段类型与枚举值，以及脚本调用频率、超时、失败停用等运行限制和 OSC 9;4 终端支持列表。
