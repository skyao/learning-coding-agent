---
title: "Codex 文档：构建 skills"
linkTitle: "构建 Skills"
date: 2026-12-04
originalTitle: "Build skills"
sourceUrl: "https://learn.chatgpt.com/docs/build-skills"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增 Codex CLI 0.176.0 起初始 skill 列表默认省略 description 的说明（可设 omit_skill_descriptions = false），补充初始列表上下文预算（默认模型窗口 2% 或 8,000 字符，可用 skills.max_context_tokens 调至最多 10,000 tokens），另有 ChatGPT Work 改为 ChatGPT 等措辞更新；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面补充独立的 skills 可在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中使用，打包在 plugins 中的 skills 还可在网页、桌面和移动端 ChatGPT 使用。Skills 采用渐进披露；从 Codex CLI 0.176.0 起，默认不在模型的初始技能列表中包含技能描述，而 0.175.0 的初始列表包含名称、位置和描述；如需恢复描述，可在 `~/.codex/config.toml` 的 `[features]` 下设置 `omit_skill_descriptions = false` 并重启 Codex。初始技能列表默认最多使用模型上下文窗口的 2%（上下文窗口未知时为 8,000 字符），可通过 `skills.max_context_tokens` 设置最高 10,000 token 的自定义上限；超限时先缩短描述，再省略部分技能并给出警告，该限制不适用于选中后读取的 `SKILL.md` 指令。其他既有内容仍包括显式与隐式激活、skill 目录结构、加载位置、创建与安装方式，以及 `agents/openai.yaml` 元数据和 `allow_implicit_invocation` 配置。

**保留理由**：补充了 Codex CLI 0.176.0 技能初始列表默认省略描述、恢复配置和上下文预算的官方变化说明。

---

构建 skills

