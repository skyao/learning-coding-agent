---
name: collect-antigravity
description: 收集 Google Antigravity（Google）的资料时使用：Google Antigravity 的官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 Google Antigravity 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 Google Antigravity 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P1（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/antigravity/`（2026-12-01 建立） |
| 最后收集日期 | —（尚未收集） |

## 背景

以下内容来自 2026-12-01 选品时的检索摘要，多为二手资料，首轮收集时按官方资料核实并改写。

- Google 的 agent 优先开发平台。2026-05 I/O 发布 Antigravity 2.0，包括桌面 app、IDE、CLI、SDK，各形态共用同一个 agent harness。
- Gemini CLI：2026-05-19 宣布迁移到 Antigravity CLI，据报道个人用户 2026-06-18 停止服务。
- Jules：据报道 2026-12-31 停止服务，后台自主执行能力并入 Antigravity；只读期限各家报道不一致。
- 用户暂不使用，只做观察（2026-12-01 决定），没有实测记录。

## 收录范围

- 收：Antigravity 的发布与更新公告、官方文档、更新日志、专门写 Antigravity 的报道与实测。
- Gemini CLI 与 Jules：收讲它们并入 Antigravity 的官方公告与一手报道，以及说明其设计、对理解 Antigravity 来历有帮助的少量官方资料；它们各自的历史版本更新不逐一收。
- Gemini 模型发布：只收明确讲 Antigravity 的部分。
- P1 产品收集频率低于 P0，用户安排时再收。
- 用户不使用，目录下不建 `exploration/`；以后用户开始试用时再按 section-templates.md 补建。
- 法律文档按 tracking.md 不收。

## 官方渠道

首轮收集时逐个确认地址与抓取方法，把「首轮确认」换成实际做法。

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 官网 | `antigravity.google` | 产品介绍、下载、文档 | 首轮确认 |
| 开发者博客 | `developers.googleblog.com` | 发布与迁移公告（如 Gemini CLI 迁移，2026-05-19） | 首轮确认 |
| Jules | `jules.google` | 停止服务公告 | 首轮确认 |

## 媒体与社区检索

- 英文检索词：`Google Antigravity`、`Antigravity CLI`、`Jules shutdown Antigravity`、`Gemini CLI Antigravity migration`
- 中文检索词：`Google Antigravity 实测`
- 重点媒体与作者：首轮收集后补充。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

（首轮收集后补充：页面结构、抓取限制、日期取法、同一篇文章的多个地址等。）

## 命名约定

（首轮收集后补充本产品特有的 slug 约定。）
