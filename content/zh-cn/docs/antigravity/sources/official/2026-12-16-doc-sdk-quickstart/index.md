---
title: "快速开始"
linkTitle: "快速开始"
date: 2026-12-16
originalTitle: "Quickstart"
sourceUrl: "https://antigravity.google/docs/sdk/quickstart/"
altUrls: ["https://antigravity.google/docs/sdk/quickstart.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：文档介绍 Python SDK google-antigravity 的安装与基本用法：要求 Python 3.10 或更高（PyPI 发布 3.10 到 3.13 的分类器），模型后端可选 Gemini API key、Gemini Enterprise Agent Platform 的 API key 或 ADC，以及 LiteRT 或本地 OpenAI 兼容服务器；需从 PyPI 安装，因为平台 wheel 内含预编译 Go 运行时 localharness，覆盖 macOS arm64/x86_64（macOS 11.0+）、Linux x86_64/aarch64 和 Windows x86_64/arm64 共 6 个平台目标，单独克隆 GitHub 仓库无法运行 agent。配置 GEMINI_API_KEY 后，示例 hello_agent.py 在 async with Agent(config) 中启动 localharness 并默认使用模型 gemini-4-hydrogen；同一会话内多次 agent.chat() 共享状态保存多轮对话，ChatResponse 可分别迭代文本 token 与 response.thoughts 流式输出。文档还说明 LocalAgentConfig 的默认行为：workspaces 默认为当前目录，启用内置工具并把路径操作限制在配置的工作区（外加 app_data_dir、skills_paths 和系统临时目录），并应用 policy.confirm_run_command()——无确认处理器时允许工作区文件操作但拒绝 shell 执行 run_command；最后给出用 run_interactive_loop() 启动交互式终端的示例，以及 [otel]、litert-lm、watchfiles 三个可选扩展包的安装条件。

**保留理由**：给出 SDK 安装的平台 wheel 覆盖范围与运行时 localharness 说明、多轮与流式代码示例、LocalAgentConfig 默认工作区与命令确认策略，以及交互终端辅助函数的用法。
