---
title: "语音对话（Voice chat）"
linkTitle: "语音对话 Voice chat"
date: 2026-12-15
originalTitle: "Voice chat"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/voice-chat"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Voice chat 是与 agent 的实时语音对话，支持 Agents Window、IDE、web 和 Grok Build for iOS，与把语音转成聊天输入的 dictation 不同。它采用 speech-to-speech，由 Grok Voice 负责听说，编码 agent 继续使用所选模型；对话中可把任务或后续交给当前聊天的编码 agent，只读读取 diff、运行和 agent 状态，搜索该 agent 历史，在 Project 中切换 worker 或挂断。需要已登录的 Grok Build 账号（API key 会话不能启动）和麦克风权限；默认在用户静音约 10 分钟且 agent 无进行中工作时挂断，并有每日调用上限。Grok Voice 以 SpaceXAI 作为 ZDR 协议下的授权分处理者，Privacy Mode 适用于语音；团队管理员可用 Enable voice chat 关闭，自定义 LLM Gateway、Private Inference 或仅限第一方模型时自动不可用。iOS 支持 Siri 启动和 Live Activity。

**保留理由**：记录 Voice chat 与 dictation 的差异、Grok Voice 与编码 agent 的分工、所需账号与静音/每日限制，以及企业和隐私条件下的可用性。

---

语音对话（Voice chat）

