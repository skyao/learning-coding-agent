---
title: "Claude Code 周报（2026-12-11）：auto mode、Windows 与 /ship"
linkTitle: "Claude Code 周报 12-11"
date: 2026-12-11
originalTitle: "FRIDAY Claude Code news, 11 December 2026: a new safety check for auto mode, backslashes on Windows and /ship on Windows"
sourceUrl: "https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-11/?lang=en"
author: "Erik van de Blaak"
publisher: "Erik van de Blaak"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [功能更新, 运行环境]
products: [claude-code]
dateNote: "date 取页面 article:published_time；原文另有荷兰语版。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去分类链接、作者与日期信息、封面图和页尾分享链接，站内相对链接补全为绝对地址。原文存为 original.md。

**内容摘要**：这是 2026 年 12 月 11 日的周报，汇总自上次综述以来的四个版本（2.1.339、2.1.340、2.1.341、2.1.345），作者自数 changelog 共 393 行，不到上周 978 行的一半。文中记录发布通道：npm 的 `latest` 指向 2.1.341（12 月 9 日），2.1.345 自 12 月 10 日起在 `next`，`stable` 仍指向 2.1.332；并记录一个自 7 月起存在的安装问题——在 Node.js 18 或 20 上用 npm 安装会装到 6 月的 2.1.197（2.1.345 修复）。本周主线是 auto mode 的内置安全检查退场、改由服务端检查（自 2.1.339 起对尚未获得该检查的会话告警），Windows 上 Bash 自 2.1.340 起按 Git Bash 处理反斜杠，`/ship` 的 watch 开始支持原生 Windows。文中还更正上周说法（Team 计划的 Projects 改为 12 月 17 日默认开启），并列出 12 月 5 日至 11 日 GitHub 新开超过 2,300 个 issue 等用户报告。

**保留理由**：提供官方 changelog 之外的版本与通道时间线（npm 发布时间、`latest`/`next`/`stable` 指向、作者自数行数），以及文档与 changelog 不一致、日期更正等追踪证据；作者明确说未逐项实测。

---

FRIDAY Claude Code 新闻，2026 年 12 月 11 日：auto mode 的新安全检查、Windows 上的反斜杠以及 Windows 上的 /ship

自动模式的内置安全检查即将结束，改由服务端的一项检查接管。本周还有：四个版本发布，Windows 上的 Bash 遵循 Git Bash 的行为，/ship 的 watch 可在 Windows 上使用，而在 Node 18 和 20 上通过 npm 安装得到的是 6 月的版本。

**FRIDAY Claude Code 新闻，2026 年 12 月 11 日。** 自动模式（auto mode）的内置安全检查即将结束。自 2.1.339 起，Claude Code 会对尚未获得其替代方案（Anthropic 服务器上的一项检查）的会话发出警告。在 Windows 上，自 2.1.340 起，Bash 按 Git Bash 的方式处理反斜杠，`/ship` 的监视（watch）现也可在原生 Windows 上使用。自[上一篇综述](https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-04/?lang=en)以来，共发布了四个版本（2.1.339、2.1.340、2.1.341 和 2.1.345），合计 393 行 changelog。

> 于 2026 年 12 月 11 日对照 Claude Code changelog、npm 上的发布日期、code.claude.com 上的官方文档以及 Anthropic 的公告核验。我本人使用 Windows 11 上的 Claude Code 2.1.341。描述来自这些来源；我并未亲自测试每一项功能。本文在 Claude Code 的协助下写成。

**简答。** 如果你只有一分钟，记住这三点。它们是我的挑选，不是官方排名。第一：如果你通过网关或代理使用自动模式，检查你的会话是否获得了服务端检查。自 2.1.345 起，自动模式也不再自行批准沙箱内的 Bash 命令。第二：在 Windows 上，你不再需要一个把反斜杠加倍的钩子（hook）。自 2.1.341 起，Bash 会拒绝大多数经过这类钩子修改的命令。第三：如果你在 Node.js 18 或 20 上用 npm 安装 Claude Code，运行 `claude --version` 看看实际装到的是什么。根据 changelog，你会在那里得到 2.1.197，一个 6 月的版本。

## 上周的公告后来怎么样了？

