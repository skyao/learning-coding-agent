---
title: "在云端使用 Claude Code"
linkTitle: "云端运行"
date: 2026-12-02
originalTitle: "Use Claude Code in the cloud"
sourceUrl: "https://code.claude.com/docs/en/claude-code-on-the-web"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [运行环境, 产品形态, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：云端会话运行在 Anthropic 管理的基础设施上，也可路由到组织自托管环境，合上笔记本后仍继续运行；它计入套餐用量，云 VM 不单独收费，面向 Pro、Max、Ultra、Team 以及部分 Enterprise 席位。可从浏览器 claude.ai/code、移动端 Code 标签、桌面应用、终端 claude --cloud 和云端定时任务启动；会话可用 --teleport 拉回终端，但不能把已有终端会话推到云端。GitHub 通过 GitHub App 或 /web-setup 连接，Anthropic 托管环境中凭据留在服务端，由 GitHub 代理附加，不进入 VM。支持 Auto-fix：监听 PR 的 CI 失败和评论，明确的修复直接推送，含糊的先询问，但 GitHub 不为合并冲突发 webhook。隔离方面，默认在隔离 VM 中运行，网络默认受限，git 凭据和签名密钥留在沙箱外。

**保留理由**：给出云端执行形态的启动入口、本地与云端的会话迁移、凭据代理与网络隔离，以及 PR 自动修复的触发与边界。
