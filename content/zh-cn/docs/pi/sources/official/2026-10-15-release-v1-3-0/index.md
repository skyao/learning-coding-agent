---
title: "Pi 1.3.0 版本说明"
linkTitle: "1.3.0 版本说明"
date: 2026-10-15
originalTitle: "v1.3.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.3.0"
altUrls: ["https://pi.dev/changelog/releases/1.3.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.3.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v1.3.0 的新功能包括：`sessionShareDestination` 设置可为 `/share` 选择 `auto`、`gist` 或 `radius` 上传目标；OpenAI GPT-6（API key）中途更改思考级别时保留 prompt cache；`kimi-coding` provider 改用 OpenAI Chat Completions（`https://api.kimi.com/coding/v1`），K3、K3-256K 与 Kimi For Coding 在会话中途新增工具不再使 prompt cache 失效，`models.json` 中对其 base URL 的覆盖现在必须带 `/v1`；切换模型时丢弃来自其他模型的 thinking 块，不再以纯文本形式发给新模型；恢复会话时还原会话的活动工具，`--tools +name`/`-name` 叠加其上，除非用 `--tools` 指定工具名、`--no-tools` 或 `--no-builtin-tools`。修复项中还有：格式错误的工具调用参数 JSON 现在会校验失败并把原始参数回显给模型；`--model` 优先选择有凭据的 provider；codemode 存活 worker 限制为两个；Anthropic 与 Bedrock 在错误工具结果含图片时返回 400 的问题，改为在该轮工具结果之后发送图片；若干 provider 的自动重试与思考级别问题。

**保留理由**：涉及会话恢复时的工具状态、跨模型切换的思考块处理、prompt cache 保持、工具调用参数校验和 codemode worker 资源限制。