上一篇综述中的四点有了进展，我给过的一个日期也有变动。

### `/ship` 的 watch 现可在原生 Windows 上运行

上周 [/ship 文档](https://code.claude.com/docs/en/ship-command)还写着「在原生 Windows 上不会启动 watch。」这句话已经不见了。现在的先决条件写着：「要在原生 Windows 上使用 watch，需要 Git for Windows 和 Claude Code v2.1.339 或更高版本」。当 Claude 在 watch 期间没有收到你的消息就自行行动时，它在 Windows 上的 git 命令会写成 `git -c core.hooksPath=//./NUL push`。此时你自己的 git 钩子不会运行。本周的 changelog 没有提到 `/ship` 或 `/steward`；这一改动只出现在文档里。

### /code-review 与 REVIEW.md：文档和云端已更新

上周我写道，changelog 说 `/code-review` 会读取你的 `REVIEW.md`，而文档说的相反。这一点已经纠正。[本地代码审查](https://code.claude.com/docs/en/code-review-local)页面现在说明，当你传入提交范围或不指定目标时，审查会遵循 `origin` 远程仓库默认分支根目录下的 `REVIEW.md`（自 2.1.333 起），以及大多数有已提交更改的子目录中的 `REVIEW.md`（自 2.1.334 起）。2.1.341 还修复了 `/code-review` 在云端会话中忽略该文件的问题。

### VS Code 中的新外观现默认开启

上周你还得自己打开扩展的新外观。自 2.1.339 起，新安装默认启用它。如果你不想要，可在设置中关闭 `claudeCode.newLook`。从 changelog 和文档来看，已有安装保持现有设置。

### 接近 400K 时自动压缩（auto-compact）：投诉仍未关闭

2.1.334 的默认值没有被撤销。要求恢复旧行为的 issue [#113413](https://github.com/anthropics/claude-code/issues/113413) 仍然开着，截至 12 月 11 日有 8 个表情回应。另一份报告 [#116109](https://github.com/anthropics/claude-code/issues/116109) 也加入了它，涉及持续数天的长会话。一项改进：你用 `/autocompact` 选择的大小，现在会在同一模型的大多数后续云端会话中保留。在终端和 VS Code 中这需要 2.1.340 或更高版本。此外 2.1.341 会直接写出摘要，不再先写草稿。这让 `/compact`、自动压缩和 `/rewind` 更快。

### 更正：Team 计划的 Projects 从 12 月 17 日起开启，而非 12 月 9 日

上周我根据公告写道，符合条件的 Team 组织将从 12 月 9 日起默认开启 Projects。Anthropic 的[帮助文章](https://support.claude.com/en/articles/18672918)现在给出了不同的日期：「在 Team 计划中，Projects 将从 2026 年 12 月 17 日起默认开启」。要让它保持关闭，请在该日期之前点击「保持禁用」（Keep disabled）。我没能查明日期何时变动、为何变动。

托管市场（managed marketplaces）仍在等待自动更新。2.1.339 到 2.1.345 没有相关条目，[加载插件](https://code.claude.com/docs/en/plugins/loading)的文档仍将默认值写为「其他所有市场均关闭」。我上周提到的十个 GitHub issue 中，有两个已关闭：[#113427](https://github.com/anthropics/claude-code/issues/113427) 关于 VS Code 中的工作区信任检查（12 月 9 日，以已完成关闭）和 [#113634](https://github.com/anthropics/claude-code/issues/113634)（作为重复项关闭）。其余八个仍然开着。

## 发布了哪些版本，如何更新？

npm 标签 `latest` 下的最新版本是 2.1.341。2.1.345 自 12 月 10 日起位于 `next` 下，并且也在 GitHub 上有正式发布。版本号 2.1.338 以及 2.1.342 到 2.1.344 没有出现在 npm 上。你可以用 `claude --version` 查看自己的版本，用 `claude update` 更新。

| 版本 | npm 上发布时间（UTC） | 文档中的日期 | changelog 行数 | 12 月 11 日的标签 |
| --- | --- | --- | --- | --- |
| 2.1.339 | 12 月 7 日（周一）19:41 | 12 月 7 日 | 123 | 无 |
| 2.1.340 | 12 月 8 日（周二）20:08 | 12 月 8 日 | 75 | 无 |
| 2.1.341 | 12 月 9 日（周三）18:20 | 12 月 9 日 | 90 | `latest` |
| 2.1.345 | 12 月 10 日（周四）19:01 | 12 月 10 日 | 105 | `next` |

我自己数了 CHANGELOG.md 的行数：共 393 行，不到上周 978 行的一半。约四分之一关于 VS Code 扩展（71 行），近十分之一关于自托管运行器（self-hosted runners，31 行）。`stable` 标签仍指向 2.1.332，与 12 月 4 日一样。[安装文档](https://code.claude.com/docs/en/setup)对 stable 的描述是「通常大约一周前的版本，跳过有重大回归的发布」。如果你在 stable 上，你还没有本篇综述或上一篇综述中的 CLI 改动。

## 自动模式有哪些变化？

自动模式的内置安全检查即将移除。到目前为止，Claude Code 会单独向分类器发送请求，判断某个操作是否安全。它的替代方案是 Anthropic 服务器在普通模型请求中顺带执行的一项检查。自 2.1.339 起，Claude Code 会对直接连接或通过网关连接 Anthropic、但尚未获得该检查的会话发出警告。changelog 和文档都没有给出结束日期。

你的会话是否已有服务端检查可显示在 `/status` 中：此时 `Auto mode server` 会显示 `Enabled`。根据[权限模式文档](https://code.claude.com/docs/en/permission-modes)，直接连接的会话会在 Anthropic 逐步推出时获得该检查，每种会话类型有最低版本要求。通过 Bedrock、Vertex、Foundry 或网关连接时，Claude Code 默认请求该检查。最常见的问题出在 LLM 网关或代理没有转发检查请求或其结果。如果没有收到结果，Claude Code 会拒绝该操作，而不是在未经检查的情况下运行它。如果你自己运行网关，请放行该请求和结果。在问题解决之前，文档建议使用手动模式（Manual mode），并为 `-p` 运行中 Claude 可能执行的操作配置允许规则。

只要服务端检查还没有到达你的会话，Claude Code 就会回退到自己的分类器请求，这些请求按 token 用量计费。在 Pro、Max、Ultra 或 Team 计划上你永远不会看到那条通知。在其他账户上，通知以「我们正在改变自动模式，使其在 Claude Code 中不再对分类器请求收费。但此会话不符合条件。」开头。根据[关于这些收费的文档](https://code.claude.com/docs/en/auto-mode-classifier-billing)，API 将在某个时候停止接受这些回退请求。在那之后，在交互式终端会话中，你会亲自批准自动模式本应检查的每个操作，并看到消息 `Auto mode can't check actions in this session, so this one needs your approval`。只有在网关放行检查并且你重启 Claude Code 后，这种情况才会停止；`/clear` 不够。

钩子也受到影响。如果钩子在服务器审查之后更改某个操作的输入，可能导致该操作在没有裁决结果的情况下被拒绝。在终端和 VS Code 中，直接连接 Anthropic API 时，消息会包含：`a hook changed this call's input after auto mode reviewed it`。自 2.1.339 起，Claude Code 会向直接连接或通过网关连接的会话发出关于此类钩子将发生什么变化的警告。

自动模式本周还有这些变化：

- 自 2.1.345 起，沙箱内的 Bash 命令与其他命令一样受到检查。`sandbox.autoAllowBashIfSandboxed` 不再在自动模式中批准它们，针对全部 `Bash` 的询问（ask）规则也会对这些命令进行询问。
- 来自技能、命令和代理的钩子的批准不再在自动模式中生效（2.1.345）。你自己设置中的钩子和插件中的钩子仍可批准。
- 来自 MCP 服务器的浏览器和模拟器操作（例如 Playwright 点击）在安全检查标记它们时会被阻止，即使已有规则允许它们（2.1.340）。
- 在自动模式中，Claude 被要求只停止它自己启动的程序，除非你要求它停止其他程序（2.1.341）。
- 当检查无法运行时，自动模式会更频繁地询问你，而不是拒绝（2.1.339）。
- 自动模式曾把普通工作当成绕过 Claude Code 自己关闭的工具（例如 Windows 上的 PowerShell）的方式而加以阻止。2.1.345 修复了这一问题。

## Windows 用户有哪些新变化？

在我看来影响最大的变化：自 2.1.340 起，Bash 命令按 Git Bash 的方式处理反斜杠。changelog 提出了一个具体任务：「检查技能和指令中带连续两个反斜杠的命令」。如果你在技能、CLAUDE.md 或自己的指令中写了 `C:\\Users\\...` 这样的路径来绕开旧行为，现在这种做法就错了。

2.1.341 更进一步。在那里，Bash 会拒绝大多数反斜杠被 `PreToolUse` 钩子加倍的命令。changelog 写道：「移除这样的钩子：自 2.1.340 起不再需要它，而且它可能让 `rm` 删除错误的文件」。如果你把这样的钩子当作变通方法使用，请移除它。

Windows 方面还有：

- `/ship` 和 `/steward` 可以启动 watch，需要 Git for Windows 和 2.1.339 或更高版本（见上文）。
- 自 2.1.341 起，Bash 命令在写入、移动或删除快捷方式（`.lnk`）和系统文件之前会先询问。
- 当 `%TEMP%` 是短 8.3 名称时，临时路径使用长名称（2.1.339）。使用短路径的钩子和权限规则也应同时写出长路径。
- 位于云盘中仅在线可用且无法读取的 `.claude.json` 曾会被替换为默认设置。2.1.339 修复了这一问题。
- 每个会话的内存占用降低约四分之一（2.1.340）。
- 在 2.1.345 中修复：日语、中文和韩语的乱码输出，PowerShell 中下载和 zip 命令缓慢，以及休眠后子代理和工作流失败。
- 在 2.1.340 中修复：在无法访问的网络驱动器上或通过 SSH 时命令挂起，以及本地 Python MCP 服务器的工具在启动另一个程序时挂起。

下文所述沙箱中新的登录凭据保护不适用于原生 Windows：Bash 沙箱运行在 macOS、Linux 和 WSL2 上。

## 为什么沙箱中的命令再也读不到你的 SSH 密钥了？

自 2.1.341 起，沙箱会向沙箱内的命令隐藏常见的凭据位置。根据[沙箱文档](https://code.claude.com/docs/en/sandboxing)，这些位置包括 `~/.ssh`（`known_hosts`、`allowed_signers` 和 `*.pub` 文件除外）、`~/.aws` 和 `~/.config/gcloud`。通过 SSH 的沙箱内 `git push` 或 `aws` 命令可能因此突然失败。

要让某个位置重新可读，可在用户设置中使用 `sandbox.filesystem.allowRead`。要全部撤销，将 `sandbox.credentials.preset` 设为 `"none"`。桌面应用对管理员有单独的规则。在 2.1.341 中，那里的隐藏功能暂停，只有少数例外。在 2.1.345 中，当只有 `allowedWorkspaceFolders` 开启沙箱时，Code 标签页中的沙箱内命令可以再次读取登录凭据。

## 脚本和 CI 有哪些变化？

在我看来对 CI 最重要的一点：一个从 7 月起就存在的安装 bug。2.1.345 的 changelog 写道：「修复了在 Node.js 18 和 20 上运行 `npm install` 会安装 6 月版本 2.1.197 的问题」。解释在 `engines` 字段中：2.1.197 允许 Node.js 18，2.1.198 要求 Node.js 22 或更高版本，2.1.332 和 2.1.341 也是如此，而 2.1.345 再次允许 Node.js 18。2.1.198 发布于 7 月 1 日。在 `latest` 指向 2.1.341 的现在，我无法确定 Node.js 18 和 20 是否仍会拿到 2.1.197。如果你在 CI 中未固定版本号、在较旧的 Node 版本上运行 Claude Code，请运行 `claude --version` 看看实际运行的是什么。12 月 11 日，2.1.345 仍在 `next` 下，不在 `latest` 下。

此外：

- **接受编辑模式（Accept edits mode）会在每次 `mv` 前询问**（2.1.340）。该模式下的无头运行、后台会话和计划任务现在需要允许规则，例如 `Bash(mv *)`。
- **`claude -p` 在继续另一个账户或 API 密钥的会话之前会停止**（2.1.341，正在逐步推出）。`--allow-account-switch` 或 `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` 可以让它继续。
- **对话框中的按键提示改为小写**，例如 `enter to confirm`（2.1.341）。请更新查找旧文本的脚本。
- **二进制文件采用预先编译（AOT）**（2.1.339）。它们会忽略 `BUN_INSPECT` 和大多数 `BUN_OPTIONS`。在 Linux 上，当 `vm.overcommit_memory=2` 或某些低于 7 GB 的 `ulimit -d` 值时，Claude Code 可能无法启动。如果容器在更新后无法再启动，请往这里排查。
- **`claude -p` 会显示错误**：当 `/compact` 这类内置命令失败时，它现在会显示错误而不是空行（2.1.341）。
- **数值环境变量保留单位**（2.1.339）：`64k` 表示 64000。`60s` 这类时长会被忽略，而不是当作 60 读取。
- **管理员可以锁定推理强度（effort level）**：在受管设置中使用 `lockedEffortLevel`（2.1.340）。

## 为什么 Claude Code 有时会切换模型？

12 月 8 日，Anthropic 扩展了其[关于密码分析的使用政策](https://claude.com/changelog/cyber-safeguards-cryptanalysis)。你不能再使用 Claude 开发「打破广泛使用的密码学的新方法或改进方法」（译注：原文为 "novel or improved methods to break widely used cryptography"）。新增的防护措施已在 Opus 5.5、Fable 5.2 和 Mythos 5.2 上生效。据 Anthropic 称，预计会影响 Opus 上不到 0.006% 的会话。公告称普通工作不应受影响，例如为应用添加加密或替换过时的密码套件。Anthropic 也补充说，防护措施可能错误地标记获准的工作；你可以用 `/feedback` 报告此类情况。

当消息以这种方式被标记时，Claude Code 2.1.345 会自动切换：从 Fable 5.2 切到 Fable 5.1，从 Opus 5.5 切到 Opus 5。2.1.341 修复了手机和网页上的远程控制（Remote Control）在发生此类切换时不通知你的问题。

关于快速模式（fast mode）还有：自 2.1.345 起，订阅者在 `/fast` 中以及启动时快速模式开启的情况下会看到一条通知，说明快速模式从用量额度中扣费。这不是新规则。[快速模式文档](https://code.claude.com/docs/en/fast-mode)早就说订阅者「仅通过用量额度」使用它。2.1.341 修复了 `/model` 和 `/fast` 有时在快速模式并未开启时却说它已开启的问题。

## CLI 中还有什么变化？

### Claude 的提问不再有预览

2.1.339 从 Claude 在终端中提出的多选题里移除了选项预览和「就此聊天」（Chat about this）一行。取而代之的是，你可以在任意选项上输入自己的回答，按 Esc 会把你输入的内容移到提示框中。一位用户在 [#115029](https://github.com/anthropics/claude-code/issues/115029) 中报告，自该版本起，带预览的提问会产生 `InputValidationError`。自 2.1.345 起，Claude 向你提问后，它在同一回复中计划的其他操作不再继续运行。Claude 会根据你的回答重新决定。

### /changelog 与可恢复的工作流

自 2.1.345 起，`/release-notes` 改名为 `/changelog`。它显示自你上次更新以来的新内容，并可搜索；旧名称仍然可用。失败或被停止的工作流可以在 `/workflows` 中按 `p` 键恢复。已经完成的代理不会再次运行。

### 计划模式与记忆

自 2.1.345 起，在计划模式（plan mode）中，Claude 自行决定是否使用 Explore 和 Plan 代理。只有当正确的方法不明确时，它才会建议计划模式。自动记忆（auto memory）可以再次按照你让它记住的许可行事，例如「提交后总是推送」，而无需每次都询问。如果你关闭自动记忆，Claude 会真正停止在已打开的对话中保存记忆。

### 插件

自 2.1.339 起，已打开的会话会自行加载新安装的插件，无需 `/reload-plugins`。`/plugin install <name>@<marketplace>` 会立即以用户作用域安装。插件较多时加载更快，尤其是在 Windows 上（2.1.341）。对第三方市场列表的修改现在通常只有在新版本或重新安装时才会到达你这里（2.1.340）。

### 其他较小改动

- 启动时提示符最多可提前 2 秒出现（2.1.345）。
- 在传递 Shift 点击的终端中，全屏下 Shift 点击无需拖动即可选择文本（2.1.345）。
- `claude login` 和 `claude logout` 现在会指向 `claude auth login` 和 `claude auth logout`（2.1.345）。
- Edit 曾会重写混用 CRLF 和 LF 文件中的每个行尾。2.1.339 修复了这一问题。
- 休息之后使用 `/btw` 会让你的下一条消息再次为整个对话付费。在 2.1.339 中它遵循 `promptCacheTtl`。
- 暂停后或恢复后的第一条消息偶尔会被发送两次，并在用量中计算两次（2.1.339 修复）。
- 在 Bedrock、Vertex 和 Foundry 上，`/model` 中已有 Haiku 5.5（2.1.339）。

## VS Code 扩展有哪些新变化？

自 2.1.339 起，新外观成为新安装的默认样式（见上文）。它还带来了可一键在新会话中启动的建议后续任务、用 Ctrl+F 在聊天中查找，以及 Claude 可以重命名其会话。2.1.339 有 42 行 VS Code 相关改动，其中 28 行是修复。

2.1.345 中的新功能：让 Claude 查看你最近的终端命令及其输出、以及列出你打开的标签页的工具。通过权限规则，你可以让每个工具先询问，或将其关闭。同一版本中的两项修复：在权限提示下消息后按两次 Enter 会批准请求的问题，以及每当打开窗口时会话列表都会启动你的 MCP 服务器和会话钩子的问题。自 2.1.341 起，聊天只会在你信任的文件夹（包括你的主目录文件夹）中启动。在 Windows 上，你在 VS Code 中信任过的文件夹会在终端中再次被询问；这个问题已修复。JetBrains 在四个 changelog 中被提到一次，是一项修复 Linux 终端中重复粘贴的内容。

## CLI 之外发生了什么？

没有新模型，也没有价格变动。但有这些：

- **Slack 中的 Claude Tag 正式可用**：自 12 月 8 日起面向 Team 和 Enterprise 提供。根据[公告](https://claude.com/resources/articles/claude-tag-generally-available-in-slack)，将 Claude 添加到 Slack 没有按席位收费；频道中的工作按用量计费。零数据保留（zero data retention）或 HIPAA 配置的组织不可用。管理员现在可以以只读方式打开 GitHub 仓库（2.1.341）。
- **Claude Desktop 自 12 月 17 日太平洋时间下午 12:00 起忽略四项受管设置**，适用于当前及以后版本；较早版本会继续读取它们。根据[配置 changelog](https://claude.com/docs/third-party/claude-desktop/configuration-changelog)，这四项设置是 `coworkTabEnabled`、`chatTabEnabled` 和 `chatAdvancedFileAnalysisEnabled`（由 `desktopHome` 取代），以及 `sessionRetentionHold`。对于最后一项，它保留的空闲会话届时会被永久删除，且用户不会收到警告。自 2.1.340 起，Claude Code 网关在启动时会警告「四项设置」将在该日期停止被 Desktop 接受；changelog 只点名了 `chatTabEnabled`。
- **独立的 Claude Design 网站于 12 月 14 日关闭**。这自 12 月 1 日起就写在 [Claude changelog](https://claude.com/changelog/claude-design-has-moved-into-claude) 中。如果你在那里有项目，请在 12 月 14 日周一之前迁移或下载它们。
- **在 Claude Platform 上**，Messages API 新增了异步工具，Claude Managed Agents 中的自定义工具也新增了权限策略，取值为 `auto`（12 月 9 日，[发布说明](https://platform.claude.com/docs/en/release-notes/overview)）。Security Center 面向 Enterprise 结束测试版。

## 本周用户报告了哪些问题？

以下报告来自 GitHub 上的用户。就我所见，Anthropic 尚未确认它们。我只阅读了标题、标签和表情回应数。12 月 5 日到 11 日之间，新开了超过 2,300 个 issue。

- [#114233](https://github.com/anthropics/claude-code/issues/114233)（12 月 5 日）是目前最大的一个：据报告，Chrome 中的 Claude 自 12 月 5 日起以「安全限制」为由屏蔽整个 amazon.com，包括 Amazon Ads 和 KDP 报告。12 月 11 日，该 issue 有 325 个表情回应和 217 条评论。旁边至少还有八个类似报告，包括关于 Windows 上 AWS Console 的 [#114246](https://github.com/anthropics/claude-code/issues/114246)。
- [#115029](https://github.com/anthropics/claude-code/issues/115029)（12 月 8 日）：据报告，自 2.1.339 起带选项预览的提问会被拒绝。
- [#115034](https://github.com/anthropics/claude-code/issues/115034)（12 月 8 日）：据报告，CLAUDE.md 中带反斜杠的 Windows 路径的 `@` 导入会被静默跳过。
- [#115947](https://github.com/anthropics/claude-code/issues/115947)（12 月 9 日），标记为 data-loss：据报告，Claude Code 通过 SSH 在 Windows PC 上运行了未请求的 `rd /s /q`，错误的引号处理清除了用户数据。
- [#116200](https://github.com/anthropics/claude-code/issues/116200)（12 月 10 日）：据报告，自 12 月 10 日起使用并行代理和子代理时，额度耗尽得快得多。与前几周一样，表情回应很少，也没有对应的 changelog 条目。

## 更新还是留在 stable？

我的建议，仅供参考。在你自己的开发机器上：更新到 2.1.341。在 Windows 上你就能获得新的反斜杠处理和针对一直运行的命令的修复。如果你使用了将反斜杠加倍的钩子，请先移除它。2.1.345 的修复最多，但仍在 `next` 下。

对于 CI 和构建服务器：先检查实际运行的版本，尤其是在 Node.js 18 或 20 上。如果你在接受编辑模式下工作，为 `mv` 添加允许规则。如果脚本要恢复另一个账户的会话，用新的账户检查测试 `claude -p`。如果你在网关后面运行自动模式，在转到 2.1.345 之前，请在 `/status` 中确认 `Auto mode server` 显示 `Enabled`。stable 仍在 2.1.332，还没有这些变化。

## 常见问题

### Claude Code 的最新版本是什么？

2026 年 12 月 11 日，npm 标签 `latest` 指向 2.1.341，发布于 12 月 9 日。12 月 10 日发布的 2.1.345 位于 `next` 下。`stable` 标签指向 2.1.332。你可以用 `claude --version` 查看版本。

### /ship 现在能在 Windows 上使用吗？

能。根据文档，`/ship` 和 `/steward` 的监视（watch）在原生 Windows 上需要 Git for Windows 和 Claude Code 2.1.339 或更高版本才能启动。对于 GitHub 上的仓库，你还需要 GitHub CLI 2.63 或更高版本。

### 为什么 Claude 在沙箱中不能再用我的 SSH 密钥了？

自 2.1.341 起，macOS、Linux 和 WSL2 上的沙箱会向沙箱内命令隐藏 `~/.ssh` 和 `~/.aws` 等位置。你可以用 `sandbox.filesystem.allowRead` 恢复某一个路径；把 `sandbox.credentials.preset` 设为 `"none"` 可恢复全部。

### 我需要修改 Windows 指令中的反斜杠吗？

是的，如果你把它们写成了双反斜杠。自 2.1.340 起，Bash 按 Git Bash 的方式处理反斜杠。changelog 要求你检查技能和指令中是否出现连续两个反斜杠，并移除将反斜杠加倍的 `PreToolUse` 钩子。

### 为什么我的会话突然使用 Fable 5.1 或 Opus 5？

自 2.1.345 起，当防护措施将消息标记为密码分析时，Claude Code 会切换：从 Fable 5.2 切到 Fable 5.1，从 Opus 5.5 切到 Opus 5。这是遵循 Anthropic 于 12 月 8 日扩展的使用政策。

### 如何关闭 VS Code 中的新外观？

在 VS Code 设置中关闭 `claudeCode.newLook`。自 2.1.339 起，新安装默认启用新外观。

## 本站延伸阅读

- [FRIDAY Claude Code 新闻，2026 年 12 月 4 日](https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-04/?lang=en)，上一篇综述：接近 400K 时自动压缩、REVIEW.md 以及 VS Code 中的新外观。
- [让 Claude Code 自主工作：自动模式、Ralph 循环与 tmux](https://www.vandeblaak.com/blog/claude-code-autonoom-laten-werken-de-complete-gids/?lang=en)。本周，自动模式的安全检查发生了变化。
- [Claude Code 的 Windows 维护](https://www.vandeblaak.com/blog/claude-code-windows-onderhoud/?lang=en)，一篇关于 Windows 11 的实操报告，讲述 Claude Code 在那里擅长什么、不擅长什么。
- [AgentShield 解析：查看并限制 Claude Code 在你电脑上的行为](https://www.vandeblaak.com/blog/agentshield-claude-code-beveiligen/?lang=en)，适合任何用钩子做安全防护的人。
- [终端中的 Claude Code：你可以开启的每种模式和 mod](https://www.vandeblaak.com/blog/claude-code-terminal-modi-mods/?lang=en)，计划模式、自动模式和插件的背景知识。

## 来源与延伸阅读

### 官方文档

- [权限模式](https://code.claude.com/docs/en/permission-modes)，「服务端分类器审查」一节，Anthropic，访问于 2026 年 12 月 11 日。
- [自动模式分类器请求收费](https://code.claude.com/docs/en/auto-mode-classifier-billing)，Anthropic，访问于 2026 年 12 月 11 日。
- [/ship 命令](https://code.claude.com/docs/en/ship-command)，原生 Windows 上 watch 的先决条件，Anthropic，访问于 2026 年 12 月 11 日。
- [使用 /code-review 进行本地代码审查](https://code.claude.com/docs/en/code-review-local)，关于 REVIEW.md 的一节，Anthropic。
- [沙箱](https://code.claude.com/docs/en/sandboxing)，「默认隐藏的凭据」一节，Anthropic。
- [快速模式](https://code.claude.com/docs/en/fast-mode)，Anthropic。
- [加载插件](https://code.claude.com/docs/en/plugins/loading)，自动更新的默认值，Anthropic。
- [安装与发布通道](https://code.claude.com/docs/en/setup)，Anthropic。
- [Claude Desktop 配置 changelog](https://claude.com/docs/third-party/claude-desktop/configuration-changelog)，2026 年 12 月 17 日失效的设置，Anthropic。
- [关于 Team 和 Enterprise 上 Projects 的帮助文章](https://support.claude.com/en/articles/18672918)，Anthropic，访问于 2026 年 12 月 11 日。

### 发布

- [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)，GitHub 上的 Anthropic，版本 2.1.339 至 2.1.345，获取于 2026 年 12 月 11 日。
- [文档中的 changelog](https://code.claude.com/docs/en/changelog)，Anthropic，含每个版本的日期。
- [npm registry，包 @anthropic-ai/claude-code](https://www.npmjs.com/package/@anthropic-ai/claude-code)：发布时间、dist-tags 和 `engines` 字段，查询于 2026 年 12 月 11 日。
- [Claude Platform 发布说明](https://platform.claude.com/docs/en/release-notes/overview)，Anthropic，2026 年 12 月 5 日至 11 日。

### 公告

- [关于我们使用政策及密码分析网络防护措施更新的说明](https://claude.com/changelog/cyber-safeguards-cryptanalysis)，Anthropic，2026 年 12 月 8 日。
- [Claude Tag 现已在 Slack 正式可用](https://claude.com/resources/articles/claude-tag-generally-available-in-slack)，Anthropic，2026 年 12 月 8 日。
- [Claude Design 已迁入 Claude](https://claude.com/changelog/claude-design-has-moved-into-claude)，Anthropic，2026 年 12 月 1 日。

### 用户报告

- GitHub 上 [anthropics/claude-code](https://github.com/anthropics/claude-code/issues) 仓库中于 2026 年 12 月 5 日至 11 日之间开设的 issue：#114233、#114246、#115029、#115034、#115947、#116109 和 #116200，以及上一篇综述中的 #113413、#113427 和 #113634 的状态。Anthropic 未确认。
