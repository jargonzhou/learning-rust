# Evcxr
* https://github.com/evcxr/evcxr

> Evcxr: An evaluation context for Rust.
>
> This project consists of several related crates.
> - [evcxr_jupyter](https://github.com/evcxr/evcxr/blob/main/evcxr_jupyter/README.md) - A Jupyter Kernel
> - [evcxr_repl](https://github.com/evcxr/evcxr/blob/main/evcxr_repl/README.md) - A Rust REPL
> - [evcxr](https://github.com/evcxr/evcxr/blob/main/evcxr/README.md) - Common library shared by the above crates, may be useful for other purposes.
> - [evcxr_runtime](https://github.com/evcxr/evcxr/blob/main/evcxr_runtime/README.md) - Functions and traits for interacting with Evcxr from libraries that users may use from Evcxr.


# Evcxr Jupyter Kernel
* https://github.com/evcxr/evcxr/tree/main/evcxr_jupyter

```shell
$ cargo install --locked evcxr_jupyter
$ evcxr_jupyter --install
Writing ~\AppData\Roaming\jupyter\kernels\rust\kernel.json
Writing ~\AppData\Roaming\jupyter\kernels\rust\logo-32x32.png
Writing ~\AppData\Roaming\jupyter\kernels\rust\logo-64x64.png
Writing ~\AppData\Roaming\jupyter\kernels\rust\logo-LICENSE.md
Writing ~\AppData\Roaming\jupyter\kernels\rust\kernel.js
Writing ~\AppData\Roaming\jupyter\kernels\rust\lint.js
Writing ~\AppData\Roaming\jupyter\kernels\rust\lint.css
Writing ~\AppData\Roaming\jupyter\kernels\rust\lint-LICENSE
Writing ~\AppData\Roaming\jupyter\kernels\rust\version.txt
Installation complete

# the source for the Rust standard library
$ rustup component add rust-src

# uninstall
evcxr_jupyter --uninstall
cargo uninstall evcxr_jupyter
```

* [Evcxr common usage information](https://github.com/evcxr/evcxr/blob/main/COMMON.md)