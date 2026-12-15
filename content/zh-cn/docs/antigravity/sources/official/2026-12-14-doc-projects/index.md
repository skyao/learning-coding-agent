---
title: "项目（Projects）"
linkTitle: "项目"
date: 2026-12-14
originalTitle: "Projects"
sourceUrl: "https://antigravity.google/docs/projects/"
altUrls: ["https://antigravity.google/docs/projects.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [产品形态, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：项目用于组织多文件夹工作区配置、隔离的智能体设置和对话历史，在 Remote Agents 中则以外部 Resources 代替本地文件夹并支持 `/env-setup`。项目可包含一个或多个本地文件夹或 Git 检出，在 Antigravity App 中新建对话时可选 Local 模式或创建独立 Git worktree 的 New worktree 模式，Knowledge Work 布局（`v2.30.0+`）下不显示 worktree 选择器。项目拥有独立的设置和权限，创建时以 Inherit Global 开始，`v2.39.0+` 的 Request Review 预设让终端命令在沙箱内不提示、沙箱外需批准。CLI 默认在 `default-cli-project` 运行，支持 `--project`、`--new-project`、`/resume` 以及用 `/fork <project_id>` 把对话复制到另一项目。

**保留理由**：说明项目模型与旧 Workspace 模型在目录范围、设置与权限隔离上的差异，并给出本地与新 worktree 选择、预设版本差异和 CLI 项目相关命令。

---

项目（Projects）

适用于：Antigravity App、Antigravity CLI、Web

项目用于在 Antigravity 各界面之间组织多文件夹工作区配置、隔离的 agent 设置和对话历史。

远程智能体（Remote Agents）

在远程智能体中，项目附加外部**资源（Resources）**（GitHub 仓库、Google Drive 文件和上传的文件）而不是本地文件夹，并支持通过 `/env-setup` 进行可重复的环境设置。[了解更多](https://antigravity.google/docs/remote-agents#projects-and-resources)。

## Antigravity App

### 什么是项目？

**项目（project）** 是一组定义 agent 环境和范围的文件夹配置。项目不必强迫 agent 在单个文件夹中操作，而是可以配合一个或多个文件夹（例如前端和后端代码仓库），为 agent 提供代码库所需的全部上下文。所有项目都有各自隔离的 agent 设置，让你可以独立定制每个项目的安全设置。

### 关键区别：工作区 vs. 项目

| 功能 | 原模型（工作区） | 新模型（项目） |
| --- | --- | --- |
| **组织范围** | 与单个本地代码仓库紧密耦合。 | 项目是 agent 应使用的全部上下文和文件夹的配置。 |
| **目录边界** | agent 严格限制在一种文件夹结构中。 | 单个项目可以同时跨越**多个文件夹**。 |
| **设置隔离** | 设置从机器全局继承。 | 项目拥有自己的设置。项目中的 agent 使用项目的设置。 |
| **权限** | 宽泛的全局权限。 | 继承全局权限。项目可以在全局权限之外拥有自己的权限。 |
| **定制** | 技能（skills）/MCP 按全局或按工作区管理。 | 可复用的技能、MCP 和钩子（hooks）按全局管理。 |

### 核心项目概念

#### 文件夹

项目由**文件夹**组成，文件夹定义了 agent 允许访问的目录和代码仓库：

*   **本地文件夹**：未配置 Git 的文件夹。
*   **本地 Git 检出**：作为 Git 仓库检出的文件夹。

要创建文件夹和 Git 工作树位于远程 Linux 机器上的项目，点击**项目**旁的 **+** 并选择 **SSH 主机…（SSH Host…）**（见[通过 SSH 连接](https://antigravity.google/docs/ssh)）。

#### Worktree 选择（本地 vs. 新 worktree）

在项目中开始新对话时，你通过 worktree 选择器选择 agent 与文件夹交互的方式：

*   **本地模式（Local mode）**：agent 直接在你的活动本地文件夹或 Git 检出中工作。最适合在当前工作文件夹中进行快速、交互式编辑。
*   **新 worktree 模式（New worktree mode）**：为该对话创建一个新的 Git 工作树。最适合复杂任务，保持你当前的工作文件夹不被触碰，并防止并行子智能体发生冲突。

在**知识工作（Knowledge Work）** [界面布局](https://antigravity.google/docs/settings#interface-layout)（`v2.30.0+`）中，新对话直接在项目的文件夹中运行，不显示 worktree 选择器。

#### 限定范围的设置与权限

设置和权限都在项目层级限定范围：

*   **设置**：创建项目时，它以**继承全局（Inherit Global）** 权限预设开始，遵循你的全局权限设置，并对项目的所有文件夹具有读写访问权限。在**请求审查（Request Review）** 预设下（`v2.39.0+`；以前称为**默认（Default）**），终端命令在[终端沙箱](https://antigravity.google/docs/sandbox)可用时会在其中运行且不弹出提示，若在沙箱外运行则需要批准（在**自动（Auto）** 下，沙箱外的命令会被自动评估，因此只有有风险或不可逆的操作才会暂停等待你批准）。使用[以前的权限设置](https://antigravity.google/docs/agent-settings#previous-permission-settings)时，agent 会请求许可才能运行终端命令。这些设置可以修改，并适用于该项目内的所有 agent。
*   **权限**：项目继承全局权限，你可以在项目层级扩充它们，使 agent 只拥有该特定项目任务所需的确切访问权限。

#### 使用项目的工作流

你可以配置项目以支持几种常见的开发工作流：

*   **在单个文件夹中工作**：创建一个包含一个文件夹的项目，然后配置其设置。
*   **在多个文件夹中工作**：将所有相关文件夹添加到一个项目中，让 agent 跨你的代码库拥有完整上下文。
*   **在同一文件夹上运行并行 agent**：启动 agent 时选择**本地模式**，让你所有的 agent 都在同一活动文件夹中工作。
*   **隔离并发 agent**：启动 agent 时选择**新 worktree 模式**，为每个 agent 会话配置独立的、相互隔离的 Git 工作树，避免 agent 之间冲突。
*   **混合检出与本地文件夹**：本地工作会直接在现有文件夹中操作。使用**新 worktree 模式**会为所有活动的 Git 检出创建新的 Git 工作树，让 agent 能够同时在新工作树和现有的非 Git 本地文件夹中操作。

## Antigravity CLI

### 使用项目启动会话

#### 默认项目执行

启动 CLI 时不带任何项目标志，会话中的所有对话都在 `default-cli-project` 中运行：

```bash
agy
```

#### 在特定项目中打开会话

要打开附加到特定现有项目的会话，请传入 `--project` 标志及目标项目 ID：

```bash
agy --project=<project_id>
```

#### 启动时创建新项目

要创建新项目并在其中初始化 CLI 会话，请传入 `--new-project` 标志：

```bash
agy --new-project
```

#### 恢复现有对话

如果你恢复对话（无论是启动时使用 `--conversation=<conv_id>`，还是在会话期间使用 `/resume`），CLI 会自动使用该对话关联的项目。

### 在项目之间移动对话（`/fork`）

在活动会话中交互时，你可以使用 `/fork` 斜杠命令把当前对话复制到另一个项目中继续：

```text
/fork <project_id>
```

执行后，CLI 会分叉你当前的对话，并将新创建的对话关联到 `<project_id>`。有关在 Antigravity App 中切换分支和分叉的详情，请参阅[分叉对话](https://antigravity.google/docs/fork?tab=cli)。
