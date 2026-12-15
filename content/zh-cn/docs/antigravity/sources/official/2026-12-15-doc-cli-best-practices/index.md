---
title: "CLI 最佳实践"
linkTitle: "CLI 最佳实践"
date: 2026-12-15
originalTitle: "CLI best practices"
sourceUrl: "https://antigravity.google/docs/cli/best-practices/"
altUrls: ["https://antigravity.google/docs/cli/best-practices.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 安全, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：总结 Antigravity CLI 的工作流、提示架构与本地配置建议。建议先建立本地验证循环（单元测试、构建命令或格式化脚本），复杂改动按探索、规划、执行分阶段推进；用 @ 补全路径、Ctrl+V 附上截图或录屏等视觉证据。在工作区根目录放置 GEMINI.md 或 AGENTS.md 规则文件，并按项目风险配置权限：auto 模式在终端沙箱中运行命令，或设置 toolPermission 为 request-review（默认）、proceed-in-sandbox、strict（覆盖 auto 模式）。TUI 会话中用 Esc 及时中断，用 /rewind 回退、/compact 在里程碑间压缩、/fork 分支实验并在失败时用 /resume 切回。自动化方面可用 -p 运行非交互命令并让主 agent 派生并发后台子 agent。

**保留理由**：提供 CLI 的验证循环、探索-规划-执行流程、权限预设对比（request-review / proceed-in-sandbox / strict 与 auto 的关系）以及会话纠偏与脚本化建议。
