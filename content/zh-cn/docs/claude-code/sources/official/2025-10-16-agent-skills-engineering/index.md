---
title: "用 Agent Skills 让 agent 适应真实工作"
linkTitle: "Agent Skills 工程解读"
date: 2025-10-16
originalTitle: "Equipping agents for the real world with Agent Skills"
sourceUrl: "https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills"
author: "Barry Zhang, Keith Lazuka, Mahesh Murag"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程, 安全]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原文存为 original.md。已翻译。

**内容摘要**：Agent Skills 是包含指令、脚本和资源的文件夹，agent 可动态发现并加载。一个 skill 至少是含 SKILL.md 的目录，文件必须以 YAML frontmatter 开头，带 name 和 description；启动时 agent 把所有已安装 skill 的 name 和 description 预载进系统提示，这是渐进式披露（progressive disclosure）的第一层，相关时才读取 SKILL.md 正文（第二层），再按需读取目录中引用的其他文件（第三层及以后）。skill 还可以带预写好的代码（如 PDF skill 的表单字段提取脚本），由 Claude 直接执行而不必载入上下文。作者建议从评估开始、按规模拆分文件、站在 Claude 的角度迭代，并提醒只从可信来源安装 skill。页首更新说明 Agent Skills 已于 2025 年 12 月 18 日作为开放标准发布；目前 claude.ai、Claude Code、Agent SDK 和开发者平台均支持。

**保留理由**：说明 skills 的文件结构、三层渐进式披露与上下文窗口变化的过程、脚本执行方式，以及安全注意事项，是 Claude Code 扩展机制与上下文管理的核心一手资料。

---

用 Agent Skills 让 agent 适应真实工作