使用智能体 skills（agent skills）为 ChatGPT 和 Codex 扩展特定任务的能力。一个 skill 打包了指令、资源和可选脚本，让两个产品中的任意一个都能可靠地遵循某个工作流。Skills 建立在[开放智能体 skills 标准（open agent skills standard）](https://agentskills.io)之上。

Skills 是可复用工作流的编写格式。插件（plugins）通过 ChatGPT 和 Codex 共享的通用插件目录来分发可复用的 skills 和连接器（connectors）。Plugins 可在网页端、桌面端和移动端的 ChatGPT 中使用，也可在 ChatGPT 桌面应用中的 Codex 以及通过 Codex CLI 使用。用 skills 设计工作流本身，当你希望其他人安装它时，再把它打包成[插件](https://developers.openai.com/plugins/build/plugins)。

独立的 skills 可在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中使用。打包在 plugins 中的 skills 也可以在网页端、桌面端和移动端的 ChatGPT 中使用。

在 ChatGPT 桌面应用中，打开侧边栏中的 **Skills** 来查看和探索你在各个项目中创建的 skills。

> 插图：ChatGPT 桌面应用中的 skills 选择器，显示可用的 skills

Skills 使用**渐进披露（progressive disclosure）**。ChatGPT 和 Codex 从可用 skills 列表开始，在选择某个 skill 时再读取完整的 `SKILL.md` 指令。

  从 0.176.0 版本开始，Codex CLI 默认在模型的初始技能列表中省略 skill 描述。[更多详情](#skill-descriptions-in-codex-cli)

一个 skill 是一个目录，包含一个 `SKILL.md` 文件以及可选的脚本和参考材料。`SKILL.md` 文件必须包含 `name` 和 `description`。

<FileTree
  class="mt-4"
  tree={[
    {
      name: "my-skill/",
      open: true,
      children: [
        {
          name: "SKILL.md",
          comment: "必需：指令 + 元数据",
        },
        {
          name: "scripts/",
          comment: "可选：可执行代码",
        },
        {
          name: "references/",
          comment: "可选：文档",
        },
        {
          name: "assets/",
          comment: "可选：模板、资源",
        },
        {
          name: "agents/",
          open: true,
          children: [
            {
              name: "openai.yaml",
              comment: "可选：外观与依赖",
            },
          ],
        },
      ],
    },

]}
/>

<a id="how-codex-uses-skills"></a>

## ChatGPT 和 Codex 如何使用 skills

ChatGPT 和 Codex 可以通过两种方式激活 skills：

1. **显式调用（Explicit invocation）：** 直接在提示词中包含该 skill。在 ChatGPT 中，输入 `@` 选择 skill。在 Codex CLI 或 IDE 扩展中，运行 `/skills` 或输入 `$` 来提及 skill。
2. **隐式调用（Implicit invocation）：** 默认情况下，当 skill 的 `name` 与你的任务匹配时，模型可以选择该 skill。

### Codex CLI 中的 skill 描述

Codex CLI 0.175.0 默认在模型的初始列表中包含每个 skill 的名称、位置和描述。从 0.176.0 开始，默认列表只包含名称和位置。这样做的目的是保持初始提示词简短，并防止不相关的描述触发某个 skill。

如果任务只出现在 skill 的描述中，请显式提及该 skill，或者给它一个能描述该任务的名称。例如，如果 `release` 用于撰写发布说明，就把它重命名为 `write-release-notes`。

让必需的 `description` 保持简洁。说明何时使用该 skill、何时跳过它。如果 skill 没有简短描述，CLI 的 skill 选择器会显示这段文字。

如果要在初始列表中重新包含描述，请在 `~/.codex/config.toml` 的 `[features]` 下设置 `omit_skill_descriptions = false`，然后重启 Codex。

### 初始 skill 列表的上下文预算

默认情况下，Codex 为所有 skill 名称和位置合计最多使用模型上下文窗口的 2%。如果包含描述，描述也计入同一限制。如果上下文窗口大小未知，限制为 8,000 个字符。要设置最高 10,000 token 的自定义限制，请使用 [`skills.max_context_tokens`](https://learn.chatgpt.com/docs/config-file/config-reference)。

如果列表超出限制，Codex 会先缩短所有描述。如果列表仍然放不下，Codex 会省略一些 skills 并显示警告。该限制不适用于 Codex 在选择某个 skill 后读取的 `SKILL.md` 指令。

## 创建 skill

如果你已经熟悉某个工作流，而且演示比描述更容易，请使用[录制并回放（Record & Replay）](https://learn.chatgpt.com/docs/extend/record-and-replay)。录制器会捕获工作流，检查各个步骤，并根据演示起草一个可复用的 skill。

如果你更想用描述的方式创建 skill，请使用内置创建器。在 ChatGPT 中，用 `@skill-creator` 调用它。在 Codex 中，按如下方式调用：

```text
$skill-creator
```

创建器会询问该 skill 做什么、何时触发，以及它应仅包含指令还是包含脚本。默认仅包含指令。

你也可以手动创建 skill：创建一个包含 `SKILL.md` 文件的文件夹：

```md
---
name: skill-name
description: Explain exactly when this skill should and should not trigger.
---

Skill instructions for ChatGPT or Codex to follow.
```

Codex 会自动检测 skill 变更。如果更新没有出现，请重启 Codex。

<a id="where-to-save-skills"></a>

## Codex 从哪里加载本地 skills

Codex 从仓库、用户、管理员和系统位置读取 skills。对于仓库，Codex 会扫描从当前工作目录一直到仓库根目录的每一级目录中的 `.agents/skills`。如果两个 skills 共享相同的 `name`，Codex 不会合并它们；两者都可以出现在 skill 选择器中。

| skill 范围 | 位置 | 建议用途 |
| :---------- | :-------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `REPO`      | `$CWD/.agents/skills` <br /> 当前工作目录：启动 Codex 的位置。                           | 如果你在仓库或代码环境中，团队可以提交与某个工作文件夹相关的 skills。例如，仅与某个微服务或某个模块相关的 skills。                              |
| `REPO`      | `$CWD/../.agents/skills` <br /> 在 Git 仓库内启动 Codex 时，CWD 的上一级文件夹。         | 如果你所在的仓库有嵌套文件夹，组织可以提交父文件夹中与共享区域相关的 skills。                                                                       |
| `REPO`      | `$REPO_ROOT/.agents/skills` <br /> 在 Git 仓库内启动 Codex 时的最顶层根文件夹。 | 如果你所在的仓库有嵌套文件夹，组织可以提交与所有使用该仓库的人相关的 skills。这些作为根 skills，可供仓库中的任何子文件夹使用。 |
| `USER`      | `$HOME/.agents/skills` <br /> 签入用户个人文件夹的任何 skills。                         | 用于整理与某个用户相关、适用于该用户可能工作的任何仓库的 skills。                                                                                                           |
| `ADMIN`     | `/etc/codex/skills` <br /> 签入机器或容器中共享的系统位置的任何 skills。 | 用于 SDK 脚本、自动化，以及签入可供机器上每个用户使用的默认管理员 skills。                                                                                     |
| `SYSTEM`    | 由 OpenAI 随 Codex 捆绑提供。                                                                             | 包括 `skill-creator` 和 `skill-installer`。默认启用。                                                                                                                                  |

Codex 支持符号链接的 skill 文件夹，并在扫描这些位置时跟随符号链接目标。

这些位置用于编写和本地发现。当你希望把可复用的 skills 分发到单个仓库之外，或者选择把它们与 connectors 打包在一起时，请使用[插件](https://developers.openai.com/plugins/build/plugins)。

## 用插件分发 skills

直接的 skill 文件夹最适合本地编写和仓库范围内的工作流。如果你想分发可复用的 skill、把两个或更多 skills 打包在一起，或者让 skill 与 connector 一同发布，请把它们打包成[插件](https://developers.openai.com/plugins/build/plugins)。

插件可以包含一个或多个 skills。它们还可以选择在单个包中捆绑已注册的 MCP 服务器连接、捆绑的 MCP 服务器配置以及展示资源。

## 安装精选 skills 以供本地使用

如果要为你的本地 Codex 环境添加内置之外的精选 skills，请使用 `$skill-installer`。例如，安装 `$linear` skill：

```bash
$skill-installer linear
```

你也可以让安装器从其他仓库下载 skills。Codex 会自动检测新安装的 skills；如果某个 skill 没有出现，请重启 Codex。

这适用于本地设置和试验。对于你自己 skills 的可复用分发，优先使用插件。

## 启用或禁用本地 Codex skills

在 `~/.codex/config.toml` 中使用 `[[skills.config]]` 条目，可以在不删除 skill 的情况下禁用它：

```toml
[[skills.config]]
path = "/path/to/skill/SKILL.md"
enabled = false
```

每个条目只使用一个选择器。绝对 `path` 匹配一个 `SKILL.md` 文件。`name` 匹配所有使用该名称的 skills。当多个条目匹配同一个 skill 时，最后一个匹配的条目生效。

要关闭当前项目的所有捆绑系统 skills，请把以下设置添加到其受信任的 `.codex/config.toml`：

```toml
[skills.bundled]
enabled = false
```

更改配置后请重启 Codex。

## 可选元数据

添加 `agents/openai.yaml`，在 [ChatGPT 桌面应用](https://learn.chatgpt.com/docs/app)中配置 UI 元数据、设置调用策略，并声明工具依赖，让使用该 skill 的体验更加顺畅。

```yaml
interface:
  display_name: "Optional user-facing name"
  short_description: "Optional user-facing description"
  icon_small: "./assets/small-logo.svg"
  icon_large: "./assets/large-logo.png"
  brand_color: "#3B82F6"
  default_prompt: "Optional surrounding prompt to use the skill with"

policy:
  allow_implicit_invocation: false

dependencies:
  tools:
    - type: "mcp"
      value: "openaiDeveloperDocs"
      description: "OpenAI Docs MCP server"
      transport: "streamable_http"
      url: "https://developers.openai.com/mcp"
```

`allow_implicit_invocation`（默认：`true`）：当其为 `false` 时，Codex 不会根据用户提示词隐式调用该 skill；显式的 `$skill` 调用仍然有效。

## 最佳实践

- 让每个 skill 专注于一项工作。
- 优先使用指令而不是脚本，除非你需要确定性的行为或外部工具。
- 编写带有明确输入和输出的祈使式步骤。
- 测试应该选择该 skill 的提示词，以及应该跳过它的类似提示词。

更多示例请见 [GitHub CI 修复](https://github.com/openai/skills/tree/main/skills/.curated/gh-fix-ci)、[PDF](https://github.com/openai/skills/tree/main/skills/.curated/pdf)、[Linear](https://github.com/openai/skills/tree/main/skills/.curated/linear)、[openai/skills](https://github.com/openai/skills)，以及 [agent skills 规范](https://agentskills.io/specification)。对于可安装的分发方式，优先使用[插件](https://developers.openai.com/plugins/build/plugins)。
