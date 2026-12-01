---
title: "DeepSeek Harness（dsh）：安装、headless 运行与三模型基准测试"
linkTitle: "Laser Lloyd 上手实测"
date: 2026-08-18
originalTitle: "DeepSeek Harness (dsh): Install, Headless Runs, 3-Model Benchmark"
sourceUrl: "https://www.laserlloyd.com/projects/deepseek-harness-dsh-first-look/"
author: "Jacob Lloyd"
publisher: "Laser Lloyd（个人网站）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, 产品形态]
products: [deepseek-harness]
updatedAt: "2026-09-16"
dateNote: "date 与 updatedAt 取页面 JSON-LD 的 datePublished、dateModified。"
---

{{< source-info >}}

**收录说明**：个人技术网站 Laser Lloyd 的上手实测，原文署名 Jacob Lloyd，并注明「written with AI assistance, post-project」：安装、headless 模式运行、用三个模型跑基准。直接下载网页，用 extract.py 抽取后删去面包屑、分类与发布日期信息块、文末的站内推荐与「相关搜索」；原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：个人网站作者在 Linux 上安装 dsh 0.1.0-rc.7（Node 22.19+ 或 24），以 headless 模式和 web UI 运行，并用 systemd --user 将 web UI 绑定到 127.0.0.1:3080；配置在 `~/.dsh/settings.yaml`，下次请求前热加载，本地 OpenAI 兼容服务通过 `llm-pi-ai` 的自定义 provider 接入。基准为 5 个小任务、3 个模型（V4-Flash、V4-Pro、本地 Gemma-4-26B），15 次全部通过，总耗时分别为 43 秒、56 秒、53 秒，峰值价格下约 $0.027、$0.072 和 $0；测试日期 2026-08-18。作者另让 V4-Flash 做像素艺术组件：第一次因在推理中手绘位图陷入循环、约 2 美分，第二次改要求后用 25 分钟、201 次工具调用、约 49 美分完成。文中列出的注意事项包括：headless 静默直到结束且退出码 0 只表示本轮完成、headless 没有 `--model` 参数、provider ID 不可改、默认沙箱只限制写入不限制读取、输出文件权限为 0600、web UI 用绝对路径不能挂子路径。

**保留理由**：同批资料中仅此篇是个人用户的一手上手记录，给出三模型的耗时、token 与费用实测，并记录了官方文档没写的使用问题（headless 静默、文件权限 0600、本地模型接入）。
