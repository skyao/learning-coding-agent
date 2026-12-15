---
title: "DeepSeek Harness 上手实测：dsh 实际运行和发送了什么"
linkTitle: "GeekCoding101 上手实测"
date: 2026-11-17
originalTitle: "DeepSeek Harness Hands-On: What dsh Really Runs (and Sends)"
sourceUrl: "https://geekcoding101.com/posts/deepseek-harness-hands-on"
author: "GeekCoding101"
publisher: "GeekCoding101（个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 扩展机制, 安全]
products: [deepseek-harness]
dateNote: "发布时间 2026-11-17（页面 JSON-LD datePublished，未标时刻）。"
---

{{< source-info >}}

**收录说明**：个人博客 GeekCoding101 的上手实测文章，基于 dsh 0.2.2-rc.3（npm next，2026-11-13 发布，仓库提交 39163dd）。直接下载网页，用 extract.py 抽取 article 正文；页面标题补在原文开头，删去标题中的锚点链接标记，图片下载到 images/。原文存为 original.md。待翻译。

**内容摘要**：作者在 Mac 上安装 @deepseek-ai/dsh 0.2.2-rc.3 实测：安装耗时 26 秒、占磁盘 1.3 GB，含 340 个 @deepseek-ai/* 包；默认 Web profile 有 299 个插件条目来自 210 个包，其中 29 个默认关闭；用 28 行 JavaScript 插件和 4 行 YAML patch 成功添加 word_stats 工具。作者还抓取了发往官方 API 的请求，发现默认开启的会话日志上传使一次“say hi”请求达 59,922 字节，其中 dsh_session_log 为 29,166 字节、dsh_plugin_packages 为 5,997 字节，禁用两者后降至 24,717 字节。文章另总结了 read-only、workspace-write、danger-full-access 三档权限预设、插件与工具流水线，以及 macOS 沙箱只限制写入而不限制读取、网络不在沙箱范围内等威胁模型。

**保留理由**：提供 0.2.2-rc.3 的一手安装实测、插件编写验证和逐字节请求抓包，量化了插件树规模、安装体积及默认会话日志上传行为。

---
