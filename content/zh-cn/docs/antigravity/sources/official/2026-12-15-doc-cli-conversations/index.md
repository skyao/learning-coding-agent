---
title: "管理对话"
linkTitle: "管理对话"
date: 2026-12-15
originalTitle: "Managing conversations"
sourceUrl: "https://antigravity.google/docs/cli/conversations/"
altUrls: ["https://antigravity.google/docs/cli/conversations.md"]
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

**内容摘要**：介绍 Antigravity CLI 的对话管理。对话历史按当前工作目录隔离；/resume（别名 /switch、/conversation）打开 Session Picker，也支持按 ID 或前缀恢复及 agy -c / --continue。 /fork 克隆对话到新独立会话（可指定 project_id），只复制对话线程不改工作区文件；/rewind 回退对话并撤销之后文件改动（App 可通过 Revert file changes 只回退对话）；v1.5.19 起 Esc 两次打开 transcript 模式可只回退对话，/compact 把对话压缩为 checkpoint。agy conversations list/clean/compact 可在 TUI 外管理磁盘会话：list 默认显示 20 条最大会话，clean 支持按年龄、大小或 ID 删除；compact 默认处理至少 10 MB、最近 10 分钟未修改且无备份的空闲 SQLite 会话，原库保留在 conversations_precompact/ 可 --undo 恢复，恢复会丢弃压缩后新增轮次。

**保留理由**：详述 /fork 只克隆对话不克隆文件、/rewind 与仅回退对话的区别，以及 agy conversations 的磁盘清理与离线压缩阈值、备份和 --undo 恢复规则，是 CLI 会话管理的机制说明。
