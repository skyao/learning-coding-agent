---
title: "Agent 仪表盘"
linkTitle: "Agent 仪表盘"
date: 2026-12-15
originalTitle: "Agent dashboard"
sourceUrl: "https://docs.grok.com/build/features/dashboard"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：仪表盘是全屏会话总览，按 Needs input、Working、Idle、Inactive、Completed、Failed 状态分组并实时更新，可用 `Ctrl+\`、`/dashboard` 或 `grok dashboard` 打开，`Ctrl+G` 切换为按目录分组。选中行会打开 peek 面板显示最新动态，可直接输入回复（空闲 agent 立即接收，忙碌 agent 进入队列），用数字键内联回答权限提示和问题。底部输入栏可向新会话派发提示，`Ctrl+L` 更改新 agent 的工作目录，`Ctrl+W` 切换是否在 git worktree 中启动；支持搜索、置顶、重命名、停止等快捷键。分组与置顶状态保存在 `~/.grok/config.toml` 的 `[dashboard]`，可用 `enabled = false` 或 `GROK_AGENT_DASHBOARD=0` 禁用。

**保留理由**：补充多任务仪表盘的入口、状态分组、peek 交互、快捷键以及配置与管理员禁用方式。

---
