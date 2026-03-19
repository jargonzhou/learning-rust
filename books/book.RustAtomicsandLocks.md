# Rust Atomics and Locks


# 5 概念结构
<!-- 描述书籍的行文结构, 核心主题和子主题的内容结构和关系. -->
# 1 Basics of Rust Concurrency
## 1.1 Threads in Rust
## 1.2 Scoped Threads
## 1.3 Shared Ownership and Reference Counting

> Statics


> Leaking


> Reference Counting

## 1.4 Borrowing and Data Races
## 1.5 Interior Mutability

> Cell


> RefCell


> Mutex and RwLock


> Atomics


> UnsafeCell

## 1.6 Thread Safety: Send and Sync
## 1.7 Locking: Mutexes and RwLocks

> Rust's Mutex


> Lock Poisoning


> Reader-Writer Lock

## 1.8 Waiting: Parking and Condition Variables

> Thread Parking


> Condition Variables


# 2 Atomics
## 2.1 Atomic Load and Store Operations

> Example: Stop Flag


> Example: Progress Reporting


> Example: Lazy Initialization

## 2.2 Fetch-and-Modify Operations

> Example: Progress Reporting from Multiple Threads


> Example: Statistics


> Example: ID Allocation

## 2.3 Compare-and-Exchange Operations

> Example: ID Allocation Without Overflow


> Example: Lazy One-Time Initialization


# 3 Memory Ordering
## 3.1 Reordering and Optimizations
## 3.2 The Memory Model
## 3.3 Happens-Before Relationship

> Spawning and Joining

## 3.4 Relaxed Ordering
## 3.5 Release and Acquire Ordering

> Example: Locking


> Example: Lazy Initialization with Indirection

## 3.6 Consume Ordering
## 3.7 Sequentially Consistent Ordering
## 3.8 Fences
## 3.9 Common Misconceptions

# 4 Building Our Own Spin Lock
## 4.1 A Minimal Implementation
## 4.2 An Unsafe Spin Lock
## 4.3 A Safe Interface Using a Lock Guard

# 5 Building Our Own Channels
## 5.1 A Simple Mutex-Based Channel
## 5.2 An Unsafe One-Shot Channel
## 5.3 Safety Through Runtime Checks
## 5.4 Safety Through Types
## 5.5 Borrowing to Avoid Allocation
## 5.6 Blocking

# 6 Building Our Own `Arc`
## 6.1 Basic Reference Counting

> Testing It


> Mutation

## 6.2 Weak Pointers

> Testing It

## 6.3 Optimizing

# 7 Understanding the Processor
## 7.1 Processor Instructions

> Load and Store


> Read-Modify-Write Operations


> Load-Linked and Store-Conditional Instructions

## 7.2 Caching

> Cache Coherence


> Impact on Performance

## 7.3 Reordering
## 7.4 Memory Ordering

> x86-64: Strongly Ordered


> ARM64: Weakly Ordered


> An Experiment


> Memory Fences


# 8 Operating System Primitives
## 8.1 Interfacing with the Kernel
## 8.2 POSIX

> Wrapping in Rust

## 8.3 Linux

> Futex


> Futex Operations


> Priority Inheritance Futex Operations

## 8.4 macOS

> os_unfair_lock

## 8.5 Windows

> Heavyweight Kernel Objects


> Lighter-Weight Objects


> Address-Based Waiting


# 9 Building Our Own Locks
## 9.1 Mutex

> Avoiding Syscalls


> Optimizing Further


> Benchmarking

## 9.2 Condition Variable

> Avoiding Syscalls


> Avoiding Spurious Wake-ups

## 9.3 Reader-Writer Lock

> Avoiding Busy-Looping Writers


> Avoiding Writer Starvation


# 10 Ideas and Inspiration
## 10.1 Semaphore
## 10.2 RCU
## 10.3 Lock-Free Linked List
## 10.4 Queue-Based Locks
## 10.5 Parking Lot-Based Locks
## 10.6 Sequence Lock
## 10.7 Teaching Materials


# 6 总结