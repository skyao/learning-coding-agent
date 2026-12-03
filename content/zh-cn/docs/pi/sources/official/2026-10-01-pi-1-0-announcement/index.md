---
title: "Pi 1.0 发布"
linkTitle: "Pi 1.0 发布"
date: 2026-10-01
originalTitle: "Pi 1.0"
sourceUrl: "https://earendil.com/posts/pi-1-0/"
author: "Earendil"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [发布, 功能更新]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。页面中的终端回放组件由脚本渲染，改为指向回放数据文件的占位行，章节说明照录。原文存为 original.md。已翻译。

**内容摘要**：Earendil 宣布发布 Pi 1.0，称每周有数十万人使用 Pi。1.0 新增七项：Codemode（原生支持 MCP，以及 Jev 等非 LLM 模型和图像模型）、扩展可注册虚拟模型、延迟工具加载（deferred tool loading）、Anthropic 模型的缓存预热、对话中途系统消息、新 TUI 主题、默认全屏模式。文章称 Pi 只在某项功能经受检验后才考虑采用。同日发布实验性包 Pi Durable，面向更持久、可从不同入口访问、支持长时间运行的场景，二者均为 MIT 许可。给出 `curl -fsSL https://pi.dev/install.sh | sh` 与 Windows 安装命令，以及 `npm install @earendil-works/pi-durable ...`；文末附演示录像章节：Pi 为自己写出一个先用 Claude Opus 规划、再由 GPT 实现、由 Jev 判断切换时机的虚拟模型。

**保留理由**：1.0 的正式发布声明，列出 1.0 范围、发布日期和与 Pi Durable 的分工，是确定 Pi 1.0 内容的出处。

---

今天，我们自豪地发布 Pi 1.0：一个经过加固的、极简的、可扩展的智能体运行框架（agent harness），你可以把它变成自己的东西。每周，全世界有数十万人在使用 Pi。你们中的许多人提交 issue 和 pull request。在过去的许多个月里，我们利用这些反馈来改进、加固并演化 Pi，使它成为一款人们和企业可以依赖的稳定软件。

Pi 以极简著称。我们很在意守住这条线。智能体工具每周都在变化，但许多变化并不持久。Pi 不是这样运作的。我们会等到某项东西证明了自己，然后才考虑采用它；采用时会权衡它真正的功能与它本身带来的额外复杂度。本周早些时候，我们在[这里](https://earendil.com/posts/you-said-no-mcp/)进一步谈到了这个过程，以及它与 Codemode 和 MCP 的关系。

今天发布的 Pi 1.0 正是这一过程的结果。Pi 已经能运行各大 provider 的最新模型，成为世界各地人们的日常编程智能体，并为构建智能体应用提供了极具可塑性的基底（substrate）。通过 Pi 1.0，我们为 Pi 增加以下内容：

- Codemode（原生支持 MCP，以及 Jev 这类非 LLM 模型和图像模型）
- 对虚拟模型的扩展支持
- 延迟工具加载（deferred tool loading）
- Anthropic 模型的缓存预热
- 对话中途系统消息（能感知转录内容的提示词与工具变更）
- 新的 TUI 主题
- 默认全屏模式

我们为其中许多功能思考了数月。它们被扔到墙上，并且粘住了。掉下来的东西名单要长得多。当我们带着所有这些新功能使用 Pi 时，感觉像是向前迈出了一大步，但它依然感觉简单，像 Pi 一样。

在持续打磨和演化 Pi 的同时，我们也开始意识到，Pi 的某些方面并不符合许多人想要使用它的方式。在 Earendil，我们想把 Pi 的极简主义，以及它让你在编程智能体之外、终端之外驾驭 AI 的方式，带给大家。它需要能从不同的界面触达，并支持运行时间更长的对话和任务。简而言之，Pi 必须变得更持久（durable）。我们没有偏离极简的根基、把 Pi 硬改成别的东西，而是把这部分工作合并成一个新的实验性包，今天一并发布：Pi Durable。Pi Durable 是一个用于构建长时间运行智能体应用的新基底，让这些应用的构建者和用户能够以极大的灵活度驾驭和引导底层智能。它共享 Pi 的核心原则——极简主义和极强的可塑性——但把这些原则扩展到新的维度。Mario 在[这里](https://earendil.com/posts/pi-durable/)更详细地写了我们如何打造 Pi Durable。

Earendil 的成立是为了打造增强人类能动性（human agency）的软件和开放协议。今天我们向大家发布工具，正是为了帮助做到这一点。我们渴望听到你们的反馈，一起在开放的环境中驾驭未来。

Pi 1.0 今日可用：

```
curl -fsSL https://pi.dev/install.sh | sh
```

或在 Windows 上

```
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

Pi Durable 今日作为实验性包提供：

```
npm install @earendil-works/pi-durable @earendil-works/pi-ai @earendil-works/chord
```

两者均为 MIT 许可。文档在 [pi.dev](https://pi.dev)。代码在 [github.com/earendil-works/pi](https://github.com/earendil-works/pi)。

[终端录像：asciinema 回放，章节见下](https://earendil.com/static/posts/pi-1-0/demo.cast.json)

1. Codemode：Pi 写一个脚本，把一周的提交浓缩成一段简短总结
2. Pi 为自己写一个扩展：一个虚拟模型，用 Claude Opus 规划、用 GPT 实现，由 Jev 决定何时切换
3. 重新加载，开始一个新会话，选择新的 `router/auto` 模型
4. 规划在 Claude Opus 上运行
5. Jev 发现切换到实现阶段，交给 GPT 6 Luna
6. `!` 运行完成的脚本
7. `/session` 细分每个模型的成本和缓存使用
