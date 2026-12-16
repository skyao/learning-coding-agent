# 跟踪清单

## 什么算编程智能体

能自主完成多步编程任务的智能体：理解代码库，规划修改，调用工具（读写文件、执行命令、运行测试、操作 Git），根据结果迭代，直到交付可用的改动。判断时看五个方面，不要求全部具备：

| 方面 | 问题 |
| --- | --- |
| 自主执行 | 能否在少量指令下完成多步任务，而不只是逐行补全或单轮问答 |
| 工具使用 | 能否读写文件、执行命令、运行测试、操作 Git 与外部工具 |
| 代码库上下文 | 能否理解整个仓库，管理长任务的上下文 |
| 运行方式 | 在本地终端或 IDE 里运行，还是在云端异步运行；能否后台、并行 |
| 开发者控制 | 权限、审批、沙箱、审计与回滚如何设计 |

只做代码补全的产品、只做代码评审的 bot、不写代码的通用智能体不在范围内。生成整个应用的平台（Lovable、v0 等）暂不纳入，放在观察列表。新产品是否纳入由用户决定（2026-12-01 定下）。

## 关注重点

这份笔记分析编程智能体的技术实现，以及围绕技术实现的产品形态和商业模式。筛选资料时，优先收能说明「它怎么工作、做成什么样、怎么收费和扩张」的内容。用户关心的一个核心问题是 harness 的设计：同样的模型，不同的 agent 循环、工具集、上下文管理和扩展机制，做出的产品差别在哪里。

## 不收的资料类型

- 法律类文档：服务条款、隐私政策、开发者或平台条款、隐私声明等，一律不收。帮助文档中引用条款的句子照常保留，链接保留。
- 更新日志：CHANGELOG.md、文档站的 changelog 页、按版本汇总的更新日志合辑（如 Antigravity changelog、Codex changelog、Cursor changelog 合辑）一律不收集，也不翻译、不分析（用户 2026-12-16 决定，量太大）；已收的更新日志页于 2026-12-16 移除。单独成篇的版本发布说明、功能更新公告（如 GitHub Releases 中的单个大版本、官方博客的版本文章、claude.com/changelog/<slug> 单篇更新页）不属此类，仍按普通官方资料判断是否收。
- 没有实证的说法：个人在社交媒体或论坛上的说法，一手帖子或证据取不到，只能看到聚合站、SEO 站的转述，且厂商未确认的，不收，也不建占位页。
- 边缘资料：从已收资料中链接出去、只补充操作细节的子页面（如安装、计费、取消订阅等通用帮助页），以及代码仓库子目录的 README，默认不收。确有新信息时在报告中列出，由用户决定。
- 源代码本身不作为资料存档。开源产品的设计说明、架构文档、更新日志、发布说明照常收；需要源码阅读的分析由社区文章或用户实测提供。

## 开源产品

OpenCode、DeepSeek Harness、Pi 是开源项目，官方资料多在代码仓库里：

- 发布说明（GitHub Releases 中的单个版本）：按版本节点收，不逐个小版本建页，一个大版本（如 1.0）可以作为一篇，`date` 取发布说明的日期。CHANGELOG.md 等更新日志按「不收的资料类型」不收集、不翻译、不分析（用户 2026-12-16 决定）。
- 仓库根目录的 README、项目文档站的设计与架构页：作为官方资料收，`updatedAt` 记收集时对应的提交或版本。
- 维护者的个人博客、访谈：维护者是厂商一方，自己发布的归 `official/`，见 source-types.md。

## 音视频资料

播客、视频、演讲等音视频资料，只有在有官方文字稿（或节目页本身就是完整文字）时才收，按文字稿全文存档，`fidelity` 用「字幕整理」或「全文」。没有文字稿的不收，不自行转写音频。

## 占位

已知存在、但内容尚未发布或尚未取得的资料，可以先建「仅链接」页面占位，`date` 按已知信息填写并在 `dateNote` 说明，之后取得内容时补全。

## 模型资料的收录原则

这份笔记关注编程智能体，不关注模型本身。模型发布、模型卡、基准评测等资料，只有在明确与编程智能体相关时才收录，例如：

