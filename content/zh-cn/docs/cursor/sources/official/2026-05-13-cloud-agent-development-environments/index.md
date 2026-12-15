---
title: "云 Agent 的开发环境配置"
linkTitle: "云 Agent 开发环境"
date: 2026-05-13
originalTitle: "Development environments for your cloud agents"
sourceUrl: "https://cursor.com/blog/cloud-agent-development-environments"
author: "Samantha Whitmore, David Wetterau & Nick Bradford"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 功能更新, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 为云 agent 推出开发环境配置工具：云 agent 和 automations 现支持 multi-repo 环境，可在一个环境中配置多个仓库并跨会话复用。环境支持基于 Dockerfile 的配置即代码，新增 build secrets（仅在构建步骤可用、不传入运行中的 agent 环境），并升级 layer caching，命中缓存的构建快 70%；Cursor 还可自动检查仓库并生成 Dockerfile，该功能处于 private beta，将在未来几周向 Enterprise 团队推出。环境具备版本历史与回滚（管理员可限制回滚权限）和审计日志，egress 与 secrets 可按开发环境粒度隔离。环境配置失败时 Cursor 会回退到 base image 并给出警告，保证云 agent 继续运行。

**保留理由**：记录云 agent 多仓库环境、Dockerfile 配置即代码、构建缓存与按环境隔离的治理控制。

---

为你的云代理配置开发环境

Samantha Whitmore、David Wetterau 与 Nick Bradford

[视频：演示（Mux 播放 ID xdTgNoKyeBGVSnlRRcytvlv2ZOFoofJFmDBr01pW3jOQ）](https://stream.mux.com/xdTgNoKyeBGVSnlRRcytvlv2ZOFoofJFmDBr01pW3jOQ.m3u8)

云代理比本地代理更容易并行化，在合上笔记本电脑后仍能继续工作，并且可以响应程序化触发器自主运行。

但代理的能力取决于它们运行的环境。一个能写代码但无法运行测试、查询服务或访问 API 的代理，无法完成工作的闭环。

要把工程任务从头做到尾，云代理需要一个类似你笔记本电脑上配置的开发环境：克隆的仓库、安装的依赖、内部工具链的凭据，以及对构建系统的访问。有效的开发环境让代理完整了解你的代码库和组织，从而能够测试和验证自己的工作。

![云代理开发环境架构](images/img-01-96d8eb.png)![云代理开发环境架构](images/img-02-59176e.png)

今天，我们推出用于配置云代理开发环境的新工具。Cursor 也可以使用这些工具来设置和维护你的环境。合在一起，这次发布让团队更容易在你完全控制的环境内运行处理端到端任务的大批并行代理。

## 多仓库环境

企业中大多数工程工作跨越多个代码库和仓库。运行微服务的大型组织通常有许多需要协同变动的仓库。受限于单个仓库的代理用途有限，因为它无法跨所有所需上下文进行推理。

云代理（cloud agents）和自动化（automations）现在支持多仓库环境，建立在我们[多根工作区（multi-root workspaces）](https://cursor.com/changelog/04-24-26#multi-root-workspaces-in-agents-window)工作的基础上。你可以用代理工作所需的全部仓库配置单个环境，并在会话之间复用。在包含多个仓库的情况下，代理可以推理代码库一处的改动如何影响其他部分，并跨仓库工作以交付、测试和验证改动。

[视频：演示（Mux 播放 ID 5RdKy3yJP02IrgsvSqfNm4Zyi2r02LCUDpYUgY4ey5VLk）](https://stream.mux.com/5RdKy3yJP02IrgsvSqfNm4Zyi2r02LCUDpYUgY4ey5VLk.m3u8)

直接听听我们使用多仓库环境的客户怎么说：

Amplitude、Decagon、Snyk、BILT（译注：原文此处为 "AmplitudeDecagonSnykBILT"，系抽取时多个客户名称连在一起。）

「我们在 Amplitude 的公开 Slack 频道中运行 Cursor Automations。多仓库支持是让它们真正有用的原因。代理可以调查上报的问题，弄清楚它涉及哪些仓库，并在正确的位置带着完整上下文打开一个包含修复的 PR。」

Steven Cheng

Senior Engineering Manager, Amplitude

## 以代码形式配置环境

为了让环境定义更容易更改、调试和评审，我们改进了基于 Dockerfile 的配置。这包括对构建机密（build secrets）的支持，使你能轻松地从 Dockerfile 直接安全地访问私有包仓库。构建机密的作用域限于构建步骤，不会传入正在运行的代理的环境。

我们还升级了层缓存（layer caching），因此当你更改 Dockerfile 时，只会重建镜像中已更新的层。命中缓存的构建速度提高 70%。

![云代理开发环境的 Dockerfile 配置](images/img-03-44ab5a.png)

对于不想从零编写 Dockerfile 的团队，Cursor 可以为你配置 Dockerfile。Cursor 会检查你的仓库，弄清楚所需的工具和依赖，并生成一份你可以编辑和纳入版本管理的配置。此功能处于封闭测试（private beta）阶段，将在未来几周内向 Enterprise 团队推出。

## 改进的代理主导环境设置

当 Cursor 配置你的环境时，它会向你提问、标出缺失的凭据，并验证你的环境已正确设置。

![Cursor 在提问并验证云代理开发环境的设置](images/img-04-4bc80e.png)

Cursor 也更加了解开发环境。它会向你显示你的代理运行所在环境的版本。如果你的环境配置失败，Cursor 会默认回退到一个带有明确警告标识的基础镜像（base image），以便你的云代理可以继续运行，而不是立即失败。

## 环境治理与安全控制

现在每个开发环境都有自己的版本历史，用户可以查看并回滚。管理员还可以把回滚权限限制为仅管理员可用。审计日志记录团队成员对环境的每个操作，让安全团队完全看清谁改了什么。

出口（egress）和机密现在可以按开发环境级别限定作用域。团队可以为某个环境限制出站网络访问到特定允许列表，同时让另一个环境更宽松。此外，为某个环境配置的机密无法从任何其他环境访问。

[视频：演示（Mux 播放 ID kKiREtXuXw4znqql8QDItOf01abz56QLNfNL7svGXLXM）](https://stream.mux.com/kKiREtXuXw4znqql8QDItOf01abz56QLNfNL7svGXLXM.m3u8)

## 下一步

目前，环境在某一个时间点被配置，并在与代码库不同步时重建。我们正在构建能够随你的代码库演进自主变化的环境设置。

要开始使用云代理开发环境，请阅读[文档](https://cursor.com/docs/cloud-agent/setup)或访问你的[云代理仪表盘](https://cursor.com/dashboard/cloud-agents#environments)。
