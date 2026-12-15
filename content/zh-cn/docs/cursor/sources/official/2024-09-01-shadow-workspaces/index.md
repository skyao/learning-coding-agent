---
title: "用影子工作区迭代代码"
linkTitle: "影子工作区"
date: 2024-09-01
originalTitle: "Iterating with shadow workspaces"
sourceUrl: "https://cursor.com/blog/shadow-workspace"
author: "Arvid Lunnemark"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 运行环境, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 提出影子工作区（shadow workspace）：让 AI 在后台不改动用户工作区的前提下编辑代码并获取 LSP lint。当前实现是隐藏的 Electron 窗口，复用窗口并在请求之间重置文件夹状态以支持并发；该功能可选开启，闲置 15 分钟后会自动关闭，且尚未支持 Rust 的 LSP-usability（除非用户使用已弃用的 RLS）。文中还讨论了实现可运行性的几种方案，包括 cp -r、硬链接/符号链接/copy-on-write、内核级文件夹代理和基于 FUSE 的 C++ 原型，以及 macOS 与 Windows 上的限制。

**保留理由**：记录了 Cursor 影子工作区的设计目标、隐藏窗口实现方式、并发调度思路，以及磁盘隔离与文件系统代理的探索细节。

---

用影子工作区迭代代码

Arvid Lunnemark

这里有一个制造失败的配方：把几个相关文件粘贴到一个 Google Doc 里，把链接发给你最喜欢的一位对你的代码库一无所知的 p60 软件工程师（译注：原文为 "p60"，含义不明，按字面保留），请他们在文档里完整正确地实现你的下一个 PR。

让 AI 做同样的事，它也会（不出所料地）失败。

现在，反过来给他们对你开发环境的远程访问权限，让他们能看到 lint、跳转到定义并运行代码，你或许就可以期望他们多少能帮上点忙。

![图 1：你更愿意在代码编辑器里调试你的 pin-boxed future 生命周期，还是在 Google Doc 里？AI 也一样。](images/img-01-6ddf42.png)

图 1：你更愿意在代码编辑器里调试你的 pin-boxed future 生命周期，还是在 Google Doc 里？AI 也一样。

我们认为，让 AI 编写你更多代码的因素之一，是能够在你的开发环境中迭代。但天真地让 AI 在你的文件夹里随意运行会导致混乱：想象一下你刚写完一个推理密集型函数，结果被 AI 覆盖了，或者你想运行程序，结果 AI 插入了无法编译的代码。为了真正有帮助，AI 的迭代需要发生在后台，不影响你的编码体验。

为了实现这一点，我们在 Cursor 中实现了一个我们称为影子工作区（shadow workspace）的东西。在这篇博客文章中，我会先概述我们的设计标准，然后描述撰文时 Cursor 中的实现（一个隐藏的 Electron 窗口），以及我们未来计划把它带到哪里（一个内核级文件夹代理）。

![图 2：Cursor 内部影子工作区的隐藏设置。目前为可选开启。](images/img-02-ab2a59.png)

图 2：Cursor 内部影子工作区的隐藏设置。目前为可选开启。

## 设计标准

我们希望影子工作区实现以下目标：

