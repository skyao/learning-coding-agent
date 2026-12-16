来源：https://zenn.dev/doi_doi/articles/9f51eb0ce577af
取文：2026-12-16，Zenn 文章 API（body_html 转 Markdown）

朝起きて確認したら、テストが通らないまま同じエラーを何百回もリトライして、APIの請求額だけが跳ね上がっていた。Claude CodeやCodexで自律ループや夜間バッチを試すとき、誰もが一度は警戒する場面です。

「プロンプトに『勝手なことをするな』『同じ失敗を繰り返すな』と書いておけば大丈夫」と思われがちですが、ツール実行のループや迷走が始まると、自然言語の指示だけでは止まりません。モデルが指示を無視するというより、試行錯誤の文脈に押し流されてしまうからです。

夜間の自律実行を安全に止めるには、プロンプトの工夫ではなく、実行ループの外側に「物理的に止まる仕組み」を置く必要があります。本記事では、事故を防ぐために押さえておきたい3つの設計を、Python標準ライブラリだけの短いコード例とあわせて紹介します。

## 1. 「事後集計」ではなく「事前見積もり」で予算を止める

予算上限を実装するとき、よく採られるのが「1ステップ実行した後に費用を加算し、次のループ冒頭で上限を超えたか判定する」という事後集計方式です。

しかし、この方式には弱点があります。たとえば予算上限が30.00円で、1ステップあたり15.75円かかる処理を考えてみてください。1回目の終了時点では15.75円なので継続し、2回目の終了時点で31.50円になってようやく止まります。1ステップで大量のトークンを消費する処理ほど、上限を大きく突き抜けてから停止することになります。

地味に見えるかもしれませんが、私はこの「事前見積もりによる遮断」が予算管理ではかなり効くと考えています。次のステップを開始する前に「現在の累計費用 ＋ 次ステップの見積もり費用」を計算し、それが上限を超える場合は**そのステップ自体を開始せずに止める**ようにします。

ここは少し迷うところですが、見積もり額の計算は、過去ステップの最大コスト（初回のみ保守的な固定値）を使うのが扱いやすいです。

実行時間についても同じ考え方が使えます。残り時間が「1ステップを安全に終えるための最小実行時間」を下回っているなら、中途半端にサブプロセスを起動して強制終了させる前に、ループ側からクリーンに停止させます。

### 費用の計算とトークン上限の併用

実際の運用では、LLMのAPI応答に含まれる使用量（入力・出力トークン数）に単価と為替レートを掛けて費用を算出します。CLIラッパー形態で動かす場合は、CLIが出力する使用量ログを読み取るか、提供元の管理画面やAPIから取得した使用量を外から突き合わせます。

あわせて、費用の円上限だけでなく**累計トークン数の上限**も設定しておきます。提供元の単価改定や為替レートの変動が起きても、トークン数の上限は影響を受けないからです。

なお、コード側のチェックは最後の防衛線ではありません。1ステップの途中で費用が膨らむ分はステップ間のコードからは見えないため、必ずAPI提供元側の月額・日額上限や、用途別キーの予算上限と組み合わせて使ってください。

## 2. 全プロセスをまとめて止める「共通STOPファイル」

夜間に複数のエージェントや定期ジョブが動いているとき、予期せぬ挙動に気づいた人間が「今すぐ全部止めたい」と考える場面は必ず訪れます。そのとき、プロセスIDを1つずつ調べて `kill` していては間に合いません。焦っている場面ならなおさらです。

そこで、システム内のすべてのプロセスが共通して参照する単一の停止スイッチ（たとえばプロジェクトルートの `run/STOP` ファイル）を用意します。親のランナー、並列ワーカー、定期実行ジョブのすべてが、各ステップの開始前にこのファイルの有無を確認し、存在すれば新規処理を即座に打ち切ります。

| 停止手段 | 適用範囲 | 即時性 | 運用上の注意点 |
| --- | --- | --- | --- |
| 共通STOPファイル（`run/STOP`） | 全ワーカー・全定期ジョブ | 次のチェック時（1ステップ以内） | 人間が置いたものは自動で消さない |
| プロセス単体のタイムアウト | 実行中の1ステップ | 設定秒数の経過時に強制終了 | 短めに設定して停止反応を早める |
| 予算・試行回数の上限 | 対象タスクの実行ループ | ステップ開始前の事前判定で遮断 | 次ステップの見積もり額を加味する |

この運用で大切なのが、「誰が置いた停止印かを区別すること」です。ファイルの中身に `{"owner": "human", "reason": "仕様変更のため停止"}` のように作成者と理由を記録しておきます。

