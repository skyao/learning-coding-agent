---
name: collect-opencode
description: 收集 OpenCode（开源项目，由 Anomaly 维护）的资料时使用：OpenCode 的官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 OpenCode 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 OpenCode 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/opencode/`（2026-12-01 建立） |
| 最后收集日期 | 2026-12-16（第三批） |

## 背景

2026-12-14 首轮收集时按官方仓库与文档核实：

- 仓库 `github.com/anomalyco/opencode`（MIT，默认分支 `dev`），2026-12-14 约 23.3 万 star；`sst/opencode` 会跳转到它。维护方为 Anomaly（SST 团队，创始人 Jay V、Frank Wang、Dax Raad）。描述「The open source coding agent.」
- 产品形态：终端 TUI（`opencode`）、桌面应用（BETA，`opencode-desktop` / Homebrew cask）、Web 界面（`opencode pair` 一次性链接）、IDE 集成（ACP 协议，`opencode acp`）、SDK 与客户端包。当前主线是 **V2**（`v2.x`，2026-09 起），另有 V1（`v1.19.x`）维护分支。
- 版本线：v1.0.0（2025-10-31，TUI 换成自研 OpenTUI）；v2.0.0 的 tag 出现在 2026-09-11 前后，但 GitHub 上没有对应 Release，V2 的发布说明在 Anomaly 的博客 `anoma.ly/notes/opencode-2-0`（2026-10-12）；站点 `opencode.ai/changelog` 从 v2.2.0 起逐版有页，仓库 `CHANGELOG.md` 只含 v2.0.26–v2.5.1（约 28 万字符，不作为一篇收）。
- 另有 Rust 写的终端客户端 `opencode-native`（Release 标签 `cli-rs-v*`，2026-12-08 起 preview）与内部组件 `process-daemon`。
- 商业化：`opencode.ai/console`（OpenCode Console）提供工作区、推理、预算策略与「其他 harness 接入」；订阅 OpenCode Go（$10/月）、Go Plus（$40/月）、Go Teams（$20/人/月）。`OpenCode Zen` 是早期的托管模型服务名，2026-01 的报道里仍使用。
- 用户日常使用，可以有实测记录（首批未提供，`exploration/` 为空）。
- `github.com/opencode-ai/opencode`（已归档，约 1.4 万 star）是另一个同名终端 agent 项目，收资料时不要混淆；生态侧常见第三方项目 `awesome-opencode/awesome-opencode`、`NoeFabris/opencode-antigravity-auth` 等，只在与跟踪产品直接相关时收。

## 收录范围

- 收：官网与文档（中文版优先）、仓库 README、按大版本的发布说明、Anomaly 官方博客、维护者访谈、专门写 OpenCode 的报道与实测、大规模使用 OpenCode 的企业工程博客（如 Cloudflare）。
- 更新日志（`CHANGELOG.md`、`opencode.ai/changelog` 逐版页面）不收、不翻译、不分析（用户 2026-12-16 决定）；GitHub Releases 中单独成篇的大版本发布说明仍按版本节点收。
- 文档只收核心机制类页面：agent、工具、压缩、权限、策略、技能、插件、命令、MCP、网页搜索、附件、指令、引用、快照、预热、模型、提供商、配置、CLI、ACP、Claude Agent、控制台（含预算）、企业版、V1 迁移、简介。安装细节、主题、键位、格式化、网络、故障排除、Console 的计费/成员/SSO/SCIM/API 参考、`build/` 下的 SDK 与插件开发文档（面向二次开发者的 API 手册）未收。
- 模型资料按 tracking.md 的「模型资料的收录原则」判断；OpenCode 的模型目录、变体、上下文上限写在 `docs/models` 与 `docs/providers` 里，属于产品行为，收。
- 源代码不存档，见 tracking.md 的「开源产品」；仓库里的 `AGENTS.md`、`CONTRIBUTING.md`、`packages/` 子目录 README 不收。
- 法律文档按 tracking.md 不收。

## 官方渠道

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 官网 | `opencode.ai`（多语言，`/zh` 为简体） | 产品页、下载 | 直接 curl；营销页内容少，一般只用于核对；changelog 不收 |
| 文档 | `opencode.ai/docs`，简体在 `/zh/docs` | 功能与配置说明 | **`https://opencode.ai/zh/docs/<path>.md` 直接返回该页的 Markdown 正文**（标题、代码块、`{title=}` 路径标签都在，链接为站内相对路径）；英文版把 `/zh` 去掉。正文也可从仓库 `services/site/src/docs/content/zh/*.mdx` 取，两边同源 |
| 文档的更新时间 | 仓库 `services/site/src/docs/content/zh/` | 文件最后提交日期与提交号 | `gh api "repos/anomalyco/opencode/commits?path=<path>&per_page=1"` |
| 代码仓库 | `github.com/anomalyco/opencode`，默认分支 `dev` | README（含 20 多种语言的 `README.<lang>.md`）；`CHANGELOG.md` 不收 | `raw.githubusercontent.com/anomalyco/opencode/dev/<path>`；README 收 `README.zh.md`（官方简体中文），英文版填 `altUrls` |
| GitHub Releases | `github.com/anomalyco/opencode/releases` | `v2.x`、`v1.19.x`、`cli-rs-v*`（opencode-native）、`process-daemon-v*`、`vscode-v*` 等标签 | `gh api repos/anomalyco/opencode/releases/tags/<tag> --jq .body`；收大版本节点与形态变化（v1.0.0、Rust 客户端 preview.1） |
| 安全公告 | `github.com/anomalyco/opencode/security/advisories/GHSA-*` | 官方仓库发布的安全公告（严重性、受影响版本、修复版本、报告者与正文） | `gh api repos/anomalyco/opencode/security-advisories/<GHSA-ID>` 取 description 与元数据；公告正文常不含元数据，写进收录说明与摘要 |
| 官方笔记 | `anoma.ly/notes/` | Anomaly 团队的架构文章，现有 `opencode-2-0`（2026-10-12）与 `opencode-reloaded`（2026-09-21） | 正文是逐词 span 的动效排版，需按词还原（见「已知问题」） |
| Changelog 站 | `opencode.ai/changelog`、`/changelog/<version>` | 逐版更新日志 | **不收、不翻译、不分析**（2026-12-16 决定）；不要抓取或更新 |
| Console | `opencode.ai/console`、`docs/console/*` | 工作区、推理网关、策略、预算、harness 接入 | 同文档；计费与成员管理等操作页不收 |
| 社区 | Discord、X（`@opencode`） | 公告与讨论 | 不作为资料；公司在 X 上的声明可写进媒体报道的收录说明 |

