---
name: collect-antigravity
description: 收集 Google Antigravity（Google）的资料时使用：Google Antigravity 的官方渠道、抓取方法、收录范围、收集进度与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 Google Antigravity 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 Google Antigravity 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P1（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/antigravity/`（2026-12-01 建立） |
| 最后收集日期 | 2026-12-15（第二轮，累计 122 篇） |

## 背景（2026-12-14 按官方资料核实）

- Google 的 agentic development platform，2025-11-18 随 Gemini 3 发布，最初是带 Editor View 与 Agent Manager 两个界面的 VS Code fork（公开预览，免费）。
- 2026-05-19 Google I/O 宣布 Antigravity 2.0：独立桌面应用（macOS、Windows、Linux），另发布 Antigravity CLI（Go 编写，命令 `agy`）、Antigravity SDK（Python SDK，Apache-2.0，运行时是打包进 wheel 的预编译 Go binary）和 IDE 扩展（VS Code、Visual Studio、JetBrains、Zed、Xcode、Eclipse、Android Studio 等）；这些形态共用同一个 Antigravity agent harness。
- Gemini CLI 于 2026-05-19 宣布迁移到 Antigravity CLI：个人免费版与 Google AI Pro/Ultra 在 2026-06-18 停止服务，企业用户与付费 API key 有更长窗口。Jules 于 2026-10-29 宣布 2026-12-31 停止服务，2026-11-11 后转只读，其异步远程执行经验并入 Antigravity。
- 模型以 Gemini 4 系列（Argon、Carbon、Hydrogen、Neon）与 Orchestrator 为主；同时支持 Claude 模型与第三方模型。套餐分免费个人、Google AI Pro、Google AI Ultra 与 Gemini Enterprise / Google Cloud 按量计费。
- 用户不使用，只做观察（2026-12-01 决定），没有实测记录，不建 `exploration/`。

## 收录范围

- 收：Antigravity 的发布与更新公告、官方文档、更新日志、官方博客中讲产品机制与多智能体/模型搭配的文章、专门写 Antigravity 的报道与实测。
- Gemini CLI 与 Jules：收讲它们并入 Antigravity 的官方公告与一手报道，以及说明其设计、对理解 Antigravity 来历有帮助的少量官方资料；它们各自的历史版本更新不逐一收。
- Gemini 模型发布：只收明确讲 Antigravity 的部分。纯模型更新公告（如 Gemini 3 Flash / 3.1 Pro / 3.5–3.8 Flash、Gemini 4 Argon / Neon 等）按 `tracking.md` 的模型资料原则不收；讲 `/swarm`、Orchestrator 多模型搭配的文章因涉及 harness 机制收。
- P1 产品收集频率低于 P0，用户安排时再收。
- 法律文档按 tracking.md 不收。

## 官方渠道

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 官网与文档 | `antigravity.google/docs/<path>/` | 产品文档、子系统、CLI、SDK、SDK 参考、企业版、套餐 | **文档页有 `.md` 接口**：在地址后加 `.md`（如 `https://antigravity.google/docs/overview.md`）返回干净的 Markdown；图片路径 `/assets/...` 改成绝对地址后下载 |
| 更新日志 | `antigravity.google/docs/changelog/` | App、CLI、IDE、IDE extensions、SDK 的逐版更新 | 同样用 `.md` 接口；整页很长（约 82 万字符），首轮整篇存为一页，未逐版本拆 |
| 官方博客 | `antigravity.google/blog/`；RSS `https://antigravity.google/blog/rss.xml` | 发布、功能、插件、模型搭配、案例 | HTML 正文容器 `div.content-section`；RSS 提供全部标题与日期 |
| 发布页 | `antigravity.google/releases/` | 各表面版本发布 | 与更新日志重复，未单独收 |
| Google 官方博客 | `developers.googleblog.com`、`blog.google` | Antigravity 发布、Gemini CLI 迁移、Jules 发布/停止 | HTML 正文容器 `div.blocks-container`（Google Developers Blog）或 `div.uni-blog-article-container`（blog.google） |
| Jules 更新日志 | `jules.google/docs/changelog/2026-10-29/` | Jules Turndown 停止服务公告 | HTML 正文容器 `div.sl-markdown-content` |
| 官方 GitHub 仓库 | `github.com/google-antigravity/antigravity-cli`、`github.com/google-antigravity/antigravity-sdk-python` | CLI 与 SDK 的 README、发布说明 | 经 `raw.githubusercontent.com/<repo>/main/README.md` 取 README；`date` 取 README.md 最后提交日期，`updatedAt` 记提交号（可用 `https://github.com/<repo>/commits/main/README.md.atom` 查，避免 GitHub API 限流） |
| 用户论坛 | `discuss.ai.google.dev` | 用户反馈、账户限制争议 | 有具体细节的帖子可作社区资料，首轮只经媒体转引，未直接收 |

