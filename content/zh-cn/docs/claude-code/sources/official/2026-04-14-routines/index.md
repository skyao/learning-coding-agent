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
translation: 已翻译
collectedAt: 2026-12-02
tags: [功能更新, 运行环境, 协作流程, 开放与价格]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。已翻译。

**内容摘要**：routine 是配置一次（提示词、仓库、connectors）后即可按计划、通过 API 调用或响应事件运行的 Claude Code 自动化，运行在 Claude Code 的 web 基础设施上，不依赖本机开机。三种触发方式：定时（每小时、每晚或每周，CLI 中原有的 /schedule 任务现在是定时 routine）；API（每个 routine 有独立端点和认证令牌，POST 消息返回会话 URL）；webhook（首先支持 GitHub，每个匹配过滤条件的 PR 创建一个会话并持续接收该 PR 的更新）。文中列举了待办分流、文档漂移、部署验证、告警分流、SDK 移植等用例。research preview，面向启用了 Claude Code on the web 的 Pro、Max、Ultra、Team、Enterprise 用户，每日上限为 Pro 5 次、Max 15 次、Team 和 Enterprise 25 次，超出可用额外用量。

**保留理由**：说明 Claude Code 如何把交互式 agent 扩展为云端无人值守的触发式自动化（定时、HTTP、GitHub 事件），并给出按套餐的每日次数限制。

---

Claude Code 中的 routines 介绍

今天，我们以研究预览（research preview）的形式在 Claude Code 中推出 routines。routine 是一种你只需配置一次的 Claude Code 自动化，配置内容包括提示词、仓库和 connectors，之后它就能按计划、通过 API 调用或响应事件来运行。routines 运行在 [Claude Code 的 web 基础设施](https://code.claude.com/docs/en/claude-code-on-the-web)上，因此不依赖你的笔记本电脑保持开机。

开发者已经在用 Claude Code 自动化软件开发生命周期，但在此之前，cron 任务、基础设施和 MCP servers 这类额外工具都需要他们自己管理。routines 发布时即可访问你的仓库和 [connectors](https://claude.com/connectors)，所以你可以把自动化打包起来，并设定按计划或按触发条件运行。

## 工作方式

![](images/img-01-a7aedd.png)

### 定时 routine

给 Claude Code 一个提示词和一个运行频率（每小时、每晚或每周），它就会按该计划运行：

```
Every night at 2am: pull the top bug from Linear, attempt a fix, and open a draft PR.
```

（译注：意为「每晚 2 点：从 Linear 取出优先级最高的 bug，尝试修复并开一个草稿 PR。」）

如果你在 CLI 中使用 [/schedule](https://code.claude.com/docs/en/scheduled-tasks#compare-scheduling-options)，那些任务现在就是定时 routine。

### API routine

你也可以把 routine 配置为由 API 调用触发。每个 routine 都有自己的端点和认证令牌。POST 一条消息，返回一个会话 URL。这样就能把 Claude Code 接入你的告警系统、部署钩子、内部工具——任何你能发出 HTTP 请求的地方：

```
Read the alert payload, find the owning service, and post a triage summary to #oncall with a proposed first step.
```

（译注：意为「读取告警负载，找到负责该服务的团队，把分诊摘要和拟定的第一步发到 #oncall。」）

如果你是在 Claude Platform 上构建云端托管的 agent，而不是自动化 Claude Code，那么 [Claude Managed Agents 中的定时部署](https://claude.com/resources/articles/whats-new-in-claude-managed-agents)可以让你的 agent 具备同样的按计划运行能力。

### Webhook routine，首先支持 GitHub

可以给 routine 订阅 GitHub 仓库事件，让它在事件发生时自动启动。Claude 会为每个符合过滤条件的 PR 创建一个新会话，并运行你的 routine。

```
Please flag PRs that touch the /auth-provider module. Any changes to this module need to be summarized and posted to #auth-changes.
```

（译注：意为「请标记所有改到 /auth-provider 模块的 PR。该模块的任何改动都需要汇总并发布到 #auth-changes。」）

Claude 为每个 PR 开一个会话，并会持续把该 PR 的更新送入这个会话，因此它可以处理评论、CI 失败这类后续事项。

我们计划未来把基于 webhook 的 routine 扩展到更多事件来源。

## 团队在用 routines 做什么

早期使用 routines 的用户已经形成了几个常见模式：

### 定时 routine

- 待办积压管理：每晚对新 issue 做分诊，打标签、指派，并把摘要发到 Slack
- 文档漂移：每周扫描已合并的 PR，标记引用了已变更 API 的文档，并开 PR 更新

### API routine

- 部署验证：你的 CI/CD 流水线在每次部署后发来请求，Claude 针对新构建运行冒烟检查，扫描错误日志找回归，并把 go/no-go 结论发到发布频道
- 告警分诊：把 Datadog 指向 routine 的端点，Claude 拉取 trace，与近期部署做关联，并在值班人员打开告警之前就准备好一份草稿修复
- 反馈处理：文档反馈组件或内部仪表盘提交报告后，Claude 带着问题上下文对仓库开一个会话，并起草改动

### GitHub routine

- 库移植：每当有 PR 合并到 Python SDK，就触发一个 routine 把改动移植到对应的 Go SDK，并开一个对应的 PR
- 定制代码评审：在 PR 打开时，按你团队自己的清单检查安全与性能，在人类评审者查看之前留下行内评论

## 开始使用

routines 现已面向启用了 [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web#who-can-use-claude-code-on-the-web) 的 Pro、Max、Ultra、Team 和 Enterprise 计划的 Claude Code 用户提供。前往 [claude.ai/code](http://claude.ai/code) 创建你的第一个 routine，或在 CLI 中输入 /schedule。

routines 与交互式会话一样会消耗订阅用量额度。此外，routines 还有每日上限：Pro 用户每天最多运行 5 次 routine，Max 用户每天最多运行 15 次，Team 和 Enterprise 用户每天最多运行 25 次。超出这些上限后，你可以用额外用量运行更多 routine。详情[见文档](http://code.claude.com/docs/en/routines)。
