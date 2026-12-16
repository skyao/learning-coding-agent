---
title: "文档：配置 auto mode 的信任环境与规则"
linkTitle: "配置 auto mode"
date: 2026-12-16
originalTitle: "Configure auto mode"
sourceUrl: "https://code.claude.com/docs/en/auto-mode-config"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：auto mode 通过 classifier 拦截其判断为不可逆、破坏性或超出环境的工具调用，可用 autoMode 设置块告知分类器组织信任的仓库、存储桶和域名；默认只信任工作目录和当前仓库配置的 remote，并可用 permissions.ask 增加人工检查点或用 permissions.deny 在分类器前直接阻止。分类器读取项目根 CLAUDE.md 启动时加载的内容，以及 ~/.claude/settings.json、托管设置和 --settings 中的 autoMode 配置，不读取项目 .claude/settings.json；environment 包含 context、trust、sensitivity 三类槽位，可用 $defaults 保留默认条目，还可设置 allow、soft_deny、hard_deny 并遵循四层优先级。文档介绍 /auto-mode-setup 从项目与近期会话生成环境条目（不同套餐和平台需 v2.1.228、v2.1.233 或 v2.1.283 或之后，部分环境需 v2.1.304+），/permissions 的 Auto mode 标签页（v2.1.246+）、autoMode.classifyAllShell，以及 claude auto-mode defaults、config、critique、reset 子命令和 Recently blocked 标签页处理拒绝。

**保留理由**：给出了 auto mode 分类器的信任边界、配置作用域、四级规则优先级、环境槽位和生成/校验/重置命令，是团队配置和排查误拦截的配置参考。
