---
title: "Codex 文档：Codex 运行环境"
linkTitle: "Codex 运行环境"
date: 2026-12-15
originalTitle: "Codex environments"
sourceUrl: "https://learn.chatgpt.com/docs/environments/modes"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文末尾的 Illustration 行按文字说明保留，未配图。待翻译。

**内容摘要**：在 ChatGPT 桌面 app 中打开 Codex 并新建 chat 时，需选择运行位置：Local 直接在当前项目目录工作，Worktree 在 Git worktree 中隔离改动，Cloud 在独立工作区运行远程任务。原文说明 Local 和 Worktree 对话都在本机运行，可用 Work in 选择 This computer 或 Cloud；也可在网页或手机上开始和继续 cloud 任务。创建环境要在网页或桌面 app 新建任务，选 Work in > Cloud，打开 Select environment 并选择 Create environment，Codex 会检查所选仓库并帮助准备和测试其设置后再发布。每个 Cloud 任务有独立的工作文件，本机的本地文件、运行进程、浏览器登录和 VPN 访问不会自动转移到 cloud 任务。

**保留理由**：该页是 Codex 官方对 Local、Worktree、Cloud 三种环境模式的说明，给出环境创建、共享和 cloud 任务隔离边界的一手描述。
