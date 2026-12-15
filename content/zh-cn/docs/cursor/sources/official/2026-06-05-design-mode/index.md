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
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 更新 Cursor 浏览器中的 Design Mode，支持点击元素、多选、在页面上绘制以及用语音描述改动，让 Agent 获得所选元素、背后代码、周边布局和页面视觉关系等上下文。多选适合处理元素之间的关联改动，绘制的标注叠加在视口冻结帧上以固定 Agent 看到的页面状态。选择元素会向上下文加入元素身份信息（xpath、组件、属性、计算样式、fiber tree 中的 props）和一张截图。Design Mode 还支持在第一个改动完成前继续提交下一个编辑，便于并行管理多个 subagent；文中称 Composer 2.5 适合这类快速、针对性强的 UI 修改，修改完成后应用会热重载。该功能可在 Agents Window 中使用。

**保留理由**：说明了 Design Mode 的交互方式、元素上下文构成、多任务编辑流程以及模型与应用热重载的配合。

---

在 Design Mode 中用可视化提示指挥智能体

Erik Nilsson, Ian Huang & Ryo Lu

对话是与智能体（agent）协作的一种界面，但 UI 工作往往具有空间性。设计师、产品经理（PM）和前端开发者常常通过标注来沟通，指向元素、区域或页面的状态。

我们今天更新的设计模式（Design Mode），是我们缩小你所见与智能体所理解之间距离的一部分。它让你在保持流畅工作状态的同时，在上下文中编辑产品。

在 [Cursor 浏览器](https://cursor.com/blog/browser-visual-editor)中，你可以点击任意元素、在页面上绘制，或用语音描述改动，Cursor 会获得编辑代码所需的上下文，而你可以继续处理下一处编辑。

这是一种与智能体一起迭代设计改动更快、更轻松的方式，因为指令不再只是一句话——它还可以包含所选元素、背后的代码、周围的布局以及页面上的视觉关系。

这让「发现问题」与「编辑」之间的循环更紧密。你可以不离开正在运行的产品，直接指向你所指的界面部分，然后继续针对产品本身做引用，同时智能体在底层进行编辑。

## 指向、绘制或口述改动

设计模式提供了几种向智能体传达意图的方式。你可以选择元素、添加多个引用、在界面上绘制，或用语音描述改动。

[视频：点击正在运行的应用中的元素，针对所选元素输入提示词，并 l（Mux 播放 ID O00c003tiRobLfPECXONLxNmNEdQGIP3ddJb24dNTOTDA）](https://stream.mux.com/O00c003tiRobLfPECXONLxNmNEdQGIP3ddJb24dNTOTDA.m3u8)

当改动取决于元素之间的关系时，多选很有用。你可以引用两个组件，让智能体使其中一个与另一个匹配、删除重复内容，或一起调整一组组件。

[视频：选择多个元素，并描述它们应如何一起变化。（Mux 播放 ID Nt3PRe02XuixxdxNpiISlZVyNIf00CdsY00qBgrtVo43NQ）](https://stream.mux.com/Nt3PRe02XuixxdxNpiISlZVyNIf00CdsY00qBgrtVo43NQ.m3u8)

当智能体需要知道指令适用于页面的哪个区域时，绘制很有用。你可以圈出拥挤的部分、框出一个区域，或标记动画页面的一部分。标注覆盖在视口的冻结帧上，因此智能体看到的是你当时回应的确切页面状态。

在此次发布中，你还可以用语音口述指令，我们也让定位更精确、体验更快速。总的来说，这让设计模式中的可视化交互更像正常编辑循环的一部分。

[视频：结合使用语音输入和绘制来描述改动。（Mux 播放 ID rUjpbB00jg00fKieNpUF00BnOIek01KFSBE00zbxg4yJsLYo）](https://stream.mux.com/rUjpbB00jg00fKieNpUF00BnOIek01KFSBE00zbxg4yJsLYo.m3u8)

在底层，选择一个元素会向上下文加入两种互补的信号：元素身份（xpath、组件、属性、计算样式、来自 fiber tree 的 props）和用于空间上下文的截图（布局、周围元素和确切的页面状态）。这为智能体提供了找到源码并高效编辑代码所需的确切信息。

## 让模型匹配工作的节奏

当你打磨用户界面时，一处编辑通常会引出下一处。你调整一个组件，注意到它周围的间距，然后发现另一个组件应如何与之匹配。

设计模式让你在注意到改动时就立即把它们发送出去。你可以指向一个元素、描述改动，移到页面的另一部分，并在第一个编辑完成之前发送另一个编辑。设计模式让你更容易多任务处理，也让管理多个子代理（subagent）成为可能。

这种流程最适合能够快速做出针对性 UI 改动的模型。[Composer 2.5](https://cursor.com/blog/composer-2-5) 擅长这一点，因为它既快速，又擅长界面工作。随着智能体完成任务，应用会热重载（hot reload）。你会看到改动出现在正在运行的产品中，然后继续调整，直到界面对了为止。

我们相信，软件构建的未来能让用户在想要时进入心流状态，在更高层次的抽象与更低层的细节之间无缝切换。设计模式为用户提供了控制力、自主性和精确编辑工具，使这成为可能。

在 [Agents Window](https://cursor.com/docs/agent/agents-window) 中试用设计模式。阅读[浏览器文档](https://cursor.com/docs/agent/tools/browser)了解更多，或[下载 Cursor](https://cursor.com/download)开始使用。