语音对话（Voice chat）是与 agent 的实时口语对话。你说话，agent 回应，你可以不用打字就把编码工作交给它。语音对话可在 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)、IDE、web 以及 [Grok Build for iOS](https://docs.grok.com/build/agents-window/cloud-agent/mobile) 中使用。

语音对话与[听写（dictation）](https://docs.grok.com/build/agents-window/agent/prompting#voice-input)是分开的。听写会把你的语音转成聊天输入框中的文本。语音对话则是双向对话，agent 会大声回答。

## 开始语音对话

1. **打开一个 agent 聊天**

   在 Agents Window 中，打开任意聊天，包括新聊天。在 IDE 中，打开一个至少有一条消息的聊天。

2. **清空聊天输入框**

   当 agent 空闲且聊天输入框为空时，**发送**（**Send**）按钮通常所在的位置会出现一个波形按钮。当 agent 运行时，**停止**（**Stop**）会占据那个位置。

3. **点击 Start voice chat**

   点击标有 **Start voice chat** 的波形按钮。旁边的麦克风按钮启动的是听写。

4. **允许麦克风访问**

   如果你的计算机、浏览器或手机询问，请允许麦克风访问。通话会连接。开始说话，或者几秒后 agent 会主动询问。

在 iOS 上，你也可以通过 Siri 开始通话。见 [iOS](#ios)。

## 工作原理

语音对话是语音到语音（speech-to-speech）的。你对着语音 agent（voice agent）说话，它用自然的声音回复，同时你可以继续对话。当你要求改代码时，语音 agent 会把工作交给该聊天中的编码 agent（coding agent），并在工作运行期间继续与你对话。

通话期间，语音 agent 可以：

* **交接工作。** 向当前聊天中的编码 agent 发送任务或后续消息。
* **回答关于你工作的问题。** 读取 diff、运行（runs）和 agent，告诉你改了什么以及还有什么仍在运行。这些查询是只读的。
* **搜索此 agent 的历史。** 搜索与此 agent 的较早消息和通话。
* **切换 Project worker。** 在带有 worker 的 [Project](https://docs.grok.com/build/agents-window/agent/projects) 中，将通话切换到另一个 worker。
* **挂断。** 当你说结束时结束通话。

编码 agent 决定什么值得说出来。它工作时会说简短的进度说明，完成时给出简短回答，它启动的 worker 回报时会给出更新。如果编码 agent 在某一轮没有编写语音更新，通话会改为读取它的文字回复。

通话转录会出现在聊天中。除非开启了 Privacy Mode，否则云 agent 的转录会在通话进行期间同步到你的其他设备。

## 模型

语音对话运行在 Grok Voice 上。Grok Voice 负责听和说。聊天中的编码 agent 继续使用你为它选择的模型。

在 **Voice** 或 **Agent Voice** 设置中选择默认声音。语音对话提供许多命名声音，包括 Ara、Eve、Leo、Rex 和 Sal。

你也可以在通话进行期间更改声音。该选择会固定在你正在交谈的 agent 上。拥有自己已保存声音的 agent 会使用它，而不是你的默认声音。

## 要求

* **受支持的界面。** 使用 Agents Window、IDE、web 或 Grok Build iOS 应用。
* **已登录的账号。** 用你的账号登录 Grok Build。使用 API key 认证的会话无法启动语音对话。
* **麦克风权限。** 当操作系统或浏览器询问时，允许 Grok Build 使用麦克风。如果你之前拒绝了，Grok Build 会显示「麦克风被阻止。请在系统或浏览器设置中允许访问。」在 iOS 上，它会显示「麦克风被阻止。请在设置中允许访问。」请在那些位置重新开启麦克风访问，然后再次开始通话。

## 关闭语音对话

团队管理员通过 [Team Settings](https://grok.com/dashboard/workspace-settings) 中的 **Enable voice chat** 设置控制可用性。该设置与 [model access control](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#model-access-control) 下的文本模型允许列表分开。关闭后，团队中所有人都看不到语音对话，成员的语音设置会显示「你的团队管理员已关闭语音对话。」

语音对话在组织使用自定义 LLM Gateway、强制执行 Private Inference，或仅限访问第一方模型时自动不可用。

在 web 上，在你的 Voice 设置中关闭 **Voice chat**，即可隐藏你在所有使用 Grok Build 的地方的语音对话。听写继续工作。

## iOS

[Grok Build for iOS](https://docs.grok.com/build/agents-window/cloud-agent/mobile) 为移动中的通话提供了一些额外功能：

* **Siri。** 说「Hey Siri, call Grok Build」以与新 agent 开始通话。你的 iPhone 需要处于解锁状态。
* **实时活动（Live Activity）。** 当 iOS 无法在系统通话屏幕上显示通话时，通话会显示在锁定屏幕和灵动岛（Dynamic Island）上。从锁定屏幕或展开的灵动岛静音和挂断；紧凑的灵动岛不显示这些控制项。

## 通话限制

* **静音。** 默认情况下，当你静音约 10 分钟且 agent 没有正在进行的工作时，通话会挂断。
* **每日限制。** 语音通话有每日限制。达到限制后，Grok Build 会告诉你何时可以再次通话。

## 隐私

语音对话运行在 Grok Voice 上，SpaceXAI 作为 Grok Build 零数据保留（zero data retention，ZDR）协议下的授权分处理者（subprocessor）。[Privacy Mode](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance#voice-chat) 适用于语音对话。

关于分处理者的覆盖范围和合同承诺，见[分处理者列表](https://trust.cursor.com/subprocessors)和[数据处理附录（Data Processing Addendum，DPA）](https://cursor.com/terms/dpa)。

## 语音对话与听写

| | 语音对话 | 听写 |
|---|---|---|
| 按钮 | 波形，**Start voice chat** | 麦克风：Agents Window 中为 **Start voice input**，IDE 中为 **Voice Input**，iOS 上为 **Record voice** |
| 你会得到 | agent 的语音回复 | 聊天输入框中的文本 |
| 谁发送提示词 | 语音 agent 交接工作 | 你审阅并发送 |
| 快捷键 | 无 | IDE 中为 `Cmd Shift Space` / `Ctrl Shift Space`。在 Agents Window 中按住 `Ctrl M` 说话。 |

早期版本把听写称为 Voice Mode。在 IDE 中，`Cmd Shift Space` / `Ctrl Shift Space` 仍然切换听写。见[语音输入](https://docs.grok.com/build/agents-window/agent/prompting#voice-input)。

## 常见问题（FAQ）

**为什么我看不到 Start voice chat 按钮？**

波形按钮仅在 agent 空闲且聊天输入框为空时显示。清空输入框中的任何文本，或等待 agent 完成。在 IDE 中，聊天还需要至少有一条消息。

该按钮在以下情况隐藏：

* 子 agent 和 Project worker
* 已归档的聊天
* Claude Code 聊天
* 由另一位队友拥有的聊天
* 管理员关闭了语音对话的团队，或你在设置中关闭 **Voice chat** 之后
* 使用自定义 LLM Gateway、强制执行 Private Inference 或仅限访问第一方模型的组织

在 IDE 中，对于仍在流式输出的云 agent 以及关闭听写时，它也会隐藏。如果以上都不适用，请更新 Grok Build。

**为什么我的通话失败并提示「实时语音需要登录」？**

即使你已退出登录或正在使用 API key，**Start voice chat** 按钮也会显示，但通话本身需要已登录的 Grok Build 账号。用你的账号登录 Grok Build，然后再次开始通话。

**通话期间我可以继续工作吗？**

可以。编码 agent 在你说话时继续运行，有内容要报告时会说出简短更新。

**语音对话会把每条回复都读出来吗？**

通常不会。编码 agent 会选择简短的语音更新，完整回复留在聊天中。当某一轮它没有编写语音更新时，通话会读取其文字回复。

## 相关

* [更新日志](https://cursor.com/changelog)
* [为 agent 编写提示词](https://docs.grok.com/build/agents-window/agent/prompting)
* [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)
* [Grok Build for iOS](https://docs.grok.com/build/agents-window/cloud-agent/mobile)
