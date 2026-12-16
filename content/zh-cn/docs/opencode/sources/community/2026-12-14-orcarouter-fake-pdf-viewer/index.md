---
title: "OrcaRouter 对假 PDF 查看器无人值守运行 OpenCode 的分析"
linkTitle: "OrcaRouter 事故分析"
date: 2026-12-14
originalTitle: "Microsoft: Fake PDF Viewer Ran OpenCode Unattended"
sourceUrl: "https://www.orcarouter.ai/blog/2026-12-08-clickfix-opencode-agent-browser-stealer"
altUrls: []
author: "Rowan Sterling"
publisher: "OrcaRouter"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, Agent 循环]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载 OrcaRouter 博客页面，用脚本抽取正文容器 `div.blog-prose`（删去网站的目录、侧栏与推广区块），正文图片下载到 `images/`。文章分析 Microsoft Threat Intelligence 2026-12-08 的 ClickFix 报告，并引用 The Hacker News、CSO Online、BleepingComputer 的后续报道与观点；作者为 Rowan Sterling，发布方 OrcaRouter 是提供模型路由的厂商。页面 URL 的 slug 含 `2026-12-08`，页面标注的发布日期为 2026-12-14，本文按页面日期填写。

**内容摘要**：文章复述 Microsoft 报告的 ClickFix 攻击链：伪造的加密货币价格页面用假 reCAPTCHA 诱导用户在运行框执行 PowerShell，安装伪装成 PDF Viewer 的浏览器扩展，并部署在无人值守、自动批准权限下运行 OpenCode 的 PowerShell 任务运行器，使用 `opencode/big-pickle` 等免费模型并按设备提供 `prompt.md`。文章把 Microsoft 的说法分为已证实、推断和未说明三类：扩展与脚本的路径、扩展 ID、命令与控制地址和哈希有代码级证据；攻击动机属于推断；Microsoft 没有给出攻击者、开始时间或受害设备数量，并指出 CSO Online、BleepingComputer、The Hacker News 的报道都转述同一篇 Microsoft 博客。文章还引用 The Hacker News 的报道称主域名 `wln[.]ink` 注册于 2026-09-22，并提到 CloudSEK 2026-11-29 关于 Rhysida 关联人员使用 OpenCode 的报告，以及 CSO Online 采访的分析师对编码智能体作为「super-LOLBins」和监控 `OPENCODE_CONFIG` 等检测建议的评论。

**保留理由**：把 Microsoft 报告拆成已证实、推断与未说明三类，补充域名注册日期和其他报道的引语，并给出 OpenCode 相关事件的脉络，可用于分析攻击事件中一手证据与二手转述的边界。

---

