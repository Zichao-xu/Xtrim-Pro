<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../branding/xtrim-dark.png">
    <img src="../../branding/xtrim-light.png" width="112" height="112" alt="Xtrim Pro">
  </picture>
</p>

<h1 align="center">Xtrim Pro</h1>

<p align="center" dir="ltr"><a href="../../README.md">English</a> · <a href="../../docs/lang/zh-Hans.md">简体中文</a> · <strong>繁體中文</strong> · <a href="../../docs/lang/ja.md">日本語</a> · <a href="../../docs/lang/ko.md">한국어</a> · <a href="../../docs/lang/ru.md">Русский</a> · <a href="../../docs/lang/tr.md">Türkçe</a> · <a href="../../docs/lang/vi.md">Tiếng Việt</a> · <a href="../../docs/lang/ar.md">العربية</a> · <a href="../../docs/lang/fa.md">فارسی</a></p>

在 Mac 上切換代理伺服器與 VPN，查看即時流量，找出網路瓶頸。

Apple 晶片（M 系列） · macOS 14 或以上版本

<a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest/download/Xtrim-macOS.dmg"><strong>下載 Mac 版（DMG）</strong></a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest">更新說明與校驗碼</a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/issues">回報問題</a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../docs/images/hud-dark.png">
  <img src="../../docs/images/hud-light.png" alt="最近 30 秒的上傳與下載速率、交握及連線復原記錄">
</picture>

<p align="center"><a href="../../docs/images/hud-motion.mp4">觀看 10 秒示範</a> · 畫面使用模擬資料</p>

## 開始使用

> **安裝前請留意**　目前版本尚未以 Apple Developer ID 簽署，也未經 Apple 公證。本機控制介面不驗證呼叫者身分，其他使用者或程式也可能控制連線。建議只在可信任的個人 Mac 上使用。

**Pro v61 的 AXIS 獨立設定和組網都需要另行安裝 [Xtrim v65 的 Mac 命令列程式](https://github.com/Zichao-xu/Xtrim/releases/download/v65/xtrim-darwin-arm64.zip)。** 升級前請先中斷舊連線並結束 Pro。核對[檢查碼](https://github.com/Zichao-xu/Xtrim/releases/download/v65/SHA256SUMS)，解壓縮後在程式所在目錄執行 `sudo ./xtrim install`。只使用 mihomo 可略過這一步。

1. 開啟 DMG，將 **Xtrim.app** 拖入「應用程式」。首次啟動時，依提示授權安裝背景服務。
2. 依下表選擇連線方式。請自備代理設定或 AXIS 網路。
3. 在「VPN」中連線，試著開啟目標網站或存取裝置。確認可用後，再視需要開啟自動連線。

| 現有環境 | 連線方式 |
| --- | --- |
| 路由器上的 mihomo、OpenClash 或 Nikki | 在「面板 → 設置 → 路由器」透過 SSH 同步設定，再到「VPN」選擇 mihomo。 |
| 已配對的 AXIS 通道 | 在「配置」匯入 `.conf` 檔案，再到「VPN」選擇 AXIS。 使用者模式無需安裝核心延伸功能。 |
| AXIS 組網（實驗性） | 安裝[同版 v65 核心延伸功能](https://github.com/Zichao-xu/Xtrim/releases/download/v65/axis-kext-darwin-arm64.zip)需要降低 Mac 的系統安全性，請先閱讀隨附說明。在「VPN → AXIS」存取組網裝置，或選擇已獲授權的裝置作為網際網路出口。 |

AXIS 和 mihomo 每次只能啟用一個。AXIS 組網出口會接管 IPv4 和系統 DNS，IPv6 仍使用本機網路。

<details open>
<summary>從 v60 內建組網升級至 Pro v61</summary>

若已透過獨立的 Xtrim 加入網路，可沿用現有成員資格。若僅使用過 Pro v60 內建組網，請向管理員索取新邀請，並在 Xtrim 中重新加入。原網路的管理員需在 Xtrim 中重新建立網路並邀請裝置。

建立或加入網路後，Xtrim 會自動連線。透過 Pro 連線前，請先在 Xtrim 中中斷一般連線，或執行 `sudo /Library/Xtrim/xtrim down`。Pro 接管後，即使重新開機，一般連線也會保持停用，直到你再次手動啟用。

</details>

## 常用功能

| 功能 | 用途 |
| --- | --- |
| 鏈路舞台 | 回顧最近 30 秒的收發速率、交握和連線復原記錄。按一下曲線可固定取樣點。 |
| 面板 | 切換代理節點，查看策略群組、訂閱和網域規則。 |
| 測速 | 從 Mac、路由器或 SSH 主機測速，用 iperf3 比較兩台裝置間的傳輸量。 |
| 守護 | 在信任的網路中保持中斷，離開後依設定自動連線。 |
| 純良 | 切換出口期間，實體網路介面仍受保護。只有受信任且已確認代理可用的閘道器，才能透過例外規則直接連線。 |
| 區域網路傳輸 | 與相容於 LocalSend 的裝置互傳檔案，接收前需確認。 |

## 常見問題

<details>
<summary>為什麼結束應用程式後仍保持連線？</summary>

背景服務會獨立運作。如要中斷連線並關閉守護，請先按「停止」再結束。可在 Xtrim Pro 查看連線狀態。

</details>

<details>
<summary>如何更新或移除？</summary>

- **更新**　按「停止」並結束程式，用新版取代「應用程式」中的 Xtrim.app。重新開啟後，依提示更新背景服務。
- **移除**　先中斷連線，在「設置 → 後台服務」按「卸載」，再移除應用程式。設定與已接收的檔案會保留。

</details>

<details>
<summary>哪些資料會離開本機？</summary>

設定保存在本機。連線時會存取你指定的伺服器與控制器。代理概覽預設透過外部服務查詢公用 IP 並測試連線，可關閉自動偵測。背景服務會在區域網路尋找裝置，可在設定中關閉檔案接收。

回報問題時，請附上應用程式版本、macOS 版本和重現步驟。請先移除記錄中的私密金鑰、控制器密鑰與個人位址，勿上傳完整設定。

</details>

## 相關連結

[歷史版本](../../docs/releases/README.md) · [舊問題編號對照](../../docs/issues.md) · [第三方授權與原始碼](../../components/README.md) · [跨平台版 Xtrim](https://github.com/Zichao-xu/Xtrim)

Xtrim Pro 是閉源軟體。本儲存庫提供應用程式下載、問題回報及開源元件的原始碼。
