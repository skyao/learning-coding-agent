---
title: "Codex 文档：在 Codex 中提示 GPT-6.2"
linkTitle: "提示 GPT-6.2"
date: 2026-12-15
originalTitle: "Prompting GPT-6.2 in Codex"
sourceUrl: "https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 上下文工程, 多智能体, Agent 循环]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面给出在 Codex 中为 GPT-6.2 模型系列（包括 GPT-6.2 Astra 与 GPT-6.2 Sol）编写提示的建议，称相比 GPT-6 Astra，GPT-6.2 Astra 的第一版结果更接近可直接使用，代码更易读易审、文字更直接、视觉作品更丰富。建议像对熟悉项目的同事那样描述需求，并告诉 Codex 审查时会看什么，同时按调查深度选择 reasoning effort：快速调查可用 Medium，追踪一个疑似原因跨多个系统可用 High，多个原因可能相互作用时可考虑 Extra High。任务有多个可独立推进的部分时，让 Codex 按需使用 subagents，也可把这类指令写进相关 skill 或 AGENTS.md，而 Ultra 模式下 Codex 会自行决定何时引入 subagents。视觉任务建议提供参考图或让 Codex 用 GPT Image 创建参考，再让 Codex 按人们实际看到的尺寸审查结果并测试交互；AGENTS.md 应保持精简，只写 Codex 无法从代码、测试或文档推断的项目要求与约定，多 agent 共用机器时要考虑并发构建或测试对 CPU 和内存的占用，并在结束时停止后台任务、删除临时文件。

**保留理由**：官方针对 GPT-6.2 Astra/Sol 的 Codex 提示指南，涵盖 reasoning effort 选择、subagents 并行、视觉参考迭代和精简 AGENTS.md 等具体建议。

---

在 Codex 中提示 GPT-6.2

与 GPT-6 Astra 相比，GPT-6.2 Astra 通常能给出更接近你乐于直接使用的第一版结果。它的代码更易读易审，文字更快切入重点。它的视觉作品也更丰富。在一张幻灯片上，排版会把你的视线引向真正重要的对比。在 3D 场景中，纹理和光照等细节让作品更有特色。

这些提示技巧适用于整个 GPT-6.2 模型系列，包括 GPT-6.2 Astra 和 GPT-6.2 Sol。像向一位了解项目的同事提需求那样描述你需要什么，然后告诉 Codex **你在审查作品时会看什么**。如果某个图标需要在 24 像素的工具栏中可辨认，就说出来。Codex 可以借鉴现有图标的风格，并判断在那种尺寸下还能呈现多少细节。

## 让推理强度与任务匹配

更高的推理强度（reasoning effort）可以帮助模型坚持完成一项长时间运行的任务直到最后检查，即使你需要的答案只有几行。告诉它什么算完成，以及你希望它在哪些地方穷尽。如果团队需要一项建议，这可能意味着沿着一条有希望的线索追查得足够远，以对照竞争性解释进行检验。

根据调查的深度选择[推理强度](https://learn.chatgpt.com/docs/models?surface=app#app-pick-a-reasoning-effort)。快速调研可以使用 **Medium**。即使只是跨多个系统追踪一个疑似原因，也可能值得使用 **High**。当多个原因可能相互作用、调查需要逐一考虑时，考虑 **Extra High**。

## 使用子代理进行并行工作

当一项任务有几个可以独立推进的部分时，告诉 Codex [**按需使用子代理（subagents）**](https://learn.chatgpt.com/docs/agent-configuration/subagents#triggering-subagent-workflows)。这赋予 Codex 权限，让它决定何时并行工作会有帮助，以及如何划分任务。

如果同类工作经常出现，把这条指令写进相关的[技能（skill）](https://learn.chatgpt.com/docs/build-skills)或 `AGENTS.md`，并说明何时适用。例如，对于研究类技能，它可能适用于包含多个独立问题的请求。

使用 [**Ultra**](https://learn.chatgpt.com/docs/models?surface=app#app-know-when-to-use-max-or-ultra) 时，Codex 会自行决定何时引入子代理。把它留给那些特别宏大且能清晰拆分的工作，例如一个开放式研究项目，包含多个问题，每个问题都值得深入调查。每个智能体在追踪其中一个问题时可以保留自己的工作上下文。

## 给 Codex 提供视觉参考和迭代空间

当你心里有特定的外观时，参考图可以展示形状如何组合、哪些颜色突出，以及视线应该先落在哪里。从你的设计软件中分享一张，或让 Codex 用 [GPT Image](https://learn.chatgpt.com/docs/image-generation#generate-or-edit-an-image) 创建一张。参考图捕捉到想要的外观后，让它构建素材（asset）、渲染，并对照参考图进行细化。

让 Codex **在人们实际会看到的尺寸下**审查结果。在大幅渲染图中看起来不错的细节，可能在最终产品中消失。如果结果可交互，让它尝试它应该支持的操作。

[SVG &amp; 3D Design plugin](https://chatgpt.com/plugins/Plugin_13c5903473e081919917a1070fad1dd1) 包含一个技能，指引 Codex 为可编辑插图和 3D 模型完成这一流程。

## 保持 `AGENTS.md` 精简

使用 [`AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md) 记录 Codex 无法从代码、测试或文档推断的项目要求和约定。当项目依赖某个工作流时，把工作流也写进去。把关于如何完成工作的常规决策留给 Codex。

[Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments#start-a-task-in-codex-cloud) 中的每个任务都有自己的虚拟机。如果你在 Codex 工作时继续使用自己的电脑，用你个人的 `~/.codex/AGENTS.md` 引导它使用能让你继续工作的工具。例如，为了快速查邮件，鼓励 Codex 使用可用的邮件连接器，这样你正在使用的应用就能保持焦点。

当多个智能体共享同一台机器时，让每个智能体考虑它需要同时运行多少次构建或测试，并尽可能为其他工作留出 CPU 和内存。当某项要求高的任务需要时，给它使用整台机器的空间。任务收尾时，让每个智能体停止它启动的后台任务，并在不再需要时删除它创建的临时文件。
