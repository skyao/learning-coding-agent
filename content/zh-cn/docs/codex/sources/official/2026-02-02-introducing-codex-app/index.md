---
title: "推出 Codex 应用"
linkTitle: "Codex 应用发布"
date: 2026-02-02
originalTitle: "Introducing the Codex app"
sourceUrl: "https://openai.com/index/introducing-the-codex-app/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [发布, 产品形态, 多智能体, 扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 5 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。页面内嵌的交互示例（iframe）补为链接行。已翻译。

**内容摘要**：推出面向 macOS 的 Codex app，定位为 agent 的指挥中心，可在按项目组织的独立线程中并行运行多个 agent，并内置 worktree 支持，会读取 Codex CLI 和 IDE 扩展的会话历史与配置。应用支持 skills（捆绑指令、资源和脚本）、按计划在后台运行的 Automations，以及 /personality 命令选择两种风格。默认使用系统级沙箱，限制为编辑所在文件夹并使用缓存的网页搜索。限时向 ChatGPT Free 和 Go 开放 Codex，并将付费套餐的限额翻倍；自 GPT-5.2-Codex 发布以来 Codex 使用量翻倍，过去一个月超过一百万开发者使用，2026 年 3 月 4 日更新称已支持 Windows。

**保留理由**：Codex 桌面应用的官方发布公告，说明多 agent 并行、worktree、skills、Automations 的设计及发布时的限时额度政策，是桌面形态的时间线证据。

---

推出 Codex app

用新的 macOS 版 Codex app 扩展开发者能做的事情。

## 本文介绍的是 Codex app 的发布

了解当前的 Codex 产品与团队工作流，请访问：

