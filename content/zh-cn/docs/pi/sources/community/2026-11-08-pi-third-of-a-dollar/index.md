---
title: "用 Pi 和 OpenRouter 实测五款开放权重模型：18 次会话花 0.31 美元"
linkTitle: "Pi 实测五款开放模型"
date: 2026-11-08
originalTitle: "A Coding Agent for a Third of a Dollar: Pi, DeepSeek and Qwen on OpenRouter"
sourceUrl: "https://kcearns.tech/writing/pi-coding-agent-open-weight-models-openrouter"
altUrls: ["https://kcearns.tech/writing/pi-coding-agent-open-weight-models-openrouter.md"]
author: "Kevin Cearns"
publisher: "kcearns.tech（Kevin Cearns 个人网站）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 模型, 开放与价格]
products: [pi]
dateNote: "date 取页面 JSON-LD 的 datePublished；页面显示 Nov 08, 2026。"
---

{{< source-info >}}

**收录说明**：Kevin Cearns 的个人博客文章。直接下载网页，用 extract.py 抽取正文；删去页首标题、文章信息栏（发布日期、主题、字数、作者与模型协作说明等）、目录与标签，保留导语、正文、代码块与表格；站内相对链接改为 kcearns.tech 绝对地址。页面信息栏自述文章由作者与模型协作撰写（kevin ⇄ model），具体分工未记录。页面另提供同内容的 `.md` 版，列入 altUrls。原文存为 original.md。

**内容摘要**：作者用 OpenRouter 在 pi 上评测五款开放权重模型（DeepSeek V4 Flash/Pro、Qwen3-Coder-Next、Qwen3.8-27B、Qwen3.6-35B-A3B），让它们完成同一组任务并用模型看不到的隐藏测试评分，18 次 agent 会话合计花费 0.31 美元。任务一（修三个 bug）中五款模型都在 13 至 34 秒内通过，单次费用 0.14 至 1.4 美分；任务二（按 SPEC 实现功能）的 11 个隐藏测试各跑两次，除 Qwen3.6-35B-A3B 为 10/11 和 9/11 外其余全部通过，DeepSeek V4 Flash 每次仅 0.004 美元。作者指出 OpenRouter 上 DeepSeek V4 Flash 有 14 家、Qwen3.8-27B 有 24 家托管商，精度从 FP4 到 BF16 不等；把 Qwen3.6-35B-A3B 固定到 Parasail FP8 后两次有效运行均 11/11。另有一次固定运行因复制路径少一个字符进入带隐藏测试的相邻运行目录 `_r1`，其原工作目录未被改动，全文 18 次会话中只出现这一次；作者建议把每次评测放进隔离环境，只读工作可用 `pi --tools read,grep,find,ls`。

**保留理由**：提供用 Pi 在 OpenRouter 上跑五款开放权重模型的逐次成本、耗时、托管商与量化记录，并给出无沙箱导致的目录跑偏案例和只读、隔离做法。

---
