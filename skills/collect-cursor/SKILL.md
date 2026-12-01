---
name: collect-cursor
description: 收集 Cursor（Anysphere（据报道 2026 年被 SpaceX 收购））的资料时使用：Cursor 的官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 Cursor 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 Cursor 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/cursor/`（2026-12-01 建立） |
| 最后收集日期 | —（尚未收集） |

## 背景

以下内容来自 2026-12-01 选品时的检索摘要，多为二手资料，首轮收集时按官方资料核实并改写。

- AI IDE，在编辑器内提供 agent 模式，另有后台 agent（云端）、CLI 等形态。
- 据 2026-12-01 的检索摘要：SpaceX 于 2026-06 宣布以 600 亿美元全股票收购 Cursor 母公司 Anysphere（此前 SpaceX 已与 xAI 合并），多家报道称 2026-08 完成交割。首轮收集按一手报道核实。
- learning-personal-agent 跟踪的 Grok Bot 经 Cursor 交付；Grok Bot 的资料在那边收，这里只收与 Cursor 编程产品相关的部分。
- 用户日常使用，可以有实测记录。

## 收录范围

- 收：Cursor 博客、更新日志、文档，收购相关的一手报道（讲收购对 Cursor 产品与模型的影响），专门写 Cursor 的实测。
- Cursor 自研模型（如 Composer 系列）：随产品发布、讲明在 Cursor 中如何使用的收。
- 只讲 SpaceX 或 xAI 资本运作、不涉及 Cursor 产品的报道不收。
- 法律文档按 tracking.md 不收。

## 官方渠道

首轮收集时逐个确认地址与抓取方法，把「首轮确认」换成实际做法。

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 博客 | `cursor.com/blog` | 发布、研究、模型 | 首轮确认 |
| 更新日志 | `cursor.com/changelog` | 版本更新 | 首轮确认 |
| 文档 | `cursor.com/docs`（旧地址 `docs.cursor.com`） | 功能与配置 | 首轮确认 |
| 论坛 | `forum.cursor.com` | 官方公告与用户反馈 | 官方人员的公告帖归 official，用户帖按 community 判断 |

## 媒体与社区检索

- 英文检索词：`Cursor AI editor agent`、`Cursor background agent`、`Cursor SpaceX acquisition`、`Cursor Composer model`
- 中文检索词：`Cursor 编辑器 实测`、`Cursor 收购`
- 重点媒体与作者：首轮收集后补充。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

（首轮收集后补充：页面结构、抓取限制、日期取法、同一篇文章的多个地址等。）

## 命名约定

（首轮收集后补充本产品特有的 slug 约定。）
