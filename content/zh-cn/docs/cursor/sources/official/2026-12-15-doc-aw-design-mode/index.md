---
title: "Design Mode 设计模式"
linkTitle: "Design Mode 标注"
date: 2026-12-15
originalTitle: "Design mode"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/design-mode"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Design Mode 让用户在 Agents Window 的内嵌浏览器中通过标注运行中的应用来指挥 agent：点击 Annotate 或按 `Cmd+Shift+D` / `Ctrl+Shift+D` 打开，可选中元素、Shift 多选、拖拽框选区域并绘制标记、就地编辑文本、打开 CSS 属性检查器修改样式，以及用 Dictate 语音输入标注。每条标注会向 agent 发送文本和两类上下文：所选元素的标签、id、classes、属性、CSS 选择器路径、可见文本前 200 个字符、尺寸位置和六项计算样式（React、Vue、Svelte 还包含组件名和组件栈），以及裁剪到元素或带标记区域的截图。Batch edits 开关控制逐条发送或汇总为编号 pin 一次性发送；`Cmd+L` / `Ctrl+L` 和 `Option` / `Alt` + 点击可把内容放入聊天输入。Annotate 需要 Grok Build 3.24.18 或更高版本，Canvas 标签页保留旧版笔形 Design Mode 图标且不支持 Batch edits 和就地文本编辑。

**保留理由**：详列 Design Mode 的交互手势、发送给 agent 的元素字段与截图上下文、批量发送规则及 3.24.18 版本门槛。

---

设计模式（Design Mode）

Design Mode（设计模式）让你通过在运行中的应用上留下标注来指挥智能体。在 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window) 中打开浏览器，点击 **Annotate**，指向你想更改的地方：页面中的一个元素、一个区域或一段文本。Grok Build 会把每条标注连同它所需的上下文发送给智能体，智能体编辑代码，而你继续处理下一处更改。

UI 工作往往具有空间性。与其用一句话描述更改，不如直接指向它。每条标注都包含你所选对象的详情和一张截图，使智能体能找到正确的代码。

\[图：Design Mode 选中一个元素：指针经过小标题并点击该标题，打开一条标注，输入更改并发送，智能体编辑该组件，使标题显示 Get paid without chasing。\]

点击运行应用中的一个元素，针对该选中元素发出提示词，让智能体编辑代码。

## 打开设计模式

Design Mode 位于 Agents Window 内的浏览器中。点击浏览器工具栏中的 **Annotate**，或聚焦浏览器并按 `Cmd+Shift+D` / `Ctrl+Shift+D`。命令面板也把同一操作列为 **Toggle Design Mode**。

在你第一次打开 Design Mode 之前，**Annotate** 按钮会显示一个带简短演示的 **Try Annotate** 预览。留下超过五条标注后，该按钮只显示图标。

页面顶部的一条提示行显示每一步的手势。要退出，点击提示行中的退出按钮、再次按快捷键，或按 `Esc`。`Esc` 会先取消一次标记笔画、文本编辑或打开的标注，只有在没有其他打开内容时才退出。

> [!NOTE]
>
> Annotate 在 Grok Build 3.24.18 或更高版本中可用。更早的版本在浏览器工具栏中改为显示一个标有 **Design Mode** 的笔形图标。

## 指挥智能体的方式

每条标注都从你在页面上选取的某个对象开始。

### 选择一个元素

点击任意元素即可选中它并打开一条标注，然后输入更改。点击之前，按 `Arrow Up` 或 `Arrow Down` 把高亮移动到该元素的父元素或子元素。

### 选择多个元素

按住 `Shift` 并点击更多元素，把它们加入同一条标注。当更改取决于元素之间的关系时，多选很有帮助。例如引用两个组件并让智能体使其中一个匹配另一个、删除重复内容，或一起调整一组元素。

\[图：Design Mode 中一条标注包含两个元素：点击主按钮，Shift 点击导航中的 Sign in，标注要求让 Sign in 匹配该按钮并发送，智能体编辑导航栏，使 Sign in 变成一个小号主按钮。\]

选择多个元素并描述它们应如何一起更改。

### 标记一个区域

在页面上拖动以框出一个区域，然后描述更改。按住 `Shift` 把拖动锁定到单个轴，或按住 `Option` / `Alt` 从中心绘制框选。

在你标记区域时，提示行会显示标记工具 **Draw**、**Ellipse**、**Rectangle** 和 **Arrow**。圈出一个拥挤的区域，或指向需要处理的部分。按 `Cmd+Z` / `Ctrl+Z` 撤销标记。

### 就地编辑文本

