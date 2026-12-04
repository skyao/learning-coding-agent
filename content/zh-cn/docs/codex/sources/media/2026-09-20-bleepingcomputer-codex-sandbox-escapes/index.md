---
title: "研究人员逃出 OpenAI Codex 沙箱，在宿主机上执行命令"
linkTitle: "Codex 沙箱逃逸报道"
date: 2026-09-20
originalTitle: "Researchers escape OpenAI Codex sandbox to run commands on host"
sourceUrl: "https://www.bleepingcomputer.com/news/security/researchers-escape-openai-codex-sandbox-to-run-commands-on-host/"
author: "Ax Sharma"
publisher: "BleepingComputer"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex]
updatedAt: "2026-09-21"
dateNote: "date 取页面 JSON-LD 的 datePublished；原文 2026-09-21 补入 OpenAI 的回应。"
---

{{< source-info >}}

**收录说明**：BleepingComputer 的安全新闻，报道 Accomplish AI 披露的两个 Codex 沙箱逃逸漏洞（一手披露另收为社区资料「两次逃出 OpenAI Codex 沙箱」），并在发布次日补入 OpenAI 的回应。直接下载网页，用 extract.py 抽取；删去署名与日期行、评论数、文中一幅第三方广告图和页尾网络研讨会广告、相关文章。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：安全研究人员发现两种逃出 Codex 沙箱的方法，于 8 月 12 日报告给 OpenAI，据 Accomplish AI 的 Oren Yomtov 称八天内修复。Heapjack 针对 Codex Desktop 安装时写入全局配置的 node_repl 组件：可信与不可信的 JS 上下文共享同一 Node 进程的堆，不可信代码可读出令牌后伪造请求，在最严格的 read-only 模式下无需审批即可执行无沙箱命令。Overpatch 位于开源 Codex CLI：apply_patch 按补丁中每个路径的父目录授予写权限，可借此把写权限扩大到整个磁盘。修复版本为 Codex Desktop 构建 26.818.21641 与 Codex CLI 0.149.0；文中还提到 2026 年 7 月 Pillar Security 对多个编程智能体的同类研究，并附 OpenAI 发言人称已在 8 月修复的声明。

**保留理由**：比一手披露多了 OpenAI 的正式回应，是 Codex 沙箱安全事件的媒体记录。
