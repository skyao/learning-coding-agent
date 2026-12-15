---
title: "云端环境配置（Cloud environment setup）"
linkTitle: "云端环境配置"
date: 2026-12-15
originalTitle: "Cloud environment setup"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/setup"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Cloud agents 在隔离的 Ubuntu 或 Windows 环境中运行，环境包含克隆的仓库、依赖、secrets、启动命令和网络访问，可在 Cloud Agents dashboard 新建。推荐 agent-driven setup，称可在 less than 10 minutes 内完成，由 setup agent 提议基础镜像和脚本并验证 Build，保存后才生效。基础镜像可选默认镜像 + `baseInstall`（beta）、Dockerfile 的 `build`、自定义 `image` 或 `snapshot`；脚本字段按顺序为 `baseInstall`、`install`、`start` 和 `terminals`，其中 `baseInstall` 与 `install` 必须幂等，`install` 在每次 Build 克隆后运行，`start`/`terminals` 在每次 agent 启动时运行且在共享 tmux 会话中。`repositoryDependencies` 只为同主机（GitHub 还需同 owner 且可 push）的额外仓库添加 git 凭据；`clone` 支持 depth、shallowSince、singleBranch、tags、filter、bundleUri、extraArgs，默认浅克隆为找分叉点最多深挖五轮、每轮 100 commit。另支持多仓库环境、`AGENTS.md` 的 Cloud 专属说明，以及 Start from scratch（需含 Cloud Agents 和 Origin 的计划，非 Free/Plus）创建 Origin 草稿仓库、转发端口预览和 Vercel 发布。

**保留理由**：给出环境脚本字段与执行时机、clone 选项及冲突与浅克隆限制、repositoryDependencies 条件、资源限制和 Start from scratch 的套餐门槛。

---

云端环境配置

