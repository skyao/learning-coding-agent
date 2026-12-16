---
title: "Warp decode：围绕输出组织 MoE 推理"
linkTitle: "warp decode"
date: 2026-04-06
originalTitle: "Better MoE model inference with warp decode"
sourceUrl: "https://cursor.com/blog/warp-decode"
author: "Less Wright, Federico Cassano, Zhiyuan Zhang"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [模型, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 提出 warp decode 方法，针对 Blackwell GPU 上小批次 MoE decode，把核函数的并行维度从专家改为输出神经元，每个 warp 负责一个输出标量的计算。该方法消除了传统专家中心路径中 8 个阶段里的 5 个数据整理阶段，以及激活 gather 缓冲区和 per-expert 输出缓冲区，每个 token 减少 32+ KB 中间缓冲区读写，整个 MoE 计算层被压缩为 moe_gate_up_3d_batched 和 moe_down_3d_batched 两个核函数。在 Blackwell 上，吞吐提升 1.84 倍，输出与完整 FP32 参考结果的误差缩小到原来的 1/1.4。测试中 Qwen-3 风格模型在 NVIDIA B200 上跨各上下文长度桶均有吞吐增益；B200 连续内存读取实测峰值为 6.8 TB/s，warp decode 在 B=32 时达到 3.95 TB/s（峰值的 58%），与参考实现的最小余弦相似度大于 0.999996，最大绝对差为 0.001953。作者指出 warp decode 并非通用替代，prefill 和大批量推理仍适合专家中心打包，但它是持续改进 Composer 推理的重要部分。

**保留理由**：详细给出 warp decode 的核函数实现、缓冲区消除机制与 B200 上的吞吐和精度数据，为一手推理优化资料。

---

用 warp decode 改进 MoE 模型推理

Less Wright、Federico Cassano 和 Zhiyuan Zhang

[视频：页面开头的演示视频（原为 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-warp-decode-og-r3.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-warp-decode-og-r3.mp4)

大多数 MoE 推理系统围绕专家来组织 token 生成路径。这与路由的工作方式一致，也是大规模场景下的标准做法。然而，对于 Blackwell GPU 上的小批量 decode（解码），我们发现围绕输出而不是专家来组织核函数效果更好。我们称这种方法为「warp decode」。

我们通过思考 Blackwell 上 MoE decode 实际可达到的最大内存带宽，得出了 warp decode。这促使我们彻底翻转了并行维度。我们不再把 warp 分配给专家，而是把每个 warp 分配给单个输出值（神经元）。

能同时提升性能和精度的核函数很罕见，warp decode 就是其中之一。在 Blackwell 上，它带来 1.84 倍的吞吐提升，同时还提高了精度，输出与完整 FP32 参考结果的接近程度提高了 1.4 倍。这加速了 [Composer](https://cursor.com/blog/composer-2) 的研究和训练流程，让我们能更快地改进模型、更频繁地发布新版本。

## 传统的 MoE 路径

现代 MoE 模型将每个 token 路由到一部分专用专家网络，例如在给定层选择 128 个专家中的 8 个。标准实现围绕这些专家组织所有计算：收集每个专家需要的 token，执行数学运算，再重组结果。

这对于 prefill（预填充）和大批量场景效果很好，因为每个专家的共享工作可以分摊组织数据的开销。但在自回归 decode 步骤中，我们一次只生成一个 token，没有足够的共享工作来证明这种开销是合理的。传统路径的 8 个阶段中有 5 个纯粹是为了管理以专家为中心视图的数据布局而存在，并不执行实际计算。

![](images/img-fix-f2c252.svg)![](images/img-02-53ba1f.svg)

## 我们改了什么

Warp decode 通过围绕输出而不是专家重组并行，消除了那 5 个「簿记」（bookkeeping）步骤。

现代 GPU 以 32 条并行处理通道为一组执行指令，这一组称为 warp。在我们的新方法中，每个 warp 被分配恰好一个要计算的输出值。该 warp 直接从内存流式读取所需的权重数据，在单个运行总计中聚合全部 8 个被路由专家的总量，并写入一个结果。

这种 warp 独立性让 warp decode 运行时无需任何暂存、交接、跨 warp 同步点或中间缓冲区。整个 MoE 计算层被压缩为两个核函数：`moe_gate_up_3d_batched` 和 `moe_down_3d_batched`。

![](images/img-03-747ac1.svg)![](images/img-04-58df51.svg)

## 两个核函数如何工作

在 gate/up 核函数中，每个协作线程数组（CTA，cooperative thread array）包含 8 个 warp，每个 warp 为每个 token 与路由专家的配对拥有一个中间神经元。warp 加载路由专家 ID，读取该神经元的 gate 和 up 权重行，并在输入激活向量上流式处理。MXFP8 权重会即时转换为 FP32，两个点积都在私有寄存器中累加。

由于两个核函数融合为一次遍历，激活向量只被读取一次，并立即复用于两个投影，无需任何共享内存暂存。经过 warp 级归约后，warp 应用 SiLU(gate) × up 并写入一个中间值。

![](images/img-05-a7774c.svg)![](images/img-06-79378e.svg)

在 **down 核函数**中，每个 warp 为一个 token 拥有一个输出维度。它循环遍历所有 top-k 路由专家，加载相关的 down 投影权重行，在中间激活上流式处理，同时将每个专家的路由权重折入单个运行中的 FP32 累加器。

处理完所有专家后，我们使用 `__shfl_xor_sync` 对 32 个通道本地部分和做 warp 级蝶形归约。这会直接编译为 PTX 的 `shfl.sync.bfly` 指令，它是一个单一的硬件原语，可在 warp 内的通道之间交换寄存器，完全绕过共享内存。

这里的好处是我们不需要 L1 往返、bank 冲突或显式屏障，因为同步已通过通道掩码内建于指令中。最后加权 top-k 组合不需要单独的收尾阶段（epilogue），而是成为投影本身的一部分。

warp decode 中的每个 warp 都是独立的，并在其整个生命周期内获得单一、稳定的分配：产生一个输出标量。正是这种 warp 独立性消除了传统路径所需的共享内存暂存、跨 warp 同步和中间缓冲区。

## 流水线简化与加速

Warp decode 通过两个主要机制实现性能提升：移除传统路径所需的阶段和缓冲区，以及创造 warp 独立性，从而实现更好的调度和延迟隐藏。

### 阶段消除

阶段消除贡献了大部分吞吐增益。我们消除了填充、散射和合并阶段。移除这些阶段需要从根本上重组并行，而不是仅仅融合传统流水线的各个阶段。

#### 消除填充

**传统路径：** 将每个专家的 token 列表填充到 2 的幂或 128 字节边界，以满足分组核函数的要求。在单 token 的 decode 时，这是无法分摊的开销。

**Warp decode 路径：** 通过从不形成按专家的批次，完全避免这一开销。

#### 消除散射与合并

**传统路径：** 每个专家完成后，向 GPU 内存写入 8 个中间结果，再运行单独的归约步骤将它们合并。

**Warp decode 路径：** 每个专家的路由权重在 warp 内折入运行中的累加器。8 个中间结果永远不会在内存中出现，从而省去后续归约遍历的写入和读取成本。

### 缓冲区消除

这次重组还移除了传统路径因其以专家为中心的布局而需要的两个中间内存缓冲区。

第一个是激活收集缓冲区（activation gather buffer），即把输入激活向量复制并重排为按专家主序的布局。在批量大小为 1 时，这是对已经存在的数据做完整拷贝。第二个是按专家的输出缓冲区。有 8 个专家且隐藏维度为 2048 时，在 BF16 下这是每 token 8 × 2048 × 2 字节 = 32 KB，被分配、写入、立即读取一次然后丢弃。

Warp decode 通过将 8 个专家的贡献在 32 个 warp 通道上折入寄存器累加器，消除了这两个缓冲区，在最终写入单个标量之前没有任何数据进入全局内存。每 token 减少 32+ KB 的中间缓冲区流量，为真正决定性能的权重行释放了 L2 缓存容量。

### Warp 独立性

这次重组还让保留的计算更快，因为该核函数在设计上就是「易并行」（embarrassingly parallel）：每个 warp 与其他所有 warp 完全独立。由于每个 warp 恰好拥有一个输出标量，且只读取它需要的权重行，warp 之间没有共享的可变状态。

在单个 warp 的层面上，这种独立性是彻底的。输入激活是只读的，累加器位于私有寄存器中，输出写入落在唯一地址上。从硬件调度器的视角看，整个输出维度就是一个扁平池子，里面是相互独立的工作项。

GPU 的 warp 调度器可以在任何时间、以任意顺序发射任何 warp，而没有正确性约束。当一个 warp 因等待内存加载而停滞时，调度器立即切换到另一个。B200 的 148 个流式多处理器上有成千上万个 warp 在运行，内存延迟几乎完全隐藏在其他 warp 的有用计算之后。

该核函数还能线性扩展：输出维度翻倍会让独立 warp 数量翻倍，而无需增加同步。token 批量维度也是如此，因此调度器看到一个扁平的工作命名空间，节点之间没有边。这与传统路径形成对比，传统路径中专家级 GEMM 核函数需要块内协调。

## 结果

### 大规模端到端 decode 吞吐

在我们内部的推理系统上，用 NVIDIA B200 GPU 运行 Qwen-3 风格模型进行测试，得到了一致的吞吐增益。吞吐增益在所有上下文长度分桶上都很平稳，确认这是纯生成阶段的改进，不依赖提示词长度。

![](images/img-07-9f850f.svg)![](images/img-08-37aaf4.svg)

### 精度提升

移除中间激活量化步骤带来了可测量的质量影响。将 BF16 激活转换为 MXFP8 再转换回来会引入一个舍入误差下限，该误差会在模型各层中累积。Warp decode 全程将激活保持在 BF16、累加器保持在 FP32，因此归约从不处理已退化的输入。结果是 warp decode 产生的输出与完整的 32 位基准真值相比，接近程度比经典路径高 1.4 倍。

![](images/img-09-affe74.svg)![](images/img-10-3cddc5.svg)

### 硬件效率

我们开始开发 warp decode 时，问的是我们能多接近硬件的最大吞吐。B200 连续内存读取的实测峰值为 6.8 TB/s（用拷贝核函数测得）。Warp decode 在 B=32 时持续达到 3.95 TB/s，即该峰值的 58%。剩余的差距可能反映了专家路由产生的随机访问模式带来的内存延迟成本，因为每个 token 可能路由到不相邻的专家，比如 5、8、14、19 等。

相比之下，峰值吞吐是用连续（0,1,2,3）的内存读取测得的。在所有批量大小上，相对参考实现的正确性都很严格：最小余弦相似度 > 0.999996，最大绝对差 0.001953。

![](images/img-11-61a9f3.svg)![](images/img-12-160d13.svg)

## Warp decode 与 Composer 训练

Warp decode 并不是以专家为中心执行的通用替代方案。prefill 和大批量推理这类更高吞吐量的工作负载仍然受益于以专家为中心的打包，因为许多 token 共享同一个专家，组织它们的成本可以分摊到足够的实际计算上，从而值得。

当每个专家的共享工作不足以合理化这种开销时，warp decode 会胜出，这在 MoE decode 中常常如此。这使它能成为我们持续改进 Composer 的重要部分。虽然对预训练数据和 RL 的投入决定了模型输出的质量，但像 warp decode 这样的推理投入决定了这些输出能以多快、多准确的速度到达开发者。
