# nvim-offline-tools（Linux arm64）

主配置仓库的 Linux arm64 离线工具包，通过 `vendor/offline` 子模块使用，适用于无法访问外网的 Linux arm64 服务器。

当前分支为 `linux-arm64`；`linux-x86_64` 为默认分支，`windows-x86_64` 为 Windows 分支。

## 主要内容

- Linux arm64 版 LSP、格式化、调试适配器、搜索和终端工具
- 12 个 Tree-sitter 解析器及 queries
- 许可证、源码归档和版本清单

工具版本见 `linux-arm64/versions.txt`，解析器版本见 `parsers/linux-arm64/versions.txt`；许可证见
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 使用方法

在联网机器上切换分支：

```bash
git -C vendor/offline fetch origin linux-arm64
git -C vendor/offline checkout linux-arm64
```

复制到 Linux arm64 服务器后，在主配置仓库根目录执行：

```bash
./scripts/install-binaries-offline.sh
```

## 环境要求

- Linux arm64（aarch64）、`tar`、`xz`
- Node.js >= 18、Python >= 3.10（运行时由服务器提供）
- 离线包不包含 Neovim 本体、lazy.nvim 插件目录以及 Node.js / Python 运行时
- 工具安装到 Neovim 的 `stdpath("data")/tools`，解析器安装到 `stdpath("data")/site`，配置文件会自动加入 PATH
- 目标工具目录已存在时默认拒绝覆盖；使用 `--force` 备份后重装
