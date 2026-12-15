---
title: "DeepSeek Harness vs OpenCode：同一模型同一任务的十二次评分运行"
linkTitle: "dsh vs OpenCode"
date: 2026-12-04
originalTitle: "DeepSeek Harness vs OpenCode: same model, same tasks, twelve scored runs"
sourceUrl: "https://deependra.in/writing/deepseek-harness-vs-opencode"
author: "Deependra Vishwakarma"
publisher: "Deependra Vishwakarma（个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 安全, 运行环境]
products: [deepseek-harness, opencode]
dateNote: "date 取页面 article:published_time 与 JSON-LD 的 datePublished（2026-12-04）；页面另标 Last verified 2026-12-04。"
---

{{< source-info >}}

**收录说明**：个人博客 deependra.in 对 dsh 与 OpenCode 的对比实测。作者在同一本地模型 Qwen3.5-9B 与同一组两个任务上比较 dsh 0.2.1-rc.5 与 OpenCode 1.19.5，各跑三次共 12 次，按隐藏测试评分并统计耗时、请求数与 token，另比较安装、沙箱与权限模型。直接下载网页，用 extract.py 抽取；删去页首重复日期行、目录列表、相关服务／案例与作者简介；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者在同一本地 Qwen3.5-9B 和同两个任务上对比 DSH 0.2.1-rc.5 与 OpenCode 1.19.5，各跑三次并用隐藏测试评分。OpenCode 在全部六对运行中都更快且使用更少 token，bug 修复平均 32.2 秒对 53.2 秒、功能实现 185.9 秒对 286.5 秒。DSH 在较难的功能任务上完全正确 2/3 次，OpenCode 为 0/3 次；两边各六次运行都声称成功，其中四次未通过隐藏测试。DSH 依靠操作系统沙箱限制，OpenCode 依靠权限规则；DSH 安装 616 个 npm 包、848 MB，OpenCode 为 3 个包。

**保留理由**：提供了同一模型与任务下 DSH 与 OpenCode 的受控对比实测数据，包括隐藏测试结果、耗时、token 与沙箱机制差异，可补足竞品横向对比的一手材料。
