---
title: "dsh-superagent 仓库 README"
linkTitle: "superagent README"
date: 2026-10-31
originalTitle: "dsh-superagent"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/README.md"
altUrls: ["https://github.com/deepseek-ai/dsh-superagent-prototype"]
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [发布, 多智能体, 协作流程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "仓库创建于 2026-10-31，文件最后一次提交也在当天，date 取该日期。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 是 DeepSeek 在 deepseek-ai 组织下开源的研究原型（仓库 deepseek-ai/dsh-superagent-prototype，MIT 许可），作为 DeepSeek Harness 的插件运行；README 自述「仅供参考的研究原型，不是 DeepSeek 官方产品」，发布方仍是 DeepSeek 团队，归官方资料。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：dsh-superagent 是针对单个 GitHub 仓库的主动式编程智能体，打包为 DeepSeek Harness 的 bundle，监听 GitHub 和可选的飞书。获授权者向它提出工作后，它开一个工作项，在自己的 agent 会话和目录中处理，并在原对话中回复（例如提交 pull request），Web 面板显示需要人处理的事项。原文声明这是仅供参考的研究原型，不是 DeepSeek 官方产品，且与文中所述文章的实现不完全一致。仓库提供 000 至 008 号编号文档（理念、领域模型、授权、执行、提示词、面板、部署、架构、Cookbook），安装由 coding agent 按 SETUP.md 引导完成，许可证为 MIT，`pnpm check` 运行类型检查、测试和构建。

**保留理由**：提供 dsh-superagent 的官方一手定位与文档目录，说明它是 DeepSeek Harness 之上的插件式 bundle 及其研究原型性质，其他同批页面只在具体设计层面展开。
