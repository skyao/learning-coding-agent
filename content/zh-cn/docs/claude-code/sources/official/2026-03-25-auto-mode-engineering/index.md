---
title: "我们如何构建 Claude Code auto mode：更安全的跳过权限方式"
linkTitle: "auto mode 的构建"
date: 2026-03-25
originalTitle: "How we built Claude Code auto mode:a safer way to skip permissions"
sourceUrl: "https://www.anthropic.com/engineering/claude-code-auto-mode"
author: "John Hughes"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [安全, Agent 循环, 多智能体, 实测评测]
products: [claude-code]
updatedAt: "2026-11-13"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原文存为 original.md。待翻译。

**内容摘要**：默认的手动审批会造成审批疲劳；auto mode 把审批交给基于模型的分类器。它有两层防御：输入层是服务端 prompt injection 探针，扫描工具输出；输出层是运行在 Sonnet 4.6 上的 transcript classifier，只看用户消息和 agent 的工具调用，两阶段判定（先单 token 快速过滤，被标记后再做 chain-of-thought）。权限决策分三级：内置安全工具白名单与用户规则、项目内文件操作，其余才进入分类器；默认有二十多条拦截规则。在真实内部流量（n=10,000）上完整流水线的误报率为 0.4%，在真实 overeager 动作（n=52）上漏报率为 17%，在合成数据外泄（n=1,000）上为 5.7%；子 agent 在委派和返回两端都过分类器，连续 3 次或累计 20 次拒绝后升级给人类，headless 模式下直接终止进程。

**保留理由**：给出 Claude Code 权限与沙箱之外的第三种方案的完整设计：分类器看什么、不看什么、分几级放行，以及误报率与漏报率的实测数字，并说明子 agent 交接处的处理。
