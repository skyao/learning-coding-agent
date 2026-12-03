---
title: "Pi 官网首页"
linkTitle: "官网首页"
date: 2026-12-01
originalTitle: "Pi Coding Agent"
sourceUrl: "https://pi.dev/"
author: "未署名"
publisher: "Pi（pi.dev）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [产品形态, Agent 循环]
products: [pi]
dateNote: "产品主页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：pi.dev 首页。直接下载网页，用 extract.py 抽取 div.page-shell--home；删去日历提醒、滚动提示等装饰行。页面中的演示视频由脚本加载，静态 HTML 只剩标题（形如「Pi - …」）和页首一组视频说明，标题改为占位行，说明文字照录在开头（无法确定与哪段视频对应）。原文存为 original.md。已翻译。

**内容摘要**：pi.dev 首页称 Pi 是极简的 agent harness，让用户把 Pi 适配到自己的工作流，默认不带子智能体和计划模式，并列出四种模式（交互、print/JSON、RPC、SDK），以 OpenClaw 作为集成实例。页面写到支持 15+ 提供商、数百个模型（`/model` 或 `Ctrl+L` 切换，`Ctrl+P` 循环收藏）；会话以树形存储，用 `/tree` 导航，`/export` 导出 HTML，`/share` 上传 GitHub gist；`Enter` 发送 steering 消息，`Alt+Enter` 发送 follow-up。「What we didn't build」一节列出 MCP（现标为「Now with MCP+Codemode」，内置 MCP 并有 Codemode）、子智能体（用 tmux）、权限弹窗（用容器或自建确认流程）、计划模式、内置待办、后台 bash（用 tmux）；还介绍 `AGENTS.md`、`SYSTEM.md`、skills、提示词模板和 `pi install` 包机制，并称有 50+ 扩展示例。

**保留理由**：官方面向用户的定位表述，特别是「No MCP」被改为「Now with MCP+Codemode」的页面措辞，可作为 Pi 立场变化的时间点证据（取文日 2026-12-01）。

---

这里我们让 Pi 构建一个带自定义 TUI 的工作流扩展，以简化提交和推送流程。

这只是你可以选择的模型的一小部分。

你可以回退到任何先前的消息，从那里分支，并与他人分享整个会话。

Pi 支持技能、AGENTS.md 文件，并因其极简系统提示词而非常 token 高效。

按 Enter 立即引导当前运行，或按 Alt+Enter 在它完成后排入一条跟进消息。

我们在这里用 Pi TUI 构建一个使用 print 模式的基于 Pi 的 shell 脚本。

