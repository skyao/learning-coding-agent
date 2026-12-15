---
title: "文档：模型配置（Model configuration）"
linkTitle: "模型配置"
date: 2026-12-15
originalTitle: "Model configuration"
sourceUrl: "https://code.claude.com/docs/en/model-config"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档介绍 Claude Code 的模型配置方式：可以用 default、best、fable、sonnet、opus、haiku、sonnet[1m]、opus[1m]、opusplan 等模型别名，也可以用完整模型名或各提供商的模型 ID，别名在不同提供商上解析到不同版本。设置模型的优先级依次为会话内 /model、启动参数 --model、环境变量 ANTHROPIC_MODEL、settings 中的 model 字段，以及用于新会话默认值的 ANTHROPIC_DEFAULT_MODEL。文档还说明通过 availableModels、enforceAvailableModels、deniedModels 与 availableModelsMatch 限制可选模型，组织默认模型与组织 effort 上限，以及 fallbackModel 回退链和由安全分类器触发的自动模型回退（回退链最多保留三个模型）。effort 等级包括 low、medium、high、xhigh、max，另有 ultracode 开关，文档同时说明扩展思考、自适应推理与 thinking 关闭限制。扩展上下文方面，Fable 模型、Sonnet 5 及以后、Haiku 5.5、Opus 4.6 及以后和 Sonnet 4.6 支持 1M token 上下文；自动压缩窗口可通过 /autocompact、autoCompactWindow、--autocompact 或 CLAUDE_CODE_AUTO_COMPACT_WINDOW 设置，原生 1M 模型的 auto 默认在约 400K 时压缩（约 367K 触发）。文档末尾还涵盖第三方部署的模型固定、modelOverrides、提示缓存环境变量和版本历史。

**保留理由**：提供模型别名解析、模型选择优先级、可用模型限制、回退链与自动回退、effort 与思考控制、1M 上下文、自动压缩窗口及第三方部署固定模型等配置机制和设置项。

---

模型配置

> 配置 Claude Code 使用的模型、推理力度等级（effort level）、扩展上下文（extended context）以及自动压缩窗口（auto-compact window）

## 可用模型

对于 Claude Code 中的 `model` 设置，你可以配置以下任一项：

