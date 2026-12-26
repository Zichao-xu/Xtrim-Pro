<p align="center" dir="ltr"><a href="../../README.md">English</a> · <strong>简体中文</strong> · <a href="../../docs/lang/zh-Hant.md">繁體中文</a> · <a href="../../docs/lang/ja.md">日本語</a> · <a href="../../docs/lang/ko.md">한국어</a> · <a href="../../docs/lang/ru.md">Русский</a> · <a href="../../docs/lang/tr.md">Türkçe</a> · <a href="../../docs/lang/vi.md">Tiếng Việt</a> · <a href="../../docs/lang/ar.md">العربية</a> · <a href="../../docs/lang/fa.md">فارسی</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../branding/xtrim-dark.png">
    <img src="../../branding/xtrim-light.png" width="112" height="112" alt="Xtrim Pro">
  </picture>
</p>

<h1 align="center">Xtrim Pro</h1>

<p align="center">在 Mac 上切换代理与 VPN，查看实时流量，排查网络瓶颈。</p>

<p align="center">
  <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest/download/Xtrim-macOS.dmg"><strong>下载 Mac 版（DMG）</strong></a> ·
  <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest">更新说明与校验值</a> ·
  <a href="https://github.com/Zichao-xu/Xtrim-Pro/issues">反馈问题</a>
</p>

<p align="center">Apple 芯片（M 系列） · macOS 14 及以上</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../docs/images/hud-dark.png">
  <img src="../../docs/images/hud-light.png" alt="链路舞台显示最近 30 秒的收发速率、握手和连接恢复记录">
</picture>

<p align="center"><a href="../../docs/images/hud-motion.mp4">观看 10 秒演示</a> · 图中使用模拟数据</p>

## 开始使用

> **安装前请留意**　当前版本尚未使用 Apple Developer ID 签名和公证。本机控制接口未验证调用者身份，其他本机用户或进程也可能控制连接。建议只在可信的个人 Mac 上使用。

1. 打开 DMG，将 **Xtrim.app** 拖入「应用程序」。首次启动时，按提示授权安装后台服务。
2. 按下表选择一种连接方式。你需要自备代理配置或 AXIS 网络。
3. 在「VPN」中连接，访问目标网站或设备，确认可用后再按需开启自动连接。

| 你已有的网络 | 如何连接 |
| --- | --- |
| 路由器上的 mihomo、OpenClash 或 Nikki | 在「面板 → 设置 → 路由器」通过 SSH 同步配置，再到「VPN」选择 mihomo。 |
| 已配对的 AXIS 隧道 | 在「配置」导入 `.conf` 文件，再到「VPN」选择 AXIS。 |
| AXIS 组网（实验性） | 安装匹配的内核扩展后，在「VPN → AXIS」查看设备。可以只访问组网设备，也可以选一台作为上网出口。 |

AXIS 和 mihomo 一次只能启用一个。当前 AXIS 组网出口接管 IPv4 和系统 DNS，IPv6 仍走本地网络。

<details>
<summary>v60 使用 AXIS 组网需要安装什么？</summary>

v60 已内置 AXIS v27 引擎。组网还需要[配套的 Apple 芯片内核扩展](https://github.com/Zichao-xu/Xtrim-Pro/releases/tag/v56)。安装扩展需要降低 Mac 的系统安全设置，请先阅读包内说明。只使用 mihomo 时无需安装扩展。

</details>

## 常用功能

| 入口 | 用途 |
| --- | --- |
| 链路舞台 | 回看最近 30 秒的收发速率、握手和恢复记录。点击曲线可固定某次采样。 |
| 面板 | 切换代理节点，查看策略组、订阅和域名规则。 |
| 测速 | 从 Mac、路由器或 SSH 主机发起测速，用 iperf3 比较两台设备间的吞吐量。 |
| 守护 | 在受信任网络中保持断开，离开后按设置自动连接。 |
| 纯良 | 没有可用出口时，只放行中国 IP 地址段、局域网和放行名单中的流量。检测到网关透明代理时也可能保持休眠。 |
| 局域网传输 | 与兼容 LocalSend 的设备互传文件，接收前需要确认。 |

## 常见问题

<details>
<summary>为什么退出应用后仍然连接？</summary>

后台服务独立运行。要断开连接并关闭自动守护，请先在应用内点「停止」，再退出。连接状态在 Xtrim 内查看。

</details>

<details>
<summary>如何更新或卸载？</summary>

- **更新**　先点「停止」并退出，再用新版替换「应用程序」中的 Xtrim.app。重新打开后，按提示更新后台服务。
- **卸载**　先停止连接，在「设置 → 后台服务」中点「卸载」，再移除应用。用户配置和已接收的文件会保留。

</details>

<details>
<summary>哪些数据会离开本机？</summary>

配置保存在本机。连接时会访问你指定的服务器和控制器。代理概览默认通过外部服务查询公网 IP、检测连通性，可以关闭自动检测。后台会在局域网内发现设备，可在设置中关闭文件接收。

反馈问题时，请附上应用版本、macOS 版本和复现步骤。请先从日志中移除私钥、控制器密钥和个人地址，勿上传完整配置。

</details>

## 相关链接

[历史版本](../../docs/releases/README.md) · [旧问题编号对照](../../docs/issues.md) · [第三方许可与对应源码](../../components/README.md) · [跨平台版 Xtrim](https://github.com/Zichao-xu/Xtrim)

Xtrim Pro 后续版本的自有代码闭源开发。旧版已授予的 Apache 2.0 许可继续有效。
