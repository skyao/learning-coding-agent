---
title: "在自己的机器上运行云端 agent"
linkTitle: "自托管机器"
date: 2026-09-02
originalTitle: "Run cloud agents on machines you manage"
sourceUrl: "https://cursor.com/blog/self-hosted-machines"
author: "Jack Pertschuk"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [运行环境, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。文中 AWS、Cloudflare、Vercel、Modal、Namespace 高管的引语按原文保留。

**内容摘要**：Cursor 推出 Self-Hosted Machines：cloud agent 的工具调用改在用户自己网络内动态调度的机器池上执行，基础设施由团队管理，agent 仍从 Cursor 启动和管理。默认的 Cursor 托管环境是每个会话一台专用 VM，带依赖安装、独立网络控制、按 agent 隔离、密钥脱敏与签名提交；自托管时只有执行环境外移，agent 循环、推理与规划仍在 Cursor 云端，worker 安装 Cursor CLI 后执行 `agent worker start` 建立出站长连 HTTPS，Cursor 不主动连入用户网络。配置分 My Machines 与 Pools，池由 controller 按团队提供的 spawn 脚本扩容，支持空闲超时与 hibernation 快照恢复；文中称 cloud agent 已产出 Cursor 内部合并 PR 的 60% 以上。

**保留理由**：给出自托管 cloud agent 的架构边界（哪些留在云端、哪些下沉到用户网络）、worker 注册命令与连接方向、池的扩缩容与休眠机制，以及内部 PR 占比这一数字，是云端执行环境设计的关键一手材料。
