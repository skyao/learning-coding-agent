---
title: "Workflows（Terminal UI）"
linkTitle: "Workflows"
date: 2026-12-15
originalTitle: "Workflows"
sourceUrl: "https://docs.grok.com/build/features/workflows"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Workflow 是用于在后台启动子智能体并返回单一结果的 JavaScript 模块，默认开启，运行期间会话保持空闲，完成后结果回到对话。工作流文件放在 `.grok/workflows/<name>.js` 或 `~/.grok/workflows/<name>.js`，顶部注释 frontmatter 必填 `name` 与 `description`，可选 `when_to_use` 与 `phase`；通过 `/<name>` 或 `/workflow <name>` 启动，`/workflow` 提供 list、runs、stop、resume 等命令，内置 `/deep-research`。模块默认导出异步函数，用 `host.agent(prompt, options)` 启动智能体，`--agent-budget N` 可把智能体上限设为 1 到 1,024，可在 `~/.grok/config.toml` 的 `[workflows]` 设置 `enabled = false` 关闭。运行中可在 Workflows 区或 `Ctrl+G` 任务面板查看，按 `x` 停止；停止后不可恢复，退出 Grok 会停止所有未完成运行。Rhai 工作流会转换为同目录 `.js` 并保留原文件，同名时内置工作流优先。

**保留理由**：完整说明 workflow 文件位置、frontmatter 与 JS 模块接口、命令与运行视图操作、预算上限和关闭方式，并提到 Rhai 转换和 /learn 工作流。

---