* 一个**模型别名（model alias）**
* 一个**模型名**
  * Anthropic API：完整的**[模型名](https://platform.claude.com/docs/en/about-claude/models/overview)**
  * Amazon Bedrock：一个推理配置文件（inference profile）ARN
  * Microsoft Foundry：一个部署名（deployment name）
  * Google Cloud's Agent Platform：一个版本名（version name）

关于哪种模型和推理力度等级适合不同类型工作的指引，请参阅博客上的 [在 Claude Code 中选择 Claude 模型和推理力度等级](https://claude.com/blog/claude-model-and-effort-level-in-claude-code)。

> [!NOTE]
>
> `ANTHROPIC_BASE_URL` 改变的是请求发送的位置，而不是由哪个模型来回答。要经由 LLM 网关（LLM gateway）路由 Claude 的请求，请参阅 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)。

### 模型别名

使用模型别名可以在无需记住确切版本号的情况下选择模型设置：

| 模型别名 | 行为 |
| - | - |
| **`default`** | 配合 `--model` 标志或 `/model` 命令使用时，回退到[你账户的运行时默认值](#default-model-setting) |
| **`best`** | 使用与 `opus` 相同的模型 |
| **`fable`** | 为你的提供商使用 [Fable 模型](#fable-alias-resolution)，适合最困难、运行时间最长的任务 |
| **`sonnet`** | 使用 Sonnet，适合较轻量、范围明确的任务 |
| **`opus`** | 使用 Opus，是大多数编程及其他复杂多步工作的推荐起点 |
| **`haiku`** | 使用快速高效的 Haiku 模型处理简单任务 |
| **`sonnet[1m]`** | 为长会话使用带 [100 万 token 上下文窗口](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model)的 Sonnet。当 `sonnet` 已经解析为自带 1M 窗口的 Sonnet 5.5 或 Sonnet 5 时，此别名无效 |
| **`opus[1m]`** | 为长会话使用带 [100 万 token 上下文窗口](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model)的 Opus。当 `opus` 已经解析为自带 1M 窗口的 Opus 4.7 或更高版本时，此别名无效 |
| **`opusplan`** | 特殊模式：在计划模式（plan mode）下使用 `opus`，随后执行时切换到 `sonnet` |

`opus`、`sonnet` 和 `haiku` 别名在 Anthropic API 上解析为最新版本，在一些其他提供商上则解析为较早的版本：

| 提供商 | `opus` | `sonnet` | `haiku` |
| :- | :- | :- | :- |
| Anthropic API | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
| [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) | Opus 5.5 | Sonnet 4.6 | Haiku 4.5 |
| [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md) | Opus 5.5 | Sonnet 5.5 | Haiku 4.5 |
| Amazon Bedrock | Opus 5.5 | Sonnet 4.5 | Haiku 4.5 |
| 仅 [Mantle](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint) | Opus 5.5 | Sonnet 5 | Haiku 4.5 |
| Google Cloud's Agent Platform、Microsoft Foundry | Opus 5.5 | Sonnet 5.5 | Haiku 4.5 |

除非你设置了 `ANTHROPIC_DEFAULT_FABLE_MODEL`，否则 `fable` 别名在 [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) 会话中解析为 Fable 5，在其他所有地方解析为 Fable 5.2。

未配置为提供 `claude-fable-5-2` 的网关会拒绝针对该模型的请求。要通过提供 Fable 5.2 的网关使用它，请用 `/model claude-fable-5-2` 选择它。

在 `opus` 或 `sonnet` 解析为较旧模型的情况下，可以通过显式选择完整模型名或设置 `ANTHROPIC_DEFAULT_OPUS_MODEL` 或 `ANTHROPIC_DEFAULT_SONNET_MODEL` 来使用较新的模型。

较早的版本会将这些别名解析为更旧的模型。关于每个别名发生变更时所对应的版本，请参阅[版本历史](#version-history)。

别名指向你的提供商的推荐版本，并会随时间更新。要固定到某个特定版本，请使用完整模型名（例如 `claude-opus-5-5`），或设置相应的环境变量，例如 `ANTHROPIC_DEFAULT_OPUS_MODEL`。

> [!NOTE]
>
> Sonnet 5.5 需要 Claude Code v2.1.284 或更高版本，Opus 5.5 需要 v2.1.280 或更高版本。如果较旧版本对其中某个模型的请求失败，请参阅 [Claude Code 不支持此模型](https://code.claude.com/docs/en/errors.md#claude-code-does-not-support-this-model)。Haiku 5.5 需使用 v2.1.293 或更高版本。运行 `claude update` 进行升级。

### 使用 Fable

[Claude Fable 模型](https://platform.claude.com/docs/en/about-claude/models/overview)是 Claude Code 中能力最强的模型，适合单次会话难以完成的大型任务。它们能维持长时间的自主会话，先调查再行动，并且比更小的模型更频繁地验证自己的工作。

没有任何套餐或提供商把 Fable 模型作为按账户类型的默认模型。请显式选择它：

* **Fable 5.2**：运行 `/model fable`，或以 `claude --model fable` 启动。在 [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) 会话中，改为运行 `/model claude-fable-5-2`。
* **Fable 5.1 或 Fable 5**：通过模型 ID 选择。在 Anthropic API 上，运行 `/model claude-fable-5-1` 或 `/model claude-fable-5`，或以 `claude --model claude-fable-5-1` 启动。在其他提供商上，使用你的提供商的模型 ID，或用 `ANTHROPIC_DEFAULT_FABLE_MODEL` [将其固定](#pin-models-for-third-party-deployments)。

在 Pro、Max、Ultra、Team 和 Enterprise 套餐上，保存在用户设置中的 `claude-fable-5-1` 模型会迁移到 `fable` 别名：

* **Pro、Max 或 Ultra 套餐**：你首次运行 v2.1.321 或更高版本时发生迁移。在终端中，启动时的模型行可能显示一次 `(auto-updated)`。
* **Team 或 Enterprise 套餐**：迁移要等待你组织的设置，因此可能发生在稍后的某次启动，也可能根本不发生。它从下一个会话起生效，且不会出现 `(auto-updated)` 行。要检查你的模型，请运行 `/model`。

迁移之后，除非你为 Fable 5.2 [设置了等级](#adjust-effort-level)，否则会话会以 Fable 5.2 的默认推理力度启动。Console 账户、第三方提供商以及项目、本地或托管设置会保留 `claude-fable-5-1`。

被 Fable 模型的安全分类器（safety classifier）标记的请求（最常见于网络安全和生物学领域）会触发[自动模型回退](#automatic-model-fallback)。

要充分发挥 Fable 的作用：

* **描述结果，而不是步骤**：把你想要的结果交给它，让它规划路径。为了让它持续朝该结果努力，请[设置一个目标](https://code.claude.com/docs/en/goal.md)。
* **把含义不明的问题交给它**：根因调查、故障调试和架构决策，正是额外的调查与验证能带来回报的地方。
* **省去验证提醒**：它验证自身工作所需的提示更少，因此提醒它测试或检查通常没有必要。
* **把更大的任务交给它**：交给它你通常会拆成若干部分的工作。它能维持长会话而不丢失脉络。

> [!NOTE]
>
> Fable 5.2 需要 Claude Code v2.1.321 或更高版本，Fable 5.1 需要 v2.1.257 或更高版本。如果较旧版本对其中某个模型的请求失败，请参阅 [Claude Code 不支持此模型](https://code.claude.com/docs/en/errors.md#claude-code-does-not-support-this-model)。运行 `claude update` 进行升级。关于零数据保留（zero data retention）下的可用性，请参阅 [ZDR 下的模型可用性](https://code.claude.com/docs/en/zero-data-retention.md#model-availability-under-zdr)。

在 Anthropic API 上，除非 [`availableModels`](#restrict-model-selection) 或[组织模型限制](#organization-model-restrictions)将其排除，Fable 模型会出现在 `/model` 选择器中。当你的组织完全无法使用 Fable 时（例如在[零数据保留](https://code.claude.com/docs/en/zero-data-retention.md#model-availability-under-zdr)下），该行仍留在选择器中并呈灰色，同时附有说明原因的备注。

#### Fable 与用量积分

取决于你的套餐和席位层级（seat tier），Fable 的使用可能会计入[用量积分（usage credits）](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)，而不是从套餐包含的额度中扣除。发生这种情况时，`/model` 选择器会在 Fable 行显示「需要用量积分」。要管理用量积分，请参阅[为你的订阅添加用量积分](https://code.claude.com/docs/en/costs.md#add-usage-credits-to-your-subscription)。

在交互式会话中，Claude Code 可以显示一个 Fable 用量积分同意提示。你可以使用用量积分继续使用 Fable，也可以切换到你的默认模型。你也可以关闭该提示：

* 当你用 `/model` 选择 Fable 模型时，你会保留当前模型。
* 会话中途，Claude Code 要么[结束本轮](https://code.claude.com/docs/en/errors.md#the-prompt-to-confirm-went-unanswered)，要么在你的默认模型上继续本轮。

当你通过 `/login` 登录且在终端或 VS Code 中继续使用 Fable 时，Claude Code 会把该选择保存到之后的会话。在交互式终端会话中连接了 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 时，你也可以在自己的设备上回答会中提示，该回答在本次会话期间有效。在设备上回答需要 Claude Code v2.1.323 或更高版本。

会中提示会一直等待你的回答。在以下会话中，它也可以在 [`dialogExpiry`](https://code.claude.com/docs/en/settings-reference#dialogexpiry) 截止时间（默认为五分钟）关闭：

* 连接了 Remote Control 的会话
* [分屏队友（split-pane teammate）](https://code.claude.com/docs/en/agent-teams.md#choose-a-display-mode)会话
* [后台会话](https://code.claude.com/docs/en/agent-view.md)
* [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 应用（如 VS Code）中的会话

如果截止时间过去，Claude Code 会结束本轮而不发送请求，并保留你的模型。下一次你在 Fable 上发消息时，提示会再次出现。如果你在提示打开时发送消息，本轮也可能以同样方式结束。

在带 `-p` 标志的[非交互模式](https://code.claude.com/docs/en/headless.md)下，以及在不显示该提示的 Agent SDK 应用中，Claude Code 从不请求同意。当那里的 Fable 请求会计入用量积分时，Claude Code 不经询问直接计费。

### 设置模型

你可以通过多种方式配置模型，按优先级从高到低排列如下：

1. **会话期间**：使用 `/model <alias|name>` 立即切换，或运行不带参数的 `/model` 打开选择器。参见 [Claude Code 何时要求你确认切换](https://code.claude.com/docs/en/prompt-caching.md#switching-models)
2. **启动时**：以 `claude --model <alias|name>` 启动
3. **环境变量**：设置 `ANTHROPIC_MODEL=<alias|name>`
4. **设置**：使用 `model` 字段在设置文件中永久配置
5. **[新会话的默认值](#set-a-default-model-for-new-sessions)**：设置 `ANTHROPIC_DEFAULT_MODEL=<alias|name>`

`/model` 会通过在你的用户设置中写入 `model` 字段，把你的选择保存为新会话的默认值。在选择器中：

* `Enter`：切换模型并保存为你的默认值
* `s`：仅为当前会话切换模型，不改动你的默认值。要使用其他按键，请重新绑定 [`modelPicker:thisSessionOnly`](https://code.claude.com/docs/en/keybindings#model-picker-actions)

直接输入 `/model <name>` 的行为等同于 `Enter`。要仅为当前会话切换，请用 `/model` 打开选择器，并在该模型的行上按 `s`。

在 Enterprise 套餐上，当你用自己的 claude.ai 账户登录并通过 `/model` 保存默认值后，Claude Code 还会把该选择记录在该账户上。这需要 Claude Code v2.1.280 或更高版本。

* 当你的管理员尚未设置[组织默认模型](#organization-default-model)时，[Default 选项](#default-model-setting)可以解析为所记录的模型；当它这样解析时，选择器中 Default 行会显示该模型的名称。
* 如果[模型限制](#restrict-model-selection)排除了所记录的模型，或者你的账户无法使用该模型，且管理员尚未设置组织默认模型，那么 Default 选项的解析就如同没有记录任何模型一样。
* 如果你在 `/model` 中选择 Default 或 `opusplan`，所记录的选择不会改变。

如果你用 `/model` 切换模型，该切换也会作用于[继承主对话模型的子代理](https://code.claude.com/docs/en/sub-agents.md#choose-a-model)，因为 Claude 启动这些子代理时，Claude Code 会根据会话当前使用的模型来解析它们的模型。在 Claude 把研究或测试运行委派给某个子代理之前切换到 Opus，那项工作也会在 Opus 上运行。要让自定义子代理保持使用较小的模型，请在其定义中设置 `model`。

如果你在[非交互模式](https://code.claude.com/docs/en/headless.md)（带 `-p` 标志）下用 `/model` 设置模型，你的选择仅适用于当前会话。该模式下的 `/model` 需要 Claude Code v2.1.205 或更高版本。

在 v2.1.144 至 v2.1.152 中，`/model` 仅应用于当前会话，在选择器中按 `d` 会保存默认值。

`--model` 标志和 `ANTHROPIC_MODEL` 环境变量仅适用于你用它们启动的会话。要同时在不同终端运行不同模型，请分别用各自的 `--model` 标志启动，而不是用 `/model` 切换。

当 Claude Code 直接与 Anthropic API 通信，或通过代理它的 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)通信时，`/model` 选择器中会显示价格，某一行的价格就是该行所选模型的价格。在 [Amazon Bedrock 等第三方提供商](https://code.claude.com/docs/en/third-party-integrations.md)和 [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway)上，由你的提供商或网关决定你支付多少，因此选择器各行不显示价格。价格只是一个显示标签，不影响某一行选择哪个模型，也不影响你的提供商如何计费。在 v2.1.206 之前，[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) 和网关会话会显示 Anthropic 标价，而且某一行显示的价格可能不同于它实际选择的模型。

如果你或你的组织配置了 [PreModelSwitch 钩子](https://code.claude.com/docs/en/hooks.md#premodelswitch)，它们会在请求的切换生效前运行，并且可以阻止切换或要求你确认。要查明钩子为何阻止切换以及如何处理，请参阅[模型切换被 PreModelSwitch 钩子阻止](https://code.claude.com/docs/en/errors.md#model-switch-was-blocked-by-a-premodelswitch-hook)。

如果某个[托管插件](https://code.claude.com/docs/en/settings-reference.md#enabledplugins)或其钩子加载失败，你仍然可以切换模型。该插件的 PreModelSwitch 钩子不会运行，因此其中一个本会阻止的切换可以继续进行。其他已加载的 PreModelSwitch 钩子仍会运行，并且可以阻止切换。如果 v2.1.323 之前的 Claude Code 以 `so organization-managed PreModelSwitch hooks could not be checked` 拒绝切换，请更新 Claude Code。

要查看哪里失败了，在会话中运行 `/plugin` 并打开 [**Errors** 标签页](https://code.claude.com/docs/en/plugins/troubleshooting.md#failed-to-load-hooks-from-and-hooks-that-dont-fire)。如果那里没有列出任何内容，请在 shell 中用 `claude --debug` 启动一个新会话，切换到另一个模型，然后阅读[调试日志](https://code.claude.com/docs/en/hooks.md#debug-hooks)。在你修复插件，或[插件更新](https://code.claude.com/docs/en/plugins/install.md#keep-plugins-updated)把管理员的修复带到你的机器之后，在会话中运行 `/reload-plugins` 让它的钩子开始运行。

当你通过 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 的 `setModel()` 方法、通过 [Desktop 应用](https://code.claude.com/docs/en/desktop.md)等应用，或从通过 [Remote Control](https://code.claude.com/docs/en/remote-control.md)连接设备切换模型时，Claude Code 会在切换时检查该值：

* **Agent SDK 或应用**：在 Claude Code v2.1.268 或更高版本中，除非 Claude Code 在本地接受某个模型 ID（就像它对待你的[自定义模型选项](#add-a-custom-model-option)那样），否则它会在会话首次切换到该 ID 时向你的提供商确认该 ID。确认过程在每个提供商上都会运行，提供商不提供的 ID 会在切换时被拒绝，而不是在你下一次请求时失败。
* **Remote Control**：在 Anthropic API 上，Claude Code 在本地检查该值，不发送请求。

相关消息请参阅 [模型不是可识别的模型 ID](https://code.claude.com/docs/en/errors.md#model-is-not-a-recognized-model-id) 和 [未找到模型](https://code.claude.com/docs/en/errors.md#model-not-found)。

如果你用 `--model` 标志、`ANTHROPIC_MODEL` 环境变量或 `model` 设置来设置模型，Claude Code 不会预先拒绝拼错的值。会话会启动，第一次请求会产生 [所选模型有问题](https://code.claude.com/docs/en/errors.md#theres-an-issue-with-the-selected-model)。在 Anthropic API 上，如果该值与某个模型名或别名的拼写很接近，且不以 `claude-` 开头，你会看到一条[建议最接近名称的警告](#fix-a-mistyped-model-name)。

例如，在 Opus 上启动一个会话：

```bash
claude --model opus
```

然后在会话内切换模型：

```text
/model sonnet
```

> [!NOTE]
>
> 默认情况下，你在 Anthropic API 上用 Claude Opus 4 或 Opus 4.1 的 ID（例如 `claude-opus-4-1`）启动的会话，会运行在 `opus` 解析到的模型上。

设置文件示例：

```json
{
    "permissions": {
        "allow": ["Bash(npm run lint)"]
    },
    "model": "opus"
}
```

要覆盖项目或托管设置中设置的模型，请运行 `/model`。项目或托管设置会在新会话中重新生效。

在嵌入 Claude Code 并设置 [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars) 的平台上，宿主的模型配置优先于托管的模型设置。托管的 `availableModels` 白名单仍然有效，除非宿主提供自己的白名单。[托管设置优先级的例外](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence)说明了宿主会覆盖哪些键和变量。

#### 即将退役模型的警告

当你的 Claude Code 版本列出了你所请求的模型 ID 在你的提供商上的退役日期，或把该模型重新映射到更新的模型时，你会看到一条警告：

* 交互式会话会把它显示为启动通知。
* 从 v2.1.182 起，[非交互模式](https://code.claude.com/docs/en/headless.md)会在默认文本输出格式下把它写入 stderr。使用 `--output-format json` 或 `stream-json` 时，请改为从[结果消息](https://code.claude.com/docs/en/headless.md#get-structured-output)的 `modelUsage` 字段读取实际模型。

关于当前时间表，请查看[退役日期](https://platform.claude.com/docs/en/about-claude/model-deprecations)。

#### 恢复的会话使用哪个模型

你用 `claude --resume` 或 `--continue` 恢复的会话会保留保存它时所用的模型，但以下情况例外，此时它会改为遵循[优先级顺序](#setting-your-model)：

* 你设置了别名变量（例如 [`ANTHROPIC_DEFAULT_OPUS_MODEL`](#environment-variables)），或在其章节所列条件下设置了 [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions)
* 保存的模型已经退役，或被 [`availableModels`](#restrict-model-selection) 排除
* 你的提供商使用提供商特定的部署 ID 而非 Anthropic 模型 ID，例如 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry
* 你的 `model` 设置为 `haiku`，且会话保存在 Haiku 或 Sonnet 模型上。例如，一旦 `haiku` 解析为 Haiku 5.5，一个保存在 Haiku 4.5 上的会话会在 Haiku 5.5 上恢复。
* 你的 `model` 设置为 `opusplan`，且会话保存在 Opus 或 Sonnet 模型上

要在你选择的模型上恢复，请传入 `--model` 或设置 `ANTHROPIC_MODEL`。

#### 修正拼错的模型名

以下任一警告都表示 Claude Code 不识别你设置的模型 ID，并且该 ID 的拼写与它可识别的模型名或别名很接近：

```text
⚠ Model "<model>" isn't recognized · did you mean "<suggestion>"?
Claude Code doesn't recognize the model "<model>". Did you mean "<suggestion>"?
```

* **你把 ID 拼错了**：在[你设置模型的所有位置](#setting-your-model)将其改为建议值
* **该 ID 是有意设置的**：保持原样。会话会按你写的原样发送它。如果 Claude Code 为它假定的上下文窗口不正确，请[修正该窗口](#correct-the-window-for-a-gateway-or-custom-model-id)

#### 为新会话设置默认模型

设置 `ANTHROPIC_DEFAULT_MODEL=<alias|name>` 以选择会话默认启动时使用的模型。需要 Claude Code v2.1.236 或更高版本。

只有以下各项都没有选择模型时，Claude Code 才会用该变量指定的模型启动新会话：

* `--model` 标志
* `ANTHROPIC_MODEL`
* 任何设置文件中的 `model` 值，包括你用 `/model` 保存的选择
* [组织默认模型](#organization-default-model)

你用 `/model` 保存的选择在之后的启动中也优先于该变量。如果改为设置 `ANTHROPIC_MODEL`，那么无论你用 `/model` 保存了什么，Claude Code 在下一次启动时都会回到该变量指定的模型。

除非组织默认模型适用，否则 Claude Code 还会把 Default 选项解析为该变量指定的模型。当 Default 选项解析为该变量指定的模型时，`/model` 选择器中的 Default 行会显示标签 Set by ANTHROPIC\_DEFAULT\_MODEL。

在以下情况下，Claude Code 会忽略该变量，Default 选项的解析就如同你没有设置它一样：

* 你把它设置为 `default`、`inherit`、`opusplan` 或 `haiku`
* [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) 已开启
* 你组织的[模型限制](#restrict-model-selection)排除了该模型
* 该模型对你的账户不可用

当新会话本应以该变量指定的模型启动时，你用 `claude --resume`、`--continue` 或 `/resume` 选择器恢复的会话也会以该模型启动。Claude Code 不会恢复该会话记录中保存的模型。否则，在你[恢复会话](#which-model-a-resumed-session-uses)时，Claude Code 不使用该变量。

#### 新会话启动时使用的模型与你选择的不同

当你用 `/model` 选择了一个模型，但下一个会话启动了另一个模型时，通常有以下原因：

* **你只为一次会话选择了它。** 在选择器中按 `s`、用 `--model` 启动，以及在非交互模式下运行 `/model`，都只作用于当前会话，不会改动你保存的默认值。
* **某个更高优先级的设置决定了模型。** 项目或托管设置中的 `model` 值、shell 中的 `ANTHROPIC_MODEL` 变量，或被设置为覆盖用户选择的[组织默认值](#organization-default-model)，会在每次启动新会话时重新生效。你用 `/model` 做出的选择仍然被保存着。
* **Claude Code 无法保存你的选择。** `/model` 会把 `model` 写入 `~/.claude/settings.json`。如果你无法写入该文件（例如因为该文件由另一个工具生成，或链接到只读副本），你选择的模型只在本次会话有效，下一次启动会读取旧值。请在生成该文件的工具中设置 `model`，或让该文件可写。参见 [在 Claude Code 中所做的更改在新会话中丢失](https://code.claude.com/docs/en/settings.md#a-change-you-made-in-claude-code-is-lost-in-new-sessions)。
* **你恢复了某个会话。** 你用 `claude --resume` 或 `--continue` 恢复的会话通常[保留它当时使用的模型](#which-model-a-resumed-session-uses)，而不是你当前的默认值。

## 限制模型选择

管理员可以在[托管设置或策略设置](https://code.claude.com/docs/en/managed-settings.md)中使用 `availableModels` 来限制用户可以选择哪些模型。每个条目匹配以下之一：

* 模型族（model family），例如 `sonnet`
* 版本前缀（version prefix），例如 `claude-sonnet-4-5`。它还会匹配在其后追加一段的较新模型 ID。例如，`claude-fable-5` 允许 Fable 5、Fable 5.1 和 Fable 5.2，而 `claude-fable-5-1` 只允许 Fable 5.1
* 完整模型 ID，例如 `claude-sonnet-4-5-20250929`

一个前缀匹配的列表如果列出 `claude-sonnet-5`，会让未固定的 `sonnet` 运行 Sonnet 5.5，因为该条目也匹配较新的版本。这在 Google Cloud's Agent Platform 和 Microsoft Foundry 上自 v2.1.332 起适用。

要屏蔽列表允许的某个模型，或让每个模型 ID 条目只允许它指名的版本，请参阅[屏蔽特定模型或版本](#block-specific-models-or-versions)。

在嵌入 Claude Code 并设置 [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars) 的平台上，宿主的模型配置优先于托管的模型设置，而托管的 `availableModels` 白名单仍然有效，除非宿主提供自己的白名单；[托管设置优先级的例外](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence)说明了宿主会覆盖哪些键和变量。

设置 `availableModels` 后，该白名单适用于用户可以指定模型的各个位置：

* **主会话模型**：`/model`、`--model` 标志、`ANTHROPIC_MODEL` 环境变量、`model` 设置、[`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions)，以及[恢复会话](#setting-your-model)时恢复的模型
* **别名解析**：`ANTHROPIC_DEFAULT_OPUS_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL`、`ANTHROPIC_DEFAULT_HAIKU_MODEL` 和 `ANTHROPIC_DEFAULT_FABLE_MODEL` 环境变量不能把允许的别名重定向到列表之外的模型
* **快速模式（Fast mode）**：当开启快速模式会切换到列表之外的模型时，`/fast` 会拒绝开启，并显示消息「不在你组织允许的模型中」
* **子代理和队友模型**：[子代理](https://code.claude.com/docs/en/sub-agents.md#choose-a-model) frontmatter 中的 `model` 字段、Agent 工具的 `model` 参数、[代理团队](https://code.claude.com/docs/en/agent-teams.md#specify-teammates-and-models)队友模型、`CLAUDE_CODE_SUBAGENT_MODEL`，以及在 v2.1.197 及更早版本中 `/agents` 向导里的模型选择器
* **技能和命令模型**：[技能和命令](https://code.claude.com/docs/en/skills.md)中的 `model` frontmatter
* **顾问模型（advisor model）**：配置的 [`advisorModel`](https://code.claude.com/docs/en/advisor) 设置和 `--advisor` 标志
* **后台代理模型**：在[分派选择器](https://code.claude.com/docs/en/agent-view.md)中选择的模型

在 Anthropic API 和 [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) 上，当白名单允许某个模型时，模型族别名 `opus`、`sonnet`、`haiku` 或 `fable` 会解析为其通常的模型。当白名单阻止该模型时，Claude Code 会替换为白名单允许的最新的同族版本，并显示一条同时指明所请求模型和替换模型的提示。例如，对于 `["sonnet", "claude-opus-4-6"]`，`/model opus` 和 `--model opus` 都会选择 Claude Opus 4.6，即允许的最新 Opus。在 v2.1.205 之前，如果别名的已发布最新版本在列表之外，该别名会被拒绝或替换，和其他被阻止的选择一样，即使列表允许较旧的版本。

这种替换需要有一个允许的版本可以作为落点：当白名单不允许该别名所属模型族的任何版本时，该别名会像其他被阻止的值一样，遵循下面的拒绝与替换行为。

当某个选择始终被阻止时，Claude Code 会根据模型是在哪里设置的来处理它：

* **`/model`**：Claude Code 以错误拒绝该切换
* **`--model` 标志、`ANTHROPIC_MODEL` 或 `model` 设置**：Claude Code 在启动时替换该值并给出一条同时指明所请求模型和替换模型的警告，会话以默认模型启动
* **[`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions)**：Claude Code 忽略该变量
* **子代理或队友覆盖**：Claude Code 让子代理或队友在回退模型上运行，而不是让请求失败。子代理的回退行为见[白名单阻止子代理模型时](https://code.claude.com/docs/en/sub-agents.md#when-an-allowlist-blocks-a-subagent-model)，队友的回退行为见[指定队友和模型](https://code.claude.com/docs/en/agent-teams.md#specify-teammates-and-models)。

  在交互式会话中，Claude Code 在替换顶层子代理的模型时会警告你。它不会报告队友的回退。

  在上面所述「替换为允许的最新版本」起作用的地方，被阻止的模型族别名会改为遵循该行为。在 v2.1.222 之前，别名在所有提供商上都像其他被阻止的值一样回退
* **技能或命令覆盖**：Claude Code 忽略该覆盖（包括被阻止的模型族别名），技能或命令在会话模型上运行。如果技能或命令[在子代理中运行](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent)，则改为遵循上面的子代理行为
* **`advisorModel` 设置**：该会话禁用顾问
* **`--advisor` 标志**：Claude Code 在启动时以错误退出。在[后台会话](https://code.claude.com/docs/en/agent-view.md)中，它会在不启用顾问的情况下启动会话，而不是退出
* **`CLAUDE_CODE_AUTO_MODE_MODEL`**：Claude Code 忽略该变量，并如同你没有设置它一样，为其[自动模式分类器请求](https://code.claude.com/docs/en/permission-modes.md#default-classifier-model)选择模型

Claude Code 会在 `/model` 选择器中隐藏被排除的模型。你列出的模型 ID 是否还会拥有自己的一行，因提供商而异：

* **Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md)、[Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway)，或通过 `ANTHROPIC_BASE_URL` 设置的 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)**：你列出的某个 Anthropic 模型 ID 如果没有内置的选择器行，会显示为带有自己的标签的一行。Claude Code 会为 Opus、Sonnet 和 Haiku 的各版本（例如列表固定的较旧版本）添加这样一行。如果你在 [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker) 阵容中设置了 `replaceBuiltInOptions`，该行不会出现。在 v2.1.199 之前，此类 ID 只能通过输入 `/model <id>` 来选择。
* **Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry**：除非你列出的模型 ID 以 `anthropic.` 开头，否则 Claude Code 不会为它添加一行。[Mantle 模型 ID](#mantle-model-ids)带有该前缀。要显示某个没有内置行的已列出模型版本，还需把它添加到 [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker) 阵容中，该阵容接受你提供商的格式的 ID。

当 Claude Code 代表你更改模型时，在以下大多数情况下都会避开被排除的模型：

* **[回退模型链](#fallback-model-chains)**：白名单之外的条目会被丢弃
* **计划模式升级**：在 Anthropic API 和 Claude Platform on AWS 上，诸如 [`opusplan`](#opusplan-model-setting) 升级到被排除模型时，会使用升级后所属模型族中允许的最新版本。在使用提供商特定模型 ID 的提供商上，以及没有任何版本被允许时，升级会被跳过，规划继续使用会话的模型
* **[自动模型回退](#automatic-model-fallback)**：目标被排除的回退不会运行，因此被标记的请求最终以拒绝结束
* **[自动模式分类器](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)**：当白名单排除[默认分类器模型](https://code.claude.com/docs/en/permission-modes.md#default-classifier-model)时，原本会使用该模型的分类器请求会运行在会话模型上，或在 [Fable](#work-with-fable) 会话中运行在 Opus 模型上。在 Anthropic API 以外的提供商上，该 Opus 回退运行在你通过 `ANTHROPIC_DEFAULT_OPUS_MODEL` 设置的模型上，否则运行在 Opus 5 上，且不参考白名单。需要 Claude Code v2.1.210 或更高版本
* **[快速模式](https://code.claude.com/docs/en/fast-mode.md)**：当会话之后将运行的模型在白名单之外时，开启快速模式会被拒绝
* **[Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#when-your-organization-enforces-a-model-allowlist)、[Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md#when-your-organization-enforces-a-model-allowlist) 和 Microsoft Foundry 上的可用性回退**：Claude Code 可能选择一个位于[前缀匹配](https://code.claude.com/docs/en/settings-reference.md#availablemodelsmatch)白名单之外的替代模型。要让替代模型留在白名单内，还需在托管设置中设置 [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model)。

以下示例将 Sonnet 和 Haiku 模型族加入白名单：

```json
{
  "availableModels": ["sonnet", "haiku"]
}
```

### 覆盖范围

每个接入端（surface）都会强制实施它收到的白名单。不同交付机制到达每个接入端的方式有所不同：

| 交付机制 | CLI 与 IDE | Desktop 本地会话 | Web、移动端与云会话 | Agent SDK 与非交互模式 | Cowork |
| :- | :- | :- | :- | :- | :- |
| 来自管理控制台的[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md) | 强制执行 | 强制执行 | 强制执行，但不会交付给 [Claude Tag](https://claude.com/docs/claude-tag/overview) 会话，也不会交付给位于[使用 Amazon Bedrock 或 Google Cloud's Agent Platform](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#what-differs-from-sessions-on-the-anthropic-api)的自托管运行器上的会话 | 强制执行 | 不交付。参见[白名单何时限制 Cowork](#when-the-allowlist-limits-cowork)。 |
| [MDM 或托管设置文件](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms) | 强制执行 | 强制执行 | 在 Anthropic 托管环境中不交付；在[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)中，按 [Claude Code 如何组合托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)从运行器镜像强制实施 | 强制执行 | 在部署了的地方强制执行 |

* [云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)（包括你从 Desktop 应用启动的会话）默认运行在 Anthropic 托管的虚拟机上：部署到你设备上的设置不会到达它们，因此请通过服务器托管设置交付白名单。你的组织路由到[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)的会话运行在你自己的计算资源上，也会读取运行器镜像中的托管设置文件。[Claude Code 如何组合托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)说明了该文件何时适用。在云会话中，如果请求的模型被白名单排除，会话中途的模型切换会被拒绝。当服务器托管设置中的 `availableModels` 列表非空时，服务器会拒绝在 claude.ai/code 或从 Desktop 应用以列表排除的模型启动云会话的请求。
* [Claude Tag](https://claude.com/docs/claude-tag/overview) 会话运行在云环境中，但不会收到服务器托管设置；在[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)中，它们仍然会读取运行器镜像中的托管设置文件。要为这些会话设置模型，请参阅 Claude Tag 管理员指南中的[为范围选择模型](https://claude.com/docs/claude-tag/admins/customize#choose-the-model-for-a-scope)。
* Cowork（Claude Desktop 应用中的智能体工作标签页）在 Claude Code 上运行其会话，但按设计不会收到来自 claude.ai 管理控制台的服务器托管设置。claude.ai 可以[把这些设置中的 `availableModels` 列表应用于 Cowork](#when-the-allowlist-limits-cowork)。
* 托管设置文件在 Cowork 会话运行所在位置存在时适用于该会话；远程 Cowork 会话运行在 Anthropic 托管的虚拟机上，部署到设备的文件不会存在于那里。
* 对于在[第三方提供商](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability)（例如 Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 和 [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md)）上的会话，请通过 MDM 或托管设置文件交付白名单。
* 从管理控制台交付要求会话使用[符合条件的登录](https://code.claude.com/docs/en/server-managed-settings.md#platform-availability)向你的组织获取设置，或使用为它签发的 OAuth 令牌。对于使用 API 密钥认证的机群（无论直接配置，还是由 [`apiKeyHelper`](https://code.claude.com/docs/en/settings-reference#apikeyhelper) 脚本生成），请通过 MDM 或托管设置文件交付白名单。
* Desktop 的 Code 标签页还承载 [SSH 会话](https://code.claude.com/docs/en/desktop.md#ssh-sessions)，这些会话从它们运行的远程主机读取托管设置文件。参见 [Desktop 托管设置](https://code.claude.com/docs/en/desktop.md#managed-settings)。
* Claude Code 在 claude.ai 和 Desktop 应用中的模型选择器会隐藏或置灰你组织白名单排除的模型。选择器状态只是为用户提供便利，它并不强制执行白名单。

#### 白名单何时限制 Cowork

在 Team 套餐上，claude.ai 会把你[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)中非空的 `availableModels` 列表应用于 Cowork。在 Enterprise 套餐上，你无法使用该列表限制成员的 Cowork 会话或他们在[新的统一 Claude 体验](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization)中的对话。claude.ai 已于 2026 年 11 月 30 日停止把该列表应用于这些会话。Cowork 之外的 Claude Code 仍然遵循该列表。

要在 Enterprise 套餐上让某个模型不出现在 Cowork 和这些对话中，请在 [**Organization settings > Models**](https://claude.ai/admin-settings/models) 中禁用它，这会设置[组织模型限制](#organization-model-restrictions)。如果你在那里开启 **Auto model for unified Chat and Cowork**，获得该功能的成员仍可在 Cowork 和统一对话中使用被禁用的[它所覆盖的模型](https://support.claude.com/en/articles/18415222)。

Models 页面有以下限制：

* 它没有针对 Haiku 模型或未普遍可用模型的开关。
* 你不能在那里仅为某一个产品禁用某个模型。

在 Team 套餐上，成员会在 Cowork 的选择器中以及远程运行的会话中遇到 `availableModels` 列表：

* **模型选择器**：无论会话在哪里运行，Cowork 的选择器通常都会隐藏或置灰列表之外的模型
* **远程 Cowork 会话**：服务器还会检查用户选择的模型，并拒绝列表之外的模型
* **统一对话**：新的统一 Claude 体验中的对话在远程 Cowork 会话中运行（例如为了运行代码或处理文件）之前不会接受检查。当对话以列表之外的模型迁移到那里时，通常会在没有通知的情况下切换到列表中的模型。在那里，选择列表之外的模型会失败，通常显示以 `Your organization's settings don't allow this model here` 开头的消息。
* **用户机器上的会话**：除选择器之外不会强制执行该列表。[策略在何处、何时适用](https://code.claude.com/docs/en/managed-settings.md#where-and-when-a-policy-applies)说明了哪项设备策略会到达那些会话。

### 默认模型行为

在默认的前缀匹配下，单独设置 `availableModels` 会让 Default 选项保持在该账户的系统[运行时默认值](#default-model-setting)上，直到你也设置 [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model)。如果该默认值是你打算限制的模型，请同时设置 `enforceAvailableModels`，或[屏蔽该模型](#block-specific-models-or-versions)。

当 `availableModels: []` 时，具名模型选择会被阻止，且 `enforceAvailableModels` 不起作用。

### 对默认模型强制执行白名单

在托管设置中把 `enforceAvailableModels: true` 与非空的 `availableModels` 一起设置，可将白名单扩展到 Default 选项。这需要 Claude Code v2.1.175 或更高版本。

```json
{
  "availableModels": ["sonnet", "haiku"],
  "enforceAvailableModels": true
}
```

对于账户上[没有记录模型](#setting-your-model)的成员，Default 选项解析为按账户类型的默认值，或在管理员设置了[组织默认模型](#organization-default-model)时解析为该组织默认模型。当该模型不在白名单中时，Default 选项改为解析为 `availableModels` 中第一个指名了被允许且可用模型的条目，且 `/model` 选择器的 Default 行显示该模型。这适用于到达默认值的所有位置：会话启动、在 `/model` 中选择 Default、[回退模型链](#fallback-model-chains)中的 `"default"` 关键字，以及被排除的选择被丢弃时使用的回退。记录在成员账户上的模型也会对照 `availableModels` 检查；[设置模型](#setting-your-model)说明了 Default 选项如何对待它。

`enforceAvailableModels` 仅在 `availableModels` 非空时重新映射 Default 选项。当 `availableModels` 非空但没有任何条目解析为被允许且可用的模型时，强制执行会被跳过，并给出一条仅在 `--debug` 下可见的警告。请在列表中保留至少一个保证可用的条目，以避免这种情况。

要在你交付的排名最高的托管来源中同时部署这两个键。默认情况下 Claude Code 只读取该来源，因此当管理控制台交付任何设置时，放在托管设置文件中的这一对键会被忽略；在[Claude Code 如何组合托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)所述的选入式合并下，Claude Code 仍会忽略来自排名低于设置 `availableModels` 的来源的 `modelOverrides` 映射。

### 控制用户运行的模型

`model` 设置是初始选择，而不是强制限制。它设置会话启动时激活哪个模型，但用户仍可打开 `/model` 并选择 Default；Default 无论 `model` 设置为什么，都会解析为系统的[运行时默认值](#default-model-setting)，除非 [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) 或[屏蔽特定版本的键](#block-specific-models-or-versions)对其适用。

要完全控制模型体验，请组合以下设置：

* **`availableModels`**：限制用户可以切换到哪些具名模型
* **`enforceAvailableModels`**：把 `availableModels` 白名单扩展到 Default 选项
* **`deniedModels`** 和 **`availableModelsMatch`**：[屏蔽特定版本](#block-specific-models-or-versions)，否则 `availableModels` 条目会允许这些版本
* **`model`**：设置会话启动时的初始模型选择
* **`ANTHROPIC_DEFAULT_SONNET_MODEL`** / **`ANTHROPIC_DEFAULT_OPUS_MODEL`** / **`ANTHROPIC_DEFAULT_HAIKU_MODEL`** / **`ANTHROPIC_DEFAULT_FABLE_MODEL`**：控制 `sonnet`、`opus`、`haiku` 和 `fable` 别名解析为什么，以及[按账户类型的默认值](#default-model-setting)使用哪个版本

以下示例让用户从 Sonnet 5 启动，把选择器限制为 Sonnet 5.x 和 Haiku，并确保 Default 解析为白名单内的模型：

```json
{
  "model": "claude-sonnet-5",
  "availableModels": ["claude-sonnet-5", "haiku"],
  "enforceAvailableModels": true,
  "env": {
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5"
  }
}
```

如果没有 `enforceAvailableModels` 或 `env` 块，在选择器中选择 Default 的用户会得到[运行时默认值](#default-model-setting)，而不是 `model` 中固定的版本。仅当限制模型族就足够时，单独使用 `enforceAvailableModels`；当你还需要固定受允许的别名（例如 `sonnet`）解析到哪个版本时，再加入 `env` 块。

### 合并行为

当 Claude Code 应用的托管设置定义了 `availableModels` 时，仅该列表适用，[提供自己设置的主机平台](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence)除外：用户、项目或本地设置中的条目不能扩展它，Claude Code 也从不跨托管来源合并 `availableModels`；[Claude Code 如何组合托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)说明了适用哪个来源的列表。否则，用户、项目和本地设置中的列表会像其他数组设置那样[拼接并去重](https://code.claude.com/docs/en/settings.md#settings-precedence)。在 Claude Code v2.1.175 之前，来自较低优先级作用域的条目会合并进托管列表，而不是被它替换。

在生效的列表中，如果某个条目指名了某个模型族中的具体模型（无论是版本前缀还是完整模型 ID），该模型族的通配符条目就会被禁用。例如，对于 `["sonnet", "claude-sonnet-4-5"]`，用户只能选择 `claude-sonnet-4-5` [匹配](#restrict-model-selection)的模型 ID，而不能选择所有 Sonnet 模型。

### Mantle 模型 ID

`availableModels` 中以 `anthropic.` 开头的条目会作为自定义选项添加到 `/model` 选择器。这是[为第三方部署固定模型](#pin-models-for-third-party-deployments)所述别名匹配的一个例外。启用 [Amazon Bedrock Mantle 端点](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint)后，Claude Code 会把匹配 Mantle 格式的条目路由到该端点。该设置仍会把选择器限制为列出的条目，而 Mantle ID 内嵌了模型族名称，因此它算作具体条目并禁用该族的通配符：在列出任何 Mantle ID 的同时，还要列出你希望保持可选中的版本前缀或完整 ID。参见[合并行为](#merge-behavior)。

### 屏蔽特定模型或版本

诸如 `claude-opus-5` 的 `availableModels` 条目只要 Claude Code 支持，就会同时允许在其后延伸的较新版本，例如 Opus 5.5。有两个托管设置可以让你推迟某个版本发布，两者都需要 Claude Code v2.1.283 或更高版本：

* [`deniedModels`](https://code.claude.com/docs/en/settings-reference#deniedmodels)：列出要屏蔽的模型。列出的模型即使 `availableModels` 允许也会被屏蔽，而且该键在完全没有白名单时也有效。没有任何条目屏蔽的版本保持允许
* [`availableModelsMatch`](https://code.claude.com/docs/en/settings-reference#availablemodelsmatch)：将其设置为 `"exact"`，使 `availableModels` 中的每个模型 ID 只允许它指名的版本。这样，所列模型 ID 的较新版本会保持被屏蔽，直到你把它加入列表

较早的版本会忽略这两个键，因此请同时设置 [`requiredMinimumVersion`](https://code.claude.com/docs/en/settings-reference#requiredminimumversion)，以阻止那些版本启动。

以下示例允许 Opus 和 Sonnet 模型，并屏蔽各种拼写形式的 Opus 5.5，包括带日期和提供商特定的 ID：

```json
{
  "availableModels": ["opus", "sonnet"],
  "deniedModels": ["claude-opus-5-5"]
}
```

被屏蔽的模型（无论是被 `deniedModels` 指名，还是被 `"exact"` 列表遗漏）在所有[白名单适用的地方](#restrict-model-selection)都被视为被阻止的选择。它会从 `/model` 选择器中隐藏，`/model <name>` 会拒绝它。如果你用 `--model`、`ANTHROPIC_MODEL` 或 `model` 设置指名被屏蔽的模型 ID，Claude Code 会在启动时丢弃它并改为解析 Default 选项。如果[钩子](https://code.claude.com/docs/en/hooks.md)或后台请求指名了 `deniedModels` 屏蔽的模型（例如代理钩子的 `model` 字段），该请求会改为运行在会话的模型上。

无论你是否设置 [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model)，Default 选项也会遵循这两个键。如果你设置它且 `availableModels` 非空，被屏蔽的默认值算作白名单之外的模型。否则，一个将解析为被屏蔽模型的 Default 选项会按以下顺序降级：

1. 同族中允许的最新版本
2. 依次为每个成本更低的模型族取允许的最新模型：先 Sonnet，再 Haiku
3. `availableModels` 中第一个指名了被允许模型的条目

如果这些都不被允许，以 Default 选项启动的会话会[拒绝启动](https://code.claude.com/docs/en/errors.md#managed-settings-block-the-default-model)，并给出指明要修正哪个键的错误。`"exact"` 列表仅在托管 `availableModels` 列表指名至少一个模型或模型族时影响 Default 选项。

Claude Code 仅从托管设置读取这两个键。如果你在用户、项目或本地设置中，或通过 `--settings` 设置其中任何一个，Claude Code 会忽略它并给出警告。

### 组织模型限制

Claude Enterprise 套餐的组织管理员通过在 claude.ai 管理控制台中禁用单个模型来限制成员可以运行哪些模型。该限制会在 Claude Code 认证时随账户的权益（entitlement）一起交付，独立于设置中的任何 `availableModels` 列表；服务器在创建会话时也会独立强制执行同样的限制。需要 Claude Code v2.1.187 或更高版本。

无论成员是登录使用还是使用自己的 API 密钥，该限制都适用。组织作用域的凭证（例如组织服务密钥）不与用户绑定，因此该限制不适用于它们。

Claude Console 没有模型限制控制。没有 Claude Enterprise 套餐的组织（包括成员通过 Anthropic API 认证的组织）改为在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中使用 [`availableModels`](#restrict-model-selection) 限制模型，并添加 [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) 以覆盖 Default 选项。[覆盖范围](#surface-coverage)说明了每个接入端如何接收并强制执行这些设置。

被限制的模型会从 `/model` 选择器中隐藏。通过 `--model`、`ANTHROPIC_MODEL` 环境变量或 `model` 设置按名称选择它，会显示提示 `Model "<name>" is restricted by your organization's settings. Using <model> instead.`，会话以允许的模型启动。输入 `/model <name>` 选择受限制的模型会被拒绝，并显示 `Model '<name>' is restricted by your organization's settings. Run /model to choose a different model.`，会话保留当前模型。

当组织允许时，诸如 `opus` 的[模型族别名](#restrict-model-selection)会解析为其通常的模型。当组织限制该模型时，Claude Code 会替换为组织允许的同族最新版本，并给出相同的替换提示。只有当其所属模型族的每个版本都受限制时，`/model <alias>` 才会被拒绝；在这种情况下，通过 `--model`、`ANTHROPIC_MODEL` 或 `model` 设置设置的别名仍会在启动时被替换。在 v2.1.205 之前，模型族别名仅根据其最新已发布版本决定替换还是拒绝，即使较早版本被允许也是如此。

限制可以按整个组织或按角色应用：

* 在组织层级禁用一个模型会为所有成员移除它，Cowork 和统一对话除外，在那里[自动模型设置](#when-the-allowlist-limits-cowork)会覆盖它。
* 角色级访问权限为不同自定义角色授予不同模型，持有多个角色的成员可以使用其任一角色授予的模型。
* Haiku 模型始终可用且无法禁用，因此每个成员至少保留一个可用的模型。
* 访问变更会在约一分钟内对新请求生效；`/model` 选择器会在下一次会话启动时反映该变更。

两类限制共同生效：只有同时被 `availableModels` 允许且未被组织限制的模型才可选。组织限制只到达 Anthropic API 和 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)部署上的会话。使用[网关凭证](https://code.claude.com/docs/en/llm-gateway#subscriptions-and-gateways)、[公司登录](https://code.claude.com/docs/en/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)或任何其他提供商时，请改用 `availableModels`。

## 组织默认模型

Claude Enterprise 套餐的组织管理员可以从 claude.ai 管理控制台为 Claude Code 成员设置默认模型，可以针对整个组织或按自定义角色设置。设置后，Default 选项会解析为该模型。需要 Claude Code v2.1.196 或更高版本。

`/model` 选择器中的 Default 行会显示组织默认模型的名称，并带有标签 Org default。无论管理员是为整个组织还是为你的角色设置默认值，标签都显示 Org default。角色默认值覆盖该自定义角色的成员，并优先于组织范围的默认值；当你的多个角色设置了不同默认值时，适用能力最强的模型。

组织默认模型是起点，不是限制。以下选择优先于它：

* `--model` 标志和 `ANTHROPIC_MODEL` 环境变量
* [托管设置](https://code.claude.com/docs/en/managed-settings.md)中的 `model` 值，或通过 `--settings` 提供的 `model` 值
* 你的用户、项目或本地设置中的 `model` 值，包括你用 `/model` 保存的模型

管理员还可以配置组织默认模型以覆盖用户选择。开启覆盖后，它优先于用户、项目和本地设置中的 `model` 值。此时你用 `/model` 保存的模型适用于当前会话，而组织默认模型会在新会话中重新出现。当你的选择与之不同时，`/model` 会显示 `Your organization's default (<model>) applies on restart`。

在终端中，即使开启了覆盖，新会话仍会以 `--model` 标志、`ANTHROPIC_MODEL`、托管设置或 `--settings` 设置的模型启动。要限制成员可以选择哪些模型，请使用[组织模型限制](#organization-model-restrictions)或 [`availableModels`](#restrict-model-selection)。

Claude Code 在启动时读取一次组织默认模型，因此管理员在会话中途更改的默认值会在下一次启动时生效。

当组织默认模型不覆盖用户选择时，管理员更改它之后第一次交互式启动会从你的用户设置中清除一次 `model` 键，以便新默认值生效。它不会改动文件中的其他内容，并且你在该次启动之后用 `/model` 保存的模型会被保留。

组织默认模型在被采用前会经过以下限制检查：

* 在默认前缀匹配且设置了 [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) 的情况下，位于 [`availableModels`](#restrict-model-selection) 白名单之外的组织默认模型会被重新映射到该列表中的模型
* 被[组织模型限制](#organization-model-restrictions)对你的账户拒绝的组织默认模型，会替换为其所属模型族中允许的最新模型，或在该族每个版本都受限时替换为成本更低的模型族
* 对于被 `deniedModels` 或 `"exact"` 列表屏蔽的组织默认模型，参见[屏蔽特定模型或版本](#block-specific-models-or-versions)
* 对你的账户完全不可用的组织默认模型会被跳过，Default 选项的解析如[没有组织默认模型](#default-model-setting)时一样

截至 v2.1.199，当组织默认模型与你账户类型通常的默认模型属于不同模型族时，`/model` 选择器会为通常的那个模型族保留单独一行，以便你仍可为某个会话切换到它。在 v2.1.196 至 v2.1.198 中，该行在选择器中缺失。

组织默认模型只到达使用 Anthropic API 认证的会话。要在其他任何地方设置默认值（包括 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)部署），请改为使用[托管设置](https://code.claude.com/docs/en/managed-settings.md)中的 `model` 键。

## 组织推理力度限制

你的组织可以通过两种方式限制[推理力度等级](#adjust-effort-level)。在 Claude Enterprise 套餐上，组织管理员设置按角色的推理力度限制，如下所述。在任何套餐和任何提供商（包括 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry）上，[`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel) 托管设置在客户端侧限制推理力度。当两者同时应用于某个模型时，适用较低的上限。

Claude Enterprise 套餐的组织管理员可以为每个自定义角色按模型设置最高[推理力度等级](#adjust-effort-level)，同时配合角色级的[组织模型限制](#organization-model-restrictions)。需要 Claude Code v2.1.195 或更高版本。

* 高于上限的等级不会在 `/effort` 选择器中提供，通过 `--effort` 或 `/effort` 指定更高的等级时会以该上限运行。如果你以高于上限的 `--effort` 启动纯文本 `--print` 运行，stderr 上的警告会指明所请求的等级和实际应用的等级。在交互式会话中、使用 `json` 或 `stream-json` 输出时，或在后台代理中，该警告改为写入[调试日志](https://code.claude.com/docs/en/errors.md#configuration-warnings)。
* 上限是按模型设置的，因此切换模型可能改变可用的等级。
* 当你的多个角色都授予同一个模型时，适用限制最宽松的上限。
* 如果你看到 `Your organization limits effort for <model>` 并且需要更高的等级，请让组织管理员提高限制，然后重启 Claude Code。
* 如果请求失败并显示 `API Error: 400 Invalid effort level`，请更新到 v2.1.314 或更高版本并重启。如果仍然失败，请从 [`CLAUDE_CODE_EXTRA_BODY`](https://code.claude.com/docs/en/env-vars#variables) 中移除所有 `output_config.effort` 键。

推理力度限制与[组织模型限制](#organization-model-restrictions)一起交付，并到达相同的会话。

## 特殊模型行为

### `default` 模型设置

`default` 的行为取决于你的账户类型：

* **Pro、Max、Ultra、Team、Enterprise 和 Anthropic API**：默认为 Opus 5.5
* **Claude Platform on AWS、Claude Models on Google Cloud (Anthropic managed)、Amazon Bedrock 和 Google Cloud's Agent Platform**：默认为 Opus 5.5
* **Microsoft Foundry**：默认为 Sonnet 5.5

在 v2.1.280 之前，`default` 在 Pro 和 Team Standard 上解析为 Sonnet 5，自 v2.1.219 起在 Max、Ultra、Team Premium、Enterprise、Anthropic API、Claude Platform on AWS、Amazon Bedrock 和 Google Cloud's Agent Platform 上解析为 Opus 5。在 v2.1.219 之前，`default` 自 v2.1.154 起在 Anthropic API、Max、Ultra、Team Premium、Enterprise 和按量付费上解析为 Opus 4.8，自 v2.1.207 起在 Claude Platform on AWS、Amazon Bedrock 和 Google Cloud's Agent Platform 上解析为 Opus 4.8。在 v2.1.207 之前，`default` 在 Claude Platform on AWS 上解析为 Opus 4.7，在 Amazon Bedrock 和 Google Cloud's Agent Platform 上解析为 Sonnet 4.5。

当管理员设置了[组织默认模型](#organization-default-model)时，`default` 会解析为该模型，而不是上面按账户类型的默认值。需要 Claude Code v2.1.196 或更高版本。`default` 也可以在其章节所列的条件下解析为用 [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions) 设置的模型，或解析为[记录在你账户上](#setting-your-model)的模型。

当账户上没有记录任何模型、托管设置[对 Default 模型强制执行白名单](#enforce-the-allowlist-for-the-default-model)，且按账户类型的默认值不在 `availableModels` 中时，`default` 会解析为强制执行后的 Default，而不是上面按账户类型的默认值。当组织默认模型和强制执行都适用时，组织默认模型先替换按账户类型的默认值，然后强制执行再应用于它：在白名单内的组织默认模型会被保留，而在列表之外的则解析为强制执行后的 Default。

> [!NOTE]
>
> 没有任何套餐或提供商把 Fable 模型作为按账户类型的默认模型。用 `/model` 选择 Fable 模型会把它作为所选模型保存在你的用户设置中，因此之后的会话会以它启动，但[对已保存的 Fable 5.1 选择的一次性更改](#work-with-fable)除外。

### `opusplan` 模型设置

`opusplan` 模型别名提供了一种自动化的混合方式：

* **在计划模式下**：使用 `opus` 进行复杂推理和架构决策
* **在执行模式下**：自动切换到 `sonnet` 进行代码生成和实现

这把 Opus 用于规划的推理能力与 Sonnet 用于执行的效率结合起来。

要在 `opus` 和 `sonnet` 默认没有 1M 窗口的地方请求 [1M 上下文窗口](#extended-context)，请把[模型设置为](#setting-your-model) `opusplan[1m]`，例如使用 `/model opusplan[1m]`。用 `/model` 设置它需要 Claude Code v2.1.265 或更高版本；在较早版本上，请改用 `--model` 标志或 `model` 设置。

当 [`availableModels`](#restrict-model-selection) 排除最新的 Opus 但允许较旧的版本时（例如 `["sonnet", "claude-opus-4-6"]`），`opusplan` 会使用允许的最新 Opus 进行规划，只有在所有 Opus 都被排除时才停留在 Sonnet 上。一个通常会在计划模式下升级到 Sonnet 的 Haiku 会话，也同样会使用允许的最新 Sonnet，只有在所有 Sonnet 都被排除时才停留在 Haiku 上。在 v2.1.205 之前，每当升级后所属模型族的最新版本被排除时，计划模式就会停留在会话的模型上，即使白名单允许较旧的版本。

替换为较旧的允许版本这一行为在 Anthropic API 和 [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) 上适用。在 Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 和 Mantle 上（其部署使用提供商特定的模型 ID），每当升级模型被排除时，计划模式会停留在会话的模型上。

对于另一种混合方式——由 Claude 在任务中途决定何时咨询第二个模型，而不是在计划边界切换——请参阅[顾问工具](https://code.claude.com/docs/en/advisor.md)。

### 回退模型链

当主模型过载、不可用或返回其他不可重试的服务器错误时，Claude Code 可以改用回退模型，而不是让请求失败。认证、计费、速率限制、请求大小和传输错误，以及[被组织策略检查拒绝](https://code.claude.com/docs/en/errors.md#automatic-retries)的情况，绝不会触发切换；这些情况遵循其正常的重试和错误处理。当 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md#when-a-model-is-disabled-mid-session) 或 [Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md#when-a-model-is-disabled-mid-session) 拒绝你的账户无法调用的模型时，它确实会切换——Claude Code 将其视为模型不可用，而不是认证错误。

配置一个或多个回退模型后，Claude Code 会按顺序尝试它们，并在切换时显示提示。切换仅在当前轮次内有效，因此你下一条消息会再次先尝试主模型。Claude Code 在去重后把链限制为三个模型，并忽略多余的条目。

用 `--fallback-model` 标志为单个会话设置链，该标志接受逗号分隔的列表：

```bash
claude --fallback-model sonnet,haiku
```

要在多个会话之间持久保存链，请在[设置](https://code.claude.com/docs/en/settings.md)中把 `fallbackModel` 设置为数组：

```json
{
  "fallbackModel": ["claude-sonnet-5", "claude-haiku-5-5"]
}
```

`--fallback-model` 标志优先于 `fallbackModel` 设置。每个条目接受模型名或别名，`"default"` 会展开为默认模型。

Claude Code 不会在启动时确认该链，`/status` 也不会显示它。切换发生时显示的提示是回退已配置的第一个可见迹象。

#### Claude Code 尝试哪些条目

当请求故障转移（fail over）时，Claude Code 会按顺序尝试每个条目，直到某个条目接受请求。同样无法到达的条目（例如设置中固定的已退役模型）也会以同样方式故障转移到一个条目。在以下情况下，Claude Code 会略去某个条目：

* **在白名单之外**：Claude Code 在读取链时会丢弃任何不被 [`availableModels`](#restrict-model-selection) 允许的条目。
* **压缩期间上下文窗口更小**：链也覆盖[压缩（compaction）](https://code.claude.com/docs/en/context-window.md#what-survives-compaction)，但 Claude Code 不会回退到上下文窗口比主模型更小的模型，因为在那里做摘要会先截断对话的一部分。如果每个回退模型的窗口都更小，压缩会显示原始错误，你可以重试。
* **自动模式不支持**：在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，以及在分类器审查命令时的计划模式下，Claude Code 会跳过自动模式不支持的模型。如果你使用这两种模式之一，请包含一个受支持的模型。

Claude Code 还会把该链应用于[子代理](https://code.claude.com/docs/en/sub-agents.md)。当子代理的请求故障转移时，Claude Code 会按顺序尝试你配置的回退模型，子代理在接受了请求的模型上继续运行。你的会话模型保持不变。在 v2.1.247 之前，链所覆盖的失败会直接结束子代理。

### 自动模型回退

本节介绍来自 Fable 模型、Opus 5.5、Sonnet 5.5 和 Opus 5 的基于内容的回退。关于模型过载或不可用时的基于可用性的回退，请参阅[回退模型链](#fallback-model-chains)。

Fable 模型、Opus 5.5、Sonnet 5.5 和 Opus 5 运行时带有安全分类器，它们最常标记网络安全和生物学内容。对于这两个类别，回退模型取决于哪个模型拒绝了请求：

* **Fable 模型和 Opus 5.5**：被标记为生物学的请求会在 Opus 5 上重新运行，被标记为网络安全的请求会在 Opus 4.8 上重新运行。
* **Sonnet 5.5**：被标记为网络安全的请求会在 Sonnet 5 上重新运行。被标记为生物学的请求则相反，以拒绝结束，因为 Sonnet 5.5 没有生物学回退模型。
* **Opus 5**：被标记为网络安全的请求会在 Opus 4.8 上重新运行。被标记为生物学的请求则相反，以拒绝结束，因为 Opus 5 运行自己的生物学分类器，没有回退模型。

在 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry 上，Claude Code 改为通过你部署的模型 ID 来解析这些目标。参见[在 Bedrock、Agent Platform 和 Foundry 上启用回退](#enable-fallback-on-bedrock-agent-platform-and-foundry)。

当 Claude Code 把被标记的请求切换到其类别对应的回退模型时，它会在该模型上重新运行该请求。在你的主对话中，它会在记录中显示一条提示。如需先询问，请参阅[切换前询问](#ask-before-switching)。

回退之后，会话会在回退模型上继续。要回到原来的模型，请运行 [`/model`](#setting-your-model)。

基于类别的回退需要 Claude Code v2.1.219 或更高版本。在 v2.1.219 之前，每个被标记的 Fable 5 请求都会在你提供商的默认 Opus 模型上重新运行，且 Opus 5 不是回退来源。

回退模型会对照 [`availableModels`](#restrict-model-selection) 检查。当它被阻止时，不会发生回退。拒绝会显示为普通错误，且会话的模型保持不变。

#### 回退后的推理力度等级

当 Claude Code 把你的会话切换到回退模型时，它会保留被标记请求运行时使用的推理力度等级。例如，一个在 Opus 5.5 上以默认 `medium` 运行的会话回退到 Opus 4.8 后仍保持 `medium`，尽管 Opus 4.8 的默认值是 `high`。

在以下情况下会应用不同的等级：

* **你自己的更改**：一旦你选择推理力度等级、在 `/model` 中选择模型，或稍后恢复会话，被标记请求的等级就不再延续。
* **为某一轮设置的推理力度**：如果你用 `ultrathink` 提高了被标记那一轮的等级，或由技能的 `effort` frontmatter 设置了其等级，则该等级适用于那一轮。之后的轮次会按[推理力度解析顺序](#adjust-effort-level)为回退模型给出的等级运行。

要查看回退后为你的会话设置的等级，请运行 `/effort status`。要更改它，请运行 `/effort`。

#### 检查触发回退的原因

回退可能在会话的第一次请求时触发，甚至在你发送任何异常内容之前，因为第一次请求会携带工作区上下文，例如你的 CLAUDE.md 内容和 git 状态。包含安全或生物学材料的仓库可能仅凭这些上下文就触发分类器。

要检查是否为自定义配置触发了回退，请用 `claude --safe-mode` 启动会话，它会[禁用你的自定义配置](https://code.claude.com/docs/en/debug-your-config.md#test-against-a-clean-configuration)，例如 CLAUDE.md、技能、MCP 服务器和钩子。Git 状态和目录名仍会被包含。

#### 切换前询问

要每次在请求被标记时决定如何处理，请运行 `/config`，选择 **Switch models when a message is flagged**，然后选择 **Ask each time**。你也可以在设置文件中把 [`switchModelsOnFlag`](https://code.claude.com/docs/en/settings-reference#switchmodelsonflag) 设置为 `false`。此时 Claude Code 会在一个本会切换模型的被标记请求处暂停，并给你两个选项：切换到回退模型，或编辑提示词后重试。

在交互式会话中，某个被标记请求首次将要切换模型时，Claude Code 可能会询问是否从那时起自动切换。只有在你尚未设置 `switchModelsOnFlag` 时它才会询问，并把你的选择保存为用户设置中的该键。

如果你选择改为留在当前模型上，保存的值为 `false`，与 **Ask each time** 相同。如果你关闭这个问题，Claude Code 不保存任何内容，并在下一次某个被标记请求将切换模型时再次询问。

当你选择了 **Ask each time** 时，某些情况的行为会有所不同：

* 当被标记的类别没有回退模型时（例如 Opus 5 或 Sonnet 5.5 上的生物学标记），Claude Code 不显示提示，请求以拒绝结束。
* 如果两个模型都标记了同一请求，你可以编辑提示词后重试，或启动一个新会话。
* 在移动应用上的[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)中，不支持编辑后重试。请切换模型，或从桌面浏览器或桌面应用继续该会话。
* 在[非交互模式](https://code.claude.com/docs/en/cli-reference.md#cli-flags)和无法显示提示的 SDK 集成中，被标记的请求会以拒绝结束本轮。
* 在 Claude 用 [Agent 工具](https://code.claude.com/docs/en/tools-reference.md#agent-tool-behavior)启动的子代理中，Claude Code 不会暂停询问，子代理会失败而不是切换模型。参见[子代理不经询问即切换或失败](#subagents-switch-or-fail-without-asking)。
* 当回退目标被 [`availableModels`](#restrict-model-selection) 阻止时，Claude Code 不显示提示。被标记的请求以拒绝结束，与目标被阻止时的自动回退相同。

#### 子代理不经询问即切换或失败

在 Claude 用 [Agent 工具](https://code.claude.com/docs/en/tools-reference.md#agent-tool-behavior)启动的内置或自定义[子代理](https://code.claude.com/docs/en/sub-agents.md)中，Claude Code 不会在被标记的请求处[暂停询问](#ask-before-switching)。如果有可用的回退模型，请求会在该模型上重新运行，否则子代理会失败，具体取决于你在 `/config` 中关于 **Switch models when a message is flagged** 的选择：

* **Switch automatically**，或尚未选择：请求在回退模型上重新运行，你的会话模型保持不变
* **Ask each time**：子代理以 [`Agent terminated early due to an API error`](https://code.claude.com/docs/en/errors#agent-terminated-early-due-to-an-api-error) 和拒绝消息失败。Claude 收到该错误并决定如何处理未完成的任务。要让子代理切换模型，请选择 **Switch automatically**。这样你的主对话也会不经询问地切换。

当没有可用的回退模型时，无论选择哪一种，子代理都会以同样方式失败。在 v2.1.318 之前，无论你选择哪一种，子代理的被标记请求都会在可用的回退模型上重新运行。

#### 在 Bedrock、Agent Platform 和 Foundry 上启用回退

在 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md)、[Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md) 和 [Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md) 上，模型 ID 是提供商特定的，因此自动回退仅在 Claude Code 能识别涉及的每个模型时才运行：

* Claude Code 必须把当前模型识别为回退来源。当模型 ID 包含 `claude-fable-5`、匹配 `ANTHROPIC_DEFAULT_FABLE_MODEL` 的值，或用 [`modelOverrides`](#override-model-ids-per-version) 映射时，Fable 模型会被识别。Opus 5.5、Sonnet 5.5 和 Opus 5 通过其提供商模型 ID 或 [`modelOverrides`](#override-model-ids-per-version) 映射来识别。
* 无论哪个模型拒绝请求，Opus 目标都必须能在你的部署中解析：设置 `ANTHROPIC_DEFAULT_OPUS_MODEL`，或在提供商的模型列表中保留一个 Opus 4.8 条目。没有它，回退会对所有来源模型（包括 Sonnet 5.5）保持关闭，被标记的请求会以拒绝结束。
* 被标记类别的回退模型必须能在你的部署中解析。如果你设置了 `ANTHROPIC_DEFAULT_OPUS_MODEL`，该模型就是 Fable 模型、Opus 5.5 和 Opus 5 在每个[有回退模型的类别](#automatic-model-fallback)中的回退模型。

如果任一模型无法识别，Claude Code 不会切换。被标记的请求以拒绝消息结束，你可以用 [`/model`](#setting-your-model) 切换模型后重试。要让两个模型都能被识别，请为你的来源模型设置固定：

* **Fable 模型**：把 `ANTHROPIC_DEFAULT_FABLE_MODEL` 设为你的 Fable 模型 ID，并把 `ANTHROPIC_DEFAULT_OPUS_MODEL` 设为一个 Opus 模型 ID。
* **Opus 5.5 或 Opus 5**：用完整模型 ID [启动会话](#setting-your-model)，并把 `ANTHROPIC_DEFAULT_OPUS_MODEL` 设为另一个 Opus 模型 ID。如果 Claude Code 把该 ID 识别为非 Opus 模型或拒绝请求的同一模型，请求会以拒绝结束。
* **Sonnet 5.5**：用完整模型 ID 启动会话，并把 `ANTHROPIC_DEFAULT_OPUS_MODEL` 设为一个 Opus 模型 ID。把 `ANTHROPIC_DEFAULT_SONNET_MODEL` 设为你想让被标记为网络安全的请求重新运行在的 Sonnet 模型 ID。如果 Claude Code 把该 ID 识别为非 Sonnet 模型或 Sonnet 5.5 本身，请求会以拒绝结束。

回退模型的上下文窗口还必须至少与会话的一样大，否则 Claude Code 不会切换，被标记的请求会以同样的拒绝结束。在这些提供商上，来源模型默认以 [1M 上下文窗口](#extended-context)运行。请用一个 Claude Code [能匹配到该模型](#pin-models-for-third-party-deployments)的 ID，固定一个同样支持 1M 的模型，例如 `ANTHROPIC_DEFAULT_OPUS_MODEL` 中的 Opus 4.8 或 `ANTHROPIC_DEFAULT_SONNET_MODEL` 中的 Sonnet 5。

#### 安全研究与生物学工作负载

攻击性安全或生物学方面的工作负载（包括渗透测试、夺旗赛（CTF）演练，以及生物学相关的代码库）会频繁触发回退，往往在第一次请求时就触发。这是这些领域的预期路由，而不是账户被标记。如果你的组织需要 Fable 级别的能力来完成这类工作，请向你的 Anthropic 客户团队咨询受信访问计划（trusted access programs）。

对于在 Fable 模型或 Opus 5.5 上进行实质性生物学工作，第一个触发切换模型的被标记请求会把会话移到 Opus 5。此后被标记为生物学的请求在那里会以拒绝结束，因为 Opus 5 没有生物学回退。在 Opus 5 和 Sonnet 5.5 上，这些拒绝从第一个被标记的请求就开始。

### 调整推理力度等级

[推理力度等级](https://platform.claude.com/docs/en/build-with-claude/effort)控制自适应推理（adaptive reasoning），后者让模型根据任务复杂度决定每一步是否思考以及思考多少。较低的推理力度对于直接的任务更快、更便宜，而较高的推理力度为复杂问题提供更深入的推理。

可用的推理力度等级取决于模型。此处未列出的模型不支持推理力度：

| 模型 | 等级 |
| :- | :- |
| Fable 模型 | `low`、`medium`、`high`、`xhigh`、`max` |
| Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8 和 Opus 4.7 | `low`、`medium`、`high`、`xhigh`、`max` |
| Opus 4.6 和 Sonnet 4.6 | `low`、`medium`、`high`、`max` |

如果你设置的等级是当前模型不支持的，Claude Code 会回退到你设置的等级或以下所支持的最高等级。例如，`xhigh` 在 Opus 4.6 上以 `high` 运行。你的组织或你自己的设置也可以限制模型提供的等级；参见[组织推理力度限制](#organization-effort-limits)。

Claude Code 按以下顺序解析会话的推理力度等级，采用第一个适用的：

1. [`CLAUDE_CODE_EFFORT_LEVEL`](https://code.claude.com/docs/en/env-vars#variables) 环境变量

2. 你在会话中选择的等级，例如通过 `/effort`、`/model` 选择器或 [`applyFlagSettings()`](https://code.claude.com/docs/en/agent-sdk/typescript#applyflagsettings)

3. 启动时使用 `--effort`

4. 你的设置：你为模型保存的等级或 [`effortLevel`](https://code.claude.com/docs/en/settings-reference#effortlevel) 键，它们之间以及跨设置文件的优先级在 [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) 处说明

   如果 [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) 开启了 [**Always start with the default model and effort level**](https://claude.ai/admin-settings/models) 设置，其设置的任何默认等级都会覆盖用户、项目和本地设置中的等级。该等级仅适用于[组织默认模型](#organization-default-model)。

5. 模型的默认推理力度：Fable 5.2、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 默认为 `medium`，Opus 4.7 默认为 `xhigh`。[推理力度等级表](#adjust-effort-level)中的其他模型默认为 `high`。如果你的组织为其[组织默认模型](#organization-default-model)设置了默认推理力度等级，那么你运行该模型时该等级就是默认值。

自动模型回退之后，关于适用的等级请参阅[回退后的推理力度等级](#effort-level-after-a-fallback)。对于子代理和队友，请参阅[子代理与队友的推理力度等级](#effort-level-of-subagents-and-teammates)。

要为每个模型设置默认推理力度等级，请向项目、本地或托管设置，或通过 `--settings` 标志传入的设置中添加顶层 `effortLevel` 键。在你的用户设置文件中，对于 Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2 及更新的模型，Claude Code 会忽略顶层 `effortLevel` 键。

当你在自己机器上的交互式会话中设置 `low`、`medium`、`high` 或 `xhigh` 时，你通过确认方式来选择其持续时间：

* 在 `/effort` 滑块或 `/model` 选择器中按 `Enter`，或在 `/effort` 后输入等级：把该等级保存为你的默认值
* 在 `/effort` 滑块或 `/model` 选择器中按 `s`：仅把该等级应用于当前会话。需要 Claude Code v2.1.257 或更高版本

Claude Code 会按模型保存等级，存放在你用户设置的 [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) 键下，因此每个模型保留自己保存的等级。

`max` 是最深的推理等级。除非你通过 `CLAUDE_CODE_EFFORT_LEVEL` 环境变量设置它，否则 Claude Code 仅把 `max` 应用于当前会话。

> [!NOTE]
>
> 你通过 [Remote Control](https://code.claude.com/docs/en/remote-control.md#what-connected-devices-see) 连接的手机或浏览器上的推理力度控件选择的等级，仅适用于该会话。

当你在 [`-p` 运行](https://code.claude.com/docs/en/headless)中用 `/effort` 设置等级时，Claude Code 仅把它应用于该会话。

`/effort` 滑块还有一个 **Ultracode** 开关。Ultracode 是 Claude Code 的一项设置，而不是模型推理力度等级：开启后，Claude 会为实质性任务编排[动态工作流（dynamic workflows）](https://code.claude.com/docs/en/workflows.md)，并采用会话当前运行的推理力度等级。关于它可以在何处持久设置，请参阅 [`ultracode`](https://code.claude.com/docs/en/settings-reference#ultracode) 设置。

用 `/effort` 或 `ultracode` 设置开启或关闭 ultracode 不会改变推理力度等级。`--effort ultracode` 标志和 Agent SDK 的 `effortLevel: "ultracode"` 值会开启它，同时把等级设置为 `xhigh`。在 `/effort` 滑块或 `/model` 选择器中选择等级会让 ultracode 保持原样。

你可以通过以下任一方式开启 ultracode：

* **`/effort`**：运行 `/effort ultracode` 为当前会话开启，或运行 `/effort ultracode off` 关闭。在 `/effort` 滑块中按 `Tab` 切换 **Ultracode** 开关，再按 `Enter` 应用
* **`--effort` 标志**：以 `claude --effort ultracode` 启动，会以 `xhigh` 推理力度启动会话并开启 ultracode
* **`ultracode` 设置**：在设置文件中、通过 `--settings`，或在 Agent SDK 控制请求中设置 [`"ultracode": true`](https://code.claude.com/docs/en/settings-reference#ultracode)。[`applyFlagSettings()`](https://code.claude.com/docs/en/agent-sdk/typescript#applyflagsettings) 请求也接受 `effortLevel: "ultracode"`，它会开启 ultracode 并把推理力度等级设为 `xhigh`

`/effort ultracode off` 形式、滑块开关，以及在 `xhigh` 以外的推理力度等级下保持 ultracode 开启，需要 Claude Code v2.1.284 或更高版本。在 v2.1.284 之前，开启 ultracode 会把会话设为 `xhigh` 推理力度，选择另一个等级会关闭它，而低于 `xhigh` 的推理力度上限会让它不可用。

向 `--effort` 标志或 Agent SDK 的 `effortLevel` 值传递 `ultracode` 需要 Claude Code v2.1.203 或更高版本。在 v2.1.203 之前，`--effort ultracode` 会打印 `Unknown --effort value 'ultracode'`，会话会以默认推理力度启动。

持久化的 `effortLevel` 设置和 `CLAUDE_CODE_EFFORT_LEVEL` 环境变量不接受 `ultracode`。如果 `CLAUDE_CODE_EFFORT_LEVEL` 或[推理力度上限](#organization-effort-limits)设置了会话的等级，ultracode 会在该等级下保持开启。

在以下情况下 ultracode 不可用：

* [工作流已关闭](https://code.claude.com/docs/en/workflows.md#turn-workflows-off)
* 模型不支持 `xhigh` 推理力度

在这些情况下，`--effort ultracode` 会以 ultracode 关闭的状态启动会话，推理力度为模型和任何上限允许的最高等级，最高到 `xhigh`。

#### 选择推理力度等级

每个等级都在 token 消耗与能力之间做权衡。默认值适合大多数编程任务；当你想要不同的平衡时再调整。

| 等级 | 适用场景 |
| :- | :- |
| `low` | 你会审查每个结果的快速交互，例如头脑风暴、初稿，或重命名之类的小改动 |
| `medium` | Fable 5.2、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 模型上的默认值。在 Opus 5.5 和 Sonnet 5.5 上，它适合范围明确的日常工作，例如实现一个新功能。在默认值更高的模型上，它为可以牺牲一些智能来换取成本的工作减少 token 用量 |
| `high` | 验证很重要或容易出现边界情况的工作，例如修复现有代码库中的 bug。推理力度表中其他模型的默认值 |
| `xhigh` | 以更高的 token 消耗进行更深入的推理。Opus 4.7 上的默认值 |
| `max` | 你希望 Claude 在你不干预的情况下解决的难题，例如查找安全漏洞。`max` 可能出现收益递减且容易过度思考，因此在广泛采用前请先测试 |
| `ultracode` | 一项 Claude Code 设置而非推理力度等级：在任何推理力度等级下为每个实质性任务规划一个[动态工作流](https://code.claude.com/docs/en/workflows.md) |

在对 Opus 5.5 和 Fable 5.1 的测试中，处于较高等级的 Claude 测试了更多边界情况，并在回答前验证了更多工作。它也会做出更多自己的选择。在较低等级下，Claude 会更快返回一个起点，适合你审查每个结果并引导下一步的工作。要查看相同任务在每个等级下的运行，请阅读博客上的 [使用 Claude Code：投入你的推理力度](https://claude.dev/blog/spending-your-effort/)。

推理力度刻度是按模型校准的，因此相同的等级名称在不同模型上并不代表相同的底层值。

Opus 5.5 [默认为 `medium`](#adjust-effort-level)，比 Opus 5 的默认值 `high` 低一级。在 Anthropic 的测试中，Opus 5.5 在 `medium` 下的编程和知识工作评估结果与 Opus 5 在 `high` 下相当或更好。在给定等级下，Opus 5.5 每轮往往比 Opus 5 思考得更多。当你从 Opus 5 迁移到 Opus 5.5 时，请从 `medium` 开始，而不是沿用你在 Opus 5 上使用的等级。要针对你自己的工作进行等级测试，请参阅 Opus 5.5 提示指南中的[校准推理力度](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#calibrate-effort)。

#### 使用 ultrathink 进行一次性深度推理

在提示词中的任何位置包含 `ultrathink`，即可请求在该轮进行更深入的推理，而不改变你的会话推理力度设置。Claude Code 能识别该关键词并添加一条上下文内指令。Claude Code 会把 "think"、"think hard" 和 "think more" 等其他短语作为普通提示文本传递，不会将它们识别为关键词。

要同时把那一轮提升到 `xhigh` 推理力度，请在以下位置之一输入该词：

* 终端提示符，当该词可以提升本轮时，它会以彩虹色显示。需要 Claude Code v2.1.311 或更高版本。
* VS Code 的聊天框，该词也会以彩虹色显示。需要 Claude Code v2.1.316 或更高版本。
* 桌面应用 Code 标签页中的本地会话。需要 Claude Code v2.1.316 或更高版本。

如果你在开始新一轮时该词不是彩虹色，请尝试以下方法之一：

* 在引号、括号、路径或命令等任何内容之外重新输入它，且提示词不以 `/` 开头
* 如果 `CLAUDE_CODE_EFFORT_LEVEL` 设置在 `xhigh` 以下，请取消设置它，或把你自己的 [`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel) 提高到 `xhigh` 或以上。如果你所在的组织有[推理力度限制](#organization-effort-limits)，请让组织管理员提高它
* 在你的会话中运行 `/model` 切换到 Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2 或 Fable 5.1 模型。在该词无法提升本轮的地方（例如在 Amazon Bedrock、Google Cloud's Agent Platform 或 [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway)上），改为[设置推理力度等级](#set-the-effort-level)

要关闭该关键词（包括它的上下文内指令），请在 shell 或[设置文件](https://code.claude.com/docs/en/env-vars.md#in-settings-files)中把 `CLAUDE_CODE_DISABLE_ULTRATHINK` 设置为 `1`。需要 Claude Code v2.1.316 或更高版本。

#### 设置推理力度等级

你可以通过以下任一方式更改推理力度：

* **`/effort`**：运行不带参数的 `/effort` 打开交互式滑块，运行 `/effort` 后跟等级名以直接设置，或运行 `/effort auto` 清除你为当前模型保存的等级
* **在 `/model` 中**：选择模型时使用左右方向键调整推理力度滑块。新等级最迟在你下一条消息时开始生效。在此之前，Claude 即使在新模型上也可能继续以旧等级工作。当某个[优先级高于你所选设置的来源](#adjust-effort-level)正在生效时（例如 `CLAUDE_CODE_EFFORT_LEVEL`），Claude 会改为以该来源的等级工作。
* **`--effort` 标志**：启动 Claude Code 时传入等级名，为单个会话设置
* **环境变量**：把 `CLAUDE_CODE_EFFORT_LEVEL` 设置为等级名。要让 Claude Code [不发送推理力度等级](#send-no-effort-level)，请改为将其设置为 `auto` 或 `unset`
* **设置**：在 [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) 中设置按模型的等级，或把 [`effortLevel`](https://code.claude.com/docs/en/settings-reference#effortlevel) 设置为 `low`、`medium`、`high` 或 `xhigh`，作为没有单独设置的模型的默认值。两个键都不接受 `max` 作为等级，而 `ultracode` 有自己单独的 [`ultracode`](https://code.claude.com/docs/en/settings-reference#ultracode) 键
* **从连接的设备**：在 [Remote Control](https://code.claude.com/docs/en/remote-control.md#what-connected-devices-see) 会话中，从手机或浏览器的推理力度控件中选择等级。该等级仅适用于当前会话。需要 Claude Code v2.1.234 或更高版本
* **技能和子代理 frontmatter**：在[技能](https://code.claude.com/docs/en/skills.md#frontmatter-reference)或[子代理](https://code.claude.com/docs/en/sub-agents.md#supported-frontmatter-fields) markdown 文件中设置 `effort`，以在该技能或子代理运行时覆盖推理力度等级

技能的 `effort` 会一直适用到它运行所在轮次结束，或对于使用 `context: fork` 的分叉子代理，适用到其运行结束。子代理的 `effort` 在子代理运行期间适用，除非[其调用覆盖了它](https://code.claude.com/docs/en/sub-agents.md#choose-an-effort-level)。在两者之一适用期间，无论你启动、保存或选择的是什么等级，技能或子代理都按其自身的等级运行。如果设置了 `CLAUDE_CODE_EFFORT_LEVEL`，则改为适用该等级。

[`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel) 或[组织推理力度上限](#organization-effort-limits)仍会限制技能或子代理运行的等级。如果你在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中设置了 `effortLevel`，Claude Code 会在[推理力度解析顺序](#adjust-effort-level)的设置步骤应用它，用户仍可通过 `/effort` 或 `--effort` 更改等级。要让用户保持在某个等级或以下，请设置 [`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel)。

#### 子代理与队友的推理力度等级

在主对话的模型上，[没有设置其他等级](https://code.claude.com/docs/en/sub-agents.md#when-a-subagent-has-no-effort-field-or-parameter)的[子代理](https://code.claude.com/docs/en/sub-agents.md#choose-an-effort-level)或[队友](https://code.claude.com/docs/en/agent-teams.md#specify-teammates-and-models)会以你在会话中选择或用 `--effort` 设置的等级运行。在另一个模型上，该等级不适用。要选择子代理的等级，请在其定义中设置 `effort`。

#### 查看你设置的推理力度等级

当选择了受支持的模型时，推理力度滑块会出现在 `/model` 中。会话标题栏中的等级（例如 "with low effort"）来自你的推理力度设置，即使 Claude [仍在以旧等级工作](#when-a-new-effort-level-starts)。在启动时以及你更改等级时，页脚也会短暂显示为你的会话设置的等级。

#### 新推理力度等级何时生效

在终端会话中，一旦 `/effort` 确认了新等级，你发送的下一条消息就会以该等级运行。你可以在当前轮次结束后发送，也可以在 [Claude 仍在工作时](https://code.claude.com/docs/en/interactive-mode.md#queue-messages-while-claude-works)发送：

* **轮次结束后**：在那之前你不需要做任何事，而且如果该轮以旧等级结束，这是预期行为
* **Claude 仍在工作时**：输入一条消息（例如 `keep going`），按 `Enter` 将其排队而不打断当前轮次。Claude 会在当前工具调用完成时，或最迟在本轮结束时收到它，并从那时起以新等级工作。

在 v2.1.242 之前，Claude Code 可以把 `/effort` 本身排队到轮次结束后，并且在不[获取功能标志（feature flag）](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话中（例如在[第三方提供商](https://code.claude.com/docs/en/third-party-integrations.md)上）总是这样做。

#### 不发送推理力度等级

当 Claude Code 不向[受支持的模型](#adjust-effort-level)发送推理力度等级时，会改为应用 [API 的默认值](https://platform.claude.com/docs/en/build-with-claude/effort)，而不是 Claude Code 的默认值。要让 Claude Code 不发送任何等级，请从导出了 `CLAUDE_CODE_EFFORT_LEVEL` 的 shell 中启动 `claude`，将其值设为 `auto` 或 `unset`，两者效果相同：

```bash
export CLAUDE_CODE_EFFORT_LEVEL=auto
```

在不发送任何等级期间，会话标题栏和页脚不显示推理力度等级。要确认没有发送，请在 Claude Code 提示符处运行 `/effort status`：

* **`Effort level: auto`**：不发送推理力度等级。
* **`Effort level: auto (currently <level>)`**：仍在发送某个等级。如果某个低于 `max` 的 [`maxEffortLevel`](https://code.claude.com/docs/en/settings-reference#maxeffortlevel) 设置适用于当前模型，Claude Code 会发送它自己的该模型默认值，并降低到该上限。请移除该设置或将其设为 `max`。

> [!NOTE]
>
> 在 v2.1.304 之前，即使没有发送任何等级，`/effort status` 也会打印 `Effort level: auto (currently high)`。

#### 自适应推理与固定思考预算

自适应推理让思考在每一步都是可选的，因此 Claude 可以对常规提示更快地响应，并把更深入的思考留给能从中受益的步骤。如果你希望 Claude 比当前等级产生的思考更频繁或更少，可以直接在提示词或 `CLAUDE.md` 中说明；模型会在其推理力度设置范围内响应这一指引。

Fable 模型、Sonnet 5 及以后、Haiku 5.5，以及 Opus 4.7 及以后始终使用自适应推理。固定思考预算模式和 `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` 不适用于它们。

在 Opus 4.6 和 Sonnet 4.6 上，你可以设置 `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING=1`，恢复为由 `MAX_THINKING_TOKENS` 控制的之前的固定思考预算模式。参见[环境变量](https://code.claude.com/docs/en/env-vars.md)。

### 扩展思考

扩展思考（Extended thinking）是 Claude 在回答前输出的推理过程。在支持[自适应推理](#adjust-effort-level)的模型上，推理力度等级是控制思考量的主要手段；以下设置用于开启或关闭思考并控制其显示方式。在 Anthropic API 上关闭思考时，对于它知道[不接受该组合](https://code.claude.com/docs/en/errors.md#effort-isnt-available-with-thinking-turned-off)的模型（例如 Opus 5），Claude Code 会发送 `high` 的推理力度，而不是更高的等级。

| 控件 | 设置方式 |
| :- | :- |
| 当前会话的开关 | 在 macOS 上按 `Option+T`，或在 Windows 和 Linux 上按 `Alt+T` |
| 设置全局默认值 | 运行 `/config` 并切换思考模式。保存为 `~/.claude/settings.json` 中的 `alwaysThinkingEnabled` |
| 通过环境变量禁用 | 设置 [`MAX_THINKING_TOKENS=0`](https://code.claude.com/docs/en/env-vars) |

Claude Code 默认折叠思考输出。按 `Ctrl+O` 切换详细模式，可以灰色斜体文本查看推理过程。Anthropic API 上的交互式会话默认接收经过脱敏（redacted）的思考块，因此如果你希望在展开时获得完整摘要，请在设置中设置 [`showThinkingSummaries: true`](https://code.claude.com/docs/en/settings-reference#showthinkingsummaries)。即使思考被折叠或脱敏，你仍需为生成的所有思考 token 付费。

#### 无法关闭思考的情况

你无法在 Opus 5.5、Sonnet 5.5、Haiku 5.5 或 Fable 模型上关闭思考。对于这些模型，会话开关和 `/config` 中的行会显示 `Thinking can't be turned off`，而不是提供开关；保存的 `alwaysThinkingEnabled: false` 或 `MAX_THINKING_TOKENS=0` 在那里也不起作用。在这些模型上，模型会根据推理力度等级在每一步决定思考多少。当你切换到接受该设置的模型时，已保存的设置会再次生效。

要停止或减少思考，请按你的提供商执行以下步骤：

* **Anthropic API**：你可以在 `claude-opus-5`、`claude-sonnet-5` 和 `claude-haiku-4-5` 等模型上关闭思考。[别名](#model-aliases)（例如 `sonnet`）选择的模型可能无法关闭，因此请[按 ID 设置模型](#setting-your-model)。
* **[第三方提供商](https://code.claude.com/docs/en/third-party-integrations.md)**：在 Amazon Bedrock 和 Microsoft Foundry 等提供商上，具有[自适应推理](#adaptive-reasoning-and-fixed-thinking-budgets)的模型即使关闭思考也可能仍在思考。请[降低推理力度等级](#set-the-effort-level)以减少思考。

### 扩展上下文

代码库很大的长会话可以使用 [100 万 token 上下文窗口](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model)。Fable 模型、Sonnet 5 及以后、Haiku 5.5、Opus 4.6 及以后，以及 Sonnet 4.6 支持它。

Fable 模型、Sonnet 5 及以后、Haiku 5.5 和 Opus 4.7 及以后默认以 1M 窗口运行，无需 `[1m]` 后缀。这包括在 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry 上的会话，以及 [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) 会话。要改为以 200K 窗口运行它们，请参阅[关闭 1M 上下文](#turn-off-1m-context)。

Opus 4.6 和 Sonnet 4.6 只能通过其 `[1m]` 变体达到 1M，且对该变体的访问取决于你的套餐。在 Max、Ultra、Team 和 Enterprise 套餐上（包括 Team Standard 和 Team Premium 席位），带 1M 上下文的 Opus 4.6 包含在你的订阅中。带 1M 上下文的 Sonnet 4.6 在每个订阅套餐上（包括 Max 和 Ultra）都需要[用量积分](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)。

| 套餐 | 带 1M 上下文的 Opus 4.6 | 带 1M 上下文的 Sonnet 4.6 |
| - | - | - |
| Max、Ultra、Team 和 Enterprise | 包含在订阅中 | 需要[用量积分](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) |
| Pro | 需要[用量积分](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) | 需要[用量积分](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) |
| API 和按量付费 | 完全访问 | 完全访问 |

Claude Code 仅在直接连接 Anthropic API 时才检查这些套餐要求。如果你把 `ANTHROPIC_BASE_URL` 指向 [LLM 网关](https://code.claude.com/docs/en/llm-gateway#subscriptions-and-gateways)且已保存的 claude.ai 登录仍是活动凭证，Claude Code 不会检查你套餐的用量积分。`[1m]` 选项在 `/model` 中仍然可用，由网关决定请求是否成功。在 v2.1.229 之前，当 Claude Code 无法确认账户上的用量积分时，它会在该配置下拒绝 `/model sonnet[1m]`。

在 Anthropic API 上，1M 上下文窗口使用标准模型定价，超过 200K 的 token 不加收溢价，但 Haiku 5.5 除外，它在[提示超过 100K token 时费用更高](#haiku-5-5-context-window-and-pricing)。对于扩展上下文包含在订阅中的套餐，用量仍由订阅覆盖。对于通过用量积分访问扩展上下文的套餐，token 计入用量积分。

#### 为 Opus 4.6 或 Sonnet 4.6 选择 1M 上下文

要按名称选择 1M 变体，请给模型别名或完整模型名追加 `[1m]` 后缀：

```text
# Append [1m] to a full model name
/model claude-opus-4-6[1m]
/model claude-sonnet-4-6[1m]

# Or to an alias: the suffix applies to the model the alias resolves to
/model opus[1m]
```

#### LLM 网关后的上下文窗口

如果你把 `ANTHROPIC_BASE_URL` 设置为 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)或其他代理，Claude Code 会给它识别的每个模型赋予该模型在 Anthropic API 上相同的上下文窗口。Fable 模型、Sonnet 5 及以后、Haiku 5.5 和 Opus 4.7 及以后获得 1M 窗口，无需 `[1m]` 变体。只能通过其 `[1m]` 变体达到 1M 的模型（例如 Opus 4.6）在没有该变体时以 200K 运行。

Claude Code 无法检测网关或其背后的服务器强制执行的较低上限。如果你的网关拒绝超过 200K token 的请求，请在启动 Claude Code 的环境中设置 [`CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`](https://code.claude.com/docs/en/env-vars)，以便每个模型上的会话都[在该边界压缩](#set-the-auto-compact-window)。

#### 关闭 1M 上下文

要让会话保持在 200K 窗口，请在 shell 或[设置文件](https://code.claude.com/docs/en/env-vars.md#set-environment-variables)中设置 `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`。Claude Code 会从模型选择器中移除 `[1m]` 模型变体。在默认以 1M 窗口运行的模型上（例如 Fable 模型、Sonnet 5 及以后和 Opus 4.7 及以后），它还会把该模型视为具有 200K 上下文窗口：

* 开启自动压缩时，会话通过[自动压缩](#set-the-auto-compact-window)在 200K 边界压缩。把自动压缩窗口设置到 200K 以上不会解除这一限制，因为 Claude Code 会把该窗口限制在模型的上下文窗口内。
* 关闭自动压缩时，会话会在 200K 边界停止，并显示[上下文上限错误](https://code.claude.com/docs/en/errors.md#prompt-is-too-long)，而不是进行压缩。

#### Haiku 5.5 上下文窗口与价格

在 Anthropic API 上，Haiku 5.5 在所有套餐上都以 1M 上下文窗口运行，无需用 `[1m]` 后缀选择。它的模型 ID 是 `claude-haiku-5-5`。要使用它，请在会话中运行 `/model claude-haiku-5-5`，或从 shell 以 `claude --model claude-haiku-5-5` 启动 Claude Code。

当 Haiku 5.5 请求的提示超过 100K token 时，其每 token 费用更高。两种费率请参阅 [Anthropic 定价](https://platform.claude.com/docs/en/about-claude/pricing)。默认情况下，Haiku 5.5 会话在[接近 400K token 时压缩](#compaction-near-400k-on-a-1m-model)，或在[某些情况下更晚压缩](#sessions-that-run-past-400k-on-auto)。要更早压缩，请为该模型[设置更小的自动压缩窗口](#set-the-auto-compact-window)。

## 上下文窗口与自动压缩

自动压缩窗口是会话在 Claude Code 压缩对话之前，上下文窗口可以被填满到何种程度。关于每种压缩机制保留和丢弃什么，请参阅[压缩后保留什么](https://code.claude.com/docs/en/context-window.md#what-survives-compaction)。

### 设置自动压缩窗口

> [!NOTE]
>
> 如果 Claude Code 针对 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 的值发出了警告，请参阅[该变量的取值与警告](#claude_code_auto_compact_window-values)。

你可以在以下位置设置自动压缩窗口：

* **为当前模型，在当前会话及之后的会话中**：运行带值的 `/autocompact`，例如 `/autocompact 500k`。Claude Code 会把它保存在用户设置的 [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) 中当前模型下，并应用于当前会话。如果更高优先级的[设置作用域](https://code.claude.com/docs/en/settings.md#settings-precedence)（例如托管设置）为该模型或为所有模型设置了自己的窗口，该命令会保存你的值，但会话会保留该作用域的窗口，命令也会说明这一点。运行 `/autocompact auto` 可回到针对你的模型调优的窗口。在 v2.1.288 之前，该命令会为所有模型保存同一个窗口，即顶层 `autoCompactWindow`。
* **为所有模型**：在设置文件中设置 [`autoCompactWindow`](https://code.claude.com/docs/en/settings-reference#autocompactwindow)，例如在 `~/.claude/settings.json` 中设置 `"autoCompactWindow": 200000`。你用 `/autocompact` 为某个模型保存的窗口优先于同一文件中针对该模型的这个键。
* **为一次启动**：用 [`--autocompact`](https://code.claude.com/docs/en/cli-reference#cli-flags) 标志启动 Claude Code，例如 `claude --autocompact 500k`。该标志会覆盖任何设置作用域（包括托管设置）中设置的窗口，而不改变你保存的设置。
* **在脚本和云环境中**：把 [`CLAUDE_CODE_AUTO_COMPACT_WINDOW`](https://code.claude.com/docs/en/env-vars) 设置为 token 数，例如 `200000`。除非 Claude Code [忽略该值](#claude_code_auto_compact_window-values)，否则该变量优先于命令、标志和 `autoCompactWindow` 设置。此时 `/autocompact` 会报告该覆盖值而不保存。
* **为单个子代理**：参见[为单个子代理设置自动压缩窗口](https://code.claude.com/docs/en/sub-agents.md#subagent-auto-compact-window)。

该命令和标志接受的窗口大小为 100K token 或更大，形式可以是以下任一种：

* 纯 token 数，例如 `200000`
* `k` 或 `M` 后缀，例如 `500k` 或 `1M`
* 100 到 1000 之间的裸数字，表示千，因此 `200` 表示 200,000

无论你以哪种方式设置窗口，Claude Code 都会把它限制在模型的上下文窗口内。

#### 为云会话保存自动压缩窗口

要设置[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)的自动压缩窗口，请在终端、VS Code、[Desktop 应用](https://code.claude.com/docs/en/desktop.md)或 claude.ai/code 会话中运行带大小的 [`/autocompact`](#set-the-auto-compact-window)。如果你使用 claude.ai 订阅登录，Claude Code 会为当前模型把该大小保存到你的账户。

请在[项目线程](https://code.claude.com/docs/en/claude-projects.md)之外、未设置 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 环境变量的会话中运行该命令。在终端或 VS Code 中，请使用 v2.1.340 或更高版本并开启[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)。要清除当前模型保存的大小，请运行 `/autocompact auto`。

云会话是否使用保存到账户的大小取决于会话类型：

* **你启动的大多数云会话，例如从 claude.ai/code 启动的**：这些会话会使用保存到账户的大小，除非它被覆盖，例如被仓库的 `.claude/settings.json` 或[云环境](https://code.claude.com/docs/en/cloud-environments.md#set-environment-variables)的 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 变量覆盖
* **[项目线程](https://code.claude.com/docs/en/claude-projects.md)、[云端定时任务](https://code.claude.com/docs/en/routines.md)和[自托管会话](https://code.claude.com/docs/en/self-hosted-environments)**：这些会话不使用保存到账户的大小

#### `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 的取值与警告

引用了你的 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 值的警告，意味着你的会话没有按你设置的那样使用该值。要停止该警告，请设置一个数字，例如 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`。在 Claude Code v2.1.304 或更高版本上，你也可以用 `k` 表示千或 `M` 表示百万来写这个数字，例如 `200k` 或 `1M`。

在第一列中查找你的警告措辞，然后横向查看你的会话使用的窗口以及需要更改什么：

| 你的警告包含 | 会话使用的窗口 | 需要更改什么 |
| :- | :- | :- |
| `reads as <N> tokens, so Claude Code treats it as the 100k minimum` | 100,000 token 与你的模型上下文窗口中较小的那个 | 设置至少 `100000`（例如 `200000`），或如果你的意思是 `200` 表示千，则用 `200k` |
| `isn't a usable size, so Claude Code ignores it` | 来自 `--autocompact`、`/autocompact` 或 `autoCompactWindow` 的窗口，未设置任何一项时为[默认值](#default-auto-compact-thresholds) | 设置一个数字，例如 `200000`，或取消设置该变量 |

没有后缀的数字会被读作对应数量的 token，因此 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200` 表示 200 token，尽管 `/autocompact 200` 表示 200,000。

### 默认自动压缩阈值

如果你没有设置自动压缩窗口，Claude Code 会在对话达到模型的上下文上限时压缩，以下会话除外：

* 没有[扩展上下文](#extended-context)的 Sonnet 4.6 和 Opus 4.6 在 200K 边界压缩
* 当你设置 [`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/en/env-vars) 时，具有原生 1M 窗口的模型（例如 Sonnet 5 和 Fable 模型）在 200K 边界压缩
* 具有原生 1M 窗口的当前模型默认在[接近 400K token 时压缩](#compaction-near-400k-on-a-1m-model)，或在[某些情况下更晚压缩](#sessions-that-run-past-400k-on-auto)。这些模型包括 Fable 模型、Sonnet 5 及以后、Haiku 5.5 和 Opus 4.7 及以后。在自定义的 `ANTHROPIC_BASE_URL` 之后，请参阅[网关后的上下文窗口](#context-window-behind-a-gateway)
* 在 Claude Code 无法识别的模型 ID（例如 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)别名）上的会话，会在 Claude Code 为该 ID 假定的上下文窗口处压缩；参见[为网关或自定义模型 ID 修正上下文窗口](#correct-the-window-for-a-gateway-or-custom-model-id)
* [云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#manage-context)可能在这些阈值之前压缩

关于 Claude Code 何时也会压缩你闲置的对话，请参阅 [`idleCompaction`](https://code.claude.com/docs/en/settings-reference#idlecompaction) 设置。

#### 1M 模型在接近 400K 时压缩

默认情况下，你的会话使用 `auto`，这是 Anthropic 按模型调优以获得最佳成本和性能的自动压缩窗口。在[具有原生 1M 上下文窗口的当前模型](#default-auto-compact-thresholds)上，`auto` 为 400K，因此你的会话在接近 400K token 时压缩，或在[某些情况下更晚压缩](#sessions-that-run-past-400k-on-auto)。压缩越早运行，你之后的请求就越小，因此长会话使用的 token 更少。

类似下面的提示意味着你的会话在 400K 的 `auto` 上：

```text
This session is on auto, which now autocompacts near 400k tokens instead of 1m to lower the cost of long sessions. To opt out, run /autocompact 1m.
```

在 400K 的 `auto` 上，压缩会在约 367K token 时运行。

`auto` 是推荐的设置，因此你可以照常继续工作。要使用完整的 1M，请自行设置窗口：

* **在当前模型上使用完整的 1M**：在会话中运行 `/autocompact 1M`。在你自己的机器上，该大小会为该模型版本的后续会话保存，压缩会在约 967K token 时运行。

* **为你的组织保留 1M**：在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中，为每个 1M 模型版本添加一个 [`modelSettings`](https://code.claude.com/docs/en/settings-reference#modelsettings) 条目，例如 `"claude-opus-5-5": { "autoCompactWindow": 1000000 }`。托管条目会替换开发者为此模型保存的大小。开发者仍可用 `--autocompact` 或 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 覆盖它。

  如果运行 Desktop 应用的计算机尚无托管设置，还请把 [`parentSettingsBehavior`](https://code.claude.com/docs/en/settings-reference#parentsettingsbehavior) 设置为 `"merge"`，以便 [Desktop 自己的策略](https://code.claude.com/docs/en/managed-settings.md#let-an-embedding-host-add-policy)仍然适用。如果 Windows 上的 Desktop 用户在 WSL 中工作，还需[允许 WSL 会话](https://code.claude.com/docs/en/admin-setup.md#wsl-sessions-in-claude-code-desktop)，Desktop 在托管设备上会关闭该功能。

* **在云会话中使用完整的 1M**：在[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#manage-context)中运行 `/autocompact 1M`。参见[该命令何时也会为之后云会话保存大小](#save-a-window-for-cloud-sessions)。要让一个仓库的后续会话使用该设置，请把同样的 `modelSettings` 条目提交到它的 `.claude/settings.json`。你也可以把 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000` 添加到云环境的[变量](https://code.claude.com/docs/en/cloud-environments.md#set-environment-variables)中，它会应用于每个模型。[项目线程](https://code.claude.com/docs/en/claude-projects.md#choose-models-and-let-claude-manage-context)保留自己的窗口。

* **为所有模型或在脚本中设置大小**：参见[设置自动压缩窗口](#set-the-auto-compact-window)。

你闲置的对话仍可能在低于你设置的大小处压缩。要防止这种情况，请关闭[空闲压缩](https://code.claude.com/docs/en/settings-reference.md#idlecompaction)。

要检查会话的自动压缩窗口，请运行不带值的 `/autocompact`。在恢复的对话中，请先等待 Claude 的回复。切换到更新的模型后再检查一次，因为 Anthropic 会继续评估未来模型的 `auto`，并可能设置不同的窗口。

#### 回答一次性的 400K 提示

如果你看到标题为 **Autocompact now defaults to 400k tokens** 的提示，请选择你的原生 1M 模型中有哪些使用 [`400K 的 auto`](#compaction-near-400k-on-a-1m-model)：

| 如果你选择 | 这些模型会发生什么 |
| :- | :- |
| **Apply (all models)** | 它们迁移到 `auto`，你为它们保存的大小会丢失 |
| 仅对当前模型 **Apply** | 该模型迁移到 `auto`。其他模型保留已保存的大小，或者如果它们原本在 `auto` 上，则保存 1M。 |
| **Keep** | 你保存的大小保持不变，并且 `/model` 选择器中原本在 `auto` 上的模型会保存 1M。当你切换到之后发布的模型版本时，你还没有为它保存大小。 |

如果你关闭该提示，不会有任何设置改变，因此处于 `auto` 的模型会在接近 400K 时压缩。要稍后更改你的回答，请为你正在使用的模型运行 `/autocompact 1M` 或 `/autocompact auto`。

如果你使用 claude.ai 订阅登录，你的 **Apply** 或 **Keep** 回答可能会延续到你的云会话。如果新的云会话没有遵循你的回答，请[为云会话保存或清除自动压缩窗口](#save-a-window-for-cloud-sessions)。

#### 默认情况下运行超过 400K 的会话

在以下情况中，你在原生 1M 当前模型上的会话自动压缩窗口大于 400K，因此会话可以在压缩前运行超过 400K token：

| 情况 | 你的会话使用的自动压缩窗口 |
| :- | :- |
| 你每次请求发送超过约 180K token 的系统提示、工具和指令文件 | 为该对话调高 |
| 你通过恢复一个已经超过 400K token 的对话来启动会话，例如使用 `claude --resume` | 1M，直到对话压缩 |
| 你运行 [Desktop 定时任务](https://code.claude.com/docs/en/desktop-scheduled-tasks.md)、[云端定时任务](https://code.claude.com/docs/en/routines.md)，或[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)中的会话 | 1M |
| 你运行 v2.1.334 之前的 Claude Code 版本。对于本地 Desktop 会话，请检查 [Code 标签页的 Claude Code 版本](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab)，它可能与终端中的不同。 | 1M |

要更早压缩，如果你运行的是较旧版本，请更新 Claude Code，或[设置更小的窗口](#set-the-auto-compact-window)。

如果你看到提示 `Raised this conversation's auto-compact window`，请改为使用更少的工具或更短的指令文件，因为较小的窗口可能在每次压缩后立刻再次被填满。在终端会话中，运行 `/autocompact` 查看调高后的大小。

### 为网关或自定义模型 ID 修正上下文窗口

以下任一警告都表示 Claude Code 不识别你会话的模型 ID，并假定为警告所指名的上下文窗口：

```text
⚠ Model "my-gateway-opus" isn't recognized · context assumed to be 1m tokens · ...
Claude Code doesn't recognize the model "my-gateway-opus", so it assumes a context window of 1m tokens. Update Claude Code, or see https://code.claude.com/docs/en/model-config#correct-the-window-for-a-gateway-or-custom-model-id to set the window.
```

Claude Code 会[自动压缩](#default-auto-compact-thresholds)对话以适应假定的窗口，因此如果警告指名的窗口是该模型的真实上下文窗口，就无需修正。否则，请给 Claude Code 真实的窗口：

* **比你的 Claude Code 版本更新的模型**：在 shell 中运行 `claude update`。如果更新后 Claude Code 能识别该 ID，你无需配置其他内容。
* **你的网关或提供商对 Claude Code 已知模型的名称**：添加一个 [`modelOverrides`](#override-model-ids-per-version) 条目，把 Anthropic 模型 ID 映射到你的 ID，例如 `"claude-opus-4-8": "my-gateway-opus"`。或者，你也可以在 [`modelPicker`](https://code.claude.com/docs/en/settings-reference#fields-for-modelpicker) 行中列出你的 ID，并把 `behavesAs` 设置为该模型。无论哪种方式，Claude Code 随后都会把该 ID 当作该模型处理。
* **具有 1M 窗口的模型**：在你设置模型的地方给 ID 追加 `[1m]`，例如在 shell 中使用 `claude --model 'my-gateway-opus[1m]'`。如果你[关闭了 1M 上下文](#turn-off-1m-context)，无论有无后缀都会得到相同的窗口。
* **任何其他窗口**：在启动 Claude Code 的环境中将 [`CLAUDE_CODE_MAX_CONTEXT_TOKENS`](https://code.claude.com/docs/en/env-vars) 设置为以 token 计的窗口大小，例如 `CLAUDE_CODE_MAX_CONTEXT_TOKENS=400000`。对于不以 `claude-` 开头且没有 `[1m]` 后缀的未识别 ID，该变量自行生效。对于任何其他 ID，请先查看[哪些 ID 会受到它的作用](#which-ids-claude_code_max_context_tokens-applies-to)。

一旦 Claude Code 识别了该 ID 或使用你给定的窗口，在以该 ID 启动会话时警告就不再出现。

#### `CLAUDE_CODE_MAX_CONTEXT_TOKENS` 适用于哪些 ID

在 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)或其他自定义部署上，无论 Claude Code 是否把该 ID 解析为 Claude 模型，它都可能为该模型 ID 假定一个不同于模型真实窗口的上下文窗口。请把 [`CLAUDE_CODE_MAX_CONTEXT_TOKENS`](https://code.claude.com/docs/en/env-vars) 设置为 Claude Code 应假定的窗口。

该变量对未识别的 ID、带 `[1m]` 的未识别 ID，以及 Claude Code 能识别的 ID 的作用方式不同：

* 如果 Claude Code 不识别该 ID，且该 ID 不包含 `[1m]`，该变量自行生效，主动压缩（proactive compaction）会按声明的窗口继续。对于 `claude-sonnet-latest` 之类的 ID，这需要 Claude Code v2.1.324 或更高版本。
* 如果 Claude Code 不识别该 ID，且该 ID 以任何大小写形式包含 `[1m]`，Claude Code 会为它假定 1M 窗口。变量中低于 1M 的值不会自行生效。要在保留主动压缩的同时修正窗口，请同时设置 [`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/en/env-vars)。设置该变量后，Claude Code 会像对待去掉 `[1m]` 的同一 ID 一样为该 ID 计算大小，因此 `CLAUDE_CODE_MAX_CONTEXT_TOKENS` 会生效。

  在声明的窗口高于 200K 时，[200K 限制未被执行](https://code.claude.com/docs/en/errors.md#the-200k-limit-isnt-enforced)的警告在这种配置下是预期会出现的。
* 如果该 ID 解析为 Claude Code 能识别的模型，该变量仅在你同时设置 [`DISABLE_COMPACT`](https://code.claude.com/docs/en/env-vars)（它会禁用所有压缩）时生效。

  例如，包含 Claude Code 已知 Claude 模型名的 ID（例如 `anthropic/claude-opus-4-8`、`us.anthropic.claude-…-v1:0` 或带日期的 `claude-sonnet-4-5@20250929`）会解析为该模型。这也包括同时包含 `[1m]` 的 ID：即使设置了 `CLAUDE_CODE_DISABLE_1M_CONTEXT`，Claude Code 也会把 `claude-opus-4-8[1m]` 解析为 Opus 4.8。

对于 Claude Code 不认识的模型 ID，可设置 [`CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT=1`](https://code.claude.com/docs/en/env-vars)，让 Claude Code 仅在 API 以[Claude Code 能识别的过长错误](https://code.claude.com/docs/en/errors.md#prompt-is-too-long)拒绝对话后才压缩。当网关[改写错误](https://code.claude.com/docs/en/llm-gateway-connect.md#troubleshoot-gateway-errors)为 Claude Code 不认识的措辞时，Claude Code 不会执行该恢复。

## 查看当前模型

你可以在两个位置看到你当前正在使用的模型：

* 在[状态栏](https://code.claude.com/docs/en/statusline.md)中（如果你配置了的话）
* 在 `/status` 中，它还会显示你的账户信息

## 添加自定义模型选项

使用 `ANTHROPIC_CUSTOM_MODEL_OPTION` 向 `/model` 选择器添加一个自定义条目，而不替换内置别名。这适合测试 Claude Code 默认不列出的模型 ID。对于 LLM 网关部署，当设置了 `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` 时，Claude Code 可以从网关的 `/v1/models` 端点填充选择器，因此仅在发现功能被禁用或未返回你想要的模型时才需要该变量。参见[网关模型发现](https://code.claude.com/docs/en/llm-gateway-protocol.md#model-discovery)。

要改为列出多个模型（按你自己的顺序并使用你选择的标签），请设置 [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker)。它的条目说明了当该阵容替换内置阵容时，选择器保留哪些行。

以下示例设置全部三个变量，使经由网关路由的 Opus 部署可选。Claude Code 在启动时读取环境变量，因此在启动 `claude` 之前运行这些 `export`，或重启现有会话以使其生效：

```bash
export ANTHROPIC_CUSTOM_MODEL_OPTION="my-gateway/claude-opus-5-5"
export ANTHROPIC_CUSTOM_MODEL_OPTION_NAME="Opus via Gateway"
export ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION="Custom deployment routed through the internal LLM gateway"
```

`ANTHROPIC_CUSTOM_MODEL_OPTION_NAME` 和 `ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION` 是可选的：

* 如果你省略名称，当 Claude Code [能识别该 ID](#customize-pinned-model-display-and-capabilities)时该条目显示模型名，否则显示模型 ID。
* 如果你省略描述，Claude Code 使用 `Custom model (<model-id>)`。

Claude Code 会把自定义条目列在内置条目之后，你追加的任何 [`modelPicker`](https://code.claude.com/docs/en/settings-reference#modelpicker) 行都排在它之后。

Claude Code 会跳过对 `ANTHROPIC_CUSTOM_MODEL_OPTION` 中所设模型 ID 的验证，因此你可以使用 API 端点接受的任何字符串。

设置 [`availableModels`](#restrict-model-selection) 时，也请把自定义模型 ID 加入白名单。否则 Claude Code 会从选择器中过滤掉该自定义条目，并像对待任何其他被排除的模型一样拒绝通过 `--model` 选择它。

内嵌了模型族名称的自定义 ID（例如 `my-gateway/claude-opus-5-5`）算作该族的具体条目并禁用其通配符，因此还要列出你打算保持可选中的版本。参见[合并行为](#merge-behavior)。

## 环境变量

使用以下环境变量控制别名映射到的模型名。每个值都必须是完整模型名，或你的 API 提供商对应的等效标识符。要选择会话启动时使用的模型，请设置 [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions)，本表省略了它。

| 环境变量 | 描述 |
| - | - |
| `ANTHROPIC_DEFAULT_FABLE_MODEL` | `fable` 使用的模型，以及 Claude Code 在第三方提供商上为[自动模型回退](#automatic-model-fallback)识别为 Fable 模型的模型 ID |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | `opus` 使用的模型，或计划模式（Plan Mode）激活时 `opusplan` 使用的模型。 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | `sonnet` 使用的模型，或计划模式未激活时 `opusplan` 使用的模型。 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `haiku` 使用的模型，或用于后台功能 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 未以其他方式分配模型的[子代理](https://code.claude.com/docs/en/sub-agents.md#choose-a-model)、[代理团队](https://code.claude.com/docs/en/agent-teams.md#specify-teammates-and-models)队友和[工作流](https://code.claude.com/docs/en/workflows.md)代理的默认模型。接受 `haiku` 之类的别名或完整模型名。每次调用的模型或定义中的 `model` 字段（包括 `inherit`）优先。要改变这一点，请设置 [`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`](https://code.claude.com/docs/en/sub-agents#run-every-subagent-on-one-model) |

在第三方提供商上，[自定义固定模型的显示与能力](#customize-pinned-model-display-and-capabilities)说明了固定模型在 `/model` 选择器中的行会显示什么。

注意：`ANTHROPIC_SMALL_FAST_MODEL` 已弃用，请改用 `ANTHROPIC_DEFAULT_HAIKU_MODEL`。

### 为第三方部署固定模型

在 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md)、[Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md)、[Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) 或 [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md) 上部署 Claude Code 之前，请固定模型版本。

如果不固定，Claude Code 会使用 `fable`、`opus`、`sonnet` 和 `haiku` 等模型别名，这些别名解析为每个提供商的内置默认模型 ID。该默认值可能滞后于 Anthropic 的最新发布，而且它指向的模型可能尚未在用户账户中启用。当默认值不可用时：

* **Amazon Bedrock 和 Google Cloud's Agent Platform**：在[启动检查](https://code.claude.com/docs/en/amazon-bedrock.md#startup-model-checks)之后，用户会看到提示，会话回退到默认模型的较早版本。当默认值是 Opus 模型且没有可用的 Opus 版本时，会话回退到默认的 Sonnet 模型。
* **Microsoft Foundry**：Claude Code 切换到较旧的模型，或请求失败。

在 Amazon Bedrock 和 Google Cloud's Agent Platform 上，用户以特定 Sonnet 或 Opus 版本启动会话（例如通过 `--model`、`ANTHROPIC_MODEL` 或 `model` 设置）时，会把该版本固定为匹配别名的会话默认值：启动检查会跳过它所替换的内置默认值，并且不显示回退提示。在 v2.1.211 之前，即使显式配置了会话模型，检查也会运行并可能显示提示。

> [!WARNING]
>
> 在初始设置时就应把模型环境变量设置为具体的版本 ID。固定版本让你可以控制用户何时迁移到新模型。
>
> 如果你使用 [Google Cloud's Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/sonnet-4-5)、[Microsoft Foundry、Claude Platform on AWS 或 Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/en/about-claude/model-deprecations)，请迁移出 Sonnet 4.5。该模型在这些平台上的退役日期为 2026 年 11 月 30 日，因此请更新配置：
>
> * **在任何 Claude Code 版本上**：在配置中所有指名 Sonnet 4.5 的地方将其替换，例如 `ANTHROPIC_DEFAULT_SONNET_MODEL` 或 `ANTHROPIC_MODEL` 环境变量、`--model` 标志或 `availableModels` 白名单。
> * **在 Claude Code v2.1.332 之前，在 Agent Platform 或 Microsoft Foundry 上**：`sonnet` 别名解析为 Sonnet 4.5，Microsoft Foundry 上的默认模型也是。把 `ANTHROPIC_DEFAULT_SONNET_MODEL` 环境变量设置为较新的模型（例如 `claude-sonnet-5`），或在 Microsoft Foundry 上设置为较新模型的部署名。还要设置 `ANTHROPIC_DEFAULT_OPUS_MODEL` 环境变量，否则 Agent Platform 上的默认模型可能变成你设置的 Sonnet 模型。
>   * 如果强制执行的 `availableModels` 列表包含 `sonnet` 而没有 Opus，请把其中的 `sonnet` 替换为较新模型的 ID。
>
> 在你的平台上 Sonnet 4.5 退役后，对它的请求将停止工作，包括后台任务。

请针对你的提供商，使用以下带有特定版本模型 ID 的环境变量：

| 提供商 | 示例 |
| :- | :- |
| Amazon Bedrock | `export ANTHROPIC_DEFAULT_OPUS_MODEL='us.anthropic.claude-opus-4-8'` |
| Google Cloud's Agent Platform | `export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-8'` |
| Microsoft Foundry | `export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-8'` |

对 `ANTHROPIC_DEFAULT_FABLE_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL` 和 `ANTHROPIC_DEFAULT_HAIKU_MODEL` 应用相同的模式。关于所有提供商的当前和旧版模型 ID，请参阅[模型概览](https://platform.claude.com/docs/en/about-claude/models/overview)。要把用户升级到新的模型版本，请更新这些环境变量并重新部署。

默认情况下，Claude Code 在以下情况中把固定的 ID 视为具有 [1M 上下文窗口](#extended-context)，无需 `[1m]` 后缀：

* **Claude Code 能匹配到具有原生 1M 窗口模型的 ID（例如 Opus 4.8 或 Sonnet 5）**：当 ID 包含该模型的 Anthropic API ID（例如 `us.anthropic.claude-opus-4-8` 包含 `claude-opus-4-8`），或有 [`modelOverrides`](#override-model-ids-per-version) 条目把该模型映射到它时，即匹配
* **Claude Code 无法匹配到模型的 ID**：如果 ID 背后的模型接受的窗口更小，请[设置真实窗口](#correct-the-window-for-a-gateway-or-custom-model-id)。在 v2.1.323 之前，Claude Code 默认假定 200K，因此如果模型接受 1M，请在这些版本上给 ID 追加 `[1m]`。

对于只能通过其 `[1m]` 变体达到 1M 的模型（例如 Opus 4.6 或 Sonnet 4.6），请通过在 `ANTHROPIC_DEFAULT_OPUS_MODEL` 或 `ANTHROPIC_DEFAULT_SONNET_MODEL` 中给模型 ID 追加 `[1m]` 来启用扩展上下文：

```bash
export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-6[1m]'
```

加上 `[1m]` 后缀后，固定的别名会以 1M 上下文窗口运行。

* Claude Code 会在把模型 ID 发送给你的提供商之前去掉该后缀。
* 仅当底层模型[支持 1M 上下文](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model)时才追加 `[1m]`。
* 该后缀按变量读取，而不是按模型读取。在 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry 上，某个变量中不带 `[1m]` 的 Opus 4.6 或 Sonnet 4.6 ID 使用 200K 上下文，即使另一个变量以带后缀的方式设置了同一模型。

当你设置 `ANTHROPIC_DEFAULT_*_MODEL` 变量时，`/model` 选择器会为该模型显示一行，替代该模型族的内置行（包括任何 1M 上下文行）。要让用户无需向该变量添加后缀就能达到 1M 窗口，他们会运行 `/model opus[1m]`，Claude Code 会把后缀应用于该变量指名的模型。`/model sonnet[1m]` 的工作方式相同。

> [!NOTE]
>
> [`availableModels`](#restrict-model-selection) 的过滤会匹配模型别名（例如 `opus`）、版本前缀（例如 `claude-opus-4-8`）或完整的提供商格式模型 ID。诸如 `us.anthropic.` 的提供商特定前缀不会被剥离，因此要允许某个具体模型，请通过 [`modelOverrides`](#override-model-ids-per-version) 映射它，或列出其完整的提供商格式 ID：
>
> * **Google Cloud's Agent Platform**：当 Claude Code 请求的 ID 带有 `@` 日期（例如 `claude-sonnet-4-5@20250929`）时，请在白名单条目中包含该日期。单独的 `claude-sonnet-4-5` 在两种 [`availableModelsMatch`](https://code.claude.com/docs/en/settings-reference#availablemodelsmatch) 设置下都不匹配该 ID。
> * **固定模型**：列出你在该模型的 `ANTHROPIC_DEFAULT_*_MODEL` 变量中设置的值
>
> 任何 `[1m]` 后缀都会在匹配前从白名单条目和所请求的模型中剥离。

### 自定义固定模型的显示与能力

当你在第三方提供商上固定模型时，如果 Claude Code 能识别所固定的 ID，该模型在 `/model` 选择器中的行默认显示模型名，否则显示原始 ID：

* **可识别**：Claude Code 已知模型的精确 ID，例如其 Anthropic API ID 或你的提供商或网关使用的形式，带或不带 `[1m]` 后缀。固定 `us.anthropic.claude-sonnet-4-5-20250929-v1:0`，该行显示 `Sonnet 4.5`。
* **不可识别**：任何其他 ID，例如应用程序推理配置文件 ARN 或 Claude Code 不知道的模型版本，除非有 [`modelOverrides`](#override-model-ids-per-version) 条目把某个模型映射到该 ID。在 Microsoft Foundry 上，部署名由用户定义，因此 Claude Code 从不在那里识别固定的 ID（无论是否有映射），该行默认显示部署名。

当某一行显示模型名时，它的默认描述会包含所固定的 ID。

Claude Code 也可能无法识别固定模型支持哪些功能。你可以自己设置显示名和描述，并通过配套的环境变量为每个固定模型声明能力。

这些变量在 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry 等第三方提供商上生效。当 `ANTHROPIC_BASE_URL` 指向 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)时，`_NAME` 和 `_DESCRIPTION` 变量也会生效。直接连接 `api.anthropic.com` 时它们不起作用。

| 环境变量 | 描述 |
| - | - |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_NAME` | 固定的 Opus 模型在 `/model` 选择器中的显示名。未设置时，如果 Claude Code 能识别固定的 ID，该行显示模型名，否则显示固定的 ID |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_DESCRIPTION` | 固定的 Opus 模型在 `/model` 选择器中的显示描述。未设置时，该行显示以 `Custom Opus model` 开头的默认描述 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES` | 以逗号分隔的列表，列出固定的 Opus 模型支持的能力 |

相同的 `_NAME`、`_DESCRIPTION` 和 `_SUPPORTED_CAPABILITIES` 后缀也适用于 `ANTHROPIC_DEFAULT_SONNET_MODEL`、`ANTHROPIC_DEFAULT_HAIKU_MODEL`、`ANTHROPIC_DEFAULT_FABLE_MODEL` 和 `ANTHROPIC_CUSTOM_MODEL_OPTION`。

Claude Code 通过将模型 ID 与已知模式匹配来启用[推理力度等级](#adjust-effort-level)和[扩展思考](#extended-thinking)等功能。提供商特定的 ID（例如 Amazon Bedrock ARN 或自定义部署名）通常不匹配这些模式，导致支持的功能被禁用。设置 `_SUPPORTED_CAPABILITIES` 以告诉 Claude Code 该模型实际支持哪些功能：

| 能力值 | 启用 |
| - | - |
| `effort` | [推理力度等级](#adjust-effort-level)和 `/effort` 命令 |
| `xhigh_effort` | `xhigh` 推理力度等级 |
| `max_effort` | `max` 推理力度等级 |
| `thinking` | [扩展思考](#extended-thinking) |
| `adaptive_thinking` | 根据任务复杂度动态分配思考的自适应推理 |
| `interleaved_thinking` | 工具调用之间的思考 |

当设置了 `_SUPPORTED_CAPABILITIES` 时，Claude Code 会为匹配的固定模型启用列出的能力，并禁用未列出的能力。当该变量未设置时，Claude Code 回退到基于模型 ID 的内置检测。

以下示例将 Opus 固定到 Amazon Bedrock 自定义模型 ARN，设置一个友好的名称，并声明其能力：

```bash
export ANTHROPIC_DEFAULT_OPUS_MODEL='arn:aws:bedrock:us-east-1:123456789012:custom-model/abc'
export ANTHROPIC_DEFAULT_OPUS_MODEL_NAME='Opus via Bedrock'
export ANTHROPIC_DEFAULT_OPUS_MODEL_DESCRIPTION='Opus 4.7 routed through a Bedrock custom endpoint'
export ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES='effort,xhigh_effort,max_effort,thinking,adaptive_thinking,interleaved_thinking'
```

### 按版本覆盖模型 ID

在嵌入 Claude Code 并设置 [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars) 的平台上，宿主的模型配置优先于托管的模型设置，而托管的 `availableModels` 白名单仍然有效，除非宿主提供自己的白名单；[托管设置优先级的例外](https://code.claude.com/docs/en/settings.md#exceptions-to-managed-settings-precedence)说明了宿主会覆盖哪些键和变量。

上面的模型族级环境变量为每个模型族别名配置一个模型 ID。如果你需要把同一模型族中的多个版本映射到不同的提供商 ID，请改用 `modelOverrides` 设置。

`modelOverrides` 把各个 Anthropic 模型 ID 映射到 Claude Code 发送给你提供商 API 的提供商特定字符串。当用户在 `/model` 选择器中选择了一个已映射的模型时，Claude Code 会使用你配置的值，而不是内置默认值。

这让企业管理员能够出于治理、成本分配或区域路由的需要，把每个模型版本路由到特定的 Amazon Bedrock 推理配置文件 ARN、Google Cloud's Agent Platform 版本名或 Microsoft Foundry 部署名。

在你的[设置文件](https://code.claude.com/docs/en/settings.md#where-settings-live)中设置 `modelOverrides`：

```json
{
  "modelOverrides": {
    "claude-opus-4-7": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-prod",
    "claude-opus-4-6": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-46-prod",
    "claude-sonnet-4-6": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/sonnet-prod"
  }
}
```

键必须是[模型概览](https://platform.claude.com/docs/en/about-claude/models/overview)中列出的 Anthropic 模型 ID。对于带日期的模型 ID，请按其中显示的日期后缀原样包含。未知的键会被忽略。

要停止针对某个 ID（例如网关别名）的 `[claude-code:unrecognized_model]` [诊断行](https://code.claude.com/docs/en/errors.md#unrecognized-model-id-on-a-request)，请添加一个以该 ID 为值的条目。

覆盖值会替换每个 `/model` 选择器条目背后的内置模型 ID。在 Amazon Bedrock 上，`modelOverrides` 条目优先于 Claude Code 在启动时自动发现的任何推理配置文件。Claude Code 会把已经是提供商原生格式的值（例如 Amazon Bedrock 推理配置文件 ARN 或 Microsoft Foundry 部署名）原样传递给提供商。

当你直接通过 `--model`、`ANTHROPIC_MODEL` 环境变量或 `ANTHROPIC_DEFAULT_*_MODEL` 环境变量传入 Anthropic 模型 ID 时，覆盖也会生效。在 Amazon Bedrock、Google Cloud's Agent Platform 和 [Mantle](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint) 上，如果提供商支持该版本，没有 `modelOverrides` 条目的 Anthropic 模型 ID 会解析为与该版本的 `/model` 选择器行相同的提供商特定 ID。Mantle 只支持一部分版本。对于该子集之外的 Anthropic 模型 ID，除非有 `modelOverrides` 条目覆盖它，否则 Claude Code 会把原始 ID 发送给 Mantle 而不做映射。在 v2.1.200 之前，`--model` 和环境变量的值会原样到达提供商，不经过覆盖映射表。

`modelOverrides` 与 `availableModels` 一起工作。白名单是针对 Anthropic 模型 ID 而不是覆盖值进行评估的，因此即使 Opus 版本被映射到 ARN，`availableModels` 中的 `"opus"` 之类的条目仍会匹配。当在托管设置中设置了 `enforceAvailableModels` 时，强制执行的 Default 仅通过[托管设置](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)中的 `modelOverrides` 来解析。管理员的映射（例如固定到推理配置文件 ARN 的版本）在强制执行的 Default 中会得到遵循。来自用户或项目设置的覆盖不会影响它。

当在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中设置了 `availableModels` 时，只有托管设置中的 `modelOverrides` 适用于直接通过 `--model` 或上述环境变量传入的 Anthropic 模型 ID。Claude Code 会忽略用户或项目设置中针对这些 ID 的覆盖，并且从不会通过任何设置来源的 `modelOverrides` 来解析托管列表排除的 ID。这一托管来源限制需要 Claude Code v2.1.200 或更高版本。关于被阻止的 ID 如何处理，请参阅[限制模型选择](#restrict-model-selection)。

### 提示缓存配置

Claude Code 会自动使用[提示缓存（prompt caching）](https://code.claude.com/docs/en/prompt-caching.md)来优化性能并降低成本。你可以全局禁用提示缓存，也可以按模型层级禁用：

| 环境变量 | 描述 |
| - | - |
| `DISABLE_PROMPT_CACHING` | 设置为 `1` 以禁用所有模型的提示缓存。优先于按模型的设置 |
| `DISABLE_PROMPT_CACHING_HAIKU` | 设置为 `1` 以禁用[默认 Haiku 模型](https://code.claude.com/docs/en/prompt-caching.md#disable-prompt-caching)的提示缓存 |
| `DISABLE_PROMPT_CACHING_SONNET` | 设置为 `1` 以禁用[默认 Sonnet 模型](https://code.claude.com/docs/en/prompt-caching.md#disable-prompt-caching)的提示缓存 |
| `DISABLE_PROMPT_CACHING_OPUS` | 设置为 `1` 以禁用[默认 Opus 模型](https://code.claude.com/docs/en/prompt-caching.md#disable-prompt-caching)的提示缓存 |
| `DISABLE_PROMPT_CACHING_FABLE` | 设置为 `1` 以仅禁用 Fable 模型的提示缓存 |

要为主对话和子代理分别选择缓存 TTL，请参阅[自行选择 TTL](https://code.claude.com/docs/en/prompt-caching.md#choose-the-ttl-yourself)。关于什么会导致缓存未命中，请参阅 [Claude Code 如何使用提示缓存](https://code.claude.com/docs/en/prompt-caching.md)。

## 版本历史

此表列出每个模型别名变更其解析模型的 Claude Code 版本，最新的在前。

| 版本 | 变更 |
| :- | :- |
| v2.1.332 | 在 Google Cloud's Agent Platform 和 Microsoft Foundry 上，`sonnet` 解析为 Sonnet 5.5；仅 Mantle 上解析为 Sonnet 5。Foundry 上的 `opus` 和 `default` 解析为 Opus 5.5 和 Sonnet 5.5 |
| v2.1.321 | `fable` 解析为 Fable 5.2，Claude apps gateway 会话除外 |
| v2.1.321 | `best` 解析为与 `opus` 相同的模型。较早的版本在 Fable 可用的地方使用 `fable` 解析到的模型 |
| v2.1.293 | 在 Anthropic API 上，`haiku` 解析为 Haiku 5.5 |
| v2.1.284 | 在 Anthropic API 上，`sonnet` 解析为 Sonnet 5.5 |
| v2.1.280 | 在 Anthropic API、Claude Platform on AWS、Amazon Bedrock 和 Google Cloud's Agent Platform 上，`opus` 解析为 Opus 5.5 |
| v2.1.257 | `fable` 解析为 Fable 5.1，Claude apps gateway 会话除外 |
| v2.1.219 | 在 Anthropic API、Claude Platform on AWS、Amazon Bedrock 和 Agent Platform 上，`opus` 解析为 Opus 5 |
| v2.1.207 | 在 Claude Platform on AWS、Amazon Bedrock 和 Agent Platform 上，`opus` 解析为 Opus 4.8 |
| v2.1.197 | 在 Anthropic API 上，`sonnet` 解析为 Sonnet 5 |
| v2.1.154 | 在 Anthropic API 上，`opus` 解析为 Opus 4.8 |
| 更早 | 在 Claude Platform on AWS 上 `opus` 解析为 Opus 4.7，在 Amazon Bedrock 和 Agent Platform 上解析为 Opus 4.6。在每个提供商上 `fable` 解析为 Fable 5，`haiku` 解析为 Haiku 4.5 |
