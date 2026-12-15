---
title: "在 OpenAI 规模化 Git"
linkTitle: "规模化 Git"
date: 2026-11-02
originalTitle: "Scaling Git at OpenAI"
sourceUrl: "https://openai.com/index/scaling-git-at-openai/"
author: "Aaron Friel, Taylor Blau, Ted Nyman"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 多智能体]
products: [codex]
dateNote: "date 取页面显示的日期 November 2, 2026。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「⁠(opens in a new window)」删去；保留文末的作者与致谢等小节。原文含一处交互式三方案对比模拟（Simulating Git Server Implementations，第 117–214 行），已按页面文本存档，交互控件与默认状态文字一并保留；另含 4 张示意图（已存档 images/，第 48、54、105、254 行）。待翻译。

**内容摘要**：OpenAI 构建了新的 Git 仓库后端 Pando，在不中断工程工作、不改变团队使用 Git 方式的前提下支撑其 monorepo，目标是实现面向多分支并发推送的水平可扩展写入，以及最大化读取吞吐。Pando 保留与 Git 协议和客户端的兼容性，在生产中把推送延迟中位数降低了近 5 倍，目前每天提供近 1 PB 的 Git 数据。设计上，Pando 对每个分支独立协调更新并采用因果一致性，将推送的 packfile 作为不可变 blob 存入 blob store、在元数据存储中记录 ref version，通过 packfile-uri 和本地缓存服务 Express 分发已存储的 packfile，并用 L0 到 L4 的分层 cover 在后台合并 pack。团队用 Codex 在 10 周内将 Pando 从启动做到生产，核心由一名工程师设计、由 agent 团队实现，Pando 于今年 4 月开始服务生产流量；他们还使用 GPT‑6 Astra 让 agent 编写 Lean 和 TLA+ 形式化“Pando 理论”，并将多项 Git 改进贡献回上游。原文还提到，受 Codex 带来的并行开发规模影响，OpenAI 的 monorepo 系统曾出现拉取和推送缓慢、合并失败，可靠性一度低于 90%；Pando 上线后推送延迟中位数降低了近 80%，每小时可提供超过 57 TB 的 Git packs。

**保留理由**：一手记录 OpenAI 为应对 Codex 带来的并发开发规模而重建 Git 后端 Pando 的动机、架构取舍（因果一致性、packfile 复用、packfile-uri、分层压缩）与生产数据（推送延迟降低近 5 倍、每天近 1 PB），以及用 Codex 在 10 周内建成并回馈上游 Git 的经验。