- 文章说明模型专门为某个编程智能体训练或优化（如专用编码模型随产品发布）。
- 文章说明编程智能体在运行时如何选择或切换模型，例如按任务类型、订阅档位选用不同模型，或多模型路由。
- 基准评测以 agent 的形式运行（如 Terminal-Bench、SWE-bench 的 agent 赛道），并写明所用的 harness。

只介绍模型能力、跑分、开放权重、API 价格的文章不收，即使模型与某个编程智能体同属一家厂商。文章只顺带一句提到某个编程智能体的，也不收，在本轮报告中列出，由用户判断。

所有产品都遵循这条原则；产品 skill 只能在此基础上列出具体判断，不能放宽。

## 跟踪的产品

每个产品的来源渠道、抓取方法、收录范围、已知问题和最后收集日期，写在该产品自己的 skill 中。收集某个产品时，先读它的 skill。

优先级由用户 2026-12-01 决定：

- **P0**：重点关注。用户日常使用 Claude Code、Codex、Cursor、OpenCode；DeepSeek Harness 和 Pi 用户之后会安装试用。这六个产品以后会有实测记录（`exploration/`），目前暂无实测记录（2026-12-15 用户确认）。
- **P1**：只做观察。收官方与媒体、社区资料，用户暂不使用，没有实测。

| 优先级 | 目录 | 产品 | 厂商 | 产品 skill |
| --- | --- | --- | --- | --- |
| P0 | claude-code | Claude Code | Anthropic | `skills/collect-claude-code/SKILL.md` |
| P0 | codex | OpenAI Codex | OpenAI | `skills/collect-codex/SKILL.md` |
| P0 | cursor | Cursor | Anysphere（据报道 2026 年被 SpaceX 收购） | `skills/collect-cursor/SKILL.md` |
| P0 | opencode | OpenCode | 开源项目（据报道由 Anomaly 维护） | `skills/collect-opencode/SKILL.md` |
| P0 | deepseek-harness | DeepSeek Harness（dsh，含 dsh-superagent） | DeepSeek | `skills/collect-deepseek-harness/SKILL.md` |
| P0 | pi | Pi | Earendil（2026-04-08 收购，作者 Mario Zechner 加入；MIT 开源） | `skills/collect-pi/SKILL.md` |
| P1 | antigravity | Google Antigravity（含已并入的 Gemini CLI 与 Jules） | Google | `skills/collect-antigravity/SKILL.md` |

厂商一栏的归属信息来自 2026-12-01 的检索摘要，首轮收集时按官方资料核实后更新。

新增产品时：用户同意纳入后，按 [product-skill-template.md](product-skill-template.md) 新建 `skills/collect-<product>/SKILL.md`，在上表加一行，再按 section-templates.md 建目录。

## 候选产品

用户 2026-12-01 决定：以下产品只记录，不收资料、不建目录，列在笔记的观察列表页 `content/zh-cn/docs/watchlist.md`，不在这里重复。收集中发现候选产品的重大变化（发布大版本、被收购、停止服务），写进本轮报告并更新观察列表页的「近况」。收集中发现的新产品，先写进报告，由用户决定是否加入观察列表。

## 已评估、未纳入的产品

| 产品 | 厂商 | 决定日期 | 原因 |
| --- | --- | --- | --- |
| Roo Code | Roo Code | 2026-12-01 | 据检索结果 2026-05 已归档，团队转做 Roomote；用户同意不收 |
| Gemini CLI | Google | 2026-12-01 | 2026-05 起迁移到 Antigravity CLI，不单独建目录；相关资料按 Antigravity 的产品 skill 收进 antigravity 目录 |
| Jules | Google | 2026-12-01 | 据报道 2026-12-31 停止服务，能力并入 Antigravity；不单独建目录，相关资料收进 antigravity 目录 |

## 行业综合（industry）

- 检索词：`AI coding agent comparison`、`coding agent benchmark harness`、`Claude Code vs Codex`、`terminal coding agent`、`编程智能体 对比`、`AI 编程 评测`
- 收录条件：比较或评测两个及以上跟踪产品，或讨论编程智能体整体的形态、架构、harness 设计与安全。
- 基准榜单（Terminal-Bench、SWE-bench 等）：收榜单方发布的方法说明与带 harness 信息的结果文章；榜单页本身会持续变化，只在有说明文字时收。
- 最后收集日期：2026-12-15
