---
title: "斜杠命令概览"
linkTitle: "斜杠命令概览"
date: 2026-12-15
originalTitle: "Slash commands overview"
sourceUrl: "https://antigravity.google/docs/slash-commands/"
altUrls: ["https://antigravity.google/docs/slash-commands.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：页面按用途列出 Antigravity 各形态可用的斜杠命令，包括先规划（`/plan`、`/grill-me`）、委派任务（`/goal`、`/boost`、`/swarm`、`/teamwork`、`/run-workflow`、`/browser`、`/automation`、`/schedule`）、求助、会话管理、自定义、CLI 配置与账号等分组，并标明每条命令支持的形态。其中 `/boost` 与 `/teamwork` 仅限付费方案，`/swarm` 与 `/run-workflow` 所有方案可用，`/codesearch` 已从 CLI 移除。用户、工作区与已安装插件的 skills 会以 `/<skill-name>` 出现在 `/` 菜单中，插件 skill 不带插件前缀，且 skill 不能覆盖内置系统命令或 `/plugin`；可在 `SKILL.md` frontmatter 设置 `disable-slash-command: true` 将其隐藏但仍允许 agent 自动发现使用。单个提示中可用空格或换行串联多个前导斜杠命令，按输入顺序激活。

**保留理由**：提供跨 App、CLI、Web 与 IDE 扩展的斜杠命令总表及各命令的方案门槛，并记录 skill 斜杠入口、隐藏开关和多命令串联规则。