## 收集进度

第一批（2026-12-14）已收 34 篇：

- 官方文档 22 篇（中文版）：简介、Agents、工具、上下文压缩、权限、Policies、Skills、插件、MCP 服务器、指令、引用、快照、预热、模型、提供商、配置、CLI 简介、ACP、控制台简介、Harnesses、企业版、从 V1 迁移。
- 官方其他 5 篇：`README.zh.md`（2026-11-23 提交）、`anoma.ly` 的 OpenCode 2.0 与 OpenCode Reloaded、GitHub Release v1.0.0、`cli-rs-v0.1.0-preview.1`。
- 媒体 2 篇：TechCrunch 的 Console 泄露报道（2026-10-19）、Tech Funding News 的公司背景（2026-01-13，Wayback 快照）。
- 社区 5 篇：heyuan110 两周实测（2026-03-13）、zengineer 源码级架构分析（2026-04-09）、Cloudflare 的 AI 代码评审实践（2026-04-20）、Flavio Copes 的 Code Mode 解析（2026-10-17）、StepSecurity 的泄露事件分析（2026-10-18）。

第二批（2026-12-15）新增 4 篇，更新文档 2 篇（含补首批遗漏的 12-08 两条）：

- 官方 1 篇：GitHub 安全公告 GHSA-6rrh-crf8-pfvx（2026-12-12，OpenCode 2.x 通过 `/api/fs/read/` 的远程代码执行，报告者 christophetd，影响 `@opencode/cli` 2.0.0–2.2.6 之前，修复 2.2.6）。
- 社区 2 篇（首批遗漏，第二批检索补入）：Microsoft Security Blog 的 ClickFix 活动滥用 OpenCode 分析（2026-12-08，Sagar Patil、Ric Robielos、Microsoft Security Research）；OpenAgents 博客的 OpenCode 2.4.6 单任务逐步追踪（2026-12-08，7 次模型调用、46,982 输入 token、875 输出 token）。
- 媒体 1 篇：The New Stack 的持久 JavaScript REPL 试验报道（2026-12-14，Amanda Caswell；直接下载被 Cloudflare 拦截，用网页抓取工具取得正文）。
- 文档更新 2 篇：`docs/enterprise`（`updatedAt` `87d093b622`，2026-12-15：LiteLLM 多团队、`auth logout` 无交互终端、Azure/Vertex 身份、Portkey 开关、版本表）；`docs/providers`（`updatedAt` `baa97828b7`，2026-12-15：上下文上限重写、Azure/Vertex 组织配置与身份登录、Bifrost/Portkey 提供商、LiteLLM 多团队、`realtime` 字段、Vertex 默认 `global`）。
- 第二批判断未收：Cloud Security Alliance 的 ClickFix 研究笔记（2026-12-11，转述 Microsoft 报告，无新一手事实）；AITamer 的 GHSA-6rrh 解读（2026-12-14，文末标注由 bot 撰写，属 AI 生成的搬运）；Google 官方博客 Google AI Ultra 面向编程智能体的试点（2026-12-09，OpenCode 只在列表中出现，按模型资料规则不收）；opencode.asia、aicoder、tpsreport 等版本汇总站；Muse Ember 1.1 免费模型推广。行业综合候选（按「一个产品一个会话」未收）：Rob's Lab 的 Pi vs Hermes vs OpenCode 源码对比（2026-12-09，涉及 Pi 与 OpenCode）；SnackOnAI 的 OpenCode V2 源码分析（2026-11-14）。

