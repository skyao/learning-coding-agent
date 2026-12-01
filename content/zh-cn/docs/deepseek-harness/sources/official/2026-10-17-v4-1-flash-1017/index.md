---
title: "DeepSeek V4.1 Flash 新版本：许愿式编程一键成真"
linkTitle: "V4.1 Flash 1017 公告"
date: 2026-10-17
sourceUrl: "https://api-docs.deepseek.com/zh-cn/news/news261017"
altUrls: ["https://api-docs.deepseek.com/news/news261017"]
author: "DeepSeek"
publisher: "DeepSeek"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-01
tags: [模型, 功能更新, 开放与价格]
products: [deepseek-harness]
dateNote: "页面不标日期，date 取地址中的日期 261017，与正文所述版本号 V4.1-Flash-1017 一致。"
---

{{< source-info >}}

**收录说明**：DeepSeek API 文档站的模型发布公告（中文版）。按 tracking.md「模型资料的收录原则」收录：正文写明此次模型着重针对 DeepSeek Harness 等框架优化、要求升级到 DeepSeek Harness 0.2.1-rc.1 及以上，并说明 Harness 中经由服务端工具调用的 Search/Fetch 接口开始计费。用 extract.py 从直接下载的页面抽取；删去页首「打开 Markdown」链接和标题后的锚点链接；唯一的一级标题降为普通文本；图片下载到 images/，四张案例动图（6–10 MB）超过上限未下载，改为指向原图的链接。

**内容摘要**：DeepSeek V4.1 Flash 更新至 V4.1-Flash-1017，网页端、APP 与 API 模型同步变更；公告称新模型在各方面基准测试上提升，并缩短任务运行时间与输出长度，在多个 Harness 下达到性能-费用帕累托最优。此次着重针对 DeepSeek Harness、腾讯 CodeBuddy、WorkBuddy 等框架优化，并要求升级到 DeepSeek Harness 0.2.1-rc.1 及以上。通过自反馈强化学习提升从零构建完整项目的能力，给出故宫 3D 建模、赛车网页游戏、godot《传送门2》复刻、Valley of Ages 四个案例。DeepSeek API 新增 Search 与 Fetch 接口，价格均为 5 元 / 千次；在 DeepSeek Harness / Claude Code / Codex 中经 Server 端工具调用访问的这两个接口暂未计费，北京时间 2026 年 11 月 1 日 00:00 起收费。模型权重在 HuggingFace 与 ModelScope 开放。

**保留理由**：是模型针对 DeepSeek Harness 优化及 0.2.1-rc.1 版本要求的官方出处，也是 Search/Fetch 计费时间与单价的唯一一手说明。

---

DeepSeek V4.1 Flash 新版本：许愿式编程一键成真

DeepSeek V4.1 Flash 现已更新至 V4.1-Flash-1017 版本，官方网页端、APP 与 API 模型已同步变更为新模型。

---

## 性能–费用的帕累托改进

相比上一版本的 DeepSeek V4.1 Flash，新模型在各方面的基准测试中取得了长足的提升。

![](images/img-01-dc8480.png)

在提升性能的同时，我们还缩短了模型的任务运行时间与输出长度，让用户能够以更低成本、更快速度完成任务（如下图所示），在多个 Harness 下达到了新的性能-费用帕累托最优。特别地，本次我们着重针对 DeepSeek Harness、腾讯 CodeBuddy、WorkBuddy 等平台框架进行了优化。请升级到 DeepSeek Harness 0.2.1-rc.1 及以上版本，以获得适配新版模型的最优体验。

![](images/img-02-2bbe66.png)

DeepSeek V4.1 Flash 1017 使用 mini-swe-v2 框架测试 DeepSWE 的性能/成本图

---

## 从零开始的完整项目开发

DeepSeek V4.1 Flash 1017 通过基于自反馈的强化学习（RL）训练技术，提升了在游戏开发、3D 建模等方面从零开始构建完整项目的能力，能够支持实现更多“许愿式”编程任务及项目开发请求。以下案例展示了新版本模型在较少的提示词与素材参考条件下，在 DeepSeek Harness 框架环境内通过极短的交互轮次直接实现的项目效果：

**示例1：故宫 3D 建模展示效果**

[动图：案例 1](https://api-docs.deepseek.com/zh-cn/img/v4.1_261017_case1.gif)（收录说明：原图约 5 MB，超过上限未下载，改为链接。）

**示例2：网页版赛车游戏开发效果**

[动图：案例 2](https://api-docs.deepseek.com/zh-cn/img/v4.1_261017_case2.gif)（收录说明：原图约 9 MB，超过上限未下载，改为链接。）

**示例3：基于 godot 引擎开发的《传送门2》游戏复刻效果**

[动图：案例 3](https://api-docs.deepseek.com/zh-cn/img/v4.1_261017_case3.gif)（收录说明：原图约 7 MB，超过上限未下载，改为链接。）

**示例4：Valley of Ages-以 3D 场景动态展现从史前时代到现代的发展历程**

[动图：案例 4](https://api-docs.deepseek.com/zh-cn/img/v4.1_261017_case4.gif)（收录说明：原图约 5 MB，超过上限未下载，改为链接。）

---

## 开放自研搜索 API

长期以来，DeepSeek 网页端与 API 端的搜索能力均由自研 DeepSeek 搜索引擎提供底层支持，稳定处理每天来自全球各地的数亿次搜索请求。

DeepSeek 搜索是 AI 原生的通用搜索引擎，索引了全球千亿级网页，支持多语言搜索，实时返回高相关、高权威、高时效的优质结果。针对 SEO 作弊、GEO 操纵和低质 AIGC，我们通过严格的识别机制对其进行过滤，确保向用户与 LLM 呈现权威可信的信息。

本次新版本发布 DeepSeek API 新增对 Search 与 Fetch 接口的支持，相关能力正式向公众开放。两个接口价格均为 5 元 / 千次，**详细使用方法请参考官方 API 文档：[API 指南 - 网页搜索与抓取](https://api-docs.deepseek.com/zh-cn/guides/search/)。**

请注意，当前用户在 DeepSeek Harness / Claude Code / Codex 中使用 DeepSeek API 时，已经会通过 Server 端工具调用访问到 Search/Fetch 接口，**这部分 Search/Fetch 接口调用目前未计费，并将在两周后（北京时间 2026 年 11 月 1 日 00:00）开始按次收取调用费用。**

---

## 模型开源

DeepSeek-V4.1-Flash-1017 模型权重下载地址如下：

**HuggingFace:**

<https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017>

**ModelScope:**

<https://modelscope.cn/models/deepseek-ai/DeepSeek-V4.1-Flash-1017>

![](images/img-07-21cc4e.jpg)
