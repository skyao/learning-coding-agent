---
title: "Mario 与 Earendil"
linkTitle: "Armin：Mario 加入"
date: 2026-04-08
originalTitle: "Mario and Earendil"
sourceUrl: "https://lucumr.pocoo.org/2026/4/8/mario-and-earendil/"
author: "Armin Ronacher"
publisher: "lucumr.pocoo.org（Armin Ronacher 个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [商业与规模]
products: [pi]
dateNote: "date 取文章地址中的日期。"
---

{{< source-info >}}

**收录说明**：Earendil 联合创始人 Armin Ronacher 的个人博客，宣布 Mario Zechner 带着 Pi 加入 Earendil；作者是收购方一方，归 official。下载博客提供的 Markdown 版本（地址加 .md）。原文存为 original.md。已翻译。

**内容摘要**：Armin Ronacher 个人博客，宣布 Mario Zechner 加入 Earendil。他说 2025 年大部分时间在探索构建软件的方式，认为 Pi 是该领域最有思想的 coding agent 和 agent 基础库之一，称赞 Mario 不把速度当进步。文中提到 Mario 以不寻常的方式运营 Pi，通过「OSS 假期」等手段对 issue 和 PR 施加背压。他把 Pi 与 Lefos 并列，说两者都认为质量、设计与靠用心换来的信任最重要；并表示希望 Pi 继续作为高质量、开放、可扩展的软件存在，许可方面指向 RFC 0015 和公司文章。

**保留理由**：收购方对 Pi 的看法和对 Mario 工作方式（OSS 假期、背压）的第一手描述，并提到 Pi 在 Earendil 内部已使用数月；这些在公告和 RFC 里没有。

---

Mario 与 Earendil

今天，我非常高兴地分享：Mario Zechner 正在加入 <a href="https://earendil.com/">Earendil</a>。

先说最重要的：我认为你应该[读一读 Mario 的帖子](https://mariozechner.at/posts/2026-04-08-ive-sold-out/)。这更多是他的消息，而不是我们的；他讲自己这一面讲得比我好。我想在这里加一段更私人的话，说明这件事为什么对我如此重要、过去几个月如何把我们带到这一步，以及我为什么如此兴奋他能加入。

去年改变了许多人对软件的思考方式。它也当然改变了我。2025 年的大部分时间，我都在构建、探查和质疑如何构建软件，以及在更多方面质疑我想做什么。如果你是这博客的常客，你一路都在。我写了很多、做了很多实验，试图更清楚地感受这些系统实际能做什么，以及围绕它们建立什么样的公司才合理。空气中过去有、现在仍然有很多兴奋，但也有很多噪音。我越来越清楚，问题不是 AI 系统是否能有用，而是我们想借它们把什么样的软件和人机交互带入世界。

这也是我如此被 Mario 的工作和方法吸引的原因之一。

在我看来，<a href="https://pi.dev/">Pi</a> 是这个领域里最有思想的 coding agent 和 agent 基础库之一。不是因为它想成为最响亮或最快的，而是因为它显然出自一个深切关心软件质量、品味、可扩展性和设计的人之手。在业界大部分都在争相更快发布、往往以一致性和手艺为代价的时候，Mario 一直坚持做出扎实的东西。这对我非常重要。

我认识 Mario 很久了，我最欣赏他的一点是，他不把速度与进步混为一谈。他对好工具应该是什么感觉有很强的判断。他在意细节。他在意一件东西是否做得好。他在意以能持续的方式构建。Mario 运营 Pi 的方式相当不寻常。他通过 OSS 假期（OSS vacations）和其他手段，对 issue tracker 和 pull request 施加背压（back-pressure）。

去年也让我更清楚地看到另一件事：这些系统不仅令人兴奋，也能造成大量损害。有时这种损害是明显的；有时它看起来像各处同时发生的轻度退化。更多的 slop（译注：指粗制滥造、敷衍生成的内容）、更多的噪音、我收件箱里更多不真诚的邮件。这个未来有一种版本，会让人更分心、更疏离，彼此之间更不细心。

那不是我想帮助构建的未来。

在 Earendil，Colin 和我一直在非常仔细地思考另一条路可能是什么样。这在很大程度上引导我们走向 <a href="https://lefos.com/">Lefos</a>。

Lefos 是我们的尝试：构建一个在设计上更深思、更审慎的机器实体。不是一个主要目的是让一切更高效一点、以便我们产出更多令人遗忘的内容的智能体，而是一个能帮助人们以更多关怀、更清晰和更多喜悦去沟通的智能体。

好的软件不应以优化你生命中的每一分钟为目标，而应为人创造空间，容纳更好、更愉快的体验，更好的关系，以及更好的相互相处方式。尤其是在沟通和软件工程中，我认为我们应该追求更多的思考，而不是更多的吞吐量。我们应该想要这样的工具：帮助人们更体贴、更专注当下、更像人。如果我们所做的只是用这些系统加速 slop 的生产，我们就完全错过了这个机会。

这也是为什么 Mario 加入 Earendil 对我而言如此有意义。Pi 和 Lefos 从不同的起点出发。有一年的远程协作，但它们被相似的直觉驱动：质量重要，设计重要，信任是通过用心赢得的，而不是通过炒作攫取的。

我非常高兴 Pi 也一起同行。我和 Colin 都非常在意它，我们想做好它的管理者。过去几个月，它已经在我们自己的工作中扮演了重要角色，我仍然相信它是构建有能力的智能体的最好基础之一。我们很快会更多地谈论我们对 Pi 未来的看法以及它与 Lefos 的关系，但简短版本很简单：我们希望 Pi 继续作为高质量、开放、可扩展的软件存在，并且我们想投资让那个未来成真。至于我们对 Pi 许可的想法，[在这里读更多](https://rfc.earendil.com/0015/)，以及我们的<a href="https://earendil.com/posts/announcement-reflection/">公司文章在这里</a>。
