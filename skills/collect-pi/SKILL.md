---
name: collect-pi
description: 收集 Pi（开源项目（Mario Zechner，2026-04 起随作者加入 Earendil））的资料时使用：Pi 的官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 Pi 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 Pi 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/pi/`（2026-12-01 建立） |
| 最后收集日期 | —（尚未收集） |

## 背景

以下内容来自 2026-12-01 选品时的检索摘要，多为二手资料，首轮收集时按官方资料核实并改写。

- 极简的终端编程智能体，只内置 read、write、edit、bash 四个工具，系统提示词与上下文尽量精简，功能靠扩展添加。
- monorepo pi-mono 中还有统一 LLM API（pi-ai）、agent 运行时、终端 UI 库和 Slack 桥接 pi-mom。OpenClaw 基于 Pi 的组件构建（OpenClaw 在 learning-personal-agent 中判定不收）。
- 据 2026-12-01 的检索摘要：2026-04 作者加入 Earendil（Armin Ronacher 联合创办），代码迁到 `github.com/earendil-works/pi`，npm 包从 `@mariozechner/pi-coding-agent` 改为 `@earendil-works/pi-coding-agent`；0.99 加入 MCP，2026-10-01 发布 1.0。这些日期与版本待官方核实。
- 用户之后会安装试用，届时有实测记录。

## 收录范围

- 收：仓库 README 与文档、按大版本的发布说明、作者博客中讲 Pi 设计的文章（作者是厂商一方，归 official）、Earendil 的相关公告、专门写 Pi 的报道与实测。
- 讲 OpenClaw 的资料：只收讲 OpenClaw 如何基于 Pi 构建的部分；只讲 OpenClaw 产品本身的不收。
- 「Pi」是常见词（Inflection 的 Pi 聊天机器人、树莓派等），检索时要带 coding agent、Mario Zechner、Earendil 或 pi-mono。
- 源代码不存档，见 tracking.md 的「开源产品」。
- 法律文档按 tracking.md 不收。

## 官方渠道

首轮收集时逐个确认地址与抓取方法，把「首轮确认」换成实际做法。

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 代码仓库 | `github.com/earendil-works/pi`（旧仓库 `github.com/badlogic/pi-mono`） | README、文档、Releases | 首轮确认 |
| 作者博客 | `mariozechner.at` | 设计说明 | 首轮确认 |
| Earendil | `earendil.com`（首轮核实） | 公司公告 | 首轮确认 |

## 媒体与社区检索

- 英文检索词：`pi coding agent Mario Zechner`、`pi-mono`、`earendil pi coding agent`
- 中文检索词：`Pi 编程智能体`
- 重点媒体与作者：首轮收集后补充。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

（首轮收集后补充：页面结构、抓取限制、日期取法、同一篇文章的多个地址等。）

## 命名约定

（首轮收集后补充本产品特有的 slug 约定。）
