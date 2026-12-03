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
| 最后收集日期 | 2026-12-02（第一批，见下面「收集进度」） |

## 背景

2026-12-02 首轮收集时按官方资料核实：

- Anthropic 的编程智能体。CLI 发布在 npm（`@anthropic-ai/claude-code`），收集时最新版本 2.1.335（2026-12-02）。2025-02-24 随 Claude 3.7 Sonnet 以研究预览发布；1.0.0（2025-05-22）随 Claude 4 正式发布（GA）；2.0.0（2025-09-29）推出原生 VS Code 扩展，Claude Code SDK 改名为 Claude Agent SDK。
- 形态：终端 CLI、IDE 扩展、桌面应用、Web 与云端会话（claude.ai/code，2025-10-20 研究预览，后来改称 cloud sessions 并正式发布）、Slack、Chrome；Agent SDK（Python/TypeScript）；self-hosted environments（2026-08）。
- 2025-12-03 Anthropic 宣布收购 Bun，同时披露 Claude Code 年化营收达到 10 亿美元。
- 用户日常使用；2026-12-02 用户确认没有可以迁入的实测材料。

## 收录范围

- 收：Claude Code 的发布与更新公告、官方文档、更新日志、Anthropic 工程博客中讲 Claude Code 或 agent harness 设计的文章、专门写 Claude Code 的报道与实测。
- Claude Agent SDK：讲它作为 Claude Code 内核、或基于它构建编程智能体的资料收；只讲通用 agent 开发的不收。
- Claude 模型发布：按 tracking.md 的模型原则，只收明确说明与 Claude Code 相关的部分。
- 其他 Anthropic 产品（Claude Cowork、Claude Duet 等）不收；Claude Duet 在 learning-personal-agent 中跟踪。
- 法律文档按 tracking.md 不收。

## 官方渠道

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 官方文档 | `code.claude.com/docs/en/<页面>`（旧地址 `docs.anthropic.com/en/docs/claude-code` 重定向到这里） | 231 页（2026-12-02），索引在 `code.claude.com/docs/llms.txt` | 页面地址加 `.md` 直接取 Markdown；开头三行「Documentation Index」引用块删去，唯一的一级标题降为普通文本；图片链接里的 `\&` 先换成 `&` 再下载 |
| 更新日志 | `github.com/anthropics/claude-code` 的 `CHANGELOG.md`；文档站 `/docs/en/changelog` 由它生成 | 451 个版本（0.2.21–2.1.335），约 150 万字符 | `raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md`；版本标题不带日期，日期从 `registry.npmjs.org/@anthropic-ai/claude-code` 的 `time` 字段取（8 个早期版本查不到） |
| 工程博客 | `anthropic.com/engineering/<slug>`；部分文章移到 `/research/` | harness、上下文工程、权限与沙箱 | 列表页的 slug 在 Next.js 内嵌数据里（`slug…current`），`anthropic.com/sitemap.xml` 不含 engineering；直接下载后 `extract.py` |
| 新闻 | `anthropic.com/news/<slug>` | 发布公告 | sitemap 可列出；直接下载后 `extract.py` |
| 产品文章 | `claude.com/resources/articles/<slug>`（旧的 `claude.com/blog/<slug>` 并入这里） | 功能发布、用法指南、客户案例 | `claude.com/sitemap.xml` 中英文文章约 300 篇，2026-12-02 与 Claude Code 相关的 65 篇；直接下载后 `extract.py` |
| Code with Claude 大会 | `claude.com/code-with-claude/session/<slug>` | 约 20 场 Claude Code 相关演讲 | 尚未评估有无文字稿 |

## 收集进度

第一批（2026-12-02）收 52 篇，除更新日志外全部待翻译：

