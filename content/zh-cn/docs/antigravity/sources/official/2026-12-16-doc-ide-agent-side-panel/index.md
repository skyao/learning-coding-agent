---
title: "Agent 侧边面板"
linkTitle: "Agent 侧边面板"
date: 2026-12-16
originalTitle: "Agent side panel"
sourceUrl: "https://antigravity.google/docs/ide/agent-side-panel/"
altUrls: ["https://antigravity.google/docs/ide/agent-side-panel.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍在编辑器中使用 Agent 侧边面板与 agent 协作的方式。面板头部可新建会话、打开侧栏切换会话或在会话间搜索；输入框支持用 @ 提及文件和上下文、用 / 执行操作、点击 + 添加文件或文件夹，并选择不同模型。对话进行时面板展示每轮工作步骤（展开 Worked for 查看）、回复以及带 Review 按钮的改动文件摘要；等待审核时输入框上方显示如 1 File With Changes 的栏，提供 Reject all 和 Accept all，改动同时在编辑器内联高亮。面板还支持拖放文件、截图或终端输出（从编辑器拖出时按住 Shift），用 @terminal 附加可点击的终端上下文，在本地桌面会话和个人 Google 账号下使用语音听写，自定义 Cmd/Ctrl+Enter 发送行为，在会话内搜索，以及下载脱敏的本地诊断日志 zip。

**保留理由**：汇总该面板的会话导航、审核栏操作、附件与终端上下文方式、发送快捷键设置和日志下载入口等界面细节。

---

Agent 侧边面板

适用于：IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

在编辑器中使用 **Agent** 侧边面板直接与 agent 协作。从面板头部，你可以开始新对话、打开侧栏在对话之间切换，以及跨对话搜索。在提示输入中，输入 `@` 提及文件和其他上下文，输入 `/` 运行操作，点击 **+** 添加文件、文件夹和其他上下文，并在[不同模型](https://antigravity.google/docs/models)之间选择。

![编辑器中的 Agent 侧边面板显示新对话，头部有侧栏、搜索和新对话控件，提示输入框的模型选择器中选中了 Gemini 4 Argon Medium](images/img-01-734ac8.png)

随着对话推进，**Agent** 侧边面板会显示 agent 每一轮的工作（展开 **Worked for** 查看各个步骤）、其回复，以及它更改的文件的摘要和 **Review** 按钮。在编辑等待你审查期间，提示输入上方会显示一个栏（例如 **1 File With Changes**），列出每个已编辑文件以及 **Reject all** 和 **Accept all** 按钮，并且编辑会在编辑器中内联高亮，以便你[审查每项更改](https://antigravity.google/docs/ide/review-changes-editor)。

![Agent 侧边面板中的活动对话，显示 agent 的摘要、带 Review 按钮的 1 file changed 卡片，以及带 Reject all 和 Accept all 的 1 File With Changes 栏，旁边是 script.js 及内联高亮的 agent 编辑](images/img-02-2a5167.png)

你还可以直接从 **Agent** 侧边面板更快地工作：

*   **附加文件、屏幕截图和终端输出**：将本地或远程文件、文件夹或屏幕截图拖放到面板上（从编辑器或资源管理器拖动时按住 Shift），右键点击文件或编辑器标签页并选择 **Antigravity: Add to Antigravity Chat**，或在有终端选区时按 Cmd + L（macOS）/ Ctrl + L（Windows 和 Linux）来附加可点击的终端上下文胶囊（pills）。
*   **语音听写提示**：在拥有个人 Google 账号的本地桌面会话中，点击聊天输入框中的麦克风按钮以通过语音听写提示。
*   **自定义发送和搜索对话**：要让消息通过 Cmd + Enter（macOS）或 Ctrl + Enter（Windows 和 Linux）发送、而 Enter 插入新行，请在 **Settings** > **General** > **Input Box** 下更改 **Send message**。当面板聚焦时，按 Cmd + F（macOS）或 Ctrl + F（Windows 和 Linux）在对话内搜索。
*   **下载支持日志**：从命令面板运行 **Antigravity: Download Logs for Support** 以保存经过脱敏的本地 `.zip` 诊断归档，其中包含聊天界面日志。
