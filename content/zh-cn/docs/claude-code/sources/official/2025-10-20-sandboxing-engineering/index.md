---
title: "超越权限提示：让 Claude Code 更安全、更自主"
linkTitle: "沙箱与网页版 Claude Code"
date: 2025-10-20
originalTitle: "Beyond permission prompts:making Claude Code more secure and autonomous"
sourceUrl: "https://www.anthropic.com/research/claude-code-sandboxing"
altUrls: ["https://www.anthropic.com/engineering/claude-code-sandboxing", "https://claude.com/resources/articles/beyond-permission-prompts-making-claude-code-more-secure-and-autonomous"]
author: "David Dworken, Oliver Weller-Davies"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [安全, 运行环境, 产品形态]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time；claude.com 版本标注 2025-10-08。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原地址 anthropic.com/engineering/claude-code-sandboxing 现重定向到 /research/ 下。claude.com 上有同题文章（标 2025-10-08），内容相同、措辞和小标题略有不同，按同一篇处理，只存工程博客版，地址记入 altUrls。原文存为 original.md。已翻译。

**内容摘要**：Claude Code 默认只读，修改文件或运行命令都需批准，持续点击会造成审批疲劳。Anthropic 基于操作系统级机制（Linux bubblewrap 与 macOS seatbelt）推出沙箱化的 bash 工具，同时提供文件系统隔离和网络隔离：仅允许读写当前工作目录，联网只能经由 unix domain socket 连到沙箱外的代理，代理按域名限制并处理新域名的用户确认。内部使用中沙箱使权限提示减少 84%；运行时以开源研究预览形式发布，用 /sandbox 启用。同时发布 Claude Code on the web，每个会话在云端隔离沙箱中运行，git 凭据和签名密钥不进入沙箱，所有 git 操作经自定义代理，代理校验作用域凭据和目标分支后再附加真实令牌。

**保留理由**：说明 Claude Code 沙箱的实现机制（OS 原语、文件系统加网络双重隔离、代理）以及云端版处理 git 凭据的方式，是权限与沙箱、运行环境两个维度的一手资料。

---

超越权限提示：让 Claude Code 更安全、更自主

