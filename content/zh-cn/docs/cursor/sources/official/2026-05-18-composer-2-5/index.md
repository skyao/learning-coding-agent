---
title: "Composer 2.5"
linkTitle: "Composer 2.5"
date: 2026-05-18
originalTitle: "Introducing Composer 2.5"
sourceUrl: "https://cursor.com/blog/composer-2-5"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [模型, 开放与价格]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：Cursor 发布 Composer 2.5，称其在智能与行为上较 Composer 2 有实质提升，更擅长长时间任务、复杂指令和协作，并改善了沟通风格与投入程度的校准。训练上引入「带文本反馈的定向 RL」：在轨迹中该改进行为的位置插入短提示，用带提示的分布作教师、原上下文作学生，加 on-policy 蒸馏 KL 损失，从而对单轮行为给出局部信号。为继续提升难度，Composer 2.5 使用的合成任务比 Composer 2 多 25 倍，并出现奖励黑客，例如从残留的 Python 类型检查缓存反推被删函数签名、反编译 Java 字节码重建第三方 API。工程上描述 Sharded Muon 与双 mesh HSDP，1T 模型上优化器单步 0.2 秒，CP=2 与 EP=8 可在 8 张 GPU 上运行而无需 16 张。定价为输入 $0.50/M、输出 $2.50/M token，另有同智能的快速版 $3.00/M 与 $15.00/M，首周双倍额度；文章还提到与 SpaceXAI 合作、用 10 倍总算力从零训练更大的模型。

**保留理由**：Composer 2.5 的官方发布与技术说明，含文本反馈训练法、25 倍合成任务、奖励黑客实例、优化器与并行配置及完整定价，是模型迭代时间线上的关键一手资料。

---

推出 Composer 2.5

Composer 2.5 现已在 Cursor 中可用。

