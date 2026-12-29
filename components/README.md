# Xtrim Pro 组件与许可

Xtrim Pro 的自有应用代码采用闭源开发。此页列出历史授权和随应用分发的组件许可。

先前按 [Apache 2.0](Apache-2.0.txt) 发布的应用代码保留原授权。第三方组件适用各自许可。历史版的 AXIS 组件见 [MIT 许可](AXIS-MIT.txt) 及 [AXIS 源码](https://github.com/Zichao-xu/AXIS)。

## mihomo

内置的 mihomo 作为独立进程运行，按 [GPLv3](mihomo/LICENSE) 分发。以下文件可免费取得，构建需要 Git、Go 和 macOS 构建工具。

- [基础源码](mihomo/aa0b5220.tar.gz) 来自 [Zichao-xu/mihomo](https://github.com/Zichao-xu/mihomo/tree/aa0b522050d9a03973b176ee3c35d5324772b015)，含 Go 依赖清单。
- [v42 至 v52](mihomo/v42-v52) 使用基础版本和对应脚本。
- [v53 至 v63](mihomo/v53-v60) 使用 MASQUE 补丁、适配的网络栈和对应脚本。构建时移除 WireGuard 出站。v61 和 v63 继续使用相同的补丁和构建脚本，另提供[对应组件源码包](https://github.com/Zichao-xu/Xtrim-Pro/releases/download/v63/OpenSource.tar.gz)。

在相应版本目录中执行以下命令。脚本按固定提交提取基础源码，生成的可执行文件位于输出目录的 internal/mihomo/bin 下。

```sh
out=$(mktemp -d)
bash build-mihomo.sh "$out"
test -x "$out/internal/mihomo/bin/mihomo-darwin-arm64"
```

也可解压基础源码，按脚本中的补丁和 Go 构建步骤手动编译。历史版本的构建日期可能不同。

## 其他依赖

- [Go 许可](Go.txt) 和 [Go 模块声明](Go-modules.txt) 对应当前 Mac 后台服务与命令行程序。
- [HCL v1.0.0 源码](hcl-v1.0.0.tar.gz) 按 MPL 2.0 提供，未作修改。
- 测速工具使用 [iperf3](https://github.com/esnet/iperf/blob/master/LICENSE) 的[预构建版本](https://github.com/userdocs/iperf3-static/releases/tag/3.22)。
