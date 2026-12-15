---
title: "使用 Google Antigravity 构建：我们的新智能体开发平台"
linkTitle: "Antigravity 发布"
date: 2025-11-20
originalTitle: "Build with Google Antigravity, our new agentic development platform"
sourceUrl: "https://developers.googleblog.com/build-with-google-antigravity-our-new-agentic-development-platform/"
altUrls: []
author: "Google Antigravity Team"
publisher: "Google Developers Blog"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态, Agent 循环]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去网站导航、分享按钮与相关文章推荐，图片下载到 `images/`。原文存为 original.md，已翻译。

**内容摘要**：Google 推出智能体开发平台 Google Antigravity，将熟悉的 AI 编码体验与 agent-first 界面结合，让智能体跨编辑器、终端和浏览器自主规划、执行并验证复杂任务。平台提供 Editor View 与 Manager Surface 两种交互方式，后者可异步派生、编排并观察多个智能体在不同工作区工作。智能体通过 Artifacts 汇报进度与结果，包括任务列表、实现计划、截图和浏览器录像，用户可直接在 Artifact 上留言反馈，无需中断执行流程。Antigravity 于当天以公开预览形式推出，个人用户免费，支持 macOS、Windows 和 Linux，Gemini 3 Pro 提供较宽松限额，并完整支持 Anthropic Claude Sonnet 4.5 与 OpenAI GPT-OSS。

**保留理由**：提供发布当日的产品定位、编辑器与管理器双界面及 Artifacts 验证机制的一手说明，可用于对照后来拆分为独立桌面应用与 IDE 之前的初始形态。

---

使用 Google Antigravity 构建：我们的新智能体开发平台

![AGY 博客头图](images/img-01-599f3b.png)

开发正在起飞。昨日的工具专注于帮你更快地编写代码；明日的工具需要帮你编排代码。今天，我们推出 [**Google Antigravity**](http://goo.gle/AGY)，一个新的**智能体开发平台**，旨在帮助你以更高层、面向任务的方式工作。

Antigravity 不只是一个编辑器——它是一个开发平台，把熟悉的 AI 驱动编码体验与全新的智能体优先（agent-first）界面结合起来。这让你可以部署智能体，在你的编辑器、终端和浏览器中自主规划、执行并验证复杂任务。

### **一种新的工作方式**

我们构建 Antigravity，是因为我们相信智能体不应只是侧边栏里的聊天机器人；它们应当拥有专门的工作空间。该平台引入了两种与代码交互的不同方式：

- **编辑器视图（Editor View）：** 当你需要亲自动手时，你会得到一个最先进的、AI 驱动的 IDE，配有标签补全和内联命令，支持你已经熟悉的同步工作流。
- **管理器界面（Manager Surface）：** 转变就发生在这里。这是一个专用界面，你可以在此派生、编排并观察多个智能体在不同工作区中异步工作。

![编辑器与打开的智能体管理器](images/img-02-4ce5de.png)

### **工作流中的实际用例**

Antigravity 让你可以外包此前需要不断切换上下文的端到端任务。以下是将其应用于日常开发的三种方式：

- **将复杂、需要多种工具的软件任务委派给智能体：** 智能体可以自主规划并跨编辑器、终端和浏览器执行任务，例如为新功能编写代码、使用终端启动应用，再使用浏览器测试并验证新组件是否按预期工作，全程无需同步的人工干预。
- **以更高层、面向任务的方式提出 UI 修改请求：** 智能体会自主修改代码库（UI 迭代），然后通过产物（Artifacts）——例如截图和演练（walkthrough）——传达进展与结果，这些产物提供必要且充分的上下文，让你轻松审阅并验证智能体的工作，从而建立信任。
- **利用智能体优先（agent-first）的 Manager 界面，在后台派发智能体执行长时间运行的维护任务或 bug 修复：** 这一能力让你可以委派整个任务，例如复现问题、生成测试用例并实现修复，从而专注于自己的主要工作，同时异步观察智能体的进展。

![设置、审阅策略与手动](images/img-03-eddb1a.png)

### **用产物验证，而不是日志**

把工作委派给智能体需要信任，但翻阅原始工具调用很繁琐。Antigravity 的解决方式是让智能体生成**产物（Artifacts）**——有形的交付物，如任务列表、实现计划、截图和浏览器录像。

这些产物让你一眼就能验证智能体的逻辑。如果有什么看起来不对，你可以直接在产物上留下反馈——就像在文档上评论一样——智能体会纳入你的意见，而不会中断其执行流程。

### **为选择与速度而构建**

我们希望 Antigravity 成为你在智能体时代的大本营。它将学习视为核心基础能力，让智能体可以把有用的上下文和代码片段保存到知识库，以改进未来的任务。

Google Antigravity 今天以公开预览形式推出，个人使用免费。这一跨平台解决方案兼容 MacOS、Windows 和 Linux，提供模型可选项，Gemini 3 Pro 有较宽松的速率限制，并完整支持 Anthropic 的 Claude Sonnet 4.5 和 OpenAI 的 GPT-OSS。

前往 [**antigravity.google/download**](http://goo.gle/AGY) 下载，体验起飞。
