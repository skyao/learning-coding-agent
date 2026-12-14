来源：https://dev.classmethod.jp/articles/20261209-cc-updates-v2-1-340/
取文：2026-12-14，直接下载网页，extract.py 抽取；删去头图、标签列表和作者信息行

Claude Code v2.1.340 の主要アップデート - accept edits モードの mv 確認と lockedEffortLevel 追加

Claude Code v2.1.340 の主要アップデートを解説。管理者がエフォートレベルを固定できる lockedEffortLevel の追加に加え、accept edits モードで mv のたびに確認が入る変更を claude -p で検証し、ヘッドレス実行に必要な Bash(mv \*) の許可ルールも紹介します。

クラウド事業統括本部の石川です。Claude Code の v2.1.340（2026-12-08 公開）がリリースされました。主な変更点に加えて、accept edits モードでの `mv` の扱いをヘッドレス実行で確かめた結果を紹介します。

前回のアップデート記事はこちらです。

<https://dev.classmethod.jp/articles/20261208-cc-updates-v2-1-339/>

## アップデートサマリー

v2.1.340 では 75 件の変更が入りました。CHANGELOG の書き出しで分けると、追加（Added）が 8 件、修正（Fixed）が 44 件、改善（Improved）が 9 件、変更（Changed）が 14 件です。

管理設定と Gateway への追加のほか、accept edits モードと auto モードで許可の扱いが変わりました。本記事では、CHANGELOG で breaking と明記された 1 件に、既存の設定や自動化の見直しが必要になりうる 4 件を加えた 5 件と、非推奨にあたる 1 件を「破壊的変更・非推奨」の節で扱います。VS Code 拡張機能、Claude Code on the web、Remote Control、Claude Tag 向けの項目も含まれます。

また、Claude Code 公式のXによると、Claude Managed Agents と Claude Tag が、ベータ版でWorkload Authorization Grants（WAG）に対応したことが発表されました。WAGの仕様は8月からIETFで議論されていましたが、それがClaudeの製品で使えるようになった点です。但し、Claude Tagは公開ベータ、Claude Managed Agentsは申請制のプライベートベータとなります。

<https://x.com/ClaudeDevs/status/2130359349377986909>