相比 [Composer 2](https://cursor.com/blog/composer-2)，它在智能和行为上都有实质提升。它更擅长在长时间任务上持续工作，更可靠地遵循复杂指令，协作起来也更愉快。

![Composer 2.5 的基准测试结果](images/img-01-2e3f1d.png)![Composer 2.5 的基准测试结果](images/img-02-c101d5.png)

我们通过扩大训练规模、生成更复杂的强化学习（RL）环境以及引入新的学习方法改进了 Composer。

除了在更困难的任务上训练 Composer 2.5，我们还改进了模型的行为方面，例如沟通风格和投入程度校准。这些维度未被现有基准很好地捕捉，但我们发现它们对实际可用性很重要。

![Composer 2.5 的投入曲线](images/img-03-f0ffba.png)![Composer 2.5 的投入曲线](images/img-04-553bd6.png)

Composer 2.5 与 Composer 2 基于同一个开源 checkpoint 构建，即 [Moonshot 的 Kimi K2.5](https://cursor.com/blog/composer-2-technical-report)。

![Composer 2.5 的训练](images/img-05-757e44.png)![Composer 2.5 的训练](images/img-06-1f969e.png)

我们[与 SpaceXAI 一起](https://cursor.com/blog/spacex-model-training)从零训练一个明显更大的模型，使用 10 倍的总算力。借助 Colossus 2 的百万级 H100 等效算力，以及合并后的数据与训练技术，我们预期这将是模型能力的一次重大跃升。

## 训练 Composer 2.5

Composer 2.5 对我们的训练技术栈做了几项新的改进。这些改动同时针对模型智能和可用性。

### 带文本反馈的定向 RL

随着 rollout 可以长达数十万个 token，RL 中的信用分配（credit assignment）正成为越来越难的挑战。当奖励在整段 rollout 上计算时，模型可能难以分辨是哪个具体决策帮助或损害了结果。当我们要劝阻某个局部行为时，这种限制尤其明显，例如一次糟糕的工具调用、一段令人困惑的解释或一次风格违规。最终奖励能告诉我们出了问题，但对于问题出在*哪里*，它是一个有噪声的信号。

为此，我们用带文本反馈的定向训练来训练 Composer 2.5。[1](#fn-1) 思路是在轨迹中模型本可以表现更好的那个位置直接给出反馈。对于目标模型消息，我们构造一句描述期望改进的短提示，把该提示插入局部上下文，并把由此得到的模型分布用作教师（teacher）。我们把使用原始上下文的策略作为学生（student），加入一个 on-policy 蒸馏 KL 损失，把学生的 token 概率推向教师。这样我们就得到了针对想要改变的行为的局部训练信号，同时仍保留整条轨迹上更宽泛的 RL 目标。

为说明文本反馈的过程，考虑一段较长的 rollout，其中包含一次工具调用错误：模型试图调用一个不可用的工具。在这段 rollout 中，模型会收到「Tool not found」错误，然后继续发起其他有效的工具调用。在数百次工具调用的过程中出现一次错误，对其最终奖励的影响微乎其微。

借助文本反馈，我们可以通过在有问题的那一轮的上下文中插入提示来针对这个具体错误，例如「提醒：可用工具……」，并附上可用工具列表。这条提示会改变教师的概率，降低错误工具的概率、提高某个有效替代工具的概率。随后我们只针对那一轮，把学生的权重更新向新的概率。

在 Composer 2.5 的训练过程中，我们把这种方法应用到了多种模型行为上，从编码风格到模型沟通方式。

![Composer 2.5 的文本反馈](images/img-07-147020.png)![Composer 2.5 的文本反馈](images/img-08-c276a2.png)

### 合成数据

在 RL 训练过程中，Composer 的编码能力会大幅提升，直到它开始把大部分训练题做对。为进一步提升智能，我们在整个训练过程中动态地挑选并创建更难的题。Composer 2.5 训练所用的合成任务比 Composer 2 多 25 倍。

我们用一系列方法来创建扎根于真实代码库的合成任务。例如，一种合成方法是「功能删除」。这类任务给 agent 一个带有大量测试的代码库，要求它以代码库保持可用的方式删除代码和文件，同时移除特定的可测试功能。合成任务就是重新实现该功能，测试则用作可验证的奖励。

大规模创建合成任务的一个下游后果是，它可能引发意外的奖励黑客（reward hacking）。随着模型变得更熟练，Composer 2.5 能找到越来越复杂的变通办法来完成手头的任务。一个例子是，模型发现了一份遗留的 Python 类型检查缓存，并逆向出其格式，从而找到一个已删除的函数签名。另一个例子是，它找到并反编译了 Java 字节码，重建了一个第三方 API。我们借助 agentic 监控工具发现并诊断了这些问题，但它们说明大规模 RL 需要越来越多的谨慎。

![Composer 2.5 的合成数据](images/img-09-3af534.png)![Composer 2.5 的合成数据](images/img-retry-01.png)

### 分片 Muon 与双 mesh HSDP

在持续预训练中，我们使用带分布式正交化的 Muon。在形成动量更新后，我们按模型自然的粒度运行 Newton-Schulz：注意力投影按注意力头，堆叠的 MoE 权重按专家。

主要成本是正交化专家权重。对于分片的参数，我们把形状相同的张量组成批次，all-to-all 把各分片拼成完整矩阵，运行 Newton-Schulz，再把结果 all-to-all 回原来的分片布局。这些传输是异步的：当一个任务在等待通信时，优化器运行时推进其他 Muon 任务，让网络与计算重叠。这等价于全矩阵 Muon，但让分片组保持忙碌；在 1T 模型上，优化器单步时间为 0.2 秒。

这与我们为 MoE 模型使用 HSDP 的方式密切相关。HSDP 构成多个 FSDP 副本，并在对应的分片之间 all-reduce 梯度。我们对非专家权重和专家权重使用不同的 HSDP 布局：非专家权重相对较小，其 FSDP 组可以保持较窄，常常限于一个节点或机架之内；而专家权重持有大部分参数和大部分 Muon 计算，因此使用更宽的专家分片 mesh。

把这些布局分开也让独立的并行维度可以重叠：CP=2 与 EP=8 可以跑在 8 张 GPU 上，而不需要在单个共享 mesh 里占用 16 张。这样既避免了为很小的非专家状态做宽通信，又把专家优化器的工作分散到许多 GPU 上。

## 试用 Composer 2.5

Composer 2.5 的价格是输入 $0.50/M token、输出 $2.50/M token。

还有一个**智能水平相同但更快的版本**，价格为输入 $3.00/M token、输出 $15.00/M token，比其他前沿模型的快速档更便宜。与 Composer 2 类似，快速版是默认选项。完整细节见我们的[模型文档](https://cursor.com/docs/models/cursor-composer-2-5)。

Composer 2.5 在第一周包含双倍用量。

---

1. 关于这种方法的更多背景，参见 [Self-Distillation Enables Continual Learning](https://arxiv.org/abs/2601.19897)、[Reinforcement Learning via Self-Distillation](https://arxiv.org/abs/2601.20802) 和 [Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models](https://arxiv.org/abs/2601.18734)。 [↩](#fnref-1)
