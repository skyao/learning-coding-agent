---
title: "Cursor 更新日志合辑（2025 年 10 月–2026 年 3 月）"
linkTitle: "更新日志 10–3 月"
date: 2026-03-04
originalTitle: "Cursor Changelog"
sourceUrl: "https://cursor.com/changelog"
altUrls: ["https://cursor.com/changelog/03-04-26", "https://cursor.com/changelog/2-6", "https://cursor.com/changelog/02-26-26", "https://cursor.com/changelog/02-24-26", "https://cursor.com/changelog/cli-feb-18-2026", "https://cursor.com/changelog/2-5", "https://cursor.com/changelog/02-12-26", "https://cursor.com/changelog/2-4", "https://cursor.com/changelog/cli-jan-16-2026", "https://cursor.com/changelog/cli-jan-08-2026", "https://cursor.com/changelog/2-3", "https://cursor.com/changelog/enterprise-dec-2025", "https://cursor.com/changelog/2-2", "https://cursor.com/changelog/2-1", "https://cursor.com/changelog/2-0"]
author: "Cursor"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 发布]
products: [cursor]
dateNote: "更新日志合辑，共 15 条，覆盖 2025-10-29 至 2026-03-04；date 取区间最后一条的日期（2026-03-04）。"
---

{{< source-info >}}

**收录说明**：收集 cursor.com/changelog 在 2025-10-29 至 2026-03-04 的 15 个条目页，按日期倒序合并为一篇：每个条目保留原标题、原文标注的版本号和正文，各条目地址记在 altUrls；原文存为 original.md。条目中的 Mux 演示视频以占位行保留。

**内容摘要**：2025-10-29 发布的 2.0 引入 Composer 模型、单提示并行最多 8 个 agent 的多 agent 界面、Browser GA 和 macOS 沙箱终端 GA；2025-11-21 的 2.1 改进 Plan Mode、加入编辑器内 AI 代码评审和 Instant Grep 测试版；2025-12-10 的 2.2 推出 Debug Mode、并行 agent 评审推荐和固定聊天；2025-12-18 面向企业发布会话洞察、共享 transcript、billing groups、Linux 沙箱和 service accounts。2025-12-22 的 2.3 聚焦布局定制与稳定性，2026-01-08 的 CLI 更新加入模型列表、`/rules`、`/mcp enable|disable` 并降低 hooks 延迟，2026-01-16 把 Plan/Ask 模式、云端交接（`&`）和单词级内联 diff 带到 CLI。2026-01-22 的 2.4 推出 Subagents、Agent Skills、图像生成和 Cursor Blame，2026-02-12 开放长时运行 agent 研究预览，2026-02-17 的 2.5 加入插件市场、沙箱网络访问控制和异步子 agent。2026-02-18 CLI 支持将计划交接云端并内联渲染 Mermaid ASCII 图，2026-02-24 云 agent 支持 Computer Use，2026-02-26 Bugbot Autofix 可自动修复 PR 问题（超过 35% 的改动被合入基础 PR）。2026-03-03 的 2.6 推出 MCP Apps 与团队插件市场，2026-03-04 Cursor 通过 ACP 进入 JetBrains IDEs。

**保留理由**：按时间顺序汇总了 2025-10-29 至 2026-03-04 的 15 个版本与功能发布条目，保留版本号、日期和关键指标，可用于梳理该阶段的产品演进时间线。

---

## 2026-03-04· Cursor 登陆 JetBrains IDE

Cursor 现已在 IntelliJ IDEA、PyCharm、WebStorm 及其他 JetBrains IDE 中通过智能体客户端协议（Agent Client Protocol，ACP）提供。

