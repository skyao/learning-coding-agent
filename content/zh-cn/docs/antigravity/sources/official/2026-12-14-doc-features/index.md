---
title: "Antigravity 功能总览"
linkTitle: "Antigravity 功能总览"
date: 2026-12-14
originalTitle: "Antigravity features"
sourceUrl: "https://antigravity.google/docs/features/"
altUrls: ["https://antigravity.google/docs/features.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [产品形态, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity App 与 Antigravity CLI 运行同一个智能体，项目定义可访问文件夹及设置与权限，App 支持 Git worktree、按项目作用域配置和多文件夹访问，CLI 默认使用 default-cli-project 并支持 /resume 与 /fork。权限方面 App 默认采用 Request Review 预设，sandbox 外命令需批准，Auto 预设自动评估安全可逆命令，Turbo 提供完全读写权限；CLI 默认 toolPermission 为 request-review，auto 模式在 v1.5.14+ 允许读取工作区外文件。Orchestrator 由规划模型与执行模型协作，子智能体在独立上下文中并行运行，Dynamic Workflows 通过 /run-workflow 生成 Python 编排脚本，browser 子智能体可驱动内置浏览器或 Chrome DevTools MCP。页面还区分了 App 专属能力（如 Knowledge Work 布局、SSH 远程连接、内置浏览器、PDF 与 Jupyter 预览、VCS Review 面板、Automations）和 CLI 专属能力（TUI、/diff、headless 模式 -p、settings.json）。

**保留理由**：按 App 与 CLI 两个入口逐项列出共享及专属功能的开关、版本要求和命令，补充了项目默认值、权限预设行为、Remote Control/Remote Agents 启用方式以及 CLI 配置示例等具体机制。

---
