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
collectedAt: 2026-12-04
tags: [扩展机制, 上下文工程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Skill 把指令、资源和可选脚本打包，使 ChatGPT 与 Codex 能可靠地遵循某个工作流，基于开放的 agent skills 标准；plugins 负责通过共享的插件目录分发 skills 和 connectors。Skills 采用渐进披露：先加载名称和描述，决定使用时再读取完整 `SKILL.md`，Codex 的初始列表默认最多占模型上下文窗口的 2%（上下文窗口未知时为 8,000 字符），`skills.max_context_tokens` 上限 10,000 tokens。激活方式有显式调用（Codex 中用 `$` 或 `/skills`）和按 `description` 隐式匹配。Codex 从仓库 `.agents/skills`、用户 `$HOME/.agents/skills`、`/etc/codex/skills` 和内置 SYSTEM 位置读取 skills，可用 `$skill-creator`、`$skill-installer` 创建与安装，并用 `agents/openai.yaml` 配置元数据与 `allow_implicit_invocation`。

**保留理由**：官方对 skill 目录结构、加载位置、上下文预算和分发方式的完整说明，是扩展机制中 skills 的一手依据。

---

构建 skills

使用 agent skills 为 ChatGPT 和 Codex 扩展针对特定任务的能力。skill 把指令、资源和可选脚本打包在一起，使这两个产品都能可靠地遵循某个工作流。Skills 基于[开放的 agent skills 标准](https://agentskills.io)构建。

Skills 是可复用工作流的编写格式。插件通过 ChatGPT 与 Codex 共享的通用插件目录来分发可复用的 skills 和 connectors。插件可在网页、桌面和移动端的 ChatGPT 的 Chat 和 Work 中使用，也可在 ChatGPT 桌面应用的 Codex 中、以及通过 Codex CLI 使用。用 skills 设计工作流本身，当你想让别人安装它时，再把它打包成[插件](https://developers.openai.com/plugins/build/plugins)。

独立的 skills 可在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中使用。打包在插件中的 skills 还可在网页、桌面和移动端的 ChatGPT 的 Chat 和 Work 中使用。

在 ChatGPT 桌面应用中，打开侧边栏的 **Skills**，即可查看和浏览你各个项目中创建的 skills。

  

> 插图：Skills 选择器，显示 ChatGPT 桌面应用中可用的 skills

Skills 使用**渐进披露**来高效管理上下文。ChatGPT 和 Codex 从每个 skill 的名称和描述开始，当它们决定使用某个 skill 时，再加载完整的 `SKILL.md` 指令。

在 Codex 中，初始列表还包括每个 skill 的文件路径。默认情况下，这个列表最多使用模型上下文窗口的 2%，上下文窗口未知时为 8,000 个字符。如果安装了很多 skills，Codex 会先缩短 skill 的描述。对于大型 skill 集合，Codex 可能会在初始列表中省略一些 skills 并显示警告。

使用 [`skills.max_context_tokens`](https://learn.chatgpt.com/docs/config-file/config-reference) 设置不同的预算，上限为 10,000 tokens。

这个预算只适用于初始的 skills 列表。当 Codex 选中某个 skill 时，它仍会读取该 skill 完整的 SKILL.md 指令。

一个 skill 是一个包含 `SKILL.md` 文件以及可选脚本和引用的目录。`SKILL.md` 文件必须包含 `name` 和 `description`。

<FileTree
  class="mt-4"
  tree={[
    {
      name: "my-skill/",
      open: true,
      children: [
        {
          name: "SKILL.md",
          comment: "Required: instructions + metadata",
        },
        {
          name: "scripts/",
          comment: "Optional: executable code",
        },
        {
          name: "references/",
          comment: "Optional: documentation",
        },
        {
          name: "assets/",
          comment: "Optional: templates, resources",
        },
        {
          name: "agents/",
          open: true,
          children: [
            {
              name: "openai.yaml",
              comment: "Optional: appearance and dependencies",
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

1. **显式调用：** 在提示中直接包含该 skill。在 ChatGPT 中，输入 `@` 以选择 skill。在 Codex CLI 或 IDE 扩展中，运行 `/skills` 或输入 `$` 以提及某个 skill。
2. **隐式调用：** 当你的任务与 skill 的 `description` 匹配时，ChatGPT 或 Codex 可以选择该 skill。

由于隐式匹配依赖于 `description`，请写出范围与边界清晰的简洁描述。把关键用例和触发词放在前面，这样即使描述被缩短，宿主仍能匹配到该 skill。

## 创建一个 skill

如果你已经知道工作流，而且演示比描述更容易，就使用 [Record & Replay](https://learn.chatgpt.com/docs/extend/record-and-replay)。录制器会捕获工作流、检查各个步骤，并根据演示起草一个可复用的 skill。

如果你想改为描述这个 skill，就使用内置的创建器。在 ChatGPT Work 中，用 `@skill-creator` 调用它。在 Codex 中，这样调用：

```text
$skill-creator
```

创建器会询问这个 skill 做什么、应在何时触发，以及它应保持仅含指令还是包含脚本。默认是仅含指令。

你也可以通过创建一个包含 `SKILL.md` 文件的文件夹来手动创建 skill：

```md
---
name: skill-name
description: Explain exactly when this skill should and should not trigger.
---

Skill instructions for ChatGPT or Codex to follow.
```

Codex 会自动检测 skill 的变更。如果更新没有出现，请重启 Codex。

<a id="where-to-save-skills"></a>

## Codex 从哪里加载本地 skills

Codex 从仓库、用户、管理员和系统位置读取 skills。对于仓库，Codex 会扫描从当前工作目录一直到仓库根的每一级目录中的 `.agents/skills`。如果两个 skill 共用相同的 `name`，Codex 不会合并它们；两者都可能出现在 skill 选择器中。

| Skill 范围 | 位置 | 建议用途 |
| :---------- | :---------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `REPO`      | `$CWD/.agents/skills` <br /> 当前工作目录：你启动 Codex 的地方。                           | 如果你在某个仓库或代码环境中，团队可以提交与某个工作文件夹相关的 skills。例如只与某个微服务或某个模块相关的 skills。                              |
| `REPO`      | `$CWD/../.agents/skills` <br /> 当你在 Git 仓库内启动 Codex 时，CWD 之上的一级文件夹。         | 如果你所在的仓库有嵌套文件夹，组织可以提交与上级文件夹中某个共享区域相关的 skills。                                                                       |
| `REPO`      | `$REPO_ROOT/.agents/skills` <br /> 当你在 Git 仓库内启动 Codex 时最顶层的根文件夹。 | 如果你所在的仓库有嵌套文件夹，组织可以提交与使用该仓库的所有人相关的 skills。这些 skill 作为根 skills，可供仓库中任意子文件夹使用。 |
| `USER`      | `$HOME/.agents/skills` <br /> 提交到用户个人文件夹中的任何 skills。                         | 用于挑选与该用户相关、适用于该用户可能工作的任何仓库的 skills。                                                                                                           |
| `ADMIN`     | `/etc/codex/skills` <br /> 提交到机器或容器中某个共享系统位置中的任何 skills。 | 用于 SDK 脚本、自动化，以及提交默认的管理员 skills，供机器上的每个用户使用。                                                                                     |
| `SYSTEM`    | 由 OpenAI 随 Codex 一起捆绑。                                                                             | 包含 `skill-creator` 和 `skill-installer`。默认启用。                                                                                                                                  |

Codex 支持符号链接的 skill 文件夹，并在扫描这些位置时跟随符号链接目标。

这些位置用于编写和本地发现。当你想在单个仓库之外分发可复用的 skills，或选择把它们与 connectors 一起打包时，请使用[插件](https://developers.openai.com/plugins/build/plugins)。

## 用插件分发 skills

直接的 skill 文件夹最适合本地编写和仓库范围内的工作流。如果你想分发一个可复用的 skill、把两个或更多 skills 打包在一起，或随某个 connector 一起发布 skill，就把它们打包成[插件](https://developers.openai.com/plugins/build/plugins)。

插件可以包含一个或多个 skills。它们还可以选择把已注册的 MCP 服务器连接、捆绑的 MCP 服务器配置和展示素材打包在同一个包中。

## 安装精选 skills 供本地使用

要在你自己的本地 Codex 配置中在内置 skills 之外添加精选 skills，请使用 `$skill-installer`。例如，要安装 `$linear` skill：

```bash
$skill-installer linear
```

你也可以让安装器从其他仓库下载 skills。Codex 会自动检测新安装的 skills；如果没有出现，请重启 Codex。

把它用于本地设置和实验。要可复用地分发你自己的 skills，优先使用插件。

## 启用或禁用本地 Codex skills

在 `~/.codex/config.toml` 中使用 `[[skills.config]]` 条目，可以在不删除 skill 的情况下禁用它：

```toml
[[skills.config]]
path = "/path/to/skill/SKILL.md"
enabled = false
```

每个条目只使用一个选择器。绝对 `path` 匹配一个 `SKILL.md` 文件。`name` 匹配所有同名 skill。当多个条目匹配同一个 skill 时，最后一个匹配的条目生效。

要为当前项目关闭所有捆绑的系统 skills，请在其受信任的 `.codex/config.toml` 中加入这个设置：

```toml
[skills.bundled]
enabled = false
```

更改配置后请重启 Codex。

## 可选元数据

添加 `agents/openai.yaml`，可以在 [ChatGPT 桌面应用](https://learn.chatgpt.com/docs/app)中配置 UI 元数据、设置调用策略，并声明工具依赖，从而更顺畅地使用该 skill。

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

`allow_implicit_invocation`（默认：`true`）：当设为 `false` 时，Codex 不会根据用户提示隐式调用该 skill；显式的 `$skill` 调用仍然有效。

## 最佳实践

- 让每个 skill 专注于一项工作。
- 优先使用指令而不是脚本，除非你需要确定性的行为或外部工具。
- 用明确的输入和输出编写祈使句式的步骤。
- 用提示测试 skill 的描述，以确认触发行为正确。

更多示例见
[GitHub CI repair](https://github.com/openai/skills/tree/main/skills/.curated/gh-fix-ci)、
[PDF](https://github.com/openai/skills/tree/main/skills/.curated/pdf)、
[Linear](https://github.com/openai/skills/tree/main/skills/.curated/linear)、
[openai/skills](https://github.com/openai/skills)，以及
[agent skills 规范](https://agentskills.io/specification)。要可安装地分发，优先使用[插件](https://developers.openai.com/plugins/build/plugins)。
