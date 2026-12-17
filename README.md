# nvim-offline-tools

本仓库是 Neovim 配置的离线工具包，由主配置仓库以 git submodule 方式挂载在
`vendor/offline`，供无法访问外网的服务器使用。

## 目录内容

- `linux-x86_64/tools.tar.xz.part-00` ~ `part-03`：按文件名顺序拼接后得到完整的
  `tools.tar.xz` 工具归档（约 202MB）。
- `linux-x86_64/tools.tar.xz.sha256`：完整归档的 SHA256，安装脚本会校验。
- `linux-x86_64/versions.txt`：工具固定版本清单。
- `licenses/`：随包分发的第三方许可证全文，以及 npm / Python 传递依赖的
  `PACKAGES.txt` 清单。
- `sources/`：部分工具对应版本的源码归档，用于许可证核对和 MPL-2.0 源码提供。
- `THIRD_PARTY_NOTICES.md`：第三方软件声明。

## 工具清单

| 工具 | 版本 | 运行时依赖 |
|------|------|------------|
| pyright | 1.1.414 | Node.js >= 18 |
| vscode-json-language-server | 4.10.0 | Node.js >= 18 |
| yaml-language-server | 1.25.0 | Node.js >= 18 |
| prettier | 3.10.3 | Node.js >= 18 |
| black | 26.10.1 | Python >= 3.10 |
| pytest | 9.2.0 | Python >= 3.10 |
| debugpy-adapter | 1.8.22 | Python >= 3.10 |
| clangd | 23.1.0 | 无额外运行时 |
| clang-format | 23.1.5 | 无额外运行时 |
| ruff | 0.17.7 | 无额外运行时 |
| lua-language-server | 3.19.4 | 无额外运行时 |
| taplo | 0.10.0 | 无额外运行时 |
| typos-lsp | 0.1.59 | 无额外运行时 |
| codelldb | 1.12.3 | 无额外运行时 |
| lazygit | 0.68.0 | 无额外运行时 |
| stylua | 2.7.0 | 无额外运行时 |
| jq | 1.8.2 | 无额外运行时 |
| shfmt | 3.15.0 | 无额外运行时 |
| ripgrep | 16.0.0 | 无额外运行时 |
| fd | 10.5.2 | 无额外运行时 |

## 安装

在初始化了本子模块的主配置仓库中执行（服务器上不联网）：

```bash
./scripts/install-binaries-offline.sh
```

脚本会把内容解压到
`${NVIM_TOOLS_DIR:-${XDG_DATA_HOME:-$HOME/.local/share}/nvim/tools}`，Neovim 启动时由
`lua/config/path.lua` 把其中的 `bin/` 自动加入 `PATH`。

服务器需要提供：

- Linux x86_64、`tar`、`xz`
- Node.js >= 18（prettier / pyright / JSON LSP / YAML LSP）
- Python >= 3.10（black / pytest / debugpy-adapter）

主配置仓库的离线安装说明和许可证索引见其 README 与
`vendor/offline/THIRD_PARTY_NOTICES.md`。
