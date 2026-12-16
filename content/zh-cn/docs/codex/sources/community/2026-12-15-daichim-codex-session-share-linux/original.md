来源：https://zenn.dev/daichim/articles/f699c751fb3132
取文：2026-12-16，Zenn 文章 API（body_html 转 Markdown）

## はじめに

2026年12月、GPT-6.3 Astraリリースをきっかけに、Claude-CodeからCodexへの以降を見据えた環境構築を行いました。それに伴い、Linux環境でCodex CLI、スマートフォンのChatGPTアプリ、PCのChatGPTデスクトップアプリから、同一のCodexセッションを操作できる環境を構築しようとしました。  
しかし、実際に設定してみると、以下のような問題に遭遇しました。

- スマートフォンからCodexに接続できない
- デスクトップアプリのリモートコントロールを有効化できない
- CLIで開いているセッションをデスクトップアプリから操作できない
- デスクトップアプリを起動すると、スマートフォンから接続できなくなる
- アプリを再インストールしても改善しない

最終的には、Codexのapp-serverの起動構造を調査し、UnixドメインソケットとWebSocketの通信をsocatで中継することで、3つのインターフェースから同一セッションを操作できるようになりました。

さらに、systemdとデスクトップランチャーを利用して、通常のGUI操作で起動できるようにしました。

この記事では、最終的な解決方法だけでなく、そこに至るまでの調査過程や失敗した方法についても記録します。

> この記事で紹介する方法は、デスクトップアプリの内部実装に依存した非公式の回避策です。
>
> すべての環境での動作を保証するものではありません。また、認証なしのローカルTCP中継によるセキュリティ上の課題や、デスクトップアプリ固有の機能が利用できなくなる可能性があります。
>
> 特に、複数ユーザーが利用するPCや信頼できないプロセスが動作する環境での常用は推奨しません。

## 1. 結論

今回の問題は、CLIとデスクトップアプリが、それぞれ独立したCodex app-serverを起動していたことによる、セッションの書き込みロックの競合でした。

解決方法は、デスクトップアプリをCLI側の既存のapp-serverに接続させることです。

具体的には、以下の環境変数を利用しました。

```
CODEX_APP_SERVER_WS_URL=ws://127.0.0.1:7355
```

CLI側のapp-serverはUnixドメインソケットで待ち受けているため、socatを利用してTCPポートとUnixドメインソケットを中継します。

```
socat \
  TCP4-LISTEN:7355,bind=127.0.0.1,reuseaddr,fork \
  UNIX-CONNECT:"$HOME/.codex/app-server-control/app-server-control.sock"
```

その状態でデスクトップアプリを起動します。

```
env -u CODEX_APP_SERVER_FORCE_CLI \
  CODEX_APP_SERVER_WS_URL=ws://127.0.0.1:7355 \
  /usr/lib/chatgpt/ChatGPT
```

これにより、デスクトップアプリ独自のapp-serverが起動しなくなり、CLI側の既存のapp-serverを利用できるようになりました。

結果として、以下の構成を実現できました。

```
flowchart TD
    CLI[Codex CLI]
    Mobile[スマートフォン]
    Desktop[ChatGPT Desktop]
    Bridge[socat<br/>127.0.0.1:7355]
    Socket[Unix Domain Socket]
    Server[Managed Codex app-server]
    Thread[同一のCodexセッション]

    CLI --> Server
    Mobile -->|Remote Control| Server
    Desktop -->|WebSocket| Bridge
    Bridge --> Socket
    Socket --> Server
    Server --> Thread
```

なお、スマートフォンはsocatを経由するわけではなく、CodexのRemote Control機能を利用しています。

## 2. 検証環境

以下環境です。  
検証日は2026年12月15日です。

| 項目 | 内容 |
| --- | --- |
| OS | Pop!\_OS |
| アーキテクチャ | x86\_64 |
| デスクトップ環境 | GNOME |
| ディスプレイサーバー | X11 |
| Linuxカーネル | 6.16.3-76061603-generic |
| Codex CLI | 0.177.4 |
| Managed app-server | 0.177.4 |
| Desktop付属Codex | 0.178.0-alpha.5 |
| ChatGPT Desktopパッケージ | 26.1212.32238 |
| 中継ツール | socat |
| サービス管理 | systemd |

ChatGPTデスクトップアプリは、公式のAPTリポジトリからインストールしたものを使用しています。

```
apt-cache policy chatgpt
```

```
chatgpt:
  Installed: 26.1212.32238
  Candidate: 26.1212.32238
```

デスクトップアプリの実行ファイルは以下の場所にあります。

```
/usr/lib/chatgpt/ChatGPT
```

また、デスクトップアプリにはCodexの実行ファイルが同梱されています。

```
/usr/lib/chatgpt/resources/codex
```

以降のログでは、ユーザー名、ホスト名、セッションIDなどを一部匿名化しています。

## 3. そもそも何を実現したかったのか

Codexには複数の操作インターフェースがあります。

- ターミナルから利用するCodex CLI
- スマートフォンのChatGPTアプリ
- PCのChatGPTデスクトップアプリ

理想としては、これらを単なる独立したアプリケーションとして利用するのではなく、1つの作業セッションに対する複数のクライアントとして利用したいと考えました。

例えば、PCでCodexに実装を依頼し、外出中にスマートフォンから進捗を確認して追加指示を出し、帰宅後にデスクトップアプリで結果を確認する、といった使い方です。

重要なのは、単に会話履歴が共有されるだけではなく、実行中のセッションを継続して操作できることです。

しかし、今回の環境では、会話履歴の共有と実行中のセッションの共有は別の問題でした。

## 4. 発生した問題

### 4.1 スマートフォンから接続できない

Codex CLIでRemote Controlを利用するため、以下のコマンドを実行しました。

```
codex remote-control
```

あるいは、Codexの対話画面から以下を実行します。

```
/rc
```

ペアリングコードを発行し、スマートフォンのChatGPTアプリから接続します。

しかし、当初はスマートフォン側で以下のようなエラーが表示されました。

```
Another Codex session is using this task.
Finish and close that session, then try again.
```

CLI側でも、Remote Controlの接続状態に関するエラーが発生することがありました。

### 4.2 デスクトップアプリから同じ会話を操作できない

スマートフォンとのペアリングに成功した後も、デスクトップアプリから同じ会話を開くと、以下のメッセージが表示されました。

```
This is open in another app.
Close it there to continue here.
```

逆に、デスクトップアプリ側が会話を使用している状態でCLIから再開しようとすると、CLI側で会話が読み取り専用になることもありました。

```
This conversation is read-only or unavailable.
```

ここで重要なのは、会話自体が消失したわけではないということです。

履歴は表示されるものの、その会話に対する書き込みが許可されていない状態でした。

### 4.3 Control this PCを有効化できない

