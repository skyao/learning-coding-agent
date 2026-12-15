---
title: "Codex 文档：远程连接"
linkTitle: "远程连接"
date: 2026-12-15
originalTitle: "Remote connections"
sourceUrl: "https://learn.chatgpt.com/docs/remote-connections"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 产品形态, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文含 WorkflowSteps 组件、锚点 HTML 和 Illustration 文字行，按抽取结果保留；未配图。已翻译。

**内容摘要**：Remote connections 让用户访问在另一台设备或机器上运行的工作：在 iOS 的 ChatGPT 移动 app 中打开 Codex，可与已连接的 Mac 或 Windows 设备上的 ChatGPT 或 Codex 对话协作，若移动 app 仍显示 Remote 则打开 Remote；也可从另一台支持远程控制的 ChatGPT 桌面 app 设备继续工作，或把 app 连接到 SSH 主机上的项目。移动访问要求主机运行 macOS 或 Windows 版 ChatGPT 桌面 app 并保持唤醒、在线、登录同一账号和工作区，工作区管理员可能需要启用 Remote Control access；设置时由桌面 app 生成二维码与手机配对，每个手机或受支持的桌面 app 设备都需与要控制的每个主机配对。原文写明自 June 8, 2026 起使用过的现有连接保持配对，未在该日期后使用过的连接需更新两端 app 并重新配对。连接的主机提供仓库文件、shell 命令执行、MCP 服务器、skills、浏览器访问和 Computer Use 等，电话端发送提示、批准和后续消息，sandbox 设置、安全控制和操作审批仍适用于已连接的会话。桌面 app 还可连接 SSH 主机项目并在远程文件系统和 shell 上运行对话，支持在本地与远程主机之间 Hand off 对话及其 Git 状态到 worktree；原文提示不要将 app-server transports 直接暴露在共享或公共网络，跨网络访问应使用 VPN 或 mesh networking 工具。

**保留理由**：该页是 Codex 远程连接官方文档，涵盖移动端配对、主机要求、SSH 主机接入、跨主机 handoff、认证网络暴露限制和故障排查，是远程运行环境形态的一手资料。

---

远程连接

远程连接（Remote connections）让你可以访问在另一台设备或机器上运行的工作。在 iOS 的 ChatGPT 移动 app 中打开 **Codex**，即可与已连接的 Mac 或 Windows 设备上的 ChatGPT 或 Codex 对话协作。如果你的移动 app 仍显示 **Remote**，请改打开它。你也可以从另一台运行 ChatGPT 桌面 app 的受支持设备继续工作，或者把该 app 连接到 SSH 主机上的项目。

远程访问使用已连接主机的项目、对话、文件、凭据、权限、插件、Computer Use、浏览器设置和本地工具。

## 通过 Work Cloud 和远程连接访问本地计算机