- 文档 22 页：overview、how-claude-code-works、features-overview、context-window、memory、sessions、best-practices、large-codebases、sub-agents、agent-teams、hooks-guide、skills、mcp、plugins/overview、permissions、permission-modes、sandboxing、checkpointing、tools-reference、claude-code-on-the-web、agent-sdk/overview、agent-sdk/agent-loop。
- 工程博客 10 篇：auto mode、sandboxing（Beyond permission prompts）、How we contain Claude、Effective context engineering、Effective harnesses for long-running agents、Harness design for long-running apps、Writing tools for agents、Agent Skills、Claude Code 质量问题复盘（2026-04-23）、C 编译器（agent teams）。
- claude.com 文章 13 篇：Web 版、plugins、subagents 用法、routines、dynamic workflows、agent view、auto mode 成为默认、mods、Slack、桌面版重设计、self-hosted environments、How Anthropic teams use Claude Code、Building agents with the Claude Agent SDK。
- 新闻 6 篇：Claude 3.7 Sonnet and Claude Code、Introducing Claude 4（Claude Code GA）、Enabling Claude Code to work more autonomously、收购 Bun、Team/Enterprise 管理控制、Claude Code Security。
- 更新日志整篇一页（`2026-12-02-changelog`）。用户 2026-12-02 决定：更新日志不太关注，不逐版本收、不全文翻译（`translation: 不需要`），只需要知道哪些版本有较大的特性增加；这份总结属于分析，由分析一侧按需整理。以后更新时覆盖 `original.md`，更新 `updatedAt`。

判定为重复：`anthropic.com/engineering/claude-code-best-practices` 重定向到文档 best-practices；`anthropic.com/engineering/building-agents-with-the-claude-agent-sdk` 重定向到 claude.com 同名文章；claude.com 的「Beyond permission prompts」（标 2025-10-08）与工程博客 sandboxing 是同一篇的两个版本，只收工程博客版。地址都记在对应页面的 `altUrls`。

以后待收：

1. 文档其余页：hooks 参考页（约 30 万字符，第一批只收 hooks-guide）、agent-sdk 其余约 33 页、plugins 与 mods 约 30 页、code-review、pr-steward、approvals、routines、workflows、worktrees、agent-view、goal、code-mode、advisor、model-config、settings、cloud-environments、self-hosted-environments、costs、data-usage 等，按分析需要再评估。安装、IDE 配置、企业网关、计费等操作页默认不收。
2. 工程博客第一批没收的：advanced-tool-use、code-execution-with-mcp（正文不提 Claude Code）、infrastructure-noise（agent 编码评测的基础设施噪声，可考虑放 industry）、components-of-agent-memory、redesigning-source-control（只顺带提到 Claude Code），按分析需要再评估。
3. claude.com 其余约 50 篇相关文章（用法指南、客户案例、黑客松）：客户案例与获奖名单默认不收；`steering-claude-code-skills-hooks-rules-subagents-and-more`、`how-claude-code-works-in-large-codebases`、`enterprise-guide-to-securing-coding-agents`、`claude-opus-5-5-built-for-coding-sessions-that-use-more-context` 等讲机制的再评估。
4. Code with Claude 演讲：查文字稿，有文字稿才收。
5. 第三批：媒体、社区与 industry 横评。

## 媒体与社区检索

- 英文检索词：`Claude Code`、`Claude Code review`、`Claude Code hooks`、`Claude Agent SDK`
- 中文检索词：`Claude Code 实测`、`Claude Code 使用`
- 重点媒体与作者：第三批收集后补充。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

- 文档页不标发布日期，`date` 取收集日期；响应头的 `last-modified` 是站点部署时间，不能用。
- 文档 `.md` 中的站内链接指向 `.md` 地址，照原样保留。
- anthropic.com 页面抽取后，开头有「### 01…」目录行、头图、Published/Team/Category/Topics 定义列表和「Related articles … [View more]」，删到 `[View more]` 为止（没有时删到 Topics 列表末尾）；标题里粗体拆开的地方会丢空格（`auto mode:a`），要补上。作者在文末 Acknowledgments 的「Written by」。
- anthropic.com 的 YouTube 视频抽取后是「Video thumbnail」图片，缩略图 URL 里有视频 ID（`vi%2F<ID>`），改为 `[视频：…](https://www.youtube.com/watch?v=<ID>)`；`<video>` 的 mp4 在 `assets.claude.com`。
- claude.com 文章抽取后，开头有 Category、Product、Date、Reading time、Share 列表，删到 `- Share`；页尾从 `## Related articles` 起删去。YouTube 嵌入是 iframe，抽取结果里没有，要用脚本从 HTML 找出后补占位行。文章不署名。
- Claude 4 公告里有一张约 10 MB 的 GIF，改为链接行。

## 命名约定

- 文档页：`YYYY-MM-DD-doc-<页面名>`，子目录用连字符连接（`doc-agent-sdk-agent-loop`、`doc-plugins-overview`）。
- 更新日志：`YYYY-MM-DD-changelog`，日期取最新条目。
- 博客、文章、新闻：取标题关键词，不加前缀；同一主题有文档页和文章时用后缀区分（`auto-mode-engineering`、`sandboxing-engineering`）。
