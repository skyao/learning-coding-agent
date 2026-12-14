---
title: "OpenAI Codex 评测：2025 年值得用吗？"
linkTitle: "Codex 研究预览评测"
date: 2025-05-18
originalTitle: "OpenAI Codex Review: Is It Worth It in 2025?"
sourceUrl: "https://zackproser.com/blog/openai-codex-review"
author: "Zachary Proser"
publisher: "zackproser.com（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [实测评测, 运行环境, 协作流程]
products: [codex]
dateNote: "date 取页面内嵌数据的 date 字段。"
---

{{< source-info >}}

**收录说明**：Zachary Proser 的个人博客（作者自述在 WorkOS 做应用 AI），写的是云端 Codex 研究预览期的使用体验；作者 2026 年另写了回访（另收为「OpenAI Codex 评测 2026」）。直接下载网页，用 extract.py 抽取；删去页首指向新版评测的提示、目录、文末作者简介与评论区。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者试用研究预览期的 Codex 后写成评测：需要 Pro 订阅（200 美元/月）、开启多因素认证并为组织授权 Codex GitHub 应用，Codex 把仓库克隆进自己的沙箱运行命令、创建分支。作者喜欢的是可并行排入大量任务、手机上也能用、在聊天里追问、查看日志、一键开 PR。待改进的是启动任务和开 PR 会无故失败、满意到直接开 PR 的比例体感约 40-60%、在已有分支上多轮更新很别扭、沙箱断网使安装新依赖无法完成。结论是目前适合清理琐碎的维护任务，大型重构和功能开发仍在 IDE 里做。

**保留理由**：云端 Codex 发布初期的一手使用记录，可与同一作者一年后的回访对照。

---

![我上手体验了 OpenAI 的 Codex 研究预览版。以下是我的看法……](images/img-01-eec51f.webp)

我想要的交互界面，以及我还得再等等的性能……

## 目录

