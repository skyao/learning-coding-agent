---
title: "为本地 agent 实现安全沙箱"
linkTitle: "本地 agent 沙箱"
date: 2026-02-18
originalTitle: "Implementing a secure sandbox for local agents"
sourceUrl: "https://cursor.com/blog/agent-sandboxing"
author: "Ani Betts"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [安全, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：文章讲 Cursor 用三个月在 macOS、Linux、Windows 上铺开 agent 沙箱：沙箱内的 agent 自由执行，只在越界时请求批准，最常见的是访问网络；沙箱 agent 被打断的频率比未沙箱的低 40%。macOS 上评估了 App Sandbox、容器、虚拟机和 Seatbelt 四种方案，最终选用 2007 年引入、2016 年弃用但仍被 Chrome 等使用的 Seatbelt（sandbox-exec），在运行时按工作区设置、管理员设置和 .cursorignore 生成策略。Linux 直接用 Landlock 与 seccomp，并把工作区映射到 overlay 文件系统，用无法读写的 Landlocked 副本覆盖被忽略的文件；Windows 则通过 WSL2 运行 Linux 沙箱，因为原生方案缺少面向通用开发工具的基元。文章还讲让模型理解沙箱的工作：改 Shell 工具描述、把失败原因和提权建议显式回显，并用内部 Cursor Bench 评估；目前支持平台上三分之一的请求在沙箱中运行，已引入 NVIDIA 等企业客户。

**保留理由**：三个平台沙箱实现的第一手技术细节（Seatbelt 策略、Landlock/seccomp 组合、WSL2 取舍）与 40% 打断率、三分之一请求占比等内部指标，其他资料没有。
