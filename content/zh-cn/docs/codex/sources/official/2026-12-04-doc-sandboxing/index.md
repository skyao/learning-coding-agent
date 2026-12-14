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
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：沙箱是让 agent 自主行动又不给予机器无限制访问的边界：本地对话中运行的命令（含 `git`、包管理器、测试运行器）都继承同样的沙箱限制，审批策略则决定何时停下来询问。macOS 使用 Seatbelt，Linux 与 WSL2 需先安装 `bubblewrap`，Windows 在 PowerShell 下使用原生沙箱；页面给出 Ubuntu 24.04 上加载 AppArmor profile 的步骤。沙箱模式有 `read-only`、`workspace-write`（默认低摩擦模式）、`danger-full-access`，审批策略有 `on-request` 与 `never`，`untrusted` 已不再支持；`approvals_reviewer` 可选 `user` 或 `auto_review`。页面还说明桌面应用的权限菜单、Work 的网络访问设置，以及用 rules 为特定命令前缀设例外。

**保留理由**：沙箱与审批两种控制的官方概念说明及各平台前置条件，是理解 permissions 与 auto-review 两页的入口。

---

沙箱

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

沙箱是让智能体自主行动、同时不必授予它对机器的无限制访问的边界。当本地对话在 **ChatGPT 桌面应用**、**Codex CLI** 或 **IDE 扩展**中运行命令时，这些命令运行在受限环境中，而不是默认为完全访问。

该环境定义了智能体能自行做什么，例如它能修改哪些文件、命令能否使用网络。当任务停留在这些边界之内时，智能体可以持续工作而不必停下来请求确认。当它需要越界时，审批流程接管。

沙箱和审批是两种不同的控制，配合起作用。沙箱定义技术边界。审批策略决定智能体在跨越边界之前何时必须停下来询问。

## 沙箱做什么

沙箱适用于派生出的命令，而不只是内置的文件操作。如果智能体运行 `git`、包管理器或测试运行器之类的工具，这些命令继承同样的沙箱边界。

Codex 在每个操作系统上使用平台原生的强制执行机制。具体实现在 macOS、Linux、WSL2 和原生 Windows 上不同，但各界面上的思路相同：给智能体一个有界的工作场所，让日常任务能在明确限制内自主运行。

## 为什么重要

沙箱减少审批疲劳。无需为每条低风险命令请求你确认，智能体可以在你已批准的边界内读取文件、做修改并运行日常项目命令。

它也为你提供更清晰的智能体工作信任模型。你不只是信任智能体的意图，而是信任智能体在受强制执行的限制内运作。这让你更容易让智能体独立工作，同时知道它何时会停下来求助。

## 开始使用

默认权限模式会自动应用沙箱。

### 前置条件

在 **macOS** 上，沙箱借助内置的 Seatbelt 框架开箱即用。

