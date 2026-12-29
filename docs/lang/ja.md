<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../branding/xtrim-dark.png">
    <img src="../../branding/xtrim-light.png" width="112" height="112" alt="Xtrim Pro">
  </picture>
</p>

<h1 align="center">Xtrim Pro</h1>

<p align="center" dir="ltr"><a href="../../README.md">English</a> · <a href="../../docs/lang/zh-Hans.md">简体中文</a> · <a href="../../docs/lang/zh-Hant.md">繁體中文</a> · <strong>日本語</strong> · <a href="../../docs/lang/ko.md">한국어</a> · <a href="../../docs/lang/ru.md">Русский</a> · <a href="../../docs/lang/tr.md">Türkçe</a> · <a href="../../docs/lang/vi.md">Tiếng Việt</a> · <a href="../../docs/lang/ar.md">العربية</a> · <a href="../../docs/lang/fa.md">فارسی</a></p>

Mac でプロキシと VPN を切り替え、通信量をリアルタイムで確認して、速度低下の原因を探れます。

Apple シリコン搭載 Mac · macOS 14 以降

<a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest/download/Xtrim-macOS.dmg"><strong>Mac 版をダウンロード（DMG）</strong></a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest">リリースノートとチェックサム</a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/issues">問題を報告</a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../docs/images/hud-dark.png">
  <img src="../../docs/images/hud-light.png" alt="直近 30 秒の送受信速度、ハンドシェイク、接続の復旧履歴">
</picture>

<p align="center"><a href="../../docs/images/hud-motion.mp4">10 秒のデモを見る</a> · 表示はサンプルデータです</p>

## 使い始める

> **インストール前に** — 現在のビルドは Apple Developer ID による署名と Apple の公証を受けていません。ローカルの制御インターフェイスには認証がなく、同じ Mac の他のユーザーやプロセスも接続を操作できます。信頼できる個人用 Mac でのみお使いください。

**Pro v61 で AXIS の個別プロファイルやメッシュを使うには、[Mac 用の Xtrim v65 コマンドラインツール](https://github.com/Zichao-xu/Xtrim/releases/download/v65/xtrim-darwin-arm64.zip) を別途インストールしてください。** 更新時は先に接続を切り、Pro を終了します。[チェックサム](https://github.com/Zichao-xu/Xtrim/releases/download/v65/SHA256SUMS)を確認して ZIP を展開し、展開先で `sudo ./xtrim install` を実行します。mihomo だけを使う場合は不要です。

1. DMG を開き、**Xtrim.app** を「アプリケーション」にドラッグします。初回起動時にバックグラウンドサービスのインストールを許可します。
2. 以下から接続方法を選びます。プロキシ設定または AXIS ネットワークはご自身で用意してください。
3. 「VPN」で接続し、目的のサイトやデバイスにアクセスできることを確認してから、必要に応じて自動接続を有効にします。

| お使いの環境 | 接続方法 |
| --- | --- |
| ルーター上の mihomo、OpenClash、Nikki | 「パネル → 設置 → ルーター」で SSH 経由で設定を同期し、「VPN」で mihomo を選びます。 |
| ペアリング済みの AXIS トンネル | 「配置する」で `.conf` ファイルを読み込み、「VPN」で AXIS を選びます。 ユーザー空間で使う場合、カーネル拡張は不要です。 |
| AXIS メッシュ（試験機能） | [同じ v65 のカーネル拡張](https://github.com/Zichao-xu/Xtrim/releases/download/v65/axis-kext-darwin-arm64.zip)のインストールには Mac のセキュリティ設定を下げる必要があります。先に同梱の説明をお読みください。「VPN → AXIS」でデバイスにアクセスするか、許可されたデバイスをインターネットの出口に指定します。 |

AXIS と mihomo は同時に使えません。AXIS メッシュの出口を経由するのは IPv4 とシステム DNS です。IPv6 は引き続きローカル回線を使います。

<details open>
<summary>v60 内蔵のメッシュから Pro v61 に移行するには</summary>

単体版 Xtrim で参加済みのネットワークはそのまま使えます。Pro v60 内蔵のメッシュだけを使っていた場合は、管理者に新しい招待を依頼し、Xtrim で参加し直してください。管理者は Xtrim でネットワークを作り直し、各デバイスを招待します。

ネットワークを作成または参加すると、Xtrim が自動接続します。Pro で接続する前に Xtrim の通常接続を切るか、`sudo /Library/Xtrim/xtrim down` を実行してください。Pro に切り替えた後は、手動で通常接続を再開するまで、Mac を再起動しても通常接続は無効のままです。

</details>

## 主な機能

| 機能 | 使い方 |
| --- | --- |
| リンクステージ | 直近 30 秒の通信速度、ハンドシェイク、復旧履歴を確認できます。グラフをクリックすると測定値を固定できます。 |
| パネル | プロキシノードを切り替え、ポリシーグループ、サブスクリプション、ドメインルールを確認できます。 |
| 速度測定 | Mac、ルーター、SSH ホストから測定します。iperf3 で 2 台の間のスループットを比較できます。 |
| 守る | 信頼済みのネットワークでは接続せず、外に出ると設定に従って自動接続します。 |
| 純良 | 出口の切り替え中も物理ネットワークインターフェースを保護します。直接接続の例外は、信頼済みのゲートウェイでプロキシの動作を確認できた場合に限ります。 |
| ファイル転送 | LocalSend 対応機器とファイルを送受信できます。受信前に確認を求めます。 |

## よくある質問

<details>
<summary>アプリを終了しても接続が続くのはなぜですか？</summary>

バックグラウンドサービスは独立して動作します。切断して自動接続も止めるには、終了前に「停止」をクリックします。接続状態は Xtrim Pro で確認できます。

</details>

<details>
<summary>更新やアンインストールの方法は？</summary>

- **更新** — 「停止」をクリックして終了し、「アプリケーション」内の Xtrim.app を新版に置き換えます。再起動後、案内に従ってバックグラウンドサービスを更新します。
- **アンインストール** — 切断後、「設置 → バックステージサービス → アンロード」を選んでからアプリを削除します。設定と受信済みのファイルは残ります。

</details>

<details>
<summary>Mac の外部に送信されるデータは？</summary>

設定は Mac に保存されます。接続時は指定したサーバーやコントローラーにアクセスします。プロキシ概要では標準で外部サービスを使い、公開 IP と接続状況を確認します。自動確認は無効にできます。LAN 内の機器はバックグラウンドで検出されます。ファイルの受信は設定で無効にできます。

問題を報告する際は、アプリと macOS のバージョン、再現手順を添えてください。ログから秘密鍵、コントローラーの認証情報、個人のアドレスを削除し、設定ファイル全体の公開は避けてください。

</details>

## 関連リンク

[過去のバージョン](../../docs/releases/README.md) · [旧 Issue 番号の対応表](../../docs/issues.md) · [第三者ライセンスとソースコード](../../components/README.md) · [他の環境向けの Xtrim](https://github.com/Zichao-xu/Xtrim)

Xtrim Pro はクローズドソースのアプリです。このリポジトリでは、アプリのダウンロード、問題の報告、オープンソースコンポーネントのソースコードの入手ができます。
