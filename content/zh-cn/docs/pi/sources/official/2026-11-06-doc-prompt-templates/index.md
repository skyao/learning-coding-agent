---
title: "Pi 文档：提示词模板"
linkTitle: "提示词模板"
date: 2026-11-06
originalTitle: "Prompt Templates"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/prompt-templates.md"
altUrls: ["https://docs.pi.dev/latest/prompt-templates"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [扩展机制]
products: [pi]
updatedAt: "提交 96667f342a（2026-11-06）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/prompt-templates.md；文档站 docs.pi.dev/latest/prompt-templates 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：提示词模板（Prompt Templates）把 Markdown 文件变成可复用的 `/` 命令，不含可执行行为。文件名即命令名，例如 `~/.pi/agent/prompts/review.md` 对应 `/review`；frontmatter 支持 `description` 和 `argument-hint`，改动后在活动会话中运行 `/reload`。模板支持 `$1`、`$@`/`$ARGUMENTS`、`${1:-default}`、`${@:N}`、`${@:N:L}` 等参数替换，参数遵循类 shell 引号规则。模板可来自个人目录、项目目录、显式路径或 Pi 包，约定目录只加载直接子级 `.md`，项目模板需在项目信任后才成为命令；扩展会先通过 `input` 事件收到原始输入。

**保留理由**：说明模板展开与扩展 `input` 事件的先后顺序以及项目信任边界，是 Pi 提示词模板机制的一手定义。
