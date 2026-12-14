---
title: "Cloud Agents"
linkTitle: "Cloud Agents"
date: 2026-12-13
originalTitle: "Cloud Agents"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [运行环境, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Cloud Agents 沿用与本地 agent 相同的基本机制，但跑在云端隔离 VM 上，拥有克隆好的仓库、装好的依赖、secrets、启动命令与网络访问这套完整开发环境。可从 iOS、网页、桌面端、Slack 的 `@Build`、GitHub 的 `@cursor`、Linear 与 API 启动；环境可用 agent 引导配置、保存快照或在 `.cursor/environment.json` 写 Dockerfile，Builds 提前在后台准备。运行期由 Grok Build 管理 VM 的开通、隔离、快照与容量，团队可加 secrets、限制出站域名或用自托管机器。云端用团队配置的 MCP，只运行仓库 `.cursor/hooks.json` 里的 command 类 hook，产出可合并的 PR 与截图、视频、日志等产物。

**保留理由**：说明同一 harness 迁移到云端后哪些机制保留、哪些被替换（环境快照、团队级 MCP、hook 子集、远程桌面接管），是理解本地/云端能力边界与交付形态的一页。
