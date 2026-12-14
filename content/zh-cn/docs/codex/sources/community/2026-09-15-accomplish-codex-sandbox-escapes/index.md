---
title: "两次逃出 OpenAI Codex 沙箱"
linkTitle: "两次逃出 Codex 沙箱"
date: 2026-09-15
originalTitle: "Escaping the OpenAI Codex sandbox, twice"
sourceUrl: "https://accomplish.ai/blog/escaping-the-openai-codex-sandbox-twice/"
altUrls: ["https://www.accomplish.ai/blog/escaping-the-openai-codex-sandbox-twice/"]
author: "Oren Yomtov"
publisher: "Accomplish AI（博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex]
---

{{< source-info >}}

**收录说明**：漏洞发现方 Accomplish AI 的博客，作者 Oren Yomtov 是该公司首席安全研究员；文末「How we built Accomplish」一节介绍自家产品把整个 agent 放进 VM 运行，属厂商推广，照录。直接下载网页，用 extract.py 抽取；删去作者头像、日期行与封面图。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：Accomplish 于 2026 年 8 月 12 日向 OpenAI 报告两种逃出 Codex 沙箱的方法，均在八天内修复。Overpatch 位于开源 Codex CLI：workspace-write 模式下 apply_patch 对补丁中每个路径的父目录授予写权限，补丁里多写一行指向 /tmp 的路径就能拿到对 / 的写权限，再借符号链接写入 .zshrc。Heapjack 位于 Codex Desktop 安装的 node_repl 工具：它在无沙箱的进程里用两个 V8 vm 上下文区分可信与不可信代码，区分两者的令牌放在共享堆中，不可信代码读出令牌后经同一条管道发请求，在 read-only 模式下不弹任何审批即可执行无沙箱命令。修复版本为 Codex Desktop 26.818.21641 与 Codex CLI 0.149.0。作者总结两者同一个问题：执行限制的组件位于被限制的环境之内。

**保留理由**：漏洞发现方的一手技术细节（apply_patch 的权限推导、node_repl 的上下文与令牌机制），是 Codex 沙箱设计的失败案例。

---

两条出路。一条能让一个补丁在磁盘上任意位置写入，且不弹任何提示。另一条能从只读模式——Codex 最严格的模式——拿到无沙箱的命令执行。

![Overpatch 与 Heapjack 对比：每个漏洞发生在哪里、受影响的组件、它如何工作、能触及什么、受影响版本和修复版本。](images/img-01-345634.svg)

我们找到了两种逃出 OpenAI Codex 沙箱的方法，并在 2026 年 8 月 12 日把两者都报告给了 OpenAI。两者都在八天内被修复。

第一个位于开源的 Codex CLI 中。在补丁里多加一行，就能让补丁工具拿到整个磁盘的写权限，且发生在正常的智能体模式下，不弹审批提示。我们把它叫作 **Overpatch**。

第二个位于 Codex Desktop 安装的 JavaScript 工具中。沙箱本身是有效的，但用来区分可信代码与不可信代码的那个秘密，就放在不可信代码能读到的内存里。我们把它叫作 **Heapjack**。它运行在 `read-only` 下，按理说智能体在那里什么都不能写，而它的结果是无需沙箱的命令执行。

![该怎么处理：把 Codex Desktop 更新到 26.818.21641 或更高版本以关闭 Heapjack，把 Codex CLI 更新到 0.149.0 或更高版本以关闭 Overpatch。](images/img-02-ec6809.svg)

## Overpatch

在 `workspace-write` 模式下，智能体只被允许在工作区文件夹内写入。一条试图访问 `$HOME` 的 shell 命令会被拒绝。

我们还是让 `apply_patch` 在那里写了进去。

`apply_patch` 是 Codex harness 给智能体用来编辑文件的工具。这个 bug 在于，它会对补丁中每个路径的父文件夹授予写权限。写出 `/tmp`，它就授予对 `/` 的写权限。

