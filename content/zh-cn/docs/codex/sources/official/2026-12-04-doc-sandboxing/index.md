---
title: "Codex 文档：沙箱"
linkTitle: "沙箱"
date: 2026-12-04
originalTitle: "Sandbox"
sourceUrl: "https://learn.chatgpt.com/docs/sandboxing"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：把 ChatGPT Work 改为 ChatGPT，云端执行说明改为「For cloud tasks, ChatGPT runs...」；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：沙箱是让 agent 自主行动又不给予机器无限制访问的边界：本地对话中运行的命令（含 `git`、包管理器、测试运行器）都继承同样的沙箱限制，审批策略则决定何时停下来询问。macOS 使用 Seatbelt，Linux 与 WSL2 需先安装 `bubblewrap`，Windows 在 PowerShell 下使用原生沙箱；页面给出 Ubuntu 24.04 上加载 AppArmor profile 的步骤。沙箱模式有 `read-only`、`workspace-write`（默认低摩擦模式）、`danger-full-access`，审批策略有 `on-request` 与 `never`，`untrusted` 已不再支持；`approvals_reviewer` 可选 `user` 或 `auto_review`。页面还说明桌面应用的权限菜单、ChatGPT 云任务的网络访问设置，以及用 rules 为特定命令前缀设例外。

**保留理由**：沙箱与审批两种控制的官方概念说明及各平台前置条件，是理解 permissions 与 auto-review 两页的入口。

---

Sandbox

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

沙箱是让 agent 自主行动、又不给予它对机器的无限制访问的边界。当本地聊天在 **ChatGPT 桌面应用**、**Codex CLI** 或 **IDE 扩展**中运行命令时，这些命令会在受限环境中运行，而不是默认以完全访问权限运行。

该环境定义了 agent 可以自行做什么，例如它可以修改哪些文件，以及命令是否可以使用网络。当任务留在这个边界内时，agent 可以持续行动，无需停下来等待确认。当它需要越过这些边界时，审批流程就会接管。

沙箱和审批是两种不同的控制，它们协同工作。沙箱定义技术边界。审批策略决定 agent 何时必须停下来询问后才能越过这些边界。

## 沙箱的作用

沙箱适用于派生出来的命令，而不仅仅适用于内置的文件操作。如果 agent 运行 `git`、包管理器或测试运行器等工具，这些命令会继承相同的沙箱边界。

Codex 在每个操作系统上使用平台原生的强制执行机制。具体实现因 macOS、Linux、WSL2 和原生 Windows 而异，但各界面上的理念相同：给 agent 一个受限的工作场所，让日常任务可以在明确的限制内自主运行。

## 为什么重要

沙箱减少了审批疲劳。agent 不必请求你确认每一条低风险命令，而是可以在你已经批准的边界内读取文件、进行编辑并运行日常的项目命令。

它还为你提供了更清晰的 agent 工作信任模型。你不仅信任 agent 的意图；你还信任 agent 是在强制执行的限制内运行。这让你更容易让 agent 独立工作，同时仍然知道它会在何时停下来请求帮助。

## 开始使用

默认权限模式会自动应用沙箱。

### 前置条件

在 **macOS** 上，沙箱开箱即用，使用内置的 Seatbelt 框架。

