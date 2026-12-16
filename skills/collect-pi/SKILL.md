---
name: collect-pi
description: 收集 Pi（开源编程智能体，作者 Mario Zechner，2026-04 起由 Earendil 维护）的资料时使用：Pi 的官方渠道、抓取方法、收录范围、收集进度与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 Pi 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 Pi 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/pi/`（2026-12-01 建立） |
| 最后收集日期 | 2026-12-16（第六批，见下面「收集进度」） |

## 背景

2026-12-01 首轮收集时按官方资料核实：

- 仓库 `github.com/earendil-works/pi`（MIT），2025-08-09 创建，描述「AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI」；旧地址 `github.com/badlogic/pi-mono` 重定向到这里。默认分支 `main`。
- 2026-04-08 Earendil（Armin Ronacher 与 Colin Daymond Hanna 2025 年创办的公益公司）宣布收购 Pi，Mario Zechner 加入 Earendil；同日发布 Lefos。2026-05-07 pi.dev 博客宣布迁到 `earendil-works` 组织，npm 包改为 `@earendil-works/*`，0.74.0 是新包名下的第一个版本（旧包最后一版 0.73.1）。
- 0.99.0（2026-09-29）加入 Codemode 与 MCP；1.0.0 于 2026-10-01 发布，同日发布实验性框架 Pi Durable。收集时最新版本 1.7.0（2026-11-27）。
- monorepo 的 `packages/` 有 agent、ai、chord、codemode、coding-agent、durable、env、evals、mcp、schema、telemetry、tui；`apps/` 下是 p2、p3 等新产品的开发文档。
- OpenClaw 的 agent 运行时用的是 Pi（Armin 2026-01-31 博客、Syntax #976 都讲到）；OpenClaw 本身在 learning-personal-agent 中判定不收。
- 用户之后会安装试用，届时有实测记录。

## 收录范围

- 收：仓库 README、`packages/coding-agent/docs/` 中讲设计与机制的文档、大版本的发布说明、作者博客中讲 Pi 的文章、Earendil 博客中讲 Pi 的文章与 RFC、pi.dev 的博客文章与首页、专门写 Pi 的报道与实测、有官方文字稿的播客与演讲。
- 更新日志（`CHANGELOG.md`、`pi.dev/changelog` 的逐版合集）不收、不翻译、不分析（用户 2026-12-16 决定）；GitHub Releases 中单独成篇的版本说明仍按版本节点收。
- 作者与维护方的归类：Mario Zechner 的博客一律归 official（作者即维护者）；Armin Ronacher 的博客，2026-04-08 收购之后的归 official，之前（如 2026-01-31「Pi: The Minimal Agent Within OpenClaw」）作者还是用户，归 community。维护者上别人的播客、会议演讲，按发布方归 community。
- 讲 OpenClaw 的资料：只收讲 OpenClaw 如何基于 Pi 构建的部分；只讲 OpenClaw 产品本身的不收。
- Earendil 博客中与 Pi 无关的不收：`invitation`、`the-high-ground`、`measuring-code-sloppiness`。`system-theme`（Pi 终端配色的实现）与 agent 无关，`there-are-many-agent-harnesses-but-this-one-is-mine`（非工程师用 Pi 处理邮件等日常事务）不涉及编程，第一批未收。
- 「Pi」是常见词（Inflection 的 Pi 聊天机器人、树莓派、Pi Network 等），检索时要带 coding agent、Mario Zechner、Earendil 或 pi-mono。
- 源代码不存档，见 tracking.md 的「开源产品」。仓库内面向贡献者的 `AGENTS.md`、`.pi/prompts`、`.pi/skills`，`apps/p2`、`apps/p3`、`packages/chord` 下的开发笔记、评审记录、切片设计（几百篇，多是内部过程文档）不收。
- 法律文档（pi.dev/privacy、pi.dev/terms）按 tracking.md 不收。

## 官方渠道

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 代码仓库 | `github.com/earendil-works/pi` | 根目录 README、`packages/coding-agent/docs/`（约 40 篇） | `gh api repos/earendil-works/pi/contents/<path> --jq .content \| base64 -d`；最后提交用 `gh api "repos/earendil-works/pi/commits?path=<path>&per_page=1"` |
| 文档站 | `docs.pi.dev/latest/<名称>` | 由仓库 `packages/coding-agent/docs/<名称>.md` 生成 | 直接取仓库文件，文档站地址填 `altUrls` |
| GitHub Releases | `github.com/earendil-works/pi/releases` | 每个版本一条，正式版，无预发布 | `gh api repos/earendil-works/pi/releases/tags/<tag> --jq .body`；`pi.dev/changelog/releases/<版本>` 内容相同，填 `altUrls` |
| 更新日志 | `packages/coding-agent/CHANGELOG.md` | 逐版更新日志 | **不收、不翻译、不分析**（2026-12-16 决定）；版本说明只按 GitHub Releases 的单独发布页判断 |
| pi.dev | `pi.dev`、`pi.dev/news/YYYY/M/D/<slug>` | 首页、博客 | 首页用 `extract.py <html> 'div.page-shell--home'`；`pi.dev/news` 列表由脚本渲染，静态 HTML 和 `news.xml` 都只有版本说明，博客文章靠 Wayback CDX（`/cdx/search/cdx?url=pi.dev/news/*`）查到，2026-12-01 只有一篇 |
| Earendil 博客 | `earendil.com/posts/<slug>/` | 信件体文章 | 列表在 `earendil.com/posts/`，RSS `posts/feed.rss` 只含最近 10 篇；直接下载后 `extract.py` |
| Earendil RFC | `rfc.earendil.com/<编号>/` | 公开设计提案，`/keyword/pi` 列出 Pi 相关的 | 直接下载后 `extract.py` |
| 作者博客 | `mariozechner.at/posts/<日期-slug>/` | 设计说明 | 直接下载后 `extract.py`；列表在首页 |
| Armin 博客 | `lucumr.pocoo.org/YYYY/M/D/<slug>/` | 地址后加 `.md` 可取 Markdown 原文 | 直接下载 `.md` |

## 收集进度

第一批（2026-12-01）已收 43 篇，全部待翻译：

- 仓库：根目录 README；`docs/` 14 篇：`how-pi-works`、`compaction`、`extensions`（约 2 万词）、`mcp`、`codemode`、`skills`、`security`、`sessions`、`packages`、`sdk`、`rpc`、`containerization`、`prompt-templates`、`virtual-models`。
- 发布说明：v0.99.0（MCP 与 Codemode）、v1.0.0。
- Earendil 博客 10 篇：收购公告、公告回顾、Prompt Caching In Agents、Pi Minimal and Performant、How Compaction Works in Pi、What is a Harness、You Said No MCP、Pi 1.0、Pi Durable、Pi Durable on Cloudflare；`session-portability`（主要以 Codex 为例讨论推理 API 的会话可迁移性）放在 industry/official。
- RFC 0015（许可策略）、RFC 0038（数据统计，取代 RFC 0019）。
- pi.dev：首页、「Pi Has a New Home at Earendil」。
- 作者博客：2025-11-30「What I learned building an opinionated and minimal coding agent」、2026-04-08「I've sold out」；Armin 2026-04-08「Mario and Earendil」。
- community：Armin「Pi: The Minimal Agent Within OpenClaw」、Glukhov 评测、Syntax #976 文字稿、AI Engineer Europe 2026 演讲文字稿、The Weekly Dev's Brew 第 19 期文字稿。
- industry/community：Databricks 内部编码基准（Claude Code、Codex、Pi）、heyuan110 的 pi 对 Claude Code 实测、Composio 的 Pi 对 OpenCode。

第二批（2026-12-02）收 1.x 版本说明 8 篇，全部待翻译：1.0.1–1.0.4、1.1.0、1.2.0、1.3.0、1.4.0、1.5.0–1.5.2、1.6.0–1.6.1、1.7.0。

第三批（2026-12-02，用户逐篇确认）收 3 篇，全部待翻译：作者博客「What if you don't need MCP at all?」（2025-11-02）、「Armin is wrong and here's why」（2025-11-22）；community 的 Flavio Copes「A deep dive into Pi」（2026-09-23）。同时更新 `docs/mcp.md`（提交 9171697c0d，新增 JSON schema 与 `auth` 字段），补下两张 Earendil 图片（Shopify 截图走 Wayback）。核对时官方渠道没有新内容：最新版本仍是 1.7.0，Earendil 博客 16 篇、RFC 9 篇都已收或已判定不收。

第四批（2026-12-15）新增 6 篇，另更新 7 篇已收资料的原文，新增与更新页面均待翻译：

- 版本说明 3 篇：v1.8.0（12-03）、v1.9.0–v1.9.1（12-09 至 12-10，合并为一篇）、v1.10.0（12-11）。v1.9.1 推出 Radius 会员，启动时加入一次性 Radius 介绍页（后被 v1.10.0 移除）；v1.9.0 加入 Google AI Ultra 套餐登录与 llama.cpp 模型排名与标签。
- Earendil 博客「Radius」（12-10）：Radius 结束 alpha，推出每月 15–195 美元会员与按量付费，Radius Inference 作为 Pi 原生推理网关，由 OpenRouter 提供支持。
- 补收 Armin 博客「What is Codemode」（2026-10-06）：收购之后的维护者文章，按收录范围应在第一批内，此前漏收，本轮补收并归 official。
- community：Lizard 博客「Pi coding agent: setup, models and running it in a cloud sandbox」（12-10）：云沙箱厂商的 Pi 指南与在 cloud microVM 中的实测（发布方与产品关系在收录说明注明）。
- 原文更新 7 篇：仓库文档 `skills`、`extensions`、`codemode`、`mcp`、`sdk` 和根目录 README（新增 forks 与 Google AI Ultra 登录说明）；Flavio Copes「A deep dive into Pi」更新到 1.9/1.10 内容（页面标注 Updated 2026-12-09）。按「原文更新」规则覆盖 original.md 并更新 updatedAt、collectedAt，删去旧译文，`translation` 改回「待翻译」（旧译文由 git 保留）；摘要按新版更新。

第五批（2026-12-15 晚，补收此前漏收的社区资料）新增 6 篇，均在 community：

- Kevin Cearns「A Coding Agent for a Third of a Dollar: Pi, DeepSeek and Qwen on OpenRouter」（2026-11-08）：用 Pi 经 OpenRouter 测五个 DeepSeek/Qwen 开放权重模型，两个任务共 18 次 session、合计 0.31 美元；发现成本与结果受上游服务商和精度影响，并记录一次 agent 在错误目录跑隐藏测试的事故。此前漏收。
- Chen Glenn / CyberQ「pi 實測教學：極簡 coding agent，接上自架 LLM 並自己寫擴充」（2026-10-13，更新 10-15，繁体中文）：在 Linux ARM64 装 Pi 1.1.0，接自架 DeepSeek V4.1 Flash（经 LiteLLM），与 Claude Sonnet 5.5 对照修 bug，并演示 AGENTS.md、prompt template、skill、自写 extension、session 分支、脚本化与遥测开关。此前漏收。
- Thomas Wiegold「Pi Coding Agent: The SDK Is the Real Reason to Care」（2026-08-08，更新 08-16）：一周使用记录、扩展清单、安全模型批评，以及用 SDK 构建文档处理 agent 的完整示例。此前漏收。
- Bryan Low「Replacing Pi with Kopi」（2026-11-27）：作者为 Pi 写了约 9,000 行扩展与 17,700 行测试、依赖 14 处未文档化行为，最终改用基于 PiG 的 Go 实现 Kopi；文中记录了 Pi 扩展与 SDK 的边界及 18 次对比运行。此前漏收。
- Jeremy Tuloup、Duc Trung Le / Notebook.link「Pi: A Coding Agent in the JupyterLite Terminal」（2026-12-03）：在浏览器 JupyterLite 终端通过 jupyter-ai-pi-lite 运行 Pi，介绍 JupyterLab 工具、权限询问、API key 隔离与浏览器内限制。厂商博客。
- Soren Atelier / Kanaries「Pi Coding Agent 1.0 使用教程：安装、接入模型（含 Ollama 本地模型）并跑通第一个任务」（2026-10-04，简体中文）：macOS 上用 Pi 1.0.2 + Ollama `qwen3-vl:8b` 的实测范围与耗时、只读模式、AGENTS.md 加载、安全默认与排查表。厂商文档站，文末推荐 RunCell。此前漏收。

本批核对官方渠道（2026-12-15 晚）：最新 Release 仍为 v1.10.0（12-11），Earendil feed 最新 Radius（12-10），RFC 无新增，Mario 与 Armin 博客无新增讲 Pi 的文章，已收仓库文档的最后提交号与 `updatedAt` 一致。Archived 页面未列入官方。

第六批（2026-12-16）新增 0 篇，更新 1 篇原文：仓库文档 `extensions`（提交 c97567e53d，2026-12-16）在自定义工具字段与 `prepareLoadout` 钩子中新增 `directCallError(name, loadout)`，用于改写模型直接调用本轮不可用工具时的错误文本（如提示从 codemode 脚本调用）。已覆盖 `original.md`，更新 `updatedAt`、`collectedAt`，删去旧译文，`translation` 改回「待翻译」，摘要按新版更新。

本批核对官方渠道：最新 Release 仍为 v1.10.0（12-11），无新 tag；Earendil RSS/Atom 最新仍为 Radius（12-10）；pi.dev 首页静态链接无新增博客；RFC 无新增；Mario 博客无新增。Armin 2026-12-12「Debugging Routers」两处提到用 Pi 排查路由器故障（非编程用途），与 `there-are-many-agent-harnesses-but-this-one-is-mine` 同类，不收（此前 2026-12-15 评估记作「正文不提 Pi」，本轮改正）；2026-12-13「A language for nobody」不提 Pi。Hacker News 检索 2026-12-11 之后没有新的 Pi 评测或实测文章（仅有 `pi_agent_rust` 等工具仓库的 Show HN，不收）。2026-12-16 本轮 websearch 免费额度用完，社区检索只靠 Hacker News Algolia、dev.to API 与直接抓取，下次可补搜 12-12 之后的中英文社区文章。

以后待收：

1. 1.x 以后的版本说明：按小版本系列收，见「命名约定」；下一批从 1.10.x 补丁和 1.11.0 起。以后每个大版本（2.0 等）同样处理。
2. 2026 年以前的版本说明不再补收（用户 2026-12-16 决定；含 0.74.0、0.50.0 等里程碑版本）；已收的 0.99.0 保留。
3. `docs/` 其余文档：`usage`、`quickstart`、`models`、`providers`、`subscriptions`、`settings`、`tui`、`json`、`session-format`、`cli`、`keybindings`、`themes`、`custom-provider`、`message-types`、`rpc-commands`、`rpc-extension-ui`、`cli-integration`、`llama-cpp`、`windows`、`termux`、`tmux` 等，属操作细节或参考清单，按分析需要再评估。`packages/durable`、`packages/env` 的 spec 与 `packages/codemode/README` 与 Pi Durable 相关，分析时如需要再收。
4. RFC 其余 6 篇（0019 已被 0038 取代、0031 终端复用、0039 动态模型配置、0043 实验特性开关、0044 首次设置、0047 锁定安装、0054 Responses Lite），按分析需要再评估。
5. ~~两张 Earendil 图片~~：2026-12-02 已补。
6. 已收仓库文档的原文更新：重新取文件最后提交日期，与 `updatedAt` 中的提交号对比，有变化按 source-page.md「原文更新」处理。

## 媒体与社区检索

- 英文检索词：`pi coding agent Mario Zechner`、`Earendil Pi 1.0 coding agent harness review`、`Armin Ronacher Pi minimal agent`、`Databricks pi harness benchmark`
- 中文检索词：`Pi 编程智能体`、`Pi Agent 深度解析`（2026-12-01 检索到 CSDN 一篇，未查看）
- 作者博客其余文章（2026-12-02 评估）：「Year in Review 2025」只有部分章节讲 Pi，「Thoughts on slowing the fuck down」谈 agent 编程节奏、不涉及 Pi，「How to build a shitty robot」与 Pi 无关，都不收。
- Armin 博客（2026-12-15 评估）：2026-10-06「What is Codemode」讲 Pi 1.0 的 Codemode 与 MCP，本轮补收；2026-09 至 2026-12 的其余新文（qwen3-custom-voices、deser、pdoom、interpreting-pangram、poisoning、irontown、bob、debugging-routers、a-language-for-nobody）正文不提 Pi，不收。
- 2026-12-16 评估：Armin 2026-12-12「Debugging Routers」讲用 Pi 排查路由器与 ISP 故障（非编程用途，仅顺带提到 Pi），不收；该文确实两处提到 Pi，此前「其余新文正文不提 Pi」的评估对这篇有误。
- 2026-12-15 评估：收 Lizard 博客的 Pi 指南与云沙箱实测（社区，厂商博客，文中有实际命令与输出）；不收 dvnc.dev 的 Pi 评测（带联盟链接的多主题 SEO 站）、betterclaw.io 的安装指南（SEO 搭建指南）、developersdigest.tech 的 pi Deep Dive（2026-08-23，二手整理）。Reddit r/PiCodingAgent 与 Hacker News 上关于 Pi 1.9.1 启动时展示 Radius 全屏介绍页的讨论、GitHub issue #13002 是用户反应，不是独立资料；相关产品变化已记在版本说明。检索未发现 2026-12-02 之后专门报道 Pi 或 Radius 的科技媒体文章。
- 2026-12-02 评估后不收：CSDN「Pi 深度解析」（aicoding.csdn.net，README 转述，无实测）、agentic-ai.readthedocs.io 的 Pi 词条（二手整理）、Real Python 的 Pi 词条（Cloudflare 拦截，参考词条）、dev.to andrew-ooo 评测（404）、gradually.ai（SEO 站）。arXiv 2604.25850、2605.13357 是通用 harness engineering 论文，正文不提 Pi，留给 industry 评估。
- 主流科技媒体（The New Stack、The Register、heise、InfoQ）2026-12-01 没有检索到专门报道；eWeek 2026-05-01 一篇是对 Armin 博客的转述，不收。2026-12-15 晚补查：The Register 2026-10-02「Pi coding agent pulls a 180 and adds MCP support」是专门报道，但内容为官方 1.0 公告与博客的复述，无采访或实测，不收；2026-12-07 的标准组织报道只顺带提到 Pi。CyberQ 2026-10-02 的 Pi 1.0 报道亦为公告介绍，未收。
- 2026-12-15 晚评估不收：Sulat 2026-10-01 的 Pi 1.0 简讯（官方公告摘要）；Northlight 2026-12-11「Pi 1.9.1 opens with a full-screen ad for its paid tier」（AI agent 与人工 curator 整理的 feed，内容是 1.9.1 版本说明、Reddit/HN/GitHub issue 反应的综合，用户反应此前已判定不作独立资料）；developersdigest.tech 的 Hands-On With Pi（2026-08-23，此前已按二手整理拒收）；dev.to Theoklitos Bampouris 的自我扩展会话记录（2026-04，Pi 0.x 时期，偏感想）；VerveCode 的扩展与 X Premium 设置指南（2026-11-07，偏操作步骤，部分转述其他文章）；腾讯云开发者社区「到底什么样的人，值得花时间学 Pi」（职业建议式列文）；Vancine 的 8 个中国模型基准页（SPA 无正文、无作者与日期，厂商推广）；Emergent.FM、bulletinofindia、toolsnetwork、guthlabs、piagent.fyi 等聚合/摘要站。Sulat 2026-12-11 的 psh 实测写的是 Earendil 另一项目 psh（只提到 Pi 的 bash 启动方式与未来 pi-env），主体不是 Pi，未收；如需归 industry 社区资料可再评估。
- 有实测或一手内容的来源：heyuan110.com（Bruce）、glukhov.org、flaviocopes.com（站点给每篇文章提供 `.md` 版，地址把末尾的 `/` 换成 `.md`，可直接存档）、Composio 博客、Databricks 博客；播客 Syntax #976、The Weekly Dev's Brew #19 有文字稿，AI Engineer 演讲页有文字稿下载。
- 未收、可再评估：redreamality.com 的 Pi 1.0 Codemode 分析（无实测）、agenticcontrolplane.com 的 pi-acp 文章（厂商推广）、Towards AI 两篇（会员墙）、oh-my-pi 社区分支。
- 检索结果中的 SEO 横评站、AI 生成的榜单与「解读」不收：eesel.ai、standardcompute.com、explainx.ai、vibecodinghub.org、9to6ai.com、tokenstead.ai、dynamicbusiness.com、ailinklab.com、vdf.ai、aibacon.net、aicoder.com、ai-tldr.dev、agent-wars.com、agmazon.com、implicator.ai、alphasignal.ai、rywalker.com、zenml.io（LLMOps 数据库的二手摘要）等；它们给出的 star 数、HN 分数互相矛盾。

## 已知问题

- Earendil 博客是信件体，抽取结果开头有标题与 Date、From、To、Subject 四行信头，删去；署名在 From 行（Earendil、Earendil Engineering、Earendil Product 等），写进 `author`。
- Earendil 文章里的终端回放（`figure.asciicast` 的 `data-asciicast`、`figure.pi-replay` 的 `data-pi-replay`）是脚本渲染的，抽取前用 BeautifulSoup 在其前面插入指向回放 JSON 的占位行；视频（`.mp4`）改为 `[视频：…](地址)`。
- 2026-12-01 第一批收集后段，`earendil.com` 对 curl 与 Python 都返回 TLS 握手中断（`unexpected eof while reading`），页面此前已下载完；`/static/` 下两张图片（pi-autoresearch-and-databricks 的 shopify-autoresearch.png、what-is-a-harness 的 royal-robbins…png）没下载到，保留原地址。疑为短时间请求过多，下次抓取时控制频率。2026-12-02 再试仍然握手中断（列表页 `earendil.com/posts/` 偶尔能取到），`/static/` 下的文件改从 Wayback 取（`/web/<时间戳>im_/<地址>`）。
- `localize_images.py` 对已有本地图片（`images/…`）的 `original.md` 重跑会报 `unknown url type`：补单张图片时直接下载，确认文件有效后再改链接，两步用 `&&` 串起来，避免下载失败时链接已被改掉。
- Earendil RFC 页面抽取后，开头有状态与标签导航、Authors/Created/Updated 元信息，标题后有 `[#](#…)` 锚点符号，页尾有重复目录，都删去。
- Mario Zechner 博客文章开头有「Table of contents」目录（锚点 `#toc_N`），删去；图片相对 `media/`，基准地址是文章地址。
- Syntax 文字稿页：取 `/show/976/<slug>/transcript`，删去主持人与嘉宾头像、Show Notes/Transcript 切换和页尾分享按钮。
- AI Engineer 演讲页的文字稿在 `ai.engineer/api/data/transcript?slug=<slug>&format=json`（`startMs` + `text` 的数组）；页面上站方生成的要点摘要不收。
- pi.dev 首页的演示视频由脚本加载，静态 HTML 只有「Pi - …」标题和页首一组视频说明，标题改为占位行。
- `/usr/bin/grep -r` 跨 `industry/` 批量改 `original.md` 时只针对本轮新建的目录，2026-12-01 一个清理脚本的通配误改了 DeepSeek 批次的两篇，已用 `git checkout` 恢复。
- Earendil 博客列表页 `earendil.com/posts/` 的静态 HTML 只有导航，文章列表由脚本渲染；查新文章用 RSS/Atom（`/posts/feed.rss`、`/posts/feed.atom`，含最近 10 篇及发布时间）。2026-12-15 的 Radius 即从 feed 发现。
- 仓库文档的相对链接在 2026-12 后大量改回相对路径；更新 `original.md` 时按文件所在目录补成 GitHub 绝对地址（目录链接用 `tree/main/…`，文件用 `blob/main/…`），README 的链接以仓库根目录为基准。
- Flavio Copes 的 `.md` 版（2026-12-15 取文时）开头新增了 `# 标题`、`Author: … | Published: … | Updated: …` 元信息行和 `<video>` HTML，取文时删去标题与元信息行、视频改为占位行；图片地址带 `?v=` 缓存参数，重新下载后用 `shrink_images.py` 压缩。
- Lizard 博客页 `extract.py` 的 `auto` 选择会因找不到 `article` 报错，用 `main` 选择器抽取后截去页面首尾的导航、分享组件和页尾 CTA（FAQ 保留）。
- 2026-12-15 第五批补查经验：只按英文词检索会漏掉发布已有一段时间的社区长文；本批通过多渠道补搜找回 2026-08 至 2026-11 的 5 篇个人博客/中文实测。以后补查时同时搜英文、繁体中文与站内个人博客；Notebook.link 一类厂商集成的细节在其官方博客，正文从博客获取、产品页本身不收。
- 2026-12-15 第五批页面处理：CyberQ 文章页首尾各出现一次同一张作者头像，正文第一张配图在页首和正文各出现一次（页首为特色图），都只保留一份；Kanaries 文档页的 `extract.py` 输出夹带“热门文章”导航与页尾推荐列表，按标题位置截去；Notebook.link 的三段内嵌 `<video>` 在抽取结果里为空链接，需按原页面顺序改成 `[视频：…]` 占位行并补全绝对地址；kcearns.tech 页面提供 `.md` 版，收录 HTML 正文并把 `.md` 地址放进 `altUrls`。

## 命名约定

- 仓库文档：`YYYY-MM-DD-doc-<文件名>`，日期取该文件最后一次提交；README 用 `repo-readme`。
- 版本说明：`YYYY-MM-DD-release-v1-0-0`，日期取 Release 发布时间（UTC）。
- 版本说明按小版本系列一篇（用户 2026-12-02 要求收 1.x 版本说明，按此处理）：x.y.0 与其补丁版合为一篇，slug 写成 `release-v1-5-0-to-v1-5-2`；补丁版说明也常有 New Features 和 Breaking Changes（1.5.1 约 3 万字符），不能当纯修复略过。`original.md` 里每个版本一节 `### v1.5.1（2026-11-09）`，节内原有的 `###` 降为 `####`，节首注明该版本的 Release 地址；`date` 取第一个版本，`updatedAt` 写「v1.5.2（2026-11-10）」，其余版本的 Release 地址与 pi.dev/changelog 地址都放 `altUrls`。已单独成篇的 x.y.0（如 1.0.0）不再并入，其补丁版另成一篇。
- Earendil 博客：沿用文章地址的 slug（`pi-1-0` 用 `pi-1-0-announcement`，`pi-autoresearch-and-databricks` 按标题用 `pi-minimal-performant`）；RFC 用 `rfc-pi-<主题>`。
- 作者博客加 `mz-` 前缀，Armin 博客加 `armin-` 前缀；播客与演讲用节目名开头（`syntax-976-…`、`wordman-…`、`aie-…`）。
