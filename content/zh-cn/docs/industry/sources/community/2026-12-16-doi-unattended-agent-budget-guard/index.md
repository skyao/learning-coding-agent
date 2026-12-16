---
title: "避免夜间无人值守翻车：Claude Code 与 Codex 的预算上限与强制停止设计"
linkTitle: "夜间无人值守预算与强制停止"
date: 2026-12-16
originalTitle: "Claude Code/Codexを夜間放置して痛い目を見ないための予算上限と強制停止の設計"
sourceUrl: "https://zenn.dev/doi_doi/articles/9f51eb0ce577af"
author: "doi（doi_doi）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [开放与价格, 安全]
products: [claude-code, codex]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-16）。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人技术文章（日文）；文章面向 Claude Code 与 Codex 一类可无人值守运行的编程智能体，讨论预算上限、STOP 文件与 PAUSED 状态的防护设计，附 Python 标准库实现例与常见失败对策。通过 Zenn 文章 API 取正文；提示框还原为引用块，文末链接卡片还原为链接，删去作者卡片与目录。原文存为 original.md（无图片）。已翻译。

**内容摘要**：文章针对 Claude Code 或 Codex 夜间无人值守自律循环可能反复重试、推高 API 费用的风险，主张在运行循环外部设置物理停止机制，而非只靠自然语言提示。作者提出三层设计：每步开始前用“当前累计费用＋下一步预估费用”做事前拦截（预估采用过去步骤最大成本，初次使用保守固定值），并同时设置累计 token 上限及 API 提供方侧的额度上限；使用 `run/STOP` 共享停止文件让所有 worker 和定期任务在每步前检查，且只允许自动清理 `owner` 为 `"automation"` 的文件；达到上限或连续出错时不停留在异常崩溃，而是保存状态、释放锁、通知人类并进入 `PAUSED` 待机，避免 cron 或监控自动重启导致再次暴走。文章给出仅使用 Python 3.11 以上标准库的示例，包括预算 30.00 日元、每步 15.75 日元时在开始下一步前判定 `15.75 + 15.75 > 30.00` 并保存 `paused` 状态，以及事后统计、子进程超时过长、停止后自动重启这三类常见失败。

**保留理由**：提供了可直接套用到夜间无人值守运行的预算事前拦截、共享 STOP 文件和 PAUSED 状态迁移设计，以及仅依赖 Python 标准库的可运行示例和常见失败清单，补充了运行成本与中断控制的实践细节。

---

一天早上起来查看时，发现测试一直通不过，同一个错误重试了几百次，只有 API 账单金额一路飙升。用 Claude Code 或 Codex 尝试自主循环或夜间批处理时，这是人人都会警惕一次的场景。

人们常觉得「只要在提示词里写上『不要擅自行动』『不要重复同样的失败』就没问题」，但一旦工具执行的循环或失控开始，单靠自然语言指令是停不下来的。与其说是模型无视指令，不如说是被试错的上下文冲走了。

为了安全地停止夜间自主执行，需要的不是提示词技巧，而是在执行循环之外放置「物理上会停止的机制」。本文结合仅用 Python 标准库的简短代码示例，介绍为防止事故而应掌握的 3 个设计。

## 1. 用「事前预估」而非「事后统计」来阻止预算

实现预算上限时，常见做法是「执行一步后累加费用，在下一轮循环开头判断是否超过上限」的事后统计方式。

但这种方式有弱点。例如预算上限为 30.00 日元，每步花费 15.75 日元的处理。第 1 次结束时是 15.75 日元所以继续，到第 2 次结束时变成 31.50 日元才终于停止。每步消耗大量 token 的处理，越会大幅越过上限之后才停止。

看起来可能不起眼，但我认为这种「通过事前预估来阻断」在预算管理中相当有效。在开始下一步之前计算「当前累计费用 ＋ 下一步的预估费用」，如果超过上限，就**不开始该步本身而停止**。

这里有点容易犹豫，但预估金额的计算使用过去步骤的最大成本（仅首次使用保守的固定值）比较容易处理。

执行时间也可以使用同样的思路。如果剩余时间低于「安全完成一步所需的最小执行时间」，就在中途启动子进程再强制结束之前，由循环侧干净地停止。

### 费用的计算与 token 上限并用

实际运用中，对 LLM 的 API 响应中包含的使用量（输入、输出 token 数）乘以单价和汇率来计算费用。以 CLI 包装器形式运行时，读取 CLI 输出的使用量日志，或者从提供方的管理画面或 API 获取使用量从外部核对。

同时，不仅设置费用的日元上限，也设置**累计 token 数上限**。因为即使提供方单价调整或汇率变动，token 数上限也不会受影响。

另外，代码侧的检查不是最后的防线。一步中途费用膨胀的部分从步骤间的代码看不到，所以请务必与 API 提供方侧的月额、日额上限，以及按用途分密钥的预算上限组合使用。

