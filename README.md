# nvim-offline-tools（Windows x86_64）

主配置仓库的 Windows x86_64 离线工具包，通过 `vendor/offline` 子模块使用，适用于无法访问外网的 Windows 服务器。

当前分支为 `windows-x86_64`；其他平台：`linux-x86_64`（默认分支）、`linux-arm64`。

## 主要内容

- Windows 版 LSP、格式化、调试适配器、搜索和终端工具
- 10 个 Tree-sitter 解析器（DLL）及 queries
- 许可证、源码归档和版本清单

工具版本见 `windows-x86_64/versions.txt`，解析器版本见 `parsers/windows-x86_64/versions.txt`；许可证见
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 使用方法

在联网机器上切换分支：

```powershell
git -C vendor/offline fetch origin windows-x86_64
git -C vendor/offline checkout windows-x86_64
```

复制到 Windows 服务器后，在主配置仓库根目录执行：

```powershell
.\scripts\install-binaries-offline.ps1
```

## 环境要求

- Windows 10+ x86_64、PowerShell 5.1+
- Node.js >= 18、Python >= 3.10（运行时由服务器提供）
- 离线包不包含 Neovim 本体、lazy.nvim 插件目录以及 Node.js / Python 运行时
- 工具安装到 Neovim 的 `stdpath("data")/tools`，解析器安装到 `stdpath("data")/site`，配置文件会自动加入 PATH
- 目标工具目录已存在时默认拒绝覆盖；使用 `-Force` 备份后重装
