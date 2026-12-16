---
title: "隐私与数据治理"
linkTitle: "隐私与数据治理"
date: 2026-12-16
originalTitle: "Privacy and data governance"
sourceUrl: "https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 模型]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：文档说明 Grok Build 的两条数据流：LLM 请求会把 prompts 和代码上下文发送给模型提供商（如 Anthropic、Google），启用 Privacy Mode 时代码不用于 Grok Build 或其他 AI 模型提供商的训练；Cloud Agents 是唯一需要 Grok Build 存储代码的功能，会把仓库加密副本存于隔离 VM，若不希望存储代码可以不启用。大多数模型在 ZDR 协议下运行，但 Claude Fable 5.2、Claude Fable 5.1 和 Claude Fable 5 会由 Anthropic 保留输入输出用于自动与人工的防伤害审查（不用于训练或产品改进），Enterprise 或启用 Privacy Mode 的客户需在 dashboard 批准该模型的数据保留政策后才能请求，请求触发安全护栏时会自动路由到 Claude Opus。隐私与合规部分列出 TLS 1.2+ 传输加密、AES-256 静态加密和 Enterprise 可选的 CMEK，以及仅限美国的 data residency：US-only 数据驻留对符合条件的模型价格上浮 10%，仅面向 Enterprise、按团队启用，开通最多需两周，且 BYOK、自定义模型、MCP/外部集成、Bugbot 等不在保证范围内。

**保留理由**：记录了代码与请求的数据流、需数据保留的例外模型、审批流程、加密与 US-only 数据驻留的价格和排除项。

---

隐私与数据治理（Privacy and data governance）

