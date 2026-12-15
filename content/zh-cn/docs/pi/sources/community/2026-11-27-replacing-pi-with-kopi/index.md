---
title: "用 Kopi 替换 Pi"
linkTitle: "用 Kopi 替换 Pi"
date: 2026-11-27
originalTitle: "Replacing Pi with Kopi"
sourceUrl: "https://blow.sg/blog/kopi"
author: "Bryan Low"
publisher: "blow.sg（Bryan Low 个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环, 产品形态]
products: [pi]
dateNote: "date 取正文开头标注的发布日期（页面无结构化日期）。"
---

{{< source-info >}}

**收录说明**：Bryan Low 个人博客文章。直接下载网页，用 extract.py 抽取正文；删去标题、日期与标签栏，保留正文、代码块与配图；站内相对链接改为绝对地址；图片（博客 CDN 返回的 avif/webp 版本）下载到 images/。原文存为 original.md。

**内容摘要**：作者把 pi 换成自己写的 Kopi，它基于 Michael Kinsy 用 Go 实现的 pi 移植版 PiG。此前作者在 pi 上写的扩展约 9,000 行、测试 17,700 行，依赖 14 处未文档化行为，两个月内 pi 版本发布约十次，作者维护了 140 个读取已安装代码并匹配具体行的测试 pin；14 处中 8 处涉及 TUI，其余 6 处为 4 处插件、1 处替换 `AgentSession` 私有方法 `_startRun`、1 处读取 Codex 用量响应头。Kopi 将子代理、plan mode、权限和 OS 沙箱（macOS Seatbelt、Linux bwrap）内建，只有 `pigruntime` 一个包可导入 PiG，PiG 从 0.7 升到 0.8 约改了 140 行 Go。作者用 6 个已提交任务、每个任务每边 3 次（每边 18 次运行）做对比：双方 18 次均通过测试与检查，盲评合并时 pi 7 胜、Kopi 3 胜、8 平；Kopi 成本低 34%，顶层模型调用 88 次对 119 次，子代理调用 85 次对 153 次，速度快 32%。作者说明每边 18 次仍不是基准，比较的更多是两套配置而非单纯 harness。

**保留理由**：提供从 Pi 迁到 Go 移植项目 PiG 的工程账本（14 处覆盖、140 个 pin、维护成本）和 18 次对比的成本、调用次数与速度数据，具体说明极简内核加扩展架构在长期维护中的边界。

---

