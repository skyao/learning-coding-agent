---
title: "从模型到智能体：为 Responses API 配备计算机环境"
linkTitle: "Responses API 计算机环境"
date: 2026-03-11
originalTitle: "From model to agent: Equipping the Responses API with a computer environment"
sourceUrl: "https://openai.com/index/equip-responses-api-computer-environment/"
author: "Bo Xu, Danny Zhang, Rohit Arunachalam"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, Agent 循环, 上下文工程, 扩展机制]
products: [codex]
dateNote: "date 取页面显示的日期 March 11, 2026。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「⁠(opens in a new window)」删去；保留文末的作者与致谢等小节。文中含 6 张示意图（已存档 images/，第 24、38、42、48、70、104 行）。待翻译。

**内容摘要**：OpenAI 介绍如何为 Responses API 配备 shell 工具和托管容器工作区，组成计算机环境，让模型提出步骤和命令、由平台在隔离环境中执行。shell 工具基于 Unix 工具链，开箱可用 grep、curl、awk，相比只执行 Python 的 code interpreter 能支持更广泛的任务；Responses API 负责编排 agent loop、流式返回输出、用独立容器会话并发执行多条命令，并按命令设置输出上限、保留开头和结尾，GPT‑5.2 及之后的模型受过提出 shell 命令的训练。文章说明 API 支持服务端原生 compaction 或独立的 /compact 端点，用加密的紧凑表示保留关键先前状态，Codex 依赖该机制支撑长时间编码任务，也参与了该系统构建。容器工作区提供文件系统 API、建议用 SQLite 存储结构化数据，并通过 sidecar 出口代理集中执行网络 allowlist 和按域名注入密钥；agent skills 以包含 SKILL.md 的文件夹包形式版本化管理，在发送提示前按固定流程加载到容器和模型上下文。文章最后总结 Responses API、shell 工具、托管容器、skills 和 compaction 共同构成构建 agent 的基础组件。

**保留理由**：一手说明 Responses API 计算机环境的组成与运行机制（shell 工具、托管容器、网络出口代理、skills、compaction），是理解 Codex 运行环境及相关平台能力设计取舍的资料。
