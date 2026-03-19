# Code of 'Programming Rust'

```shell
$ rustup --version
rustup 1.29.0 (28d1352db 2026-03-05)
info: This is the version for the rustup toolchain manager, not the rustc compiler.
info: the currently active `rustc` version is `rustc 1.94.0 (4a4ef493e 2026-03-02)`

$ cargo --version
cargo 1.94.0 (85eff7c80 2026-01-15)

$ rustc --version
rustc 1.94.0 (4a4ef493e 2026-03-02)

$ rustdoc --version
rustdoc 1.94.0 (4a4ef493e 2026-03-02)
```

# 1 Systems Programmers Can Have Nice Things
# 2 A Tour of Rust

```shell
$ cargo new hello
    Creating binary (application) `hello` package
note: see more `Cargo.toml` keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html
$ cd hello/
$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.01s
     Running `target\debug\hello.exe`
Hello, world!
$ ls ./target/debug/
build/  deps/  examples/  hello.d  hello.exe*  hello.pdb  incremental/
$ ./target/debug/hello.exe
Hello, world!
$ cargo clean
     Removed 45 files, 2.9MiB total
```

unit test
```shell
$ cargo test
   Compiling hello v0.1.0 (D:\workspace\github\learning-rust\codes\programming-rust\ch02\hello)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.47s
     Running unittests src\main.rs (target\debug\deps\hello-50b3672d0566435f.exe)

running 1 test
test test_gcd ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

cmd args
```shell
$ cargo run 42 56
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.01s
     Running `target\debug\hello.exe 42 56`
Hello, world!
The greatest common divisor of [42, 56] is 14
```

web
```shell
$ cd ..
$ cargo new actix-gcd
$ cd actix-gcd/
$ cargo add actix-web
$ cargo add serde

$ cargo run
...
     Running `target\debug\actix-gcd.exe`
Serving on http://localhost:3000...
# http://localhost:3000/
$ cargo clean
```

concurrency
```shell
$ cd ..
$ cargo new mandelbrot
$ cd mandelbrot/

$ cargo add num
$ cargo add image
$ cargo add png
$ cargo add rayon

$ cargo build --release
$ time ./target/release/mandelbrot.exe mandel.png 4000x3000 -1.20,0.35 -1,0.20

real    0m0.474s
user    0m0.030s
sys     0m0.045s

$ cargo clean
$ rm mandel.png
```

file system and cmd line tools
```shell
$ cd ..
$ cargo new quickreplace
$ cd quickreplace/
$ cargo add text-colorizer
$ cargo add regex

$ echo "Hello, world" > test.txt
$ cargo run "world" "Rust" test.txt test-modified.txt
$ cat test-modified.txt
Hello, Rust

$ cargo clean
$ rm test.txt test-modified.txt
```

# 3 Fundamental Types
# 4 Ownership and Moves
# 5 References
# 6 Expressions
# 7 Error Handling
# 8 Crates and Modules
# 9 Structs
# 10 Enums and Patterns
# 11 Traits and Generics
# 12 Operator Overloading
# 13 Utility Traits
# 14 Closures
# 15 Iterators
# 16 Collections
# 17 Strings and Text
# 18 Input and Output
# 19 Concurrency
# 20 Asynchronous Programming
# 21 Macros
# 22 Unsafe Code
# 23 Foreign Functions