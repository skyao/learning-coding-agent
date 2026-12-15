---
title: "云平台上的 Code Mode"
linkTitle: "云平台上的 Code Mode"
date: 2026-11-23
originalTitle: "Code Mode is now available on cloud providers"
sourceUrl: "https://claude.com/changelog/code-mode-on-cloud-providers"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 扩展机制, 运行环境]
products: [claude-code]
dateNote: "date 取页面标注的发布日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页面导航、产品与部门标签、页尾“Earlier updates”列表，头图已下载到 images/。原文存为 original.md。

**内容摘要**：通过 Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 或 Claude Platform on AWS 使用 Claude Code 的终端会话，现在可以开启 Code Mode。Claude 将相关工具调用合并为一段 JavaScript，适合需要多次工具调用的任务，例如在多个文件中重复编辑。需更新到 2.1.331 或更高版本，并以 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude` 启动。Code Mode 为实验性功能，需手动开启后才启用。

**保留理由**：记录 Code Mode 扩展到云平台的官方公告及启用命令，补充了云平台接入与工具调用机制的细节。

---
