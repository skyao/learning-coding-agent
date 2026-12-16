---
title: "Grill me 命令（/grill-me）"
linkTitle: "访谈命令 /grill-me"
date: 2026-12-16
originalTitle: "Grill me command (/grill-me)"
sourceUrl: "https://antigravity.google/docs/commands/grill-me/"
altUrls: ["https://antigravity.google/docs/commands/grill-me.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 /grill-me 命令，让 agent 在开始任务前通过一次一个问题的访谈与用户对齐需求，并为每个问题推荐答案。Agent 会先探索代码库，不询问代码本身能回答的问题，每个答案会影响下一个问题，直到没有开放问题后按用户答案继续任务。在 Antigravity App 中问题以消息框上方的卡片呈现，可选择答案、在 Other (write your answer) 中自行输入后点击 Submit、点击 Skip 跳过或关闭卡片取消；在 2.26.0 之前的版本中问题会替换消息框，Cancel 是卡片底部按钮。在 Antigravity CLI 中问题以编号列表显示，可用方向键或数字选择、Write-in… 输入自定义答案、按 Esc 跳过。可与 /plan 叠加为 /plan /grill-me <task>，先访谈再生成实现计划，并在任何代码改动前等待用户审阅批准；适用于规格不明的功能、设计权衡、有风险的改造以及检验自己的设计。

**保留理由**：说明了 /grill-me 的访谈流程规则、各客户端交互方式及与 /plan 组合使用时的行为，其他资料未覆盖这些细节。
