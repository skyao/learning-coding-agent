---
title: "Codex 文档：模型"
linkTitle: "模型"
date: 2026-12-04
originalTitle: "Models"
sourceUrl: "https://learn.chatgpt.com/docs/models"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 开放与价格]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：加入 GPT-6.3 Astra（Codex 可用 `codex -m gpt-6.3-astra`）、Persistent mode 与 Ultra 使用子 agent 的说明，并把桌面应用的 Work/Codex 选择改述为 ChatGPT 统一界面与 Instant 默认；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面把 GPT-6.3 Astra 列为推荐模型，面向代码、应用和研究中的高难度端到端工作，在 Codex 的 App 和 CLI 可用，默认上下文为 272,000 tokens；GPT-6.2 Sol 用于日常工作，默认上下文 500,000 tokens。在 Codex 中 **Ultra** 模式用 subagents 并行处理任务，使用 GPT-6.3 Astra 时可开启 Persistent mode 让 Codex 自行跨多个阶段工作。ChatGPT 中补充 **Instant** 快速回复、移动滑块可在跨模型范围内切换模型或推理强度，并举例 GPT-6.3 Astra 在 Pro 账户提供 Light、Medium、Pro，在 Plus 提供 Light、Medium。页面还列出 GPT-6.2 Astra、GPT-6 Astra、GPT-6.1 Sol、GPT-6.1 Terra 和 GPT-6 Luna，并称 GPT-6.3 Astra 或 GPT-6.2 Sol 可在 Codex 中通过 `model_context_window` 将上下文最高提升到 872,000 tokens。退役信息仍包括 GPT-5.6 Sol/Terra 于 2026-12-02 从模型选择器移除、2026-12-23 自动切换为 GPT-6.2 Sol/GPT-6.1 Terra，以及 GPT-5.5、GPT-5.4、GPT-5.4-mini、GPT-5.3-Codex-Spark 的退役时间。

**保留理由**：更新了 GPT-6.3 Astra、Instant、Persistent mode 的官方模型页描述及上下文配置上限，并保留各代模型退役时间线的记录。

---

模型

选择模型是为了在你的任务中找到速度、成本和能力之间的恰当平衡。
有时你需要一份快速的初稿。其他时候，复杂的问题需要更细致的推理。
本指南介绍我们最新的模型，展示每个模型擅长的场景，并帮助你为
你的工作找到切入点。

