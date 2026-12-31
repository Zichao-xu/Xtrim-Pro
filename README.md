<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/xtrim-dark.png">
    <img src="branding/xtrim-light.png" width="112" height="112" alt="Xtrim Pro">
  </picture>
</p>

<h1 align="center">Xtrim Pro</h1>

<p align="center" dir="ltr"><strong>English</strong> · <a href="docs/lang/zh-Hans.md">简体中文</a> · <a href="docs/lang/zh-Hant.md">繁體中文</a> · <a href="docs/lang/ja.md">日本語</a> · <a href="docs/lang/ko.md">한국어</a> · <a href="docs/lang/ru.md">Русский</a> · <a href="docs/lang/tr.md">Türkçe</a> · <a href="docs/lang/vi.md">Tiếng Việt</a> · <a href="docs/lang/ar.md">العربية</a> · <a href="docs/lang/fa.md">فارسی</a></p>

Switch between a proxy and a VPN, watch live traffic and find network bottlenecks on your Mac.

Apple silicon · macOS 14 or later

<a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest/download/Xtrim-macOS.dmg"><strong>Download for Mac (DMG)</strong></a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest">Release notes and checksums</a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/issues">Report an issue</a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hud-dark.png">
  <img src="docs/images/hud-light.png" alt="Upload and download speeds, handshakes and connection recovery over the last 30 seconds">
</picture>

<p align="center"><a href="docs/images/hud-motion.mp4">Watch the 10-second demo</a> · Simulated traffic</p>

## Get started

> **Before installing** — This build has no Apple Developer ID signature or notarization. The local control interface does not authenticate callers. Other users or processes on your Mac could control the connection. Use it only on a trusted personal Mac.

**AXIS in Pro v64** requires a separate [Xtrim v65 command-line tool for Mac](https://github.com/Zichao-xu/Xtrim/releases/download/v65/xtrim-darwin-arm64.zip) for both profiles and Mesh. If you’re upgrading, stop the old connection and quit Pro first. Check the [download checksum](https://github.com/Zichao-xu/Xtrim/releases/download/v65/SHA256SUMS), unzip the file and run `sudo ./xtrim install` in the extracted folder. Skip this step if you only use mihomo.

1. Open the DMG and drag **Xtrim.app** to Applications. On first launch, authorize the background service.
2. Choose a setup below. You’ll need your own proxy configuration or AXIS network.
3. Connect in VPN and try the site or device you need. Enable automatic connection only after that works.

| If you have | How to connect |
| --- | --- |
| A router running mihomo, OpenClash or Nikki | Sync the configuration over SSH in Panel → Settings → Router. Select mihomo in VPN. |
| A paired AXIS tunnel | Import your `.conf` file in Profiles. Select AXIS in VPN. Userspace mode works without a kernel extension. |
| An AXIS mesh (experimental) | Install the [matching v65 kernel extension](https://github.com/Zichao-xu/Xtrim/releases/download/v65/axis-kext-darwin-arm64.zip). This requires reduced Mac security. Read the included instructions first. In VPN → AXIS, reach your devices directly or choose an authorized exit. |

Only one of AXIS and mihomo can be active at a time. An AXIS mesh exit routes IPv4 and system DNS. IPv6 stays on your local connection.

<details open>
<summary>Moving from v60 Mesh to Pro v64</summary>

Keep any membership already set up in standalone Xtrim. If you used only the Mesh built into Pro v60, ask for a new invitation and join again in Xtrim. Administrators should recreate the network and invite their devices.

Creating or joining starts Xtrim’s ordinary connection. Stop it in Xtrim or run `sudo /Library/Xtrim/xtrim down` before connecting from Pro. Once Pro takes over, the ordinary connection stays off across reboots until you explicitly start it again.

</details>

## Features

| Tool | What you can do |
| --- | --- |
| Link stage | Review the last 30 seconds of traffic, handshakes and recovery events. Click the graph to pin a sample. |
| Panel | Switch proxy nodes and review policy groups, subscriptions and domain rules. |
| Speed Test | Run tests from your Mac, router or SSH host. Compare throughput between two devices with iperf3. |
| Guard | Stay disconnected on trusted networks and connect automatically elsewhere according to your settings. |
| Purity | Keep protection active on physical network interfaces while switching exits. Only a trusted gateway with a verified proxy can use the direct-access exception. |
| File transfer | Exchange files with LocalSend-compatible devices. Confirm incoming transfers before receiving files. |

## Frequently asked questions

<details>
<summary>Why am I still connected after quitting?</summary>

The background service runs independently. Click Stop before quitting to disconnect and turn off Guard. Check the connection status in Xtrim Pro.

</details>

<details>
<summary>How do I update or uninstall?</summary>

- **Update** — Click Stop and quit. Replace Xtrim.app in Applications, reopen it and follow the prompts to update the background service.
- **Uninstall** — Stop the connection. Choose Settings → Background Service → Uninstall, then remove the app. Your profiles and received files stay on the Mac.

</details>

<details>
<summary>What data leaves my Mac?</summary>

Profiles stay on your Mac. Xtrim contacts the servers and controllers you specify. By default, the proxy overview uses external services to check your public IP and connectivity. You can turn off automatic checks. Device discovery runs on the local network. You can disable file reception in Settings.

When reporting an issue, include the app and macOS versions and steps to reproduce it. Remove private keys, controller secrets and personal addresses from logs. Never post a full configuration.

</details>

## Links

[Past releases](docs/releases/README.md) · [Issue number changes](docs/issues.md) · [Third-party licenses and source](components/README.md) · [Xtrim for other platforms](https://github.com/Zichao-xu/Xtrim)

Xtrim Pro is closed-source software. This repository provides downloads, issue tracking and source code for open-source components.
