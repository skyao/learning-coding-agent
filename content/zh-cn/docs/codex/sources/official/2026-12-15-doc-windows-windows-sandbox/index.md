---
title: "Codex 文档：Windows 沙箱"
linkTitle: "Windows 沙箱"
date: 2026-12-15
originalTitle: "Windows sandbox"
sourceUrl: "https://learn.chatgpt.com/docs/windows/windows-sandbox"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文含插图文字说明（Illustration: ...）和一段未渲染的 CodexCallout 组件源码（第 30-35 行），无图片文件；FAQ 中部分内容为多行排版保留原样。已翻译。

**内容摘要**：文档说明在 Windows 上使用 Codex 的原生沙箱：ChatGPT 桌面应用、CLI 和 IDE 扩展可用 Windows 沙箱原生运行于 PowerShell，无需 WSL 或虚拟机，同时执行文件系统和网络权限限制。Codex 支持三种 Windows 沙箱实现：推荐的 mxc（原生进程隔离，无需管理员批准的设置）、旧版回退 elevated（需要管理员批准的设置）和 unelevated（网络隔离较弱，不支持 denied read paths）。文档介绍通过 config.toml 的 features.prefer_mxc 启用 MXC、用 requirements.toml 的 windows.allow_mxc = false 禁止 MXC、配置旧版回退和管理员限制 allowed_sandbox_implementations，并说明 MXC 引入于 Windows 11 24H2 (build 26100.9278) 和 25H2 (build 26200.9278)、可在 Codex CLI 0.162.0 及更高版本检测兼容性。还介绍 IT 主导的 elevated 沙箱预配置、Windows 版本支持矩阵、权限说明和 沙箱故障排查与诊断信息收集。

**保留理由**：这是 Codex Windows 原生沙箱的官方说明，给出三种沙箱实现、MXC 的配置与兼容性、企业 requirements.toml 管控和排障条目，是已收资料中没有的 Windows 运行环境细节。

---

Windows 沙箱

