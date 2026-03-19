# Rust in Action

* Version in book: Rust 2018 edition (P.xxi)

* PART 1 RUST LANGUAGE DISTINCTIVES: 2-3
* PART 2 DEMYSTIFYING SYSTEMS PROGRAMMING: 5-12

# 1 Introducing Rust
## 1.1 Where is Rust used?
## 1.2 Advocating for Rust at work
## 1.3 A taste of the language
## 1.4 Downloading the book's source code
## 1.5 What does Rust look and feel like?
## 1.6 What is Rust?
## 1.7 Rust's big features
## 1.8 Downsides of Rust
## 1.9 TLS security case studies
## 1.10 Where does Rust fit best?
## 1.11 Rust's hidden feature: Its community
## 1.12 Rust phrase book

# 2 Language foundations
## 2.1 Creating a running program
## 2.2 A glance at Rust's syntax
## 2.3 Numbers
## 2.4 Flow control
## 2.5 Defining functions
## 2.6 Using references
## 2.7 Project: Rendering the Mandelbrot set
## 2.8 Advanced function definitions
## 2.9 Creating grep-lite
## 2.10 Making lists of things with arrays, slices, and vectors
## 2.11 Including third-party code
## 2.12 Supporting command-line arguments
## 2.13 Reading from files
## 2.14 Reading from stdin

# 3 Compound data types
## 3.1 Using plain functions to experiment with an API
## 3.2 Modeling files with struct
## 3.3 Adding methods to a struct with impl
## 3.4 Returning errors
## 3.5 Defining and making use of an enum
## 3.6 Defining common behavior with traits
## 3.7 Exposing your types to the world
## 3.8 Creating inline documentation for your projects

# 4 Lifetimes, ownership, and borrowing
## 4.1 Implementing a mock CubeSat ground station
## 4.2 Guide to the figures in this chapter
## 4.3 What is an owner? Does it have any responsibilities?
## 4.4 How ownership moves
## 4.5 Resolving ownership issues

# 5 Data in depth
## 5.1 Bit patterns and types
## 5.2 Life of an integer
## 5.3 Representing decimal numbers
## 5.4 Floating-point numbers
## 5.5 Fixed-point number formats
## 5.6 Generating random probabilities from random bytes
## 5.7 Implementing a CPU to establish that functions are also data

# 6 Memory
## 6.1 Pointers
## 6.2 Exploring Rust's reference and pointer types

Figure 6.1 Depicting notation used in this chapter’s figures for illustrating a pointer. In Rust, pointers are most frequently encountered as `&T` and `&mut T`, where `T` is the type of the value.

Figure 6.2 An abstract view of how two pointers operate alongside a standard integer. The important lesson here is that the programmer might not know the location of the referent data beforehand.

Figure 6.3 An illustrative address space of the program provided in listing 6.1. It provides an illustration of the relationship between addresses (typically written in hexadecimal) and integers (typically written in decimal). White cells represent unused memory.

* `std::borrow::Cow`: copy on write, smart pointer type, read from its pointer location without need to copy it first
* `std::ffi::CStr`: C-key string type, zero-terminated strings.
	- ffi: foreign function interface
* `std::os::raw::c_char`: a type alias for `i8`

> [!info] Raw Pointers in Rust

Listing 6.5 Identifying a value’s address

> [!info] Rust's pointer ecosystem

interior mutability
shared ownership

Figure 6.4 A fictitious role-playing card game describing the characteristics of Rust's smart pointer types

* Raw Pointer: `*const T`, `*mut T`
* `std::boxed::Box<T>`
	- A pointer type that uniquely owns a heap allocation of type T.
* `std::rc::Rc<T>`
	- A single-threaded reference-counting pointer. ‘Rc’ stands for ‘Reference Counted’.
* `std::sync::Arc<T>`
	- A thread-safe reference-counting pointer. ‘Arc’ stands for ‘Atomically Reference Counted’.
* `std::cell::Cell<T>`
	- A mutable memory location.
	- `std::cell::UnsafeCell`
* `std::cell::RefCell<T>`
	- A mutable memory location with dynamically checked borrow rules
* `std::borrow::Cow<T>`
	- A clone-on-write smart pointer.
* `std::string::String`
	- A UTF-8–encoded, growable string.
* `std::vec::Vec<T>`
	- A contiguous growable array type, written as `Vec<T>`, short for ‘vector’.
* `alloc::raw_vec::RawVec<T>` - x
* `core::ptr::unique::Unique<T>`
	- A wrapper around a raw non-null `*mut T` that indicates that the possessor of this wrapper owns the referent. Useful for building abstractions like `Box<T>`, `Vec<T>`, `String`, and `HashMap<K, V>`.
* `core::ptr::Shared<T>` - x


> [!info] Smart pointer building blocks

primitive types: in `core` or `alloc` modules.

## 6.3 Providing programs with memory for their data

> [!info] The stack

> [!info] The heap

