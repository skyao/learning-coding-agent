---
title: "智能体技能（Agent skills）"
linkTitle: "技能（Skills）"
date: 2026-12-14
originalTitle: "Agent skills"
sourceUrl: "https://antigravity.google/docs/skills/"
altUrls: ["https://antigravity.google/docs/skills.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：技能是遵循开放标准的文件夹，包含带 YAML frontmatter 的 `SKILL.md` 以及可选的 references、scripts、examples 和 resources。智能体每轮只看到技能名称和描述，判断相关后再读取完整说明并执行，形成渐进式披露。Antigravity 限制单次读取 800 行或 45 KiB（46,080 字节）、预加载正文 24 KB（24,000 字节），所有启用的用户技能与自定义子智能体、工作流、MCP 工具共享 20,000 token 预算，超出时优先驱逐最大项。技能默认位于 `.agents/skills`，兼容 `.agent/skills`，并分别说明各产品表面的加载位置、`disable-slash-command` 字段和 CLI `/skills reload` 行为。

**保留理由**：给出 `SKILL.md` 字段与渐进披露流程、具体读取/预加载/共享 token 预算上限及驱逐规则，并列出各产品表面的技能目录与清单发现机制。

---