在 Windows 上，你可以使用原生 [ChatGPT 桌面应用](https://learn.chatgpt.com/docs/windows/windows-app)、[CLI](https://learn.chatgpt.com/docs/codex/cli) 或 [IDE 扩展](https://learn.chatgpt.com/docs/codex/ide) 来使用 Codex。

Windows 上的 ChatGPT 桌面应用支持核心工作流，例如并行对话、工作树（worktree）、定时任务、Git 功能、内置浏览器、文件预览、插件和技能。

该应用可以在 PowerShell 中借助 Windows 沙箱原生运行，而无需 WSL 或虚拟机。这让 Codex 保持在 Windows 原生工作流中，同时强制执行有边界的文件系统和网络权限。

有关企业安装，见 [Windows 部署指南](https://learn.chatgpt.com/docs/enterprise/windows-deployment)。

  

> 插图：ChatGPT 桌面应用在消息输入框上方显示的 Windows 沙箱设置提示

  <CodexCallout
    href="/codex/windows/windows-app"
    title="在 Windows 上使用 ChatGPT 桌面应用"
    description="通过原生 Windows 应用跨项目工作、运行并行对话，并在同一处审阅结果。"
    iconSrc="/images/codex/codex-banner-icon.webp"
  />

Codex 支持三种 Windows 沙箱实现：

- `mxc`：在兼容的 Windows 设备上推荐的沙箱。使用原生进程隔离，无需管理员批准的设置、额外的 Windows 账号或本地防火墙规则。
- `elevated`：当 MXC 不可用或被禁用时首选的旧版回退方案。需要管理员批准的设置。沙箱中的命令以非管理员权限运行。
- `unelevated`：当 elevated 设置不可用且组织策略允许时使用的旧版回退方案。其网络隔离弱于 `elevated`，并且不支持拒绝读取路径（denied read paths）。

## 配置 Windows 沙箱

Windows 沙箱对命令及其子进程强制执行当前生效的文件系统和网络权限。权限配置文件（permission profile）决定哪些路径可读或可写，以及是否允许网络访问。审批策略（approval policy）单独控制 Codex 何时请求以更大权限运行命令。见[沙箱与审批](https://learn.chatgpt.com/docs/agent-approvals-security)。

### 启用 MXC

对于消费者账号，当设备支持时，桌面应用会自动优先使用 MXC。对于企业部署或独立 CLI 使用，你可以通过以下配置启用相同行为。

在 `config.toml` 中：

```toml
[features]
prefer_mxc = true
```

设置 `prefer_mxc = true` 后，当设备和策略支持时，Codex 会对 Windows 命令使用 MXC。
否则，它使用现有的旧版选择与设置流程。

对于设备支持情况或策略存在差异的企业，请把 `windows.sandbox` 保留为你的组织允许的旧版实现（`elevated` 或 `unelevated`），[作为回退](#configure-a-legacy-fallback)。

管理员可以把这份配置作为默认值分发，或通过 `requirements.toml` 强制 `features.prefer_mxc = true`。两者都允许回退到旧版实现。关于默认值与要求的区别，见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)。

### 保持 MXC 禁用

如需在组织中阻止使用 MXC，请将以下内容添加到托管的 `requirements.toml`：

```toml
[windows]
allow_mxc = false
```

这会同时阻止自动选择 MXC 和显式设置 `windows.sandbox = "mxc"`。现有的旧版沙箱设置和要求仍然适用。

### MXC 兼容性

主机必须已经具备所需的 Microsoft Execution Containers（MXC）能力，Microsoft 正在逐步向 Windows 11 设备推出这些能力。Microsoft 在 **Windows 11 24H2（build 26100.9278）** 和 **25H2（build 26200.9278）** 中引入了 MXC 进程隔离。使用以下命令验证你的设备是否支持 MXC。

在 Codex CLI 0.162.0 及更高版本中，你可以针对单条命令测试 MXC，而无需更改已保存的沙箱选择。在你的项目目录中运行：

```powershell
codex -c windows.sandbox=mxc sandbox --include-managed-config --permission-profile :workspace -- cmd.exe /d /c echo MXC_OK
$LASTEXITCODE
```

预期输出为 `MXC_OK`，退出码为 `0`。这会检查在工作区权限配置文件和托管要求下命令能否启动。

如果所需的原生能力不可用或策略阻止 MXC，显式选择 `windows.sandbox = "mxc"` 会失败。

注意以下兼容性限制：

- 托管网络要求实际生效 `allow_local_binding = true`。MXC 允许与宿主机回环（loopback）上的服务建立进出连接。代理域名规则仍适用于经代理的流量，但代理额外的私有网络目标检查被移除。
- 当前台命令退出时，其余子进程会停止。请测试依赖脱离进程（detached）开发服务器的工作流。
- 拒绝读取（deny-read）通配模式使用每个沙箱进程启动时匹配的文件，与 Linux 和 WSL 上相同。之后创建的匹配文件，如果该运行进程的其他权限允许访问，则仍可读取。长时间运行的 shell、脚本、监视器和开发服务器在其生命周期内保留该快照，而不是整个 Codex 会话。见[拒绝读取通配符的时机](https://learn.chatgpt.com/docs/permissions#deny-reads-with-exact-paths-or-globs)。

### 配置旧版回退

在 `config.toml` 中选择回退实现：

```toml
[windows]
sandbox = "elevated" # or "unelevated"
```

`elevated` 是首选的旧版回退方案。它使用专用的低权限沙箱用户、文件系统权限边界、防火墙规则，以及沙箱中运行的命令所需的本地策略更改。

与 MXC 一样，`elevated` 在每个沙箱进程启动时枚举拒绝读取通配模式的匹配项。之后创建的匹配文件，如果该运行进程的其他权限允许访问，则仍可读取。关于这对长时间运行进程的影响，见[拒绝读取通配符的时机](https://learn.chatgpt.com/docs/permissions#deny-reads-with-exact-paths-or-globs)。

`unelevated` 是一种旧版回退方案。它使用基于当前用户派生的受限 Windows 令牌运行命令，应用基于 ACL 的文件系统边界，并使用环境级别的离线控制，而不是专用的离线用户防火墙规则。它提供的网络隔离弱于 `elevated`，且不支持拒绝读取路径，但当管理员批准的设置在本地或企业策略下被阻止时仍然有用。

当设备和策略支持时使用 MXC。否则优先使用 `elevated`，把 `unelevated` 作为次级回退。

企业管理员可以通过 [`requirements.toml`](https://learn.chatgpt.com/docs/enterprise/managed-configuration#admin-enforced-requirements-requirementstoml) 限制 Codex 可以使用的旧版沙箱实现：

```toml
[windows]
allowed_sandbox_implementations = ["elevated"]
```

此示例允许 `elevated` 并阻止回退到 `unelevated`。当 MXC 可用时，它不会限制 `mxc`。其他托管权限和网络要求仍然适用。若要允许任意一种旧版实现，请同时包含两个值；未选择模式时，Codex 优先使用 `elevated`。

可支持的值见 [`requirements.toml` 参考](https://learn.chatgpt.com/docs/config-file/config-reference#requirementstoml)。若要同时阻止 MXC，请使用单独的 [`windows.allow_mxc` 要求](#keep-mxc-disabled)。

默认情况下，两种旧版沙箱模式还会使用一个私有桌面，以增强 UI 隔离。

### 由 IT 主导的旧版 elevated 沙箱预配置

对于没有本地管理员权限的员工，IT 可以在员工启动 Codex 之前安装 CLI 并预配置 elevated 沙箱。在提权的部署进程中运行：

```powershell
codex sandbox setup --elevated --user 'DOMAIN\alice' --codex-home 'C:\Users\alice\.codex'
```

把身份和路径替换为员工的 Windows 身份和 `CODEX_HOME`。该命令读取该用户的配置、预配置沙箱，并保存 `windows.sandbox = "elevated"`。随后员工即可在普通终端中运行 Codex。

### 沙箱权限

以完全访问模式（full access mode）运行 Codex 意味着 Codex 不受你的项目目录限制，可能会执行无意的破坏性操作，导致数据丢失。为了更安全地自动化，请保留沙箱边界，并对特定例外使用[规则](https://learn.chatgpt.com/docs/agent-configuration/rules)，或把[审批策略设为从不询问](https://learn.chatgpt.com/docs/agent-approvals-security#run-without-approval-prompts)，让 Codex 根据你的[审批与安全设置](https://learn.chatgpt.com/docs/agent-approvals-security)尝试在不请求提权的情况下解决问题。

### Windows 版本支持矩阵

| Windows 版本 | 支持级别 | 说明 |
| --- | --- | --- |
| Windows 11 | 推荐 | Codex 在 Windows 上的最佳基线。如果你要统一企业部署，请使用它。 |
| 较新且完全更新的 Windows 10 | 尽力支持 | 可以使用，但可靠性低于 Windows 11。对于 Windows 10，Codex 依赖现代控制台支持，包括 ConPTY。实际上，需要 Windows 10 版本 1809 或更高版本。 |
| 较旧的 Windows 10 版本 | 不建议 | 更可能缺少 ConPTY 等必需的控制台组件，也更可能在企业环境中失败。 |

附加的环境假设：

- 应可使用 `winget`。如果缺失，请在设置 Codex 之前更新 Windows 或安装 Windows 包管理器。
- 旧版 `elevated` 沙箱依赖管理员批准的设置。
- 即使操作系统版本本身可接受，部分企业托管设备也会阻止所需的设置步骤。
- MXC 还要求[MXC 兼容性](#mxc-compatibility)中所述的原生能力；此矩阵并不确定某台具体设备上 MXC 是否可用。

### 检查沙箱读取权限

当命令无法读取某个目录时，请检查当前生效的权限配置文件、托管要求以及 Windows 文件权限。在 CLI 中，使用 `/status` 和 `/debug-config` 检查当前会话和配置。请让管理员审查托管限制，而不是禁用沙箱。

默认使用原生 Windows 沙箱。当你需要 Linux 原生工具、你的工作流已经运行在 WSL2 中，或可用的原生 Windows 实现无法满足需求时，选择 [WSL](https://learn.chatgpt.com/docs/windows/wsl)。

## 故障排查与常见问题

如果你正在排查一台托管的 Windows 机器，请先确认原生沙箱模式、Windows 版本以及 Codex 显示的任何策略错误。对于 MXC，请检查[兼容性](#mxc-compatibility)和实际生效的网络策略。旧版沙箱问题可能来自设置、登录权限或文件系统权限。

### 我的旧版沙箱设置失败了

如果 Codex 无法完成 `elevated` 沙箱设置，最常见的原因有：

- Windows UAC 或管理员提示被拒绝，
- 机器不允许创建本地用户或组，
- 机器不允许更改防火墙规则，
- 机器阻止了沙箱用户所需的登录权限，
- 或其他企业策略阻止了部分设置流程。

可尝试的做法：

1. 如果你的环境允许，重试 `elevated` 沙箱设置并批准管理员提示。
2. 如果公司笔记本电脑阻止了此操作，请询问 IT 团队该机器是否允许管理员批准的设置流程来创建本地用户/组、配置防火墙以及授予所需的沙箱用户登录权限。
3. 如果设置仍然失败且托管策略允许，请在问题调查期间使用 `unelevated`。

### Codex 把我切换到了 unelevated 沙箱

`unelevated` 实现可以在配置中被选择，或在 `elevated` 设置不可用时作为回退使用。

- Codex 仍可在沙箱模式下运行。
- 它仍会应用基于 ACL 的文件系统边界，但不使用 `elevated` 中独立的沙箱用户边界，且网络隔离较弱。
- 这是一个有用的回退方案，但不是首选的企业长期配置。

对于托管的企业笔记本电脑，请先检查 [MXC 兼容性](#mxc-compatibility)。如果 MXC 不可用或被禁用，请让 IT 团队预配置 `elevated`。

### 我看到 Windows 错误 1385

如果沙箱命令以错误 `1385` 失败，说明 Windows 拒绝了沙箱用户启动该命令所需的登录类型。

实际上，这通常意味着 Codex 成功创建了沙箱用户，但 Windows 策略仍在阻止这些用户启动沙箱命令。

处理方法：

1. 询问 IT 团队设备策略是否向 Codex 创建的沙箱用户授予所需的登录权限。
2. 如果问题只影响部分机器或团队，请比较组策略或 OU 的差异。
3. 如果你需要立即继续工作，请在策略问题调查期间使用 `unelevated` 沙箱。
4. 发送 `CODEX_HOME/.sandbox/sandbox.log`，并附上你的 Windows 版本和对故障的简短描述。

### Codex 警告某些文件夹可被 Everyone 写入

Codex 可能会警告某些文件夹可被 `Everyone` 写入。

如果看到此警告，说明这些文件夹的 Windows 权限过于宽泛，沙箱无法完全保护它们。

处理方法：

1. 查看 Codex 在警告中列出的文件夹。
2. 如果你的环境适合，移除这些文件夹的 `Everyone` 写入权限。
3. 修正这些权限后，重启 Codex 或重新运行沙箱设置。

如果不确定如何更改这些权限，请向 IT 团队求助。

### 沙箱命令无法访问网络

取决于所使用的权限模式，部分 Codex 对话会有意在不具备出站网络访问的情况下运行。

如果任务因无法访问网络而失败：

1. 检查该任务是否本应在禁用网络的情况下运行。
2. 如果你原本预期可以访问网络，请重启 Codex 后重试。
3. 如果问题持续出现，请收集沙箱日志，以便团队检查该机器是否处于部分或损坏的沙箱状态。

### 沙箱之前正常，后来停止工作

这可能发生在以下变化之后：

- 移动仓库或工作区，
- 更改机器权限，
- 更改 Windows 策略，
- 或其他系统配置更改。

可尝试的做法：

1. 重启 Codex。
2. 对于 MXC，重新执行[兼容性探测](#mxc-compatibility)并检查实际生效的网络策略。对于旧版 `elevated` 实现，重新尝试沙箱设置。
3. 如果需要旧版沙箱且托管策略允许，请使用 `unelevated` 作为临时回退。
4. 收集沙箱日志供审查。

### 我需要向 OpenAI 发送诊断信息

如果仍有问题，请发送：

- `CODEX_HOME/.sandbox/sandbox.log`

附带以下信息也很有帮助：

- 你尝试做什么的简短描述，
- 所选的实现：`mxc`、`elevated` 或 `unelevated`，
- 应用中显示的任何错误消息，
- 你是否看到 `1385` 或其他 Windows 或 PowerShell 错误，
- 你的 Windows 内部版本号，
- 以及你使用的是 Windows 11 还是 Windows 10。

不要发送：

- `CODEX_HOME/.sandbox-secrets/` 的内容

### IDE 扩展已安装但无响应

你的系统可能缺少某些原生依赖所需的 C++ 开发工具：

- Visual Studio Build Tools（C++ 工作负载）
- Microsoft Visual C++ Redistributable（x64）
- 使用 `winget`，运行 `winget install --id Microsoft.VisualStudio.2022.BuildTools -e`

安装后完全重启 VS Code。