在 **Windows** 上，在 PowerShell 中运行时 Codex 使用原生 [Windows 沙箱](https://learn.chatgpt.com/docs/windows/windows-sandbox#windows-sandbox)，在 WSL2 中运行时使用 Linux 沙箱实现。

在 **Linux 和 WSL2** 上，先用包管理器安装 `bubblewrap`：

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

Codex 使用它在 `PATH` 中找到的第一个 `bwrap` 可执行文件。如果没有可用的 `bwrap` 可执行文件，Codex 回退到一个捆绑的辅助程序，但该辅助程序需要支持非特权用户命名空间创建。安装提供 `bwrap` 的发行版包可以让这套配置保持可靠。

当 `bwrap` 缺失或辅助程序无法创建所需的用户命名空间时，Codex 会给出启动警告。在限制该 AppArmor 设置的发行版上，优先加载 `bwrap` 的 AppArmor profile，这样 `bwrap` 可以继续工作而不必全局关闭该限制。

**Ubuntu AppArmor 说明：** 在 Ubuntu 25.04 上，从 Ubuntu 软件源安装 `bubblewrap` 应当无需额外 AppArmor 设置即可工作。`bwrap-userns-restrict` profile 随 `apparmor` 包提供，位于 `/etc/apparmor.d/bwrap-userns-restrict`。

在 Ubuntu 24.04 上，安装 `bubblewrap` 后 Codex 仍可能警告无法创建所需的用户命名空间。复制并加载额外的 profile：

```bash
sudo apt update
sudo apt install apparmor-profiles apparmor-utils
sudo install -m 0644 \
  /usr/share/apparmor/extra-profiles/bwrap-userns-restrict \
  /etc/apparmor.d/bwrap-userns-restrict
sudo apparmor_parser -r /etc/apparmor.d/bwrap-userns-restrict
```

`apparmor_parser -r` 无需重启即可把 profile 加载到内核。你也可以重新加载所有 AppArmor profile：

```bash
sudo systemctl reload apparmor.service
```

如果该 profile 不可用或无法解决问题，可以用以下命令关闭 AppArmor 的非特权用户命名空间限制：

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

<a id="synced-chatgpt-work"></a>

#### 通过 Work Cloud 使用本地计算机访问

对于使用 Work Cloud 的本地计算机访问的任务，OpenAI 的云端负责协调对话。沙箱限制取决于每一步在哪里运行：

- **云端执行：** Work 云端容器使用现有的 Work Cloud 策略。桌面浏览器的站点规则不会自动适用于云端浏览器。
- **本地执行：** 受支持的本地执行要求管辖已连接计算机上的步骤。

对于带本地访问的 Work 和 dots，当启用管理策略时，受支持的 Global 策略适用于共享的云端编排器。Work 云端容器和 dots 云端计算机使用各自的执行配置和要求。分别测试本地和云端执行，以确认每种环境中适用哪些控制。针对一种环境的策略不会授予对另一种环境的访问权限。

在策略内部，优先级从高到低依次是：特定操作系统的环境覆盖 → 全操作系统环境覆盖 → Global。即使低优先级策略更具体，高优先级策略也胜出。对于本地执行，MDM 和旧式受管设备要求优先于 Agent Security，后者优先于设备的系统要求文件。

字段级的合并规则和运行时限制见[受管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)，实际生效的文件和网络限制见 [Work 本地安全](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-local-security)和 [Work 云端安全](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security)。

</ContentModeSwitch>

## 权限如何工作

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

使用你所处界面的权限控制来改变 Codex 处理本地操作的方式。

审批决定 Codex 在操作前何时暂停，而沙箱决定命令可以访问哪些文件和网络资源。当审批提供不同范围时，例如批准一次或批准整个会话，选择能让任务继续的最窄范围。把项目边界作为默认；用单独的项目或工作树，而不是扩大跨无关仓库的访问。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

ChatGPT Work 在受管、隔离的环境中运行代码和 shell 命令。工作区策略和工具特定的控制决定哪些能力可用。当该设置可用时，用 **Settings > Data controls > Work network access** 管理代码和 shell 命令的网络访问。打开 **Allow public internet access** 让这些命令访问公共互联网。关闭时，命令只能访问受管允许列表中的必需主机名。

网页搜索、插件和远程浏览器有各自独立的控制。改动在当前代码或 shell 运行结束、Work 刷新其执行环境后生效。ChatGPT 网页版不提供本地 Codex 沙箱或审批模式选择器。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

在 ChatGPT 桌面应用中，使用输入框下方的权限控制。取决于你的配置，菜单可以包含 **Ask for approval**（请求审批）、**Approve for me**（替我批准，适用于符合条件的审批请求）、**Full access**（完全访问），以及具名或自定义的权限 profile。

<PermissionModeSelectorDemo
  client:load
  instructions="选择一个模式来浏览这个文档示例。这不会改变你的 ChatGPT 或 Codex 权限。"
/>

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在 CLI 中，输入
[`/permissions`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-update-permissions-with-permissions)
打开权限选择器并更改当前生效的权限 profile。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

在 IDE 扩展中，使用输入框下方的权限控制。取决于你的配置，菜单可以包含 **Ask for approval**（请求审批）、**Approve for me**（替我批准，适用于符合条件的审批请求）、**Full access**（完全访问），以及具名或自定义的权限 profile。

  
    

> 图示：IDE 扩展中的 Codex 审批模式选择器

  

</ContentModeSwitch>

<a id="configure-defaults"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## 配置默认值

若要每次都以相同行为开始，在 `config.toml` 中设置默认值。[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)说明它如何工作，[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)记录了 `sandbox_mode`、`approval_policy`、`approvals_reviewer` 和 `sandbox_workspace_write.writable_roots` 的确切键名。用这些设置决定智能体默认获得多少自主权、可以写入哪些目录、何时应暂停请求审批，以及由谁评审符合条件的审批请求。

概括来说，常见的沙箱模式有：

- `read-only`：智能体可以查看文件，但不能编辑文件，也不能在未经审批的情况下运行命令。
- `workspace-write`：智能体可以读取文件、在工作区内编辑，并在该边界内运行日常本地命令。这是本地工作的默认低摩擦模式。
- `danger-full-access`：智能体在无沙箱限制下运行。这移除了文件系统和网络边界，只应在你希望智能体以完全访问行动时使用。

常见的审批策略有：

- `on-request`：智能体默认在沙箱内工作，需要越界时询问。
- `never`：智能体不会停下来等待审批提示。

Codex 和 ChatGPT Work 不再支持把 `untrusted` 作为可选的审批策略。如果现有配置使用该值，见[从已废弃的 `untrusted` 审批策略迁移](https://learn.chatgpt.com/docs/agent-approvals-security#migrate-from-the-retired-untrusted-approval-policy)。

当审批是交互式的时候，你还可以用 `approvals_reviewer` 选择由谁评审：

- `user`：审批提示呈现给用户。这是默认值。
- `auto_review`：符合条件的审批提示交给评审智能体（见[自动评审](https://learn.chatgpt.com/docs/sandboxing/auto-review)）。

完全访问意味着把 `sandbox_mode = "danger-full-access"` 与 `approval_policy = "never"` 一起使用。相比之下，风险更低的本地自动化预设是 `sandbox_mode = "workspace-write"` 配合 `approval_policy = "on-request"`，或对应的 CLI 标志 `--sandbox workspace-write --ask-for-approval on-request`。然后你可以保留 `approvals_reviewer = "user"` 进行人工审批，或设置 `approvals_reviewer = "auto_review"` 进行自动审批评审。

如果你需要智能体跨多个目录工作，可写根（writable roots）让你扩展它能修改的位置，而不必完全移除沙箱。如果你需要更宽或更窄的信任边界，调整默认沙箱模式和审批策略，而不要依赖一次性的例外。

当某个工作流需要特定例外时，用[规则（rules）](https://learn.chatgpt.com/docs/agent-configuration/rules)。规则让你可以在沙箱之外允许、提示或禁止命令前缀，这往往比广泛扩大访问更合适。IDE 特定的设置入口见 [Codex IDE 扩展设置](https://learn.chatgpt.com/docs/developer-settings?surface=ide)。

自动评审（在可用时）不会改变沙箱边界。它是该边界上审批请求的一种可选 `approvals_reviewer`，例如沙箱升级、被阻止的网络访问，或仍需要审批的副作用工具调用。沙箱内已允许的操作无需额外评审即可运行。评审者的生命周期、触发类型、拒绝语义和配置细节见[自动评审](https://learn.chatgpt.com/docs/sandboxing/auto-review)。

平台细节见各平台的文档。原生 Windows 的设置、行为和故障排查见 [Windows](https://learn.chatgpt.com/docs/windows/windows-sandbox)。沙箱和审批的管理员要求及组织级约束见[智能体审批与安全](https://learn.chatgpt.com/docs/agent-approvals-security)。

</ContentModeSwitch>
