---
title: "pi 编程智能体评测：4 个工具对 Claude Code 的实测"
linkTitle: "pi 对 Claude Code 实测"
date: 2026-09-06
originalTitle: "pi Coding Agent Review 2026: 4 Tools vs Claude Code, Tested"
sourceUrl: "https://www.heyuan110.com/posts/ai/2026-09-06-pi-coding-agent-review/"
author: "Bruce"
publisher: "heyuan110.com（个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, Agent 循环]
products: [claude-code, pi]
dateNote: "date 取页面 JSON-LD 的 datePublished（东八区）。"
---

{{< source-info >}}

**收录说明**：个人技术博客的实测文章：同样三项任务分别用 pi 和 Claude Code 完成，对比上下文 token 与费用，并写扩展测试。直接下载网页，用 extract.py 抽取；删去标签列表、字数统计与页尾「Related Reading」站内推荐，保留「External References」。原文存为 original.md。待翻译。

**内容摘要**：作者 Bruce 用一天时间安装 pi、写扩展、fork 会话，并让 pi（Gemini 3.1 Pro）与 Claude Code 2.1.268（Fable 5.1）用 headless 模式完成同一项目上的三项任务。同一条 “PONG” 提示在 pi 精简配置下输入 1,358 token，Claude Code 为 31,012 token；pi 默认配置因自动加载 48 个 skill 升至 10,787 token。三项任务中 Claude Code 的输入 token 为 pi 的 1.8 至 2.5 倍，列出的成本 pi 为 $0.10、$0.11、$0.31，Claude Code 为 $0.61、$0.77、$1.16；质量差异出现在任务 c，作者认为来自模型而非 harness。作者写了约 40 行的 `tool_call` 拦截扩展，拦下 `rm -rf` 后模型改用 `rm` 加 `rmdir` 删掉了目录，结论是 hook 是策略而不是边界。另有会话 fork 的磁盘结构实测、与 Claude Code/Codex CLI/OpenCode 的沙箱与权限对比表，以及一天使用中的毛病（安装 449 MB、skill 自动发现撑大上下文、`pi -p` 在 stdin 打开时挂起等）。

**保留理由**：提供第三方一手的实测数字（上下文基线、三任务 token 与成本、拦截扩展被绕过的实验、`--fork` 落盘结构）和 2026 年 9 月时点的仓库与下载量数据，且与 Composio 一篇同模型对比互相印证。
