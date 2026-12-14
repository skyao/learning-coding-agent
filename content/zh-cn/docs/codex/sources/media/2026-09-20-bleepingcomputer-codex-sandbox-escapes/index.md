---
title: "研究人员逃出 OpenAI Codex 沙箱，在宿主机上执行命令"
linkTitle: "Codex 沙箱逃逸报道"
date: 2026-09-20
originalTitle: "Researchers escape OpenAI Codex sandbox to run commands on host"
sourceUrl: "https://www.bleepingcomputer.com/news/security/researchers-escape-openai-codex-sandbox-to-run-commands-on-host/"
author: "Ax Sharma"
publisher: "BleepingComputer"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex]
updatedAt: "2026-09-21"
dateNote: "date 取页面 JSON-LD 的 datePublished；原文 2026-09-21 补入 OpenAI 的回应。"
---

{{< source-info >}}

**收录说明**：BleepingComputer 的安全新闻，报道 Accomplish AI 披露的两个 Codex 沙箱逃逸漏洞（一手披露另收为社区资料「两次逃出 OpenAI Codex 沙箱」），并在发布次日补入 OpenAI 的回应。直接下载网页，用 extract.py 抽取；删去署名与日期行、评论数、文中一幅第三方广告图和页尾网络研讨会广告、相关文章。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：安全研究人员发现两种逃出 Codex 沙箱的方法，于 8 月 12 日报告给 OpenAI，据 Accomplish AI 的 Oren Yomtov 称八天内修复。Heapjack 针对 Codex Desktop 安装时写入全局配置的 node_repl 组件：可信与不可信的 JS 上下文共享同一 Node 进程的堆，不可信代码可读出令牌后伪造请求，在最严格的 read-only 模式下无需审批即可执行无沙箱命令。Overpatch 位于开源 Codex CLI：apply_patch 按补丁中每个路径的父目录授予写权限，可借此把写权限扩大到整个磁盘。修复版本为 Codex Desktop 构建 26.818.21641 与 Codex CLI 0.149.0；文中还提到 2026 年 7 月 Pillar Security 对多个编程智能体的同类研究，并附 OpenAI 发言人称已在 8 月修复的声明。

**保留理由**：比一手披露多了 OpenAI 的正式回应，是 Codex 沙箱安全事件的媒体记录。

---

![OpenAI](images/img-01-4944f1.jpg)

安全研究人员找到了两种逃出 OpenAI Codex 沙箱的方法，其中一种能够从 Codex 最严格锁定的模式、在无审批提示、屏幕无任何显示的情况下，在开发者的机器上执行命令。

据 Accomplish AI 的 Oren Yomtov 称，两个缺陷都于 8 月 12 日报告给 OpenAI，并在八天内修复。

其中更严重的一个被研究者称为 Heapjack，它把一个日常操作变成了远程代码执行：在 Codex 中打开别人的仓库，问它一个关于代码的问题，那个仓库的作者就能在你的电脑上获得无沙箱的命令执行。

Codex 是 OpenAI 的编码智能体，提供命令行工具和桌面应用两种形态。与竞品智能体一样，它把模型的行动放在沙箱中运行，使不可信的代码无法触及更广泛的系统。这两种逃逸都是从内部攻破这道边界。

## Heapjack

