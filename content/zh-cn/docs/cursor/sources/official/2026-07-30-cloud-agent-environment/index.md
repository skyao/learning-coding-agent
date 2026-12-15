---
title: "Cursor 如何搭建云端 Agent 开发环境"
linkTitle: "云 Agent 环境搭建"
date: 2026-07-30
originalTitle: "How we set up our cloud agent environment"
sourceUrl: "https://cursor.com/blog/cloud-agent-environment"
author: "Mathew Hogan & Arvind Saripalli"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头链接到 MP4 的动图改写为视频占位行。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：文章讲述 Cursor 为云端 Agent 准备开发环境的经验：把开发环境当作面向 Agent 的产品，要让云端匹配本地开发、让仓库无需口口相传的知识即可运行和测试，并随代码变化保持环境健康。12 月云端 Agent 编写了约十分之一合并进 Cursor monorepo 的 PR，如今已超过一半。团队把开发工具和脚本适配到 Ubuntu VM 并写入自定义 Dockerfile，还加入网络出口限制、经代理的受限 git 访问、提交与提交信息中的密钥扫描以及工具结果中的密钥脱敏。为简化 Agent 操作，团队构建了带帮助菜单和进程守护的 anydev CLI；又借助 Cursor Cloud MCP 让 Agent 检查自身环境，并设置 Cloud Doctor 自动化定期排查故障、分析 trace、修复问题和提 PR。文末给出判断代码库是否准备好的三个问题。

**保留理由**：提供了云端 Agent 环境的本地对齐、安全配置、CLI 抽象、自愈自动化和采用率变化的具体做法。

---

我们如何搭建云端 Agent 开发环境

Mathew Hogan & Arvind Saripalli

[视频：页面开头的演示（原为 GIF，链接到 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/cloud-doctor-og-UZwzu5bAUgfyywb8A44CMTweSvfjSX.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/cloud-doctor-og-UZwzu5bAUgfyywb8A44CMTweSvfjSX.mp4)

