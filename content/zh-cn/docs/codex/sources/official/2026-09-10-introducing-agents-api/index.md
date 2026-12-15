---
title: "推出 Agents API"
linkTitle: "Agents API"
date: 2026-09-10
originalTitle: "Introducing the Agents API"
sourceUrl: "https://openai.com/index/introducing-the-agents-api/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环, 多智能体]
products: [codex]
dateNote: "date 取页面显示的日期 September 10, 2026。首轮收集时未收录，2026-12-15 补录。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。抽取前先把带行号的代码查看器（`pre` 内每行一个 `div.flex-row`）还原为普通 `pre`/`code`，避免行号与代码拆成交替段落；删去页首日期与栏目链接、页尾标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「(opens in a new window)」删去，相对链接补 `https://openai.com`。页面内嵌的 1 个 Vimeo 视频只在页面数据中，补为占位行，位置按正文推断放在开头两段之后；文中 2 张示意图下载到 images/。待翻译。

**内容摘要**：OpenAI 以 public beta 推出 Agents API，把驱动 Codex 的 harness 和基础设施通过 API 提供给开发者；开发者一次调用指定任务、模型、工具和环境即可创建云 agent，可选择 OpenAI 托管 sandbox、自有基础设施或 Blaxel、Cloudflare、Daytona、DigitalOcean、E2B、Modal、Oracle、Runloop 和 Vercel 等沙盒合作伙伴。Harness 提供随模型发布版本化的能力，包括自动压缩上下文以支持长会话、tool search 与 programmatic tool calling，以及把复杂任务拆分给并行 subagents 的 multi-agent 支持。页面还列出客户反馈数字，如 Ciridae 评估分数从 0.71 升至 0.85 并实现 4 倍延迟降低、SafetyKit 单案成本下降 60%、Hypha 将失败的 agent 响应减少 86%。Agents API 基于开源 Codex harness，不收额外费用，只按 token 和使用工具计费。

**保留理由**：官方首次公开 Agents API 的产品说明，包含托管 harness、sandbox 部署选项、长会话与多智能体能力及 beta 收费方式，是 Codex 从桌面产品延伸为平台 API 的关键节点。
