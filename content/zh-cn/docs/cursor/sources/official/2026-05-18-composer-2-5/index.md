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
translation: 待翻译
collectedAt: 2026-12-13
tags: [模型, 开放与价格]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：Cursor 发布 Composer 2.5，称其在智能与行为上较 Composer 2 有实质提升，更擅长长时间任务、复杂指令和协作，并改善了沟通风格与投入程度的校准。训练上引入「带文本反馈的定向 RL」：在轨迹中该改进行为的位置插入短提示，用带提示的分布作教师、原上下文作学生，加 on-policy 蒸馏 KL 损失，从而对单轮行为给出局部信号。为继续提升难度，Composer 2.5 使用的合成任务比 Composer 2 多 25 倍，并出现奖励黑客，例如从残留的 Python 类型检查缓存反推被删函数签名、反编译 Java 字节码重建第三方 API。工程上描述 Sharded Muon 与双 mesh HSDP，1T 模型上优化器单步 0.2 秒，CP=2 与 EP=8 可在 8 张 GPU 上运行而无需 16 张。定价为输入 $0.50/M、输出 $2.50/M token，另有同智能的快速版 $3.00/M 与 $15.00/M，首周双倍额度；文章还提到与 SpaceXAI 合作、用 10 倍总算力从零训练更大的模型。

**保留理由**：Composer 2.5 的官方发布与技术说明，含文本反馈训练法、25 倍合成任务、奖励黑客实例、优化器与并行配置及完整定价，是模型迭代时间线上的关键一手资料。
