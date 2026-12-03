---
title: "Pi 文档：Skills"
linkTitle: "Skills"
date: 2026-09-22
originalTitle: "Skills"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md"
altUrls: ["https://docs.pi.dev/latest/skills"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [扩展机制]
products: [pi]
updatedAt: "提交 25cc5c7bf4（2026-09-22）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/skills.md；文档站 docs.pi.dev/latest/skills 由此生成。相对链接改为 GitHub 绝对地址；多个一级标题降为二级，其余标题相应降级。原文存为 original.md。已翻译。

**内容摘要**：文档说明 Pi 实现 Agent Skills 规范：启动时只把每个 skill 的名称、描述和路径加入系统提示词，匹配任务时模型才读取 `SKILL.md`。skill 是含 `SKILL.md` 的目录，可带 scripts、references、assets；`/skill:name` 可强制加载，`disable-model-invocation: true` 使其只能显式调用。Pi 也支持 `~/.agents/skills/` 和 `.agents/skills/`；名称最多 64 字符、描述最多 1024 字符，重名时保留先发现的并给警告；编辑后用 `/reload`。文档提醒项目 skill 可让模型运行脚本，先审查再授予项目信任。

**保留理由**：记录 Pi 的 skill 加载机制和与 Agent Skills 规范的兼容范围，是 Pi 与 Claude Code 等产品 skill 对比的一手依据。

---

技能

技能（Skills）为 Pi 提供针对某类工作的专门指令和支持文件。Pi 以名称和描述公布每个可用技能，然后只在任务需要时才加载其完整指令。

当工作流需要比提示词模板更多上下文，但不需要新的可执行集成点时，使用技能。技能可以随指令一起打包脚本、参考资料和资源。

Pi 实现 [Agent Skills 规范](https://agentskills.io/specification)。大多数无效字段产生警告，而不是阻止启动。

## 创建一个技能

技能是一个包含 `SKILL.md` 的目录：

```text
pdf-tools/
├── SKILL.md
├── scripts/
│   └── extract.sh
├── references/
│   └── formats.md
└── assets/
    └── template.json
```

`SKILL.md` 以 frontmatter 开头，后面是直接指令：

```markdown
---
name: pdf-tools
description: Extract text and tables from PDF files. Use when reading, converting, or inspecting PDFs.
---

# PDF tools

Read `references/formats.md` before converting a document. Run scripts relative to this skill directory.
```

描述决定模型何时考虑加载该技能。既要说明技能做什么，也要说明何时适用。避免「帮助处理 PDF」这类描述，它们没有提供足够的路由信息。

引用打包文件时，使用相对于技能目录的路径。Pi 会告诉模型技能所在的位置，以便解析这些路径。

## 理解技能如何加载

启动时，Pi 扫描配置的技能位置，并把每个技能的名称、描述和路径加入系统提示词。它不会加入完整指令。

当任务匹配时，模型读取 `SKILL.md` 并遵循其指令。这让详细的指导在需要之前不进入上下文。模型可能未能加载相关技能，所以需要强制加载时使用 `/skill:name`。

`/skill:name` 后面的参数作为用户请求追加到已加载的指令中：

```text
/skill:pdf-tools extract report.pdf
```

当技能只应通过其显式命令可用时，在 frontmatter 中设置 `disable-model-invocation: true`。`enableSkillCommands` [设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md)控制技能命令是否出现在交互式命令发现中；手动输入的 `/skill:name` 命令仍然有效。

<a id="choose-where-it-loads"></a>

## 把它加到 Pi

把技能放在用户或项目技能目录中。包含 `SKILL.md` 的目录会被递归发现。

Pi 也支持 Agent Skills 的位置 `~/.agents/skills/` 和 `.agents/skills/`。项目 `.agents/skills/` 目录从工作目录向上经过其祖先目录被发现，存在仓库根时止于仓库根。

Pi 接受一些独立的 Markdown 技能，但包含 `SKILL.md` 的目录是可移植形式，应优先使用。其他位置见[设置](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/settings.md#resources)和 [Pi 包](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md)。

项目技能可以指示模型运行脚本或修改文件。在授予项目信任之前，审查不熟悉的技能及其支持文件。

## 编写可移植的 frontmatter

Agent Skills 规范定义这些字段：

| 字段 | 用途 |
|---|---|
| `name` | 命令名和显示名 |
| `description` | 展示给模型的路由描述 |
| `license` | 许可证名称或随附的许可证文件 |
| `compatibility` | 环境要求 |
| `metadata` | 附加的键值元数据 |
| `allowed-tools` | 实验性的预批准工具列表 |
| `disable-model-invocation` | 从模型的自动选择中隐藏该技能 |

名称使用小写字母、数字和连字符，不得有开头、结尾或连续的连字符。名称最多 64 个字符；描述最多 1024 个。

当声明的名称与父目录不同时，Pi 既不要求一致，也不发出警告。其他 Agent Skills 实现可能强制该要求，所以名称匹配仍是可移植的选择。

格式错误的 `SKILL.md` 文件和声明了但没有描述的技能不会被加载。名称冲突保留先发现的技能，并产生一个警告。

## 验证并分享技能

从技能可被发现的位置运行 Pi，然后检查启动诊断和 `/skill:name` 命令。在活动会话中编辑技能后运行 `/reload`。

使用 [Pi 包](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md)通过 npm 或 git 分发一个或多个技能。把环境设置放在技能内部，并在包中声明任何所需的运行时依赖。

示例见 [Anthropic 技能集](https://github.com/anthropics/skills)和 [Pi 技能集](https://github.com/badlogic/pi-skills)。
