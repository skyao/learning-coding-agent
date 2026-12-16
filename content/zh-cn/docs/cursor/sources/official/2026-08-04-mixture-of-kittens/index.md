---
title: "Mixture-of-Kittens：Cursor 开源的 NVL72 MoE megakernel"
linkTitle: "MoK 开源 MoE 内核"
date: 2026-08-04
originalTitle: "Mixture-of-Kittens: our open-source MoE megakernel for NVL72s"
sourceUrl: "https://cursor.com/blog/mixture-of-kittens"
author: "Stuart Sul, Nash Brown, Henry Wildermuth, William Lin, Federico Cassano"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [发布, 模型, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头的 `<video>` 演示视频改写为视频占位行，不下载海报。

**内容摘要**：Cursor 开源了面向 NVL72 的生产级 MoE 训练 megakernel Mixture-of-Kittens（MoK）及配套论文。MoE 层在训练中可能占用超过一半的端到端时间，MoK 将全部 MoE 通信与计算融合进单个完全确定性的 kernel，并采用拉取式前向 dispatch、推送式前向 combine，通过 ring token buffer（macrobatch）消除 CPU-GPU 同步。基准测试在 GB300 NVL72 上相比最快公开基线，MXFP8 前向最高 2.37x、MXFP8 反向最高 1.78x、BF16 前向最高 1.92x、BF16 反向最高 1.58x。生产端在 512 张 GPU 上把吞吐从 DeepEP 方案的 760.9 提升到 1,070.2 tokens/second/GPU（1.41x）。

**保留理由**：提供 Cursor 自研 MoE 训练内核的一手设计与基准数据，包括通信方向选择、macro/microbatching、确定性和吞吐提升，是现有资料里没有的底层模型训练细节。

---

Mixture-of-Kittens：我们面向 NVL72 的开源 MoE megakernel

Stuart Sul, Nash Brown, Henry Wildermuth, William Lin & Federico Cassano

[视频：页面开头的演示视频（原为 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/mok-kernel-animation-fhaYT6ZesTnQ73I8TvCPKTNRhBtR8u.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/mok-kernel-animation-fhaYT6ZesTnQ73I8TvCPKTNRhBtR8u.mp4)

今天，我们开源 [Mixture-of-Kittens (MoK)](https://github.com/cursor/mixture-of-kittens)，这是面向 NVL72 的生产级混合专家（MoE）训练大内核（megakernel），同时发布一篇[论文](https://arxiv.org/abs/2609.36070)深入介绍其设计。

随着我们扩大 [Composer](https://cursor.com/blog/composer-2)（我们的智能体编程模型）的训练与推理规模，混合专家层始终是主要瓶颈。根据工作负载和训练配置不同，它可能消耗超过一半的端到端训练时间。

MoK 通过将所有 MoE 通信和计算融合进单个完全确定性的 kernel，解决了这一瓶颈。它现在在数万张 GPU 上支撑 Composer 训练。

你可以在 [GitHub](https://github.com/cursor/mixture-of-kittens) 上试用 MoK 并浏览代码，在[这里](https://arxiv.org/abs/2609.36070)阅读完整论文。我们期待你的反馈和贡献。

MoK 源于此前若干次加速 MoE 层的尝试。过去一年，我们编写了自己的 [MXFP8](https://cursor.com/blog/kernels) 和 NVFP4 训练 kernel，并为 MoE 推理开发了[「warp decode」](https://cursor.com/blog/warp-decode)方法。

但这些技术只优化了该层的计算部分，并假设 GPU 间通信会单独处理。在我们的生产工作负载中，通信已成为限制因素。这促使我们从第一性原理重新设计整个 MoE 层，将通信直接内建到 kernel 中。

此外，迁移到 GB300 NVL72 从两个方面改变了问题。第一，一个 NVL72 是位于单个 NVLink 域内的多节点机架，能够在全部 72 张 GPU 之间实现快速、细粒度的计算与通信重叠。

第二，集成的 Grace CPU（GB300 中的「G」）相对 GPU 往往较慢。我们发现 GPU 流很容易追上 CPU 侧的工作，导致 GPU 在那段时间里完全空闲。因此我们必须激进地最小化 CPU 工作和 CPU-GPU 同步。

针对这一系列挑战，我们的解决方案是 Mixture-of-Kittens（MoK），一个从第一性原理为 NVL72 打造的高度优化 MoE 训练 megakernel。MoK 将所有 MoE 通信和计算融合进单个 kernel，完全确定性，并且相比公开可用的实现达到最先进（state-of-the-art）性能。

### Mixture-of-Kittens 在 GB300 NVL72 上的 MXFP8 前向吞吐量比最快的公开基线最高高 2.37 倍

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### Mixture-of-Kittens 在 GB300 NVL72 上的 MXFP8 前向吞吐量比最快的公开基线最高高 2.37 倍

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### Mixture-of-Kittens 在 GB300 NVL72 上的 MXFP8 前向吞吐量比最快的公开基线最高高 2.37 倍

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine
- HybridEP + Megatron
- Mixture-of-Kittens

在我们横跨多个 NVL72 机架的生产训练栈中，MoK 将端到端每秒 token 数提升了 1.41 倍。

本文其余部分解释 MoK 背后的关键想法，包括我们如何选择正确的通信方向、组织计算与通信的重叠，以及用环形 token 缓冲区消除 CPU-GPU 同步。我们还会介绍 megakernel 设计、确定性、MXFP8 支持以及其他若干实现细节。

## 在 MoE 中重叠计算与通信

MoK 面向 DeepSeek-V3（DSV3）风格的 MoE 层，这类层被广泛用于开源权重模型，包括 GLM、Qwen、Kimi（截至 K2.7）以及 DSV 本身。这些层将一个共享专家与许多路由专家（通常有数百个）组合在一起。

对于进入 MoE 层的每个 token，路由器投影（router projection）选出 top-k 个路由专家（routed experts），并为每个专家分配一个路由权重。被选中的每个专家随后执行标准的前馈网络计算，包括 up 和 gate 投影、SwiGLU 激活以及 down 投影。该层使用路由权重将共享专家和路由专家的输出组合起来。

我们使用以下记号：

- D = 模型维度
- I = 专家中间维度
- E = 路由 top-k 专家集合
- 输入 token x∈RD
- 路由权重 s∈R∣E∣
- 专家权重 Wup​∈RI×D, Wgate​∈RI×D, Wdown​∈RD×I

MoE 层计算：

MoE(x,s)=Eshared​(x)+i∈E∑​gi​Ei​(x)

其中

Ei​(x)=Wdown(i)​(SiLU(Wgate(i)​x)⊙Wup(i)​x)andgi​=∑j∈E​sj​si​​

使用专家并行（expert parallelism，EP）时，我们对路由专家分片，将其权重分散到许多 GPU（或 rank）上，我们将共同持有全部专家权重的 rank 数量称为 EP 度（EP degree）。例如，有 256 个路由专家、EP 度为 64 时，每个 rank 持有 4 个路由专家，外加共享专家。因此，根据路由器投影，token 必须在 MoE 层前后跨 GPU 传输。

分布式 MoE 最直接的实现是把每个 token 发送到持有其被分配专家的 rank（dispatch all-to-all），运行 FFN，把结果返回每个 token 的原 rank（combine all-to-all），并对专家输出加权求和。但由于通信耗时可能与计算本身一样长，串行执行两者效率低下。

标准的补救办法是通过流水线（pipelining）把 dispatch/combine[1](#fn-1) 通信与按专家分组的 FFN 重叠起来：传输一块 token，在其中一块上计算 FFN 的同时重叠传输下一块，如此反复。MoK 是这一方案的一个变体，采用一组新颖的、面向目标场景的技术，使其比现有基线更快。

![将 MoE 前向的计算与通信重叠](images/img-01-948836.png)![将 MoE 前向的计算与通信重叠](images/img-02-641c28.png)

## 选择正确的通信方向

跨 GPU 发送 token 时，可以选择推送式（push-based）机制——拥有 token 的 GPU 主动把它们存储到远端目标 GPU；或拉取式（pull-based）机制——需要 token 的 GPU 从远端源 GPU 加载它们。现有方案在跨 GPU 分散和聚集 token 时通常依赖推送式通信（例如 DeepEP）。

普遍的看法是推送能更好地饱和 GPU 间链路，因为它涉及的协议通信更少，因此成为默认选择。然而我们的观察是，每种机制各有取舍，为每个通信算子选择正确的机制对最大化性能很重要，原因有以下三点。

### 调度

为了尽可能快地 dispatch 和 combine token，必须满足以下条件：

1. 连接机架内 72 张 GPU 的所有 NVLink 通道必须保持饱和。我们承受不起 token 只通过一部分（源 → 目标）通道传输的时间段，因此在任何给定时刻，必须选择 token 使每个源 rank 的发送均匀分布到所有目标 rank。
2. 发送到一个 rank 的 token 应按该 rank 的本地专家排序到达。如果到达无序，按专家分组的 GEMM 在张量核心（tensor core）矩阵乘法开始前，需要更长时间等待一个完整的 token tile。
3. 应当没有本地拷贝。发往某个专家的 token 应直接落入连续内存，使分组 GEMM 无需本地重排即可开始。
4. 满足以上三个条件的开销必须保持最小。我们希望把大部分时间花在真正发送 token 上，只花很少时间调度或查找要发送的 token。

采用推送式 dispatch，我们需要生成一张调度表（schedule table），列为 `{src_index, dst_rank, dst_index}`，其中 `src_index` 是本地传入激活缓冲区中的索引，`dst_index` 是 token 在目标 rank 内存中应落到的位置。该表的行索引决定 token 通过 NVLink 发送的顺序。我们希望表的各行以轮询（round-robin）方式遍历 `dst_rank`，使每条相连的通道保持忙碌。

在面向同一 `dst_rank` 的各行中，`dst_index` 值必须在所有源 GPU 之间均匀交错，并且还必须遵循该目标 rank 上递增的本地专家顺序。构建这张表涉及多次排序，而且每个 rank 的调度都必须考虑其他所有 rank 的调度，因为任意两个源 rank 都不能写入同一个 `dst_index`。

| 调度索引 | 源索引 | 目标 rank | 目标索引 |
| --- | --- | --- | --- |
| 0 | 17 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 2 | 29 | 2 | 0 |
| 3 | 3 | 3 | 0 |
| … | … | … | … |

推送式调度：连续条目必须交错目标 rank，以实现网络完全饱和。

| 调度索引 | 源 rank | 源索引 |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | 1 | 5 |
| 2 | 2 | 13 |
| 3 | 3 | 7 |
| … | … | … |

拉取式调度：连续条目必须交错源 rank，以实现网络完全饱和。

采用拉取式 dispatch，调度表简化为两列 `{src_rank, src_index}`，表的行索引直接对应本地目标缓冲区中的 token 索引。

理论上，表中的行数与目标缓冲区中的行数会一致（这需要较大的内存分配；后文再详述）。这里不需要排序。我们遍历路由器投影结果，每当发现一个应落到当前 rank 的 token，就把它的源 rank 和索引写入调度表。算法如下：

**输入：** 路由张量 E∈{0,…,RL−1}R×N×K，其中 Er,i,k​ 是分配给源 rank r 上 token i 的第 k 条路由的专家全局索引；本地 rank c；每个 rank 的专家数 L

**输出：** 每个本地专家的 token 计数 T∈NL，每个本地专家和源 rank 的 token 计数 M∈NL×R，区域偏移 S∈NL，调度表 Φ

T←0L​, M←0L×R​

**for** r=0 to R−1, i=0 to N−1, k=0 to K−1 **do**

e←Er,i,k​

**if** ⌊e/L⌋=c **then**

ℓ←e−cL

Tℓ​←Tℓ​+1; Mℓ,r​←Mℓ,r​+1

**end if**

**end for**

S0​←0

**for** ℓ=1 to L−1 **do**

Sℓ​←Sℓ−1​+Tℓ−1​

**end for**

C←0L×R​

**for** r=0 to R−1, i=0 to N−1, k=0 to K−1 **do**

e←Er,i,k​

**if** ⌊e/L⌋=c **then**

ℓ←e−cL; o←Cℓ,r​

p←∑r′=0R−1​min(Mℓ,r′​,o)+ ∣{r′:r′<r∧Mℓ,r′​>o}∣

ΦSℓ​+p​←(r,iK+k)

Cℓ,r​←Cℓ,r​+1

**end if**

**end for**

在实践中，我们实现该算法的调度 kernel 占总 MoE 运行时间的不到 3%，并完全在设备侧运行，无需任何 CPU-GPU 通信。

我们也可以原样复用这份调度表用于 combine，只需选择推送式 combine，即把 `{src_rank, src_index}` 直接读作 `{dst_rank, dst_index}`。事实上，我们可以构建一次调度表并在前向与反向的全部四个通信操作中复用，只需选择：

- 拉取式前向 dispatch
- 推送式前向 combine
- 拉取式反向 reverse-combine
- 推送式反向 reverse-dispatch

调度表在最坏情况下也只有几 MB，因此我们可以保留它供复用而没有内存压力。另一个好处是这完全消除了 GPU 间、多通道的信令（signalling），下文会解释。

### NVLink 带宽利用率

与任何网络系统一样，通过 NVLink 传输的所有用户数据（payload）都会附带额外的协议元数据，其中包含源与目标、确认等信息，具体取决于网络协议。虽然 NVLink 通信协议的细节未公开，但我们可以观察链路上发送的数据并仔细推理。

我们发现推送式 NVLink 通信移动的总字节数（即协议元数据加 payload）更少，并且几乎所有内容都朝一个方向发送，因此在所有通道完全忙碌时能达到更高的带宽利用率。

另一方面，拉取式传输移动的总字节数更多，但协议元数据在链路两个方向上的分布更分散。拉取方先向一个方向发送元数据，再从另一方向接收更多元数据和负载。

我们可以通过编写一个简单的跨 GPU 传输 kernel 并用 NCU 做性能分析来验证这一点。例如，在通过 NVLink 发送一个 256x256 BF16 tile（131,072B）的微基准测试中，我们观察到：

|  | 总计 | 总 RX | 总 TX | 协议 RX | 协议 TX | 负载 RX | 负载 TX |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 推送 | 159.6 KB | 2.9 KB (1.84%) | 155.6 KB (99.16%) | 2.7 KB | 24.6 KB | 0 KB | 131.1 KB |
| 拉取 | 172.0 KB | 147.5 KB (85.71%) | 24.6 KB (14.29%) | 16.4 KB | 24.6 KB | 131.1 KB | 0 KB |

上表中，RX 指接收方向，TX 指发送方向。可以看到推送涉及的总字节数大约少 12.4 KB，理论上总体上更有利于 NVLink 饱和。然而 NVLink 每个方向有单独的通道。要达到 NVLink 规格所宣称的带宽（GB300 上第五代 NVLink 为 1.8 TB/s），流量必须双向充分流动。而且对于像 MoE dispatch/combine 这样的工作负载，每次传输往往只有几 KB 且不均衡，会在链路上留下执行空隙（bubble）。

经验上，在专家负载不均衡的情况下 dispatch token 时，拉取式通信比推送式通信的 NVLink 带宽利用率最高高 29%，因此是更好的选择。

### 信令

信令是必要的，因为 GPU 必须知道 dispatch/combine 通信何时完成。GPU 只有在收到完成信号后才能开始处理收到的 token。最小化这种信令开销很重要，而选择正确的通信方向会产生显著影响。

采用推送式 dispatch 或拉取式 combine 时，完成信号必须在 GPU 之间传递。按专家分组的 GEMM 开始前，一个 rank 必须等待多达 71 个对等方的信号，并通过发出内存屏障（memory fence）刷新整个机架的内存。此外，在信号传输期间，数据已经位于目标端。

采用拉取式 dispatch 和推送式 combine 时，跨 GPU 信令消失。每个 rank 发出加载，等待数据到达，然后可立即开始使用。无需多节点同步。而且只有单一实体执行信令，因此开销不会随专家并行度增长。

我们发现这种信令开销相当大。在多节点微基准测试中，推送式 dispatch 信令的延迟约为拉取式 dispatch 信令的 5.8 倍，为 103 µs 对 18 µs，并且开销会在 megakernel 内迅速累积。

基于这些结果，MoK 使用拉取式前向 dispatch、推送式前向 combine、拉取式反向 reverse-combine 和推送式反向 reverse-dispatch。

![基于推送与拉取的 dispatch](images/img-03-3e5922.png)![基于推送与拉取的 dispatch](images/img-04-bc2fe3.png)

## 恰当组织计算-通信重叠

### 计算-通信粒度

计算-通信粒度（computation-communication granularity）是计算任务与通信任务互相通知完成的粒度。它伴有一个有趣的权衡。

在一个极端，通信可以非常细粒度。我们只发送足够让张量核心启动一条完整矩阵乘累加指令的 token 数——例如 Blackwell 上是 256——并持续将每次传输与矩阵乘法重叠。[Comet](https://arxiv.org/abs/2502.19811) 是这种方法的好例子。

在另一个极端，通信可以是粗粒度的。我们一次发送数千或数万个 token，等整批到达后再开始张量核心操作。[DeepEP](https://github.com/deepseek-ai/DeepEP) 是这里的好例子。

我们的观察是，两个极端都不是正确选择。最优点位于中间某处，并取决于工作负载。

如果通信过于细粒度，张量核心永远不会完全饱和。Nvidia 张量核心是高度流水线化、带宽优化的加速器，我们希望持续喂给它们，而不是每隔几条 MMA 指令就撞上一次屏障等待。

如果通信过于粗粒度，张量核心会等待太久，既等第一轮 token 到达，也等最后一轮输出被 combine。

![细粒度与粗粒度计算-通信重叠对比](images/img-05-cd01af.png)![细粒度与粗粒度计算-通信重叠对比](images/img-06-f6b712.png)

我们把每轮发送的一组 token 称为**微批次（minibatch）**。MoK 将 minibatch 大小作为可调参数，以便在运行工作负载前轻松扫描可能的配置。

选择最佳 minibatch 大小的粗略启发式方法是考虑每个算子（例如按专家分组的 GEMM）需要多少波（wave）。

一个 wave 是在 GPU 所有 SM 上并发执行的一轮。如果工作量太小（例如按专家分组的 GEMM 收到的 token 太少），我们会得到一个不完整的 wave，其中一些 SM 空闲。或者，我们可能看到尾部效应（tail effect），即最后一个 wave 只占用一小部分 SM。

我们发现，选择让 FFN 中每个按专家分组的 GEMM 算子至少有两整个 wave 的 minibatch 大小很有用。这有两个原因：(1) 单个完整 wave 就足以让张量核心完全饱和；(2) 有两个 wave 时，第二个 wave 的 MMA 与第一个 wave 的收尾（epilogue）及依赖算子（例如 SwiGLU 激活或下一个分组 GEMM）重叠，从而分摊尾部效应。

具体而言，在 Blackwell GPU 上，要让一个 M×N×K GEMM 充分利用张量核心（其中 K 是归约维度），意味着每个 SM 处理一个 128×256 的输出 tile，无论 1-SM 还是 2-SM MMA。

因此给定：

- T：每次传输的 token 数（即 minibatch 大小）
- H：隐藏维度
- I：专家中间维度
- C：SM 数量

我们希望每个 GEMM 产生足够多的任务以填满至少两个 wave，同时让通信粒度尽可能小以实现最大重叠。对于 up 和 gate 投影（它们同时运行，因为互不依赖），这意味着：

128T​⋅2562I​≥2⋅C

对于不能与其他算子并行运行的 down 投影：

128T​⋅256H​≥2⋅C

综合两者，我们寻找的要求是：

T≥min(2I,H)2C⋅128⋅256​

例如，以 Kimi 2.5 为例（Composer 2.5 的基础模型），其中 H=7168、I=2048。在 Blackwell GPU 上 C=148，因此我们得到：

T≥2368

在针对 Kimi 2.5 形状运行 MoK 前向的微基准测试中，我们观察到以下结果，与启发式大致吻合：

| T | 毫秒（ms） |
| --- | --- |
| 512 | 5.981 |
| 1024 | 4.669 |
| 1536 | 3.981 |
| 2048 | 3.666 |
| 2560 | 3.425 |
| 3072 | 3.447 |
| 3584 | 3.524 |
| 4096 | 3.473 |

### 调度重叠

一旦确定通信粒度，下一个问题是如何在 GPU 上调度不同任务（dispatch、combine、FFN），使重叠高效发生。为此我们采用 SM 间重叠（inter-SM overlapping）技术：把一些 SM 分配给专家 FFN（计算 SM，comp SMs），一些分配给 dispatch/combine（通信 SM，comms SMs），并让两组通过本地计数器互相发信号。之所以可行，是因为借助张量内存加速器（Tensor Memory Accelerator，TMA）加载和存储，我们可以用[不到三分之一的 SM](https://arxiv.org/abs/2511.13940)完全饱和 NVLink 带宽。

我们以 SM 间重叠为基础策略。在 MoE 前向中，通信 SM 启动拉取式 dispatch all-to-all，并在每整批 minibatch token 到达并准备好计算时通知计算 SM。计算 SM 随后以原子方式对这些 token 运行 MLP-SwiGLU，一旦通过 down 投影的全部工作完成，就通知通信 SM 这些 token 已准备好 combine。

通信 SM 在做任何 combine all-to-all 任务之前先完成所有 dispatch 任务，因此当通信 SM 完成 dispatch 时，已经收到许多来自计算 SM 的完成信号。通信 SM 随后转向推送式 combine，同时计算 SM 完成最后到达 token 的 FFN。此外，在计算 SM 等待第一次 dispatch 完成时，我们还可以插入共享专家 FFN。

![仅 minibatch 的 MoK 前向调度](images/img-07-0d0b5d.png)![仅 minibatch 的 MoK 前向调度](images/img-fix-d4a707.png)

反向类似，不过由于前向重放（forward replay）会稍微更复杂（下一节详述）。通信 SM 执行 reverse-combine 并通知计算 SM 运行 FFN 反向（不包括 wgrad，即 3 个用于 3 个 dgrad 的按专家分组 GEMM，以及 SwiGLU 激活反向），计算 SM 在 FFN 完成且 token 准备好 reverse-dispatch 后通知通信 SM。

我们在所有 minibatch 的 dgrad 完成后执行剩余三个 wgrad。延迟 wgrad 有两个原因：(1) reverse-dispatch 不依赖它们，因此 wgrad 可与最后的 reverse-dispatch 重叠；(2) 由于 token 轴是 wgrad 的归约维度，一次性沿完整 token 轴累加可以最小化数值不稳定性。与前向一样，我们把完整的共享专家反向与第一轮 reverse-combine 重叠。

![仅 minibatch 的 MoK 反向调度](images/img-09-7cee72.png)![仅 minibatch 的 MoK 反向调度](images/img-fix-1ee35b.png)

## 用环形 token 缓冲区完全消除 CPU-GPU 同步

最后缺少的一块是处理 MoE 的动态性；我们事先不知道会有多少 token 到达目标 rank。

现有两种处理方式。第一种是 token 丢弃（token dropping），超过固定缓冲区大小的 token 被直接忽略，永远不进入专家 FFN。第二种是 CPU-GPU 同步，把根据路由结果算出的各 rank token 数发送给 CPU，CPU 用它们分配精确大小的缓冲区。

两者都有明显缺点。我们不想为了训练质量而丢弃 token，而 CPU-GPU 同步会阻止 GPU 流跑到 CPU 线程前面。

CPU-GPU 同步在 GB300 NVL72 上代价尤其高，因为集成的 Grace CPU 非常慢。我们的 trace 经常显示 GPU kernel 被日志记录或把训练指标推送到远程服务器等 CPU 工作拖成瓶颈，尽管同一训练栈在采用 Intel CPU 的 DGX 机器上没有这类问题。鉴于这一点，我们希望尽可能最小化 CPU-GPU 同步。

在 MoK 中，我们用环形 token 缓冲区解决这个问题，称之为**宏批次（macrobatch）**。我们不是分配一个很大、大部分未使用的目标缓冲区供通信 SM 写入 token，而是创建一个固定大小的环形缓冲区（几百 MB），并以 minibatch 粒度循环使用它。

高效实现 macrobatch 需要仔细重叠计算与通信。任何一方都不应因为某个缓冲区槽位仍在使用或数据尚未到达而停住。理想情况下，我们跨环边界重叠，在缓冲区尾部计算的同时向开头 dispatch。

关键思想是尽早排空每个槽位（在性能允许的范围内），使其能尽早被复用。在前向中，dispatch 填充槽位，combine 排空它们，为下一次 dispatch 释放。

然而，如果我们先运行所有 dispatch 再运行所有 combine（如上一节的调度），下一个 macrobatch 必须等到所有 combine 完成才能开始，而且计算与通信要等到它的第一次 dispatch 完成后才重新开始重叠。

为避免这一点，我们在前向中执行 dispatch-combine 交错。上一 macrobatch 某个 minibatch 的 combine 与下一 macrobatch 对应 minibatch 的 dispatch（使用环形缓冲区的同一区域）交错进行。这样缓冲区一清空就会被重新填充。注意第一个 macrobatch 的 dispatch 和最后一个 macrobatch 的 combine 不交错，因为它们没有对应项。

![macrobatch 边界处的 MoK 前向调度](images/img-11-6cda13.png)![macrobatch 边界处的 MoK 前向调度](images/img-12-02d0ca.png)

### 反向环以最小化反向期间的前向重放

反向稍微更复杂，因为反向 megakernel 必须支持前向激活重放（forward activation replay）。macrobatch 缓冲区是一个环，因此如果有多个 macrobatch，一些保存的激活会在前向期间被覆盖，必须重新计算。重放只需运行到 SwiGLU 激活，因为反向只需要 down 投影的输入激活和输出梯度，而不需要其前向输出。

这里的一个关键优化是反向环（reversed ring）。如果我们按递增的 macrobatch 顺序消费 token，最后一个 macrobatch 会使环形缓冲区部分填充，反向最终需要重放更多激活。因此 MoK 在前向期间按相反 macrobatch 顺序遍历 token，使保存的环形缓冲区要么完全填满，要么包含全部 token，从而最小化反向期间的前向重放。

## 其他特性与实现细节

### Megakernel

我们使用 [megakernel](https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles) 技术构建 MoK，其中指令在 SM 任务级别重叠，而不是被 kernel 启动边界分隔。Megakernel 通常适用于融合整个前向或反向步骤，但我们发现该技术对 MoK 有用有两个原因：(1) 不使用 megakernel 融合而实现 minibatching 和 macrobatching 需要多次 kernel 启动，增加启动边界开销；(2) 对于 SM 间重叠，我们发现使用绿上下文（green contexts）的多流在按预期精确划分 SM 方面不可靠，而软件划分能给出精确的分配保证。

### 确定性

为了内部消融实验（ablations）和同策略强化学习后训练（on-policy RL post-training），我们将 MoK 设计为完全确定性。浮点运算顺序是固定的，因此相同输入无论硬件调度和指令发射顺序如何，都会产生按位完全一致的输出。

### 用于 RDMA 重叠的集群启动控制（CLC）

MoK megakernel 通过 CLC 调度任务，以实现 RDMA 重叠。CLC（Cluster Launch Control，集群启动控制）是 Blackwell 引入的硬件原生工作窃取（work-stealing）特性，作为实现持久网格 kernel 的新方式。基于 CLC 的 kernel 可以自然让位于更高优先级流上的 kernel，而无需等待当前 kernel 完全结束。这很重要，因为训练期间我们经常需要把机架内通信和计算与机架间 InfiniBand/RoCE 通信（例如 FSDP all-gather）重叠，后者需要自己的 SM。没有 CLC 时，机架间通信会在 megakernel 后面串行化，导致显著的性能退化。

### MXFP8 支持

MoK 同时支持 BF16 和 MXFP8 精度模式。我们以 MXFP8 模式训练，因为它更快且不会造成数值问题。在 MXFP8 模式下，共享专家保持 BF16，因为我们发现这会影响训练稳定性。

MXFP8 的额外代价是张量在送入张量核心前必须量化。为最小化这一开销，我们 (1) 提供优化的 MXFP8 量化 kernel 用于预量化权重；(2) 将激活量化融合进 dispatch all-to-all、按专家分组的 GEMM 和 SwiGLU。

### 路由器权重梯度计算

MoK 反向还会计算路由器权重梯度，使用 [SonicMoE](https://arxiv.org/abs/2512.14080) 风格的计算方式。它不保存完整的 down 投影输出，而是用 SwiGLU 激活与 down 投影 dgrad 的内积来计算。该计算融合进 SwiGLU 反向，以避免额外的内存流量。

### 计算/通信 SM 调优

计算 SM 与通信 SM 的最佳比例取决于工作负载。本地 token 数、模型形状，以及硬件计算和网络带宽，都会改变 dispatch/combine 任务相对于专家 FFN 任务的耗时。即使在同一工作负载内，前向与反向的最佳比例也不同。因此 MoK 暴露可调参数，分别为前向和反向设置通信 SM 数量。

## 加速效果

我们用两类基准测试评估 MoK：单个 MoE 层基准测试（我们发布全部基准代码），以及在我们内部生产训练栈上跨多个 NVL72 机架的端到端基准测试。

### MoE 层基准测试

我们对单个 MoE 层的执行进行基准测试：全局 token 调度、token dispatch all-to-all、专家 FFN、token combine all-to-all 以及最终加权求和。我们分别对前向和反向进行基准测试，覆盖 BF16 和 MXFP8 两种模式。所有测试在单个 NVL72 机架内运行，EP 度为 64，路由前每 GPU 2,048 个 token。

我们选择的基线满足：(1) 同时支持 MoE 前向和反向；(2) 可在 NVL72 上运行：

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine
- HybridEP + Megatron，这是 Nvidia 在 NVL72 上推荐替代 DeepEP + Megatron 的选项

我们测试了广泛使用的开源权重模型的形状：

- Kimi K2.7 Code 形状（E: 384, H: 7168, I: 2048, top-k: 8）
- GLM-5.2 形状（E: 256, H: 6144, I: 2048, top-k: 8）
- Qwen3.5-397B-A17B 形状（E: 512, H: 4096, I: 1024, top-k: 10）
- DeepSeek-V4-Pro 形状（E: 384, H: 7168, I: 3072, top-k: 6）

下图展示全部四种形状在所有基线上的结果：

### Mixture-of-Kittens 在 GB300 NVL72 上的 MXFP8 前向吞吐量比最快的公开基线最高高 2.37 倍

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### Mixture-of-Kittens 在 GB300 NVL72 上的 MXFP8 前向吞吐量比最快的公开基线最高高 2.37 倍

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### Mixture-of-Kittens 在 GB300 NVL72 上的 MXFP8 前向吞吐量比最快的公开基线最高高 2.37 倍

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine
- HybridEP + Megatron
- Mixture-of-Kittens

### 专家并行 MoE 吞吐量：MXFP8 反向（GB300 NVL72）

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### 专家并行 MoE 吞吐量：MXFP8 反向（GB300 NVL72）

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### 专家并行 MoE 吞吐量：MXFP8 反向（GB300 NVL72）

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine
- HybridEP + Megatron
- Mixture-of-Kittens

### 专家并行 MoE 吞吐量：BF16 前向（GB300 NVL72）

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### 专家并行 MoE 吞吐量：BF16 前向（GB300 NVL72）

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### 专家并行 MoE 吞吐量：BF16 前向（GB300 NVL72）

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine
- HybridEP + Megatron
- Mixture-of-Kittens

### 专家并行 MoE 吞吐量：BF16 反向（GB300 NVL72）

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### 专家并行 MoE 吞吐量：BF16 反向（GB300 NVL72）

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine

- HybridEP + Megatron
- Mixture-of-Kittens

### 专家并行 MoE 吞吐量：BF16 反向（GB300 NVL72）

- NCCL + PyTorch
- DeepEP + PyTorch
- DeepEP + TransformerEngine
- HybridEP + Megatron
- Mixture-of-Kittens

总体而言，我们观察到与最快的基线相比，MoK 在 MXFP8 前向最高快 2.37 倍、MXFP8 反向 1.78 倍、BF16 前向 1.92 倍、BF16 反向 1.58 倍。

### 端到端基准测试

除了与公开可用实现的基准对比外，我们还报告内部生产训练栈上的加速效果。此前，我们的训练栈依赖基于 DeepEP 的实现，并配有用于专家并行的自定义 MXFP8 MoE 计算 kernel。我们通过改变 MoE 层实现选择（DeepEP 对比 MoK）来比较端到端每秒 token 数指标。基准测试在跨多个 GB300 NVL72 机架的 512 张 GPU 上进行。

### 端到端训练吞吐量对比（GB300 NVL72）

- 基于 DeepEP
- Mixture-of-Kittens

### 端到端训练吞吐量对比（GB300 NVL72）

- 基于 DeepEP
- Mixture-of-Kittens

### 端到端训练吞吐量对比（GB300 NVL72）

- 基于 DeepEP
- Mixture-of-Kittens

|  | 基于 DeepEP | MoK |
| --- | --- | --- |
| 每秒每 GPU 的 token 数 | 760.9 | 1,070.2 (1.41x) |

总体而言，MoK 相比我们此前基于 DeepEP 的生产环境，每秒 token 数提升约 41%，使我们能够在 GB300 NVL72 基础设施上更高效地训练模型。

## 面向智能体时代的 Megakernel

Mixture-of-Kittens 自即日起[完全开源](https://github.com/cursor/mixture-of-kittens)。我们计划持续维护它，并欢迎社区反馈和贡献。我们希望这能降低 AI 研究的门槛，让更多研究者和实验室高效训练模型。MoK 还力求灵活。我们花了很多精力让它易于修改，以便在智能体（agent）的帮助下，你能快速将其适配到我们运行平台之外的平台。

顺带一提，随着能够编写高性能 kernel 的 AI 模型出现，kernel 优化空间变得有趣得多。过去需要手写的单算子 kernel，现在几乎完全由 AI 处理。只要给出正确的设计方向（例如如何特化 warp、使用哪些 PTX 指令），智能体就能一次性写出最先进的 kernel。

更有趣的是它给我们带来的新能力。去年，编写 megakernel 需要创建一层简化的抽象，例如[这个](https://github.com/HazyResearch/Megakernels)。今年，我们不需要框架。相反，我们去掉额外的抽象层，在智能体的帮助下，从零开始自行梳理复杂性。

智能体自动化了较简单的任务（例如单算子 kernel），并帮助我们以更小的团队、快得多地完成较难的任务（例如编写分布式 MoE megakernel）。

话虽如此，在优化横跨数十万张 GPU 的高风险 ML 工作负载方面，仍有大量工作要做。如果你觉得这篇博文和这类工作有意思，我们很乐意听到你的声音。请联系我们：[hiring@cursor.com](mailto:hiring@cursor.com)。

## 引用

如果你使用这项工作，请引用：

Stuart H. Sul, Nash Brown, Henry Wildermuth, William Lin, Federico Cassano, and Christopher Ré. "Mixture-of-Kittens: MoE Megakernel for NVL72s." arXiv preprint arXiv:2609.36070, Sep 2026. <https://arxiv.org/abs/2609.36070>

或使用 BibTeX：

```
@article{sul2026mok,
  title   = {Mixture-of-Kittens: {MoE} Megakernel for {NVL72s}},
  author  = {Stuart H. Sul and Nash Brown and Henry Wildermuth and William Lin and Federico Cassano and Christopher Ré},
  year    = {2026},
  month   = sep,
  journal = {arXiv preprint arXiv:2609.36070},
  url     = {https://arxiv.org/abs/2609.36070},
}
```

*特别感谢 Chris Ré、Sasha Rush、Less Wright、Chen Lu 和 Nathan Wang 阅读本文并提供宝贵反馈。*

---

1. 本文中，dispatch 指 dispatch all-to-all 通信，combine 指 combine all-to-all 通信。「combine」通常包含的加权归约另称为加权求和（weighted sum）。[↩](#fnref-1)
