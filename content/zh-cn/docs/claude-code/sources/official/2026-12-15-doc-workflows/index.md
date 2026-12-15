---
title: "文档：用动态工作流编排大规模子代理"
linkTitle: "动态工作流"
date: 2026-12-15
originalTitle: "Orchestrate subagents at scale with dynamic workflows"
sourceUrl: "https://code.claude.com/docs/en/workflows"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：动态工作流是由 Claude 编写的 JavaScript 脚本，用于同时编排多个子代理，运行时在后台执行脚本而会话保持可响应；它适用于代码库审计、500 文件迁移和交叉核对研究等场景。Claude Code 内置 /deep-research 工作流，会从多个角度发起网络搜索、抓取并交叉核对来源、对每条主张投票，最后返回带引用的报告。用户可以在提示词中加入 ultracode 关键字，或通过 /effort ultracode 让 Claude 为每个实质性任务规划工作流，CLI 启动参数 claude --effort ultracode 还会把 effort 设为 xhigh。保存的工作流可放在项目 .claude/workflows/ 或 ~/.claude/workflows/，通过 /<name> 作为命令运行，也可放入插件的 workflows/ 目录并以插件名命名空间调用。运行时默认最多 16 个并发代理（可设 1 到 256），单次 parallel() 或 pipeline() 最多 4,096 项，每次运行最多 1,000 次 agent() 调用。

**保留理由**：给出了动态工作流的脚本编排方式、触发与审批选项、保存与插件分发方式，以及并发、规模和成本限制等细节。
