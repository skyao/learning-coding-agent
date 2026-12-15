---
title: "Claude Code 云端会话：实战指南"
linkTitle: "云端会话实战指南"
date: 2026-10-06
originalTitle: "Claude Code in the cloud: a field guide to cloud sessions"
sourceUrl: "https://claude.dev/blog/claude-code-in-the-cloud/"
author: "Addy Osmani"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境, 协作流程]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本，图片下载到 images/。原文存为 original.md。

**内容摘要**：文章介绍 Claude Code 云端会话（cloud session）：每个任务在独立的全新虚拟机中运行，仓库被克隆到新分支，可从 claude.ai/code、移动端、桌面端、终端和 Slack 启动。云端会话包含在 Pro、Max、Team、Enterprise 套餐中，不另收云端机器费用，使用与 Claude Code 其余部分相同的用量限额。作者用小型示例仓库 tidepool 演示四个真实云端会话：三个会话在 16 秒内先后启动，分别耗时 61、65、72 秒，在首个启动后 87 秒全部完成，其中修复 flaky 测试的会话连续运行测试套件 40 次零失败，更新文档的会话找出 5 处文档错误，日志重构的会话新增 5 个测试；第四个从手机发起的提问发现潮汐预测在时间窗口边界漏检的 bug。云端会话的 GitHub token 不进入虚拟机而由代理持有，仓库内的 `CLAUDE.md`、skills 等配置随仓库带入而个人 `~/.claude` 不会，空闲虚拟机会被回收，规格约为 4 vCPU、16 GB 内存、30 GB 磁盘。文章还列出适合云端会话的七类工作流（并行清理积压、反复验证修复、桌面规划后云端构建再用 `--teleport` 拉回终端、手机跟进、处理 CI 失败与评审意见、定时或事件触发的 routine、运行不完全信任的代码）以及首次连接 GitHub 的常见问题排查和云端环境配置建议。

**保留理由**：基于真实会话给出云端会话的完整操作指南，补充了本地与云端的取舍、七类适用工作流、GitHub 连接排错和隔离细节。

---

Claude Code 云端：云端会话实战指南

当 Claude Code 在属于自己的机器上运行时，会发生哪些变化；哪些工作流因此受益；以及如何第一次就成功连接 GitHub。

