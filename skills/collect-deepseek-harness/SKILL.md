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
| 最后收集日期 | —（尚未收集） |

## 背景

以下内容来自 2026-12-01 选品时的检索摘要，多为二手资料，首轮收集时按官方资料核实并改写。

- 开源编程智能体框架 dsh（据检索结果为 MIT 许可），核心是插件系统：模型、工具、UI、agent 循环都可以替换。用 `npx @deepseek-ai/dsh web` 启动浏览器界面，另有 headless 模式与 Python SDK。
- dsh-superagent：基于 dsh 的研究原型，据报道 2026-11 开源，是围绕单个 GitHub 仓库工作的主动式编程智能体，router-worker 架构。
- learning-personal-agent 2026-11-06 评估过 Super-agent，以「面向代码仓库与团队」为由未纳入；在本笔记中正属于范围之内。
- 二手资料对它的来历说法不一（DeepSeek 官方项目还是社区维护），发布日期也不一致；以官方仓库为准。`deepseekdocs.com` 是否官方站点待核实，核实前不当作官方资料。
- 用户之后会安装试用，届时有实测记录。

## 收录范围

- 收：官方仓库 README 与文档、发布说明、DeepSeek 官方公告中讲 dsh 的部分、dsh-superagent 的仓库与技术报告、专门写 dsh 的报道与实测。
- DeepSeek 模型发布：只收明确讲 dsh 或在 dsh 中使用方式的部分。
- 源代码不存档，见 tracking.md 的「开源产品」。
- 法律文档按 tracking.md 不收。

## 官方渠道

首轮收集时逐个确认地址与抓取方法，把「首轮确认」换成实际做法。

| 渠道 | 地址 | 内容 | 抓取方法 |
| --- | --- | --- | --- |
| 代码仓库 | `github.com/deepseek-ai/deepseek-harness`（据检索结果，首轮核实） | README、文档、Releases | 首轮确认 |
| npm 包 | `@deepseek-ai/dsh` | 版本记录 | 只用于核对版本与日期，不单独成篇 |
| dsh-superagent | 仓库地址首轮核实 | README、技术报告 | 首轮确认 |

## 媒体与社区检索

- 英文检索词：`DeepSeek Harness dsh`、`dsh-superagent`、`deepseek-harness plugin`
- 中文检索词：`DeepSeek Harness`、`dsh 智能体`、`DeepSeek 编程智能体 框架`
- 重点媒体与作者：首轮收集后补充。
- 检索结果中的 SEO 横评站、AI 生成的「Best AI coding agents 2026」类榜单不收（2026-12-01 选品时见到大量此类页面，排名和模型版本互相矛盾）。

## 已知问题

（首轮收集后补充：页面结构、抓取限制、日期取法、同一篇文章的多个地址等。）

## 命名约定

（首轮收集后补充本产品特有的 slug 约定。）
