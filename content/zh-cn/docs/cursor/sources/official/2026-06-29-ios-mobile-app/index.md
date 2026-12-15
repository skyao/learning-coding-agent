---
title: "Cursor for iOS：随时随地构建"
linkTitle: "Cursor for iOS"
date: 2026-06-29
originalTitle: "Build from anywhere with Cursor for iOS"
sourceUrl: "https://cursor.com/blog/ios-mobile-app"
author: "Chris Brauchli, Rikki Mukherjee & Kevin Niparko"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, 产品形态, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。作者头像（avatars.slack-edge.com）一并删去。

**内容摘要**：Cursor 推出原生 iOS 应用 public beta，可启动云端 always-on agent 或通过 Remote Control 控制电脑上的 agent，支持选择 frontier model、语音输入和 slash commands。agent 运行时可离开应用，通过锁屏 Live Activities 与推送通知接收完成、需要输入或待评审提醒；完成后可查看 cloud agent 生成的 demo、截图和日志、检查 diff、追加指令或直接合并 PR。支持本地与云端交接：把本地 plan 发给 cloud agent、将活跃 agent 移到云端继续运行，再把云端会话移回电脑本地测试；还可设置保持电脑不休眠以确保可达。iOS 版在所有付费套餐提供 public beta，2026 年 7 月 5 日前移动端 Composer 2.5 运行享 75% 折扣，官方还计划支持无仓库聊天。

**保留理由**：记录 Cursor 移动端的本地/云端控制方式、通知机制、云 VM 交接流程与上线价格信息。

---
