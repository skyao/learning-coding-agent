---
title: "v1.0.0：TUI 重写"
linkTitle: "v1.0.0 版本说明"
date: 2025-10-31
originalTitle: "v1.0.0"
sourceUrl: "https://github.com/anomalyco/opencode/releases/tag/v1.0.0"
altUrls: []
author: "OpenCode 团队"
publisher: "OpenCode（Anomaly）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态]
products: [opencode]
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.0.0 的说明正文，原文存为 `original.md`。

**内容摘要**：v1.0.0 是对 TUI 的完全重写，从 go+bubbletea 迁到自研框架 OpenTUI（zig+solidjs），新 TUI 连接同一个 opencode server，因此行为与旧版一致。升级不会被自动推送，可执行 `opencode upgrade 1.0.0` 手动升级，或用 `opencode upgrade 0.15.31` 退回 0.x。UX 上会话历史更紧凑，只完整显示 edit 与 bash 工具的细节；新增 `ctrl+p` 唤出的命令栏和可切换的会话侧栏，同时移除了部分功能。破坏性变更包括 system 主题与自定义主题尚未移植，`messages_revert` 改名为 `messages_undo`，`switch_agent`、`switch_mode` 及其反向键改为 `agent_cycle` 与 `agent_cycle_reverse`，并删除了一批键位（如 `messages_layout_toggle`、`file_search`、`tool_details` 等）。

**保留理由**：提供 TUI 重写的技术栈选择、升级与降级版本号，以及键位重命名和删除的具体清单，可作为版本时间线与界面架构变化的对照点。

---