デスクトップアプリのSettingsからConnectionsを開き、Control this PCを有効化しようとしました。

しかし、以下のエラーが表示されました。

```
Couldn't update remote control availability
```

あるいは、

```
Could not enable remote control
```

というエラーです。

当初は、これらの問題がすべて同一の原因によるものだと考えていました。

しかし、調査を進めると、少なくとも以下の問題を分けて考える必要があることが分かりました。

- TPMへのアクセス権限
- Remote Controlの接続・端末登録
- app-server間の書き込みロックの競合
- デスクトップアプリの起動方式

## 5. 最初に発見した問題：TPMのアクセス権限

デスクトップアプリのConnectionsを調べていると、以下の具体的なエラーが表示されました。

```
Linux denied Codex access to the TPM.
Check that your account has read and write access
to /dev/tpmrm0, then try again.
```

TPMとはTrusted Platform Moduleの略で、暗号鍵の保護やデバイス認証などに利用される仕組みです。

今回のエラーメッセージは、CodexがLinux上のTPMデバイスにアクセスできないことを示しています。

### 5.1 デバイスファイルの権限を確認する

```
ls -l /dev/tpm*
```

出力は以下のような状態でした。

```
crw-rw---- 1 tss root ... /dev/tpm0
crw-rw---- 1 tss tss  ... /dev/tpmrm0
```

続いて、現在のユーザーが所属するグループを確認します。

```
id
```

```
getent group tss
```

現在のユーザーは`tss`グループに所属していませんでした。

実際に読み書きが可能かどうかも確認します。

```
test -r /dev/tpmrm0 && echo OK || echo NG
test -w /dev/tpmrm0 && echo OK || echo NG
```

```
NG
NG
```

これにより、少なくともTPMへのアクセス権限が不足していることは確認できました。

### 5.2 tssグループにユーザーを追加する

今回の環境では、以下のコマンドでユーザーを`tss`グループに追加しました。

```
sudo usermod -aG tss "$USER"
```

`-aG`を使用することで、既存の補助グループを維持したまま、新しいグループを追加できます。

その後、再ログインまたはPCの再起動を行います。

```
id
```

```
groups=...,120(tss),...
```

起動中のChatGPTプロセスにもグループが反映されていることを確認しました。

```
grep '^Groups:' /proc/$(pgrep -o -x ChatGPT)/status
```

Codexの関連プロセスについても、`tss`グループが反映されていることを確認しました。

これにより、TPMのアクセス権限に関する問題は解消され、Control other devicesを有効化できるようになりました。

> TPMデバイスの所有グループはディストリビューションや設定によって異なる可能性があります。
>
> この記事の環境では`tss`グループでしたが、必ず実際のデバイスファイルの権限を確認してください。
>
> `chmod 666 /dev/tpmrm0`のように、すべてのユーザーへアクセス権限を付与する方法は避けるべきです。

ただし、この修正だけでは同一セッションを複数のインターフェースから操作する問題は解決しませんでした。

## 6. Remote Controlのペアリングをやり直す

TPMの権限を修正した後も、デスクトップアプリの起動状態によってスマートフォンから接続できなくなることがありました。

そこで、登録済みのリモート接続デバイスを解除し、ペアリングをやり直しました。

デスクトップアプリを完全に終了した状態で、以下を実行します。

```
codex remote-control
```

```
Starting app-server daemon with remote control enabled...
This machine is available for remote control as workstation.
Daemon used app-server:
  path: ~/.codex/packages/app-server-daemon/current/bin/codex
  version: 0.177.4
```

続いて、CLIの対話画面で以下を実行します。

```
/rc
```

発行されたコードを利用してスマートフォンをペアリングしました。

これにより、CLIとスマートフォンの接続は正常に復旧しました。

この段階で、次のことが分かりました。

| 操作 | 結果 |
| --- | --- |
| CLIからRemote Controlを有効化 | 成功 |
| スマートフォンをペアリング | 成功 |
| スマートフォンからCLIの会話を操作 | 成功 |
| デスクトップアプリを起動 | スマートフォンとの接続を維持 |
| デスクトップアプリから同じ会話を開く | 書き込みロックにより失敗 |

つまり、Remote Controlそのものが全面的に壊れているわけではありませんでした。

残っているのは、デスクトップアプリとCLIのセッション共有に関する問題です。

なお、端末登録をやり直したことと、Remote Controlの再有効化のどちらが復旧に決定的だったのかまでは切り分けられていません。

## 7. プロセスを調べると、app-serverが2つ存在していた

ここからは、実際に動作しているプロセスを調査しました。

```
ps -eo pid,ppid,args | grep '[c]odex.*app-server'
```

出力を簡略化すると、以下のようになります。

```
8839  8787 ~/.codex/packages/app-server-daemon/releases/.../bin/codex
           app-server
           --remote-control
           --listen unix://
           --analytics-default-enabled
           --managed-daemon

8910  8787 ~/.codex/packages/app-server-daemon/releases/.../bin/codex
           app-server daemon pid-update-loop

19298 ...  /usr/lib/chatgpt/resources/codex
           -c features.code_mode_host=true
           app-server
           --analytics-default-enabled
           -c plugins.codex-app-tools@openai-bundled.mcp_servers.codex_app.enabled=true
           ...
```

ここで注目すべきなのは、app-serverが2種類存在していることです。

### 7.1 CLI側のManaged app-server

```
~/.codex/packages/app-server-daemon/.../bin/codex
```

CLIのRemote Controlで利用されているapp-serverです。

以下のオプションが付いています。

```
--remote-control
--listen unix://
--managed-daemon
```

Unixドメインソケットで接続を受け付けています。

### 7.2 デスクトップアプリ側のapp-server

```
/usr/lib/chatgpt/resources/codex
```

こちらはデスクトップアプリに同梱されているCodexです。

デスクトップアプリ固有の機能やMCPサーバーに関する設定を伴って起動しています。

つまり、同じPC上で、独立した2つのapp-serverが動作していました。

```
flowchart TD
    CLI[Codex CLI]
    Mobile[スマートフォン]
    Desktop[ChatGPT Desktop]
    A[Managed app-server]
    B[Desktop専用app-server]
    Thread[同一の会話データ]

    CLI --> A
    Mobile --> A
    Desktop --> B
    A --> Thread
    B --> Thread
```

この構成が、今回の問題を理解するうえで重要になります。

## 8. 書き込みロックの競合を確認する

app-serverが2つ存在するだけでは、問題の原因と断定することはできません。

そこで、Codexのログを確認しました。

```
tail -n 80 ~/.codex/app-server-daemon/daemon.stderr.log
```

すると、以下のエラーが記録されていました。

```
ERROR codex_core::session::session:
failed to initialize thread persistence:
thread-store conflict:
thread <THREAD_ID> already has an active writer
```