这演示了一个更深度定制的 Pi 安装，使用 [Ben Vinegar](https://github.com/benvinegar/) 的第三方扩展 [@termdraw/pi](https://github.com/benvinegar/termdraw/)，它让你可以画图。

有许多 agent harness，但这个是属于你的

Pi 是一个极简的 agent harness。把 Pi 适配到你的工作流，而不是反过来。

`curl -fsSL https://pi.dev/install.sh | sh``powershell -c "irm https://pi.dev/install.ps1 | iex"``npm install -g --ignore-scripts @earendil-works/pi-coding-agent``pnpm add -g --ignore-scripts @earendil-works/pi-coding-agent``bun add -g --ignore-scripts @earendil-works/pi-coding-agent`

[视频：Pi - 让它成为你的](https://pi.dev/)

## 为什么用 Pi？
[视频：Pi - 操作网站](https://pi.dev/)

Pi 是一个极简的 agent harness。把 Pi 适配到你的工作流，而不是反过来。用[扩展](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#extensions)、[技能](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#skills)、[提示词模板](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#prompt-templates)和[主题](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#themes)定制 Pi。把它们打包为 [Pi 包](https://pi.dev/packages)，通过 npm 或 git 分享。

Pi 自带强大的默认值，但跳过子智能体和计划模式这类功能。让 Pi 建你想要的，或安装一个按你的方式做事的包。

四种模式：交互式、print/JSON、[RPC 和 SDK](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#programmatic-usage)。真实集成见 [OpenClaw](https://github.com/OpenClaw/OpenClaw)。

[阅读文档](https://docs.pi.dev/latest)

## 改 harness，而不是改你的工作流
[视频：Pi - 构建自定义工作流扩展](https://pi.dev/)

Pi 不是一个封死的产品。如果你需要某个命令、工具、提供商、工作流或 UI 调整，直接让 Pi 去建。它会即时定制自己。

让 Pi 就地改造自己，按 `/reload`，然后继续。如果你觉得你建的东西对别人有用，分享它！

## 15+ 提供商，数百个模型
[视频：Pi - 在会话中途切换模型](https://pi.dev/)

Anthropic、OpenAI、Google、Azure、Bedrock、Mistral、Groq、Cerebras、xAI、Hugging Face、Kimi For Coding、MiniMax、NVIDIA、OpenRouter、Ollama，以及更多。通过 API 密钥或 OAuth 认证。

用 `/model` 或 `Ctrl+L` 在会话中途切换模型。用 `Ctrl+P` 在你收藏的模型之间循环。

通过 [models.json](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/docs/models.md) 或[扩展](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/docs/custom-provider.md)添加自定义提供商和模型。

## 树形、可分享的历史
[视频：Pi - 分支并分享会话树](https://pi.dev/)

会话以树形存储。用 `/tree` 导航到任何先前的点并从那里继续。所有分支都放在一个文件里。按消息类型过滤，把条目标记为书签。

用 `/export` 导出为 HTML，或用 `/share` 上传到 GitHub gist，得到一个能渲染它的可分享 URL。[示例会话](https://pi.dev/session/#0ea51497613daf7e1de28ee99950b074)。

## 上下文工程
[视频：Pi - 加载项目技能和指令](https://pi.dev/)

Pi 的[极简系统提示词](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/system-prompt.ts)和可扩展性让你做真正的上下文工程。控制什么进入上下文窗口以及如何管理它。

**AGENTS.md：** 启动时从 `~/.pi/agent/`、父目录和当前目录加载的项目指令。

**SYSTEM.md：** 按项目替换或追加默认系统提示词。

**压缩（Compaction）：** 接近上下文限制时自动总结较旧的消息。可通过[扩展](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/custom-compaction.ts)完全定制：实现基于主题的压缩、代码感知的摘要，或使用不同的总结模型。

**技能（Skills）：** 带指令和工具的能力包，按需加载。渐进式披露而不破坏提示词缓存。见[技能](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#skills)。

**提示词模板：** 作为 Markdown 文件的可复用提示词。输入 `/name` 展开。见[提示词模板](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#prompt-templates)。

**动态上下文：**[扩展](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#extensions)可以在每轮之前注入消息、过滤消息历史、实现 RAG，或构建长期记忆。

## 引导或跟进
[视频：Pi - 引导正在运行的 agent](https://pi.dev/)

在 agent 工作时提交消息。`Enter` 发送一条引导消息（在当前工具后送达，中断剩余工具）。`Alt+Enter` 发送一条跟进消息（等到 agent 完成）。

## 四种模式
[视频：Pi - 在 print 模式生成 shell 脚本](https://pi.dev/)

**交互式：** 完整的 TUI 体验。

**Print/JSON：** `pi -p "query"` 用于脚本，`--mode json` 用于事件流。

**RPC：** 基于 stdin/stdout 的 JSON 协议，用于非 Node 集成。见 [docs/rpc.md](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/docs/rpc.md)。

**SDK：** 把 Pi 嵌入你的应用。真实示例见 [OpenClaw](https://github.com/OpenClaw/OpenClaw)。

## 原语，而非功能
[视频：Pi - 安装第三方扩展](https://pi.dev/)

其他 agent 内置的功能，你可以自己建。扩展是 TypeScript 模块，可以访问工具、命令、键盘快捷键、事件和完整 TUI。

[子智能体](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/subagent/)、[计划模式](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/plan-mode/)、[权限门](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/permission-gate.ts)、[路径保护](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/protected-paths.ts)、[SSH 执行](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/ssh.ts)、[沙箱](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/sandbox/)、MCP 集成（与内置 MCP 并存，仍受支持）、自定义编辑器、状态栏、浮层。

不想自己建？让 Pi 替你建。或安装一个按你的方式做事的[包](https://pi.dev/packages)。见 [50+ 示例](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/)。

把扩展、技能、提示词和主题打包成 Pi 包。从 npm 或 git 安装：

`$ pi install npm:@foo/pi-tools  
$ pi install git:github.com/badlogic/pi-doom`

[浏览包](https://pi.dev/packages)

[而且它能玩 doom](#)

![在 Pi 中运行 Doom](images/img-01-eeddd5.png)

图 01 | DOOM 扩展

## 我们没有建的东西
Pi 有极强的可扩展性，所以它不必规定你的工作流。其他工具内置的功能可以用[扩展](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#extensions)、[技能](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#skills)构建，或从第三方 [Pi 包](https://pi.dev/packages)安装。这保持核心极简，同时让你把 Pi 塑造成适合你工作方式的样子。

[阅读博客文章](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/)

- ### ~~无 MCP~~ 现在有 MCP+Codemode

  MCP 已内置，Codemode 让 agent 在 JavaScript 沙箱中组合工具调用。MCP 扩展也仍然受支持。[我们为什么改变主意](https://earendil.com/posts/you-said-no-mcp/)
- ### 没有子智能体

  通过 tmux 启动 Pi 实例，或用[扩展](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#extensions)建自己的，或安装一个按你的方式做事的包。
- ### 没有权限弹窗

  在容器中运行，或用[扩展](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#extensions)按你的环境和安全要求构建自己的确认流程。
- ### 没有计划模式

  把计划写到文件，或用[扩展](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#extensions)建它，或安装一个包。
- ### 没有内置待办

  用 TODO.md 文件，或用[扩展](https://github.com/earendil-works/pi/tree/main/packages/coding-agent#extensions)建自己的。
- ### 没有后台 bash

  用 tmux。完全可观测，直接交互。

## 参与 Pi
- ### 问题

  [GitHub](https://github.com/earendil-works/pi/issues) 用于 bug 和功能。
- ### Discord

  [社区服务器](https://discord.com/invite/nKXTsAcmbT)用于讨论和分享。
- ### 文档

  [阅读文档](https://docs.pi.dev/latest)或浏览 [GitHub 上的源码](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/docs)。