第三批（2026-12-16）新增 6 篇：

- 官方文档 5 篇（中文版，补首批未收的核心机制页）：Claude Agent（2026-11-28，`updatedAt` `1a7af0f7ab`，源页标有 `noindex: true`）、命令（2026-11-28，`67cef7e6af`）、网页搜索（2026-11-28，`1a7af0f7ab`）、预算（2026-11-28，`1a7af0f7ab`）、附件（2026-12-05，`8fbc3def19`，最后提交为 12-05 文档结构整理）。
- 社区 1 篇：OrcaRouter 的《Microsoft: Fake PDF Viewer Ran OpenCode Unattended》（页面日期 2026-12-14，Rowan Sterling；分析 Microsoft 12-08 ClickFix 报告，区分已证实/推断/未说明，并引 THN 的域名注册日期、CSO 与 CloudSEK），`translation: 待翻译`。
- 其他官方渠道未发现新节点：GitHub Releases 最新仍是 2026-12-11 的 `process-daemon-v0.6.1`（v2 最新 tag 为 `v2.5.1`，2026-12-09），安全公告最新仍是已收的 GHSA-6rrh-crf8-pfvx，anoma.ly 无新笔记；更新日志按 2026-12-16 决定未抓取。
- 英文文档 2026-12-15/16 有新提交，中文版尚未跟进，本批未改：`8db90e8720`、`907357bdc1` 在 providers 增加 gateway model discovery（`discovery` 字段与 `openai`/`openrouter`/`litellm` 格式），enterprise 版本表加入对应行；`82c427994d` 在 mcp-servers 区分 `startup` 超时与请求等待工具的 2 秒上限；`c5d48e5230` 在 cli/tui 与 cli/config 说明 `/highlights` 的可用条件；`146d0b6a64` 给 cli/config 增加终端结果通知（OSC 7501）配置。等中文翻译提交后再按「原文更新」比对。
- 第三批判断未收：How-To Geek 的个人使用体验（2026-12-13，Umair Khurshid；偏观点与入门介绍，无新机制或实测数据）；Medium 2026-12-14 至 12-16 的本地模型、v1/v2 并排安装、技能与命令上下文成本等文章（教程或个人配置，正文 403）；dev.to 12-13 的 DeepSeek V4 配置教程（作者为 provider 运营者，教程向）与 pyvren 的 v2.4.4「Benchmark」文（1 分钟阅读、引流到站外、无实际数据）；TechGig 12-15（转述已收的 The New Stack 文章）；SOC Prime 12-15 等 ClickFix 后续稿（Microsoft 报告的转述）；CSDN 一批 AI/SEO 文章；Fello AI 12-16 对比页（SEO，403）；知乎 12-15 入门指南。行业综合候选：Vercel 的《9 best agent harnesses in 2026 compared》（涉及多个产品，按一个产品一个会话未收）。