> [!info] What is dynamic memory allocation?

> [!info] Analyzing the impact of dynamic memory allocation


## 6.4 Virtual memory

> [!info] Background


> [!info] Step 1: Having a process can its own memory


> [!info] Translating virtual addresses to physical addresses

> [!info] Step 2: Working with the OS to scan an address space

> [!info] Step 3: Reding from and writing to process memory

# 7 Files and storage

## 7.1 What is a file format?
## 7.2 Creating your own file formats for data storage
crate: `serde`
* `Serialize`, `Deserialize`
* format: JSON, CBOR
* `serde_json::to_string`, `serde_cbor::to_vec`
crate: `bincode`
* `serialize`

## 7.3 Implementing a hexdump clone
`fview`
* `std::io::prelude::*`
* `std::fs::File`
* `std::env:args()`
## 7.4 File operations in Rust
`std::fs::File`
* `open()`
* `create()`
* `std::fs::OpenOptions`

`std::path::Path`
`std::path::PathBuf`
## 7.5 Implementing a key-value store with a log-structured, append-only storage architecture
```shell
cargo new --lib actionkv
```

Figure 7.1 An outline of how the different files and their dependencies work together in the `actionkv` project. The project’s `Cargo.toml` coordinates lots of activity that ultimately results in an executable.
## 7.6 Actionkv v1: The front-end code
Table 7.6 Operations supported by `actionkv` v1
* `get <key>`
* `insert <key> <value>`
* `delete <key>`
* `update <key> <value>`

conditional compilation
* `cfg` attributes: `target_os`
* cargo or rustc with command line argument `--cfg ATTRIBUTE`
Table 7.7 Options available to match against with `cfg` attributes
## 7.7 Understanding the core of actionkv: The libactionkv crate
* `libactionkv::ActionKV`
Figure 7.2 Relationship between `libactionkv` and other components of the `actionkv` project

Figure 7.3 A single record in the Bitcask file format. To parse a record, read the header information, then use that information to read the body. Lastly, verify the body’s contents with the checksum provided in the header.
* fixed-width header: `checksum`(`u32`), `key_len`(`u32`), `value_len`(`u32`)
* variable-width key: `[u8; key_len]`
* variable-width value: `[u8, value_len]`

trate: `byteorder`
* `LittleEndian`, `BigEndian`, `NativeEndian`
* `ReadBytesExt`, `WriteBytesExt`

Table 7.8 A simplistic evaluation of different checksum functions
* Parity bit
* CRC32
* Cryptographic hash function

Listing 7.16 The actionkv project (full code)

`std::collections::HashMap`
* `new()`
* `insert()`
* `get()`: return `Option<&V>`
* `remove()`
* `keys()`, `values()`, `iter()`
* `keys_mut()`, `values_mut()`, `iter_mute()`
`std::collections::BTreeMap`
# 8 Networking

Figure 8.1 Networking chapter map. The chapter incorporates a healthy mix of theory and practical exercises.
* Network protocols: `[!!power:Networking]`
* HTTP: `[!!power:Networking]`
* HTTP GET with reqwest: `[!!flag:project]`
* Trait objects: `[!!tip:Rust]`
* Micro RPG: `[!!flag:project]`
* TCP: `[!!power:Networking]`
* HTTP GET with `std::net::TcpStream`: `[!!flag:project]`
* DNS: `[!!power:Networking]`
* DNS resolver: `[!!flag:project]`
* Advanced error handling: `[!!tip:Rust]`
* Parse error handler: `[!!flag:project]`
* MAC address: `[!!power:Networking]`
* MAC address generator: `[!!flag:project]`
* State machines in Rust: `[!!tip:Rust]`
* HTTP GET with raw TCP: `[!!flag:project]`

## 8.1 All of networking in seven paragraphs

Figure 8.2 Several layers of networking protocols involved with delivering content over the internet. The figure compares some common models, including the seven-layer OSI model and the four-layer TCP/IP model.
## 8.2 Generating an HTTP GET request with reqwest
crate: `reqwest`

`Box<dyn std::error:Error>`
## 8.3 Trait objects
`[!!flag:project rpg]`

trait objects are dynamically-sized types
* `&dyn Trait`: borrowed trait object
* `&mut dyn Trait`: borrowed trait object
* `Box<dyn Trait>`: owned trait object

ex: `trait Enchanter`

## 8.4 TCP

`std::net::TcpStream`
port number: `u16` values

public DNS prodiver:
* Cloadflare: 1.1.1.1, 1.0.0.1
* Google: 8.8.8.8, 8.8.4.4
* Quad9: 9.9.9.9
* VeriSign: 64.6.64.6, 64.6.65.6
crate: `trust_dns`
Table 8.1 Terms that are used in RFC 1035, the `trust_dns` crate, and listing 8.9, and how these interlink
`[!!flag:project resolve]`
crate: `clap` Command Line Argument Parser for Rust
## 8.5 Ergonomic error handling for libraries
the question mark operator `?`: syntactic sugar for the `try!` macro.
* `Ok(value)`: evaluate to `value`,
* `Err(err)`: return early after attempting to convert `err` to the error type defined in the calling function.

