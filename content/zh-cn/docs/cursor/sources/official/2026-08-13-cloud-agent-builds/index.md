---
title: "Cloud Agents 用 builds 加快 3 倍启动"
linkTitle: "云端 Agent builds"
date: 2026-08-13
originalTitle: "Cloud agents start 3x faster with builds"
sourceUrl: "https://cursor.com/blog/builds"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 推出 builds，即持续在后台准备的开发环境副本，且不额外收费。此前每次云端会话都要启动机器、克隆仓库并运行安装脚本，复杂仓库可能花费数分钟；使用 builds 后 Agent 直接进入已准备好的环境，响应速度最高提升 3 倍。默认每小时生成一个新 build，成功后会成为后续 Agent 的启动环境，Cursor 保留热副本并让新 Agent 从运行中的机器分叉。若依赖更新或构建失败，Agent 继续使用上一个成功 build，用户会收到通知并在后台排查。内部环境启动速度提升 10 倍、首 token 时间提升 3 倍；控制台新增 Builds 标签页、日志、commit SHA、每次运行所用 build 记录以及 git 状态阈值配置，并可通过内置 Cursor Cloud MCP 管理 builds。8 月 17 日起所有新老环境默认使用 builds。

**保留理由**：说明了 builds 的工作方式、启动与可靠性收益、控制台可观测性、迁移配置注意事项及默认启用日期。

---

Cloud agents 用 builds 加快 3 倍启动

智能体的能力取决于它们所运行的环境。快速、可靠的开发环境让智能体能够从头到尾完成雄心勃勃、长时间运行的任务。

到目前为止，每个云端会话（session）都从大量设置开始：启动一台机器、克隆仓库并运行安装脚本。在大型、复杂的仓库上，这种即时启动（just-in-time boot）可能在智能体开始执行之前花费数分钟。

今天我们推出 builds：即用型的开发环境副本，由 Cursor 在后台持续准备，不额外收费。当你启动一个智能体时，它会在已准备好的环境中启动，因此你能获得最高快 3 倍的响应速度。

而且当一次糟糕的提交或依赖更新破坏了你的环境时，智能体会继续使用上一次成功的 build。你的工作继续不受干扰地进行，同时你在后台进行调试。

[视频：演示（Mux 播放 ID ViYArQ01v4qyb9tk92kH02q025jj1elx5UwgVtyJ01UDv01s）](https://stream.mux.com/ViYArQ01v4qyb9tk92kH02q025jj1elx5UwgVtyJ01UDv01s.m3u8)

## 更快的启动时间

build 是 Cursor 在后台准备的开发环境副本。默认情况下，Cursor 每小时运行一次新的 build。智能体不再需要为每个会话从头设置环境，而是启动进入已准备好的版本：仓库已克隆、依赖已安装、安装脚本已完整执行。

当一个 build 成功时，它就会成为后续智能体启动时所使用的环境。Cursor 通过让新智能体从一台运行中的机器分叉（fork）来保留热副本，而不是从磁盘恢复一个副本。这让会话可以几乎立即开始，而不用让下一个智能体等待。

由于环境设置已经完成，智能体可以更快地进入真正的工作。在 Cursor，我们的内部环境现在的启动速度快了 10 倍，首个 token 时间（time to first token）快了 3 倍。

我们的客户也在看到同样的情况：

FaireHeadwayDescript

我们每周启动超过 2,000 次自动化智能体运行，无需任何手动提示。有了 builds，每次运行都能快速启动进入一个我们确知良好的环境，而且损坏的 build 永远不会拖垮整个智能体集群。我们最大、最复杂的仓库现在只需几秒钟就能启动。

这种速度与可靠性的结合，让我们能够把更多工程工作交给完全自主运行的智能体。

Blair McAlpine

Senior Engineer, Faire

## 更具韧性的智能体

云端智能体始终从最新的成功 build 启动。如果一次依赖升级破坏了你的安装脚本，或者 Docker 构建失败，那个 build 就永远不会变为活动状态，并且你会收到问题通知。新的和现有的会话会继续安全运行，同时你在后台调试环境，可以手动进行，也可以让智能体来做。

## 更好的可观测性和更轻松的调试

你现在可以直接在 Cloud Agents 仪表板中检查每个 build，包括：

- 每个环境都有一个 **Builds** 标签页，显示类型、状态、开始时间和版本信息
- build 详情，包含日志和该 build 捕获的确切 commit SHA
- 一条记录，把每次智能体运行准确地关联到它所使用的 build
- 可配置的 build 的 git 状态阈值，让智能体不会落后你的默认分支太远

智能体还可以使用内置的 Cursor Cloud MCP 检查和管理 builds。

![Cloud Agents 仪表板中的 build 详情，包括日志和 commit SHA](images/img-01-a99405.png)

## 今天就开始使用 builds

对于现有的环境，在 [Cloud Agents 仪表板](https://cursor.com/dashboard/cloud-agents#environments)中打开它，转到 **Builds** 标签页，然后点击 **Enable Builds**。或者先点击 **Run setup agent** 来测试迁移并审阅任何建议的配置更改。

由于 builds 依赖文件系统快照（filesystem snapshot）工作，现阶段有几件事值得检查：

- 更新你的安装命令，覆盖所有可以提前准备的内容，比如依赖
- 如果安装需要私有仓库注册表（registry）的凭据，请使用团队密钥或环境密钥。用户密钥不会进入 builds，而是在智能体启动时添加。
- 启动命令仍会在你第一次提示智能体时运行。将它用于必须在会话开始时保持最新的服务，比如启动 Docker 容器或其他长时间运行的进程

在 8 月 17 日，所有新建和现有环境都将默认使用 builds，不会向你收取额外费用。

在我们的[文档](https://cursor.com/docs/cloud-agent/builds)中了解更多。
