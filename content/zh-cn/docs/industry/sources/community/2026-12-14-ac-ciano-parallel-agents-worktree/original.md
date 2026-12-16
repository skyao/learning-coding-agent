来源：https://zenn.dev/ac_ciano/articles/parallel-coding-agents-git-worktree
取文：2026-12-16，Zenn 文章 API（body_html 转 Markdown）

> 筆者は日本語を母語としていないため、翻訳と生成 AI の助けを借りて書いています。記事中のコマンドと挙動は Ordewell 0.17.1 時点のものです。読みにくいところがあればコメントで教えてください。

Claude Code をターミナルで1つ動かしているうちは快適です。困るのは、別のターミナルで Codex も動かし始めたときです。同じ作業ディレクトリで2つのエージェントが同じファイルを書き換え、片方の書きかけのリファクタリングがもう片方のテストを壊します。最後に残るのは、どれが誰の変更なのか、そもそも終わっているのかも分からない diff です。

私はこの問題を扱うために Ordewell という OSS（Apache-2.0）を開発しています。この記事では、1つのリポジトリで複数のエージェントを並列に動かすときに必要だと分かったことを、素の git でできるところから順にまとめます。Ordewell は「自分ならこう実装した」という一例として出てきます。

## 1. 作業場所を分ける：タスクごとに worktree とブランチを用意する

いちばん効くのは、エージェントごとに作業ツリーを分けることです。git worktree を使うと、リポジトリは1つのまま、ブランチごとに別のディレクトリを持てます。

```
git worktree add -b task/api ../myapp-api main
git worktree add -b task/docs ../myapp-docs main

# それぞれのディレクトリでエージェントを起動する
cd ../myapp-api && claude
cd ../myapp-docs && codex

# 片付け
git worktree list
git worktree remove ../myapp-api
```

これでファイルの上書きは起きなくなります。ただ、実際に回してみると、いくつか引っかかるところがあります。

まず、新しい worktree には `node_modules` も `.env` もありません。どちらも git の管理外だからです。毎回インストールし直すか、何らかの方法で共有する必要があります。Ordewell では、元のチェックアウトにある `node_modules`、`.env` ファイル、エージェントの設定ファイルを各 worktree にリンクしています。それでは足りないプロジェクトでは、設定の `worktreeSetupCommand` に、リンクの代わりに実行するコマンドを書けます。

次に、worktree が分けるのはファイルだけです。同じデータベース、同じポート、同じグローバルなキャッシュを使うタスクは、ディレクトリが別でもぶつかります。エージェント自体も自分のユーザー権限で動くので、worktree の外にも手が届きます。worktree はサンドボックスではありません。

## 2. 先に計画を立てる：実行前にレビューできるタスクグラフ

作業場所を分けても、「何を同時に走らせてよいか」は別の問題として残ります。たとえば「API エンドポイントを追加する」と「そのエンドポイントのドキュメントを書く」を同時に始めると、ドキュメント側はまだ存在しないコードについて書くことになります。

そこで、目標をいきなりエージェントに渡すのではなく、まず依存関係つきのタスクの一覧（タスクグラフ）にして、人が読んでから実行する、という順番にしました。計画の段階なら、まずいタスク分割や余計なタスクを、エージェントが何かを書き込む前に直せます。

Ordewell では、目標を1つ入力すると、プランナーがリポジトリを読み、曖昧な点を質問してから計画を書きます。プランナーは読むだけで、ワークスペースへの書き込みは拒否されます。変更はすべて計画の中のタスクが行います。実行前に、各タスクのプロンプト、依存関係、エージェント、モデル、effort、モードを書き換えられます。

![Ordewell のターミナル版。左でプランナーがリポジトリを読んで質問し、右に依存関係つきの計画が表示されている](images/img-01-0c0336.png)  
*ターミナル版の画面例。左がプランナーとの会話、右が計画です。プランナーが `npm install ioredis` を実行しようとして拒否されているのが見えます。*

補足すると、計画を立てる段階でもプランナーはモデルを使います。また、読み取り専用の調査タスクは、計画を実行する前に動き始めることがあります。「計画を承認するまで何も起きない」わけではありません。

