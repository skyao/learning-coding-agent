---
title: "Codex 文档：Codex GitHub Action"
linkTitle: "GitHub Action"
date: 2026-12-15
originalTitle: "Codex GitHub Action"
sourceUrl: "https://learn.chatgpt.com/docs/github-action"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 运行环境, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文示例插图位置保留为文字说明行（Illustration: ...），未含图片文件；示例工作流代码块完整保留。待翻译。

**内容摘要**：Codex GitHub Action（openai/codex-action@v1）用于在 GitHub Actions 工作流的 CI/CD 任务中运行 Codex、应用补丁或发布评审。该 action 会安装 Codex CLI，在提供 API key 时启动 Responses API 代理，并在指定权限下运行 codex exec。文档给出反映 PR 新变更并将 Codex 回复发回 PR 的示例工作流，以及 prompt/prompt-file、codex-args、model、effort、sandbox、output-file、codex-version、codex-home 等配置项。权限管理部分说明 safety-strategy 默认为 drop-sudo，Windows 上必须设为 unsafe，并介绍 unprivileged-user、read-only、sandbox、allow-users 和 allow-bots 等输入。文档还说明通过 final-message 输出捕获结果、用 --output-schema 约束 JSON 结构，并列出安全检查清单和故障排查方法。

**保留理由**：这是 Codex 作为 CI/CD 工作流组件运行的官方说明，给出 action 的输入项、权限模型和安全清单，是已收资料中没有的官方集成细节。
