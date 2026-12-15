---
title: "Design Mode：用可视化提示指挥 Agent"
linkTitle: "Design Mode"
date: 2026-06-05
originalTitle: "Direct agents with visual prompts in Design Mode"
sourceUrl: "https://cursor.com/blog/design-mode"
author: "Erik Nilsson, Ian Huang & Ryo Lu"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 更新 Cursor 浏览器中的 Design Mode，支持点击元素、多选、在页面上绘制以及用语音描述改动，让 Agent 获得所选元素、背后代码、周边布局和页面视觉关系等上下文。多选适合处理元素之间的关联改动，绘制的标注叠加在视口冻结帧上以固定 Agent 看到的页面状态。选择元素会向上下文加入元素身份信息（xpath、组件、属性、计算样式、fiber tree 中的 props）和一张截图。Design Mode 还支持在第一个改动完成前继续提交下一个编辑，便于并行管理多个 subagent；文中称 Composer 2.5 适合这类快速、针对性强的 UI 修改，修改完成后应用会热重载。该功能可在 Agents Window 中使用。

**保留理由**：说明了 Design Mode 的交互方式、元素上下文构成、多任务编辑流程以及模型与应用热重载的配合。

---
