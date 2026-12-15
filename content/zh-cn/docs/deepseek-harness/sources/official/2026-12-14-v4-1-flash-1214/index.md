---
title: "DeepSeek V4.1 Flash 进阶更新：自主执行，一步到位"
linkTitle: "V4.1 Flash 1214 公告"
date: 2026-12-14
sourceUrl: "https://api-docs.deepseek.com/zh-cn/news/news261214"
altUrls: ["https://api-docs.deepseek.com/news/news261214"]
author: "DeepSeek"
publisher: "DeepSeek"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-15
tags: [模型, 功能更新, 运行环境]
products: [deepseek-harness]
dateNote: "页面不标日期，date 取地址中的日期 261214，与正文所述版本号 V4.1-Flash-1214 一致。"
---

{{< source-info >}}

**收录说明**：DeepSeek API 文档站的模型发布公告（中文版）。按 tracking.md「模型资料的收录原则」收录：正文写明新模型的 CUA 能力在 DeepSeek Harness（需升级至 0.3.0-rc2 版本）中支持调用，并适配 DSH CUA 等 Computer Use 后端组合。用 extract.py 从直接下载的页面抽取；删去页首「打开 Markdown」链接和标题后的锚点链接；唯一的一级标题降为普通文本；图片下载到 images/，17 张案例动图（2.5–9.5 MB）超过上限未下载，改为指向原图的链接。

**内容摘要**：DeepSeek 发布 V4.1 Flash 公告，模型通过英伟达 GPU 和昇腾 950DT 联合训练，最新版本为 V4.1-Flash-1214，官方网页端、APP 与 API 模型已同步变更，API 调用方式保持不变。公告称新版本相比 1017 版本借助并行工具调用显著压缩等待工具返回的次数与时间，并在 DeepSWE v1.1 与 Terminal-Bench 4.1 上优化性能—墙钟时间帕累托前沿。模型重点强化 CUA（Computer Use Agent）能力，可在 DeepSeek Harness（需升级至 0.3.0-rc2 版本）、Codex、Claude Code 以及 OpenCode 中调用，并适配 DSH CUA、Trycua、Codex CUA 等后端。公告还展示了自动购物下单、投递简历、Blender 建模还原室内照片并设计海报、PPT 视觉主题与动效修改等电脑操作案例，以及 three.js 3D 建模等“许愿式编程”案例，并介绍两个内部自我改进评测集。模型权重已在 Hugging Face 和 ModelScope 开源。

**保留理由**：提供了官方模型侧的版本与能力说明，明确记录了 DSH 0.3.0-rc2 对 V4.1-Flash-1214 的 CUA 支持与后端适配，是模型与 Harness 协同时间线的一手依据。


---

DeepSeek V4.1 Flash 进阶更新：自主执行，一步到位

DeepSeek V4.1 Flash 通过英伟达 GPU 和昇腾 950DT 联合训练，现已迭代至最新版本 **V4.1-Flash-1214**，官方网页端、APP 与 API 模型已同步变更为新模型，API 调用方式保持不变。

---

## 性能-耗时帕累托改进

新版本针对前代模型遗留的若干痛点问题进行了系统性优化。基准测试数据显示，V4.1-Flash-1214 的整体性能已媲美参数规模为其数倍的其他开源模型，但仍与海外顶尖模型存在差距。

![](images/img-01-6348be.png)

此外，相比 1017 版本，V4.1-Flash-1214 在总输出长度相近的情况下，借助并行工具调用，显著压缩了模型等待工具返回结果的次数与时间，将端到端任务耗时极大缩短。

![](images/img-02-23f806.png)

如图所示，在 Coding 任务（DeepSWE v1.1）与长程任务（Terminal-Bench 4.1）上，性能—墙钟时间帕累托前沿显著优化。

---

## 代理操作电脑，执行复杂任务

V4.1-Flash-1214 在 Agent 能力全面提升的基础上，着重强化了**模型自主使用电脑执行长程复杂任务的 CUA（Computer Use Agent）能力**。通过一定的 Agent 框架，用户只需提供对应权限和明确指令，模型即可通过后台使用电脑、读取屏幕信息并完成一系列操作行为，替用户达成实际任务目标、节省大量时间精力。

