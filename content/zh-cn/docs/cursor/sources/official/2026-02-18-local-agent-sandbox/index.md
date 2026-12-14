---
title: "为本地 agent 实现安全沙箱"
linkTitle: "本地 agent 沙箱"
date: 2026-02-18
originalTitle: "Implementing a secure sandbox for local agents"
sourceUrl: "https://cursor.com/blog/agent-sandboxing"
author: "Ani Betts"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [安全, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：文章讲 Cursor 用三个月在 macOS、Linux、Windows 上铺开 agent 沙箱：沙箱内的 agent 自由执行，只在越界时请求批准，最常见的是访问网络；沙箱 agent 被打断的频率比未沙箱的低 40%。macOS 上评估了 App Sandbox、容器、虚拟机和 Seatbelt 四种方案，最终选用 2007 年引入、2016 年弃用但仍被 Chrome 等使用的 Seatbelt（sandbox-exec），在运行时按工作区设置、管理员设置和 .cursorignore 生成策略。Linux 直接用 Landlock 与 seccomp，并把工作区映射到 overlay 文件系统，用无法读写的 Landlocked 副本覆盖被忽略的文件；Windows 则通过 WSL2 运行 Linux 沙箱，因为原生方案缺少面向通用开发工具的基元。文章还讲让模型理解沙箱的工作：改 Shell 工具描述、把失败原因和提权建议显式回显，并用内部 Cursor Bench 评估；目前支持平台上三分之一的请求在沙箱中运行，已引入 NVIDIA 等企业客户。

**保留理由**：三个平台沙箱实现的第一手技术细节（Seatbelt 策略、Landlock/seccomp 组合、WSL2 取舍）与 40% 打断率、三分之一请求占比等内部指标，其他资料没有。

---

为本地 agent 实现安全沙箱

Ani Betts、Yash Gaitonde 与 Alex Haugland

![为本地 agent 实现安全沙箱](images/img-01-163f0b.png)

编程 agent 在执行终端命令以探索环境并做出改动方面正变得越来越好。自动批准这些命令的用户会解锁强大得多的 agent，但代价是风险增加。一个出错的 agent 可能删除数据库、发布坏掉的代码或泄露密钥。

对每条命令都要求人工批准能缓解这一风险，但往往只是暂时的。随着批准不断累积，用户不再仔细检查它们。当工程师并行运行多个 agent、不得不在批准提示之间切换上下文时，情况会更糟。结果是批准疲劳，这恰恰削弱了批准本身的意义。

过去三个月，我们通过在 macOS、Linux 和 Windows 上推出 agent 沙箱（agent sandboxing）来解决这个问题。沙箱中的 agent 在受控环境内自由运行，只在需要走出这个环境时才请求批准，最常见的情况是访问互联网。

这大幅减少了打断。沙箱中的 agent 停下的频率比未沙箱的低 40%，为用户节省了数小时的人工审查和批准。

![沙箱中的 agent 停下的频率比未沙箱的低 40%](images/img-retry-02.png)![沙箱中的 agent 停下的频率比未沙箱的低 40%](images/img-retry-01.png)

### 我们的沙箱目标

我们开始沙箱工作时，目标是消除打断，同时提升安全性。我们希望给 agent 足够的自由度以高效工作，同时拒绝那些会产生风险的权限。

取得这种平衡比看起来更难。许多终端命令需要意想不到的权限，即使是基本的测试或构建步骤。一个天真的沙箱会阻断这些，破坏 agent 的工作流。设计一个可用的沙箱，就是在安全与可用性之间权衡取舍，并在每个操作系统设定的参数范围内行事。

### 实现

我们暴露一套统一的沙箱 API，在每个平台上以不同方式实现。macOS、Linux 和 Windows 提供各不相同的沙箱基元（primitive），这决定了底层的设计选择。

#### macOS

我们在 macOS 上评估了四种沙箱方案：[App Sandbox](https://developer.apple.com/documentation/xcode/configuring-the-macos-app-sandbox)、容器、虚拟机和 [Seatbelt](https://reverse.put.as/wp-content/uploads/2011/09/Apple-Sandbox-Guide-v1.0.pdf)。App Sandbox 是为 Mac App Store 设计的，会要求 Cursor 为 agent 可能执行的每个二进制文件签名。这会增加显著的复杂度，并通过让 agent 生成或修改的二进制文件继承 Cursor 的信任而打开新的滥用途径。容器会把我们限制在 Linux 二进制上，虚拟机的启动延迟和内存开销则不可接受。

这留下了 Seatbelt，通过 sandbox-exec 访问。它于 2007 年引入、2016 年弃用，但仍被 Chrome 等关键的第三方应用使用。它允许命令在沙箱配置文件（profile）下运行，约束整个子进程树的行为。

该 profile 以细粒度定义权限，通过一种独特的策略语言限制系统调用以及对特定文件和目录的读写。我们在运行时根据工作区级和管理员级设置，以及用户的 .cursorignore 动态生成这一策略。

```
(deny file-write* (regex "^.*\/\\\.vscode($|\/.*)")
)
(deny file-write* (require-all
    (regex "^.*\/\\\.cursor($|\/.*)")
    (require-not (regex "^.*\/\\\.cursor/(rules|commands|worktrees|skills|agents)($|\/.*)")))
)
(deny file-write* (regex "^.*\\\.code-workspace$"))
(deny file-write* (regex "^.*\/\\\.cursorignore$"))
(deny file-write* (regex "^.*\/\\\.git/config$"))
(deny file-write* (regex "^.*\/\\\.git/hooks($|\/.*)")
)
(deny file-write* (regex "^(/private)?/var/folders/.*-cursor(-[a-z]+)?-zsh($|\/.*)")
)
```

#### Linux

Linux 比 macOS 既更容易也更难。内核通过 [Landlock](https://docs.kernel.org/userspace-api/landlock.html) 和 [seccomp](https://man7.org/linux/man-pages/man2/seccomp.2.html) 暴露所需的基元，但用户空间负责把它们组合成可用的沙箱。虽然有几个开源项目有效地结合了这些机制，但都没有支持 .cursorignore 这类功能。

我们决定直接使用 Landlock 和 seccomp。Seccomp 阻断不安全的系统调用，而 Landlock 执行文件系统限制，让我们可以把被忽略的文件对沙箱进程完全隐藏。我们把用户工作区映射到一个 overlay 文件系统，并用无法读取或修改的 Landlocked 副本覆盖被忽略的文件。

查找并重新挂载这些文件是 Linux 沙箱中最慢的部分。像 macOS 那样惰性地过滤文件系统操作会更容易，但 Linux 在 seccomp-bpf 上下文中不容易获取文件路径。

#### Windows

在 Windows 上，我们在 [WSL2](https://learn.microsoft.com/en-us/windows/wsl/about) 中运行我们的 Linux 沙箱。构建一个等效的原生 Windows 沙箱要难得多，因为现有的大多数沙箱基元是为浏览器定制的，不支持通用开发者工具。我们正与 Microsoft 合作，以确保所需的基元变得可用。

### 教 agent 如何使用沙箱

沙箱只有在 agent 能预判哪些命令会在沙箱内成功、并认识到何时需要提权时才有效。让模型理解沙箱需要对 agent harness 做改动。

我们首先更新 Shell 工具的说明，解释沙箱限制：命令是否根据用户设置拥有文件系统、git 或网络访问，以及 agent 在需要时如何请求更高权限。要得到我们满意的基线 harness 改动，需要大量手动测试：我们会执行几次常见的 rollout，注意哪里与预期不同，调整提示词，然后再次运行 rollout。

随后我们用内部基准 Cursor Bench 评估这些改动的影响，对比启用和未启用沙箱的 agent。我们很快注意到一个常见的失败模式：agent 会反复重试同一条终端命令，而不改变权限。

为解决这一点，我们更新了 Shell 工具结果的呈现方式，显式暴露导致失败的沙箱限制，并在某些情况下建议 agent 提权。上线这些提醒后，agent 从沙箱相关的失败中恢复得从容得多，离线评估的表现也显著提升。

不过，离线评估只能描绘图景的一小部分。为了额外确认沙箱不会降低用户体验，我们在生产环境中缓慢推出沙箱。来自内部和外部的反馈给了我们上线该功能的信心。现在，受支持平台上有三分之一的请求在沙箱中运行，我们还接入了 [NVIDIA](https://cursor.com/blog/nvidia) 等许多企业客户。

随着 agent 从生成代码跨越到操作生产系统，提供执行边界至关重要。我们当前的实现是朝这个方向迈出的一步。展望未来，我们尤其对在自身环境约束上训练的沙箱原生 agent 感到兴奋。这些 agent 可以被赋予直接编写脚本和程序的自由，而不局限于工具调用。

如果你有兴趣从事与编程未来相关的深度技术问题，请联系 [hiring@cursor.com](mailto:hiring@cursor.com)。
