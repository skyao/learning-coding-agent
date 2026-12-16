---
title: "对话分叉"
linkTitle: "对话分叉"
date: 2026-12-16
originalTitle: "Fork conversations"
sourceUrl: "https://antigravity.google/docs/fork/"
altUrls: ["https://antigravity.google/docs/fork.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：文档说明如何把现有对话分叉为独立对话，以测试替代方案、并排比较两种实现或回退到较早回合；App 的分叉和 CLI 的 /fork（别名 /branch）仅支持本地会话，暂不支持远程会话。Antigravity App 2.36.0 及以上可从任意已完成回合、对话头部菜单或左侧会话列表分叉，可选 Fork in Current Folder 或 Fork in New Git Worktree（从当前提交创建 worktree 并复制已暂存、未暂存和未跟踪改动，要求单文件夹仓库且至少有一次提交），并通过 Forked from 横幅并排比较或跳回父对话。CLI 的 /fork 从最新一步复制对话历史、模型选择、活动自定义 agent 和工作区目录到新会话 ID，也可 /fork <project_id> 迁到另一已配置项目，或通过 /resume 在分叉间切换（/fork 不改本地 Git 工作树，回退需用 /rewind）。文档还给出分叉继承内容的对照表（历史、设置、工作区文件、artifacts 最多复制 256 MiB / 2,000 文件，以及子 agent 和后台任务留在原会话），并列出与 fork、/btw、/compact 和 rewind 的选择对照表。

**保留理由**：详细列出 App 与 CLI 分叉的入口、Git worktree 与项目迁移规则、继承内容对照表（含 artifacts 复制上限）以及分叉相关命令的适用场景对比。
