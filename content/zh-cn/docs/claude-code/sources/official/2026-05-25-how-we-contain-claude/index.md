---
title: "我们如何在各个产品中约束 Claude"
linkTitle: "跨产品的 Claude 约束"
date: 2026-05-25
originalTitle: "How we contain Claude across products"
sourceUrl: "https://www.anthropic.com/engineering/how-we-contain-claude"
author: "Max McGuinness, Mikaela Grace, Jiri De Jonghe, Jake Eaton, Abel Ribbink"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [安全, 运行环境, 产品形态, 扩展机制]
products: [claude-code]
updatedAt: "2026-11-13"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原文存为 original.md。待翻译。

**内容摘要**：文章把 agent 风险分为用户滥用、模型失当行为和外部攻击者三类，防御落在运行环境、模型和 agent 可触达的外部内容三个部分。遥测显示用户批准了约 93% 的权限提示，因此 Anthropic 更看重容器、虚拟机、出口控制等约束手段。三种隔离模式：claude.ai 代码执行用 gVisor 临时容器；Claude Code 在用户机器上用 OS 级沙箱加人工审批；Claude Cowork 用本地虚拟机，后来把 agent 循环和本地 MCP server 移出 VM、只把代码执行留在 VM 内。文中记录了几起漏掉的风险：信任对话框之前执行的项目配置（2025 年年中到 2026 年 1 月收到的漏洞报告）、2026 年 2 月内部红队中员工被钓鱼、经已放行域名 api.anthropic.com 的外泄、VM 隔离令 EDR 看不到内部。Opus 4.7 在 Gray Swan 基准上单次攻击成功率约 0.1%，auto mode 在执行前拦下约 83% 的 overeager 行为。

**保留理由**：对比三个产品的隔离架构及取舍，并记录实际出过的安全失误（hooks 配置先于信任提示执行、allowlist 当作能力授予），涉及权限审批、沙箱、MCP 与记忆投毒等问题。
