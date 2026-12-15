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
translation: 已翻译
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

Agent 仪表盘

仪表盘是每个会话的全屏概览：哪些智能体需要输入、哪些正在工作、哪些已经完成。使用 `Ctrl+\`、`/dashboard` 命令或 shell 中的 `grok dashboard` 打开它。

各行按状态分组——Needs input、Working、Idle、Inactive、Completed、Failed——并实时更新。按 `Ctrl+G` 可改为按目录分组。

## 使用智能体

选中一行会打开一个 peek 面板，显示智能体的最新活动。输入即可回复：空闲的智能体会立即收到消息，忙碌的智能体会将其排队。权限提示和问题可以用数字键行内回答。按 `Enter` 在完整详情视图中附加到该会话；`Ctrl+\` 返回仪表盘，`Ctrl+[` / `Ctrl+]` 在会话之间循环。

底部输入栏将提示派发到新会话。`Ctrl+L` 更改新智能体的工作目录，`Ctrl+W` 切换它们是否在 [git 工作树（git worktree）](https://docs.grok.com/build/features/worktrees)中启动。

## 按键

| 按键 | 操作 |
| ---- | ------ |
| `↑`/`↓` | 选择行 |
| `Enter` | 打开所选会话 |
| `Ctrl+/` | 搜索——`a:<name>` 按智能体，`s:<state>` 按状态，或纯文本 |
| `Ctrl+T` | 固定 / 取消固定智能体 |
| `Ctrl+R` | 重命名智能体 |
| `Ctrl+X` | 停止 / 关闭智能体（按两次） |
| `Shift+↑`/`Shift+↓` | 重新排序已固定的智能体 |
| `Esc` | 先关闭 peek，再关闭筛选，最后关闭仪表盘 |

分组和固定状态保存在 `~/.grok/config.toml` 的 `[dashboard]` 下。在那里设置 `enabled = false`，或设置 `GROK_AGENT_DASHBOARD=0`，以禁用该功能。管理员可以在 `/etc/grok/requirements.toml` 中设置 `[features] dashboard = false`，为机器上的所有人保持关闭——[Enterprise](https://docs.grok.com/build/enterprise)。
