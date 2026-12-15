---
title: "构建自动运行的 Agent"
linkTitle: "自动运行的 Agent"
date: 2026-03-05
originalTitle: "Build agents that run automatically"
sourceUrl: "https://cursor.com/blog/automations"
author: "Jack Pertschuk, Jon Kaplan & Josh Ma"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 运行环境, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 推出 Cursor Automations，可按计划或由 Slack 消息、新建 Linear issue、合并的 GitHub PR、PagerDuty 事件等触发器启动，也支持用 webhook 自定义事件。触发后 agent 在云沙盒中运行，使用已配置的 MCP 和模型并验证自身输出，还带有 memory 工具从历史运行中学习。文中列举 Cursor 内部实践：安全审查在每个 push 到 main 时运行并把高风险发现发到 Slack；agentic codeowners 按影响范围分类风险、自动批准低风险 PR 并为高风险 PR 分配最多两名评审；PagerDuty 触发的故障响应通过 Datadog MCP 调查日志并附上修复 PR。还描述了每周变更摘要、测试覆盖率、bug 报告分诊等日常任务，以及 Rippling 每两小时运行的 cron agent。

**保留理由**：提供 Cursor Automations 的触发方式、云沙盒与 memory 机制，以及 Cursor 内部多种自动化工作流的具体配置与运作细节。

---
