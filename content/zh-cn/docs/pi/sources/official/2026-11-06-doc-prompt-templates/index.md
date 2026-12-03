---
title: "Pi 文档：提示词模板"
linkTitle: "提示词模板"
date: 2026-11-06
originalTitle: "Prompt Templates"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/prompt-templates.md"
altUrls: ["https://docs.pi.dev/latest/prompt-templates"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [扩展机制]
products: [pi]
updatedAt: "提交 96667f342a（2026-11-06）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/prompt-templates.md；文档站 docs.pi.dev/latest/prompt-templates 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：提示词模板（Prompt Templates）把 Markdown 文件变成可复用的 `/` 命令，不含可执行行为。文件名即命令名，例如 `~/.pi/agent/prompts/review.md` 对应 `/review`；frontmatter 支持 `description` 和 `argument-hint`，改动后在活动会话中运行 `/reload`。模板支持 `$1`、`$@`/`$ARGUMENTS`、`${1:-default}`、`${@:N}`、`${@:N:L}` 等参数替换，参数遵循类 shell 引号规则。模板可来自个人目录、项目目录、显式路径或 Pi 包，约定目录只加载直接子级 `.md`，项目模板需在项目信任后才成为命令；扩展会先通过 `input` 事件收到原始输入。

**保留理由**：说明模板展开与扩展 `input` 事件的先后顺序以及项目信任边界，是 Pi 提示词模板机制的一手定义。

---

提示词模板

提示词模板把 Markdown 文件变成可复用的 `/` 命令。当你想复用同一个提示词，又不想添加可执行行为或更大的一组配套指令时，就用它。

模板可以接受参数，并出现在命令补全中。Pi 可以从个人配置、项目配置、显式路径或 Pi 包中加载模板。项目配置只在授予项目信任后才加载。

## 创建模板

创建 `~/.pi/agent/prompts/review.md`：

```markdown
---
description: Review staged git changes
argument-hint: "[focus]"
---
Review the staged changes. Focus on ${1:-correctness, security, and error handling}.
```

文件名成为命令名，所以这个模板以 `/review` 可用。`description` 出现在命令补全中。如果省略，Pi 使用第一个非空行。

`argument-hint` 是可选的。必填参数用尖括号 `<...>`，可选参数用方括号 `[...]`。

在活动会话中添加或更改模板后，运行 `/reload`。

<a id="invoke-a-template"></a>

## 使用模板

在编辑器中输入模板命令：

```text
/review
/review concurrency
```

Pi 在生成的文本进入智能体之前展开模板。扩展先通过 `input` 事件收到原始输入，除非有同名扩展命令处理它。

模板支持这些替换：

| 语法 | 结果 |
|---|---|
| `$1`, `$2`, … | 一个位置参数 |
| `$@` 或 `$ARGUMENTS` | 所有参数以空格连接 |
| `${1:-default}` | 第一个参数，或默认值 |
| `${@:-default}` | 所有参数，或默认值 |
| `${@:N}` | 从位置 `N` 开始的参数 |
| `${@:N:L}` | 从位置 `N` 开始的 `L` 个参数 |

参数遵循类 shell 的引号规则，所以 `/review "API compatibility"` 提供一个包含空格的参数。引号只在参数开头才开始引用，所以 `doesn't` 这类单词里的撇号保持为文本，没有闭合匹配的引号也保持为文本。在带引号的参数内部，同一引号字符前的反斜杠会让它保持为文本，所以 `/review "the \"fast\" path"` 提供 `the "fast" path`；其他反斜杠按输入原样保留。

<a id="choose-where-it-loads"></a>

## 把它加到 Pi 里

把模板放在你的用户或项目提示词目录中。约定的提示词目录只加载直接的 `.md` 子文件。

设置和包可以选择嵌套的 Markdown 文件；包清单可以用显式路径和 glob 缩窄发现范围。这些选项见[设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md#resources)和 [Pi 包](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md)。

项目模板在授予信任后才会成为编辑器中的命令。信任一个不熟悉的项目前，先审查其内容。见[安全](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md#understand-project-trust)。

