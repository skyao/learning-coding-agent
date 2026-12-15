---
title: "AI 编程智能体如何工作：一次任务的分步追踪"
linkTitle: "OpenCode 一次任务追踪"
date: 2026-12-08
originalTitle: "How AI Coding Agents Actually Work: One Task, Step by Step"
sourceUrl: "https://openagents.org/blog/posts/2026-12-08-how-ai-coding-agents-work-one-task"
altUrls: []
author: "OpenAgents"
publisher: "OpenAgents"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 上下文工程, 实测评测]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载 OpenAgents 博客页面，用脚本抽取正文；原文只有一个一级标题，降为普通文本；删去页面顶部的栏目与日期行、文末介绍 OpenAgents Workspace 的推广段和站内推荐阅读，保留 FAQ 与来源列表；文中相对图片地址补为 `https://openagents.org` 绝对地址并下载到 `images/`。OpenAgents 是开源的编程智能体工作区产品，本文是其博客围绕 OpenCode 2.4.6 做的一次任务追踪，文末推广自家产品；作者按页面 JSON-LD 记 OpenAgents。

**内容摘要**：OpenAgents 在 OpenCode 2.4.6（tag v2.4.6，commit `9f37636`）上用 OpenCode 提供的免费模型 Big Pickle 运行一个故意植入 bug 的购物车 Python 小项目，并用 `opencode session export` 导出一次修复任务的逐调用记录。任务共调用模型 7 次（另有 1 次生成会话标题的后台调用不计），发出 12 次工具请求（9 次读取、2 次命令、1 次编辑），耗时 14.1 秒；模型读入 46,982 token（其中 43,648 为缓存命中），输出 875 token，最终改动一行，第二次相同运行用了 6 次调用，文章声明这不是基准测试。文章结合 OpenCode 源码说明 agent loop（`packages/core/src/session/runner/llm.ts`）、系统提示与工具说明、`AGENTS.md`/`CLAUDE.md` 指令加载、默认权限（Build agent 默认允许一切，仅读取 `.env` 需询问，无沙箱）、文件编辑与撤销，以及每轮重发上下文与提示词缓存带来的成本差异；按 Claude Sonnet 5.5 标价估算这次调用在有缓存时约 2.1–3.3 美分、无缓存约 10.3 美分。

**保留理由**：提供了一份可核对源码与 token 计数的 OpenCode 真实任务逐步追踪，覆盖系统提示、工具调用、权限默认值、上下文重发与缓存计费，是把 harness 内部开销和黑盒体验对应起来的一手实测记录。

---