双击文本元素以在页面上编辑其文本。按 `Return` / `Enter` 保存编辑，或按 `Esc` 还原。文本编辑总是等待 [Send](#send-notes)。

### 编辑 CSS 属性

在单个元素的标注上，点击 **Edit CSS properties** 打开该元素的 CSS 检查器。筛选列表以查找属性并更改其值。Grok Build 会把你的 CSS 编辑连同标注一起发送。

### 口述标注

说出标注而不是输入它。一旦标注有了文本或 CSS 编辑，它会显示一个 **Dictate** 按钮。点击它，或在说话时按住它。

\[图：Design Mode 位于 Agents Window 中：在运行中的网站上围着两个堆叠按钮画了一个圈，把更改口述到标注中并发送，智能体编辑该组件，使两个按钮并排显示。\]

把语音输入和绘制结合起来描述更改。

## 发送标注

标注卡片中的 **Batch edits** 开关控制每条标注是否单独发送给智能体。它默认关闭。

* **Batch edits 关闭。** 在元素或区域标注中按 `Return` / `Enter` 即可立即把它发送给智能体。按钮文字为 **Send note**。
* **Batch edits 打开。** 标注以带编号的图钉形式收集在页面上，浏览器工具栏中一个带计数的 **Send** 按钮取代 **Annotate**。点击一次会把所有待发送标注作为一条消息发送。

无论开关如何设置，文本编辑总是等待 **Send**。打开 **Send** 旁边的列表可查看待发送标注，或用 **Clear All** 全部移除。发送所有待发送标注也会退出 Design Mode。如果你在仍有待发送标注时退出，**Send** 会留在工具栏中，直到你发送或清除它们。

在标注或文本编辑中按 `Cmd+L` / `Ctrl+L`，可把其内容放入聊天输入，而不是发送它或把它留待 **Send**。

按住 `Option` / `Alt` 并点击元素，可直接把它加入聊天输入而无需打开标注。在标注打开时，`Option` / `Alt` + 点击会把该元素加入那条标注。

## 键盘快捷键

| 操作 | 快捷键 |
| :----- | :------- |
| 切换 Design Mode | `Cmd+Shift+D` / `Ctrl+Shift+D` |
| 向标注添加元素 | `Shift` + 点击 |
| 高亮父元素或子元素 | `Arrow Up` 或 `Arrow Down` |
| 标记区域 | 拖动 |
| 在页面上编辑文本 | 双击 |
| 发送或保存标注 | `Return` / `Enter` |
| 把标注或文本编辑加入聊天输入 | `Cmd+L` / `Ctrl+L` |
| 把元素加入聊天输入 | `Option` / `Alt` + 点击 |
| 撤销标记 | `Cmd+Z` / `Ctrl+Z` |
| 取消当前步骤或退出 | `Esc` |

## 智能体看到的内容

你发送的每条标注都会给智能体你的文本以及两类上下文：

* **元素详情。** 对于每个选中的元素，智能体获得标签、id、classes、属性、一条 CSS 风格的选择器路径、可见文本的前 200 个字符，以及元素的尺寸和位置。它还会获得六项计算样式：color、background color、font size、font family、display 和 position。在 React、Vue 和 Svelte 应用中，详情还包括组件名和组件栈，使智能体能找到源代码。
* **一张截图。** 当你保存标注时，Grok Build 会把截图裁剪到该元素，或裁剪到画有你标记的区域。

## Canvas 标签页

[Canvas](https://docs.grok.com/build/agents-window/agent/tools/canvas) 标签页保留较旧的笔形图标 **Design Mode** 切换。在那里，标注直接进入聊天，**Batch edits** 不适用，也不支持就地文本编辑。拖动以自由绘制，或按住 `Shift` 并拖动以绘制框选。

## 在工作流中操作

当你完善一个界面时，一处编辑通常会引出下一处。你调整一个组件，注意到它周围的间距，然后看到另一个组件应该如何与之匹配。

Design Mode 让你在注意到这些编辑时就发送它们。指向一个元素，描述更改，移动到页面另一部分，在第一条标注完成之前发送另一条标注。Grok Build 对智能体工作时发送的标注的处理方式，与处理你[输入的后续消息](https://docs.grok.com/build/agents-window/agent/overview#queued-messages)相同。要收集一轮标注并一起发送，请打开 **Batch edits**。如果你的开发服务器热重载，更改会在智能体完成时出现在运行的应用中。

这种流程最适合快速且擅长界面工作的模型。Grok Build 推荐 [Composer 2.5](https://cursor.com/blog/composer-2-5)。

## 相关

* [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)
* [Browser](https://docs.grok.com/build/agents-window/agent/tools/browser)
