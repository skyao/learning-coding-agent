---
title: "模型与混合执行"
linkTitle: "模型与混合执行"
date: 2026-12-16
originalTitle: "Models and hybrid execution"
sourceUrl: "https://antigravity.google/docs/business/models/"
altUrls: ["https://antigravity.google/docs/business/models.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [模型, 开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Google Antigravity 商业与企业套餐中可用的模型及计费启用方式。Gemini Team plans、Workspace pay-as-you-go 和 Gemini Enterprise 提供第一方 Gemini 模型 Gemini 4 Neon、Gemini 4 Carbon、Gemini 4 Hydrogen 和 Orchestrator，以及通过预付费额度或企业管理员开启的 Claude Sonnet 5.5 (thinking) 和 Claude Opus 5.5 (thinking)；Gemini 4 Argon 与 Gemini 3.8 Flash 仅在 Gemini Enterprise 提供。文档列出各模型在 CLI / API 中的标识符（如 gemini-pro-orchestrator），说明 Claude 5.5 有 low、medium（默认）、high、max 四档 thinking 级别，并给出 App、IDE 与 CLI 中选择或切换模型及 --effort 的示例。最后说明混合执行：选择 Claude 模型时由该模型执行主要推理、规划、工具编排和代码生成，轻量第一方 Gemini 模型继续在后台处理上下文管理与摘要等高频协调工作，并消耗第一方 token。

**保留理由**：给出商业与企业各套餐的模型可用范围、CLI/API 标识符表、thinking 级别与 Orchestrator 在 Gemini Enterprise 中的固定搭配，以及第三方模型混合执行的计费说明。

---

模型与混合执行

配置组织中的开发人员可以使用哪些第一方 Gemini 和第三方合作伙伴模型，并了解 Antigravity 如何在多个模型之间协调推理和后台任务。

## 商业和企业套餐支持的模型

所有商业套餐

**[Gemini Team 套餐](https://antigravity.google/docs/teams)**、**[Workspace 按量付费（pay-as-you-go）](https://antigravity.google/docs/workspace)** 和 **[Gemini Enterprise](https://antigravity.google/docs/enterprise)**：

*   **第一方 Gemini**：**Gemini 4 Neon**、**Gemini 4 Carbon**、**Gemini 4 Hydrogen** 和 **[Orchestrator](https://antigravity.google/docs/models#orchestrator)** _（Carbon + Hydrogen）_。
*   **第三方模型**：**Claude Sonnet 5.5 (thinking)** 和 **Claude Opus 5.5 (thinking)** _（在 [Gemini Admin Console](https://antigravity.google/docs/business/gemini-admin-console) 中通过按量付费预付费额度，或在 Enterprise 中通过 Google Cloud 控制台选择启用（opt-in）；参见 [FAQ](https://antigravity.google/docs/faq#how-can-i-access-third-party-models-with-a-work-account)）_。

仅 Gemini Enterprise

**[Gemini Enterprise 套餐](https://antigravity.google/docs/enterprise)** 独有的额外模型 _（Gemini Team 套餐或 Workspace 按量付费中不可用）_：

*   **Gemini 4 Argon**
*   **Gemini 3.8 Flash**

### Gemini Enterprise 模型列表

下表列出所有 **Gemini Enterprise** 模型及其 CLI / API 标识符：

| 模型 | CLI / API 标识符 | Enterprise |
| --- | --- | --- |
| ![](images/img-01-75f49e.png)[Gemini 4 Neon](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity) | `gemini-4-neon` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 4 Carbon](https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity) | `gemini-4-carbon` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 4 Hydrogen](https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity) | `gemini-4-hydrogen` | ✅ |
| [Orchestrator](https://antigravity.google/docs/models#orchestrator) | `gemini-pro-orchestrator` | ✅† |
| ![](images/img-01-75f49e.png)[Gemini 4 Argon](https://antigravity.google/blog/gemini-4-argon-in-google-antigravity) | `gemini-4-argon` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.8 Flash](https://antigravity.google/blog/gemini-3-8-flash-in-google-antigravity) | `gemini-3.8-flash` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.7 Flash](https://antigravity.google/blog/gemini-3-7-flash-in-google-antigravity) | `gemini-3.7-flash` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.6 Flash](https://antigravity.google/blog/gemini-3-6-flash-in-google-antigravity) | `gemini-3.6-flash` | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.1 Pro](https://antigravity.google/blog/gemini-3-1-pro-in-google-antigravity) | `gemini-3.1-pro-preview` | ✅ |
| ![](images/img-02-3765c5.svg)[Claude Sonnet 5.5 (thinking)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/sonnet-5-5) | `claude-sonnet-5-5-<level>`\* | ✅\*\* |
| ![](images/img-02-3765c5.svg)[Claude Opus 5.5 (thinking)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/opus-5-5) | `claude-opus-5-5-<level>`\* | ✅\*\* |

\* 提供四个思考级别（<level>）：low、medium（默认）、high 和 max（例如 `claude-opus-5-5-high` 或 `claude-sonnet-5-5-max`）。

\*\* 默认关闭；需要[管理员选择启用（administrator opt-in）](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#enable-third-party-models)和按量付费计费。可在 **Google Cloud 控制台** 管理的 Gemini Enterprise 中使用（需先在 Standard 和 Plus 上启用 **超过配额按量付费使用（Pay-as-you-go usage above quota）**）、通过 Model Garden 的 Google Cloud 项目按量付费使用，以及在 **Gemini Team 套餐** 和 **Google Workspace 按量付费** 中通过 Gemini Admin Console 的预付费额度使用。第一方 Gemini 模型默认启用；Gemini Team 套餐、Workspace 按量付费和 Gemini Admin Console 部署包含三个 Gemini 4 模型（Gemini 4 Neon、Gemini 4 Carbon 和 Gemini 4 Hydrogen，以及 Orchestrator），而 Gemini 4 Argon 和 Gemini 3.8 Flash 仅在 Google Cloud 控制台和 Gemini Platform API 中提供。

† 在 Gemini Enterprise 中，Orchestrator 仅以 Gemini 4 Carbon（High）作为规划器、与作为执行器的 Gemini 4 Hydrogen（High）配对运行（需要这两个模型均可用）；自定义规划器和执行器选择（例如 Gemini 4 Neon 或 Claude 模型）仅在 Google AI Pro 和 Google AI Ultra 中可用。

## 选择模型和思考级别

管理员启用后，模型会自动出现在你的客户端中：

### Antigravity App 和 IDE

在聊天输入框（chat composer）中打开 **模型选择器（Model picker）** 并选择你偏好的模型（第三方模型出现在 **其他模型（Other Models）** 下）。

**Anthropic Claude Opus 5.5** 和 **Anthropic Claude Sonnet 5.5** 提供四个思考级别——`Low`、`Medium`（默认）、`High` 和 `Max`——在选择器中显示为单独的条目（例如 **Claude Opus 5.5 (High)**）。更高的级别允许对复杂任务进行更深入的推理，并消耗更多 token。

### Antigravity CLI

使用 `--model` 启动会话，或在会话中使用 `/model` 切换：

```bash
agy --model claude-opus-5-5-medium
agy --model claude-sonnet-5-5-medium
```

或者使用 `--effort`（或在会话中使用 `/effort`，`agy v1.2.11+`）指定基础模型 ID 来设置推理级别（Claude 5.5 为 `low`、`medium`、`high` 或 `max`；Gemini 4 Neon 和 Gemini 4 Hydrogen 支持 `xhigh`）：

```bash
agy --model claude-opus-5-5 --effort high
agy --model claude-sonnet-5-5 --effort high
```

### Orchestrator

当你的账号同时可以使用 **Gemini 4 Carbon** 和 **Gemini 4 Hydrogen**（包括通过 [ADC](https://antigravity.google/docs/business/authentication#application-default-credentials-adc)）时，**[Orchestrator](https://antigravity.google/docs/models#orchestrator)**（`gemini-pro-orchestrator`）会自动出现在模型选择器中（或运行 `agy --model gemini-pro-orchestrator`）。

在 Gemini Enterprise 中，Orchestrator 始终将 **Gemini 4 Carbon（`High`）** 用于规划和审阅，将 **Gemini 4 Hydrogen（`High`）** 用于实现——自定义规划器/执行器选择、**Orchestrator Settings** 和 `--effort` 不可用。

## 架构透明度：混合执行

当你选择 **Anthropic Claude Opus 5.5** 或 **Anthropic Claude Sonnet 5.5** 时，你选择的第三方模型执行所有主要推理、规划、工具编排和代码生成轮次。

轻量级第一方 Gemini 模型继续在后台运行，用于高频客户端侧协调——例如上下文管理和摘要。这些后台模型消耗第一方 token，可能会产生费用。

## 相关页面

[选择模型（所有套餐）](https://antigravity.google/docs/models)比较个人和企业套餐的模型可用性和能力。

[Gemini Enterprise 设置](https://antigravity.google/docs/enterprise)在 Google Cloud 控制台的 AI 开发者工具下启用第三方合作伙伴模型。