- 2025 年 12 月 18 日

  ### 更新

  我们已把 Agent Skills 作为跨平台可移植的开放标准发布。

  [查看更多](https://agentskills.io/)

---

随着模型能力的提升，我们现在可以构建与完整计算环境交互的通用 agent。例如，[Claude Code](https://claude.com/product/claude-code) 可以利用本地代码执行和文件系统完成跨领域的复杂任务。但随着这些 agent 变得更强，我们需要更可组合、更可扩展、更可移植的方式来为它们配备领域专业知识。

这促使我们创造了 [**Agent Skills**](https://www.anthropic.com/news/skills)：有组织的指令、脚本和资源文件夹，agent 可以发现并动态加载它们，以在特定任务上表现更好。Skills 把你的专业知识打包成可组合的资源交给 Claude，从而扩展 Claude 的能力，把通用 agent 变成契合你需求的专用 agent。

为 agent 构建 skill，就像为新员工准备一份入职指南。无需为每个用例构建碎片化的定制 agent，现在任何人都可以捕获并分享自己的程序性知识，用可组合的能力让自己的 agent 专业化。本文解释 Skills 是什么，展示它们如何工作，并分享构建你自己 skill 的最佳实践。

![要激活 skills，你只需写一个 SKILL.md 文件，为你的 agent 提供定制指引。](images/img-01-7fe9f5.webp)

skill 是一个包含 SKILL.md 文件的目录，其中是有组织的指令、脚本和资源文件夹，为 agent 提供额外能力。

## skill 的解剖

为了看看 Skills 的实际运作，让我们走一遍一个真实例子：为 [Claude 最近推出的文档编辑能力](https://www.anthropic.com/news/create-files)提供支持的一个 skill。Claude 已经对理解 PDF 了解很多，但直接操作它们（例如填写表单）的能力有限。这个 [PDF skill](https://github.com/anthropics/skills/tree/main/document-skills/pdf) 让我们得以赋予 Claude 这些新能力。

最简单地说，skill 是一个包含 `SKILL.md file` 的目录。这个文件必须以 YAML frontmatter 开头，其中包含一些必需的元数据：`name` 和 `description`。启动时，agent 会把每个已安装 skill 的 `name` 和 `description` 预加载进系统提示。

这些元数据是*渐进式披露*的**第一层**：它提供恰好足够的信息，让 Claude 知道每个 skill 应在何时使用，而不必把所有内容都加载进上下文。文件的实际正文是细节的**第二层**。如果 Claude 认为该 skill 与当前任务相关，它会通过把完整的 `SKILL.md` 读入上下文来加载这个 skill。

![SKILL.md 文件的解剖，包含相关元数据：name、description，以及与该 skill 应执行的具体动作相关的上下文。](images/img-02-1dfda2.webp)

SKILL.md 文件必须以 YAML Frontmatter 开头，其中包含文件名和描述，这些会在启动时被加载进系统提示。

随着 skill 复杂度提高，它们可能包含太多上下文，无法放进一个 `SKILL.md`，或者包含只适用于特定场景的上下文。在这些情况下，skill 可以在 skill 目录中捆绑额外的文件，并在 `SKILL.md` 中按名称引用它们。这些额外链接的文件就是细节的**第三层**（及以后），Claude 可以选择只在需要时去浏览和发现它们。

在下面展示的 PDF skill 中，`SKILL.md` 引用了两个额外文件（`reference.md` 和 `forms.md`），它们由 skill 作者选择与核心 `SKILL.md` 一并捆绑。通过把填表指令移到单独的文件（`forms.md`），skill 作者得以让 skill 的核心保持精简，信任 Claude 只在填写表单时才会读取 `forms.md`。

![如何把额外内容捆绑进 SKILL.md 文件。](images/img-03-aa6f37.webp)

你可以把更多上下文（通过额外文件）纳入你的 skill，然后由 Claude 根据系统提示来触发。

渐进式披露是让 Agent Skills 灵活且可扩展的核心设计原则。就像一本组织良好的手册，先有目录，再是具体章节，最后是详细的附录，skills 让 Claude 只在需要时加载信息：

![这张图描绘了 Skills 中上下文的渐进式披露。](images/img-04-311b28.webp)

拥有文件系统和代码执行工具的 agent，在处理某个特定任务时不需要把整个 skill 读进上下文窗口。这意味着可以捆绑进 skill 的上下文数量实际上是无限的。

### Skills 与上下文窗口

下图展示了当用户的一条消息触发某个 skill 时，上下文窗口如何变化。

![这张图描绘了 skills 在你的上下文窗口中如何被触发。](images/img-05-cf80e9.webp)

Skills 通过你的系统提示在上下文窗口中被触发。

图中展示的操作顺序：

1. 开始时，上下文窗口中有核心系统提示、每个已安装 skill 的元数据，以及用户的初始消息；
2. Claude 通过调用 Bash 工具读取 `pdf/SKILL.md` 的内容来触发 PDF skill；
3. Claude 选择读取与该 skill 捆绑的 `forms.md` 文件；
4. 最后，既然已从 PDF skill 加载了相关指令，Claude 继续执行用户的任务。

### Skills 与代码执行

Skills 还可以包含代码，供 Claude 自行决定作为工具执行。

大语言模型在许多任务上表现出色，但某些操作更适合传统的代码执行。例如，通过生成 token 来给一个列表排序，远比直接运行一个排序算法昂贵。除了效率方面的考虑，许多应用需要只有代码才能提供的确定性可靠性。

在我们的例子中，PDF skill 包含一个预先写好的 Python 脚本，它读取 PDF 并提取所有表单字段。Claude 可以运行这个脚本，而不必把脚本或 PDF 加载进上下文。而且由于代码是确定性的，这个工作流一致且可重复。

![这张图描绘了代码如何通过 Skills 被执行。](images/img-06-fcf195.webp)

Skills 还可以包含代码，供 Claude 根据任务的性质自行决定作为工具执行。

## 开发与评估 skills

以下是一些关于开始编写和测试 skills 的有用指引：

- **从评估开始：** 通过在代表性任务上运行你的 agent，并观察它们在哪里吃力或需要额外上下文，找出你的 agent 能力的具体缺口。然后逐步构建 skills 来弥补这些不足。
- **为规模而组织：** 当 `SKILL.md` 文件变得笨重时，把它的内容拆分到不同的文件并引用它们。如果某些上下文互斥或很少一起使用，让路径保持分离会减少 token 用量。最后，代码既可以作为可执行的工具，也可以作为文档。应当明确 Claude 应直接运行脚本，还是把它们作为参考读入上下文。
- **从 Claude 的角度思考：** 观察 Claude 在真实场景中如何使用你的 skill，并根据观察进行迭代：留意意外的轨迹或对某些上下文的过度依赖。特别关注 skill 的 `name` 和 `description`。Claude 在决定是否针对当前任务触发该 skill 时会使用它们。
- **与 Claude 一起迭代：** 当你和 Claude 一起处理一项任务时，让 Claude 把它成功的做法和常见的错误捕获成 skill 中可复用的上下文和代码。如果它在使用某个 skill 完成任务时跑偏，让它自我反思哪里出了问题。这个过程会帮你发现 Claude 实际需要什么上下文，而不是试图事先预判。

### 使用 Skills 时的安全考量

Skills 通过指令和代码为 Claude 提供新能力。这使它们很强大，但也意味着恶意的 skills 可能在使用它们的环境中引入漏洞，或引导 Claude 向外交出数据、采取非预期的动作。

我们建议只从可信来源安装 skills。从不太可信的来源安装 skill 时，使用前请彻底审计它。首先阅读 skill 中捆绑文件的内容，了解它做什么，特别注意代码依赖以及捆绑的资源，如图像或脚本。同样，要注意 skill 中指示 Claude 连接潜在不可信外部网络来源的指令或代码。

## Skills 的未来

Agent Skills [目前已经支持](https://www.anthropic.com/news/skills)[Claude.ai](http://claude.ai)、Claude Code、Claude Agent SDK 和 Claude Developer Platform。

在未来几周，我们将继续增加支持 Skills 创建、编辑、发现、分享和使用完整生命周期的功能。我们尤其期待 Skills 能帮助组织和个人与 Claude 分享他们的上下文和工作流。我们还将探索 Skills 如何通过教 agent 处理涉及外部工具和软件的更复杂工作流，来补充 [Model Context Protocol](https://modelcontextprotocol.io/)（MCP）服务器。

再往前看，我们希望让 agent 能够自行创建、编辑和评估 Skills，把它们自己的行为模式固化为可复用的能力。

Skills 是一个简单的概念，格式也相应简单。这种简单性让组织、开发者和最终用户更容易构建定制的 agent 并赋予其新能力。

我们很期待看到人们用 Skills 构建出什么。今天就从我们的 Skills [文档](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)和 [cookbook](https://github.com/anthropics/claude-cookbooks/tree/main/skills)开始吧。

## 致谢

作者 Barry Zhang、Keith Lazuka 和 Mahesh Murag，他们都非常喜欢文件夹。特别感谢 Anthropic 内部许多倡导、支持和构建 Skills 的其他人。
