---
title: "Grok Build Router"
linkTitle: "Router"
date: 2026-12-13
originalTitle: "Grok Build Router"
sourceUrl: "https://docs.grok.com/build/agents-window/cursor-router"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [模型]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Grok Build Router 是 Auto 背后的模型路由系统，按任务类型与复杂度为每个请求挑模型：简单请求交给快速模型，复杂工作交给最强模型。在模型选择器里选 Auto 再选 Balance 或 Intelligence 即启用，用户不能指定具体模型，模型池由 Grok Build 管理并随时变化。三种优化模式为 Cost（沿用旧 Auto 逻辑）、Balance（兼顾智能、速度与成本）、Intelligence（难任务路由到最强模型，成本低于单用一个前沿模型）。企业版遵守团队的模型访问控制；团队面板可开关 Router、限定成员能选的模式，并把 Auto 设为全团队默认；SDK 里模型 id 是 `auto-smart`。

**保留理由**：展示 harness 把「模型选择」本身做成受策略约束的组件：路由不可手选、受团队模型白名单限制、还能被管理员强制为默认，是模型层治理的少见具体描述。

---

Grok Build Router

Grok Build Router 是 **Auto** 背后的模型路由系统。并非每个请求都需要前沿级别的智能，因此路由器会把每个请求交给适合该任务的模型：简单请求交给快速、高效的模型，复杂工作交给能力最强的模型。

> [!NOTE]
>
> Grok Build Router 目前仅在 Teams 和 Enterprise 套餐中可用。

## 工作原理

当你在模型选择器中选择 **Auto** 并选择 **Balance** 或 **Intelligence** 时，Grok Build Router 会对每个 agent 请求运行一个分类器（classifier），并根据任务类型和复杂度进行路由。路由器会挑选对该请求而言仍能产生相当质量、同时最具成本效益的模型。

Grok Build Router 由数据驱动，并由 Grok Build 管理。你无法自行挑选由哪个模型处理某个请求，而且随着新模型发布，模型池会不断变化。你通过选择优化模式来引导路由。

在 Enterprise 套餐中，Grok Build Router 会遵守团队的模型访问控制。如果某个模型对你们的团队被阻止，路由器会改路由到一个允许的模型。并不是必须保留某一个模型，但阻止许多模型会降低路由质量；如果某个模式所路由到的模型全部被阻止，请求就会退回经典 Auto 路由。当前模型池见[可用模型](/build/agents-window/help/models-and-usage/available-models#which-models-does-grok-build-router-route-across)。

## 优化模式

打开模型选择器，选择 **Auto**，然后在 **Optimize For** 下挑选一个模式：

* **Cost**：沿用此前的 Auto 路由逻辑。它优化 token 开销。
* **Balance**：在智能、速度和成本之间取得平衡。
* **Intelligence**：把更难的任务路由到能力最强的模型，成本低于运行单个前沿模型。

Balance 和 Intelligence 比 Cost 更快用完你的用量限额。你可以随时切换模式。

## 定价

Cost 模式按 Grok Build 模型请求计费，从每周池中扣除，不收取 Grok Build Token Rate。Balance 和 Intelligence 按每个请求所路由到的模型的标价（list price）计费。这些模式下的第三方路由还会产生 Grok Build Token Rate，除非其[缓存读取价格在每个定价层级都严格低于每百万 token $0.10](/build/agents-window/models-and-pricing#grok-build-token-rate)。

## 团队设置

管理员从[团队面板](/build/agents-window/account/teams/dashboard)配置 Grok Build Router。

* **Enable Grok Build Router**：开启或关闭路由。开启后，使用 Auto 的团队成员将由 Grok Build Router 路由。Enterprise 团队必须手动启用路由器，因为它默认关闭。在 Enterprise 套餐中，路由器还可以按[组织组（organization group）](/build/agents-window/enterprise/organization-groups)分别配置。
* **Routing preferences**：选择团队成员可以从 Auto 中选择哪些优化模式。最多可以禁用 2 个模式。
* **Underlying model**：在每个回复开头显示 Auto 路由到了哪个模型，或者保持隐藏。隐藏是默认且推荐的做法，这样结果会按自身优劣来评判，而不是按模型名称。适用于 Balance 和 Intelligence 模式。
* **Impose Auto**：让 Auto 成为团队所有人的默认模型。**Soft** 把每个新对话默认为 Auto，成员仍可切换模型。**Hard** 把模型选择器锁定为 Auto。两者默认都关闭。

## 通过 SDK 使用 Router

[TypeScript SDK](/build/agents-window/sdk/typescript#grok-build-router) 与 [Python SDK](/build/agents-window/sdk/python#grok-build-router) 把 Grok Build Router 暴露为模型 id `auto-smart`，参数为 `optimize_for`（取值为 `cost`、`balanced` 或 `intelligence`）。在硬编码某个选择之前，先调用 `Cursor.models.list()` 确认 Router 对该 API 密钥所属团队可用。

**TypeScript**

```typescript
import { Agent } from "@cursor/sdk";

await using agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: {
    id: "auto-smart",
    params: [{ id: "optimize_for", value: "balanced" }],
  },
  local: { cwd: process.cwd() },
});
```

**Python**

```python
import os

from cursor_sdk import Agent, LocalAgentOptions, ModelParameterValue, ModelSelection

with Agent.create(
    model=ModelSelection(
        id="auto-smart",
        params=[ModelParameterValue(id="optimize_for", value="balanced")],
    ),
    local=LocalAgentOptions(cwd=os.getcwd()),
) as agent:
    ...
```

SDK 运行的是 Grok Build agent 工作流。它不是独立的 chat-completions 或原始推理 API。关于模型目录发现、按运行覆盖模式以及故障排查，参见 [Grok Build Router in the TypeScript SDK](/build/agents-window/sdk/typescript#grok-build-router) 或 [Python SDK](/build/agents-window/sdk/python#grok-build-router)。

## 相关

* [Grok Build Router help](/build/agents-window/help/models-and-usage/cursor-router)
