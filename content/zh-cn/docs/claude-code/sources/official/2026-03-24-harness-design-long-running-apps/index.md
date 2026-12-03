---
title: "面向长时间应用开发的 harness 设计"
linkTitle: "长时应用开发的 harness"
date: 2026-03-24
originalTitle: "Harness design for long-running application development"
sourceUrl: "https://www.anthropic.com/engineering/harness-design-long-running-apps"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 多智能体, 实测评测]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。原文存为 original.md。待翻译。

**内容摘要**：文章先指出长任务的两种失败：上下文填满后失去连贯、出现「context anxiety」，以及 agent 对自己的产出过度自评。作者借鉴 GAN，把生成与评估分成不同 agent，先在前端设计上用四项评分标准（设计质量、原创性、工艺、功能）加 Playwright MCP 验证，再扩展为 planner、generator、evaluator 三 agent 的全栈架构，并在每个 sprint 前让生成者与评估者协商 sprint contract。用 Opus 4.5 生成复古游戏制作器：单 agent 20 分钟、$9，完整 harness 6 小时、$200，成本超过 20 倍但成品可玩。Opus 4.6 发布后去掉 sprint 结构，把评估改为末尾单次；用于 DAW 应用的运行约 3 小时 50 分钟、$124.70。结论是 harness 中每个组件都编码了对模型不能做什么的假设，随模型升级应重新检验。

**保留理由**：给出多 agent harness（planner/generator/evaluator、sprint contract、基于文件的 agent 通信）的具体结构，以及随模型版本裁剪 harness 的成本与效果数据。
