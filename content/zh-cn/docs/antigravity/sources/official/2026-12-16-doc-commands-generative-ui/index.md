---
title: "生成式 UI 命令（/generative_ui）"
linkTitle: "生成式 UI 命令"
date: 2026-12-16
originalTitle: "Generative UI command (/generative_ui)"
sourceUrl: "https://antigravity.google/docs/commands/generative-ui/"
altUrls: ["https://antigravity.google/docs/commands/generative-ui.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：`/generative_ui` 让 Antigravity App 的 agent 用可交互的 HTML 构件回答，而不是只靠文字描述；CLI 不提供该命令。每个构件是单个 HTML 文件，作为对话的 artifact 保存，默认在侧边面板打开，紧凑的小图表可以内联出现在回复中，内联高度上限为 500 像素。该命令运行内置 skill，因此 agent 在需要视觉展示时也可自行使用；构件采用 App 主题颜色，可在侧面板以完整高度打开并导出。构件在隔离框架中运行，不能访问用户文件或 App 其余部分、不能嵌入其他网页，也不能加载外部脚本（Tailwind CSS 脚本除外），图表用 HTML、SVG 或 canvas 绘制；内容在 agent 构建时写入 HTML，代码或数据变化后需让 agent 更新构件。

**保留理由**：说明 `/generative_ui` 生成的 HTML 构件的内联与独立面板两种放置方式、500 像素高度限制以及沙箱、外部脚本和静态快照等具体行为约束。
