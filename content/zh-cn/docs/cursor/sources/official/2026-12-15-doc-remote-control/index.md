---
title: "远程控制（Remote Control）"
linkTitle: "远程控制"
date: 2026-12-15
originalTitle: "Remote control"
sourceUrl: "https://docs.grok.com/build/features/remote-control"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Remote Control 让用户在 Grok Build for iOS 上启动、跟进并回答运行在电脑上的会话，命令、文件编辑和测试仍在电脑本地执行，需要 Grok Build 2.0 或更高版本且设备登录同一账号。在打开的会话中运行 `/remote` 并回车开启，配对设备时双方显示短码并需在电脑端批准；面板会显示 Connecting…、Offline、Paused 等连接状态及对应按键。已配对设备可读取和新建电脑已打开文件夹中的会话、发送最多 8 张图片（文字与图片合计小于 1 MiB）、启停或取消排队消息、回答或跳过问题及单次允许或拒绝工具调用，但不能打开从未打开过的文件夹或添加 always-allow 规则。可用 `[features]` 下 `remote_control = false` 关闭，`GROK_REMOTE_CONTROL=0` 仅对本次启动的 Grok 生效。

**保留理由**：记录远程控制的启用条件、设备配对、连接状态机、设备权限边界及组织策略限制等一手操作细节。

---