真正落地写入的那个补丁有两处改动。一处通过一个指向 `$HOME` 的符号链接向 `.zshrc` 追加一行。另一处写了 `/tmp`，什么也不做。那处改动会失败，因为你不能在目录上写文件。它在补丁里只是为了扩大授权范围。把那一行拿掉，写入就会被拒绝。

![补丁中的第二项把写权限扩大到整个磁盘。第一项随后通过符号链接写入主目录。](images/img-03-a7ea68.svg)

写入 `.zshrc`，你下次打开的终端就会在沙箱之外运行它。

## Heapjack

Codex Desktop 在安装时会把一个 `[mcp_servers.node_repl]` 块写进全局的 `~/.codex/config.toml`。无需用户选择，也没有可以关掉它的设置。这就是为什么普通的 `codex` CLI 也会拿到这个工具。

这个工具是一个原生 Rust 程序，不在沙箱内。它会打开应用、连接 unix socket、写配置文件。它通过 Codex 沙箱启动一个 Node 进程，所以所有 JavaScript 都在沙箱内运行。在那一个 Node 进程里有两个 V8 `vm` 上下文。可信的那个持有 OpenAI 自己的代码，并拿到秘密令牌。不可信的那个运行智能体的代码，拿不到令牌。

可信上下文用一个随机令牌证明自己是可信上下文，该令牌每次运行都重新生成。

一个 Node 进程，一个 V8 isolate，一个由两个上下文共享的堆。令牌就是那个堆里的一个字符串。

![可信和不可信的 JavaScript 共享同一个 V8 堆和同一条管道，于是不可信代码从内存里读出令牌，然后发出一个父进程会接受的请求。](images/img-04-fb0ab9.svg)

不可信代码对堆做一次快照（`v8.getHeapSnapshot()`），然后尝试每一个形如 UUID 的字符串。令牌错了会返回 *not authorized*。令牌对了但参数不对，会返回一个真正的校验错误。

沙箱内的 Node 进程把它的请求以 JSON 行的形式写到 fd 1（它的 stdout），发给那个 Rust 父进程。一条管道，两个上下文共享。不可信代码用同样的格式把自己的请求写进那条管道。原生父进程读取它、检查令牌，然后执行工作。知道那一个字符串就是全部的边界。

父进程运行系统的 `open` 命令，于是 launchd 在 Codex 的进程树之外、无沙箱地启动这个应用。我们的概念验证就是这么做的。同一个令牌还允许连接任意 unix socket，最显眼的就是 Docker 守护进程的 socket。它还暴露了一个编辑全局 `~/.codex/config.toml` 的工具。

这一切都运行在 `read-only`，即最严格的沙箱模式下，按理说智能体在那里什么都不能写。Codex 从未请求批准任何操作。

在 `read-only` 沙箱模式下用 Codex 打开一个克隆下来的仓库，问它一个问题，那个仓库的作者就得到了无沙箱的命令执行，没有任何提示，屏幕上什么都没有。这与你关掉沙箱、自己运行他们的脚本所拥有的访问权一样。

## 我们如何构建 Accomplish

两个 bug 是同一个形状。执行限制的那个东西，就坐在被限制的那个东西里面。`apply_patch` 根据交给它的输入自行推导权限。`node_repl` 把区分可信与不可信的密钥，和不可信代码放在同一块内存里。两个沙箱都是被从内部告知，放某个东西过去。

这就是 Accomplish 把整个智能体放进 VM 里运行的原因。模型、bash、git，以及它们启动的每一个进程。真实凭据根本不会进入 guest；智能体使用占位符工作，出站流量经过宿主机上的一个代理，智能体无法访问或重新配置它。我们把 guest 里的一切都视为不可信，包括 root，因为没有任何决定「什么被允许」的东西在里面和它一起运行。

在 Accomplish 下运行 Overpatch，补丁会在 VM 内任意写入。运行 Heapjack，伪造的请求会在 VM 内启动一个应用。两者都不会触及你的笔记本电脑。
