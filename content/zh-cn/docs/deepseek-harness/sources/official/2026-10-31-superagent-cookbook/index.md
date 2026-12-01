---
title: "dsh-superagent 设计文档 008：Cookbook"
linkTitle: "superagent Cookbook"
date: 2026-10-31
originalTitle: "008 Cookbook"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/008-cookbook.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [协作流程, 扩展机制]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 008 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：008 Cookbook 以虚构的 `webhook` Source（读取假想的消息队列 CLI `hookq`）为例，分 11 步讲解如何给 dsh-superagent 增加一个 Source。步骤包括把事件映射到领域概念、用 zod 定义配置 schema 与 fields/facts/health、把消息翻译成 Trigger、定义 scope、实现回复用的 Channel、提供 Thread 上下文、定义 Policy 中本 Source 的部分、注册执行变量、写插件入口与轮询循环、注册插件（`tsdown.config.ts`、`package.json`、`cordis.patch.yml`）和测试。末尾给出 11 条检查清单。

**保留理由**：提供 007 没有的扩展接口用法，即新增 Source 所需实现的接口、插件注册方式和测试模式。
