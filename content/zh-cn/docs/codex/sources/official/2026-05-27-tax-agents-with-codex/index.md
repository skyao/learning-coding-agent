---
title: "用 Codex 构建自我改进的税务智能体"
linkTitle: "用 Codex 构建税务智能体"
date: 2026-05-27
originalTitle: "Building self-improving tax agents with Codex"
sourceUrl: "https://openai.com/index/building-self-improving-tax-agents-with-codex/"
author: "Aravind Srinivasan, Samay Shamdasani, Arthur Fernandes Araujo, John de Wasseige"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 扩展机制, 实测评测]
products: [codex]
dateNote: "date 取页面显示的日期 May 27, 2026。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「⁠(opens in a new window)」删去；保留文末的作者与致谢等小节。文中含 3 张流程图（已存档 images/，第 50、68、85 行）及一段带行号的任务目录树代码块（第 99–245 行）。待翻译。

**内容摘要**：过去六个月，OpenAI 的前置部署工程师和研究人员与 Thrive Holdings 的工程师合作，为 Crete 的 30 多家会计师事务所网络构建 Tax AI，利用 Codex 将生产使用转化为推动自主改进的结构化信号。Tax AI 在本税季试点中处理了 7,000 份纳税申报表，为从业者节省约三分之一报税时间，草拟申报表的准确率最高达 97%，吞吐量提高约 50%。准确率按达到 75%、90% 或 100% 字段正确完成比例的申报表占比衡量：上线时只有四分之一达到 75% 正确字段完成，六周内 86% 达到该水平。系统围绕三个支柱设计：贴近从业者反馈、让生产流程记录从源文件到最终提交的完整 trace、以及基于定制 evals 的 Codex 驱动迭代循环；当重复的从业者修正被整理成 eval 目标后，Codex 可同时检查 trace、eval、仓库和 skills，调查根因、实施针对性修复、运行回归并提交候选 PR。文章举出租房产 Schedule E 的示例，并提到一位资深会计师去年在报税准备上花了 180 小时，今年只花了 15 小时。

**保留理由**：记录 Thrive Holdings 与 OpenAI 用 Codex 构建自改进税务 agent 的一手做法，包含生产 trace 转 evals、Codex 调查与修复循环、权限和人工审核边界，以及 7,000 份申报表、六周内 86% 达到 75% 字段正确等数据。
