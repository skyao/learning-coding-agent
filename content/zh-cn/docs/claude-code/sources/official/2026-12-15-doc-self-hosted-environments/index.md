---
title: "文档：自托管环境"
linkTitle: "自托管环境"
date: 2026-12-15
originalTitle: "Self-hosted environments"
sourceUrl: "https://code.claude.com/docs/en/self-hosted-environments"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：自托管环境让 Claude Code 云会话在组织自己的网络内执行，目前处于公开测试阶段，面向 Team 和 Enterprise 计划且默认关闭，需由 Owner 在 Cloud environments 管理页开启 Allow self-hosted environments，且前提是组织已启用云会话。它由 environment、runner 和 session 三部分组成：控制面把会话放入环境队列，runner 认领后克隆仓库并启动 Claude Code 子进程；会话可从 claude.ai/code、移动端、桌面端、云定时任务及终端 `claude --cloud` 或 `--environment` dispatch 启动，仓库支持 GitHub 与 GitHub Enterprise Server（`--environment` dispatch 还可用其他 git 主机），但 Claude Security 和 Code Review 会话暂不支持。已启用 Zero Data Retention 或 HIPAA 配置的组织不可用；默认使用 Anthropic API 推理，也可配置 runner 把模型请求发往 Amazon Bedrock 或 Google Cloud's Agent Platform，但会话内容仍会发往 Anthropic，计费方式与 Anthropic 托管环境相同。Runner 一次只服务一个 owner，停止轮询后租约约 60 秒失效，轮询超时 10 秒、失败重试间隔最多 20 秒；`--drain-grace-sec` 默认为 0。仓库检出、构建产物、密钥和会话文件留在组织基础设施上，而对 Anthropic 的流量为出站 HTTPS 到 `api.anthropic.com`，提示词、响应、工具结果及会话转录会发送并存储在 `api.anthropic.com`。

**保留理由**：说明自托管环境的启用条件、environment/runner/session 架构、网络路径、运行生命周期及数据留存边界。
