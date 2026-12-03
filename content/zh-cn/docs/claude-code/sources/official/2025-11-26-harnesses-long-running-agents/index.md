---
title: "长时间运行 agent 的有效 harness"
linkTitle: "长时间运行 agent 的 harness"
date: 2025-11-26
originalTitle: "Effective harnesses for long-running agents"
sourceUrl: "https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents"
author: "Justin Young"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 多智能体, 扩展机制]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原文存为 original.md。待翻译。

**内容摘要**：长时间运行的 agent 要跨多个上下文窗口工作，每个新会话都没有前一会话的记忆；只靠 compaction 不够，Opus 4.5 在 Claude Agent SDK 中循环运行，面对「做一个 claude.ai 克隆」这类高层提示也做不出生产级应用。失败模式有两种：一次做太多、中途耗尽上下文；后期的实例看到已有进展就宣布完工。解决办法是两部分：initializer agent 在首次会话建立 init.sh、claude-progress.txt 和初始 git commit，并写出功能清单（claude.ai 克隆超过 200 项，JSON 格式，只允许改 passes 字段）；coding agent 每次只做一个功能，结束时提交 git 并写进度。测试方面，给 Claude 浏览器自动化工具（Puppeteer MCP）后端到端验证明显改善，但看不到浏览器原生 alert 弹窗。文章最后提出开放问题：单一通用 agent 与多 agent 架构哪个更好。

**保留理由**：给出 Claude Code/Agent SDK 跨会话保持进度的具体 harness 做法（进度文件、git 历史、功能清单、init.sh）和各失败模式的对应措施，属于 agent 循环与上下文工程资料。
