---
title: "用 Auto-review 治理 agent 自主性"
linkTitle: "Auto-review"
date: 2026-06-11
originalTitle: "Governing agent autonomy with Auto-review"
sourceUrl: "https://cursor.com/blog/agent-autonomy-auto-review"
author: "David Gomes"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [安全, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。原文正文里同一图注重复出现两次（对应两张图片文件），按原样保留。

**内容摘要**：Cursor 本周推出 Auto-review，用一个专门的分类器 agent 在工具调用执行前按上下文审查动作，让 agent 自主程度像旋钮而不是开关那样可调。分类器选用小模型，且做成 agentic，可用 ReadFile、Grep、Glob、ListDir 检查工作区后再判断，并与父 agent 跑在同一条 RPC 流里，避免额外的分类端点。被拦截时分类器把解释返回给父 agent，父 agent 往往能自行改走更安全的路径；目前它拦截约 4% 的动作，全局上约 7% 的 Auto-review 会话至少出现一次用户打断。评测数据来自约 12 小时内网开发者会话，去重后得到 6,122 条标注样本，另加读取密钥、触碰生产数据等合成用例，并用重复运行检查行为抖动。Auto-review 现为新用户默认，老用户可在 Settings > Agents 里开启，目前面向桌面端的本地 agent。

**保留理由**：一手披露了分类器在 agent 循环中的位置、评测集构造方式（内部会话样本量、合成数据、抖动检验）以及拦截率与打断率等内部数字，是理解「按后果分级授权」这一路线的少有的实现级说明。