- [Codex：它如何工作](#codex-how-it-works)
- [我喜欢 Codex 的地方](#things-i-like-about-codex)
  - [意识与欲望是多线程的](#consciousness-and-desire-are-multi-threaded)
  - [我认为它最终会支持我梦寐以求的无线工作流](#i-think-this-will-eventually-support-my-dream-untethered-workflow)
  - [在聊天里追问](#follow-ups-via-chat)
  - [看起来不错——发出去！](#looks-good---ship-it)
  - [监控日志与任务进度](#monitor-logs-and-progress-of-tasks)
- [我期待改进的地方](#things-im-waiting-on-to-improve)
  - [错误处理很差](#poor-error-handling)
  - [代码质量与一次性任务执行](#code-quality-and-one-shot-task-execution)
  - [已有分支上的多轮更新](#multi-turn-updates-on-a-branch)
  - [执行沙箱缺少网络连接](#lack-of-network-connectivity-in-execution-sandboxes)
- [它为我解锁了疯狂的生产力提升吗？](#did-it-unlock-insane-productivity-gains-for-me)

## Codex 是怎么工作的

Codex 目前是聊天优先的体验。你需要被邀请，或付费订阅 Pro（每月 200 美元）才能获得访问权限。

![Codex 现在是聊天优先的体验](images/img-02-809cc5.webp)

获得访问权限后，第一步是启用多因素认证，这是使用 Codex 的前提。接下来，你为你希望它协作的每个组织授权 Codex GitHub 应用。

然后 Codex 会把你的仓库克隆到它自己的沙箱中，以便代替你运行命令、创建分支。

如果你维护着几十个公开和私有仓库，这套设置非常棒，因为你可以不停留在界面之外就在项目之间切换、为每个项目排队任务。

如果你只有一两个仓库，这套开销可能比直接让 LLM 帮忙、或在 Cursor 这类 AI 驱动的编辑器里干活感觉更重。

在你已经在写作的应用里试试 Wispr Flow。你可以免费开始，如果你订阅，我可能会获得佣金。[See Wispr Flow](https://ref.wisprflow.ai/zack-proser)

## 我喜欢 Codex 的地方

### 意识与欲望是多线程的

Codex 感觉就是为我设计的。

这种 GitHub 连接让你可以指定当前指令针对哪个仓库、哪个分支，因为主聊天界面被设想成一个你可以把一天的任务快速连发进去、并行启动多个任务的地方。

![一个真实的 Codex 任务](images/img-03-a58654.webp)

我通读了一遍 Codex 最佳实践指南，它鼓励你按需启动尽可能多的任务。当前的速率限制支持你这样做。

这是我最喜欢 Codex 的一点，也是平台改进过程中我最期待的，因为这跟我的工作方式很合拍。

![让 Codex 解决一个合并问题](images/img-04-bce11e.webp)

等我开始工作时，我通常已经有一长串想完成的条目，所以用自然语言并行启动一大堆任务，感觉是个合理的交互方式。

### 我认为它最终会支持我梦寐以求的无线工作流

正如我在 [Walking and talking with AI in the woods](https://zackproser.com/blog/walking-and-talking-with-ai) 中写到的，理想情况下我想在办公室开始一天的工作，启动一堆任务，把一些计划理清，然后出门去大自然里长时间散步。

Codex 现在就能在手机上使用：

![Codex 甚至可以在手机上使用](images/img-05-5a2be1.webp)

我认为，最终当一些粗糙的边角被磨平之后，Codex 会支持我和其他人在离开工位的情况下有效完成工作。

![Codex 和类似工具最终会支持那些希望离开工位也能高效工作的从业者](images/img-06-e5c832.webp)

如果你想看我如何把 Codex 作为一个完整的端到端智能体系统、融入我其余开发工作流，请看我在 DevSecCon 2025 的主题演讲：

### 在聊天里追问

初始任务运行一段时间后，你可以点进去查看进度、查看日志，并通过一个非常熟悉的聊天界面提出后续请求。

![Codex 提供熟悉的聊天界面](images/img-07-59453e.webp)

### 看起来不错——发出去！

![一旦你满意，Codex 可以帮你开 PR](images/img-08-a82614.webp)

一旦你对某个分支上的改动满意，就可以让 Codex 为你开一个 PR，它会自动填好描述。

![Codex 正忙着为你开拉取请求](images/img-09-6838bf.webp)

### 监控日志与任务进度

你可以进入任何任务，不仅能看到聊天面板，还能看到原始日志，日志显示 Codex 为做改动而启动的命令和 shell。

![通过 Codex 启动一个新环境](images/img-10-130d1d.webp)
如果 Granola 适合你的会议场景，我的链接可以让新用户免费用前三个月。有人注册时我可能会获得佣金。[See Granola](https://go.granola.ai/zack-proser)

## 我期待改进的地方

### 错误处理很差

启动任务会失败。开拉取请求会失败。

为什么？

![Codex 目前表现出错误处理粗糙或不完整的迹象](images/img-11-419a2b.webp)

谁知道呢。

### 代码质量与一次性任务执行

写这篇文章时，我已经试用 Codex 大约 3 天。我还没注意到 Codex 模型的性能有明显差异，OpenAI 解释说它源自 GPT-3，精通 12 种以上编程语言。

眼下，我感觉并行启动多个任务时，大约有 40-60% 的概率我对结果足够满意、会点「Open PR」按钮而不是要求改动。

到目前为止，Codex 非常适合批量发出维护级别的更新：小幅文案调整、样式改动和其他小杂活。我试着让它做更大的重构，体验很快就变得笨重。当前的工作流想为每次迭代都开一个新的拉取请求，这意味着往已有分支推送后续提交往好了说也很别扭。

### 已有分支上的多轮更新

更新已有的 PR 很难受。

你无法弄清改动何时或是否会推送到已有分支，而且现在这个应用鼓励你创建更多拉取请求。这让多步重构很棘手，因为你无法在 Codex 里可靠地在同一分支上反复迭代。在这变得顺畅之前，我打算主要用它来做能一次交付的快速胜利。

### 执行沙箱缺少网络连接

先说清楚，我理解这是有意为之的设计选择。它缓解了远程代码执行漏洞等问题。

目前这挡住了很多在职开发者会想用 Codex 完成的任务，具体就是通过安装更新的包版本、并在过程中重新生成相关 lockfile 来解决烦人的依赖问题。

Codex 现在上不了网，但它确实把你的仓库新鲜克隆好并提供给它的执行环境。

这意味着即使你要求，它也无法执行 `pnpm add @tar-fs@latest`。所以眼下，我还是会把那些分支拉下来在本地修，或者在支持该命令的 PR 上评论 `@dependabot rebase`。

在你已经在写作的应用里试试 Wispr Flow。你可以免费开始，如果你订阅，我可能会获得佣金。[See Wispr Flow](https://ref.wisprflow.ai/zack-proser)

## 它为我解锁了疯狂的生产力提升吗？

还没有，但我能看出在以下情况之后就会：

- 更多任务变得可以一次完成，靠进一步的打磨、模型训练，或者甚至是针对不同任务在不同模型之间多路复用的能力
- 围绕打开并向已有分支推送以更新已经打开的拉取请求的开发体验得到改善
- Codex 支持更多与 OpenAI 平台其他能力的集成，例如生成图片
- Codex（可能）更多成为人类主要在其上工作的高层编排与信号层

目前，Codex 对于在一天开始时清理低优先级但数量多、繁琐的维护任务和小更新很有用。

对于重要的重构或功能开发，我在带可选 LLM 辅助的 IDE 里自己做仍然更好。

![我相信即将到来的改进很快会让 Codex 更好用](images/img-12-00d5f7.webp)

我相信不久之后我就能把 Codex 当作一个理想的界面，用来开始一天的工作，并持续关注哪些事情需要处理、接下来要做什么。