## 3. 独立したタスクは並列に、依存するタスクは順番に

グラフがあれば、スケジューリング自体は単純です。依存のないタスクは同時に始め、依存のあるタスクは、前提のタスクの結果がそろってから始めます。

大事なのは「前提のタスクの結果」が何を指すかです。Ordewell では、合格したタスクの作業をコミットし、実行（run）ごとに1本ある統合ブランチにマージします。後続のタスクは、前提のタスクの作業がこの統合ブランチに入ってから、その上で始まります。推測ではなく、実際に入ったコードの上に積むためです。

タスクごとに別のエージェントを割り当てることもできます。実装は Claude Code、テストは Codex、ドキュメントは OpenCode、というように1つの計画の中で混ぜられます（現時点で Claude Code、Codex、OpenCode、GitHub Copilot CLI、Gemini CLI などの14種類）。サインイン済みのエージェントであれば、別に API キーを用意する必要はありません。

![Ordewell デスクトップ版の計画グラフ。ステージ1で3つのタスクが Claude Code、Codex、GitHub Copilot CLI で同時に動き、ステージ2のテスト実行スクリプトとステージ3の修正・レビューのタスクが待っている](images/img-02-d93b85.webp)  
*デスクトップ版の計画グラフ。デモ用のプロジェクトで、エージェントの動きはスクリプトで再現しています。#4 のテストと #5 の修正は、最大3ラウンドのループです。*

## 4. プロセスが終了したことは「完了」の証拠にならない

並列で動かすと、各タスクが本当に終わったかを一つずつ確かめるのが大変になります。素朴には「エージェントのプロセスが正常終了したら完了」と扱いたくなりますが、これは当てになりません。エージェントの CLI は、作業を途中で投げ出しても、質問を残したまま止まっても、プロセスとしては普通に終了することがあるからです。

いま Ordewell が使っている判定は次のとおりです。

- エージェントのタスクは、Ordewell が MCP で渡すツール `task_complete` を呼び、`done` と作業内容を報告したときだけ合格になります。`blocked` や `failed` を報告することもできます。
- 報告しないままターンを終えたタスクは合格になりません。報告を促すメッセージを1回だけ送り、それでも報告がなければ人の判断を待ちます。
- スクリプトのタスクは、コマンドが終了コード 0 で終わったときに合格です。
- 別のモデルに採点させることはしません。

「テストが通るまで直す」という作業には、チェックと修正を組にしたループを使います。チェックが失敗すると修正タスクが動き、その結果が統合ブランチに入ってから、もう一度チェックします。チェックが通るか、ラウンドの上限（既定で3、最大10）に達するまで繰り返します。

ただし、`task_complete` の報告は「エージェントがそう申告した」という記録であって、コードが正しいことの証明ではありません。だからこそ、テストのような機械的なチェックを計画に入れること、そして最後に人が diff を読むことを前提にしています。

## 5. マージ：自分のブランチに入れるのは最後に、自分の手で

統合ブランチに入った作業は、デフォルトでは、チェックアウト中のブランチに勝手にマージされません。diff を読んでから、マージするか捨てるかを決めます。CLI では次のようになります。

```
ordewell merge review   # この実行の diff を見る
ordewell merge          # チェックアウト中のブランチにマージする
ordewell merge discard  # この実行を捨てる
```

並列のブランチ同士でコンフリクトが起きた場合は、まずそのタスク自身に修復させます。残しておいた worktree で同じエージェントをもう一度動かし、最新の統合ブランチを取り込ませます（既定で2回まで）。コンフリクトマーカーが残っていないこと、元の作業が本当に含まれていることなどを確認できたときだけ、修復として認めます。それでもだめなら、コンフリクトしたファイル名を示して人を待ちます。手元の作業ツリーには手を付けません。

自動実行や自動マージは、オプトインで有効にできます。ただ、最初は手動のままにして、どこで止まるかを見ておくのがおすすめです。

## 小さな例：`ordewell demo` の出力

