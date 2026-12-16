---
title: "状态栏命令（/statusline）"
linkTitle: "状态栏命令"
date: 2026-12-16
originalTitle: "Status line command (/statusline)"
sourceUrl: "https://antigravity.google/docs/cli/commands/statusline/"
altUrls: ["https://antigravity.google/docs/cli/commands/statusline.md"]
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

**内容摘要**：介绍 Antigravity CLI 的 /statusline 命令，用于开关 TUI 底部状态栏或配置自定义渲染命令。无参数运行 /statusline 可切换开关，也可用 /statusline on 或 /statusline enable 启用、/statusline off 或 /statusline disable 禁用。传入脚本路径如 /statusline ~/.gemini/antigravity-cli/statusline.sh 可将 agent 状态 JSON 负载交给自定义脚本渲染，并立即更新设置。运行 /statusline delete 或 /statusline reset 可删除自定义命令配置并恢复内置默认状态栏，/statusline help 查看快速命令参考。自定义脚本写法和 JSON 状态负载结构见状态栏定制指南。

**保留理由**：汇总了 /statusline 各参数和恢复默认状态的具体命令写法，其他资料未列出这些精确命令。
