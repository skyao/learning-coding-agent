---
title: "文档：用 advisor 工具升级难题决策"
linkTitle: "Advisor 工具"
date: 2026-12-15
originalTitle: "Escalate hard decisions with the advisor tool"
sourceUrl: "https://code.claude.com/docs/en/advisor"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：advisor 工具让 Claude 在任务关键时点咨询第二个通常更强的模型，例如确定方案前、反复卡在同一错误或宣布任务完成前。advisor 在 Anthropic 服务器端作为 server tool 运行，接收包含每次工具调用和结果的完整对话并返回指导，用户选择哪个模型担任 advisor，由 Claude 决定何时调用。可通过 /advisor 命令、设置中的 advisorModel 或 --advisor 标志配置，且 advisor 的能力排名必须不低于主模型。该工具处于实验阶段，需要 Anthropic API、Claude Platform on AWS 或 Claude Models on Google Cloud (Anthropic managed)，不支持 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry，在 AWS 或 Google Cloud 受管服务上需 Claude Code v2.1.300 或更高版本。每次调用按 advisor 模型费率额外计费，订阅计划计入用量限额；会话中开关 /advisor 不使主模型的 prompt cache 失效，但 advisor 自身每次调用都重新处理完整对话且不缓存。

**保留理由**：说明 advisor 工具的启用方式、主模型与 advisor 的配对规则、会话中的显示、计费与 prompt caching 影响，以及与其他多模型方案的对比。

---

用 advisor 工具升级难题决策

> 将你的主模型与一个更强的 advisor 模型配对，让 Claude 在任务的关键时刻咨询它。

> [!NOTE]
>
> advisor 工具是实验性的，需要 Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) 或 [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md)。在 Claude Platform on AWS 或 Claude Models on Google Cloud (Anthropic managed) 上，它需要 Claude Code v2.1.300 或更高版本。它在 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry 上不可用。行为、定价和可用性可能会发生变化。

advisor 工具让 Claude 在任务的关键时刻咨询第二个通常更强的模型，例如在确定方案之前、当反复卡在同一个错误上时，或在宣布任务完成之前。advisor 接收完整对话，包括每次工具调用和结果，并返回指导，Claude 在继续之前应用该指导。

advisor 作为[服务器端工具（server tool）](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)在 Anthropic 基础设施的服务器端运行，订阅账户和按 API 计费的账户都可使用。你选择哪个模型担任 advisor，由 Claude 决定何时调用它。

本页介绍如何启用 advisor、接受哪些模型配对、咨询期间 Claude 显示什么，以及 advisor 用量如何计费。

## 何时使用 advisor

advisor 适合长时、多步骤的任务，其中大多数轮次是常规工作，但计划质量决定结果。例如大型重构、错误反复出现的调试会话，以及你希望在 Claude 宣布完成前独立检查的任务。

