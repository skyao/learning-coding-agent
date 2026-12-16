---
title: "Origin 中的智能体与自动化"
linkTitle: "Origin 智能体与自动化"
date: 2026-12-16
originalTitle: "Agents and automations"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/agents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 扩展机制, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Origin 目前处于 early beta，Bugbot 可直接审查托管在 Origin 上的仓库 PR，无需连接账号；团队代码库的仓库初始为关闭，个人代码库在开启 Bugbot 后未调整过的仓库默认开启，审查时会在 PR 上发布名为 Grok Build / Grok Build Bugbot 的检查，也可评论 `bugbot run` 手动开始审查。Automations 可在 Origin 仓库上按新推送、PR 打开/推送或 label 变更等事件触发 cloud agent。Cloud agent 能克隆、开分支、提交并推送，在 Origin 自建仓库上打开 Origin PR，在镜像自 GitHub 的仓库上打开 GitHub PR。Grok Build 之外的编码智能体（如 Claude Code、Codex）通过 git 和 Origin CLI 接入：`origin auth login` 同时配置 git credential helper，`origin agent setup --harness claude-code` 安装 skill，skill 要求智能体在首个 `origin` 命令前运行 `origin agent prompt`。Origin MCP server 目前仅在 Agents Window 和 Grok Bot 中可用。

**保留理由**：记录 Origin 与 Bugbot、Automations、Cloud Agents 及外部编码智能体的集成方式和默认开启规则，明确外部智能体接入命令及 MCP 的可用范围。