```
Failed to create session
```

`already has an active writer`というメッセージから、同じ会話に対して、既に別の書き込み主体が存在していることが分かります。

### 8.1 ロックファイルを確認する

Linuxでは、`lslocks`を利用してプロセスが保持しているファイルロックを確認できます。

```
lslocks --notruncate | grep thread-writer
```

```
codex 19298 FLOCK WRITE ... ~/.codex/thread-writer-locks/<THREAD_ID>.lock
```

`FLOCK WRITE`という表示から、書き込み用の排他ロックが保持されていることが分かります。

次に、ロックを保持しているプロセスの詳細を確認します。

```
ps -p 19298 -o pid,ppid,args
```

```
readlink -f /proc/19298/exe
```

```
pstree -asp 19298
```

結果は、デスクトップアプリに同梱されたCodexがロックを保持していることを示していました。

```
ChatGPT
  └─ ChatGPT
      └─ codex app-server
```

これで、単なる推測ではなく、デスクトップアプリ側のapp-serverが会話の書き込みロックを保持していることを確認できました。

### 8.2 なぜロックが必要なのか

複数のプロセスが同じ会話データを独立して書き換えると、以下のような問題が発生する可能性があります。

- 会話履歴の不整合
- 実行状態の競合
- メッセージの重複
- ツール実行状態の不整合
- 永続化データの破損

そのため、Codexでは会話に対する書き込み主体を制限しています。

今回の問題は、排他ロック自体の異常というより、複数のapp-serverが同じ会話をそれぞれ所有しようとする構造にありました。

> ロックファイルを直接削除して解決しようとすることは推奨しません。
>
> ロックはデータの整合性を保護するための仕組みです。ロックファイルを削除しても、既存プロセスが保持するロックや実行状態が安全に解消されるとは限りません。
>
> 今回の解決では、ロック機構には一切手を加えていません。

## 9. 再インストールや再起動では解決しなかった

原因調査の途中では、一般的なトラブルシューティングも実施しました。

### 9.1 PCの再起動

PCを再起動し、プロセスや接続状態を初期化しました。

しかし、CLIとデスクトップアプリを起動すると、再び独立したapp-serverが起動しました。

したがって、再起動だけでは根本的な解決にはなりませんでした。

### 9.2 デスクトップアプリの再インストール

まず、インストール元のパッケージを確認しました。

```
dpkg -S /usr/lib/chatgpt/ChatGPT
```

```
chatgpt: /usr/lib/chatgpt/ChatGPT
```

続いて、再インストールを実施しました。

```
sudo apt update
sudo apt install --reinstall chatgpt
```

しかし、症状は変わりませんでした。

同じバージョンのアプリケーションを再インストールしているため、app-serverの起動方式そのものは変化しないと考えられます。

### 9.3 ログイン状態の確認

CLI側とデスクトップアプリ側で、それぞれログイン状態を確認しました。

```
codex login status
```

```
/usr/lib/chatgpt/resources/codex login status
```

いずれも以下の結果でした。

```
Logged in using ChatGPT
```

また、調査中にはデーモンのログに以下のエラーも確認されました。

```
401 token_revoked
```

ただし、この認証エラーと書き込みロックの競合が直接関係していたかどうかは確認できていません。

ログに複数のエラーが存在する場合、それらをすべて同じ原因として扱わないことが重要です。

## 10. デスクトップアプリの内部実装を調査する

ここまでで、2つのapp-serverが存在することと、それらが同じ会話を取り合っていることが分かりました。

そこで、デスクトップアプリを既存のManaged app-serverに接続させる方法がないか調査しました。

### 10.1 アプリケーションの構成を確認する

```
ls -lh /usr/lib/chatgpt/resources/
```

以下のようなファイルが存在していました。

```
app.asar
webview.asar
codex
codex-code-mode-host
...
```

ChatGPTデスクトップアプリはElectronベースのアプリケーションで、JavaScriptのコードなどがASARアーカイブに格納されています。

ASARはElectronで利用されるアーカイブ形式です。

今回はアプリケーションを改造するのではなく、既存の起動設定を調べる目的で、読み取りのみを行いました。

### 10.2 環境変数を検索する

```
grep -aoE \
  'CODEX_APP_SERVER_[A-Z0-9_]+' \
  /usr/lib/chatgpt/resources/app.asar | sort -u
```

以下の環境変数が見つかりました。

```
CODEX_APP_SERVER_CHATGPT_BASE_URL
CODEX_APP_SERVER_FORCE_CLI
CODEX_APP_SERVER_LOGIN_CLIENT_ID
CODEX_APP_SERVER_LOGIN_ISSUER
CODEX_APP_SERVER_OPENAI_BASE_URL
CODEX_APP_SERVER_USE_LOCAL_DAEMON
CODEX_APP_SERVER_WS_URL
```

特に気になったのが、以下の2つです。

```
CODEX_APP_SERVER_USE_LOCAL_DAEMON
CODEX_APP_SERVER_WS_URL
```

名前から、前者は既存のローカルデーモンを利用する設定、後者はWebSocketの接続先を指定する設定である可能性が考えられました。

## 11. CODEX\_APP\_SERVER\_USE\_LOCAL\_DAEMONを試す

まずは、ローカルデーモンを直接利用すると思われる環境変数を試しました。

```
CODEX_APP_SERVER_USE_LOCAL_DAEMON=1 \
  /usr/lib/chatgpt/ChatGPT
```

しかし、デスクトップアプリ独自のapp-serverが起動してしまい、問題は解決しませんでした。

### 11.1 Managed app-serverの状態を確認する

デスクトップアプリに同梱されたCodexから、既存のデーモンの状態を確認します。

```
/usr/lib/chatgpt/resources/codex app-server daemon version
```

```
{
  "status": "running",
  "backend": "pid",
  "managedCodexPath": "~/.codex/packages/app-server-daemon/current/bin/codex",
  "managedCodexVersion": "0.177.4",
  "socketPath": "~/.codex/app-server-control/app-server-control.sock",
  "cliVersion": "0.178.0-alpha.5",
  "appServerVersion": "0.177.4"
}
```

Managed app-serverは正常に動作しており、デスクトップアプリ付属のCodexからもその存在を確認できました。

ただし、デーモンの状態を取得できることと、デスクトップアプリが実際にそのデーモンを利用することは別です。

### 11.2 起動条件を調査する

環境変数の前後のJavaScriptコードを確認します。

```
grep -aoE \
  '.{0,250}CODEX_APP_SERVER_USE_LOCAL_DAEMON.{0,350}' \
  /usr/lib/chatgpt/resources/app.asar
```

より広い範囲を調べる場合は、Pythonで該当文字列の前後を取得できます。

