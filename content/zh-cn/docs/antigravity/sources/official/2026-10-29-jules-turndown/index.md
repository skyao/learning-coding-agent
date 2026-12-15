---
title: "Jules 关停通知"
linkTitle: "Jules 关停"
date: 2026-10-29
originalTitle: "Jules Turndown"
sourceUrl: "https://jules.google/docs/changelog/2026-10-29/"
altUrls: []
author: "Google Jules 团队"
publisher: "Google"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [发布, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载 Jules 更新日志条目页，用 extract.py 抽取正文；删去页面日期行与导航。原文存为 original.md，待翻译。

**内容摘要**：Google 宣布 Jules 将于 2026 年 12 月 31 日关停，用户须在 2026 年 11 月 11 日前完成会话，此后至年底 Jules 转为只读。用户可将 Jules 中的账户设置、环境变量、计划任务、连接仓库、记忆、设置脚本及每个会话的提示、计划、活动日志和代码补丁导出到本地文件夹。代码、分支和 PR 仍留在 GitHub，导出仅覆盖 Jules 内的配置和历史；导出需安装 Jules Tools（npm install -g @google/jules）并登录，再在 Antigravity CLI 等 CLI 编码智能体中运行给出的导出提示与脚本。数据保存至 ~/jules-export，其中 env-variables.json 含环境变量值，应保持私密；使用 GitHub 集成者需先连接 GitHub 账号，否则不含仓库数据。

**保留理由**：提供 Jules 关停的精确时间表、只读切换与可迁移数据范围，并附官方导出提示和脚本，是收集资料中唯一的关停一手说明。

---
