---
title: "文档：数据使用"
linkTitle: "数据使用"
date: 2026-12-15
originalTitle: "Data usage"
sourceUrl: "https://code.claude.com/docs/en/data-usage"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：原文说明 Claude 的数据训练与保留政策：Free、Pro、Max、Ultra 用户可选择是否允许用其数据改进未来模型；商业用户（Team、Enterprise、API、第三方平台、Claude Gov）默认不用代码或提示词训练，除非明确加入仅面向 Anthropic 第一方 API 的 Developer Partner Program。消费者允许训练的数据保留 5 年、不允许则保留 30 天，商业标准保留 30 天，Enterprise 合格账户可单独启用 Zero Data Retention；本地会话记录默认在 `~/.claude/projects/` 明文存放 30 天（`cleanupPeriodDays` 可调）。通过 `/feedback`、`/bug`、`/share` 提交的反馈保留 5 年；会话质量调查的评分不收集对话，只有选择 Yes 才上传转录并在最多 6 个月内保留。遥测分为指标和错误报告，可用 `DISABLE_TELEMETRY=1`、`DISABLE_ERROR_REPORTING=1` 等关闭；在连接 Claude API、订阅为 Pro/Max/Ultra 且版本为 Claude Code v2.1.198+、组织无 Zero Data Retention 或 HIPAA 协议时才启用错误报告。WebFetch 安全检查会把主机名发到 `api.anthropic.com`，通过的主机名缓存 5 分钟。

**保留理由**：说明 Claude Code 的数据训练、保留、遥测、反馈与 WebFetch 安全检查等隐私机制及可配置开关。