```
from pathlib import Path

data = Path(
    "/usr/lib/chatgpt/resources/app.asar"
).read_bytes()

keyword = b"CODEX_APP_SERVER_USE_LOCAL_DAEMON"

index = data.find(keyword)

if index >= 0:
    print(
        data[max(0, index - 4000):index + 4000]
        .decode("utf-8", errors="replace")
    )
```

コードを読み解くと、ローカルデーモンへの接続には複数の条件が存在していました。

概念的には、以下のような条件です。

```
if (
  platform !== "win32" &&
  configOverrides.length === 0 &&
  hostConfig.kind === "local" &&
  process.env.CODEX_APP_SERVER_USE_LOCAL_DAEMON === "1" &&
  process.env.CODEX_APP_SERVER_FORCE_CLI !== "1" &&
  !process.env.CODEX_CLI_PATH &&
  hostConfig.codex_cli_command == null &&
  daemonVersionIsCompatible
) {
  // Managed app-serverへ接続
}
```

※上記は実際のminifyされたコードを読みやすく整理した疑似コードです。

ここで特に重要なのが、以下の条件です。

```
configOverrides.length === 0
```

デスクトップアプリの通常起動時には、MCPサーバーに関する設定が追加されます。

実際に確認したコードでは、ローカルホスト向けの設定として、以下のような形式の値が追加されていました。

```
plugins.codex-app-tools@openai-bundled.mcp_servers.codex_app.enabled=true
```

この設定は、プラグインの状態によって`false`になる場合でも、設定項目自体は追加される実装でした。

つまり、調査した起動経路では、設定の上書き項目が空にならず、Managed app-serverへの直接接続条件を満たせないと考えられます。

```
flowchart TD
    A[Desktop起動]
    B[Desktop固有の設定を追加]
    C{configOverridesが空か}
    D[Managed app-serverに接続]
    E[独自app-serverを起動]

    A --> B
    B --> C
    C -->|Yes・その他条件も成立| D
    C -->|No| E
```

この問題に関連する報告は、CodexのGitHubリポジトリにも存在しています。

<https://github.com/openai/codex/issues/41014>

<https://github.com/openai/codex/issues/41014>

ただし、環境変数の継承状態についても調査中に不明点が残っており、今回のLinux環境でこの条件だけが唯一の失敗原因だったとまでは断定できません。

## 12. 別の接続経路：CODEX\_APP\_SERVER\_WS\_URL

次に、もう1つの環境変数を調査しました。

```
CODEX_APP_SERVER_WS_URL
```

ASAR内には、概念的に以下のような処理が存在していました。

```
function getWebSocketUrl(hostConfig) {
  if (process.env.CODEX_APP_SERVER_FORCE_CLI === "1") {
    return null;
  }

  const url =
    process.env.CODEX_APP_SERVER_WS_URL ??
    hostConfig.websocket_url;

  return typeof url === "string" && url
    ? url
    : null;
}
```

※実際のコードを読みやすく整理した疑似コードです。

この環境変数を利用することで、デスクトップアプリが接続するapp-serverのWebSocket URLを指定できる可能性が見えてきました。

しかし、ここで1つ問題があります。

CLI側のManaged app-serverは、通常のTCPポートではなく、Unixドメインソケットで待ち受けています。

## 13. Unixドメインソケットとは

Unixドメインソケットは、同一マシン上のプロセス間通信（IPC: Inter-Process Communication）に利用される仕組みです。

TCPソケットがIPアドレスとポート番号を利用するのに対し、Unixドメインソケットではファイルシステム上のパスなどを利用して接続します。

| 項目 | TCPソケット | Unixドメインソケット |
| --- | --- | --- |
| 接続先 | IPアドレスとポート | ソケットパスなど |
| 主な用途 | ネットワーク通信 | 同一マシン内のIPC |
| アクセス制御 | ネットワーク設定など | ファイル権限など |
| 別マシンからの直接接続 | 可能 | 通常は不可 |

CodexのManaged app-serverでは、以下のソケットが利用されていました。

```
~/.codex/app-server-control/app-server-control.sock
```

実際に確認します。

```
ls -l ~/.codex/app-server-control/app-server-control.sock
```

```
app-server-control.sock -> /tmp/codex-daemon-1000/<HASH>
```

この環境では、ホームディレクトリ内のソケットパスは、`/tmp`内の実際のソケットへのシンボリックリンクでした。

待ち受け状態は以下のコマンドでも確認できます。

```
ss -lxnp | grep codex
```

TCPの待ち受け状態も確認しました。

```
ss -ltnp | grep codex
```

今回利用したいManaged app-serverはUnixドメインソケットで待ち受けており、そのまま通常の`ws://127.0.0.1:PORT`として指定することはできません。

そこで、TCPとUnixドメインソケットを橋渡しする方法を考えました。

## 14. WebSocketがUnixドメインソケット上で動作するか確認する

WebSocketは通常、HTTPのUpgradeリクエストによって接続を確立します。

しかし、WebSocketという通信プロトコルと、その下でデータを転送するソケットの種類は、別のレイヤーの話です。

もしCodexのUnixドメインソケットがWebSocketのハンドシェイクを受け付けるのであれば、通信内容を変換する必要はありません。

TCPとUnixドメインソケットの間で、バイト列をそのまま転送すればよいことになります。

### 14.1 最初の失敗

当初は、`codex app-server proxy`を利用してJSON-RPCの初期化メッセージを直接送信しました。

しかし、期待した応答は返ってきませんでした。

また、通常のHTTPリクエストをUnixソケットに送信しても、以下のエラーになりました。

```
curl: (52) Empty reply from server
```

これだけでは、ソケットが故障しているとは判断できません。

接続先が期待する通信プロトコルと、こちらが送信したデータが一致していなかった可能性があります。

### 14.2 WebSocketのハンドシェイクを試す

そこで、curlを利用してWebSocketのUpgradeリクエストを送信しました。

```
curl -i --http1.1 --max-time 3 \
  --unix-socket "$HOME/.codex/app-server-control/app-server-control.sock" \
  -H 'Connection: Upgrade' \
  -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' \
  -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
  http://localhost/rpc
```

結果は以下のとおりです。

```
HTTP/1.1 101 Switching Protocols
connection: Upgrade
upgrade: websocket
sec-websocket-accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
x-codex-websocket-max-unfragmented-message-bytes: 16777216

curl: (28) Operation timed out after 3004 milliseconds
with 0 bytes received
```

`HTTP/1.1 101 Switching Protocols`が返ってきました。

これはWebSocketへのプロトコル切り替えが受理されたことを示しています。

最後のタイムアウトは、ハンドシェイク後にWebSocketのメッセージを送信していないためです。

この結果から、CodexのUnixドメインソケットがWebSocketのハンドシェイクを受け付けることを実際に確認できました。

今回の調査における大きな転換点です。

