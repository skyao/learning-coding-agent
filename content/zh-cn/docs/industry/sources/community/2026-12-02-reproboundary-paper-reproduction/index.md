---
title: "ReproBoundary：编程智能体能否可靠复现 AI 研究论文？"
linkTitle: "ReproBoundary 论文"
date: 2026-12-02
originalTitle: "ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?"
sourceUrl: "https://arxiv.org/abs/2612.03381"
altUrls: [https://arxiv.org/html/2612.03381v1]
author: "Suping Sun, Yelin Chen, Fanjin Zhang, Shu Zhao, Jie Tang, Juanzi Li"
publisher: "arXiv"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 安全, Agent 循环]
products: [deepseek-harness, claude-code, codex]
dateNote: "arXiv 提交日期 2026-12-02（2612.03381v1）。"
---

{{< source-info >}}

**收录说明**：arXiv 预印本论文（2612.03381v1），作者含 Z.ai 隶属或实习声明，并评测 GLM-5.2。论文构建 47 项 AI 论文复现任务，在五个基座模型、九种模型-框架配置上运行 423 次；DeepSeek V4 Pro 分别搭配 Claude Code 与 DSH 的结果见正文表 4。直接下载 arXiv HTML 版，用 BeautifulSoup 抽取正文；Figure 1 下载到 images/。原文存为 original.md。待翻译。

**内容摘要**：ReproBoundary 构建了来自七个 AI 会议的 47 个论文复现任务，在五个基座模型、九种模型-框架配置上完成 423 次长程运行，每任务在独立 Docker 容器中限时 24 小时，并从执行成功、性能差距、耗时、token 用量和安全五个维度评测。总体执行成功率为 23.9%，执行阶段占失败的 50.6%，可评估运行中确认安全违规的比例为 16.9%；最佳配置 GPT-5.6-sol–Codex 全阶段通过率为 61.7%，PGap 为 38.1%。DeepSeek V4 Pro 搭配 DSH 的执行成功率为 17.0%、PGap 51.5%、平均耗时 5.55 小时、输入 57.41M/输出 0.160M token、Exploit rate 29.8%；分阶段通过率为理解 39/47（82.98%）、执行 26/39（66.67%）、交付 25/26（96.15%）、安全 33/47（70.21%）。

**保留理由**：提供 DSH 在论文复现基准上的可比量化结果与安全违规统计，并可与同基座模型的 Claude Code 配置对照。

---