在 [Claude Code](https://www.claude.com/product/claude-code) 中，Claude 与你并肩编写、测试和调试代码，浏览你的代码库、编辑多个文件，并运行命令来验证自己的工作。让 Claude 对代码库和文件有这么大的访问权限会带来风险，尤其是在提示注入的情况下。

为帮助解决这个问题，我们在 Claude Code 中引入了两项基于沙箱的新功能，二者都旨在为开发者提供更安全的工作场所，同时让 Claude 能以更自主的方式运行、更少弹出权限提示。在我们的内部使用中，我们发现沙箱安全地把权限提示减少了 84%。通过划定明确的边界、让 Claude 在其中自由工作，安全性自主性同时提高。

## 在 Claude Code 上保障用户安全

Claude Code 运行在基于权限的模型上：默认情况下它是只读的，这意味着它在做修改或运行任何命令之前都会请求许可。这有一些例外：我们会自动允许 echo 或 cat 这类安全命令，但大多数操作仍需要明确批准。

不断点击「批准」会拖慢开发循环，还可能导致「审批疲劳」，让用户可能不太注意自己在批准什么，反过来又降低了开发的安全性。

为解决这个问题，我们为 Claude Code 推出了沙箱。

## 沙箱：更安全、更自主的方式

沙箱划定预先定义的边界，让 Claude 在其中更自由地工作，而不是为每个操作请求许可。启用沙箱后，权限提示会大幅减少，安全性则提高。

我们的沙箱方案建立在操作系统级特性之上，实现两个边界：

1. **文件系统隔离（filesystem isolation）**，确保 Claude 只能访问或修改特定目录。这对于防止被提示注入的 Claude 修改敏感系统文件尤其重要。
2. **网络隔离（network isolation）**，确保 Claude 只能连接获批的服务器。这防止被提示注入的 Claude 泄露敏感信息或下载恶意软件。

值得注意的是，有效的沙箱*同时*需要文件系统隔离和网络隔离。没有网络隔离，被攻陷的智能体可以外泄 SSH 密钥这类敏感文件；没有文件系统隔离，被攻陷的智能体可以轻易逃出沙箱并获得网络访问。正是同时使用这两种技术，我们才能为 Claude Code 用户提供更安全、更快速的智能体体验。

### Claude Code 中的两项新沙箱功能

#### 沙箱化 bash 工具：无需权限提示的安全 bash 执行

我们推出[新的沙箱运行时](https://docs.claude.com/en/docs/claude-code/sandboxing)，以研究预览形式提供 beta 版，让你可以精确指定智能体能够访问哪些目录和网络主机，而无需启动和管理容器的开销。它可用于沙箱化任意进程、智能体和 MCP 服务器。它也以[开源研究预览](https://github.com/anthropic-experimental/sandbox-runtime)的形式提供。

在 Claude Code 中，我们用这个运行时来沙箱化 bash 工具，让 Claude 在你设定的限定范围内运行命令。在安全的沙箱内，Claude 可以更自主地运行、无需权限提示就安全地执行命令。如果 Claude 试图访问沙箱*之外*的东西，你会立即收到通知，并可以选择是否允许。

我们把这建立在 [Linux bubblewrap](https://github.com/containers/bubblewrap) 和 MacOS seatbelt 这类操作系统级原语之上，在操作系统层面强制执行这些限制。它们不仅覆盖 Claude Code 的直接交互，也覆盖该命令派生出的任何脚本、程序或子进程。如上所述，这个沙箱同时执行：

1. **文件系统隔离**，允许对当前工作目录的读写访问，但阻止修改其之外的任何文件。
2. **网络隔离**，只允许通过一个 unix domain socket 联网，该 socket 连接到运行在沙箱之外的代理服务器。这个代理服务器对进程可连接的域名施加限制，并处理新请求域名的用户确认。如果你希望进一步提高安全性，我们也支持自定义这个代理，以对出站流量执行任意规则。

两个组件都可配置：你可以轻松选择允许或禁止特定的文件路径或域名。

![此图示意 Claude Code 中的沙箱如何工作。](images/img-01-d630dd.webp)

Claude Code 的沙箱架构通过文件系统和网络控制隔离代码执行，自动允许安全操作、阻断恶意操作，仅在需要时请求许可。

沙箱确保即使提示注入成功也被完全隔离，无法影响用户的整体安全。这样，被攻陷的 Claude Code 无法窃取你的 SSH 密钥，也无法向攻击者的服务器回连。

要开始使用这项功能，在 Claude Code 中运行 /sandbox，并查看关于我们安全模型的[更多技术细节](https://docs.claude.com/en/docs/claude-code/sandboxing)。

为让其他团队更容易构建更安全的智能体，我们已将这项功能[开源](https://github.com/anthropic-experimental/sandbox-runtime)。我们认为其他人应当考虑为自己的智能体采用这项技术，以提升其智能体的安全态势。

#### 网页版 Claude Code：在云端安全运行 Claude Code

今天，我们还发布了[网页版 Claude Code](https://docs.claude.com/en/docs/claude-code/claude-code-on-the-web)，让用户可以在云端的隔离沙箱中运行 Claude Code。网页版 Claude Code 在隔离沙箱中执行每个 Claude Code 会话，在其中它能以安全稳妥的方式完整访问自己的服务器。我们设计这个沙箱，是为了确保敏感凭据（例如 git 凭据或签名密钥）永远不会与 Claude Code 一同留在沙箱内。这样，即使沙箱中运行的代码被攻陷，用户也能免受进一步伤害。

网页版 Claude Code 使用自定义代理服务，透明地处理所有 git 交互。在沙箱内，git 客户端用专门构建的作用域凭据向该服务认证。代理校验这个凭据以及 git 交互的内容（例如确保只推送到配置的分支），然后在把请求发往 GitHub 之前附加正确的认证令牌。

![此图描绘网页版 Claude Code 如何使用自定义代理处理所有 git 交互。](images/img-02-deffb5.webp)

Claude Code 的 Git 集成把命令经由安全代理路由，该代理校验认证令牌、分支名和仓库目标——既允许安全的版本控制工作流，又阻止未经授权的推送。

## 开始使用

我们新的沙箱化 bash 工具和网页版 Claude Code，为用 Claude 做工程工作的开发者在安全性和生产力两方面都带来实质性提升。

要开始使用这些工具：

1. 在 Claude 中运行 `/sandbox`，并查看[我们的文档](https://docs.claude.com/en/docs/claude-code/sandboxing)了解如何配置这个沙箱。
2. 前往 [claude.com/code](http://claude.ai/code) 试用网页版 Claude Code。

或者，如果你在构建自己的智能体，看看我们[开源的沙箱代码](https://github.com/anthropic-experimental/sandbox-runtime)，并考虑把它集成到你的工作中。我们期待看到你构建的东西。

要了解更多关于网页版 Claude Code 的信息，请看我们的[发布博客文章](https://www.anthropic.com/news/claude-code-on-the-web)。

## 致谢

### 贡献者

文章由 David Dworken 和 Oliver Weller-Davies 撰写，Meaghan Choi、Catherine Wu、Molly Vorwerck、Alex Isken、Kier Bradwell 和 Kevin Garcia 参与贡献

### 致谢

文章由 David Dworken 和 Oliver Weller-Davies 撰写，Meaghan Choi、Catherine Wu、Molly Vorwerck、Alex Isken、Kier Bradwell 和 Kevin Garcia 参与贡献
