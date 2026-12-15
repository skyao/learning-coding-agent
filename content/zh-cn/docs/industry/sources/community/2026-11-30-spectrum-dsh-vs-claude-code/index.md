---
title: "DeepSeek Harness vs Claude Code：12 次运行花费不到 10 美分"
linkTitle: "dsh vs Claude Code"
date: 2026-11-30
originalTitle: "DeepSeek Harness vs Claude Code: 12 Runs, Under 10 Cents"
sourceUrl: "https://spectrumailab.com/blog/deepseek-harness-vs-claude-code-2026"
author: "Paras Tiwari"
publisher: "Spectrum AI Labs（个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 模型, 开放与价格, 安全]
products: [deepseek-harness, claude-code]
dateNote: "date 取页面 article:published_time 与 JSON-LD 的 datePublished（2026-11-30）。"
---

{{< source-info >}}

**收录说明**：个人博客 Spectrum AI Labs 的对比实测。作者在同一台 Linux 服务器上让 dsh 0.2.2-rc.5 与 Claude Code 2.1.310 都接 DeepSeek 的 deepseek-flash（max effort），对两个小任务各跑三次共 12 次，用隐藏检查评分并比较费用，另记录 Claude Code 自带费用读数偏高的问题。直接下载网页，用 extract.py 抽取；删去页尾作者卡片与订阅推广；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者于 2026-11-30 在同一 DeepSeek 模型 deepseek-flash（max effort）上对比 DSH 0.2.2-rc.5 与 Claude Code 2.1.310，两个任务各跑三次，共 12 次。两边全部通过 33/33 个隐藏检查；按作者用 DeepSeek 非高峰列表价重算，DSH 每个任务成本 $0.0054 至 $0.0123，Claude Code 为 $0.0057 至 $0.0111，总成本分别 $0.0437 与 $0.0506。Claude Code 自身的 `total_cost_usd` 读数为 $0.2388 至 $0.5132，比重算值高 42 至 48 倍，因为其按未知模型的 $5/$25/$0.50 每百万 token 价格估算。日志显示 DSH 的 shell 命令在 Landlock 下部分执行，Claude Code 使用 `--dangerously-skip-permissions`；Anthropic 文档称 Claude Code 不支持路由到非 Claude 模型。

**保留理由**：提供了 DSH 0.2.2-rc.5 与 Claude Code 对比的实测成本、隐藏测试结果以及 Claude Code 成本读数偏差的原因分析，是已有资料缺少的成本与跨工具使用证据。
