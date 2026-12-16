---
title: "用 Composer autoinstall 引导训练环境搭建"
linkTitle: "Composer 环境搭建"
date: 2026-05-06
originalTitle: "Bootstrapping Composer with autoinstall"
sourceUrl: "https://cursor.com/blog/bootstrapping-composer-with-autoinstall"
author: "Shomil Jain, Joshua Warner, Andrew Zhai"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [模型, 上下文工程, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 构建 Composer autoinstall，用更早版本的 Composer 从零配置的仓库构建可运行的强化学习环境，训练 Composer 2 时使用了前代 Composer 1.5 完成这一过程。流程分两阶段：先让 Cursor agent 根据固定检出提出 10 条命令及预期输出描述，再让另一个 Composer agent 尝试用其中 3 条命令搭建环境并验证输出，失败则重启第二阶段，重复五次仍不成功就丢弃该环境。autoinstall 会 mock 缺失文件、创建占位图片或假数据库表、配置 MinIO 或 Docker 容器，并可为长时进程生成启动脚本。文中以 Celo 的 celo-monorepo 为例，agent 通过联网查阅文档、安装 Foundry 等依赖并在第二次迭代创建 mock 用户跑通测试应用。Composer 2 在 Terminal-Bench 上得分为 61.7%，高于 Composer 1.5 的 47.9%。

**保留理由**：一手介绍用旧模型为 RL 训练自动搭建环境的系统设计与真实仓库案例。
