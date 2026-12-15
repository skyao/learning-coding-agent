---
title: "Compact 命令（/compact）"
linkTitle: "Compact 命令"
date: 2026-12-15
originalTitle: "Compact command (/compact)"
sourceUrl: "https://antigravity.google/docs/commands/compact/"
altUrls: ["https://antigravity.google/docs/commands/compact.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/compact` 在 Antigravity App 和 CLI 中按需把已有对话总结为结构化检查点，让 agent 以更小上下文继续同一对话，无需等待自动压缩或新开会话。它支持只压缩并停下（裸 `/compact`）或在压缩后立即按附加指令继续（`/compact <message>`），但只有命令位于输入开头时才会触发。压缩不调用工具、不改工作区文件，保留结构化续接摘要、近期用户请求、附件、后台任务、子 agent 和会话 artifacts；旧消息仍在对话回滚记录和已保存历史中。App 从 `v2.21.0+`、CLI 从 `v1.2.15+` 支持，CLI 会显示压缩前后 token 估计和分隔线，并可取消。文末还给出 `/compact`、`/btw`、`/context`、回退、fork 和清空等上下文操作的选择对照。

**保留理由**：说明压缩的保留项与工作区不变性，给出 App/CLI 支持版本、取消行为和与其他上下文命令（`/btw`、`/context`、回退等）的对照表。

---

Compact 命令（/compact）

适用于：Antigravity App、Antigravity CLI

把到目前为止的对话总结为一个结构化检查点，让智能体从更小的上下文窗口继续，而无需开始新对话或等待自动压缩。

## 概述

随着对话增长，每次读取的文件、命令输出和中间轮次都会累积在模型的上下文窗口中。Antigravity 会在对话接近模型上下文限制时自动压缩较早的轮次，而 `/compact` 让你按需触发同样的检查点步骤——例如在完成代码库探索或达成一个里程碑之后：

*   **按你的时间安排释放上下文**：在陈旧的日志或探索性搜索挤占下一项任务之前，用简洁的续接检查点替换较早的对话轮次。
*   **保留工作状态**：保留关键决策、文件路径、错误与修复、附加的媒体和文件、活动的后台任务、运行中的子智能体，以及会话 [artifacts](https://antigravity.google/docs/artifacts)。
*   **不更改工作区**：压缩不调用任何工具，也不修改磁盘上的任何文件。
*   **支持压缩后停止或压缩后继续**：单独运行 `/compact` 可压缩并暂停，或在 `/compact` 后传入指令，先压缩然后立即继续工作。

## 运行 `/compact`

你可以单独运行 `/compact`，也可以附带后续指令。

### 压缩并停止

要总结到目前为止的对话并立即结束本轮，发送裸的 `/compact`：

```text
/compact
```

Antigravity 写入检查点摘要后停止，不会再次调用智能体，因此你的下一条消息将是第一条在压缩后上下文上运行的消息。

### 压缩并继续

要先把对话总结，然后让智能体在同一轮中根据你的下一个请求行动，请在 `/compact` 后添加你的消息：

```prompt
/compact Keep the OAuth token refresh findings, and now add unit tests for the new middleware.
```

你在 `/compact` 之后的文本会指导总结步骤——因此你可以告诉它要强调哪些发现或约束——随后智能体会使用新压缩的上下文来回答。

注意

只有位于开头的 `/compact` 才会触发压缩。如果 `/compact` 出现在其他文本或附件之后（例如在粘贴的日志中，或 `"explain /compact"` 中），Antigravity 会把它当作普通提示词文本，不会压缩对话。

## 各界面上的行为

### Antigravity App

在 Antigravity App（`v2.21.0+`）中，在输入框中输入 `/compact` 或 `/compact <message>` 并按 Enter：

```text
/compact
```

*   **实时状态**：在生成检查点摘要期间，你消息下方的状态行显示 **Compacting**（在较长对话中带有已用时间计时器，例如 `Compacting · 45s`）。
*   **取消**：在压缩运行时点击 **Stop** 即可取消。取消的压缩不会写入检查点，你现有的对话上下文保持不变。

### Antigravity CLI

在 Antigravity CLI（`v1.2.15+`）中，在提示词框中输入 `/compact` 或 `/compact <message>` 并按 Enter：

```text
/compact
```

*   **实时进度与取消**：压缩运行期间，待处理行显示 `Compacting conversation… (<elapsed> · esc to cancel)`。按 Esc / Ctrl + C 取消；CLI 会打印 `Compaction cancelled. Conversation was not compacted.`，你的上下文保持不变。
    
*   **压缩标记与 token 节省**：压缩完成时，对话记录会渲染一条 `Conversation compacted` 分隔线，后跟一行摘要：
    
    ```text
    ─────────────────────────── Conversation compacted ────────────────────────────
       142 steps summarized · context 182.4k → ~31.2k (5.1k summary) · took 48s
    ```
    
    压缩后的估计值（此例中为 `~31.2k`）包括新的检查点摘要和不可缩减的系统开销——系统指令、工具定义和已加载的自定义内容——因此与 [`/context`](https://antigravity.google/docs/cli/commands/context) 报告的内容一致。
    
*   **空对话**：如果你在智能体至少完成一次回复之前运行裸的 `/compact`，CLI 会打印 `Nothing to compact yet.`，且不发起模型请求。在任何回复之前运行 `/compact <message>` 会正常把 `<message>` 发送给智能体。
    
*   **检查更新后的用量**：压缩后运行 [`/context`](https://antigravity.google/docs/cli/commands/context) 来检查更新后的上下文窗口网格、剩余空间和 **Checkpoints** 数量。
    
*   **无头模式**：在[无头模式](https://antigravity.google/docs/cli/headless)下恢复对话时，`/compact` 同样有效（例如 `agy -c -p "/compact Now run the integration test suite"`），除非设置了 `--disable-slash-commands`（或 `settings.json` 中的 `"disableSlashCommands": true`）。

## 压缩保留什么

`/compact` 运行时，Antigravity 用结合了结构化摘要与确定性会话状态的检查点替换活动模型上下文中的较早原始步骤：

1.  **结构化续接摘要**：捕捉你的任务概览与成功标准、已完成的进度（文件路径、运行的命令和验证结果）、关键技术发现与决策、遇到的错误及其修复方式（包括已尝试并放弃的方法）、当前上下文、剩余的后续步骤以及既定规则或约束。
2.  **确定性会话快照**：除文字摘要外，还保留最近的用户请求和附加的图像、PDF 和文件，活动的后台任务，运行中的[子智能体](https://antigravity.google/docs/subagents)，以及会话 [artifacts](https://antigravity.google/docs/artifacts)（例如实现计划和演练记录）。
3.  **工作区与自定义内容**：你在磁盘上的文件以及已加载的[规则](https://antigravity.google/docs/rules)、[技能](https://antigravity.google/docs/skills)、工具和 [MCP 服务器](https://antigravity.google/docs/mcp)照常保持活动。

较早的消息仍可在对话回滚记录和保存的会话历史中看到；压缩只会缩短未来模型请求中发送的内容。

## 选择正确的上下文命令

根据你想保留的内容，将 `/compact` 与 Antigravity 的其他会话和上下文工具搭配使用：

| 目标 | 命令或操作 | 上下文会发生什么 |
| --- | --- | --- |
| 在更小的上下文窗口中继续处理同一任务 | `/compact [message]` | 把较早的轮次总结为检查点，并在同一对话中继续。 |
| 提一个快速的旁支问题，而不加入历史 | [`/btw <question>`](https://antigravity.google/docs/commands/btw) | 在一个只读分叉中回答，因此问题及其工具调用都不会进入主对话。 |
| 按类别检查当前 token 用量（CLI） | [`/context`](https://antigravity.google/docs/cli/commands/context) | 打开 Context Usage 网格、token 明细和检查点计数，而不修改历史。 |
| 撤销错误的轮次或失败的旁支 | `/rewind`（CLI）或较早提示词上的 **Revert**（App） | 将对话回滚到较早的消息，而不是把失败的尝试留在上下文中。 |
| 并行尝试另一种方法 | [`/fork`](https://antigravity.google/docs/fork?tab=cli)（CLI）或 [**Fork Conversation**](https://antigravity.google/docs/fork)（App） | 把到此为止的对话克隆到一个独立会话。 |
| 切换到完全无关的任务 | `/clear` / `/new`（CLI）或 **New Conversation**（App） | 以空历史开始一个全新对话。 |

## 后续步骤

*   **[上下文窗口与 token](https://antigravity.google/docs/learn/context-and-tokens)**：了解 token 如何工作、为什么聚焦的上下文优于倾倒整个仓库，以及何时应该压缩。
*   **[Context 命令（`/context`）](https://antigravity.google/docs/cli/commands/context)**：在 Antigravity CLI 中直观查看你的对话如何占用模型的上下文窗口。
*   **[旁支问题命令（`/btw`）](https://antigravity.google/docs/commands/btw)**：提快速问题，而不给活动对话增加轮次。
*   **[分叉对话](https://antigravity.google/docs/fork)**：从最新回复或较早轮次分支一个对话，以探索另一种方法。
*   **[管理对话](https://antigravity.google/docs/cli/conversations)**：恢复、分叉和整理 CLI 会话。
*   **[斜杠命令概览](https://antigravity.google/docs/slash-commands)**：浏览 Google Antigravity 中所有跨界面的斜杠命令。
*   **[CLI 命令](https://antigravity.google/docs/cli/reference)**：查看所有 CLI 斜杠命令、键盘快捷键和标志。
