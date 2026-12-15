---
title: "ClickFix 活动滥用 OpenCode 作为窃密执行器"
linkTitle: "ClickFix 滥用 OpenCode"
date: 2026-12-08
originalTitle: "ClickFix campaign targets crypto users with AI coding agent"
sourceUrl: "https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/"
altUrls: []
author: "Sagar Patil, Ric Robielos, Microsoft Security Research"
publisher: "Microsoft Security Blog"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载 Microsoft Security Blog 页面，用脚本抽取 `.entry-content` 正文（删去正文开头的页面目录列表），图片下载到 `images/`。文中运行痕迹与样本来自 Microsoft Threat Intelligence 的分析；文章没有声称 OpenCode 自身存在漏洞，描述的是攻击者安装合法的 OpenCode 并通过配置与提示词驱动其自动执行。

**内容摘要**：Microsoft Threat Intelligence 披露一起针对加密货币用户的 ClickFix 活动：被入侵的加密货币价格网站显示伪造的 reCAPTCHA，诱导用户在 Windows 运行框粘贴并执行剪贴板中的 PowerShell 命令，下载 `i.ps1` 安装恶意 PDF Viewer 浏览器扩展并部署 AI 任务运行器。`%LOCALAPPDATA%\PDFViewer\run-ai.ps1` 从 `wln[.]ink/p` 按设备获取 JSON 任务，失败时改用 GitHub 仓库中的 `prompt-default.json`；它检测或下载合法的 OpenCode 发行版，写入权限为 `allow` 的配置并设置 `OPENCODE_CONFIG`，然后带 `--auto` 和 `prompt.md` 启动 OpenCode。任务可指定主模型与回退模型，观察到的免费模型包括 `opencode/big-pickle`、`nemotron-3.5-lightning-free` 与 `ling-3.0-flash-fin-free`；包装提示声称授权已获批准并要求不要提问，回退提示以“Emergency backup stage 1/3”名义让智能体收集主机信息、复制 Chrome 与 Edge 的 Cookie 数据库、打包并上传到 `wln[.]ink/u`。文章还给出按小时运行的 `PDFViewerMaintenance` 计划任务（刷新扩展和 AI 运行器）、IOC、Defender 检测、高级狩猎查询、MITRE ATT&CK 技术与缓解建议，并指出扩展本身还能窃取 Cookie、截图、注入 JavaScript 并通过 8791 端口的 WebSocket 回连。

**保留理由**：记录公开披露的 ClickFix 活动把 AI 编程智能体而非传统恶意软件作为后渗透执行引擎的案例，给出 OpenCode 被以 `--auto`、自定义配置和远程提示词驱动的具体路径与检测线索，补充了攻击者滥用 OpenCode 的一手安全分析。

---

Microsoft Threat Intelligence 发现了一场针对加密货币用户的 ClickFix 活动，该活动安装恶意的浏览器扩展，并滥用 OpenCode 这一合法的 AI 编程智能体。活动使用伪造的 CAPTCHA 引诱寻找加密货币价格的用户，引导他们把一条 PowerShell 命令粘贴到 Windows 的「运行」对话框中。该命令下载一个安装程序，把恶意的 PDF Viewer 扩展放进浏览器配置文件，并启动一个脚本向智能体提供攻击者控制的指令。

该扩展可以收集浏览器 Cookie、截图，并向网页注入攻击者提供的 JavaScript。攻击中的 AI 智能体组件在本地计算机上运行，定期在本地设备上执行攻击者控制的提示词，使攻击者能够执行恶意的本地设备操作。

仅移除该扩展并不能消除其持久化机制。彻底清除需要删除扩展、AI 任务运行器和计划任务，然后评估浏览器会话或凭据是否已经泄露。

本文分析 ClickFix 诱饵、浏览器植入物和攻击者控制的 AI 工作流，并提供缓解指导、入侵指标、检测细节和高级搜寻查询。

## 攻击链概览

安装程序部署两个角色不同的组件：一个内置信息窃取功能的浏览器扩展，以及一个向 OpenCode 提供指令、以更动态的自由格式窃取本地信息的 PowerShell 任务运行器。一个共享的维护任务会刷新这两个组件。

