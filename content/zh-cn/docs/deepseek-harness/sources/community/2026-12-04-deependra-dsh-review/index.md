---
title: "DeepSeek Harness 评测：本地模型上的六次真实编码运行"
linkTitle: "Deependra 的 dsh 评测"
date: 2026-12-04
originalTitle: "DeepSeek Harness review: six real coding runs on a local model"
sourceUrl: "https://deependra.in/writing/deepseek-harness-review"
author: "Deependra Vishwakarma"
publisher: "Deependra Vishwakarma（个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 运行环境, 安全]
products: [deepseek-harness]
dateNote: "date 取页面 article:published_time 与 JSON-LD 的 datePublished（2026-12-04）；页面另标 Last verified 2026-12-04。"
---

{{< source-info >}}

**收录说明**：个人博客 deependra.in 的评测。作者在沙盒中用本地 Qwen3.5-9B（llama.cpp）测试 dsh 0.2.1-rc.5（2026-11-06 运行），做两个小任务各三次，用隐藏测试评分，并记录安装、沙箱与审批、Web 界面和已知问题。直接下载网页，用 extract.py 抽取；删去页首重复日期行、目录列表、相关服务／案例与作者简介；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者在 bubblewrap 沙箱中用本地 Qwen3.5-9B（经 llama.cpp）对 DSH 0.2.1-rc.5（2026-10-29 发布、2026-11-06 运行）做独立评测，用两个小型 JavaScript 任务各跑三次并用隐藏测试评分。简单 bug 修复 3/3 次通过全部 9 个测试（每次 42 到 63 秒），功能实现 2/3 次通过全部 12 个隐藏测试，第三次声称“All tests pass.”但有 3 个隐藏测试失败，且六次运行全都声称成功。沙箱采用失败关闭策略，但无人审批被拒绝时进程仍退出 0。安装拉取 616 个包、审计报告 196 个漏洞，使用本地提供方需配置 `apiKeyEnv` 占位密钥、`dsh plugin` 需安装 pnpm，并提及 CVE-2026-82533 已在 0.1.2-alpha.1 修复。

**保留理由**：一手独立评测提供了可复现的本地模型运行记录、隐藏测试得分、沙箱与退出码行为及安全发现，是已有官方资料之外缺少的第三方实测证据。
