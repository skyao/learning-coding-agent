---
title: "Codex 文档：开源"
linkTitle: "开源"
date: 2026-12-15
originalTitle: "Open Source"
sourceUrl: "https://learn.chatgpt.com/docs/open-source"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 产品形态, 协作流程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：OpenAI 在 GitHub 上公开开发 Codex 的关键部分，供用户跟踪进展、报告问题和请求改进；维护广泛使用的开源项目或提名重要项目维护者的人可申请 Codex for OSS 计划，获得 API credits、带 Codex 的 ChatGPT Pro 以及 Codex Security 的选择性访问权限。页面表格列出开源组件：Codex CLI、Codex SDK、Codex Security CLI 及其 TypeScript SDK、Codex App Server、Skills、Plugins 和 Universal cloud environment，同时标注 IDE extension 与 Codex cloud 并非开源。问题与功能请求分别提交到 openai/codex 或 openai/codex-security 的 issues，也可使用 openai/codex/discussions，提交时应说明所用组件（CLI、SDK、IDE extension、Codex cloud 或 Codex Security）并在可能时注明版本。openai/codex 仓库通过 issue 接受包括缺陷报告、复现步骤和根因分析在内的社区贡献，但不接受外部代码贡献或 pull request。

**保留理由**：官方集中列明 Codex 各开源组件对应的 GitHub 仓库与不开源的部分，并说明问题提交渠道和 openai/codex 不接受外部代码贡献或 PR 的贡献政策。

---

开源

OpenAI 公开开发 Codex 的关键部分。这些工作托管在 GitHub 上，以便你跟踪进展、报告问题和请求改进。

如果你维护一个广泛使用的开源项目，或想提名维护重要项目的维护者，你也可以[申请 Codex for OSS 计划](https://developers.openai.com/community/codex-for-oss)，获得 API credits、带 Codex 的 ChatGPT Pro，以及对 Codex Security 的选择性访问权限。

## 开源组件

| 组件 | 在哪里找到 | 说明 |
| --- | --- | --- |
| Codex CLI | [openai/codex](https://github.com/openai/codex) | Codex 开源开发的主要仓库 |
| Codex SDK | [openai/codex/codex-sdk](https://github.com/openai/codex/tree/main/sdk) | SDK 源码位于 Codex 仓库中 |
| Codex Security CLI | [openai/codex-security](https://github.com/openai/codex-security) | 用于发现和验证安全漏洞的 CLI |
| Codex Security TypeScript SDK | [openai/codex-security/sdk/typescript](https://github.com/openai/codex-security/tree/main/sdk/typescript) | 用于运行 Codex Security 扫描的 TypeScript SDK |
| Codex App Server | [openai/codex/codex-rs/app-server](https://github.com/openai/codex/tree/main/codex-rs/app-server) | App-server 源码位于 Codex 仓库中 |
| Skills | [openai/skills](https://github.com/openai/skills) | 扩展 ChatGPT 和 Codex 的可复用技能 |
| Plugins | [openai/plugins](https://github.com/openai/plugins) | 用于 ChatGPT 和 Codex 的可复用插件 |
| IDE extension | - | 不开源 |
| Codex cloud | - | 不开源 |
| Universal cloud environment | [openai/codex-universal](https://github.com/openai/codex-universal) | Codex cloud 使用的基础环境 |

## 在哪里报告问题和请求功能

使用相应的 GitHub 仓库提交 bug 报告和功能请求：

- Codex 的 bug 报告和功能请求：[openai/codex/issues](https://github.com/openai/codex/issues)
- Codex Security CLI 和 TypeScript SDK 的 bug 报告和功能请求：[openai/codex-security/issues](https://github.com/openai/codex-security/issues)
- 讨论论坛：[openai/codex/discussions](https://github.com/openai/codex/discussions)

提交 issue 时，请说明你使用的是哪个组件（CLI、SDK、IDE extension、Codex cloud 或 Codex Security），并在可能时注明版本。

`openai/codex` 仓库通过 issue 接受社区贡献，
包括 bug 报告、复现步骤和根因分析。它不接受外部代码贡献或 pull request。详情请阅读其[贡献指南](https://github.com/openai/codex/blob/main/docs/contributing.md)。
