---
title: "构建云 agent 的经验"
linkTitle: "云 agent 经验"
date: 2026-06-02
originalTitle: "What we’ve learned building cloud agents"
sourceUrl: "https://cursor.com/blog/cloud-agent-lessons"
author: "Josh Ma"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [运行环境, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/；页面开头原为 GIF 的演示动图改为指向 MP4 的视频链接。

**内容摘要**：Josh Ma 总结构建云 agent 一年的经验，认为输出质量的最大因素是让 agent 拥有和开发者一样的完整开发环境——环境不完整时往往不报错，只表现为输出质量的细微下降。可靠性上，早期把本地做法搬到服务器、用 work-stealing 架构，beta 期常常只有一个 9；迁移到 Temporal 后跨过两个 9，如今 Temporal 每天处理超过 5,000 万个动作、700 多万个唯一工作流，内部超过 40% 的 PR 来自云 agent。架构上把 agent 循环、机器状态与会话状态解耦，agent 循环跑在 Temporal 而非 VM 上，从而可独立管理 pod 生命周期、使用只读或预热 VM。

**保留理由**：云 agent 基础设施的少有一手复盘，含可靠性从 1 个 9 到 2 个 9、Temporal 每日 5,000 万动作与 40% 内部 PR 等内部数字，以及环境/会话/机器解耦的架构取舍。
