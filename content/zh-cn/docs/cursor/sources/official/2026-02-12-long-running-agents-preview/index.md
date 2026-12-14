---
title: "长时运行 agent 研究预览扩大"
linkTitle: "长时 agent 预览"
date: 2026-02-12
originalTitle: "Expanding our long-running agents research preview"
sourceUrl: "https://cursor.com/blog/long-running-agents"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [多智能体, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：Cursor 宣布长时间运行 agent 的研究预览向所有 Ultra、Teams 和 Enterprise 用户开放，入口是 cursor.com/agents；这套 harness 来自此前从零构建浏览器的研究。文中给出预览期例子：构建与开源工具集成的聊天平台运行 36 小时，基于现有 Web 应用实现移动应用 30 小时，重构认证与 RBAC 系统 25 小时。做法上强调先提出计划并等待批准，以及用计划加多个 agent 互相检查来把任务做完；结果上称长时间运行 agent 产出的 PR 明显更大，合并率与其他 agent 相当。文末引用参与者证言，包括一个 52 小时、产出 15.1 万行代码 PR 的案例，并列出 Cursor 内部已合并的用途：视频渲染器迁移到 Rust、沙箱网络策略代理（上万行 PR）、Cursor CLI 的 sudo 支持。

**保留理由**：研究预览落地为产品的时间点证据，含三类任务的运行时长、合并率与 PR 规模的关系，以及内部生产用途清单。
