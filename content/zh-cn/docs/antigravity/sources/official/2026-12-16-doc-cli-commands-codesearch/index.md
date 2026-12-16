---
title: "代码搜索命令（/codesearch）"
linkTitle: "代码搜索命令"
date: 2026-12-16
originalTitle: "Code search command (/codesearch)"
sourceUrl: "https://antigravity.google/docs/cli/commands/codesearch/"
altUrls: ["https://antigravity.google/docs/cli/commands/codesearch.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：文档说明 Antigravity CLI 的代码搜索命令 /codesearch（别名 /cs 和 /search）已被移除，不再出现在 /help 或 / 自动补全中，运行时会提示 The code search feature has been removed.，要求直接让 agent 搜索工作区；下文仅作旧版 CLI 参考。该命令在 TUI 内打开全屏 Code Search 面板，按文件分组显示匹配及上下各一行上下文，支持 ↑/↓（或 K/J）逐条移动、←/→ 切换文件分组、Enter 用内置文件查看器打开、Ctrl + G 用外部编辑器打开、Esc 关闭并取消搜索。查询默认按正则表达式解释并忽略大小写（含大写字母时为 smart case），可用 -F 或 --literal 关闭正则，用 f:（别名 file:、path:）加 glob 过滤文件路径，前缀 - 表示排除。在文件查看器中可按 C 为某行添加行内注释，按删除键 D 删除；退出时选择 Y 会把注释以 <file>:<line>: <comment> 格式作为下一条消息发给 agent。

**保留理由**：记录了 /codesearch 已被移除的现状及旧版规则的交互细节：快捷键表、查询语法（-F、f: 过滤）和行级注释回传格式。
