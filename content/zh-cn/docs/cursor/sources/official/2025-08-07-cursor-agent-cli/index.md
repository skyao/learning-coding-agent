---
title: "Cursor Agent CLI 发布"
linkTitle: "Agent CLI"
date: 2025-08-07
originalTitle: "Cursor Agent CLI"
sourceUrl: "https://cursor.com/blog/cli"
author: "Lukas Möller, Ian Huang & Balta Ruiz"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 产品形态, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 宣布可在 CLI 或 headless 环境中使用 Cursor Agent，使 Neovim、JetBrains 等其他 IDE 的用户也能使用完整的 Cursor Agent。CLI 支持使用 Cursor 订阅中的任意模型，并可在终端或远程并行运行多个 agent。文中给出安装命令 curl https://cursor.com/install -fsSL | bash 和启动示例 agent chat "find one bug and fix it"。CLI 仍处于 beta，安全防护仍在演进，它可以读取、修改、删除文件，并执行用户批准的 shell 命令，仅建议在可信环境中使用。

**保留理由**：记录了 Cursor Agent CLI 的发布范围、安装与启动命令、模型支持方式及 beta 阶段的安全提示。

---

Cursor Agent CLI

Lukas Möller, Ian Huang & Balta Ruiz

你现在可以在 [CLI](#) 中或无头（headless）模式下的任何环境中使用 Cursor Agent。

## 我们的产品演进

我们希望 Cursor 成为使用 AI 编码的最佳场所。

我们最初从让文本自动补全更智能、更具上下文感知开始。然后，我们添加了向 AI 模型提问的能力，以及使用 ⌘+K 对代码进行快速内联编辑的功能。

随着 AI 模型生成的代码质量提高，我们添加了 Agent（智能体），让模型能够生成文件、运行终端命令、搜索代码库等。

今年，我们将 Cursor Agent 从编辑器扩展到网页端、移动端和 [Slack](https://cursor.com/docs/integrations/slack)。Cursor Agent 是开发者使用该产品最受欢迎的方式之一。现在，我们让 Agent 随处可用。

## 在任何环境中使用 Cursor Agent

你现在可以在 CLI 中或无头模式下的任何环境中使用 Cursor Agent。

对于使用 Neovim、JetBrains 或其他 IDE 的客户，这让他们能够在使用自己喜欢的工具的同时，使用 Cursor Agent 的全部能力。

CLI 支持 Cursor 订阅中的任意模型。你现在可以选择在编辑器中使用 Cursor Agent，也可以在终端或远程并行运行多个智能体。

## 开始使用 CLI

通过 CLI 或无头模式使用 Agent 现已可用：

```
# Install
curl https://cursor.com/install -fsSL | bash

# Start CLI with a prompt
agent chat "find one bug and fix it"
```

此 CLI 仍处于 beta 阶段。安全防护仍在演进中。它可以读取、修改和删除文件，并执行你批准的 shell 命令。使用时请自行承担风险，且仅在受信任环境中使用。

我们期待你尝试后提供反馈。要了解更多信息，请查看 [CLI 文档](https://cursor.com/docs/cli/overview)。
