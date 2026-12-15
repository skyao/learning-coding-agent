---
title: "选择 Antigravity 界面"
linkTitle: "选择界面"
date: 2026-12-15
originalTitle: "Choosing a surface"
sourceUrl: "https://antigravity.google/docs/learn/choosing-a-surface/"
altUrls: ["https://antigravity.google/docs/learn/choosing-a-surface.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：文档比较 Antigravity 的四种界面：桌面 Antigravity App、终端 Antigravity CLI（`agy`）、IDE 扩展和 Python SDK（`google-antigravity`），并按使用场景给出选择建议。App、CLI 和 IDE 扩展是同一 assistant 的三个入口，共享登录、项目指令和 `.agents/` 与 `~/.gemini/config/` 自定义目录（含 skills 和 App 安装的插件）；App 额外提供定时 Automations、MCP Apps 和通过 SSH 访问远程 Linux 文件夹，个人账号可选 Software Engineering 或 Knowledge Work 布局（企业及 Gemini Enterprise 账号固定 Software Engineering）。Python SDK 则由用户代码调用 assistant，可接自定义函数、审批规则和 LiteRT、Ollama 等离线本地模型；CLI 的终端偏好、快捷键和额外 skill 目录不随其他界面共享。

**保留理由**：对照 App、CLI、IDE 扩展和 Python SDK 的适用场景、共享与独有配置、界面布局及离线模型能力，是跨界面分工的总览。