以后待收：

1. 文档原文更新：按「原文更新」流程比对 `updatedAt` 中的提交号；`docs/config`、`docs/providers`、`docs/enterprise` 变动最频繁。本批记录的 2026-12-15/16 英文提交（providers、enterprise、mcp-servers、cli/config、cli/tui）待中文版更新后处理；`console/models`、`console/go` 同期也有模型名单变动，但这两页未收。
2. 新的版本节点：v2 系列的后续大版本、`cli-rs` 转正式版、`process-daemon` 首次进入文档时再看。
3. 未收的文档页：`themes`、`network`、`formatters`、`troubleshooting`、`cli/{config,tui,web,commands,providers,plugins,keybinds,theme}`、`build/*`、`console/{billing,members,models,providers,go,api/*,scim,sso,workspaces,websearch,harnesses/*}`，按分析需要再评估。
4. 取不到全文的：TowardsAI 的《OpenCode 2.0 Turned Your Coding Agent Into a Daemon》（403，无快照）、Medium（ai.sulat.com）的《How OpenCode went from zero to titan in eight months》（403，CDX 只有 307）、Medium 上的 `codexpedite` 评测（未尝试，疑为 AI 生成）；Medium 2026-12-15/16 两篇（本地 AI 的技能/命令上下文成本、v1 与 v2 并排运行）直接下载 403。
5. 判断后不收的评测站：deska.dev、swanbase.co、promptquorum、GILD、vdf.ai 的「OpenCode Review」类页面，内容为 SEO 横评或推广，且数字互相矛盾。
6. 行业综合候选（本会话按「一个产品一个会话」未收）：JetBrains 的《AI Coding Agents: Adoption Trends》（2026-08，含 OpenCode 7% 采用率）；知乎《「从夯到拉」2026 年 AI 编程工具全景测评》（数字停留在 2025 年，需核实是否值得）；Vercel 的《9 best agent harnesses in 2026 compared》。

## 媒体与社区检索

- 英文检索词：`opencode terminal coding agent`、`opencode.ai`、`OpenCode 2.0`、`OpenCode vs Claude Code`、`opencode code mode`、`opencode security breach`、`opencode architecture`
- 中文检索词：`OpenCode 编程 智能体`、`OpenCode 评测`、`OpenCode 2.0`
- 有实测或独立分析的作者：Bruce（heyuan110.com，两周实测）、LJ（zengineer.blog，源码分析）、Flavio Copes（Code Mode）、Ashish Kurmi（StepSecurity）、Cloudflare 工程博客。
- 一手报道：TechCrunch（Console 泄露，引公司声明与用户损失）、Tech Funding News（公司背景，2026-01）。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收；`OpenCode Review` 同题页面很多，先看有没有实测过程或原始数据。

## 已知问题

