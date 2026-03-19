# cargo


# cargo-watch
* [Doc](https://watchexec.github.io/docs/glob-patterns.html)
* Example: [Live reloading in Rust](https://dev.to/nickytonline/hot-reloading-in-rust-4i1c)
* Other: [hot-lib-reloader](https://github.com/rksm/hot-lib-reloader-rs) Reload Rust code without app restarts. For faster feedback cycles.

```shell
cargo watch
cargo watch -- cargo test
cargo watch -x clippy -x "test --exact ice_cream"

cargo warch -x run
```

# rustfmt
The rustfmt tool reformats your code according to the community code style.

```shell
rustup component add rustfmt

cargo fmt
```

# rustfix 
The rustfix tool is included with Rust installations and can automatically fix compiler warnings that have a clear way to correct the problem that’s likely what you want.

```shell
cargo fix
```

# Clippy
The Clippy tool is a collection of lints to analyze your code so you can catch common mistakes and improve your Rust code.

```shell
rustup component add clippy

cargo clippy
```