在很少需要规划短的短任务上，或在每个轮次都需要最强模型的工作上，它带来的价值较小。对于这些情况，请改为[切换主模型](https://code.claude.com/docs/en/model-config.md#setting-your-model)，或参阅[advisor 如何与 opusplan 和子智能体比较](#compare-with-related-features)了解获取第二意见的其他方式。

## 启用 advisor

你可以用三种方式设置 advisor 模型：

* **`/advisor` 命令**：在会话中途设置或更改 advisor，并将其保存为默认值
* **`advisorModel` 设置**：在你的[设置文件](https://code.claude.com/docs/en/settings.md)中配置持久默认值
* **`--advisor` 标志**：在启动时为单个会话设置 advisor

上述每一种都会为[支持它的](#choose-an-advisor-model)主模型会话启用 advisor。会话启动后，Claude Code 会显示 `Advisor Tool (experimental) is on and may use more tokens · /advisor` 通知。要停止使用 advisor，请参阅[关闭 advisor](#turn-the-advisor-off)。

在某些计划上，将 Fable 用作 advisor 还需要你[同意将 Fable 用量计入用量额度（usage credits）](https://code.claude.com/docs/en/model-config.md#fable-and-usage-credits)。关于在你给出该同意之前会发生什么，请参阅 [Fable advisor 与用量额度](#fable-advisor-and-usage-credits)。

### 使用 `/advisor` 命令

不带参数运行 `/advisor` 打开列出可用 advisor 模型的选择器，或直接传入模型：

```
/advisor opus
```

命令会以 `Advisor set to` 加 advisor 模型名称进行确认。你的选择会保存到用户设置中的 `advisorModel`，并在会话间持久保留，除非 [`advisorModel` 条目](https://code.claude.com/docs/en/settings-reference#advisormodel)列出仅适用于当前会话的情况。

该命令在没有终端选择器的地方也可用：在[非交互模式](https://code.claude.com/docs/en/headless.md)下使用 `-p`、在 Agent SDK 中、在桌面应用中，以及通过 [Remote Control](https://code.claude.com/docs/en/remote-control.md)。这需要 Claude Code v2.1.260 或更高版本。在这些界面上：

* 不带参数运行 `/advisor` 打印当前 advisor 模型及其接受的别名。
* 带模型运行 `/advisor`，例如 `/advisor opus`，进行设置。
* 运行 `/advisor off` 将其关闭。

Claude Code 不会调用被设置中的 [`availableModels`](https://code.claude.com/docs/en/model-config#restrict-model-selection) 允许列表排除的已保存 advisor。要使用 advisor，请通过 `/advisor` 选择允许的模型。

Claude Code 仍会保存当前主模型不支持的 advisor。该 advisor 会在你通过 [`/model`](https://code.claude.com/docs/en/model-config#setting-your-model) 切换到[兼容的主模型](#choose-an-advisor-model)后激活。如果 API 在当前对话中已拒绝已保存的 advisor，即使你切换模型，它也会保持关闭，直到 `/clear` 或 `/compact`。

### 在设置中设置 `advisorModel`

要在不打开会话的情况下将 advisor 配置为默认值，请在设置文件中设置它：

```json
{
  "advisorModel": "opus"
}
```

### 使用 `--advisor` 标志

要在不更改已保存设置的情况下为单个会话设置 advisor，请用该标志启动：

```bash
claude --advisor opus
```

Claude Code 会在该会话中使用该标志而不是 `advisorModel` 设置。它不会在 `claude --help` 中列出 `--advisor`。在以下情况下，Claude Code 会在启动时退出并报错：

* 会话的主模型不支持 advisor
* 请求的模型（例如 Haiku 4.5）无法担任 advisor
* [`availableModels`](https://code.claude.com/docs/en/model-config#restrict-model-selection) 允许列表排除了请求的模型
* 你请求了 Fable，而你的账户仍需要[用量额度同意](#fable-advisor-and-usage-credits)

如果你用 `--advisor` 启动[后台会话](https://code.claude.com/docs/en/agent-view.md)且适用上述任一情况，Claude Code 会在没有 advisor 的情况下启动会话，而不是退出。

如果你传入的模型可以担任 advisor 但[排名低于你的主模型](#choose-an-advisor-model)，无论是否为后台会话，会话都会启动。你的主模型随后在没有 advisor 的情况下运行。

## 选择 advisor 模型

Claude Code 按担任 advisor 角色的能力对模型排序，advisor 的排名必须等于或高于会话的主模型。各行从排名最低的主模型到排名最高：

| 主模型 | 接受的 advisor |
| - | - |
| Haiku 4.5 | Fable、Opus、Sonnet、Haiku 5.5 |
| Sonnet 4.6 | Fable、Opus、Sonnet、Haiku 5.5 |
| Opus 4.6 | Fable、Opus、Sonnet 5 或更高、Haiku 5.5 |
| Sonnet 5 或 Haiku 5.5 | Fable、Opus 4.7 或更高、Sonnet 5 或更高、Haiku 5.5 |
| Opus 4.7 或 Opus 4.8 | Fable、Opus 4.7 或更高、Sonnet 5.5 |
| Sonnet 5.5 | Fable、Opus 5 或更高、Sonnet 5.5 |
| Opus 5 或 Opus 5.5 | Fable、Opus 5 或更高 |
| Fable 5 | Fable 5.2、Fable 5.1 或 Fable 5 |
| Fable 5.1 | Fable 5.2 或 Fable 5.1 |
| Fable 5.2 | Fable 5.2 |

Fable 5.2 要求 Claude Code v2.1.321 或更高版本，Fable 5.1 要求 v2.1.257 或更高版本。Fable 模型需要 [Fable 访问权限](https://code.claude.com/docs/en/model-config.md#work-with-fable)。将 Sonnet 5.5 用作 Opus 4.7 或 Opus 4.8 主模型的 advisor 需要 Claude Code v2.1.287 或更高版本。将 Haiku 5.5 用作主模型或 advisor 需要 Claude Code v2.1.293 或更高版本。

将 advisor 设为 `fable`、`opus` 或 `sonnet`。这些别名会解析为 Claude Code 为每个模型系列提供的[内置默认版本](https://code.claude.com/docs/en/model-config.md#model-aliases)，该版本随新的 Claude Code 发布而推进。你也可以传入完整模型 ID，例如 `claude-opus-5-5` 或 `claude-haiku-5-5`。Haiku 4.5 可以调用 advisor，但不能担任 advisor。

子智能体继承已配置的 advisor，并根据它们自己的模型应用相同的配对检查。

Claude Code 在发送请求前验证配对，API 会再次验证：

* 对于排名低于主模型的 advisor，Claude Code 不会将其附加到主模型的请求。`/advisor` 命令输出和通知会显示这一点；见 [advisor 能力低于当前主模型](https://code.claude.com/docs/en/errors.md#advisor-is-less-capable-than-the-current-main-model)。自身模型满足配对的子智能体仍可使用 advisor。
* 如果 API 拒绝 Claude Code 附加的 advisor 配对，Claude Code 会在没有 advisor 的情况下重新发送该请求。对话在没有 advisor 的情况下继续，因此你看不到错误，也得不到 advisor 调用。如果你随后通过 `/advisor` 选择不同的 advisor，它会在 `/clear` 或 `/compact` 之后以及新会话中生效。
* 如果主模型或 advisor 是 Claude Code 无法识别的模型，则不会附加 advisor。

### Fable advisor 与用量额度

在某些计划上，Fable 用量计入用量额度，Fable 作为 advisor 时也以相同方式计费。如果你的账户需要[同意将 Fable 用量计入用量额度](https://code.claude.com/docs/en/model-config.md#fable-and-usage-credits)，请在使用 Fable 作为 advisor 之前接受它。

在你接受它之前，当你输入 `/advisor fable` 或在 `/advisor` 选择器中选择 Fable 时，Claude Code 不会将 Fable 保存为 advisor。选择器会转而提示你使用 `/model fable`。如果 Fable 已经保存为你的 `advisorModel`，Claude Code 会在没有 advisor 的情况下发送请求。

要接受该同意，运行 `/model fable` 并选择继续使用 Fable。Claude Code 会记录该同意并[将 Fable 保存为你选定的模型](https://code.claude.com/docs/en/model-config.md#default-model-setting)。然后选择 Fable 作为 advisor。

### 常见模型配对

任何被接受的配对都可以工作。这些组合以不同方式平衡成本与能力：

| 配对 | 何时使用 |
| - | - |
| Sonnet 主模型 + Opus advisor | Sonnet 处理常规工作，将规划、含糊的失败和完成检查升级给 Opus |
| Sonnet 主模型 + Fable advisor | 在决策点获得 Fable 指导，而无需全程运行 Fable。需要 Fable 访问权限 |
| Haiku 主模型 + Opus advisor | 成本最低的主模型加上强规划。预期成本高于单独使用 Haiku，但低于将主模型切换为 Sonnet 或 Opus |
| Opus 主模型 + Opus advisor | 第二个 Opus 审阅第一个。适合独立检查比成本更重要的高风险任务 |
| Fable 主模型 + Fable advisor | Fable 可用时能力最高的配对。Claude Code 不会为 Fable 主模型应用 Opus 或 Sonnet advisor |
| Sonnet 主模型 + Sonnet advisor | 成本更低的第二意见，用于发现常规疏漏 |

## Claude 何时咨询 advisor

由 Claude 决定何时调用 advisor。它倾向于在确定方案之前、错误反复出现时以及宣布任务完成之前咨询，但时机由模型驱动而非基于规则。

你可以像请求任何工具一样在提示词中要求咨询，例如 `consult the advisor before you continue`。没有用于限制或强制 advisor 调用的设置；如果你希望 Claude 在任务中更频繁或更少地咨询，请在指令中说明。

## 会话期间你会看到什么

当 Claude 调用 advisor 时，在调用进行期间，转录中会显示一行 `Advising` 及 advisor 模型名称。结果返回时，该行会报告 advisor 是否给出了指导：

* **已审阅**：该行确认 advisor 已审阅对话。当 advisor 返回可读的指导时，按 `Ctrl+O` 阅读。
* **已拒绝**：该行显示 `Advisor declined to advise on this request`。如果 advisor 给出了原因，按 `Ctrl+O` 阅读。
* **不可用**：advisor 调用失败，该行显示 `Advisor unavailable (<error_code>)`，其中 `<error_code>` 是调用返回的代码。

Claude 通常遵循 advisor 的指导，但当自身证据与某个具体说法矛盾时会调整：如果建议的步骤尝试后失败，或文件内容与建议矛盾，Claude 会说明这一冲突，而不是无条件遵循指导。

advisor 始终接收完整对话，Claude 控制时机。如需更多控制或不同配置，请参阅[advisor 如何与子智能体和 opusplan 比较](#compare-with-related-features)。

## 成本

当 Claude 调用 advisor 时，advisor 模型会读取对话，因此每次调用都会按 advisor 模型的费率消耗 token，此外还有你主模型的用量。这些 advisor token 如何计费取决于你的账户类型：

* **API 计费**：advisor token 按 advisor 模型的输入和输出费率计费
* **订阅计划**：advisor 用量计入你计划的用量限额，例外是 Fable 作为 advisor 时，在 Fable 用量计入用量额度的计划上会计入[用量额度](https://code.claude.com/docs/en/model-config.md#fable-and-usage-credits)

关于 Fable advisor 如何与用量额度配合，请参阅 [Fable advisor 与用量额度](#fable-advisor-and-usage-credits)。

Claude 在决策点而不是每一轮调用 advisor，因此将更快的主模型与更强的 advisor 配对，通常比全程运行更强模型成本更低。advisor 用量会计入 [`/usage`](https://code.claude.com/docs/en/costs#track-your-costs) 显示的会话总计。

关于 advisor token 在 API 响应中如何报告，请参阅 Claude API 文档中的[用量与计费](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#usage-and-billing)。

## 对提示缓存的影响

在会话中途启用或禁用 advisor 不会使主模型的[提示缓存（prompt cache）](https://code.claude.com/docs/en/prompt-caching.md)失效。与[切换模型](https://code.claude.com/docs/en/prompt-caching.md#switching-models)不同，切换 `/advisor` 会保持缓存前缀不变，并且 advisor 返回的指导会在后续轮次中作为转录的一部分被缓存。

advisor 模型自身对对话的读取不会被缓存。每次 advisor 调用都会重新处理完整转录，调用之间没有复用。

## 要求

* **提供商**：Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) 或 [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md)，而非 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry。在 Claude Platform on AWS 或 Claude Models on Google Cloud (Anthropic managed) 上，advisor 需要 Claude Code v2.1.300 或更高版本。
* **LLM 网关**：通过使用 `ANTHROPIC_BASE_URL` 配置的 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)，可用性取决于网关是否将请求完整转发给 Anthropic API。如果网关或其上游无法识别 advisor 工具，请参阅[自动重试与错误转发](https://code.claude.com/docs/en/llm-gateway-protocol.md#automatic-retry-and-error-forwarding)了解 Claude Code 如何响应。
* **支持的主模型**：Fable、Opus 4.6 或更高、Sonnet 4.6 或更高、Haiku 4.5 或 Haiku 5.5。每个主模型接受哪些 advisor 见[选择 advisor 模型](#choose-an-advisor-model)。
* **功能标志获取**：除非你使用 Claude Platform on AWS 或 Claude Models on Google Cloud (Anthropic managed)，否则 advisor 需要从 Anthropic 获取一个功能标志。带有会关闭获取的变量（例如 `DISABLE_TELEMETRY`）的会话没有该标志。要检查你的会话，请参阅[哪些会话会跳过获取或启动时没有该标志](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)。

## 关闭 advisor

要停止使用 advisor，运行 `/advisor off` 或在 `/advisor` 选择器中选择 **No advisor**：

```
/advisor off
```

要完全禁用 advisor 工具，设置 `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1`。`/advisor` 命令将不可用，任何已配置的 `advisorModel` 都会被忽略。`--advisor` 标志会被接受但不起作用。见[环境变量](https://code.claude.com/docs/en/env-vars.md)。

## 与相关功能比较

advisor 是组合模型强项的几种方式之一。根据你希望第二个模型在何时参与来选择。

| 方式 | 更强模型何时运行 | 如何启动 |
| - | - | - |
| Advisor 工具 | 任务中途的决策点 | Claude 在需要指导时调用它 |
| [`opusplan`](https://code.claude.com/docs/en/model-config#opusplan-model-setting) | 在 plan 模式期间（当[被 `availableModels` 允许](https://code.claude.com/docs/en/model-config#restrict-model-selection)时），然后切换到 Sonnet 执行 | 你进入 plan 模式 |
| 设置了 `model` 的[子智能体](https://code.claude.com/docs/en/sub-agents.md#choose-a-model) | 整个委派的子任务期间 | Claude 委派，或你调用子智能体 |
| [`/model`](https://code.claude.com/docs/en/model-config#setting-your-model) | 从下一个请求开始 | 你切换模型 |

## 另请参阅

* [模型配置](https://code.claude.com/docs/en/model-config.md)：切换模型、设置 effort 级别并使用 `opusplan`
* [有效管理成本](https://code.claude.com/docs/en/costs.md)：跟踪跨模型的 token 使用
* [Claude API 中的 Advisor 工具](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)：了解底层服务器端工具，或直接从 Messages API 使用它
* [The advisor 策略](https://claude.com/blog/the-advisor-strategy)：为什么将快速主模型与更强的 advisor 配对有效
