---
title: "插件概览"
linkTitle: "插件概览"
date: 2026-12-02
originalTitle: "Plugins overview"
sourceUrl: "https://code.claude.com/docs/en/plugins/overview"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：插件是一个目录，把 skills、agents、hooks、MCP 服务器等组件打包成一个单元，由 Claude Code 一次安装、加载；清单文件位于 `.claude-plugin/plugin.json`。插件通常来自 marketplace，即带 `.claude-plugin/marketplace.json` 的目录或仓库，只是目录而非托管商店；首次启动交互式终端会话时自动添加 Anthropic 官方 marketplace。marketplace 名称分官方、社区、第三方三层，任何一层的插件都能以用户权限运行代码。安装时可选用户、项目、本地三种作用域，启用的插件在每个会话中都会把可自动调用的 skill、agent 的名称和描述放入上下文，占用 token 和上下文窗口。云端会话不加载本地设置中的插件。

**保留理由**：说明插件作为扩展机制的打包单位、marketplace 的分层与安装作用域，以及插件对上下文和权限的成本，可用于研究扩展生态的分发方式。

---

插件概览

> 了解 Claude Code 插件（plugin）是什么，什么时候需要它而不是单独的 skill 或 MCP 服务器，以及该读哪一页来安装或创建插件。

Claude Code 插件是一个由 skill、agent、hook、MCP 服务器或其他组件组成的目录，Claude Code 把它作为一个单元安装和加载。大多数插件来自 marketplace（插件集市），也就是列出插件及各自获取地址的目录。你也可以从别人给你的文件夹加载插件，或者[自己构建](https://code.claude.com/docs/en/plugins/create.md)。

> [!NOTE]
>
> 以下情况在其他页面说明：
>
> * **你使用 claude.ai 聊天或 Cowork，而非 Claude Code**：见 [claude.ai 和 Cowork 中的插件](https://claude.com/docs/plugins/overview)
> * **你构建了 MCP 服务器，想把它放进 Anthropic 的目录**：见[发布到目录](https://claude.com/docs/directory/publish)
> * **你想在 VS Code 或 JetBrains IDE 里使用 Claude Code**：那是 VS Code 扩展或 JetBrains 插件，不是 Claude Code 插件。见[在 VS Code 中使用 Claude Code](https://code.claude.com/docs/en/vs-code.md)或 [JetBrains IDE](https://code.claude.com/docs/en/jetbrains.md)

想现在就试一个插件，在 Claude Code 终端会话里运行 `/plugin`，从 **Discover** 标签页安装一个，那里列出你各 marketplace 中的插件。从这里出发：

* [安装和管理插件](https://code.claude.com/docs/en/plugins/install.md)：完整的安装步骤、作用域和其他界面
* [创建插件](https://code.claude.com/docs/en/plugins/create.md)：构建你自己的插件
* [判断你是否需要插件](#decide-whether-you-need-a-plugin)：插件是不是你想要的东西的合适工具

## 理解插件是什么

插件是一个组件目录，通常带一个清单文件。清单是位于 `.claude-plugin/plugin.json` 的 JSON 文件，给插件命名，并可以添加版本、描述和其他[元数据](https://code.claude.com/docs/en/plugins/manifest-reference.md)。组件是插件添加到 Claude Code 的内容，例如：

* [**Skills**](https://code.claude.com/docs/en/plugins/components.md#skills)：`SKILL.md` 指令，Claude 在相关时加载，你也可以把它作为命令运行
* [**Agents**](https://code.claude.com/docs/en/plugins/components.md#agents)：子智能体定义，Claude 可以把任务委派给它们
* [**Hooks**](https://code.claude.com/docs/en/plugins/components.md#hooks)：Claude Code 在生命周期某些节点运行的命令，例如每次编辑之后
* [**hooks 模块**](https://code.claude.com/docs/en/plugins/mods/overview.md)：以 JavaScript 函数编写的 hook，还能绘制面板和添加命令。带有这种模块的插件称为 mod。有些 mod [内置于 Claude Code](https://code.claude.com/docs/en/plugins/mods/overview.md#mods-built-into-claude-code)。
* [**MCP 服务器**](https://code.claude.com/docs/en/plugins/components.md#mcp-servers)：插件启用期间 Claude Code 连接的工具服务器

下图展示一个名为 `my-plugin` 的插件，它包含一个 skill、一个 agent、hooks 和一个 MCP 服务器，以及插件加载后每个文件给你带来什么。

![两列由五条直箭头连接的图。左侧是名为 my-plugin 的插件目录，包含 .claude-plugin/plugin.json 处的清单、skills/review/SKILL.md、agents/reviewer.md、hooks/hooks.json、.mcp.json 和其他组件。右侧是每个文件在你的会话中带来什么：清单设定插件名 my-plugin；skill 以 /my-plugin:review 运行；agent 文件是 Claude 可以委派给它的子智能体；hooks 文件包含在生命周期事件上运行的 hook；.mcp.json 添加一个为 Claude 提供工具的 MCP 服务器。](images/img-01-cebe46.svg)

关于插件可以包含的组件类型及各自的示例，见[插件组件](https://code.claude.com/docs/en/plugins/components.md)。想了解每部分在插件目录中的位置，可用该页的[插件浏览器](https://code.claude.com/docs/en/plugins/components.md#explore-the-plugin-directory)。

### 判断你是否需要插件

Skills、子智能体、hooks 和 MCP 服务器都可以独立工作，不需要插件。例如，你保存在 `~/.claude/skills/` 里的 skill 在这台机器的每个项目中都可用。要单独设置它们，见 [Skills](https://code.claude.com/docs/en/skills.md)、[子智能体](https://code.claude.com/docs/en/sub-agents.md)、[Hooks](https://code.claude.com/docs/en/hooks-guide.md)或 [MCP](https://code.claude.com/docs/en/mcp.md)。

当你想把多个 skills、子智能体、hooks 或 MCP 服务器打包成一个单元时，就用插件。安装一个插件，就能用一条命令得到别人搭好的配置，并从其 marketplace 获得更新。制作一个插件，可以分享你自己的配置、在许多项目中安装它，或者发布带版本的发行版。

### 启用的插件会给你的会话增加什么

启用的插件是每个会话的一部分，而不只是你使用它的那些会话。安装前有几点后果值得了解：

* **上下文与用量**：对于每个 [Claude 可以自行调用的](https://code.claude.com/docs/en/skills.md#control-who-invokes-a-skill) skill、agent 和命令，其名称和描述在每一轮都在 Claude 的上下文中，以便 Claude 知道它存在。这些 token 计入你的用量，并在[上下文窗口](https://code.claude.com/docs/en/context-window.md)中占用空间，即使在该插件什么都没运行的会话里也是如此。skill 或 agent 的全文只在使用时才加载。插件的 MCP 服务器每轮增加什么，遵循 [MCP 工具搜索](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search)。
* **进程**：插件定义的 MCP 服务器在它启用的每个会话旁边运行，它的 hooks 在各自的事件上触发。
* **权限**：插件运行什么，就以你的身份运行什么。先看[插件安全与信任](https://code.claude.com/docs/en/plugins/security.md)，了解需要先审查什么。

你可以在每个阶段检查插件的占用：

* **安装前**：在 `/plugin` 的 **Marketplaces** 标签页打开插件。Anthropic 官方 marketplace 中的插件会在那里显示 **Context cost**（上下文成本）估算。
* **安装后**：[衡量插件的成本](https://code.claude.com/docs/en/plugins/measure.md#measure-what-a-plugin-costs)说明如何解读插件的占用，**Installed** 标签页的 **Not used recently**（最近未使用）分组列出可以关掉的插件。
* **不卸载而停用**：用 `/plugin` 禁用插件，或在 shell 里运行 `claude plugin disable`。见[管理已安装的插件](https://code.claude.com/docs/en/plugins/install.md#manage-installed-plugins)。

## 从 marketplace 获取插件

Marketplace 是一个仓库或目录，其中 `.claude-plugin/marketplace.json` 文件列出插件及各自的获取地址。它是目录，不是托管商店。你添加一次 marketplace，之后按名称从它安装插件，例如 `commit-commands@claude-plugins-official`。

> [!NOTE]
>
> 插件 marketplace 不是 [Claude Marketplace](https://claude.com/marketplace)。Claude Marketplace 是 claude.com/marketplace 上的网站，你在那里浏览插件、连接器、合作方产品和服务合作伙伴。它不是用 `/plugin marketplace add` 添加的那种 marketplace。

Claude Code 在你首次启动交互式终端会话时添加 Anthropic 的官方 marketplace，除非有[管理策略](https://code.claude.com/docs/en/plugins/org.md#allow-the-official-marketplace-and-your-own)阻止。Claude Code 不会自行添加 Anthropic 的社区 marketplace。要区分 Anthropic 的各个 marketplace，请读 [Anthropic 的 marketplace](https://code.claude.com/docs/en/plugins/anthropic-marketplaces.md)。想看看官方 marketplace 列出什么，在会话中打开 `/plugin` 的 **Discover** 标签页，或浏览 [Claude Marketplace](https://claude.com/marketplace/plugins)。

下图展示从 marketplace 到你的会话的路径。marketplace 列出一个插件，你安装该插件，Claude Code 加载它的组件。

![marketplace 路径图，三个框从左到右。一个 marketplace（插件目录）列出一个插件。该插件是一个作为单元安装的目录，包含 skills、agents、hooks、MCP 服务器和其他组件。你把插件安装到 Claude Code，后者加载它的组件。](images/img-02-dec031.svg)

[安装和管理插件](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin)给出在你运行 Claude Code 的各个地方的安装步骤。开发插件期间，可用 `--plugin-dir` 直接从它的文件夹加载，见[不用 marketplace 开发](https://code.claude.com/docs/en/plugins/create.md#develop-without-a-marketplace)。

### 让已安装的插件在你的会话中可用

在你安装的插件给你一个可运行的 skill 之前，它必须出现在以下每一层：

* **设置**：你的设置列出已添加的 marketplace 和已启用的插件。
* **磁盘**：`~/.claude/plugins/` 保存 Claude Code 已获取和安装的内容。
* **会话**：插件在启动时加载，或在[重新加载插件](https://code.claude.com/docs/en/plugins/loading.md#check-which-stage-a-plugin-reached)时加载。

各层的规则，包括哪个设置文件优先、文件在磁盘上的位置，见[插件加载参考](https://code.claude.com/docs/en/plugins/loading.md)。

## 区分 Anthropic 的 marketplace 与第三方 marketplace

marketplace 的名称把它归入三个层级之一。对于源自 `github.com/anthropics/` 仓库的 marketplace，Claude Code 接受官方名称和社区名称：

* **官方**：使用 Anthropic [官方 marketplace 名称](https://code.claude.com/docs/en/plugins/security.md#official-marketplace-names)之一的 marketplace，包括 `claude-plugins-official` 和 `claude-code-plugins`。
* **社区**：使用 Anthropic 社区名称之一的 marketplace，例如 `claude-community`。[按名称识别 Anthropic 的 marketplace](https://code.claude.com/docs/en/plugins/security.md#marketplace-tiers)列出了它们。
* **第三方**：其他所有 marketplace。你的同事或组织发布的 marketplace 属于第三方。

无论哪个层级，你安装的插件都能以你的用户权限运行代码。安装前如何审查插件，见[插件安全与信任](https://code.claude.com/docs/en/plugins/security.md)。

通过[管理设置](https://code.claude.com/docs/en/settings.md#settings-files)，组织可以把 marketplace 加入允许列表或阻止、强制安装插件，并关闭仅会话加载。这些控制项见[为组织管理插件](https://code.claude.com/docs/en/plugins/org.md)。

## 理解安装作用域

安装插件时你要选一个作用域，作用域决定插件为谁启用：

* **用户作用域**：在这台计算机的每个项目中为你启用
* **项目作用域**：通过提交的 `.claude/settings.json`，为在这个仓库中工作的所有人启用。每位协作者仍需[在自己的机器上安装](https://code.claude.com/docs/en/plugins/loading.md#enabled-in-project-settings-but-not-installed)
* **本地作用域**：仅在这个仓库中为你启用

你在终端、桌面应用的本地会话或 VS Code 扩展中以用户作用域安装的插件，在这台计算机上的另外两处也可用，因为三者读取相同的设置文件。如何选择，见[选择安装作用域](https://code.claude.com/docs/en/plugins/install.md#choose-an-install-scope)。

云会话（包括 claude.ai/code 上的浏览器会话）不会加载你本地设置中的插件。终端、VS Code 和桌面应用的安装步骤，以及云会话加载什么，见[安装插件](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin)。

> [!NOTE]
>
> 同样的插件格式也能安装到 claude.ai 和 Cowork，那里加载的是另一组组件。关于这些界面，见 claude.com 上的 [claude.ai 和 Cowork 中的插件](https://claude.com/docs/plugins/overview)及其[组件支持表](https://claude.com/docs/plugins/platform-support#compare-component-support-by-app)。

## 下一步

多数人从安装 Anthropic 官方 marketplace 中的一个插件开始，Claude Code 会在你首次启动交互式终端会话时添加它。在终端会话中运行 `/plugin` 即可浏览，或按[安装和管理插件](https://code.claude.com/docs/en/plugins/install.md)操作，该页也涵盖桌面应用和 VS Code。想在打开 Claude Code 之前看看那个 marketplace 里有什么，可浏览网页上的 [Claude Marketplace](https://claude.com/marketplace/plugins)。

想自己构建，[创建插件](https://code.claude.com/docs/en/plugins/create.md)从空目录开始，到做出一个可用的插件结束。

安装或构建插件之后，以下页面说明接下来做什么：

* **分享你构建的东西**：[发布和分发插件](https://code.claude.com/docs/en/plugins/publish.md)，通过你自己的 marketplace 或 [Anthropic 的目录](https://code.claude.com/docs/en/plugins/publish.md#submit-to-anthropics-directory)
* **检查它是否可用、是否被使用**：[用评测测试插件](https://code.claude.com/docs/en/plugin-evals.md)和[衡量插件的成本与用量](https://code.claude.com/docs/en/plugins/measure.md)
* **运营 marketplace**：[创建 marketplace](https://code.claude.com/docs/en/plugins/create-marketplace.md)，然后[托管和维护 marketplace](https://code.claude.com/docs/en/plugins/host-marketplace.md)
* **为组织制定插件策略**：[为组织管理插件](https://code.claude.com/docs/en/plugins/org.md)
* **解决问题**：[插件故障排查](https://code.claude.com/docs/en/plugins/troubleshooting.md)