- **文档收中文版。** `https://opencode.ai/zh/docs/<path>.md` 返回官方中文 Markdown，`translation: 不需要`，英文页与 `.md` 地址填 `altUrls`。部分页面标题仍是英文（Agents、Skills、Policies、Harnesses、ACP、Intro），frontmatter 的 `title` 加了中文括注，正文不动。
- **文档日期取提交。** 文档页不标发布日期，`date` 取仓库 `services/site/src/docs/content/zh/` 下对应文件的最后提交日期（UTC），`updatedAt` 记提交号（如 `67cef7e6af`）。
- **代码块标题要改写。** 文档 Markdown 里代码块写作 ` ```jsonc title="opencode.jsonc" `；本站 Hugo 只认 `{title="…"}` 写法，且没有 `jsonc` 词法分析器（`jsonc + {title=}` 时标题会被静默丢掉），所以收集时统一改写为 ` ```json {title="…"} `。这一步只影响高亮与标题显示，代码内容不变。
- **组件渲染。** 文档源里的 `<Callout type="warning">`、`<Card>` 在 `.md` 接口里仍是原样，收成资料时转成带「**警告**：」「**提示**：」的引用块与链接行。
- **站内锚点。** 中文页的标题锚点与英文原页不同，页内 `](#anchor)` 链接会在对应标题后加 `{#anchor}` 显式固定；标题按中英文件逐一对齐后写入。
- **anoma.ly 的正文要按词还原。** 页面把每个词拆进 `span.j-word > span.j-piece`，行内还叠了 `aria-hidden` 的动效副本（不去掉会得到「hot hot hot reloading」）。做法：删掉 `aria-hidden`、`canvas`、`svg`，逐词拼接 `.j-piece`，保留其中的 `<a>`，再用 markdownify 转。脚本是临时的，用完不留在仓库。
- **文档站有 `.md` 接口。** 除文档外，`opencode.ai/changelog/<v>` 与 `/zh/docs/<path>` 都有对应的 `.md`（changelog 页的 `.md` 未必有），抓取前先试 `.md`，比 HTML 抽取干净。但中文翻译刚更新、站点尚未切到新译文时，`/zh/docs/<path>.md` 会返回英文（2026-12-15 `providers` 遇到，网页提示「此页面尚未翻译」而仓库 `zh/providers.mdx` 已是中文）；更新文档或取中文正文以仓库 `services/site/src/docs/content/zh/*.mdx` 为准，再按既有规则把 `/...` 链接改为 `https://opencode.ai/zh/docs/...`、给被页内或跨页锚点引用的中文标题补 `{#english-slug}`、转换代码块 `title` 与 `<Callout>`。
- **版本号分布。** GitHub Releases 里有 `v2.x` 与 `v1.19.x` 并存；`v2.0.0` 只有 tag 没有 Release；`CHANGELOG.md` 只覆盖 v2.0.26 之后。收版本节点时以 `v1.0.0`、`anoma.ly` 的 2.0 文章、`cli-rs` preview 为准，不要按 `v2.0.0` 找不到 Release 认为资料缺失。
- **抓取限制。** Tech Funding News 直接下载 403，用 Wayback 快照（`id_`）取 `.entry-content`；Medium（towardsai、ai.sulat.com）对 curl 与 Wayback 都拿不到正文，不收。Cloudflare 博客的图片是懒加载占位，`src` 是 `data:image/...`，要换回 `data-lightbox-src` 或 `_image?href=` 的原始地址再下载。

## 命名约定

- 官方文档：`YYYY-MM-DD-docs-<名称>`，日期取文件最后提交日期，如 `2026-11-28-docs-agents`、`2026-12-05-docs-migrate-v1`；ACP 用 `docs-cli-acp`，Harnesses 用 `docs-console-harnesses`。
- 官方文章与版本：`YYYY-MM-DD-opencode-2-0`、`YYYY-MM-DD-opencode-reloaded`、`YYYY-MM-DD-release-v1-0-0`、`YYYY-MM-DD-release-cli-rs-preview-1`、`YYYY-MM-DD-repo-readme`。
- 媒体：`YYYY-MM-DD-<媒体>-<主题>`，如 `2026-10-19-techcrunch-console-breach`。
- 社区：`YYYY-MM-DD-<作者或站点>-<主题>`，如 `2026-04-09-zengineer-architecture`。
