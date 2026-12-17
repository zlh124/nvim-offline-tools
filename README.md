# nvim-offline-tools

本仓库是 Neovim 配置的离线工具包，由主配置仓库以 git submodule 方式挂载在
`vendor/offline`，供无法访问外网的服务器使用。

仓库按平台分分支：`linux-x86_64`（默认分支）对应 Linux，`windows-x86_64` 对应 Windows。
Windows 离线安装使用主配置仓库的 `scripts/install-binaries-offline.ps1`。

## 目录内容

- `linux-x86_64/tools.tar.xz.part-00` ~ `part-03`：按文件名顺序拼接后得到完整的
  `tools.tar.xz` 工具归档（约 202MB）。
- `linux-x86_64/tools.tar.xz.sha256`：完整归档的 SHA256，安装脚本会校验。
- `linux-x86_64/versions.txt`：工具固定版本清单。
- `licenses/`：随包分发的第三方许可证全文，以及 npm / Python 传递依赖的
  `PACKAGES.txt` 清单。
- `sources/`：部分工具对应版本的源码归档，用于许可证核对和 MPL-2.0 源码提供。
- `parsers/linux-x86_64/`：10 个 Tree-sitter 解析器二进制、queries 和 parser-info
  版本元数据。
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

## Tree-sitter 解析器

离线包同时包含本配置使用的 10 个 Tree-sitter 解析器，固定在
nvim-treesitter 提交 `4916d6592ede8c07973490d9322f187e07dfefac`，构建时的
Neovim tree-sitter `language_version` 为 15：

| 解析器 | 版本 / 提交 |
|--------|-------------|
| lua | 10fe0054734eec83049514ea2e718b2a56acd0c9 |
| python | v0.25.0 |
| c | ae19b676b13bdcc13b7665397e6d9b14975473dd |
| cpp | 8b5b49eb196bec7040441bee33b2c9a4838d6967 |
| bash | a06c2e4415e9bc0346c6b86d401879ffb44058f7 |
| json | 001c28d7a29832b06b0e831ec77845553c89b56d |
| markdown | f969cd3ae3f9fbd4e43205431d0ae286014c05b5 |
| markdown_inline | f969cd3ae3f9fbd4e43205431d0ae286014c05b5 |
| java | e10607b45ff745f5f876bfa3e94fbcc6b44bdc11 |
| yaml | 4463985dfccc640f3d6991e3396a2047610cf5f8 |

## 安装

在初始化了本子模块的主配置仓库中执行（服务器上不联网）：

```bash
./scripts/install-binaries-offline.sh
```

脚本会把内容解压到
`${NVIM_TOOLS_DIR:-${XDG_DATA_HOME:-$HOME/.local/share}/nvim/tools}`，Neovim 启动时由
`lua/config/path.lua` 把其中的 `bin/` 自动加入 `PATH`。

解析器会安装到
`${XDG_DATA_HOME:-$HOME/.local/share}/nvim/site/{parser,parser-info,queries}`。服务器上的
配置使用 Neovim 内置 tree-sitter，不需要 nvim-treesitter 插件；queries 与 revision 元数据
来自 nvim-treesitter 快照，仅用于固定 parser 版本。

服务器需要提供：

- Linux x86_64、`tar`、`xz`
- Node.js >= 18（prettier / pyright / JSON LSP / YAML LSP）
- Python >= 3.10（black / pytest / debugpy-adapter）

主配置仓库的离线安装说明和许可证索引见其 README 与
`vendor/offline/THIRD_PARTY_NOTICES.md`。
