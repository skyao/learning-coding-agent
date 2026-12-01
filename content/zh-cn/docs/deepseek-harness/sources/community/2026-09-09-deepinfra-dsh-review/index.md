---
title: "DeepSeek Harness 评测：Agent 循环与插件架构"
linkTitle: "DeepInfra 评测"
date: 2026-09-09
originalTitle: "DeepSeek Harness Review: Agent Loop & Plugin Architecture"
sourceUrl: "https://deepinfra.com/blog/deepseek-harness-review"
author: "Stefan Fidanov"
publisher: "DeepInfra（博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, 扩展机制, 模型, 多智能体]
products: [deepseek-harness]
dateNote: "date 取页面内嵌数据中的发布时间 2026-09-09T16:26:19Z；页面另有 2026-11-17 的时间戳，未标明含义，未作为 updatedAt。"
---

{{< source-info >}}

**收录说明**：推理服务商 DeepInfra 的博客文章，作者把 dsh 接到 DeepInfra 的 OpenAI 兼容 API 上实测，文中有自家服务的接入步骤，属厂商围绕自身业务写的评测（按 source-types.md「软文与厂商自述」归 community/）。直接下载网页，用 extract.py 抽取后按标题与「Getting Started」一节截取正文，删去站点导航、相关文章与页脚；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：DeepInfra 博客作者测试 dsh 0.1.1-rc.2，介绍其“一切皆插件”的交换点（会话持久化、子进程执行器、shell、子 Agent 等均有多个实现），并说明把 dsh 接到 DeepInfra 的 OpenAI 兼容端点的步骤：自定义 provider 填 base URL 与 openai-completions 协议，推理模型需在 settings.yaml 里设 `supportsDeveloperRole: false`、`maxTokensField: max_tokens` 等 compat 项，`apiKeyEnv` 从启动进程的环境变量解析，V4-Pro 曾返回 429 engine_overloaded 而 Flash 正常。文中比较 DeepInfra 与 DeepSeek 官方价格（DeepSeek 自 2026-08-16 起按峰谷计费），并说明 dsh 的 subagent-claude-code、subagent-codex、subagent-acp 子 Agent provider 与 hooks-claude-code、hooks-codex 钩子桥（子 Agent 为冷启动，inheritsParentContext 为 false）。实测中作者用 Standard 模式、Workspace Write、V4-Flash 做了一个语音笔记工具：首轮 6 分 23 秒、39 步、44 次工具调用、约 3 美分，产出 330 行 bash；安装后遇到应用覆盖设置和全局 paste_method 的问题，第二轮 7 分钟、7 美分。文末称 dsh 不适合生产，并给出与 opencode、Claude Code 的对照表。

**保留理由**：同批资料中仅此篇记录了接入非 DeepSeek 的第三方 OpenAI 兼容端点时的 compat 配置与报错排查，以及 Claude Code/Codex 子 Agent provider 与钩子桥的使用细节；还有一次含失败过程的任务实测与费用。