## 收集进度

第一轮（2026-12-14）收 68 篇，除中文社区一篇外全部待翻译：

- **官方文档 36 篇**（`2026-12-14-doc-*`）：overview、features、agent、agent-settings、models、permissions、sandbox、browser、artifacts、implementation-plan、walkthrough、projects、remote-agents、skills、rules、hooks、mcp、plugins、subagents、swarm、teamwork、dynamic-workflows、boost、cli-modes、cli-headless、cli-acp、cli-gcli-migration、sdk-overview、sdk-lifecycle、sdk-sessions、sdk-subagents、sdk-policies、enterprise、plans、pay-as-you-go。
- **更新日志 1 篇**（`2026-12-15-changelog`）：整页一页，覆盖 Antigravity App / CLI / IDE / IDE extensions / SDK。用户尚未决定是否像 Claude Code、Codex 一样不全文翻译。
- **官方博客 18 篇**：Introducing Google Antigravity（2025-11-18）、Introducing Antigravity 2.0 / CLI / SDK、Google Antigravity @ I/O 2026、I/O 2026 feature deep dive、Changes to Antigravity plans、Antigravity built an OS（均 2026-05-19）；Introducing custom agents（08-12）、Introducing IDE extensions 与 Antigravity in Gemini Enterprise（08-20）、Remote Control（08-21）、VCS and terminal（08-24）、Plugin Marketplace（10-29）、Gemini 4 Carbon and /swarm（11-10）、Gemini 4 Hydrogen and Orchestrator（11-12）、MCP Apps（11-24）、Autonomous codebase optimization（12-03）。
- **官方其他 7 篇**：Google Developers Blog 的 Build with Google Antigravity（2025-11-20）与 Transitioning Gemini CLI to Antigravity CLI（2026-05-19）、blog.google 的 Gemini CLI 发布（2025-06-25）与 Jules 发布（2025-05-20）、Jules Turndown（2026-10-29）、antigravity-cli 与 antigravity-sdk-python 的 README。
- **媒体 4 篇**：The Register 三篇（2026-02-23 账户封禁与算力压力、2026-05-20 Gemini CLI 迁移、2026-08-21 企业管控）、Cybernews 的 Antigravity 上手评测（2025-12-05，Wayback 快照）。
- **社区 3 篇**：Pillar Security 的 Antigravity 沙箱逃逸与 RCE 披露（2026-04-20）、Thomas Wiegold 的 Antigravity 2.0 上手评测（2026-05-27）、heyuan110 的中文深度测评（2026-03-07）。

第二轮（2026-12-15）收 54 篇，全部待翻译：

- **官方文档 48 篇**（`2026-12-15-doc-*`）：getting-started、tools、settings、slash-commands、customization-discovery、mcp-apps、build-plugins、marketplace、build-with-google、side-panel、review-changes、search、screenshots、voice-mode、cli-reference、cli-using、cli-conversations、cli-best-practices、cli/commands/{agents,resume,context,permissions,diff}、sdk/{tools,workflows,observability,models,local-models,streaming,structured-output,mcp,personas,authentication,reference}、migration/{claude-code,codex,cursor,workflows-to-skills}、ide/extensions、ide/extensions/acp、learn/{choosing-an-agent-pattern,extending-antigravity,permissions-and-unattended-runs,verification-and-guardrails,choosing-a-surface}、commands/{automation,schedule,compact}。
- **官方博客 5 篇**：Expanding the Antigravity plugin ecosystem（2026-11-23）、Custom agents in Google plugins（2026-09-28）、Google Antigravity in Gemini Enterprise（2026-05-19，早于 08-20 版）、Google Antigravity for Knowledge Work（2026-11-09）、Voice mode in Antigravity（2026-11-06）。
- **社区 1 篇**：Richard Seroter（在文首声明自己在 Google 工作）的个人博客评测 Wait, is Google Antigravity good now?（2026-11-18）。

以后待收：

