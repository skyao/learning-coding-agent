---
title: "保持 Cursor 应用稳定"
linkTitle: "Cursor 应用稳定性"
date: 2026-04-21
originalTitle: "Keeping the Cursor app stable"
sourceUrl: "https://cursor.com/blog/app-stability"
author: "Andrew Chan & Kevin Nguyen"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 功能更新]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头链接到 MP4 的动图改写为视频占位行。

**内容摘要**：文章介绍 Cursor 应对应用崩溃和内存不足（OOM）的系统性做法，其桌面端基于 VS Code 与 Electron 的多进程架构。所有版本合计的每会话 OOM 率较 2 月下旬峰值下降 80%，每请求 OOM 率较 3 月 1 日下降 73%。团队通过遥测指标按版本计算会话和请求维度的崩溃率，并采取自上而下与自下而上两种排查方式，包括按功能开关做 A/B 测试、追踪超大消息负载、记录崩溃前行为面包屑、用 CDP 实时抓取崩溃栈并每日自动分析提 PR、用户可选发送堆快照以及持续堆分配采样。文章还区分了突发性和渐进性两类 OOM，并介绍了用 Bugbot 规则、skills、GC 替代手动资源管理、自动化性能测试和指标回滚来防止回归。

**保留理由**：提供了 Cursor 客户端崩溃观测、根因分析、内存优化和回归预防的具体系统与量化进展。

---
