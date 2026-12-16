---
title: "Origin 的仓库与代码库设置"
linkTitle: "Origin 设置"
date: 2026-12-16
originalTitle: "Settings"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/settings"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：仓库设置中团队仓库包含 Access 标签页，个人仓库包含 Collaborators 标签页，其余为 General、Apps、Rules and Protections 和 Advanced；个人仓库始终为 Private 且默认仅自己可见，团队仓库创建时可设 Internal 或 Private，切换为 Private 时操作者自动保留管理员权限。Advanced 中可将仓库连同 git 历史和 PR 转移到同一 organization 的另一个团队，转移会移除直接共享授权、团队组、源团队默认权限、apps、服务账户、自定义角色授权和待处理邀请等，旧名称持续重定向并保留；Detach from GitHub 会停止同步并把 Origin 副本变成独立仓库。代码库设置管理团队级权限、Slack 通知（PR 事件 DM、定时个人提醒、频道订阅）和重命名；私有或内部仓库的活动不会发布到与其他组织共享的 Slack Connect 频道，保存订阅会失败，已有订阅在该频道不再共享后恢复发布。重命名需代码库管理员，仓库会移到新路径，旧链接和克隆继续重定向，使用旧名称的自动化需手动更新。

**保留理由**：记录仓库设置的标签差异、可见性默认值、仓库转移与解绑的影响，以及代码库级权限、Slack 通知和重命名规则。
