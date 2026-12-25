# 源码归档

本目录保存离线包中部分工具的对应版本源码，用于许可证核对（包括 StyLua 的
MPL-2.0 源码提供）和第三方声明追溯。

| 文件 | 项目 | 版本 | 用途 |
|------|------|------|------|
| `StyLua-v2.7.0.tar.gz` | StyLua | 2.7.0 | MPL-2.0 源码 |
| `clangd-23.1.0.tar.gz` | clangd | 23.1.0 | 许可证 / 源码 |
| `codelldb-v1.12.3.tar.gz` | codelldb | 1.12.3 | 许可证 / 源码 |
| `fd-v10.5.2.tar.gz` | fd | 10.5.2 | 许可证 / 源码 |
| `jq-jq-1.8.2.tar.gz` | jq | 1.8.2 | 许可证 / 源码 |
| `lazygit-v0.68.0.tar.gz` | lazygit | 0.68.0 | 许可证 / 源码 |
| `ripgrep-16.0.0.tar.gz` | ripgrep | 16.0.0 | 许可证 / 源码 |
| `sh-v3.15.0.tar.gz` | shfmt | 3.15.0 | 许可证 / 源码 |
| `taplo-0.10.0.tar.gz` | taplo | 0.10.0 | 许可证 / 源码 |
| `typos-lsp-v0.1.59.tar.gz` | typos-lsp | 0.1.59 | 许可证 / 源码 |
| `ruff-0.17.7.tar.gz` | ruff | 0.17.7 | 许可证 / 第三方组件核对 |
| `boolbase-master.tar.gz` | boolbase | npm 依赖 1.0.0 | 补全 npm 包缺失的许可证 |
| `vscode-l10n-main.tar.gz` | @vscode/l10n | npm 依赖 0.0.18 | 补全 npm 包缺失的许可证 |

## Tree-sitter 解析器

`sources/treesitter/` 保存以下解析器源码归档及 nvim-treesitter 插件快照：

| 文件 | 项目 | 版本 / 提交 |
|------|------|-------------|
| `tree-sitter-lua-10fe0054734eec83049514ea2e718b2a56acd0c9.tar.gz` | tree-sitter-lua | 10fe0054734eec83049514ea2e718b2a56acd0c9 |
| `tree-sitter-python-v0.25.0.tar.gz` | tree-sitter-python | v0.25.0 |
| `tree-sitter-c-ae19b676b13bdcc13b7665397e6d9b14975473dd.tar.gz` | tree-sitter-c | ae19b676b13bdcc13b7665397e6d9b14975473dd |
| `tree-sitter-cpp-8b5b49eb196bec7040441bee33b2c9a4838d6967.tar.gz` | tree-sitter-cpp | 8b5b49eb196bec7040441bee33b2c9a4838d6967 |
| `tree-sitter-bash-a06c2e4415e9bc0346c6b86d401879ffb44058f7.tar.gz` | tree-sitter-bash | a06c2e4415e9bc0346c6b86d401879ffb44058f7 |
| `tree-sitter-json-001c28d7a29832b06b0e831ec77845553c89b56d.tar.gz` | tree-sitter-json | 001c28d7a29832b06b0e831ec77845553c89b56d |
| `tree-sitter-markdown-f969cd3ae3f9fbd4e43205431d0ae286014c05b5.tar.gz` | tree-sitter-markdown | f969cd3ae3f9fbd4e43205431d0ae286014c05b5 |
| `tree-sitter-java-e10607b45ff745f5f876bfa3e94fbcc6b44bdc11.tar.gz` | tree-sitter-java | e10607b45ff745f5f876bfa3e94fbcc6b44bdc11 |
| `tree-sitter-yaml-4463985dfccc640f3d6991e3396a2047610cf5f8.tar.gz` | tree-sitter-yaml | 4463985dfccc640f3d6991e3396a2047610cf5f8 |
| `tree-sitter-xml-5000ae8f22d11fbe93939b05c1e37cf21117162d.tar.gz` | tree-sitter-xml（xml / dtd） | 5000ae8f22d11fbe93939b05c1e37cf21117162d |
| `nvim-treesitter-4916d6592ede8c07973490d9322f187e07dfefac.tar.gz` | nvim-treesitter | 4916d6592ede8c07973490d9322f187e07dfefac |

markdown 与 markdown_inline 两个解析器共用 `tree-sitter-markdown` 源码归档；xml 与 dtd 共用 `tree-sitter-xml` 源码归档。

这些归档均来自各项目的 GitHub 仓库标签或默认分支的源码快照。

> Windows x86_64 分支的 clangd 二进制为 23.1.7（来自 `clangd-bin` 预编译包）；
> `clangd-23.1.0.tar.gz` 为 clangd 仓库的 23.1.0 快照。