正直に言うと、最初のうちは「自分が置いた停止印を自動処理が消すわけがない」と思いがちです。ただ、メンテナンス用の自動停止と緊急停止が同じファイルを使うようになると、この区別が効いてきます。自動処理が消してよいのは `owner` が `"automation"` のものだけに限定し、人間が置いたものや形式が読めないものは絶対に自動で消さない設計にします。

## 3. 例外で落とさず「安全待機（PAUSED）」へ移行する

上限到達や連続エラーを検知したとき、単に例外を投げてプロセスを落とすだけでは不十分です。不完全な状態のまま放置されたり、上位の監視スクリプトやcronが「異常終了したから再起動しよう」と判断して同じ暴走を繰り返したりする危険があるからです。自動再起動は普段はありがたい仕組みですが、暴走時だけは裏目に出ます。

異常を検知したら、人間が介入するまで再開しない安全な待機状態（`PAUSED`）へ移行させます。移行手順は次の5段階に整理できます。

1. **新規ステップの打ち切り**: ループを即座に抜け、新しいAPI呼び出しやコマンド実行を行わない。
2. **必要に応じたSTOPファイルの設置**: 認証エラーや権限違反などシステム全体に波及する異常の場合は、`run/STOP` を作成して他プロセスも止める。
3. **実行状態のスナップショット保存**: ステップ番号、累計コスト、停止理由、停止時刻を状態ファイルに永続化する。
4. **一時ロックの解放**: タスクキューやブランチのロックを解放し、人間が調査・復旧できる状態に戻す。
5. **人間への通知**: 「なぜ止まったか」「消費したステップとコスト」「確認すべきログと復旧手順」を短くまとめて通知する。

単なる予算超過や連続エラーであれば、該当タスクだけを `PAUSED` にして他のタスクは継続できます。一方で、許可外パスへのアクセスなど重大な安全違反を検知した場合は、自動で `run/STOP` を置いて全体を遮断します。

## 4. Python標準ライブラリだけで組むガードの実装例

ここまでの仕組みから、事前見積もり型の予算・時間ガード、JSON形式のSTOPファイル読み取り、安全待機（`PAUSED`）への状態保存を切り出したコード例を示します。Python 3.11以上の標準ライブラリだけでそのまま `python3` で動作確認できます（単価 `TokenPrice` の数字は仮のものです）。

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

この例では、1ステップで15.75円を消費した時点で、次のステップに進む前に `15.75 + 15.75 > 30.00` と判定して `paused` 状態を保存します。実費を予算上限（30.00円）の内側に抑えたまま止まる挙動になります。

## よくある失敗と対策

停止条件を実装するときに陥りやすい失敗を3つ挙げます。

1. **事後集計だけで止めて、最後の1発で予算を大きく超える**  
   1回のリクエストで大きなコンテキストを投げる場合、事後判定では上限を大きく突き抜けます。次ステップの見積もり額を足してから開始判定する方式にしてください。
2. **STOPファイルを置いたのに、実行中のサブプロセスが止まらない**  
   テストやビルドコマンドのタイムアウトを無制限や極端に長い値にしていると、STOPファイルを置いてもそのコマンドが終わるまでループが次のチェックに到達しません。サブプロセス呼び出しには必ず短めのタイムアウトを設け、応答性を確保してください。
3. **停止後にジョブスケジューラが自動で再起動してしまう**  
   異常停止時に終了コードだけを返すと、OSのサービス管理機能やcronが再実行し、同じエラーと課金を繰り返すことがあります。必ず状態ファイルに `paused` を永続化し、起動スクリプトの冒頭で「`paused` または `run/STOP` が存在する場合は何もしない」チェックを入れてください。

## まとめ

夜間の自律実行を安心して回すために効くのは、プロンプトの注意書きではなく、ステップ開始前の「事前見積もりガード」、全プロセス共通の「STOPファイル」、そして異常時の「安全待機（PAUSED）への移行」です。まずは手元の実行ループに、予算の事前チェックと `run/STOP` の確認を1つ足すところから始めてみてください。

## もっと詳しく

本書『AIエージェントを夜間放置しても事故らせない：権限・承認・停止条件の設計』では、この記事で扱った予算上限・強制停止の完全版コードに加え、権限の最小化、承認ゲート、プロンプトインジェクション対策、別会社AIによるクロスレビューまでを動くPythonコード付きで解説しています。はじめにと第1章は無料で読めます。  


<https://zenn.dev/doi_doi/books/e6d99c7d34056e>

<https://zenn.dev/doi_doi/books/e6d99c7d34056e>
