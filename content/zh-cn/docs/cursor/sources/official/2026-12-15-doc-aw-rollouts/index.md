---
title: "发布监控（Rollouts）"
linkTitle: "发布监控 Rollouts"
date: 2026-12-15
originalTitle: "Rollouts"
sourceUrl: "https://docs.grok.com/build/agents-window/rollouts"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Rollouts 监控每个 PR 从评审到上线的过程：PR 打开时读取 diff 和涉及的系统，写出列出风险、预期效果、将检查的信号及埋点缺口的 rollout plan，并在 GitHub、GitLab.com、Bitbucket Cloud 上以 PR 评论发布（Origin 显示在 PR 页面）。Rollouts 响应部署事件，对照日志、指标和链路追踪检查改动，按环境分别跟踪，并在部署时以及之后 20 分钟、1 小时、1 天、3 天再次检查；没有记录部署的已合并改动可在页面点 Run checks 手动选择环境和 service 启动检查。检测到回归或改动未按预期生效时，会指出可疑改动、开 issue 并通知作者；可在 issue 页面点 Fix issue 启动 cloud agent，或关闭并填写原因（Fixed、Not a Real Issue、Expected、Duplicate、Other），Rollouts 不会自行合并、回滚或撤销改动。仅在 Teams 和 Enterprise 计划可用，需连接至少一个可观测性工具；设置中最多监视 200 个仓库，部署事件通过 API key 调用 `CreateEnvironment`、`CreateService`、`CreateDeployment`、`AppendDeploymentEvent` 上报，或选择通过 Vercel 发送。

**保留理由**：给出 rollout plan 的内容、20 分钟至 3 天的复检节奏、回归 issue 与修复流程、仓库数量上限和部署事件 API 上报方式。

---
