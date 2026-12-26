<p align="center" dir="ltr"><a href="../../README.md">English</a> · <a href="../../docs/lang/zh-Hans.md">简体中文</a> · <a href="../../docs/lang/zh-Hant.md">繁體中文</a> · <strong>日本語</strong> · <a href="../../docs/lang/ko.md">한국어</a> · <a href="../../docs/lang/ru.md">Русский</a> · <a href="../../docs/lang/tr.md">Türkçe</a> · <a href="../../docs/lang/vi.md">Tiếng Việt</a> · <a href="../../docs/lang/ar.md">العربية</a> · <a href="../../docs/lang/fa.md">فارسی</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../branding/xtrim-dark.png">
    <img src="../../branding/xtrim-light.png" width="112" height="112" alt="Xtrim Pro">
  </picture>
</p>

<h1 align="center">Xtrim Pro</h1>

<p align="center">Mac でプロキシと VPN を切り替え、通信量をリアルタイムで確認して、速度低下の原因を探れます。</p>

<p align="center">
  <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest/download/Xtrim-macOS.dmg"><strong>Mac 版をダウンロード（DMG）</strong></a> ·
  <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest">リリースノートとチェックサム</a> ·
  <a href="https://github.com/Zichao-xu/Xtrim-Pro/issues">問題を報告</a>
</p>

<p align="center">Apple シリコン搭載 Mac · macOS 14 以降</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../docs/images/hud-dark.png">
  <img src="../../docs/images/hud-light.png" alt="直近 30 秒の送受信速度、ハンドシェイク、接続の復旧履歴">
</picture>

<p align="center"><a href="../../docs/images/hud-motion.mp4">10 秒のデモを見る</a> · 表示はサンプルデータです</p>

## 使い始める

> **インストール前に** — 現在のビルドは Apple Developer ID による署名と Apple の公証を受けていません。ローカルの制御インターフェイスには認証がなく、同じ Mac の他のユーザーやプロセスも接続を操作できます。信頼できる個人用 Mac でのみお使いください。

1. DMG を開き、**Xtrim.app** を「アプリケーション」にドラッグします。初回起動時にバックグラウンドサービスのインストールを許可します。
2. 以下から接続方法を選びます。プロキシ設定または AXIS ネットワークはご自身で用意してください。
3. 「VPN」で接続し、目的のサイトやデバイスにアクセスできることを確認してから、必要に応じて自動接続を有効にします。

| お使いの環境 | 接続方法 |
| --- | --- |
| ルーター上の mihomo、OpenClash、Nikki | 「パネル → 設置 → ルーター」で SSH 経由で設定を同期し、「VPN」で mihomo を選びます。 |
| ペアリング済みの AXIS トンネル | 「配置する」で `.conf` ファイルを読み込み、「VPN」で AXIS を選びます。 |
| AXIS メッシュ（試験機能） | 対応するカーネル拡張をインストールし、「VPN → AXIS」を開きます。メッシュ内の機器にアクセスするか、1 台をインターネットの出口に指定できます。 |

AXIS と mihomo は同時に使えません。AXIS メッシュの出口を経由するのは IPv4 とシステム DNS です。IPv6 は引き続きローカル回線を使います。

<details>
<summary>v60 で AXIS メッシュを使うには何が必要ですか？</summary>

v60 には AXIS v27 エンジンが含まれています。メッシュには別途 [Apple シリコン用カーネル拡張](https://github.com/Zichao-xu/Xtrim-Pro/releases/tag/v56)が必要です。インストールには Mac のセキュリティ設定を下げる必要があるため、先に同梱の説明をお読みください。mihomo だけを使う場合は不要です。

</details>

## 主な機能

| 機能 | 使い方 |
| --- | --- |
| リンクステージ | 直近 30 秒の通信速度、ハンドシェイク、復旧履歴を確認できます。グラフをクリックすると測定値を固定できます。 |
| パネル | プロキシノードを切り替え、ポリシーグループ、サブスクリプション、ドメインルールを確認できます。 |
| 速度測定 | Mac、ルーター、SSH ホストから測定します。iperf3 で 2 台の間のスループットを比較できます。 |
| 守る | 信頼済みのネットワークでは接続せず、外に出ると設定に従って自動接続します。 |
| 純良 | 出口がない場合、中国の IP アドレス帯、LAN、許可リストへの通信のみ通します。ゲートウェイで透過プロキシを検出すると、保護が待機状態のままになる場合があります。 |
| ファイル転送 | LocalSend 対応機器とファイルを送受信できます。受信前に確認を求めます。 |

## よくある質問

<details>
<summary>アプリを終了しても接続が続くのはなぜですか？</summary>

バックグラウンドサービスは独立して動作します。切断して自動接続も止めるには、終了前に「停止」をクリックします。接続状態は Xtrim で確認できます。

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