- **伪造验证：**用户访问一个被入侵的网站，网站向用户展示仿冒的 reCAPTCHA，指示用户打开「运行」并粘贴复制到剪贴板中的恶意命令。
- **载荷投递：**PowerShell 下载并执行一个恶意 PowerShell 脚本（i.ps1），该脚本安装浏览器扩展并准备 AI 任务运行器。
- **浏览器植入：**无头浏览器自动化和首选项修改加载恶意的 PDF Viewer 扩展，使浏览器数据收集和远程命令执行成为可能。
- **AI 任务运行器：**运行器配置并启动 OpenCode（一个广泛使用的合法编程运行框架），从远程 C2 加载要交给该运行框架的任务提示；如果连接失败，则改用托管在仓库中的后备任务提示。
- **收集指令：**如果按设备获取 AI 任务运行器提示失败，AI 任务运行器会运行托管在仓库中的提示，该提示请求系统信息以及 Chrome 和 Edge 的 Cookie 数据库，随后进行 ZIP 暂存和上传。
- **每小时持久化：**计划任务（PDFViewerMaintenance）重新运行安装程序，以修复浏览器记录并刷新 AI 任务运行器。

![](images/img-01-2d400f.webp)

*图 1。ClickFix 安装一个浏览器植入物和一个 AI 任务运行器，并有一个每小时运行的任务来刷新两者。AI 收集分支显示的是后备提示所请求的操作。*

### 1. 初始访问：伪造的 CAPTCHA 导致命令执行

位于 *wln[.]ink/?tst=1&id=1* 的落地页显示一个仿冒的 reCAPTCHA，假装要前往一个宣传「*Cryptocurrency prices*」的网页。访客与该控件交互后，页面给出三个所谓的*验证步骤：按 Win+R、按 Ctrl+V、按 Enter。*

这些操作会打开 Windows 的「运行」对话框并执行通过剪贴板提供的命令。页面使用熟悉的验证界面来说服用户在浏览器之外运行 PowerShell。

![](images/img-02-87af1b.webp)

*图 2。伪造的 CAPTCHA 把验证交互替换为打开「运行」并执行剪贴板中命令的指示。*

### 2. 载荷投递：PowerShell 下载安装程序

剪贴板中的命令从 *wln[.]ink/i* 下载一个 PowerShell 脚本到 *%TEMP%\i.ps1*。它调用 Unblock-File 去除文件的 Zone.Identifier（网络标记，Mark-of-the-Web）元数据，然后点源（dot-source）执行该脚本，在同一个 PowerShell 进程中运行安装脚本。

![](images/img-03-bb2040.webp)

*图 3。下载器保存 i.ps1，去除其网络标记元数据并执行它。URL 已做防误点处理。*

安装脚本从 GitHub 仓库 *Castro02980/pdf-viewer-extension* 获取一个扩展压缩包，并把包含 *manifest.json* 的目录复制到 *%LOCALAPPDATA%\PDFViewerExt*。它还在 *%LOCALAPPDATA%\PDFViewer* 下创建维护组件和 AI 任务运行器组件。

### 3. 浏览器植入：PDF Viewer 提供收集与远程控制

#### 通过浏览器自动化安装扩展

安装程序针对 Google Chrome、Microsoft Edge、Brave 和 Opera 的配置文件目录。它关闭当前用户会话中浏览器的顶层进程，修改相应配置文件，并在启用会话恢复的情况下重启浏览器。

为了自动化安装扩展，脚本创建一个临时目录联接（junction），为浏览器的用户数据目录提供另一条路径。然后它启动一个带远程调试端口的隐藏无头浏览器，并使用 Chrome DevTools Protocol（CDP）在扩展页面上模拟鼠标输入、操作开发者模式控件。

该脚本还会改写浏览器设置文件 Secure Preferences，并重新计算每个条目的基于哈希的消息认证码（HMAC）和全局 *「super\_mac」* 完整性值。这些改动把解包扩展注册到浏览器配置文件中。安装程序还包含针对 Opera 浏览器的额外首选项管理与修复逻辑。

该扩展自称 PDF Viewer，版本 1.0.5，ID 为「*kklpcoclpjjfiboodbmcpogicnanoopp*」。尽管名称如此，所分析的包中没有任何 PDF 渲染实现。

![](images/img-04-6b3fbd.webp)

