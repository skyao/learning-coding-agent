---
title: "推出 Codex 升级"
linkTitle: "Codex 升级与 GPT-5-Codex"
date: 2025-09-15
originalTitle: "Introducing upgrades to Codex"
sourceUrl: "https://openai.com/index/introducing-upgrades-to-codex/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [发布, 模型, 产品形态, 协作流程]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 4 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。已翻译。

**内容摘要**：发布 GPT-5-Codex，这是针对 Codex 中 agentic coding 进一步优化的 GPT-5 版本，是云端任务和代码评审的默认模型，测试中可连续独立工作超过 7 小时。在 OpenAI 员工流量中，按生成 token 排序最低 10% 的用户轮次，GPT-5-Codex 比 GPT-5 少用 93.7% 的 token。同时重做了 Codex CLI（图片输入、待办列表、网页搜索、MCP、三档审批模式），推出 IDE 扩展，并通过缓存容器将云端新任务和后续任务的中位完成时间缩短 90%。GitHub 代码评审支持 PR 从草稿变为就绪时自动评审，也可用 “@codex review” 触发；Codex 已包含在 ChatGPT Plus、Pro、Business、Edu、Enterprise 套餐中。

**保留理由**：GPT-5-Codex 发布与 Codex 统一为 CLI、IDE、云端、GitHub、iOS 多入口产品的官方说明，提供三档审批模式、代码评审机制和套餐覆盖范围的原始表述。

---

推出 Codex 升级

Codex 刚刚变得更快、更可靠，也更擅长实时协作和在你开发的任何地方独立处理任务——无论通过终端、IDE、网页，还是你的手机。