在另一个界面方面，Grok Build TUI 的保证是[零数据保留（Zero Data Retention）](https://docs.grok.com/build/enterprise#zero-data-retention)，在团队级别强制执行，因此推理层不会保留任何提示词、代码或响应。在 Agents Window 中，隐私模式（Privacy Mode）是一项团队设置，对 Enterprise 默认开启，会按与模型提供商签订的零数据保留协议路由请求。两者都不涵盖使用你自己的 API 密钥发送的请求。

如果你要进行安全审查或合规评估，需要了解数据如何在 Grok Build 中流动：什么离开了你的环境、哪些保证适用，以及这些数据存储在哪里。

## 两条数据流

使用 Grok Build 时，数据有两条途径离开你的本地环境：

### 1. LLM 请求

使用 AI 功能时，Grok Build 会把提示词和代码上下文发送给 Anthropic、Google 等语言模型提供商。如果你使用的是 Grok Build 的自定义模型（例如 Composer），你的数据也可能由 Grok Build 的推理提供商处理。见[子处理商](https://trust.cursor.com/subprocessors)列表。

**启用隐私模式后**，你的代码绝不会被 Grok Build 或其他 AI 模型提供商用于训练。

隐私模式对 Enterprise 团队默认开启。详情见[隐私概览](https://cursor.com/privacy-overview)。

### 2. 云智能体（Cloud Agents）

云智能体是唯一需要 Grok Build 存储代码的功能。与 LLM 请求不同，云智能体需要在一段时间内访问你的仓库以进行修改。

**架构：**

* agent 运行在隔离的虚拟机中
* 每个 agent 拥有专用环境
* 与其他 agent 和用户隔离

**存储的内容：**

* 云智能体所操作仓库的加密副本

见[存储哪些数据、存在哪里以及保存多久](https://docs.grok.com/build/agents-window/cloud-agent/security#what-data-is-stored-where-and-for-how-long)。

云智能体是可选的。如果你的安全策略禁止存储代码，请不要启用云智能体。你仍然可以使用 Grok Build 的所有其他功能。

详情见[云智能体](https://docs.grok.com/build/agents-window/cloud-agent)。

## 需要数据保留的模型

大多数模型在 Grok Build 的 ZDR 协议下运行，因此提供商不会存储输入或输出，也不会用你的数据训练（阅读更多关于 Grok Build 数据使用政策的内容：[数据使用](https://cursor.com/data-use)）。少数模型要求提供商保留数据，不在这些协议的覆盖范围内。对于 Enterprise 客户、启用了隐私模式的 Teams，以及启用了隐私模式的个人客户，Grok Build 要求先获得管理员批准才能使用。

[Claude Fable 5.2](https://docs.grok.com/build/agents-window/models/claude-fable-5-2)、[Claude Fable 5.1](https://docs.grok.com/build/agents-window/models/claude-fable-5-1) 和 [Claude Fable 5](https://docs.grok.com/build/agents-window/models/claude-fable-5) 就是这样工作的。Anthropic 会存储它们的输入和输出，以执行自动和人工的防伤害审查。这些数据不会用于训练或产品改进。对于 Enterprise 客户和启用了隐私模式的客户，在从 [dashboard](https://grok.com/dashboard/workspace-settings?openModelConsent=claude-fable-5) 批准该模型的数据保留政策之前，对这些模型的请求会失败。启用（Opting in）会应用于整个团队。Enterprise 管理员仍可通过[模型访问控制](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#model-access-control)限制哪些用户组可以选择该模型。

当 Fable 请求触发其某个安全护栏时，Grok Build 会自动把该请求路由到 Claude Opus，让你的工作继续进行。

## 语音聊天

[语音聊天（Voice chat）](https://docs.grok.com/build/agents-window/agent/voice-chat)运行在 Grok Voice 上，SpaceXAI 作为经授权的子处理商，受 Grok Build 的零数据保留（ZDR）协议约束。关于子处理商的覆盖范围和合同承诺，见[子处理商列表](https://trust.cursor.com/subprocessors)和[数据处理附录（DPA）](https://cursor.com/terms/dpa)。

团队管理员可通过[团队设置](https://grok.com/dashboard/workspace-settings)中的 **Enable voice chat** 设置控制其可用性，这与[模型访问控制](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#model-access-control)下的文本模型允许列表相互独立。当组织使用自定义 LLM 网关（LLM Gateway）、强制实施私有推理（Private Inference），或仅限访问第一方模型时，语音聊天会自动不可用。

## 隐私模式的强制执行

在团队级别开启隐私模式，使每位团队成员都获得 ZDR 保证。

**团队级强制执行：**

1. 前往你的[团队 dashboard](https://grok.com/dashboard)
2. 导航到 Settings（设置）
3. 为团队启用隐私模式
4. 可选地强制实施，使成员无法将其关闭

**MDM 强制执行：**
如需额外的保障，可使用 Allowed Team IDs 策略。这可以防止用户在企业设备上登录个人账户（这些账户可能未启用隐私模式）。

关于策略详情，见[身份与访问管理](https://docs.grok.com/build/agents-window/enterprise/identity-and-access-management#allowed-team-ids)；关于 MDM 配置，见[部署模式](https://docs.grok.com/build/agents-window/enterprise/deployment-patterns#mdm-configuration)。

## 合规与合同

Grok Build 的 [DPA](https://cursor.com/terms/dpa) 包含遵循行业标准的数据保护承诺，包括数据最小化、访问控制和安全处理。

所有[子处理商](https://trust.cursor.com/subprocessors)均受适当的数据处理协议覆盖。

## 数据加密

Grok Build 对所有基础设施的数据进行加密，包括：

* 传输中的 TLS 1.2+
* 静态存储的 AES-256

Enterprise 客户可以使用客户管理加密密钥（Customer Managed Encryption Keys，CMEK）来加密存储在 Grok Build 基础设施中的数据。

启用 CMEK 后：

* 云智能体数据使用你的客户加密密钥加密
* 你控制密钥轮换和访问
* 你在标准加密之上获得一层额外安全保障

[联系销售](https://cursor.com/contact-sales?source=docs-cmek)为你的组织启用 CMEK。

## 数据驻留

数据驻留（data residency）控制你的代码和数据在何处处理与存储。为团队启用数据驻留后，适用功能的模型推理、数据处理和数据存储都会留在所选区域。

### 数据驻留覆盖哪些内容

数据驻留对受支持的功能和模型适用于三个相互独立的层：

| 层 | 范围 |
| :---- | :---- |
| **推理** | 模型推理完全在所选区域内运行。 |
| **数据处理** | 处理你的内容的数据管道仅在所选区域内运行。 |
| **数据存储** | 客户数据仅存储在所选区域内，包括备份。 |

* **仅限美国的数据驻留（US-only data residency）**将推理、处理和存储保留在美国。
* 联系你的客户经理（account executive）注册，或咨询其他区域。

### 美国数据驻留

#### 留在区域内的是什么

为团队启用仅限美国的数据驻留后，以下内容会保留在美国的基础设施上：

* 对受支持模型的输入和建议的推理
* 处理你的内容的数据处理管道
* 对你客户数据的存储
* 云智能体的使用，包括推理、处理和存储
* [Grok Bot](https://docs.grok.com/grok-bot/overview) 的使用，包括推理、处理和存储
* Tab、编辑和自动补全

**出差的用户：** 如果仅限美国团队的用户在国外，其请求仍会路由到仅限美国的基础设施。这可能会增加延迟。

#### 定价

仅限美国的数据驻留会对符合条件的模型（Models）的模型定价（Model pricing）产生 10% 的上浮。

#### 如何启用

仅限美国的数据驻留面向 Enterprise 客户提供，并按团队启用。由你的客户团队负责开通。从收到请求起，最多需要两周时间。联系你的客户团队注册某个团队。

#### 常见问题

**仅限美国的数据驻留是否适用于整个组织？**

它按团队启用，因此你可以只将其应用于有需要的团队。

**它覆盖云智能体吗？**

覆盖。云智能体的推理、处理和存储都可以仅限美国。

**它覆盖 Grok Bot 吗？**

覆盖。Grok Bot 的推理、处理和存储可以仅限美国。Grok Bot computers 已经在美国运行。

**如果用户到美国境外旅行会怎样？**

其请求仍会路由到仅限美国的基础设施。预计会增加一些延迟，但仅限美国的保证仍然保持。

**我可以使用任意模型吗？**

不可以。仅支持在[模型与定价](https://docs.grok.com/build/agents-window/models-and-pricing)页面的 US Data Residency 列中标记为符合条件的模型。在仅限美国的数据驻留启用期间，选择不支持的模型会返回错误，并且 Auto 只会从符合条件的模型中选择。

**什么可能会离开该区域？**

有些功能依赖外部服务或 Grok Build 无法控制的基础设施，因此无法为其提供美国数据驻留：

* **SSO / 身份验证**：无论区域为何，都会通过 Grok Build 的身份提供商路由。
* **自带密钥（Bring your own key，BYOK）**：不支持 BYOK 的美国数据驻留。
* **自定义模型**：通过 OpenAI 兼容的基础 URL 覆盖或第三方网关访问的自定义模型，会继承该网关或模型所在的区域，该区域可能不在美国。
* **MCP 与外部集成**：`@Web` 以及用户配置的 MCP 或连接器是独立的服务，各自有自己的区域。
* **Bugbot / 代码审查**：针对你仓库的基础设施运行，因此其区域取决于你的仓库所在位置。
* **共享链接**：如果链接被分享到仅限美国团队之外，无法向接收者保证仅限美国的驻留。
* **由 Slack 或 Web 触发的云智能体**：无法保证发起命令所在的区域。

**美国以外是否提供数据驻留？**

不提供。数据驻留仅限美国。如需咨询其他区域，请联系你的客户经理（account manager）。
