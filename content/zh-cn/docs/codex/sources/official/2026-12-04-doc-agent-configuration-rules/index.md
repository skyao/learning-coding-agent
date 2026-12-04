---
title: "Codex 文档：规则"
linkTitle: "命令规则"
date: 2026-12-04
originalTitle: "Rules"
sourceUrl: "https://learn.chatgpt.com/docs/agent-configuration/rules"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全, 扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Rules 用来控制 Codex 可以在沙箱之外运行哪些命令，页面标注该功能为实验性且可能变化。在配置层的 `rules/` 目录下创建 `.rules` 文件（如 `~/.codex/rules/default.rules`），用 `prefix_rule()` 定义 `pattern`、`decision`（`allow`、`prompt`、`forbidden`）、`justification` 以及 `match`、`not_match` 内联测试；多条规则匹配时取最严格的决定（`forbidden` > `prompt` > `allow`）。对 `bash -lc` 等 shell 包装命令，仅由普通词和 `&&`、`||`、`;`、`|` 组成时会用 tree-sitter 拆成单条命令分别判定，含重定向、替换、环境变量等时整体按一条调用处理。可用 `codex execpolicy check` 测试，规则文件使用 Starlark 语法。

**保留理由**：命令级白名单与拦截规则的格式、决策优先级和 shell 包装命令处理方式的完整官方参考。
