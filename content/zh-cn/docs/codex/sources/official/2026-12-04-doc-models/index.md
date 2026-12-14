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
collectedAt: 2026-12-04
tags: [模型, 开放与价格]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面按桌面应用、网页、CLI、IDE 说明如何选择模型和推理强度，Ultra 模式使用子 agent 并行处理复杂任务，Max 则给单任务更多推理时间。推荐模型为 GPT-6.2 Astra（面向复杂项目，Codex 默认上下文 272,000 tokens）、GPT-6.2 Sol（日常任务，默认 500,000 tokens）、GPT-6.1 Terra 和 Luna，两款 GPT-6.2 模型最高支持 100 万 tokens 上下文，可通过 `model_context_window` 配置。页面记录了退役时间线：GPT-5.3-Codex-Spark 于 2026-09-14 退役，gpt-5.4 与 gpt-5.4-mini 于 2026-08-31 退役，GPT-5.5 于 2026-10-14 退役，GPT-5.6 Sol 与 Terra 于 2026-12-02 从模型选择器移除、12 月 23 日起自动切换。还说明在 `config.toml` 用 `model` 设置默认模型，以及自定义模型提供方须兼容 Responses API。

**保留理由**：2026-12 时点 Codex 可用模型、默认上下文窗口和各代模型退役日期的官方一手记录。

---

Models

选择模型，是在速度、成本和能力之间为你的任务找到合适的平衡。有时你需要一份快速的初稿，有时复杂的问题需要更细致的推理。本指南介绍我们最新的模型，说明每个模型擅长什么，并帮你为手头的工作找到一个起点。

