---
title: "Cloud Agents 用 builds 加快 3 倍启动"
linkTitle: "云端 Agent builds"
date: 2026-08-13
originalTitle: "Cloud agents start 3x faster with builds"
sourceUrl: "https://cursor.com/blog/builds"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 推出 builds，即持续在后台准备的开发环境副本，且不额外收费。此前每次云端会话都要启动机器、克隆仓库并运行安装脚本，复杂仓库可能花费数分钟；使用 builds 后 Agent 直接进入已准备好的环境，响应速度最高提升 3 倍。默认每小时生成一个新 build，成功后会成为后续 Agent 的启动环境，Cursor 保留热副本并让新 Agent 从运行中的机器分叉。若依赖更新或构建失败，Agent 继续使用上一个成功 build，用户会收到通知并在后台排查。内部环境启动速度提升 10 倍、首 token 时间提升 3 倍；控制台新增 Builds 标签页、日志、commit SHA、每次运行所用 build 记录以及 git 状态阈值配置，并可通过内置 Cursor Cloud MCP 管理 builds。8 月 17 日起所有新老环境默认使用 builds。

**保留理由**：说明了 builds 的工作方式、启动与可靠性收益、控制台可观测性、迁移配置注意事项及默认启用日期。

---
