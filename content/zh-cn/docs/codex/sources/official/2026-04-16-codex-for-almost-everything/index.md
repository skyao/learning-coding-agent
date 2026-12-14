---
title: "Codex 几乎适用于一切"
linkTitle: "Codex 几乎适用于一切"
date: 2026-04-16
originalTitle: "Codex for (almost) everything"
sourceUrl: "https://openai.com/index/codex-for-almost-everything/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [功能更新, 产品形态, 扩展机制, 上下文工程]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 6 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。已翻译。

**内容摘要**：OpenAI 称每周有超过 300 万开发者使用 Codex，并发布一次重大更新。Codex 可通过 background computer use 用自己的光标操作电脑应用，多个 agent 可在 Mac 上并行；Codex app 新增应用内浏览器、使用 gpt-image-1.5 生成图片、超过 90 个新插件（含 skills、应用集成和 MCP servers）。开发流程方面支持处理 GitHub review 评论、多个终端标签页、SSH 连接远程 devbox（alpha）以及侧边栏文件预览。automations 可复用已有对话线程并让 Codex 为自己安排未来任务；另有 memory 预览和主动建议功能。更新向使用 ChatGPT 登录的桌面 app 用户推出，computer use 首先在 macOS 提供，个性化功能稍后面向 Enterprise、Edu 及欧盟和英国用户。

**保留理由**：记录 Codex app 在 2026 年 4 月从编码扩展到 computer use、浏览器、插件、memory 与长期自动化的一次集中发布，是这些功能首次出现的官方时间点。

---

Codex 几乎适用于一切

我们发布一次 Codex 的重大更新，让它成为每周使用它的 300 多万名开发者的更强伙伴，加速贯穿整个软件开发生命周期的工作。

Codex 现在可以在你身边操作你的电脑、与你日常使用的更多工具和应用协作、生成图片、记住你的偏好、从先前的行动中学习，并承担持续性和可重复的工作。Codex 应用现在还包含对开发者工作流的更深入支持，例如评审 PR、查看多个文件和终端、通过 SSH 连接远程 devbox，以及一个应用内浏览器，让前端设计、应用和游戏的迭代更快。

## 把 Codex 扩展到编码之外

借助后台电脑操作（background computer use），Codex 现在可以用自己的光标看、点击和输入，从而使用你电脑上的所有应用。多个智能体可以在你的 Mac 上并行工作，而不会干扰你在其他应用中的工作。对开发者来说，这对迭代前端改动、测试应用，或在没有开放 API 的应用中工作很有帮助。

[视频：展示电脑操作的视频](https://vimeo.com/1183780832)

Codex 也开始原生地与网页协作。该应用现在包含一个应用内浏览器，你可以在页面上直接评论，向智能体给出精确的指令。这对当下的前端和游戏开发很有用，随着时间推移我们计划扩展它，让 Codex 能够完全操控浏览器，而不仅限于 localhost 上的 Web 应用。

[视频：展示电脑操作功能的视频](https://vimeo.com/1183780962)

Codex 现在可以使用 [gpt-image-1.5](https://developers.openai.com/api/docs/models/gpt-image-1.5) 生成并迭代图片。结合截图和代码，它有助于在同一个工作流中为产品概念、前端设计、原型稿和游戏创建视觉素材。

[视频：展示图片生成的视频](https://vimeo.com/1183780933)

我们还发布 90 多个新插件，它们把 skills、应用集成和 MCP 服务器组合起来，给 Codex 更多在你各工具之间收集上下文和采取行动的方式。开发者会觉得最有用的新插件包括帮助管理 JIRA 的 Atlassian Rovo、CircleCI、CodeRabbit、GitLab Issues、Microsoft Suite、Neon by Databricks、Remotion、Render 和 Superpowers。

[视频：展示插件的视频](https://vimeo.com/1183781009)

## 贯穿软件开发生命周期的工作

该应用现在支持处理 GitHub 评审评论、运行多个终端标签页，以及以 alpha 形式通过 SSH 连接远程 devbox。它还让你可以在侧边栏直接打开文件，并为 PDF、电子表格、幻灯片和文档提供富预览，还可以使用新的摘要面板跟踪智能体的计划、来源和产物。

[视频：展示产物的视频](https://vimeo.com/1183780755)

这些改进合在一起，让人在一个工作区内更快地走过软件开发生命周期的各个阶段：编写代码、检查输出、评审改动，以及与智能体协作。

## 让工作随时间延续

我们扩展了自动任务（automations），允许复用已有的对话线程，保留此前积累的上下文。Codex 现在可以为自己安排未来的工作，并自动唤醒以继续一项长期任务，可能跨越数天或数周。

团队把自动任务用于各种事情，从落地已经打开的拉取请求，到跟进任务，以及在 Slack、Gmail 和 Notion 等工具中紧跟快速变化的对话。

[视频：展示自动任务的视频](https://vimeo.com/1183782137)

我们还在发布记忆（memory）的预览，它让 Codex 记住先前经验中的有用上下文，包括个人偏好、纠正，以及花时间才收集到的信息。这帮助后续任务更快完成，并达到此前只有靠大量自定义指令才能达到的质量水平。

Codex 现在还会主动提议有用的工作，从你停下的地方继续。利用来自项目、已连接插件和记忆的上下文，Codex 现在可以建议如何开始你的一天工作，或从先前项目的哪里接续。例如，Codex 可以找出 Google Docs 中需要你关注的未解决评论，从 Slack、Notion 和你的代码库中提取相关上下文，然后给你一份按优先级排序的行动清单。

## 可用性

从今天起，这些更新向已使用 ChatGPT 登录的 Codex 桌面应用用户推出。

包括上下文感知建议和记忆在内的个性化功能将很快向 Enterprise、Edu 用户以及欧盟和英国用户推出。电脑操作最初在 macOS 上提供，并将很快向欧盟和英国用户推出。

如果你一直在终端或编辑器中使用 Codex，试试在其余工作流中也用它。如果你还没试过 Codex，[下载应用](https://openai.com/codex/)开始使用。

## 下一步

在 Codex 发布仅仅一年里，开发者使用 Codex 的方式已经扩展。开发者从用 Codex 写代码开始，然后越来越多地用它理解系统、收集上下文、评审工作、调试问题、与队友协调，并让更长时间运行的工作持续推进。

我们的使命是确保 AGI 造福全人类。这包括缩小人们能想象的东西与他们能构建的东西之间的差距。这次发布让 Codex 更贴近构建软件所涉及的工具、工作流和决策，很快还会有更多内容。

## 作者

OpenAI
