---
title: "DeepSeek Harness：从你的文件到模型"
linkTitle: "Akash 的 dsh 图解"
date: 2026-12-01
originalTitle: "DeepSeek Harness: From Your Files to the Model"
sourceUrl: "https://www.akashtandon.in/interactive-explainers/deepseek-harness/"
author: "Akash Tandon"
publisher: "Akash Tandon（个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 上下文工程, 安全, 模型]
products: [deepseek-harness]
dateNote: "页面只标 December 2026，未标具体日期，按规则取当月 01 日；Hacker News 于 2026-12-03 收录该链接（item 50741946）。"
---

{{< source-info >}}

**收录说明**：个人网站 Akash Tandon 的交互式长文。作者把 dsh 0.2.2-rc.5 的所有 provider 地址指向本机假模型服务器，记录真实请求字节数，并结合源码分析读取哪些文件、会话日志与请求增长、工具与权限、插件与 profile、不同模型托管方式下的数据流向，以及与 Codex、Claude Code 的对比。直接下载网页，用 extract.py 抽取；把页面中的 code-block 元素还原为围栏代码块，删去页首栏目标签；原文存为 original.md。页面的六个交互图由脚本渲染，静态存档只保留图题、说明与图注。待翻译。

**内容摘要**：文章以交互式解释器形式追踪代码在 DSH 0.2.2-rc.5 中的流向，使用虚构 API 密钥和本地假模型服务器记录请求字节数。作者说明 DSH 不维护索引或向量检索，由模型通过 `grep`、`glob`、`read` 逐步请求文件，并自动加载 `AGENTS.md` 等指令文件，项目与个人指令各有 64 KiB 预算。`read` 默认最多返回 2,000 行或 51,200 字节，`grep` 显示 250 条匹配、`glob` 显示 100 个路径。在 DeepSeek 路由上，适配器默认随请求发送 `dsh_session_log` 和 `dsh_plugin_packages`（测试回合 171 KB 中日志副本占 70 KB），换成 pi-ai 路由后两者都不发送；使用 `DEEPSEEK_BASE_URL` 指向其他主机时仍会发送日志副本。文章的结论是循环、文件、shell 和会话历史都在本机运行，唯一必须远程的是模型端点，且 DSH 不提供托管运行器。

**保留理由**：提供了按适配器逐一核查请求内容的一手抓包与源码级数据流说明，量化了不同路由下离开本机的数据差异，是已收资料缺少的隐私与部署分析。
