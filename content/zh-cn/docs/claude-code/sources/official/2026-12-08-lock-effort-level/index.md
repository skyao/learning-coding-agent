---
title: "管理员可锁定 Claude Code 的 effort 级别"
linkTitle: "锁定 effort 级别"
date: 2026-12-08
originalTitle: "Admins can now lock effort level in Claude Code"
sourceUrl: "https://claude.com/changelog/lock-effort-level"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [模型, 功能更新]
products: [claude-code]
dateNote: "date 取页面标注的发布日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页面导航、产品与部门标签、页尾「Earlier updates」列表。原文存为 original.md，头图已下载到 images/。

**内容摘要**：管理员可以把整个组织的 effort 级别锁定为同一个值：在托管设置里加入 `lockedEffortLevel`，填入希望所有人使用的级别。该锁定在 Claude Code 2.1.340 及以后版本生效。

**保留理由**：记录 effort 级别从用户自选变为可由组织统一锁定的管理配置，以及生效版本。

---

![Claude Code managed-settings.json 代码卡片，lockedEffortLevel 设为 high](images/img-01-8ce1b8.png)

管理员现在可以在 Claude Code 中为整个组织锁定一个 effort 级别，让每个人都按选定的级别工作。将 `lockedEffortLevel` 添加到你的托管设置中，并填入你希望所有人使用的级别。

该锁定在 [Claude Code 2.1.340](https://code.claude.com/docs/en/changelog#2-1-340) 及更高版本中生效。