[视频：演示（Mux 播放 ID UFhRUS0261RoziCyY9P8iGqY4MEW02MDtOut2VdQOczcA）](https://stream.mux.com/UFhRUS0261RoziCyY9P8iGqY4MEW02MDtOut2VdQOczcA.m3u8)

借助 Cursor ACP，依赖 JetBrains 获得 Java 和多语言支持的开发者，可以使用来自 OpenAI、Anthropic、Google 和 Cursor 的任意前沿模型（frontier model）进行智能体驱动的开发。

直接从 JetBrains IDE 的 ACP 注册表（ACP Registry）安装 Cursor ACP，并用你现有的 Cursor 账户进行认证。

更多信息请参阅我们的[公告](https://cursor.com/blog/jetbrains-acp)。

## 2026-03-03（2.6）· MCP Apps 与团队插件市场

本次发布在智能体聊天中引入交互式界面，为团队提供共享私有插件的方式，并改进调试模式（Debug mode）等核心能力。

#### MCP Apps

[MCP Apps](https://cursor.com/docs/mcp#mcp-apps) 支持直接在 Cursor 内显示交互式用户界面，例如来自 [Amplitude](https://cursor.com/marketplace/amplitude) 的图表、来自 [Figma](https://cursor.com/marketplace/figma) 的图示和来自 [tldraw](https://cursor.com/marketplace/tldraw) 的白板。

#### 插件团队市场

在 Teams 和 Enterprise 计划上，管理员现在可以创建[团队市场](https://cursor.com/docs/plugins#team-marketplaces)，在内部共享私有插件。前往设置页面，在集中治理和访问控制下管理与分发插件。

[视频：演示（Mux 播放 ID CdVMfFAlX7IT9jlLWEy011I1200TBeR9Ip3JN01xujhjmI）](https://stream.mux.com/CdVMfFAlX7IT9jlLWEy011I1200TBeR9Ip3JN01xujhjmI.m3u8)

  

#### 桌面端改进（15）↓↑

- 新增对多个并行调试模式会话的支持。
- 调试模式现在会在每一轮之后清理过时代码。
- 调试模式现在会根据复杂度调整插桩日志（instrumentation logs）的数量。
- 为浏览器工具新增右键上下文菜单和缩放支持。
- 你在智能体聊天输入框中键入时，计划文件的内容现在会纳入自动补全建议。
- 当你在一条聊天消息中附加多张图片时，它们现在以画廊（gallery）形式显示，而不是平铺列表。
- 为 Plan 模式的问题新增多行支持。
- 模态框（modals）加载更快。
- 智能体工作流在多文件编辑和 PR 密集任务上更快、更可预测。
- 改进 PR 与评审上下文，文件/行锚点更准确，diff/hunk 渲染更清晰。
- 终端、Web 和集成操作中的工具使用流程更顺畅，对长时间多步运行的处理更好。
- MCP 设置与配置更可靠，智能体运行期间工具调用体验更清爽。
- 团队与企业策略及访问控制更清晰、更一致。
- 改进 Slack 集成，链接与状态行为更好，团队工作流更易跟进。
- 提高长时间运行的智能体会话的可靠性。

#### 桌面端问题修复（10）↓↑

- 修复计划编辑器中的 Web 链接。
- 修复刷新行为，使分支和 PR 状态显示更可靠。
- 修复评审与合并流程中分支分叉时出现的误报阻塞。
- 修复评审评论中文件与行引用可能不完整或不一致的问题。
- 修复 diff 显示，使新增/删除与 hunk 行信息保留得更准确。
- 修复可能卡住或行为不一致的 MCP 配置对话框。
- 修复模型选择器对部分用户显示重复或不匹配条目。
- 修复不同组织设置下团队权限与访问控制不一致的问题。
- 修复长时间运行工作流中的可靠性问题（超时、重试、中止处理），提高完成率。
- 修复多个调试模式会话之间的端口分配冲突。

#### Web 端改进与修复（2）↓↑

- 改进仪表盘和账户管理，使概览、分析和集合的可见性更清晰。
- 修复仪表盘上账户管理和分析视图的布局问题。

## 2026-02-26· Bugbot 自动修复（Autofix）

Bugbot 可以自动修复它在拉取请求（pull request，PR）中发现的问题。

[自动修复（Autofix）](https://cursor.com/docs/bugbot#autofix)会在各自独立的机器上运行云智能体（cloud agents），测试变更并直接在您的 PR 上提出修复。目前，超过 35% 的 Bugbot Autofix 变更已被合并到基础 PR 中。

[视频：演示（Mux 播放 ID QphCOFfSUb7sOySZbYzCbinykHIXpQUD1hbGCYntx38）](https://stream.mux.com/QphCOFfSUb7sOySZbYzCbinykHIXpQUD1hbGCYntx38.m3u8)

Bugbot 会在原始 PR 上发布评论，预览自动修复的变更，你可以使用提供的 @cursor 命令合并这些变更。如果你愿意，也可以配置自动修复直接将变更推送到你的分支，无需任何交互。

要启用自动修复，请前往你的 [Bugbot 仪表盘](https://cursor.com/dashboard/bugbot)。

更多信息请参阅我们的[公告](https://cursor.com/blog/bugbot-autofix)。

## 2026-02-24· 带计算机使用能力的云智能体

云智能体（Cloud agents）现在可以使用它们创建的软件来测试变更并演示其工作。

[视频：演示（Mux 播放 ID B006e9hulodnlhryxf59bzuDVBPU8dFdmSabnuVSpnlM）](https://stream.mux.com/B006e9hulodnlhryxf59bzuDVBPU8dFdmSabnuVSpnlM.m3u8)

接入你的代码库后，每个智能体都在其自己的隔离虚拟机（VM）中运行，拥有完整的开发环境。云智能体产出可合并的 PR，并附带工件（视频、截图和日志），使你能够快速审查其变更。

云智能体可在你使用 Cursor 的任何地方使用，包括 Web、桌面端、移动端、Slack 和 GitHub。

前往 [cursor.com/onboard](http://cursor.com/onboard) 开始，观看智能体自行配置并录制演示。或阅读我们的[公告](https://cursor.com/blog/agent-computer-use)了解更多。

## 2026-02-18· CLI 改进与 Mermaid ASCII 图示

本次发布引入将计划从 CLI 交接给云端的能力、ASCII 图示的内联渲染，以及许多体验改进。

#### CLI 中的 Plan 模式改进

生成计划后，CLI 现在会显示一个常驻的决策菜单。你可以选择在云端构建或在本地构建来执行该计划。

[视频：演示（Mux 播放 ID 2oHDWdGyFHlRJDO7EP41V01pAaS7vnPJ02UP1NcnhVsIs）](https://stream.mux.com/2oHDWdGyFHlRJDO7EP41V01pAaS7vnPJ02UP1NcnhVsIs.m3u8)

输入 `/plan` 会带你回到当前计划及其操作菜单。我们还在提示栏中新增了键盘快捷键，你可以用方向键导航选项，`Enter` 执行所选选项，`Shift+Enter` 作为「在云端构建」（Build in cloud）的快捷方式。

#### CLI 中的 Mermaid ASCII 图示

Mermaid 代码块现在会在你的 CLI 对话中内联渲染为 ASCII 图示。流程图、时序图、状态机、类图和 ER 图都可以直接显示在终端中。

`Ctrl+O` 允许你在渲染后的图示和原始 mermaid 源码之间切换，查看两种表示。

[视频：演示（Mux 播放 ID 5hLu8JWX01GecJR9juUwez1seKSlI02rCdeTJl008ub00w00）](https://stream.mux.com/5hLu8JWX01GecJR9juUwez1seKSlI02rCdeTJl008ub00w00.m3u8)

#### 其他改进

我们还对 CLI 做了大量改进，聚焦于工具使用、体验和可靠性。

#### 通用（6）↓↑

- CLI 中的 AI 代码和对话现在由 [Cursor Blame](https://cursor.com/docs/integrations/cursor-blame) 跟踪。
- 当 Prettier、Biome 等格式化工具或 pre-commit 钩子重写代码时，Cursor Blame 现在会保留 AI 代码归属（attribution）。
- 文件删除也由 Cursor Blame 跟踪，以反映代码的完整生命周期。
- Linux 上的剪贴板操作现在支持 Wayland（`wl-copy`）和 X11（`xclip`），在不同桌面环境间兼容性更好。
- 智能体会话现在保存为 JSONL 转录（transcript）。无头（headless）模式也会写入转录，便于审查和调试非交互式运行。
- CLI 现在存储对话转录，智能体可将其用作上下文。

#### 工具（5）↓↑

- 为 WebSearch 和 WebFetch 统一域名允许列表（allowlisting）。
- 已知安全的 URL（例如 Cursor 文档）会自动批准，无需权限提示。
- 当 MCP 服务器的凭据在会话中途过期时，智能体现在可以按需重新认证，而不是静默失败。
- 如果你跳过对某个 MCP 服务器的批准，它会在本次会话剩余时间内保持禁用，而不是反复提示你。
- CLI 中的[沙箱](https://cursor.com/docs/agent/security/run-modes#sandbox-configuration)现在支持细粒度网络访问控制：仅用户配置、带默认值的用户配置，或全部允许。

#### 用户体验（14）↓↑

- `/resume` 现在按最后交互时间而非创建时间排序，因此你最近的对话会显示在最前面。
- 模型推理与思考块现在会在流式输出时内联渲染。
- Markdown 表格现在会在单元格内自动换行，使用制表符边框（box-drawing borders），并正确处理转义的竖线。
- 发送消息后你的消息会立即显示，且「Generating...」指示器会在模型完成时立即清除，而不是等待整个流关闭。
- `/auto-run`、`/max-mode`、`/vim` 及类似命令现在只需调用一次即可切换。当前状态显示在命令描述中。
- 斜杠命令按与你输入内容的匹配程度排序，最近使用作为并列时的排序依据。
- 新增 Emacs 风格导航：**`Ctrl+N`/`Ctrl+P`** 用于上下移动，**`Ctrl+G`** 用于取消/关闭，与现有方向键和 `Esc` 并存。
- 新增键绑定：`Alt+Delete` 删除前一个单词；`Ctrl+D` 退出问卷提示。
- 使用 `--yolo` 和 `--force` 标志批准工作区信任、跳过 MCP 确认提示、启用自动运行并激活 Web 工具。
- 工具输出现在区分「已取消」（你停止了它）与「已中断」（被外部停止）。
- 当沙箱不可用时，消息现在会针对你的具体操作系统解释原因。
- 减少了内边距，从 shell 提示符中移除了沙箱锁定图标，并收紧了整个 CLI 界面的视觉间距。
- CLI 输出现在会检测终端深色或浅色背景并调整颜色以匹配。
- Shell 和任务时长现在以分钟和秒显示。

#### 可靠性与问题修复（17）↓↑

- 自动更新现在在后台运行，缩短交互等待时间。
- 缩短启动时间。
- 传输错误和停顿时可自动重试连接，并支持感知检查点（checkpoint-aware）的状态恢复。
- 后台子智能体（subagent）的恢复现在会排队，而不是打断正在运行的子智能体。
- 403 错误不再触发登出。
- 修复需要工作区信任时无头模式挂起的问题；`-force` 现在会隐式信任工作区。
- `approvalMode: "unrestricted"` 现在无需 `-force` 即被遵守。
- 修复中止恢复，当不存在检查点时，状态可干净回滚并保留用户文本。
- 修复非 git 工作区中的 `resume`。
- 修复模型重命名后过期的模型查找。
- 修复用 `Shift+Tab` 切换时自动运行未应用于删除和 MCP 工具的问题。
- 修复 iTerm2 中 `Ctrl+J` 换行的问题。
- 加固 sudo askpass 辅助程序，并修复 macOS 上的 sudo 提示。
- 修复 Windows Delete 键发送前向删除而非退格的问题。
- 修复状态转换期间的重复渲染伪影。
- 修复浅色背景上用户消息颜色的可读性问题。
- `sandbox.json` 中的相对路径现在能相对于其配置文件位置正确解析。

## 2026-02-17（2.5）· 插件、沙箱访问控制与异步子智能体

本次发布引入用于扩展 Cursor 的插件、对子智能体等核心智能体能力的改进，以及沙箱命令的细粒度网络控制。

#### Cursor 市场上的插件

插件将技能（skills）、子智能体、MCP 服务器、钩子（hooks）和规则打包为单次安装。[Cursor 市场](https://cursor.com/marketplace)让你发现并安装插件，以预构建的能力扩展 Cursor。

我们的首批合作伙伴包括 Amplitude、AWS、Figma、Linear、Stripe 等。这些插件覆盖设计、数据库、支付、分析和部署等工作流。

[视频：演示（Mux 播放 ID iJAkfYpiXRJCKgdY0101rWHEnS0222UMlpYyAuncCqr01RA）](https://stream.mux.com/iJAkfYpiXRJCKgdY0101rWHEnS0222UMlpYyAuncCqr01RA.m3u8)

在 [cursor.com/marketplace](https://cursor.com/marketplace) 浏览插件，或在编辑器中使用 `/add-plugin` 直接安装。

更多信息请参阅我们的[公告](https://cursor.com/blog/marketplace)。

#### 沙箱网络访问控制

[沙箱](https://cursor.com/docs/agent/security/run-modes#sandbox-configuration)现在支持细粒度网络访问控制，以及对本地文件系统中目录和文件的访问控制。精确限定智能体在运行沙箱命令时允许访问哪些域名：

- 仅用户配置：限于你的 `sandbox.json` 中的域名
- 带默认值的用户配置：限于你的允许列表加上 Cursor 的内置默认值
- 全部允许：沙箱内网络访问不受限制

![](images/img-01-d6b186.png)

Enterprise 计划的管理员可以从[管理仪表盘](https://cursor.com/dashboard)强制实施网络允许列表和拒绝列表，确保组织范围的出站策略适用于所有智能体沙箱会话。

#### 异步子智能体

此前，所有[子智能体](https://cursor.com/docs/subagents)都同步运行，会阻塞父智能体直到它们完成。子智能体现在可以异步运行，使父智能体在子智能体后台运行的同时继续工作。

子智能体还可以生成自己的子智能体，形成一棵协同工作的树。这使 Cursor 能够承担更大的任务，例如多文件功能、大型重构和棘手缺陷。

[视频：演示（Mux 播放 ID C1pzAiVKQ93HjuP3P6Lhhl02wrq7ValnFuYiuMua7exY）](https://stream.mux.com/C1pzAiVKQ93HjuP3P6Lhhl02wrq7ValnFuYiuMua7exY.m3u8)

自上次发布以来，我们还对子智能体做了一些性能改进。它们现在运行延迟更低、流式反馈更好、并行执行响应更快。

#### 改进（16）↓↑

- 智能体现在可以搜索过去的对话，并将聊天历史用作上下文。
- [Cursor CLI](https://cursor.com/docs/cli/overview) 智能体现在可以内联处理需要提升权限的命令的 `sudo` 密码提示。
- `git clone`、`npm install` 和 `pip install` 等常见操作现在在智能体沙箱中开箱即用。你可以按项目扩展或覆盖这些默认值。
- 当智能体处于 Plan 模式时，你现在可以选择「在云端构建」（Build in Cloud），将计划执行交接给云智能体（Cloud Agent），同时你在本地继续工作或合上笔记本电脑。
- 在设置中开启或关闭内联 diff。默认情况下，diff 仅在评审面板中显示。
- 将聊天消息三点菜单中的「Duplicate Chat」重命名为「Fork Chat」。
- 改进子智能体的权限请求流程。
- 改进超长聊天的性能。
- 改进 @ 提及的性能。
- 新增键盘快捷键 ⌘+Enter（Ctrl+Enter）用于提交智能体对话中的消息。
- 移除 Dotfile Protection 设置，以消除智能体尝试编辑点文件时出现的意外批准提示。
- 移除 Default Mode 设置，使每个新智能体对话都从全新状态开始。
- 移除 Auto-Accept on Commit 设置，使你提交时待处理的 diff 会自动接受。（译注：原文为 "Removed Auto-Accept on Commit setting so pending diffs are automatically accepted when you commit."，此处按字面译出，可能指移除该设置后提交时不再自动接受，或该行为改为始终生效。）
- 清理 More Actions 聊天菜单。
- 为智能体聊天窗格新增关闭按钮。
- 手动编辑不再创建内联 diff。

#### 问题修复（7）↓↑

- 修复某些终端工具调用导致性能下降的问题。
- 修复 Cmd+Opt 左/右键用于标签页导航的键绑定行为。
- 修复自动运行模式切换的缺陷。
- 修复未打开工作区时创建项目规则报错的问题。
- [全局忽略列表](https://cursor.com/docs/reference/ignore-file#global-ignore-files)现在默认为空，以修复沙箱问题。现有忽略模式的工作方式保持不变。
- 停止父智能体将始终停止子智能体。
- 即使在启用「Run everything」的情况下，也强制 Ask 模式使用只读沙箱。

## 2026-02-12· 研究预览中的长时运行智能体

Cursor 现在可以自主工作更长时间跨度，以完成更大、更复杂的任务。长时运行智能体（long-running agents）先做计划，然后在无需人工干预的情况下完成更困难的工作。

在研究预览和内部测试中，长时运行智能体完成了此前常规智能体难以完成的工作。这带来了更大、更完整的 PR，明显需要后续跟进的地方也更少。

![](images/img-02-87bf1d.png)

Cursor 的长时运行智能体现已在 [cursor.com/agents](https://cursor.com/agents) 面向 Ultra、Teams 和 Enterprise 计划提供。

更多信息请参阅我们的[公告](https://cursor.com/blog/long-running-agents)。

## 2026-01-22（2.4）· 子智能体、Skills 与图像生成

智能体正在整个代码库中解决日益复杂、长时间运行的任务。本次发布引入新的智能体运行框架（agent harness）改进，以实现更好的上下文管理，同时带来编辑器和 CLI 中的许多体验修复。

#### 子智能体

子智能体是独立的智能体，专门处理父智能体任务中各自独立的部分。它们并行运行，使用自己的上下文，并且可以配置自定义提示词、工具访问权限和模型。

结果是整体执行更快、主对话中的上下文更聚焦，并且每个子任务都有专门的专业能力。

Cursor 包含用于研究代码库、运行终端命令和执行并行工作流的默认子智能体。它们会自动开始提升你在编辑器和 [Cursor CLI](https://cursor.com/docs/cli/overview) 中智能体对话的质量。

你也可以选择定义自定义子智能体。在我们的[文档](https://cursor.com/docs/subagents)中了解更多。

#### Skills

Cursor 现在在编辑器和 [CLI](https://cursor.com/docs/cli/overview) 中支持 [Agent Skills](https://cursor.com/docs/skills)。当领域特定知识和工作流相关时，智能体可以发现并应用技能。你也可以使用斜杠命令菜单调用技能。

在 `SKILL.md` 文件中定义技能，其中可以包含自定义命令、脚本和指令，用来根据手头任务专业化智能体的能力。

与始终启用的声明式[规则](https://cursor.com/docs/rules)相比，技能更适合[动态上下文发现](https://cursor.com/blog/dynamic-context-discovery)和程序性的「如何做」指令。这为智能体提供了更多灵活性，同时保持上下文聚焦。

#### 图像生成

直接从 Cursor 的智能体生成图像。用文字描述图像或上传参考图，以引导底层的图像生成模型（Google Nano Banana Pro）。

图像以行内预览返回，并默认保存到你项目的 `assets/` 文件夹。这适用于创建 UI 模型稿、产品素材以及可视化架构图。

#### Cursor Blame

在 Enterprise 计划上，[Cursor Blame](https://cursor.com/docs/integrations/cursor-blame) 用 AI 归属扩展了传统的 git blame，因此你可以确切看到哪些是 AI 生成的、哪些是人类编写的。

在审查或重新查看代码时，每一行都会链接到产生它的对话摘要，为你提供变更背后的上下文和推理。

Cursor Blame 区分来自 Tab 补全的代码、智能体运行的代码（按模型细分）和人类编辑。它还让你能够跟踪整个团队代码库中的 AI 使用模式。

#### 智能体提出的澄清问题

Plan 和 Debug 模式中智能体使用的交互式问答工具，现在可以让智能体在任何对话中提出澄清问题。

在等待你的回答时，智能体可以继续读取文件、进行编辑或运行命令，然后在你的回答到达后立即纳入。

你也可以构建使用此工具的自定义子智能体和技能，只需指示它们「use the ask question tool」。

#### 改进（29）↓↑

- 在终端中使用 `agent` 开始使用升级后的 Cursor CLI。
- [MCP](https://cursor.com/docs/mcp) 服务器定义和工具现在以 JSON 文件形式存放在 `.cursor` 中。智能体[仅在需要时](https://cursor.com/blog/dynamic-context-discovery)发现并加载 MCP，减少 token 使用并保持上下文聚焦。
- 当智能体检测到其他模式对任务更有效时，现在可以主动请求在对话中途切换[模式](https://cursor.com/docs/agent/plan-mode)。你也可以自动批准和自动拒绝特定切换。
- 快速只读 diff 查看器提高了评审变更窗格的性能。
- 使用内联代码块的聊天现在打开和调整大小更快。
- 智能体现在可以读取 PDF，你可以在聊天中作为上下文附加。
- CLI 可以关联为以服务账户身份运行。
- 改进[钩子](https://cursor.com/docs/hooks)的能力与覆盖范围：`stop` 钩子；在提交前修改提示词 `beforeSubmitPrompt`；`PreToolUse` 和 `PostToolUse` 钩子。
- 钩子命令现在启动快 40 倍。
- 编辑器内浏览器现在导航快 10 倍，点击操作更可靠，支持拖放，并改进了文本输入处理。智能体还可以在工作时锁定浏览器以防止意外干扰。
- Cursor Web 仪表盘现在支持浅色模式。
- 根据你的反馈，我们移除了 peek 侧边栏。
- Windows 通知现在像 macOS 一样带有接受/拒绝按钮。
- 选择「Run Everything」的用户，其智能体永远不会被阻塞。
- 在沙箱中编辑技能和规则文件不再需要批准。
- 沙箱中现在允许 Git 写入。
- 沙箱中的文件编辑批准会在整个智能体会话期间保持有效。
- 沙箱中可以为本次会话允许编辑工作区外的文件夹。
- 为 CLI 新增团队和 MDM 钩子支持，执行更高效。
- 为 CLI 新增编辑器中已支持的更多钩子。完整钩子列表见我们的[文档](https://cursor.com/docs/hooks#hook-events)。
- 在 CLI 中新增对 Claude Code 钩子的兼容性。
- CLI 热启动启动更快。
- 统一 CLI 与编辑器的权限，包括 Run Everything、Auto-Run in Sandbox（如果可用）和 Ask Every Time（允许列表）。
- 改进 `Ctrl+C` 检测，防止在 CLI 中取消智能体运行时意外退出。
- 在 CLI 中，空聊天时 `Ctrl+D` 现在会立即退出，匹配常见 shell 行为。
- 在 CLI 中新增 `-continue` 以快速恢复上次聊天会话（`--resume=-1` 的简写）。
- 在 CLI 中，`/mcp enable` 和 `/mcp disable` 现在在自动补全中只显示相关的 MCP 服务器。
- 在 CLI 中新增 `/max-mode [on|off]`，用于在支持该模式的模型上切换 max 模式。
- CLI 中更好的 vim 模式支持。

#### 问题修复（14）↓↑

- 修复添加更多 MCP 服务器连接时的性能问题。
- 修复 Windows UI 元素中文本被截断的问题，包括聊天标签标题、代码块标题和 @ 提及。
- 修复 Browser 面板渲染在其他 UI 组件上方的问题。
- 浏览器现在可以请求本地网络权限，修复与 Okta 等身份提供商的认证流程。
- 修复拆分和合并浏览器标签页的问题。
- 通过更好的处理改进消息排队，并为排队项新增拖放重新排序。
- 修复重新加载或重启应用后聊天标签页无法持久保存的问题。
- 修复 git 工作树中的语法高亮问题。
- 修复应用重启后先前会话的过期 diff 视图仍然可见的问题。
- 修复标题栏隐藏时标签页消失的问题。
- 修复对点文件进行编辑时接受/拒绝 diff UI 有时不显示的问题。
- 修复在 CLI 中处理快速文本变更时的一些输入延迟情况。
- 修复 CLI 中排队后续消息的文本换行。
- 修复在 CLI 中执行 plan 模式期间允许使用编辑工具的问题。

## 2026-01-16· CLI 智能体模式与云端交接

本次发布将编辑器中最受喜爱的许多功能带到 [Cursor CLI](https://cursor.com/docs/cli/overview)，并带来使其更易使用的改进。

#### CLI 中的 Plan 模式

在编码前使用 [Plan 模式](https://cursor.com/docs/agent/plan-mode)设计你的方案。Cursor 会提出澄清问题以完善你的计划。使用 **`/plan`** 或 **`--mode=plan`** 开始。

#### CLI 中的 Ask 模式

使用 [Ask 模式](https://cursor.com/docs/agent/overview)在不做更改的情况下探索代码，就像在编辑器中一样。使用 **`/ask`** 或 **`--mode=ask`** 开始提问。

![](images/img-03-3a6f7b.png)

#### 交接给云智能体

将你本地的对话推送给[云智能体](https://cursor.com/docs/cloud-agent)，让它在你离开时继续运行。在任意消息前加 **`&`** 即可将其发送到云端，然后在 Web 或移动端于 [cursor.com/agents](https://cursor.com/agents) 重新接续。

![](images/img-04-916e89.png)

#### 单词级内联 diff

在 CLI 中通过精确到单词的高亮，显示到底改了什么。

![](images/img-05-234683.png)

#### 一键 MCP 认证

通过支持自动回调处理的新登录流程，将 Cursor 连接到外部工具和数据源。智能体立即获得已认证 [MCP](https://cursor.com/docs/mcp) 的访问权限。

使用 **`/mcp list`** 打开更新后的交互式 MCP 菜单，一览、启用和配置 MCP 服务器。

#### 改进（8）↓↑

- 新增用于会话开始/结束、提示词和停止的[钩子](https://cursor.com/docs/hooks)，用于自定义智能体生命周期事件。
- 使用 **`/usage`** 查看 Cursor 连续使用记录和统计。
- 新增 WebFetch、WebSearch 工具及批准选项，对 MCP 工具的 Web 搜索和抓取请求进行细粒度控制。
- 新增 **`/about`** 用于查看关于你的环境和 Cursor CLI 设置的基本信息。
- 更快的消息排队与体验。
- **`Shift+Enter`** 换行现在在 iTerm2、Ghostty、Kitty、Warp 和 Zed 中可用。运行 **`/setup-terminal`** 可自动配置 Apple Terminal、Alacritty 或 VS Code 的 **`/Option+Enter`**。**`Ctrl+J`** 和 **`\+Enter`** 可通用作为替代方案。
- 更智能的终端环境检测，以优化键绑定和显示。
- 更好的 Markdown 渲染，支持正确的链接、表格和分隔线。
- 菜单调整大小处理、长行截断，以及窗口变化时的稳定状态。

#### 变更（2）↓↑

- **`/list`** 已移除。使用 **`/resume`** 查看所有先前对话。
- **`/models`** 已移除。使用 **`/model`** 查看所有模型或选择模型。

#### 问题修复（2）↓↑

- 修复进程挂起和静默失败。智能体运行应更稳定、错误更少。

## 2026-01-08· 新 CLI 功能与改进的 CLI 性能

本次发布为模型、MCP 管理、规则和命令引入新的 CLI 控制，同时带来大幅的钩子性能改进和问题修复。

#### 模型列表与选择

使用新的 **`agent models`** 命令、**`--list-models`** 标志或 **`/models`** 斜杠命令列出所有可用模型并在它们之间快速切换。

#### 规则生成与管理

使用 **`/rules`** 命令直接从 CLI 创建新规则和编辑现有规则。

#### 启用 MCP 服务器

使用 **`/mcp enable`** 和 **`/mcp disable`** 命令即时启用和禁用 MCP 服务器。

#### 新功能（7）↓↑

- 标签页现在根据聊天自动命名。
- 新的 **`agent`** 命令现在是 CLI 的主要入口。**`cursor-agent`** 保留为向后兼容的别名。
- 新增 **`agent models`** 命令、**`-list-models`** 标志和 **`/models`** 斜杠命令以列出所有可用模型。
- 新增 **`/mcp enable`**、**`/mcp disable`** 命令以管理 MCP 服务器。
- 新增 **`/rules`** 以创建新规则和编辑现有规则。
- 新增 **`/commands`** 以创建新命令和编辑现有命令。
- 执行的子命令现在记录在命令历史中。
- 所有 **`/mcp`** 命令现在支持带空格的 MCP 服务器名称。

#### 钩子（3）↓↑

- 钩子现在并行执行并合并响应，提高有多钩子脚本的项目的性能。
- 钩子执行延迟降低 10 倍。
- **`afterFileEdit`** 钩子现在正确提供 **`old_string`**，包含文件先前的内容，以便正确捕获 diff。

#### 改进与问题修复（7）↓↑

- **`Ctrl+D`** 现在遵循标准 shell 行为，需要双击才能退出。
- **`Shift+Enter`** 现在插入换行而不是提交，编写多行提示词更容易。
- 修复幽灵行（ghost line）渲染缺陷，已删除的行会在屏幕上留下视觉伪影。
- 修复对话状态可能在轮次完成期间被覆盖的竞态条件。
- 修复某些平台上与 node-pty 相关的「Cannot find module」错误。
- 修复聊天名称生成。
- 修复后续消息的几个缺陷。

## 2025-12-22（2.3）· 布局自定义与稳定性改进

对于这个节日发布，我们完全专注于修复缺陷和改进稳定性。

这包括核心智能体、布局控制、查看代码 diff 等。我们会在这一周内逐步推出这些更新，确保在你节日编码期间没有回归。

#### 稳定性改进

#### 稳定性（7）↓↑

- Cursor 现在将用户安装扩展与内置 Cursor 扩展（如代码库索引）的运行进程分开。
- 改进智能体如何遵守自动运行偏好的稳定性，防止在用户选择 run all 或 sandbox 时仍对所有更改请求批准。
- 改进内置浏览器以支持打开多个标签页。
- 修复聊天加载问题，此前有时重启或更新会导致过去聊天无法访问。
- 更新按钮显示频率降低，关闭后的冷却时间显著延长。
- 修复在 Plan 模式中生成计划会抢走其他活动窗格焦点的问题。
- 修复 Windows 上内置浏览器菜单栏问题。

#### 智能体（15）↓↑

- 提高使用工作树（worktrees）时并行智能体的稳定性和质量。
- 提高智能体对话回滚到先前检查点的稳定性。
- 改进编辑和拖动排队消息发送给智能体的能力。
- 修复导致 `old_str replace failed` 错误消息的编辑缺陷。
- 修复打开时罕见的提示词输入和 @ 菜单延迟。
- 修复语音消息开始图标不显示的缺陷。
- 修复应用更改时工作树中已删除的文件未被移除的问题。
- 修复并行智能体中文件编辑的接受/拒绝控件不显示的问题。
- 修复应用后并行智能体中显示错误模型名称的问题。
- 修复应用后重新提交并行智能体运行中第一个模型的问题。
- 修复非 git 根目录下多模型切换的缺陷。
- 修复使用工作树时 Plan 模式中的模型不匹配。
- 修复工作树在已定义的自动运行设置之外仍需要编辑批准的问题。
- 修复用户可能因滥用检查而在提交时被登出的罕见缺陷。
- 修复 Plan 模式问答后智能体侧边栏未读状态持续存在的问题。

#### 布局控制（11）↓↑

- 修复版本升级时所选窗格被重置的问题。
- 修复 ⌘+N 仅在聊天视图聚焦时才创建新智能体对话。
- 修复原生标签页在智能体布局下显示不正确的问题。
- 修复在右侧布局中显示终端的问题。
- 修复某些情况下屏幕底部内容可能被截断的问题。
- 新增用于在用户自定义布局之间切换的键绑定（⌘+⌥+⇥）。
- 点击顶部导航栏中的仓库名称可查看文件浏览器。
- 文件浏览器现在在入门引导期间默认打开。
- 根据反馈，将新智能体图标从主标题栏移入面板本身。
- 新增「More Actions」省略号，用于隐藏聊天并直接配置定位。
- 为「More Actions」菜单新增键盘快捷键显示。

#### 代码评审（4）↓↑

- 直接从变更摘要中选择文件名会在评审窗格中聚焦该文件。
- 修复全部保留/撤销按钮不出现在 UI 中的缺陷。
- 修复从文件列表滚动到编写器工具栏时全部保留/撤销按钮左右翻转的缺陷。
- 提高在分栏/统一 diff 之间切换以评审变更的可见性。

#### MCP（2）↓↑

- 在带 scope 和 state 的 MCP OAuth 中新增对 Static Client 头的支持。
- MCP OAuth 服务器现在会在启动时为先前已认证的服务器打开新的认证标签页。

#### 布局自定义

现在更容易在不同工作区间自定义默认布局。

我们包含四种默认布局：agent、editor、zen 和 browser。你可以使用 Command（⌘）+ Option（⌥）+ Tab（⇥）在布局之间切换，或轻松跳到不同工作区。此外，可以加入 Shift（⇧）在此列表中向后移动，类似 macOS。

[视频：演示（Mux 播放 ID 8VVvFzjvZgYyohXhyqOY2i00646eti2ehWP1NfnzH3Bw）](https://stream.mux.com/8VVvFzjvZgYyohXhyqOY2i00646eti2ehWP1NfnzH3Bw.m3u8)

## 2025-12-18· 企业洞察、计费分组、服务账户与改进的安全控制

世界上许多最大的软件公司已采用 [Cursor for Enterprise](https://cursor.com/blog/enterprise)。以下是我们今天发布的一些新功能：

### 对话洞察

Cursor 现在可以分析每个智能体会话中的代码和上下文，以理解正在进行的工作类型，包括：

- **类别：** 缺陷修复、重构、解释
- **工作类型：** 维护、缺陷修复、新功能
- **复杂度：** 提示词的难度和具体程度

企业客户还可以在组织及其团队范围内扩展这些类别。我们通过确保这些洞察不收集任何个人身份信息（PII）或敏感数据来保护你的隐私。

### 共享智能体转录

你现在可以与团队共享智能体对话。

![](images/img-06-3d2192.png)

为任意智能体对话生成**只读转录**，以放入你的 PR 或内部文档中。转录可以被派生（fork），让他人从相同上下文开始新的智能体对话。

### 计费分组

Cursor 现在支持计费分组（billing groups），细粒度查看用量发生在何处。

![](images/img-07-4ccdf9.png)

将用量和支出映射到你组织的结构。按分组跟踪支出、设置预算告警，并关注异常值。了解哪些团队的 Cursor 采用率最高。

### 面向智能体的 Linux 沙箱

面向智能体的[沙箱](https://cursor.com/docs/agent/tools/terminal#sandbox)除 macOS 外现在还支持 Linux。

这使智能体能够在适当的边界内有效工作。访问范围限定于你的工作区，并可配置为阻止未授权的网络和文件系统访问。

了解有关 [LLM 安全与控制](https://cursor.com/docs/enterprise/llm-safety-and-controls)的更多信息。

### 服务账户

服务账户是非人类账户（及其 API 密钥），可以配置 Cursor、调用 API 并调用云智能体。

使用服务账户，团队可以安全地自动化由 Cursor 驱动的工作流，而无需将集成绑定到个别开发者的账户。这让管理访问、轮换凭据以及在人员和角色变化时保持自动化运行更加容易。

服务账户将从 12/22 当周起向 Enterprise 账户推出。

了解有关 [Cursor for Enterprise](https://cursor.com/enterprise) 的更多信息，并[与我们的团队联系](https://cursor.com/contact-sales)了解更多。

## 2025-12-10（2.2）· Debug 模式、Plan 模式改进、多智能体评审与固定聊天

#### Debug 模式

调试模式（Debug Mode）帮助你复现和修复最棘手的缺陷。

Cursor 用运行时日志为你的应用插桩，以找到根本原因。它跨技术栈、语言和模型工作。

更多信息请参阅我们的[公告](https://cursor.com/blog/debug-mode)。

![](images/img-08-d7e62d.jpg)

#### 浏览器布局与样式编辑器

借助全新的浏览器侧边栏和组件树，同时进行设计与编码。

移动元素、更新颜色、测试布局，并实时试验 CSS，然后使用智能体立即将更改应用到你的代码库。你也可以点击多个元素并用文字描述更改，以启动智能体进行视觉更改。

#### Plan 模式改进

Plan 模式现在支持内联 Mermaid 图示，允许智能体自动生成并将可视化内容流式写入你的计划。你还可以更好地控制构建方式，可选择将选定的待办事项发送给新智能体。

#### 多智能体评审

当并行运行多个智能体时，Cursor 现在会自动评估所有运行，并给出最佳方案的推荐。

被选中的智能体会有一条评论解释为什么选中它。最佳方案的评审仅在所有并行智能体完成后进行。

![](images/img-09-1b0750.jpg)

#### 固定聊天

在智能体侧边栏中，将聊天固定到顶部以备日后参考。

![](images/img-10-edec94.jpg)

#### 改进（10）↓↑

- 浏览器保护现在可以通过 [cursor.com/dashboard](http://cursor.com/dashboard) 上的设置控制。
- Ask 模式可以使用只读终端来获得更好的答案，例如检查 git 提交。
- 对本地并行智能体进行多项缺陷修复和稳定性改进。
- 计划现在默认作为文件保存到磁盘。
- 智能体计划现在是可以用普通工具编辑的文件。
- 终端和 MCP 批准/拒绝的系统通知操作。
- 修复 Cmd+Opt+方向键切换聊天，并新增 Ctrl+Tab 行为。
- 改进所有 AWS Bedrock 用户的响应性能。
- 聚焦资源管理器窗格后，输入会自动搜索。
- 规则[现在支持](https://cursor.com/docs/rules)在文件夹内一起包含提示词、脚本等。

## 2025-11-21（2.1）· 改进的 Plan 模式、编辑器内 AI 代码评审与即时 Grep

#### 改进的 Plan 模式

创建计划时，Cursor 会以澄清问题回应以提高计划质量。Cursor 现在显示交互式 UI 以便轻松回答问题。

你还可以使用 ⌘+F 在生成的计划内搜索。

#### AI 代码评审

你现在可以在 Cursor 中直接通过 AI 代码评审发现并修复缺陷。它会查看你的更改并找出问题，你可以在侧面板中看到。

这是对 Bugbot 的补充，后者运行在你的源代码管理提供商上，如 GitHub（包括 Enterprise Server）、GitLab 等。

#### 即时 Grep（Beta）

智能体运行的所有 grep 命令现在都是即时的。

即时 grep 受 Cursor 中所有模型支持。它也在从侧边栏手动搜索代码库时使用，包括正则表达式和按词边界匹配。

此改进将在接下来一周内逐步向 2.1 用户推出。

#### 改进（11）↓↑

- 终端对已经运行的进程有更好的感知。
- 现在支持项目级[钩子](https://cursor.com/docs/hooks)。
- 现在最低允许版本为 1.5，最低支持版本为 1.7。
- 在智能体 diff 评审窗格内新增提交并推送按钮。
- 自定义模式已移除，可以导出为自定义命令。
- 点击评审列表中的文件会跳转到评审窗格中的 diff。
- 提交时自动接受 diff 现在按文件级别生效
- 编辑器 Title 菜单项已压缩到 show more 菜单中。
- VS Code Extension API 升级到 v1.105.1。
- 主文件夹中的规则（`~/.cursor/rules`）将纳入上下文
- 在仪表盘中使用 Cmd+K 在设置之间导航

#### 企业（3）↓↑

- 从仪表盘设置原始来源允许列表（origin allowlist）以限制浏览器工具。浏览器工具和导航随后会在允许列表之外被阻止。
- 在仪表盘中为管理员定义扩展允许列表和阻止列表
- 将企业[组策略](https://cursor.com/docs/enterprise/deployment-patterns)名称重命名为 Cursor。

#### 集成（4）↓↑

我们已为以下产品交付云智能体支持：

- GitLab
- GitHub Enterprise
- Sentry
- Plain

## 2025-10-29（2.0）· 新编码模型与智能体界面

#### 多智能体

在我们全新的编辑器中管理智能体，带有用于智能体和计划的侧边栏。

在单个提示上最多并行运行八个智能体。它使用 git 工作树或远程机器来防止文件冲突。每个智能体都在你自己的代码库隔离副本中运行。

[视频：演示（Mux 播放 ID ndhL1Eh8h2tC8eJNJ2D02hNwTuG67sm2xYpVkP0100V1XM）](https://stream.mux.com/ndhL1Eh8h2tC8eJNJ2D02hNwTuG67sm2xYpVkP0100V1XM.m3u8)

#### Composer

推出我们的首个智能体编码模型。Composer 是一个前沿模型，比同等智能水平的模型快 4 倍。

[视频：演示（Mux 播放 ID wz01shXnVf02FznEbDF0114WW9fxohbJY8dVVX01mHxnsD8）](https://stream.mux.com/wz01shXnVf02FznEbDF0114WW9fxohbJY8dVVX01mHxnsD8.m3u8)

#### 浏览器（GA）

浏览器在 1.7 中以 beta 版本推出，现已面向 Agent 正式发布（GA）。我们在 2.0 中新增了企业团队使用浏览器的额外支持。

浏览器现在可以嵌入编辑器内，包括强大的新工具，可选择元素并将 DOM 信息转发给智能体。了解更多关于使用[浏览器](https://cursor.com/docs/agent/tools/browser)的信息。

#### 改进的代码评审

现在更容易查看智能体跨多个文件的所有更改，而无需在单个文件之间跳转。

#### 沙箱终端（GA）

沙箱终端在 1.7 中以 beta 版本推出，现已在 macOS 上正式发布（GA）。在 2.0 中，我们默认在 macOS 上于安全沙箱内运行智能体命令。

Shell 命令（尚未在允许列表中的）会自动在具有工作区读写权限且无互联网访问的沙箱中运行。了解更多关于[沙箱](https://cursor.com/docs/agent/security/run-modes#sandboxing)的信息。

#### 团队命令

在 Cursor 仪表盘中为你的团队定义自定义命令和规则。

然后此上下文会自动应用于你团队的所有成员，无需将文件存储在本地编辑器中，并由团队管理员集中管理。

![](images/img-11-270f22.png)

#### 语音模式

使用内置语音转文本转换向 Agent 口述提示词。你还可以在设置中定义自定义提交关键词，以触发智能体开始运行。

语音模式是口述。要与智能体进行实时语音对话，请参阅[语音聊天](https://cursor.com/docs/agent/voice-chat)。

#### 改进的性能

Cursor 使用语言服务器协议（Language Server Protocols，LSP）实现语言特定功能，如转到定义、悬停提示、诊断等。

我们大幅改进了所有语言 LSP 的加载和使用性能。在使用智能体和查看 diff 时尤为明显。

Python 和 TypeScript LSP 现在对大型项目默认更快，并根据可用 RAM 动态配置更高的内存限制。

我们还修复了大量内存泄漏并改进了整体内存使用。

#### 后台 Plan 模式

用一个模型创建计划，用另一个模型构建计划。你可以选择在前台或后台构建计划，甚至用并行智能体制定计划，得到多个计划供你评审。

![](images/img-12-e068c8.png)

#### 可共享的团队命令

与整个团队共享自定义规则、命令和提示词。通过 Cursor Docs 创建深度链接。

![](images/img-13-32ec68.png)

#### 改进的提示词 UI

文件和目录现在以内联胶囊（pills）形式显示。我们还改进了带标签上下文的提示词复制/粘贴。

我们从上下文菜单中移除了许多显式条目，包括 @Definitions、@Web、@Link、@Recent Changes、@Linter Errors 等。智能体现在可以自行收集上下文，无需在提示词输入中手动附加。

![](images/img-14-a693ea.png)

#### 改进的智能体运行框架

我们大幅改进了跨所有模型使用 Agent 的底层运行框架（harness）。这带来了显著的质量提升，尤其是对 GPT-5 Codex。

#### 云智能体

云智能体现在提供 99.9% 的可靠性、即时启动，以及即将推出的新 UI。我们还改进了从编辑器将智能体发送到云端的体验。

#### Cursor for Enterprise

##### 沙箱终端：管理员控制

企业现在可以在团队范围内强制实施[沙箱终端的标准设置](https://cursor.com/docs/agent/security/run-modes#team-controls)。在团队级别配置沙箱可用性、git 访问和网络访问。

##### 钩子：云端分发

企业团队现在可以直接从 [Web 仪表盘](https://cursor.com/dashboard/team-content?section=hooks)分发[钩子](https://cursor.com/docs/hooks)。管理员可以添加新钩子、保存草稿，并选择哪些钩子应用于哪些操作系统。

##### 审计日志

在 Cursor 中查看[带时间戳的管理员事件日志](https://cursor.com/docs/account/teams/dashboard#audit-log)：用户访问、设置更改、团队规则编辑和成员管理事件。

#### 改进（8）↓↑

- 优化聊天渲染的文本解析。
- 提高 TypeScript 语言服务器的默认内存。
- 简化聊天内的文本渲染，减少对 LSP 的使用。
- 简化工作树内的渲染，使用更简单的 LSP。
- 简化智能体读取文件时对 LSP 的使用。
- 优化 `findFiles` 性能，以有界并发批量处理并发调用。
- Notepads 已被[弃用](https://forum.cursor.com/t/deprecating-notepads-in-cursor/138305/5)。
- Background Agents 已重命名为 Cloud Agents。

#### 补丁（1）↓↑

- 2.0.1-2.0.28：缺陷修复