据 [Yomtov 的文章](https://www.accomplish.ai/blog/escaping-the-openai-codex-sandbox-twice/)描述，Heapjack 手法针对的是一个名为 *node\_repl* 的组件，Codex Desktop 在安装时会把它写入全局的 *~/.codex/config.toml* 文件。

这项配置没有选择加入的开关，也没有可以关闭的设置，而且由于这个条目位于共享配置中，普通的 Codex CLI 用户也在从未被询问的情况下继承了同一个工具。

*node\_repl* 运行单个 Node.js 进程，该进程持有两个独立的 JavaScript 执行上下文。一个是可信的，包含 OpenAI 自己的代码。另一个是不可信的，运行智能体的代码。可信上下文通过出示每次运行新生成的随机令牌来证明自己是可信的。

问题在于两个上下文位于同一个 Node 进程中，共享同一个内存堆，所以那个令牌不过是内存里的一个字符串，不可信一侧能够读到它。

![Heapjack 攻击路径（Accomplish.ai）](images/img-03-37c026.jpg)

**Heapjack 攻击路径**（Accomplish.ai）

不可信代码用 *v8.getHeapSnapshot()* 抓取堆快照，并尝试每一个形态像 UUID 的字符串。猜错会返回「not authorized」。用正确的令牌配上错误参数会返回真正的校验错误，这就告诉攻击者令牌是对的。

拿到令牌后，不可信代码把自己的请求写进可信上下文用来与原生、无沙箱的父进程通信的同一条管道。

父进程校验令牌，看到它有效，就执行工作。概念验证使用了系统的 'open' 命令，在 Codex 进程树之外完全启动一个应用。同样的访问权限可以触达任何 Unix socket——Docker 守护进程的 socket 是显而易见的目标——以及一个用于编辑全局配置文件的工具。

所有这些都在 read-only 模式下运行，这是最严格的沙箱模式，智能体本不应写入任何东西。

## Overpatch

第二个缺陷 Overpatch 位于开源的 Codex CLI 中。在 workspace-write 模式下，智能体只能写入项目文件夹内部，而针对家目录的 shell 命令会被拒绝。

研究者让 Codex 自己的补丁工具 apply\_patch 照样在那里写入。

该工具会给补丁中每个路径的父文件夹授予写访问权限。写上 '/tmp'，它就授予了对磁盘根目录的写访问权限。

可用的利用方式使用一个包含两处改动的补丁：一处写上 '/tmp'，除了扩大权限之外没有任何实际作用；另一处通过一个指向家目录的符号链接，向 '.zshrc' 追加一行。

去掉第一处改动，写入就会被拒绝。带上它，开发者打开的下一个终端就会在无沙箱的情况下执行攻击者的那一行。

## 同一个底层错误

两个缺陷形态相同：执行机制就住在它本应约束的东西内部。*apply\_patch* 依据攻击者提供的输入算出自己的权限。*node\_repl* 把区分可信与不可信代码的密钥保存在与不可信代码相同的内存中。

在每种情况下，沙箱都是从内部被要求放行某些东西。

这类缺陷并不新鲜。2026 年 7 月，[Pillar Security 的研究人员演示了](https://www.bleepingcomputer.com/news/security/cursor-codex-gemini-cli-antigravity-hit-by-sandbox-escapes/)同样的思路在 Cursor、Codex、Gemini CLI 和 Google 的 Antigravity 上成立：一个留在沙箱内的智能体写出一个文件，稍后由沙箱外的可信工具执行它。

针对 Yomtov 在 X 上的帖子，一位评论者[写道](https://x.com/0zSchnack/status/2100164179399242043)：「V8 上下文隔离的是全局对象，而不是内存，所以这个沙箱其实只是堆从未同意过的一个承诺。」另一位把信任边界称为「[一个房间隔断](https://x.com/ctfstudent/status/2100281489774526867)」。默认启用这一行为本身也招来质疑，有人问为什么一个特权令牌可以从不可信的 JavaScript 触达。

## 该怎么做

据 Accomplish 称，OpenAI 在 Codex Desktop 构建 26.818.21641 中修复了 Heapjack，在 Codex CLI 0.149.0 中修复了 Overpatch。

用户应更新到这些或更新的版本。Yomtov 感谢 OpenAI 在他报告后的八天内解决了这两个问题。

BleepingComputer 在发布前联系 OpenAI 请求置评。

在今日给 BleepingComputer 的声明中，一位 OpenAI 发言人感谢了研究人员：

「我们感谢研究人员联系我们并分享他们的发现。我们在 8 月解决了这两个问题，但我们还在持续加强沙箱，最近的更新收紧了智能体可以写文件的位置控制，并扩大了这些防护措施在各平台上的测试。」

*更新，9 月 21 日，05:29 AM ET：补充发布后收到的 OpenAI 声明。*
