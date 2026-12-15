---
title: "OpenCode 试验持久 JavaScript REPL，复用跨轮次辅助函数"
linkTitle: "OpenCode 持久 REPL 试验"
date: 2026-12-14
originalTitle: "OpenCode wants to stop AI coding agents from rewriting the same code over and over"
sourceUrl: "https://thenewstack.io/opencode-persistent-javascript-repl/"
altUrls: []
author: "Amanda Caswell"
publisher: "The New Stack"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 上下文工程, 扩展机制]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载该页被 Cloudflare 验证页拦截，改用网页抓取工具取得正文（Markdown）；删去页面标题上方的栏目与作者行、文末 Roadmap.sh 广告、作者简介与站内推荐，原文唯一的一级标题降为普通文本，图片下载到 `images/`。文章依据 OpenCode 共同创建者 Dax Raad 在 X 上的两条帖子（12 月 10 日与 12 月 13 日）以及 12 月 8 日的 GitHub issue #69260 写成；Anomaly 尚未公布该实验对推理成本或任务完成率的数字。

**内容摘要**：The New Stack 报道 Anomaly 正在 OpenCode 中试验持久 JavaScript REPL：基于从 OpenCode 拆出并独立开源的 JavaScript 解释器 Psychoscript，改进快照与恢复能力后可在 OpenCode 内提供 read-eval-print loop。据 OpenCode 共同创建者 Dax Raad 在 X 上的帖子，智能体可以把辅助函数写一次并在后续多个轮次继续调用，开发者可要求 OpenCode 启用这一实验功能。报道将其与 OpenAI Codex CLI 中需开关启用的 JavaScript REPL（跨工具调用保留 Node.js 内核）对比，并说明 OpenCode 的字节码虚拟机可序列化执行状态并在另一个进程中恢复；Psychoscript 在虚拟机中执行 JavaScript，不直接访问系统资源，Harness 开发者通过暴露宿主函数控制权限。文章也指出复用 500-token 辅助函数每次可能节省近 500 输出 token，但原始函数定义仍留在对话历史中，且 Psychoscript 快照绑定解释器构建哈希，运行时升级不兼容会触发 `SnapshotError`，12 月 8 日的 GitHub issue #69260 还指出失败恢复后可能删除可恢复 REPL 状态的代码路径。

**保留理由**：记录 OpenCode 在 Code Mode 之后探索跨轮次持久化解释器状态的新机制、与 Codex CLI REPL 的差异以及快照兼容性和状态丢失问题，补充了官方 2.0 文章与文档之外对工具编排和 token 复用的最新实验动向。

---
