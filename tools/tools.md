# Rust Tools
* https://www.rust-lang.org/tools

First-class editor support
* [VS Code](https://code.visualstudio.com/docs/languages/rust)
* [Vim/Neovim](https://github.com/rust-lang/rust.vim)
* [RustRover](https://jetbrains.com/rust)
* [Helix](https://rust-analyzer.github.io/manual.html#helix)
* [Emacs](https://github.com/rust-lang/rust-mode)
* [Sublime Text](https://github.com/rust-lang/rust-enhanced)
* [Visual Studio](https://rust-analyzer.github.io/manual.html#visual-studio-2022)
* [Eclipse](https://projects.eclipse.org/projects/tools.corrosion)

Bring calmness to your builds
* **Install**: With tens of thousands of packages, there’s a good chance [crates.io](https://crates.io/) has the solution you’re looking for. Stand on the shoulders of giants, and move your team from repetition to innovation.
* **Test**: Bring confidence to your code through Rust’s excellent testing tools. `cargo test` is Rust’s unified solution to testing. Write tests next to your code, or in separate files: it provides a solution for all testing needs.
* **Deploy**: `cargo build` creates lean binaries for every platform. With a single command your code can target Windows, Linux, macOS, and the web. All part of a modern interface, with no need for bespoke build files.

Velocity through automation
* **Rustfmt**: Rustfmt automatically formats Rust code, making it easier to read, write, and maintain. And most importantly: never debate spacing or brace position ever again.
* **Clippy**: “It looks like you’re writing an Iterator.” Clippy helps developers of all experience levels write idiomatic code, and enforce standards.
* **Cargo Doc**: Cargo’s doc builder makes it so no API ever goes undocumented. It’s available locally through `cargo doc`, and online for public crates through [docs.rs](https://docs.rs/).

# rustup, cargo, rustc, rustdoc

## rustup
a tool for managing Rust installations
* https://rustup.rs/
* https://github.com/rust-lang/rustup

```shell
$ rustup --version
rustup 1.27.1 (54dd3d00f 2024-04-24)
rustup 1.29.0 (28d1352db 2026-03-05)

$ rustup --help
$ rustup update
```

## cargo
Rust’s compilation manager, package manager, and general-purpose tool

```shell
$ cargo --version
cargo 1.81.0 (2dbb1af80 2024-08-20)
cargo 1.94.0 (85eff7c80 2026-01-15)

$ cargo --help

$ cargo search binutils
```

```shell
cargo new --bin hello # 创建项目
cargo build # 构建项目
cargo build --release # 构建发布版本
cargo run # 构建和运行项目
cargo check # 构建项目, 不生成可执行程序

cargo test # 执行测试
cargo clean # 清理


cargo fmt
cargo fix
cargo clippy
```

### Cargo.toml
The Cargo.toml file for each package is called its **manifest**. See Also: [The Manifest Format](https://doc.rust-lang.org/cargo/reference/manifest.html)

* `[package]`
* target tables
	- `[lib]`
	- `[[bin]]`
	- `[[example]]`
	- `[[test]]`
	- `[[bench]]`
* dependency tables
	- `[dependencies]`
	- `[dev-dependencies]`
	- `[build-dependencies]`
	- `[target]`
* `[badges]`
* `[features]`
* `[lints]`
* `[patch]`
* `[replace]`: deprecated.
* `[profile]`
* `[workspace]`


## rustc
the Rust compiler

```shell
$ rustc --version
rustc 1.81.0 (eeb90cda1 2024-09-04)
rustc 1.94.0 (4a4ef493e 2026-03-02)

$ rustc --help
```

## rustdoc
the Rust documentation tool

```shell
$ rustdoc --version
rustdoc 1.81.0 (eeb90cda1 2024-09-04)
rustdoc 1.94.0 (4a4ef493e 2026-03-02)

$ rustdoc --help
```

生成项目文档:
```shell
#cargo doc --no-deps --open
cargo doc --no-deps
```

## Environment
`RUSTUP_HOME`, `CARGO_HOME`
* https://rust-lang.github.io/rustup/installation/index.html

Windows:
```
echo %RUSTUP_HOME%
D:\rust\.rustup

echo %CARGO_HOME%
D:\rust\.cargo

# add %CARGO_HOME%\bin to Path

rustup --version
rustup 1.27.1 (54dd3d00f 2024-04-24)
rustc --version
rustc 1.81.0 (eeb90cda1 2024-09-04)
```

NOTE: change already added KERNEL configuration with `jupyter --paths` in `~\AppData\Roaming\jupyter\kernels\rust\kernel.json`, then restart.
```json
{
  "argv": [
    "D:\\rust\\.cargo\\bin\\evcxr_jupyter.exe",
    "--control_file",
    "{connection_file}"
  ],
  "display_name": "Rust",
  "language": "rust",
  "interrupt_mode": "message"
}
```


# Project
* [crates.io](https://crates.io/): The Rust community’s crate registry

# Documenation
* [Docs.rs](https://docs.rs/): Docs.rs is an open source documentation host for crates of the Rust Programming Language. All libraries published to crates.io are documented. If you just published a crate, your crate is likely still in the queue.

# Web Application
* [Actix Web](../applications/ActixWeb/ActixWeb.md)

# More
* serde
* num
* image
* png
* rayon
* text-colorizer
* regex