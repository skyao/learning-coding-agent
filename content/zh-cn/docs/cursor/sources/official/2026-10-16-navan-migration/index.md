---
title: "Navan 借助 Cursor Cloud Agents 将一个月迁移缩短到一周"
linkTitle: "Navan 迁移缩至一周"
date: 2026-10-16
originalTitle: "Navan cuts a month-long migration down to a week, without freezing the codebase"
sourceUrl: "https://cursor.com/blog/navan"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [协作流程, 多智能体, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，抽取正文 prose 区域，删去导航、日期与阅读时长行、目录、Contact sales 按钮和侧栏客户数据卡片等网页元素；原文存为 original.md。

**内容摘要**：Navan 最近一次升级到 Spring Boot 4 的迁移涉及 8 个应用和 15 个库，在约一周内完成且没有冻结开发；两年前类似迁移耗时一个多月，一次糟糕的合并还让 master 分支锁了一天。Navan 用 Cursor Cloud Agents 让迁移计划一次制定后在自托管机器上对 8 个应用并行执行，智能体使用内部工具并启动浏览器点击验证改动。GitHub 相关工作跑在 Cursor 托管基础设施上，Snowflake 和 Slack 的内部 MCP 跑在 Navan 自托管机器上，Automations、Skills 和 Memories 也在其上运行。目前 Navan 约有 200 人活跃使用 Cloud Agents，相比 2026 年 4 月增长 10 倍；产品团队称 Cursor 能按既有设计生成智能体 prompt，一名工程师接手了此前需要 2 到 3 名工程师多个 sprint 的功能，并在接手两个陌生代码库时节省约两天上手时间。评审仍由人负责，工程师做最终判断并负责合并。

**保留理由**：提供 enterprise 团队使用 Cloud Agents、自托管机器、内部 MCP、浏览器验证和异步自动化的完整落地案例与量化收益，是现有资料里没有的客户实践细节。
