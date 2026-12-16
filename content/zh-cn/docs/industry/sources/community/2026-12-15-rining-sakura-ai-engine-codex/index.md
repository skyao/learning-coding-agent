---
title: "Claude Code 能跑、Codex 卡住，最终都跑通：さくら AI Engine 月免费 3000 次请求实测记录"
linkTitle: "さくら AI Engine 实测"
date: 2026-12-15
originalTitle: "Claude Codeは回った。Codexは止まった。でも動かした — さくらのAI Engine 月間無料3,000リクエスト実測記録"
sourceUrl: "https://zenn.dev/rining/articles/e35220e970becc"
author: "momoi（rining）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [模型, 开放与价格, 实测评测]
products: [claude-code, codex]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-15）；updatedAt 为 Zenn API 的 body_updated_at。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人实测文章（日文），为「さくらのAIチャレンジ祭り」参赛文章；作者注明写作借助生成 AI、数值经实测日志核对。文章把 さくらの AI Engine（gpt-oss-120b）接到 Claude Code 和 Codex，记录免费额度消耗、兼容性问题与本地代理绕过方法，并按相同任务顺带测试 Muse Ember 1.1。通过 Zenn 文章 API 取正文；提示框还原为引用块，Mermaid 流程图保留为代码块，删去文末作者卡片、目录与讨论区。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：文章记录作者 2026年12月6日在 Mac 的 VS Code 终端用 Claude Code v2.1.337 连接さくら AI Engine 的 `gpt-oss-120b`（基础模型免费计划），在空仓库完成创建并运行 `hello.py`、追加 `greet` 函数、创建 README 并 commit/push 这 3 个工作，实测 35 次请求、输入 754,289 tokens、费用 0 日元；按每件平均约 11.7 次请求计算，每月 3,000 次免费额度约可完成 257 个小工作。作者报告流式响应不稳定会中途断开并自动回退到非流式；Codex（Responses API）标准配置因发送的工具定义含 `namespace` 类型返回 400 而无法开始（且只填 token ID 会 401），后来用本地转换代理把 `namespace` 工具扁平化为 `function` 并设置 `web_search = "disabled"`，使 Codex 0.177.1 能获得响应并完成文件创建与执行（2026年12月12日验证）。附加比较中，作者在 2026年12月10日用 Muse Ember 1.1 配合仅含 3 个工具的自写最小 agent loop 做相同 3 个工作，为 10 次请求、输入 12,345 tokens、输出 1,180 tokens，而 Claude Code 侧输入 tokens 约 61.1 倍、请求数 3.5 倍，作者认为这一差距可能主要来自 harness 开销。

**保留理由**：提供了通过网关把 Claude Code 和 Codex 接到さくら AI Engine 的具体配置与排错过程、请求数/token/费用实测数据，以及 Codex Responses API 的兼容性错误和本地转换代理规避方案。

---
