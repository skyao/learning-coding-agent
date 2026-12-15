---
title: "Cursor 如何搭建云端 Agent 开发环境"
linkTitle: "云 Agent 环境搭建"
date: 2026-07-30
originalTitle: "How we set up our cloud agent environment"
sourceUrl: "https://cursor.com/blog/cloud-agent-environment"
author: "Mathew Hogan & Arvind Saripalli"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头链接到 MP4 的动图改写为视频占位行。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：文章讲述 Cursor 为云端 Agent 准备开发环境的经验：把开发环境当作面向 Agent 的产品，要让云端匹配本地开发、让仓库无需口口相传的知识即可运行和测试，并随代码变化保持环境健康。12 月云端 Agent 编写了约十分之一合并进 Cursor monorepo 的 PR，如今已超过一半。团队把开发工具和脚本适配到 Ubuntu VM 并写入自定义 Dockerfile，还加入网络出口限制、经代理的受限 git 访问、提交与提交信息中的密钥扫描以及工具结果中的密钥脱敏。为简化 Agent 操作，团队构建了带帮助菜单和进程守护的 anydev CLI；又借助 Cursor Cloud MCP 让 Agent 检查自身环境，并设置 Cloud Doctor 自动化定期排查故障、分析 trace、修复问题和提 PR。文末给出判断代码库是否准备好的三个问题。

**保留理由**：提供了云端 Agent 环境的本地对齐、安全配置、CLI 抽象、自愈自动化和采用率变化的具体做法。

---