[Codex](https://openai.com/codex/)

[ChatGPT Work](https://openai.com/chatgpt-work/)

*2026 年 3 月 4 日更新：Codex app 现已在 Windows 上提供。*

今天，我们推出面向 macOS 的 Codex app——一个强大的新界面，旨在毫不费力地同时管理多个 agent、并行运行工作，并与 agent 围绕长时间运行的任务协作。

我们也希望让更多人看到 [Codex](https://openai.com/codex/) 现在能做到什么。限时期间，我们将 Codex 纳入 ChatGPT Free 和 Go，并把 Plus、Pro、Business、Enterprise 和 Edu 套餐的速率限额翻倍。更高的限额适用于你使用 Codex 的所有地方——在应用中、从 CLI、在你的 IDE 中，以及在云端。

Codex app 改变了软件如何被构建、以及谁能构建它——从与单个编码 agent 结对做针对性修改，到监督一组协同工作的 agent，覆盖设计、构建、发布和维护软件的完整生命周期。

## Codex app：agent 的指挥中心

自 2025 年 4 月推出 Codex 以来，开发者与 agent 协作的方式已经发生了根本变化。模型现在能够端到端地处理复杂、长时间运行的任务，开发者现在会跨项目编排多个 agent：分派工作、并行运行任务，并信任 agent 承担可能持续数小时、数天或数周的大型项目。核心挑战已经从 agent 能做什么，转变为人们如何大规模地指挥、监督和与 agent 协作——现有的 IDE 和基于终端的工具并不是为支撑这种工作方式而构建的。

这种新的构建方式加上新的模型能力，要求一种不同的工具，这就是我们推出 Codex 桌面应用——agent 的指挥中心——的原因。

[视频：介绍 Codex app 的视频](https://vimeo.com/1161130375)

### 并行与多个 agent 协作

Codex app 为与 agent 一起处理多任务提供了一个专注的空间。agent 在按项目组织的独立线程中运行，因此你可以在任务之间无缝切换而不丢失上下文。应用让你在线程中审阅 agent 的改动、对 diff 发表评论，甚至在你的编辑器中打开它来做手动修改。

它还内置了对 worktree 的支持，因此多个 agent 可以在同一个仓库上工作而不产生冲突。每个 agent 都在你的代码的隔离副本上工作，让你可以探索不同路径，而不必追踪它们对你的代码库造成的影响。agent 工作时，你可以在本地检出改动，也可以让它继续推进而不触碰你本地的 git 状态。

应用会接续你在 Codex CLI 和 IDE 扩展中的会话历史与配置，因此你可以立即用现有项目开始使用它。

### 用 skills 超越代码生成

Codex 正在从一个写代码的 agent，演变为一个用代码在你的电脑上完成工作的 agent。借助 [skills](https://agentskills.io/home)，你可以轻松地把 Codex 扩展到代码生成之外，用于需要收集和综合信息、解决问题、写作等任务。

skill 把指令、资源和脚本打包在一起，使 Codex 能够可靠地连接工具、运行工作流，并按你团队的偏好完成任务。Codex app 内置了创建和管理 skill 的专用界面。你可以明确要求 Codex 使用特定的 skill，也可以让它根据手头任务自动使用。

我们让 Codex 做一个赛车游戏，包含不同的赛车手、八张地图，甚至还有玩家可以用空格键使用的道具。借助一个[图像生成 skill](https://github.com/openai/skills/blob/main/skills/.curated/imagegen/SKILL.md)（由 GPT Image 提供支持）和一个[网页游戏开发 skill](https://github.com/openai/skills/blob/main/skills/.curated/develop-web-game/SKILL.md)，Codex 只凭用户最初的一条提示，就独立工作了超过 700 万个 token 来构建这个游戏。它承担了设计师、游戏开发者和 QA 测试员的角色，通过实际玩这个游戏来验证自己的工作。

我们在下面放出了这个游戏，以及创建它所用的提示和 skill。你也可以试玩更早的迭代版本，看看 Codex 随着工作时间的延长是如何改进它的。

在 OpenAI 内部，我们已经构建了数百个 skill，帮助多个团队放心地把那些原本很难一致定义的工作分派给 Codex——从运行评估、盯训练任务，到起草文档和汇报增长实验。

Codex app 内置了一个 skill 库，涵盖在 OpenAI 内部流行起来的工具和工作流，下面重点介绍其中几个。你可以在[开源仓库](https://github.com/openai/skills)中找到完整列表。

- **实现设计稿：** 从 [Figma](https://github.com/openai/skills/blob/main/skills/.curated/figma-implement-design/SKILL.md) 获取设计上下文、素材和截图，并把它们转化为与设计 1:1 视觉一致、可用于生产环境的 UI 代码。
- **管理项目：** 在 [Linear](https://github.com/openai/skills/blob/main/skills/.curated/linear/SKILL.md) 中分流 bug、跟踪发布、管理团队工作量等，让项目持续推进。
- **部署到云端：** 让 Codex 把你创建的网页应用部署到 [Cloudflare](https://github.com/openai/skills/blob/main/skills/.curated/cloudflare-deploy/SKILL.md)、[Netlify](https://github.com/openai/skills/blob/main/skills/.curated/netlify-deploy/SKILL.md)、[Render](https://github.com/openai/skills/blob/main/skills/.curated/render-deploy/SKILL.md) 和 [Vercel](https://github.com/openai/skills/blob/main/skills/.curated/vercel-deploy/SKILL.md) 等流行的云托管平台。
- **生成图像：** 使用由 GPT Image 提供支持的[图像生成 skill](https://github.com/openai/skills/blob/main/skills/.curated/imagegen/SKILL.md) 创建和编辑图像，用于网站、UI 模型、产品视觉和游戏素材。
- **用 OpenAI API 构建：**[查阅最新的文档](https://github.com/openai/skills/blob/main/skills/.curated/openai-docs/SKILL.md)，以便用 OpenAI API 构建应用。
- **创建文档：** 一组用于读取、创建和编辑 [PDF](https://github.com/openai/skills/blob/main/skills/.curated/pdf/SKILL.md)、[电子表格](https://github.com/openai/skills/blob/main/skills/.curated/spreadsheet/SKILL.md) 和 [docx](https://github.com/openai/skills/blob/main/skills/.curated/doc/SKILL.md) 文件的 skill，支持专业的排版与布局。

[视频：演示 Codex app 中 Vercel skill 的视频](https://vimeo.com/1160883473)

用 Vercel 和图像生成 skill 更新一个网站

[视频：演示 Codex app 中 Vercel skill 的视频](https://vimeo.com/1160883436)

用电子表格 skill 生成一个用于生成购物清单的电子表格

[视频：演示 Codex app 中电子表格 skill 的视频](https://vimeo.com/1160883454)

用 Linear 管理你的问题积压

当你在应用中创建新的 skill 后，Codex 可以在你工作的任何地方使用它：在应用中、CLI 中或你的 IDE 扩展中。你也可以把 skill 提交到仓库，让整个团队都能使用。关于如何用团队配置共享 skill，请阅读[这里](https://developers.openai.com/codex/enterprise/admin-setup#team-config)。

### 用 Automations 分派重复性工作

借助 Codex app，你还可以设置 Automations（自动化），让 Codex 按自动计划在后台工作。Automation 把指令与可选的 skill 组合在一起，按你定义的计划运行。Automation 完成后，结果会进入一个审阅队列，你可以随时回来接着处理。

在 OpenAI 内部，我们一直用 Automation 处理重复但重要的任务，比如每日问题分流、查找并汇总 CI 失败、生成每日发布简报、检查 bug 等。

[视频：演示 Codex app 中 Automation 的视频](https://vimeo.com/1160883395)

设置一个定期创建新 skill 的自动任务

### 适合你工作方式的个性

开发者在与 agent 协作的方式上有不同的偏好。有人想要一个直截了当、专注于执行的搭档；有人更喜欢交流更多、更有参与感的互动。Codex 现在让开发者在两种个性之间选择——简洁务实的一种和更健谈、更有共情力的一种，能力上没有任何变化，以契合你最喜欢的风格。只需在应用、CLI 和 IDE 扩展中使用 /personality 命令。

关于如何设置和使用 Codex app 的更多信息，见[文档](http://developers.openai.com/codex/app)。

## 默认安全，按设计可配置

我们正在整个 Codex agent 技术栈中贯穿「安全源于设计」。Codex app 与 Codex CLI 一样，使用原生的、[开源](https://github.com/openai/codex)且可配置的系统级沙箱。默认情况下，Codex agent 被限制为只能编辑其所在文件夹或分支中的文件、使用缓存的网页搜索，之后若要运行需要提权（如网络访问）的命令，会请求许可。你可以为项目或团队[配置规则](https://developers.openai.com/codex/rules)，允许某些命令自动以提权方式运行。

## 可用性与定价

Codex app 从今天起在 macOS 上提供。任何拥有 ChatGPT Plus、Pro、Business、Enterprise 或 Edu 订阅的人，都可以用其 ChatGPT 登录在 CLI、网页、IDE 扩展和应用中使用 Codex。用量包含在 ChatGPT 订阅中，如有需要可购买额外的额度。

限时期间，Codex 也将向 ChatGPT Free 和 Go 用户提供，帮助他们用 agent 构建更多东西。在此期间，我们还会把所有付费套餐的现有 Codex 用户的速率限额翻倍。

## 下一步

企业和开发者越来越依赖 Codex 进行端到端开发。自 GPT‑5.2‑Codex 于 12 月中旬发布以来，Codex 的整体使用量翻了一倍，过去一个月有超过一百万开发者使用了 Codex。我们将继续扩展开发者使用 Codex 的地点和方式，包括让应用在 Windows 上可用、推进模型能力的前沿，以及推出更快的推理。

在应用内，我们将根据真实反馈持续改进多 agent 工作流，让管理并行工作、在不丢失上下文的情况下在 agent 之间切换变得更轻松。我们还在建设支持云端触发器的 Automations，让 Codex 能够持续在后台运行——而不只是在你电脑开着的时候。

Codex 建立在一个简单的前提之上：一切由代码控制。agent 在推理和产出代码方面越强，它在各种技术和知识工作中就越有能力。然而今天一个关键的挑战是，前沿模型能做到的事与人们实际使用它们的容易程度之间存在差距。Codex 就是为了缩小这一差距而设计的，让人更容易指挥、监督并把我们模型完整的智能应用到真实工作中。我们一直专注于让 Codex 成为最好的编码 agent，这也为它成为一个能胜任写代码之外广泛知识工作任务的强大 agent 打下了基础。我们很期待看到你用 Codex 构建出什么！

[交互示例：7MM.html](https://cdn.openai.com/gpt-examples/dc20b8fd-6c24-40bb-aaa1-741bc83527e1/7MM.html)

## 作者

OpenAI
