---
title: "Claude Code 在大型代码库中的实践与起点"
linkTitle: "大型代码库实践"
date: 2026-05-14
originalTitle: "How Claude Code works in large codebases: Best practices and where to start"
sourceUrl: "https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 扩展机制, 多智能体]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去标题下的 Category、Product、Date、Reading time、Share 列表和页面尾部“Related articles”区块，一级标题降为普通文本，去掉链接文字里的“(opens in new tab)”，图片下载到 images/。原文存为 original.md。claude.com 文章不署名，author 记「未署名」。

**内容摘要**：文章总结 Claude Code 在大型代码库（数百万行 monorepo、遗留系统、跨数十个仓库的微服务等）中规模化部署的常见模式。Claude Code 像工程师一样遍历文件系统、读文件、用 grep 查找并追踪引用，在开发者本机运行，不需要构建、维护或上传代码库索引；作为取舍，它需要足够的起始上下文，代码库的可导航性会影响效果。文章强调 harness 与模型同样重要，列出五个扩展点——CLAUDE.md、hooks、skills、plugins、MCP servers，外加 LSP 集成和 subagents，并说明各自的作用、加载时机和常见误区。文章给出三种配置模式：让代码库可导航（精简分层 CLAUDE.md、在子目录而非仓库根初始化、按子目录限定测试和 lint 命令、用 ignore 规则和 `permissions.deny` 排除生成文件、在目录结构不反映结构时建立代码地图、用 LSP 按符号搜索）、随模型能力演进持续维护 CLAUDE.md（建议每 3 到 6 个月做一次配置审查），以及为 Claude Code 管理和推广指定负责人或团队（如 agent manager 或 DRI），并在早期与跨职能代表确定审批的技能和评审流程。文章末尾说明这些模式假设常规 Git 仓库和标准目录结构，游戏引擎大二进制资产、非传统版本控制等环境需要额外配置。

**保留理由**：系统梳理 Claude Code 在大代码库中的 agentic search 方式、各扩展点分工和部署配置模式，并补充组织归属与治理方面的落地经验。

---