## 15. socatを利用してTCPとUnixドメインソケットを中継する

socatは、異なる種類の通信経路を接続し、双方向にデータを転送できるツールです。

今回の用途では、TCPポートで受信したデータをUnixドメインソケットへ転送します。

### 15.1 socatのインストール

```
command -v socat
```

```
/usr/bin/socat
```

インストールされていない場合は、Debian・Ubuntu系のディストリビューションで以下を実行します。

```
sudo apt install socat
```

### 15.2 Remote Controlを有効化する

CLI側のManaged app-serverを利用するため、以下を実行します。

```
codex remote-control
```

Unixソケットが存在することも確認します。

```
test -S "$HOME/.codex/app-server-control/app-server-control.sock" \
  && echo "Socket is available"
```

### 15.3 中継を開始する

新しいターミナルで以下を実行します。

```
socat -d -d \
  TCP4-LISTEN:7355,bind=127.0.0.1,reuseaddr,fork \
  UNIX-CONNECT:"$HOME/.codex/app-server-control/app-server-control.sock"
```

各オプションの意味は以下のとおりです。

| オプション | 意味 |
| --- | --- |
| `-d -d` | 接続状態などのログを出力する |
| `TCP4-LISTEN:7355` | IPv4のTCPポート7355で待ち受ける |
| `bind=127.0.0.1` | ループバックアドレスに限定する |
| `reuseaddr` | アドレスの再利用を許可する |
| `fork` | 接続ごとに子プロセスを生成する |
| `UNIX-CONNECT` | 指定されたUnixソケットへ接続する |

ここで、socatがWebSocketのメッセージを解釈したり、JSON-RPCを変換したりする必要はありません。

Unixドメインソケット側がWebSocketに対応していることを確認済みなので、バイト列をそのまま転送するだけで十分です。

> `bind=127.0.0.1`は必ず指定してください。
>
> この中継には独自の認証機構がありません。外部ネットワークに公開すると、第三者にCodexのapp-serverへアクセスされる危険があります。
>
> また、ループバックアドレスに限定しても、同一PC上の別ユーザーやプロセスからアクセスできる可能性は残ります。

## 16. デスクトップアプリを共有app-serverへ接続する

デスクトップアプリで実行中の作業がないことを確認し、完全に終了します。

通常の終了操作でプロセスが残る場合は、以下を使用します。

```
pkill -TERM -x ChatGPT
```

```
pgrep -a -x ChatGPT
```

出力がないことを確認してから、以下のコマンドで起動します。

```
env -u CODEX_APP_SERVER_FORCE_CLI \
  CODEX_APP_SERVER_WS_URL=ws://127.0.0.1:7355 \
  /usr/lib/chatgpt/ChatGPT
```

環境変数を指定することで、デスクトップアプリに接続先のWebSocket URLを渡します。

### 16.1 socatのログを確認する

デスクトップアプリを起動すると、socatに以下のログが出力されました。

```
N listening on AF=2 127.0.0.1:7355

N accepting connection from AF=2 127.0.0.1:46996
  on AF=2 127.0.0.1:7355

N forked off child process 63047

N opening connection to AF=1
  "~/.codex/app-server-control/app-server-control.sock"

N successfully connected

N starting data transfer loop with FDs [6,6] and [5,5]
```

このログから、以下の流れが確認できました。

1. TCPポート7355で待ち受ける。
2. デスクトップアプリの起動に伴うTCP接続を受け付ける。
3. 接続用の子プロセスを生成する。
4. CodexのUnixドメインソケットへ接続する。
5. 双方向のデータ転送を開始する。

起動時に以下の警告も出力されました。

```
Inappropriate ioctl for device
```

ただし、その後の待ち受け、接続、データ転送は正常に開始されたため、今回の動作を妨げる警告ではありませんでした。

### 16.2 app-serverのプロセスを確認する

```
ps -eo pid,ppid,args | grep '[c]odex.*app-server'
```

```
8839  8787 .../codex app-server
           --remote-control
           --listen unix://
           --managed-daemon

8910  8787 .../codex app-server daemon pid-update-loop

62152 ...  socat TCP4-LISTEN:7355,...
63047 ...  socat TCP4-LISTEN:7355,...
```

以前は存在していた、以下のプロセスがなくなっています。

```
/usr/lib/chatgpt/resources/codex app-server
```

つまり、デスクトップアプリ独自のapp-serverが起動していません。

既存のManaged app-serverとsocatのみが動作しています。

### 16.3 実際に会話を開く

デスクトップアプリから、CLIで使用している会話を開きました。

すると、それまで表示されていた以下のエラーがなくなりました。

```
This is open in another app.
Close it there to continue here.
```

そして、デスクトップアプリからも同じ会話を操作できるようになりました。

ついに、CLI、スマートフォン、デスクトップアプリから同一のセッションを利用できる構成を実現できました。

## 17. なぜこの方法で解決したのか

変更前と変更後を比較します。

### 変更前

```
flowchart TD
    CLI[Codex CLI]
    Mobile[スマートフォン]
    Desktop[ChatGPT Desktop]
    A[Managed app-server]
    B[Desktop専用app-server]
    Lock[Thread Writer Lock]
    Data[会話データ]

    CLI --> A
    Mobile --> A
    Desktop --> B
    A --> Lock
    B -. 書き込み競合 .-> Lock
    Lock --> Data
```

2つのapp-serverが同じ会話の書き込み主体になろうとしていました。

### 変更後

```
flowchart TD
    CLI[Codex CLI]
    Mobile[スマートフォン]
    Desktop[ChatGPT Desktop]
    Socat[socat]
    Socket[Unix Domain Socket]
    Server[Managed app-server]
    Lock[Thread Writer Lock]
    Data[会話データ]

    CLI --> Server
    Mobile --> Server
    Desktop --> Socat
    Socat --> Socket
    Socket --> Server
    Server --> Lock
    Lock --> Data
```

すべてのクライアントが同じapp-serverを利用する構造に変更しました。

会話データへの書き込みを管理するapp-serverが1つになったことで、独立したサーバー間の書き込みロックの競合を回避できたと考えられます。

重要なのは、以下の点です。

- Codex本体を改造していない
- デスクトップアプリのコードを書き換えていない
- 会話データを変更していない
- ロックファイルを削除していない
- 排他制御を無効化していない

安全機構を無理やり解除するのではなく、競合が発生する構造そのものを変更したことが、今回の解決のポイントです。

## 18. systemdを利用して中継をサービス化する

ここまでの方法では、socatを起動するターミナルを常に開いておく必要があります。

また、PCを再起動するたびに手動で中継を起動しなければなりません。

そこで、systemdのユーザーサービスを利用してsocatを管理します。

### 18.1 サービスファイルを作成する

まず、手動で起動したsocatを停止します。

続いて、サービスファイルを作成します。

