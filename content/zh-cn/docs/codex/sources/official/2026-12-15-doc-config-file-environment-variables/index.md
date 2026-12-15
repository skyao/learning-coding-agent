---
title: "Codex 文档：环境变量"
linkTitle: "环境变量"
date: 2026-12-15
originalTitle: "Environment variables"
sourceUrl: "https://learn.chatgpt.com/docs/config-file/environment-variables"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：本页列出 Codex 直接读取的稳定公开环境变量，并说明不包含内部开发变量、测试变量以及用户通过 env_key 自行选择的提供商密钥名。核心位置变量有 CODEX_HOME（默认 ~/.codex，设置后目录必须已存在）和 CODEX_SQLITE_HOME（默认 CODEX_HOME，sqlite_home 配置优先）。还列出独立安装脚本使用的 CODEX_NON_INTERACTIVE 与 CODEX_INSTALL_DIR，以及认证和网络相关的 CODEX_API_KEY、CODEX_ACCESS_TOKEN、OPENAI_FEDERATION_RULE_ID、OPENAI_IDENTITY_TOKEN_FILE、OPENAI_WORKLOAD_IDENTITY_CONTEXT、CODEX_CA_CERTIFICATE 和 SSL_CERT_FILE。最后介绍诊断变量 RUST_LOG，并说明非交互模式下 codex exec 将消息直接输出而不写入单独的 TUI 日志文件。

**保留理由**：集中列出 Codex 直接读取的稳定环境变量、默认值与使用场景，是配置脚本、安装和自动化时的对照表。
