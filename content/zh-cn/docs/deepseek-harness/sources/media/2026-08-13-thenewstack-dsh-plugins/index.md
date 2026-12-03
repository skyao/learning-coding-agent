---
title: "DeepSeek 开源一个「一切皆插件」的 agent harness"
linkTitle: "The New Stack 报道"
date: 2026-08-13
originalTitle: "DeepSeek open sources an agent harness where everything is a plugin"
sourceUrl: "https://thenewstack.io/deepseek-harness-open-source-plugins/"
author: "Frederic Lardinois"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [发布, 扩展机制, Agent 循环]
products: [deepseek-harness]
reprintUrl: "https://web.archive.org/web/20261115063019id_/https://thenewstack.io/deepseek-harness-open-source-plugins/"
dateNote: "发布时间 2026-08-13T17:20:21Z（页面 og 元数据）。原站拒绝自动访问（403），依据 Internet Archive 2026-11-15 06:30:19（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：The New Stack 的 AI 高级编辑在发布当日写的报道，按小节讲四种模式、会话日志、多模型支持和不接受外部 PR 的贡献政策。原站对直接下载返回 403，经用户 2026-12-01 同意改用 Internet Archive 快照，用 extract.py 抽取后按标题截取正文；删去署名与日期行、文末学习路径推广、订阅提示和作者简介；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：DeepSeek 在周四以 MIT 许可开源 DeepSeek Harness，基于 Node.js，处于开发者预览阶段；文章称仓库在数小时内获得超过 33,000 个 GitHub star。文章说模型适配器、工具注册表、会话日志和 agent 循环本身都是可替换的插件，架构基于 Cordis。内置四种预设：Standard、Minimal（只有 bash 和 str_replace_editor 两个工具）、Code（生成 TypeScript SDK，让模型写程序调用工具）和 Creator。会话日志为只追加，resume、fork、replay 等功能都基于这一事件流；本地沙箱在 Linux 用 Landlock，macOS 用 Seatbelt，Windows 用 ACL 受限令牌。文章还写到 provider 目录覆盖 Anthropic、OpenAI 等，附带 Claude Code 与 Codex 两个默认关闭的子 agent provider，以及项目暂不接受外部 PR。

**保留理由**：发布当日的英文媒体报道，补充了开源当天的 star 数、Cordis 背景和项目不接受外部 PR 的表述，并列出同期中国厂商 coding agent 的发布时间。

---

DeepSeek 开源一个「一切皆插件」的 agent harness

DeepSeek 以 MIT 许可开源了它的 agent harness：一个可扩展的运行时，模型适配器、工具注册表和 agent 循环全都是可替换的插件。

![专题配图：DeepSeek 开源一个「一切皆插件」的 agent harness](images/img-01-a018ea.jpg)

Nik，为 Unsplash+ 拍摄。

