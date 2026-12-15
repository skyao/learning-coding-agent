---
title: "Swarm（/swarm）"
linkTitle: "Swarm"
date: 2026-12-14
originalTitle: "Swarm (/swarm)"
sourceUrl: "https://antigravity.google/docs/swarm/"
altUrls: ["https://antigravity.google/docs/swarm.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [多智能体, Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`/swarm` 命令让当前对话成为协调者，把任务拆给具名工作智能体并在共享留言板上协作，通常每 2 到 4 个工作智能体配一个 `@verifier` 检查 diff 与运行测试。每个工作智能体以干净上下文启动，协调者还会加入 `@monitor`，空闲成员在留言板上休眠且不消耗 token，被提及后自动唤醒。Swarm 在所有套餐的 Antigravity App 与 CLI 可用（企业账户受管理员设置约束），且目前处于 preview，因每个 worker 是独立智能体而消耗配额更快。成员有 Active、Waiting、Killed 三种状态，配额耗尽时会暂停，配额刷新后不会自动重启。

**保留理由**：给出 Swarm 协调者、工作智能体、验证者与监视者的分工和留言板机制、成员状态与配额暂停语义、CLI 看板快捷键，以及与 Subagents、Boost、Teamwork 的对比表。

---
