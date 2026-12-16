---
title: "自托管 worker 的 computer use 与桌面共享"
linkTitle: "computer use 配置"
date: 2026-12-16
originalTitle: "Computer use and desktop sharing"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/computer-use"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：自托管 worker 可通过 `--computer-use` 启用 computer use，让 agent 点击、输入、截图并操作 UI，安装 Chrome 或 Chromium 时可驱动浏览器，支持 macOS、Linux 和 x64 Windows，适用于 My Machines 与 pools；`--share-desktop` 则让授权查看者观看或控制桌面。两项功能都是显式开启，服务端不会启用；macOS 使用 Cursor Computer Use 辅助应用并需授予 Accessibility 和 Screen Recording，Linux 使用 X11 显示并默认在无头机器上启动 TigerVNC/Xfce 托管桌面，Windows 需要 Windows 10 版本 2004 或更高、Windows 11、Windows Server 2022 或更高以及 `cursor-agent` 版本 `2026.12.04` 或更高。桌面共享在 Linux 默认 `view_and_control`，在 macOS 默认 `view`，像素仅通过 worker 既有的出站连接传输，不开放入站端口。Windows 上 computer use 不驱动锁屏、UAC 提示或管理员窗口，同一时间只运行一个桌面任务，且不支持桌面共享、`--display` 和屏幕录制。

**保留理由**：记录了自托管桌面控制与共享的启用标志、跨平台权限要求、显示选择、Windows 版本门槛与限制。

---

计算机操作（computer use）与桌面共享（desktop sharing）