## 2. 一起停止所有进程的「通用 STOP 文件」

夜间有多个智能体和定期任务运行时，注意到异常行为的人一定会遇到想要「现在立刻全部停止」的场景。那时逐个查进程 ID 再 `kill` 是来不及的。着急的时候更是如此。

因此，准备一个系统内所有进程共同参照的单一停止开关（例如项目根目录的 `run/STOP` 文件）。父运行器、并行工作器、定时执行任务全部都在各步开始前确认该文件是否存在，如果存在就立即中止新处理。

| 停止手段 | 适用范围 | 即时性 | 运用上的注意事项 |
| --- | --- | --- | --- |
| 通用 STOP 文件（`run/STOP`） | 所有工作器、所有定期任务 | 下次检查时（1 步以内） | 人放置的不会自动删除 |
| 单个进程超时 | 正在执行的 1 步 | 设定秒数经过时强制结束 | 设置得短一些以加快停止响应 |
| 预算、尝试次数上限 | 目标任务执行循环 | 步骤开始前的事前判定阻断 | 考虑下一步的预估金额 |

这个运用中重要的是「区分是谁放置的停止标记」。在文件内容中记录创建者和理由，例如 `{"owner": "human", "reason": "仕様変更のため停止"}`。

坦白说，起初容易觉得「自己放的停止标记不可能被自动处理删掉」。但当维护用的自动停止和紧急停止开始使用同一个文件后，这种区分就起作用了。设计上把自动处理可以删除的限定为 `owner` 为 `"automation"` 的，人放置的或格式无法读取的绝对不自动删除。

## 3. 不以异常崩溃，而是转入「安全等待（PAUSED）」

检测到达到上限或连续错误时，仅抛出异常让进程崩溃是不够的。因为可能被留在不完整状态，或者上层监控脚本、cron 判断「异常退出所以要重启」而重复同样的失控。自动重启平时是很好的机制，但唯独失控时会适得其反。

检测到异常后，转入直到人介入才恢复的安全等待状态（`PAUSED`）。迁移步骤可以整理为以下 5 个阶段。

1. **中止新步骤**：立即退出循环，不进行新的 API 调用或命令执行。
2. **根据需要放置 STOP 文件**：对于认证错误或权限违规等波及整个系统的异常，创建 `run/STOP` 并停止其他进程。
3. **保存执行状态快照**：把步骤编号、累计成本、停止理由、停止时刻持久化到状态文件。
4. **释放临时锁**：释放任务队列和分支的锁，恢复到人可以调查和恢复的状态。
5. **通知人**：简短汇总通知「为什么停止」「消耗的步骤和成本」「应确认的日志和恢复步骤」。

如果只是预算超限或连续错误，可以只把相应任务置为 `PAUSED`，其他任务继续。另一方面，检测到访问未允许路径等重大安全违规时，自动放置 `run/STOP` 来阻断全部。

## 4. 仅用 Python 标准库构建防护的实现例

从上述机制中抽出事前预估型预算、时间防护，JSON 格式 STOP 文件读取，以及向安全等待（`PAUSED`）的状态保存的代码示例。仅用 Python 3.11 以上标准库即可直接用 `python3` 进行动作确认（单价 `TokenPrice` 的数字是假设的）。