```
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/codex-bridge.service <<'EOF'
[Unit]
Description=Codex App Server Bridge

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP4-LISTEN:7355,bind=127.0.0.1,reuseaddr,fork UNIX-CONNECT:%h/.codex/app-server-control/app-server-control.sock
Restart=on-failure
RestartSec=3
NoNewPrivileges=true

[Install]
WantedBy=default.target
EOF
```

`%h`はユーザーのホームディレクトリに展開されます。

`NoNewPrivileges=true`は、サービスのプロセスが新たな権限を獲得することを制限する設定です。ただし、TCP中継に認証を追加するものではありません。

サービスファイルを読み込みます。

```
systemctl --user daemon-reload
```

サービスを起動します。

```
systemctl --user start codex-bridge.service
```

### 18.2 ポート競合に注意する

最初にサービスを起動した際、以下のエラーが発生しました。

```
Address already in use
```

これは、7355番ポートが既に使用されていることを示しています。

手動起動したsocatなどが残っている場合、同じポートで新しいサービスを起動できません。

一度サービスを停止します。

```
systemctl --user stop codex-bridge.service
```

ポートの使用状況を確認します。

```
ss -ltnp 'sport = :7355'
```

必要に応じてsocatのプロセスも確認します。

```
pgrep -a -x socat
```

手動起動した中継が残っていれば、その中継のみを停止します。

ポートが空いたことを確認してから、再度サービスを起動します。

```
systemctl --user start codex-bridge.service

sleep 5

systemctl --user status codex-bridge.service --no-pager
```

```
Active: active (running)
Main PID: 73118 (socat)
```

待ち受け状態も確認します。

```
ss -ltnp 'sport = :7355'
```

```
LISTEN 0 5 127.0.0.1:7355 0.0.0.0:*
users:(("socat",pid=73118,fd=5))
```

これで、systemdによるsocatの管理が可能になりました。

なお、サービスはログイン時の自動起動として`enable`するのではなく、後述する起動スクリプトから開始する構成にしています。

## 19. デスクトップアプリの起動スクリプトを作成する

毎回、デーモンの起動、中継の開始、環境変数の指定を手動で行うのは面倒です。

そこで、これらをまとめた起動スクリプトを作成します。

```
mkdir -p ~/.local/bin

cat > ~/.local/bin/chatgpt-shared <<'EOF'
#!/usr/bin/env bash
set -e

codex remote-control

systemctl --user start codex-bridge.service

export CODEX_APP_SERVER_WS_URL=ws://127.0.0.1:7355
unset CODEX_APP_SERVER_FORCE_CLI

exec /usr/lib/chatgpt/ChatGPT "$@"
EOF

chmod +x ~/.local/bin/chatgpt-shared
```

このスクリプトは以下の処理を行います。

1. CodexのRemote Controlを有効化する。
2. Managed app-serverを利用できる状態にする。
3. systemdでsocatの中継サービスを開始する。
4. WebSocketの接続先を環境変数に設定する。
5. デスクトップアプリを起動する。

`exec`を使用することで、シェルプロセスをChatGPTのプロセスに置き換えます。

実行するには以下のコマンドを使用します。

```
~/.local/bin/chatgpt-shared
```

> GUIから起動する場合、ターミナルとはPATHが異なることがあります。
>
> `codex`コマンドが見つからない場合は、`command -v codex`で実際のパスを確認し、スクリプト内で絶対パスを使用してください。

## 20. アプリアイコンから起動できるようにする

最終的には、ターミナルを開かずに、通常のアプリアイコンから起動したいと考えました。

Linuxのデスクトップ環境では、`.desktop`ファイルを利用してアプリケーションの起動方法を定義できます。

### 20.1 既存のランチャーを調べる

```
grep -E '^(Name|Exec)=' \
  /usr/share/applications/chatgpt.desktop
```

```
Name=ChatGPT
Exec=chatgpt %U
```

`chatgpt`コマンドの実体も確認しました。

```
ls -l /usr/bin/chatgpt
```

```
/usr/bin/chatgpt -> ../lib/chatgpt/codex-launcher
```

ランチャーの内容は以下のようになっていました。

```
#!/bin/sh
exec "$(dirname "$(readlink -f "$0")")/ChatGPT" "$@"
```

特別な処理を行わず、ChatGPTの実行ファイルを起動するシンプルなシェルスクリプトでした。

### 20.2 最初の方法：既存ランチャーを上書きする

当初は、システム側の`.desktop`ファイルをユーザー側へコピーし、起動コマンドを変更しました。

```
mkdir -p ~/.local/share/applications

cp /usr/share/applications/chatgpt.desktop \
   ~/.local/share/applications/chatgpt.desktop

sed -i \
  "s|^Exec=.*|Exec=$HOME/.local/bin/chatgpt-shared %U|" \
  ~/.local/share/applications/chatgpt.desktop
```

設定を確認します。

```
grep -E '^(Name|Exec|DBusActivatable)=' \
  ~/.local/share/applications/chatgpt.desktop
```

```
Name=ChatGPT
Exec=/home/user/.local/bin/chatgpt-shared %U
```

しかし、GNOMEのアプリ一覧からChatGPTを起動すると、デスクトップアプリ独自のapp-serverが再び起動してしまいました。

一方、以下のコマンドから起動すると、共有app-serverを利用できました。

```
gtk-launch chatgpt
```

この結果から、`.desktop`ファイルの内容だけではなく、GUIから実際にどの起動経路が利用されているのかを確認する必要があると分かりました。

GNOME側のキャッシュやアプリケーションの識別方法などが関係している可能性がありますが、正確な原因は特定できていません。

### 20.3 解決方法：専用ランチャーを新しく作成する

既存のランチャーを上書きするのではなく、共有app-server専用のランチャーを別名で作成しました。

以下は、既存ランチャーを変更せず、最初から専用ランチャーを作成する場合の手順です。

```
mkdir -p ~/.local/share/applications

cp /usr/share/applications/chatgpt.desktop \
   ~/.local/share/applications/chatgpt-shared.desktop

sed -i \
  's/^Name=ChatGPT$/Name=ChatGPT Shared/' \
  ~/.local/share/applications/chatgpt-shared.desktop

sed -i \
  "s|^Exec=.*|Exec=$HOME/.local/bin/chatgpt-shared %U|" \
  ~/.local/share/applications/chatgpt-shared.desktop
```

デスクトップデータベースを更新します。

```
update-desktop-database ~/.local/share/applications
```

アプリを完全に終了してから、GNOMEのアプリ一覧で以下を検索します。

```
ChatGPT Shared
```

この専用アイコンから起動したところ、正常に共有app-serverへ接続できました。

既存のChatGPTとは異なるデスクトップエントリーを作成したことで、目的の起動スクリプトを実行できるようになりました。