计算机操作让[自托管机器（Self-Hosted Machines）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted)工作进程（worker）上的智能体可以点击、输入、截图，并操作带界面的应用。当工作进程安装了 Chrome 或 Chromium 时，智能体还可以驱动浏览器。它适用于 macOS、Linux 和 x64 [Windows](#windows) 工作进程，覆盖 [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines) 和[池（pools）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)两种用法。桌面共享让授权查看者可以从 Grok Build 观看或接管 Linux 智能体桌面。关于托管云智能体（Cloud Agents）上的产品行为，见[能力（Capabilities）](https://docs.grok.com/build/agents-window/cloud-agent/capabilities)。

> [!NOTE]
>
> 本页命令使用 `cursor-agent worker`，它从 `https://cursor.com/install` 安装。按照本指南操作前，请先运行 `cursor-agent update`。`grok worker` 并不总是接受 `--computer-use`、`--display` 或 `--share-desktop`，因此不要用它替代。其他所有工作进程选项记录在[工作进程命令参考（Worker command reference）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/worker-reference)下。

> [!NOTE]
>
> 这两项功能都是显式开启的，服务器绝不会启用它们。计算机操作和桌面共享（`--share-desktop`）都可以在 macOS 和 Linux 工作进程上运行。计算机操作还可在 x64 Windows 工作进程上运行，桌面共享则不能。在 macOS 上，共享会显示机器的真实桌面，除非你允许控制，否则为只读观看。

## 启用计算机操作

用 `--computer-use` 启动工作进程。工作进程标志放在 `start` 之前：

```bash
cursor-agent worker --computer-use start
```

池工作进程使用相同的标志：

```bash
cursor-agent worker --pool gpu --computer-use start
```

接下来发生什么取决于操作系统。在 macOS 上，工作进程通过名为 **Cursor Computer Use** 的辅助应用驱动已登录的桌面会话，你需要授予它两项 macOS 隐私权限。在 Linux 上，工作进程使用 X11 显示，并且需要先安装桌面软件包。在 Windows 上，工作进程通过同一个辅助应用驱动已登录的桌面会话，无需授予权限；见 [Windows](#windows)。

在 Enterprise 团队中，管理员可以在[团队设置](https://grok.com/dashboard/workspace-settings?section=mcp-configuration)的 **MCP Configuration** 下通过 **Computer Use** 开关关闭计算机操作。该开关默认开启。当它关闭时，或者团队的所有 MCP 服务器都被禁用时，即使工作进程使用 `--computer-use` 运行，你工作进程上的智能体启动时也不会启用计算机操作。

## macOS

在 macOS 上，计算机操作通过 **Cursor Computer Use** 运行，这是一个由 CLI 为你管理的小型辅助应用。它会点击、输入并捕获工作进程所在桌面会话的屏幕。工作进程上不需要 Grok Build 桌面应用。

* **由 CLI 安装。** 在 Mac 上第一次运行 `cursor-agent worker --computer-use start` 时，会从 `downloads.cursor.com` 下载 Cursor Computer Use，若缺失则安装为 `~/.cursor/cursor-computer-use/Cursor Computer Use.app`。
* **单一应用标识。** Bundle identifier `co.anysphere.cursor-computer-use`，由 Apple Team ID `DCNK4UB866` 签名。它不同于 `--share-desktop` 使用的 **Cursor Agent Helper**（`co.anysphere.cursor.agent-helper`）。
* **需要已登录的桌面。** 工作进程使用运行它的 macOS 用户的登录 GUI 会话。`--display` 和虚拟显示仅适用于 Linux。
* **需要两项权限。** macOS 要求为 Cursor Computer Use 授予**辅助功能（Accessibility）**（移动鼠标和输入）和**屏幕录制（Screen Recording）**（截图）。工作进程不会替你检查或请求这些权限。在你授予之前，智能体的点击和截图会失败。

### 安装 Cursor Computer Use

1. **以计算机操作启动工作进程**

   以将运行工作进程的用户登录 Mac，然后启动它：

   ```bash
   cursor-agent worker --computer-use --name "build-mac-01" start
   ```

   对于池工作进程，添加 `--pool`：

   ```bash
   cursor-agent worker --pool --computer-use start
   ```

   首次启动会在缺失时安装 Cursor Computer Use，随后 macOS 会提示授予权限。

2. **向 Cursor Computer Use 授予辅助功能和屏幕录制权限**

   打开**系统设置 → 隐私与安全性（Privacy & Security）**。在**辅助功能（Accessibility）**下打开 **Cursor Computer Use**。在**屏幕与系统音频录制（Screen & System Audio Recording）**（旧版 macOS 称为**屏幕录制（Screen Recording）**）下打开 **Cursor Computer Use**。

   将权限授予 **Cursor Computer Use**，而不是 Terminal、你的 shell 或 Grok Build 应用。你已授予这些应用的权限不会转移过来。如果 macOS 在授予屏幕录制权限后要求你退出并重新打开应用，请停止并重新启动工作进程。

3. **验证安装和权限**

   ```bash
   cursor-agent worker debug
   ```

   报告会确认 Cursor Computer Use 已安装。它不会报告权限状态，因此也要测试这一点：启动工作进程，从 [Grok Build Web 应用](https://cursor.com/agents)发送一个任务，要求智能体打开浏览器、访问页面并截图。当两项权限都已就位时，截图会显示在聊天中。

> [!NOTE]
>
> macOS 15（Sequoia）及更高版本会定期要求已登录用户为直接捕获屏幕的应用重新确认屏幕录制权限。如果长期运行的工作进程上截图停止工作，请在 GUI 会话中查找待处理的「Allow For One Month」提示并批准它，然后再次运行 `cursor-agent worker debug`。

### 以正确方式授予权限

两项权限都由已登录用户授予特定应用。以下几条规则可让设置在重启、更新和批量部署后继续有效：

* **授予 Cursor Computer Use。** macOS 将每项权限绑定到应用的 bundle identifier（`co.anysphere.cursor-computer-use`）和代码签名要求。向 Terminal、iTerm、`agent`、Grok Build 或 Cursor Agent Helper 授予辅助功能或屏幕录制权限，对计算机操作没有任何作用。
* **以工作进程的用户身份授予。** 在授予权限或制作快照之前，先以运行工作进程的 macOS 账户登录。屏幕录制批准属于该用户账户。
* **保持桌面会话存活。** 工作进程需要已登录的 GUI 会话。在无人值守重启的机器上，为工作进程用户开启自动登录，并在**系统设置 → 锁定屏幕（Lock Screen）**和**节能（Energy）**中保持显示器唤醒。
* **让 CLI 管理应用。** 仅通过 `cursor-agent worker --computer-use start` 安装和更新 Cursor Computer Use。不要复制、重新签名或重新构建该应用；更改签名标识会让 macOS 把它当作新应用，你的授权将不再生效。
* **更改后重新测试。** 在 macOS 升级或替换 Cursor Computer Use 的 CLI 更新之后，再次运行截图任务。

> [!WARNING]
>
> 不要用脚本绕过这些提示。编辑 macOS 隐私数据库或禁用系统完整性保护（System Integrity Protection）会破坏 Mac 依赖的保护机制，且不受支持。请改用系统设置或 MDM 描述文件。

### 使用你自己部署的应用包

如果你的 MDM 或镜像流程已将 Cursor Computer Use 放置在机器上，请让工作进程指向该应用包，而不是让 CLI 下载一个。将 `cursor-agent worker` 进程环境中的 `CUA_SERVICE_APP`（例如在启动它的 launchd plist 中）设置为该 `.app` 包的路径。工作进程会使用该应用包并跳过下载。

授权取决于应用的代码签名标识和安装位置。如果你让 `CUA_SERVICE_APP` 指向不同位置的应用包，或换成由不同标识签名的构建，macOS 会把它视为新应用，并再次询问辅助功能和屏幕录制权限。

### 用 MDM 管理权限

如果你的 Mac 已加入 MDM，请为 Cursor Computer Use 构建隐私首选项策略控制（Privacy Preferences Policy Control，PPPC）描述文件。Grok Build 目前不提供 `.mobileconfig`。Apple 限制了描述文件对各项权限能做的事：

| 权限 | 描述文件支持 | 做法 |
|---|---|---|
| 辅助功能（Accessibility） | 在大多数 macOS 版本上，描述文件可以静默允许它。Apple 从 macOS 26.2 起弃用对辅助功能的静默允许。 | 在 `Accessibility` 服务下为 `co.anysphere.cursor-computer-use` 设置 `Allowed`。在 macOS 26.2 及更高版本上，请计划由用户在系统设置中批准。 |
| 屏幕录制（Screen Recording） | 描述文件无法允许它。Apple 要求由人在系统设置中批准。 | 在 `ScreenCapture` 服务下为 `co.anysphere.cursor-computer-use` 设置 `AllowStandardUserToSetSystemService`，使标准（非管理员）用户无需管理员密码即可批准。 |

每个 payload 条目都需要 bundle identifier、Team ID（`DCNK4UB866`）和代码要求。从 CLI 安装的应用中读取代码要求，使其与你部署的构建匹配：

```bash
codesign -d -r - ~/.cursor/cursor-computer-use/Cursor\ Computer\ Use.app
```

由于屏幕录制始终需要人工批准，请按每个镜像一次批准来规划，而不是每台机器一次。见下一节。

### 准备批量机器：授权一次，然后制作镜像

权限持久保存在机器上，因此在模板 Mac 上授予一次、验证其有效，然后制作快照。只要应用、其路径和已登录用户保持不变，从该镜像恢复的每个工作进程启动时就已准备好计算机操作。流程是授予、验证、快照。

1. **准备模板**

   以工作进程的用户登录。安装 CLI 并登录，或设置池 API 密钥。为该用户启用自动登录，使重启后桌面会话存在。

2. **安装并授权**

   运行一次 `cursor-agent worker --computer-use start`，让 CLI 安装 Cursor Computer Use。向 Cursor Computer Use 授予辅助功能和屏幕录制权限，或推送你的 PPPC 描述文件并批准屏幕录制。停止工作进程。

3. **验证**

   ```bash
   cursor-agent worker debug
   ```

   确认报告显示 Cursor Computer Use 已安装。然后启动工作进程并运行一个截图并点击应用中某处的任务。只有当截图返回且点击生效时才继续；仅 `cursor-agent worker debug` 不能证明权限已授予。

4. **制作快照**

   从该状态制作 VM 快照或磁盘镜像。为每个工作进程恢复它，并在 `launchd` 或你的进程管理器下以 `--computer-use` 启动工作进程。

在以下情况重新授权并重新制作快照：

* CLI 更新将 Cursor Computer Use 替换为签名标识已更改的构建。在你再次授权前，截图和点击会失败。
* 工作进程以不同于授予权限用户的 macOS 用户运行。
* 你将模板升级到新的 macOS 主版本。再次运行截图测试，如果失败则再次授权。

## Linux

在 Linux 上，计算机操作使用 X11 显示。工作进程会复用你已在运行的显示，或创建自己的显示。

### 安装依赖

在每个 Linux 工作进程上安装桌面软件包。Grok Build 不会替你安装系统软件包：

```bash
sudo apt-get install -y --no-install-recommends \
  dbus-x11 ffmpeg tigervnc-standalone-server \
  x11-utils x11-xserver-utils xdotool xfce4
```

`xdotool`、`ffmpeg` 和 X11 工具始终是必需的。当工作进程自行创建桌面时需要 `tigervnc-standalone-server` 和 `xfce4`：无头机器上用于计算机操作的托管显示，以及桌面共享所用的隔离桌面。

安装 Chrome 或 Chromium（可选，推荐）以支持浏览器计算机操作。

对于[池（pools）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)，将软件包烘入工作进程镜像，使每台机器启动时就绪。

### 选择 X11 显示

工作进程按以下顺序解析计算机操作使用的显示：

1. **`--display <display>`。** 要求已有 X11 显示，例如 `:0`。如果显示不可达，工作进程启动会失败，而不会回退。
2. **继承的 `DISPLAY`。** 未指定 `--display` 时，工作进程复用环境中可达的 `DISPLAY`。如果不可达，工作进程回退到托管桌面。
3. **托管桌面。** 未配置显示时，工作进程启动自己的 TigerVNC 桌面并运行 Xfce 会话。这是无头机器上的默认行为，需要 `tigervnc-standalone-server` 和 `xfce4` 软件包。

```bash
# Reuse a desktop you already run
cursor-agent worker --computer-use --display :0 start

# Let the worker create a managed desktop (headless machines)
cursor-agent worker --computer-use start
```

WSL 内的工作进程是例外：没有 `--display` 时它绝不使用 Linux 桌面。在 x64 机器的 WSL 2 中，它驱动 Windows 桌面；在 arm64 或 WSL 1 中，它启动时不启用计算机操作。见 [WSL 中的工作进程](#workers-in-wsl)。

### 共享智能体桌面

桌面共享与计算机操作相互独立，可在 Linux 和 macOS 工作进程上使用。要让授权查看者从 Grok Build 观看或控制工作进程的桌面，请添加 `--share-desktop`：

```bash
cursor-agent worker --computer-use --share-desktop start
```

`--share-desktop` 接受可选模式：`view` 或 `view_and_control`。在 `view` 下，查看者可实时观看桌面但不能发送鼠标或键盘输入，Grok Build 也不会向他们提供 **Take control**。在 `view_and_control` 下，查看者可以接管控制。未指定模式时，默认值取决于平台所共享的内容：

* **Linux** 默认为 `view_and_control`。工作进程共享它创建的隔离智能体桌面，而非机器自身的会话，并且需要 `tigervnc-standalone-server`。机器上的故障关闭（fail-closed）输入过滤器会强制执行控制权限，剪贴板传输保持阻止状态。
* **macOS** 默认为 `view`，因为工作进程共享机器的真实桌面：运行工作进程的用户的登录会话，包括屏幕上的每个应用和窗口。传入 `--share-desktop view_and_control` 可让查看者驱动它。工作进程会从 `downloads.cursor.com` 安装 **Cursor Agent Helper** 用于共享。在**系统设置 → 隐私与安全性**中授予它**屏幕录制**权限，若使用 `view_and_control` 还要授予**辅助功能**权限。共享还需要该用户已登录的桌面和未锁定的屏幕。不需要 `--computer-use`。

像素仅通过工作进程现有的出站连接离开机器。不会开放任何入站端口。

\[图：工作进程的桌面在 Grok Build 中与智能体线程并排共享：你观看时，智能体在工作进程的浏览器中填写注册表单，旁边的 Take control 可让你自己接管。]

## Windows

> [!NOTE]
>
> Windows 上的计算机操作需要 x64 机器。Windows on arm64 尚不支持：那里的工作进程启动时不启用计算机操作。

在 Windows 上，计算机操作通过 **Cursor Computer Use** 运行，这是 CLI 为你安装的辅助应用。智能体没有自己的桌面：它以启动工作进程的 Windows 用户身份驱动工作进程所在的会话。

* 它可以点击并向该用户能操作的主显示器上的任何内容输入。
* 该显示器上的任何内容都可能出现在截图中。截图会发送到 Grok Build，并保存在工作进程的 `%TEMP%\computer-use` 中。
* 桌面不会在智能体之间重置：打开的窗口、剪贴板和浏览器登录状态都会保留。

使用专用机器或 VM，以及专用的 Windows 账户。

### Windows 要求

* Windows 10 版本 2004 或更高、Windows 11 或 Windows Server 2022 或更高，运行在 x64 机器上。
* `cursor-agent` 版本 `2026.12.04` 或更高。用 `cursor-agent.cmd --version` 检查。
* 保持解锁并连接的已登录桌面会话。SSH 会话、Windows 服务和容器没有桌面。会话锁定时，或其远程桌面连接断开时，计算机操作调用会被拒绝。
* [Git for Windows](https://git-scm.com/download/win)，包括 Git Bash。
* 到 `downloads.cursor.com` 的出站 HTTPS。首次启动会从那里为当前用户安装辅助应用，无需管理员权限。

受严格限制的机器可能阻止工作进程或辅助应用：

* **杀毒软件、AppLocker 或 WDAC。** 允许由 "Anysphere, Inc." 签名的 `cursor-cua-sidecar.exe`。CLI 的其他文件未签名，除了 `node.exe`，因此你可能需要也允许它们。
* **Smart App Control。** 它会阻止 CLI，因此请使用已关闭该功能的机器。不要为了尝试计算机操作而关闭它：Windows 不允许再将其打开。
* **组策略（Group Policy）。** 关闭 PowerShell 脚本执行或仅允许签名脚本的策略会阻止工作进程。

### 启动 Windows 工作进程

1. **在已登录的桌面上打开 PowerShell**

   以将运行工作进程的 Windows 用户登录并打开 PowerShell。不要以管理员身份运行：提权的工作进程会让智能体驱动管理员窗口。

2. **以计算机操作启动工作进程**

   ```powershell
   cursor-agent.cmd worker --computer-use --name "win-desktop-01" start --verbose
   ```

   输入 `cursor-agent.cmd`，而不是 `cursor-agent`：PowerShell 可能因 `running scripts is disabled on this system` 而拒绝裸名称。对于[池工作进程](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#enable-computer-use)，添加 `--pool`。

3. **等待计算机操作就绪，然后启动智能体**

   等待 `--verbose` 打印的行 `Computer use enabled (--computer-use)`。在该行出现之前启动的智能体没有计算机操作工具，因此出现后请启动新的智能体。

4. **用真实任务测试**

   从 [Web 应用](https://cursor.com/agents)，要求智能体打开记事本（Notepad）、输入一行并截图。如果不起作用，见[验证设置](#verify-the-setup)。

要关闭计算机操作，不带 `--computer-use` 重启工作进程。

### 机器前的人看到什么

当智能体驱动桌面时，屏幕底部的栏显示「Cursor is using your computer」并有一个方形停止按钮。该栏会一直保留，直到智能体的桌面任务结束。

* 要暂停计算机操作，点击停止按钮，或在智能体未输入时按 Ctrl+Alt+Esc。栏会变为「You stopped Cursor. Resume?」，智能体的计算机操作调用会被拒绝，包括截图。
* 暂停不会结束智能体：它仍可在机器上运行 shell 命令。要结束它，请在 Grok Build 中停止智能体。
* 只有恢复按钮能解除暂停。新消息、另一个智能体或重启工作进程都不能。点击暂停栏上的三角形恢复按钮；如果智能体的轮次已结束，向它发送消息以继续。
* 只截屏的任务不显示该栏，因此无法用这种方式暂停。请改为在 Grok Build 中停止智能体。
* 该栏对屏幕捕获隐藏。它不会出现在智能体的截图中，通过捕获屏幕的远程视图你也看不到它。

### Windows 限制

* 智能体无法驱动锁屏、用户账户控制（User Account Control）提示或管理员窗口。
* 一次只运行一个桌面任务。第二个智能体的计算机操作调用最多等待一分钟，然后因忙碌被拒绝。
* 不提供 `--share-desktop`、`--display` 和屏幕录制。

### WSL 中的工作进程

在 x64 机器的 WSL 2 发行版中，以 `--computer-use` 启动的工作进程会驱动 Windows 桌面。请在已登录桌面的 WSL 终端中以 `cursor-agent` 启动它，并保持该终端打开。

* 若要改为驱动 WSL 内的 Linux 桌面，请传入 `--display <display>`，例如 `--display :0`。
* 在 arm64 或 WSL 1 中，没有 `--display` 的工作进程启动时不启用计算机操作。

## 验证设置

运行预检报告：

```bash
cursor-agent worker debug
```

在 macOS 上，报告显示 Cursor Computer Use 是否已安装。它不会检查辅助功能或屏幕录制，因此请用真实任务验证这些权限：要求智能体截图并点击某处。在 Linux 上，报告检查每个所需二进制文件、配置的显示是否可达，以及工作进程是否可以回退到托管桌面。

在 Windows 上，从已登录桌面运行 `cursor-agent.cmd worker --computer-use debug`。`Ready` 显示工作进程是否将提供计算机操作，`Session` 显示桌面当前是否可被驱动，`Sidecar` 显示安装了哪个辅助应用。如果 `Ready` 为 `no`，报告末尾的警告会给出原因。

**我的 Mac 工作进程上截图或点击失败，为什么？**

运行 `cursor-agent worker debug` 确认 **Cursor Computer Use** 已安装。如果安装失败，检查工作进程能否访问 `downloads.cursor.com`。如果已安装，则是缺少权限：在系统设置 → 隐私与安全性中向 **Cursor Computer Use** 授予辅助功能和屏幕录制权限，重启工作进程，然后再次运行任务。工作进程不会替你检查这些权限。

**我把权限授予了 Terminal 或 Cursor Agent Helper，为什么不起作用？**

macOS 将辅助功能和屏幕录制权限附加到特定应用。工作进程通过 Cursor Computer Use（`co.anysphere.cursor-computer-use`）驱动桌面，因此需要权限的是该应用，而不是启动 `cursor-agent` 的终端、Grok Build 应用或 Cursor Agent Helper（`co.anysphere.cursor.agent-helper`，它只处理 `--share-desktop`）。

**我能通过 MDM 授予屏幕录制权限而不需要用户点击任何东西吗？**

不能。Apple 不允许描述文件允许屏幕录制。描述文件可以设置 `AllowStandardUserToSetSystemService`，让标准用户无需管理员即可批准；你也可以在模板 Mac 上批准一次，然后[制作快照](#prepare-a-fleet-grant-once-then-image)。

**macOS 上工作进程需要 Grok Build 桌面应用吗？**

不需要。CLI 会自行安装 Cursor Computer Use。工作进程通常运行在未安装 Grok Build 应用的 Mac 上。

## 后续步骤

* [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines)：连接一台个人 Mac、Linux 或 Windows 机器。
* [池（Pools）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)：共享工作进程以及完整的 `cursor-agent worker` 标志参考。
* [API 参考](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#workers-and-pools)：用于工作进程、池、待处理请求队列和工作进程令牌的端点。
* [云智能体能力（Cloud Agent capabilities）](https://docs.grok.com/build/agents-window/cloud-agent/capabilities)：托管云智能体上的桌面和浏览器控制。
