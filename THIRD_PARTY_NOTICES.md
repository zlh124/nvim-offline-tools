# 第三方软件声明

本分支（windows-x86_64）是 Neovim 配置使用的 Windows x86_64 离线工具包，包含按上游
许可证再分发的第三方工具和 Tree-sitter 解析器。它们仍归各自作者所有，并继续适用各自的许可证；这些许可证不适用于
配置仓库自己的 Lua 配置代码。

## 随离线包分发的工具

| 工具 | 版本 | 许可证 | 上游 | 许可证文本 |
|------|------|--------|------|------------|
| pyright | 1.1.414 | MIT | <https://github.com/microsoft/pyright> | `licenses/tools/pyright/LICENSE.txt` |
| lua-language-server | 3.19.4 | MIT | <https://github.com/LuaLS/lua-language-server> | `licenses/tools/lua-language-server/LICENSE` |
| clangd | 23.1.7 | Apache-2.0 WITH LLVM-exception | <https://github.com/clangd/clangd> | `licenses/tools/clangd/LICENSE.TXT` |
| vscode-json-language-server（vscode-langservers-extracted） | 4.10.0 | MIT | <https://github.com/hrsh7th/vscode-langservers-extracted> | `licenses/tools/vscode-langservers-extracted/LICENSE` |
| yaml-language-server | 1.25.0 | MIT | <https://github.com/redhat-developer/yaml-language-server> | `licenses/tools/yaml-language-server/LICENSE` |
| taplo | 0.10.0 | MIT | <https://github.com/tamasfe/taplo> | `licenses/tools/taplo/LICENSE` |
| typos-lsp | 0.1.59 | MIT | <https://github.com/tekumara/typos-lsp> | `licenses/tools/typos-lsp/LICENSE` |
| clang-format | 23.1.5 | Apache-2.0 WITH LLVM-exception | <https://github.com/llvm/llvm-project> | `licenses/tools/clang-format/LICENSE.md` |
| codelldb | 1.12.3 | MIT；内含 LLDB（Apache-2.0 WITH LLVM-exception）和 Python 3.12（PSF） | <https://github.com/vadimcn/codelldb> | `licenses/tools/codelldb/` |
| ruff | 0.17.7 | MIT | <https://github.com/astral-sh/ruff> | `licenses/tools/ruff/LICENSE` |
| black | 26.10.1 | MIT | <https://github.com/psf/black> | `licenses/tools/black/licenses/LICENSE` |
| stylua | 2.7.0 | MPL-2.0 | <https://github.com/JohnnyMorganz/StyLua> | `licenses/tools/stylua/LICENSE.md` |
| jq | 1.8.2 | MIT（COPYING 内含第三方组件声明） | <https://github.com/jqlang/jq> | `licenses/tools/jq/COPYING` |
| prettier | 3.10.3 | MIT | <https://github.com/prettier/prettier> | `licenses/tools/prettier/LICENSE` |
| shfmt | 3.15.0 | BSD-3-Clause | <https://github.com/mvdan/sh> | `licenses/tools/shfmt/LICENSE` |
| debugpy-adapter（debugpy） | 1.8.22 | MIT | <https://github.com/microsoft/debugpy> | `licenses/tools/debugpy/licenses/LICENSE` |
| pytest | 9.2.0 | MIT | <https://github.com/pytest-dev/pytest> | `licenses/tools/pytest/licenses/LICENSE` |
| xmlformatter（xmlformat） | 0.2.9 | MIT | <https://github.com/pamoller/xmlformatter> | `licenses/tools/xmlformatter/licenses/LICENSE.txt` |
| lazygit | 0.68.0 | MIT | <https://github.com/jesseduffield/lazygit> | `licenses/tools/lazygit/LICENSE` |
| ripgrep | 16.0.0 | MIT OR Unlicense | <https://github.com/BurntSushi/ripgrep> | `licenses/tools/ripgrep/` |
| fd | 10.5.2 | MIT OR Apache-2.0 | <https://github.com/sharkdp/fd> | `licenses/tools/fd/` |

> Windows x86_64 的 clangd 23.1.7 来自 `clangd-bin` 预编译包，二进制由 LLVM clangd 静态构建；
> `sources/clangd-23.1.0.tar.gz` 是 clangd 仓库的 23.1.0 快照。

## Tree-sitter 解析器

`parsers/windows-x86_64/` 中的解析器 DLL 由对应版本的源码编译，queries 和 parser revision
元数据来自 nvim-treesitter 快照。构建时的 Neovim tree-sitter `language_version` 为 15。

