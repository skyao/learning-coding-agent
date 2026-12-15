---
title: "文档：用定时任务自动化工作"
linkTitle: "云定时任务"
date: 2026-12-15
originalTitle: "Automate work with scheduled tasks"
sourceUrl: "https://code.claude.com/docs/en/routines"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：云定时任务（原名 routines）是保存下来的 Claude Code 配置，包含提示词、一个或多个仓库和一组连接器，在 Anthropic 托管云基础设施或组织自托管环境中自动运行。每个任务可组合 Schedule、API 和 GitHub 三类触发器，支持每小时、每晚、每周等周期或一次性运行，也可通过带 bearer token 的 /fire 端点触发，或响应 pull request、release、issue 等仓库事件。文档说明可在网页 claude.ai/code/routines、Desktop 应用或 CLI 的 /schedule（别名 /routines）创建和管理任务，并需在权限、环境、连接器、分支与 GitHub 访问方面进行配置。任务运行计入订阅用量，另有每小时限制：计划运行（含一次性运行）每账户每小时 100 次，Run now、API 触发和重新启用一次性任务合计每任务每小时 30 次。Cloud scheduled tasks 处于 research preview，企业统一 chat 和 Cowork 场景除外，且 Team/Enterprise 需在组织设置启用 Scheduled tasks 开关。

**保留理由**：介绍了云定时任务的配置模型、Schedule/API/GitHub 触发器、创建与管理入口、权限环境连接器设置及用量限制。