これで、毎回ターミナルを操作する必要がなくなりました。

## 21. 最終的な構成

最終的に作成したファイルは以下の3つです。

```
~/.config/systemd/user/
└── codex-bridge.service

~/.local/bin/
└── chatgpt-shared

~/.local/share/applications/
└── chatgpt-shared.desktop
```

起動時の処理は以下のようになります。

```
flowchart TD
    A[ChatGPT Sharedアイコン]
    B[chatgpt-shared]
    C[codex remote-control]
    D[Managed app-server]
    E[systemctl --user start]
    F[codex-bridge.service]
    G[環境変数を設定]
    H[ChatGPT Desktop]
    I[socat]

    A --> B
    B --> C
    C --> D
    C --> E
    E --> F
    F --> I
    E --> G
    G --> H
    H -->|WebSocket| I
    I -->|Unix socket| D
```

普段は、ChatGPT Sharedのアイコンから起動するだけです。

CLIとスマートフォンについては、従来の利用方法を変更する必要はありません。

## 22. 動作確認方法

アプリケーションの画面が表示されたことだけでは、共有app-serverに接続できているとは判断できません。

以下の方法で確認できます。

### 22.1 app-serverのプロセスを確認する

```
ps -eo pid,ppid,args | grep '[c]odex.*app-server'
```

以下のようなデスクトップアプリ独自のapp-serverが起動していないことを確認します。

```
/usr/lib/chatgpt/resources/codex ... app-server
```

Managed app-serverと中継用のsocatが動作していれば、期待する構成に近い状態です。

### 22.2 systemdサービスを確認する

```
systemctl --user status codex-bridge.service
```

```
Active: active (running)
```

### 22.3 TCPの接続状態を確認する

```
ss -ltnp 'sport = :7355'
```

接続中の通信も確認できます。

```
ss -tnp '( sport = :7355 or dport = :7355 )'
```

### 22.4 サービスのログを確認する

```
journalctl --user \
  -u codex-bridge.service \
  -n 50 --no-pager
```

### 22.5 環境変数だけで判断しない

調査中には、以下のコマンドで環境変数を確認しました。

```
tr '\0' '\n' < /proc/$(pgrep -o -x ChatGPT)/environ \
  | grep '^CODEX_APP_SERVER_'
```

しかし、共有app-serverへの接続に成功している状態でも、環境変数が表示されないケースがありました。

別のLinux環境での検証報告でも、アプリが起動処理中に接続先の環境変数をクリアする挙動が報告されています。

<https://gist.github.com/ale-rinaldi/80f063b60177f1281e219ebd68587a4d>

<https://gist.github.com/ale-rinaldi/80f063b60177f1281e219ebd68587a4d>

今回の環境で同じ内部処理が行われたかまでは確認できていませんが、環境変数が表示されないことだけを理由に、接続失敗と判断するべきではありません。

プロセス構成、実際の通信状態、アプリケーションの動作を組み合わせて判断することが重要です。

### 22.6 実際に同じ会話を操作する

最終的には、以下の確認が必要です。

- CLIで使用中の会話をデスクトップアプリで開けるか
- 書き込みロックのエラーが表示されないか
- スマートフォンからも引き続き接続できるか
- 各インターフェースから会話を操作できるか
- メッセージや実行状態が正しく同期されるか

今回の環境では、CLIとスマートフォンの接続、およびCLIで使用中の会話をデスクトップアプリから操作できることを確認しました。

ただし、すべての操作パターンや長時間稼働時の挙動まで網羅的に検証したわけではありません。

## 23. セキュリティ上の課題

今回の方法には、いくつかの重要な課題が残っています。

### 23.1 TCP中継に認証がない

今回の構成では、以下のアドレスでsocatが待ち受けています。

```
127.0.0.1:7355
```

外部ネットワークから直接接続されないよう、ループバックアドレスに限定しています。

しかし、ループバックアドレスに限定することと、認証によって接続元を制限することは異なります。

同じPC上で動作する別のプロセスから接続される可能性があります。

本来、Unixドメインソケットへのアクセスはファイル権限などで制限できますが、TCP中継を追加すると、そのアクセス制御境界が変化します。

Codexはファイル操作やコマンド実行などの機能を持つため、この点は軽視できません。

今後は、以下のような改善方法を検討したいと考えています。

- TCP中継を使用せずUnixソケットへ直接接続する
- 認証付きの接続方式を利用する
- 接続可能なプロセスやユーザーを制限する
- デスクトップアプリの終了に合わせて中継を停止する

現時点では、これらの改善は実装・検証していません。

### 23.2 Unixソケットへの直接接続という選択肢

関連するLinux環境での調査報告では、デスクトップアプリ内に`ws+unix:`に関する実装が存在することも報告されています。

もし現在のバージョンでUnixドメインソケットへの直接接続が利用できるのであれば、TCP中継を作成する必要がなくなる可能性があります。

これは、今回の構成をより安全かつシンプルにするための有力な調査対象です。

ただし、筆者の環境ではまだ検証していないため、この記事では動作確認済みの解決策として扱っていません。

## 24. デスクトップアプリ固有の機能への影響

デスクトップアプリ独自のapp-serverには、通常起動時に複数の設定が追加されていました。

例えば、以下のような設定です。

```
features.code_mode_host=true
```

```
plugins.codex-app-tools@openai-bundled.mcp_servers.codex_app.enabled=true
```

また、Computer UseやMCP関連の起動ディレクトリも指定されていました。

今回の方法では、デスクトップアプリが自分でapp-serverを起動する代わりに、既存のManaged app-serverへ接続しています。

そのため、デスクトップアプリ固有の設定や環境変数が共有デーモンに引き継がれない可能性があります。

実際に、macOSでは共有app-serverに接続した際に`codex_app`のMCPツールが動作しなくなる問題が報告されています。

<https://github.com/openai/codex/issues/47425>

<https://github.com/openai/codex/issues/47425>

今回のLinux環境では、同一会話を操作できることを確認しましたが、以下の機能については十分に検証していません。

- デスクトップアプリ固有のMCPツール
- Browser Use
- Computer Use
- アプリ間のメッセージ連携
- 承認ダイアログのルーティング
- CLIとデスクトップアプリのバージョン差による影響

セッション共有が成功したことと、すべての機能が正常に動作することは別です。

## 25. 元の構成に戻す方法

今回の変更はユーザー単位の設定のみであり、アプリケーション本体は変更していません。

そのため、比較的簡単に元の構成へ戻せます。

まず、作業中の処理がないことを確認してデスクトップアプリを終了します。

中継サービスを停止します。

```
systemctl --user stop codex-bridge.service
```

サービスファイルを削除します。

```
rm ~/.config/systemd/user/codex-bridge.service
```

```
systemctl --user daemon-reload
```

