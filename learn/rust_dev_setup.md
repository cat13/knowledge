# Rust 开发环境搭建指南

## 快速链接
- [Rust 速查表 (Java 开发者指南)](rust-cheatsheet-zh.md)
- [Rust 官方文档](https://www.rust-lang.org/learn)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)

## 1. 安装 Rust 工具链

### macOS / Linux
```bash
# 使用官方安装脚本
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 或使用 Homebrew (macOS)
brew install rust
```

### Windows
1. 下载 [rustup-init.exe](https://www.rust-lang.org/tools/install)
2. 运行安装程序，选择默认选项
3. 重启命令行或重新登录

### 验证安装
```bash
# 检查版本
rustc --version
cargo --version

# 查看已安装工具
rustup show
```

## 2. 配置 Rust 环境

### 更新 Rust
```bash
# 更新到最新稳定版本
rustup update

# 更新 nightly 版本
rustup update nightly

# 设置默认版本
rustup default stable
```

### 安装常用组件
```bash
# 安装 Rustfmt (代码格式化)
rustup component add rustfmt

# 安装 Clippy (代码检查)
rustup component add clippy

# 安装 Rust 源代码 (用于 IDE 跳转)
rustup component add rust-src
```

## 3. 安装 Cargo 扩展工具

### 基础工具
```bash
# Cargo-edit - 扩展 cargo 命令
cargo install cargo-edit

# Cargo-watch - 文件变化时自动运行测试
cargo install cargo-watch

# Cargo-outdated - 检查依赖更新
cargo install cargo-outdated

# Cargo-tree - 可视化依赖树
cargo install cargo-tree

# Cargo-audit - 安全审计
cargo install cargo-audit
```

### 开发工具
```bash
# Cargo-expand - 展开宏
cargo install cargo-expand

# Cargo-tarpaulin - 代码覆盖率
cargo install cargo-tarpaulin
```

## 4. 编辑器 / IDE 配置

### VS Code (推荐)
1. 安装 [VS Code](https://code.visualstudio.com/)
2. 安装官方 Rust 扩展：
   - [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
   - [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb) (调试器)
   - [Even Better TOML](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml) (Cargo.toml 支持)
3. 配置 settings.json：
```json
{
  "rust-analyzer.checkOnSave.command": "clippy",
  "rust-analyzer.cargo.loadOutDirsFromCheck": true,
  "rust-analyzer.inlayHints.typeHints.enable": true,
  "rust-analyzer.inlayHints.parameterHints.enable": true,
  "editor.formatOnSave": true
}
```

### IntelliJ IDEA / CLion
1. 安装 [IntelliJ IDEA](https://www.jetbrains.com/idea/) 或 [CLion](https://www.jetbrains.com/clion/)
2. 安装 [Rust 插件](https://plugins.jetbrains.com/plugin/8182-rust)
3. 配置 Rust toolchain：Settings → Languages & Frameworks → Rust

### Vim / Neovim
```vim
" 安装 rust-tools.nvim
Plug 'simrat39/rust-tools.nvim'

" 配置
lua << EOF
require('rust-tools').setup({})
EOF
```

### Emacs
```elisp
;; 安装 rust-mode 和 lsp-mode
(use-package rust-mode
  :ensure t)

(use-package lsp-mode
  :ensure t
  :hook ((rust-mode . lsp)))
```

## 5. 创建第一个项目

### 使用 Cargo 创建项目
```bash
# 创建新项目
cargo new hello_world
cd hello_world

# 创建库项目
cargo new my_lib --lib

# 查看项目结构
tree .  # 或 ls -la
```

### 项目结构
```
hello_world/
├── Cargo.toml          # 项目配置文件
├── Cargo.lock          # 依赖锁定文件（自动生成）
├── src/
│   └── main.rs         # 主入口文件
└── target/             # 编译输出目录
```

### 运行项目
```bash
# 编译并运行
cargo run

# 仅编译
cargo build

# 编译优化版本
cargo build --release

# 运行测试
cargo test

# 检查代码（不编译）
cargo check

# 格式化代码
cargo fmt

# 代码检查
cargo clippy

# 构建文档
cargo doc --open
```

## 6. 配置 Cargo.toml

### 基本配置
```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2021"
authors = ["Your Name <you@example.com>"]

[dependencies]
# 添加依赖
serde = "1.0"
serde_json = "1.0"

[dev-dependencies]
# 开发依赖
criterion = "0.5"

[profile.release]
# 发布版本优化
opt-level = 3
lto = true
```

### 使用 cargo-edit 添加依赖
```bash
# 添加最新版本
cargo add serde

# 添加指定版本
cargo add rand --version "0.8"

# 添加开发依赖
cargo add --dev criterion

# 移除依赖
cargo remove serde
```

## 7. 配置 Git

### 初始化 Git 仓库
```bash
cd hello_world
git init

# 创建 .gitignore
cat > .gitignore << EOF
/target/
**/*.rs.bk
Cargo.lock
.DS_Store
EOF

git add .
git commit -m "Initial commit"
```

## 8. 测试环境

### 创建测试文件
```rust
// src/lib.rs
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        assert_eq!(add(2, 3), 5);
    }
}
```

### 运行测试
```bash
cargo test

# 运行特定测试
cargo test test_add

# 显示测试输出
cargo test -- --nocapture

# 运行未通过的测试
cargo test -- --ignored
```

## 9. 调试配置

### VS Code 调试配置
创建 `.vscode/launch.json`：
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "lldb",
      "request": "launch",
      "name": "Debug",
      "cargo": {
        "args": ["build"],
        "filter": {
          "name": "hello_world",
          "kind": "bin"
        }
      },
      "args": [],
      "cwd": "${workspaceFolder}"
    }
  ]
}
```

### 使用 GDB (Linux)
```bash
# 编译调试版本
cargo build

# 使用 GDB 调试
gdb target/debug/hello_world
```

## 10. 常用命令速查

```bash
# 项目管理
cargo new <name>          # 创建新项目
cargo init                # 初始化现有项目
cargo run                 # 编译并运行
cargo build               # 编译
cargo test                # 运行测试
cargo doc                 # 生成文档

# 代码质量
cargo fmt                 # 格式化代码
cargo clippy              # 代码检查
cargo check               # 快速检查

# 依赖管理
cargo add <crate>         # 添加依赖
cargo remove <crate>      # 移除依赖
cargo update              # 更新依赖
cargo tree                # 查看依赖树
cargo outdated            # 检查更新

# 工具链管理
rustup update             # 更新 Rust
rustup default <toolchain>  # 设置默认版本
rustup component add <component>  # 添加组件
rustup target add <target>  # 添加编译目标
```

## 11. 常见问题

### Q: 编译速度慢？
```bash
# 使用 sccache 缓存编译
cargo install sccache
export RUSTC_WRAPPER=sccache
```

### Q: 如何交叉编译？
```bash
# 添加目标平台
rustup target add x86_64-unknown-linux-musl

# 交叉编译
cargo build --target x86_64-unknown-linux-musl
```

### Q: 如何清理编译缓存？
```bash
cargo clean
```

### Q: 如何查看已安装的工具链？
```bash
rustup show
```

## 12. 学习资源

- [Rust 官方教程](https://www.rust-lang.org/learn)
- [Rust 程序设计语言](https://kaisery.github.io/trpl-zh-cn/)
- [Rust by Example](https://rustwiki.org/zh-CN/rust-by-example/)
- [Rust Cookbook](https://rust-lang-nursery.github.io/rust-cookbook/)
- [Awesome Rust](https://github.com/rust-unofficial/awesome-rust)

## 13. 下一步

1. 阅读 [Rust 速查表](rust-cheatsheet-zh.md) 了解基本语法
2. 完成官方教程：[Rustlings](https://github.com/rust-lang/rustlings)
3. 阅读实际项目代码
4. 参与开源项目实践

## 14. 版本管理

```bash
# 安装特定版本
rustup install 1.70.0

# 使用特定版本编译
rustup run 1.70.0 cargo build

# 查看所有已安装版本
rustup toolchain list
```

## 15. 环境变量配置

在 `~/.bashrc` 或 `~/.zshrc` 中添加：
```bash
# Rust 相关
export RUSTUP_HOME="$HOME/.rustup"
export CARGO_HOME="$HOME/.cargo"
export PATH="$CARGO_HOME/bin:$PATH"

# 加载 Rust 环境
source "$CARGO_HOME/env"
```

重新加载配置：
```bash
source ~/.bashrc  # 或 source ~/.zshrc
```

---

祝你 Rust 开发愉快！ 🦀

如有问题，请查阅 [Rust 速查表](rust-cheatsheet-zh.md) 或访问官方文档。
