---
title: "Pi 迁到 Earendil 名下"
linkTitle: "迁到 Earendil"
date: 2026-05-07
originalTitle: "Pi Has a New Home at Earendil"
sourceUrl: "https://pi.dev/news/2026/5/7/pi-has-a-new-home"
author: "未署名"
publisher: "Pi（pi.dev）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [商业与规模, 开放与价格]
products: [pi]
dateNote: "date 取页面显示的日期。"
---

{{< source-info >}}

**收录说明**：pi.dev 的博客文章（pi.dev/news 列表主要是版本说明，经 Wayback CDX 查到的博客文章只有这一篇）。直接下载网页，用 extract.py 抽取；删去顶部的 Changelog 导航。原文存为 original.md。待翻译。

**内容摘要**：Pi 迁到 Earendil Works 组织下：代码位于 `earendil-works/pi`，npm 包发布在 `@earendil-works` 作用域，`0.74.0` 是新作用域的首个版本，`0.73.1` 是旧作用域的最后版本。CLI 仍是 `pi`，现有配置和会话保持原位。旧 `@mariozechner/*` 包被标记为弃用但不撤包，文中列出 5 个包的新旧名称对照。已安装用户用 `pi update` 升级；不在 `0.73.1` 的用户可能需要运行两次。

**保留理由**：给出迁移后的确切包名、版本分界点（0.73.1 / 0.74.0）和升级方法，可与作者博客中的 @earendil/pi 写法对照，是迁移的官方落地记录。
