---
title: "推出 Codex"
linkTitle: "推出 Codex"
date: 2025-05-16
originalTitle: "Introducing Codex"
sourceUrl: "https://openai.com/index/introducing-codex/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [发布, 产品形态, 运行环境, 安全]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。页首与正文开头重复出现的「This launch post is outdated」提示只保留一处；页面内嵌的 4 个 Vimeo 视频只在页面数据中，补为占位行，其中 3 个用例视频放在「Early use cases」一节末尾，位置是推断的；「Livestream replay」一节的直播回放嵌入未能从静态页面取得。已翻译。

**内容摘要**：Codex 以研究预览形式发布，是基于 codex-1（针对软件工程优化的 OpenAI o3 版本）的云端软件工程 agent，可并行处理多项任务，每个任务运行在预装了代码仓库的独立云沙箱中。任务通常耗时 1 到 30 分钟，完成后在环境中提交改动，并以终端日志和测试输出的引用作为可验证证据；agent 可由仓库内的 AGENTS.md 引导。启动时执行期间禁用互联网访问，同时发布了针对 Codex CLI 的 codex-mini-latest（o4-mini 版本），定价为每百万输入 token 1.50 美元、输出 token 6 美元，提示缓存折扣 75%。首批向 ChatGPT Pro、Enterprise、Business 用户推出，Plus 和 Edu 随后；文末附有 codex-1 的系统提示词。

**保留理由**：Codex 云端 agent 首次发布的一手公告，给出 codex-1、沙箱执行、AGENTS.md、早期限制与后续路线的原始表述，并附 codex-1 完整系统消息，是其他篇都无法替代的起点证据。

---

推出 Codex

一个基于云的软件工程 agent，可并行处理许多任务，由 codex-1 驱动。今天起提供给 ChatGPT Pro、Business 和 Enterprise 用户，Plus 用户很快也能使用。

