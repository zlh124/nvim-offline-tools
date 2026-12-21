# nvim-offline-tools

主配置仓库的离线工具包，通过 `vendor/offline` 子模块使用，适用于无法访问外网的服务器。

仓库按平台分分支：

- `linux-x86_64`（默认分支）
- `linux-arm64`
- `windows-x86_64`

## 主要内容

- 对应平台的 LSP、格式化、调试适配器、搜索和终端工具
- 10 个 Tree-sitter 解析器及 queries
- 许可证、源码归档和版本清单

工具版本见 `<platform>/versions.txt`，解析器版本见 `parsers/<platform>/versions.txt`；许可证见
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 使用方法

### Linux x86_64

在主配置仓库根目录执行：

```bash
./scripts/install-binaries-offline.sh
```

### Linux arm64

先切换分支，然后在主配置仓库根目录执行：

```bash
git -C vendor/offline fetch origin linux-arm64
git -C vendor/offline checkout linux-arm64
./scripts/install-binaries-offline.sh
```

### Windows

先切换分支，然后在主配置仓库根目录执行：

```powershell
git -C vendor/offline fetch origin windows-x86_64
git -C vendor/offline checkout windows-x86_64
.\scripts\install-binaries-offline.ps1
```

### 说明

- 需要 Node.js >= 18 和 Python >= 3.10，运行时由服务器提供。
- Linux 需要 x86_64 或 arm64、`tar`、`xz`；Windows 需要 Windows 10+ x86_64、PowerShell 5.1+。
- 工具安装到 Neovim 的 `stdpath("data")/tools`，解析器安装到 `stdpath("data")/site`，配置文件会自动把工具的 `bin` 目录加入 PATH。
- 离线包不包含 Neovim 本体、lazy.nvim 插件目录以及 Node.js / Python 运行时。
- 目标工具目录已存在时默认拒绝覆盖；Linux 使用 `--force`，Windows 使用 `-Force` 备份后重装。