云智能体（cloud agent）在隔离的 Ubuntu 或 [Windows](https://docs.grok.com/build/agents-window/cloud-agent/windows) 环境中运行。配置该环境，让 agent 拥有与开发者所使用的相同的仓库、工具、依赖、机密（secrets）和网络访问权限。

在 [Cloud Agents 控制台（dashboard）](https://grok.com/dashboard/cloud-agents)中新建环境。

## 什么是云 agent 环境？

云 agent 的开发环境类似于你笔记本电脑上的配置：克隆的仓库、安装的依赖、机密、启动命令和网络访问。

有效的开发环境让 agent 充分了解你的代码库和组织，从而可以测试并验证自己的工作。

\[图：云 agent 的开发环境：一个隔离的虚拟机，包含仓库、浏览器、终端、机密和依赖，并处于管理员对网络、版本管理和审计日志的控制之下。它让 agent 可以运行测试、验证工作、生成演示并访问服务。\]

## 为什么环境配置很重要？

agent 的能力取决于它运行的环境。一个能写代码但不能运行测试、查询服务或访问 API 的 agent，无法闭环完成工作。

为了从头到尾完成工程任务，云 agent 需要配置好的开发环境，具备全部仓库、工具、依赖和上下文，以保持自主性和生产力。

开发环境还能让 agent 会话更快。[构建（Build）](https://docs.grok.com/build/agents-window/cloud-agent/builds)会在后台准备仓库、工具和依赖，让 agent 从就绪的环境启动。

环境配置是提升云 agent 效果的最重要一步。

## 环境配置选项

[]()

[]()

你可以通过两种方式配置环境：

1. **[agent 驱动的配置](#agent-driven-setup-recommended)**（推荐）：配置 agent 提议基础镜像和脚本，并检查它们能否工作。你添加安装所需的任何机密，然后审查并保存。
2. **自行配置**：选择一个[基础镜像](#set-up-your-base-image)或你自己的 [Dockerfile](https://docs.grok.com/build/agents-window/cloud-agent/docker-image)，添加[环境脚本](#set-up-your-environment-scripts)，并添加[环境变量和机密](https://docs.grok.com/build/agents-window/cloud-agent/security-network#environment-variables-and-secrets)。

[]()

[]()

[]()

[]()

[]()

[]()

[]()

[]()

要把环境的配置保存在仓库中，见[代码中的配置](https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code)。要在团队或组织内共享配置，见[基础配置](https://docs.grok.com/build/agents-window/cloud-agent/base-configuration)。

关于多仓库环境、仓库依赖、克隆设置、资源限制、环境内的 Docker、私有网络以及 Cloud 专属的 `AGENTS.md` 说明，见[更多配置选项](#more-setup-options)。

## agent 驱动的配置（推荐）

Grok Build 可以在不到 10 分钟内在云端配置好你的开发环境。agent 会提议下文各节所述的基础镜像和脚本，以及保存这些配置的 [`.cursor/environment.json`](https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code)，由你审查并保存。

1. 从 [Cloud Agents 控制台](https://grok.com/dashboard/cloud-agents)（**新建环境**，然后 **Start agent**）或从 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)（New Agent 页面上的 **配置环境**）开始 agent 驱动的配置。
2. 连接你的仓库，并添加安装所需的任何机密。
3. 审查配置 agent 提议的 `baseInstall` 和 `install` 脚本（见[配置环境脚本](#set-up-your-environment-scripts)），然后保存。
4. 打开 **Builds** 并确认[构建](https://docs.grok.com/build/agents-window/cloud-agent/builds)成功。新的 agent 从活跃的构建启动。

> [!NOTE]
>
> 保存会启动一次构建；在保存之前，配置尚未完成。当你的团队可以使用 **Base install script** 时，配置 agent 会优先使用 `baseInstall`，只有在你要求时才使用快照。没有它时，保存可能会设置快照。对于已有环境，它会保留已经在使用的快照、Dockerfile 或镜像。

agent 工作时，你可以在共享终端会话中观察它的进度，同时它处理安装依赖等配置任务。Grok Build 在验证代码并完成一次成功构建后保存环境。

\[图：agent 正在配置云环境：它读取 package.json，在共享终端中安装并运行测试，然后保存环境，供未来的 Cloud Agents 从这里启动。\]

未来的 Cloud Agents 从活跃的构建启动，并可以运行你的软件来测试更改。把配置提交到 `.cursor/environment.json`，让整个团队受益。文件的结构示例见[示例配置](https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code#example-configurations)。

## 配置基础镜像

声明式环境就是这样工作的：你选择一个基础镜像，然后脚本在其上准备工具和依赖。在 Ubuntu 上，通过以下方式之一设置基础镜像：

| 基础镜像 | 在哪里设置 | 何时使用 |
| :-- | :-- | :-- |
| 默认镜像 + `baseInstall` | 在 [Cloud Agents 控制台](#edit-scripts-in-the-dashboard)中设置 **Base install script**，或在 [`.cursor/environment.json`](https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code) 中添加 `baseInstall` | 适用于大多数配置。你的配置保存在可读可审查的脚本中，并且与[团队和组织基础配置](https://docs.grok.com/build/agents-window/cloud-agent/base-configuration)配合工作。 |
| Dockerfile（`build`） | 在 `.cursor/environment.json` 中添加 `build`（[Docker 镜像](https://docs.grok.com/build/agents-window/cloud-agent/docker-image#set-up-with-a-dockerfile)） | 你需要自定义操作系统或固定版本的工具链。 |
| 自定义镜像（`image`） | 在 [`.cursor/environment.json`](https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code#example-configurations) 中添加 `image` | 你已经在维护预构建镜像。 |
| 快照（`snapshot`） | 在环境设置或 `.cursor/environment.json` 中设置快照，或向配置 agent 索要一个 | 你想用一个已保存的磁盘镜像作为基础，包括在新环境中 |

要在默认镜像上使用 `baseInstall` 构建，不要设置 `snapshot`、`build` 或 `image`。其中任一项都会用你自己的基础替换默认镜像。

无论选择哪种基础镜像，构建都遵循相同的[生命周期](https://docs.grok.com/build/agents-window/cloud-agent/builds#how-builds-work)。

> [!WARNING]
> 基础配置会替换自定义基础
>
> 如果环境使用快照、Dockerfile 或自定义镜像，添加了 `baseInstall` 的[团队或组织基础配置](https://docs.grok.com/build/agents-window/cloud-agent/base-configuration)会丢弃该基础，并警告该环境改用了默认镜像。

[]()

[]()

[]()

要从 Dockerfile 构建环境，或让 Grok Build 配置一个，见 [Docker 镜像](https://docs.grok.com/build/agents-window/cloud-agent/docker-image)。

## 配置环境脚本

这些脚本为每次构建安装工具并准备你的仓库。无论脚本由配置 agent 提议还是由你自己编辑，都适用。你可以在 [Cloud Agents 控制台](#script-editing)或 [`.cursor/environment.json`](https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code)中设置它们；两者保存相同的设置。

### 脚本字段

[]()

每个环境都可以设置这些脚本，按运行顺序列出：

| 控制台字段 | `environment.json` 键 | 作用 | 运行时机 | 必需 |
| :-- | :-- | :-- | :-- | :-- |
| **Base install script**（beta） | `baseInstall` | 长期存在的系统包和工具链 | 每次完整构建期间，在 `install` 之前 | 否 |
| **Install script** | `install` | 幂等的仓库引导：依赖安装、代码生成、产物构建 | 每次构建期间，在克隆之后 | 否 |
| **Start script** | `start` | agent 启动时应该在运行的服务（例如 Docker） | 每次 agent 启动时 | 否 |
| — | `terminals` | agent 应该与你共享的应用进程 | 在 `start` 之后，agent 启动时 | 否 |

完整的顺序（包括团队和组织基础配置及克隆）见[一次构建和一次 agent 启动期间运行什么](https://docs.grok.com/build/agents-window/cloud-agent/builds#what-runs-during-a-build-and-an-agent-start)。

### Base install 脚本

使用 **Base install script**（`baseInstall`）来安装长期存在且很少变化的系统包和工具链，例如编译器、语言运行时和系统库。它在每次完整构建期间从工作区根目录运行，位于任何[团队和组织基础配置](https://docs.grok.com/build/agents-window/cloud-agent/base-configuration)和克隆之后、`install` 之前。使用[增量构建（Incremental Builds）](https://docs.grok.com/build/agents-window/cloud-agent/builds/incremental)时，它只在完整构建运行时运行；见[何时运行完整构建](https://docs.grok.com/build/agents-window/cloud-agent/builds/incremental#when-a-full-build-runs)。

> [!NOTE]
>
> **Base install script** 正在逐步推出。如果你在环境设置中看不到 **Base install script**，说明你的团队还没有这项功能。要申请访问，请联系你的 Grok Build 客户代表或发送邮件至 [support@x.ai](mailto:support@x.ai)。

[]()

[]()

### Install 脚本

使用 **Install script**（`install`）完成准备仓库的每个可重复步骤，例如安装依赖、生成代码、编译产物和预热磁盘缓存。它以前称为更新脚本。

Grok Build 在每次构建期间、克隆之后运行它，因此工作会在后台完成，而不会拖慢每次 agent 启动。让它做完整：耗时的配置应该放在这里，而不是启动阶段。`pnpm install` 等命令会复用已准备好的状态，只更新发生变化的依赖。

Install 脚本可以读取 [agent 元数据](https://docs.grok.com/build/agents-window/cloud-agent/metadata)，并使用与 agent 相同的本地套接字铸造 [OIDC 令牌](https://docs.grok.com/build/agents-window/cloud-agent/identity)。

> [!WARNING]
> Install 脚本的幂等性
>
> `baseInstall` 和 `install` 都必须是幂等的。它们可能会在之前准备好的磁盘状态上运行。

[]()

### Start 脚本和 terminals

使用 **Start script**（`start`）和 `terminals` 处理在 agent 运行期间应保持存活进程，例如 Docker、数据库、隧道和开发服务器。不要把它们放进 `install`：构建只保留磁盘状态，因此运行中的进程、导出的 shell 变量和内存缓存不会带入 agent 运行。

每次 agent 从构建启动时，Grok Build 运行 `start`，然后运行任何已配置的 `terminals`。在许多仓库中你可以跳过 `start`。如果你的环境依赖 Docker，在其中加入 `sudo service docker start`。`terminals` 用于应用代码进程，它们在你和 agent 共享的 `tmux` 会话中运行。

对于 agent 仅在特定任务中需要的服务，你可以改为[在 `AGENTS.md` 中添加 Cloud 专属说明](#add-cloud-specific-instructions-to-agentsmd)。

[]()

### 编辑脚本

[]()

[]()

团队管理员以及任何拥有 Cloud Agents 访问权限的成员都可以编辑环境的脚本。如果管理员开启[**将团队环境编辑限制为管理员**](https://grok.com/dashboard/cloud-agents/security)，则只有管理员可以编辑团队环境，成员仍可编辑自己的个人环境。在 Cloud Agents 控制台中编辑 **Base install script**、**Install script** 和 **Start script**。保存会用你的更改启动一次新构建。

1. 在 [Cloud Agents 控制台](https://grok.com/dashboard/cloud-agents)中打开环境。
2. 找到 **Base install script**、**Install script** 或 **Start script**。
3. 编辑脚本，然后保存。

如果单仓库环境从 `.cursor/environment.json` 读取配置，其控制台设置是只读的，因此你通过提交该文件来更改脚本。见[代码中的配置](https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code)。

[]()

### 构建失败

如果一次构建失败或 agent 无法干净地启动，agent 会继续从最后一次成功的构建启动，直到新的构建成功。打开环境的 **Builds** 标签页检查日志、从失败的构建启动 agent，或选择另一个成功的构建。见[调试构建](https://docs.grok.com/build/agents-window/cloud-agent/builds#debug-a-build)。

## 环境变量和机密

[]()

[]()

[]()

[]()

[]()

在 [Cloud Agents 控制台](https://grok.com/dashboard/cloud-agents/secrets)中添加 API 密钥、数据库凭据以及安装和 agent 所需的其他值。关于机密类型、环境作用域机密、登录凭据和 AWS IAM 角色，见[环境变量和机密](https://docs.grok.com/build/agents-window/cloud-agent/security-network#environment-variables-and-secrets)。

## 更多配置选项

无论你以哪种方式配置环境，这些选项都适用。

### 多仓库环境

当 agent 需要跨多个仓库工作时，使用多仓库环境。创建环境时选择多个仓库。Grok Build 会把选中的每个仓库克隆到环境中，并在未来使用同一仓库组的 agent 运行和自动化中复用它。

当前端、后端、基础设施或共享库位于不同仓库时，多仓库环境很有用。agent 可以检查整个工作区、做出协调一致的更改、跨仓库运行测试，并在它更改的仓库中打开拉取请求。

要了解 agent 在工作中如何访问其他仓库和环境，见[访问其他仓库](https://docs.grok.com/build/agents-window/cloud-agent/repo-access)。

### 仓库依赖

要让 agent 在不克隆的情况下获得额外仓库的 git 访问权限，把它们列在 `.cursor/environment.json` 的 `repositoryDependencies` 中。Grok Build 会把它们加入 agent 的 git 凭据。你的 install 脚本或 agent 克隆需要的仓库。

```json
{
  "repositoryDependencies": ["github.com/acme/design-tokens"],
  "install": "[ -d ../design-tokens ] || git clone https://github.com/acme/design-tokens.git ../design-tokens; pnpm install"
}
```

Grok Build 仅在以下情况添加条目：

* 它与环境的主仓库位于同一主机，例如 `github.com`。
* 在 GitHub 上，它与该仓库拥有相同的所有者（owner），并且你可以推送到它。

其他条目会被跳过而不报错，因此之后克隆它们会失败。任何能编辑该文件的人都可以把仓库加入每个 agent 的 git 凭据，因此要像审查 CI 配置一样审查对它的更改。

### 克隆设置

Grok Build 使用默认克隆来克隆每个仓库，默认克隆会针对每个 Git 主机选择自己的选项。只有当该克隆失败或超时时（例如对于大型仓库，或限流或拒绝完整克隆的 Git 主机），才在环境配置中添加 `clone`。

```json
{
  "install": "pnpm install",
  "clone": { "depth": 50, "tags": false }
}
```

这会像 `git clone --depth=50 --no-tags <repo>` 一样克隆每个仓库。任何 `clone` 块都会用普通 `git clone` 加上你的选项替换默认克隆，因此 `"clone": {}` 是普通的完整克隆。移除 `clone` 可恢复默认克隆。这些选项适用于环境中的每个仓库，在[构建](https://docs.grok.com/build/agents-window/cloud-agent/builds)中以及没有构建时启动 agent 时都适用。在[自托管机器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted#environments-on-self-hosted-machines)上运行时忽略它们。

#### 克隆选项

| 选项 | 值 | `git clone` 标志 | 控制台字段 |
| :-- | :-- | :-- | :-- |
| `depth` | 提交数量 | `--depth=<n>` | **Shallow clone** |
| `shallowSince` | `<n>.days.ago`、`<n>.weeks.ago` 或 `YYYY-MM-DD` | `--shallow-since=<date>` | 无 |
| `singleBranch` | `true` 或 `false` | `--single-branch`、`--no-single-branch` | **Branches** |
| `tags` | `false` | `--no-tags` | **Fetch tags** |
| `filter` | `blob:none`，或 `blob:limit=<size>` 例如 `blob:limit=1m` | `--filter=<filter>` | **Partial clone filter** |
| `bundleUri` | `true`，或不含用户名和密码的 `https://` URL | `--config=transfer.bundleURI=true`、`--bundle-uri=<url>` | **Bundle URI** |
| `extraArgs` | 此表中的标志，每项一个，例如 `["--depth=50", "--no-tags"]` | 其各项 | 无 |

Grok Build 会拒绝未知选项、重复设置的选项，以及 `extraArgs` 中的任何其他标志，例如 `--branch` 或 `--recurse-submodules`。`extraArgs` 中的标志算作其对应选项，因此 `"depth": 50` 与 `"--depth=100"` 会把 `depth` 设置两次。它还会拒绝 `depth` 与 `shallowSince` 或 `bundleUri` 同时出现，以及 `shallowSince` 与 `bundleUri` 或 `"singleBranch": false` 同时出现。

* 浅克隆（使用 `depth` 或 `shallowSince`）只获取默认分支，除非 `depth` 克隆设置了 `"singleBranch": false`。在拥有很多分支的仓库中，请保持这样：获取每个分支的最新提交可能比完整克隆下载更多、耗时更长。
* 如果默认分支在 `shallowSince` 日期之后没有提交，Grok Build 会改为克隆它的最新提交。
* `"bundleUri": true` 使用你的 Git 服务器公布的 bundle。当 Bitbucket 说 "full clone blocked, clone using bundle instead" 时使用它，并与 `"singleBranch": true` 搭配。否则，Git 会请求克隆开始时服务器列出的每个分支和标签，下载期间被删除或被强制推送的任一项可能使克隆因 `not our ref` 失败。
* bundle URL 只适用于单仓库环境。有多个仓库时，Grok Build 会丢弃它并保留你的其他选项，或在没有剩余选项时使用默认克隆。

#### 在哪里设置克隆设置

当环境从其中一个仓库的文件中读取配置时（见[环境如何读取 environment.json](https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code#how-environments-read-environmentjson)），Grok Build 从该文件获取 `clone`。在默认分支上把 `clone` 提交到文件的顶层，下一次构建就会使用它克隆。只有一个仓库时，控制台和 API 无法更改配置。有多个仓库时，它们可以保存 `clone`，但构建和 agent 启动仍使用文件中的值。

对于任何其他环境，在控制台中或用 API 设置 `clone`。保存会启动一次新[构建](https://docs.grok.com/build/agents-window/cloud-agent/builds#when-builds-occur)。

* 在 [Cloud Agents 控制台](https://grok.com/dashboard/cloud-agents)中，使用环境的 **Clone** 部分，其中包含表中的字段。在 **Bundle URI** 下选择 bundle 还会设置 `"singleBranch": true`，清空所有字段则移除 `clone`。该部分无法编辑设置了 `shallowSince` 或 `extraArgs` 的 `clone`、没有设置任何内容的 `clone`（如 `{}`）、设置了 `"singleBranch": false` 的 `clone`，或带有 bundle 但没有 `"singleBranch": true` 的 `clone`。
* 使用 API 时，把 `clone` 加入从[获取环境](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#get-an-environment)得到的 `environmentJson`，并把整个文档发送到[更新环境](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#update-an-environment)。

在控制台中或用 API 保存无效的 `clone` 会失败，错误会指出该字段，例如 `clone.filter: filter must be blob:none or blob:limit=<size>`。你推送已提交的文件时不会检查它。那里无效的 `clone` 会使每次构建失败并报 "Failed to parse environment.json" 错误，给出相同原因；读取该文件而非构建副本的 agent 启动也会如此，例如配置 agent 的启动或环境首次成功构建之前的启动。

#### 浅克隆和单分支克隆的取舍

* 当 Grok Build 之后获取克隆没有的分支或提交时，它只下载 `depth` 个提交，或使用 `shallowSince` 时下载一个提交。
* 为了找到 agent 的分支从哪里分叉以生成差异，Grok Build 最多通过五轮、每轮 100 个提交来加深浅克隆。分叉更早的分支可能显示其基础分支的额外提交。提高 `depth` 或把 `shallowSince` 提前可避免这种情况。
* 在浅克隆中，agent 的 `git merge` 或 `git pull` 可能报告无关历史，领先和落后的计数可能不准。
* 单分支克隆在 `origin/` 下只有默认分支和 agent 的起始分支，因此对其他分支执行 `git checkout <branch>` 会失败。agent 可以用 `git remote set-branches --add origin <branch>` 和 `git fetch origin <branch>` 添加分支，然后检出它。在浅克隆中，给该 fetch 传入克隆的 `--depth`，或在 `shallowSince` 克隆后传入 `--depth=1`，否则它可能下载该分支的完整历史。

### 资源限制

每个云 agent 都运行在具有有限内存和 CPU 的默认虚拟机配置上。如果你使用 Enterprise 套餐且仓库需要更多资源，请联系支持人员提高工作区的限制。

自助自定义资源配置即将推出。

### 运行 Docker

云 agent 支持 Docker 工作流，适合运行许多服务的全栈仓库。要从 Dockerfile 构建环境本身，见 [Docker 镜像](https://docs.grok.com/build/agents-window/cloud-agent/docker-image)。

对于简单配置，安装 Docker 通常就够了。安装 Docker 并运行守护进程后，`docker run hello-world` 这类命令通常可以工作。在环境的 `start` 脚本中启动守护进程，例如 `sudo service docker start`，让它在每次 agent 启动时处于运行状态。

由于 Docker 运行在另一个容器层内，它在 Cloud Agents 中有一些边缘情况。对于更复杂的配置，使用 `fuse-overlayfs`、`iptables-legacy`，并确保你的云 agent 用户可以运行 Docker。

**复杂 Docker 配置的推荐 Dockerfile**

```text
########################################################
# DOCKER INSTALLATION
########################################################

# Install Docker
RUN install -m 0755 -d /etc/apt/keyrings && \
    curl --retry 3 --retry-delay 5 -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg && \
    chmod a+r /etc/apt/keyrings/docker.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
    $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null && \
    apt-get update && \
    apt-get install -y \
    docker-ce=5:28.5.2-1~ubuntu.24.04~noble \
    docker-ce-cli=5:28.5.2-1~ubuntu.24.04~noble \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get update && apt-get install -y fuse-overlayfs && rm -rf /var/lib/apt/lists/*
RUN mkdir -p /etc/docker && \
    printf '%s\n' '{' \
    '  "storage-driver": "fuse-overlayfs"' \
    '}' > /etc/docker/daemon.json
RUN apt-get update && apt-get install -y iptables && rm -rf /var/lib/apt/lists/*
RUN update-alternatives --set iptables /usr/sbin/iptables-legacy && \
    update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy

########################################################
# CONFIG UBUNTU USER
########################################################

# ensure no password authentication
RUN echo 'PasswordAuthentication no\nChallengeResponseAuthentication no\nUsePAM no' > /etc/ssh/sshd_config.d/disable_password_auth.conf

# Create non-root user (only if it doesn't exist)
RUN id -u ubuntu &>/dev/null || useradd -m -s /bin/bash ubuntu
# Create docker group if it doesn't exist and add ubuntu user to it
RUN groupadd -f docker && usermod -aG docker ubuntu
RUN usermod -aG sudo ubuntu
# Configure passwordless sudo for ubuntu user
RUN echo "ubuntu ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ubuntu
# Set a password for ubuntu user
RUN echo "ubuntu:ubuntu" | chpasswd
```

### 私有网络

[]()

[]()

要通过 Tailscale 或 Cloudflare Tunnel 访问 VPC 或内网中的服务，见 [VPN 配置](https://docs.grok.com/build/agents-window/cloud-agent/vpn)。

### 在 `AGENTS.md` 中添加 Cloud 专属说明

云 agent 会读取 `AGENTS.md` 文件。为 Cloud 专属的配置和测试说明添加一个专门的小节，标题可以类似 `Cursor Cloud specific instructions`。

如果该小节变得很大，引用其他可以包含特定任务详细说明的文件。

更多信息见 [AGENTS.md 文档](https://docs.grok.com/build/agents-window/rules#agentsmd)。

## 从零开始

你可以在没有仓库或未连接源代码管理提供商的情况下启动云 agent。在 [Grok Build Web 应用](https://cursor.com/agents)或 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)的仓库选择器中选择 **Start from scratch**，然后发送提示词。Grok Build 会在后台为 agent 创建一个草稿 [Origin](https://docs.grok.com/build/agents-window/origin) 仓库，agent 从第一轮起就在其中工作。

> [!NOTE]
>
> Start from scratch 需要包含 Cloud Agents 和 Origin 的套餐（不是 Free 或 Plus）。如果你的团队尚未配置 Origin，Grok Build 会先指引你前往 [Origin 配置](https://docs.grok.com/build/agents-window/origin#enable-origin)。如果管理员已为你的团队关闭 Origin，agent 会在没有仓库的情况下启动。

### 把工作保存到仓库

当 agent 的工作达到你想要的状态时，在 agent 输入框上方选择 **Create repo**。选择建议名称之一，或选择 **Other** 并输入自己的名称。名称可以使用字母、数字、连字符和下划线，最多 100 个字符。在团队中，选择谁可以查看代码：**Private**（仅你自己）或 **Internal**（团队中的任何人都可以查看和编辑）。然后选择 **Create Origin repo**。

Grok Build 会以该名称发布草稿仓库，因此 agent 的工作也随之发布。仓库会出现在 [Web 上的 Origin](https://cursor.com/codebase) 中，你可以在那里[浏览它](https://docs.grok.com/build/agents-window/origin/browse)、[克隆它](https://docs.grok.com/build/agents-window/origin/git)，并更改其[可见性](https://docs.grok.com/build/agents-window/origin/settings#access)。

### 预览正在运行的应用

Grok Build 会把端口从 agent 的环境转发到你的机器，因此你可以在 agent 构建应用时打开它。在 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)中，打开编辑器面板中的 **Forwarded Ports** 菜单。agent 环境中进程监听的端口会出现在 **Detected** 下。开启 **Auto-Forward Ports** 可自动转发它们，或输入端口号自行转发。在已转发的端口上选择 **Open in internal browser** 预览应用，并使用[设计模式（Design Mode）](https://docs.grok.com/build/agents-window/agent/design-mode)指向元素并从页面上指挥 agent。

### 发布到线上 URL

仓库创建后，连接 Vercel 账户，并在 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)中于 agent 输入框上方选择 **Publish**。如果你还没有添加 Vercel 插件，Grok Build 会先提供 **Add Vercel**。agent 会把仓库连接到 Vercel 项目，部署默认分支，并回复部署 URL。之后对默认分支的提交会自动部署。

> [!NOTE]
>
> 发布需要 Vercel 账户。如果你属于 Grok Build 团队，请部署到套餐高于 Hobby 的 Vercel 团队。
