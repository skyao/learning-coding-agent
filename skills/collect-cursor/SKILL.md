---
name: collect-cursor
description: 收集 Cursor（2026-11-30 起改名 Grok Build）的资料时使用：官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 Cursor 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 Cursor 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/cursor/`（2026-12-01 建立） |
| 最后收集日期 | 2026-12-16（第四批，71 篇；累计 208 篇；更新日志合辑 4 篇已于 2026-12-16 移除） |

首轮按用户 2026-12-13 的决定「精选约 40 篇」：官方博客 26 篇（2026 年为主，含 harness、云 agent、安全、路由、模型等主题）、官方文档 12 页、改名公告 1 篇、媒体 2 篇。

第二批（2026-12-15，46 篇）：官方博客 22 篇（补齐首轮待收的 2023–2025 年与 2026 年关键文章，以及 SDK、云端环境、Design Mode），文档 15 页（Agents Window 的 Origin、worktrees、permissions.json、Extension API、models 与 pricing；Terminal UI 的 features 机制页），`grok.com/news` 9 篇（原 Grok Build 的 CLI、插件市场、Agent Dashboard、/goal、开源、Workflows、Memory、后量子迁移与 SDLC，经 Wayback 抓取）。原另有更新日志合辑 3 篇，已于 2026-12-16 按用户决定移除（更新日志不收集、不翻译、不分析）。

第三批（2026-12-15，50 篇）：官方博客 16 篇（automations、security-agents、Bugbot 两篇、canvas、organizations、browser-visual-editor、jetbrains-acp、ios-mobile-app、self-hosted-cloud-agents、cloud-agent-development-environments、increased-agent-usage、better-models-ambitious-work、cursor-support、Teams 定价与 Cursor Start 印度套餐）、文档 33 页（Terminal UI 的 plan mode、remote control、dashboard、worktrees、hooks、MCP servers、status line、headless/CLI、settings 及其 reference、modes and commands、whats-new、enterprise；Agents Window 的 agent review、plan/debug/design mode、Browser、Canvas、voice chat、plugins 与插件参考、.cursorignore、第三方 hooks、automations、self-hosted machines、cloud environment setup、security review、rollouts、PR 路由审批、evals、SDK Bridge）、社区实测 1 篇（Kingy.ai 对重写版 Agents Window 的切换计时、worktree 恢复与文件选择器测试）。原另有更新日志合辑 1 篇，已于 2026-12-16 按用户决定移除。

第四批（2026-12-16，71 篇）：官方博客 16 篇（Composer 2 发布与技术训练系列：Composer 2、real-time RL、autoinstall；Bugbot Autofix、用法计费更新与 6 月性能更新；multi-agent kernels、warp decode、Mixture-of-Kittens、Git at any scale；Cursor Router；Notion 用 SDK 嵌入编程智能体；Firetiger 加入 Cursor、Cursor 与 SpaceX 模型训练合作；Navan 与 Basis 两篇客户案例，取正文并删去侧栏数据卡片）、文档 55 页（Terminal UI 剩余的主题、快捷键、终端支持、ZDR 视频存储；Agents Window 的窗口、提示、安全、终端与搜索工具；Agent SDK 的概览、构建、部署、Cloud Agents/GitHub/Slack/peer agents 指南及配置、工具、hooks、instructions、subagents、sessions、memory、skills 参考；Cloud Agents 的能力、OIDC 令牌、跨仓库访问、安全概览、基础配置、HTTP secrets、代码中配置、自托管运行位置、computer use、Kubernetes；平台安全概览、网络控制、OAuth 应用、会话管理；企业控制项、自定义角色、IAM、LLM 安全控制、按仓库控制、隐私与数据治理；Origin 的 agents、PR、git、访问策略、设置、CLI、代表用户操作与 Grants API；GitHub、Slack 集成与 Bugbot）。本轮按用户 2026-12-16 要求不再采集 2026 年以前的资料；Grok 4.5/4.6 模型公告与 model card 按模型收录原则未收，客户案例与认证营销资料逐篇判断后只收 Navan、Basis 两篇有可核对产品细节的，详见待收与报告。

## 背景（2026-12-13 按一手资料核实）

- 2026-04-21 宣布与 SpaceXAI 合作训练模型；2026-06-16 SpaceX 宣布以 600 亿美元全股票收购 Anysphere（Reuters 一手报道，2026-12-13 访问返回 401，未入库）；2026-08-14 收购完成，Cursor 官方博客同日发文确认（`2026-08-14-cursor-joins-spacex`）。
- **2026-11-30 改名为 Grok Build**（`grok.com/news/cursor-is-now-grok-build`）：Cursor 成为 Grok Build 桌面应用，原来的 Grok Build TUI 成为配套终端产品、底层换成 Cursor 的 agent harness。TUI 原名是 SpaceXSI 自 2026-05 起的终端编程 agent，两套产品合并。
- 品牌统一后：博客仍在 `cursor.com/blog`（导航已换 Grok 品牌），文档迁到 `docs.grok.com/build`（`cursor.com/docs` 301 跳转），发布页在 `grok.com/news`，更新日志导航指向 `grok.com/product/build/changelog`。文档正文里产品名已统一写成 Grok Build，配置目录仍大量沿用 `.cursor/`。
- 据 Quartz 时间线（2026-12，原站 403、未入库）：OpenAI 曾在 8 月切断 Cursor 的模型供应，12 月 2 日又达成新协议恢复。这条只有二手来源，引用前需找一手公告。
- learning-personal-agent 跟踪的 Grok Bot 经 Cursor 交付；Grok Bot 的资料在那边收，这里只收与 Cursor 编程产品相关的部分。`grok.com` 的品牌新闻只收直接讲 Cursor/Grok Build 产品的。
- 用户日常使用，可以有实测记录（首轮未收到实测材料）。

## 收录范围

- 收：Cursor/Grok Build 的博客（产品、研究、公司类）、文档中描述机制与配置的页面、收购与改名的一手公告、专门写 Cursor 的媒体实测与一手报道。
- 时间范围：不采集 2026 年以前的资料（用户 2026-12-16 要求；已入库的旧页面保留不动，不再补收旧博客、旧公告）。文档按现行页面收集，以收集日期记 `date`。
- 更新日志（`cursor.com/changelog`、`grok.com/product/build/changelog` 及按版本汇总的合辑）不收、不翻译、不分析（用户 2026-12-16 决定，量太大；已收的 4 篇 changelog 合辑已移除）。单独成篇的官方博客发布公告不属此类。
- Cursor 自研模型（Composer 系列，及改名后的 Grok 4.x 相关文章）：随产品发布、讲明在 Cursor 中如何使用的收；只讲模型能力与跑分的不收。
- 官方客户案例（`/blog/topic/customers`）、合规认证（AIUC-1、Gartner MQ）、CFO Council、IDC MarketScape、The Total Economic Impact 类内容：属营销，暂未收，下一轮按「是否有可核对的产品细节」逐篇判断。
- 在 Grok 聊天里直接生成网站/应用的 Build Mode（`grok.com/news/grok-build-mode`、`grok-build-for-everyone`）：属生成应用平台，暂按 tracking.md 不纳入，是否收由用户决定。
- 只讲 SpaceX 或 xAI 资本运作、不涉及 Cursor 产品的报道不收；技术基础设施博客（MoE kernel、warp decode、regex 索引）首轮未收，可作为候选由用户决定。
- 法律文档按 tracking.md 不收。

## 官方渠道

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 博客 | `cursor.com/blog` | 发布、研究、公司 | 直接下载（浏览器 UA）；正文用 `extract.py` 默认选择器即可。`sitemap.xml` 有全部历史文章但**不含最近几篇**，新文章从 `/blog` 首页与 `/blog/topic/{product,research,company,ideas}` 补；`/blog/page/N` 不生效 |
| 更新日志 | `cursor.com/changelog` | 版本更新，每条一个地址 `/changelog/<slug>` | **不收**（2026-12-16 决定；不翻译、不分析）；不要抓取或更新 |
| 文档 | `docs.grok.com/build`（旧 `cursor.com/docs` 301） | 两套产品文档：`/build`（TUI/CLI）与 `/build/agents-window`（桌面端 Agents Window），另有 `/build/agents-window/agent-sdk`、`/build/agents-window/origin`、`/build/features/*` | **页面地址加 `.md` 直接取 Markdown**，最省事；`.md` 开头是一行小节面包屑（`#### Agent`）和唯一一级标题，原页面不标日期。全站文档地址可从 `https://docs.grok.com/llms.txt` 取，筛 `/build` 路径即得 Build 文档清单 |
| 新闻页 | `grok.com/news/<slug>` | 改名、品牌级发布、原 Grok Build 产品公告 | 直接下载可能被 Cloudflare 403，改用 Wayback 快照（响应可能 gzip 压缩，用 `curl --compressed` 或先解压）；`extract.py 'article div.prose'`。抽取前删去脚本渲染的界面演示（`div.not-prose` 中不含 `<pre>` 的块）与文末安装引导；详见已知问题 |
| 论坛 | `forum.cursor.com` | 官方公告与用户反馈 | Discourse：帖子地址加 `.json` 取 `post_stream.posts[0].cooked`；`staff`/`admin` 为真即官方帖，归 `official/`。官方公告帖常是新闻页的摘要版，按重复处理，列入 `altUrls` |

## 媒体与社区检索

- 英文检索词：`Cursor AI editor agent`、`Cursor background agent`、`Cursor SpaceX acquisition`、`Cursor Composer model`、`Grok Build Cursor rebrand`、`Cursor security incident Fireworks`。
- 中文检索词：`Cursor 编辑器 实测`、`Cursor 收购`、`Cursor 改名 Grok Build`。
- 已见可用媒体：TechCrunch（Russell Brandom 的产品报道，有采访与数字）、BleepingComputer（安全事件，技术细节完整）、The Hacker News（安全事件）。
- 付费墙与拦截：Business Insider 正文需订阅；Reuters 返回 401；Bloomberg 付费墙；Quartz 返回 403，Wayback 快照只有 45 KB 的错误页。这些不绕过，改用转载或换来源，仍不可得就不收。
- SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

- **博客页抽取**：`extract.py` 结果要删三样——`[Blog](/blog) / [topic](...)` 导航行、全部作者头像（`![](.../assets/avatars/...)`、`/assets/blog/<作者>.jpg` 或 `avatars.slack-edge.com` 的头像，有时是 `[![](...)](...)` 形式，需先解码再匹配）、日期与阅读时长行。原页署名在标题下方，多名作者的 `meta author` 只有第一作者，要从页面作者行取全名；显示「Cursor Team」或没有作者行时，原文不放作者行，frontmatter 的 `author` 仍填 `Cursor Team`。图片地址是 `/marketing-static/_next/image?url=<URL 编码>` 代理，先 `urllib.parse.unquote` 还原再交给 `localize_images.py`。正文里的图常把浅色、深色两张并排放在同一行，成对下载即可。页面开头的海报/动图可能链接到 `.mp4`（如用 GIF 或 PNG 当海报），应改写为视频占位行，不下载海报。
- **Mux 视频取不到**：`cursor-3`、`projects`、`agent-sdk`、`agent-computer-use`、`self-driving-codebases`、`projects-multiplayer` 及第二批不少博客与更新日志条目的演示视频是 `<figure>` 里的 `background-image: url(https://image.mux.com/<id>/thumbnail...)`，`extract.py` 与 `figures.py` 都不输出。抽取前可把含 Mux URL 的 `<figure>` 替换成段落占位行 `[视频：…](https://stream.mux.com/<id>.m3u8)`；`projects-multiplayer` 等处还有脚本渲染的示意图，抽取后只剩重复标签文字，照录并在收录说明写明。页面开头有些「图片」实际是链接到 `.mp4` 的动图/海报，应改为视频占位行，不下载。
- **grok.com/news 的 Cloudflare 拦截**：2026-12-15 起文章页直接下载返回 403「Just a moment...」验证页（`/news` 列表页仍可访问）。改用 Wayback 快照，按转载处理，`fidelity` 用「转载全文」、填 `reprintUrl` 和 `dateNote`；快照响应可能是 gzip 压缩，需解压或加 `--compressed`。
- **新闻页脚本演示**：`grok.com/news` 正文里的终端/仪表盘/记忆浏览器演示是脚本渲染的 `div.not-prose` 假界面，抽取后剩零散界面文字，抽查前先删；代码块也在 `div.not-prose` 里但含 `<pre>`，不要一起删。文末的 `Install Grok Build.` 等安装引导同为 `div.not-prose`，删去并在收录说明写明。代码块后有时会带一行 `bash` 语言标签，抽取后删去。
- **文档站偶发连接失败**：连续抓取 `docs.grok.com` 的 `.md` 时偶发返回 `curl 000` 或空文件，间隔重试即可。
- **文档 `.md` 中的图示**：部分 `.md` 文本用 `\[Figure: …\]` 文本描述图示/演示，而不是图片 Markdown，抽取后照录，不要当成漏抽；原页面上的视觉演示以网页为准。
- **改名前后名称混用**：同一页面里可能同时出现 Cursor、Grok Build、SpaceXSI（SpaceX Super Intelligence）；原文怎么写就怎么存，摘要里按当时名称写，不改写原文。
- **文档默认态与版本门槛**：`sandbox.json`、权限、subagents 等页大量写「需 Grok Build 3.xx 及以上」，摘要引用时要连版本号一起写，不能只写默认值。
- **论坛 JSON 限流**：连续请求会返回 429（`cloud_60_secs_limit`），隔几秒重试即可。
- **改名前后的文档入口**：`docs.cursor.com` 的旧地址尚未逐一确认是否仍可用；首轮全部以 `docs.grok.com/build` 为准。

## 命名约定

- 博客：`YYYY-MM-DD-<标题关键词>`，如 `2026-04-30-improving-agent-harness`、`2026-09-23-token-efficiency-long-runs`；同一天两篇时用各自不同的关键词，不靠 `-2` 区分。
- 文档：`<收集日期>-doc-<主题>`，如 `2026-12-13-doc-run-modes`、`2026-12-13-doc-sandbox`；文档不标日期，`date` 取收集日期并在 `dateNote` 写明。
- 媒体与公告：`YYYY-MM-DD-<事件关键词>`，如 `2026-11-14-breach-claude-code-extension`。

## 待收（下一轮）

- 更新日志不收集、不翻译、不分析（2026-12-16 决定），不再列入待收。
- 博客：2026 年剩余的客户案例与认证/营销类文章（`salesforce`、`dropbox`、`nvidia`、`box`、`stripe`、`planetscale`、`money-forward`、`amplitude`、`nab`、`paypal`、`faire`、`wayfair`、`coinbase`、`vercel`、`imdex`、`nokia`、`grab`、`aiuc-1`、`cursor-leads-gartner-mq-2026`、`cfo-council`）、Grok 4.5/4.6 模型公告与 model card（按模型收录原则暂未收）、`grok-4-5`/`grok-4-6` 相关；2024–2025 年的旧博客不再补收（用户 2026-12-16 要求）。
- 文档：Terminal UI 已收齐；Agents Window 剩余的 cloud agent 子页（`settings`、`metadata`、`security-network`、`private-connectivity`、`builds`、`self-hosted/integrations`、`self-hosted/my-machines`、`self-hosted/pool`、`self-hosted/worker-reference`、`apps`、`vpn`、`windows`、`mobile`、`api/endpoints`、`api/v0`、`api/webhooks`）、Origin 其余子页与 API（`origin/apps`、`origin/apps/build-app`、`origin/apps/publish`、`origin/clonekit-ci`、`origin/create-repository`、`origin/mirror-github`、`origin/gt-cli`、`origin/cli/reference/*`、`api/origin`、`api/origin/mcp`、`api/origin/mcp/tools` 等）；SDK 其余参考与指南（`reference/access`、`artifacts`、`channels`、`connections`、`evals`、`extensions`、`project-layout`、`schedules`、`limits`、`http-api`、`cli`、`guides/*`、`templates/*`、`troubleshooting`）；安全剩余（`security/api-keys`、`security/trusted-issuers` 及子页、`security/workload-identity`、`vulnerability-remediation`）；企业剩余（`deployment-patterns`、`model-and-integration-management`、`network-configuration`、`opentelemetry-export`、`organization-groups`、`security-hardening`、`organizations`、`teams-vs-enterprise`、`pooled-usage`）；其余集成页、`customizing/aws-bedrock`、`mcp/install-links`、`reference/deeplinks`、`reference/keyboard-shortcuts`、模型页、`guides/*`、`help/*`、`learn/*`、团队/组织 Admin API 页。
- `grok.com/news` 其余 Build 相关：`grok-build-mode`、`grok-build-for-everyone`（消费端生成应用，暂未收，待用户判断）、`idc-marketscape-leader-*`、`total-economic-impact`（分析师营销，未收）、`composer-2-5`（与已收博客重复）、`grok-build-0-1`（模型 API 发布）、`x-subscription`（套餐，含多产品）。
- 媒体：收购完成的一手报道（Reuters/Bloomberg 付费墙或 401）、改名的独立报道（Business Insider 付费墙、9to5Mac 只是复述公告；TheNextWeb 经 Wayback 抓取后内容基本复述公告，未收）、DevOps.com 关于改名的报道、OpenAI 关于 Cursor 模型供应的公告（`openai.com/blog/our-decision-on-cursor-following-its-acquisition-by-spacex`，属另一厂商的官方帖，是否收与放哪个目录需用户决定）。Claroc 报告的 Grok Build 应用默认公开暴露属聊天里的 Build mode（生成应用平台），按 tracking.md 未收，是否收由用户决定。
- 社区：Kingy.ai 的 Agents Window 实测已收；可继续找第三方对 Cursor/Grok Build harness、router、自托管机器的独立实测或源码分析。
