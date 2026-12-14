---
title: "为更长任务训练 Composer"
linkTitle: "Composer 长任务训练"
date: 2026-03-17
originalTitle: "Training Composer for longer horizons"
sourceUrl: "https://cursor.com/blog/self-summarization"
author: "Federico Cassano"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [上下文工程, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/；页面开头原为 GIF 的演示动图改为指向 MP4 的视频链接。

**内容摘要**：文章介绍用名为 self-summarization 的强化学习过程训练 Composer 处理长程任务：把压缩放进训练循环，就能从远长于模型最大上下文窗口的轨迹中获得训练信号。推理时 Composer 生成到固定 token 触发点就插入合成查询，先留出思考空间再产出压缩后的上下文，随后带着总结和对话状态（计划、剩余任务、已摘要次数等）继续。与高度调优的提示式压缩基线相比，自我摘要把压缩造成的误差降低 50%，只用约五分之一的 token，并复用 KV cache；基线摘要输出平均超过 5,000 token，Composer 约 1,000 token。文章用 Terminal-Bench 2.0 的 make-doom-for-mips 作案例：Composer 工作 170 轮，把超过 100,000 token 压缩到它认为最有用的 1,000 token 并解出题目。

**保留理由**：把压缩纳入 RL 训练的具体机制与训练细节（合成查询、奖励覆盖摘要 token、两个 80k/40k 触发环境），以及可对照的 token 效率数字，属于模型训练侧的一手材料。

---

为更长的时间跨度训练 Composer

Federico Cassano & Sasha Rush

[视频：页面开头的演示动图（原为 GIF，链接到 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-teaching-composer-og-r1.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-teaching-composer-og-r1.mp4)

我们通过一种叫做自我摘要（self-summarization）的强化学习过程来训练 Composer 处理长程任务。把自我摘要纳入 Composer 的训练，我们就能从远长于模型最大上下文窗口的轨迹中获得训练信号。这体现为 Composer 能够学会处理需要数百个动作的困难编码任务。

## 压缩技术的局限

在我们的内部基准套件 [CursorBench](https://cursor.com/blog/cursorbench) 中，我们观察到：在困难的真实世界编码任务上获得更好的表现，与更多的思考和代码库探索直接相关。随着用户与 agent 一起承担更难、更有雄心的任务，我们预计思考与探索的回报还会进一步提高。

不过，一个首要的挑战是：agent 轨迹的膨胀速度快于模型的上下文长度。许多 agent harness 试图通过把压缩（compaction）作为 agent 工作流中的一个中间步骤来绕开这个问题。当 agent 到达上下文上限时，harness 把上下文变换成更短的长度，然后让 agent 从断开的地方继续生成。

在实践中，压缩通常由 harness 用两种方式之一处理：要么在文本空间里，通过一个受提示的摘要模型；要么通过滑动的上下文窗口，让模型丢弃较旧的上下文。研究者也开始探索在[潜](https://arxiv.org/abs/2602.16284)[空间](https://arxiv.org/abs/2506.06266)中做压缩的方法，即模型把上下文记成向量而不是文本，不过目前这些方法比基于文本的方法慢得多。

这些压缩方式有一个共同的缺点：它们可能让模型忘记上下文中的关键信息，从而在推进长时间运行的任务时降低其效力。

## 作为训练行为的自我摘要

![自我摘要示意图：把压缩放进循环的训练过程](images/img-01-c66d7a.png)![自我摘要示意图：把压缩放进循环的训练过程](images/img-02-7e1b03.png)

Composer 是专门为 agent 编码设计的模型，在 Cursor 的 agent harness 中通过强化学习训练。这使它能够在训练时把压缩放进循环（compaction-in-the-loop），从而提升它判断哪些最关键信息应当被总结并保留的能力。

Composer 在推进任务时，会接近一个固定的上下文长度触发点，在那里暂停下来总结自己的上下文，然后再继续。更准确地说，自我摘要过程是这样的：

1. Composer 从一段提示开始生成，直到达到一个固定的 token 长度触发点。
2. 我们插入一条合成查询（synthetic query），要求模型总结当前上下文。
3. 模型获得一段草稿空间来思考最好的总结，然后生成一段压缩后的上下文。
4. Composer 带着这段压缩后的上下文回到第 1 步，其中包含总结以及对话状态（计划状态、剩余任务、此前的摘要次数等）。

为了让 Composer 在推理时能做好这件事，我们把同一套摘要流程纳入训练。每一次训练 rollout 都可以涉及由摘要串联起来的多次生成，而不是单一的提示–回复对。这意味着自我摘要本身也是被奖励的一部分。

从技术角度看，这不需要对训练做重大改动。我们对模型在链条中产生的所有 token 都使用最终奖励。这既提高了好轨迹中的 agent 回复的权重，也提高了使这些回复得以成立的自我摘要的权重。同时，丢失关键信息的糟糕摘要会被降低权重。随着 Composer 训练，它学会了用这个自我摘要过程来构建更长的上下文。对于困难的样本，它常常会多次自我摘要。

## token 高效的压缩

为了测试自我摘要，我们把它与一个经过高度调优的、基于提示的压缩基线做对比。我们在一组困难的软件工程任务上研究这个问题，并改变压缩触发阈值。

在基线压缩方法中，摘要提示有数千个 token，包含近十几个精心措辞的段落，描述摘要中应当保留的内容。输出的压缩上下文平均也超过 5,000 token，并包含许多结构化段落，描述上下文中的关键信息。

相比之下，由于 Composer 是训练来做自我摘要的，它只需要一段很短的提示，内容比「请总结这段对话」多不了多少。它输出的摘要平均只有约 1,000 token，因为它学会了根据上下文判断哪些是高价值信息应当保留。

我们在两个上下文受限的测试环境中测试 Composer，以衡量自我摘要的影响：一个触发阈值为 80k token，另一个为 40k（意味着摘要更频繁）。在两种情形下，自我摘要都在 CursorBench 上产生了显著更好的结果，而且压缩的 token 效率高得多。自我摘要稳定地把压缩带来的误差降低了 50%，即使与那个有针对性调优的基线相比也是如此，同时只使用五分之一的 token，并复用 KV cache（此前 token 已存储的中间计算结果）。

![展示 CursorBench 表现的自我摘要图表](images/img-03-b51b97.png)![展示 CursorBench 表现的自我摘要图表](images/img-04-ec26d4.png)

## 解决难题

压缩更大的前景在于让模型能够一次做对（one-shot）那些需要长推理链的难题。在目前训练 Composer 2 的过程中，我们经常看到这种情况发生。作为一个案例，我们考虑 Terminal-Bench 2.0 中一个名为 [**make-doom-for-mips**](https://www.tbench.ai/benchmarks/terminal-bench-2/make-doom-for-mips) 的题目。这个题目既简洁又具有挑战性：

> 我提供了 /app/doomgeneric/，也就是 doom 的源代码。我还写了一个特殊的 doomgeneric\_img.c，希望你来使用，它会把每个绘制出的帧写入 /tmp/frame.bmp。最后我还提供了 vm.js，它会期待一个名为 doomgeneric\_mips 的文件并运行它。剩下的请你自己搞定……

虽然描述起来很简单，但这道题足够难，以至于若干强力模型在官方公布的数字里都无法做对。

在测试 Composer 的一个早期研究检查点时，我们发现它能够正确解出这道题。这个解法需要工程化并测试大量代码，还要探索一些替代实现。下面是解题过程中渲染出的一幅图像：

![Terminal Bench V2 的 make-doom-for-mips 题目](images/img-05-f28244.png)

总而言之，Composer 工作了 170 轮才找到精确的解法，过程中以紧凑、人类可读且有结构的形式创建自我摘要。它把超过 100,000 个 token 自我摘要到它认为最有助于解题的 1,000 个 token：

### Composer 的自我摘要↓↑

```
## Conversation summary

### User goal
Build a MIPS little-endian ELF named doomgeneric_mips so `node vm.js` can run it: stdout should work, and frames should be written to `/tmp/frame.bmp` using the provided doomgeneric_img.c (and doomgeneric sources under `/app/doomgeneric/`).

### What was implemented

1. Freestanding libc for the JS VM (`/app/mips_freestanding/`)
   - The VM implements Linux-style open flags but syscall numbers are not real MIPS Linux (0=read, 1=write, 2=open, 3=close, 8=lseek, 201=time, 38=rename, 39=mkdir). Normal mipsel-linux-gnu-gcc + glibc would use 4003+ style numbers and would not work.
   - `my_libc.c` + `vm_syscall.h`: those syscalls, plus minimal `malloc`/`free`/`realloc`, `stdio` (`fopen`/`fread`/`fwrite`/…), strings, `printf` subset, `qsort`, `sin`/`atan`/`fabs`, `strdup`, `abs`, `system` stub, etc.

2. `doomgeneric_img.c` (under `/app/doomgeneric/doomgeneric/`)
   - Uses `my_stdlib.h`.
   - `DG_DrawFrame`: writes every frame to `/tmp/frame.bmp` (32-bit BMP).
   - `main`: safe `argc`/`argv` (fallback argv if null), then `doomgeneric_Create` → infinite `doomgeneric_Tick()` loop (same pattern as other doomgeneric front ends).

3. Build — `/app/doomgeneric/doomgeneric/Makefile.mips`
   - `mipsel-linux-gnu-gcc`, `-fno-pic -mno-abicalls`, `-static -nostdlib`, `-Wl,-e,main`, link `libgcc`.  
   - PIC was required to avoid: entry at `main` with `$t9` unset broke GP-relative GOT; non-PIC fixed that.
   - Objects: full doom list with `doomgeneric_img.o` instead of xlib; no `deh_str.o` (header-only).
   - `i_system.c`: `DEFAULT_RAM` / `MIN_RAM` overridable via `-D`; build used `-DDEFAULT_RAM=4 -DMIN_RAM=4` to shrink zone for the VM.
   - Output: `/app/doomgeneric_mips`. Do not strip — VM resolves `main` from `.symtab`.

4. `vm.js` changes (important for the other assistant)
   - OOM: plain `{}` memory exploded V8 when doom touched many words.
   - `runElf`: now allocates `Uint32Array` low RAM (96MB from `0x400000`) + stack (~8MB from `0x7f800000`), loads `.text`/`.data`/`.rodata` into low buffer, returns `{ lowMem, stkMem, memLowBase, …, entry_point }` instead of a giant `memory` object.
   - `MIPSVM`: `memGetWord` / `memSetWord` route through those buffers; sparse `this.memory` effectively dropped for stores (OOM fix); `memGetWord` OOB → 0 (can hide bugs).
   - All `lw`/`sw`/byte helpers and `runProgram` instruction fetch use `memGetWord`/`memSetWord`. End of script wires `vm._lowMem` etc. from `runElf`.

### Errors / fixes (short)
- Wrong syscalls → custom libc + VM syscall numbers.
- Link errors → added `strdup`, `strstr`, `abs`, `putchar`, `puts`, `atof`, `system`, `remove`/`rename`; removed nonexistent `deh_str.o`.
- Immediate crash at entry → `-fno-pic -mno-abicalls`.
- Node OOM → ArrayBuffer-backed VM memory; removed unbounded `this.memory` writes.
- `r_segs.c`: `SHRT_MAX` → added to `limits.h`.

### What’s still broken / to do for the next assistant
- `/tmp/frame.bmp` never appeared in tests: run ends with `Program terminated at PC=0x400151`, `Executed 626581578` instructions. `0x400150` is the `abort` symbol (tight branch-to-self). So something eventually jumps into `abort`, not a clean game loop drawing frames.
- 4MB zone (`DEFAULT_RAM=4`) may be too small for real IWAD play → `Z_Malloc` / OOM-style failures or other undefined behavior; worth trying `DEFAULT_RAM=6`, larger `HEAP_SIZE` in `my_libc.c` (was reduced to 14MB), and ensuring `memGetWord` OOB doesn’t mask real faults.
- Concrete next steps: find who calls `abort` (e.g. trap, libgcc path, failed alloc); fix I_Error path on non-Win (currently may call `ZenityErrorBox` / odd paths); confirm `doomgeneric_Create` → `D_DoomMain` → … → `doomgeneric_Tick`/`D_Display` → `DG_DrawFrame`; verify `fopen("/tmp/frame.bmp","wb")` + `SYS_close` flush in VM; rerun until `/tmp/frame.bmp` exists and stdout looks sane.

### Paths
- ELF: `/app/doomgeneric_mips`
- Build: `/app/doomgeneric/doomgeneric/Makefile.mips`
- Front end: `/app/doomgeneric/doomgeneric/doomgeneric_img.c`
- Libc: `/app/mips_freestanding/my_libc.c`, `/app/mips_freestanding/include/*`
- VM: `/app/vm.js` (patched memory model)
- IWAD used locally: `/app/doom1.wad` (for testing)
```

（译注：上面这段是 Composer 自己生成的英文总结原文，按代码块原样保留、未作翻译。）

## 走向长程的未来

通过把压缩折进训练循环，Composer 学会了一种显式机制，把关键信息高效地带到后面，并在困难任务上变得更有能力。我们的自我摘要工作是朝着一个更宏大目标的一步：在更长、更复杂的过程（例如多 agent 协调）上训练 Composer。我们继续认为，更好的模型训练会提升这些 agent 系统的范围与智能。

我们很快还会分享更多关于下一个版本 Composer 的内容。
