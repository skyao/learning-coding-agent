---
title: "Cursor 通过 ACP 进入 JetBrains IDE"
linkTitle: "Cursor 接入 JetBrains"
date: 2026-03-04
originalTitle: "Cursor is now available in JetBrains IDEs"
sourceUrl: "https://cursor.com/blog/jetbrains-acp"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 产品形态, 扩展机制]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 通过 Agent Client Protocol（ACP）在 IntelliJ IDEA、PyCharm、WebStorm 等 JetBrains IDE 中提供支持。开发者可在 JetBrains 内选用 OpenAI、Anthropic、Google 和 Cursor 的 frontier models，使用按模型定制的 agent harness 与代码库索引、语义搜索，并保留 JetBrains 自身的代码智能与工具能力。从 JetBrains IDE 内的 ACP Registry 安装 Cursor ACP 并用现有 Cursor 账号认证即可使用，Cursor ACP 对所有付费套餐用户免费。这是 Cursor 与 JetBrains 更深集成的基础。

**保留理由**：记录 Cursor 通过 ACP 进入 JetBrains IDE 的接入方式、可用模型与免费范围。

---

Cursor 现已在 JetBrains IDE 中可用

Cursor 现可通过 [Agent Client Protocol](https://agentclientprotocol.com/)（ACP）在 IntelliJ IDEA、PyCharm、WebStorm 和其他 JetBrains IDE 中使用。

对于依赖 IntelliJ IDEA 及其他 [JetBrains IDE](https://www.jetbrains.com/ides/) 获得强大 Java 和多语言支持的开发者，现在可以使用任意前沿模型（frontier model）配合 Cursor 进行智能体驱动的开发。

[视频：演示（Mux 播放 ID UFhRUS0261RoziCyY9P8iGqY4MEW02MDtOut2VdQOczcA）](https://stream.mux.com/UFhRUS0261RoziCyY9P8iGqY4MEW02MDtOut2VdQOczcA.m3u8)

### 在 JetBrains IDE 中使用 Cursor 编程

在 JetBrains IDE 中使用 Cursor ACP 提供了许多让我们的智能体在所有界面都高效的优势。

不同模型更适合不同类型的任务。借助 Cursor ACP，开发者可以探索并选择来自 OpenAI、Anthropic、Google 和 Cursor 的[前沿模型](https://cursor.com/docs/models-and-pricing)。我们的智能体编排（agent harness）也为每个模型定制构建，以优化输出质量和性能。

Cursor 还使用安全的代码库索引和语义搜索来理解大型企业代码库。ACP 把这些能力与 JetBrains IDE 中深入的代码智能和工具结合起来。

> JetBrains 一直把其使命视为把业界最好的东西带给我们的用户。我非常兴奋看到 Cursor 成为 JetBrains IDE 中符合 ACP 的智能体家族里的特别嘉宾。在这种配置下，开发者保持对自己环境的控制，而 Cursor 带来使它广受欢迎的强大利好 AI 辅助。这次合作看起来对 Cursor、JetBrains 都是赢家，最重要的是对开发者也是如此。

Aleksey Stukalov

Head of IDEs Division, JetBrains

### 入门

直接在 JetBrains IDE 中从 ACP Registry 安装 Cursor ACP，并用你现有的 Cursor 账号认证。Cursor ACP 对所有付费套餐用户免费。更多信息见[文档](https://cursor.com/docs/cli/acp#ide-integrations)。

### 后续

Cursor ACP 是与 JetBrains 更深入集成的基础。我们期待把智能体编程能力带给更多开发者。