| 组件 | 版本 / 提交 | 许可证 | 上游 | 许可证文本 |
|------|-------------|--------|------|------------|
| tree-sitter-lua | 10fe0054734eec83049514ea2e718b2a56acd0c9 | MIT | <https://github.com/tree-sitter-grammars/tree-sitter-lua> | `licenses/treesitter/tree-sitter-lua/LICENSE.md` |
| tree-sitter-python | v0.25.0 | MIT | <https://github.com/tree-sitter/tree-sitter-python> | `licenses/treesitter/tree-sitter-python/LICENSE` |
| tree-sitter-c | ae19b676b13bdcc13b7665397e6d9b14975473dd | MIT | <https://github.com/tree-sitter/tree-sitter-c> | `licenses/treesitter/tree-sitter-c/LICENSE` |
| tree-sitter-cpp | 8b5b49eb196bec7040441bee33b2c9a4838d6967 | MIT | <https://github.com/tree-sitter/tree-sitter-cpp> | `licenses/treesitter/tree-sitter-cpp/LICENSE` |
| tree-sitter-bash | a06c2e4415e9bc0346c6b86d401879ffb44058f7 | MIT | <https://github.com/tree-sitter/tree-sitter-bash> | `licenses/treesitter/tree-sitter-bash/LICENSE` |
| tree-sitter-json | 001c28d7a29832b06b0e831ec77845553c89b56d | MIT | <https://github.com/tree-sitter/tree-sitter-json> | `licenses/treesitter/tree-sitter-json/LICENSE` |
| tree-sitter-markdown（markdown / markdown_inline） | f969cd3ae3f9fbd4e43205431d0ae286014c05b5 | MIT | <https://github.com/tree-sitter-grammars/tree-sitter-markdown> | `licenses/treesitter/tree-sitter-markdown/LICENSE` |
| tree-sitter-java | e10607b45ff745f5f876bfa3e94fbcc6b44bdc11 | MIT | <https://github.com/tree-sitter/tree-sitter-java> | `licenses/treesitter/tree-sitter-java/LICENSE` |
| tree-sitter-yaml | 4463985dfccc640f3d6991e3396a2047610cf5f8 | MIT | <https://github.com/tree-sitter-grammars/tree-sitter-yaml> | `licenses/treesitter/tree-sitter-yaml/LICENSE` |
| tree-sitter-xml（xml / dtd） | 5000ae8f22d11fbe93939b05c1e37cf21117162d | MIT | <https://github.com/tree-sitter-grammars/tree-sitter-xml> | `licenses/treesitter/tree-sitter-xml/LICENSE` |
| nvim-treesitter（queries 与 revision 元数据） | 4916d6592ede8c07973490d9322f187e07dfefac | Apache-2.0 | <https://github.com/nvim-treesitter/nvim-treesitter> | `licenses/treesitter/nvim-treesitter/LICENSE` |

解析器使用 llvm-mingw clang 23.1.8（x86_64-w64-windows-gnu，UCRT）交叉编译；编译工具不随离线包分发。tree-sitter 项目的许可证文本见
`licenses/treesitter/tree-sitter/LICENSE`。

nvim-treesitter 插件本身不随离线包分发；这里只包含从其快照复制的 queries 和 revision
元数据。配置运行时使用 Neovim 内置 tree-sitter，不依赖该插件。

## 随离线包分发的传递依赖

- `prettier`、`pyright`、`vscode-langservers-extracted`、`yaml-language-server`
  的 npm 依赖树中共有 51 个包。版本与许可证标识见
  `licenses/npm/PACKAGES.txt`，完整许可证文本见 `licenses/npm/`，
  npm 锁文件见 `licenses/npm/package-lock.json`。
- black、pytest、debugpy 的 Python 依赖树中共有 15 个包。版本与许可证标识见
  `licenses/python/PACKAGES.txt`，完整许可证文本见
  `licenses/python/`，依赖锁定见 `licenses/python/requirements.lock`。
- 安装后的工具目录内也保留了这些依赖自带的许可证文件。

## 源码与许可证说明

- `sources/` 保存了 clangd、codelldb、fd、jq、lazygit、ripgrep、ruff、shfmt、
  StyLua、taplo、typos-lsp 等项目的源码归档，便于核对许可证和第三方声明。
- `sources/treesitter/` 保存上述 Tree-sitter 解析器源码归档和 nvim-treesitter 快照。
- ruff 的 CycloneDX SBOM 见 `licenses/tools/ruff/ruff.cyclonedx.json`。
- StyLua 使用 MPL-2.0；本仓库同时提供 StyLua 2.7.0 的完整源码归档
  `sources/StyLua-v2.7.0.tar.gz`。
- codelldb 内含 LLDB，相关 LLVM 许可证文本见
  `licenses/tools/codelldb/LLVM-LICENSE.TXT`。
- codelldb 还自带 `python312.dll`（以及 `python3.dll`），Python 3.12 的许可证文本见
  `licenses/tools/codelldb/Python-3.12-LICENSE.txt`。
- 为了让 Python 工具不绑定到构建时的 CPython 版本，离线包中的 black、pytest、debugpy、xmlformatter
  使用上游发行包中的纯 Python 实现，未包含针对 CPython 3.13 编译的加速扩展模块。
  这是对 Python 发行包内容的重新打包，并非修改这些项目的源代码。
- Node.js 与 Python 运行时由服务器提供，不包含在此离线包中。

以上仅为第三方许可证标识与文本的整理，不构成法律意见；如需对外公开发布或商业分发，
建议按团队合规流程复核。
