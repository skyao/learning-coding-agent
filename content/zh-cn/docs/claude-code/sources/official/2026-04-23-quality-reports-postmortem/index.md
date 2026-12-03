---
title: "关于近期 Claude Code 质量反馈的说明"
linkTitle: "质量问题事后复盘"
date: 2026-04-23
originalTitle: "An update on recent Claude Code quality reports"
sourceUrl: "https://www.anthropic.com/engineering/april-23-postmortem"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 模型, 实测评测]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原文存为 original.md。待翻译。

**内容摘要**：Anthropic 把一个月来用户反映的 Claude 质量下降追溯到三项变更，影响 Claude Code、Claude Agent SDK 和 Claude Cowork，API 未受影响，均在 4 月 20 日（v2.1.116）前解决。一，3 月 4 日把默认推理强度从 high 降为 medium 以减少延迟，4 月 7 日撤回，现 Opus 4.7 默认 xhigh、其他模型默认 high。二，3 月 26 日为空闲超过一小时的会话清除旧 thinking，但 bug 使其每个 turn 都清除，使 Claude 显得健忘重复并导致缓存未命中；4 月 10 日在 v2.1.101 修复。三，4 月 16 日加入限制输出长度的系统提示（文本间 ≤25 词、最终回复 ≤100 词），后经消融评估发现 Opus 4.6 与 4.7 均下降 3%，4 月 20 日撤回。后续措施包括更多员工使用公开构建、系统提示变更需逐模型评估，并在 4 月 23 日重置所有订阅用户的用量限制。

**保留理由**：披露 Claude Code 默认推理强度、prompt caching 与 thinking 清除、系统提示长度限制三处实现细节及其对质量的影响，涉及上下文管理与系统提示变更的发布流程。
