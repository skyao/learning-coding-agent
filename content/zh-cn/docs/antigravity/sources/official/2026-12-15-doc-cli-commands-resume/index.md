---
title: "CLI /resume 命令：恢复、管理与导入历史会话"
linkTitle: "/resume 命令"
date: 2026-12-15
originalTitle: "Resume command (/resume)"
sourceUrl: "https://antigravity.google/docs/cli/commands/resume/"
altUrls: ["https://antigravity.google/docs/cli/commands/resume.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`/resume` 命令（别名 `/switch`、`/conversation`）打开会话选择器，按最近时间列出历史会话，可按标题、首条提示词或会话 ID 搜索。选择器支持按 F2 重命名、按 F4 删除、按 Ctrl + F 在平铺的 Conversation View 与按工作区聚合的 Grouped View 间切换，分组默认值可在 `/config` 或 `~/.gemini/antigravity-cli/settings.json` 的 `pickerGrouping` 中设置。按 Tab 切到 Other 标签可导入 Antigravity App 中开始的桌面会话，确认后 CLI 会把历史、上下文和工具轨迹克隆到终端会话。命令行可用 `agy -c`/`--continue` 恢复当前工作区最近会话，或用 `agy --conversation <conversation-id>` 指定会话；`-c` 通过 `~/.gemini/antigravity-cli/cache/last_conversations.json` 按工作区绝对路径查找最近会话 ID，并在加载前向后端确认会话仍存在。

**保留理由**：给出会话选择器的完整交互操作、桌面会话导入流程，以及 `-c` 恢复最近会话的缓存文件位置与解析步骤。
