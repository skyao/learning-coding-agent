---
title: "OpenAI 的 Performance Factory 如何保持 ChatGPT 快速"
linkTitle: "Performance Factory"
date: 2026-11-19
originalTitle: "How OpenAI’s Performance Factory keeps ChatGPT fast"
sourceUrl: "https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/"
author: "Okay Zed, Cyrus Forbes"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, Agent 循环, 协作流程, 扩展机制]
products: [codex]
dateNote: "date 取页面显示的日期 November 19, 2026。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「⁠(opens in a new window)」删去；保留文末的作者与致谢等小节。页面中带行号的代码查看器（`pre` 内每行一个 `div.flex-row`）先还原为普通代码块再抽取。回归流程交互图在静态 Markdown 中保留为拆分的 SVG 图片片段与阶段文字，交互控件未保留。文中含多张示意图与分步流程动画截图（已存档 images/），以及带行号的目录配置代码块（第 54–76 行）。待翻译。

**内容摘要**：OpenAI 构建了 Performance Factory，一个在云端运行、用 Codex 自动发现和修复性能回归的自主系统。在 Regression Workflow 中，性能告警触发后会自动创建任务，agent 调查变慢原因、记录发现并提出修复供工程师评审，部署后另一个 agent 检查性能是否恢复基线；在三个多月内，Regression Workflow 跟踪了 1,700 多次调查，定位了 600 多个案例的根因，相当于每天 17 次自动调查。Performance Factory 由四部分组成：带可配置工作流的任务跟踪器、分配工作的调度循环、在云端运行 Codex 的 API，以及在 PR 评论或部署完成等事件发生时唤醒 agent 的订阅机制。文章还介绍了用独立 Codex 会话尝试推翻诊断和修复的对抗性审查；在人工评审 100 条根因建议时，70% 被评为准确，30% 需要进一步细化或未完全建立因果关系。文章总结的经验包括保护工程师注意力、用历史事件回测评估调查和交接摘要，以及每天运行 agent 检查近期运行中的工具故障和访问错误并用 Performance Factory 自我修复。

**保留理由**：提供 OpenAI 内部以 Codex 运行多智能体性能工程系统的一手细节（四组件、Regression Workflow、对抗性审查、评估与自修复），并给出 1,700 多次调查、600 多个根因定位、70% 根因准确率等运行数据。
