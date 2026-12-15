---
title: "Pi 编程智能体：上手、模型与云沙箱实测"
linkTitle: "Pi 上手与云沙箱实测"
date: 2026-12-10
originalTitle: "Pi coding agent: setup, models and running it in a cloud sandbox"
sourceUrl: "https://lizard.build/blog/pi-coding-agent"
author: "Yura Dubinin"
publisher: "Lizard"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境, 实测评测]
products: [pi]
dateNote: "date 取页面 BlogPosting 的 datePublished（UTC）。"
---

{{< source-info >}}

**收录说明**：直接下载 Lizard 博客页面，用 extract.py 抽取 main，删去页面首尾的导航、作者栏、分享组件和 CTA，保留对比表、测试命令与输出（原文用 `[…]` 截短长输出）及 FAQ。发布方 Lizard 是云沙箱厂商，文中演示在其平台创建沙箱运行 Pi，带有厂商场景推广。原文存为 original.md。待翻译。

**内容摘要**：Lizard 的文章介绍 Pi 是 Earendil Inc. 的极简开源终端编程智能体，由 Mario Zechner 发起、MIT 许可，默认四个工具（`read`、`bash`、`edit`、`write`），支持 15+ 模型提供商且运行工具前从不询问；文章记录的 2026 年 12 月 6 日 npm 版本为 1.8.0。文章称 Pi 自身没有沙箱、文档建议在容器或虚拟机中做无人值守运行，并以 Lizard 的 `lizard sandbox create -t claude -s small --timeout 600000` 启动 Firecracker microVM 为例，称 2026 年 12 月 6 日在该沙箱中安装 Pi 1.8.0 用时 17 秒；对比表列出 Pi、Claude Code、OpenCode、Codex CLI 的许可、模型、工具调用前是否询问、内置沙箱、最新 npm 版本（1.8.0、2.1.337、1.19.6、0.174.0）和 GitHub 星数（125,816、158,270、231,298、137,439）。文章还介绍安装配置、模型与订阅、会话树、扩展与 skills、MCP、与其他三款工具的比较、权限与四种本地容器化方案（Docker、Docker Sandboxes、NVIDIA OpenShell、Gondolin），以及云沙箱运行方式：Small 沙箱为 2 vCPU、4 GB 内存、20 GB 盘、每小时 0.0162 美元，默认存活 5 分钟。实测部分在沙箱内用 Ollama 的 `qwen2.5:3b` 让 Pi 为两行 Python 函数写并运行 3 个单元测试，用时 4 分 27 秒，3 个测试因未导入函数而报错但模型最终声称没有失败；同沙箱内 Claude Code 通过 Lizard agent API 完成同一任务用时 7 秒、3 个测试通过，文章并列出 Lizard 试用与 Pro（19 美元/月）限制及 FAQ。

**保留理由**：提供了第三方在云沙箱中用本地 3B 模型实测 Pi 的完整命令、耗时与失败输出，并与 Claude Code、OpenCode、Codex CLI 做了截至 2026-12-06 的横向数据对比。
