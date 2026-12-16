---
title: "文档：Claude Code GitHub Actions"
linkTitle: "GitHub Actions"
date: 2026-12-16
originalTitle: "Claude Code GitHub Actions"
sourceUrl: "https://code.claude.com/docs/en/github-actions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code GitHub Actions 是一个 GitHub Action，在仓库的 GitHub Actions 工作流中运行 Claude Code：在 PR 或 issue 评论中提及 `@claude` 即可分析代码、实现修改并推送提交，也可以传入 `prompt` 自动响应任意 GitHub 事件。它支持快速设置（`/install-github-app`，仅支持 github.com 仓库）和手动设置，需要通过 `ANTHROPIC_API_KEY` 或 `CLAUDE_CODE_OAUTH_TOKEN` 认证，并可在组织层面统一安装 Claude GitHub App，或用 OIDC 工作负载身份联合会话免去长期密钥。该 Action 根据工作流是否提供 `prompt` 自动区分交互模式与自动化模式，两种模式都会检查触发者的仓库写权限并拒绝 bot 触发，除非将其列入 `allowed_bots`。文档给出 `@claude` 响应、运行 skill（含 code-review 插件）、定时任务等示例，并说明成本控制、云提供商（Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry）配置及从 `@beta` 升级到 `@v1` 的步骤。

**保留理由**：提供 GitHub Actions 集成的完整配置与权限模型：交互/自动化模式判定、触发者写权限与 bot 过滤检查、GitHub App 权限表、工作负载身份联合输入项和迁移映射。
