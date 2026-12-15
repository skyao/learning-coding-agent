---
name: collect-deepseek-harness
description: 收集 DeepSeek Harness（DeepSeek）的资料时使用：DeepSeek Harness 的官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 DeepSeek Harness 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 DeepSeek Harness 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/deepseek-harness/`（2026-12-01 建立） |
| 最后收集日期 | 2026-12-15（第五批，见下面「收集进度」） |

## 背景

2026-12-01 首轮收集时按官方仓库核实：

- 官方仓库 `github.com/deepseek-ai/deepseek-harness`（MIT），2026-08-13 创建，描述「DeepSeek Harness: Everything is a Plugin.」，主页 `deepseek.com/harness`。npm 包 `@deepseek-ai/dsh`。截至 2026-11-28 所有 GitHub Release 都标为预发布，版本号形如 `dsh-v0.2.2-rc.1`。
- 是 DeepSeek 官方项目（deepseek-ai 组织、DeepSeek 官网与 API 文档站都提到），不是社区项目。
- dsh-superagent：仓库 `github.com/deepseek-ai/dsh-superagent-prototype`（MIT），2026-10-31 创建，作为 DeepSeek Harness 的插件运行；README 自述「仅供参考的研究原型，不是 DeepSeek 官方产品」，发布方仍是 DeepSeek 团队，归 `official/`。
- `deepseekdocs.com` 自称「DeepSeek Harness 社区」，不是官方站点，内容是教程整理，不收。
- learning-personal-agent 2026-11-06 评估过 Super-agent，以「面向代码仓库与团队」为由未纳入；在本笔记中正属于范围之内。
- 用户之后会安装试用，届时有实测记录。

## 收录范围

- 收：官方仓库 README 与文档、发布说明、DeepSeek 官方公告中讲 dsh 的部分、dsh-superagent 的仓库与设计文档、专门写 dsh 的报道与实测。
- DeepSeek 模型发布：只收明确讲 dsh 或在 dsh 中使用方式的部分。V4.1 Flash 1017 公告（写明针对 Harness 优化、要求 0.2.1-rc.1 以上）已收；V4.1 Flash 1214 公告（news261214，正文写明 CUA 能力在 DeepSeek Harness 需升级至 0.3.0-rc2 并适配 DSH CUA 等后端）已收；V4-Pro 正式版（news260813）、V4-Flash-Vision-Exp（news260821）只在基准脚注里写「使用 DeepSeek Harness 极简模式作为框架测试」，按「顺带一句」处理，不收（用户 2026-12-01 确认）；news261113（全家桶应用 API）未提 Harness，不收。以后的模型公告同样处理：只在基准脚注或示例里提到 Harness 的不收，正文写明针对 Harness 优化或在 Harness 中的用法变化的才收。
- 源代码不存档，见 tracking.md 的「开源产品」。仓库内面向贡献者的 `AGENTS.md`、`CLAUDE.md`、`.agents/notes/`（500 多篇内部笔记）、`docs/upgrade-guide/`、`docs/persistence-changes/`、`snapshots/` 不收。
- 法律文档按 tracking.md 不收。

## 官方渠道

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 代码仓库 | `github.com/deepseek-ai/deepseek-harness`，默认分支 `master` | README、SAFETY、`docs/` 设计文档 | `gh api repos/<repo>/contents/<path> --jq .content \| base64 -d`；文件最后提交日期用 `gh api "repos/<repo>/commits?path=<path>&per_page=1"` |
| 文档站 | `deepseek-harness.github.io/deepseek-harness/`（默认中文，英文在 `/en/`） | 由仓库 `docs/user/`（指南）和 `docs/subsystems/` 等（参考）生成 | 直接从仓库取对应的 `.zh.md` 文件，文档站地址填 `altUrls` |
| GitHub Releases | `github.com/deepseek-ai/deepseek-harness/releases` | 中英双语版本说明 | `gh api --paginate repos/<repo>/releases`；只收每个系列首个 rc（rc.1）的汇总说明 |
| 产品主页 | `deepseek.com/harness`（英文 `/en/harness/`） | 营销页，静态 HTML 只抽到一段运行轨迹演示 | 内容少，未收 |
| DeepSeek API 文档站新闻 | `api-docs.deepseek.com/zh-cn/news/newsYYMMDD` | 模型发布公告 | 地址列表在 `api-docs.deepseek.com/sitemap.xml`；没有专门的 Harness 发布公告 |
| dsh-superagent | `github.com/deepseek-ai/dsh-superagent-prototype`，默认分支 `main` | README、SETUP、`docs/000–008` 设计文档、`prompts/` | 同代码仓库；只有英文 |
| npm 包 | `@deepseek-ai/dsh` | 版本记录 | 只用于核对版本与日期，不单独成篇 |

## 收集进度

第一批（2026-12-01）已收：仓库 README、SAFETY、`docs/architecture`、`docs/agent-lifecycle`、`docs/subsystems/README`（子系统总览）；0.1.2、0.1.5、0.1.7、0.2.0、0.2.1、0.2.2 六个系列的 rc.1 版本说明；V4.1 Flash 1017 公告；superagent 的 README、000-philosophy、007-architecture；DeepTech、Laser Lloyd、DeepInfra 三篇；industry 两篇（ProductCompass、Composio V4 Flash）。

第五批（2026-12-15）已收：

- 官方 16 篇：子系统文档 `session`、`llm-streaming`、`lsp`、`worktrees`、`forge`、`browser-use`、`jobs`、`webhook`、`core`、`filesystem`、`shell`、`persistence`、`conversation`、`exec-host`、`commands`，以及 `docs/tool-catalog.md`（工具 Schema 目录，39 个工具包、88 个工具）；均为中文版，不需要翻译。
- 社区 4 篇：OX Security 对 CVE-2026-82533 的漏洞披露（英文）、GeekCoding101 的 dsh 0.2.2-rc.3 上手与请求抓包实测（英文）、阿里云开发者社区郑天的 SuperAgent 与实践（中文）、刘老板（@leo_xiaolei）基于 dsh 0.2.3-alpha.2 的深度定制长文（中文，取自觉醒AI知识库转载，原发 X 2026-11-27）。
- industry 3 篇：ReproBoundary 论文（arXiv 2612.03381，含 DeepSeek V4 Pro 配 DSH 与 Claude Code 的对照结果，英文）、The New Stack 关于 Harness Leaderboard 上 DSH 清理后台进程失分的报道（Wayback 快照，英文）、VentureBeat 发布当日报道（Wayback 快照，英文）。
- 以上外文 5 篇均待翻译；中文 2 篇不需要翻译。

第四批（2026-12-15）已收：

- 官方新增 6 篇：0.3.0 系列首个候选版本（dsh-v0.3.0-rc.1）的汇总说明、V4.1 Flash 1214 公告、用户指南 `computer-use`、`computer-use-mcp`、`deepseek-chat-import`、子系统文档 `computer-use`。0.2.3 系列的 alpha 版本没有发 rc.1，其变更由 0.3.0-rc.1 汇总覆盖；0.3.0-rc.2（2026-12-14，新增 Computer Use 内置开关与 cua-mcp profile 模板）只作增量修复，不单独建页，其内容见两篇 CUA 指南与 1214 公告。
- 更新 15 篇已收官方文档：重新取文件最后提交日期后，与 `updatedAt` 不一致的覆盖原文并更新 `updatedAt`、`collectedAt`；其中 sandbox（新增 `describe`）、skills（`host` 选项）、capability-seams（依赖图新增服务）、mcp（`cua-mcp` profile）、architecture（profile 列表与 session-store/session-data）、ptc-runtime（`AbortSignal` 与 state-lost 事件）、tools（`ToolDefinition.host` 等）、subagent（`continuable` 与 fork）、subsystems-index（environment 更名 exec-host）、schedule（`chat` preset）有实质变化，已同步改写摘要并在 `dateNote` 记入；其余为链接或措辞调整。
- 社区 3 篇：Deependra Vishwakarma 的 dsh 评测（本地 Qwen3.5-9B，六次运行）、Akash Tandon 的交互式长文（假模型服务器记录真实请求，含 provider 数据流向与源码分析）、DEV Community 的 Docker 反代与启动令牌实测。
- industry 3 篇：Deependra 的 dsh vs OpenCode、Spectrum AI Labs 的 dsh vs Claude Code（同用 deepseek-flash 的 12 次运行）、Spectrum AI Labs「什么是 agent harness」（同批运行日志的首次请求对比）。
- 以上外文 6 篇均待翻译；官方 6 篇为中文，不需要翻译。

第三批（2026-12-01，用户同意用 Wayback）已收：The New Stack 发布报道、DataCamp 教程，以及 industry 的 DataCamp「DeepSeek Harness vs Claude Code」。

第二批（2026-12-01，用户要求在同一会话继续）已收：

- `docs/subsystems/` 16 篇：`system-prompt`、`tools`、`compaction`、`subagent`、`agent-team`、`approval`、`permission-presets`、`sandbox`、`skills`、`extensions`、`mcp`、`claude-code-mods`（文档站无此页）、`goal`、`plan`、`workflow`、`ptc-runtime`。
- `docs/tool-execution-pipeline`、`docs/capability-seams`。
- 用户指南 5 篇：`plugin-market`、`python-sdk`、`schedule`、`github-review`、`mcp-memory`。`public-deployments`（反向代理部署）、`providers`、`network-proxy`、`desktop-uninstall-cleanup` 属操作细节，未收。
- superagent 设计文档 001–006、008（全部待翻译）；`SETUP.md` 是安装步骤，按边缘资料未收。

以后待收：

1. 0.3.0 系列已收 rc.1；后续新系列出 rc.1 后收其汇总说明（只收每个系列首个 rc.1，rc.2 及以后不收）。
2. 已收仓库文档的原文更新：重新取文件最后提交日期，与 `updatedAt` 中的提交号对比，有变化按 source-page.md「原文更新」处理。
3. 其余子系统文档（`workspace`、`boot`、`web-server`、`typert`、`im`、`session-projection`、`slots`、`schedule`、`session-query`、`storage`、`feedback`、`liveshare`、`attachment`、`subprocess`、`user-questions`、`web`、`web-client`、`client-modules`、`account`、`credentials`、`office-kit`、`session-telemetry`、`session-reference`、`voice-input`、`read-aloud`、`deliverables`、`translation`、`session-title`、`settings` 等）按分析需要再评估。
4. 取不到全文、未收的：CSDN（521）、知乎两篇（403）、SCMP 四篇（付费墙，不收）；VentureBeat（原 429）第五批已用 Wayback 收取。
5. 检索中发现但未收的：CVE-2026-150619（2026-12-13 公开，只有漏洞数据库条目、无原始研究或官方公告）。

## 媒体与社区检索

- 英文检索词：`DeepSeek Harness dsh`、`dsh-superagent`、`deepseek-harness plugin`、`"DeepSeek Harness" review hands-on benchmark`
- 中文检索词：`DeepSeek Harness`、`dsh 智能体`、`DeepSeek 编程智能体 框架`
- 一手报道：中文首发当日有网易科技、DeepTech深科技（网易号）；英文有 SCMP（付费墙）、VentureBeat、The New Stack、HPCwire、GIGAZINE。只转述发布说明的不收（网易科技、GIGAZINE、Dataconomy 已判断为复述）。
- 有实测的社区来源：Laser Lloyd（个人站）、DeepInfra 博客、The Product Compass（Paweł Huryn 的 Bug Hunt Bench）、Composio 博客、DataCamp；2026-12-15 新增 Deependra Vishwakarma（deependra.in 的 dsh 评测与 dsh vs OpenCode）、Spectrum AI Labs（dsh vs Claude Code 与 agent harness 解释）、Akash Tandon（交互式数据流向长文）、DEV Community 的 Great Sage（Docker 反代与启动令牌实测）。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（mindstudio、verdent、smartscope、tech-insider、buildmvpfast、deepseekv4pro.com、cometapi、apidog 等）；2026-12 的 aicoder、sandbase、passionategeekz、techprolonged、aicronaca、chinaaiwire、ai123、siagentnews、wittywires 等站点或只复述 0.3.0 发布说明（Pandaily、凤凰网、搜狐等媒体转载亦不收）。

## 已知问题

- 仓库文档中英双语成对维护（`xxx.md` 与 `xxx.zh.md`），收中文版，`translation: 不需要`，英文版地址填 `altUrls`。仓库文件不标发布日期，`date` 取文件最后一次提交的日期，`updatedAt` 写提交号。
- 版本说明是中英双语的一个正文：中文部分从开头到第一个 `id="en-` 的 `<h3>` 之前，开头一行是语言切换链接，删去；`<h3 id=…>` 改成 Markdown 三级标题。
- README 的「社区与支持」有入群问卷和公众号二维码表格，按推广删去。
- `docs/` 下部分 `.zh.md` 文件开头有说明生成方式的 HTML 注释，删去。
- The New Stack、DataCamp 对直接下载返回 403，用户 2026-12-01 同意改用 Wayback 快照（`id_` 原始页面）。DataCamp 博客的快照静态 HTML 不含正文，正文在 `<script id="__NEXT_DATA__">` 的 `props.pageProps.page.body`：按顺序取各块的 `content`（HTML），`url`+`caption` 的块是图片或 Wistia 视频，`entries` 是 FAQ，`cta`、`tableOfContents`、`authorBiography`、`coursesOrTracksCarousel` 是推广与导航，删去。DataCamp 教程页的静态 HTML 有正文，直接抽取。
- 网易号页面用 `extract.py <html> '.post_body'` 抽正文；DeepInfra 博客的正文容器选择器都抽不到，用全页抽取后按标题和「Getting Started」截取。
- 更新仓库文档时重新取最后提交日期（`commits?path=<path>&per_page=1`），与已收页面的 `updatedAt` 提交号比较；有变化就覆盖正文（HTML 注释、相对链接转 GitHub 绝对地址、唯一一级标题降为普通文本的规则同新收页面）。2026-12-15 更新 15 篇时，多篇只是仓库整理链接或措辞，实质变更才改写摘要并在 `dateNote` 记入。
- 用户指南的图片位于 `docs/user/guide/` 下、正文用相对路径引用；从 raw.githubusercontent.com 对应的提交取图，用 `localize_images.py` 下载到 `images/`。
- Deependra（deependra.in）与 Spectrum AI Labs 用 Next.js 的 `/_next/image?url=...` 提供图片，换用浏览器标识下载后实际为 AVIF，`localize_images.py` 会保存为 `.avif` 并改写引用；直接原文链接正文与图片都可用 `extract.py` 抽取，需删去目录、相关服务／作者卡片和订阅推广。
- Akash Tandon 的交互式长文的代码块是 `<code class="code-block">` 而非 `<pre>`，直接抽取会变成跨行反引号并把代码里的 `#` 当成标题；抽取前先把 `code.code-block` 换成 `<pre><code>`。页面 6 个交互图由脚本渲染，静态抽取只保留图题、说明与图注，收录说明已注明。
- DeepSeek 公告页的案例动图数 MB 至近 10 MB（261214 公告 17 张，2.5–9.5 MB），按规则不下载，改为链接；三张基准图表 PNG 与页尾招聘图正常下载到 images/。
- zsh 里 `for p in "a b" ...; do set -- $p` 不会按空格拆分，要用 `for id ts in a 1 b 2; do` 的多变量 for 写法（2026-12-01 遇到，已补进 repo-conventions）。

