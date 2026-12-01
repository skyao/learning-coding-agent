---
name: collect-opencode
description: 收集 OpenCode（开源项目（据报道由 Anomaly 维护））的资料时使用：OpenCode 的官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 OpenCode 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 OpenCode 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/opencode/`（2026-12-01 建立） |
| 最后收集日期 | —（尚未收集） |

## 背景

以下内容来自 2026-12-01 选品时的检索摘要，多为二手资料，首轮收集时按官方资料核实并改写。

- 开源终端编程智能体（据检索结果为 MIT 许可），可接入多家模型，也有桌面与 IDE 形态。
- 据 2026-12-01 的检索摘要，是 GitHub 上 star 增长最快的编程智能体之一；维护方此前为 SST 团队，据报道现在由 Anomaly 维护。首轮收集核实仓库地址与维护方。
- 用户日常使用，可以有实测记录。

## 收录范围

- 收：官网与文档、仓库 README 与设计文档、按大版本的发布说明、维护者的博客与访谈、专门写 OpenCode 的报道与实测。
- 同名项目要区分：曾有另一个同名的终端 agent 项目（后改名），首轮收集时确认边界，写进「已知问题」。
- 源代码不存档，见 tracking.md 的「开源产品」。
- 法律文档按 tracking.md 不收。

## 官方渠道

首轮收集时逐个确认地址与抓取方法，把「首轮确认」换成实际做法。

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 官网与文档 | `opencode.ai`、`opencode.ai/docs` | 功能、配置、模型接入 | 首轮确认 |
| 代码仓库 | `github.com/sst/opencode`（首轮核实是否已迁移） | README、Releases | 首轮确认 |

## 媒体与社区检索

- 英文检索词：`opencode terminal coding agent`、`opencode.ai`、`OpenCode vs Claude Code`
- 中文检索词：`OpenCode 编程 智能体`
- 重点媒体与作者：首轮收集后补充。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

（首轮收集后补充：页面结构、抓取限制、日期取法、同一篇文章的多个地址等。）

## 命名约定

（首轮收集后补充本产品特有的 slug 约定。）