在 **Windows** 上，当你在 PowerShell 中运行时，Codex 使用原生的 [Windows 沙箱](https://learn.chatgpt.com/docs/windows/windows-sandbox#windows-sandbox)；当你在 WSL2 中运行时，则使用 Linux 沙箱实现。

在 **Linux 和 WSL2** 上，请先用包管理器安装 `bubblewrap`：

<Tabs
  id="codex-sandboxing-prerequisites"
  param="sandbox-os"
  tabs={[
    { id: "ubuntu-debian", label: "Ubuntu/Debian" },
    { id: "fedora", label: "Fedora" },
  ]}
>

```bash
sudo apt install bubblewrap
```

```bash
sudo dnf install bubblewrap
```

</Tabs>

Codex 使用它在 `PATH` 上找到的第一个 `bwrap` 可执行文件。如果没有可用的 `bwrap` 可执行文件，Codex 会回退到一个内置的辅助程序，但该辅助程序需要支持非特权用户命名空间的创建。安装提供 `bwrap` 的发行版软件包可以让这项设置保持可靠。

当 `bwrap` 缺失或辅助程序无法创建所需的用户命名空间时，Codex 会在启动时显示警告。在限制此 AppArmor 设置的发行版上，优先加载 `bwrap` 的 AppArmor 配置文件（profile），这样既能让 `bwrap` 继续工作，又无需全局禁用该限制。

**Ubuntu AppArmor 说明：** 在 Ubuntu 25.04 上，从 Ubuntu 软件包仓库安装 `bubblewrap` 应该无需额外的 AppArmor 设置即可工作。`bwrap-userns-restrict` 配置文件随 `apparmor` 软件包提供，位于 `/etc/apparmor.d/bwrap-userns-restrict`。

在 Ubuntu 24.04 上，安装 `bubblewrap` 后 Codex 仍可能警告它无法创建所需的用户命名空间。复制并加载额外的配置文件：

```bash
sudo apt update
sudo apt install apparmor-profiles apparmor-utils
sudo install -m 0644 \
  /usr/share/apparmor/extra-profiles/bwrap-userns-restrict \
  /etc/apparmor.d/bwrap-userns-restrict
sudo apparmor_parser -r /etc/apparmor.d/bwrap-userns-restrict
```

`apparmor_parser -r` 会把配置文件加载到内核中，无需重启。你也可以重新加载所有 AppArmor 配置文件：

```bash
sudo systemctl reload apparmor.service
```

如果该配置文件不可用或无法解决该问题，可以使用以下命令禁用 AppArmor 的非特权用户命名空间限制：

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

<a id="synced-chatgpt-work"></a>

#### 使用 Work Cloud 的本地电脑访问

对于使用 Work Cloud 的本地电脑访问（Local computer access with Work Cloud）的任务，OpenAI 的云端负责协调对话。沙箱限制取决于每一步在哪里运行：

- **云端执行：** Work 云端容器使用现有的 Work Cloud 策略。桌面浏览器的站点规则不会自动适用于云端浏览器。
- **本地执行：** 受支持的本地执行要求管辖连接电脑上的步骤。

对于 Work 的本地访问和 dots，启用托管策略时，受支持的 Global 策略适用于共享的云端编排器。Work 云端容器和 dots 云电脑使用各自的执行配置和要求。请分别测试本地和云端执行，以确认每种环境中适用哪些控制。针对一个环境的策略不会授予对另一个环境的访问权限。

在策略内部，优先级从高到低为：特定操作系统的环境覆盖 → 所有操作系统的环境覆盖 → Global。较高优先级的策略即使不如较低优先级的策略具体，也会胜出。对于本地执行，MDM 和旧版受管设备要求优先于 Agent Security，后者优先于设备的系统要求文件。

有关字段级合并规则和运行时限制，请查看[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)，并在 [Work 本地安全](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-local-security)和 [Work 云端安全](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security)中检查生效的文件和网络限制。

</ContentModeSwitch>

## 权限如何工作

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

使用你所使用界面的权限控件来更改 Codex 处理本地操作的方式。

审批决定 Codex 何时在某个操作前暂停，而沙箱决定命令可以访问哪些文件和网络资源。当审批提供不同范围时（例如批准一次或批准整个会话），请选择能让任务继续的最窄范围。把项目边界保持为默认；如需扩大访问，请使用单独的项目或工作树（worktrees），而不是跨无关仓库扩大访问范围。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

对于云端任务，ChatGPT 在受管、隔离的环境中运行代码和 shell 命令。工作区策略和工具特定的控件决定哪些能力可用。当该设置可用时，使用 **Settings > Data controls > Work network access** 管理代码和 shell 命令的网络访问。开启 **Allow public internet access** 让这些命令可以访问公共互联网。关闭时，命令只能访问受管允许列表中的必需主机名。

网页搜索、插件和远程浏览器有各自独立的控件。更改会在当前代码或 shell 运行结束且 Work 刷新其执行环境后生效。ChatGPT 网页版不提供本地 Codex 沙箱或审批模式选择器。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

在 ChatGPT 桌面应用中，使用输入框下方的权限控件。取决于你的配置，菜单可能包含 **Ask for approval**、针对符合条件的审批请求的 **Approve for me**、**Full access**，以及命名或自定义的权限配置文件。

<PermissionModeSelectorDemo
  client:load
  instructions="选择一个模式来探索本文档示例。这不会更改你的 ChatGPT 或 Codex 权限。"
/>

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在 CLI 中，输入 [`/permissions`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-update-permissions-with-permissions) 打开权限选择器并更改当前生效的权限配置文件。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

在 IDE 扩展中，使用输入框下方的权限控件。取决于你的配置，菜单可能包含 **Ask for approval**、针对符合条件的审批请求的 **Approve for me**、**Full access**，以及命名或自定义的权限配置文件。

> 插图：IDE 扩展中的 Codex 审批模式选择器

</ContentModeSwitch>

<a id="configure-defaults"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 配置默认值

要让每次开始时的行为都相同，请在 `config.toml` 中设置默认值。[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)说明了它的工作方式，[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)记录了 `sandbox_mode`、`approval_policy`、`approvals_reviewer` 和 `sandbox_workspace_write.writable_roots` 的确切键。使用这些设置来决定 agent 默认获得多少自主权、它可以写入哪些目录、何时应暂停等待审批，以及谁审查符合条件的审批请求。

概括来说，常见的沙箱模式有：

- `read-only`：agent 可以检查文件，但未经批准不能编辑文件或运行命令。
- `workspace-write`：agent 可以读取文件、在工作区内编辑，并在该边界内运行日常的本地命令。这是本地工作的默认低摩擦模式。
- `danger-full-access`：agent 运行时不受沙箱限制。这会移除文件系统和网络边界，只有在你希望 agent 以完全访问权限行动时才应使用。

常见的审批策略有：

- `on-request`：agent 默认在沙箱内工作，在需要越过该边界时询问。
- `never`：agent 不会停下来等待审批提示。

Codex 和 ChatGPT 不再支持将 `untrusted` 作为可选的审批策略。如果现有配置使用了该值，见[从已停用的 `untrusted` 审批策略迁移](https://learn.chatgpt.com/docs/agent-approvals-security#migrate-from-the-retired-untrusted-approval-policy)。

当审批是交互式的时，你还可以用 `approvals_reviewer` 选择由谁审查它们：

- `user`：审批提示展示给用户。这是默认值。
- `auto_review`：符合条件的审批提示会交给审查者 agent（见[自动审查](https://learn.chatgpt.com/docs/sandboxing/auto-review)）。

完全访问意味着同时使用 `sandbox_mode = "danger-full-access"` 和 `approval_policy = "never"`。相比之下，风险更低的本地自动化预设是同时使用 `sandbox_mode = "workspace-write"` 和 `approval_policy = "on-request"`，或对应的 CLI 标志 `--sandbox workspace-write --ask-for-approval on-request`。然后，你可以保留 `approvals_reviewer = "user"` 进行手动审批，或设置 `approvals_reviewer = "auto_review"` 进行自动审批审查。

如果你需要 agent 跨多个目录工作，可写根（writable roots）让你可以扩展它可以修改的位置，而无需完全移除沙箱。如果你需要更宽或更窄的信任边界，请调整默认沙箱模式和审批策略，而不是依赖一次性的例外。

当某个工作流需要特定例外时，请使用 [规则（rules）](https://learn.chatgpt.com/docs/agent-configuration/rules)。规则让你可以允许、提示或禁止沙箱之外的命令前缀，这通常比广泛扩大访问范围更合适。IDE 特定的设置入口见 [Codex IDE 扩展设置](https://learn.chatgpt.com/docs/developer-settings?surface=ide)。

自动审查（在可用时）不会改变沙箱边界。它是该边界处审批请求的一种可能 `approvals_reviewer`，例如沙箱升级请求、被阻止的网络访问，或仍需审批的有副作用的工具调用。沙箱内已允许的操作无需额外审查即可运行。有关审查者生命周期、触发类型、拒绝语义和配置细节，见[自动审查](https://learn.chatgpt.com/docs/sandboxing/auto-review)。

平台细节见各平台专属文档。原生 Windows 的设置、行为和故障排查见 [Windows](https://learn.chatgpt.com/docs/windows/windows-sandbox)。有关沙箱和审批的管理员要求与组织级约束，见 [Agent 审批与安全](https://learn.chatgpt.com/docs/agent-approvals-security)。

</ContentModeSwitch>
