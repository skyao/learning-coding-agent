---
title: "SDK 可观测性、评估与错误处理"
linkTitle: "SDK 可观测性与评估"
date: 2026-12-15
originalTitle: "Observability, evals, and errors"
sourceUrl: "https://antigravity.google/docs/sdk/observability/"
altUrls: ["https://antigravity.google/docs/sdk/observability.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 实测评测]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：SDK 通过 `UsageMetadata` 在单轮、会话累计和按轨迹（根会话与各子 agent）三个粒度报告 token 消耗，字段区分提示词、缓存、输出和思考 token，并记录实际 `service_tier`。安装 `google-antigravity[otel]` extra 后可用 `otel.get_otel_hooks()` 注册 OpenTelemetry 追踪，span 按 `antigravity.session`、每轮 `invoke_agent <agent_name>`、子 agent `invoke_agent <subagent_name>`、`antigravity.step.<step_index>` 和 `execute_tool <tool_name>` 分层；文档注明 `v0.1.24` 中子 agent 的父 span 在完成时不会自动关闭，本地配置下工具函数内自建 span 也不自动继承 `execute_tool` 上下文。`AgentConfig` 的 `.eval()` 预设提供标准化评估配置：默认禁用 `GENERATE_IMAGE`、关闭子 agent、设置 `policies=[policy.allow_all()]`、启用守护进程命令、使用 `RetryConfig.benchmark()`（最多 `4,294,967,295` 次 API 重试）和文本模型 `ThinkingLevel.HIGH`。文档还给出异常层级（`AntigravityConnectionError`、`AntigravityExecutionError`、`AntigravityCancelledError`、`AntigravityValidationError`、`ToolExecutionError` 等）、捕获取消、超时和启动错误的方式，以及缺少运行时二进制、凭据、GPU 等常见问题的排查说明。

**保留理由**：集中给出 token 计量粒度、OpenTelemetry span 层级与已知版本问题、`.eval()` 基准配置和 SDK 异常分类，是构建生产监控与评测的官方参考。