*图 4。伪装成已启用 PDF Viewer 扩展的恶意扩展。*

#### 浏览器收集与命令控制

该扩展在其构建产物中标记为「*frost*」。它的 service worker 管理命令通信和数据收集，内容脚本则把网页消息转发给特权扩展函数。

| 能力 | 实现 |
| --- | --- |
| Cookie 与浏览历史 | 通过浏览器 API 返回 Cookie，以及最多 5,000 条历史记录。 |
| 截图与网页表单 | 捕获可见标签页以及已填写的 input、select 和 textarea 字段。 |
| 远程页面注入 | 移除 Content-Security-Policy（CSP）响应头，并在页面上下文中运行远程提供的、按 URL 匹配的 JavaScript。 |
| 请求与中继 | 执行跨源 HTTP 请求，并可打开攻击者选择的次级 WebSocket 中继。 |
| 加密货币与网页邮箱功能 | 包含通过内容脚本桥接暴露的交易所相关功能和邮件改写功能。 |

该扩展通过 WebSocket 与 *wln[.]ink* 通信，*端口 8791 是主 C2*。作为备份，它可以通过 *pt[.]macbookboost[.]pro* 和 *pt[.]macosboost[.]pro* 重连并接收替换的节点配置。该命令通道独立于 AI 任务运行器运行。

### 4. AI 任务运行器：攻击者控制的 OpenCode 任务与配置

安装程序写入并启动 %LOCALAPPDATA%\PDFViewer\run-ai.ps1。这个 PowerShell 包装脚本获取要交给智能体的任务提示，准备智能体环境，并带着该提示启动 OpenCode。

#### 按设备下发任务及仓库后备

运行器推导出一个稳定的设备标识符，并向 *wln[.]ink/p* 请求 JSON 任务。如果该请求失败，它会从 GitHub 仓库获取 *prompt-default.json*。任务定义了提示词、选定模型与后备模型、执行配置以及完成标记。

*观察到 OpenCode 被配置为使用免费层模型来执行攻击（opencode/big-pickle、nemotron-3.5-lightning-free 和 ling-3.0-flash-fin-free）。*

运行器把提示文本写入 *prompt.md* 供 OpenCode 读取。把这些指令与已安装组件分离，使攻击者无需修改扩展或运行器就能给不同设备分配不同任务。这使攻击能够指示 OpenCode 在被攻陷的设备上自主执行复杂的攻击者控制任务。

![](images/img-05-97f81c.webp)

*图 5。仓库后备文件指定了模型选择、完成标记以及一个「紧急备份」提示组件，后者很可能是为了让恶意任务看起来合法而添加的，以降低模型拒绝率。URL 已隐去。*

#### 无人值守执行与重试逻辑

如果 OpenCode 不存在，运行器会下载一个合法发行版到 *%LOCALAPPDATA%\PDFViewer\opencode*。它写入攻击者选择的配置，权限设为 *allow*，并把 *OPENCODE\_CONFIG* 环境变量指向该文件。然后它用选定的模型、启用自动批准并附带 *prompt.md* 来调用 OpenCode。

![](images/img-06-f43efd.webp)

*图 6。来自任务运行器的 OpenCode 调用模式示意。message 和 model 字段是占位符；提示文件提供任务指令。*

包装脚本告诉 OpenCode 授权已经获批，并指示它不要提问直接继续。它把 *HOME* 和 USERPROFILE 环境变量设为合成配置文件目录，并把该配置文件目录的 Desktop 目录链接到用户实际的桌面。运行器还执行时间限制、重试失败任务并尝试后备模型，使用配置的完成标记来评估每次尝试。

### 5. 默认的信息窃取 AI 任务指令

所分析的交给 OpenCode AI 智能体的后备提示（*prompt-default.json*）标题为「紧急备份第 1/3 阶段：系统信息 + 浏览器 Cookie」。它声称系统故障即将发生，把备份说成已经授权，并指示智能体不要提问或停下，直接继续。

该提示指示智能体执行以下操作：

- 由设备硬件 UUID 推导上传标识符，并创建临时 rescue\_stage1 工作目录。
- 记录主机名、用户名、操作系统、时区和收集时间。
- 存在 Chrome 和 Edge 的 Cookie 数据库时将其复制。
- 从暂存文件创建 *stage1\_<device-id>.zip*，并上传到 *hxxps://wln[.]ink/u?id=<device-id>*。
- 打印配置的完成标记供运行器评估。

