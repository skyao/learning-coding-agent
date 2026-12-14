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
| 最后收集日期 | 2026-12-13（首轮，41 篇） |

首轮按用户 2026-12-13 的决定「精选约 40 篇」：官方博客 26 篇（2026 年为主，含 harness、云 agent、安全、路由、模型等主题）、官方文档 12 页、改名公告 1 篇、媒体 2 篇。更新日志、2023–2025 年博客与其余文档列为待收，见文末。

## 背景（2026-12-13 按一手资料核实）

- 2026-04-21 宣布与 SpaceXAI 合作训练模型；2026-06-16 SpaceX 宣布以 600 亿美元全股票收购 Anysphere（Reuters 一手报道，2026-12-13 访问返回 401，未入库）；2026-08-14 收购完成，Cursor 官方博客同日发文确认（`2026-08-14-cursor-joins-spacex`）。
- **2026-11-30 改名为 Grok Build**（`grok.com/news/cursor-is-now-grok-build`）：Cursor 成为 Grok Build 桌面应用，原来的 Grok Build TUI 成为配套终端产品、底层换成 Cursor 的 agent harness。TUI 原名是 SpaceXSI 自 2026-05 起的终端编程 agent，两套产品合并。
- 品牌统一后：博客仍在 `cursor.com/blog`（导航已换 Grok 品牌），文档迁到 `docs.grok.com/build`（`cursor.com/docs` 301 跳转），发布页在 `grok.com/news`，更新日志导航指向 `grok.com/product/build/changelog`。文档正文里产品名已统一写成 Grok Build，配置目录仍大量沿用 `.cursor/`。
- 据 Quartz 时间线（2026-12，原站 403、未入库）：OpenAI 曾在 8 月切断 Cursor 的模型供应，12 月 2 日又达成新协议恢复。这条只有二手来源，引用前需找一手公告。
- learning-personal-agent 跟踪的 Grok Bot 经 Cursor 交付；Grok Bot 的资料在那边收，这里只收与 Cursor 编程产品相关的部分。`grok.com` 的品牌新闻只收直接讲 Cursor/Grok Build 产品的。
- 用户日常使用，可以有实测记录（首轮未收到实测材料）。

## 收录范围

- 收：Cursor/Grok Build 的博客（产品、研究、公司类）、文档中描述机制与配置的页面、更新日志、收购与改名的一手公告、专门写 Cursor 的媒体实测与一手报道。
- Cursor 自研模型（Composer 系列，及改名后的 Grok 4.x 相关文章）：随产品发布、讲明在 Cursor 中如何使用的收；只讲模型能力与跑分的不收。
- 官方客户案例（`/blog/topic/customers`）、合规认证（AIUC-1、Gartner MQ）、CFO Council 类内容：属营销，首轮未收，下一轮按「是否有可核对的产品细节」逐篇判断。
- 只讲 SpaceX 或 xAI 资本运作、不涉及 Cursor 产品的报道不收；技术基础设施博客（MoE kernel、warp decode、regex 索引）首轮未收，可作为候选由用户决定。
- 法律文档按 tracking.md 不收。

## 官方渠道

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 博客 | `cursor.com/blog` | 发布、研究、公司 | 直接下载（浏览器 UA）；正文用 `extract.py` 默认选择器即可。`sitemap.xml` 有全部历史文章但**不含最近几篇**，新文章从 `/blog` 首页与 `/blog/topic/{product,research,company,ideas}` 补；`/blog/page/N` 不生效 |
| 更新日志 | `cursor.com/changelog` | 版本更新，每条一个地址 `/changelog/<slug>` | 列表页分页 `/changelog/page/N`（2026-12 时 10 页覆盖 2026-04 至 2026-12），列表页只展开首条正文，其余条目需逐页抓。版本号与日期在列表页可读 |
| 文档 | `docs.grok.com/build`（旧 `cursor.com/docs` 301） | 两套产品文档：`/build`（TUI/CLI）与 `/build/agents-window`（桌面端 Agents Window），另有 `/build/agents-window/agent-sdk`、`/build/agents-window/origin`、`/build/features/*` | **页面地址加 `.md` 直接取 Markdown**，最省事；`.md` 开头是一行小节面包屑（`#### Agent`）和唯一一级标题，原页面不标日期 |
| 新闻页 | `grok.com/news/<slug>` | 改名、品牌级发布 | 直接下载，`extract.py 'article div.prose'`；页面里的产品界面演示是脚本渲染的假界面，抽取后剩零散文字，需删 |
| 论坛 | `forum.cursor.com` | 官方公告与用户反馈 | Discourse：帖子地址加 `.json` 取 `post_stream.posts[0].cooked`；`staff`/`admin` 为真即官方帖，归 `official/`。官方公告帖常是新闻页的摘要版，按重复处理，列入 `altUrls` |