1. 文档其余 64 页（按分析需要再评估）：CLI 外围与命令（`cli/artifacts`、`cli/credits`、`cli/prompting`、`cli/statusline`、`cli/title`、`cli/troubleshooting`、`cli/vim-editor-mode`、`cli/commands/{changelog,codesearch,credits,effort,statusline,title,usage,voice}`）、SDK 的 `quickstart` 与 `examples`、`ide/*` 各单页（agent-side-panel、allowlist-denylist、browser、browser-recordings、extensions 各编辑器单页、review-changes-editor、separate-chrome-profile、tab、workflows）、`commands/*` 其余页（agy-customizations、antigravity-guide、browser、btw、generative-ui、goal、grill-me、learn、mcp-app-development）、`learn/*` 概念页与教程（how-agents-work、context-and-tokens、prompting、working-remotely、knowledge-work 及 build-* 教程）、`migration/firebase-studio-migration`，以及 install、faq、fork、plan、workspace、ssh、remote-control、sidecars、jupyter-notebooks、artifact-review、at-mentions、cheatsheet。
2. 官方博客未收：纯模型更新（Gemini 3 Flash、3.1 Pro、3.5–3.8 Flash、Gemini 4 Argon、Neon；`gemini-4-argon-trillion-edge-graphs-and-tpu-kernels` 为研究案例）、Nano Banana Pro/3（图像模型）、案例文章（game development、visualizing、teamwork research、modernizing scientific code、leveling up 等）。其中部分可按分析需要补收。
3. 媒体与社区：TechCrunch 2026-05-19 Antigravity 2.0 报道与 The Verge 2026-10-29 Jules 停止服务报道都只复述官方公告，未收；The Register 2026-09-17 四家编程智能体 0-click RCE（涉及多个产品，属 industry 候选）；用户论坛讨论帖（账户封禁/申诉主题在 2026-11–12 有较多新帖）；2026-12 用户报告 `antigravity-cli` 磁盘写入过大（GitHub issue #1641 与 Hacker News 讨论）尚未评估。
4. 已收仓库 README 与文档的原文更新：重新取 README.md 最后提交日期/提交号，与 `updatedAt` 对比（2026-12-15 检查 CLI 与 SDK README 未变）。
5. 更新日志是否翻译：整页 82 万字符，待用户决定（2026-12-15 检查内容未变）。

## 媒体与社区检索

- 英文检索词：`Google Antigravity 2.0 review hands-on test 2026`、`Antigravity CLI review architecture`、`Google Antigravity security research prompt injection sandbox`、`Gemini CLI Antigravity migration`
- 中文检索词：`Google Antigravity 实测`、`Google Antigravity 评测 2026`
- 首轮评估后的来源：
  - 媒体：The Register（Thomas Claburn 等，产品/价格/企业/安全线，多篇）、Cybernews 上手评测、TechCrunch I/O 报道。
  - 社区：Pillar Security 安全披露、Thomas Wiegold 个人博客实测、heyuan110 中文实测、Richard Seroter 个人博客评测（正文容器 `div.entry-content`，删去 `### Share this:` 之后内容）；`antigravity.codes` 等站点内容疑为 SEO/自动生成，不收。
  - 尚可再评估：The Register 0-click RCE 报道（多产品，放 industry）；Google AI Developers Forum 上的具体用户问题帖；ZDNET 2025-11 首次体验（主要基于视频，未收）；GitHub issue #1641 磁盘写入问题。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

