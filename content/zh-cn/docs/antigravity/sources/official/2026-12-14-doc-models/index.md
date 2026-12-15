---
title: "选择模型"
linkTitle: "模型选择"
date: 2026-12-14
originalTitle: "Choose a model"
sourceUrl: "https://antigravity.google/docs/models/"
altUrls: ["https://antigravity.google/docs/models.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：用户可在对话输入框下方的模型选择器中切换 Google DeepMind 及合作方的前沿推理模型，并选择 Low、Medium、High 或（部分模型支持的）Extra 思考级别。Gemini 4 Neon 与 Gemini 4 Hydrogen 提供第四档 Extra，对应 Extra High 推理预算（CLI 中为 xhigh）；Gemini 4 Neon 上下文窗口最高 512K tokens，在 Google AI Ultra、Google AI Pro 付费计划或符合条件的试用设备及 Gemini Enterprise 提供。Orchestrator 在同一对话中配对规划模型与执行模型，默认规划模型为 Gemini 4 Neon（可选 Gemini 4 Carbon、Claude Opus 5.5），默认执行模型为 Gemini 4 Hydrogen（可选 Gemini 4 Neon、Claude Sonnet 5.5），两者会在规划、执行和异常回退间自动交接；在 Gemini Enterprise 中固定为 Gemini 4 Carbon（High）搭配 Gemini 4 Hydrogen（High）。桌面 App（v2.38.0+）的个人 Google 账号可配置自带的 Gemini API key，仅本地对话推理和提交信息生成走该密钥，且密钥始终优先于 Antigravity 套餐配额，无自动回退或开关，保存、替换或删除后需重启 App 生效。

**保留理由**：列出各 Gemini 模型与 Claude 模型按套餐的可用性表、思考级别与 Context window 数值、Orchestrator 的规划/执行交接规则，以及自带 Gemini API key 的配置步骤、存储位置和明确限制。

---

选择模型

适用于：Antigravity App、Antigravity CLI、Web、IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed、Xcode）、Antigravity IDE

Antigravity 让你可以使用来自 Google DeepMind 及合作提供方的前沿推理模型。你可以随时切换模型，并选择思考级别（受支持的模型上为 `Low`、`Medium`、`High` 或 `Extra`），以在快速编辑所需的响应速度与复杂架构和调试任务所需的更深层次多步推理之间取得平衡。要在同一对话中将顶级规划模型与更快的执行模型配对，请选择 [Orchestrator](#orchestrator)。

## 选择模型

你可以从对话提示框下方的模型选择器菜单中选择要使用的推理模型：

† 随付费 Google AI Pro 套餐提供，或在符合条件的旗舰设备上试用时可用。要切换到付费 Google AI Pro 套餐，请[提交请求](https://one.google.com/support)。

‡ 在 [Gemini Enterprise](https://antigravity.google/docs/enterprise/#supported-models-in-gemini-enterprise) 中，Orchestrator 仅运行 Gemini 4 Carbon（High）作为规划模型、搭配 Gemini 4 Hydrogen（High）作为执行模型；自定义规划模型和执行模型选择仅在 Google AI Pro 和 Google AI Ultra 上提供。

置灰的模型仅供参考，需要付费的 Google AI Pro 或 Google AI Ultra 套餐。详情见[套餐](https://antigravity.google/docs/plans/)。

大多数可调节的 Gemini 模型提供 `Low`、`Medium`（默认）和 `High` 思考级别。**Gemini 4 Neon** 和 **Gemini 4 Hydrogen** 增加了第四个级别，在模型选择器中标记为 **`Extra`**，当任务需要最大推理深度时，它设置 **Extra High** 推理预算（在 [Antigravity CLI](https://antigravity.google/docs/cli/commands/effort) 中为 `xhigh`，例如 `--model gemini-4-neon-xhigh` 或 `--effort xhigh`）。

你选择的推理模型会在对话中的消息之间保持。如果你在智能体运行期间更改推理模型，它会继续使用先前选定的推理模型，直到完成该轮的步骤（或直到你取消当前执行）。

## 推理模型

作为核心推理模型，Antigravity 提供前沿领先模型。可用性取决于你的套餐：

| 模型 | 免费版与 Google AI Plus | Google AI Pro | Google AI Ultra | Enterprise |
| --- | --- | --- | --- | --- |
| ![](images/img-01-75f49e.png)[Gemini 4 Neon](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity) | ❌ | ✅† | ✅ | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 4 Carbon](https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity) | ❌ | ✅† | ✅ | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 4 Hydrogen](https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity) | ✅ | ✅ | ✅ | ✅ |
| [Orchestrator](https://antigravity.google/docs/models#orchestrator) | ❌ | ✅† | ✅ | ✅‡ |
| ![](images/img-01-75f49e.png)[Gemini 4 Argon](https://antigravity.google/blog/gemini-4-argon-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.8 Flash](https://antigravity.google/blog/gemini-3-8-flash-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.7 Flash](https://antigravity.google/blog/gemini-3-7-flash-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.6 Flash](https://antigravity.google/blog/gemini-3-6-flash-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](images/img-01-75f49e.png)[Gemini 3.1 Pro](https://antigravity.google/blog/gemini-3-1-pro-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](images/img-02-3765c5.svg)Claude Sonnet 5.5 (thinking)\*\* | ❌ | ✅\*\* | ✅ | ✅ |
| ![](images/img-02-3765c5.svg)Claude Opus 5.5 (thinking)\*\* | ❌ | ✅\*\* | ✅ | ✅ |

\*\* 仅在 Google AI Pro 非试用订阅上提供。要取消试用并切换到付费 Google AI Pro 套餐，请[提交请求](https://one.google.com/support)。

† 随付费 Google AI Pro 套餐提供，或在符合条件的旗舰设备上试用时可用。要切换到付费 Google AI Pro 套餐，请[提交请求](https://one.google.com/support)。

‡ 在 [Gemini Enterprise](https://antigravity.google/docs/enterprise/#supported-models-in-gemini-enterprise) 中，Orchestrator 仅运行 Gemini 4 Carbon（High）作为规划模型、搭配 Gemini 4 Hydrogen（High）作为执行模型；自定义规划模型和执行模型选择仅在 Google AI Pro 和 Google AI Ultra 上提供。

要详细了解推理模型的速率限制——包括付费 Google AI Pro 套餐与 Google AI Pro 试用之间的差异——请参阅[套餐页面](https://antigravity.google/docs/plans)。如果你在 Gemini Enterprise 中使用 Antigravity，见 [Gemini Enterprise 中支持的模型](https://antigravity.google/docs/enterprise#supported-models-in-gemini-enterprise)。

**Gemini 4 Hydrogen** 在所有套餐上可用，并且是免费版、Google AI Plus 和标准 Google AI Pro 试用账号的默认模型。**Gemini 4 Carbon** 包含在付费 Google AI Pro 套餐（以及带符合条件的旗舰设备的试用）、Google AI Ultra 和 Gemini Enterprise 的共享 Gemini 配额中。

### Gemini 4 Neon

**Gemini 4 Neon** 会出现在所有包含它的套餐的模型选择器顶部。如果你尚未选择模型，它是新对话的默认模型；如果你已经选择了一个模型，Antigravity 会保留你的选择。你可以随时切换到任何其他模型。

*   **思考级别**：`Low`、`Medium`（默认）、`High` 和 `Extra`。在 [Antigravity CLI](https://antigravity.google/docs/cli/commands/effort) 中，它们分别是 `low`、`medium`、`high` 和 `xhigh`（例如 `--model gemini-4-neon-xhigh`）。
*   **上下文窗口**：最高 512K token。
*   **可用性**：Google AI Ultra、Google AI Pro（付费套餐，或带符合条件的旗舰设备的试用）以及 [Gemini Enterprise](https://antigravity.google/docs/enterprise#supported-models-in-gemini-enterprise)。Gemini 4 Neon 在免费版和 Plus 套餐上不可用。
*   **Orchestrator**：在 Google AI Ultra 和 Google AI Pro 上，选择 [Orchestrator](#orchestrator) 可用 Gemini 4 Neon 进行规划，并将实现步骤交给更快的执行模型，也可以直接选择 Gemini 4 Neon 本身作为执行模型（在 Gemini Enterprise 中，Orchestrator 只会将 Gemini 4 Carbon 与 Gemini 4 Hydrogen 配对）。

## Orchestrator

**Orchestrator** 是 **Google AI Ultra**、**Google AI Pro**（付费套餐，或带符合条件的旗舰设备的试用）和 **[Gemini Enterprise](https://antigravity.google/docs/enterprise#supported-models-in-gemini-enterprise)** 上可用的一个模型选择器选项，它在单个对话中配对两个模型：一个更大的 **orchestrator（规划）模型**负责规划和审查工作，而一个更快的**执行模型**负责执行搜索、文件编辑、构建和测试。

在 **Google AI Ultra** 和 **Google AI Pro** 的 **Antigravity App** 中，你可以在 **Settings** > **Models** > **Orchestrator Settings** 下选择 orchestrator 和执行模型及其思考级别，或者在模型选择器中悬停在 **Orchestrator** 上，仅为当前对话覆盖规划模型：

| 角色 | 职责 | 支持的模型 |
| --- | --- | --- |
| **Orchestrator 模型**（规划模型） | 探索代码库、编写计划并审查进度 | [**Gemini 4 Neon**](#gemini-4-neon)（默认）、[**Gemini 4 Carbon**](https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity)、**Claude Opus 5.5** |
| **执行模型** | 搜索、编辑文件、运行构建和测试 | [**Gemini 4 Hydrogen**](https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity)（默认）、[**Gemini 4 Neon**](#gemini-4-neon)、**Claude Sonnet 5.5** |

可用模型和思考级别与你的套餐一致（参见[推理模型表](#reasoning-model)）。如果你将 **Gemini 4 Neon** 同时选为 orchestrator 和执行模型但使用不同思考级别（例如规划用 `High`、执行用 `Low`），Orchestrator 会像往常一样在它们之间交接；如果你将两者设为相同的思考级别，Antigravity 会直接运行该模型，而不单独交接。在 Google AI Ultra 和 Google AI Pro 的 **Antigravity CLI** 中，`/model` 提供单个 **Orchestrator** 行，你可以在其中选择 **Planner**（在 `v1.5.14+` 中，按 Tab 还可选择 **Executor** 及其 effort 级别）。

Gemini Enterprise

在 [Gemini Enterprise](https://antigravity.google/docs/enterprise#supported-models-in-gemini-enterprise) 中（以及使用 [Application Default Credentials](https://antigravity.google/docs/enterprise#application-default-credentials-adc) 时），**Orchestrator**（`gemini-pro-orchestrator`）仅运行 **Gemini 4 Carbon**（`High`）作为规划模型、搭配 **Gemini 4 Hydrogen**（`High`）作为执行模型，并且在你的账号同时可用这两个模型时会显示。规划模型侧滑子菜单、**Orchestrator Settings** 以及 `/model` 的 **Planner** 栏——包括 **Gemini 4 Neon** 和 **Claude** 选项——仅在 Google AI Ultra 和 Google AI Pro 上提供。

每个规划模型和执行模型也都可以作为独立选项在模型选择器中使用，具体取决于你的套餐。Orchestrator 会自动协调它们，因此你既能获得顶级规划质量，又能比单独运行规划模型更快完成并使用更少的 token。

Orchestrator 不是那种预先对提示词进行分类并将整个请求发送给单个模型的路由器。相反，两个模型会在同一任务内协作，并随着工作的展开来回交接控制权：

*   **orchestrator 模型负责规划。** 你发送的每条消息都会从一个只读规划阶段开始，规划模型在该阶段探索代码库、消除歧义并编写具体的实现计划，包括应触发重新规划的条件。如果你的消息是无需变更的问题、审查或解释，规划模型会直接回答；对于步骤已经确定的小型后续任务，它会立即交接一份简短计划。
*   **执行模型负责实际工作。** 计划就绪后，执行模型（例如 **Gemini 4 Hydrogen**）接管并进行搜索、应用文件编辑、编写代码、运行构建和测试，以及对照计划验证结果。
*   **遇到意外时控制权会交回。** 如果执行模型遇到障碍，例如验证步骤失败两次、接口行为与预期不同，或计划未敲定的设计选择，它会将控制权交回规划模型；规划模型检查对话状态、修正计划，再将执行交回执行模型。
*   **orchestrator 模型负责审查进度。** 在较长任务中，以及你在执行模型工作期间发送消息时，执行模型会向规划模型报告进度；规划模型对照计划检查已完成的工作，然后收尾已完成的任务、继续剩余步骤或更新计划。

这些交接会在单个响应内自动发生，因此你无需在规划和执行之间手动切换模型。要在单个模型上运行每个步骤，请直接在模型选择器中选择该模型。可用性取决于你的套餐；参见[推理模型表](#reasoning-model)。

### 选择 Orchestrator

### Antigravity App

1.  点击对话提示框下方的模型选择器。
    
2.  点击 **Orchestrator** 将其选中。在 Google AI Ultra 和 Google AI Pro 上，点击 **Orchestrator** 会使用你在 **Settings** > **Models** > **Orchestrator Settings** 中设置的当前活跃 **Orchestrator Model**（显示在 **Orchestrator** 旁边，例如 `Gemini 4 Neon Medium`），或者你可以悬停在 **Orchestrator** 上，仅为当前对话选择规划模型和思考级别。
    

在 Antigravity App 中选择 Orchestrator：打开提示框下方的模型选择器，悬停在 Orchestrator 上的 New 徽章上查看其摘要，打开 Orchestrator 子菜单为当前对话选择 Gemini 4 Carbon High 作为规划模型，然后输入任务。

要更改新的 Orchestrator 对话默认使用的 **Orchestrator Model** 和 **Executor Model**，请打开 **Settings** > **Models** 并更新 **Orchestrator Settings**：

![Antigravity App 中 Settings > Models 下的 Orchestrator Settings，显示默认的 Orchestrator Model 和 Executor Model 选择器。](images/img-03-fd2560.png)

与其他任何模型一样，Orchestrator 会在对话余下部分保持选中，直到你选择不同的模型。App 中的自定义 orchestrator 和执行模型选择适用于本地对话。

### Antigravity CLI

在 Antigravity CLI 中选择 Orchestrator：用 Tab 补全 /model，高亮 Orchestrator 行，在 Planner 栏上使用左右方向键选择 Carbon，按 Enter 确认，并检查 /effort 是否不适用于它。

你可以通过以下任意方式选择 Orchestrator：

*   **交互式选择器**：运行 `/model`，高亮 **Orchestrator**（在 Google AI Ultra 和 Google AI Pro 上，使用 ← / → 选择 **Planner**——在 `v1.5.14+` 中，按 Tab 还可选择 **Executor** 及其 effort 级别），然后按 Enter。你的选择会在会话之间保持。
    
*   **启动时**：在启动 CLI 或在[无头模式](https://antigravity.google/docs/cli/headless)下运行时传入模型名称或标识符（在 [Gemini Enterprise](https://antigravity.google/docs/enterprise#selecting-models-and-thinking-levels) 中使用 `--model gemini-pro-orchestrator`）：
    
    ```bash
    agy --model "Orchestrator (Neon)"
    agy -p "Add input validation to the signup form and run the tests." --model "Orchestrator (Carbon)"
    ```
    

运行 `agy models` 可列出你的账号可用的所有模型标识符。由于 Orchestrator 的规划模型和执行模型的 effort 级别是在 `/model` 内配置的，独立的 `--effort` 和 `/effort` 不适用于它；在选中 Orchestrator 时运行 `/effort` 会报告其 effort 不可调整，例如 `Effort isn't adjustable for Orchestrator (Carbon).`。

### 何时使用 Orchestrator

*   **Orchestrator（推荐的默认选择）**：大多数日常开发任务，例如功能开发、缺陷修复、重构和多文件调试，你希望由顶级规划模型（如 Gemini 4 Neon、Gemini 4 Carbon 或 Claude Opus 5.5）规划并审查工作，同时由执行模型（默认 Gemini 4 Hydrogen，或 Gemini 4 Neon 或 Claude Sonnet 5.5）执行实现步骤。
*   **Gemini 4 Neon 或 Gemini 4 Carbon**：每个中间步骤都需要在单个模型上达到最大推理深度的工作，例如从头设计复杂的分布式系统、理清微妙的并发竞态条件，或执行多仓库迁移。
*   **Gemini 4 Hydrogen**：快速、日常的编码和维护任务，不需要单独的规划阶段，例如包升级、代码去重、搭建样板脚手架、为定义明确的函数编写单元测试、更新文档或生成快速脚本。

Orchestrator 在对话中只保持一个智能体，并在每一轮内的规划和执行之间交接。要让多个智能体并行工作或相互检查工作，请使用[子智能体](https://antigravity.google/docs/subagents)、[Swarm](https://antigravity.google/docs/swarm)、[Boost](https://antigravity.google/docs/boost) 或 [Teamwork](https://antigravity.google/docs/teamwork)。

## 自带 Gemini API key

如果你在桌面版 **Antigravity App**（`v2.38.0+`）中使用个人 Google 账号登录，你可以添加自己的来自 [Google AI Studio](https://aistudio.google.com/apikey) 的 Gemini API key，直接通过 Gemini Developer API 运行 Gemini 模型。当你希望本地对话的模型用量直接计入你的 Gemini API 账号，而不是从 Antigravity 套餐配额中扣除时，请使用此选项。

可用性

**Settings** > **Models** 中的个人 Gemini API key 仅适用于桌面版 **Antigravity App**（`v2.38.0+`）中的**个人 Google 账号**。不适用于 Google Workspace、[Gemini Enterprise](https://antigravity.google/docs/enterprise)、[Pay As You Go](https://antigravity.google/docs/pay-as-you-go) 或受管理的企业账号。要在终端中使用 Gemini API key，请参阅[在 Antigravity CLI 中使用 Gemini API key](https://antigravity.google/docs/install?tab=cli#using-a-gemini-api-key)。

### 在 Antigravity App 中配置 Gemini API key

要添加个人 Gemini API key，请执行以下操作：

1.  在 [Google AI Studio](https://aistudio.google.com/apikey) 中创建一个 Gemini API key。
2.  使用你的个人 Google 账号登录桌面版 **Antigravity App**（`v2.38.0+`）。
3.  打开 **Settings** > **Models**，找到 **Model Quota** 上方的 **API Keys** 部分。
4.  将密钥粘贴到 **Gemini API Key** 字段中，然后按 Enter 或点击字段外以自动保存。按 Esc 放弃未保存的草稿。
5.  点击 **Inactive — Relaunch to apply** 提示旁边的 **Relaunch**（或手动重启 Antigravity App）。重新启动后，状态会变为 **Active**。

![Antigravity App 中 Settings > Models 下的 API Keys 部分，显示模型配额卡片上方有一个已激活的掩码 Gemini API key。](images/img-04-af9d53.png)

当你的密钥处于活跃状态时，本地对话中的模型选择器会显示 **Using your Gemini API key**，并带有一个返回 **Settings** > **Models** > **API Keys** 的 **Manage API Key** 快捷方式：

![个人 Gemini API key 活跃时 Antigravity App 的模型选择器菜单，列出 Gemini 模型，并带有 Using your Gemini API key 提示和 Manage API Key 快捷方式。](images/img-05-d09951.png)

*   **替换已保存的密钥**：将新密钥粘贴到 **Gemini API Key**，按 Enter（或点击字段外），然后点击 **Using previous key — Relaunch to update** 旁边的 **Relaunch**。
*   **切换回 Antigravity 套餐配额**：没有启用/禁用开关，也没有按对话切换的开关。点击 **Gemini API Key** 字段中的 **Delete key**（垃圾桶）图标，然后点击 **Key still active — Relaunch to stop** 旁边的 **Relaunch**。之后若要再次使用 API key，请重新粘贴并保存，然后重新启动。

### 哪些功能使用 API key，哪些使用 Antigravity 套餐

当 **Antigravity App** 中的个人 Gemini API key 处于活跃状态时，你仍保持登录到 Google 账号；对于受支持的本地功能，**你的 API key 始终优先于你的 Antigravity 套餐**。Antigravity 不会先消耗你的套餐配额，也不会在 API key 触发速率限制、配额耗尽或返回认证错误时自动回退到你的套餐——请求会失败，直到你修复或替换密钥，或者删除密钥并重新启动。

只有本地模型推理和提交信息生成通过你的 API key 路由；其他功能继续使用你的 Antigravity 套餐：

| 功能 | API key 活跃时的计费与路由 |
| --- | --- |
| **本地对话（智能体模型）** | 你的个人 Gemini API key（Gemini Developer API 定价） |
| **提交信息生成** | 你的个人 Gemini API key（Gemini Developer API 定价） |
| **云端（远程）对话** | 你的 Antigravity 套餐配额和完整套餐模型列表 |
| **语音模式、听写和其他非模型功能** | 你的 Antigravity 套餐配额 |

### 密钥存储

你的 Gemini API key 存储在本地计算机上。完整密钥在 Settings 中是只写的——保存后，输入框仅显示一个显示最后两个字符的掩码占位符：

*   **macOS 和 Windows**：存储在操作系统的凭据管理器或钥匙串中，服务名为 `antigravity.byok`。
*   **Linux**：存储在 `~/.config/antigravity/byok-secrets.json`（位于你的用户配置目录内）的 `0600`（所有者读/写）文件中。

### 限制

在 **Antigravity App** 中使用个人 Gemini API key 时，请注意以下限制：

*   **仅限个人 Google 账号**：不支持 Google Workspace、[Gemini Enterprise](https://antigravity.google/docs/enterprise)、[Pay As You Go](https://antigravity.google/docs/pay-as-you-go) 或企业管理的账号。组织应改用 Google Cloud 上的 Gemini Enterprise 或 Pay As You Go。
*   **仅限桌面版 Antigravity App（`v2.38.0+`）**：**API Keys** 设置在 Antigravity Web、Android、IDE 扩展或 CLI 启动的 web 会话中不可用。CLI 用法请按[使用 Gemini API key](https://antigravity.google/docs/install?tab=cli#using-a-gemini-api-key) 所述设置 `modelProvider` 和 `GEMINI_API_KEY`。
*   **需要保持登录**：与 Antigravity CLI 不同，Antigravity App 要求你保持登录个人 Google 账号，以便账号设置、云端对话和非模型功能继续工作。
*   **本地对话仅可使用 Gemini 模型**：当你的密钥活跃时，本地对话只能使用 Gemini Developer API 上可用的 Gemini 模型。第三方合作方模型（例如 Claude 和 OpenAI 模型）在本地对话中不可用，直到你删除密钥并重新启动。
*   **仅限本地对话**：[远程（云端）智能体](https://antigravity.google/docs/remote-agents)始终使用你的 Antigravity 套餐配额和套餐模型目录，而不是你的个人 API key。
*   **无开关或自动回退**：保存密钥后会在下次启动时启用——没有可在不删除密钥的情况下暂停已保存密钥的开关，没有按对话切换的开关，并且在密钥触发配额或速率限制或认证失败时也不会自动回退到 Antigravity 套餐配额。要切换回套餐，请删除密钥并重新启动；要再次使用密钥，请重新输入并重新启动。
*   **需要重新启动**：保存、替换或删除密钥只有在重新启动 Antigravity App 后才会生效（路由在启动时锁定）。
*   **无法通过 Remote Control 管理**：在 [Remote Control](https://antigravity.google/docs/remote-control) 上，查看 API key 状态以及保存或删除密钥会被阻止。
*   **机器级存储**：保存的密钥按操作系统用户登录存储，而不是按 Google 账号存储，但仅在你使用符合条件的个人 Google 账号登录时才会激活。
*   **App 中不支持自定义端点 URL**：Antigravity App 直接向公共 Gemini Developer API 发送请求。自定义 Gemini 兼容基础 URL（`GOOGLE_GEMINI_BASE_URL`）仅在 [Antigravity CLI](https://antigravity.google/docs/install?tab=cli#point-the-cli-to-a-custom-endpoint) 中受支持。
*   **使用时才校验**：保存时不会测试密钥。如果密钥无效、被撤销或不具备某个模型的访问权限，当你发送消息时请求会失败。请在 [Google AI Studio](https://aistudio.google.com/apikey) 中检查密钥，或在 **Settings** > **Models** > **API Keys** 下替换或删除它。

## 其他模型

Antigravity 在技术栈的各个部分还使用其他模型，这些模型不可自定义：

*   **[Nano Banana 2](https://antigravity.google/blog/nano-banana-pro)**：当智能体生成 UI 模型图、生成用于填充网页或应用的图像、创建系统或架构图，或执行其他生成式图像任务时，由生成式图像工具使用。