两个月前我[把 Codex 换成了 pi](https://blow.sg/blog/claude-code-codex-pi)。这个星期，pi 也走上了同样的路。
它被 Kopi 取代了——Kopi 是我在 PiG 之上写的编程智能体（coding agent），PiG 是 Michael Kinsy 用 Go 语言移植的 pi。

## 名字

**Kopi**：新加坡话里的咖啡。

这又是继 [Kup](https://blow.sg/blog/kup) 之后的另一个新加坡英语（Singlish）词，里面还藏着 pi。

如今关于编程智能体的一个笑谈是：工作就是发送一个提示词，去喝杯咖啡，回来点一下批准。Kopi 就是以中间那一步命名的。我甚至都不喝咖啡。

![Kopi 的吉祥物，一袋用紫色绳子扎起来的冰咖啡](images/img-01-da034f.avif)

Kopi peng，装在外带袋里的冰咖啡

## 问题

Pi 足够小，可以改动，所以我选了它。于是我就一直在改它。

我喜欢的是一个能像 Neovim 那样扩展的 harness 这个想法，而正是这样做让我弄清了自己在乎哪些交互。子代理、计划模式和权限都可以各自单独加上。它们如何协同工作则留给了我。

计划模式（plan mode）是个好例子。我看过的计划模式扩展——包括 pi 自带的示例——会阻止它们所运行会话中的编辑。我的扩展还得覆盖 pi-subagents 的子代理，它们可以作为自己的 pi 进程运行，所以我的扩展在 Unix socket 上运行了一个策略代理（policy broker），每个子代理都连接到它来获取自己的模式和审批。

让它们看起来像一个工具也需要同样的功夫。我的扩展重绘了每个插件的行，使它们保持一致。

到了 11 月，我的扩展大约有 9,000 行，另外还有 17,700 行测试。按我的方式来做，意味着在 14 处依赖 pi 及其插件中未文档化的行为，而 pi 的版本在两个月里变动了大约十次。

升级破坏其中某一处时没有任何东西会告诉我，所以唯一知道的办法就是检查。我最终维护了 140 个 pin，也就是读取已安装代码、用正则匹配每个覆盖所依赖的确切行的测试。

它能工作，但每次 pi 升级都变成了独立的一项工作。10 月有两次，pi 的发布还弄坏了 pi-subagents，直到后者跟上才恢复。

在 pi 上构建这一切的过程，让我弄清楚了自己想从一个 harness 得到什么，而到现在，我更希望它归我所有。

## 为什么不用 pi 的 SDK

Pi 有一个 SDK，所以显而易见的问题是：为什么不用它，保留 pi 的智能体，用 Node 写我自己的 TUI，并去掉那些覆盖？

于是我把那 14 处过了一遍并做了分类。8 处是 TUI：编辑器、待处理消息、隐藏推理、工作行等等。拥有自己的 TUI 就能让这些消失。另外 6 处与 TUI 无关。

- 4 处伸进了插件，主要是 pi-subagents，我用它来做子代理的第三方插件
- 1 处替换了 pi 的 `AgentSession`（智能体本身）上的一个私有方法
- 1 处从响应头读取 Codex 的用量限额，这一处我本可以为了用量端点而放弃

`AgentSession` 那一处是最糟的。插件可以自行发起运行，例如 pi-subagents 在子代理完成时唤醒主智能体，所以扩展在每次运行开始前进行检查。Pi 会吞掉 `before_agent_start` 处理器抛出的任何错误，所以扩展没法在那里阻止一次运行，而是替换了 pi 的一个私有方法。

```
function installManagedRun(AgentSession, guard) {
  const prototype = AgentSession.prototype
  const original = prototype._startRun
  prototype._startRun = async function (trigger, onStarted) {
    guard(this._extensionRunner.createContext())
    return original.call(this, trigger, onStarted)
  }
}
```

从处理器里调用 `ctx.abort()` 也差不多，但压缩（compaction）已经运行过，提示词仍会作为一次已中止的轮次落地。

所以，在 pi 的 SDK 之上做一个 Node TUI 能解决 14 处中的 8 处，而插件相关的那几处和那个守卫，只有在每次运行都从我自己的代码开始时才能去掉。到那时，TUI 和子代理无论如何都是我的了，我从 pi 真正得到的就只剩下智能体循环。那本来也行得通。

## 为什么用 PiG 和 Go

[PiG](https://github.com/MichaelKinsy/PiG) 是一个独立的移植项目，不是 pi 的官方项目，它会对照一个锁定版本的 pi 发布来做自检。我可以把 PiG 当库来用。智能体循环、会话、提供方和登录、压缩和重试、MCP 客户端以及技能解析都是 PiG 的。Kopi 负责其余部分：TUI、工具、子代理、权限、沙箱以及它们如何组合在一起。所有内容都构建成一个二进制文件，不需要 Node。

Go 也有帮助。我的大部分后端工作都是用 Go 写的，所以我用它比用一堆 `.mjs` 文件更自在。而且我不能像给 pi 打补丁那样给 PiG 打补丁。Go 不允许我替换别人类型上的私有方法，所以一切都通过 PiG 的公开 API 进行；如果升级重命名或改变了我调用的东西，构建就会失败，而不是靠正则测试来发现。

在测试之外，只有一个包 `pigruntime` 被允许导入 PiG，并且由 linter 强制执行。

```
pig-boundary:
  files:
    - '$all'
    - '!$test'
    - '!**/internal/pigruntime/**'
  deny:
    - pkg: github.com/MichaelKinsy/PiG
      desc: only internal/pigruntime may import PiG
```

在它内部，PiG 的事件会被转换成 Kopi 自己的事件，所以 TUI 永远不会看到 PiG 类型。

它并非完美干净。`pigruntime` 里仍有十几个左右的注释提醒我在升级 PiG 时重新检查它们。不过，它们都在同一个包里，而到目前为止唯一一次 PiG 升级（0.7 到 0.8）改了大约 140 行 Go 代码，大部分就在那里。

## 内置了什么

Pi 自称一个极简的智能体 harness，[它的网站](https://pi.dev)列出了它没有构建的东西：没有子代理，没有权限弹窗，没有计划模式，没有后台 bash。这些都留给扩展，而我的扩展大部分就是把这些加回来。

Kopi 保留了 pi 关于小内核的想法，但那些是我离不开的东西，所以它们被内置了。其余部分保持精简。没有待办工具，Kopi 自带的提示词只说明每个工具是什么以及如何工作。我喜欢怎样工作则写在我自己的指令文件里。

内置还意味着它们是 TUI 的一部分，所以我可以决定每一个的行为方式以及它们放在一起看起来如何。

常规的工具调用仍然折叠成一行，而失败仍然不折叠。

![Kopi 的对话转录，常规工具调用折叠成一行](images/img-02-2deafe.webp)

常规工具调用折叠成一行

Kopi 从计划模式启动，计划会等待我批准，之后才会写入任何内容。

![Kopi 的计划批准对话框](images/img-03-f7f9ce.webp)

计划批准

子代理有自己的视图，所以我可以看到某个子代理在做什么，而不用它填满主对话。

![在 Kopi 中查看一个正在运行的子代理](images/img-04-ad9228.webp)

偷看一个正在运行的子代理

工作流也一并带过来了。在提示词里说 `ultracode`，智能体就可以写一个脚本来启动其他智能体并合并它们的结果。它的进度会列出它启动的每个智能体，按阶段分组，而我可以打开其中任何一个来查看它在做什么。

![一个进行中的 Kopi 工作流](images/img-05-8879dd.webp)

一个进行中的工作流

审批流程也带过来了。Bash 在操作系统沙箱（OS sandbox）里运行，macOS 上使用 Seatbelt，Linux 上使用 bwrap，所以默认情况下沙箱中的命令不需要问我。Seatbelt 配置适配自 Codex 的，Linux 的设置来自 Anthropic 的 sandbox-runtime。每一次调用——包括子代理和工作流智能体的调用——都经过同样的规则和计划模式，而一次会询问的调用可以先交给分类器模型（classifier model），再到达我这里。

还有 MCP、技能、主题、用于查看订阅限额的 `/usage` 对话框，以及用于把 diff 通过管道传入的打印模式（print mode）。

## 试用对比

在删除 pi 设置之前，我做了和上次同样类型的试用，不过每边三次运行而不是一次。六个我已经交付的提交：2 个 bug 修复、2 个小功能、1 次重构和 1 次配置改动。每个都拿到相同的提示词，在父提交处的干净克隆里，分别通过旧的 pi 设置和 Kopi 运行，模型和推理强度都相同。我也把 Kopi 的子代理固定为 pi 用过的模型，所以每个角色也都能对上。

第一次检查是它在智能体从未见过的测试和检查上是否变绿。然后一个评审员智能体在不知道哪个是哪个的情况下查看每一对，选出它愿意合并的那个，每种顺序各评一次。

双方在全部 18 项上都变绿了。没有一次运行需要被剔除，双方也都没有问我任何问题。

在合并选择上 pi 表现更好，7 胜对 Kopi 的 3 胜，8 平。只有当评审员在两种顺序下都选中同一份 diff 时，才算一次胜出。这些都与代码是否能工作无关。Pi 的胜出多半是因为它让文档保持正确、覆盖了一个边界情况或保持在范围之内，这与它在探索和审查上花得更多相符。

Kopi 的成本低 **34%**，而且在每个任务上都更便宜。它发起了 88 次顶层模型调用，而 pi 是 119 次；它的子代理发起了 85 次，而 pi 是 153 次。

它还快 **32%**，同样是在每个任务上都如此。这是从发送提示词到最后一条消息的时间，不包括计划等待批准的时间。

每个数字都是各任务中位运行之和。有几件事有意地没有对齐，因为它们属于各自设置的一部分，比如它们的指令和权限分类器（pi 为 low effort，Kopi 为 minimal）。

每边 18 次运行仍然算不上基准测试，而且它比较的更多是我的两套设置，而不是 harness 本身。Kopi 以三分之二的成本和时间通过了同样的检查，而 pi 的版本稍微更常是我愿意合并的那个。我会接受这个交换。

## 结语

Kopi 还处于早期，而且是围绕我的工作方式构建的，所以我不接受功能请求。不过欢迎 bug 报告。

它放在 [GitHub](https://github.com/keyute/kopi) 上供你查看，你可以用 Homebrew 安装它。

```
brew install keyute/tap/kopi
```

感谢 Michael Kinsy 带来 PiG。没有它，Kopi 会是一个大得多的项目。