- **文档页不标发布日期。** `date` 取收集日期（首轮 2026-12-14、第二轮 2026-12-15），`dateNote` 说明；更新日志的 `date` 取最新条目日期（2026-12-15）。文档 `.md` 接口返回的标题在首行 `# `，入库存为正文第一行纯文本（标题本身由 frontmatter 提供）。
- **文档 `.md` 的站内链接是相对路径。** `(/docs/...)`、`(/blog/...)` 等补成 `https://antigravity.google` 开头的绝对地址；图片 `/assets/...` 先补绝对地址再下载。
- **官方博客正文抽取。** 用 `extract.py <html> 'div.content-section'`，但正文末尾常带下载引导（`[Download Antigravity...]`）、docs 跳转链接等 CTA，需按行删去；官方博客正文里的 YouTube 嵌入在静态 HTML 中是 `img.youtube.com/vi/<ID>/maxresdefault.jpg` 缩略图，要改为 `[视频：<说明>](https://www.youtube.com/watch?v=<ID>)` 占位行。博客作者在页面 meta 里，多数是 The Antigravity Team，也有个人作者（如 Nohe、Nick Van der Auwermeeren）与联合署名，收集时从页面作者栏取。
- **官方博客图片。** 图片地址在 `antigravity.google/assets/image/...`，部分 URL 带 `?v=` 查询串；直接用 `localize_images.py` 下载，单张超过 600 KB 用 `shrink_images.py` 压缩；**大于上限的动图不下载**，改为 `[动图：说明](原图地址)` 链接行（首轮 `introducing-ide-extensions` 的 4.6 MB 动图即如此处理）。
- **Google Developers Blog 与 blog.google。** 前者正文用 `section.blocks-container`（用 `div.blocks-container` 会取不到）；后者用 `div.uni-blog-article-container`，抽取后末尾带 newsletter 订阅区，按 `Get the latest news from Google in your inbox` 截断。blog.google 的页面内 AI 摘要框不在正文容器内，不会混入。`blog.google` 旧地址会跳转，`sourceUrl` 用跳转后的规范地址，旧地址放 `altUrls`。
- **Jules Turndown。** 页面是 Starlight 文档页，正文容器 `div.sl-markdown-content`；首行是日期，删去；导出脚本的 `<details>` 内容会展开成完整代码，是正文的一部分，保留。
- **GitHub API 限流。** 未登录请求 `/repos/<repo>/commits` 会 429/rate limit；用 `https://github.com/<repo>/commits/main/README.md.atom` 取 `<updated>` 与 commit id。
- **Cybernews 403。** 直接下载返回 Cloudflare 挑战，按长期授权用 Wayback 快照（`id_` 地址）；快照时间为 2026-06-28，`fidelity` 用「转载全文」，`reprintUrl` 填快照地址。Pillar Security 首轮可直接下载，无需快照。
- **The Register。** 正文容器 `div.bodytext`；抽取后删除正文中孤立的 `REG AD` 行和 `## MORE CONTEXT` 推荐列表。发布日期取页面 `Published` 标注；2026-08-21 一文页面标注与 `article:published_time` 差一日，已在 `dateNote` 说明。
- **heyuan110 中文测评。** 正文容器 `article.thin`；抽取后删去标题、摘要、作者栏、标签、分类、字数、日期和文末「相关阅读」，保留文章正文与免责声明；中文资料不建 `original.md`，原文放在 `index.md` 分隔线下。
- **文档与博客 `sourceUrl` 尾部斜杠。** antigravity.google 的规范地址带尾部斜杠；`.md` 地址放在 `altUrls` 便于去重。
- **文档 `.md` 里的外部 SVG 图片。** 2026-12-15 `marketplace` 页有一张 gstatic 的 Notion SVG 以 `<svg` 换行开头，`localize_images.py` 判为「不是图片」而保留远程地址；可从页面下载后手工存进 `images/` 并改链接。
- **官方博客的 CTA。** 正文末尾的 CTA 有时单独成行（如 `[Browse the Marketplace]...[Download Antigravity]`），有时带正文句子的 `[Download Google Antigravity](...) to try...`，抽取后按行删去，并检查删去后是否留下悬空引用句。

## 命名约定

- 官方文档：`YYYY-MM-DD-doc-<页面路径>`，日期取收集日期，子目录用连字符连接，如 `2026-12-14-doc-sdk-overview`、`2026-12-14-doc-cli-gcli-migration`。
- 更新日志：`YYYY-MM-DD-changelog`，日期取最新条目日期。
- 官方博客：`YYYY-MM-DD-<标题关键词>`，如 `2026-05-19-introducing-google-antigravity-2`、`2026-11-10-gemini-4-carbon-and-swarm`。
- Google 官方公告：`YYYY-MM-DD-<主题>`，如 `2025-11-20-build-with-google-antigravity`、`2026-05-19-transitioning-gemini-cli-to-antigravity-cli`、`2026-10-29-jules-turndown`。
- 仓库 README：`YYYY-MM-DD-repo-readme-cli`、`YYYY-MM-DD-repo-readme-sdk`，日期取 README.md 最后提交日期。
- 媒体：`YYYY-MM-DD-<媒体>-<主题>`，如 `2026-02-23-register-antigravity-compute-burden`、`2025-12-05-cybernews-antigravity-review`。
- 社区：`YYYY-MM-DD-<作者或站点>-<主题>`，如 `2026-04-20-pillar-antigravity-sandbox-escape`、`2026-03-07-heyuan-antigravity-review`。