关于 [GPT-5.6 Sol 与 Terra](#gpt-56-sol-and-terra-retirement) 和 [GPT-5.5](#gpt-55-retirement) 的替代模型，见对应章节。

<ContentModeSwitch group="codex-surface" id="app">

  

## 选择模型

在 ChatGPT 桌面应用的 Work 或 Codex 中，使用输入框下方的模型与推理控件选择可用模型，并调整其推理强度。如果看到 Power 滑块，打开 **高级（Advanced）** 选择具体模型，例如 GPT-6.2 Astra。

**推理强度（Reasoning effort）** 决定模型在思考你的请求上投入多少工作。更高的强度可以改善复杂任务的结果，但耗时更长、消耗的 token 更多。先从默认强度开始，任务需要更深入的规划或分析时再提高。

**Ultra** 模式超出单 agent 运行的范围。它使用[子 agent（subagents）](https://learn.chatgpt.com/docs/agent-configuration/subagents)来加速复杂工作，适合可以拆分给多个子 agent 的较大任务。

  

  <CodexModelSwitcher client:visible surface="work" className="lg:mt-7" />

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

  

## 选择模型

这些建议适用于网页上的 **ChatGPT Work**。使用输入框下方的模型与推理控件选择可用模型，并调整其推理强度。

**推理强度** 决定模型在思考你的请求上投入多少工作。更高的强度可以改善复杂任务的结果，但耗时更长、消耗的 token 更多。先从默认强度开始，任务需要更深入的规划或分析时再提高。

**Ultra** 模式超出单 agent 运行的范围。它使用[子 agent](https://learn.chatgpt.com/docs/agent-configuration/subagents)来加速复杂工作，适合可以拆分给多个子 agent 的较大任务。

  

  <CodexModelSwitcher client:visible surface="work" className="lg:mt-7" />

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

## 选择模型

GPT-6.1 Terra 需要 Codex CLI 0.159.0 或更高版本。要使用它，运行 `codex -m gpt-6.1-terra`。

在交互式 CLI 会话中，使用 `/model` 切换模型或调整推理强度。要用 Sol 启动 Codex，使用 `--model` 或其别名 `-m`：

```bash
codex --model gpt-6.2-sol
```

同一选项在非交互式运行中也可用。例如：

```bash
codex exec -m gpt-6.2-sol "Review the current changes"
```

**推理强度** 决定模型在思考你的请求上投入多少工作。更高的强度可以改善复杂任务的结果，但耗时更长、消耗的 token 更多。先从默认强度开始，任务需要更深入的规划或分析时再提高。

**Ultra** 模式超出单 agent 运行的范围。它使用[子 agent](https://learn.chatgpt.com/docs/agent-configuration/subagents)来加速复杂工作，适合可以拆分给多个子 agent 的较大任务。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

  

## 选择模型

使用输入框下方的模型切换器选择可用模型和推理强度。

**推理强度** 决定模型在思考你的请求上投入多少工作。更高的强度可以改善复杂任务的结果，但耗时更长、消耗的 token 更多。先从默认强度开始，任务需要更深入的规划或分析时再提高。

**Ultra** 模式超出单 agent 运行的范围。它使用[子 agent](https://learn.chatgpt.com/docs/agent-configuration/subagents)来加速复杂工作，适合可以拆分给多个子 agent 的较大任务。

  

  <CodexModelSwitcher client:visible forceDark className="lg:mt-7" />

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

本示例展示了一个有权限使用两款 GPT-6.2 模型的 ChatGPT Work 账号的 Power 滑块。新的 Work 对话在受支持的消费者方案上以 **Light** 强度使用 GPT-6.2 Sol 开始，或在启用了该模型的 Enterprise 工作区中以 **Medium** 强度开始。把 Power 滑块向 **Smarter** 方向移动可获得更深入的推理，向 **Faster** 方向移动可获得更快、成本更低的工作。打开 **高级**，从你的账号可用的选项中指定模型或推理强度。

</ContentModeSwitch>

<a id="recommended-models"></a>
<a id="other-models"></a>
<a id="deprecated-codex-models"></a>
<a id="configure-your-default-local-model"></a>
<a id="choose-a-model-for-cloud-tasks"></a>

<ContentModeSwitch group="codex-surface" ids="app,web,cli,ide">

## 推荐模型

GPT-6.2 Astra 和 GPT-6.2 Sol 现已在 [受支持的方案和客户端](https://learn.chatgpt.com/docs/pricing#feature-availability)上的 ChatGPT Work 和 Codex 中可用。对于横跨代码、应用或研究的繁重工作，选择 GPT-6.2 Astra。在 Codex 中，可以试试用 Astra 跨服务追踪一个 bug、修复它并测试改动。参见 [在 Codex 中为 GPT-6.2 编写提示词（Prompting GPT-6.2 in Codex）](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra)。

日常编码、写作以及跨多个来源的工作，选择 GPT-6.2 Sol。在 [Standard 速度](https://learn.chatgpt.com/docs/pricing#token-rates)下，它每 token 消耗的 credits 比 GPT-6.2 Astra 少。GPT-6.1 Terra 是写作、视觉理解和计算机使用方面快速、高效的选择。Luna 适合专注、可重复的任务。

这些建议适用于 ChatGPT Work 和 Codex。关于 Chat 的可用性，参见帮助中心的 [ChatGPT 中的模型](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt)。

<a id="app-compare-models"></a>

<ModelDetails
  client:load
  name="GPT-6.2 Astra"
  slug="gpt-6.2-astra"
  imageLabel="6.2 Astra"
  wallpaperUrl="/images/api/models/gpt-6.2-astra-block.webp"
  description="对于需求苛刻的项目，选择 GPT-6.2 Astra，例如跨服务诊断 bug，或把研究转成遵循你模板的演示文稿。"
  data={{
    features: [
      { title: "ChatGPT Work", value: "网页、移动端和桌面端" },
      { title: "Codex", value: "应用和 CLI" },
      { title: "Codex 中的默认上下文", value: "272,000 tokens" },
    ],
  }}
/>

<ModelDetails
  client:load
  name="GPT-6.2 Sol"
  slug="gpt-6.2-sol"
  imageLabel="6.2 Sol"
  wallpaperUrl="/images/api/models/gpt-6.2-sol-block.webp"
  description="日常任务使用 GPT-6.2 Sol，例如编辑代码、起草报告，或把项目笔记整理成计划。"
  data={{
    features: [
      { title: "ChatGPT Work", value: "网页、移动端和桌面端" },
      { title: "Codex", value: "应用和 CLI" },
      { title: "Codex 中的默认上下文", value: "500,000 tokens" },
    ],
  }}
/>

<ModelDetails
  client:load
  name="gpt-6-astra"
  slug="gpt-6-astra"
  imageLabel="Astra"
  wallpaperUrl="/images/api/models/gpt-6-astra-texture.webp"
  description="结合推理与计算机使用，应对横跨代码、应用和研究的复杂工作。"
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
      { title: "ChatGPT 网页", value: true },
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
  imageLabel="6.1 Sol"
  wallpaperUrl="/images/api/models/gpt-6.1-sol-texture.webp"
  description="以更低的成本为复杂工作提供接近 GPT-6 Astra 的表现。适合横跨代码、应用和文档的重复性、长时工作。"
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
      { title: "桌面应用中的 Work 和 Codex", value: true },
      { title: "网页上的 ChatGPT Work", value: true },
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
  imageLabel="6.1 Terra"
  wallpaperUrl="/images/api/models/gpt-6.1-terra-block.webp"
  description="一款快速、高效的模型，适合清晰的写作、视觉理解和计算机使用。可以试试用它起草提案、解读图表，或处理应用中的信息。"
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
      { title: "桌面应用中的 Work 和 Codex", value: true },
      { title: "网页上的 ChatGPT Work", value: true },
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
  description="我们最高效的模型，适合专注、大批量的任务，包括摘要、抽取和专注的编码。"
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
      { title: "桌面应用中的 Work 和 Codex", value: true },
      { title: "网页上的 ChatGPT Work", value: true },
      { title: "Codex CLI", value: true },
      { title: "Codex IDE 扩展", value: true },
      { title: "ChatGPT Credits", value: true },
      { title: "API 访问", value: true },
    ],
  }}
/>

</ContentModeSwitch>

要在 Codex 中使用更长的上下文窗口，请在 [`config.toml`](https://learn.chatgpt.com/docs/config-file/config-advanced#model-reasoning-verbosity-and-limits) 中设置 `model_context_window`。GPT-6.2 Astra 和 GPT-6.2 Sol 各自支持最高 100 万 tokens 的上下文窗口。

<a id="gpt-61-sol"></a>
<a id="gpt-6.1-sol"></a>

GPT-6.1 Sol 在 Codex 和 ChatGPT Work 中使用 500,000 tokens 的默认上下文窗口。订阅用量和 credit 费率见 [定价](https://learn.chatgpt.com/docs/pricing)。

关于模型的可用性、定价和使用限制，参见帮助中心的 [ChatGPT Work 和 Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)。

<ContentModeSwitch group="codex-surface" ids="app,web,cli,ide">

<a id="choosing-sol-terra-and-luna"></a>

<a id="choosing-astra-sol-and-luna"></a>
<a id="app-choosing-astra-sol-and-luna"></a>
<a id="web-choosing-astra-sol-and-luna"></a>
<a id="cli-choosing-astra-sol-and-luna"></a>
<a id="ide-choosing-astra-sol-and-luna"></a>

## 选择模型

从一个你熟悉的任务开始，把结果与你的需要作比较。考虑你愿意等待多久、任务需要消耗多少用量，以及涉及多少细节或判断。随着工作变化，你可以更换模型。

### 各模型擅长什么

- **GPT-6.2 Astra 或 GPT-6 Astra，用于最困难的端到端工作。** 对于需要在代码、应用或研究上持续推理的任务，选择可用的 Astra 模型。给它提供来源、约束和检查标准，这些定义了什么是有用的结果。
- **GPT-6.2 Sol，用于日常工作。** 用 Sol 编辑代码、起草文档，或把多个来源整理成计划。
- **GPT-6.1 Terra，用于日常写作和视觉工作。** 用 Terra 进行清晰的沟通、解读图像和屏幕，以及在受支持的应用中完成任务。可以试试用它起草提案、审阅视觉材料，或根据源文档填写表单。
- **Luna，用于清晰、可重复的任务。** 对于具体、大批量的任务，当你清楚好结果是什么样时，选择 Luna，例如抽取、分类、转换和结构化摘要。

### 试一个示例

用你自己的材料配合这些 prompt，并告诉 ChatGPT 有用的结果应包含什么。

| 模型                         | 任务                                         | 示例 prompt                                                                                                                                                                            |
| ---------------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GPT-6.2 Astra 或 GPT-6 Astra | 处理一个复杂的决策。                         | 「对照我们的需求比较这三份供应商提案。解释各项取舍，推荐一个选项，并列出我们在决定前应解决的问题。」                                                                                   |
| GPT-6.2 Sol                  | 把多个来源整合成一份工作文档。               | 「用这份项目简报、会议记录和时间线起草一份实施计划。指出依赖关系，标出相互冲突的细节，并列出我们仍需做出的决定。」                                                                     |
| GPT-6.1 Terra                | 理解视觉信息。                               | 「查看这些仪表盘截图，总结主要变化。引用图表标签和数值，并标出你无法有把握地辨认的任何内容。」                                                                                         |
| Luna                         | 把信息整理成一致的格式。                     | 「把这些会议记录整理成一张包含行动项、负责人和截止日期的表格。把缺失的负责人或日期标为未指定。」                                                                                       |

对照你的源材料检查结果，尤其是名称、数字和从图像中取得的细节。对于网站或桌面应用中的任务，先检查[浏览器使用（browser use）](https://learn.chatgpt.com/docs/browser)和[计算机使用（computer use）](https://learn.chatgpt.com/docs/computer-use)的设置要求。

### 选择推理强度

例如，你可能会用较低的强度来改写一封简短的邮件，用较高的强度来比较几份需求互相冲突的提案。

对于 GPT-6.2 Astra 或 GPT-6.2 Sol，从你的客户端选择的强度开始，再根据任务调整。对于 Luna，从 **High** 开始。对于 GPT-6 Astra，从 **Light**（配置中的 `low`）开始。任务需要更多规划、分析或检查时，提高强度。

- ChatGPT 桌面应用、网页上的 ChatGPT Work 和 IDE 扩展中的 **Light**，或 CLI 中的 **Low**，适合快速、范围明确的任务。
- **Medium** 为需要更多规划的任务平衡速度与深度。
- **High** 和 **Extra High** 适合有多个步骤、来源或取舍的困难工作。

  [在我们的模型选择指南中了解更多](https://learn.chatgpt.com/docs/model-selection#how-to-think-about-models-and-reasoning-effort)

### 了解何时使用 Max 或 Ultra

**Max** 让所选模型有更多时间为单个任务推理。用于最困难的问题，此时深度比速度或用量更重要。如果你在 ChatGPT 桌面应用里看不到 Max，检查你的应用设置。

**Ultra** 使用[子 agent](https://learn.chatgpt.com/docs/agent-configuration/subagents)并行处理复杂任务中彼此独立的部分。当你能把工作分成有意义的部分时选择它。大多数任务不需要 Max 或 Ultra。

GPT-6 Luna 支持最高到 **Max** 的推理强度，但不支持 **Ultra**。

在 CLI 中，使用 `/model`，选择一个模型，然后选择 **More reasoning…** 查看其支持的 Max 或 Ultra 选项。

如果你的模型支持 Ultra，但桌面应用的模型滑块中没有出现，请转到 **Settings** > **Configuration**，然后打开 **Ultra in model picker slider**。

</ContentModeSwitch>

## GPT-5.6 Sol 和 Terra 退役

2026 年 12 月 2 日，Codex 将 GPT-5.6 Sol 和 GPT-5.6 Terra 从大多数用户的模型选择器中移除。从 12 月 23 日起，当你下一次在受影响的线程中发送消息时，Codex 会自动切换模型。

- GPT-5.6 Sol → **GPT-6.2 Sol**
- GPT-5.6 Terra → **GPT-6.1 Terra**

[模型发布说明（Model Release Notes）](https://help.openai.com/en/articles/9624314-model-release-notes)列出了 Daybreak Blue 以及使用 UAE 推理驻留的工作区的例外情况。

## GPT-5.5 退役

自 2026 年 10 月 14 日中午 PDT（19:00 UTC）起，GPT-5.5 从使用 ChatGPT 登录的用户的 Codex 中退役。OpenAI API 以及使用 API key 认证的 Codex 会话不受影响。

对于使用 ChatGPT 登录的 Codex，请选择一个可用的替代模型：

- 在 Plus、Pro、Business、Enterprise 和 Edu 方案上，可用时选择 **GPT-6.1 Sol**（`gpt-6.1-sol`）。
- 在 Free 和 Go 方案上，可用时在桌面应用中选择 **GPT-6 Luna**（`gpt-6-luna`）。

请替换工作区默认设置、已保存的模型设置、托管配置、自定义 agent、计划任务以及选择模型的脚本中的 `gpt-5.5`。

管理员指引见[工作区模型可用性](https://learn.chatgpt.com/docs/enterprise/workspace-model-availability#prepare-for-the-gpt-55-retirement)。

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 其他模型

使用 API key 认证时，模型的可用性取决于你的 API 组织和项目。GPT-5.5 仍可通过 OpenAI API 以及在使用 API key 认证的 Codex 会话中使用。参见 [API 模型目录](https://developers.openai.com/api/docs/models)。

对于自定义模型提供方或网关，请使用兼容的 Responses API 端点。配置见[自定义模型提供方](https://learn.chatgpt.com/docs/config-file/config-advanced#custom-model-providers)，流式传输、工具和对话方面的要求见[网关兼容性](https://learn.chatgpt.com/docs/enterprise/gateway-compatibility)。当前的 Codex 版本不支持 `wire_api = "chat"` 或仅支持 Chat Completions 的端点。

## 已弃用的 Codex 模型

GPT-5.3-Codex-Spark 于 2026 年 9 月 14 日退役，已不再在 ChatGPT 桌面应用、Codex CLI 或 IDE 扩展中提供。请更新选择 `gpt-5.3-codex-spark` 的已保存配置、自定义 agent 和脚本，改用[可用的模型](https://learn.chatgpt.com/docs/models#recommended-models)。参见 [Spark 退役通知](https://learn.chatgpt.com/docs/changelog#codex-2026-09-14-codex-spark-deprecation)。

GPT-5.5 于 2026 年 10 月 14 日中午 PDT（19:00 UTC）从使用 ChatGPT 登录的 Codex 中退役。请把 `gpt-5.5` 替换为你的账号和客户端可用的模型。API key 会话不受影响。各方案的具体替代模型和迁移清单见 [GPT-5.5 退役](https://learn.chatgpt.com/docs/models#gpt-55-retirement)。

`gpt-5.4` 和 `gpt-5.4-mini` 模型于 2026 年 8 月 31 日从使用 ChatGPT 登录的 Codex 中退役。当你的方案和客户端可用时，请把 `gpt-5.4` 替换为 `gpt-6-sol`，把 `gpt-5.4-mini` 替换为 `gpt-6-luna`。在 Enterprise 和 Edu 中，管理员必须先启用 Luna。请用可用的替代模型更新工作区默认设置、已保存的模型设置、托管配置、自定义 agent 和计划任务。

在你使用 ChatGPT 登录时，`gpt-5.2` 和 `gpt-5.3-codex` 模型在 Codex 中已被弃用。请更新仍引用这些模型的脚本、配置文件和 `codex exec --model` 命令。

OpenAI API 以及使用你自己的 API key 认证的 Codex 不受 GPT-5.4 退役的影响。当前的 API 模型可用性见 [API 模型页面](https://developers.openai.com/api/docs/models)。

## 配置你的默认本地模型

ChatGPT 桌面应用、Codex CLI 和 IDE 扩展使用同一个 `config.toml` [配置文件](https://learn.chatgpt.com/docs/config-file/config-basic)。要指定模型，请在配置文件中添加一条 `model` 条目。如果你不指定模型，ChatGPT 桌面应用、Codex CLI 或 IDE 扩展会使用推荐的模型。这个示例在应用或 CLI 中选择 Sol。在与 IDE 扩展共享配置时，请选择一个你使用的每个客户端都可用的模型，例如 `gpt-6.1-sol`。

```toml
model = "gpt-6.2-sol"
```

</ContentModeSwitch>
