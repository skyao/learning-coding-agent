---
name: collect-codex
description: 收集 OpenAI Codex（OpenAI）的资料时使用：OpenAI Codex 的官方渠道、抓取方法、收录范围与已知问题。与 collect-sources 配合使用，通用流程与页面规则见 collect-sources。
---

# 收集 OpenAI Codex 资料

通用流程、页面模板与翻译规则见 `skills/collect-sources/SKILL.md`。本文件只记录 OpenAI Codex 特有的内容；与通用规则冲突时，以本文件为准。

## 状态

| 项目 | 值 |
| --- | --- |
| 优先级 | P0（见 `skills/collect-sources/references/tracking.md`） |
| 产品目录 | `content/zh-cn/docs/codex/`（2026-12-01 建立） |
| 最后收集日期 | —（尚未收集） |

## 背景

以下内容来自 2026-12-01 选品时的检索摘要，多为二手资料，首轮收集时按官方资料核实并改写。

- OpenAI 的编程智能体，形态包括开源 CLI（据检索结果为 Apache-2.0）、IDE 插件、云端任务、macOS 桌面 app（2026-02 发布）和 ChatGPT 移动端（2026-05 预览）。
- 用户日常使用，可以有实测记录。
- 「Codex」这个名字 2021 年曾用于一个代码模型，与现在的编程智能体不是同一个产品；2021 年的 Codex 模型资料不收。

## 收录范围

- 收：Codex 的发布与更新公告、官方文档、更新日志、开源仓库的发布说明、专门写 Codex 的报道与实测。
- GPT 模型发布：只收明确说明为 Codex 训练或优化的模型（如 codex 系列模型）的资料，按 tracking.md 的模型原则判断。
- 据报道 OpenAI 在做整合 ChatGPT、Codex、Atlas 的桌面「超级应用」：讲到 Codex 形态变化的部分收，只讲 ChatGPT 或 Atlas 的不收。
- 法律文档按 tracking.md 不收。

## 官方渠道

首轮收集时逐个确认地址与抓取方法，把「首轮确认」换成实际做法。

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 官方文档 | `developers.openai.com/codex` | 功能、配置、云端环境、AGENTS.md | 首轮确认 |
| 开源仓库 | `github.com/openai/codex`（Releases、文档目录） | CLI 发布说明 | 首轮确认 |
| 新闻 | `openai.com/index/` | 发布公告（如 2026-04-16「Codex for almost everything」） | 首轮确认 |
| 更新日志 | `developers.openai.com/codex/changelog` | 版本更新 | 首轮确认地址 |

## 媒体与社区检索

- 英文检索词：`OpenAI Codex agent`、`Codex CLI`、`Codex app`、`Codex cloud`
- 中文检索词：`OpenAI Codex 编程`、`Codex CLI 实测`
- 重点媒体与作者：首轮收集后补充。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

（首轮收集后补充：页面结构、抓取限制、日期取法、同一篇文章的多个地址等。）

## 命名约定

（首轮收集后补充本产品特有的 slug 约定。）
