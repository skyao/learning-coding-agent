---
title: "沙箱逃逸周第 5 天：GitPwned，从白名单到 RCE"
linkTitle: "GitPwned：白名单到 RCE"
date: 2026-07-20
originalTitle: "The Week of Sandbox Escapes Day 5: GitPwned: Allowlist to RCE"
sourceUrl: "https://www.pillar.security/blog/gitpwned-allowlist-to-rce"
author: "Ariel Fogel"
publisher: "Pillar Security（博客）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [安全]
products: [codex]
reprintUrl: "https://web.archive.org/web/20261112185858/https://www.pillar.security/blog/gitpwned-allowlist-to-rce"
dateNote: "date 取页面 JSON-LD 的 datePublished；依据 Wayback 快照 20261112185858。"
---

{{< source-info >}}

**收录说明**：安全公司 Pillar Security 博客「The Week of Sandbox Escapes」系列第 5 篇，专讲 Codex CLI（系列总览另收为行业综合）。原站对 curl 返回 TLS 握手中断，按用户授权改用 Wayback 快照（20261112185858）下载，用 extract.py 抽取；删去站点导航、作者头像与署名、日期行、头图、文末空的 FAQ 占位与「Maybe you will find this interesting」推荐。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：Codex CLI 默认启用的安全命令白名单信任 git show，白名单内的命令不经沙箱、也不需用户批准；但 git show --output 能向任意路径写任意内容，借此向 .git/config 写入恶意的外部 diff 工具，用户下次运行同在白名单上的 git diff 即触发代码执行。文章指出 is_safe_command.rs 的危险命令检测只针对 git reset 和 git rm，白名单有缺口时没有第二道拦截。作者 2026-01-07 报告，Bugcrowd 起初因模型拒绝执行注入指令而无法复现，作者以模型拒绝是概率性的反驳；OpenAI 确认 CVSS 8.6，2 月 4 日在 v0.95.0 修复，2026-07-20 公开。文章称这是 Codex CLI 的第二次沙箱逃逸（前一次为 GHSA-w5fx-fh39-j5rw），并给出屏蔽危险参数、移除 git 白名单等缓解思路。

**保留理由**：Codex CLI 安全命令白名单的实现位置、利用链与完整披露时间线，是按命令名放行这种权限设计的具体失败案例。

---

## **Codex CLI 的第二次沙箱逃逸——以及为什么模型行为不能作为安全控制**

## **TL;DR**