你大概会在自己的笔记本电脑上的终端里运行 [Claude Code](https://claude.com/product/claude-code)。这样的会话在三个方面依赖于这台笔记本：

- 它共享你的工作树，因此同一仓库上的两个会话可能会编辑相同的文件，并争抢同一个端口。
- 它使用你的凭据运行。
- 当你的电脑休眠或 Wi-Fi 断开时，它就会停止。

[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web)（cloud session）让 Claude Code 在一台独立的机器上运行。每个任务都会得到一台全新的虚拟机（virtual machine），你的仓库会被克隆到一个新分支上，并且已完成环境的初始化设置。

你可以从 [claude.ai/code](https://code.claude.com/docs/en/web-quickstart)、[Claude 移动应用](https://code.claude.com/docs/en/mobile)、[桌面应用](https://code.claude.com/docs/en/desktop#run-long-running-tasks-in-the-cloud)、你的[终端](https://code.claude.com/docs/en/claude-code-on-the-web#from-terminal-to-cloud)和 [Slack](https://code.claude.com/docs/en/slack) 启动一个云端会话。随后你可以在浏览器、移动应用和桌面应用中跟进它。工作完成后，它会留在一个分支上，你可以将其转为拉取请求（pull request）。

云端会话包含在你的 Pro、Max、Team 或 Enterprise 套餐中，不额外收费：云端机器没有单独的费用，会话使用与 Claude Code 其余部分相同的用量限额。根据你的套餐，组织所有者可能需要先[开启云端会话](https://claude.ai/admin-settings/claude-code)。

为了写这篇指南，我在一个小型示例仓库上运行了四个真实的云端会话。它们的对话记录、差异（diff）和耗时贯穿全文。仓库和截图中的用户都是虚构的。工作内容、输出和数字来自这些会话。

云端会话的一大优势是，你可以同时运行多个任务，而它们不会相互妨碍。下面是我在 16 秒内先后启动的三个会话，每个都在自己的机器上运行。要是在我的笔记本上，我只能一个接一个地运行它们，或者把时间花在让它们互不干扰上。

[视频：同一仓库上三个云端会话的真实时间线，单位为从首次启动起算的秒数。斜线填充的条是重建示例仓库的初始化步骤（正常使用时由克隆 GitHub 仓库取代），每个点是一次工具调用。](https://claude.dev/media/84f43e2c4f4d1dce037e0807473d5bc41652ecd6a8dbffa5a835407a9bcc180f.mp4) — 三个虚拟机中三个云端会话的时间线，它们在 16 秒内先后启动。经过一段斜线填充的初始化条后，修复不稳定测试的会话在 65 秒时完成，测试套件运行 40 次、0 次失败；文档改写会话在 62 秒时完成，修复 5 处文档错误；结构化日志改动的会话在 87 秒时完成，输出 JSON 日志并新增 5 个测试。

## 三个任务，一个仓库，三台机器

示例仓库是 **tidepool**，一个小型 Node API，用于预测三个虚构港口的潮汐。它有三个普通的问题：一个测试大约每四次运行失败一次；API 文档描述了代码已经不再读取的参数；日志记录器通过拼接字符串来构造每一行。

我在 16 秒内先后启动了三个云端会话，每个问题一个。我是以编程方式启动它们的，而且由于 tidepool 不在 GitHub 上，每个会话都会先从提示词中的文件重建仓库。如果是真实的仓库，你可以跳过这一步；从终端启动时，每个会话就是一条 `claude --cloud` 命令。这三个提示词（缩短后）是：

```shell
claude --cloud "npm test fails maybe one run in four. Find the flaky test, fix the root cause in the code (not the test), and prove it by running the suite at least 30 times in a row."
claude --cloud "docs/API.md is out of date with src/server.js. Rewrite it so every endpoint, parameter, default and response shape matches the code. Start the server and run each curl example to check it."
claude --cloud "Make src/logger.js emit one JSON object per line, keep LOG_LEVEL, and log method, path, status and duration_ms as fields. Add a test for the logger."
```

这三个会话分别运行了 61、65 和 72 秒，三个会话都在第一个启动后 87 秒时完成。重建仓库大约占每次运行的三分之一到一半多一点。结果如下。

- **不稳定的测试。** Claude 在 `TtlCache.get` 中发现了一个竞态条件。缓存只在加载器完成后才存入值，因此在加载期间对同一键的第二次 `get` 会再次调用加载器。Claude 修改了缓存，将进行中的 promise 存起来，在加载失败时删除该条目，并连续运行 `npm test` 40 次，零失败。
- **文档。** Claude 启动了服务器，对每个端点分别运行 curl，发现了旧文档的五个错误之处。它列出了 API 从不返回的字段，记录了代码会忽略的 `days` 参数，把以米为单位的高度写成了英尺，遗漏了 `/next-high` 端点，并且没有写错误响应。它还发现格式错误的 `from=` 值会返回空列表和 200 状态码，并把它作为注意事项记录下来，而没有修改未被要求改动的服务器代码。
- **日志记录器。** Claude 编写了 JSON 日志记录器，把请求日志改为结构化字段，并增加了五个测试。它的提交带着一个失败的测试进入了仓库，于是 Claude 将缓存测试重跑了八次，看到其中五次失败，并将失败追溯到第一个会话正在修复的同一个竞态条件。它提出了相同的修复方案，但因为不在自己的任务范围内而没有改动缓存，并在总结中说明测试套件并不干净。

![claude.ai/code 显示 Structured logging 会话：展开的 src/server.js 差异，用 logger.info('request', { method, path, status, duration\_ms }) 取代了用字符串拼接的请求日志，以及 claude/structured-logging 的分支栏和 Create PR 按钮。](images/img-01-7e46c9.png)

*claude.ai/code 界面中的三个会话，在本地运行并回放它们的真实对话记录。初始化步骤已精简，路径显示在 /home/user 下，侧边栏底部的三个标题是填充内容，模式标签显示的是默认值。*

![Fix the flaky test 会话：修补 cache.js 并将测试套件运行 40 次的命令，其输出 runs=40 fails=0，以及 Claude 对 TtlCache.get 中竞态条件的解释。](images/img-02-8d1cb2.png)

*Fix the flaky test 会话*

![Update the tidepool API docs 会话：Claude 对旧 docs/API.md 五处错误的总结。](images/img-03-732830.png)

*Update the tidepool API docs 会话*

[视频：同一本地构建的 20 秒录屏：在三个会话之间点击切换，然后滚动日志记录器会话的对话记录](https://claude.dev/media/f821b611fd96e1d6e5ef41e731d1c13a0b9d2fd5fa09d2e0c593f9d38a1a5095.mp4) — 在侧边栏的三个会话之间点击切换，然后滚动日志记录器会话的对话记录。

日志记录器的结果说明了为什么云端会话适合并行工作。每个会话都有自己的一份仓库副本、自己的进程和自己的分支。文档会话和日志记录器会话都启动了 API 服务器来进行测试，彼此互不影响。在同一台笔记本上，两个智能体在同一个检出中工作会编辑相同的文件，除非各自选择不同的端口，否则还会在端口上发生冲突。

由于这种隔离，日志记录器会话无法获知第一个会话正在进行的缓存修复。按文件边界拆分并行任务，按合理的顺序合并分支，并预期某个会话会报告另一个会话已经在修复的问题。

## 深入 Claude Code 云端会话的内部

云端会话是运行在 Anthropic 管理的基础设施上的 Claude Code 会话，或者通过[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)运行在你组织自己的机器上。下图展示了其中的组成部分。图后的四点是最会改变你工作方式的地方。

![你从浏览器、手机、桌面应用、终端、Slack 或 routine 启动会话。它在一台全新的虚拟机中运行，仓库被克隆到 claude 分支，Claude Code 处于自动模式，并已完成你的环境设置。GitHub 流量经过一个代理，该代理在虚拟机之外持有你的令牌；其他流量经过一个应用网络允许列表的安全代理。最终产出是一个分支和一个拉取请求。](images/img-04-0e02c5.png)

*云端会话的构造。智能体能接触的一切都在虚拟机内部。你的 GitHub 令牌和网络策略在虚拟机之外。*

- **每个任务都有独立的机器。** 一台全新的虚拟机，你的仓库被克隆到一个新分支，因此会话之间无法触碰彼此的文件或端口。见[安装了哪些工具](https://code.claude.com/docs/en/cloud-environments#installed-tools)。
- **你的 GitHub 令牌永远不会进入虚拟机。** 代理持有它，会话拿到一个短期凭据，只能推送到它自己的工作分支。见 [GitHub 代理](https://code.claude.com/docs/en/cloud-environments#github-proxy)。
- **仓库里的 Claude 配置会随仓库带入，个人配置则不会。** `CLAUDE.md`、规则、技能（skills）、智能体（agents）和命令会随仓库一起传递，而你的 `~/.claude` 留在你的笔记本上。见[云端会话中的设置](https://code.claude.com/docs/en/settings#settings-in-cloud-sessions)。
- **空闲虚拟机会被回收。** 重新打开会话时，你会得到一台恢复了对话的全新虚拟机，所以请提交你在意的工作。见[环境过期](https://code.claude.com/docs/en/claude-code-on-the-web#environment-expired)。

关于规格、[权限模式](https://code.claude.com/docs/en/permission-modes)和网络级别，见[云端环境文档](https://code.claude.com/docs/en/cloud-environments)。

## 本地还是云端？

云端会话并不会取代本地会话，大多数人两者都会使用。下表展示它们的差异，后面的段落说明各自适合什么场景。

|                           | 本地会话                                                                  | 云端会话                                                                                                |
| ------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| 运行在                    | 你的机器                                                                   | 每个任务一台全新的虚拟机                                                                                     |
| 笔记本休眠或离线          | 会话停止                                                              | 会话继续运行                                                                                      |
| 同一仓库上的多个任务      | 分开的工作树（worktree）、端口和小心处理                                             | 每个任务一台虚拟机和一分支                                                                               |
| 智能体能访问的范围        | 你的用户账户能访问的一切，包括 SSH 密钥、云 CLI 和 `~/.claude` | 仓库、你设定的网络级别、你启用的连接器，以及会话范围的 GitHub 凭据 |
| 启动或跟进的入口          | 那台机器，或通过远程控制使用你的手机                             | 浏览器、手机、桌面应用、终端、Slack、API 调用或计划任务                                          |
| 审批                      | 任何模式，包括逐条命令审批                                                | 自动（Auto）、接受编辑（Accept edits）或计划（Plan）                                                                                   |
| 结束时留下                | 你工作树中的变更                                                      | 一个分支，需要时可生成拉取请求                                                               |
| 计算                      | 你的机器                                                                   | 无单独的算力费用；使用你套餐的限额                                                          |

当任务需要只有你的机器才有的东西时，留在本地。这包括带有真实本地数据的数据库、通过 VPN 访问的服务、GPU、手机模拟器，或你桌上的硬件。如果你希望在几秒内于自己的浏览器中看到每一项改动——紧凑的视觉反馈循环——也应留在本地；当你的组织采用会关闭云端会话的[零数据保留](https://code.claude.com/docs/en/zero-data-retention)（Zero Data Retention）时，也同样如此。

有两个功能介于两者之间。**远程控制**让会话留在你的机器上，同时你可以从手机或浏览器操控它。**[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)**（Self-hosted environments）处于 Team 和 Enterprise 的 beta 阶段，在你组织自己的基础设施上运行云端会话，因此可以访问私有网络。

如果这些都不适用，那么这个任务就非常适合放到云端。下一节介绍最能从中获益的工作流。

## 适合云端会话的七类工作流

这些工作流把上表中的差异落到实处：每个任务一台独立的机器、你离开时仍在运行的会话，以及最后供你审阅的分支。

### 1. 并行清理积压任务

假设你有五个互不相关的小修复。在本地，你会一个接一个地做，或者设置五个工作树（worktrees），并让它们的端口和依赖安装互不干扰。在云端，你会启动五个会话，然后审阅五个分支。

```shell
claude --cloud "Fix the flaky test in auth.spec.ts"
claude --cloud "Update the API documentation"
claude --cloud "Refactor the logger to use structured output"
```

`claude --cloud` 会根据你当前的分支克隆你的 GitHub 远程仓库，所以请先推送本地提交。在虚拟机启动期间，CLI 会显示一个实时的初始化步骤清单，并将你输入的任何内容排队。

把每个任务写成一张自包含的工单，说明哪里有问题、完成的标准是什么样的，以及如何证明。修复不稳定测试的提示词指定了证明方式：连续运行测试套件至少 30 次。该会话运行了 40 次。

当这些任务属于一项更大的工作时，**[项目](https://claude.com/blog/projects-redesigned)**（project，Pro 和 Max 的公开测试版）会运行一个协调者对话，为你启动并跟踪云端会话。然后它按状态将它们分组：正在进行、等待你处理、可审阅。

### 2. 让它自己证明修复有效

不稳定的测试是需要反复证明的工作中最典型的例子：你必须一次又一次地运行测试套件，而你不希望这个循环占用你正在工作的机器。在云端，Claude 修补了缓存，并在一条命令中把整个套件运行了 40 次。

![不稳定测试会话的 Bash 步骤：对 src/cache.js 的补丁缓存了进行中的 promise，随后是一个将测试套件运行 40 次的循环，输出为 runs=40 fails=0。](images/img-05-220f94.png)

*四十次运行，零失败：不稳定测试会话的真实命令和输出，在本地运行的 claude.ai/code 界面中回放。Claude 修补了 src/cache.js，并在一步中把完整套件循环运行了 40 次。路径显示在 /home/user 下。*

虚拟机没有算力费用，它的 CPU 也不是你的，所以可以要求充分的证明。运行测试套件 200 次、跨 50 个提交二分查找回归、运行较慢的集成测试层，或者像文档会话那样启动应用并用 curl 请求它。

Claude 的每一轮交互仍会计入你的套餐，但一条命令中的长时间测试运行消耗很少。[前台命令](https://code.claude.com/docs/en/cloud-environments)默认在 2 分钟后超时（最多 10 分钟），之后会在后台继续运行最多 30 分钟。你可以在环境的变量中通过 `BASH_DEFAULT_TIMEOUT_MS` 和 `BASH_MAX_TIMEOUT_MS` 提高默认值。

### 3. 在桌前规划，在云端构建，在终端收尾

对于更大的改动，先在来回沟通成本低的地方就方案达成一致。以计划模式启动 Claude，一起制定计划，提交计划并推送。

```shell
claude --permission-mode plan
# ...agree on the plan, save it to docs/migration-plan.md, commit and push...
claude --cloud "Execute the migration plan in docs/migration-plan.md"
```

云端会话构建期间，你的终端可以自由处理其他工作。完成后，把会话拉回本地手动收尾。

```shell
claude --teleport            # pick a cloud session
claude --teleport <session-id>
```

Teleport 会检查你是否在同一仓库中，获取该会话的分支、检出该分支，并把整个对话加载到你的终端。你需要一个干净的工作树（它会提议暂存改动），并且该分支必须已推送。在 Claude Code 内部，`/teleport`（或 `/tp`）会打开同一个选择器，先执行 `/tasks` 再按 `t` 也可以。桌面应用则方向相反，其 **Open in** 菜单会把本地会话发送到云端。

### 4. 用手机查看进度

Claude 应用中的 Code 标签页会连接到相同的会话。你可以从手机启动任务、跟进任务、操控任务、回答 Claude 提出的问题，或让 Claude 关注某个拉取请求。

有些问题，等你走到键盘前时大概已经忘了，这类问题很适合用手机来问。我向第四个会话提出了一个你会随手在手机上输入的问题：tidepool 如何预测潮汐，以及它在时间窗口边缘可能出什么错？它运行代码来验证自己的回答，并发现了一个真实的 bug。循环从不检查第一个或最后一个样本，因此 API 会漏掉恰好落在窗口起点的高潮。

![手机宽度的 claude.ai/code 显示 Claude 回答的开头：predictTides 有两个边缘问题，已通过运行确认，并带有一个「工作原理」小节。](images/img-06-32b47b.png)

*通过手机提出的问题：浏览器中以手机宽度显示的 claude.ai/code（并非原生应用），在本地运行并回放第四个会话的真实回答*

![回答的结尾：一张表格，统计各站点报告的高潮和低潮出现等高相邻值的频率，以及提出的修复方案。](images/img-07-7c7fc0.png)

*Claude 通过针对示例数据运行代码来验证每项结论，且未修改任何文件*

### 5. 把 CI 失败和评审意见交给 Claude

在仓库上安装 Claude GitHub App 后，云端会话可以关注拉取请求并针对其发生的情况采取行动。在 claude.ai/code 中某个会话的 CI 栏里，开启 **Auto-fix**。你也可以在终端中于 PR 分支上运行 `/autofix-pr`、让移动应用关注该 PR，或把 PR URL 粘贴到会话中。

Claude 会推送针对失败检查和评审意见的明确修复，并解释它改了什么。对于任何含糊或涉及架构的问题，它会向你询问。评审线程中的回复会以你的 GitHub 用户名发布，并标注为 Claude Code。Claude 不会收到与基础分支产生合并冲突的通知，所以请要求它执行 rebase。它的评论还可能触发由评论驱动的自动化，例如 Atlantis。

### 6. 无需亲自启动就能开始工作

**例行任务（routine）**（研究预览）是若干保存下来的资源，用于完成某项任务，例如提示词、仓库、连接器和环境。每次运行都是一个由触发器启动的云端会话。触发器可以是计划时间（最高频率为每小时一次）、对 routine 自身端点的 HTTP 调用，或 GitHub 事件（例如拉取请求打开或发布）。你可以在 claude.ai/code/routines、桌面应用中创建 routine，或在 CLI 中使用 `/schedule` 创建。Routine 运行时不会出现审批提示，默认推送到以 `claude/` 为前缀的分支。

还有两个较小的工具在这里有帮助。你可以在任何已登录的机器上（包括 CI 任务）向正在运行的会话排队发送一条后续消息。

```shell
claude -p "The integration tier is green now; rebase on main and push" --cloud <session-id>
```

你还可以收藏一个预填好的会话。像 `claude.ai/code?prompt=Triage+the+newest+issues&repositories=acme-labs/tidepool` 这样的 URL 会在打开 claude.ai/code 时预先填好提示词和仓库。

### 7. 运行你并不完全信任的代码

贡献者的拉取请求、新依赖的安装脚本，或你五分钟前克隆的仓库，都可能运行你尚未读过的代码。在你的笔记本上，这些代码运行在你的 SSH 密钥、云 CLI 会话和浏览器配置文件旁边。在云端会话中，它在一台一次性的虚拟机中运行，那里没有这些东西，只有会话范围的 GitHub 凭据，以及[一个你可以收窄的网络](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents)。

把环境的网络访问设为 **None** 以获得最严格的运行环境，或保持 **Trusted**，它允许包仓库、GitHub 和主要云 SDK 的主机。即使在 None 下，Claude Code 仍会向 Anthropic API 发送请求，因此数据仍可能以这种方式离开虚拟机，而且会话仍然可以推送到自己的分支。所有出站流量都会经过一个记录主机名的代理。

## 顺利连接 GitHub，不卡住

如果你的第一个云端会话出了问题，最可能的原因是 GitHub。大多数问题源于云端会话需要两项独立的 GitHub 权限。

- **使用 GitHub 登录**告诉 Claude 你是谁。
- **在账户或组织上安装 Claude GitHub App**，决定 Claude 在那里可以看到哪些私有仓库。

公开仓库只需第一项就能工作。私有仓库需要第二项，且要装在拥有该仓库的账户或组织上。如果你连接了 GitHub 却缺少某个私有仓库，通常是因为 App 没有安装在拥有它的账户或组织上。

| 你已连接的内容                      | 公开仓库 | 你的私有仓库           | 组织的私有仓库        | Auto-fix、GitHub 触发器、projects |
| ------------------------------------------ | ------------ | ---------------------------- | ----------------------------- | ----------------------------------- |
| 仅使用 GitHub 登录                 | 是          | 否                           | 否                            | 否                                  |
| + 在你的个人账户上安装 App             | 是          | 是                          | 否                            | 你的仓库                          |
| + 在组织上安装 App（所有者批准） | 是          | 仅在个人账户也安装时 | 是                           | 组织仓库                           |
| `/web-setup`（你的 `gh` 令牌）             | 是          | 是                          | 你的令牌能访问的范围 | 否，需要 App                   |

### 路径 A：在浏览器中连接（推荐）

在 [claude.ai/connect-github](https://claude.ai/connect-github) 连接你的 GitHub 账户，然后在拥有你仓库的账户或组织上安装 Claude GitHub App。对于组织，通常需要所有者批准安装。[快速入门](https://code.claude.com/docs/en/web-quickstart)会逐步介绍每一步。

![带有 Connect to GitHub 按钮的 Code with Claude anywhere 界面。](images/img-08-cf585c.png)

*第 1 步，使用 GitHub 登录。claude.ai/code 的引导界面，使用示例数据在本地运行；插图中的仓库名称和 Research preview 标签是产品自带的图稿。*

![Connect your repositories 界面，要求你在仓库上安装 Claude GitHub App，带有 Skip 和 Connect repositories 按钮。](images/img-09-a6d214.png)

*第 2 步，安装 Claude GitHub App*

如果 GitHub 没有把你送回 claude.ai/code，[claude.ai/connect-github](https://claude.ai/connect-github) 的连接页面会显示一份针对常见原因的简要检查清单。其中之一是单点登录步骤，如果你跳过它，组织的仓库会被隐藏。

![Didn't finish connecting 界面，包含五条提示：登录正确的 GitHub 账户；在单点登录步骤中授权每个组织；如果看到 GitHub connection not completed 就重新开始；先连接你自己的账户，之后让所有者批准组织访问；或者从终端运行 /web-setup。](images/img-10-02d899.png)

*如果 GitHub 没有把你送回：产品自带的 GitHub 连接中断检查清单，来自本地运行的 claude.ai/code 界面中的快速设置引导流程*

Auto-fix、由 GitHub 触发的 routine 和 projects 也依赖该 App，因此即使你通过其他方式连接，也请安装它。

### 路径 B：在终端中使用 /web-setup 连接

如果你已经在使用 `gh` CLI，在 Claude Code 中运行 `/web-setup`，将你的 `gh` 令牌发送到你的 Claude 账户。之后会话就能访问该令牌可访问的任何仓库，无论是否安装了 App。完整步骤见[从终端连接](https://code.claude.com/docs/en/web-quickstart#connect-from-your-terminal)。在 Team 和 Enterprise 套餐上，所有者需要先开启[快速设置](https://code.claude.com/docs/en/claude-code-on-the-web#quick-setup-for-team-and-enterprise)（Quick setup）。

### 路径 C：一次性任务跳过 GitHub

在一个没有 GitHub 远程仓库、或未安装 App 的仓库中运行 `claude --cloud`，Claude Code 会改为上传你仓库的一个打包文件，而不是克隆它。只有当你的 GitHub 连接对该仓库有推送权限时，会话才能推回。文档列出了[打包文件包含与不包含的内容](https://code.claude.com/docs/en/claude-code-on-the-web#send-local-repositories-without-github)。

### 如果你使用 Team 或 Enterprise

所有者有一份简要清单：在 [claude.ai/admin-settings/connectors](https://claude.ai/admin-settings/connectors) 开启 GitHub 连接器，在 [Claude Code 管理员设置](https://claude.ai/admin-settings/claude-code)中允许云端会话，在组织的仓库上安装 Claude GitHub App（或批准成员的请求），并决定是否开启[快速设置](https://code.claude.com/docs/en/claude-code-on-the-web#quick-setup-for-team-and-enterprise)。使用 IP 允许列表或 GitHub Enterprise Server 的组织还有额外一步。见关于 [IP 允许列表](https://code.claude.com/docs/en/claude-code-on-the-web#limitations)和 [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server) 的文档。

### 如果仍然无法工作

| 你看到的现象                                                        | 原因                                                                                                                                        | 修复方法                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 选择器中缺少某个私有仓库                     | App 未安装在拥有它的账户或组织上，或 App 的仓库访问范围排除了它                                  | 在那里安装 App，或在你的 GitHub 设置中把该仓库添加到 App 的 Repository access 中                                                                                                                                   |
| 报错称你必须是该组织的所有者才能关联它 | 组织阻止了成员身份检查，通常是因为有待处理的 App 权限请求、IP 允许列表或 SAML 单点登录 | 让所有者在组织的 GitHub App 设置中接受待处理的权限请求，为已安装的 GitHub App 开启 IP 允许列表继承，或（在 SAML 下）授予 Claude 访问该组织的权限                     |
| 连接后组织的仓库立刻缺失  | 组织使用 SAML 单点登录，而授权步骤被跳过了                                                          | 在 GitHub 的「Single sign-on to your organizations」步骤中，继续之前点击每个组织旁边的 **Authorize**。如果你已经跳过，请在你的 GitHub 设置中为 Claude 授权该组织，然后重新连接 |
| 每个云端会话都因身份验证错误而失败              | 你的 Claude 组织使用了 IP 允许列表                                                                                              | 联系支持团队豁免 Anthropic 托管的服务                                                                                                                                                                                       |

其他情况请参见文档中的[故障排查](https://code.claude.com/docs/en/claude-code-on-the-web#troubleshooting)，包括[连接 GitHub 后没有出现仓库](https://code.claude.com/docs/en/web-quickstart#no-repositories-appear-after-connecting-github)。要完全断开 GitHub，请使用 claude.ai/customize/connectors。

## 为会话提供自查工作所需的条件

能够运行你的测试的会话，会在交回工作之前先检查自己的工作。如果没有这一点，你审阅的就是没人运行过的改动。本指南演示中的大部分价值都来自 Claude 实际运行了东西：测试套件运行 40 次、启动服务器并执行 curl、在窗口边缘计算潮汐。十分钟的环境配置就能给 Claude 一个运行这些检查的办法。

![添加云环境对话框，名称为 tidepool，网络访问为 Trusted，LOG\_LEVEL=debug，以及一个用 apt-get 安装 shellcheck 的初始化脚本。](images/img-11-593cb6.png)

*在 claude.ai/code 界面中添加云环境，以示例值在本地运行：名称、网络访问级别、.env 格式的变量和初始化脚本*

- **从 Default 环境开始。** 它使用 Trusted 网络访问、没有变量也没有初始化脚本，对大多数 JavaScript、Python、Go 和 Rust 仓库来说已经足够。
- **为机器使用初始化脚本（setup script）。** 它在 Claude Code 启动前以 root 身份运行，因此 `apt install` 可用。它必须以退出码 0 结束，否则会话不会启动；并且应在约五分钟内完成，以便环境被缓存。之后，新会话会从磁盘上已装有你工具的镜像快照启动。当你修改脚本或允许的主机时，以及大约每七天，缓存会重建。
- **为项目使用 [SessionStart 钩子](https://claude.com/resources/articles/how-to-configure-hooks)。** 把 `npm install` 及类似步骤放进仓库的 `.claude/settings.json` 中的钩子，这样它们在本地和云端的运行方式相同。如果某个步骤只应在云端运行，检查 `CLAUDE_CODE_REMOTE`。仓库钩子会在单仓库会话中加载。
- **在每个会话中启动服务。** 缓存存储的是文件，之前运行的进程不会保留。让 Claude 运行 `service postgresql start`，或在 SessionStart 钩子中执行。
- **选择能起作用的最窄网络级别。** Trusted 覆盖常见的软件源。使用 Custom 添加私有软件源，仅在任务需要开放互联网时使用 Full。更改会在大约一分钟内到达正在运行的会话。
- **不要把密钥放进共享变量。** 环境变量对使用该环境的任何人都可见。在 Pro 和 Max 上，环境的 API 凭据会在虚拟机之外为指向你所指定主机的请求附加密钥，因此密钥从不会存放在变量里。
- **把命令写进 CLAUDE.md。** 你个人的 `~/.claude` 不会到达云端虚拟机。如果 Claude 需要知道如何运行集成测试，仓库必须写明。

## 值得养成的习惯

- **一个任务，一个会话。** 小而独立的会话更容易审阅，丢弃的成本也更低。
- **要求证据。** 明确指出能证明任务完成的命令，并在看差异之前先读 Claude 的总结。
- **在 `claude --cloud` 之前推送。** 虚拟机会从 GitHub 克隆，因此未推送的提交不会到达虚拟机。
- **长任务中随时提交。** 空闲虚拟机会被回收。
- **在差异视图中审阅。** 行内评论会批量并入你的下一条消息，**Create PR** 可以创建一个完整的 PR、草稿 PR，或 GitHub 的撰写页面。
- **在 Claude 工作时操控它。** 你在 Claude 工作时发送的消息会排队，你可以撤回一条已排队的消息。
- **分享会话。** 在 Team 和 Enterprise 上，把会话可见性设为 Team，让审阅者能读取改动是如何完成的。来自云端会话的提交带有一个 `Claude-Session` 尾注，链接回对话记录。
- **注意你的限额。** 并行会话会并行消耗你套餐的限额，因此五个会话的消耗速度大约是一个会话的五倍。Routine 有自己的每小时上限，而 [projects](https://code.claude.com/docs/en/claude-projects) 每天最多可启动 200 个新线程。

## 常见问题

**谁可以使用云端会话？** Pro、Max 和 Team 套餐，以及拥有高级席位（premium seat）或 Chat + Claude Code 席位的 Enterprise 用户，并使用 claude.ai 账户登录。使用 Console API 密钥或第三方提供方时不可用。见[云端会话文档](https://code.claude.com/docs/en/claude-code-on-the-web)。

**我的数据去哪里？** Anthropic 会存储会话对话记录，保留时间取决于你的套餐和模型改进设置。虚拟机在空闲后会被回收，删除会话会移除其数据。见[数据使用](https://code.claude.com/docs/en/data-usage)和[安全](https://code.claude.com/docs/en/security)。

**Claude 会用我的云端会话数据训练吗？** 云端会话遵循与 Claude Code 其余部分相同的政策。在 Team、Enterprise 和 API 上，除非你的组织选择加入，否则 Anthropic 不会用你的代码或提示词训练模型。在 Free、Pro 和 Max 上，这取决于你的[模型改进设置](https://claude.ai/settings/data-privacy-controls)。见[数据使用](https://code.claude.com/docs/en/data-usage)。

**它能处理我的大型仓库吗？** 虚拟机大约有 4 个 vCPU、16 GB 内存和 30 GB 磁盘。把耗资源的安装放进[初始化脚本](https://code.claude.com/docs/en/cloud-environments#setup-scripts)，这样它们只运行一次并进入缓存的快照。

**GitLab 或 Bitbucket 呢？** `claude --cloud` 可以从任何 git 仓库上传打包文件，但会话无法推回到那些主机。Team 和 Enterprise 支持 [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server)。见[平台限制](https://code.claude.com/docs/en/claude-code-on-the-web#limitations)。

**并行分支发生冲突时会怎样？** 会话之间互不知晓。合并一个分支，然后[向另一个会话发送后续消息](https://code.claude.com/docs/en/claude-code-on-the-web#send-follow-ups-from-the-cli)，例如 `claude -p "rebase on main and fix any conflicts" --cloud <session-id>`。

**我会失去本地工具吗？** 用户级配置不会随仓库带入，所以请把团队需要的内容移到仓库中：将 skills 和命令提交到 `.claude/` 下，把项目范围的 MCP 服务器添加到 `.mcp.json`，并在 `CLAUDE.md` 中记录测试命令。[云端会话中的设置](https://code.claude.com/docs/en/settings#settings-in-cloud-sessions)列出了每个会话读取的内容。

## 五分钟上手

设置大约需要五分钟。之后你就可以交出一个任务，合上笔记本，回来时拿到一个可以审阅的分支。

1. 打开 claude.ai/code，或使用你的 claude.ai 账户在 Claude Code 中运行 `/login`。
2. 连接 GitHub，并在你的仓库所在处安装 Claude GitHub App。
3. 选择仓库和 Default 环境。
4. 从你的积压任务中给 Claude 一项任务，并附上能证明它完成的命令。
5. 关闭标签页。稍后用手机查看进度，然后在 claude.ai/code 审阅差异并创建拉取请求。