DeepSeek 周四[开源了 DeepSeek Harness](https://x.com/deepseek_ai/status/2087887408440164663)，这是一个面向开发者的新 agent 运行时。

这个基于 Node.js 的 harness 现已在 [GitHub](https://github.com/deepseek-ai/deepseek-harness) 上以开发者预览版提供，采用 MIT 许可。

显然，人们对这个新 harness 很有兴趣。仅仅几个小时内，仓库就获得了超过 33,000 个 GitHub star，而且这个数字还在快速攀升。它也已经拥有一个蓬勃发展的[社区插件生态](https://github.com/topics/dsh-plugin)。

DeepSeek harness 的与众不同之处，用 DeepSeek 的话说，是「一切皆插件」。团队对此相当认真。模型适配器、工具注册表、会话日志以及 agent 循环本身都是插件，而且每一个都可替换。

![](images/img-02-d83b0c.png)

DeepSeek Harness 插件。图片来源：DeepSeek。

项目文档指出，这里「没有需要打补丁的特权核心」，所以扩展这个 harness 只需在其余插件旁边挂载一个插件。

整体架构基于 [Cordis](https://github.com/cordiverse/cordis)，一个「[时空可组合性的元框架（meta-framework for spatiotemporal composability）](https://github.com/cordiverse/paper)」。在某种程度上，这听起来比实际更复杂。这里的核心想法是，现代 AI harness 这样的软件工具需要动态组合，也就是说，添加和移除组件必须很容易，而且不影响系统其余部分——这些组件还需要能轻松交互，并理解彼此之间的依赖关系。

来自北京大学和 DeepSeek 的三位研究人员[最近的一篇论文](https://github.com/cordiverse/paper/blob/main/paper.pdf)更详细地解释了这一点，并构成了 [Cordis 和 DeepSeek Harness 的基础](https://deepseek-harness.github.io/deepseek-harness/en/reference/cordis-primer)。

## 四种模式，一个模型

这个 harness 本身自带四种预设。*Standard* 模式给开发者完整的编码 agent，包括文件系统工具、shell 访问、网页搜索能力、子 agent 和 plan 模式。另一端，*Minimal* 把它精简到只剩两个工具：`bash` 和 `str_replace_editor`。

然后是 *Code* 模式，它改变了工具到达模型的方式。它不把这些工具作为单个函数调用暴露，而是生成一个 TypeScript SDK，让模型针对它编写程序，于是一个原本需要五次往返的序列可以作为单次调用运行。

第四个预设 Creator 模式，面向想要创建自定义 agent 预设的开发者。它继承 Standard 模式的所有功能，并增加运行时检查、插件实验和预设编写指导。

## 模型看到的一切都会被记录

这个 harness 的另一个核心特性是它维护只追加的会话日志。任何进入模型请求的内容都必须能从该日志重建。

这也意味着对话历史不只是实现细节。相反，resume、fork、replay、transcript、telemetry 和 Web UI 等核心功能都基于这同一条事件流。因此，添加任何新的模型可见输入，都意味着添加一个新的会话事件。

agent 沙箱同样严格——对任何 agent harness 来说本应如此。本地后端通过 DeepSeek 编写的 Node 插件，把子进程包在 Linux 的 [Landlock](https://landlock.io/) 中，或使用 macOS 的 [Seatbelt](https://sandboxicon.com/tech/seatbelt/)，或使用 Windows ACL 受限令牌运行器。

![](images/img-03-18bd39.png)

Agent 日志记录。图片来源：DeepSeek。

## 别人的模型

值得强调的是，这个 harness 没有任何地方把它绑定到 DeepSeek 的模型上。事实上，提供方目录覆盖 Anthropic、OpenAI、AWS Bedrock、Microsoft Azure 和 Google 的 [Gemini Enterprise Agent Platform](https://thenewstack.io/google-gemini-agent-platform/)（尽管文档仍称其为 Vertex），以及 DeepSeek 自己的端点。还可以为其他推理提供方添加自定义的 OpenAI 兼容网关。

有意思的是，这个 harness 还附带两个子 agent 提供方，可直接把工作委派给 Anthropic 的 [Claude Code](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/subagent/subagent-claude-code) 和 OpenAI 的 [Codex](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/subagent/subagent-codex)，它们从宿主的 PATH 中解析各自产品的二进制文件，由用户负责安装和登录。两者默认都处于关闭状态。

DeepSeek 还附带桥接层，可把用户现有的 `hooks.json` 从上述任一产品运行到 harness 自己的拦截点上；README 将其描述为一条兼容路径，而不是更好的设计。

此外还有一个 MCP 客户端、Agent Client Protocol 支持，harness 也能读取 `AGENTS.md` 和 `CLAUDE.md` 文件。

## （暂时）不接受拉取请求

至于如何为项目做贡献，DeepSeek 目前表示「很抱歉，我们目前无法接受外部拉取请求」。它转而把有意贡献者引向 GitHub Discussions 和构建插件。

公司表示，它并不认为官方仓库中的包天生就比社区的包更重要，读者应把这个仓库视为「一个想法、一个官方展示、一个灵感来源，但不是我们下达的命令」。

当然，到了这个阶段，harness 已经随处可见，每个主要实验室现在都推出编码 agent。在中国实验室中，阿里巴巴的 Qwen Code 和字节跳动的 Trae Agent 都在 2025 年中期推出，Moonshot 的 Kimi CLI 紧随其后于当年 10 月推出，智谱的 ZCode 则在 7 月到来。

不过，DeepSeek 显然相信它的插件架构是这里的主要差异化优势；尽管大多数竞争对手都是开源的，对新 harness 的早期反应表明，即使竞争激烈，DeepSeek 可能确实在这里找到了开发者正在寻找的东西。
