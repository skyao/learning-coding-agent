---
title: "Projects"
linkTitle: "Projects"
date: 2026-12-13
originalTitle: "Projects"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/projects"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [多智能体, 上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Project 承接功能、迁移或整个应用这类更大的工作面：用户与协调者（coordinator）agent 对话，协调者不写代码，只规划并把任务分派给写代码的 agent，再把结果交回用户检查。Project 跑在 Cloud Agents 上，有自己的云端计算机，需要本机测试时协调者再起本地 agent；每个 Project 维护一组在云端与本机之间同步的共享上下文文件，并可用订阅监听 Slack 频道、PR、CI 或日程。多人协作时成员共享任务板与 Project store（`/cursor/stores/self`，个人 store 挂 `/cursor/stores/user`），跨成员的协调者消息被当作不可信输入，在侧边对话里处理、只读任务板、不能索取密钥。

**保留理由**：展示多 agent 编排的另一种组织方式——协调者只规划不执行、上下文跨机器共享并沉淀为 Project store，以及 agent 间消息的信任分级，对多智能体 harness 的权限与上下文设计很有参考价值。
