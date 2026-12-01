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
| 最后收集日期 | —（尚未收集） |

## 背景

以下内容来自 2026-12-01 选品时的检索摘要，多为二手资料，首轮收集时按官方资料核实并改写。

- Anthropic 的编程智能体，形态包括终端 CLI、IDE 插件、桌面与 Web（claude.ai/code）、Slack 集成，以及 Claude Agent SDK。
- 用户日常使用，可以有实测记录。
- 据 2026-12-01 的检索摘要，多份横评把它列为终端编程智能体的第一梯队；这类排名来自二手博客，只作检索线索。

## 收录范围

- 收：Claude Code 的发布与更新公告、官方文档、更新日志、Anthropic 工程博客中讲 Claude Code 或 agent harness 设计的文章、专门写 Claude Code 的报道与实测。
- Claude Agent SDK：讲它作为 Claude Code 内核、或基于它构建编程智能体的资料收；只讲通用 agent 开发的不收。
- Claude 模型发布：按 tracking.md 的模型原则，只收明确说明与 Claude Code 相关的部分。
- 其他 Anthropic 产品（Claude Cowork、Claude Duet 等）不收；Claude Duet 在 learning-personal-agent 中跟踪。
- 法律文档按 tracking.md 不收。

## 官方渠道

首轮收集时逐个确认地址与抓取方法，把「首轮确认」换成实际做法。

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 官方文档 | `code.claude.com/docs`（旧地址 `docs.anthropic.com/en/docs/claude-code`） | 功能、配置、权限、hooks、MCP、子 agent、skills | 首轮确认 |
| 更新日志 | `github.com/anthropics/claude-code` 的 `CHANGELOG.md` | 版本更新 | 首轮确认 |
| 新闻与博客 | `anthropic.com/news`、`claude.com/blog` | 发布公告 | 首轮确认 |
| 工程博客 | `anthropic.com/engineering` | harness、上下文工程、agent 设计 | 首轮确认 |

## 媒体与社区检索

- 英文检索词：`Claude Code`、`Claude Code review`、`Claude Code hooks`、`Claude Agent SDK`
- 中文检索词：`Claude Code 实测`、`Claude Code 使用`
- 重点媒体与作者：首轮收集后补充。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

（首轮收集后补充：页面结构、抓取限制、日期取法、同一篇文章的多个地址等。）

## 命名约定

（首轮收集后补充本产品特有的 slug 约定。）
