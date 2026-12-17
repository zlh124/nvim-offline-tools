# nvim-offline-tools（Windows x86_64）

本仓库是 Neovim 配置的离线工具包，由主配置仓库以 git submodule 方式挂载在
`vendor/offline`，供无法访问外网的 Windows x86_64 服务器使用。

仓库按平台分分支：`linux-x86_64`（默认分支）对应 Linux，`windows-x86_64` 对应 Windows。

## 目录内容

- `windows-x86_64/tools.zip.part-00` ~ `part-02`：按文件名顺序拼接后得到完整的
  `tools.zip` 工具归档（约 180MB）。
- `windows-x86_64/tools.zip.sha256`：完整归档的 SHA256，安装脚本会校验。
- `windows-x86_64/versions.txt`：工具固定版本清单。
- `licenses/`：随包分发的第三方许可证全文，以及 npm / Python 传递依赖的
  `PACKAGES.txt` 清单。
- `sources/`：部分工具对应版本的源码归档，用于许可证核对和 MPL-2.0 源码提供。
- `parsers/windows-x86_64/`：10 个 Tree-sitter 解析器 DLL、queries 和 parser-info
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

`tools.zip` 中的 `bin/` 同时包含本地可执行文件（`.exe`）和 Node / Python 工具的
`.cmd` 包装脚本；工具的实际文件位于 `npm/`、`python-packages/`、`clangd/`、
`lua-language-server/`、`codelldb/` 等目录中。

## Tree-sitter 解析器

离线包同时包含本配置使用的 10 个 Tree-sitter 解析器，固定在
nvim-treesitter 提交 `4916d6592ede8c07973490d9322f187e07dfefac`，queries 和 revision
元数据来自该快照。解析器使用 llvm-mingw clang 23.1.8（x86_64-w64-windows-gnu，
UCRT）从对应源码交叉编译为 Windows DLL：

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

在初始化了本子模块的主配置仓库中，先将子模块切到 Windows 分支，然后执行（服务器上不联网）：

```powershell
git -C vendor/offline fetch origin windows-x86_64
git -C vendor/offline checkout windows-x86_64
.\scripts\install-binaries-offline.ps1
```

脚本会：

- 校验并拼接 `windows-x86_64/tools.zip.part-*`，解压工具到
  `%LOCALAPPDATA%\nvim-data\tools`（如果设置了 `XDG_DATA_HOME`，则为
  `%XDG_DATA_HOME%\nvim\tools`；也可用 `NVIM_TOOLS_DIR` 覆盖）。
- 把解析器 DLL、queries 和 parser-info 安装到
  `%LOCALAPPDATA%\nvim-data\site\{parser,parser-info,queries}`
  （或 `%XDG_DATA_HOME%\nvim\site`）。
- 将 `licenses/`、`sources/` 和 `THIRD_PARTY_NOTICES.md` 复制到工具目录。

如果工具目录已存在，脚本会拒绝覆盖，直到使用 `-Force` 参数；此时旧目录会先被备份。

Neovim 启动时由 `lua/config/path.lua` 把工具目录中的 `bin\` 自动加入 `PATH`。

服务器需要提供：

- Windows 10 或更高版本，x86_64
- PowerShell 5.1+
- Node.js >= 18（prettier / pyright / JSON LSP / YAML LSP）
- Python >= 3.10（black / pytest / debugpy-adapter）

主配置仓库的离线安装说明和许可证索引见其 README 与
`vendor/offline/THIRD_PARTY_NOTICES.md`。