查看 [GPT-5.6 Sol 与
  Terra](#gpt-56-sol-and-terra-retirement) 以及 [GPT-5.5](#gpt-55-retirement) 的替代模型。

<ContentModeSwitch group="codex-surface" id="app">

## 选择模型

在桌面应用中，选择 **ChatGPT** 并打开消息框中的模型控件。
移动滑块以调整 ChatGPT 花在推理上的时间。

> 插图：桌面 ChatGPT 输入框的思考强度滑块，同时显示模型和强度。

如果你在桌面应用中使用 **Codex**，打开输入框下方的模型与推理控件。
如果看到 Power 滑块，打开 **Advanced** 以选择具体的模型或推理强度。

在 Codex 中，**Ultra** 模式使用[子 agent](https://learn.chatgpt.com/docs/agent-configuration/subagents)
并行处理任务的各个部分。使用 GPT-6.3 Astra 时，当你希望 Codex
自行完成一项任务的多个阶段，请使用[Persistent 模式](https://learn.chatgpt.com/docs/long-running-work?surface=app#app-use-persistent-mode)。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

## 选择模型

在网页版中，打开消息框中的模型或推理控件。

> 插图：网页 ChatGPT 输入框的思考强度滑块，左侧为快速回复，右侧为更高的强度。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

## 选择模型

GPT-6.1 Terra 需要 Codex CLI 0.159.0 或更高版本。要使用它，请运行
`codex -m gpt-6.1-terra`。

在交互式 CLI 会话中，使用 `/model` 切换模型或调整
推理强度。如果 GPT-6.3 Astra 出现在列表中，你可以用 `codex -m gpt-6.3-astra` 启动会话。
要用 Sol 启动 Codex，请使用 `--model` 或其别名 `-m`：

```bash
codex --model gpt-6.2-sol
```

同样的选项也适用于非交互式运行。例如：

```bash
codex exec -m gpt-6.2-sol "Review the current changes"
```

**推理强度（Reasoning effort）** 指导模型在思考你的请求上投入多少工作。
更高的强度可以改善复杂任务的结果，但耗时更长并消耗更多 token。
从默认强度开始，当任务需要更深入的规划或分析时再提高它。

**Ultra** 模式超越了单 agent 运行。它使用
[子 agent](https://learn.chatgpt.com/docs/agent-configuration/subagents)来加速复杂工作，
适用于可以拆分给多个子 agent 的较大任务。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

  

## 选择模型

使用输入框下方的模型切换器选择可用的模型和
推理强度。

**推理强度** 指导模型在思考你的请求上投入多少工作。
更高的强度可以改善复杂任务的结果，但耗时更长并消耗更多 token。
从默认强度开始，当任务需要更深入的规划或分析时再提高它。

**Ultra** 模式超越了单 agent 运行。它使用
[子 agent](https://learn.chatgpt.com/docs/agent-configuration/subagents)来加速复杂工作，
适用于可以拆分给多个子 agent 的较大任务。

  

  <CodexModelSwitcher client:visible forceDark className="lg:mt-7" />

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

使用 **Instant** 获得快速回复。对于更复杂的请求，ChatGPT 可能会使用更高的推理强度。
你也可以在发送前选择设置。

选择了模型范围时，移动滑块既会改变强度，也可能会改变模型。
如果你希望固定使用某一个模型，在
选择器中打开模型名称并选择一个可用的模型。滑块随后会显示该
模型支持的强度。回到模型范围即可再次跨模型选择。

该示例展示了一个 Pro 账户在 GPT-6.3 Astra 下可用的 **Light**、**Medium** 和 **Pro**。
在 Plus 上，Astra 的选项是 **Light** 和 **Medium**。
你看到的模型和设置取决于你的套餐、工作区和发布范围。
你可以在发送后续消息之前再次调整强度。

</ContentModeSwitch>

<a id="recommended-models"></a>
<a id="other-models"></a>
<a id="deprecated-codex-models"></a>
<a id="configure-your-default-local-model"></a>
<a id="choose-a-model-for-cloud-tasks"></a>

<ContentModeSwitch group="codex-surface" ids="app,web,cli,ide">

## 推荐模型

如果 [GPT-6.3 Astra](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra) 出现在你的模型选择器中，
在代码、应用或研究中的高难度工作上选择它。在 Codex 中，可以试试用
Astra 追踪跨服务的 bug、修复它并测试改动。

日常编码、写作以及跨多个来源的工作选择 GPT-6.2 Sol。
GPT-6.1 Terra 是用于写作、视觉理解和
计算机使用的快速、高效之选。Luna 适合专注、可重复的任务。

关于模型可用性的更多信息，请参阅帮助中心的 [ChatGPT 中的模型](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt)。

<a id="app-compare-models"></a>

<ModelDetails
  client:load
  name="GPT-6.3 Astra"
  slug="gpt-6.3-astra"
  imageLabel="GPT-6.3 Astra"
  wallpaperUrl="/images/api/models/gpt-6.3-astra-block.webp"
  description="从模型稿构建一个屏幕、细化动画以匹配故事板，或对照数据检查一项研究的假设。"
  data={{
    features: [
      { title: "ChatGPT", value: "Web、移动端和桌面端" },
      { title: "Codex", value: "App 和 CLI" },
      { title: "Codex 中的默认上下文", value: "272,000 tokens" },
    ],
  }}
/>

<ModelDetails
  client:load
  name="GPT-6.2 Sol"
  slug="gpt-6.2-sol"
  imageLabel="GPT-6.2 Sol"
  wallpaperUrl="/images/api/models/gpt-6.2-sol-block.webp"
  description="使用 GPT-6.2 Sol 处理日常任务，例如编辑代码、起草报告，或把项目笔记变成计划。"
  data={{
    features: [
      { title: "ChatGPT", value: "Web、移动端和桌面端" },
      { title: "Codex", value: "App 和 CLI" },
      { title: "Codex 中的默认上下文", value: "500,000 tokens" },
    ],
  }}
/>

</ContentModeSwitch>

<a id="gpt-61-sol"></a>
<a id="gpt-6.1-sol"></a>

<ContentModeSwitch group="codex-surface" ids="app,web,cli,ide">

### 其他模型

<ModelDetails
  client:load
  name="GPT-6.2 Astra"
  slug="gpt-6.2-astra"
  imageLabel="GPT-6.2 Astra"
  wallpaperUrl="/images/api/models/gpt-6.2-astra-block.webp"
  description="面向复杂编码和研究任务的早期 Astra 模型。"
  data={{
    features: [
      { title: "ChatGPT", value: "Web、移动端和桌面端" },
      { title: "Codex", value: "App 和 CLI" },
      { title: "Codex 中的默认上下文", value: "272,000 tokens" },
    ],
  }}
/>

<ModelDetails
  client:load
  name="gpt-6-astra"
  slug="gpt-6-astra"
  imageLabel="GPT-6 Astra"
  wallpaperUrl="/images/api/models/gpt-6-astra-texture.webp"
  description="结合推理与计算机使用，应对代码、应用和研究中的复杂工作。"
  data={{
    features: [
      {
        title: "能力",
        value: "",
        icons: [
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
        ],
      },
      {
        title: "速度",
        value: "",
        icons: ["openai.Flash", "openai.Flash"],
      },
      { title: "ChatGPT 桌面应用", value: true },
      { title: "ChatGPT 网页版", value: true },
      { title: "Codex CLI", value: true },
      { title: "Codex IDE 扩展", value: true },
      { title: "ChatGPT Credits", value: true },
      { title: "API 访问", value: true },
    ],
  }}
/>

<ModelDetails
  client:load
  name="gpt-6.1-sol"
  slug="gpt-6.1-sol"
  imageLabel="GPT-6.1 Sol"
  wallpaperUrl="/images/api/models/gpt-6.1-sol-texture.webp"
  description="较早的 Sol 模型，在 Codex 和 ChatGPT 中的默认上下文窗口为 500,000 tokens。"
  data={{
    features: [
      {
        title: "能力",
        value: "",
        icons: [
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
        ],
      },
      {
        title: "速度",
        value: "",
        icons: ["openai.Flash", "openai.Flash", "openai.Flash"],
      },
      { title: "桌面应用中的 ChatGPT 和 Codex", value: true },
      { title: "网页版 ChatGPT", value: true },
      { title: "Codex CLI", value: true },
      { title: "Codex IDE 扩展", value: true },
      { title: "ChatGPT Credits", value: true },
      { title: "API 访问", value: true },
    ],
  }}
/>

<a
  id="gpt-61-terra"
  data-codex-legacy-anchor
  className="block scroll-mt-24"
></a>

<ModelDetails
  client:load
  name="gpt-6.1-terra"
  slug="gpt-6.1-terra"
  imageLabel="GPT-6.1 Terra"
  wallpaperUrl="/images/api/models/gpt-6.1-terra-block.webp"
  description="用于清晰写作、视觉理解和计算机使用的快速、高效模型。试用它起草提案、解读图表，或处理应用中的信息。"
  data={{
    features: [
      {
        title: "能力",
        value: "",
        icons: [
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
        ],
      },
      {
        title: "速度",
        value: "",
        icons: ["openai.Flash", "openai.Flash", "openai.Flash", "openai.Flash"],
      },
      { title: "桌面应用中的 ChatGPT 和 Codex", value: true },
      { title: "网页版 ChatGPT", value: true },
      { title: "Codex CLI", value: true },
      { title: "ChatGPT Credits", value: true },
      { title: "API 访问", value: true },
    ],
  }}
/>

<ModelDetails
  client:load
  name="gpt-6-luna"
  slug="gpt-6-luna"
  imageLabel="6 Luna"
  wallpaperUrl="/images/api/models/gpt-5.6-luna.webp"
  description="我们最高效的模型，适合专注、大批量任务，包括摘要、提取和专注编码。"
  data={{
    features: [
      {
        title: "能力",
        value: "",
        icons: [
          "openai.SparklesFilled",
          "openai.SparklesFilled",
          "openai.SparklesFilled",
        ],
      },
      {
        title: "速度",
        value: "",
        icons: ["openai.Flash", "openai.Flash", "openai.Flash", "openai.Flash"],
      },
      { title: "桌面应用中的 ChatGPT 和 Codex", value: true },
      { title: "网页版 ChatGPT", value: true },
      { title: "Codex CLI", value: true },
      { title: "Codex IDE 扩展", value: true },
      { title: "ChatGPT Credits", value: true },
      { title: "API 访问", value: true },
    ],
  }}
/>

</ContentModeSwitch>

要在 Codex 中增大 GPT-6.3 Astra 或 GPT-6.2 Sol 的上下文窗口，
请在
[`config.toml`](https://learn.chatgpt.com/docs/config-file/config-advanced#model-reasoning-verbosity-and-limits) 中设置 `model_context_window`。
该设置对两个模型都支持最高 872,000 tokens。

在帮助中心查看[支持的套餐和客户端](https://learn.chatgpt.com/docs/pricing#feature-availability)、
[credit 费率](https://learn.chatgpt.com/docs/pricing#token-rates)，以及 [ChatGPT 与 Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)。

<ContentModeSwitch group="codex-surface" ids="app,web,cli,ide">

<a id="choosing-sol-terra-and-luna"></a>

<a id="choosing-astra-sol-and-luna"></a>
<a id="app-choosing-astra-sol-and-luna"></a>
<a id="web-choosing-astra-sol-and-luna"></a>
<a id="cli-choosing-astra-sol-and-luna"></a>
<a id="ide-choosing-astra-sol-and-luna"></a>

## 选择模型

从一个你熟悉的任务开始，把结果与你的需求进行比较。
考虑你愿意等待多久、该任务需要多少用量，
以及涉及的细节或判断程度。你可以随着
工作的变化更换模型。

### 各模型擅长的场景

- **GPT-6.3 Astra，用于最困难的端到端工作。** 对于需要跨代码、
  应用或研究持续推理的任务，选择 Astra。给它定义有用结果的来源、约束和检查。
- **GPT-6.2 Sol，用于日常工作。** 选择 Sol 来编辑代码、起草文档，
  或把多个来源整理成计划。
- **GPT-6.1 Terra，用于日常写作和视觉工作。** 选择 Terra 进行清晰的
  沟通、解读图像和屏幕，并在受支持的应用中完成任务。可以试用它起草提案、
  审阅视觉材料，或从源文档填写表单。
- **Luna，用于清晰、可重复的任务。** 当你清楚好的结果是什么样时，
  选择 Luna 完成具体的大批量任务，例如提取、
  分类、转换和结构化摘要。

### 试试示例

把这些提示词用在你的材料上，并告诉 ChatGPT 有用的结果应包含哪些内容。

| 模型         | 任务                                           | 示例提示词                                                                                                                                                                        |
| ------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GPT-6.3 Astra | 梳理一个复杂决策。               | 「把这些三份供应商提案与我们的需求进行对比。推荐一个选项，引用证据，并解释哪些假设可能会改变你的推荐。」              |
| GPT-6.2 Sol   | 把多个来源整理成一份工作文档。 | 「使用这份项目简介、会议记录和时间线起草实施计划。识别依赖关系，标出冲突的细节，并列出我们仍需做出的决定。」 |
| GPT-6.1 Terra | 理解视觉信息。              | 「审阅这些仪表盘截图并总结主要变化。参考图表标签和数值，并标出任何你无法确定辨认的内容。」                              |
| Luna          | 把信息整理成一致的格式。 | 「把这些会议记录整理成一张包含行动项、负责人和截止日期的表格。任何缺失的负责人或日期标记为未指定。」                                                        |

对照你的源材料检查结果，尤其是名称、数字
以及来自图片的细节。对于网站或桌面应用中的任务，先检查
[浏览器使用](https://learn.chatgpt.com/docs/browser)和[计算机使用](https://learn.chatgpt.com/docs/computer-use)的设置
要求。

### 选择推理强度

例如，你可能用较低的强度重写一封简短的邮件，用较高的
强度比较几份需求相互竞争的提案。

对于 GPT-6.3 Astra，试用 **Light**（配置中为 `low`）进行快速的初轮尝试。
要在相同强度下更快地生成 token，请从 Standard 切换到
[Fast 模式](https://learn.chatgpt.com/docs/agent-configuration/speed#fast-mode)。

对于 GPT-6.2 Sol，从你的客户端选择的强度开始，并根据
任务调整。对于 Luna，从 **High** 开始。对于 GPT-6
Astra，从 **Light**（配置中为 `low`）开始。为需要
更多规划、分析或检查的任务提高强度。

- ChatGPT 桌面应用、网页版 ChatGPT 和 IDE 扩展中的 **Light**，或
  CLI 中的 **Low**，适合快速、范围明确的任务。
- **Medium** 为需要更多规划的任务平衡速度和深度。
- **High** 和 **Extra High** 适合包含多个步骤、来源
  或权衡的困难工作。

  [在我们的模型选择指南中了解更多](https://learn.chatgpt.com/docs/model-selection#how-to-think-about-models-and-reasoning-effort)

### 了解何时使用 Max 或 Ultra

**Max** 让所选模型有更多时间对单个任务进行推理。把
它用于最困难的问题，此时深度比速度或用量更重要。如果你在使用 Codex 且桌面应用中看不到 Max，请检查你的应用设置。

**Ultra** 使用[子 agent](https://learn.chatgpt.com/docs/agent-configuration/subagents)并行处理
复杂任务的不同部分。当你能把工作
拆分成有意义的部分时选择它。大多数任务不需要 Max 或 Ultra。

GPT-6 Luna 支持最高 **Max** 的推理强度，但不支持 **Ultra**。

在 CLI 中，使用 `/model`，选择一个模型，然后选择 **More reasoning…**
查看其支持的 Max 或 Ultra 选项。

在 Codex 中，如果你的模型支持 Ultra 但它没有出现在桌面应用的模型
滑块中，请前往 **Settings** > **Configuration**，然后开启
**Ultra in model picker slider**。

</ContentModeSwitch>

## GPT-5.6 Sol 与 Terra 退役

2026 年 12 月 2 日，Codex 从大多数用户的
模型选择器中移除了 GPT-5.6 Sol 和 GPT-5.6 Terra。从 12 月 23 日开始，Codex 将在
你下次在受影响的对话中发送消息时自动切换模型。

- GPT-5.6 Sol → **GPT-6.2 Sol**
- GPT-5.6 Terra → **GPT-6.1 Terra**

[模型发布说明](https://help.openai.com/en/articles/9624314-model-release-notes)列出了 Daybreak Blue 以及使用 UAE 推理驻留的工作区的例外情况。

## GPT-5.5 退役

2026 年 10 月 14 日太平洋夏令时间中午（19:00 UTC），GPT-5.5 从
面向使用 ChatGPT 登录用户的 Codex 退役。OpenAI API 以及使用 API key
认证的 Codex 会话不受影响。

对于使用 ChatGPT 登录的 Codex，选择可用的替代模型：

- 在 Plus、Pro、Business、Enterprise 和 Edu 套餐中，当有可用选项时选择 **GPT-6.2 Sol**
  （`gpt-6.2-sol`）。
- 在 Free 和 Go 套餐中，当有可用选项时在桌面应用中选择 **GPT-6 Luna**（`gpt-6-luna`）。

替换工作区默认值、已保存的模型设置、托管配置、自定义 agent、计划任务
以及选择模型的脚本中的 `gpt-5.5`。

关于管理员指南，请参阅[工作区模型可用性](https://learn.chatgpt.com/docs/enterprise/workspace-model-availability#prepare-for-the-gpt-55-retirement)。

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 其他模型

使用 API key 认证时，模型可用性取决于你的 API 组织和项目。
GPT-5.5 仍可通过 OpenAI API 以及在
使用 API key 认证的 Codex 会话中使用。请参阅 [API 模型目录](https://developers.openai.com/api/docs/models)。

对于自定义模型提供方或网关，请使用兼容的 Responses API 端点。
配置请参阅[自定义模型提供方](https://learn.chatgpt.com/docs/config-file/config-advanced#custom-model-providers)，
流式传输、工具和对话要求请参阅[网关兼容性](https://learn.chatgpt.com/docs/enterprise/gateway-compatibility)。
当前 Codex 版本不支持 `wire_api = "chat"` 或仅支持 Chat Completions 的端点。

## 已弃用的 Codex 模型

GPT-5.3-Codex-Spark 于 2026 年 9 月 14 日退役，不再
在 ChatGPT 桌面应用、Codex CLI 或 IDE 扩展中可用。将选择 `gpt-5.3-codex-spark` 的已保存
配置、自定义 agent 和脚本更新为使用[可用模型](https://learn.chatgpt.com/docs/models#recommended-models)。请参阅
[Spark 退役通知](https://learn.chatgpt.com/docs/changelog#codex-2026-09-14-codex-spark-deprecation)。

GPT-5.5 于 2026 年 10 月 14 日太平洋夏令时间中午
（19:00 UTC）从使用 ChatGPT 登录的 Codex 退役。将 `gpt-5.5` 替换为你的账户和
客户端可用的模型。使用 API key 的会话不受影响。具体套餐的
替代模型和迁移清单请参阅
[GPT-5.5 退役](https://learn.chatgpt.com/docs/models#gpt-55-retirement)。

`gpt-5.4` 和 `gpt-5.4-mini` 模型于 2026 年 8 月 31 日从
使用 ChatGPT 登录的 Codex 退役。在你的套餐和客户端可用时，将 `gpt-5.4` 替换为 `gpt-6-sol`，
将 `gpt-5.4-mini` 替换为 `gpt-6-luna`。
在 Enterprise 和 Edu 中，管理员必须先启用 Luna。将工作区
默认值、已保存的模型设置、托管配置、自定义 agent 和
计划任务更新为可用的替代模型。

当你使用 ChatGPT 登录时，`gpt-5.2` 和 `gpt-5.3-codex` 模型在 Codex 中已经弃用。
更新仍在引用这些模型的脚本、配置文件和
`codex exec --model` 命令。

OpenAI API 以及使用你自己的 API key 认证的 Codex 不受
GPT-5.4 退役影响。关于当前的 API 模型可用性，请参阅
[API 模型页面](https://developers.openai.com/api/docs/models)。

## 配置你的默认本地模型

ChatGPT 桌面应用、Codex CLI 和 IDE 扩展使用相同的 `config.toml`
[配置文件](https://learn.chatgpt.com/docs/config-file/config-basic)。要指定模型，请在
配置文件中添加 `model` 条目。如果你不指定模型，
ChatGPT 桌面应用、Codex CLI 或 IDE 扩展会使用推荐的模型。
此示例在应用或 CLI 中选择 GPT-6.2 Sol。如果你把该文件与
IDE 扩展一起使用，请选择一个在你使用的每个客户端中都可用的模型。

```toml
model = "gpt-6.2-sol"
```

</ContentModeSwitch>