## 媒体与社区检索

- 英文检索词：`Cursor AI editor agent`、`Cursor background agent`、`Cursor SpaceX acquisition`、`Cursor Composer model`、`Grok Build Cursor rebrand`、`Cursor security incident Fireworks`。
- 中文检索词：`Cursor 编辑器 实测`、`Cursor 收购`、`Cursor 改名 Grok Build`。
- 已见可用媒体：TechCrunch（Russell Brandom 的产品报道，有采访与数字）、BleepingComputer（安全事件，技术细节完整）、The Hacker News（安全事件）。
- 付费墙与拦截：Business Insider 正文需订阅；Reuters 返回 401；Bloomberg 付费墙；Quartz 返回 403，Wayback 快照只有 45 KB 的错误页。这些不绕过，改用转载或换来源，仍不可得就不收。
- SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

- **博客页抽取**：`extract.py` 结果要删三样——`[Blog](/blog) / [topic](...)` 导航行、全部作者头像（`![](.../assets/avatars/...)`，有时是 `[![](...)](...)` 形式，需先解码再匹配）、`Author · N min read` 行（保留作者名）。图片地址是 `/marketing-static/_next/image?url=<URL 编码>` 代理，先 `urllib.parse.unquote` 还原再交给 `localize_images.py`。正文里的图常把浅色、深色两张并排放在同一行，成对下载即可。
- **Mux 视频取不到**：`cursor-3`、`projects`、`agent-sdk`、`agent-computer-use`、`self-driving-codebases`、`projects-multiplayer` 等页的演示视频是 `<figure>` 里的 `background-image: url(https://image.mux.com/<id>/thumbnail...)`，`extract.py` 与 `figures.py` 都不输出。按图所在位置补一行 `[视频：…](https://stream.mux.com/<id>.m3u8)`；`projects-multiplayer` 等处还有脚本渲染的示意图，抽取后只剩重复标签文字，照录并在收录说明写明。
- **改名前后名称混用**：同一页面里可能同时出现 Cursor、Grok Build、SpaceXSI（SpaceX Super Intelligence）；原文怎么写就怎么存，摘要里按当时名称写，不改写原文。
- **文档默认态与版本门槛**：`sandbox.json`、权限、subagents 等页大量写「需 Grok Build 3.xx 及以上」，摘要引用时要连版本号一起写，不能只写默认值。
- **论坛 JSON 限流**：连续请求会返回 429（`cloud_60_secs_limit`），隔几秒重试即可。
- **改名前后的文档入口**：`docs.cursor.com` 的旧地址尚未逐一确认是否仍可用；首轮全部以 `docs.grok.com/build` 为准。

## 命名约定

- 博客：`YYYY-MM-DD-<标题关键词>`，如 `2026-04-30-improving-agent-harness`、`2026-09-23-token-efficiency-long-runs`；同一天两篇时用各自不同的关键词，不靠 `-2` 区分。
- 文档：`<收集日期>-doc-<主题>`，如 `2026-12-13-doc-run-modes`、`2026-12-13-doc-sandbox`；文档不标日期，`date` 取收集日期并在 `dateNote` 写明。
- 媒体与公告：`YYYY-MM-DD-<事件关键词>`，如 `2026-11-14-breach-claude-code-extension`。

## 待收（下一轮）

- 更新日志：2026-04-24 至 2026-12-07 的约 100 条（`/changelog/page/1..10`），以及更早的页面；建议按版本节点（3.0、3.5、3.6、3.7、4.0）合并成少量页面，而不是逐条建页。
- 2023–2025 年博客：`2-0`（Cursor 2.0 与 Composer 首发）、`composer`、`composer-1-5`、`cli`、`plan-mode`、`debug-mode`、`cloud-agents`、`agent-best-practices`、`hooks-partners`、`new-plugins`、`marketplace`、`app-stability`、`cursorbench`、`fast-regex-search`、`secure-codebase-indexing`、`semsearch`、`codex-model-harness`、`shadow-workspace` 等。
- 文档：`/build/agents-window/origin`（代码托管与 PR）、`/build/agents-window/configuration/worktrees`、`/build/agents-window/reference/permissions`、`/build/agents-window/extension-api`、`/build/agents-window/models-and-pricing`、`/build/features/*`（TUI 的 agent messaging、sandbox、workflows）等。
- 媒体：收购完成的一手报道（Reuters/Bloomberg 付费墙或 401）、改名的独立报道（Business Insider 付费墙、9to5Mac 只是复述公告）、OpenAI 关于 Cursor 模型供应的公告（`openai.com/blog/our-decision-on-cursor-following-its-acquisition-by-spacex`，属另一厂商的官方帖，是否收与放哪个目录需用户决定）。