ここまでの流れを、実際の出力で見てみます。`ordewell demo` は、エージェントの代わりにスクリプトで動く代役を使い、それ以外（計画エンジン、スケジューラー、git worktree、ループ）は本物で動かすデモです。使い捨てのリポジトリに `slugify()` を追加します。以下は出力の抜粋です（英語のままです）。

```
Goal  Add a slugify() helper to tinyslug, with tests and docs
  #1 Write slugify()            scripted runner Ada  starts at once
  #2 Write its tests            scripted runner Bo   starts at once
  #3 Document it in the README  scripted runner Cy   starts at once
  #4 Check: run the tests       scripted runner Dee  after #1 #2 · repeats with #5 until it passes, up to 3 rounds
  #5 Fix what the check found   scripted runner Ada  after #4
  #6 Add a changelog entry      scripted runner Cy   after #3 #4
00:12  ▶ #1 Write slugify()  scripted runner Ada · worktree on ordewell/e7e1d7c2/1-write-slugify
00:12  ▶ #2 Write its tests  scripted runner Bo · worktree on ordewell/e7e1d7c2/2-write-its-tests
00:13  ▶ #3 Document it in the README  scripted runner Cy · worktree on ordewell/e7e1d7c2/3-document-it-in-the-readme
...
00:25  ✗ #4 Check: run the tests round 1 of 3 failed: slugify("Hello,  World!") gives "hello---world-", not "hello-world"
00:25  ▶ #5 Fix what the check found  scripted runner Ada · worktree on ordewell/e7e1d7c2/5-fix-what-the-check-found
00:33  ✓ #5 Fix what the check found done  verdict from its task_complete report · landed on ordewell/e7e1d7c2/integration
00:37  ✓ #4 Check: run the tests round 2 of 3 passed  verdict from its task_complete report
...
00:41  ordewell › Merged ordewell/e7e1d7c2/integration into your checked-out branch.
```

#1 から #3 は、それぞれ自分の worktree とブランチで同時に始まります。#6 は、実行前に人が計画を編集して足したタスクです（この操作もデモの台本の一部です）。#4 のチェックは #1 と #2 が統合ブランチに入ってから動き、1ラウンド目で失敗します。そこで #5 の修正が入り、2ラウンド目で通ります。最後に統合ブランチをチェックアウト中のブランチにマージします。

## 限界

ここまで書いたことの裏返しですが、まとめておきます。

- プランナーも LLM なので、まずい計画を書くことがあります。計画を実行前に編集できるようにしているのはそのためです。
- worktree が分けるのはファイルだけで、データベースやポートは分けません。エージェントは自分の権限で動きます。
- 並列のブランチ同士のコンフリクトは、修復を試みても止まることがあります。
- 並列に動かすぶん、エージェントの利用上限にも早く達します。上限に達したタスクは一時停止し、あとで再開するか、別のエージェントに回せます。
- Ordewell は 1.0 より前なので、マイナーリリースで破壊的変更が入ることがあります。

## 試すには

エージェントもサインインも要らないデモは、Node.js と git（2.38 以上）があれば動きます。

```
npx ordewell demo
```

使い捨てのリポジトリの中で動き、そのリポジトリは最後に削除されます。パイプ経由や CI ではなく、ターミナルで直接実行してください。

自分のプロジェクトで使うには、サインイン済みのコーディングエージェント（Claude Code や Codex など）か、プロバイダーの API キーが必要です。

```
# macOS / Linux（単体のバイナリで、Node.js は不要）
curl -fsSL https://ordewell.ai/install.sh | sh

# Windows は npm で（Node.js 20.3 以上）
npm install -g ordewell
```

インストールしたら、プロジェクトのディレクトリで `ordewell` を実行するとターミナル版が開きます。

- リポジトリ：<https://github.com/ordewell/ordewell>
- ドキュメント（英語）：<https://ordewell.ai/docs>

素の git worktree とシェルスクリプトで同じようなことをしている方も多いと思います。そのやり方との違いや、ここはおかしいのではという点があれば、コメントで教えてください。