専用の起動スクリプトとランチャーを削除します。

```
rm ~/.local/bin/chatgpt-shared
rm ~/.local/share/applications/chatgpt-shared.desktop
```

調査途中で既存ランチャーを上書きしていた場合は、自分で作成したユーザー側のランチャーであることを確認したうえで削除します。

```
rm ~/.local/share/applications/chatgpt.desktop
```

```
update-desktop-database ~/.local/share/applications
```

通常のChatGPTアイコン、または以下のコマンドから起動すれば、従来の起動方式に戻ります。

```
chatgpt
```

会話データやCodexの認証情報を削除する必要はありません。

なお、TPMへのアクセス権限を修正するために追加した`tss`グループについては、今回の中継構成とは独立した設定です。Remote Controlを引き続き利用する場合は、むやみに削除しないでください。

## 26. 試したことと結果のまとめ

| 試したこと | 結果 |
| --- | --- |
| PCの再起動 | 根本的な解決にはならなかった |
| ChatGPTの再インストール | 改善なし |
| CLIとDesktopのログイン確認 | 両方ともログイン済み |
| TPMのアクセス権限確認 | 権限不足を発見 |
| tssグループへの追加 | TPMの権限問題を解消 |
| Remote Controlの再ペアリング | CLIとスマートフォンの接続が復旧 |
| Desktopから同一PCへのリモート接続 | 成功せず |
| app-serverのプロセス調査 | 2つの独立したサーバーを発見 |
| lslocksによる調査 | 会話の書き込みロックを確認 |
| ASAR内の環境変数検索 | 接続方式に関する設定を発見 |
| USE\_LOCAL\_DAEMONの指定 | 共有デーモンへの接続に失敗 |
| proxyへのJSON直接送信 | 期待する応答なし |
| 通常のHTTPリクエスト | 期待する応答なし |
| WebSocketハンドシェイク | 成功 |
| socatによる中継 | 成功 |
| WS\_URLによる接続先指定 | 成功 |
| systemdによるサービス化 | 成功 |
| 既存ランチャーの上書き | GUIからの起動で失敗 |
| gtk-launchからの起動 | 成功 |
| 専用ランチャーの作成 | 成功 |

## 27. 今回のトラブルシューティングから学んだこと

### 27.1 同じデータを参照することと、同じ実行状態を共有することは違う

CLIとデスクトップアプリは、同じ会話履歴を参照できていました。

しかし、それぞれが独立したapp-serverを持つため、実行中のセッションを共有できませんでした。

データの共有とランタイムの共有を区別することが重要です。

### 27.2 エラーメッセージだけでなく、実際のプロセスを確認する

今回、問題の理解に最も役立ったコマンドは以下です。

```
ps -eo pid,ppid,args
```

```
pstree -asp <PID>
```

```
lslocks --notruncate
```

```
ss -ltnp
```

```
ss -lxnp
```

これらを組み合わせることで、どのプロセスが何を起動し、どの通信経路を使用し、どのロックを保持しているのかを把握できました。

### 27.3 通信プロトコルとトランスポートを分けて考える

当初は、UnixドメインソケットとWebSocketを別々の通信方式として考えていました。

しかし、Unixドメインソケットはプロセス間でデータを転送するための経路であり、WebSocketはその経路上で利用できる通信プロトコルです。

この違いを理解したことで、専用のWebSocketサーバーを実装する必要がなく、socatによる単純な中継で解決できました。

### 27.4 安全機構を解除するのではなく、構造を見直す

今回のエラーは書き込みロックによるものでした。

ロックファイルを削除すれば、一見すると問題が解決する可能性があります。

しかし、それでは複数の書き込み主体が存在するという問題は残ります。

今回は、複数のapp-serverを1つに統一することで、ロックを無効化せずに問題を回避できました。

### 27.5 再インストールは万能ではない

アプリケーションの破損が原因であれば、再インストールは有効です。

しかし、今回のように起動方式やプロセス構成に起因する問題では、同じバージョンを再インストールしても同じ問題が発生します。

原因に応じた検証が必要です。

### 27.6 設定したことと、実際に適用されたことは違う

環境変数を指定したこと、`.desktop`ファイルを書き換えたこと、systemdサービスを作成したこと。

これらは、設定作業が完了したことを示すだけです。

実際に目的のプロセスが起動しているか、正しいソケットに接続しているか、期待する操作が可能かを確認する必要があります。

## 28. 今後の課題

今回の環境では、専用のChatGPT Sharedアイコンから起動し、CLIとスマートフォン、デスクトップアプリで同一セッションを利用できるようになりました。

一方で、以下の課題が残っています。

- PC再起動後の自動復旧の確認
- TCP中継の認証・アクセス制御
- Unixソケットへの直接接続の検証
- デスクトップアプリ固有の機能の動作確認
- アプリのアップデート後の互換性確認
- アプリ終了時の中継サービスの自動停止
- 複数クライアントから操作した際の長時間の安定性確認

特に、セキュリティ面ではTCP中継を不要にできる方法が見つかれば、さらに良い構成になると考えています。

## 29. おわりに

今回は、Codex CLI、スマートフォン、ChatGPTデスクトップアプリで同一セッションを共有するという、一見シンプルな目的から始まりました。

TPMの権限、Remote Controlの認証、プロセス管理、ファイルロック、Electronの内部実装、Unixドメインソケット、WebSocket、systemd、デスクトップランチャーと、さまざまな検証を行いましたが、最終的な解決方法は、socatによる中継と、1つの環境変数の指定になりました。

しかし、その解決方法にたどり着くためには、実際に動作しているシステムの構造を理解する必要がありました。

エラーを表面的に解消するだけでなく、なぜそのエラーが発生しているのかを調べ、問題が発生しない構造へ変更することの重要性を改めて実感しました。

すぐ修正されるかもしれませんが、同じようにCodexを複数のインターフェースから利用したい方や、Linux上でRemote Controlの問題に遭遇している方の参考になれば幸いです。

## 参考資料

- [OpenAI Codex GitHub Repository](https://github.com/openai/codex)
- [Issue #41014: codex\_app MCP override makes CODEX\_APP\_SERVER\_USE\_LOCAL\_DAEMON=1 unreachable](https://github.com/openai/codex/issues/41014)
- [Issue #47425: Desktop app tools fail when attached to the managed App Server daemon](https://github.com/openai/codex/issues/47425)
- [Issue #25914: Document how app-server clients can discover and attach to the active Codex Desktop thread](https://github.com/openai/codex/issues/25914)
- [macOS and Linux: share one Codex app-server between Desktop, CLI and Remote](https://gist.github.com/ale-rinaldi/80f063b60177f1281e219ebd68587a4d)
- [WebSocket Protocol — RFC 6455](https://www.rfc-editor.org/rfc/rfc6455)
- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