- OX Security 博客正文图片为懒加载，`extract.py` 只抽到 `data:image/svg` 占位；抽取前把 `img[data-lazy-src]` 的 `data-lazy-src` 换回 `src` 并删去 `srcset`，删去作者头像、作者行与分享按钮；头图约 1 MB，用 `shrink_images.py` 压到 600 KB 以下（2026-12-15 第五批）。
- Wayback 快照响应可能是 gzip 压缩（2026-12-15 取 The New Stack、VentureBeat 时遇到），`curl` 加 `--compressed` 或先 `gunzip -c` 再抽取；VentureBeat 的封面图是 `/_next/image?url=...`，取出 `url` 参数解码后下载；正文中的 `/author/...` 相对链接改为 `https://venturebeat.com/author/...`。
- 阿里云开发者社区文章正文在页面脚本的 `GLOBAL_CONFIG.larkContent` 单引号字符串中（HTML 以 `\uXXXX` 转义），需解码（含 UTF-16 代理对）后再抽取；图片是自定义 `<card name="image" value="data:%7B...%7D">`，`urllib.parse.unquote` 后去掉 `data:` 再 `json.loads` 取 `src` 换成 `<img>`；`link.segmentfault.com` 跳转链接改为直接链接（2026-12-15 第五批）。
- GeekCoding101 文章页面标题在抽取的 article 之外，需按 og:title 补在原文开头；小节标题是 `## [文字](#锚点)`，抽取后去掉链接标记；图片为 `/_astro/*.webp`，以 `https://geekcoding101.com` 为基准下载（2026-12-15 第五批）。
- 觉醒AI知识库（jxxy.net）转载的 X 长文页面有重复的「原文信息」区、专题卡片和作者卡片，正文从标题取到第一个「原文信息」之前，删去更新时间、标签和「收藏本文」；原文首发在 X，`sourceUrl` 填 X 地址、`reprintUrl` 填转载页，`date` 用原文发布日期，`fidelity` 用「转载全文」（2026-12-15 第五批）。
- arXiv HTML 版的图片路径写作 `2612.03381v1/figure1.png`，按正文基准 URL 拼接会重复一级路径；实际图片地址为 `https://arxiv.org/html/2612.03381v1/figure1.png`，手工下载后改引用（2026-12-15 第五批）。
- The New Stack 清理后台进程报道（`deepseek-harness-cleanup-benchmark`）原站直接下载返回 403，Wayback 快照时间 20261129114109；归入 industry（2026-12-15 第五批）。

## 命名约定

- 仓库文档：`YYYY-MM-DD-<文件名>`，如 `2026-11-26-architecture`；README 用 `repo-readme`，子系统总览用 `subsystems-index`，子系统单篇用 `subsystem-<名称>`。
- 版本说明：`YYYY-MM-DD-release-v0-2-1-rc1`，日期取 Release 的发布时间（UTC）。
- superagent：`YYYY-MM-DD-superagent-<文件名去掉序号>`，如 `superagent-architecture`。
