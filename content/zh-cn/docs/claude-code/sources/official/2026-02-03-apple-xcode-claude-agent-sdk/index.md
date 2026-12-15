---
title: "Apple 的 Xcode 现支持 Claude Agent SDK"
linkTitle: "Xcode 集成 Claude SDK"
date: 2026-02-03
originalTitle: "Apple’s Xcode now supports the Claude Agent SDK"
sourceUrl: "https://www.anthropic.com/news/apple-xcode-claude-agent-sdk"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [claude-code]
updatedAt: "2026-10-14"
dateNote: "date 取页面元数据 article:published_time；updatedAt 取 article:modified_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首的 Published/Category/Topics 与 Related articles 区块，一级标题降为普通文本；页面内嵌的 `<video>` 改为视频链接占位行。原文存为 original.md。

**内容摘要**：Apple 的 Xcode 是开发者构建、测试和分发 Apple 平台应用的场所，此前 Xcode 26 在 9 月宣布可接入 Claude Sonnet 4，但只支持逐轮的单项请求。现在 Xcode 26.3 原生集成 Claude Agent SDK，使用与 Claude Code 相同的底层 harness，开发者可在 IDE 内使用子 agent、后台任务和插件。该集成支持通过 Previews 进行视觉验证、跨项目理解架构、以目标驱动的自主任务执行，也可通过 Model Context Protocol 在 Claude Code CLI 中调用。Xcode 26.3 当天起以候选发布版向所有 Apple Developer Program 成员提供，App Store 版本即将推出。

**保留理由**：提供 Xcode 原生集成 Claude Agent SDK 的官方公告及具体能力说明，补充了 IDE 形态和 MCP 接入的官方细节。

---

Apple 的 Xcode 现支持 Claude Agent SDK

Apple 的 Xcode 是开发者构建、测试和分发 Apple 平台应用的地方，这些平台包括 iPhone、iPad、Mac、Apple Watch、Apple Vision Pro 和 Apple TV。

今年 9 月，[我们宣布](https://www.anthropic.com/news/claude-in-xcode)开发者将可以在 Xcode 26 中使用 Claude Sonnet 4。Claude 可用于编写代码、调试和生成文档——但它仅限于协助逐个回合的单项请求。

现在，Xcode 26.3 原生集成了 [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview)——这也是驱动 Claude Code 的同一套底层运行框架（harness）。开发者可以直接在 Xcode 中获得 Claude Code 的全部能力——包括子代理（subagents）、后台任务和插件——全程无需离开 IDE。

[视频：Xcode 中的 Claude Agent](https://assets.claude.com/d5b483d2e9f92f93e24d087b5becfe39abc3a47d.mov)

Xcode 中的 Claude Agent

### 在 Xcode 中使用 Claude 进行长时间运行的自主工作

借助 Claude Agent SDK，Claude 现在可以在 Xcode 内自主处理复杂得多、运行时间更长的编码任务。具体而言，这项集成支持：

- **通过预览（Previews）进行视觉验证。** 通过新的集成，Claude 可以截取 Xcode Previews，查看它正在构建的界面在实际使用中的样子，识别所看到的问题，并据此迭代。这在构建 SwiftUI 视图时尤其有用，因为 SwiftUI 中视觉输出才是最重要的。Claude 可以自行完成实现的闭环，从而首次尝试就能构建出质量更高、更接近开发者设计意图的界面。
- **跨项目推理。** 为 Apple 平台构建意味着要使用各种各样的框架和技术，例如 SwiftUI、UIKit、Swift Data 等等。Claude 可以探索项目的完整文件结构，理解这些部分如何连接，并在开始编写代码之前确定需要在哪里做修改。当接到任务时，它会带着对整个应用及其架构的理解来工作——而不只是理解当前打开的文件。
- **自主执行任务。** 可以给 Claude 一个*目标*，而不是一组具体的指令。然后它会自行分解任务、决定要修改哪些文件、进行修改，并在某处不起作用时迭代。当 Claude 需要理解某个 Apple API 如何工作，或某个特定框架应如何使用，它可以直接搜索 Apple 的文档。它还可以按需更新项目，并持续工作直到任务完成或需要用户输入——对于常常独自工作或在小团队中工作的开发者来说，这能节省大量时间。
- **通过模型上下文协议（Model Context Protocol）提供的接口。** 除了可以直接在 IDE 内访问 Claude Agent，Xcode 26.3 还通过 Model Context Protocol 开放其能力。使用 Claude Code 的开发者可以通过 MCP 与 Xcode 集成，无需离开 CLI 就能截取视觉预览。

### 可用性

Xcode 26.3 从今天起以候选发布版（release candidate）向 Apple Developer Program 的所有成员提供，即将在 Apple 的 App Store 发布。更多信息请参见 Apple 的公告[此处](https://www.apple.com/newsroom/2026/02/xcode-26-point-3-unlocks-the-power-of-agentic-coding/)。