新模型的 CUA 能力在 DeepSeek Harness（需升级至 0.3.0-rc2 版本）、Codex、Claude Code 以及 OpenCode 等框架中均支持调用，并适配了 DSH CUA、Trycua、Codex CUA 等各类 Computer Use 后端组合，具体配置方法可参考官方 API 文档：[API 指南 - 自动电脑操作](https://api-docs.deepseek.com/zh-cn/guides/computer_use/)。

以下是 V4.1-Flash-1214 模型在多种工作任务与生活场景内操作电脑执行复杂任务的展示：

### 示例 1：分析需求挑选商品自动加购下单

[动图：示例 1 第 1 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case1_1.gif)（收录说明：原图约 6.2 MB，超过上限未下载，改为链接。）

在 Codex 中向模型提出购物需求

[动图：示例 1 第 2 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case1_2.gif)（收录说明：原图约 8.4 MB，超过上限未下载，改为链接。）

模型根据需求搜索商品，浏览评论区分类查看各类真实评价

[动图：示例 1 第 3 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case1_3.gif)（收录说明：原图约 6.4 MB，超过上限未下载，改为链接。）

模型主动与客服沟通确认商品性能细节

[动图：示例 1 第 4 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case1_4.gif)（收录说明：原图约 4.4 MB，超过上限未下载，改为链接。）

选定商品后加入购物车，等待用户确认付款

### 示例 2：筛选合适岗位自动投递简历

[动图：示例 2 第 1 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case2_1.gif)（收录说明：原图约 3.7 MB，超过上限未下载，改为链接。）

在 DSH 中输入投递要求并提供简历

[动图：示例 2 第 2 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case2_2.gif)（收录说明：原图约 7.9 MB，超过上限未下载，改为链接。）

模型根据指令要求和简历信息，搜索确定合适的企业岗位

[动图：示例 2 第 3 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case2_3.gif)（收录说明：原图约 3.0 MB，超过上限未下载，改为链接。）

注册企业招聘网站，提交简历文件

[动图：示例 2 第 4 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case2_4.gif)（收录说明：原图约 2.5 MB，超过上限未下载，改为链接。）

依据简历内容，在招聘网站内自动填写个人信息

### 示例 3：建模还原一张室内场景照片并设计海报

[动图：示例 3 第 1 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case3_1.gif)（收录说明：原图约 5.3 MB，超过上限未下载，改为链接。）

给模型提供一张室内家居场景的静态照片，要求进行建模

[动图：示例 3 第 2 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case3_2.gif)（收录说明：原图约 9.5 MB，超过上限未下载，改为链接。）

模型在 Blender 中对照片内容进行还原建模

[动图：示例 3 第 3 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case3_3.gif)（收录说明：原图约 7.7 MB，超过上限未下载，改为链接。）

对建模进行渲染

[动图：示例 3 第 4 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case3_4.gif)（收录说明：原图约 5.1 MB，超过上限未下载，改为链接。）

利用建模结果，在 PS 中进行平面海报设计制图

### 示例 4：更换 PPT 视觉主题并增加动效

[动图：示例 4 第 1 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case4_1.gif)（收录说明：原图约 3.9 MB，超过上限未下载，改为链接。）

在 DSH 中输入修改要求并提供原始版本的 PPT 文档

[动图：示例 4 第 2 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case4_2.gif)（收录说明：原图约 8.4 MB，超过上限未下载，改为链接。）

模型主动搜索插图素材、编辑替换并逐页添加动画效果

[动图：示例 4 第 3 张](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_case4_3.gif)（收录说明：原图约 7.4 MB，超过上限未下载，改为链接。）

修改前后的 PPT 展示效果对比

---

## 许愿式编程持续强化

DeepSeek-V4.1-Flash-1214 模型在 3D 建模等从零开始构建完整项目方面的能力也得到了进阶提升，能够通过较少的指令提示和素材参照对一些复杂的视频动态场景进行建模还原。

[动图：许愿式编程案例 1](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_wish1.gif)（收录说明：原图约 9.4 MB，超过上限未下载，改为链接。）

利用 three.js 和自定义 GLSL shader 制作的金属鹈鹕骑钻石自行车 3D 模型

[动图：许愿式编程案例 2](https://api-docs.deepseek.com/zh-cn/img/v4.1_261214_wish2.gif)（收录说明：原图约 9.1 MB，超过上限未下载，改为链接。）

建模复刻机械手解魔方的视频片段

---

## 模型递归自我改进

V4.1-Flash-1214 对算子编写、框架设计等模型自我训练所需的能力进行了增强。为此，我们构造了两个内部评测集：Internal-RSI-Infra-Bench 涵盖分布式并行与通信、强化学习基础设施、Agent Harness 开发、容错存储以及大规模集群故障与性能排查等核心工程能力；Internal-Ascend-Kernel-Bench 专门评测在昇腾 950DT 计算卡上编写复杂算子的能力。以下是 V4.1-Flash-1214 模型在自我训练相关任务内部评测集上的表现：

![](images/img-03-858721.png)

---

## 模型开源

DeepSeek-V4.1-Flash-1214 模型权重下载地址：

**Hugging Face:**

<https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

**ModelScope:**

<https://modelscope.cn/models/deepseek-ai/DeepSeek-V4.1-Flash-1214>

![](images/img-04-21cc4e.jpg)