要在桌面端、移动端或网页端继续 Work 对话，请按照[跨设备继续对话](https://learn.chatgpt.com/docs/use-chatgpt-for-work#continue-work-across-devices)操作。Work Cloud 可以通过已连接的计算机使用经批准的本地资源。下面的说明介绍如何从 Codex 连接到桌面主机，或如何打开 SSH 主机上的项目。

## 远程可以做什么

- 在主机上的项目中开始新对话，或继续已有对话。
- 发送后续指令、回答问题，并引导正在进行的工作。
- 批准命令和其他操作。
- 查看输出、差异（diff）、测试结果、终端输出和截图。
- 在 ChatGPT 完成任务或需要你注意时收到通知。
- 在已连接的主机和对话之间切换。

接下来的几节介绍如何使用 ChatGPT 移动 app 访问桌面主机。要将 Codex 连接到 SSH 主机上的项目，请参见[连接到 SSH 主机](#connect-to-an-ssh-host)。

> 插图：ChatGPT 移动 app 中的移动连接设置界面

<a id="before-you-set-up-remote"></a>

## 设置移动访问之前

远程访问支持运行 macOS 和 Windows 版 ChatGPT 桌面 app 的主机。你可以从 iOS 或 Android 上的 ChatGPT 控制主机，或在 **Control other devices** 可用时从另一台 Mac 或 Windows 设备控制主机。可用性可能因推送批次而异。

请确保你具备：

- 要在 ChatGPT 账户和希望使用的工作区中拥有 Codex 访问权限。
- iOS 或 Android 设备上的最新版 ChatGPT 移动 app。如果你在 iOS 上看不到 **Codex**，或在仍使用该标签的 app 中看不到 **Remote**，请先更新 ChatGPT。
- 在保持唤醒、在线并登录同一账户和工作区的主机上运行的 macOS 或 Windows 最新版 ChatGPT 桌面 app。移动端设置从该 app 开始；你无法通过 Codex CLI 或 IDE 扩展来设置。
- 该账户或工作区所需的任何多因素认证（multi-factor authentication）、SSO 或通行密钥（passkey）配置。

如果你通过 ChatGPT 工作区使用 Codex，在你从手机连接之前，管理员可能需要启用 Remote Control 访问权限。

<a id="set-up-remote"></a>

## 设置移动访问

从要连接的主机上的 ChatGPT 桌面 app 开始。设置流程会为该主机启用远程访问，然后显示一个可从手机扫描的二维码（QR code）。该二维码会将那部手机与该主机配对。每部手机或每台受支持的桌面 app 设备都需要与它要控制的每台主机配对。

自 2026 年 6 月 8 日起使用过的现有连接会保持配对。如果你自 2026 年 6 月 8 日以来未使用过某个现有连接，请更新两端 app 并重新配对设备。

<WorkflowSteps variant="headings">

1. 在计算机上开始设置。

   在主机上打开 ChatGPT 桌面 app。前往 **Settings** > **Connections** > **Control this Mac or PC**，然后选择 **Set up** 或 **Add**。批准远程访问并完成任何要求的验证。

2. 扫描二维码。

   用手机扫描 app 显示的二维码。该码会打开 ChatGPT，让你完成移动 app 与主机的连接。

3. 在 ChatGPT 中完成设置。

   ChatGPT 会打开连接设置流程。确认使用相同的 ChatGPT 账户和工作区，然后完成任何要求的多因素认证、SSO 或通行密钥步骤。设置成功后，该主机会出现在 iOS 上的 **Codex** 中，或在移动 app 仍显示该标签时出现在 **Remote** 中。

4. 检查主机设置。

   在主机上的 app 中，使用 **Settings** > **Connections** 管理已连接的设备。你还可以选择是否让计算机保持唤醒、启用 Computer Use，或安装 Chrome 扩展。

</WorkflowSteps>

> 插图：允许设备控制这台 Mac 并保持唤醒的 Connections 控件。

## 选择要连接什么

从你已经使用 ChatGPT 的笔记本电脑或台式机开始。当你需要持续访问或不同环境时，再添加一台常开计算机或 SSH 主机。

### 

<Desktop width={17} height={17} />

你的笔记本电脑或台式机

连接已经安装桌面 app 的 Mac 或 Windows PC。这可以让你远程访问已经在使用的相同项目、对话、凭据、插件和本地设置。

如果那台计算机进入睡眠、失去网络连接或关闭 app，远程访问会停止，直到它重新可用。如果你把这台计算机用作主机设备，请保持其插电，并在可用时使用主机的连接设置让它保持唤醒。

在 Mac 笔记本电脑上，掀开上盖并连接电源时，远程访问可以保持可用。合上上盖时，还需要连接外接显示器。选择 **Sleep** 仍会停止远程访问。

在 Windows 主机上，请保持会话解锁并可用，以供使用 [Computer Use](https://learn.chatgpt.com/docs/computer-use) 的任务使用。Windows 上的 Computer Use 在前台运行，因此当你把主机桌面专门用于任务时，远程控制最适合用来启动工作或查看工作。

### 

<Storage width={17} height={17} />

专用的常开计算机

当你希望 ChatGPT 对运行时间更长的工作保持可访问时，使用一台专用的常开 Mac 或 Windows PC。

在该机器上安装 ChatGPT 或 Codex 应使用的项目、凭据、MCP 服务器、技能和工具。

### 

<Terminal width={17} height={17} />

远程开发环境

当项目已经位于远程环境中时，使用 SSH 主机或托管的远程开发环境。先让桌面 app 主机连接到该环境；你的手机仍然连接到同一台主机，而 ChatGPT 会在远程环境中使用其依赖项、安全策略和计算资源工作。

关于 SSH 设置详情，请参见[连接到 SSH 主机](#connect-to-an-ssh-host)。

对于常开计算机或远程主机上的浏览器或桌面任务，请在该主机上启用 Computer Use 并安装 Chrome 扩展。

## 哪些内容来自已连接的主机

你的手机向 ChatGPT 发送提示、批准和后续消息。已连接的主机提供 ChatGPT 所使用的环境。

这意味着：

- 仓库文件和本地文档来自已连接的主机。
- shell 命令在该主机或远程环境上运行。
- MCP 服务器、技能、浏览器访问和 Computer Use 来自该主机的配置。
- 已登录的网站和桌面 app 仅在主机能够访问它们时才可用。
- 沙箱设置、安全控制和操作审批仍适用于已连接的会话。

安全中继层（relay layer）让你的授权 ChatGPT 设备能够访问受信任的机器，而不会将它们直接暴露在公共互联网上。

## 从另一台设备接续工作

你可以从另一台已登录、运行 ChatGPT 桌面 app 并支持远程控制的设备继续工作。例如，如果你的笔记本电脑不可用，你可以先从手机在一台常开主机上开始对话，之后在笔记本电脑上打开 app 并继续同一对话。

在支持该功能的 Mac 或 Windows 设备上，使用 **Settings > Connections > Control other devices** 添加另一台主机。一台设备可以同时允许远程访问并控制另一台设备。

> 插图：用于从这台 Mac 控制另一台设备的 Connections 设置卡片。

## 连接到 SSH 主机

在 ChatGPT 桌面 app 中，添加来自 SSH 主机的远程项目，并针对远程文件系统和 shell 运行对话。远程项目对话会在远程主机上运行命令、读取文件并写入更改。

对于没有公共 IP 地址或入站 SSH 规则的 AWS 设置，请按照[设置开发机（Set up a dev box）](https://learn.chatgpt.com/docs/environments/dev-box)操作。

请让远程主机的配置符合你进行普通 SSH 访问时使用的相同安全要求：受信任的密钥、最小权限账户，以及不设未认证的公共监听器。

<WorkflowSteps variant="headings">

1. 将该主机添加到你的 SSH 配置中，以便 Codex 能自动发现它。

```text
   Host devbox
     HostName devbox.example.com
     User you
     IdentityFile ~/.ssh/id_ed25519
```

   Codex 从 `~/.ssh/config` 读取具体的主机别名，用 OpenSSH 解析它们，并忽略仅含模式的匹配主机。

2. 确认你能从运行 app 的机器通过 SSH 连接到该主机。

```bash
   ssh devbox
```

3. 在远程主机上安装并认证 Codex。

   该 app 会通过 SSH、使用远程用户的登录 shell 启动远程 Codex app 服务器。请确保 `codex` 命令在该 shell 中远程主机的 `PATH` 上可用。

4. 在 app 中打开 **Settings > Connections**，添加或启用该 SSH 主机，然后选择一个远程项目文件夹。

</WorkflowSteps>

> 插图：包含三台远程主机的 Connections SSH 列表。

<a id="hand-off-a-thread-between-hosts"></a>
<a id="hand-off-a-chat-between-hosts"></a>
<a id="hand-off-a-task-between-hosts"></a>

## 在主机之间移交对话

移交（Handoff）会在你的本地计算机和已连接的远程主机之间移动现有对话及其 Git 状态。用它可以在本地开始工作，在远程计算机上的 worktree 中继续，之后再把对话带回来。

在移交对话之前，请连接目标主机并在该主机上为同一个 Git 仓库保存一个项目。如果项目是仓库的子目录，请在两端主机上保存相同的子目录。Codex 只会显示具有匹配的已保存项目的目标。

要移交对话：

1. 在桌面 app 中打开对话。
2. 在对话页脚中，选择当前运行位置，然后选择目标主机。将远程对话移交回本地计算机时，选择 **This computer**。
3. 检查目标和分支，然后选择 **Hand off**。

Codex 会在目标主机上创建或复用一个 worktree，转移对话和 Git 状态，并把该对话切换到那台主机。如果对话正在运行，移交会在转移前中断当前回复。

你也可以在另一个对话中让 Codex 把某个指定名称的对话移交给已连接的主机。Codex 无法移交发出请求的那个对话，也不支持移交给 Codex 云环境。

## 身份验证与网络暴露

远程连接使用 SSH 来启动和管理远程 Codex app 服务器。不要将 app-server 传输直接暴露在共享或公共网络上。

如果你需要访问当前网络之外的远程机器，请使用 VPN 或网状网络（mesh networking）工具，而不是将 app 服务器直接暴露到互联网。

## 故障排查

### 手机上看不到主机

确认主机上的桌面 app 正在运行、你已启用 **Allow other devices to connect**，并且两台设备使用相同的 ChatGPT 账户和工作区。如果你自 2026 年 6 月 8 日以来未使用过该连接，请更新两端 app 并重新配对设备。

### 重新登录后 Remote Control 处于关闭状态

退出登录 ChatGPT 会关闭 **Remote Control**，但不会移除你已有的设备配对。重新登录后，请开启 **Remote Control** 以恢复之前的连接状态。

如果你在开启 **Remote Control** 并选择 **Add** 后看到错误，请在主机上重启 ChatGPT 桌面 app，然后重试。

### 审批请求没有出现

在 iOS 的 ChatGPT 移动 app 中打开 **Codex**。如果你的移动 app 仍显示 **Remote**，请改打开它。确认手机和主机使用相同的 ChatGPT 账户和工作区，然后再次扫描二维码，或从主机重新开始设置。如果你使用 ChatGPT 工作区，请让管理员确认他们已启用 Remote Control 访问权限。

### 远程会话断开连接

检查主机是否进入睡眠、失去网络连接或关闭了 app。在 ChatGPT 工作期间，请让主机保持唤醒并保持连接。

### 身份验证阻碍设置

完成设置过程中显示的账户或工作区身份验证提示。如果你的组织要求 SSO、多因素认证或通行密钥，请先完成该流程再重试。如果设置仍然失败，请让工作区管理员确认他们已启用 Remote Control 访问权限。

## 另请参见

- [ChatGPT 桌面 app](https://learn.chatgpt.com/docs/app)
- [功能](https://learn.chatgpt.com/docs/features)
- [ChatGPT 桌面 app 设置](https://learn.chatgpt.com/docs/reference/settings)
- [Computer Use](https://learn.chatgpt.com/docs/computer-use)
- [Chrome 扩展](https://learn.chatgpt.com/docs/chrome-extension)
- [命令行选项](https://learn.chatgpt.com/docs/developer-commands?surface=cli)
- [身份验证](https://learn.chatgpt.com/docs/auth)
