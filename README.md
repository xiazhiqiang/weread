# weread

通过 rust 及 tauri 构建 mac 版本微信读书 APP

## rust 环境

```sh
# 安装
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
. "$HOME/.cargo/env"
source ~/.zshrc

# 验证
rustc --version
cargo --version
```

### 在~/.zshrc 中添加环境变量

```text
export PATH="$HOME/.cargo/bin:$PATH"
export CARGO_TARGET_DIR=~/cargo-target
export PATH="$CARGO_TARGET_DIR:$PATH"
```

### 生效

```sh
mkdir -p ~/cargo-target
source ~/.zshrc
```

## 本地开发

- 初始化工程

```sh
npm i -g @tauri-apps/cli@latest
npx tauri init
```

- 配置 tauri.conf.json
- 新增 src/index.html
- 本地构建：npx tauri build

### 生成自定义 icon

```sh
# 会生成icons各种规格图片
npx tauri icon ./src-tauri/icons/wechat.png
```

## 参考

- rust install：https://www.rust-lang.org/zh-CN/tools/install
- tauri：https://www.tauri.net.cn/184.html
