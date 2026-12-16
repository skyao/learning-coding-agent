---
name: collect-codex
description: 收集 OpenAI Codex（OpenAI）的资料时使用：OpenAI Codex 的官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 OpenAI Codex 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 OpenAI Codex 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/codex/`（2026-12-01 建立） |
| 最后收集日期 | 2026-12-16（第一批至第六批，见下面「收集进度」） |

## 背景

2026-12-04 首轮收集时按官方资料核实：

- OpenAI 的编程智能体。2025-05-16 以云端软件工程 agent 研究预览发布（codex-1 模型，基于 o3）；2025-10-06 正式发布（GA）；2026-02-02 推出 Codex app；2026-07-09 Codex app 并入新的 ChatGPT 桌面应用，桌面应用里并列 Chat、Work、Codex 三种模式（「ChatGPT Work」是带 Codex 技术的通用 agent），同时宣布 Codex 每周用户超过 500 万。
- 形态：开源 CLI（`github.com/openai/codex`，Apache-2.0，Rust 实现，npm 包 `@openai/codex`，2026-12-04 最新 0.174.0）、IDE 扩展、Codex Cloud、ChatGPT 桌面应用、移动端、Codex SDK、App Server、GitHub Action。
- 专用模型：codex-1、GPT-5-Codex、GPT-5.1-Codex-Max、GPT-5.2-Codex、GPT-5.3-Codex、GPT-5.3-Codex-Spark；此后的 GPT-6 系列（Astra、Sol、Terra、Luna）是通用模型，不再单出 Codex 版本。
- 「Codex」这个名字 2021 年曾用于一个代码模型，与现在的编程智能体不是同一个产品；2021 年的 Codex 模型资料不收。
- 用户日常使用；2026-12-04 用户确认没有可以迁入的实测材料。

## 收录范围

- 收：Codex 的发布与更新公告、官方文档、开源仓库的发布说明、OpenAI 工程博客中讲 Codex harness 的文章、专门写 Codex 的报道与实测。
- 更新日志（`learn.chatgpt.com/docs/changelog`）不收、不翻译、不分析（用户 2026-12-16 决定，取代 2026-12-04 的整篇一页做法；已收的 `2026-12-04-changelog` 已移除）。GitHub Releases 中的单个版本发布说明按「开源产品」规则判断，只收大版本或单独发布公告。
- GPT 模型发布：只收明确说明为 Codex 训练或优化的模型（codex 系列）的资料，按 tracking.md 的模型原则判断。GPT-6 系列等通用模型的发布文章不收。
- ChatGPT 桌面应用与 ChatGPT Work：讲到 Codex 形态变化的部分收（如 2026-07-09 合并公告）；只讲 ChatGPT、dots、ChatGPT Space、Sites、Atlas 的不收。dots 在 learning-personal-agent 中跟踪。
- 文档站与 ChatGPT 文档合并后，企业管理（`enterprise/*`）、dots、Space、Sites、Codex Security 子站（`security/*`）等页面默认不收。
- 客户案例（`openai.com/index/<客户>-...-codex`、`business/customer-stories/`）默认不收。
- 法律文档按 tracking.md 不收。

## 官方渠道

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 官方文档 | `learn.chatgpt.com/docs/<页面>`（旧地址 `developers.openai.com/codex/...` 重定向到这里，与 ChatGPT 文档合并） | 页面与 ChatGPT 文档合并、数量持续增加（2026-12-15 查看），索引在 `learn.chatgpt.com/docs/llms.txt` | 页面地址加 `.md` 直接取 Markdown；删去开头「For the complete documentation index」引用行，唯一的一级标题降为普通文本；MDX 组件（`<ContentModeSwitch>`、`<PricingCard>`、`<ModelDetails>` 等）照原样保留 |
| 更新日志 | `learn.chatgpt.com/docs/changelog` | 逐版更新日志 | **不收**（2026-12-16 决定；不翻译、不分析）；不要抓取或更新 |
| 开源仓库 | `github.com/openai/codex` | README、CLI 发布说明（GitHub Releases，`rust-v0.x.y`） | README 用 raw 地址下载；`docs/` 目录下的文件只剩指向文档站的跳转，不收；GitHub Releases 逐版条目与更新日志相同，不收，只收单独成篇的大版本发布公告。GitHub API 分页取全部 releases 时出现过 504 |
| 新闻与工程博客 | `openai.com/index/<slug>/` | 发布公告、Codex 专用模型、harness 工程文章 | `openai.com/sitemap.xml` 是索引，Codex 相关文章在 `sitemap.xml/page/`、`/product/`、`/engineering/`、`/research/` 子地图里；直接下载（浏览器标识）后 `extract.py` |

## 收集进度

2026-12-16 按用户决定移除更新日志 1 篇（`2026-12-04-changelog`），此后不收集、不翻译、不分析更新日志；下文早期批次中关于更新日志的数量与更新记录仅作历史保留。

第一批（2026-12-04）收 50 篇（原 51 篇，含已移除的更新日志）：

- openai.com 23 篇：Introducing Codex、upgrades（GPT-5-Codex）、GA、GPT-5.1-Codex-Max、GPT-5.2-Codex、Unrolling the Codex agent loop、Codex app、App Server（Unlocking the Codex harness）、GPT-5.3-Codex、Harness engineering、GPT-5.3-Codex-Spark、Beyond rate limits、Codex Security 研究预览、团队按量计费、Codex for (almost) everything、Responses API WebSockets、Symphony、Windows 沙箱、Work with Codex from anywhere、AWS 上架、Codex for every role、ChatGPT Work 发布（Codex app 合并）、Inside the Codex sandbox。
- 文档 26 页：codex/cli、codex/ide、cloud、features、agent-approvals-security、sandboxing、sandboxing/auto-review、permissions、agent-configuration 下的 agents-md、subagents、rules，hooks、extend/mcp、build-skills、plugins、environments 下的 cloud-environments、git-worktrees，app-server、codex-sdk、non-interactive-mode、long-running-work、models、code-review、customization/memories、pricing、guides/best-practices。
- 仓库 README 1 篇。

没收的：DevDay 2026 Recap（`devday-2026-recap`，正文只抽出约 220 词，各节标题下没有内容，像是由脚本渲染）；`devday-2026`（报名页）。

以后待收：

1. 文档剩余页（2026-12-15 第五批评估后）：model-selection（与已收 `models` 重叠、偏 ChatGPT 通用模型选择）、configuration（导航目录页）、auth、cli-customization、glossary、windows/wsl、integrated-terminal（账号、界面、术语和安装运维细节，边缘资料）、cloud/internet-access 与 environments/cloud-environment（Legacy 页面，已有新版 `cloud-environments`）、custom-prompts（已废弃）、app（主要是 ChatGPT 桌面应用，按收录范围只收 Codex 形态变化）。developer-commands 已在第五批从 HTML 提取收录。`learn.chatgpt.com/guides/` 下的 prompting-gpt-6-2-astra 与 build-ai-native-engineering-team 已收。
2. 发布 Codex CLI 的 2025-04 o3/o4-mini 公告：只顺带提到 CLI，按模型原则不收；需要 CLI 最初发布的时间线证据时再找一手材料。
3. 第二批没取到的（见下一节）。openai.com 的 `learn-teach-chatgpt-work-codex` 地址连接失败且不在当前 sitemap 中，暂未取得。
第二批（2026-12-04，媒体、社区与 industry）收 20 篇（含 Wayback 补收 4 篇），全部待翻译：

- 媒体 2 篇：Unite.AI 评测（2026-11-13，GPT-6 时期、ChatGPT 桌面应用里的三项实测）、BleepingComputer 沙箱逃逸报道（2026-09-20，含 OpenAI 回应）。
- 社区 13 篇：Accomplish AI 的 Heapjack/Overpatch 一手披露；Simon Willison 4 篇（逆向 Codex CLI 请求、skills 进入 Codex CLI、用 Codex 移植 JustHTML、Codex app）；Philipp Schmid 与 Zenn takiko 的 TypeScript 版 CLI 源码走读；Zachary Proser 2025 评测与 2026 回访；The Pragmatic Engineer「How Codex is built」（付费文章，节选）；Latent Space 两期（发布当天的 Codex 团队、Ryan Lopopolo 谈 harness engineering）；红杉 Training Data 一期（Hanson Wang、Alexander Embiricos）。
- industry 1 篇：Composio「Claude Code vs Codex: 100+ Hours」（2026-08-18）。


第三批（2026-12-15，增量）收新资料 11 篇、更新 8 篇：

- 新增 Codex 文档 7 页：agent-configuration/speed（Fast 与 Ultrafast）、amazon-bedrock（用 Amazon Bedrock 运行 Codex）、customization/computer-history（Computer History）、environments/dev-box（SSH 远程 Linux dev box）、extend/record-and-replay（录制操作生成 skill）、mcp-server（移除 `codex mcp-server`，改用 app server）、whats-new/chat-and-work（12-14 Chat 与 Work 合并、ChatGPT 与 Codex 共用用量）。
- 新增 openai.com 2 篇（2026-12-15 收集）：补录 `introducing-the-agents-api`（2026-09-10，用 Codex harness 构建云端 agent 的 Agents API）；`how-much-water-and-electricity-does-ai-use`（2026-12-09，OpenAI 对 ChatGPT 与 Codex 查询耗水耗电的测算）。
- 新增 industry 2 篇：arXiv 论文 `verticalexploit-agents`（2026-12-04，VertEx 基准评测 Codex/Claude Code agent 为完成任务而利用漏洞，community）；The Hacker News `hackernews-vite-credential-stealer`（2026-12-14，Vite 漏洞植入后门窃取 Claude Code、Codex 等工具凭据，media，原站 Cloudflare 验证页，用 Wayback 快照）。
- 更新 8 篇：更新日志整页覆盖（从 201 条到 217 条，最新 2026-12-14；顺带补入旧版漏收的 4 条：2026-12-01 Codex app 26.1123 与 iOS 1.2026.328、2026-11-25 iOS 1.2026.321、2026-08-27 CLI 0.150.1）；`chatgpt-work-launch` 页首新增 2026-12-14 update（旧译文保留，待只补译新增段）；文档 `pricing`、`long-running-work`、`build-skills`、`models`、`code-review`、`plugins` 有实质更新（共享用量、Persistent mode、skill description 默认省略、GPT-6.3 Astra、Capture 插件、Cloud 插件检查），覆盖原文后翻译状态改回待翻译。
- 评估后未收：文档 `features/codex-micro`（限量硬件键盘，操作说明为主）、`environments/network-file-systems`（NFS 迁移运维细节）；openai.com 的 GPT-6.3 Astra / GPT-6 Cyber 等通用模型与安全模型文章（按模型原则不收）、客户案例（Codex 默认不收）、`devday-2026-recap` 仍抽不出正文、`separating-signal-from-noise-coding-evaluations`（SWE-Bench Pro 评测有效性，非 Codex 专项）；The Register 2026-12-11 对 VertEx 论文的报道（已收一手论文，不另收转述）。

第四批（2026-12-15，补充）：新增 31 篇（文档 24、openai.com 7），全部待翻译；更新 10 篇已收文档页（见下）。

- 新增文档 24 页：config-file 下的 config-basic、config-advanced、config-reference、environment-variables、config-sample；customization/overview；environments/modes、local-environment；permission-modes；mobile；remote-connections；import；github-action；third-party/github、gitlab、slack、linear；windows/windows-sandbox；open-source；skills-and-plugins；developer-settings；working-with-agents；guides/build-ai-native-engineering-team、prompting-gpt-6-2-astra。`guides/` 的两个源地址是 `learn.chatgpt.com/guides/<slug>`（不是 `/docs/` 下）。
- 新增 openai.com 7 篇：`introducing-aardvark`（2025-10-30，2026-03-06 更新为 Codex Security）、`shipping-sora-for-android-with-codex`（2025-12-12）、`why-codex-security-doesnt-include-sast`（2026-03-16）、`responses-api-computer-environment`（2026-03-11）、`building-self-improving-tax-agents-with-codex`（2026-05-27）、`scaling-git-at-openai`（2026-11-02，标题下 By 行列了三位作者，页尾 Author 只写 OpenAI，author 记三位作者）、`how-openai-performance-factory-keeps-chatgpt-fast`（2026-11-19）。
- 更新 10 篇已收文档页：上午第三批后官网又修改了这些页面。仅删除内容的 2 篇（`cloud` 删 CLI 入口链接、`codex-cli` 删两条 `codex cloud` 说明）已同步删去译文对应行，保持已翻译；其余 8 篇（`agent-approvals-security`、`agent-configuration-subagents`、`customization-memories`、`environments-cloud-environments`、`extend-mcp`、`features`、`hooks`、`sandboxing`）为改写或新增（主要是 ChatGPT Work 改名 ChatGPT，subagents 新增 `gpt-6.3-astra`，hooks 新增 MCP Apps 一行，cloud-environments 改 IP allowlist 说明等），覆盖 original.md、删去旧译文、translation 改回待翻译并在 dateNote 记明；`amazon-bedrock` 只是图片链接改回绝对地址，未算内容更新。`2026-12-04-doc-extend-mcp` 的新 Markdown 把示例图改成远程地址，仍保留已存档的本地图片引用。
- 第四批评估未收：见上面「以后待收」第 1 条；12-12 之后的媒体、社区渠道未见新资料。
- 新增经验：官网文档在收集当天仍可能继续修改；提交前重新抓一遍本次涉及的已收文档页做比对（`learn.chatgpt.com/docs/<slug>.md`），按原文更新规则处理。`learn.chatgpt.com/docs/llms.txt` 的链接不带 `.md` 后缀，带查询参数的条目（如 `developer-commands?surface=cli`）在地址后追加 `.md` 会返回 HTML，需用不带查询参数的基础 Markdown 地址。

第五批（2026-12-15，系统卡与补充）：

- 新增官方 5 篇（全部待翻译）：4 篇 Codex 专用模型系统卡——`2025-09-15-gpt-5-codex-system-card`、`2025-11-18-gpt-5-1-codex-max-system-card`、`2025-12-18-gpt-5-2-codex-system-card`、`2026-02-05-gpt-5-3-codex-system-card`；1 篇文档 `2026-12-15-doc-developer-commands`（从 HTML 提取全部命令/flags/斜杠命令表格）。系统卡的 `sourceUrl` 填 PDF，`altUrls` 填 openai.com 发布页和 Deployment Safety Hub；旧笔记引用过 GPT-5.2-Codex 系统卡，第五批一并收齐四篇 Codex 模型系统卡。`2025-11-18` 的 date 取系统卡 PDF 封面日期，openai.com 发布页标 November 19，Deployment Safety Hub 标 November 18。
- 更新 2 篇：`2026-12-04-changelog` 再次由 217 条增至 219 条，页面补入 2026-08-24 Codex CLI 0.149.1 与 2026-08-20 Codex CLI 0.149.0 两条旧条目，按相同格式插入 `original.md`（仍 `translation: 不需要`）；`2026-12-04-doc-guides-best-practices` 原文把模型选择段落里的 GPT-6.2 Astra 改为 GPT-6.3 Astra，覆盖原文、删去旧译文、`translation` 改回待翻译并在 `dateNote` 说明。
- 评估未收：`openai.com/index/meet-skydive` 和文档 `features/skydive`（Skydive 是 ChatGPT 桌面应用功能，官方页面只提共享 ChatGPT/Codex 用量，不改变 Codex 形态，按收录范围不收）；TechRadar 报道 Reddit 用户让 Codex 给电脑提速发现挖矿软件（社交媒体轶事，非一手可核）；Business Insider 2026-12-15「OpenAI engineer shares his 5-step approach」（转述 X 帖，非 Codex 专项、无一手实测）；The Decoder 2026-12-14 对 Chat/Work 合并的报道（官方公告转述，已收官方页）；Latent Space AINews 2026-12-15 的 Skydive 汇总（推特汇总，非 Codex 专项）；TestingCatalog 等关于 Codex CLI 接入 Dots 的传言；CSDN 等 AI 生成的横评/教程。openai.com 的通用模型发布与客户案例按模型原则、客户案例规则不收。`openai/codex` README 只改了上游相对链接，未更新。
- 系统卡取文方法：`deploymentsafety.openai.com/<model>` 的 HTML 页面多数表格由 canvas/交互组件渲染，DOM 里拿不到数值；从页面「View PDF」或 openai.com 发布页链接下载官方 PDF，用 `pdftotext -layout` 抽取。删去封面页、Contents 目录页、每页页眉/页码，按 Deployment Safety Hub 小节的编号层级把标题转为 `##` 及以下，表格保留文本对齐，图表未单独保存图片并在收录说明写明。
- `developer-commands` 取文方法：Markdown 版（带或不带 `?surface=`）里 `<ConfigTable client:load ... />` 只有组件占位，需下载 `learn.chatgpt.com/docs/developer-commands` 的 HTML（浏览器标识），取 `main > div.page-container`。每个表格有桌面版 `div.md:block` 和移动端 `div.md:hidden` 重复卡片，要删去 `md:hidden`；表格只保留桌面 `<table>`。表格行的 `<code>` 中含 `|`（如 `on-request | never`）需转义为 `\|` 才不破坏 Markdown 表格。页面里的站内链接是 `/codex/...`（308 重定向到 `/docs/...`），抽取时补为绝对地址并把 `/codex/` 改为 `/docs/`。页面顶部有界面标签图片和重复的「ChatGPT desktop app」文字，属于 UI 要删去。
- 同一天也可能连续更新：提交前重抓所有已收文档页比对时，注意只比较去掉来源头后的正文（`original.md` 中标题已降为普通文本）；`guides-best-practices` 这类只有一处模型名的改写也要按原文更新规则回退翻译状态。openai.com `sitemap.xml` 的 `lastmod` 会批量刷新旧页面，不能单靠 `lastmod >= 日期` 判断新文章，应按 URL 集合与标题核对。

第六批（2026-12-16，Zenn 社区）收 7 篇（codex 社区 4、industry 社区 3），全部待翻译：

- codex 社区 4 篇：`2026-12-16-job-codex-exec-cloud`（Windows 上实测 Codex CLI 0.175 新增的 `codex exec --cloud`：无需 Git 仓库、stdin 传文件、`codex exec resume --cloud` 保留工作目录，并记录 JSON 输出与用量显示的限制）；`2026-12-15-daichim-codex-session-share-linux`（Linux 上用 socat 把 CLI 的 app-server Unix 域套接字转为本地 TCP，桌面应用通过 `CODEX_APP_SERVER_WS_URL` 接入，配合 Remote Control 让 CLI、手机、桌面应用共用同一会话；作者注明依赖内部实现的非官方绕过，无认证中继有安全风险）；`2026-12-15-tmiyachi-codex-goal-vs-persistent`（从回合结束条件分析 goal 与 Persistent 模式的内外循环、完成判定与验证角色）；`2026-12-14-u1-codex-astra-63-vs-62`（Astra 6.3 与 6.2 在 Codex 实际开发、PR 评审、咨询与 GUI 操作等场景的对比，含推理强度、fast 与利用额度取舍；原文是作者 X 文章的转载）。
- industry 社区 3 篇：`2026-12-15-rining-sakura-ai-engine-codex`（さくらの AI Engine 月免费 3000 请求实测：Claude Code 可跑，Codex 因 Responses API 不接受 `namespace` 工具与 `web_search` 类型而卡住，作者用本地转换代理绕过，并顺带比较 Muse Ember 1.1）；`2026-12-16-doi-unattended-agent-budget-guard`（面向 Claude Code/Codex 夜间无人值守的事前预算估算、STOP 文件、PAUSED 安全等待与 Python 实现）；`2026-12-14-ac-ciano-parallel-agents-worktree`（Ordewell 作者讲同一仓库用 git worktree 并行运行 Claude Code/Codex/OpenCode，含任务图、`task_complete` 完成判定与人工合并）。
- 官方：本轮没有新文档页；重抓已收文档页比对后，`developer-commands` 仅站内链接由 `/docs/` 改为 `/codex/` 并多出界面标签文字，`extend-mcp`、`amazon-bedrock`、`guides-build-ai-native-engineering-team` 仅图片引用格式变化，均非实质更新，未覆盖页面。openai.com 新增的 customer stories 按既定规则不收，`dynamic-weird-machine-programming` 是讲 GPT-6 Cyber 利用漏洞的安全研究，Codex 只在文末 CTA 出现，不收。README 未变，GitHub Releases 为逐版更新，未收；没有抓取更新日志。
- 评估未收：The New Stack 2026-12-14 对 Freehand 论文的报道（已收一手论文，报道主要是转述，另有微软工程师复现与 GitHub 热度；不另收）；ITmedia/@IT 2026-12-15 转发的 CyberAgent「AI 手当」报道（会员限定，只有部分可见）；Crypto Briefing 2026-12-16 关于 Codex model previews waitlist 的报道（依据 TestingCatalog 截图，OpenAI 未确认，按传言不收）；The Decoder、Crypto Briefing、Beinsure 等对 Persistent mode 与 GPT-6.3 Astra 的转述（官方文档已更新，无新信息）；XDA 2026-12-14 Wispr Flow 语音快捷指令（第三方输入工具用法，非 Codex 产品信息）；The New Stack 2026-12-15 GitHub Noodles（正文未涉及 Codex）；BigGo Finance 的 Databricks Omnigent 摘要（聚合站转述）；help.openai.com 的 shared usage limits FAQ 与 Prism 迁移指南（帮助页/边缘页，共享用量已有已收文档，Prism 本身不是编程智能体）；Vite 凭据窃取事件已收 The Hacker News 一手报道（12-14），其余媒体转述重复。
- Zenn 抓取（第六批）：`https://zenn.dev/api/articles/<slug>` 取文章 JSON（含 `body_html`、`published_at`、`body_updated_at`、`user`、`topics`，正文不含页面标题）；正文提示框是 `<aside class="msg message|alert">`（`span.msg-symbol` 是图标）、链接卡片是 `iframe[src*=embed.zenn.studio/card]`、Mermaid 图是 `iframe[src*=embed.zenn.studio/mermaid]`，原始内容在 `data-content` 里且 URL 编码；有文章用 `#` 一级标题作小节，按多一级标题规则统一降级；图片在 `static.zenn.studio`（带 `?sha=` 参数），个别图片用 urllib 偶发 SSL EOF，可用 curl 重下。搜索用 `https://zenn.dev/api/search?q=Codex&source=articles&order=latest`。Qiita 可查 `https://qiita.com/api/v2/items?query=Codex&per_page=30`，本轮多为应用教程、低信号，未收。Google News RSS 的文章跳转链接可用已知的 batchexecute 流程（先取文章页的 `data-n-a-sg`/`data-n-a-ts`/`data-n-a-id`）解析出原站地址。

## 媒体与社区检索

- 英文检索词：`OpenAI Codex agent`、`Codex CLI`、`Codex app`、`Codex cloud`
- 中文检索词：`OpenAI Codex 编程`、`Codex CLI 实测`
- 重点媒体与作者（2026-12-04 第二批）：Simon Willison 的 `simonwillison.net/tags/codex/`（63 篇，多为短链接评论，只收有一手实测或逆向的长文）；Latent Space、红杉 Training Data 的节目页带完整文字稿；The Pragmatic Engineer（付费，只能取公开部分）；安全研究看 Accomplish AI、Pillar Security。
- Wayback 补收（2026-12-04 用户授权后）：收 Pillar Security「The Week of Sandbox Escapes」总览与第 2 篇 Docker socket（industry）、第 5 篇 GitPwned（codex，Codex CLI 安全命令白名单），The New Stack 2025-06-28「Testing OpenAI Codex and Comparing It to Claude Code」（industry/media）。不收：Pillar「…OpenAI just added the eighth」（讲 OpenAI 与 Hugging Face 的事件，不涉及 Codex）；The New Stack 2026-02-02 Codex app 报道（复述公告，只多几句发布会引语）；Fast Company 2026-02-27（付费文章，`isAccessibleForFree: false`，只看到开头）；DataCamp「Codex vs Claude Code」（无实测的综述；正文要用 `extract.py <html> '#main-container'` 才抽得出）。The New Stack 的 computer use 实测（`thenewstack.io/?p=22822363`）没有快照，未找到。
- 2026-12-15 第三批补充：Google News RSS 查询（`news.google.com/rss/search?q=...`）可一次看到近期新闻标题与日期，便于按时间窗筛选；The Hacker News 的页面返回 Cloudflare 验证页，用 Wayback 快照（`id_` 地址可能是 gzip，需先解压）后以 `div.articlebody` 抽取，删去 `div.dog_two` 广告与文末推广。arXiv 论文用 `arxiv.org/html/<id>` 抽取，图片相对路径为 `<id>v2/<file>`，`localize_images.py` 的基准 URL 用 `https://arxiv.org/html/<id>v2`（末尾不加斜杠）。
- pillar.security 对 curl 返回 TLS 握手中断（`unexpected eof while reading`），用 Wayback；文章页抽取后从一级标题起，删去作者头像、By/and/作者名、日期、「min read」行和系列头图，到文末空的 `####` 行为止（之后是推荐文章）。页面导航里也有「min read」，不能拿它当起点。
- 2026-12-04 评估后不收：Every 的两篇 Vibe Check（会员墙，只有开头）；yage.ai 的 Codex CLI 内部实现解析（页面自注「100% AI generated」，依据是官方文章与 Pragmatic Engineer）；CSA 研究笔记（对 Accomplish 披露的二次整理）；ByteByteGo「How OpenAI Codex Works」（官方工程文章的转述）；TechCrunch 2025-05-20 综述；gihyo.jp Codex app 报道（公告转述）；InfoQ「codex agent loop」（官方文章转述）；Pragmatic Engineer 播客页（无文字稿）；SE Daily 播客页（无文字稿）；Latent Space GPT5-Codex-Max 一期（页面无文字稿）；codex.danielvaughan.com（书籍作者站，转述 Pillar 研究）；dev.to 上的各种 Codex 对比与源码导读（SEO 式，无实测）；Simon Willison 的短链接评论（/goal、subagents、Codex web 改名、Tibo 谈误删 $HOME 的 bug 等，可在分析时直接引用原帖）；Simon 的 `codex-sandbox-investigation` 研究报告（由 agent 生成）；John D. Cook 的短文。
- 可再评估：Accomplish、Pillar 之外的 Codex 安全研究（Cymulate 的配置型沙箱逃逸、CVE-2025-59532 官方公告 `openai.com/security/advisories/cve-2025-59532/`）；ftnext 的 Codex Meetup Tokyo 源码阅读幻灯片；Givery AI Lab 的 Zenn 源码文章；Simon Willison 2025-11-11「Six coding agents at once」（`codex exec` 批量升级插件的做法，较短）。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

- 文档页不标发布日期，`date` 取收集日期；页面 HTML 里没有更新日期。
- openai.com 页面抽取后，开头是日期行和栏目链接，删到唯一的一级标题为止；页尾删去标签列表（`- [Codex](/news/?tags=...)`）和 `## Keep reading` 之后的推荐；保留 `## Author(s)`、`## Acknowledgments`、脚注。链接里的「⁠(opens in a new window)」删去，相对链接补 `https://openai.com`。作者写在标题后的「By …」行或页尾 Author(s) 一节，只写「OpenAI」的就记 OpenAI。
- openai.com 的代码块是带行号的查看器（`pre` 里每行一个 `div.flex-row`，代码在 `div.flex-1`），直接抽取会把行号和代码拆成交替的段落（Symphony 一文内嵌的整份 SPEC.md 就是这样）。抽取前先把这类 `pre` 还原为普通 `<pre><code>`。
- openai.com 的视频是 Vimeo，只在页面内嵌的 Next.js 数据里（`"videoEmbedUrl":"https://player.vimeo.com/video/<ID>..."`，`altText` 是说明），DOM 里没有。占位行写成 `[视频：<altText>](https://vimeo.com/<ID>)`，位置按数据里前一段文字推断；`altText` 为空时数据里是 `\\`，写成 `[视频]`。模型公告里的交互示例是 `cdn.openai.com/gpt-examples/...html` 的 iframe，写成 `[交互示例：<文件名>](<地址>)`。
- 判断「一级标题只有一个」时要跳过代码块：系统提示词、shell 注释在代码块里常以 `# ` 开头。
- Introducing Codex（2025-05-16）页首和正文开头各有一份「This launch post is outdated」提示，只保留一处。
- 2026-12-15 第四批发现 `developer-settings` 的 `.md` 包含全部四个 `codex-surface` 的 `<ContentModeSwitch>` 区块（web/app/cli/ide），不是单界面版本；`developer-commands` 的 `.md` 里 `<ConfigTable client:load options={...} />` 只有组件占位，交互表中的选项和说明不随 Markdown 导出。
- 2026-12-15 第四批：openai.com 文章 `building-self-improving-tax-agents-with-codex`、`how-openai-performance-factory-keeps-chatgpt-fast`、`shipping-sora-for-android-with-codex` 的代码块也是带行号的 `pre`（每行 `div.flex-row`，代码在 `div.flex-1`），抽取前要还原；Performance Factory 的回归流程交互图在 Markdown 中只剩拆分的 SVG 片段和阶段文字。

- Simon Willison 的文章页抽取后，开头是站点标题、赞助行、文章标题和日期行，页尾从「Posted …」起是侧栏，按这两个标记截取；站内相对链接补 `https://simonwillison.net`。
- Latent Space（beehiiv）节目页：正文中间插有「Sponsored Your sponsor ad here」赞助位（到 `business@latent.space →]` 一行结束），删去；YouTube 嵌入抽取后是「Play video」缩略图链接，改成 `[视频](https://www.youtube.com/watch?v=<ID>)`；图片是 `.avif`。
- zackproser.com 的图片包在 `/_next/image?url=…` 里，取 `url` 参数的真实地址；页面不显示日期，日期在内嵌数据的 `"date"` 字段。
- BleepingComputer 正文中间插有第三方广告图（链接到广告主落地页），删去；页尾网络研讨会广告和 Related Articles 删去。
- Substack 付费文章（Pragmatic Engineer）用 `/api/v1/posts/<slug>` 看 `audience`：`only_paid` 时 `body_html` 只有公开部分，按节选收，截断处写「（以下内容无法获取）」。
- 红杉 Training Data 节目页不显示日期，用同名 Substack（`inferencebysequoia.substack.com`）的 `post_date`。

## 命名约定

- 文档页：`YYYY-MM-DD-doc-<页面路径>`，子目录用连字符连接（`doc-agent-configuration-subagents`、`doc-codex-cli`）；`learn.chatgpt.com/guides/` 下的页面加 `guides-`（`doc-guides-best-practices`）。
- README：`YYYY-MM-DD-repo-readme`，日期取最后一次提交。
- 公告与文章：取标题关键词，不加前缀；工程文章与同主题的文档页区分时加 `-engineering`（`windows-sandbox-engineering`）。
- 媒体与社区：发布方或作者名加标题关键词（`willison-codex-app`、`latent-space-harness-engineering`、`accomplish-codex-sandbox-escapes`）。
