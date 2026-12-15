---
title: "Cursor Browser 的可视化编辑器"
linkTitle: "Browser 可视化编辑器"
date: 2025-12-11
originalTitle: "A visual editor for the Cursor Browser"
sourceUrl: "https://cursor.com/blog/browser-visual-editor"
author: "Jason Ginsberg & Ryo Lu"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 为 Cursor Browser 发布可视化编辑器，把 web 应用、代码库和可视化编辑工具放在同一窗口中。用户可跨 DOM 树拖拽排序渲染元素、在侧边栏直接检查和修改 React 组件 props，并通过滑块、调色板及设计系统 token 调整样式、网格、flexbox 与排版。点击任意界面元素后用自然语言描述修改（如 "make this bigger"、"turn this red"），多个 agent 并行执行，几秒内生效；视觉调整完成后可让 agent 定位相关组件并更新底层代码。该功能随 Cursor 2.2 推出。

**保留理由**：记录了 Cursor Browser 可视化编辑器的拖拽、组件 props 编辑与 point-and-prompt 交互方式。

---

Cursor Browser 的可视化编辑器

Jason Ginsberg & Ryo Lu

我们很高兴发布 Cursor Browser 的可视化编辑器。它把你的 web 应用、代码库和强大的可视化编辑工具汇集到同一个窗口中。你可以拖拽元素、直接检查和修改组件，并通过指向和点击来描述更改。现在，产品中的界面变得更加即时和直观，缩小了设计与代码之间的差距。

[视频：演示（Mux 播放 ID uLdyR9C2faex9jMGTGiivDWU5qWRMciBpd56JMr4jqE）](https://stream.mux.com/uLdyR9C2faex9jMGTGiivDWU5qWRMciBpd56JMr4jqE.m3u8)

### 通过拖放重新排列

可视化编辑器让你可以直接操作站点的布局和结构，在 DOM 树中拖放渲染出的元素。

这将可视化设计与编程统一起来。你可以交换按钮顺序、旋转区块，并测试不同的网格配置，而无需切换上下文。一旦可视化设计符合你的设想，告诉 agent 应用它。agent 会定位相关组件并为你更新底层代码。

### 直接测试组件状态

许多现代应用使用 React 构建，其中的组件带有属性（props）来控制不同的组件状态。可视化编辑器让这些 props 很容易地显示在侧边栏中，这样你可以跨组件的不同变体进行更改。

[视频：演示（Mux 播放 ID niE5Vgv5FhesQjdKbPahm8q56uEsUO5FZo01O00TXs8gk）](https://stream.mux.com/niE5Vgv5FhesQjdKbPahm8q56uEsUO5FZo01O00TXs8gk.m3u8)

### 用可视化控件调整属性

可视化编辑器的侧边栏让你用滑块、调色板以及你自己的颜色 token 和设计系统来微调样式。每一次调整都是完全可交互的：实时预览所选颜色的取色器，以及精确调整网格、flexbox 布局和排版的控件。

[视频：演示（Mux 播放 ID 332eccQJqim89mE015tL2A02u00TgitIS4uW6IqAwxI1pE）](https://stream.mux.com/332eccQJqim89mE015tL2A02u00TgitIS4uW6IqAwxI1pE.m3u8)

### 指向并提示

可视化编辑器还让你点击界面中的任何内容并描述你想要更改什么。你可以点击一个元素说「make this bigger」，同时在另一个元素上提示「turn this red」，在第三个元素上输入「swap their order」。这些 agent 并行运行，几秒钟内你的更改就会生效。

[视频：演示（Mux 播放 ID RmyHMtPxF7BJj006ZzNoWB1KHF9SeWZm9SLsqsAVzyiA）](https://stream.mux.com/RmyHMtPxF7BJj006ZzNoWB1KHF9SeWZm9SLsqsAVzyiA.m3u8)

### 提升抽象层级

Cursor 新的可视化编辑器统一了你在设计与代码上的工作，帮助你更好地表达你想要什么，从而让执行不受机械操作的局限。

我们看到这样一个未来：agent 与构建 web 应用的联系更加深入，人类通过更直接地把想法连接到代码的界面来表达想法。这些功能是朝这个方向迈出的一步。

阅读 [Browser 文档](https://cursor.com/docs/agent/tools/browser)。了解 [Cursor 2.2](https://cursor.com/changelog/2-2) 中的所有新功能。
