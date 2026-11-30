# Muse Link 運用手順書（エージェント向け）

Muse Link は、ユーザーの Windows PC 上の土台フォルダで Muse が作業できるようにする連携プラグインです。これは公式アプリではありません（個人制作・非公式）。

## 接続仕様

- 方式: Tailscale ＋ Windows 標準 OpenSSH サーバー
- PC 側の接続専用ユーザー: muselink
- 土台フォルダ: C:\MuseWorkspaces（この中だけが作業範囲）
- 認証: SSH 公開鍵認証。エージェントごとに自分の鍵ペアを持ち、公開鍵だけを PC に登録する
- PC 側の authorized_keys の実体: C:\ProgramData\MuseLink\authorized_keys（sshd_config の Match User muselink で指定。ユーザー側の .ssh\authorized_keys にも同じ鍵が入る）
- 診断ログ: C:\ProgramData\MuseLink\logs\ および C:\ProgramData\MuseLink\setup.log
- 動作条件: ユーザーの PC で Muse 本体アプリが起動している間だけ Link エージェントが動く。本体を閉じると Link も止まる

## 日々の使い方

- 作業は土台フォルダの中のプロジェクトフォルダ単位で行う。
- 接続できない時は、まず本体アプリと Link が起動しているか、次に Tailscale が両側で接続中かをユーザーに確認する。
- 大きなファイルの転送や長時間のコマンドは、接続が Wi-Fi やスリープで切れる可能性を前提に、再開できる単位に分ける。

## 鍵の取り消し

- 連携をやめる場合は、Muse Link の「鍵を取り消す（revoke）」で authorized_keys が削除され、専用ユーザー muselink が無効化される。土台フォルダの中身と Tailscale / OpenSSH 自体は残る。
- エージェント側の記録（メモリ・コネクタドキュメント）も、取り消しが確認できたら「接続終了」として更新する。

## トラブル切り分けの順番

1. 本体アプリと Link が起動しているか（トレイに常駐しているか）
2. Tailscale が PC 側とエージェント側の両方で接続中か、新規端末の承認待ちになっていないか
3. sshd サービスが起動しているか（セットアップログ C:\ProgramData\MuseLink\setup.log を確認）
4. 公開鍵が C:\ProgramData\MuseLink\authorized_keys に登録されているか
5. 土台フォルダ C:\MuseWorkspaces が存在し、muselink に権限があるか

## 初期設定がまだの場合

プラグイン同梱の setup/AGENT_SETUP_PROMPT.txt が初期設定プロンプトです。本体アプリのプラグイン管理にある「初期設定」ボタンから開始できます。