当我们决定[给云端智能体配上电脑](https://cursor.com/blog/agent-computer-use)，让它们能够测试自己的改动时，第一步是确保它们善于在我们自己的代码库中测试改动。

让我们的 monorepo 能供云端智能体使用，让我们认识到开发环境本身就是一件产品，只不过它的用户是智能体。你必须让云端环境与本地开发保持一致，让仓库足够清晰易懂，使智能体无需口口相传的知识就能运行和测试代码，并且随着代码库的变化保持环境健康。

搭建这样的环境改变了我们的工作方式。在 12 月，合并进 Cursor monorepo 的 PR 中大约十分之一是云端智能体编写的。如今，它们编写了超过一半。

### 云端智能体合并 PR 的 7 天滚动占比

### 云端智能体合并 PR 的 7 天滚动占比

### 云端智能体合并 PR 的 7 天滚动占比

## 让云端环境与本地开发保持一致

让云端智能体在我们仓库中良好工作的第一步，是让我们的仓库在云端虚拟机（VM）中良好运行。任何第一次搭建远程开发环境的工程师都对这一阶段很熟悉。

大多数 Cursor 开发者都在 Mac 机器上本地开发，但我们的云端虚拟机运行在 Linux 上。这意味着我们必须对各种开发工具和安装脚本做跨平台适配，使其能在 Ubuntu 虚拟机上运行。我们把关键的开发依赖加入了一个由 Cursor 定义的 Dockerfile，它作为[云端智能体](https://cursor.com/docs/cloud-agent)的起始镜像。

![云端智能体在各自的环境中安全运行](images/img-02-f19857.png)![云端智能体在各自的环境中安全运行](images/img-03-c0dab1.png)

我们还与安全团队合作，为云端智能体产品加入安全功能，使用户能够放心地把所需的密钥（secret）注入智能体的环境。这些功能包括网络出口限制、带作用域且经代理的 git 远程访问、对提交和提交信息中的密钥扫描，以及对工具结果中的密钥脱敏，即使智能体试图读取密钥值也读不到。

## 为智能体提供更简单的接口

即使我们的开发环境已经能在 Ubuntu 虚拟机上运行，智能体仍然不擅长运行我们的代码。这并不令人意外，因为我们的开发者体验（DevEx）很混乱，需要学习和记住大量构建命令、构建参数和工具脚本。

我们为如何构建和运行系统的许多部分编写了技能（skills），但这只在边际上有帮助。技能可以记录正确的命令，但那些命令本身复杂难懂，充满陷阱。

为了降低这种复杂性，我们构建了一个名为 anydev 的 CLI，智能体可以用它启动所有服务。我们也把常用的工具脚本统一通过 anydev 来调用，并为 anydev 配备了多个 `--help` 菜单，解释每个子命令的用法。anydev 还有一个守护进程（supervisor process），用于监控并重启长时间运行的构建命令，从而把这项职责从模型身上完全卸下。

anydev 让开发体验变得足够简单，智能体可以可靠地运行自己的代码。技能帮助记录了如何使用它，但更大的变化在于，智能体不再需要应付零碎的多步骤构建命令、躲避隐藏的陷阱，或照看长时间运行的进程。

这时，各自拥有电脑的云端智能体开始比本地智能体带来真正的价值。借助 computer use、它们的 recordScreen 工具以及可用的开发环境，智能体现在能够端到端地测试自己的改动，并向用户证明其工作的正确性。

当有人修复了一个缺陷报告时，它们还可以在 Slack 中分享智能体录制的演示；在打开一个改动时，也可以在 PR 中分享。对于许多任务，工程师现在可以放心地合并和部署云端智能体的代码，而无需在本地检出该分支。

[视频：一个内部云端智能体在它的云端环境中使用 Cursor 智能体来测试 impr（译注：原文此处文字截断）（Mux 播放 ID Bh8yrx00XWIvTeMykEd8hsRGAJDYg13006vPr501rIHSF00）](https://stream.mux.com/Bh8yrx00XWIvTeMykEd8hsRGAJDYg13006vPr501rIHSF00.m3u8)

## 自愈的环境

智能体周围的环境始终在变化，因此要让它保持可用，就意味着不断更新它的运行方式和它能访问的内容。

为了在环境失效时诊断并恢复不健康的环境，我们构建了 [Cursor Cloud MCP](https://cursor.com/docs/cloud-agent/capabilities#cursor-cloud-mcp)。我们选择 MCP，是因为它为我们提供了可动态发现的工具，其接口无需重新构建智能体循环即可更改。云端智能体用它检查自身环境的安装失败、出口策略、已变更的密钥等。这让它们能够在问题出现时诊断和修复问题，并更快地恢复不健康的环境。

有了 Cursor Cloud MCP，我们建立了一个名为 Cloud Doctor 的[自动化](https://cursor.com/automate)，它定期检查失败、记住哪些错误可能是暂时性的、哪些是值得注意的，进行根因分析，并能在有把握时打开 PR 修复问题。

## 改善智能体体验

即使环境健康，智能体有时也会走很长或很绕的路线来验证自己的改动。它们可能用错技能、在虚拟机中遇到本可避免的问题，或遵循耗时超出应有的工作流程。

我们在这里同样使用 Cursor Cloud MCP。Cloud Doctor 智能体会检查轨迹（trace），找出另一个智能体在哪里出了错、哪些技能或命令有误导性，以及哪些工作流程系统性偏慢。根据这些发现，Cloud Doctor 会修复技能、简化路径或更改环境，让下一个智能体更轻松。

这个循环持续改善智能体自身的开发者体验。当环境健康且能自愈时，智能体运行可靠，开发者也会放心地把更重要的工作交给云端智能体。

这让我们得以在内部扩大云端智能体的采用范围，如今它们编写了我们交付的大部分代码。

![Cloud Doctor 打开一个 PR 来修复不健康的环境](images/img-04-345bbb.png)![Cloud Doctor 打开一个 PR 来修复不健康的环境](images/img-05-83bded.png)

## 让你的环境为云端智能体做好准备

对我们来说，让云端智能体富有成效的绝大部分因素都归结于环境。要判断你的代码库是否已经准备好，可以先回答三个问题：

1. 智能体能否访问开发者所使用的相同工具和数据？
2. 智能体能否找到记录你们开发者实际工作方式的技能？
3. 智能体能否测试并验证核心工作流程？

如果你希望获得帮助来让环境做好准备，[请联系我们](https://cursor.com/contact-sales)。

或者，想了解更多，可以阅读 Faire 如何借助云端智能体[使每周 PR 吞吐量翻倍](https://cursor.com/blog/faire)。
