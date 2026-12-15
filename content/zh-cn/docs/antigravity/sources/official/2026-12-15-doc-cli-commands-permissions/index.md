---
title: "CLI /permissions 命令：交互管理权限规则"
linkTitle: "/permissions 命令"
date: 2026-12-15
originalTitle: "Permissions command (/permissions)"
sourceUrl: "https://antigravity.google/docs/cli/commands/permissions/"
altUrls: ["https://antigravity.google/docs/cli/commands/permissions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`/permissions` 命令打开 Permissions Manager 交互面板，分作用域选择、规则查看、添加或编辑规则三个面板管理细粒度权限规则。作用域包括 Project、Shared 和 Global，Project 仅作用于当前项目（未打开项目时禁用），Shared 规则跨所有 Antigravity 产品共享，Global 作用于所有会话。规则查看器有 allowlist、denylist、asklist 三个标签页，可用 A 添加、E 或 Ctrl + G 编辑、D 或 Backspace 删除规则，规则须符合 `action(target)` 格式（如 `command(git)`）。文档以将 `command(git)` 改为 `command(git diff)` 限制为仅自动允许 `git diff` 为例，演示了添加、编辑和删除规则的完整流程。

**保留理由**：补充权限规则在 TUI 中的作用域划分、三个规则列表及命令规则示例，是安全与审批规则配置的直接操作说明。