`core::result::Result::map_err`
`std::convert::From`

`unwrap()`
`expect()`

## 8.6 MAC addresses
* `[u8; 6]`

## 8.7 Implementing state machines with Rust's enums
## 8.8 Raw TCP
## 8.9 Creating a virtual networking device
a TAP device
## 8.10 “Raw” HTTP
`[!!flag:project mget]`
crate: `smoltcp`
# 9 Time and timekeeping
crate: `chrono`
TAI
UTC
## 9.1 Background
## 9.2 Sources of time
## 9.3 Definitions
## 9.4 Encoding time
## 9.5 clock v###.0: Teaching an application how to tell
## 9.6 clock v###.1: Formatting timestamps to comply with ISO 8601 and email standards
crate: `clap`
* `App`
* `Arg`
## 9.7 clock v###.2: Setting the time
## 9.8 Improving error handling
## 9.9 clock v###.3: Resolving differences between clocks with the Network Time Protocol(NTP)

Listing 9.15 Full listing for the command-line NTP client, clock

# 10 Processes, threads, and containers
## 10.1 Anonymous functions
## 10.2 Spawning threads
`std::thread::spawn()`: return `std::thread::JoinHandle`
capture: `move`

## 10.3 Differences between closures and functions
closure:
* `std::ops::FnOnce` trait
* `std::ops::Fn`, `std::ops::FnMut`
functions:
* function pointer
* closures that do not enclose any variable from environment are also function pointers.

## 10.4 Procedurally generated avatars from a multithreaded parser and code generator
`[!!flag:project render-hex]`

> [!info] How to run render-hex and its intended output

> [!info] Single-threaded render-hex overview

crate: `svg`

> [!info] Spawning a thread per logical task

`std::iter::Iterator` trait
crate: `rayon` for data parallelism
* `par_iter()`

> [!info] Using a thread pool and task queue

`Arc<Mutex<T>>`: protect data shared between threads

Channels
* `send()`, `recv()`
* `tx`: Sender, transmission
* `rx`: Receiver
* `std::sync::mpsc` module
crate: `crossbeam`
* bounded queues, unbounded queues
* `unbounded()`: `Sender<T>`, `Reciver<T>`
* `select!` macro: block current thread and wait for a message
	- syntax: `revc(rx) ->`
## 10.5 Concurrency and task virtualization
models of concurrency:
* green thread: fibre, coroutine, lightweight thread
* thread
* process
* container
* virtual machine

WebAssembly(Wasm)

freestanding: does not require the support of an OS.
# 11 Kernel
## 11.1 A fledgling operating system (FledgeOS)
`[!!flag:project FledgeOS]`

tools:
* QEMU
* crate: 
	- `cargo-binutils`: Cargo subcommands to invoke the LLVM tools shipped with the Rust toolchain
	- `bootimage`: Tool to create a bootable OS image from a kernel binary. - [code](https://github.com/rust-osdev/bootimage/)
* rustup components: `rust-src`, `llvm-tools`

## 11.2 Fledgeos-0: Getting something working


crate: `bootloader`, `x86_64`
kernel definition: [Custom Targets](https://doc.rust-lang.org/stable/rustc/targets/custom.html)

## 11.3 fledgeos-1: Avoiding a busy loop

Listing 11.10 Project source code for fledgeos-1
## 11.4 fledgeos-2: Custom exception handling

Listing 11.12 Source code for fledgeos-2
## 11.5 fledgeos-3: Text output

Listing 11.16 FledgeOS now prints text to the screen
## 11.6 fledgeos-4: Custom panic handling
`core::fmt::Write` trait
`core::write!` macro

Listing 11.19 Full code listing of FledgeOS with complete panic handling

# 12 Signals, interrupts, and exceptions
## 12.1 Glossary
* signal
* interrupt

## 12.2 How interrupts affect applications
## 12.3 Software interrupts

`asm!` macro

## 12.4 Hardware interrupts
PIC: Programmable Interrupt Control

* `SIGINT`
* `SIGTERM`
* `SIGKILL`
* `SIGSTOP`
* `SIGCONT`

```shell
➜  ~ kill -l
HUP INT QUIT ILL TRAP IOT BUS FPE KILL USR1 SEGV USR2 PIPE ALRM TERM STKFLT CHLD CONT STOP TSTP TTIN TTOU URG XCPU XFSZ VTALRM PROF WINCH POLL PWR SYS
```

## 12.5 Signal handling
## 12.6 Handling signals with custom actions
## 12.7 Sending application-defined signals
## 12.8 Ignoring signals
## 12.9 Shutting down from deeply nested call stacks
## 12.10 A note on applying these techniques to platforms without signals
## 12.11 Revising exceptions