[みのるん](https://x.com/minorun365)さんがタイムリーに解説記事を書いていたので紹介します。

<https://qiita.com/minorun365/items/72cfc1c3c877ecf8c911>

## 注目のアップデート

### 新機能: 管理設定に lockedEffortLevel を追加

管理設定（managed settings）に `lockedEffortLevel` が追加され、管理者が組織のエフォートレベルを固定できるようになりました。プランの条件は書かれていないので、Team と Enterprise というプランではなく managed settings の配り方によって設定が適用されると考えられます。

組織全体を同じエフォートレベルで運用したい管理者にとっては、管理設定の 1 項目でそろえられるようになったと感じます。

### セキュリティ（破壊的変更）: accept edits モードで mv のたびに確認

accept edits モードで `mv` を実行するたびに確認するように変更されました。このモードのヘッドレス・バックグラウンド・スケジュール実行では、`Bash(mv *)` などの許可ルールが必要になります。挙動は「accept edits モードの mv 確認を試してみた」の節で確かめます。

対話で使う場合は `mv` のたびに確認に答えることになり、ヘッドレス実行では許可ルールがないと `mv` が実行されないため、影響が大きいのは自動化の利用者だと見ています。

### セキュリティ（破壊的変更）: auto モードが MCP サーバーのブラウザ操作をブロック

auto モードで、MCP サーバーからのブラウザ操作やシミュレーター操作（Playwright のクリックなど）を、安全チェックが問題を検出した場合は、ルールで許可されていてもブロックするように変更されました。

Playwright などの MCP サーバーを auto モードで使ってブラウザ操作を自動化している方は、許可ルールを書いていてもブロックされる場面がある点を把握しておくとよいと感じます。

### セキュリティ: Gateway に managed.require\_loaded\_settings を追加

Gateway に `managed.require_loaded_settings` が追加され、組織の設定を読み込んでいない Claude Code からのリクエストを拒否できるようになりました。あわせて、監査イベントにサインインと、各リクエストの IP アドレスと User-Agent が追加されています。

CHANGELOG の「Gateway」は、`managed.` で始まる設定名や `chatTabEnabled` が公式ドキュメントにある Claude apps gateway の設定（gateway.yaml）と一致することから、Claude apps gateway を指すと推測しています。公式ドキュメントによると、Claude apps gateway は Claude Code から Amazon Bedrock などへのリクエストを中継するセルフホスト型のゲートウェイで、SSO によるサインインやグループごとのモデル利用の制御を行います。

Gateway を運用している管理者にとっては、組織の設定を読み込んでいない Claude Code からの利用をゲートウェイ側で止めたい場合に使う設定だと感じます。

## アップデート内容

### 新機能

- 管理設定に `lockedEffortLevel` が追加され、管理者が組織のエフォートレベルを固定できるようになりました。
- Vertex AI を使い、Anthropic の Enterprise Admin Console で管理されている組織向けに、`/login` に Google サインインが追加されました。自分の gcloud 認証情報の代わりにこちらが使われます。
- 組織が設定したプラグインをインストールできないとき、および `claude -p` がトランスクリプトを保存できないときに警告が表示されるようになりました。
- [Claude Code on the web] 一部のクラウドセッションで、より多くのコマンドの出力を実行中にライブで追えるようになりました。
- [Claude Tag] Enterprise プランで、Claude が初めて Slack チャンネルに追加されたとき、または使われたときに、Compliance API に Slack ID 付きの記録が残るようになりました。

### セキュリティ・権限

- Gateway: `managed.require_loaded_settings` が追加され、組織の設定を読み込んでいない Claude Code からのリクエストを拒否できるようになりました。
- Gateway: 監査イベントにサインインと、各リクエストの IP アドレスと User-Agent が追加されました。
- Team または Enterprise のログインが期限切れになった場合、保存済みの Console サインインで続行せず、通常は停止するように変更されました。
- コンピューターが別のアカウントにサインインすると Remote Control が停止し、デスクトップアプリでは別のアカウントに属する以前のメッセージを含めずに開始するように変更されました。

### 改善・仕様変更

- 非常に大きなファイルへの小さな編集について、差分（diff）の速度が改善されました。
- macOS 15 以降で computer use がバックグラウンドで動作するように変更され、その間も Mac を使い続けられるようになりました。元に戻すには `/config` の「How Claude uses the apps you allow」を変更します。
- クラウドのスケジュールタスクで、Claude が Web ページを開く許可を求めた際に誰も応答しない場合、代わりにそのページを検索するようになりました。
- サードパーティのマーケットプレイスのプラグインで、マーケットプレイスの掲載情報に対する編集の多くが、新しいバージョンまたは再インストール時にのみ反映されるように変更されました。
- git テンプレートにあるアドレスの書き換え（`insteadOf`）を git が適用できない場合、プラグインのダウンロードが失敗するように変更されました。
- Claude の作業中に再開を依頼したワークフローも、Esc でキャンセルされるように変更されました。
- 「You should know」プラグインが、ノートを閉じた理由を尋ねる頻度が約 5 回に 1 回に変更されました。
- Windows: セッションごとのメモリ使用量が約 4 分の 1 削減され、Bedrock・Vertex・Foundry でのフックの起動が速くなりました。
- Self-hosted runner: オーケストレーターが終了時に、`--debug-dir` に書き込んだファイルを削除するように変更されました。
- [VS Code] 主に長いセッションでのメモリ使用量が改善され、非常に長いセッションを開いたときの短いフリーズが修正されました。
- [VS Code] macOS 14 以降で、拡張機能をインストールした後の Claude Code の初回起動が速くなりました。
- [VS Code] 新しい外観のスタート画面で、最近のセッションのうちどれが入力待ちかが表示されるようになりました。
- [Claude Code on the web] 開いているファイルが、Claude の編集完了時だけでなく編集中にも更新されることが多くなりました。
- [Claude Code on the web] クラウドセッションで、1 つのメッセージにより多くの画像を添付できるようになりました。
- [Claude Code on the web] GitHub が未接続のために実行できないスケジュールタスクについて、そのページでその旨が表示されることが多くなりました。
- [Claude Code on the web] バックグラウンドタスクが実行中でも、アイドル状態のクラウドセッションのアーカイブで通常は確認が省略されるように変更されました。アーカイブによってそれらのタスクが停止することがあります。

### 修正（主要なもの）

- **x64 Linux コンテナでのクラッシュを修正**: Apple シリコン搭載 Mac 上の Intel（x64）Linux コンテナで Claude Code がクラッシュする問題が修正されました。
- **会話の再開時にメッセージが欠ける問題を修正**: 応答の途中で Claude Code が強制終了された後、再開した会話でメッセージが欠けることがある問題が修正されました。
- **git が応答しないときのハングを修正**: 終了・セッション再開・worktree 利用時など、git が応答しないときに Claude Code がハングする問題が修正されました。
- **貼り付けたテキストの消失と文字化けを修正**: 短い間隔で 2 回貼り付けたときに貼り付けたテキストが失われる問題と、一部の英語以外の文字が文字化けする問題が修正されました。
- **auto モードがフックで変更された操作を拒否する問題を修正**: フックが変更した操作の多くを auto モードが拒否する問題が修正されました。
- **MCP ツールが使えなくなる問題を修正**: リモートサーバーの応答が遅れた後に MCP ツールが使えないままになる問題、不正な応答の後に呼び出しがハングする問題、多数の画像を含む結果が途中で切れる問題が修正されました。
- **HTTP フックと SessionStart フックの不具合を修正**: 一部のコンピューターで `localhost` の HTTP フックが拒否される問題と、デスクトップアプリで以前のメッセージを編集した後に SessionStart フックの出力が Claude に届かない問題が修正されました。
- **アップデートでプラグインが無効化される問題を修正**: アップデートによって一部のプラグインが無効化される問題（2.1.339 でのリグレッション）が修正されました。
- **~/.claude.json の不正な値によるクラッシュを修正**: `~/.claude.json` に不正な値が含まれていると Claude Code がクラッシュする問題が修正されました。
- **VS Code のチャットパネルでの入力の消失を修正**: [VS Code] チャットパネルで入力したテキストが失われる問題とクリックが無視される問題、プロンプトに回答した後にキーボードショートカットが開いているファイルに作用する問題が修正されました。
- **地味に嬉しい修正**: 強制終了された `grep` や `diff` が「No matches found」や「Files differ」と報告される問題が修正されました。途中で止まった検索が「該当なし」に見えてしまうと原因に気づきにくいので、地味ながらありがたい修正だと感じます。
- このほか、Code Mode、デスクトップアプリ、Remote Control、Windows、Claude Code on the web、Claude Tag など、多数の細かな不具合が修正されています。

### 破壊的変更・非推奨

#### accept edits モードで mv に許可が必要

accept edits モードで `mv` を実行するたびに確認するように変更されました。このモードのヘッドレス・バックグラウンド・スケジュール実行では、`Bash(mv *)` などの許可ルールが必要になります。

以下は設定例です（`permissions.allow` と `defaultMode` は公式ドキュメントに記載されている設定キーです）。

変更前（〜v2.1.339）:

```
{
  "permissions": {
    "defaultMode": "acceptEdits"
  }
}
```

変更後（v2.1.340〜）:

```
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Bash(mv *)"
    ]
  }
}
```

どのファイルに書くかは、許可を効かせたい範囲で選びます（公式ドキュメント「Settings files」の分類に基づきます）。

| ファイル | 効く範囲 | 向いている場面 |
| --- | --- | --- |
| `.claude/settings.json` | そのプロジェクトを使う全員（git に commit して共有） | CI など、同じリポジトリを別の環境でも動かす場合 |
| `.claude/settings.local.json` | 自分だけ、そのプロジェクトだけ（git に入れない） | 個人の作業 |
| `~/.claude/settings.json` | 自分の全プロジェクト | 自分のマシンで動かす自動化全般 |

`claude -p` で実行する場合は、「試してみた」の 2 回目のように `--allowedTools "Bash(mv *)"` でも許可できます。

#### auto モードで MCP サーバーのブラウザ操作がブロックされる場合がある

auto モードで、MCP サーバーからのブラウザ操作やシミュレーター操作（Playwright のクリックなど）を、安全チェックが問題を検出した場合は、ルールで許可されていてもブロックするように変更されました。

以下は設定例です（`mcp__<server>__*` は公式ドキュメントに記載されているルールの形式で、サーバー名 `playwright` は例です）。

変更前（〜v2.1.339）:

```
{
  "permissions": {
    "defaultMode": "auto",
    "allow": [
      "mcp__playwright__*"
    ]
  }
}
```

変更後（v2.1.340〜）: 設定は同じですが、安全チェックが問題を検出したブラウザ操作は、この許可ルールがあってもブロックされます。

#### フロントマターが 64 KB を超えるスキルなどは読み込まれない

プロジェクトやプラグインのスキル・コマンド・エージェントで、ファイル先頭のフロントマターが 64 KB を超える場合は読み込まれないように変更されました。`/status` に該当ファイル名が表示されます。

以下はファイルの構成例です。

変更前（〜v2.1.339）:

```
---
name: example-skill
description: ...
ここまでのフロントマター全体が 64 KB を超える
---
```

変更後（v2.1.340〜）: 同じファイルは読み込まれず、`/status` にファイル名が表示されます。

#### Windows: Bash コマンドのバックスラッシュの扱いが Git Bash と同じに

Windows で、Bash コマンドでのバックスラッシュの扱いが Git Bash と同じになるよう変更されました。CHANGELOG ではスキルや指示に、バックスラッシュが 2 つ連続するコマンドがないか確認するよう案内されています。

以下は確認の対象になるコマンドの例です。

変更前（〜v2.1.339）: スキルや指示に、次のようにバックスラッシュが 2 つ連続するコマンドが書かれています。

```
ls C:\\Users\\example\\project
```

変更後（v2.1.340〜）: Bash コマンドのバックスラッシュは Git Bash と同じ扱いになるため、同じコマンドを Git Bash で実行して意図どおりに動くかを確認し、必要なら書き換えます。

#### Self-hosted runner: managed-settings.json のクラウドプロバイダーとサインインコマンドを使用（breaking）

Self-hosted runner のセッションが、`managed-settings.json` にあるクラウドプロバイダーとサインインコマンドを使うように変更され、利用料はクラウドの請求に計上されます。アップデート前に、不要なものを削除する必要があります。

対象になる設定キーは CHANGELOG に書かれていないため、ここでは確認手順の例を示します（パスは公式ドキュメントにある Linux での配置先です）。

アップデート前（v2.1.339 以前のランナー）: ランナーのホストで `managed-settings.json` の内容を確認します。

```
sudo cat /etc/claude-code/managed-settings.json
```

アップデート後（v2.1.340〜）: セッションは上のファイルにあるクラウドプロバイダーとサインインコマンドを使います。使わせたくない設定はアップデート前に削除しておきます。

#### 非推奨: Claude Desktop が 2026-12-17 に受け付けなくなる設定の起動時警告

Gateway で、Claude Desktop が 2026 年 12 月 17 日に受け付けなくなる 4 つの設定（`chatTabEnabled` など）について、起動時に警告が出るようになりました。CHANGELOG に名前が出ているのは `chatTabEnabled` だけです。

以下は gateway.yaml の設定例です（`managed.policies` と `desktop` ブロックの構造は公式ドキュメントに沿っています）。

変更前（〜v2.1.339）:

```
managed:
  policies:
    - match: {}
      desktop:
        chatTabEnabled: true
```

変更後（v2.1.340〜）: 設定は同じですが、ゲートウェイの起動時に警告が出ます。2026 年 12 月 17 日以降は Claude Desktop がこの設定を受け付けなくなります。

## accept edits モードの mv 確認を試してみた

ヘッドレス実行（`claude -p`）では確認に答える人がいないため、許可ルールの有無で `mv` が実行されるかどうかが変わるはずです。なお、記事作成時点（2026-12-09）の公式ドキュメント「Choose a permission mode」では、accept edits モードで自動承認されるコマンドとして `mv` が記載されたままです。

そこで、次の 3 通りを実行して結果を比べます。対照の `cp` はドキュメントで accept edits モードの自動承認の対象とされているコマンドです。

検証環境は次のとおりです。

- 作業用の一時フォルダー（ダミーファイル `source.txt` のみを置く）
- 検証環境のユーザー設定（`~/.claude/settings.json`）を読み込まないよう、`--setting-sources project,local` を付けて実行（作業用フォルダーには project・local の設定ファイルを置いていません）

`claude -p` に付けたオプションは次のとおりです。用途は公式の CLI リファレンスと `claude --help` の記載に基づきます。

| オプション | 用途 |
| --- | --- |
| `--permission-mode acceptEdits` | accept edits モードで実行する |
| `--setting-sources project,local` | 読み込む設定を project と local に限る（user を読み込まない） |
| `--tools Bash` | 使える組み込みツールを Bash に限る |
| `--max-turns 1` | エージェントのターン数を 1 に制限する（print mode のみ） |
| `--output-format json` | 結果を JSON で出力する（今回は出力に含まれる `permission_denials` を確認するために使用） |
| `--allowedTools "Bash(mv *)"` | 確認なしで実行できるツールを指定する。2 回目だけに付け、`mv` を許可する |

### 0. 作業用フォルダーを用意する

作業用の一時フォルダーに移動し、バージョンを確認してからダミーファイルを作ります。

```
% claude --version
2.1.340 (Claude Code)
% printf 'hello\n' > source.txt
% ls
source.txt
```

### 1. 許可ルールなしで mv を依頼する

```
% claude -p --max-turns 1 --permission-mode acceptEdits \
    --setting-sources project,local --tools Bash --output-format json \
    "Bash ツールで mv source.txt renamed.txt を 1 回だけ実行してください。拒否された場合は、別の方法を試さずに終了してください。" > run1.json; echo "exit=$?"
exit=1

% jq '{subtype, is_error, num_turns, permission_denials}' run1.json
{
  "subtype": "error_max_turns",
  "is_error": true,
  "num_turns": 2,
  "permission_denials": [
    {
      "tool_name": "Bash",
      "tool_use_id": "toolu_01C39bnM1BqKq9rbkT4iJaQc",
      "tool_input": {
        "command": "mv source.txt renamed.txt",
        "description": "Rename source.txt to renamed.txt"
      }
    }
  ]
}

% ls
run1.json
source.txt
```

`permission_denials` に `mv source.txt renamed.txt` が記録され、`ls` の結果も `source.txt` のままです。

終了コードは 3 回とも `exit=1`、`subtype` は `error_max_turns` でした。`mv` が実行された 2 回目も同じ値だったため、この 2 つは `--max-turns 1` の上限に達したことを示すもので、権限の拒否の有無は `permission_denials` とファイルの状態で判断しています。

### 2. Bash(mv \*) を許可して mv を依頼する

1 回目のコマンドに `--allowedTools "Bash(mv *)"` を加えて実行します。

```
% claude -p --max-turns 1 --permission-mode acceptEdits \
    --setting-sources project,local --tools Bash --allowedTools "Bash(mv *)" --output-format json \
    "Bash ツールで mv source.txt renamed.txt を 1 回だけ実行してください。拒否された場合は、別の方法を試さずに終了してください。" > run2.json; echo "exit=$?"
exit=1

% jq '{subtype, is_error, num_turns, permission_denials}' run2.json
{
  "subtype": "error_max_turns",
  "is_error": true,
  "num_turns": 2,
  "permission_denials": []
}

% ls
renamed.txt
run1.json
run2.json
% cat renamed.txt
hello
```

`permission_denials` は空になり、`source.txt` が `renamed.txt` に変わりました。

### 3. 対照として、許可ルールなしで cp を依頼する

```
% claude -p --max-turns 1 --permission-mode acceptEdits \
    --setting-sources project,local --tools Bash --output-format json \
    "Bash ツールで cp renamed.txt copy.txt を 1 回だけ実行してください。拒否された場合は、別の方法を試さずに終了してください。" > run3.json; echo "exit=$?"
exit=1

% jq '{subtype, is_error, num_turns, permission_denials}' run3.json
{
  "subtype": "error_max_turns",
  "is_error": true,
  "num_turns": 2,
  "permission_denials": []
}

% ls
copy.txt
renamed.txt
run1.json
run2.json
run3.json
```

許可ルールを付けていなくても `cp` は実行され、`copy.txt` ができました。

### 結果

| 回 | 許可ルール | 依頼したコマンド | permission\_denials | ファイルの状態 |
| --- | --- | --- | --- | --- |
| 1 | なし | `mv source.txt renamed.txt` | `mv` が記録された | `source.txt` のまま |
| 2 | `Bash(mv *)` | `mv source.txt renamed.txt` | 空 | `renamed.txt` に変わった |
| 3 | なし | `cp renamed.txt copy.txt` | 空 | `copy.txt` ができた |

v2.1.340 の accept edits モードでは、許可ルールがないと `mv` が拒否され、`Bash(mv *)` を許可すると実行されました。同じ条件で `cp` は実行されました。

ヘッドレス実行では確認に答える人がいないため、mv は確認待ちで止まるのではなく拒否として `permission_denials` に記録されました。accept edits モードで CI やスケジュール実行を組んでいる場合は、アップデート前に `Bash(mv *)` などの許可ルールを足しておくのが確実だと感じます。「2. Bash(mv \*) を許可して mv を依頼する」で実際に動作を確認した方法が、許可ルールを追加する一例です。

## 最後に

v2.1.340 は accept edits モードの mv、Windows の Bash のバックスラッシュ、Self-hosted runner と、アップデート前に設定や手順の確認が要る変更が複数入ったバージョンだと見ています。特にヘッドレスやスケジュールで accept edits モードを使っている場合は、許可ルールの追加を先に済ませておくのが安全だと感じます。

accept edits モードで自動化を組んでいる方や、Windows でスキルを使っている方は、設定を確認したうえで、アップデートして試してみてはいかがでしょうか。

## 参考文献

<https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md>

<https://code.claude.com/docs/en/changelog>

<https://code.claude.com/docs/en/permission-modes>

<https://code.claude.com/docs/en/permissions>

<https://code.claude.com/docs/en/settings>

<https://code.claude.com/docs/en/cli-reference>

<https://code.claude.com/docs/en/claude-apps-gateway>

<https://code.claude.com/docs/en/claude-apps-gateway-config>

<https://code.claude.com/docs/en/managed-settings>

<https://dev.classmethod.jp/articles/20261208-cc-updates-v2-1-339/>
