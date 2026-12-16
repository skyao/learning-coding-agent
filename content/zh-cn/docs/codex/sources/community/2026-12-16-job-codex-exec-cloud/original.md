来源：https://zenn.dev/job/articles/codex-exec-cloud
取文：2026-12-16，Zenn 文章 API（body_html 转 Markdown）

## はじめに

2026年12月9日の Codex CLI 0.175.0 で、**スクリプトから Codex をクラウドで動かす `codex exec --cloud`** が入りました。

> Run Cloud tasks from scripts with `codex exec --cloud`, resume existing Cloud threads, and stream results as JSON.  
> ([Codex changelog](https://developers.openai.com/codex/changelog/) 0.175.0)

これまで `codex exec` は、自分の PC の中で動くものでした。`--cloud` をつけると、**OpenAI 側のクラウドの作業環境**でコマンドを実行してくれます。

この記事では、Windows の PC から実際に3回動かして、わかったことをまとめます。

- 試した環境: Windows 11 / Codex CLI 0.178.0 / ChatGPT Plus でログイン
- (記事の下書きには AI を使っています)

## 先に結論

![codex exec --cloud で何が起きたかの図解](images/img-01-9ac732.png)  
*図解は Codex の画像生成で作りました*

| 試したこと | 結果 | かかった時間 |
| --- | --- | --- |
| クラウドの環境を調べさせる | Linux / Python 3.12 / CPU 3個 | 約37秒 |
| 手元の Python スクリプト2本を渡して実行させる | PC と**まったく同じ結果**が出た | 約2分16秒 |
| 同じ会話を続きから再開する | 前回作ったファイルが**残っていた** | 約18秒 |

GitHub のリポジトリをつながなくても動きました。

## 準備: 0.175.0 以降に上げる

```
npm install -g @openai/codex@latest
codex --version   # codex-cli 0.178.0
```

注意点が1つあります。0.175.0 で、**前からあった `codex cloud` と `codex apply` は削除**されています。

> Removed the legacy `codex cloud` and `codex apply` commands. Use `codex exec --cloud` for non-interactive Cloud runs.

古い記事を見て `codex cloud` を打っても動かないので、`codex exec --cloud` を使います。

## 試した1: クラウドの中を調べさせる

```
$null | codex exec --cloud --json --skip-git-repo-check "日本語で答えて。このクラウド環境で python3 -c 'import platform,sys;print(platform.platform(), sys.version)' と nproc を実行し、結果をそのまま教えて。"
```

返ってきた答え(JSON の最後のメッセージ):

```
Linux-6.18.64-x86_64-with-glibc2.41 3.12.14 (main, Aug 25 2026, 14:00:49) [Clang 22.1.3 ]
3
```

Windows の PC から打っても、動くのは **Linux のクラウド環境**です。

> PowerShell では先頭に `$null |` をつけています。つけないと、Codex が入力の続きを待って止まることがあります。つけても `Reading additional input from stdin` という表示が出ますが、そのまま進みます。

## 試した2: 手元のスクリプトを渡して、クラウドで動かす

ここが本題です。

手元に、売上 CSV を整えて Excel にまとめる Python スクリプトが2本あります(見本データを作る `make_sample.py` と、集計する `report.py`)。  
これを **PC に pandas を入れずに**、クラウドで動作確認できるか試しました。

ファイルは、**標準入力(stdin)で一緒に渡せます**。`codex exec` は、プロンプトと stdin の両方があると、stdin を `<stdin>` ブロックとして依頼文に追加してくれます。

```
$src = "=== make_sample.py ===`n" + (Get-Content -Raw make_sample.py) +
       "`n=== report.py ===`n" + (Get-Content -Raw report.py)

$src | codex exec --cloud --json --skip-git-repo-check "日本語で答えて。stdin の2つのPythonファイルを作業用フォルダに保存し、pandas と openpyxl を入れて、make_sample.py → report.py の順に実行して。report.py の出力をそのまま貼り、できた xlsx のシート名一覧を確かめて教えて。コードは直さないで。"
```

返ってきた答え:

```
読み込み 6 ファイル / 302 行
集計に使った行 281 / 要確認 21(理由: {'重複の疑い(同じ内容の行)': 9, '空行': 6, '金額が空': 6})
売上合計 1,492,500 円 → /workspace/output/売上レポート.xlsx
```

```
['月別', '商品別', '担当別', '明細', '要確認']
```

**Windows の PC で動かしたときと、1円もずれずに同じ結果**でした。  
pandas と openpyxl は、クラウド環境に最初から入っていたそうです。

「自分の PC では動くけど、別の環境でも動く?」の確認を、**環境を作らずに頼める**のが便利だと感じました。

## 試した3: 続きから再開する

`codex exec --json` の最初の行に、会話の ID が出ます。

```
{"type":"thread.started","thread_id":"6b222b4d-...."}
```

この ID を `codex exec resume --cloud` に渡すと、同じクラウドの会話を続けられます。

```
$null | codex exec resume --cloud --json --skip-git-repo-check <thread_id> "さっきの /workspace はまだ残っている？ ls /workspace/output の結果と、売上レポート.xlsx の「月別」シートの中身を表で見せて。"
```

```
はい、/workspace はまだ残っています。

| 月 | 本店 | 駅前店 | 合計 | 前月比 |
|---|---:|---:|---:|---:|
| 2026-10 | 247,400 | 277,000 | 524,400 | |
| 2026-11 | 246,600 | 207,900 | 454,500 | -13.3% |
| 2026-12 | 257,900 | 255,700 | 513,600 | +13.0% |
```

前回作ったファイルが残っていて、**作り直さずに読み取って**くれました。18秒で返ってきます。

## 気づいたこと

- **`--json` に、クラウドで実行したコマンドは出てこなかった**  
  ローカルの `codex exec --json` では、実行したコマンドも1件ずつ出ます。クラウドでは、出てきたのは Codex のメッセージだけでした。何を実行したかは、Codex の報告を読むしかありません。
- **トークン数が 0 と表示される**  
  最後の `turn.completed` の `usage` は、全部 0 でした。クラウドでの使用量は、ここでは見られないようです。
- **できたファイルの受け取り方は、まだ確かめていない**  
  答えの中に `sandbox:/workspace/output/売上レポート.xlsx` というリンクが出ましたが、CLI から PC にダウンロードする方法は見つけられていません。
- **送る中身に注意**  
  stdin で渡したファイルは、クラウドに送られます。業務データや秘密の情報が入ったファイルは渡さないようにしています。今回は架空のデータだけです。

## まとめ

- `codex exec --cloud` で、**スクリプトから Codex をクラウドで動かせる**(0.175.0 以降)
- 古い `codex cloud` / `codex apply` はもう使えない
- 手元のファイルは **stdin で渡せる**。リポジトリをつながなくても動いた
- `codex exec resume --cloud <thread_id>` で続きから再開でき、作業フォルダも残っている
- 「別の環境でも動くか」の確認に、環境を作らずに使えるのが一番うれしかった

前回の記事では、Claude Code から Codex に作業を頼む方法を書きました。  


<https://zenn.dev/job/articles/claude-codex-handoff>

<https://zenn.dev/job/articles/claude-codex-handoff>  
次は、Claude Code から `codex exec --cloud` を呼んで、**PC の外で**確認させる形を試してみたいです。