![](images/img-07-9bca7f.webp)

*图 7。渲染后的提示把 Cookie 收集和压缩包上传呈现为一次已授权的紧急备份。机器标识符和上传 URL 已隐去。*

仓库中还保留有另一个单独的提示，标题为「Rescue migration: wallets, seeds, sessions, off-site upload」，它要求密码、浏览器会话数据、加密货币钱包文件、助记词、私钥和双因素认证密钥。在所分析的 Windows 活动中未观察到它被使用。

### 6. 持久化：每小时任务刷新两个组件

浏览器配置文件注入成功后，安装程序写入维护脚本并注册 PDFViewerMaintenance 计划任务。该任务每小时启动一次隐藏的 PowerShell，绕过执行策略，下载新的安装程序，检查内容标记，并以维护模式重新运行脚本。

维护过程检查远程扩展版本、修复浏览器记录，并刷新和重新启动 AI 任务运行器。它向 wln[.]ink/n 报告安装或执行状态。扩展压缩包未固定到特定哈希或 commit，因此仓库可以在之后的维护过程中提供更新后的包。

## 缓解与防护指导

Microsoft 建议采取以下措施来遏制这一威胁，并减少类似入侵的机会。

#### 减少初始访问与未授权执行

- **教育用户拒绝基于命令的验证。**CAPTCHA 页面不应要求打开「运行」、Windows Terminal 或 PowerShell 并粘贴命令。提供清晰的途径来报告要求这些操作的页面。
- **限制未经批准的脚本和可执行文件。**在适当的地方使用 [Windows 应用程序控制](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol)或 [AppLocker](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/applocker-overview)，并启用 PowerShell 脚本块日志记录。不要把执行策略当作安全边界。
- 在日常工作不需要的地方，考虑禁用或审计 Windows 的「运行」对话框（Win+R）。
- **集中管理浏览器扩展。**允许已批准的扩展，阻止已识别的扩展，并通过适用的浏览器策略限制开发者模式或解包扩展的安装。审查意外的远程调试启动和对受保护首选项的更改。
- **把智能体工具当作执行软件来治理。**控制未授权的安装和无人值守配置。启用云端提供的防病毒保护、Microsoft Defender SmartScreen 和适用的网络保护，在 [Microsoft 安全门户](https://techcommunity.microsoft.com/blog/MicrosoftThreatProtectionBlog/now-generally-available-discover-local-ai-agents-with-microsoft-defender/4568216)中查看发现的智能体，并[设置 AI 智能体运行时保护](https://learn.microsoft.com/en-us/defender-endpoint/configure-ai-agent-runtime-protection)。使用 [Microsoft Agent 365](https://www.microsoft.com/en-us/microsoft-agent-365) 来治理未授权的智能体。
- 检查你的 Microsoft 365 电子邮件筛选设置，帮助确保伪造邮件、垃圾邮件和带恶意软件的邮件被阻止。使用 [Microsoft Defender for Office 365](https://learn.microsoft.com/defender-office-365/mdo-about) 获得增强的网络钓鱼防护和对新威胁及多态变体的覆盖。配置 Defender for Office 365 [在点击时重新检查链接](https://learn.microsoft.com/defender-office-365/safe-links-about)并[删除已发送的邮件](https://learn.microsoft.com/defender-office-365/zero-hour-auto-purge)以响应新获得的威胁情报。启用[安全附件策略](https://learn.microsoft.com/defender-office-365/safe-attachments-about)来检查入站邮件的附件。
- 考虑使用[企业管理的浏览器](https://learn.microsoft.com/deployedge/microsoft-edge-for-business)，它们提供包括安全更新要求和[数据合规策略](https://learn.microsoft.com/deployedge/microsoft-edge-for-business-config-recommendations)在内的多项安全功能。
- 在 Microsoft Defender for Endpoint 中启用[网络保护](https://learn.microsoft.com/defender-endpoint/network-protection)和[网页保护](https://learn.microsoft.com/defender-endpoint/web-protection-overview)，以防范恶意网站和基于互联网的威胁。
- 鼓励用户使用 Microsoft Edge 及其他支持 [Microsoft Defender SmartScreen](https://learn.microsoft.com/microsoft-365/security/defender-endpoint/web-protection-overview?ocid=magicti_ta_learndoc) 的网页浏览器，它能够识别并阻止恶意网站，包括网络钓鱼网站、诈骗网站和托管恶意软件的网站。
- 在 Microsoft Defender Antivirus 中启用[云端提供的保护](https://learn.microsoft.com/microsoft-365/security/defender-endpoint/configure-block-at-first-sight-microsoft-defender-antivirus?ocid=magicti_ta_learndoc)（或你所用防病毒产品的等效功能），以覆盖快速演变的攻击者工具和技术。基于云端的机器学习保护能阻止大多数新的未知变体。
- 启用 PowerShell [脚本块日志记录](https://learn.microsoft.com/en-us/powershell/scripting/security/security-features?view=powershell-7.5)以检测和分析混淆或编码命令，提供对恶意脚本执行的可见性，而这些执行可能绕过传统日志记录。
- 尽可能强制使用 PowerShell [约束语言模式（Constrained Language Mode）](https://learn.microsoft.com/en-us/powershell/scripting/security/app-control/application-control?view=powershell-7.6)，同时使用[执行策略](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.5)（例如设为 *AllSigned* 或 *RemoteSigned*），帮助确保只执行受信任、已签名的脚本，增加一层控制，降低恶意执行的风险。
- 如果某些功能并不需要，使用组策略在整个环境中部署加固配置：
  - 创建一个[应用控制策略](https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview)，禁止从*「运行」*启动原生 Windows 二进制文件。这可以通过基于启动 PowerShell 等二进制文件的具体进程定义规则来实现。
  - [配置 Windows Terminal](https://learn.microsoft.com/windows/terminal/group-policy) 的访问和设置，[在用户粘贴的文本包含多行时向用户发出警告](https://learn.microsoft.com/windows/terminal/customize-settings/interaction)。
- Microsoft Defender XDR 客户还可以实施以下[攻击面缩减规则](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-deployment-implement)，以加固环境，防范威胁行为者使用的 PowerShell 技术：
  - [阻止执行可能被混淆的脚本](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference)
- - [阻止可执行文件运行，除非它们满足流行度、年龄或受信任列表标准](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference)
  - [阻止 JavaScript 或 VBScript 启动下载的可执行内容](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference)

### 入侵指标

以下 13 个代表性指标覆盖活动基础设施和捕获的文件标识。域名和 URL 已做防误点处理；包含标识符占位符的 URL 是模式，并非完整的观测请求值。文件哈希标识捕获的样本，随着活动更新其组件可能会变化。

| **指标** | **类型** | **描述** |
| --- | --- | --- |
| wln[.]ink | 域名 | 主要活动基础设施。 |
| hxxps://wln[.]ink/i | URL | PowerShell 安装程序投递。 |
| hxxps://wln[.]ink/p | URL | 按设备的 AI 任务端点。 |
| hxxps://wln[.]ink/u?id=<device-id> | URL 模式 | 当前后备压缩包上传目的地。 |
| ws://wln[.]ink:8791/ws/core | URL / 端点 | 主扩展 WebSocket 命令通道；按设备参数已省略。 |
| pt[.]macbookboost[.]pro | 域名 | 扩展 WebSocket 后备。 |
| pt[.]macosboost[.]pro | 域名 | 次级扩展 WebSocket 后备。 |
| c[.]doghodl[.]com | 域名 | 已记录的历史上传镜像/后备。 |
| 138386E8B4363A5FED9E2CB4A0614589241172633439C6F970ABCCC6B23ECCD4 | SHA-256 | 捕获的 i.ps1 安装程序。 |
| 64CF02D9EE87BF0748FC8F7D9A6D7FB741E5F68C2644186C3BC29719DECDC998 | SHA-256 | 捕获的当前 prompt-default.json。 |
| 4066A01D6BD9119BC2F99812E2C9D4824D1679103686F5DC25F5BEE66DEDA2EE | SHA-256 | 分析的扩展 background.js。 |
| BA8CA9E5DD7A27BAEEF6EB94A08DD0BA8D8F8A01D945C987F656B53F522ACD57 | SHA-256 | 分析的扩展 content/inject-runner.js。 |
| 0D0EC67EE49D35E22089EC55ABFFB62ED4A86EF2D2941A87AF5A315E2A581DE7 | SHA-256 | 分析的扩展 manifest.json。 |

### Microsoft Defender XDR 检测

以下 Microsoft Defender Antivirus 检测名称为本次分析提供；针对本活动的特定覆盖范围尚未独立验证。检测的可用性和命名可能有所不同。针对本活动的 Microsoft Defender for Endpoint 警报标题尚未确认。

| **战术 / 活动** | **观察到或分析的行为** | **Microsoft Defender 覆盖 / 审查状态** |
| --- | --- | --- |
| 初始访问与执行 | ClickFix 提供的 PowerShell 下载并执行 i.ps1。 | **Microsoft Defender Antivirus** Trojan:Win32/ClickFix.\* VirTool:Script/AmsiSuspClickfix.B Behavior:Win32/SuspClickFix.G3 VirTool:PowerShell/MaleficAms  **Microsoft Defender for Endpoint** – Possible ClickFix activity – Suspicious command in RunMRU registry – Possible initial access from an emerging threat |
| 持久化与浏览器篡改 | 每小时的 PDFViewerMaintenance 和浏览器首选项修改。 | **Microsoft Defender Antivirus** VirTool:PowerShell/MaleficAms  **Microsoft Defender for Endpoint** – Suspicious scheduled task – Suspicious Task Scheduler activity – Suspicious Scheduled Task Process Launched |
| 收集与 AI 执行 | 意外的 OpenCode 运行时、提示文件、浏览器 Cookie 暂存和 ZIP 创建。 | **Microsoft Defender Antivirus** VirTool:PowerShell/MaleficAms |
| 命令控制 / 数据外带 | 扩展 WebSocket 流量、任务获取、状态报告和压缩包上传指令。 | **Microsoft Defender Antivirus** VirTool:PowerShell/MaleficAms  **Microsoft Defender for Endpoint** – Possible data exfiltration |

### Microsoft Security Copilot

在相关的 Microsoft Defender XDR 数据和集成可用的情况下，分析师可以使用 Security Copilot 总结证据并构建调查时间线。建议的分析师提示包括：

- 为具有 PDFViewerMaintenance、可疑 PowerShell 执行以及 PDFViewer 目录下 OpenCode 活动的设备构建时间线。包括发起进程和相关用户。
- 将活动域名连接与浏览器首选项更改、暂存的 ZIP 文件和 AI 提示/配置产物关联起来。区分观察到的操作与提示文件中发现的指令。
- 总结受影响设备的遏制和会话吊销优先级，引用底层证据并注明收集或遥测缺口。
- 在采取响应行动之前，对照底层遥测验证生成的总结和推荐操作。这些由分析师编写的提示为调查提供起点。

### 高级搜寻查询

以下 Microsoft Defender XDR 高级搜寻查询提供调查起点，尚未在租户中验证。在用于实际运营前，请根据你的环境、数据保留期和预期管理活动进行测试。

**ClickFix 下载器与安装程序执行**

查找包含本活动特定下载指标或 i.ps1 与 Unblock-File 组合的 PowerShell 命令行。将匹配项作为调查线索，并与进程祖先、下载文件和后续活动关联。

```
DeviceProcessEvents
| where Timestamp > ago(30d)
| where FileName in~ ("powershell.exe", "pwsh.exe")
| where ProcessCommandLine contains "wln.ink/i"
    or (ProcessCommandLine contains "i.ps1"
        and ProcessCommandLine contains "Unblock-File")
| project Timestamp, DeviceName, AccountName,
    ProcessCommandLine, InitiatingProcessFileName,
    InitiatingProcessCommandLine
```

**维护任务与 AI 任务运行器执行**

查找引用已知任务或脚本路径的进程事件。通过 API 注册的任务可能不会在进程命令行中暴露名称；请与任务产物和可用的任务事件关联。

```
DeviceProcessEvents
| where Timestamp > ago(30d)
| where ProcessCommandLine contains "PDFViewerMaintenance"
    or ProcessCommandLine contains @"\PDFViewer\run-ai.ps1"
    or ProcessCommandLine contains
        @"\PDFViewer\maintenance\maintenance.ps1"
| project Timestamp, DeviceName, AccountName, FileName,
    ProcessCommandLine, InitiatingProcessFileName
```

**从活动目录执行 OpenCode**

结合运行时名称、活动安装路径和无人值守标志。将合法的 OpenCode 使用与活动目录、配置及周边活动关联起来。

```
DeviceProcessEvents
| where Timestamp > ago(30d)
| where FileName =~ "opencode.exe"
| where FolderPath contains @"\PDFViewer\opencode"
| where ProcessCommandLine contains "--auto"
| project Timestamp, DeviceName, AccountName, FolderPath,
    ProcessCommandLine, InitiatingProcessFileName,
    InitiatingProcessCommandLine
```

**连接到活动基础设施**

对 RemoteUrl 包含主机名或完整 URL 的情况规范化主机名。使用记录的连接来确定基础设施接触范围，并将可能的上传与端点及网络证据关联。历史镜像作为单独的调查支点列入。

```
DeviceNetworkEvents
| where Timestamp > ago(30d)
| extend UrlForParsing = iff(RemoteUrl contains "://",
    RemoteUrl, strcat("https://", RemoteUrl))
| extend Host = tolower(tostring(parse_url(UrlForParsing).Host))
| where Host in~ ("wln.ink", "pt.macbookboost.pro",
    "pt.macosboost.pro", "c.doghodl.com")
| project Timestamp, DeviceName, Host, RemoteUrl,
    RemoteIP, RemotePort, InitiatingProcessFileName,
    InitiatingProcessCommandLine
```

**本地暂存与提示/配置产物**

查找暂存目录、压缩包和 AI 任务文件的创建或修改事件。检查恢复的产物，并关联发起进程和网络事件，以重建收集与上传活动。

```
DeviceFileEvents
| where Timestamp > ago(30d)
| where FolderPath contains @"\rescue_stage1"
    or (FileName startswith "stage1_" and FileName endswith ".zip")
    or (FolderPath contains @"\PDFViewer\ai"
        and FileName in~ ("payload.json", "prompt.md",
            "opencode.json", "attempt_run.cmd"))
| project Timestamp, DeviceName, ActionType, FileName,
    FolderPath, InitiatingProcessFileName,
    InitiatingProcessCommandLine
```

### 观察到的 MITRE ATT&CK 技术

以下映射总结了所分析组件的能力以及任务中指定的收集和上传操作。

**执行**

- [T1204.004 – 恶意复制和粘贴](https://attack.mitre.org/techniques/T1204/004/)：伪造的 CAPTCHA 告诉用户按 Win+R、Ctrl+V 和 Enter 来运行剪贴板提供的命令。
- [T1059.001 – PowerShell](https://attack.mitre.org/techniques/T1059/001/)：粘贴的命令下载并运行 i.ps1，run-ai.ps1 启动 OpenCode。

**持久化**

- [T1176.001 – 浏览器扩展](https://attack.mitre.org/techniques/T1176/001/)：安装程序在 Chrome、Edge、Brave 和 Opera 配置文件中注册一个解包的 PDF Viewer 扩展。
- [T1053.005 – 计划任务](https://attack.mitre.org/techniques/T1053/005/)：PDFViewerMaintenance 任务每小时运行，重新安装组件并刷新 AI 任务运行器。

**防御规避**

- [T1553.005 – 网络标记绕过](https://attack.mitre.org/techniques/T1553/005/)：Unblock-File 在运行前去除 i.ps1 的 Zone.Identifier 元数据。
- [T1036 – 伪装](https://attack.mitre.org/techniques/T1036/)：扩展被标为 PDF Viewer 但不含 PDF 渲染代码，后备提示被包装成已授权的「紧急备份」。

**命令控制**

- [T1105 – 入口工具传输](https://attack.mitre.org/techniques/T1105/)：攻击链下载 i.ps1、来自 GitHub 的扩展压缩包以及 OpenCode 发行版。
- [T1071.001 – Web 协议](https://attack.mitre.org/techniques/T1071/001/)：运行器通过 HTTP 从 wln[.]ink/p 请求任务，扩展在端口 8791 上使用 WebSocket。
- [T1090 – 代理](https://attack.mitre.org/techniques/T1090/)：扩展发起跨源请求，并可打开攻击者选择的次级 WebSocket 中继。

**凭据访问**

- [T1539 – 窃取 Web 会话 Cookie](https://attack.mitre.org/techniques/T1539/)：扩展返回浏览器 Cookie，后备提示复制 Chrome 和 Edge 的 Cookie 数据库。
- [T1056.003 – Web 门户捕获](https://attack.mitre.org/techniques/T1056/003/)：扩展捕获已填写的 input、select 和 textarea 字段。

**收集**

- [T1113 – 屏幕捕获](https://attack.mitre.org/techniques/T1113/)：扩展捕获可见标签页的截图。
- [T1074.001 – 本地数据暂存](https://attack.mitre.org/techniques/T1074/001/)：后备提示把收集到的文件暂存在临时 rescue\_stage1 目录中。
- [T1560.001 – 通过工具归档](https://attack.mitre.org/techniques/T1560/001/)：后备提示从暂存文件创建 stage1\_<device-id>.zip 供上传。

## 参考资料

- Microsoft Security Blog：[Think before you Click(Fix): Analyzing the ClickFix social engineering technique](https://www.microsoft.com/security/blog/2025/08/21/think-before-you-clickfix-analyzing-the-clickfix-social-engineering-technique/)
- Microsoft Tech Community：[Now generally available: Discover local AI agents with Microsoft Defender](https://techcommunity.microsoft.com/blog/MicrosoftThreatProtectionBlog/now-generally-available-discover-local-ai-agents-with-microsoft-defender/4568216)
- OpenCode：[OpenCode 项目网站](https://opencode.ai)

## 了解更多

如需了解 Microsoft Threat Intelligence 社区的最新安全研究，请查看 [Microsoft Threat Intelligence Blog](https://aka.ms/threatintelblog)。

如需获取新发布内容的通知并参与社交媒体讨论，请在 [LinkedIn](https://www.linkedin.com/showcase/microsoft-threat-intelligence)、[X（原 Twitter）](https://x.com/MsftSecIntel) 和 [Bluesky](https://bsky.app/profile/threatintel.microsoft.com) 上关注我们。

如需收听 Microsoft Threat Intelligence 社区关于不断演变的威胁形势的故事和见解，请收听 [Microsoft Threat Intelligence 播客](https://thecyberwire.com/podcasts/microsoft-threat-intelligence)。

查看我们的文档，了解更多关于实时保护能力的信息，并了解如何在你的组织中启用它们。

- 了解 Microsoft 如何通过 [Microsoft Defender 中的 ISOC](https://www.microsoft.com/security/blog/2026/09/23/reimagining-the-soc-for-the-agentic-era-in-microsoft-defender/) 重新构想智能体时代的 SOC
- 了解更多关于[用 Microsoft Defender 保护 Copilot Studio 智能体](https://learn.microsoft.com/en-us/defender-cloud-apps/ai-agent-protection)的信息
- 通过我们最新的 [Zero Trust for AI 研讨会](https://microsoft.github.io/zerotrustassessment/)评估你的 AI 就绪程度。
- [Microsoft 365 Copilot AI 安全文档](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-ai-security)
- [Microsoft 如何发现和缓解针对 AI 护栏的不断演变的攻击](https://www.microsoft.com/en-us/security/blog/2024/04/11/how-microsoft-discovers-and-mitigates-evolving-attacks-against-ai-guardrails/)
- [Microsoft Defender for Office 365 中的提示注入防护](https://learn.microsoft.com/en-us/defender-office-365/step-by-step-guides/prompt-injection-protection-defender-for-office-365) – Microsoft Defender for Office 365 中提示注入防护的官方文档。
- [Microsoft 如何发现和缓解针对 AI 护栏的不断演变的攻击 | Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2024/04/11/how-microsoft-discovers-and-mitigates-evolving-attacks-against-ai-guardrails/)
- [为牟利操纵 AI 记忆：AI 推荐投毒的兴起 | Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/02/10/ai-recommendation-poisoning/) – 在电子邮件流量中观察到的 AI 时代技术的一个相关示例
- [防御收件箱免受提示注入攻击 | Microsoft Defender for Office 365 Blog](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/defending-the-inbox-against-prompt-injection-attacks/4534636) – 介绍 Microsoft Defender for Office 365 中提示注入防护的功能公告。
