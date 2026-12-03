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
translation: 已翻译
collectedAt: 2026-12-01
tags: [商业与规模, 开放与价格]
products: [pi]
dateNote: "date 取页面显示的日期。"
---

{{< source-info >}}

**收录说明**：pi.dev 的博客文章（pi.dev/news 列表主要是版本说明，经 Wayback CDX 查到的博客文章只有这一篇）。直接下载网页，用 extract.py 抽取；删去顶部的 Changelog 导航。原文存为 original.md。已翻译。

**内容摘要**：Pi 迁到 Earendil Works 组织下：代码位于 `earendil-works/pi`，npm 包发布在 `@earendil-works` 作用域，`0.74.0` 是新作用域的首个版本，`0.73.1` 是旧作用域的最后版本。CLI 仍是 `pi`，现有配置和会话保持原位。旧 `@mariozechner/*` 包被标记为弃用但不撤包，文中列出 5 个包的新旧名称对照。已安装用户用 `pi update` 升级；不在 `0.73.1` 的用户可能需要运行两次。

**保留理由**：给出迁移后的确切包名、版本分界点（0.73.1 / 0.74.0）和升级方法，可与作者博客中的 @earendil/pi 写法对照，是迁移的官方落地记录。

---

Pi 已迁到 Earendil Works 组织下的新长期归宿。

代码现在位于 [`earendil-works/pi`](https://github.com/earendil-works/pi)，npm 包发布在 [`@earendil-works`](https://www.npmjs.com/org/earendil-works) 作用域下。版本 `0.74.0` 是新包作用域下发布的第一个 Pi 版本。

这主要是一次命名和归属的变更。CLI 仍然是 `pi`，你现有的配置和会话保持原位，项目也沿用相同的发展方向。

## 变化内容

主要安装包改为：

```
npm install -g @earendil-works/pi-coding-agent
```

仓库从旧的 `badlogic/pi-mono` 位置迁到：

- GitHub：[`earendil-works/pi`](https://github.com/earendil-works/pi)
- CLI 包：[`@earendil-works/pi-coding-agent`](https://www.npmjs.com/package/@earendil-works/pi-coding-agent)

## 旧包已弃用

旧的 `@mariozechner/*` npm 包已被标记为弃用，并指向它们新的 `@earendil-works/*` 名称。这些包不会被撤下，因此旧的安装和锁定版本的依赖仍可复现。依赖这些包的扩展在一段时间内会因我们在 jiti 加载器里加入的一些魔法，自动指向它们的新位置。

包名对照如下：

| 旧包 | 新包 |
| --- | --- |
| `@mariozechner/pi-coding-agent` | `@earendil-works/pi-coding-agent` |
| `@mariozechner/pi-agent-core` | `@earendil-works/pi-agent-core` |
| `@mariozechner/pi-ai` | `@earendil-works/pi-ai` |
| `@mariozechner/pi-tui` | `@earendil-works/pi-tui` |
| `@mariozechner/pi-web-ui` | `@earendil-works/pi-web-ui` |

`0.73.1` 是旧作用域下的最后一个版本。从 `0.74.0` 开始，新版本发布在 `@earendil-works` 下。

## 更新现有安装

如果你已经全局安装了 Pi，用以下命令更新到新包：

```
pi update
```

如果你还不在 `0.73.1`，它只会更新到 `0.73.1`，这是旧名称下的最后一个也是最终版本，它具备更新到新版本的能力。所以你可能需要运行两次更新。