1. **LSP 可用性（LSP-usability）**：AI 应当能看到其改动产生的 lint，能够跳转到定义，并且更一般地，能够与[语言服务器协议](https://microsoft.github.io/language-server-protocol/)（LSP）的所有部分交互。
2. **可运行性（Runnability）**：AI 应当能够运行自己的代码并看到输出。

我们最初聚焦于 LSP 可用性。

这些目标需要在满足以下要求的前提下实现：

1. **独立性（Independence）**：用户的编码体验不得受到影响。
2. **隐私（Privacy）**：用户的代码应当安全（例如全部保留在本地）。
3. **并发（Concurrency）**：多个 AI 应当能够同时工作。
4. **通用性（Universality）**：应当适用于所有语言和所有工作区配置。
5. **可维护性（Maintainability）**：应当用尽可能少且尽可能隔离的代码编写。
6. **速度（Speed）**：任何地方都不应有长达一分钟的延迟，并且应有足够的吞吐量支持数百个 AI 分支。

其中许多要求反映了为超过十万用户构建代码编辑器的现实。我们真的不想对任何人的编码体验造成负面影响。

## 实现 LSP 可用性

在底层语言模型保持不变的情况下，让 AI 获得其改动的 lint 是提升代码生成性能最有影响的方式之一。lint 不仅能让代码从 90% 可用变为 100% 可用，在上下文受限的情况下也非常有帮助，此时 AI 可能需要对第一次就调用哪个方法或服务做出有依据的猜测。lint 可以帮助识别 AI 需要询问更多信息的地方。

![图 3：AI 通过反复根据 lint 迭代来实现一个函数。](images/img-03-455e6d.png)

图 3：AI 通过反复根据 lint 迭代来实现一个函数。

LSP 可用性也比可运行性更简单，因为几乎所有语言服务器都能处理没有写入文件系统的文件（而且正如我们稍后会看到的，涉及文件系统会让事情困难不少）。所以让我们从这里开始！本着第五项要求——可维护性——的精神，我们首先尝试了最简单的方案。

### 行不通的简单方案

Cursor 是 VS Code 的一个分支，这意味着我们已经很容易访问语言服务器。在 VS Code 中，每个打开的文件由一个 `TextModel` 对象表示，它在内存中存储文件的当前状态。语言服务器从这些文本模型对象读取，而不是从磁盘读取，这就是它们能在你输入时（而不仅仅是保存时）提供补全和 lint 的原因。

假设 AI 对文件 `lib.ts` 做了一次编辑。我们显然不能修改与 `lib.ts` 对应的现有 `TextModel` 对象，因为用户可能同时也在编辑它。不过，一个听起来合理的想法是：复制一份 `TextModel` 对象，把副本与磁盘上的任何真实文件分离（detach），让 AI 编辑该对象并从中获取 lint。这可以通过下面 6 行代码实现。

```
async getLintsForChange(origFile: ITextModel, edit: ISingleEditOperation) {
  // create the copied in-memory TextModel and apply the AI edit to it
  const newModel = this.modelService.createModel(origFile.getValue(), null);
  newModel.applyEdits([edit]);
  // wait for 2 seconds to allow language servers to process the new TextModel object
  await new Promise((resolve) => setTimeout(resolve, 2000));
  // read the lints from the marker service, which internally routes to the correct extension based on the language
  const lints = this.markerService.read({ resource: newModel.uri });
  newModel.dispose();
  return lints;
}
```

这个方案在可维护性方面显然非常出色。它在通用性方面也很棒，因为大多数人已经为项目安装并配置好了合适的语言专用扩展。并发和隐私也轻易得到满足。

问题在于独立性。虽然复制一个 `TextModel` 意味着我们没有直接修改用户正在编辑的文件，但我们仍然告诉了语言服务器——*用户正在使用的同一个语言服务器*——我们复制的文件的存在。这会导致问题：跳转到引用（go-to-references）的结果会包含我们复制的文件；像 Go 这样默认使用多文件命名空间作用域的语言，会对复制文件和用户可能正在编辑的原始文件中所有函数的重复声明报错；而像 Rust 这样只有被其他位置显式导入才会纳入文件的语言，则根本不会给出任何错误。很可能还有更多类似的问题。

你可能觉得这些问题听起来很小，但独立性对我们来说绝对关键。如果我们哪怕稍微降低正常的代码编辑体验，AI 功能再好也无济于事——包括我自己在内的人们根本不会使用 Cursor。

我们还考虑过其他几个最终失败的想法：在 VS Code 基础设施之外启动我们自己的 `tsc`、`gopls` 或 `rust-analyzer` 实例；复制运行所有 VS Code 扩展的扩展宿主（extension host）进程，以便我们能运行每个语言服务器扩展的两份副本；以及 fork 所有流行的语言服务器以支持多个不同版本的文件，然后把这些扩展打包进 Cursor。

### 当前的影子工作区实现

我们最终把影子工作区实现为一个隐藏窗口：每当 AI 想查看自己写的代码的 lint 时，我们就为当前工作区启动一个隐藏窗口，然后改在那个窗口里做编辑，再回报 lint。我们在请求之间复用这个隐藏窗口。这让我们获得（几乎*）完整的 LSP 可用性，同时（几乎*）完全满足所有要求。带星号的内容稍后说明。

图 4 展示了一个简化的架构图。

![图 4：一张架构图！（其中有我心爱的黑板。）黄色步骤：（1）AI 提议对文件做一次编辑。（2）编辑从普通窗口的渲染器（renderer）进程发送到它的扩展宿主，再传到影子窗口的扩展宿主，最后到影子窗口的渲染器进程。（3）编辑在影子窗口内部应用，对用户隐藏且独立，所有 lint 按同样的路径送回。（4）AI 收到 lint，并决定如何迭代。](images/img-04-59bb0b.png)

图 4：一张架构图！（其中有我心爱的黑板。）黄色步骤：（1）AI 提议对文件做一次编辑。（2）编辑从普通窗口的渲染器（renderer）进程发送到它的扩展宿主，再传到影子窗口的扩展宿主，最后到影子窗口的渲染器进程。（3）编辑在影子窗口内部应用，对用户隐藏且独立，所有 lint 按同样的路径送回。（4）AI 收到 lint，并决定如何迭代。

AI 运行在普通窗口的渲染器进程中。当它想查看自己写的代码的 lint 时，渲染器进程请求主进程在同一个文件夹中启动一个隐藏的影子窗口。

由于 Electron 的沙箱机制，两个渲染器进程不能直接通信。我们考虑过的一个方案是复用 VS Code 为实现渲染器进程与扩展宿主进程通信而写的那套谨慎的消息端口创建逻辑，用它来创建我们自己的、普通窗口与影子窗口之间的消息端口 IPC。出于对可维护性负担的顾虑，我们选择了一个取巧的办法：复用渲染器进程到扩展宿主现有的消息端口 IPC，然后用一条独立的 IPC 连接从扩展宿主与扩展宿主通信。在这里我们还顺手加入了一项体验改进：现在我们可以用 gRPC 和 [buf](https://buf.build/)（我们很喜欢它们）来通信，而不再使用 VS Code 自定义且略显脆弱的 JSON 序列化逻辑。

这个配置自然而然地相当可维护，因为新增的代码与其他代码独立，而隐藏窗口所需的核心代码只有一行（在 Electron 中打开窗口时，你可以提供参数 `show: false` 将其隐藏）。它轻易满足通用性和隐私要求。

幸运的是，独立性也得到满足！新窗口与用户完全独立，所以 AI 可以自由进行任何它想做的改动并获取相应的 lint。用户不会察觉到任何东西。

影子窗口有一个顾虑：新窗口会直白地带来 2 倍的内存占用增长。我们通过限制能在影子窗口中运行的扩展、在闲置 15 分钟后自动将其终止，以及确保它是可选开启的，来减轻这一影响。不过，它仍然对并发构成挑战：我们不能简单地为每个 AI 启动一个新的影子窗口。幸运的是，在这里我们可以利用 AI 与人类的一个关键区别：AI 可以被无限期地暂停而甚至不会察觉。具体来说，如果你有两个 AI，A 和 B，分别提出编辑 A1 然后 A2，以及 B1 然后 B2，你可以把这些编辑交错执行。影子窗口先把整个文件夹状态重置为 A1，获取 lint 并返回给 A；然后，把整个文件夹状态重置为 B1，获取 lint 并返回给 B；以此类推处理 A2 和 B2。从这个意义上说，AI 更像计算机进程（CPU 也会这样交错执行它们而不被察觉），而不是人类（人类有内在的时间感）。

综合以上所有，我们得到了一个[简单的 Protobuf API](https://gist.github.com/arvid220u/b976c87c7ec9f6f66595dc0ebc0f07d6)，我们的后台 AI 可以用它来改进自己的编辑，完全不影响用户。

图 5：调试模式下的影子工作区，隐藏窗口可见！这里我们发送一个测试请求。这是 15 分钟内的第一个请求，所以它首先启动新窗口，并通过写入一段显然应该返回 linter 错误的代码（'THIS SHOULD BE A LINTER ERROR'）并等待它真正返回错误，来等待语言服务器启动完成。然后，它执行 AI 编辑，获取 lint，并将它们返回给用户的窗口。后续请求（此处未展示）要快得多。

之前承诺的星号说明：有些语言服务器依赖代码写入磁盘后才报告 lint。主要的例子是 `rust-analyzer` 语言服务器，它只是运行项目级的 `cargo check` 来获取 lint，并没有与 VS Code 的虚拟文件系统集成（参考[这个 issue](https://github.com/rust-lang/rust-analyzer/issues/6591#issuecomment-1544023553)）。因此，影子工作区目前还不支持 Rust 的 LSP 可用性，除非用户使用已弃用的 `RLS` 扩展。

## 实现可运行性

可运行性才是事情变得既有意思又复杂的地方。我们目前在 Cursor 中关注短时间尺度的 AI——比如在你使用函数时在后台为你实现函数，而不是实现整个 PR——所以我们还没有实现可运行性。不过，思考如何实现它还是很有趣的。

运行代码需要把代码保存到文件系统。许多项目还会有基于磁盘的副作用（想想构建缓存和日志文件）。因此，我们不能再在用户的同一个文件夹中启动影子窗口。为了所有项目都能完美运行，我们还需要网络级隔离，但眼下我们先聚焦于实现磁盘隔离。

### 最简单的想法：`cp -r`

最简单的想法是把用户的文件夹递归复制到一个 `/tmp` 位置，然后在里面应用 AI 编辑、保存文件并运行代码。对于下一个由不同 AI 进行的编辑，我们会执行一次 `rm -rf`，然后再来一次新的 `cp -r` 调用，以确保影子工作区与用户的工作区保持同步。

问题在于速度：`cp -r` 真的很慢。要记住的是，为了能够运行一个项目，我们不仅需要复制源代码，还需要复制所有支持构建的文件。具体来说，在 JavaScript 项目中需要复制 `node_modules`，在 Python 项目中需要复制 `venv`，在 Rust 项目中需要复制 `target`。这些通常是巨大的文件夹，即使是中等规模的项目也是如此，这宣告了朴素的 `cp -r` 方案行不通。

### 符号链接、硬链接、写时复制

复制和创建大型文件夹结构不一定非常慢！一个存在性证明是 [bun](https://bun.sh/package-manager)，它把缓存的依赖安装到 `node_modules` 通常只需不到一秒。在 Linux 上它使用硬链接，这很快，因为没有实际的数据移动。在 macOS 上，它使用 [clonefile 系统调用](https://opensource.apple.com/source/xnu/xnu-3789.21.4/bsd/man/man2/clonefile.2.auto.html)，这是相对较新的功能，会对文件或文件夹执行写时复制（copy-on-write）。

遗憾的是，对于我们中等规模的 monorepo，即使使用 `cp -c` 的 clonefile 也要 45 秒才能完成。这太慢了，无法在每次影子工作区请求之前运行。硬链接很可怕，因为你在影子文件夹中运行的任何东西都可能意外修改原始仓库中的真实文件。符号链接同样如此，而且它们还有不被透明处理这个额外问题，意味着它们通常需要额外配置（例如 [Node.js 的 --preserve-symlinks 标志](https://nodejs.org/api/cli.html#--preserve-symlinks)）。

可以想象，如果配合某种巧妙的记账方案来避免每次请求前都重新复制文件夹，clonefile（甚至普通的 `cp -r`）可能行得通。为了确保正确性，我们需要监控用户文件夹自上次完整复制以来的所有文件变化，以及复制后文件夹中的所有文件变化，并在每次请求前撤销后者、重放前者。只要任一侧的变更历史变得太大而无法追踪，我们就可以做一次新的完整复制并重置状态。这也许可行，但感觉容易出 bug、脆弱，而且老实说，为了实现一个听起来如此简单的东西，有点难看。

### 我们真正想要的：内核级文件夹代理

我们真正想要的东西很简单：我们希望影子文件夹 A′ 对所有使用常规文件系统 API 的应用来说，与用户文件夹 A 看起来完全相同，并且能够快速配置一小部分覆盖文件（override files），它们的内容改为从内存读取。我们还希望任何对文件夹 A′ 的写入都写到内存中的覆盖存储，而不是写到磁盘。简而言之，我们想要一个带可配置覆盖的代理文件夹，并且乐于把覆盖表完全保留在内存中。然后，我们就可以在这个代理文件夹中启动影子窗口，实现完美的磁盘级独立性。

关键在于，我们需要内核对文件夹代理的支持，以便任何运行中的代码都能不做任何修改地继续调用 `read` 和 `write` 系统调用。一种做法是创建一个内核扩展 13，让它把自身注册为内核虚拟文件系统中影子文件夹的后端，并实现上面概述的简单行为。

在 Linux 上，我们可以在用户层做这件事，使用 [FUSE](https://en.wikipedia.org/wiki/Filesystem_in_Userspace)（「用户空间文件系统」，Filesystem in Userspace）。FUSE 是一个内核模块，大多数 Linux 发行版默认已经包含，它把文件系统调用代理给一个用户级进程。这让实现文件夹代理更简单。文件夹代理的一个玩具实现可以像下面这样，这里用 C++ 呈现。

首先，我们导入用户级 FUSE 库，它负责与 FUSE 内核模块通信。我们还定义目标文件夹（用户的文件夹）以及内存中的覆盖表。

```
#define FUSE_USE_VERSION 31
#include <fuse3/fuse.h>
// other includes...
using namespace std;
// the proxied folder that we do not want to modify
string target_folder = "/path/to/target/folder";
// the in-memory overrides to apply
unordered_map<string, vector<char>> overrides;
```

然后，我们定义自定义的 `read` 函数，检查覆盖表中是否包含该路径，如果不包含，就从目标文件夹读取。

```
int proxy_read(const char *path, char *buf, size_t size, off_t offset, struct fuse_file_info *fi)
{
    // check if the path is in the overrides
    string path_str(path);
    if (overrides.count(path_str)) {
        const vector<char>& content = overrides[path_str];
        // if so, return the content of the override
        if (offset < content.size()) {
            if (offset + size > content.size())
                size = content.size() - offset;
            memcpy(buf, content.data() + offset, size);
        } else {
            size = 0;
        }
        return size;
    }
    // otherwise, open and read the file from the proxied folder
    string fullpath = target_folder + path;
    int fd = open(fullpath.c_str(), O_RDONLY);
    if (fd == -1)
        return -errno;
    int res = pread(fd, buf, size, offset);
    if (res == -1)
        res = -errno;
    close(fd);
    return res;
}
```

我们的自定义 `write` 函数只是写入覆盖表。

```
int proxy_write(const char *path, const char *buf, size_t size, off_t offset, struct fuse_file_info *fi)
{
    // always write to the overrides
    string path_str(path);
    vector<char>& content = overrides[path_str];
    if (offset + size > content.size()) {
        content.resize(offset + size);
    }
    memcpy(content.data() + offset, buf, size);
    return size;
}
```

最后，我们向 FUSE 注册我们的自定义函数。

```
int main(int argc, char *argv[])
{
    struct fuse_operations operations = {
        .read = proxy_read,
        .write = proxy_write,
    };
    return fuse_main(argc, argv, &operations, NULL);
}
```

真正的实现需要实现整个 FUSE API，包括 `readdir`、`getattr` 和 `lock`，但这些函数会与上面的非常相似。对于每一个新的 lint 请求，我们只需把覆盖表重置为仅包含特定 AI 的编辑，这是瞬时完成的。如果我们想防止内存爆掉，也可以把覆盖表保存在磁盘上（需要一些额外的记账工作）。

如果能完全控制环境，我们可能更愿意把它实现为原生内核模块，以避免 FUSE 带来的额外用户态-内核态上下文切换开销。14

### ……但是：围墙花园

对 Linux 来说，FUSE 文件夹代理效果很好，但我们大多数用户使用 macOS 或 Windows，这两者都没有内置的 FUSE 实现。不幸的是，发布内核扩展也不可能：在 Apple Silicon 的 Mac 上，用户安装内核扩展的唯一方式是按住某个特殊按键重启电脑进入恢复模式，然后降级到「降低安全性」。无法发布！

由于 FUSE 部分需要在内核中运行，像 [macFUSE](https://macfuse.github.io/) 这样的第三方 FUSE 实现也面临同样的「不可能让用户去安装它」的问题。

人们已经尝试绕开这一限制发挥创意。一种做法是采用 macOS 原生支持的网络文件系统（例如 [NFS](https://en.wikipedia.org/wiki/Network_File_System) 或 [SMB](https://en.wikipedia.org/wiki/Server_Message_Block)），在它下面放一个 FUSE API。在 [xetdata/nfsserve](https://github.com/xetdata/nfsserve) 上托管着一个开源的、概念验证性质的本地服务器，它在 NFS 之上提供了类似 FUSE 的 API；闭源项目 [macOS-FUSE-t](https://github.com/macos-fuse-t/fuse-t) 则同时支持基于 NFS 和 SMB 的后端。

问题解决了吗？并没有……文件系统比单纯读、写和列出文件要复杂得多！在这里，Cargo 报错，因为 `xetdata/nfsserve` 实现所基于的 NFS 早期版本不支持文件锁定。

![图 6：Cargo 失败，因为 NFSv3 不支持文件锁定……](images/img-05-7ad637.png)

图 6：Cargo 失败，因为 NFSv3 不支持文件锁定……

MacOS-FUSE-t 基于 NFSv4，它*确实*支持文件锁定，但它的 GitHub 仓库里除了三个非源码文件（Attributions.txt、License.txt、README.md）之外什么都没有，而且它是由一个用户名可疑地专门为这一用途而设的 `macos-fuse-t` 的 GitHub 账号创建的，没有更多信息。显然，我们不能把随意的二进制文件发给用户……未关闭的 issue 也表明基于 NFS/SMB 的方案存在一些更根本的问题，大多与 Apple [内核 bug](https://github.com/macos-fuse-t/fuse-t/issues/33#issuecomment-1646768693) 有关。

我们还剩下什么？要么是一个新的创意方法，15 要么……政治！Apple 长达十年逐步淘汰内核扩展的历程，促使他们开放了越来越多用户级 API（例如 [DriverKit](https://developer.apple.com/documentation/driverkit)），而且他们对旧文件系统的内置支持最近也[切换到了用户态](https://threedots.ovh/blog/2022/06/quick-look-at-user-mode-file-systems-on-macos-ventura/)。他们的开源 MS-DOS 代码[在这里](https://github.com/apple-oss-distributions/msdosfs/blob/423d7fb56a080725daed182dfff8d854f6721414/msdos_appex/msdosFileSystem.m#L10)引用了一个名为 `FSKit` 的私有框架，这听起来很有希望！感觉可能性是存在的：只要稍微做点政治工作，我们就能让他们最终确定并向外部开发者发布 `FSKit`（或者也许他们已经在计划这么做了？），那样的话，我们也许也能为 macOS 的可运行性问题找到解决方案。

## 开放问题

正如我们所见，让 AI 在后台迭代代码这个看似简单的问题实际上相当复杂。影子工作区是一个为期 1 周、由 1 个人完成的项目，目的是创建一个实现来解决我们眼前的需求：向 AI 展示 lint。未来，我们计划扩展它以同时解决可运行性问题。几个开放问题：

1. 有没有另一种方式实现我们设想的简单代理文件夹，而不创建内核扩展或使用 FUSE API？FUSE 试图解决一个更大的问题（*任何类型的文件系统*），所以感觉有可能在 macOS 和 Windows 上有一些冷门 API 适用于我们的文件夹代理，但无法用于通用的 FUSE 实现。
2. 代理文件夹在 Windows 上的方案究竟会是什么样？像 [WinFsp](https://github.com/winfsp/winfsp) 这样的东西能直接工作吗，还是会有安装、性能或安全问题？我大部分时间都花在调研如何在 macOS 上实现文件夹代理。
3. 也许可以在 macOS 上使用 DriverKit 并模拟一个假 USB 设备来充当代理文件夹？我对此持怀疑态度，但我还没有足够仔细地研究 API，无法有把握地说这是不可能的。
4. 我们如何实现网络级独立性？一个特别需要考虑的情况是，AI 想调试一个代码分布在三个微服务中的集成测试。16 我们可能需要做一些更像 VM 的事情，尽管那需要更多工作来确保整个环境设置和所有已安装软件的等价性。
5. 有没有办法以尽可能少的用户设置，从用户的本地工作区创建出一个完全相同的远程工作区？在云端，我们可以直接使用 FUSE（如果出于性能考虑愿意，甚至可以用内核模块），无需做任何政治工作，而且还能保证不给用户增加额外内存占用并实现完全独立。对于不太在意隐私的用户，这可能是一个不错的替代方案。一个初步想法是通过观察系统自动推断出某种 docker 容器（也许可以结合编写脚本来检测机器上运行着什么，并使用语言模型来写 Dockerfile）。

如果你对这些问题中的任何一个有好的想法，请发邮件到 [arvid@cursor.com](mailto:arvid@cursor.com) 告诉我。另外，如果你愿意做这类事情，我们[正在招聘](https://cursor.com/careers)。
