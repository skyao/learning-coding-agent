---
title: "Claude Code 中的 routines 介绍"
linkTitle: "Routines 定时与事件触发"
date: 2026-04-14
originalTitle: "Introducing routines in Claude Code"
sourceUrl: "https://claude.com/resources/articles/introducing-routines-in-claude-code"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新, 运行环境, 协作流程, 开放与价格]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。待翻译。

**内容摘要**：routine 是配置一次（提示词、仓库、connectors）后即可按计划、通过 API 调用或响应事件运行的 Claude Code 自动化，运行在 Claude Code 的 web 基础设施上，不依赖本机开机。三种触发方式：定时（每小时、每晚或每周，CLI 中原有的 /schedule 任务现在是定时 routine）；API（每个 routine 有独立端点和认证令牌，POST 消息返回会话 URL）；webhook（首先支持 GitHub，每个匹配过滤条件的 PR 创建一个会话并持续接收该 PR 的更新）。文中列举了待办分流、文档漂移、部署验证、告警分流、SDK 移植等用例。research preview，面向启用了 Claude Code on the web 的 Pro、Max、Ultra、Team、Enterprise 用户，每日上限为 Pro 5 次、Max 15 次、Team 和 Enterprise 25 次，超出可用额外用量。

**保留理由**：说明 Claude Code 如何把交互式 agent 扩展为云端无人值守的触发式自动化（定时、HTTP、GitHub 事件），并给出按套餐的每日次数限制。
