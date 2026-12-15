---
title: "用 Kopi 替换 Pi"
linkTitle: "用 Kopi 替换 Pi"
date: 2026-11-27
originalTitle: "Replacing Pi with Kopi"
sourceUrl: "https://blow.sg/blog/kopi"
author: "Bryan Low"
publisher: "blow.sg（Bryan Low 个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环, 产品形态]
products: [pi]
dateNote: "date 取正文开头标注的发布日期（页面无结构化日期）。"
---

{{< source-info >}}

**收录说明**：Bryan Low 个人博客文章。直接下载网页，用 extract.py 抽取正文；删去标题、日期与标签栏，保留正文、代码块与配图；站内相对链接改为绝对地址；图片（博客 CDN 返回的 avif/webp 版本）下载到 images/。原文存为 original.md。

**内容摘要**：作者把 pi 换成自己写的 Kopi，它基于 Michael Kinsy 用 Go 实现的 pi 移植版 PiG。此前作者在 pi 上写的扩展约 9,000 行、测试 17,700 行，依赖 14 处未文档化行为，两个月内 pi 版本发布约十次，作者维护了 140 个读取已安装代码并匹配具体行的测试 pin；14 处中 8 处涉及 TUI，其余 6 处为 4 处插件、1 处替换 `AgentSession` 私有方法 `_startRun`、1 处读取 Codex 用量响应头。Kopi 将子代理、plan mode、权限和 OS 沙箱（macOS Seatbelt、Linux bwrap）内建，只有 `pigruntime` 一个包可导入 PiG，PiG 从 0.7 升到 0.8 约改了 140 行 Go。作者用 6 个已提交任务、每个任务每边 3 次（每边 18 次运行）做对比：双方 18 次均通过测试与检查，盲评合并时 pi 7 胜、Kopi 3 胜、8 平；Kopi 成本低 34%，顶层模型调用 88 次对 119 次，子代理调用 85 次对 153 次，速度快 32%。作者说明每边 18 次仍不是基准，比较的更多是两套配置而非单纯 harness。

**保留理由**：提供从 Pi 迁到 Go 移植项目 PiG 的工程账本（14 处覆盖、140 个 pin、维护成本）和 18 次对比的成本、调用次数与速度数据，具体说明极简内核加扩展架构在长期维护中的边界。

---
