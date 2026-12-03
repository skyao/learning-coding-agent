---
title: "用 Agent Skills 让 agent 适应真实工作"
linkTitle: "Agent Skills 工程解读"
date: 2025-10-16
originalTitle: "Equipping agents for the real world with Agent Skills"
sourceUrl: "https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills"
author: "Barry Zhang, Keith Lazuka, Mahesh Murag"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程, 安全]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原文存为 original.md。待翻译。

**内容摘要**：Agent Skills 是包含指令、脚本和资源的文件夹，agent 可动态发现并加载。一个 skill 至少是含 SKILL.md 的目录，文件必须以 YAML frontmatter 开头，带 name 和 description；启动时 agent 把所有已安装 skill 的 name 和 description 预载进系统提示，这是渐进式披露（progressive disclosure）的第一层，相关时才读取 SKILL.md 正文（第二层），再按需读取目录中引用的其他文件（第三层及以后）。skill 还可以带预写好的代码（如 PDF skill 的表单字段提取脚本），由 Claude 直接执行而不必载入上下文。作者建议从评估开始、按规模拆分文件、站在 Claude 的角度迭代，并提醒只从可信来源安装 skill。页首更新说明 Agent Skills 已于 2025 年 12 月 18 日作为开放标准发布；目前 claude.ai、Claude Code、Agent SDK 和开发者平台均支持。

**保留理由**：说明 skills 的文件结构、三层渐进式披露与上下文窗口变化的过程、脚本执行方式，以及安全注意事项，是 Claude Code 扩展机制与上下文管理的核心一手资料。
