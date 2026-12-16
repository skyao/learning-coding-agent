---
name: collect-claude-code
description: 收集 Claude Code（Anthropic）的资料时使用：Claude Code 的官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 Claude Code 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 Claude Code 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/claude-code/`（2026-12-01 建立） |
| 最后收集日期 | 2026-12-16（第一批 2026-12-02、增量第二批 2026-12-14、补充第三批 2026-12-15、补文档第四批 2026-12-15、补文档第五批 2026-12-16，见下面「收集进度」） |

## 背景

2026-12-02 首轮收集时按官方资料核实：

- Anthropic 的编程智能体。CLI 发布在 npm（`@anthropic-ai/claude-code`），收集时最新版本 2.1.335（2026-12-02）。2025-02-24 随 Claude 3.7 Sonnet 以研究预览发布；1.0.0（2025-05-22）随 Claude 4 正式发布（GA）；2.0.0（2025-09-29）推出原生 VS Code 扩展，Claude Code SDK 改名为 Claude Agent SDK。
- 形态：终端 CLI、IDE 扩展、桌面应用、Web 与云端会话（claude.ai/code，2025-10-20 研究预览，后来改称 cloud sessions 并正式发布）、Slack、Chrome；Agent SDK（Python/TypeScript）；self-hosted environments（2026-08）。
- 2025-12-03 Anthropic 宣布收购 Bun，同时披露 Claude Code 年化营收达到 10 亿美元。
- 用户日常使用；2026-12-02 用户确认没有可以迁入的实测材料。

## 收录范围

- 收：Claude Code 的发布与更新公告、官方文档、Anthropic 工程博客中讲 Claude Code 或 agent harness 设计的文章、专门写 Claude Code 的报道与实测。
- 更新日志（`CHANGELOG.md`、文档站 changelog 页）不收、不翻译、不分析（用户 2026-12-16 决定，取代 2026-12-02 的整篇一页做法；已收的 `2026-12-02-changelog` 已移除）。`claude.com/changelog/<slug>` 中单独成篇的产品更新仍按普通官方资料收集。
- Claude Agent SDK：讲它作为 Claude Code 内核、或基于它构建编程智能体的资料收；只讲通用 agent 开发的不收。
- Claude 模型发布：按 tracking.md 的模型原则，只收明确说明与 Claude Code 相关的部分。
- 其他 Anthropic 产品（Claude Cowork、Claude Duet 等）不收；Claude Duet 在 learning-personal-agent 中跟踪。
- 法律文档按 tracking.md 不收。

## 官方渠道

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 官方文档 | `code.claude.com/docs/en/<页面>`（旧地址 `docs.anthropic.com/en/docs/claude-code` 重定向到这里） | 230 页（2026-12-16），索引在 `code.claude.com/docs/llms.txt` | 页面地址加 `.md` 直接取 Markdown；2026-12-14 取到的 `.md` 开头多了一段给 agent 的 YAML frontmatter（search API 说明），连同「Documentation Index」引用块一起删去，唯一的一级标题降为普通文本；图片链接里的 `\&` 先换成 `&` 再下载 |
| 更新日志 | `github.com/anthropics/claude-code` 的 `CHANGELOG.md`；文档站 `/docs/en/changelog` 由它生成 | 逐版更新日志 | **不收**（2026-12-16 决定；不翻译、不分析）；不要抓取或更新 |
| 开发者博客 | `claude.dev/blog/<slug>` | 工程实践：代码评审与审批、harness 设计、验证、云会话、多智能体 | 页面提供同名的 `<slug>.md`（页内「Copy markdown」），直接下载；`.md` 开头是 `Author/Published/URL` 列表和一条 `---`，删去；一级标题降为普通文本；部分文章的图表在 `.md` 里以斜体「*Figure: …*」文字说明代替图片，照录，不收图 |
| 产品更新 | `claude.com/changelog/<slug>`；按产品筛选 `?product=claude-code` | 功能发布、管理控制、版本与计划要求 | 直接下载网页后 `extract.py`；正文很短，删去页首的 Product/Feature/Surface/Department/Account type 标签、Related links/Share 和页尾「Earlier updates」列表。页面不署名，`author` 写「未署名」。列表首屏 20 条，没有可用的分页参数；`claude.com/changelog/rss.xml` 返回最近约 49 条的标题和链接，但 `pubDate` 是入库/更新时间，不是页面显示的发布日期，日期仍以页面为准；更早的条目从 `claude.com/sitemap.xml` 或站内链接找 |
| 工程博客 | `anthropic.com/engineering/<slug>`；部分文章移到 `/research/` | harness、上下文工程、权限与沙箱 | 列表页的 slug 在 Next.js 内嵌数据里（`slug…current`），`anthropic.com/sitemap.xml` 不含 engineering；直接下载后 `extract.py` |
| 新闻 | `anthropic.com/news/<slug>` | 发布公告 | sitemap 可列出；直接下载后 `extract.py` |
| 产品文章 | `claude.com/resources/articles/<slug>`（旧的 `claude.com/blog/<slug>` 并入这里） | 功能发布、用法指南、客户案例 | `claude.com/sitemap.xml` 中英文文章约 300 篇，2026-12-02 与 Claude Code 相关的 65 篇；`claude.com/resources/articles/rss.xml` 返回最近 50 篇的标题、链接与 `pubDate`（2026-12-16 确认可用），用于增量检查；更早文章从 `claude.com/sitemap.xml` 找；直接下载后 `extract.py` |
| Code with Claude 大会 | `claude.com/code-with-claude/session/<slug>` | 约 20 场 Claude Code 相关演讲 | 尚未评估有无文字稿 |

## 收集进度

2026-12-16 按用户决定移除更新日志 1 篇（`2026-12-02-changelog`），此后不收集、不翻译、不分析更新日志；下文早期批次中关于更新日志的数量与更新记录仅作历史保留。

第一批（2026-12-02）收 51 篇（原 52 篇，含已移除的更新日志）：

- 文档 22 页：overview、how-claude-code-works、features-overview、context-window、memory、sessions、best-practices、large-codebases、sub-agents、agent-teams、hooks-guide、skills、mcp、plugins/overview、permissions、permission-modes、sandboxing、checkpointing、tools-reference、claude-code-on-the-web、agent-sdk/overview、agent-sdk/agent-loop。
- 工程博客 10 篇：auto mode、sandboxing（Beyond permission prompts）、How we contain Claude、Effective context engineering、Effective harnesses for long-running agents、Harness design for long-running apps、Writing tools for agents、Agent Skills、Claude Code 质量问题复盘（2026-04-23）、C 编译器（agent teams）。
- claude.com 文章 13 篇：Web 版、plugins、subagents 用法、routines、dynamic workflows、agent view、auto mode 成为默认、mods、Slack、桌面版重设计、self-hosted environments、How Anthropic teams use Claude Code、Building agents with the Claude Agent SDK。
- 新闻 6 篇：Claude 3.7 Sonnet and Claude Code、Introducing Claude 4（Claude Code GA）、Enabling Claude Code to work more autonomously、收购 Bun、Team/Enterprise 管理控制、Claude Code Security。

判定为重复：`anthropic.com/engineering/claude-code-best-practices` 重定向到文档 best-practices；`anthropic.com/engineering/building-agents-with-the-claude-agent-sdk` 重定向到 claude.com 同名文章；claude.com 的「Beyond permission prompts」（标 2025-10-08）与工程博客 sandboxing 是同一篇的两个版本，只收工程博客版。地址都记在对应页面的 `altUrls`。

第二批（2026-12-14，增量）新收 11 篇、更新更新日志 1 篇（更新日志已于 2026-12-16 移除）：

- claude.dev 开发者博客 2 篇（2026-12-14 新发现的渠道）：Our PRs doubled every 45 days（12-08，Mohamed Hegazy，代码评审与 Claude Approvals）、Unhobbling agent harnesses（12-08，Lance Martin，harness 反模式与 harness-audit/prompt-audit）。
- claude.com 文章 1 篇：Understanding the business value of Claude Code（12-03，IDC 委托的研究，四家企业的 SDLC 数据）。
- claude.com changelog 4 篇：从终端添加 connector（12-03）、VS Code 的 New Look（12-07）、管理员锁定 effort 级别（12-08）、VS Code 读取终端与打开标签页（12-13）。
- 文档 1 页：eval-builder（12-14 收，12-02 的索引里还没有这一页；用历史 PR 回放测试 `/code-review`，公开 beta，要求 2.1.346）。
- 研究 1 篇：Can coding agents accelerate social science?（12-07，给 400 名社会科学研究者随机提供 Claude Code 的对照试验）。
- 社区 2 篇：DevelopersIO 对 2.1.340 的实测（12-09，accept edits 模式 `mv` 的确认与 `lockedEffortLevel`）、Erik van de Blaak 的每周 Claude Code 汇总（12-11，2.1.339–2.1.345 的变化、文档与 changelog 不一致之处、Windows 行为）。
- 更新日志：覆盖 `original.md` 到 2.1.346（12-11），`date`、`updatedAt`、`collectedAt` 一并更新；目录名仍是 `2026-12-02-changelog`，不随日期改名。

第二批没收的：claude.com/changelog 的 status page uptime 条目（运维计量方式，不是产品功能）；「Also shipped this week: December 7–11」（多产品周报，Claude Code 部分与 changelog 重复）；AI Tracker、sysnote、darkfactory、AI Gazette、claude-news.today、aftergradient、aiparabellum 等聚合站或疑似 AI 生成的内容；Sulat 对 harness 指南的七模型复现（有实验数据，但页面不署名作者，无法确认来源）；The New Stack 的 harness 报道（正文被站点拒绝直接下载，且主要是官方文章的转述）。

第三批（2026-12-15，补充）新收 24 篇、更新更新日志 1 篇（更新日志已于 2026-12-16 移除）：

- claude.dev 开发者博客 4 篇：A practical guide to shipping with Claude Code（11-24，Addy Osmani，`/ship`、`/steward`、REVIEW.md 与工作流偏好）、How the Claude Code team thinks about verification（11-16，E2E/属性/差分测试与验证机制）、How the Claude Code team does code review（10-15，按风险分层的评审流程与人工保留环节）、Claude Code in the cloud（10-06，云会话原理、七种工作流与 GitHub 连接）。
- claude.com 文章 5 篇：Introducing Claude Ship（11-23，Code Review、PR Steward、Claude Approvals 与 `/ship`）、The enterprise guide to securing coding agents（11-23，安全风险与治理指南）、Claude Opus 5.5 coding sessions（09-24，Claude Code 使用趋势与缓存成本）、Claude Code 支持 artifacts（06-18）、How Claude Code works in large codebases（05-14，大代码库部署模式）。
- 官方页/新闻 3 篇：The Making of Claude Code（anthropic.com 交互式专题，2026-10-10 更新；从内嵌数据还原 7 章访谈、图片和视频链接）、Apple 的 Xcode 26.3 集成 Claude Agent SDK（02-03）、Agent Skills 捐赠给 AAIF（Agentic AI Foundation，10-22）。
- claude.com changelog 7 篇：本地 `/code-review` 遵循 REVIEW.md（11-30）、云端会话可用本地工具（11-30）、Team/Enterprise 的 computer use（12-04）、Projects 在 Team/Enterprise beta（11-30）、MCP 服务器分发 skills（11-24）、云平台上的 Code Mode（11-23）、Claude Security 插件分诊（11-24）。
- 社区 5 篇：Max Nardit 对 REVIEW.md 读取来源的代码阅读与实测（12-01）、Upstash 对 Ponytail 技能 480 个会话的复现（12-14）、Xinya Du 的 task framing 对照研究（855 次会话，11 月，12-02 更新）、Jakob Christensen 的模型与 effort 320 次运行（12-08，12-11 更新）、Kortress 对 Claude Ship 文档的主机覆盖与未人工审查设置分析（11-25）。
- 更新日志：覆盖 `original.md` 到 2.1.347（12-14），标题、`date`、`updatedAt`、`collectedAt` 与 dateNote 一并更新；目录名仍是 `2026-12-02-changelog`。

第三批没收的：新检索到的 `plugins-api-is-generally-available`（Enterprise 插件管理 API，页面不提 Claude Code）、`auto-model-router-beta` 与 claude.com 文章 `auto-model-router`（Claude Enterprise 统一体验的模型路由，非 Claude Code）、`dont-let-infrastructure-slow-down-your-agent-build`（Claude Platform 的 agent 基础设施，非 Claude Code）；`tags-on-chats-and-sessions-beta`（跨 chat / Claude Code session / Cowork 的 Enterprise 费用标签）、`mcp-elicitation`、`background-mcp-tasks`、`charts-in-claude-code`（easel 内置 mod 画终端图表）、`enterprise-admin-console-adds-products`、`github-org-link-limits` 属小型或跨产品更新，本轮未收；`status-page-uptime-from-requests`（运维计量）与 `also-shipped-december-7-2026`（多产品周报）不收。claude.com 文章 `steering-claude-code-skills-hooks-rules-subagents-and-more` 与已收的 docs/features-overview、memory、skills 等页重复，不收。claude.dev 其余 4 篇未收：`chaos-loop-claude-docs-launch`（Claude Docs 服务可靠性，Claude Code 只是协调工具）、`safely-scaling-multi-agent-teams-with-fable-5-2`（1000 个 agent 证明费马大定理，正文不提 Claude Code）、`which-claude-model-should-you-build-with`（主要是模型选择与价格，按模型收录原则未收，留给用户判断）、`building-effective-agent-automations`（Claude Managed Agents 自动化，Claude Code 只是配置命令）。Anthropic Institute 的 `scaling-agents`（12-15，Anthropic 内部 agent 团队规模与 team scaling factor，正文不提 Claude Code，可考虑放 industry）与 `research/multi-agent-governance`（12-09）未收。

第四批（2026-12-15，补官方文档与社区）先检查增量：claude.dev 无新文章，claude.com/changelog 的 Claude Code 条目第三批已评估完；本轮补官方文档 backlog 与检索到的社区实测，新收 53 篇（官方文档 50、社区 3）：

- 官方文档 50 页，均为 `2026-12-15-doc-*`，`translation: 待翻译`：
  - hooks 与扩展机制 2 页：hooks（参考页）、plugins/mods/overview。
  - Agent SDK 21 页：claude-code-features、configuration、sessions、permissions、hooks、custom-tools、mcp、subagents、modifying-system-prompts、skills、plugins、tool-search、streaming-output、structured-outputs、user-input、file-checkpointing、cost-tracking、hosting、secure-deployment、observability、migration-guide。
  - Code Review、Claude Ship 与 Approvals 9 页：code-review、code-review-customize、code-review-local、ultrareview、pr-steward、approvals、approvals-classifiers、claude-ship、ship-command。
  - 并行、会话与定时任务 9 页：agents、cross-session-messaging、workflows、worktrees、routines、scheduled-tasks、goal、channels、agent-view。
  - 功能、模型与配置 9 页：code-mode、advisor、model-config、settings、prompt-caching、costs、data-usage、cloud-environments、self-hosted-environments。
- 社区 3 篇（中文，`translation: 不需要`）：JustMao 在 Hono 仓库上对 `/eval-builder` 的实测（12-15，约 70 条线索筛出 11 个 bug PR，66 次审查抓到 10 个，$25.45）、AgentsRoom 在 2.1.341 与 2.1.346 上对计划模式 Explore/Plan 代理的单次对照实测（12-14，两个版本都未启动代理）、AgentsRoom 对 Caveman 技能同一次代码审查的两次运行（12-12，回答短 39% 但会话贵 10%）。

第四批没收的：`wokey.ai` 的 Claude Code 缓存命中率周报（网关厂商数据，页面不署名作者，数字随周更新）；`chunduai.com` 对 2.1.339–2.1.341 的三项实测（此前已判为版本汇总类站点，页面不署名作者）；`agentsroom.dev` 的 Code Mode 实测（11-24，第三批已收 Code Mode 文档与文章）；`agents-report.net` 的 MiniMax 多框架 Token 对比（跨产品，留待 industry）；`jxxy.net` 的 Code Mode 视频中译整理、`devs.you`/`suptoken.ai` 等模型或版本评论、`diffsnack.dev`/`havoptic.com`/`aftergradient.com`/`latest.md` 等版本更新聚合站。

第五批（2026-12-16，增量检查与补官方文档）新收 20 篇（官方文档 18、产品更新 2）；18 篇文档 `translation: 待翻译`，2 篇产品更新已由翻译会话完成翻译（`translation: 已翻译`）：

- 官方文档 18 页，均为 `2026-12-16-doc-*`：
  - 运行、安全与沙箱 5 页：headless（`claude -p` 与 Agent SDK 编程调用、bare 模式）、security、auto-mode-config、sandbox-environments、computer-use（CLI 端）。
  - 协作与形态 4 页：github-actions、gitlab-ci-cd、remote-control、artifacts。
  - 插件与 mods 5 页：plugins/create、plugins/components、plugins/security、plugins/mods/api、plugins/mods/events。
  - Agent SDK 与管理控制 4 页：agent-sdk/session-storage、agent-sdk/todo-tracking、managed-mcp、server-managed-settings。
- claude.com changelog 2 篇（12-15，均为 beta）：voice-conversations-in-claude-code（Web 与桌面版语音对话，Pro/Max/Ultra/Team）、mcp-event-subscriptions（订阅 MCP 服务器事件，`CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`，v2.1.345+，Pro/Max/Ultra）。
- 第五批没收的：`buddy-is-now-available-in-claude-code`（限时 `/buddy` 互动功能）；`claude-profiles-on-max-plans`、`ssh-sessions-in-claude-desktop-are-generally-available` 等不属 Claude Code 或为其他产品；`claude.com/resources/articles/rss.xml` 最近条目中 `async-tools`、`how-anthropics-engineers-turn-ideas-into-ai-agents` 等只顺带提到 Claude Code，不按 Claude Code 收录；通用网页搜索本轮未返回结果，未收新的媒体/社区资料。`claude.dev` 无 12-08 之后的新文章。claude.com 文章 RSS 已恢复可用（2026-12-16 核对，返回最近 50 篇）。

以后待收：

1. claude.com/changelog 在 2026-11-13 及更早的 Claude Code 单篇更新条目（sitemap 中 `/changelog/claude-code-*` 约 30 条），与 GitHub 版本更新日志重复度较高，按分析需要再评估；2026-11-14 至 12-04 的条目第三批已逐条评估（收 7 篇，其余见第三批）。GitHub `CHANGELOG.md` 本身的更新日志不收集。
2. 文档新增的 `sandbox-admin-config`、`sandbox-reference`、`sandbox-setup`、`sandbox-troubleshooting` 是从 sandboxing 页拆出的，内容重复；`vs-code-guide`、`vs-code-settings`、`vs-code-troubleshooting` 属 IDE 配置与排错页，默认不收。
3. 文档剩余页按清单继续评估：plugins 其余约 19 页（dependencies、marketplaces、publish、org、mods create/interface/events 剩余等）；agent-sdk 剩余约 10 页（quickstart、troubleshooting、examples、streaming-vs-single-mode、typescript/python 参考、typescript-v2-preview 等）；集成与形态页（desktop、mobile、chrome、claude-projects、claude-security、security-guidance 等）；配置与安全页（fast-mode、settings-reference、managed-settings、third-party-integrations、cloud-environments/self-hosted-environments 其余子页等）；命令与参考页（commands、cli-reference、env-vars 等）。
4. 工程博客第一批没收的：advanced-tool-use、code-execution-with-mcp（正文不提 Claude Code）、infrastructure-noise（agent 编码评测的基础设施噪声，可考虑放 industry）、components-of-agent-memory、redesigning-source-control（只顺带提到 Claude Code），按分析需要再评估。
5. claude.com 其余约 50 篇相关文章（用法指南、客户案例、黑客松）：客户案例与获奖名单默认不收；`steering-claude-code-skills-hooks-rules-subagents-and-more` 第三批判定为与文档重复、不收；`how-claude-code-works-in-large-codebases`、`enterprise-guide-to-securing-coding-agents`、`claude-opus-5-5-built-for-coding-sessions-that-use-more-context` 与 `artifacts-in-claude-code` 第三批已收，其余讲机制的再评估。
6. Code with Claude 演讲：查文字稿，有文字稿才收。
7. 媒体、社区继续检索；跨产品横评（industry）待单独一轮处理。

## 媒体与社区检索

- 英文检索词：`Claude Code`、`Claude Code review`、`Claude Code hooks`、`Claude Agent SDK`
- 中文检索词：`Claude Code 实测`、`Claude Code 使用`
- 2026-12-14 检索评估（第二批）：收 DevelopersIO（`dev.classmethod.jp`，Claude Code 版本更新与实机验证）和 Erik van de Blaak 的每周 Claude Code 汇总（`vandeblaak.com/blog/`，英文版加 `?lang=en`，作者在 Windows 上自用 2.1.341，会核对文档与 changelog 的不一致）。他的前一版英文周报有 `?lang=en` 时正文完整。
- 2026-12-14 评估后不收：AI Tracker（`ai-tracker.rootstudio.io`）、sysnote.net、darkfactory.dev、AI Gazette（`ravilution.ai`）、claude-news.today、aftergradient.com、aiparabellum.com、claude-media.com、claudenews.com.br 等版本更新汇总，多为模板化或疑似 AI 生成，且与 GitHub 更新日志重复；Sulat 的七模型复现（`news.sulat.com`，有实验数据，但页面无作者署名）；52nlp 对 claude.dev 文章的全文翻译（与原文重复）。
- 2026-12-15 检索评估（第三批）：收 Max Nardit 对 REVIEW.md 读取规则的代码阅读与实测（`max.nardit.com`，12-01）、Upstash 对 Ponytail 技能的 480 次会话复现（`upstash.com/blog`，12-14，作者为 Upstash 工程师，测试独立于原技能作者）、Xinya Du 的 task framing 研究（`xinyadu.github.io`，2026-11，12-02 更新）、Jakob Christensen 的模型与 effort 实测（`jakobchristensen.com`，12-08，12-11 更新）、Kortress 对 Claude Ship 文档的分析（`kortress.com`，11-25，作者 Ko Jung-beom，声明未在真实仓库启用）。
- 2026-12-15 检索评估（第四批）：收 JustMao 在 Hono 仓库对 `/eval-builder` 的实测（`justmao.com/posts/`，12-15，繁体中文，有作者页和 GitHub 账号）、AgentsRoom 对计划模式改动的对照实测（`agentsroom.dev/zh/blog/`，12-14）与 Caveman 技能测试（12-12）。AgentsRoom 是并行运行多个代理 CLI 的产品，文章是该团队自家博客的实测；收录说明已注明发布方与产品的关系，只收有对照数据的篇目，文中产品介绍与下载入口删去。
- 2026-12-15 评估后不收：The Verge 的 Claude Ship 报道（11-23，主要复述官方公告）；InfoQ 的 Claude Ship 报道（11-28，站点返回人机验证页，未绕过）；dev.to 等平台的大量版本更新摘要、单次小样本评测和推广自家技能的文章（如 2.1.347 更新摘要、/code-review 层级小实验、审查技能自测）；Latest.md、Prompt Goblins、Releasebot、World Needs AI、AI Agent News、AlphaSignal 等聚合站或 AI 生成摘要；`news.promptgoblins.ai`、`latest.md`、`labmemo.com`、`jxxy.net`、`chunduai.com` 等版本汇总；`occocy.com`、`chasingnext.com`、`ai24updates.com`、`buttondown.com/jpazminob` 等低可信汇总页。跨产品评测（`agenticlab.sunilprakash.com`、`testmuai.com`、`paretocybernetics.com` 等）留待 industry。
- 第四批补充：`wokey.ai/claude-code-cache`（网关厂商的缓存命中率周报，页面不署名作者、数字随周更新）不收；`agents-report.net` 的 MiniMax 八框架 Token 对比属跨产品，留待 industry；`jxxy.net` 是对 YouTube 视频的中译整理，不收。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

- 文档页不标发布日期，`date` 取收集日期；响应头的 `last-modified` 是站点部署时间，不能用。
- 文档 `.md` 中的站内链接指向 `.md` 地址，照原样保留。
- 文档 `.md` 里的图表是 `mintcdn.com` 的 SVG/PNG，图片地址带 `\&`，先换成 `&` 再用 `localize_images.py`；`<video …/>` 标签（2026-12-15 在 `plugins/mods/overview` 遇到）改为 `[视频：说明](地址)` 占位行。
- anthropic.com 页面抽取后，开头有「### 01…」目录行、头图、Published/Team/Category/Topics 定义列表和「Related articles … [View more]」，删到 `[View more]` 为止（没有时删到 Topics 列表末尾）；标题里粗体拆开的地方会丢空格（`auto mode:a`），要补上。作者在文末 Acknowledgments 的「Written by」。
- anthropic.com 的 YouTube 视频抽取后是「Video thumbnail」图片，缩略图 URL 里有视频 ID（`vi%2F<ID>`），改为 `[视频：…](https://www.youtube.com/watch?v=<ID>)`；`<video>` 的 mp4 在 `assets.claude.com`。
- claude.com 文章抽取后，开头有 Category、Product、Date、Reading time、Share 列表，删到 `- Share`；页尾从 `## Related articles` 起删去。YouTube 嵌入是 iframe，抽取结果里没有，要用脚本从 HTML 找出后补占位行。文章不署名。链接文字里常带「(opens in new tab)」，去掉。
- claude.com/changelog 页面正文很短，没有一级标题；日期只在页面顶部和列表里（`Dec 13, 2026`），`extract.py` 不抽日期，`date` 从页面读。页尾的「Earlier updates」是其他条目，删掉。
- claude.dev 的 `.md` 版把图表换成斜体「*Figure: …*」文字说明，没有图片；需要图时只能从网页版取。博客没有 RSS（`/blog/rss.xml` 返回 404），列表页只显示最近的若干篇。
- anthropic.com 研究页的 Acknowledgments 里，作者名是从 `/search?author=…` 链接来的，抽取后带 `\*→`；作者已写在 frontmatter，这里改成纯文本姓名，去掉搜索链接。
- Claude 4 公告里有一张约 10 MB 的 GIF，改为链接行。
- anthropic.com 的交互式专题页（2026-12-15 处理 `features/making-of-claude-code`）正文不在 HTML，而在 `self.__next_f` 内嵌数据里的 `featureClaudeCodeHistory`（`chapters` 数组，块类型有 `block`、`historyPhotoBlock`、`historySlackBlock`、`historyVideoBlock`）；`historyPhotoBlock` 的 `photoLinkText` 是句子中的行内文字，要拼回原句，图片和说明排到所在段落后。发布日期可从 `anthropic.com/sitemap.xml` 的 `lastmod` 取（页面本身不标日期）。
- claude.com 文章里的 YouTube 嵌入是 iframe（`youtube-nocookie.com/embed/<id>`），`extract.py` 会漏掉，要在 HTML 中找到后按所在段落补 `[视频：…](https://www.youtube.com/watch?v=<id>)`；`<video>` 的 `.mov`/`.mp4` 在 `assets.claude.com`，改为视频占位链接。

## 命名约定

- 文档页：`YYYY-MM-DD-doc-<页面名>`，子目录用连字符连接（`doc-agent-sdk-agent-loop`、`doc-plugins-overview`）。
- 博客、文章、新闻：取标题关键词，不加前缀；同一主题有文档页和文章时用后缀区分（`auto-mode-engineering`、`sandboxing-engineering`）。
