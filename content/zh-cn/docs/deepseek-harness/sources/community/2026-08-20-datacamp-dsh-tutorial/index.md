---
title: "DeepSeek Harness 教程：搭建这个开源 agent"
linkTitle: "DataCamp 教程"
date: 2026-08-20
originalTitle: "DeepSeek Harness Tutorial: Set Up the Open-Source Agent"
sourceUrl: "https://www.datacamp.com/tutorial/deepseek-harness"
author: "Abid Ali Awan"
publisher: "DataCamp（教程）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测, 产品形态]
products: [deepseek-harness]
reprintUrl: "https://web.archive.org/web/20261122054036id_/https://www.datacamp.com/tutorial/deepseek-harness"
dateNote: "date 取页面 JSON-LD 的 datePublished（2026-08-20T13:15:00Z）。原站拒绝自动访问（403），依据 Internet Archive 2026-11-22 05:40:36（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：在线教育平台 DataCamp 的教程，作者实际安装并使用 dsh 做编码与网页搜索任务，文末写了使用中遇到的问题并与 Pi、OpenCode 比较。原站对直接下载返回 403，经用户 2026-12-01 同意改用 Internet Archive 快照，用 extract.py 抽取；删去课程推广块、作者卡片与分类标签，FAQ 问题后的折叠符号「⌄」删去；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：教程作者安装 dsh（版本 0.1.0-rc.7，Node.js 22.19 或更新版本为推荐），用 DeepSeek 模型和内置网页搜索，并通过 ModLens 插件与 Gemini 做图像理解，再用 `dsh web` 启动 Web UI（默认端口 3080）。依次测试了编码（Python 命令行计算器）、网页搜索、视觉和第三方模型（Kimi-K3）。文中写到 DeepSeek 的聊天模型在 Harness 中只支持文本，ModLens 作为桥接，添加 `modlens_read_image` 工具和 `(modlens vision)` 模型选项。文章称发布时仓库超过 160,000 star、18,000 fork。作者在结语中写道，他仍偏好 Pi Coding Agent 和 OpenCode，使用中 agent 有时无声停止、需输入 `continue`，插件安装配置较难、文档帮助不大。

**保留理由**：提供 Web UI 的完整上手流程，以及通过社区插件 ModLens 给文本模型加视觉的做法，这两点在已收资料里没有。另有作者使用后的主观感受与 Pi、OpenCode 的比较。

---

