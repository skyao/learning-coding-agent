---
title: "CLI 命令参考"
linkTitle: "CLI 命令参考"
date: 2026-12-15
originalTitle: "CLI commands"
sourceUrl: "https://antigravity.google/docs/cli/reference/"
altUrls: ["https://antigravity.google/docs/cli/reference.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：汇总 Antigravity CLI 的 TUI 斜杠命令、默认快捷键、启动 flags、agy 子命令和 settings.json 配置项。斜杠命令覆盖 /agents、/boost、/browser、/btw、/compact、/diff、/fork、/goal、/plan、/swarm、/teamwork、/voice 等，并标注 /codesearch 已移除、/settings 是 /config 别名等。启动 flags 包括 --mode（auto 需要终端沙箱，v1.3.5+ macOS/Linux、v1.4.4+ Windows，且不适用于商业/企业账号）、--model、--effort、--sandbox、--dangerously-skip-permissions、--remote-agent、--settings 等；子命令有 agy acp、agents、conversations、login、mcp、models、mic-serve、plugin、remote-control、update、usage（v1.5.22+）。settings.json 位于 ~/.gemini/antigravity-cli/settings.json，列出 agentMode、toolPermission、artifactReviewPolicy、enableTerminalSandbox、historySize（默认 2000，-1 保留全部，0 清空）、usageIndicators、permissions、orchestrator、voice 等键及默认值，如 agentMode 在可用时默认 auto（v1.5.7+）。环境变量包括 AGY_CLI_GRAPHICS 和 AGY_CLI_OSC94。

**保留理由**：唯一按表列出 CLI 全部斜杠命令与别名、快捷键、启动 flags、子命令、settings.json 每个配置键的默认值与可用版本，以及渲染相关环境变量，是核对 CLI 行为与版本差异的基准。