```
from dataclasses import dataclass
from datetime import datetime, timezone
from decimal import Decimal
import json
from pathlib import Path
import tempfile
import time


@dataclass(frozen=True)
class TokenPrice:
    """1Mトークンあたりの単価（円）。提供元の料金表に合わせて設定する。"""
    input_yen_per_mtok: Decimal
    output_yen_per_mtok: Decimal


@dataclass(frozen=True)
class StepUsage:
    input_tokens: int
    output_tokens: int


def usage_to_cost_yen(usage: StepUsage, price: TokenPrice) -> Decimal:
    cost = (
        Decimal(usage.input_tokens) * price.input_yen_per_mtok
        + Decimal(usage.output_tokens) * price.output_yen_per_mtok
    ) / Decimal(1_000_000)
    return cost.quantize(Decimal("0.01"))


@dataclass(frozen=True)
class RunBudget:
    max_steps: int = 20
    max_seconds: int = 1800
    max_cost_yen: Decimal = Decimal("500.00")
    max_total_tokens: int = 400_000
    min_step_seconds: float = 2.0
    price: TokenPrice = TokenPrice(Decimal("450"), Decimal("2250"))


def read_stop(stop_file: Path) -> dict | None:
    if not stop_file.exists():
        return None
    text = stop_file.read_text(encoding="utf-8").strip()
    try:
        data = json.loads(text)
        owner = str(data["owner"])
        reason = str(data.get("reason", "")) or "理由未記載"
    except (ValueError, KeyError, TypeError):
        owner, reason = "unknown", text or "理由未記載のSTOPファイル"
    return {"owner": owner, "reason": reason}


def clear_stop_if_automatic(stop_file: Path) -> bool:
    stop = read_stop(stop_file)
    if stop is None or stop["owner"] != "automation":
        return False
    stop_file.unlink()
    return True


def check_pre_step_guards(
    *,
    stop_file: Path,
    start_time: float,
    step: int,
    cost_yen: Decimal,
    total_tokens: int,
    estimated_next_cost: Decimal,
    budget: RunBudget,
) -> str | None:
    stop = read_stop(stop_file)
    if stop is not None:
        return f"停止スイッチ検知: {stop['reason']} (owner={stop['owner']})"
    if step >= budget.max_steps:
        return f"最大ステップ数({budget.max_steps})に到達"
    if total_tokens >= budget.max_total_tokens:
        return f"トークン上限({budget.max_total_tokens})に到達"
    remaining_sec = budget.max_seconds - (time.monotonic() - start_time)
    if remaining_sec < budget.min_step_seconds:
        return f"残り時間不足({remaining_sec:.1f}秒)"
    if cost_yen + estimated_next_cost > budget.max_cost_yen:
        return f"予算超過の見込み(現在 {cost_yen}円 + 見積 {estimated_next_cost}円 > {budget.max_cost_yen}円)"
    return None


def save_paused_state(state_file: Path, reason: str, step: int, cost_yen: Decimal) -> dict:
    snapshot = {
        "state": "paused",
        "reason": reason,
        "stopped_at_step": step,
        "cost_yen": str(cost_yen),
        "paused_at": datetime.now(timezone.utc).isoformat(),
    }
    state_file.parent.mkdir(parents=True, exist_ok=True)
    state_file.write_text(json.dumps(snapshot, ensure_ascii=False, indent=2), encoding="utf-8")
    return snapshot


if __name__ == "__main__":
    with tempfile.TemporaryDirectory() as tmp:
        root = Path(tmp)
        budget = RunBudget(max_steps=5, max_seconds=30, max_cost_yen=Decimal("30.00"))
        one_step = StepUsage(input_tokens=18_000, output_tokens=3_400)
        step_cost = usage_to_cost_yen(one_step, budget.price)  # 仮の単価で 15.75円

        # 1ステップ終了後、次の開始前に 15.75 + 15.75 > 30.00 を検知して止まる
        reason = check_pre_step_guards(
            stop_file=root / "run/STOP",
            start_time=time.monotonic(),
            step=1,
            cost_yen=step_cost,
            total_tokens=21_400,
            estimated_next_cost=step_cost,
            budget=budget,
        )
        print("事前遮断:", save_paused_state(root / "state.json", reason, 1, step_cost))

        # 人間が置いたSTOPファイルは自動解除されない
        stop_path = root / "run/STOP"
        stop_path.parent.mkdir(parents=True, exist_ok=True)
        stop_path.write_text(json.dumps({"owner": "human", "reason": "緊急停止"}), encoding="utf-8")
        print("人間STOPの自動解除:", clear_stop_if_automatic(stop_path))
```

这个例子中，1 步消耗 15.75 日元时，在进入下一步之前判定 `15.75 + 15.75 > 30.00` 并保存 `paused` 状态。实际费用保持在预算上限（30.00 日元）以内停下。

## 常见失败与对策

实现停止条件时容易陷入的失败举出 3 个。

1. **只用事后统计停止，最后一发大幅超出预算**  
   一次请求发送大量上下文时，事后判定会大幅越过上限。请采用先加上下一步预估金额再进行开始判定的方式。
2. **放置了 STOP 文件，但执行中的子进程停不下来**  
   如果测试或构建命令超时设为无限制或极端长的值，即使放置 STOP 文件，循环也要等该命令结束才能到达下次检查。子进程调用务必设置较短超时，确保响应性。
3. **停止后任务调度器自动重启**  
   异常停止时只返回退出码的话，OS 的服务管理功能或 cron 会重新执行，重复同样的错误和计费。务必把 `paused` 持久化到状态文件，并在启动脚本开头加入「如果存在 `paused` 或 `run/STOP` 则什么也不做」的检查。

## 总结

要让夜间自主执行安心运行，有效的不是提示词注意事项，而是步骤开始前的「事前预估防护」、所有进程通用的「STOP 文件」，以及异常时「转入安全等待（PAUSED）」。请先从在手头的执行循环中加上预算事前检查和 `run/STOP` 确认这一项开始。

## 更详细的内容

本书《即使夜间放置 AI 智能体也不出事故：权限、批准与停止条件的设计》除了本文涉及的预算上限、强制停止完整版代码之外，还配有可运行的 Python 代码，讲解权限最小化、审批门、提示词注入对策，乃至由其他公司 AI 进行交叉审查。前言和第 1 章可免费阅读。  

<https://zenn.dev/doi_doi/books/e6d99c7d34056e>

<https://zenn.dev/doi_doi/books/e6d99c7d34056e>
