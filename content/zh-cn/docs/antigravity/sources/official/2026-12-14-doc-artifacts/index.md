---
title: "产物（Artifacts）"
linkTitle: "产物（Artifacts）"
date: 2026-12-14
originalTitle: "Artifacts"
sourceUrl: "https://antigravity.google/docs/artifacts/"
altUrls: ["https://antigravity.google/docs/artifacts.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：产物是智能体为完成任务并向用户传达进展与思路而创建的结构化交付物，包括实现计划等 Markdown 计划、代码 diff、架构图、图片和浏览器录制，用于在更长任务的里程碑处异步审阅。产物主要在智能体的 Planning mode 中生成，App 与 CLI 均可访问。App 侧边栏可查看交互式计划、视觉 diff、PDF、音视频与浏览器录制（流式文件单个上限 200 MB），支持将 Markdown 产物导出为 PDF、使用 /generative_ui 生成交互式 HTML 组件，以及从磁盘刷新内容。CLI 中运行 /artifacts 打开键盘驱动的浏览面板，状态栏在智能体生成或修改需批准文件时通知，查看 Markdown 时按 t 打开标题大纲，并可在支持 Kitty 图形协议的终端中显示内联 Mermaid 图。产物工作流还支持内联反馈以在修改本地文件前引导智能体。

**保留理由**：说明产物的类型、生成时机与跨 App/CLI 的查看操作，补充了 200 MB 流式文件上限、PDF 导出、/generative_ui、Mermaid 终端渲染等已收资料未列出的细节。

---

产物（Artifacts）

适用于：Antigravity App、Antigravity CLI、Web、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

**产物（artifact）** 是由智能体创建的结构化交付物，用于完成其任务并向你传达进度与思路。产物包括丰富的 Markdown 计划（实现计划）、代码 diff、架构图、图片和浏览器录像。

随着智能体变得更加自主并在更长时间内执行复杂任务，产物使异步协作成为可能。你不需要同步地仔细监控每一个工具调用或步骤；相反，你在关键里程碑处审阅高层次交付物。

## 跨界面审阅产物

产物主要在智能体的**规划模式（Planning mode）**期间生成，可在 Antigravity App 和 Antigravity CLI 中访问。

### Antigravity App

桌面应用配有可视侧边栏和审阅窗格，专门针对显示、组织和管理丰富的产物进行了优化：

*   **计划、diff 和媒体**：在侧边面板中直接查看交互式计划、审阅可视化代码 diff、在内置查看器中阅读 PDF，以及播放音频、视频和浏览器录制（每个流式文件上限 200 MB）。
*   **导出为 PDF**：在渲染后的 Markdown 产物上，打开产物标题栏中的更多菜单，选择 **Export as PDF** 以保存或打印格式化副本。
*   **交互式 HTML**：打开智能体构建的交互式小组件（例如使用 [`/generative_ui`](https://antigravity.google/docs/commands/generative-ui)），并在侧边面板中使用它们。按 Cmd + F（macOS）或 Ctrl + F（Windows 和 Linux）在视图内搜索，或选中文本以选择 **Comment** 或 **Add to Chat**。
*   **从磁盘刷新**：外部编辑后，点击产物标题栏中的 **Refresh** 以重新加载最新内容。

### Antigravity CLI

在终端界面中，运行 `/artifacts` 以在键盘驱动的面板中浏览和审阅产物：

*   **工作流**：当智能体生成或修改需要你批准的文件时，终端状态栏会出现通知。
*   **标题大纲**：查看 Markdown 产物时，按 t 打开标题大纲浮层，并直接跳转到某个章节。
*   **丰富的 Markdown 与图表**：查看器会渲染 Markdown 提示框（alert callouts），将轮播块展平为带标签的幻灯片，并在支持 Kitty graphics protocol 的终端（如 Kitty 和 Ghostty）中以图像形式显示内联 Mermaid 图。

## 交互式引导与反馈

反馈是产物工作流的核心机制。根据你的配置，智能体会在中间里程碑处暂停，并在执行前请求你审阅其计划或代码编辑：

*   **引导智能体**：如果某个产物（例如实现计划）与你的目标不符，你可以在智能体修改任何本地文件之前提供内联文字反馈，引导其思路走向正确方向。
*   **精细控制**：这一审批循环确保你始终掌握主导权，让智能体在保持严格的人类参与验证（human-in-the-loop）的同时以高度自主性运行。
