---
title: "Cursor 确认安全事件：泄露的 Fireworks 密钥被用于投放恶意 Claude Code 扩展"
linkTitle: "安全事件与恶意扩展"
date: 2026-11-14
originalTitle: "Cursor confirms security breach led to malicious Claude Code extension"
sourceUrl: "https://www.bleepingcomputer.com/news/security/cursor-confirms-security-breach-led-to-malicious-claude-code-extension/"
author: "Lawrence Abrams"
publisher: "BleepingComputer"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 BleepingComputer 文章页，用 extract.py 抽取；删去作者栏、日期行、页内推广图与文末「Related Articles」列表。待翻译。

**内容摘要**：文章报道 Cursor 在 2026-11-13 的事故报告里确认，攻击者取得 Cursor 发给 Fireworks AI 的访问密钥后，从 Cursor 与该供应商共享的只读存储桶中复制了数据，其中包括 2025 年收集的历史编程 agent 轨迹；这些轨迹带有未删除的凭据，攻击者据此进入 Cursor 内部系统、窃取客户数据，并通过 Cursor 市场投放了被篡改的 Anthropic Claude Code 扩展（2.1.312、2.1.313）。该恶意扩展会安装持久化 SSH 后门，最多影响约 5,000 名开发者。文章把起始点追溯到 Fireworks AI 一侧的密钥泄露，并提到 Fireworks 之后也披露了自身的泄露事件。

**保留理由**：记录这次供应链事件的攻击链与影响范围，其中「agent 轨迹里残留凭据」是 harness 日志设计上的具体教训，可与 Cursor 自己的两份公告互相核对。
