---
title: "DeepSeek 开源一个「一切皆插件」的 agent harness"
linkTitle: "The New Stack 报道"
date: 2026-08-13
originalTitle: "DeepSeek open sources an agent harness where everything is a plugin"
sourceUrl: "https://thenewstack.io/deepseek-harness-open-source-plugins/"
author: "Frederic Lardinois"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [发布, 扩展机制, Agent 循环]
products: [deepseek-harness]
reprintUrl: "https://web.archive.org/web/20261115063019id_/https://thenewstack.io/deepseek-harness-open-source-plugins/"
dateNote: "发布时间 2026-08-13T17:20:21Z（页面 og 元数据）。原站拒绝自动访问（403），依据 Internet Archive 2026-11-15 06:30:19（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：The New Stack 的 AI 高级编辑在发布当日写的报道，按小节讲四种模式、会话日志、多模型支持和不接受外部 PR 的贡献政策。原站对直接下载返回 403，经用户 2026-12-01 同意改用 Internet Archive 快照，用 extract.py 抽取后按标题截取正文；删去署名与日期行、文末学习路径推广、订阅提示和作者简介；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：DeepSeek 在周四以 MIT 许可开源 DeepSeek Harness，基于 Node.js，处于开发者预览阶段；文章称仓库在数小时内获得超过 33,000 个 GitHub star。文章说模型适配器、工具注册表、会话日志和 agent 循环本身都是可替换的插件，架构基于 Cordis。内置四种预设：Standard、Minimal（只有 bash 和 str_replace_editor 两个工具）、Code（生成 TypeScript SDK，让模型写程序调用工具）和 Creator。会话日志为只追加，resume、fork、replay 等功能都基于这一事件流；本地沙箱在 Linux 用 Landlock，macOS 用 Seatbelt，Windows 用 ACL 受限令牌。文章还写到 provider 目录覆盖 Anthropic、OpenAI 等，附带 Claude Code 与 Codex 两个默认关闭的子 agent provider，以及项目暂不接受外部 PR。

**保留理由**：发布当日的英文媒体报道，补充了开源当天的 star 数、Cordis 背景和项目不接受外部 PR 的表述，并列出同期中国厂商 coding agent 的发布时间。
