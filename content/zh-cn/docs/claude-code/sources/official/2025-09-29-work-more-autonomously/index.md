---
title: "让 Claude Code 更自主地工作"
linkTitle: "更自主的 Claude Code"
date: 2025-09-29
originalTitle: "Enabling Claude Code to work more autonomously"
sourceUrl: "https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [功能更新, 多智能体, 扩展机制, 产品形态]
products: [claude-code]
updatedAt: "2026-10-15"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。原文存为 original.md。已翻译。

**内容摘要**：随 Sonnet 4.5 发布，Claude Code 获得三项升级：beta 版原生 VS Code 扩展（侧边栏面板和行内 diff）、2.0 版终端界面（状态可见性改进、Ctrl+r 搜索提示历史）、用于自主运行的 checkpoint。checkpoint 在每次修改前自动保存代码状态，按两次 Esc 或使用 /rewind 回退，可选择恢复代码、对话或两者；只覆盖 Claude 的编辑，不含用户编辑和 bash 命令。Claude Code SDK 更名为 Claude Agent SDK，开放与 Claude Code 相同的核心工具、上下文管理系统和权限框架，并新增对 subagent 和 hooks 的支持。subagent 用于并行开发，hooks 在特定节点触发动作，后台任务让开发服务器等长时进程不阻塞主流程。Sonnet 4.5 成为 Claude Code 默认模型。

**保留理由**：记录 checkpoint、subagent、hooks、后台任务这些自主运行机制首次集中发布时的设计边界（如 checkpoint 不覆盖 bash 命令），以及 SDK 更名。

---

让 Claude Code 更自主地工作

我们为 [Claude Code](https://claude.com/product/claude-code) 带来几项升级：原生 VS Code 扩展、2.0 版终端界面，以及用于自主运行的 checkpoint。在 [Sonnet 4.5](https://www.anthropic.com/news/claude-sonnet-4-5) 的驱动下，Claude Code 现在能在终端和 IDE 中处理更长、更复杂的开发任务。

### Claude Code 出现在更多界面

#### VS Code 扩展

我们推出 beta 版[原生 VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)，把 Claude Code 直接带入 IDE。你现在可以通过带行内 diff 的专用侧边栏面板实时查看 Claude 的改动。对于更喜欢在 IDE 而非终端中工作的用户，这个扩展提供了更丰富、更图形化的 Claude Code 体验。

[视频：YouTube 视频](https://www.youtube.com/watch?v=IpFG_K-1xog)

#### 增强的终端体验

我们还更新了 Claude Code 的终端界面。新版界面改进了状态可见性，并支持搜索提示历史（Ctrl+r），让你更容易复用或修改之前的提示词。

![新版 Claude Code 终端界面的截图](images/img-02-aa5ba8.webp)

#### Claude Agent SDK

对于希望打造自定义 agent 体验的团队，Claude Agent SDK（原 Claude Code SDK）提供与驱动 Claude Code 相同的核心工具、上下文管理系统和权限框架。我们还发布了 SDK 对 subagent 和 hooks 的支持，使其在针对具体工作流构建 agent 时更可定制。

开发者[已经在用 SDK 构建 agent](https://anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)，覆盖广泛的用例，包括财务合规 agent、网络安全 agent 和代码调试 agent。

[视频：YouTube 视频](https://www.youtube.com/watch?v=OZ-aLrJ0oVg)

### 放心执行长时间运行的任务

随着 Claude Code 承担越来越复杂的任务，我们推出 checkpoint 功能，帮助你放心地把任务委托给 Claude Code，同时保持控制。结合近期发布的功能，Claude Code 现在更有能力处理复杂的任务。

#### Checkpoint

复杂的开发往往涉及探索和迭代。我们新的 checkpoint 系统会在每次修改前自动保存代码状态，你可以连按两次 Esc 或使用 /rewind 命令，立刻回到之前的版本。有了 checkpoint，你就可以放心去处理更宏大、更大规模的任务，因为随时都能回到先前的代码状态。

回退到某个 checkpoint 时，你可以选择把代码、对话或两者恢复到先前的状态。checkpoint 只适用于 Claude 的编辑，不适用于用户的编辑和 bash 命令，我们建议把它与版本控制配合使用。

#### Subagent、hooks 和后台任务

checkpoint 与 Claude Code 支撑自主工作的最新功能结合使用时尤其有用：

- **Subagent** 把专门任务委派出去——例如在主 agent 构建前端时启动一个后端 API——从而实现并行开发的工作流
- **Hooks** 在特定节点自动触发动作，例如在代码改动后运行测试套件，或在提交前运行 lint
- **后台任务**让开发服务器这类长时间运行的进程保持活跃，同时不阻塞 Claude Code 推进其他工作

这些能力合在一起，让你可以放心地把大范围重构、功能探索这类大型任务委托给 Claude Code。

### 开始使用

这些更新现已面向 Claude Code 用户提供。

- **Claude Sonnet 4.5** 是 Claude Code 新的默认模型。运行 /model 切换模型
- **VS Code 扩展**（beta）**：**从 [VS Code 扩展市场](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)下载即可开始使用
- **终端更新**，包括视觉刷新和 checkpoint，面向所有 Claude Code 用户提供——更新本地安装即可
- **Claude Agent SDK：**[见文档](https://docs.claude.com/en/api/agent-sdk/overview)开始使用
