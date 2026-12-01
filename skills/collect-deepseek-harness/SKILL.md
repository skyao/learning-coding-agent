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
| 最后收集日期 | 2026-12-01（第一、二批，见下面「收集进度」） |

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
- DeepSeek 模型发布：只收明确讲 dsh 或在 dsh 中使用方式的部分。V4.1 Flash 1017 公告（写明针对 Harness 优化、要求 0.2.1-rc.1 以上）已收；V4-Pro 正式版（news260813）、V4-Flash-Vision-Exp（news260821）只在基准脚注里写「使用 DeepSeek Harness 极简模式作为框架测试」，按「顺带一句」处理，不收（用户 2026-12-01 确认）。以后的模型公告同样处理：只在基准脚注或示例里提到 Harness 的不收，正文写明针对 Harness 优化或在 Harness 中的用法变化的才收。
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

第三批（2026-12-01，用户同意用 Wayback）已收：The New Stack 发布报道、DataCamp 教程，以及 industry 的 DataCamp「DeepSeek Harness vs Claude Code」。

第二批（2026-12-01，用户要求在同一会话继续）已收：

- `docs/subsystems/` 16 篇：`system-prompt`、`tools`、`compaction`、`subagent`、`agent-team`、`approval`、`permission-presets`、`sandbox`、`skills`、`extensions`、`mcp`、`claude-code-mods`（文档站无此页）、`goal`、`plan`、`workflow`、`ptc-runtime`。
- `docs/tool-execution-pipeline`、`docs/capability-seams`。
- 用户指南 5 篇：`plugin-market`、`python-sdk`、`schedule`、`github-review`、`mcp-memory`。`public-deployments`（反向代理部署）、`providers`、`network-proxy`、`desktop-uninstall-cleanup` 属操作细节，未收。
- superagent 设计文档 001–006、008（全部待翻译）；`SETUP.md` 是安装步骤，按边缘资料未收。

以后待收：

1. 0.2.3 系列出 rc.1 后收其汇总说明；之后每个新系列的 rc.1 同样处理。
2. 已收仓库文档的原文更新：重新取文件最后提交日期，与 `updatedAt` 中的提交号对比，有变化按 source-page.md「原文更新」处理。
3. 其余子系统文档（`session`、`llm-streaming`、`lsp`、`worktrees`、`forge`、`computer-use`、`browser-use`、`jobs`、`webhook` 等）和 `docs/tool-catalog.md`（约 12 万字符的工具清单）按分析需要再评估。
4. 取不到全文、未收的：VentureBeat（429）、CSDN（521）、知乎两篇（403）、SCMP 四篇（付费墙，不收）。

## 媒体与社区检索

- 英文检索词：`DeepSeek Harness dsh`、`dsh-superagent`、`deepseek-harness plugin`、`"DeepSeek Harness" review hands-on benchmark`
- 中文检索词：`DeepSeek Harness`、`dsh 智能体`、`DeepSeek 编程智能体 框架`
- 一手报道：中文首发当日有网易科技、DeepTech深科技（网易号）；英文有 SCMP（付费墙）、VentureBeat、The New Stack、HPCwire、GIGAZINE。只转述发布说明的不收（网易科技、GIGAZINE、Dataconomy 已判断为复述）。
- 有实测的社区来源：Laser Lloyd（个人站）、DeepInfra 博客、The Product Compass（Paweł Huryn 的 Bug Hunt Bench）、Composio 博客、DataCamp。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（mindstudio、verdent、smartscope、tech-insider、buildmvpfast、deepseekv4pro.com、cometapi、apidog 等）。

## 已知问题

- 仓库文档中英双语成对维护（`xxx.md` 与 `xxx.zh.md`），收中文版，`translation: 不需要`，英文版地址填 `altUrls`。仓库文件不标发布日期，`date` 取文件最后一次提交的日期，`updatedAt` 写提交号。
- 版本说明是中英双语的一个正文：中文部分从开头到第一个 `id="en-` 的 `<h3>` 之前，开头一行是语言切换链接，删去；`<h3 id=…>` 改成 Markdown 三级标题。
- README 的「社区与支持」有入群问卷和公众号二维码表格，按推广删去。
- `docs/` 下部分 `.zh.md` 文件开头有说明生成方式的 HTML 注释，删去。
- The New Stack、DataCamp 对直接下载返回 403，用户 2026-12-01 同意改用 Wayback 快照（`id_` 原始页面）。DataCamp 博客的快照静态 HTML 不含正文，正文在 `<script id="__NEXT_DATA__">` 的 `props.pageProps.page.body`：按顺序取各块的 `content`（HTML），`url`+`caption` 的块是图片或 Wistia 视频，`entries` 是 FAQ，`cta`、`tableOfContents`、`authorBiography`、`coursesOrTracksCarousel` 是推广与导航，删去。DataCamp 教程页的静态 HTML 有正文，直接抽取。
- 网易号页面用 `extract.py <html> '.post_body'` 抽正文；DeepInfra 博客的正文容器选择器都抽不到，用全页抽取后按标题和「Getting Started」截取。
- DeepSeek 公告页的案例动图 5–10 MB，按规则不下载，改为链接。
- zsh 里 `for p in "a b" ...; do set -- $p` 不会按空格拆分，要用 `for id ts in a 1 b 2; do` 的多变量 for 写法（2026-12-01 遇到，已补进 repo-conventions）。

## 命名约定

- 仓库文档：`YYYY-MM-DD-<文件名>`，如 `2026-11-26-architecture`；README 用 `repo-readme`，子系统总览用 `subsystems-index`，子系统单篇用 `subsystem-<名称>`。
- 版本说明：`YYYY-MM-DD-release-v0-2-1-rc1`，日期取 Release 的发布时间（UTC）。
- superagent：`YYYY-MM-DD-superagent-<文件名去掉序号>`，如 `superagent-architecture`。
