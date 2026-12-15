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
translation: 待翻译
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
