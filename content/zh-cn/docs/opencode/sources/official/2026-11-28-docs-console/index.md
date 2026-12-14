---
title: "控制台简介（Console）"
linkTitle: "控制台"
date: 2026-11-28
sourceUrl: "https://opencode.ai/zh/docs/console/"
altUrls: ["https://opencode.ai/zh/docs/console.md", "https://opencode.ai/docs/console/"]
publisher: "OpenCode（Anomaly）"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-14
tags: [商业与规模, 产品形态]
products: [opencode]
updatedAt: "1a7af0f7ab"
dateNote: "文档页不标发布日期，date 取仓库 services/site/src/docs/content/zh/ 下该文件最后提交的日期（UTC），updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：取自 opencode.ai 官方文档的中文版（`/zh/docs/console.md`，与站内渲染同源），正文为官方中文原文，未翻译；标题取自页面原标题，个别英文标题加了中文括注。为本站渲染，代码块的路径标题写成 `{title=…}` 属性，`jsonc` 代码块标为 `json`（本机高亮器没有 jsonc），除此之外未改动正文。

**内容摘要**：OpenCode 控制台是可选服务，提供工作区与团队共享、推理模型、通过网关接入自有提供商账号、用量跟踪与预算控制、团队范围策略、网页搜索，以及在 Claude Code、Codex 等 harness 中使用控制台模型。订阅方面，OpenCode Go、Go Plus 和 Go Teams 分别为每月 $10、$40 和每位成员 $20，用于访问开源模型。使用控制台无需组建团队，每个账号自带仅有一名成员的 Personal 工作区；快速开始为登录控制台、订阅 Go 或充值额度或接入提供商、在 OpenCode 中运行 `/connect` 并选择该工作区。Policies 页面中的 Providers 和 Tools 规则作用于连接到该工作区的所有客户端，以策略语句下发，优先级高于成员的用户配置和项目配置，约一分钟内生效，但托管偏好设置和系统配置文件仍优先。

**保留理由**：说明策略的作用范围与优先级：工作区下发的 Providers/Tools 规则覆盖成员配置、约一分钟生效、并让位于托管设置和系统配置，是 harness 权限与合规控制的分层模型；订阅价格与「Personal 工作区默认存在」交代了商业形态的基线。

---

[OpenCode 控制台](https://opencode.ai/console) 是一项可选服务，无论你独自使用 OpenCode 还是与团队协作，它都能带来更多便利。

- [工作区](https://opencode.ai/zh/docs/console/workspaces)：与你的[团队](https://opencode.ai/zh/docs/console/members)共享访问权限
- [推理](https://opencode.ai/zh/docs/console/models)：同时提供专有模型和开源模型
- [提供商](https://opencode.ai/zh/docs/console/providers)：通过控制台网关接入你自己的提供商账号
- 用量跟踪和[预算](https://opencode.ai/zh/docs/console/budgets)控制
- 部署团队范围的策略，控制 OpenCode 的行为
- [网页搜索](https://opencode.ai/zh/docs/console/websearch)
- [Harnesses](https://opencode.ai/zh/docs/console/harnesses)：在 Claude Code、Codex 和其他 agent 中使用控制台模型
- [OpenCode Go、Go Plus 和 Go Teams](https://opencode.ai/zh/docs/console/go)：每月 $10、$40 和每位成员 $20 的订阅，用于访问开源模型

## 快速开始

使用控制台不需要组建团队。每个账号都自带一个 **Personal** 工作区，其中只有你一个成员。

1. 登录 [控制台](https://opencode.ai/console)。
2. 订阅 [Go](https://opencode.ai/zh/docs/console/go)、充值[额度](https://opencode.ai/zh/docs/console/billing#add-credits)，或接入一个[提供商](https://opencode.ai/zh/docs/console/providers)。
3. 在 OpenCode 中运行 `/connect` 并选择该工作区。
4. （可选）[邀请](https://opencode.ai/zh/docs/console/members#invite-members)你的团队成员。

```text
/connect
```

## 策略

Policies 页面中的 Providers 和 Tools 规则会作用于连接到该工作区的所有 OpenCode 客户端。这些规则以[策略](https://opencode.ai/zh/docs/policies#console)语句下发，优先级高于成员的用户和项目配置，并在大约一分钟内生效。托管偏好设置和系统配置文件仍优先于工作区配置；请参阅[优先级](https://opencode.ai/zh/docs/policies#precedence)。
