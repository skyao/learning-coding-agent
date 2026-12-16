---
title: "用 Composer autoinstall 引导训练环境搭建"
linkTitle: "Composer 环境搭建"
date: 2026-05-06
originalTitle: "Bootstrapping Composer with autoinstall"
sourceUrl: "https://cursor.com/blog/bootstrapping-composer-with-autoinstall"
author: "Shomil Jain, Joshua Warner, Andrew Zhai"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [模型, 上下文工程, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 构建 Composer autoinstall，用更早版本的 Composer 从零配置的仓库构建可运行的强化学习环境，训练 Composer 2 时使用了前代 Composer 1.5 完成这一过程。流程分两阶段：先让 Cursor agent 根据固定检出提出 10 条命令及预期输出描述，再让另一个 Composer agent 尝试用其中 3 条命令搭建环境并验证输出，失败则重启第二阶段，重复五次仍不成功就丢弃该环境。autoinstall 会 mock 缺失文件、创建占位图片或假数据库表、配置 MinIO 或 Docker 容器，并可为长时进程生成启动脚本。文中以 Celo 的 celo-monorepo 为例，agent 通过联网查阅文档、安装 Foundry 等依赖并在第二次迭代创建 mock 用户跑通测试应用。Composer 2 在 Terminal-Bench 上得分为 61.7%，高于 Composer 1.5 的 47.9%。

**保留理由**：一手介绍用旧模型为 RL 训练自动搭建环境的系统设计与真实仓库案例。

---

用 autoinstall 引导 Composer

Shomil Jain、Joshua Warner 和 Andrew Zhai

[视频：页面开头的演示视频（原为 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/composer-autoinstall-v4.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/composer-autoinstall-v4.mp4)

我们开发 [Composer](https://cursor.com/blog/composer-2) 的一个值得注意之处，是使用过去版本的模型来改进未来版本的训练过程。

这类引导（bootstrapping）最明确的机会之一是环境搭建。强化学习（RL）训练需要可运行的环境，如果环境一开始就是坏的，模型会浪费 token 去调试环境搭建，而不是学习解决问题。最坏情况下，糟糕的环境可能让问题完全无法解决，最终白白消耗算力却得不到任何奖励信号。

为解决这个问题，我们构建了 Composer autoinstall，一个利用早期 Composer 模型从未配置的仓库检出（checkout）自动创建可运行 RL 环境的系统。在训练最新版本模型 Composer 2 时，我们使用它的前代 Composer 1.5 来管理这一过程。我们发现，现代编码模型不仅能照着逐步指令执行，还会不遗余力地成功完成配置、模拟（mock）项目依赖并测试环境搭建是否成功。

## 更好的环境意味着更好的训练信号

与我们模型开发的许多方面一样，autoinstall 的灵感来自 Cursor 的生产系统。在 Cursor [云智能体（cloud agents）](https://cursor.com/docs/cloud-agent)中，我们有一个为用户自动搭建云环境的功能，让他们的智能体可以在模拟环境中处理项目。从 git 检出开始，智能体会安装软件包、配置设置并运行基本检查，以确保代码能够运行且稳定。这使后续请求能从正确的设置开始。

对于 RL 训练，这个问题更加核心，但也更具挑战性。从一个仓库出发，autoinstall 的目标是创建一个可运行的代码库模拟基础版本，以解决未来未见的编码问题。这个基础环境至关重要，因为 Composer 是用一整套工具训练的，包括编程语言 lint 命令、搜索以及在沙箱中使用 shell。未能正确搭建环境会使训练效率低下，并可能白白消耗算力而没有奖励信号。

## **一个智能体定义成功，另一个尝试达成**

Autoinstall 分两个阶段进行。在第一个「目标设定（goal setting）」阶段，我们把固定检出版本的代码库交给 Cursor 智能体，让它提出 10 条命令，以及关于如果环境搭建正确这些命令应产生什么输出的高层次描述。

智能体会探索环境中的任何 readme 或 makefile，并尝试典型的语言专用命令，例如 uv 这样的项目管理器或 clippy 这样的 linter。智能体的工作通常包括搭建命令、测试（如果可用）以及可执行程序的启动命令。

在第二阶段，我们向另一个 Composer 智能体提供环境的初始状态，以及从所提议的 10 条命令中选出的 3 条目标命令。该智能体会探索代码库，发起工具调用以搭建环境，使这些命令可以运行。之后，我们测试全部 3 条命令能否运行，以及输出是否与第一个智能体的目标描述匹配。如果不匹配，我们再次重启第二阶段。如果这个过程重复五次后，智能体仍未能把环境搭建到令人满意的程度，我们就丢弃该环境。

![Autoinstall 两阶段流程图](images/img-01-80f738.png)![Autoinstall 两阶段流程图](images/img-02-9cd593.png)

通过 autoinstall，Composer 的目标是尽可能完整地正确搭建环境。为此，它会模拟缺失的文件、创建占位图片，甚至创建假的数据库表。有些项目需要安装运行测试所需的额外组件，例如 S3 文件夹或缺失的 sidecar 容器。Composer 通常也会模拟这些，创建 MinIO 配置或 Docker 容器来让它们工作。为了支持长时间运行的进程，我们允许 autoinstall 创建启动脚本，在 RL 使用开始时启动它们。

## 面向真实项目的 autoinstall

为了说明 autoinstall 过程，我们来看一个实际做过的实验：我们用 autoinstall 搭建一个复杂的真实项目。该项目是 Celo，实现在 [celo-org/celo-monorepo](https://github.com/celo-org/celo-monorepo) 中，是一个有多个主要依赖的大型区块链项目。这个项目是对 autoinstall 的一次有趣测试，因为它需要管理大量安装依赖，然后为测试模拟一个身份验证流程。

在第一个 autoinstall 阶段，我们观察到智能体通读项目的文档和代码，以找到关键的安装命令。不过，项目自带的文档相对稀疏，因此它还使用 web 命令在项目的文档站点中搜索更多搭建命令。识别出的命令大多是安装或测试，但也包括一个用于使用文档中软件的基本最小应用。

在第二阶段，智能体的任务是真正让这些命令运行起来。虽然任务集合很明确，但模型事先并不知道会遇到哪些问题。在这个具体案例中，它发现需要安装若干其他依赖，例如相关仓库 [Foundry](https://github.com/foundry-rs/foundry)。它使用 web 搜索阅读这个必需项目的文档。它的任务还包括在此环境中运行一个最小应用。在该阶段的第一次迭代中，它未能让这个测试应用运行起来；但在第二次迭代中，它发现可以创建一个 mock 用户来在本地启动应用，从而满足要求。

## 引导下一代。

Autoinstall 是用前代模型引导 RL 过程的一个有趣例子。值得注意的是，Composer 2 目前在 [Terminal-Bench](https://www.tbench.ai/) 上的得分明显更高（61.7% 对 Composer 1.5 的 47.9%），该基准包含对模型搭建开发者环境能力的测试。这表明 Composer 2 将为 autoinstall 提供更好的基础。我们预计在未来的运行中，之前的 Composer 实例将在训练过程的许多其他方面发挥重要作用，包括运行管理、数据预处理和架构调优。

了解更多关于 [Composer 2](https://cursor.com/blog/composer-2) 的信息。
