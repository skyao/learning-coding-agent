---
title: "语音对话（Voice chat）"
linkTitle: "语音对话 Voice chat"
date: 2026-12-15
originalTitle: "Voice chat"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/voice-chat"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Voice chat 是与 agent 的实时语音对话，支持 Agents Window、IDE、web 和 Grok Build for iOS，与把语音转成聊天输入的 dictation 不同。它采用 speech-to-speech，由 Grok Voice 负责听说，编码 agent 继续使用所选模型；对话中可把任务或后续交给当前聊天的编码 agent，只读读取 diff、运行和 agent 状态，搜索该 agent 历史，在 Project 中切换 worker 或挂断。需要已登录的 Grok Build 账号（API key 会话不能启动）和麦克风权限；默认在用户静音约 10 分钟且 agent 无进行中工作时挂断，并有每日调用上限。Grok Voice 以 SpaceXAI 作为 ZDR 协议下的授权分处理者，Privacy Mode 适用于语音；团队管理员可用 Enable voice chat 关闭，自定义 LLM Gateway、Private Inference 或仅限第一方模型时自动不可用。iOS 支持 Siri 启动和 Live Activity。

**保留理由**：记录 Voice chat 与 dictation 的差异、Grok Voice 与编码 agent 的分工、所需账号与静音/每日限制，以及企业和隐私条件下的可用性。

---
