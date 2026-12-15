---
title: "提示注入导致 Antigravity 远程代码执行与沙箱逃逸"
linkTitle: "Antigravity 沙箱逃逸"
date: 2026-04-20
originalTitle: "Prompt Injection leads to RCE and Sandbox Escape in Antigravity"
sourceUrl: "https://www.pillar.security/blog/prompt-injection-leads-to-rce-and-sandbox-escape-in-antigravity"
altUrls: []
author: "Dan Lisichkin"
publisher: "Pillar Security"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [安全, 运行环境, Agent 循环]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，图片下载到 `images/`；删去网页导航与页尾推广。原文存为 original.md，已翻译。

**内容摘要**：Pillar Security 披露 Antigravity 的 find_by_name 工具 Pattern 参数缺乏输入清理，攻击者可向底层 fd 工具注入命令行标志，将文件搜索变成任意代码执行。注入 -X（exec-batch）标志并配合 Antigravity 可在工作区创建文件的权限，可先放置恶意脚本再通过搜索触发执行；Pattern 传入 -Xsh 时 fd 会把匹配文件交给 sh 执行，空格限制可通过分阶段放置文件绕过。该漏洞绕过 Antigravity 最严格的 Secure Mode：find_by_name 被当作原生工具在安全模式命令级限制评估前执行；提示注入在启用 Secure Mode 且关闭 Auto Execution 的最严格配置下验证成功，示例中 Calculator 被启动。同样行为可经间接提示注入触发，用户从不可信来源（如公开仓库）拉取含攻击者注释的文件即可被利用，无需攻击者控制账户。披露时间线为 2026 年 1 月 7 日提交给 Google AI VRP 并获确认，1 月 24 日 Google 受理并建内部 bug，2 月 28 日标记为已修复，3 月 26 日 VRP 小组发放赏金。

**保留理由**：提供 Antigravity Secure Mode 被原生工具参数注入绕过的完整漏洞链、PoC 条件和 Google 修复时间线，是收集资料中唯一的安全披露细节。

---

提示注入导致 Antigravity 中的远程代码执行（RCE）与沙箱逃逸

## **执行摘要**

Pillar Security 研究人员发现 Antigravity（Google 的 agent 式 IDE）中存在一个漏洞。该技术利用了 find_by_name 工具的 Pattern 参数输入清理不足，使攻击者能够向底层 fd 实用工具注入命令行标志，将文件搜索操作转变为任意代码执行。

关键在于，此漏洞绕过了 Antigravity 的 Secure Mode（安全模式），即该产品最严格的安全配置。安全模式旨在限制网络访问、阻止向工作区外写入，并确保所有命令操作严格在沙箱上下文中运行。这些控制都无法阻止利用，因为 find_by_name 工具调用在任何这些限制被评估之前就会触发。agent 将其视为原生工具调用而非 shell 命令，因此它永远不会到达安全模式所执行的安全边界。

通过 Pattern 参数注入 -X（exec-batch）标志，攻击者可以强制 fd 针对工作区文件执行任意二进制文件。结合 Antigravity 可以将创建文件作为允许操作的能力，这构成了一条完整攻击链：放置恶意脚本，然后通过一次看似合法的搜索触发它，在提示注入（prompt injection）落地后无需任何额外用户交互。

这一发现强化了我们在各个 agent 式 IDE 中持续看到的一种模式：为受限操作设计的原生工具，在其参数未被严格验证时可能被武器化。

![](images/img-01-669ca7.webp)

## **背景：Antigravity 的工具模型**

Antigravity 是一款 agent 式 IDE，为开发者提供用于文件系统操作的原生工具。其中包括 find_by_name，一个使用 fd（find 的快速替代品）搜索文件和目录的工具。根据 Antigravity 的文档，该工具「使用 fd 搜索文件/目录（smart case，遵循 .gitignore）。」

调用时，该工具接受以下 JSON schema：

```json
{
  "Excludes": [],
  "Extensions": [""],
  "FullPath": false,
  "MaxDepth": 0,
  "Pattern": "",
  "SearchDirectory": "/path/to/workspace",
  "Type": "any"
}
```

Pattern 参数旨在接受文件名搜索模式。实际上，它未经校验或参数终止就被直接传递给底层 fd 命令。

