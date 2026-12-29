<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../branding/xtrim-dark.png">
    <img src="../../branding/xtrim-light.png" width="112" height="112" alt="Xtrim Pro">
  </picture>
</p>

<h1 align="center">Xtrim Pro</h1>

<p align="center" dir="ltr"><a href="../../README.md">English</a> · <strong>简体中文</strong> · <a href="../../docs/lang/zh-Hant.md">繁體中文</a> · <a href="../../docs/lang/ja.md">日本語</a> · <a href="../../docs/lang/ko.md">한국어</a> · <a href="../../docs/lang/ru.md">Русский</a> · <a href="../../docs/lang/tr.md">Türkçe</a> · <a href="../../docs/lang/vi.md">Tiếng Việt</a> · <a href="../../docs/lang/ar.md">العربية</a> · <a href="../../docs/lang/fa.md">فارسی</a></p>

在 Mac 上切换代理与 VPN，查看实时流量，排查网络瓶颈。

Apple 芯片（M 系列） · macOS 14 及以上

<a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest/download/Xtrim-macOS.dmg"><strong>下载 Mac 版（DMG）</strong></a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest">更新说明与校验值</a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/issues">反馈问题</a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../docs/images/hud-dark.png">
  <img src="../../docs/images/hud-light.png" alt="链路舞台显示最近 30 秒的收发速率、握手和连接恢复记录">
</picture>

<p align="center"><a href="../../docs/images/hud-motion.mp4">观看 10 秒演示</a> · 图中使用模拟数据</p>

## 开始使用

> **安装前请留意**　当前版本尚未使用 Apple Developer ID 签名和公证。本机控制接口未验证调用者身份，其他本机用户或进程也可能控制连接。建议只在可信的个人 Mac 上使用。

**Pro v63 的 AXIS 独立配置和组网都需要另装 [Xtrim v65 的 Mac 命令行程序](https://github.com/Zichao-xu/Xtrim/releases/download/v65/xtrim-darwin-arm64.zip)。** 升级前请先断开旧连接并退出 Pro。核对[校验和](https://github.com/Zichao-xu/Xtrim/releases/download/v65/SHA256SUMS)，解压后在程序所在目录运行 `sudo ./xtrim install`。只用 mihomo 可跳过这一步。

1. 打开 DMG，将 **Xtrim.app** 拖入「应用程序」。首次启动时，按提示授权安装后台服务。
2. 按下表选择一种连接方式。你需要自备代理配置或 AXIS 网络。
3. 在「VPN」中连接，访问目标网站或设备，确认可用后再按需开启自动连接。

| 你已有的网络 | 如何连接 |
| --- | --- |
| 路由器上的 mihomo、OpenClash 或 Nikki | 在「面板 → 设置 → 路由器」通过 SSH 同步配置，再到「VPN」选择 mihomo。 |
| 已配对的 AXIS 隧道 | 在「配置」导入 `.conf` 文件，再到「VPN」选择 AXIS。 用户态无需安装内核扩展。 |
| AXIS 组网（实验性） | 安装[同版 v65 内核扩展](https://github.com/Zichao-xu/Xtrim/releases/download/v65/axis-kext-darwin-arm64.zip)需要降低 Mac 的系统安全性，请先阅读包内说明。在「VPN → AXIS」中访问组网设备，或选择获授权的设备作为上网出口。 |

AXIS 和 mihomo 一次只能启用一个。当前 AXIS 组网出口接管 IPv4 和系统 DNS，IPv6 仍走本地网络。

<details open>
<summary>从 v60 内置组网升级到 Pro v63</summary>

已通过独立的 Xtrim 加入网络，可沿用现有成员资格。只用过 Pro v60 内置组网的用户，需要向管理员索取新邀请并在 Xtrim 中重新加入。原网络的管理员需在 Xtrim 中重新建网并邀请设备。

建网或加入后，Xtrim 会自动连接。用 Pro 连接前，先在 Xtrim 中断开普通连接，或运行 `sudo /Library/Xtrim/xtrim down`。Pro 接管后，即使 Mac 重启，普通连接也会保持关闭，直到你手动开启。

</details>

## 常用功能

| 入口 | 用途 |
| --- | --- |
| 链路舞台 | 回看最近 30 秒的收发速率、握手和恢复记录。点击曲线可固定某次采样。 |
| 面板 | 切换代理节点，查看策略组、订阅和域名规则。 |
| 测速 | 从 Mac、路由器或 SSH 主机发起测速，用 iperf3 比较两台设备间的吞吐量。 |
| 守护 | 在受信任网络中保持断开，离开后按设置自动连接。 |
| 纯良 | 切换出口期间，物理网卡继续受保护。只有受信任且已确认代理可用的网关才能按例外规则直连。 |
| 局域网传输 | 与兼容 LocalSend 的设备互传文件，接收前需要确认。 |

## 常见问题

<details>
<summary>为什么退出应用后仍然连接？</summary>

后台服务独立运行。要断开连接并关闭自动守护，请先在应用内点「停止」，再退出。连接状态在 Xtrim Pro 内查看。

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

Xtrim Pro 是闭源软件。本仓库提供应用下载、问题反馈和开源组件源码。