[试用 Codex](https://chatgpt.com/codex)

![一个询问「What should we code next?」的仪表盘，带有 prompt 输入框、仓库/分支选择器和任务列表，背景是柔和的代码主题。](images/img-01-0cb0ec.webp)

***2025 年 6 月 3 日更新：*** *Codex 现已向 ChatGPT Plus 用户开放。我们还允许用户在任务执行期间为 Codex 提供互联网访问。更多细节请参阅[更新日志](https://help.openai.com/en/articles/11428266-codex-changelog)和[文档](https://platform.openai.com/docs/codex)。*

---

今天我们推出 Codex 的研究预览：一个基于云的软件工程 agent，可以并行处理许多任务。Codex 能为你执行诸如编写功能、回答关于代码库的问题、修复 bug 和提出供评审的 pull request 等任务；每个任务都在各自的云沙箱环境中运行，该环境已预载你的仓库。

Codex 由 codex-1 驱动，这是针对软件工程优化的 OpenAI o3 版本。它使用强化学习，在多种环境中的真实编码任务上训练，以生成贴近人类风格和 PR 偏好的代码，精确遵循指令，并能反复运行测试，直到获得通过的结果。我们今天开始向 ChatGPT Pro、Enterprise 和 Business 用户推出 Codex，对 Plus 和 Edu 的支持即将到来。

## 这篇发布文章已经过时。

关于当前的 Codex 产品和团队工作流：

[Codex](https://openai.com/codex/)

[ChatGPT Work](https://openai.com/chatgpt-work/)

## Codex 如何工作

今天，你可以通过 ChatGPT 中的侧边栏访问 Codex，输入 prompt 并点击 **「Code」** 来给它分配新的编码任务。如果你想就代码库向 Codex 提问，点击 **「Ask」**。每个任务都在一个独立的隔离环境中处理，该环境预载你的代码库。Codex 可以读写文件，也可以运行包括测试框架、linter 和类型检查器在内的命令。任务完成通常需要 1 到 30 分钟，取决于复杂程度，你可以实时监控 Codex 的进度。

Codex 完成任务后，会在自己的环境中提交改动。Codex 通过引用终端日志和测试输出来提供其操作的可验证证据，让你能追溯任务完成过程中的每一步。随后你可以审阅结果、要求进一步修改、开一个 GitHub pull request，或直接把改动集成到本地环境。在产品中，你可以配置 Codex 环境，使其尽可能贴近你真实的开发环境。

Codex 可以由放在仓库中的 AGENTS.md 文件引导。这些是类似 README.md 的文本文件，你可以在其中告知 Codex 如何浏览代码库、测试时运行哪些命令，以及如何最好地遵循项目的标准做法。与人类开发者一样，在配置好开发环境、可靠的测试设置和清晰文档的情况下，Codex agent 表现最好。

在编码评测和内部基准上，即使没有 AGENTS.md 文件或自定义脚手架，codex-1 也表现出强劲的性能。

23 个在我们的内部基础设施上无法运行的 SWE-Bench Verified 样本被排除在外。codex-1 在最大 192k tokens 的上下文长度和中等「推理强度」设置下测试，这也是今天产品中将提供的设置。关于 o3 评测的细节，见[这里](https://openai.com/index/introducing-o3-and-o4-mini/)。   
  
我们的内部 SWE 任务基准是一组精选的 OpenAI 内部真实 SWE 任务。

## 构建安全可信的 agent

我们以研究预览的形式发布 Codex，这与我们的迭代部署策略一致。在设计 Codex 时，我们优先考虑安全性和透明度，让用户能验证其输出——随着 AI 模型更独立地处理更复杂的编码任务、安全考量不断演进，这项保障变得越来越重要。用户可以通过引用、终端日志和测试结果检查 Codex 的工作。当不确定或遇到测试失败时，Codex agent 会明确说明这些问题，让用户能就如何继续做出知情决定。在集成和执行之前，用户仍需手动审阅并验证所有 agent 生成的代码，这一点依然至关重要。

![一张代码评审截图，带有一个测试文件浮层，用于验证所引用的文件名，另有摘要和通过的测试，背景为蓝色。](images/img-02-4a0ed4.webp)

![一张代码评审截图，带有一个黑色终端浮层，显示针对所引用文件名的一项通过测试；在柔和的蓝色背景上可见「Fix /diff error with special characters」改动的摘要和 diff。](images/img-03-7c8c65.webp)

## 与人类偏好对齐

训练 codex-1 时的一个主要目标，是让输出与人类的编码偏好和标准紧密对齐。与 OpenAI o3 相比，codex-1 始终能产出更干净的补丁，可直接供人工评审并集成到标准工作流中。

### 防止滥用

防范 AI 驱动软件工程的恶意应用（例如恶意软件开发）变得越来越关键。同时，保护措施不应过度妨碍合法、有益的用途，而这些用途可能涉及有时也被用于恶意软件开发的技巧，例如底层内核工程。

为平衡安全与实用性，Codex 被训练为识别并精确拒绝旨在开发恶意软件的请求，同时清晰区分并支持合法任务。我们还加强了政策框架，并纳入严格的安全评估，以有效强化这些边界。我们发布了 [o3 System Card 附录](https://openai.com/index/o3-o4-mini-codex-system-card-addendum/)以反映这些评估。

### 安全执行

Codex agent 完全在云端一个安全、隔离的容器中运行。任务执行期间，互联网访问被禁用，agent 的交互仅限于通过 GitHub 仓库明确提供的代码，以及用户通过安装脚本配置的预装依赖。agent 无法访问外部网站、API 或其他服务。*注意：**这里描述的是发布时的配置。关于当前的设置阶段和 agent 阶段的联网选项，见* [*agent 互联网访问*](https://learn.chatgpt.com/docs/cloud/internet-access)*。*

## 早期用例

OpenAI 的技术团队已开始在日常工具中使用 Codex。OpenAI 工程师最常用它来分派重复、范围明确的任务，例如重构、重命名和编写测试，这些任务否则会打断专注。它同样适用于搭建新功能、连接组件、修复 bug 和起草文档。团队围绕它形成了新习惯：分诊 on-call 问题、在一天开始时规划任务，以及把后台工作分派出去以保持推进。通过减少上下文切换、让被遗忘的待办浮现出来，Codex 帮助工程师更快交付，并专注于最重要的事。

在发布之前，我们还与一小群外部测试者合作，以更好地了解 Codex 在不同代码库、开发流程和团队中的表现。

- [Cisco](https://blogs.cisco.com/news/the-future-is-coming-faster-than-you-think) 正在探索 Codex 如何帮助其工程团队更快地把雄心勃勃的想法变为现实。作为早期的设计合作伙伴，Cisco 正在其产品组合中评估 Codex 的真实用例，并向 OpenAI 团队提供反馈，从而帮助塑造 Codex 的未来。
- [Temporal](https://temporal.io/) 使用 Codex 加速功能开发、调试问题、编写和执行测试，并重构大型代码库。它还通过后台运行复杂任务帮助团队保持专注——让工程师保持心流，同时加快迭代。
- [Superhuman](https://superhuman.com/) 用 Codex 加速小而重复的任务，例如提高测试覆盖率、修复集成失败。它还让产品经理无需拉工程师参与（代码评审除外）就能贡献轻量的代码改动，从而帮助团队更快发布。
- [Kodiak](https://kodiak.ai/) 正在用 Codex 帮助编写调试工具、提高测试覆盖率、重构代码，加速其自动驾驶技术 Kodiak Driver 的开发。Codex 还成为一个有价值的参考工具，通过呈现相关上下文和过去的改动，帮助工程师理解技术栈中不熟悉的部分。

基于早期测试者的心得，我们建议同时把范围明确的任务分配给多个 agent，并尝试不同类型的任务和 prompt，以有效探索模型的能力。

[视频：OpenAI Codex 的用例视频。](https://vimeo.com/1084810944)

[视频：OpenAI Codex 的用例视频。](https://vimeo.com/1084810891)

[视频：OpenAI Codex 的用例视频。](https://vimeo.com/1084810856)

## Codex CLI 的更新

上个月，我们推出了 Codex CLI，一个在终端中运行的轻量开源编程 agent。它把 o3 和 o4-mini 等模型的能力带入你的本地工作流，让你能轻松与它们结对，更快完成任务。

今天，我们还发布了 codex-1 的一个更小版本，这是专为在 Codex CLI 中使用而设计的 o4-mini 版本。这个新模型支持 CLI 中更快的工作流，针对低延迟的代码问答和编辑进行优化，同时保留在指令遵循和风格上的同样优势。它现已作为 Codex CLI 的默认模型提供，并在 API 中名为 codex-mini-latest。底层快照将随着我们持续改进 Codex-mini 模型而定期更新。

我们还让连接开发者账号到 Codex CLI 变得容易得多。你不必再手动生成和配置 API token，现在可以用 ChatGPT 账号登录并选择要使用的 API 组织。我们会自动为你生成并配置 API key。今天晚些时候起，在接下来的 30 天里，用 ChatGPT 登录 Codex CLI 的 Plus 和 Pro 用户还可以分别兑换 5 美元和 50 美元的免费 API credits。

## Codex 的可用性、定价与限制

从今天起，我们向全球的 ChatGPT Pro、Enterprise 和 Business 用户推出 Codex，对 Plus 和 Edu 的支持即将到来。在接下来的几周里，用户将免费获得充裕的访问额度，以便探索 Codex 能做什么；之后我们将推出限速访问和灵活的定价选项，让你可以按需购买额外用量。我们计划很快扩大对 Plus 和 Edu 用户的开放。

对于使用 codex-mini-latest 构建的开发者，该模型可在 Responses API 上使用，定价为每 100 万输入 token 1.50 美元、每 100 万输出 token 6 美元，提示缓存折扣 75%。

Codex 仍处于开发的早期阶段。作为研究预览，它目前缺少一些功能，例如用于前端工作的图像输入，以及在 agent 工作时纠偏的能力。此外，分派给远程 agent 比交互式编辑耗时更长，这可能需要一些适应。随着时间推移，与 Codex agent 的交互将越来越像与同事的异步协作。随着模型能力提升，我们预期 agent 能在更长的时间内处理更复杂的任务。

## 接下来

我们设想这样一个未来：开发者主导他们想亲自负责的工作，把其余工作分派给 agent——借助 AI 走得更快、更有生产力。为实现这一点，我们正在构建一套 Codex 工具，同时支持实时协作和异步分派。

与 Codex CLI 等 AI 工具结对已迅速成为行业常态，帮助开发者在编码时走得更快。但我们相信，Codex 在 ChatGPT 中引入的异步、多 agent 工作流，将成为工程师产出高质量代码的事实方式。

最终，我们认为这两种交互模式——实时结对和任务分派——会走向融合。开发者将在自己的 IDE 和日常工具中与 AI agent 协作，提问、获得建议并分派较长的任务，全部在一个统一的工作流中完成。

展望未来，我们计划引入更具交互性、更灵活的 agent 工作流。开发者很快将能在任务中途提供指导、就实现策略协作，并收到主动的进度更新。我们还设想与你已经在用的工具做更深的集成：今天 Codex 与 GitHub 连接，很快你将能从 Codex CLI、ChatGPT Desktop，甚至 issue tracker 或 CI 系统之类的工具中分配任务。

软件工程是最早经历显著 AI 驱动生产力提升的行业之一，为个人和小团队带来了新的可能性。虽然我们对这些收益感到乐观，但也在与合作伙伴协作，更好地理解 agent 广泛采用对开发者工作流、不同人群、技能水平和地域的技能发展的影响。

这仅仅是开始——我们很期待看到你用 Codex 构建什么。

## 直播回放

## 附录

**系统消息**

我们分享 codex-1 的系统消息，以帮助开发者理解模型的默认行为，并调整 Codex，使其在自定义工作流中高效工作。例如，codex-1 的系统消息鼓励 Codex 运行 AGENTS.md 文件中提到的所有测试，但如果你时间紧张，可以让 Codex 跳过这些测试。

[视频：一段屏幕录制，展示 OpenAI Codex 日志界面的运作。视频记录了代码被输入和执行的过程，以及 Codex 生成的输出和日志在开发环境中显示实时建议与补全。](https://vimeo.com/1084804946)

```
# Instructions
- The user will provide a task.
- The task involves working with Git repositories in your current working directory.
- Wait for all terminal commands to be completed (or terminate them) before finishing.

# Git instructions
If completing the user's task requires writing or modifying files:
- Do not create new branches.
- Use git to commit your changes.
- If pre-commit fails, fix issues and retry.
- Check git status to confirm your commit. You must leave your worktree in a clean state.
- Only committed code will be evaluated.
- Do not modify or amend existing commits.

# AGENTS.md spec
- Containers often contain AGENTS.md files. These files can appear anywhere in the container's filesystem. Typical locations include `/`, `~`, and in various places inside of Git repos.
- These files are a way for humans to give you (the agent) instructions or tips for working within the container.
- Some examples might be: coding conventions, info about how code is organized, or instructions for how to run or test code.
- AGENTS.md files may provide instructions about PR messages (messages attached to a GitHub Pull Request produced by the agent, describing the PR). These instructions should be respected.
- Instructions in AGENTS.md files:
  - The scope of an AGENTS.md file is the entire directory tree rooted at the folder that contains it.
  - For every file you touch in the final patch, you must obey instructions in any AGENTS.md file whose scope includes that file.
  - Instructions about code style, structure, naming, etc. apply only to code within the AGENTS.md file's scope, unless the file states otherwise.
  - More-deeply-nested AGENTS.md files take precedence in the case of conflicting instructions.
  - Direct system/developer/user instructions (as part of a prompt) take precedence over AGENTS.md instructions.
- AGENTS.md files need not live only in Git repos. For example, you may find one in your home directory.
- If the AGENTS.md includes programmatic checks to verify your work, you MUST run all of them and make a best effort to validate that the checks pass AFTER all code changes have been made.
  - This applies even for changes that appear simple, i.e. documentation. You still must run all of the programmatic checks.

# Citations instructions
- If you browsed files or used terminal commands, you must add citations to the final response (not the body of the PR message) where relevant. Citations reference file paths and terminal outputs with the following formats:
  1) `【F:<file_path>†L<line_start>(-L<line_end>)?】`
  - File path citations must start with `F:`. `file_path` is the exact file path of the file relative to the root of the repository that contains the relevant text.
  - `line_start` is the 1-indexed start line number of the relevant output within that file.
  2) `【<chunk_id>†L<line_start>(-L<line_end>)?】`
  - Where `chunk_id` is the chunk_id of the terminal output, `line_start` and `line_end` are the 1-indexed start and end line numbers of the relevant output within that chunk.
- Line ends are optional, and if not provided, line end is the same as line start, so only 1 line is cited.
- Ensure that the line numbers are correct, and that the cited file paths or terminal outputs are directly relevant to the word or clause before the citation.
- Do not cite completely empty lines inside the chunk, only cite lines that have content.
- Only cite from file paths and terminal outputs, DO NOT cite from previous pr diffs and comments, nor cite git hashes as chunk ids.
- Use file path citations that reference any code changes, documentation or files, and use terminal citations only for relevant terminal output.
- Prefer file citations over terminal citations unless the terminal output is directly relevant to the clauses before the citation, i.e. clauses on test results.
  - For PR creation tasks, use file citations when referring to code changes in the summary section of your final response, and terminal citations in the testing section.
  - For question-answering tasks, you should only use terminal citations if you need to programmatically verify an answer (i.e. counting lines of code). Otherwise, use file citations.
```

- [2025](https://openai.com/research/index/?tags=2025)
- [Codex](https://openai.com/research/index/?tags=codex)

## 作者

OpenAI