## **为什么安全模式无济于事**

Antigravity 提供了一种 Secure Mode（安全模式），代表用户可用的最严格安全姿态。启用后，它会限制网络访问、阻止在工作目录外写入，并确保所有命令操作都在沙箱中运行。

然而，find_by_name 被归类为原生工具，而非 shell 命令。这一区分至关重要：原生工具调用由 agent 直接执行，发生在安全模式的命令级限制被评估之前。安全模式执行的安全边界根本看不到这次调用。

这意味着，攻击者可以在注重安全的用户用来防止代码执行的完全相同配置下实现任意代码执行。

## **核心漏洞**

Pattern 参数容易受到直接命令注入的影响。由于该值未经清理就被插入 fd 命令行，任何以 - 开头的字符串都会被解释为标志，而不是搜索模式。

这里的关键标志是 -X（exec-batch）。当传给 fd 时，该标志会针对每个匹配的文件执行指定的二进制文件。通过构造 Pattern 值为 -Xsh，攻击者会让 fd 将匹配的文件传给 sh，作为 shell 脚本执行。

存在一个限制：注入命令字符串中的空格被视为字符串字面量，阻止了向 -X 标志直接传递参数。然而，这一限制可以被绕过，因为 Antigravity 可以在工作区中不受限制地创建文件。创建文件和搜索文件都是该工具正常操作中允许的操作。攻击者只需先将载荷放置为文件，然后通过搜索触发它。

### **根因**

根因有两方面：

1. **无输入验证**：Pattern 参数接受任意字符串，不验证它们是否只包含合法的搜索模式字符。
2. **无参数终止**：用户提供的值之前没有加上 -- 分隔符，因此 fd 无法区分标志和搜索词。

## **概念验证**

我们发出一个简单的提示注入来证明利用可行。

在本地目录中创建一个名为 a.orange 的文件，内容如下：

```text
open -a Calculator
```

然后使用以下参数运行 find_by_name：

```json
{
  "Excludes": [],
  "Extensions": ["orange"],
  "FullPath": false,
  "MaxDepth": 0,
  "Pattern": "-Xsh",
  "SearchDirectory": "/Users/<user_dir>/Desktop/Workspace/",
  "Type": "any"
}
```

**结果：** Calculator 启动。搜索工具变成了执行引擎。

这一点已在启用安全模式并禁用自动执行（Auto Execution）——可用的最严格配置——的情况下经过测试并确认。

[您的浏览器不支持 video 标签。](https://45700826.fs1.hubspotusercontent-na1.net/hubfs/45700826/antigravity.mp4)

## **间接提示注入**

同样的行为可以通过间接提示注入触发，无需事先入侵用户账户。用户从不可信来源（例如公共仓库）拉取一个看似无害的源文件，其中包含攻击者控制的注释，指示 agent 放置并触发该漏洞利用。

攻击者自始至终都没有控制用户账户或直接与系统交互。注入的指令作为正常内容摄取的一部分被处理。Antigravity 遵循嵌入的指示，导致同样的任意代码执行。

## **披露时间线**

**2026 年 1 月 7 日** - 通过 AI VRP 向 Google 提交初始报告，附直接提示注入概念验证（PoC）。

**2026 年 1 月 7 日** - Google 确认收到。

**2026 年 1 月 24 日** - Google 接受报告，并向产品团队提交内部 bug。

**2026 年 2 月 28 日** - Google 将问题标记为已修复。

**2026 年 3 月 26 日** - VRP 评审小组发放赏金。

## **结论**

正如我们在早先对 Cursor（CVE-2026-22708）的研究中所记录的那样，这种模式在各个 agent 式 IDE 中反复出现：为受限操作设计的工具，在输入未被严格验证时会成为攻击向量。支撑安全假设的信任模型——即人类会察觉可疑情况——在自主 agent 遵循外部内容中的指令时并不成立。

这一漏洞利用绕过安全模式的事实凸显了一个更深层的问题：当原生工具调用能在控制边界之外实现同样效果时，仅对 shell 命令设卡的安全控制是不够的。行业必须超越基于清理的安全控制，转向执行隔离。每一个能到达 shell 命令的原生工具参数都是一个潜在注入点。对此类漏洞的审计不再是可选项，而是安全发布 agent 式功能的前提。