[$ npm i -g @openai/codex](#)

![柔和的蓝色背景上漂浮着代码片段，背景中有模糊的花朵形状，中央有一个状态框，显示绿色「Open」标签以及 +27 行新增和 -15 行删除。](images/img-01-dde2c2.webp)

***2025 年 9 月 23 日更新**：*GPT‑5‑Codex 现在向通过 API 密钥使用 Codex 的开发者提供（除了向通过 ChatGPT 订阅使用 Codex 的开发者提供之外）。GPT‑5 Codex 的价格与 GPT‑5 相同，且仅在 Responses API 中提供。底层模型快照将定期更新。详情请查看 Codex 的[*开发者文档*](http://platform.openai.com/docs/models/gpt-5-codex)和[*更新日志*](https://developers.openai.com/codex/changelog)。*

今天，我们发布 GPT‑5‑Codex——这是 GPT‑5 的一个版本，针对 Codex 中的智能体编码做了进一步优化。GPT‑5‑Codex 的训练聚焦真实世界软件工程工作；它既能胜任快速的交互式会话，也能独立攻坚长时间、复杂的任务。它的代码评审能力能在问题上线前发现关键 bug。GPT‑5‑Codex 在你使用 Codex 的所有地方都可用——它是云端任务和代码评审的默认模型，开发者也可以选择通过 Codex CLI 和 IDE 扩展在本地任务中使用它。

自我们 4 月首次推出 [Codex CLI](https://github.com/openai/codex)、5 月推出 [Codex](https://openai.com/index/introducing-codex/) 网页版以来，Codex 已逐步演变为更有效的编码协作者。两周前，我们把 Codex 统一为一个由你的 ChatGPT 账户连接的单一产品体验，让你能在本地环境和云端之间无缝迁移工作而不丢失上下文。Codex 现在在你开发的地方工作——你的终端或 IDE、网页、GitHub，甚至 ChatGPT iOS 应用。Codex 包含在 ChatGPT Plus、Pro、Business、Edu 和 Enterprise 方案中。

有了这些更新，Codex 更接近我们一直以来的目标——一个理解你的上下文、与你并肩工作、可靠地为团队承担工作的队友。

## GPT‑5‑Codex

GPT‑5‑Codex 是 GPT‑5 的一个版本，针对 Codex 中的智能体软件工程做了进一步优化。它基于复杂、真实的工程任务训练，例如从零构建完整项目、添加功能和测试、调试、执行大规模重构以及进行代码评审。它更易被引导，更好地遵循 [AGENTS.md](http://agents.md) 指令，产出更高质量的代码——你只需告诉它你需要什么，而不必写长长的风格或代码整洁度说明。

***SWE-bench Verified：*** *过去（包括 GPT‑5 发布时），我们报告的是 477 个 SWE-bench Verified 任务上的结果，因为有些任务无法在我们的基础设施上运行。此后我们修复了这个问题，现在报告全部 500 个任务。*

***代码重构任务：*** *我们的代码重构评测包含来自大型成熟仓库的重构类任务，涵盖 Python、Go 甚至 OCaml。一个示例任务是* [*Gitea 的以下 pull request*](https://github.com/go-gitea/gitea/commit/fd7d83ace60258acf7139c4c787aa8af75b7ba8c)，*它改动了 232 个文件、3,541 行，以把一个 ctx 变量贯穿应用逻辑。*

GPT‑5‑Codex 会根据任务复杂度更动态地调整它思考所花的时间。该模型结合了编码智能体的两项关键技能：在交互式会话中与开发者结对，以及在较长任务上持续、独立地执行。这意味着 Codex 在小型、定义明确的请求上或与你对话时会显得更敏捷，而在大型重构这类复杂任务上会工作更久。测试中，我们看到 GPT‑5‑Codex 在大而复杂的任务上一次独立工作超过 7 小时，迭代实现、修复测试失败，最终交付成功的实现。

在 OpenAI 员工的流量中，我们看到，对于按模型生成 token（包括隐藏推理和最终输出）排序后最低 10% 的用户轮次，GPT‑5‑Codex 比 GPT‑5 少用 93.7% 的 token。反过来，对最高的 10%，GPT‑5‑Codex 思考更多，花两倍的时间推理、编辑和测试代码，并进行迭代。

GPT‑5‑Codex 专门针对进行代码评审和发现关键缺陷做了训练。评审时，它会浏览你的代码库、推理依赖关系，并运行你的代码和测试以验证正确性。我们在流行开源仓库的近期提交上评估了代码评审表现。对每个提交，经验丰富的软件工程师评估评审意见的正确性和重要性。我们发现 GPT‑5‑Codex 的意见更不容易出错或不重要，能把用户更多的注意力留给关键问题。

GPT‑5‑Codex 是前端任务上可靠的伙伴。除了能创建美观的桌面应用，GPT‑5‑Codex 在创建移动网站时的人类偏好评测中也显示出显著进步。在云端工作时，它可以查看你提供的图片或截图作为输入，目视检查自己的进展，并向你展示其工作的截图。

GPT‑5‑Codex 是为 Codex CLI、Codex IDE 扩展、Codex 云端环境以及在 GitHub 中工作而专门构建的，同时也支持多用途的工具使用。与通用模型 GPT‑5 不同，我们建议只在 Codex 或类似 Codex 的环境中把 GPT‑5‑Codex 用于智能体编码任务。

## Codex 的更新

我们最近还做了一些更新，让 Codex 成为更好的结对程序员，包括重做的 Codex CLI 和新的 Codex IDE 扩展。

### Codex CLI

Codex CLI 是开源的，过去几个月社区的反馈对塑造它的演进极为宝贵。借助这些反馈，我们围绕智能体编码工作流重建了 Codex CLI，把我们的模型打造成更有能力、更可靠的伙伴。你现在可以直接在 CLI 中附上并分享图片——截图、线框图、示意图——就设计决策建立共享上下文，并得到你真正想要的东西。处理更复杂的工作时，Codex 现在用待办列表跟踪进展，并包含网页搜索和用于连接外部系统的 MCP 等工具，整体工具使用也更准确。

终端界面也升级了：工具调用和 diff 的格式更好，更易跟随。审批模式简化为三档：只读且需明确审批；自动模式，拥有完整工作区访问权限，但工作区之外需要审批；完全访问，可以读取任何位置的文件并运行有网络访问的命令。它还支持压缩对话状态，让更长会话更易管理。

[视频](https://vimeo.com/1118191410)

[视频](https://vimeo.com/1118191460)

查看 [Codex CLI 快速上手](https://developers.openai.com/codex/cli)了解更多。

### Codex IDE 扩展

Codex 在你已经工作的地方与你相会，包括你的 IDE。IDE 扩展把 Codex 智能体带入 VS Code、Cursor 和其他 VS Code 分支，让你能无缝预览本地改动并用 Codex 编辑代码。在 IDE 中使用 Codex 时，你可以写更短的提示并更快得到结果，因为 Codex 可以利用你打开的文件或选中的代码等上下文。

Codex IDE 扩展还让你在云端和本地环境之间顺畅迁移工作。你可以创建新的云端任务、跟踪进行中的工作、审阅已完成的任务，而不必离开编辑器。要做收尾修改，你可以在 IDE 中打开云端任务，Codex 会保持上下文。[快速上手](https://developers.openai.com/codex/ide)介绍了如何充分利用 IDE 扩展。

### Codex 云端

除了 Codex CLI，新的 IDE 扩展和 GitHub 集成让 Codex 云端智能体更贴近开发者工作流，因此你现在可以委派任务而不必离开编辑器或 GitHub。

在后台，我们也在持续改进云端基础设施的性能。通过缓存容器，我们把新任务和后续任务的中位完成时间缩短了 90%。Codex 现在还会扫描常见安装脚本并执行它们，从而自动搭建自己的环境；在可配置互联网访问的情况下，它还能在运行时按需运行 `pip install` 这类命令来获取依赖。

与在 CLI 和 IDE 扩展中一样，你现在可以用图片分享前端设计规格或说明 UI bug。在为你构建时，Codex 可以启动自己的浏览器，查看它构建的东西，迭代，并把结果截图附到任务和 GitHub PR 上。更多细节见[文档](https://developers.openai.com/codex/cloud)。

[视频](https://vimeo.com/1118189319)

### 代码评审

Codex 现在还包含经过训练、能发现关键缺陷的代码评审能力。与静态分析工具不同，它把 PR 声称的意图与实际 diff 对照，推理整个代码库和依赖关系，并执行代码和测试来验证行为。只有最细致的人类评审者才会对每个评审的 PR 投入这种程度的精力，所以 Codex 填补了这个空缺——帮助团队更早发现问题、减轻评审者负担，并更有信心地上线。

为 GitHub 仓库开启后，Codex 会在 PR 从草稿变为就绪时自动评审，并在 PR 上发布分析。如果它建议修改，你可以留在同一线程里让 Codex 实现。你也可以在 PR 中提及「@codex review」明确请求评审，并给它额外指引，例如「@codex review for security vulnerabilities」或「@codex review for outdated dependencies」。查看[快速上手](https://developers.openai.com/codex/cloud/code-review)了解如何为你的仓库设置代码评审。

在 OpenAI，Codex 现在评审我们绝大多数的 PR，每天发现数百个问题——往往在人工评审开始之前。它一直是 Codex 团队以更大信心快速推进的关键。

[视频](https://vimeo.com/1118191055)

### 开发者如何使用 Codex

## 构建安全可信的 AI 智能体

我们构建 Codex 时注重保护代码和数据不被外泄，并防范滥用。无论本地还是云端，Codex 默认在禁用[网络访问](https://platform.openai.com/docs/codex/agent-network)的沙箱环境中运行。这有助于确保 Codex 无法在你的计算机上采取有害操作，并降低来自不可信来源的提示注入风险。

Codex 可以在采取潜在危险操作前请求许可，并经过训练会运行命令来验证自己的输出。开发者可以自定义安全设置以匹配自己的风险承受能力。在云端，你可以把网络访问限制到可信域名。在 CLI 和 IDE 扩展中，开发者可以批准以完全访问运行的命令，或允许智能体使用网页搜索并连接 MCP 服务器。这会扩展智能体的能力，同时增加风险——在[这里](https://developers.openai.com/codex/security)了解更多如何安全地操作和管理 Codex。

我们始终鼓励开发者在做出改动或部署到生产环境之前审查智能体的工作。为帮助这一点，Codex 会为每个任务提供引用、终端日志和测试结果。虽然 Codex 代码评审有助于降低危险问题被部署到生产的风险（无论这些问题由人类还是智能体造成），我们始终建议把 Codex 作为额外的评审者——而不是取代人工评审。

与我们对 GPT‑5 的做法一致，我们决定把 GPT‑5‑Codex 在生物和化学领域视为 High capability，并实施了防护措施以尽量减少相关风险。在我们的[系统卡附录](https://openai.com/index/gpt-5-system-card-addendum-gpt-5-codex/)中阅读更多关于我们的评估和稳健安全做法的内容。

## 定价与可用性

Codex 包含在 ChatGPT Plus、Pro、Business、Edu 和 Enterprise 方案中。用量随你的方案扩展：Plus、Edu 和 Business 席位每周可覆盖几次专注的编码会话，而 Pro 可以支撑跨多个项目的完整工作周。

Business 方案可以购买额度，让开发者超出所含限额，而 Enterprise 方案提供共享额度池，你只为开发者实际使用的部分付费。在 ChatGPT 中了解更多用量限制，见[这里](https://developers.openai.com/codex/pricing)。

对于通过 API 密钥使用 Codex CLI 的开发者，我们计划很快在 API 中提供 GPT‑5‑Codex。

Codex 正成为我们一直设想的编码伙伴——更快、更可靠，并深度集成到你已经在用的工具中。我们期待看到你用它构建什么，并将继续改进 Codex，让它成为你最有雄心的项目中更好的队友。

- [2025](https://openai.com/research/index/?tags=2025)
- [Codex](https://openai.com/research/index/?tags=codex)

## 作者

OpenAI
