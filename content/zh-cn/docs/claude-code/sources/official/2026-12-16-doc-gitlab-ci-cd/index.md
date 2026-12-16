---
title: "文档：Claude Code GitLab CI/CD"
linkTitle: "GitLab CI/CD"
date: 2026-12-16
originalTitle: "Claude Code GitLab CI/CD"
sourceUrl: "https://code.claude.com/docs/en/gitlab-ci-cd"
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

**内容摘要**：Claude Code for GitLab CI/CD 目前处于 beta，由 GitLab 维护，基于 Claude Code CLI 与 Agent SDK 构建，在隔离的 CI/CD 任务中运行 AI 任务并通过 MR 提交结果。最小设置是在 `.gitlab-ci.yml` 添加一个 job 并把 `ANTHROPIC_API_KEY` 设为 masked CI/CD 变量；评论中提及 `@claude` 可触发任务，让 Claude 把 issue 变成 MR、实现功能、修复 bug 并响应后续评论。除 Claude API 外，企业场景还支持 Amazon Bedrock 与 Google Cloud's Agent Platform，分别通过 AWS OIDC 和 Workload Identity Federation 认证，无需静态密钥。文档给出这两种云的任务配置示例、CLAUDE.md 最佳实践、成本构成与故障排查，以及 `-p`、`--max-turns`、`timeout` 等常用参数。

**保留理由**：给出 GitLab CI/CD 集成的具体 job 模板、Bedrock 与 Google Cloud Agent Platform 的 OIDC/WIF 认证流程及所需变量，以及 GitLab 侧的权限配置（`CI_JOB_TOKEN` 或 Project Access Token）。