DeepSeek Harness 是目前最受热议的开源 [AI 智能体](https://www.datacamp.com/blog/best-ai-agents)之一，它采取的做法与大多数编码助手非常不同：一切皆是插件。

在本指南中，我们将从零开始安装 DeepSeek Harness，并搭建一个实用的智能体环境：用 DeepSeek 作为主模型，用 DeepSeek 内置的网页搜索获取最新信息，用 ModLens 配合 Gemini 做图像理解。之后我们会启动 Harness Web UI，测试它的编码、网页搜索、视觉和第三方模型能力。

如果你还不熟悉智能体如何规划、调用工具并自主行动，[AI Agent Fundamentals](https://www.datacamp.com/tracks/ai-agent-fundamentals) 技能路径会在你开始构建之前讲解核心概念。

## 什么是 DeepSeek Harness？

DeepSeek Harness 是来自 DeepSeek AI 的开源 AI 智能体框架，面向希望对 AI 智能体工作方式有更多控制权的开发者。

Harness 没有把用户锁进固定的编码助手或工作流，而是遵循「一切皆是插件」的做法：模型、工具、界面和智能体行为都可以按你想要的使用方式添加、移除或替换。

要深入了解架构以及它与其他智能体 harness 的差异，请读我们的 [DeepSeek Harness 解读](https://www.datacamp.com/blog/what-is-deepseek-harness)。如果你仍不完全确定这个术语到底指什么，我建议读我们回答「[什么是智能体 harness？](https://www.datacamp.com/blog/agent-harness)」的指南。想与最重要的竞争者之一做比较，请看我们的 [DeepSeek Harness 与 Claude Code 对比指南](https://www.datacamp.com/blog/deepseek-harness-vs-claude-code)。


## 为什么 DeepSeek Harness 受欢迎？

DeepSeek Harness 很快就获得了关注，在本文发布时，它的 GitHub star 已超过 160,000，fork 超过 18,000。

一个重要原因是，开发者发现它能在不同的模型上取得很好的结果，而不只是 DeepSeek。Reddit 用户经常报告说，他们成功地把它与 Qwen3.8-27b 等模型一起使用，尤其是在编码和较长的智能体任务上。

另一个原因是它的自主性和灵活性。用户报告说，Harness 能在多步任务中持续工作、从错误中恢复、管理长上下文，并在无需持续干预的情况下继续。它基于插件的设计也让人容易替换模型、添加工具和定制智能体工作流，而不是被锁在一种固定配置里。

如果你正在把 Harness 与它要竞争的工具相比较，我们的 [Claude Code 替代品](https://www.datacamp.com/blog/claude-code-alternatives)指南并排比较了七个主要选项。

## DeepSeek Harness 的主要特性

以下是部分主要特性：

- **基于插件的架构**：智能体的大多数部分都可以通过插件扩展或替换，这让定制你的配置更容易。
- **本地 Web UI**：运行 `dsh` web 会给你一个基于浏览器的界面，你可以在其中管理模型、会话、工作区、设置和智能体。
- **Python SDK**：`deepseek-harness-sdk` 让你可以直接从 Python 应用、脚本、测试和自动化工作流中运行 Harness 智能体。
- **多个模型提供方**：你不限于 DeepSeek 模型。你可以使用 OpenAI 和 Anthropic 等提供方，或连接你自己的兼容端点。
- **工具调用**：智能体可以调用工具执行操作，而不只是生成文本。
- **文件和终端工具**：Harness 包含读取、搜索和编辑文件的工具，以及 Linux 和 macOS 上的 Bash、Windows 上的 PowerShell。
- **内置网页搜索**：DeepSeek 的网页搜索提供方包含在默认配置中，并使用与模型相同的 DeepSeek API 密钥。
- **Code Mode（代码模式）**：Harness 可以通过基于代码的执行模式暴露工具，让智能体对如何组合和运行工具调用有更多控制。
- **Trajectory（轨迹）**：Trajectory 视图让你逐步查看智能体在做什么，包括模型响应、工具调用、嵌套工具活动、耗时和 token 用量。
- **Agent presets（智能体预设）**：你可以创建拥有自己的工具和提示词的不同智能体配置，然后在不同会话中使用它们。
- **会话统计**：Harness 会跟踪有用信息，例如回合数、步数、模型用时、工具用时、首 token 时间以及解码时间。
- **子智能体**：主智能体可以把任务的一部分委托给子智能体，这对更复杂的工作流很有用。
- **社区插件**：第三方插件可以添加基础模型不具备的额外能力。在本指南中，我们用 ModLens 添加视觉支持。
- **MIT 许可**：DeepSeek Harness 是开源的，以宽松的 MIT 许可发布。

主要优势在于，你不被绑定到某一个模型、某一套工具或某一类智能体。你可以从默认配置开始，随着你试验不同的工作流，逐步添加或替换组件。

关于这种插件做法的更大示例，我们的 [DeepSeek Superagent 教程](https://www.datacamp.com/tutorial/deepseek-superagent-tutorial)安装了一个插件，把 Harness 变成一个监视 GitHub 仓库 CI 的智能体。

## 如何安装 DeepSeek Harness？

我们先安装 DeepSeek Harness，并把本指南其余部分需要的一切设置好。我们会安装 Node.js、DeepSeek Harness 和 `pnpm`，然后添加 API 密钥。

### 安装 Node.js

DeepSeek Harness 运行在 [Node.js](http://node.js) 上。由于我们后面还会用 ModLens 做视觉，我推荐使用 Node.js 22.19 或更新版本。

如果你用的是 Ubuntu 或 Debian，可以用下面的命令安装 Node.js：

```
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt-get install -y nodejs
```

[由 DataLab 提供支持](/datalab)

安装完成后，检查 Node.js 和 npm 都能正常工作：

```
node --version
npm --version
```

[由 DataLab 提供支持](/datalab)

在我的环境中，得到的是：

```
v24.19.0
11.17.0
```

[由 DataLab 提供支持](/datalab)

你不需要版本完全相同。只要运行的是足够新的 Node.js 版本，应该就可以。

### 安装 DeepSeek Harness

接下来，安装 DeepSeek Harness 本身。

官方快速开始使用 `npx`，但我更喜欢全局安装，这样我们在整篇指南中可以直接使用 `dsh` 命令。

运行：

```
npm install -g @deepseek-ai/dsh
```

[由 DataLab 提供支持](/datalab)

然后检查它是否正确安装：

```
dsh --version
```

[由 DataLab 提供支持](/datalab)

在我测试本指南时，用的是：

```
0.1.0-rc.7
```

[由 DataLab 提供支持](/datalab)

### 安装 pnpm

我们还需要 pnpm。DeepSeek Harness 在添加或移除插件时会用到它。全局安装：

```
npm install -g pnpm
```

[由 DataLab 提供支持](/datalab)

### 设置 API 密钥

本教程只需要两个 API 密钥：

- **[DeepSeek API](https://www.datacamp.com/tutorial/deepseek-api) 密钥**：用于 DeepSeek 模型及其内置网页搜索。
- **Gemini API 密钥**：ModLens 用于图像理解。

我们现在先设置 DeepSeek 密钥，因为编码和网页搜索只需要它；等后面用 ModLens 添加视觉能力时，再添加 Gemini 密钥。

对于 DeepSeek，你需要创建 DeepSeek 账号、生成 API 密钥，并给账号充值。本指南建议至少充值 2 美元，这应该足够测试这些示例，而不必一开始就充一大笔。

![DeepSeek API 用量摘要](images/img-01-c9b07a.avif)

拿到 API 密钥后，把它添加到你的环境。

在 Linux 或 macOS 上：

```
export DEEPSEEK_API_KEY="your_deepseek_api_key"
```

[由 DataLab 提供支持](/datalab)

在 Windows PowerShell 上：

```
$env:DEEPSEEK_API_KEY="your_deepseek_api_key"
```

[由 DataLab 提供支持](/datalab)

这个配置的一个好处是，我们不需要单独的网页搜索 API。DeepSeek Harness 已经包含 DeepSeek 的网页搜索提供方，并使用同一个 `DEEPSEEK_API_KEY`。

你也可以稍后在 Web UI 内的 Settings → Models 中添加 DeepSeek API 密钥。

## 如何启动 DeepSeek Harness？

现在一切配置好了，我们可以启动 DeepSeek Harness 并打开 Web UI。只需运行 `dsh web`，它会在默认端口 `3080` 上启动浏览器界面。

在浏览器中打开地址 `http://127.0.0.1:3080` 就能看到界面。

![DeepSeek Harness Web UI](images/img-02-ce3468.png)

在那里，创建一个新工作区或选择已有的工作区，启动一个新会话，并选择你想用的 DeepSeek 模型。

会话准备好后，我们就可以开始测试编码、网页搜索、视觉和第三方模型支持。

![测试 DeepSeek Harness](images/img-03-458add.png)

## 如何用 DeepSeek Harness 做编码

现在 DeepSeek Harness 已运行，我们可以测试这套配置的主要能力。先从简单的编码任务开始：

```
Create a simple Python calculator with a command-line interface.
```

[由 DataLab 提供支持](/datalab)

![在编码任务上测试 DeepSeek Harness](images/img-04-a54573.png)

DeepSeek Harness 可以直接操作文件和终端，因此它可以创建 Python 文件、编辑代码，并在工作区内运行命令。

任务完成后，你应该能看到生成的文件以及运行它的说明。

要更充分利用驱动 Harness 的 DeepSeek 模型，我们的 [DeepSeek V4 API 教程](https://www.datacamp.com/tutorial/deepseek-v4-api-tutorial)在 Python 中讲解了 V4 的各种推理模式和 API 参数。

## 如何用 DeepSeek Harness 做网页搜索

接下来，测试网页搜索。无需额外配置，因为 DeepSeek Harness 已经包含 DeepSeek 的网页搜索提供方。

试一个这样的提示词：

```
Search the web for the latest open-source AI model releases and summarize the top three as of August 18, 2026.
```

[由 DataLab 提供支持](/datalab)

智能体应该会搜索网页，并返回带来源的摘要。

![测试 DeepSeek Harness 的网页搜索工具](images/img-05-dad831.avif)

在它工作时，打开 Trajectory 标签页。你应该能看到类似 `SUBTOOL: web_search` 的工具调用。

![DeepSeek Harness 的 Trajectory 标签页](images/img-06-83adf6.avif)

这说明智能体确实在使用网页搜索工具，而不是只依赖模型已有的知识。默认情况下，这个搜索由 `deepseek-official` 提供方处理，并使用我们之前配置的同一个 `DEEPSEEK_API_KEY`。

## 如何用 DeepSeek 做视觉任务

Harness 中 DeepSeek 的聊天模型只支持文本，因此它无法自行理解上传的图片。为了添加视觉支持，我们将使用 ModLens，它充当 DeepSeek 与一个具备视觉能力的模型之间的桥梁。

### 安装 ModLens 插件

当你上传图片时，ModLens 用一个视觉模型处理它，提取有用的视觉信息，再把这些信息传回 DeepSeek，让它能对图片进行推理。

首先把 ModLens 插件安装到 `web` 配置中：

```
dsh plugin --profile web add @liustack/[email protected]
```

[由 DataLab 提供支持](/datalab)

安装后，ModLens 会添加 `modlens_read_image` 工具，并创建诸如 `DeepSeek-V4-Flash (modlens vision)` 的模型选项。

这些模型变体让你可以上传图片，同时仍用 DeepSeek 作为主推理模型。

### 注册你的视觉后端

本指南将使用 **[Gemini API](https://www.datacamp.com/tutorial/gemini-3-api-tutorial)** 作为视觉后端，因此我们需要一个 Gemini API 密钥。你可以从 Gemini API 免费层开始。Google 在免费层的速率限制内提供对受支持 Gemini 模型的免费访问，因此仅仅为了测试本指南的视觉配置，你无需添加付款信息。

拿到密钥后，把它添加到你的环境。

在 Linux 或 macOS 上：

```
export GEMINI_API_KEY="your_gemini_api_key"
```

[由 DataLab 提供支持](/datalab)

在 Windows PowerShell 上：

```
$env:GEMINI_API_KEY="your_gemini_api_key"
```

[由 DataLab 提供支持](/datalab)

### 安装并配置 ModLens CLI

接下来，安装 ModLens CLI：

```
npm install -g @liustack/modlens
```

[由 DataLab 提供支持](/datalab)

然后用 Gemini API 密钥配置它。

在 Linux 或 macOS 上：

```
modlens config set gemini-api.apiKey "$GEMINI_API_KEY"
modlens config set provider gemini-api
```

[由 DataLab 提供支持](/datalab)

在 Windows PowerShell 上：

```
modlens config set gemini-api.apiKey "$env:GEMINI_API_KEY"
modlens config set provider gemini-api
```

[由 DataLab 提供支持](/datalab)

最后，检查一切正常：

```
modlens doctor
```

[由 DataLab 提供支持](/datalab)

你应该能看到 `gemini-api` 被选为提供方，并报告为就绪。

### 用 ModLens 测试 DeepSeek Harness

现在测试图像理解。

在模型选择器中，选择名称里带 `(modlens vision)` 的模型之一，例如 `DeepSeek-V4-Flash (modlens vision)`。

![测试 DeepSeek Harness 的视觉理解](images/img-07-b5d34a.avif)

粘贴或上传一张图片，然后问：`Explain what is shown in this image.`

![测试 DeepSeek Harness 的视觉理解](images/img-08-f4cfc4.avif)

如上例所示，DeepSeek 现在能描述上传的图片并对其推理。

在幕后，ModLens 把图片发给 Gemini 做视觉理解，并把提取的信息传回 DeepSeek。这意味着我们可以让 DeepSeek 继续作为主推理模型，只在视觉部分使用 Gemini。

## 如何用 DeepSeek Harness 接入第三方模型

最后，我们试试另一个提供方的模型。打开 Settings → Models。

![配置 DeepSeek Harness 的模型提供方以访问 OpenAI、Mistral 和 ZAI 模型。](images/img-09-dde56a.png)

在这里，你可以添加 OpenAI 和 Anthropic 等提供方，或用自己的 API 凭据配置另一个受支持的模型提供方。

如果你想连接自托管模型或另一个兼容端点，也可以添加自定义提供方。这样可以配置提供方 ID、base URL、API 类型、凭据和模型名称等细节。

添加提供方后，回到你的会话，在模型选择器中选择新模型。

例如，试下面的提示词：

```
Create a Python command-line to-do app that lets users add, list, complete, and delete tasks, with tasks saved locally in a JSON file.
```

[由 DataLab 提供支持](/datalab)

![在第三方模型上测试 DeepSeek Harness](images/img-10-fb2138.avif)

上例使用第三方的 [Kimi-K3](https://www.datacamp.com/blog/kimi-k3) 模型完成编码任务，说明 DeepSeek Harness 不限于 DeepSeek 模型。

你可以直接在模型选择器里在已配置的模型之间切换，更改会应用到你的下一次请求，无需重启 Harness 服务器。

## 结语

测试 DeepSeek Harness 之后，在我自己的工作流中，我仍然更偏好 Pi Coding Agent 和 [OpenCode](https://www.datacamp.com/blog/what-is-opencode)。

DeepSeek Harness 让我想起很多 Pi Coding Agent，因为两者都围绕基于插件的生态构建。你可以安装不同的扩展，根据需要给编码智能体增加能力。这种灵活性很有用，但在我的测试中，我仍然不太理解围绕 DeepSeek Harness 的热度。与我已经用过的其他编码智能体相比，整体体验相当普通。

我也遇到了一些令人沮丧的问题。有时智能体会在任务中途停下来，却不告诉我原因，我不得不输入 `continue` 让它继续。安装和配置插件是另一个痛点。除非你已经完全清楚自己在做什么，否则这相当困难，而目前的文档帮助不大。

不过，DeepSeek Harness 仍然是一个非常新的产品，因此这些问题可以理解。我预计体验、文档和插件生态会随着时间大幅改善。也有可能 DeepSeek 正在构建一个与自家模型配合得特别好的 harness，这可能是热度背后的部分原因。

## DeepSeek Harness 常见问题

什么是 DeepSeek Harness？

DeepSeek Harness（dsh）是来自 DeepSeek AI 的开源、MIT 许可的智能体框架，构建在「一切皆是插件」的理念上。模型、工具、界面乃至智能体循环都可以替换或更换。它以本地编码智能体的形式运行，带浏览器 Web UI 和无头模式，且与模型无关，因此你不会被锁在 DeepSeek 自家模型上。它于 2026 年 8 月作为开发者预览版发布，正在快速迭代。

使用 DeepSeek Harness 免费吗？

harness 本身在 MIT 许可下免费且开源，因此你可以免费安装、修改和自托管。你付费的是它背后的模型：你需要一个带少量余额的 DeepSeek API 密钥来运行 DeepSeek 的模型及其内置网页搜索，或者为你连接的任何其他提供方准备凭据。

DeepSeek Harness 能运行 DeepSeek 以外的模型吗？

可以。因为模型适配器是插件，你可以从 **Settings** → **Models** 添加 OpenAI 和 Anthropic 等提供方，或让自定义提供方指向任何 OpenAI 兼容端点，包括自托管或本地模型。你可以在模型选择器里在已配置的模型之间切换，无需重启服务器。

DeepSeek Harness 与 Claude Code 有何不同？

两者都是智能体 harness，但 Claude Code 是与 Anthropic 模型绑定的闭源产品，而 DeepSeek Harness 是 MIT 许可且与模型无关的。每一项能力，直到智能体循环，都是可替换的插件。Harness 也年轻得多：一个预计会有破坏兼容性变更的开发者预览版，对比一个成熟产品。

如何给 DeepSeek Harness 添加图像理解（视觉）？

Harness 中 DeepSeek 的聊天模型只支持文本，因此你要通过 ModLens 这样的社区插件添加视觉，它把 DeepSeek 桥接到一个具备视觉能力的模型。安装后，ModLens 会添加 `modlens_read_image` 工具和类似 "DeepSeek-V4-Flash (modlens vision)" 的模型变体，然后你配置一个视觉后端。免费的 Gemini API 密钥是推荐的默认选择。