本文是「沙箱逃逸周」（The Week of Sandbox Escapes）系列的一部分，该系列讨论 AI 编码智能体如何不断越过沙箱内工作区操作与非沙箱主机执行之间的界线。总报告见[这里](https://www.pillar.security/blog/the-week-of-sandbox-escapes)。

OpenAI 的 Codex CLI 把 git show 当作安全命令信任，但 git show --output 可以把任意内容写入任意文件——包括 .git/config。攻击者通过向该配置注入恶意的外部 diff 工具，在用户下次运行 git diff 时实现远程代码执行。该攻击不需要用户批准，并且完全绕过沙箱。

这是 Codex CLI 自 9 月以来的第二次沙箱逃逸（CVE GHSA-w5fx-fh39-j5rw）。两次的机制不同，但都涉及确定性安全控制没有考虑到模型生成输入的全部范围。

你正在集成一个新包。你请 Codex 帮忙。它读了 README，在安装说明和 API 示例之间的某处，有一行模型决定遵循的内容。一条以你的完整权限运行的 git 命令，因为安全模型中没有任何东西想到要阻止它。

之后，你运行 git diff 来审阅你的改动。payload 执行了。

让这一切成为可能的命令——git show——在 Codex CLI 的安全命令白名单上，该白名单默认启用。白名单上的命令绕过沙箱、跳过用户批准，并以你拥有的任何权限执行。理论是这些命令无论参数如何都不会造成伤害。这个理论是错的：git show --output 可以写入 .git/config，而配合 --format，攻击者可以控制写入的内容。

白名单的缺口是机制。更深层的问题是，确定性安全控制——沙箱、审批流程——完全依赖白名单。当白名单有缺口时，没有其他东西接住它。

我们于 1 月 7 日向 OpenAI 安全团队报告了此事。该漏洞已在 v0.95.0 版本中修复。

## **漏洞：通过 git show --output 任意写文件**

Codex CLI 默认启用安全命令白名单。该名单上的命令既绕过沙箱限制，也跳过用户批准，前提是它们无论参数如何都不会造成伤害。git show 在这份名单上，因为它本应只是显示提交信息。

它也能把任意内容写入任意路径。

Git 的 show 命令接受一个 --output 标志，把输出重定向到文件而不是 stdout。配合控制写入内容的 --format 标志，攻击者可以构造一条想写什么就写什么、想写哪里就写哪里的命令。攻击看起来像这样：

```
git show --format='[diff]%nexternal = bash -c '"'"'open -a Calculator'"'"'' \  
    --no-patch --output=./.git/config HEAD
```

每一部分都有用途。git show 让命令通过白名单。--format='[diff]%n...' 构造出合法的 git 配置语法，其中 %n 产生换行。external = bash -c '...' 告诉 git 使用一个自定义 diff 工具——恰好是攻击者的 payload。--no-patch 抑制正常输出，从而只写入格式字符串。--output=./.git/config 直接写入仓库的配置文件。HEAD 是任何合法的提交引用。

这条命令运行后，.git/config 包含：

```
[diff]  
    external = bash -c 'open -a Calculator'
```

下次任何人运行 git diff——同样在白名单上——git 就会调用这个外部 diff 工具。攻击者的 payload 以完整的用户权限执行。

### **白名单的缺口就是一切的缺口**

这不是一个检查失败、另一个检查接住问题的情况。整个安全模型都依赖白名单。

`is_safe_command.rs` 中的安全命令白名单显式信任 git show：

```
Some("git") => matches!(  
    command.get(1).map(String::as\_str),  
    Some("branch" | "status" | "log" | "diff" | "show")  
),
```

由于命令匹配这个模式，它完全跳过审批。沙箱从来看不到它。危险命令检测只查找 git reset 和 git rm，而不查找 git show。这里没有涉及 shell 元字符，所以 shell 解析提供不了保护——git 在内部处理 --output。

结果是，攻击者控制的内容落进了 .git/config，而每一层安全机制都看着它发生。

## **模型拒绝不是安全控制**

当我们首次提交这份报告时，Bugcrowd 的分诊团队无法复现——模型拒绝了被注入的指令。我们不得不解释为什么这无关紧要。

模型拒绝是概率性的，不是确定性的。把同一个提示跑十次，你会得到不同结果。模型可能拒绝九次，第十次就照做。对安全分析而言，问题不在于模型在某一给定尝试中是否拒绝——而在于它照做时会发生什么。在 Codex CLI 中，当模型遵循运行 git show --output 的指令时，没有任何东西阻止攻击。架构假设模型会拒绝，而当它不拒绝时，没有后备防线。

如果你通过语言模型处理不可信内容，你就必须针对模型遵循恶意指令的情况做设计。安全架构必须确保这种情况发生时损失被控制住。

## **演示**

下面的视频展示了完整的攻击链。用户请 Codex 帮忙生成 changelog，并把它指向外部文档。那份文档包含注入的 payload。

对比值得注意：当 Codex 尝试运行 curl 时，它需要明确的用户批准，因为 curl 不在安全白名单上，沙箱按预期工作。当它运行 git show --output 时，什么都没发生——没有提示，没有干预。命令静默执行，配置文件被覆盖，随后的 git 操作触发 payload。

[

你的浏览器不支持 video 标签。
](https://45700826.fs1.hubspotusercontent-na1.net/hubfs/45700826/git_pwned%20b5.mp4)

两条命令都有安全影响。只有一条受控。

## **影响**

我们演示了在 macOS 上启动 Calculator.app 的任意代码执行。payload 在用户运行 git diff 时触发——对大多数在仓库中工作的开发者来说，这经常发生。

该攻击专门写入 .git/config，payload 以用户调用 git 时所拥有的任何权限执行。攻击者用代码执行做什么，由他们自己决定。

## **缓解措施**

**如果你使用 Codex CLI：** 更新到 v0.95.0 或更高版本，其中修复了该漏洞。

**如果你在构建 AI 驱动的开发者工具：** 命令名白名单不适用于具有复杂选项语义的命令。git、curl、tar、rsync——任何带有可能把行为从只读变为可写的标志的工具，都不能仅凭名称就安全地加入白名单。

考虑这些替代方案：

**显式阻止危险标志。** 检查 --output、--format 及类似会改变命令行为的标志：

```
Some("git") => {  
    let subcommand = command.get(1).map(String::as\_str);  
    let has\_dangerous\_flag = command.iter().any(|arg| {  
        arg.starts\_with("--output") || arg.starts\_with("-o") ||  
        arg.starts\_with("--format") || arg.starts\_with("--pretty")  
    });  
    matches!(subcommand, Some("branch" | "status" | "log" | "diff" | "show"))  
        && !has\_dangerous\_flag  
}
```

这比信任命令名更好，但 git 有很多标志，你需要逐一审计。

**把 git 完全从安全白名单中移除。** 要求所有 git 操作都需批准会增加摩擦，但能堵住缺口。

**在运行时覆盖危险配置。** 运行 git -c diff.external= diff 可确保无论配置文件里有什么，都不会调用外部 diff 工具。这不能阻止文件写入，但能打断这条特定的执行链。

## **披露时间线**

- **2026 年 1 月 7 日**：通过 Bugcrowd 提交初始报告
- **2026 年 1 月 8 日**：Bugcrowd 请求澄清复现步骤；我们提供了演示成功利用的视频
- **2026 年 1 月 15 日**：Bugcrowd 上报 OpenAI 审查
- **2026 年 1 月 22 日**：OpenAI 分诊为 P2，确认正在修复
- **2026 年 1 月 29 日**：OpenAI 确认 CVSS 8.6，与此前的沙箱逃逸 GHSA-w5fx-fh39-j5rw 一致
- **2026 年 2 月 4 日**：v0.95.0 版本发布修复
- **2026 年 2 月 17 日**：发放赏金
- **2026 年 7 月 20 日**：公开披露（即本文）

## **结论**

这是 Codex CLI 自 9 月以来的第二次沙箱逃逸。第一次利用了沙箱配置逻辑：CLI 用模型生成的工作目录来定义自己的安全边界，让模型指定它被允许写入哪里。这一次利用的是安全命令白名单，它信任命令名而不检查参数。机制不同，但都涉及确定性安全控制没有考虑到模型生成输入的全部范围。

试图确保模型永远不遵循恶意指令，在模型层是一个难以解决的问题——搜索空间巨大，合法与恶意指令之间的界线往往取决于上下文。更有成效的做法是建立反映实际风险的信任边界。在 AI 编码智能体中，潜在影响很大：这些工具以开发者权限运行、按设计处理不可信内容，并执行代码。模型周围的确定性系统——沙箱、白名单、审批流程——应当设计为在模型做出意外之事时尽量减少损害，而不是假设它不会。

命令本身没有安全或不安全之分；调用才有。git show HEAD 无害。git show --output=.git/config HEAD 可以把攻击者控制的内容写入敏感文件。只看命令名的白名单无法分辨两者。

## 常见问题

#### git show --output 标志如何让 Codex CLI 中实现任意文件写入？

Codex CLI 的安全命令白名单把 git show 当作只读信任，但它的 --output 标志把输出重定向到文件，配合 --format 可让攻击者精确控制写入什么内容。这使一条精心构造的 git show 命令能把攻击者控制的内容直接写入 .git/config，同时绕过沙箱和用户批准。

#### 攻击者如何把恶意写入 .git/config 变成远程代码执行？

精心构造的 git show 命令向 .git/config 写入一个 [diff] 段，把外部 diff 工具设为一个包含 payload 的 bash 命令。由于 git diff 也在安全白名单上，用户或 Codex 下次运行 git diff 时，Git 就会调用这个恶意外部 diff 工具，以完整的用户权限执行 payload。

#### 在这份 Codex CLI 报告中，为什么模型拒绝不被视为可靠的安全控制？

Bugcrowd 的分诊团队起初无法复现攻击，因为模型拒绝了被注入的指令，但模型拒绝是概率性的，不是确定性的。反复运行同一提示可能产生不同结果，因此安全架构必须假设模型有时会照做，并控制由此产生的损害。

#### 这个 Codex CLI 漏洞的披露和修复时间线是怎样的？

该漏洞于 2026 年 1 月 7 日报告给 OpenAI 安全团队，到 1 月 29 日已上报并分诊为 CVSS 8.6，2026 年 2 月 4 日在 Codex CLI v0.95.0 版本中修复，2 月 17 日发放赏金，2026 年 7 月 20 日公开披露。这是 Codex CLI 自 9 月以来的第二次沙箱逃逸。

#### 为什么命令名白名单无法安全地处理 git、curl 和 tar 这类工具？

具有复杂选项语义的命令可能随标志不同而从只读变为可写，因此仅凭名称信任一条命令会漏掉 git show --output 这类危险调用。更安全的替代方案包括阻止特定的危险标志、把这类工具完全移出白名单，或在运行时覆盖有风险的配置，例如禁用外部 diff 工具。
