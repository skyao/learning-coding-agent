---
title: "CLI 设置与技巧"
linkTitle: "CLI 设置技巧"
date: 2026-12-15
originalTitle: "CLI settings and tips"
sourceUrl: "https://antigravity.google/docs/cli/using/"
altUrls: ["https://antigravity.google/docs/cli/using.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：说明 Antigravity CLI 的配置系统、常用技巧和键位绑定。配置文件位于 ~/.gemini/antigravity-cli/settings.json，/config 或 /settings 打开全屏设置面板，启动 flags（如 --sandbox、--dangerously-skip-permissions）可临时覆盖设置，会话内强制使用命令行覆盖直到重启。常用技巧包括 @ 触发文件路径补全、! 前缀直接运行终端命令、? 获取帮助、低 verbosity 减少工具调用噪音、/rewind 或 /undo 回退（Esc 两次打开 transcript 模式，v1.5.19+ inline 模式下为仅聊天 rewind 选择器）、/fork、/clear、/resume，关闭 CLI 时会打印恢复该会话的精确命令。键位可在 ~/.gemini/antigravity-cli/keybindings.json 自定义，删除该文件重置默认，键位仅适用于 CLI；cli.exit、cli.escape、cli.enter 不可禁用。

**保留理由**：给出 CLI 设置文件与启动覆盖机制、常用命令与快捷键速查，以及 keybindings.json 的编辑、重置与不可禁用键位规则。