2026 年 12 月 8 日，Microsoft Threat Intelligence 公布了对一起针对加密货币用户的 ClickFix 活动的描述：一个提供「Cryptocurrency prices」的页面显示伪造的 reCAPTCHA，要求访客按下 Win+R、Ctrl+V 和 Enter，这会直接从剪贴板运行 PowerShell，并把一个自称 PDF Viewer 的浏览器扩展安装到 Chrome、Edge、Brave 和 Opera 中。Microsoft 的分析人员在其中没有发现任何 PDF 代码。第二个脚本会安装 OpenCode——一个合法的开源 AI 编程智能体——并以自动批准方式在免费层模型上无人值守地启动它，向其提供攻击者提供的指令。Microsoft 没有指明任何行为者，没有给出开始日期，也没有给出受感染设备的数量。包括严重性评级和来源列表在内的完整记录保存在 [Orca AI 事故档案（Orca AI Incident Archive）](https://www.orcarouter.ai/incident-archive) 中，该档案按披露时的信息收录经记录的 AI 事件、漏洞和政策动态。

## 攻击链，按 Microsoft 给出的顺序

诱饵是普通的 ClickFix。一个被入侵的网站提供仿冒的 reCAPTCHA，承诺提供加密货币价格，页面上的三步指示——Win+R、Ctrl+V、Enter——会把一条 PowerShell 命令放到剪贴板上，然后通过 Windows 的「运行」对话框运行它，这处于浏览器进程之外，也处于任何浏览器沙箱之外。落地页是 wln[.]ink，带有 tst=1 查询字符串和一个 id 参数。该命令从 wln[.]ink/i 下载一个脚本到 %TEMP%\i.ps1，调用 Unblock-File 去除 Zone.Identifier 网络标记（Mark-of-the-Web），并点源（dot-source）执行它，使其在同一个 PowerShell 进程中运行，而不是在子进程中运行。

该安装程序从 GitHub 仓库 Castro02980/pdf-viewer-extension 拉取一个浏览器扩展压缩包，并把包含 manifest.json 的目录复制到 %LOCALAPPDATA%\PDFViewerExt。它的维护文件和 AI 运行器文件放到另一个文件夹 %LOCALAPPDATA%\PDFViewer。这两部分被有意设计成彼此独立：扩展是收集器，而 PowerShell 任务运行器负责唤醒智能体。

![一张渲染出的五步卡片，标题为「一条链，五次交接」，每一步由一个编号圆圈、一个标题和一行细节组成。1，诱饵：被入侵的页面显示伪造的 reCAPTCHA，提供「Cryptocurrency prices」，并要求访客按下 Win+R、Ctrl+V、Enter。2，剪贴板：PowerShell 从「运行」对话框运行，从 wln[.]ink/i 下载 i.ps1 到 TEMP 文件夹，调用 Unblock-File 去除网络标记（Mark-of-the-Web），然后点源执行。3，安装程序：从 GitHub 仓库 Castro02980/pdf-viewer-extension 拉取扩展压缩包到一个本地应用数据文件夹。4，智能体：run-ai.ps1 在 OpenCode 不存在时下载它，写入权限为「allow」的配置，并以自动批准方式启动它。5，任务下发：提示词按设备从 wln[.]ink/p 下发，同一仓库中的 prompt-default.json 作为后备。页脚引用 Microsoft Threat Intelligence，2026 年 12 月 8 日。右下角为 OrcaRouter 标志。](images/img-03-2-3407.png)

## 该扩展是披着 PDF 名称的凭据收集器

它自称 PDF Viewer 1.0.5 版本，扩展 ID 为 kklpcoclpjjfiboodbmcpogicnanoopp，据 Microsoft 称「所分析的包中不包含任何 PDF 渲染实现」——这句引语是 CSO Online 在 12 月 9 日刊载的措辞。在内部，该构建被标记为「frost」。一个服务工作线程（service worker）负责命令与控制（command-and-control）及收集；一个内容脚本（content script）把页面消息桥接到扩展的特权函数。

为了能装上，它确实对浏览器动了真刀真枪的手术。它关闭浏览器顶层进程，编辑配置文件，并在启用会话恢复的情况下重启浏览器。安装过程使用一个临时目录联接（directory junction）、一个带有远程调试端口的隐藏无头浏览器，以及 Chrome DevTools Protocol（CDP）来模拟鼠标输入并打开开发者模式控件。它改写 Secure Preferences，并重新计算浏览器用于检测篡改的逐条目基于哈希的消息认证码（HMAC）和全局 super\_mac 值，对 Opera 还有单独的修复逻辑。

据 Microsoft 称，它收集的内容包括：

• Cookie，以及最多 5,000 条浏览历史记录。

• 可见标签页的截图，以及已填写的 input、select 和 textarea 字段的内容。

• 移除 Content-Security-Policy（CSP）响应头，并注入远程提供的、匹配特定 URL 的 JavaScript。

• 跨源 HTTP 请求，以及一个由攻击者选择的次级 WebSocket 中继。

• 针对加密货币交易所和改写网页邮箱页面的功能，Microsoft 未详细说明。

主控制通道是 ws://wln[.]ink:8791/ws/core。两个后备域名 pt[.]macbookboost[.]pro 和 pt[.]macosboost[.]pro 可以推送替换用的节点配置，c[.]doghodl[.]com 则作为一个历史的上传镜像出现。该通道与 AI 运行器彼此独立，因此移除其中一个并不会移除另一个。

## 智能体被告知权限已经获授

安装程序写入并启动 %LOCALAPPDATA%\PDFViewer\run-ai.ps1。这个包装脚本推导出一个稳定的设备标识符，然后向 wln[.]ink/p 请求 JSON 任务指令。如果该请求失败，它会从同一个 GitHub 仓库拉取 prompt-default.json——即使命令与控制服务器不可用，这个后备仍然有效。任务指令指定提示词、所选模型和回退模型、执行配置以及一个完成标记。

Microsoft 观察到的模型都是免费层模型：opencode/big-pickle、nemotron-3.5-lightning-free 和 ling-3.0-flash-fin-free。提示文本会写入一个名为 prompt.md 的文件，因此无需更改扩展或运行器就能给不同设备分配不同的任务——CSO Online 从博客中摘取并引用了 Microsoft 的这一点：将指令与已安装组件分离「使攻击者能够分配不同任务」。

如果机器上还没有 OpenCode，运行器会下载一个合法发行版到 %LOCALAPPDATA%\PDFViewer\opencode。它写入一个权限设为「allow」的配置，把 OPENCODE\_CONFIG 指向该配置，并使用所选模型、自动批准和 prompt.md 调用 OpenCode。它还会把 HOME 和 USERPROFILE 设为一个合成的用户配置文件，并把该配置文件的 Desktop 链接到真实用户的 Desktop，使智能体继承真实用户的文件，同时其自身状态看起来是全新的。包装脚本在提示词中声明授权已经获得，并指示智能体不要提问直接继续，同时强制实施时间限制、重试失败的任务、回退到第二个模型，并使用完成标记来判断某次尝试是否成功。

## 不是备份的「备份」

默认提示词的标题是「紧急备份第 1/3 阶段：系统信息 + 浏览器 Cookie」。它声称即将发生严重的系统故障，把收集行为描述为已获授权，并告诉智能体不要提问也不要停下。它随后引导智能体完成七个步骤：从硬件 UUID 推导出一个上传 ID；创建一个名为 rescue\_stage1 的文件夹；记录主机名、用户名、操作系统、时区和收集时间；复制 Chrome 和 Edge 的 Cookie 数据库；将结果压缩，命名为 stage1 加上设备标识符；将其上传到 wln[.]ink/u，并在查询字符串中带上该标识符；然后打印完成标记。

同一个 GitHub 仓库中还保留着第二条提示词，标题为「救援迁移：钱包、助记词、会话、异地上传」。它要求提供密码、浏览器会话数据、钱包文件、助记词、私钥和双重身份验证（2FA）密钥。Microsoft 表示，在所分析的活动中没有看到它被使用。对于把相关报道当作钱包盗取操作来阅读的人来说，这一区别很重要：该能力已被写下并随包交付，但执行并未有记录。

## 每小时运行的任务会重建两部分

持久化由一个名为 PDFViewerMaintenance 的计划任务实现，每小时运行一次。它用绕过执行策略的方式启动隐藏的 PowerShell，下载一个新的安装程序，检查一个内容标记，并以维护模式重新运行。它检查远程扩展版本，修复浏览器记录，刷新并重新启动 AI 运行器，并向 wln[.]ink/n 报告状态。扩展压缩包没有固定到哈希或提交，因此维护随时可能拉取一个被更改过的包。

这一顺序就是实际的后果：删除扩展或卸载 OpenCode，会留下那个把两者都放回去的任务。Microsoft 的移除指南是删除扩展、AI 任务运行器和计划任务，然后评估浏览器会话和凭据是否已经暴露。BleepingComputer 在 12 月 9 日报道该活动时，给出了同样的顺序，并指出仅移除扩展或 OpenCode 是不够的，因为该任务会在一个小时内把它们恢复。

![一张渲染出的表格卡片，标题为「Microsoft 给出的数字」。共八行，每行左侧是一个数字，右侧是它的含义。5,000，该扩展在窃取 Cookie 之外还会提取的浏览历史记录上限。4，针对的浏览器数量：Chrome、Edge、Brave 和 Opera。1.0.5，该扩展自称的版本，其中没有任何 PDF 代码。8791，主 WebSocket 控制通道的端口。3，观察到的任务指令中指定的免费层模型：opencode/big-pickle、nemotron-3.5-lightning-free 和 ling-3.0-flash-fin-free。2，后备控制域名，外加一个历史上传镜像。1，计划任务 PDFViewerMaintenance，每小时把两部分都恢复回来。0，Microsoft 所称的受感染设备数——未指明行为者，未给出开始日期。页脚引用 Microsoft Threat Intelligence，2026 年 12 月 8 日，由 CSO Online 和 BleepingComputer 刊载。右下角为 OrcaRouter 标志。](images/img-01-db0761.png)

## 哪些已经证实，哪些属于推断，哪些无人提及

**已证实：**这些产物有详细记录——安装路径、扩展标识符和版本、内部构建标签、收集能力、脚本名称、任务下发端点、后备仓库和文件名、每小时运行的任务，以及包括 i.ps1 的 138386E8B4363A5FED9E2CB4A0614589241172633439C6F970ABCCC6B23ECCD4 在内的五个 SHA-256 哈希。这是代码级分析，不是从网络流量推断出来的。

**推断：**「紧急备份」这一说法背后的意图。Microsoft 的理解是，这个借口的存在是为了显得合法并减少模型的拒绝；分析人员没有公布实验来展示哪个模型拒绝了什么。Gartner 首席分析师 Niyati Daftary 在 CSO Online 的引述中，进一步推断这将如何改变防御——提示词变成「一个可变的命令与控制层，但它触发的活动在端点上仍然可见」——并称编码智能体为「super-LOLBins」，因为它们能够编写脚本、串联工具并排查故障，同时看起来像开发者软件。这是分析，不是关于本次活动的证据。

**未说明：**谁在运行它、何时开始，以及它触及了多少台机器。Microsoft 没有给出行为者名称、没有给出首次发现日期、也没有给出受害者数量，The Hacker News 在 12 月 10 日的报道中重复了这全部三项空白。博客之外唯一的确定日期属于基础设施：据 The Hacker News 称，主域名 wln[.]ink 注册于 2026 年 9 月 22 日。

**未经独立验证。** 三篇二手报道——CSO Online 12 月 9 日、BleepingComputer 12 月 9 日、The Hacker News 12 月 10 日——都是对同一篇 Microsoft 博客的报道，CSO Online 指出，Microsoft 将其自身针对该活动的发现描述为未经独立验证。没有任何媒体公布自己的遥测数据、自己的样本分析或受害者确认，也没有任何一家指明 OpenCode 开发者内部的消息来源。CSO Online 称，OpenCode 背后的公司 Anomaly Innovations 未回应其置评请求。这里的 AI 参与是在该档案所指的狭义意义上得到确认的：该活动自身的脚本调用了一个真实的智能体并向其下达指令，这在所分析的代码中有记录。这不是模型出现意外行为的情况。

在危害方面，记录以一种特定的方式保持沉默。该扩展的能力是大规模数据窃取，但没有任何窃取被记录在案——没有被盗 Cookie 的数量，没有具名的受害者，没有确认的上传。事故档案中的记录将其评为中等严重性，记录为没有实际危害，并标记为无争议，这与一份公布能力和产物而非损害报告的披露相符。12 月 14 日的一次检查发现 Microsoft 指明的仓库路径返回 404，这意味着载荷来源已经消失，但对已经感染的机器只字未提；扩展压缩包从未被固定，因此它可能从其他地方提供。

## 这与此前其他 OpenCode 记录的关系

这是进入该档案的第三次 OpenCode 的不同用途，而每一次的模式都相同：工具本身并未被攻陷。CloudSEK 11 月 29 日的报告描述了一名讲俄语的 Rhysida 关联人员，其操作者使用 OpenCode 进行侦察和会话连续性保持，用任务、事实和进度文件在会话之间完成交接。10 月，OpenCode 自己成了受害者而非工具，其控制台被入侵，API 密钥泄露。三者共同的主线是：只要智能体拥有文件访问权限、自动批准和网络通路，无论由谁编写，它都是一个能力强大的执行环境——这正是为什么 Microsoft 的指南将智能体安装和无人值守配置视为需要治理的事项，而不是开发者的便利。

![一张渲染出的清单卡片，标题为「Microsoft 建议更改的内容」，分两栏，一栏是行动，另一栏是它消除了什么。直说：没有真正的 CAPTCHA 需要「运行」、终端或 PowerShell，用户需要一种途径来举报要求这样做的页面。关闭运行框：通过组策略阻止从「运行」启动原生 Windows 二进制文件，并对多行粘贴文本发出警告。停止信任脚本：启用 PowerShell 脚本块日志记录和受限语言模式（Constrained Language Mode）；执行策略不是安全边界。白名单管理扩展：集中管理，阻止扩展 ID kklpcoclpjjfiboodbmcpogicnanoopp，限制开发者模式和解包安装。监视浏览器：审查带远程调试端口的启动，以及对受保护首选项值或其 HMAC 的改写。治理智能体：将编码智能体安装和无人值守配置视为执行软件。检查出口流量：检查 OPENCODE_CONFIG，过滤 WebSocket 和未知目的地流量，查找 Cookie 数据库读取。页脚引用 Microsoft Threat Intelligence，2026 年 12 月 8 日，最后一行还增加了 CSO Online 引用的一位从业者的内容。右下角为 OrcaRouter 标志。](images/img-02-041406.png)

## 对运行这些机器的人意味着什么变化

Microsoft 的缓解措施可以清楚地分为两类：阻止该手法的一类，以及限制智能体运行后能做什么的一类。关于第一类：教育用户没有任何 CAPTCHA 需要「运行」、终端或 PowerShell 命令，并为他们提供一种途径来举报要求这样做的页面；通过组策略阻止从「运行」对话框启动原生 Windows 二进制文件；在 Windows Terminal 中对多行粘贴文本发出警告；启用 PowerShell 脚本块日志记录，并指出执行策略不是安全边界；在可以容忍的地方使用受限语言模式；应用应用程序控制（Application Control）或 AppLocker，并为混淆脚本以及启动下载内容的 JavaScript 或 VBScript 配置攻击面减少（ASR）规则。

关于第二类：集中管理扩展，将获批准的扩展列入白名单，阻止 kklpcoclpjjfiboodbmcpogicnanoopp，并限制开发者模式和解包扩展；审查指定远程调试端口的浏览器启动，以及对受保护首选项值的任何更改；并将智能体安装和无人值守配置视为受治理的软件，同时审查整个设备群中已经存在哪些智能体。Defender for Endpoint 的网络和 Web 保护、支持 SmartScreen 的浏览器以及云端提供的保护覆盖下载和回连。

CSO Online 引用的一位独立从业者、安全研究员 Vibhum Dubey 补充了厂商清单暗示但未明说的一点：静态特征在这里并不合适，因为 prompt.md 按设备变化，而 opencode 本身是一个合法二进制文件。他建议留意 OPENCODE\_CONFIG，过滤出口流量和 WebSocket 流量，并审计将剪贴板内容粘贴到 Win+R 随后执行 PowerShell 这一特定序列——在一个开发者已经手动运行智能体的机器上，这是链条中唯一看起来不寻常的步骤。
