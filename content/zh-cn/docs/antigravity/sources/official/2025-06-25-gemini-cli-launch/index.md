---
title: "Gemini CLI：你的开源 AI 智能体"
linkTitle: "Gemini CLI 发布"
date: 2025-06-25
originalTitle: "Gemini CLI: your open-source AI agent"
sourceUrl: "https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-cli-open-source-ai-agent/"
altUrls: ["https://blog.google/technology/developers/introducing-gemini-cli-open-source-ai-agent/"]
author: "Taylor Mullen, Ryan J. Salva"
publisher: "Google"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态, 开放与价格]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去网站导航、分享按钮、文末推荐与订阅区，图片下载到 `images/`；大动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Google 推出开源 AI 智能体 Gemini CLI，把 Gemini 直接带入终端，既面向编码，也用于内容生成、问题求解、深度研究和任务管理。个人用户用 Google 账号登录可获得免费的 Gemini Code Assist 许可，使用 Gemini 2.5 Pro 及其 100 万 token 上下文窗口，预览期免费额度为每分钟 60 次、每天 1,000 次模型请求。专业用户可通过 Google AI Studio 或 Vertex AI 密钥按量计费，或购买 Gemini Code Assist Standard/Enterprise 许可。Gemini CLI 以 Apache 2.0 完全开源，内置 Google Search 联网检索、MCP 扩展、自定义提示与 GEMINI.md、脚本非交互调用等能力。它与 Gemini Code Assist 共享同一技术，VS Code 中的 agent 模式面向免费、Standard 和 Enterprise 所有计划通过 Insiders 渠道开放且不额外收费。

**保留理由**：保留 Gemini CLI 发布时的开源许可、免费额度与 MCP、GEMINI.md 等初始能力，为后续过渡到 Antigravity CLI 提供起点对照。

---

Gemini CLI：你的开源 AI 智能体

对开发者而言，命令行界面（CLI）不只是一个工具，更是家。终端的效率、无处不在和可移植性，使其成为完成工作的首选工具。而随着开发者对终端的依赖持续存在，对集成 AI 辅助的需求也同样存在。

这就是我们推出 [Gemini CLI](http://github.com/google-gemini/gemini-cli) 的原因，它是一个开源 AI 智能体（agent），把 Gemini 的能力直接带入你的终端。它提供对 Gemini 的轻量级访问，为你提供从提示词（prompt）到我们模型最直接的路径。虽然它擅长编码，但我们构建 Gemini CLI 是为了做更多事情。它是一个多才多艺的本地实用工具，可用于广泛任务，从内容生成和问题求解到深度研究和任务管理。

我们还将 Gemini CLI 与 Google 的 AI 编码助手 [Gemini Code Assist](https://codeassist.google/) 集成，使所有开发者——使用免费、Standard 和 Enterprise Code Assist 计划的用户——都能在 VS Code 和 Gemini CLI 中获得提示词驱动、AI 优先的编码体验。

[动图：Gemini CLI 演示](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/Gemini_CLI_GIF.gif)

## 面向个人开发者的无与伦比的使用额度

要免费使用 Gemini CLI，只需用个人 Google 账号登录即可获得免费的 Gemini Code Assist 许可。该免费许可让你可以访问 Gemini 2.5 Pro 及其庞大的 100 万 token 上下文窗口。为了确保你在这一预览期间很少（如果有的话）触达限制，我们提供业界最大的额度：每分钟 60 次模型请求、每天 1,000 次请求，且不收费。

如果你是需要同时运行多个智能体的专业开发者，或者你更愿意使用特定模型，你可以使用 [Google AI Studio](https://aistudio.google.com/apikey) 或 [Vertex AI](https://console.cloud.google.com/vertex-ai/studio/multimodal) 密钥按用量计费，或获取 Gemini Code Assist Standard 或 Enterprise 许可。

Gemini CLI 提供业界最大的用量额度：每分钟 60 次模型请求、每天 1,000 次模型请求，且不收费

![说明 Gemini CLI 的用量额度为每分钟 60 次模型请求、每天 1,000 次免费模型请求的信息图](images/img-01-788a23.webp)

## 命令行中的强大模型

Gemini CLI 现已推出预览版，提供强大的 AI 能力，从代码理解和文件操作到命令执行和动态故障排查。它对你的命令行体验带来根本性升级，使你能够用自然语言编写代码、调试问题并简化工作流。

它的能力来自内置工具，让你可以：

- **用 Google Search 为提示词提供依据**，以便你抓取网页并为模型提供实时的外部上下文
- 通过内置支持 Model Context Protocol（MCP）或捆绑的扩展来**扩展 Gemini CLI 的能力**
- **自定义提示词和指令**，让 Gemini 适配你的特定需求和工作流
- 在脚本中以非交互方式调用 Gemini CLI，从而**自动化任务并与现有工作流集成**

Gemini CLI 可用于各种各样的任务，包括用 Veo 和 Imagen 制作一段展示一只姜黄色猫咪在澳大利亚冒险故事的短视频

## 开放且可扩展

由于 Gemini CLI 完全[开源（Apache 2.0）](https://github.com/google-gemini/gemini-cli/blob/main/LICENSE)，开发者可以检查代码以了解其工作原理并验证其安全影响。我们完全期待（也欢迎！）一个全球开发者社区[为这个项目做贡献](https://github.com/google-gemini/gemini-cli/blob/main/CONTRIBUTING.md)，报告 bug、提出功能建议、持续改进安全实践并提交代码改进。在我们的 GitHub 仓库中[发布你的问题](http://github.com/google-gemini/gemini-cli/issues)或[提交你的想法](http://github.com/google-gemini/gemini-cli/discussions)。

我们还把 Gemini CLI 构建为可扩展的，基于 MCP、系统提示词（通过 GEMINI.md）以及个人和团队配置的设置等新兴标准。我们知道终端是个人的空间，每个人都应当拥有让终端独一无二的自主权。

## 与 Gemini Code Assist 共享技术

有时，IDE 才是完成工作的合适工具。到了那个时候，你希望拥有一个强大 AI 智能体的全部能力陪伴在侧，快速迭代、学习和解决问题。

[Gemini Code Assist](https://codeassist.google/) 是 Google 面向学生、爱好者和专业开发者的 AI 编码助手，现在与 Gemini CLI 共享相同的技术。在 VS Code 中，你可以使用 agent 模式将任何提示词放入聊天窗口，Code Assist 会不遗余力地为你编写测试、修复错误、构建功能，甚至迁移你的代码。根据你的提示词，Code Assist 的智能体会制定多步骤计划、从失败的实现路径中自动恢复，并推荐你甚至可能未曾想到的解决方案。

Gemini Code Assist 的聊天智能体是一个多步骤、协作式的推理智能体，扩展了简单命令响应交互的能力

Gemini Code Assist 的 agent 模式通过 [Insiders 渠道](https://developers.google.com/gemini-code-assist/docs/use-agentic-chat-pair-programmer#before-you-begin)面向所有计划（免费、Standard 和 Enterprise）免费提供。如果你还没有使用 Gemini Code Assist，不妨试一试。它的免费层拥有当今市场上最高的使用限额，而且只需不到一分钟即可[开始使用](https://codeassist.google/)。

## 轻松上手

那还等什么？今天就升级你的终端体验，使用 Gemini CLI。通过[安装 Gemini CLI 开始使用](http://github.com/google-gemini/gemini-cli)。你只需要一个电子邮件地址，就能在终端中近乎无限地使用 Gemini。
