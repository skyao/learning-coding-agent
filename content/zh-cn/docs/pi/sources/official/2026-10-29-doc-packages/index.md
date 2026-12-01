---
title: "Pi 文档：Pi 包"
linkTitle: "Pi 包"
date: 2026-10-29
originalTitle: "Pi Packages"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md"
altUrls: ["https://docs.pi.dev/latest/packages"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [扩展机制]
products: [pi]
updatedAt: "提交 bec1e0f5a4（2026-10-29）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/packages.md；文档站 docs.pi.dev/latest/packages 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：Pi 包（Pi Packages）把扩展、skills、提示词模板和主题作为一个整体安装与分发，来源可以是 npm、git、URL 或本地路径，用 `pi install`、`pi list`、`pi remove`、`pi update --extensions` 管理；个人安装写入 `~/.pi/agent/settings.json`，加 `--local` 写入 `.pi/settings.json`，项目级包只在项目信任（project trust）确认后才安装和加载。包既可用 `extensions/`、`skills/`、`prompts/`、`themes/` 约定目录，也可在 `package.json` 的 `pi` 键下声明清单；带 `pi-package` 关键字的 npm 包可进入 Pi 包画廊。文档还规定：Pi 提供的 `@earendil-works/pi-ai`、`pi-agent-core`、`pi-coding-agent`、`pi-tui` 和 `typebox` 应在 `peerDependencies` 中以 `"*"` 声明、不得放进 `dependencies`；设置里的对象形式可用 `[]`、`!pattern`、`+path`、`-path` 筛选包内资源；同一个包出现在个人和项目设置中时，项目条目通常替换个人条目，`autoload: false` 时则作为筛选增量。此外有包更新后显示 changelog（默认读 `CHANGELOG.md`，可用 `pi.changelogPath` 改路径或设为 `""` 关闭）的机制。

**保留理由**：已收资料中唯一系统说明「扩展机制」如何打包、分发、固定版本和做信任/依赖约束的一手文档，补足扩展文档对分发层的空白。
