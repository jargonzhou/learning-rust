# Programming Rust

* version: in book 1.49.0 (e1884a8e3 2020-12-29) - P.6. 2018 Edition - P.177.

terms
* ownership: 属主关系, 所有者关系
* move: 移动
* borrow: 借
* reference: 引用
* deref coercion: 解引用转换
* crate: 柳条箱
* module: 模块
* struct: 结构
* enum: 枚举
* pattern: 模式
* traits: 特质
* generics: 泛型
* block: 语句块
* closure: 闭包
* concurrency: 并发
* macros: 宏
* unsafe code: 不安全的代码
* raw pointers: 裸指针
* item: 项, 可以出现在程序或模块中的声明, 例如`fn`、`struct`、`use`等

# 1 Systems Programmers Can Have Nice Things


## 1.1 Rust Shoulders the Load for You

## 1.2 Parallel Programming Is Tamed

## 1.3 And Yet Rust Is Still Fast

## 1.4 Rust Makes Collaboration Easier

# 2 A Tour of Rust


## 2.1 rustup and Cargo

## 2.2 Rust Functions

## 2.3 Writing and Running Unit Tests

## 2.4 Handling Command-Line Arguments

## 2.5 Serving Pages to the Web

## 2.6 Concurrency

> What the Mandelbrot Set Actually Is

> Parsing Pair Command-Line Arguments

> Mapping from Pixels to Complex Numbers

> Plotting the Set

> Writing Image Files

> A Concurrent Mandelbrot Program

> Running the Mandelbrot Plotter

> Safety Is Invisible

## 2.7 Filesystems and Command-Line Tools

> The Command-Line Interface

> Reading and Writing Files

> Find and Replace

# 3 Fundamental Types


## 3.1 Fixed-Width Numeric Types

> Integer Types

* `i8`,`i16`,`i32`,`i64`, `u8`,`u16`,`u32`,`u64`: 有符号与无符号整数
* `isize`, `usize`: 有符号与无符号整数, 机器地址位数

> Checked, Wrapping, Saturating, and Overflowing Arithmetic

> Floating-Point Types

* `f32`, `f64`: 浮点数
## 3.2 The bool Type
* `bool`: 布尔型
## 3.3 Characters
* `char`: Unicode字符, 32位

## 3.4 Tuples
* `(char, u8, i32)`: 元组, 允许混合类型
* `()`: 单位/空元组
## 3.5 Pointer Types

> References

* `&T`: 不可变引用, 类似于C中`const T*`
* `&mut T`: 可变引用, 类似于C中`T*`
* 表达式`&x`: 借一个对`x`的引用
* 给定引用`r`, 解引用`*r`表示`r`指向的值
* 引用在离开作用域时, 不自动释放资源
* Rust的引用从不为null
* 可以引用栈或堆中的值

> Boxes

* `Rc<T>`允许一份数据多个所有者, 而`Box<T>`、`RefCell<T>`都只有一个所有者.
* `Box<T>`允许在编译时检查的可变或不可变借用; <br>`Rc<T>`仅允许编译时检查的不可变借用; <br>`RefCell<T>`允许运行时检查的可变或不可变借用.
* `RefCell<T>`本身是不可变的, 但允许在运行时检查可变借用, 所以能够改变其中存储的值.
(1) 箱(Boxes): `Box<T>`
``` rust
let t = (12, "eggs");
let b = Box::new(t);  // 在堆中分配元组
```
* `b`的类型: `Box<i32, &str>`
* 当`b`离开作用域时, 其内存立即释放, 处理已被移动(例如在函数中返回)
(2) 引用计数: `Rc<T>`, `Arc<T>`
(3) 内部可变模式: `RefCell<T>`, 

> Raw Pointers
* `*mut T`
* `*const T`
* 使用原始指针是不安全的
* 只能在`unsafe`块中借引用原始指针

裸指针与引用、智能指针的区别:

* 允许忽略借用规则, 可以同时拥有指向同一个内存地址的可变和不可变指针, 或者拥有指向同一个地址的多个可变指针;
* 不能保证自己总是指向了有效的内存地址;
* 允许为空;
* 没有实现任何自动清理机制.
## 3.6 Arrays, Vectors, and Slices

数组, 向量, 切片:
* `[T; N]`: `N`个类型为`T`的值的数组. 大小为编译时常量. 例: `[f64; 4]`, `[u8; 256]`
* `Vec<T>`: `T`的向量. 动态分配, 大小可变. 例: `Vec<f64>`<br>
`Vec<T>`由三个值构成: 指向堆中存放元素的缓冲区的指针, 缓冲区的容量, 缓冲区的当前长度.
* `&[T]`、`&mut [T]`: `T`的共享切片、`T`的可变切片. 数组或向量中部分值的引用. 例: `&[u8]`, `&mut [u8]`<br>
切片总是按引用传递. <br>
切片的引用是胖指针: 两个字的值, 指向切片首元素的指针和切片中元素的数量.<br>
* 搜索方法时, 自动将数组、向量转换为切片, 以使用切片上定义的方法.


> Arrays

> Vectors

> Slices

## 3.7 String Types
* `String`: UTF-8字符串, 动态大小
* `&str`: `str`的引用, 不拥有UTF-8文本的指针

> String Literals

> Byte Strings

> Strings in Memory

> String

> Using Strings

> Other String-Like Types

## 3.8 Type Aliases

## 3.9 Beyond the Basics

结构体:
* `struct S { x: f32, y: f32 }`: 命名字段的结构
* `struct T(i32, char)`: 类元组的结构
* `struct E`: 类单位的结构, 没有字段

枚举:
* ```enum Attend { OnTime, Late(u32) }```: 枚举, 代数数据类型

特质对象:
* `&Any`, `&mut Read`: 特质对象(实现了一组给定方法的任意值的引用)

函数指针:
* ```fn(&str, usize) -> isize```: 函数指针
* ```|a, b| a*a + b*b```: 闭包示例
# 4 Ownership and Moves
promptly: adv. 敏捷地; 迅速地; 立即地; 毫不迟疑
radical wager: 激进的赌注

所有权规则:
* Rust的每个值都有一个对应的变量作为它的所有者;
* 在同一时间内, 值有且仅有一个所有者;
* 当所有者离开他自己的作用域时, 它持有的值就会被释放掉.

## 4.1 Ownership

* a variable owns its value.
* a vector owns the buffer holding its elements.
* `Box<T>`: a pointer to a value of type `T` stored on the heap. owns the value of type `T`.
* a struct owns its fields.
* tuples, arrays own their elements.
	- collections: `HashMap`, `BTreeSet`, ...
* every value has a single owner: every value in a Rust program is a member of some tree, rooted in some variable.

drop a value in Rust: remove it from the ownership tree
* leave the scope of a varibale
* delete an element from a vector
* ...

Rust **extends** the concept of ownership:
* **move value from one owner to another**: build, rearrange and teardown the tree.
* **excused from the ownership rules**: `Copy` types
	- simple types: integer, floating-point numbers, characters
* **allow values to have multiple owners under certain restrions**: `Rc`, `Arc`
* **non-owning**: references are non-owning pointers with limited lifetimes, we can borrow a reference to a value.

## 4.2 Moves

> More Operations That Move

move semantics:
* initialization
* assignment
* passing arguments to functions move ownership to the functions' parameters.
* return a value from a function move ownership to the caller.
* building a tuple moves the values into the tuple.

> Moves and Control Flow

The general principle: if it's possible for a variable to have had its value moved away and its hasn't definitely been given a new value since, it's considered **uninitialized**.

> Moves and Indexed Content

move an element out of a vector
* `pop`
* `swap_remove`
* `std::mem::replace`
* loop: `for mut s in v { ... }`
* `Option<T>`: `take`
## 4.3 `Copy` Types: The Exception to Moves

* `#[derive(Copy, Clone)]`

In Rust:
* every **move** is a byte-for-byte, shallow copy that leaves the source uninitialized,
* **copies** are the same, except that the source remains initialized.

* `Copy`, `Clone`: traits, see [[#5.11 Traits and Generics]], [[#5.13 Utility Traits]]
## 4.4 `Rc` and `Arc`: Shared Ownership
* `Rc<T>`: reference-counted pointer types.
	- an `Rc<T>` value is a pointer to a heap-allocated `T` that has has a reference count affixed to it.
	- `clone()`: create another pointer to it and increment the reference count.
* `Arc`: Atomic Reference Count.

Rust's memory and thread-safety guarantees depend on ensuring that no value is ever simultaneously shared and mutable. - restriction on [[#5.5 References]]

reference counting loop
interior mutability: [[#5.9.11 Interior Mutability]]
weak pointers: `std::rc::Weak`
# 5 References

## 5.1 References to Values

## 5.2 Working with References
**引用的规则**:
* 在任何一段给定的时间内, 要么只能拥有一个可变引用, 要么只能拥有任意数量的不可变引用;
* 引用总是有效的.

**自动引用和解引用**:
当使用`object.something()`调用方法时, Rust会自动为调用者`object`添加`&`、`& mut`或`*`, 以使其能够符合方法的签名.
例如:
``` rust
p1.distance(&p1);   // 等价于:
(&p1).distance(&p2);
```

**解引用转换(deref coercion)**:
当某个类型`T`实现了`Deref` trait时, Rust能够将`T`的引用转换为`T`经过`Deref`操作后生成的引用. 当将某个类型的值引用作为参数传递给函数或方法, 但传入的类型与参数类型不一致时, 解引用转换自动发生: 编译器或插入一些列的`deref()`将提供的类型转换为参数所需的类型.

Rust会在类型与trait满足下面情形时, 执行解引用转换:

* 当`T: Deref<Target=U>`时, 运行`&T`转换为`&U`;
* 当`T: DerefMut<Target=U>`时, 允许`&mut T`转换为`&mut U`;
* 当`T: Deref<Target=U>`时, 允许`&mut T`转换为`&U`.


例:
``` rust
struct MyBox<T>(T);

impl<T> MyBox<T> {
  fn new(x: T) -> MyBox<T> {
    MyBox(x)
  }
}

use std::ops::Deref;
impl<T> Deref for MyBox<T> {
  type Target = T;

  // 返回一个指向值的引用, 允许调用者通过*运算符访问值
  fn deref(&self) -> &T {
    &self.0
  }
}


fn hello(name: &str) {
  println!("Hello, {}", name);
}

fn main() {
  let m = MyBox::new(String::from("Rust"));

  // 解引用转换: &MyBox<String> => &String => &str
  hello(&m); // 等价于:
  hello(&(*m)[..]);
}
```


> Rust References Versus C++ References

> Assigning References

> References to References

> Comparing References

> References Are Never Null

> Borrowing References to Arbitrary Expressions

> References to Slices and Trait Objects

## 5.3 Reference Safety

> Borrowing a Local Variable

Rust tries to assign each reference type in the program a **lifetime** that meets the constraints imposed by how it is used.
* a lifetime is some stretch of the program fo wichi a reference chould be safe to use
	- a statement
	- an expression
	- the scope of some variable
	- ...
* compile-time: figments of Rust's compile-time imagination
* run-time: nothing but an address, its lifetime is part of its type, has no run-time representation.

> Receiving References as Function Arguments

> Passing References to Functions

> Returning References

> Structs Containing References

> Distinct Lifetime Parameters

> Omitting Lifetime Parameters

## 5.4 Sharing Versus Mutation

Rust's rules for mutation and sharing:
* shared access is read-only access.
* mutable access is exclusive access.

Figure 5-9. Borrowing a reference affects what you can do with other values in the same ownership tree
* the path of ownership leading to the reference cannot be changed for the reference's lifetime.
	- for shared borrow:: read-only.
	- for mutable borrow: inaccessible.
* ok:
	- multiple shared borrow
	- reborrow shared as shared
	- reborrow mutable from mutable
	- reborrowing shared from mutable and not overlap with existing mutable
* error:
	- assign to after borrowd
	- borrow as mutable after borrowed as immutable
	- borrow as mutable more than once
	- use/access after borrowed as mutable
	- reborrow shared as mutable
## 5.5 Taking Arms Against a Sea of Objects

# 6 Expressions

## 6.1 An Expression Language

## 6.2 Precedence and Associativity

* [表达式的优先级](https://doc.rust-lang.org/reference/expressions.html#expression-precedence)

按优先级从高到底:

| 表达式类型       | 示例                                                                                                                                                                                                                                                                                          | 相关特质                                                                    |                                                                                                                                                            |     |
| :--------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| 数组字面量       | `[1,2,3]`                                                                                                                                                                                                                                                                                     |                                                                             |                                                                                                                                                            |     |
| 重复的数组字面量 | `[0; 50]`                                                                                                                                                                                                                                                                                     |                                                                             |                                                                                                                                                            |     |
| 元组             | `(6, "crullers")`                                                                                                                                                                                                                                                                             |                                                                             |                                                                                                                                                            |     |
| 分组             | `(2 + 2)`                                                                                                                                                                                                                                                                                     |                                                                             |                                                                                                                                                            |     |
| 语句块           | `{ f(); g() }`                                                                                                                                                                                                                                                                                |                                                                             |                                                                                                                                                            |     |
| 控制流表达式     | `if ok { f() }`<br>`if ok { 1 } else {0}`<br>`if let some(x) = f() { x } else { 0 }`<br>`match x { None => 0, _ => 1 }`<br>`for v in e { f(v); }`<br>`while ok { ok = f(); }`<br>`while let Some(x) = it.next() { f(x); }`<br>`loop { next_event(); }`<br>`break`<br>`continue`<br>`return 0` | <br><br><br><br>`std::iter::IntoIterator`                                   |                                                                                                                                                            |     |
| 宏调用           | `println!("ok")`                                                                                                                                                                                                                                                                              |                                                                             |                                                                                                                                                            |     |
| 路径             | `std::f64::consts::PI`                                                                                                                                                                                                                                                                        |                                                                             |                                                                                                                                                            |     |
| 结构体字面量     | `Point {x: 0, y: 0}`                                                                                                                                                                                                                                                                          |                                                                             |                                                                                                                                                            |     |
| 元组字段访问     | `pair.0`                                                                                                                                                                                                                                                                                      | `Deref`、`DerefMut`                                                         |                                                                                                                                                            |     |
| 结构体字段访问   | `point.x`                                                                                                                                                                                                                                                                                     | `Deref`、`DerefMut                                                          |                                                                                                                                                            |     |
| 方法调用         | `point.translate(50, 50)`                                                                                                                                                                                                                                                                     | `Deref`、`DerefMut                                                          |                                                                                                                                                            |     |
| 函数调用         | `stdin()`                                                                                                                                                                                                                                                                                     | `Fn(Arg0, ...) -> T`<br>`FnMut(Arg0, ...) -> T`<br>`FnOnce(Arg0, ...) -> T` |                                                                                                                                                            |     |
| 索引`arr[0]`     | `Index`、`IndexMut`、`Deref`、`DerefMut`                                                                                                                                                                                                                                                      |                                                                             |                                                                                                                                                            |     |
| 错误检测         | `create_dir("tmp")?`                                                                                                                                                                                                                                                                          |                                                                             |                                                                                                                                                            |     |
| 逻辑/位的非      | `!ok`                                                                                                                                                                                                                                                                                         | `Not`                                                                       |                                                                                                                                                            |     |
| 补               | `-num`                                                                                                                                                                                                                                                                                        | `Neg`                                                                       |                                                                                                                                                            |     |
| 解引用           | `*ptr`                                                                                                                                                                                                                                                                                        | `Deref`、`DerefMut`                                                         |                                                                                                                                                            |     |
| 借               | `&val`                                                                                                                                                                                                                                                                                        |                                                                             |                                                                                                                                                            |     |
| 类型转换         | `x as u32`                                                                                                                                                                                                                                                                                    |                                                                             |                                                                                                                                                            |     |
| 乘               | `n * 2`                                                                                                                                                                                                                                                                                       | `Mul`                                                                       |                                                                                                                                                            |     |
| 除               | `n / 2`                                                                                                                                                                                                                                                                                       | `Div`                                                                       |                                                                                                                                                            |     |
| 取模             | `n % 2`                                                                                                                                                                                                                                                                                       | `Rem`                                                                       |                                                                                                                                                            |     |
| 加               | `n + 1`                                                                                                                                                                                                                                                                                       | `Add`                                                                       |                                                                                                                                                            |     |
| 减               | `n - 1`                                                                                                                                                                                                                                                                                       | `Sub`                                                                       |                                                                                                                                                            |     |
| 左移位           | `n << 1`                                                                                                                                                                                                                                                                                      | `Shl`                                                                       |                                                                                                                                                            |     |
| 右移位           | `n >> 1`                                                                                                                                                                                                                                                                                      | `Shr`                                                                       |                                                                                                                                                            |     |
| 位与             | `n & 1`                                                                                                                                                                                                                                                                                       | `BitAnd`                                                                    |                                                                                                                                                            |     |
| 位异或           | `n ^ 1`                                                                                                                                                                                                                                                                                       | `BitXor`                                                                    |                                                                                                                                                            |     |
| 位或             | `n                                                                                                                                                                                                                                                                                            | 1`                                                                          | `BitOr`                                                                                                                                                    |     |
| 小于             | `n < 1`                                                                                                                                                                                                                                                                                       | `std::com::PartialOrd`                                                      |                                                                                                                                                            |     |
| 小于等于         | `n <= 1`                                                                                                                                                                                                                                                                                      | `std::com::PartialOrd`                                                      |                                                                                                                                                            |     |
| 大于             | `n > 1`                                                                                                                                                                                                                                                                                       | `std::com::PartialOrd`                                                      |                                                                                                                                                            |     |
| 大于等于         | `n >= 1`                                                                                                                                                                                                                                                                                      | `std::com::PartialOrd`                                                      |                                                                                                                                                            |     |
| 等于             | `n == 1`                                                                                                                                                                                                                                                                                      | `std::com::PartialEq`                                                       |                                                                                                                                                            |     |
| 不等于           | `n != 1`                                                                                                                                                                                                                                                                                      | `std::com::PartialEq`                                                       |                                                                                                                                                            |     |
| 逻辑与           | `x.ok && y.ok`                                                                                                                                                                                                                                                                                |                                                                             |                                                                                                                                                            |     |
| 逻辑或           | `x.ok                                                                                                                                                                                                                                                                                         |                                                                             | y.ok`                                                                                                                                                      |     |
| 范围             | `start .. stop`                                                                                                                                                                                                                                                                               |                                                                             |                                                                                                                                                            |     |
| 赋值             | `x = val`                                                                                                                                                                                                                                                                                     |                                                                             |                                                                                                                                                            |     |
| 复合赋值         | `x *= 1`<br>`x /= 1`<br>`x %= 1`<br>`x += 1`<br>`x -= 1`<br>`x <<= 1`<br>`x >>= 1`<br>`x &= 1`<br>`x ^= 1`<br>`x                                                                                                                                                                              | = 1`                                                                        | `MulAssign`<br>`DivAssign`<br>`RemAssign`<br>`AddAssign`<br>`SubAssign`<br>`ShlAssign`<br>`ShrAssign`<br>`BitAndAssign`<br>`BitXorAssign`<br>`BitOrAssign` |     |
| 闭包             | `                                                                                                                                                                                                                                                                                             | x, y                                                                        | x + y`                                                                                                                                                     |     |

* 可被链在一起的操作符是左结合的: `*`、`/`、`%`、`+`、`-`、`<<`、`>>`、`&`、`^`、`|`、`&&`、`||`、`as`
* 不可被链在一起的操作符: 比较操作符、赋值操作符、范围操作符


## 6.3 Blocks and Semicolons
* 语句块是表达式
* 语句块的最后一行行尾有分号(`;`)时, 返回值为`()`; 没有分号时, 返回值是最后一个表达式的值
## 6.4 Declarations
``` rust
let name: type = expr;
```
* `let`声明变量时可以不初始化
``` rust
let name;
if user.has_nickname() {
  name = user.nickname();
} else {
  name = generate_unique_name();
  user.register(&name);
}
```
* 覆盖声明
``` rust
for line in file.lines() {  // 变量line: Result<String, io::Error>
  let line = line?;         // 变量line: String
  ...
}
```
* 语句块中可以包含项声明.
## 6.5 if and match
``` rust
if condition1 {
  block1
} else if confition2 {
  block2
} else {
  blockn
}
```
``` rust
match value {
  pattern => expr,
  ...
}
```
## 6.6 if let
``` rust
if let pattern = expr {
  block1
} else {
  block2
}
```
## 6.7 Loops

## 6.8 Control Flow in Loops
* `while`、`while let`
``` rust
while condition {
  block
}

while let pattern = expr {

}
```
* `loop`
``` rust
loop {
  block
}
```
* `for`
``` rust
for pattern in collection {
  block
}
```
* `break`表达式退出包裹的循环
* `continue`表达式跳到下一迭代
* 循环可以用生命周期标记, 例:
``` rust
'search:
for room in apartment {
  for spot in room.hiding_spots() {
    if spot.contains(keys) {
      println!("your keys are {} in the {}.", spot, room);
      break 'earch;       // 退出外部循环
    }
  }
}
```
* `!`: 不会正常结束的表达式的类型
例:
``` rust
fn serve_forever(socket: ServerSocket, handler: ServerHandler) -> ! {
  socket.listen();
  loop {
    let s = socket.accept();
    handler.handle(s);
  }
}
```
## 6.9 return Expressions
* `return`表达式退出当前函数, 返回值给调用者

`?`操作符:

``` rust
let output = File::create(filename)?; // 等价于

let output = match File::create(filename) {
  Ok(f) => f,
  Err(err) => return Err(err)
}
```

## 6.10 Why Rust Has loop

## 6.11 Function and Method Calls
* 函数调用
``` rust
let x = gcd(1302, 462);
```
* 方法调用
``` rust
let room = player.location();
```
* 静态方法调用
``` rust
let mut numbers = Vec::new();

// ::<T>, turbofish
return Vec::<i32>::with_capacity(1000);
let ramp = (0 .. n).colllect::<Vec<i32>>();
```
## 6.12 Fields and Elements
``` rust
game.black_pawns      // 结构体字段
coords.1              // 元组元素
pieces[i]             // 数组元素

// 作为左值(lvalues)
game.black_pawns = 0x00ff0000_00000000_u64;
coords.1 = 0;
pieces[2] = Some(Piece::new(Black, knight, coords));
```

* `..`操作符

``` rust
let second_half = &game_moves[midpoint .. end];   // 提取切片

..            // RangeFull
a ..          // RangeFrom {start: a}
.. b          // RangeTo {end: b}
a .. b        // Range {start: a, end: b}

0 .. 4        // 0, 1, 2, 3
```

## 6.13 Reference Operators

* `*`操作符: 访问引用指向的值

``` rust
let padovan: Vec<u64> = ...
for elem in &padovan {          // elem: &u64
  draw_triangle(turtle, *elem); // *elem: u64
}
```
## 6.14 Arithmetic, Bitwise, Comparison, and Logical Operators
* 算术操作符
``` rust
+, wrapping_add()
*, wrapping_sub()
*, wrapping_mul()
/, wrapping_div()
%, wrapping_rem()
```

* 位操作符: `&`、`|`、`^`、`!`、`<<`、`>>`
* 比较操作符: `\==`、`!=`、`<`、`<=`、`>`、`>=`
* 逻辑操作符: `&&`、`||`

## 6.15 Assignment
* `\=` 赋值移动不可拷贝类型的值
* 支持复合赋值: `+=`、`*=`等

## 6.16 Type Casts
* `as`关键字

``` rust
let x = 17;
let index = x as usize;
```

* 内置数值类型可以互相转换
* `bool`、`char`、类C的`enum`类型, 可以转换为整数类型
* `mut`引用可以直接转换为非`mut`引用

解引用转换:

* `&String`类型的值直接转换为`&str`类型
* `&Vec<i32>`类型的值直接转换为`&[i32]`
* `&Box<Chessboard>`类型的值直接转换为`&Chessboard`

## 6.17 Closures

## 6.18 Onward

# 7 Error Handling
`?`操作符:

``` rust
use std::error:Error;
use std::fs::File;

fn main() -> Result<(), Box<dyn Error>> {
  let f = File::open("hello.txt")?;
  Ok(())
}
```

## 7.1 Panic

> Unwinding

`std::panic::catch_unwind()`

> Aborting

Rust does NOT try to unwind the stack:
* if a `.drop()` method triggers a second panic while Rust in still trying to clean up after the first: Rust stops unwinding and aborts the whole process.
* if compile with `-C panic=abort`, the first panic in program immediately aborts the process.
## 7.2 Result
`core::result::Result<T, E>`
```rust
pub enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

> Catching Errors

* `match` expression

methods of `Result<T, E>`
```rust
is_ok()
is_err()
// all consume the result
ok()
err()
unwrap_or(fallback)
unwrap_or_else(fallback_fn)
unwrap()
expect(message)

// references
as_ref() // Result<T, E> => Result<&T, &E>
as_mut() // Result<T, E> => Result<&mut T, &mut E>
```


> Result Type Aliases

* `std::io::Result<T>`
```rust
pub type Result<T> = result::Result<T, Error>; // std::io::Error
```

> Printing Errors

`std::error::Error`
* `std::io::Error`
* `std::fmt::Error`
* `std::str::Utf8Error`
* ...

```rust
println!() // {}, {:?}
err.to_string()
err.source()
```

crate: `anyhow`

> Propagating Errors

`?` operator
`try!()` macro: used in older code

> Working with Multiple Error Types

> Dealing with Errors That Can't Happen

> Ignoring Errors

> Handling Errors in main()

> Declaring a Custom Error Type

> Why Results?

# 8 Crates and Modules


## 8.1 Crates

> Editions

> Build Profiles

## 8.2 Modules

> Nested Modules

> Modules in Separate Files

> Paths and Imports

> The Standard Prelude

> Making use Declarations pub

> Making Struct Fields pub

> Statics and Constants

## 8.3 Turning a Program into a Library

## 8.4 The src/bin Directory

## 8.5 Attributes

## 8.6 Tests and Documentation

> Integration Tests

> Documentation

```shell
cargo doc --no-deps --open
```

* `///`
* `#[doc = "..."]`
* `//!`: attach comment to the enclosing module/crate
* `#![doc = "..."]`: attach comment to the enclosing module/crate

The content of a doc comment is treated as **Markdown**, in which can use Rust item paths:
```rust
/// [`VascularPath`]
/// [`Root`][r]
/// [`Leaf`](leaves::Leaf)
///
/// [r]: roots.Root
```

search alias
```rust
#[doc(alias = "route")]
pub struct VascularPath {
	// ...
}
```


block code in doc comment:
```rust
/// A block of code in a doc comment:
///
/// if samples::everything().works() {
/// println!("ok");
/// }
///
/// Another snippet, the same code, but written differently:
///
/// ```
/// if samples::everything().works() {
/// println!("ok");
/// }
/// ```
```


> Doc-Tests

## 8.7 Specifying Dependencies

> Versions

> Cargo.lock

## 8.8 Publishing Crates to crates.io

## 8.9 Workspaces

## 8.10 More Nice Things

# 9 Structs


## 9.1 Named-Field Structs

## 9.2 Tuple-Like Structs

## 9.3 Unit-Like Structs

## 9.4 Struct Layout

## 9.5 Defining Methods with impl

> Passing Self as a Box, Rc, or Arc

> Type-Associated Functions

## 9.6 Associated Consts

## 9.7 Generic Structs

## 9.8 Generic Structs with Lifetime Parameters

## 9.9 Generic Structs with Constant Parameters

## 9.10 Deriving Common Traits for Struct Types

## 9.11 Interior Mutability

# 10 Enums and Patterns

## 10.1 Enums

* C-style enums
	- constructors/variants with no data: unit-like structs

> Enums with Data

* tuple variants
* struct variants

> Enums in Memory

> Rich Data Structures Using Enums

crate: `serde_json`

> Generic Enums

## 10.2 Patterns
可以使用模式的场景:

* `match`分支
* `if let`条件表达式
* `while let`条件循环
* `for`循环
* `let`语句
* 函数的参数


模式:
Table 10-1. Patterns

| 模式类型     | 示例                                                                                | 说明                                             |     |
| :----------- | :---------------------------------------------------------------------------------- | :----------------------------------------------- | --- |
| 字面量       | `100`, `"name"`                                                                     | 匹配精确值, `const`值也允许                      |     |
| 范围         | `0 ... 100`, `'a' ... 'k'`                                                          | 匹配在范围中的值: `[0, 100]`                     |     |
| 通配符       | `_`                                                                                 | 匹配任何值, 并忽略它                             |     |
| 变量         | `name`, `mut count`                                                                 | 类似于`_`, 但移动或拷贝值到新的本地变量中        |     |
| ref变量      | `ref field`, `ref mut field`                                                        | 借匹配的值的引用, 而不是移动或拷贝它             |     |
| 与子模式绑定 | `val @ 0 ... 99`, `ref circle @ Shape::Circle{..}`                                  | 匹配`@`右侧的模式, 将匹配值绑定到`@`左侧的变量上 |     |
| 枚举模式     | `Some(value)`, `None`, `Pet::Orca`                                                  |                                                  |     |
| 元组模式     | `(key, value)`, `(r, g, b)`                                                         |                                                  |     |
| 结构体模式   | `Color(r,g,b)`, `Point{x,y}`, `Card{suit:Clubs, rank: n}`, `Account {id, name, ..}` |                                                  |     |
| 引用         | `&value`, `&(k,v)`                                                                  | 只匹配引用值                                     |     |
| 多个模式     | `'a' \| 'A'`                                                                        | 只在`match`中有效                                |     |
| 护卫表达式   | `x if x * x <= r2`                                                                  | 只在`match`中有效                                |     |
|              |                                                                                     |                                                  |     |
|              |                                                                                     |                                                  |     |



> Literals, Variables, and Wildcards in Patterns

> Tuple and Struct Patterns

> Array and Slice Patterns

> Reference Patterns

> Match Guards

> Matching Multiple Possibilities

> Binding with @ Patterns

> Where Patterns Are Allowed

> Populating a Binary Tree

## 10.3 The Big Picture

# 11 Traits and Generics
trait: `std::io::Write`
* `&mut dyn Write`: a mutable reference to any value that implements the `Write` trait.
	- `dyn Write`: trait object
generics:
* `<T: Ord>`: any type `T` that imeplemts the `Ord` trait.

## 11.1 Using Traits
* `std::io::Write`
* `std::iter::Iterator`
* `std::clone::Clone`
* `std::fmt::Debug`: `println!()` with `{:?}` format specifier

> Trait Objects

trait对象被专门用于抽象某些共有行为.

trait对象能够指向实现了指定trait的类型实例, 以及一个在运行时查找trait方法的表.

创建trait对象: 选用一种指针(例如`&`引用或`Box<T>`智能指针等), 并添加`dyn`关键字与指定相关trait. 例:

``` rust
pub trait Draw {
  fn draw(&self);
}

pub struct Screen {
  pub components: Vec<Box<dyn Draw>>,
}

// 使用带有trait约束的泛型参数
//pub struct Screen<T: Draw> {
//  pub components: Vec<T>,
//}
```


> Generic Functions and Type Parameters

> Which to Use

## 11.2 Defining and Implementing Traits

> Default Methods

> Traits and Other Peopleâs Types

> Self in Traits

> Subtraits

> Type-Associated Functions

## 11.3 Fully Qualified Method Calls

## 11.4 Traits That Define Relationships Between Types

> Associated Types (or How Iterators Work)

> Generic Traits (or How Operator Overloading Works)

> impl Trait

> Associated Consts

## 11.5 Reverse-Engineering Bounds

## 11.6 Traits as a Foundation

# 12 Operator Overloading


## 12.1 Arithmetic and Bitwise Operators

> Unary Operators

> Binary Operators

> Compound Assignment Operators

## 12.2 Equivalence Comparisons

## 12.3 Ordered Comparisons

## 12.4 Index and IndexMut

## 12.5 Other Operators

# 13 Utility Traits
* `Write`: `write_fmt()`
* `FromStr`: `from_str()`


## 13.1 Drop

## 13.2 Sized

## 13.3 Clone

## 13.4 Copy

## 13.5 Deref and DerefMut

## 13.6 Default

## 13.7 AsRef and AsMut

## 13.8 Borrow and BorrowMut

## 13.9 From and Into

## 13.10 TryFrom and TryInto

## 13.11 ToOwned

## 13.12 Borrow and ToOwned at Work: The Humble Cow

# 14 Closures

* 闭包由参数列表(`||`之间)、表达式构成; 调用闭包与调用函数语法相同

``` rust
let is_even = |x| x % 2 == 0;
let is_even = |x: u64| -> bool { x % 2 == 0 };
assert_eq!(is_even(14), true);
```

## 14.1 Capturing Variables

> Closures That Borrow

> Closures That Steal

## 14.2 Function and Closure Types

* `fn(&City) -> bool`: `fn` type, for functions only
* `Fn(&City) -> bool`: `Fn` trait, for functions and closures

## 14.3 Closure Performance

## 14.4 Closures and Safety

> Closures That Kill

> FnOnce

```rust
trait Fn() -> R {
	fn call(&self) -> R;     // reference
}

trait FnOnce() -> R {
	fn call_once(self) -> R; // value
}
```

> FnMut

```rust
trait FnMux() -> R {
	fn call_mut(&mut ref) -> R; // mutable reference
}
```
* `FnOnce()`: `|| drop(v)`
	- `FnMut()`: `|arg| v.push(arg)`
		- `Fn()`: `|arg| arg + 1`, `|arg| v.contains(arg)`


> Copy and Clone for Closures

## 14.5 Callbacks

## 14.6 Using Closures Effectively

# 15 Iterators


## 15.1 The Iterator and IntoIterator Traits

## 15.2 Creating Iterators

> iter and iter_mut Methods

> IntoIterator Implementations

> from_fn and successors

> drain Methods

> Other Iterator Sources

## 15.3 Iterator Adapters

> map and filter

> filter_map and flat_map

> flatten

> take and take_while

> skip and skip_while

> peekable

> fuse

> Reversible Iterators and rev

> inspect

> chain

> enumerate

> zip

> by_ref

> cloned, copied

> cycle

## 15.4 Consuming Iterators

> Simple Accumulation: count, sum, product

> max, min

> max_by, min_by

> max_by_key, min_by_key

> Comparing Item Sequences

> any and all

> position, rposition, and ExactSizeIterator

> fold and rfold

> try_fold and try_rfold

> nth, nth_back

> last

> find, rfind, and find_map

> Building Collections: collect and FromIterator

> The Extend Trait

> partition

> for_each and try_for_each

## 15.5 Implementing Your Own Iterators

# 16 Collections


## 16.1 Overview

## 16.2 `Vec<T>`

> Accessing Elements

> Iteration

> Growing and Shrinking Vectors

> Joining

> Splitting

> Swapping

> Filling

> Sorting and Searching

> Comparing Slices

> Random Elements

> Rust Rules Out Invalidation Errors

## 16.3 `VecDeque<T>`

## 16.4 `BinaryHeap<T>`

## 16.5 `HashMap<K, V>` and `BTreeMap<K, V>`

> Entries

> Map Iteration

## 16.6 `HashSet<T>` and `BTreeSet<T>`

> Set Iteration

> When Equal Values Are Different

> Whole-Set Operations

## 16.7 Hashing

## 16.8 Using a Custom Hashing Algorithm

## 16.9 Beyond the Standard Collections

# 17 Strings and Text


## 17.1 Some Unicode Background

> ASCII, Latin-1, and Unicode

> UTF-8

> Text Directionality

## 17.2 Characters (char)

> Classifying Characters

> Handling Digits

> Case Conversion for Characters

> Conversions to and from Integers

## 17.3 String and str

> Creating String Values

> Simple Inspection

> Appending and Inserting Text

> Removing and Replacing Text

> Conventions for Searching and Iterating

> Patterns for Searching Text

> Searching and Replacing

> Iterating over Text

> Trimming

> Case Conversion for Strings

> Parsing Other Types from Strings

> Converting Other Types to Strings

> Borrowing as Other Text-Like Types

> Accessing Text as UTF-8

> Producing Text from UTF-8 Data

> Putting Off Allocation

> Strings as Generic Collections

## 17.4 Formatting Values

> Formatting Text Values

> Formatting Numbers

> Formatting Other Types

> Formatting Values for Debugging

> Formatting Pointers for Debugging

> Referring to Arguments by Index or Name

> Dynamic Widths and Precisions

> Formatting Your Own Types

> Using the Formatting Language in Your Own Code

## 17.5 Regular Expressions

> Basic Regex Use

> Building Regex Values Lazily

## 17.6 Normalization

> Normalization Forms

> The unicode-normalization Crate

# 18 Input and Output


## 18.1 Readers and Writers

> Readers

> Buffered Readers

> Reading Lines

> Collecting Lines

> Writers

> Files

> Seeking

> Other Reader and Writer Types

> Binary Data, Compression, and Serialization

## 18.2 Files and Directories

> OsStr and Path

> Path and PathBuf Methods

> Filesystem Access Functions

> Reading Directories

> Platform-Specific Features

## 18.3 Networking

# 19 Concurrency


## 19.1 Fork-Join Parallelism

> spawn and join

> Error Handling Across Threads

> Sharing Immutable Data Across Threads

> Rayon

> Revisiting the Mandelbrot Set

## 19.2 Channels

> Sending Values

> Receiving Values

> Running the Pipeline

> Channel Features and Performance

> Thread Safety: Send and Sync

> Piping Almost Any Iterator to a Channel

> Beyond Pipelines

## 19.3 Shared Mutable State

> What Is a Mutex?

> `Mutex<T>`

> mut and Mutex

> Why Mutexes Are Not Always a Good Idea

> Deadlock

> Poisoned Mutexes

> Multiconsumer Channels Using Mutexes

> Read/Write Locks (`RwLock<T>`)

> Condition Variables (Condvar)

> Atomics

> Global Variables

## 19.4 What Hacking Concurrent Code in Rust Is Like

# 20 Asynchronous Programming

concepts:
* futures
* asynchronous functions: `async fn`
* `await` expressions
* tasks
* `block_on` executor
* `spawn_local` executor
* asynchronous blocks: `async { }`
* `spawn` executor
* `Pin`

## 20.1 From Synchronous to Asynchronous

> Futures

* `std::future::Future`

> Async Functions and Await Expressions

> Calling Async Functions from Synchronous Code: block_on

> Spawning Async Tasks

> Async Blocks

> Building Async Functions from Async Blocks

> Spawning Async Tasks on a Thread Pool

> But Does Your Future Implement Send?

> Long Running Computations: yield_now and spawn_blocking

> Comparing Asynchronous Designs

> A Real Asynchronous HTTP Client

## 20.2 An Asynchronous Client and Server

> Error and Result Types

> The Protocol

> Taking User Input: Asynchronous Streams

> Sending Packets

> Receiving Packets: More Asynchronous Streams

> The Clientâs Main Function

> The Serverâs Main Function

> Handling Chat Connections: Async Mutexes

> The Group Table: Synchronous Mutexes

> Chat Groups: tokioâs Broadcast Channels

## 20.3 Primitive Futures and Executors: When Is a Future Worth Polling Again?

> Invoking Wakers: spawn_blocking

> Implementing block_on

## 20.4 Pinning

> The Two Life Stages of a Future

> Pinned Pointers

> The Unpin Trait

## 20.5 When Is Asynchronous Code Helpful?

# 21 Macros

* 声明宏: `macro_rules!`
* 过程宏
* 自定义派生宏: `#[proc_macro_derive(Xxx)`
* 属性宏: `#[proc_macro_attribute]`
* 函数宏: `#[proc_macro]
## 21.1 Macro Basics

> Basics of Macro Expansion

> Unintended Consequences

> Repetition

## 21.2 Built-In Macros

## 21.3 Debugging Macros

## 21.4 Building the json! Macro

> Fragment Types

> Recursion in Macros

> Using Traits with Macros

> Scoping and Hygiene

> Importing and Exporting Macros

## 21.5 Avoiding Syntax Errors During Matching

## 21.6 Beyond macro_rules!

* [Procedural Macros for Generating Code from Attributes](https://doc.rust-lang.org/book/ch19-06-macros.html#procedural-macros-for-generating-code-from-attributes)
* [Cargo build scripts](https://doc.rust-lang.org/cargo/reference/build-scripts.html#case-study-code-generation)

# 22 Unsafe Code

不安全超能力(unsafe superpower):

* 解引用裸指针
* 调用不安全的函数或方法
* 访问或修改可变的静态变量
* 实现不安全trait
## 22.1 Unsafe from What?

## 22.2 Unsafe Blocks

## 22.3 Example: An Efficient ASCII String Type

## 22.4 Unsafe Functions

## 22.5 Unsafe Block or Unsafe Function?

## 22.6 Undefined Behavior

## 22.7 Unsafe Traits

## 22.8 Raw Pointers

> Dereferencing Raw Pointers Safely

> Example: RefWithFlag

> Nullable Pointers

> Type Sizes and Alignments

> Pointer Arithmetic

> Moving into and out of Memory

> Example: GapBuffer

> Panic Safety in Unsafe Code

## 22.9 Reinterpreting Memory with Unions

## 22.10 Matching Unions

## 22.11 Borrowing Unions

# 23 Foreign Functions


## 23.1 Finding Common Data Representations

## 23.2 Declaring Foreign Functions and Variables

## 23.3 Using Functions from Libraries

## 23.4 A Raw Interface to libgit2

## 23.5 A Safe Interface to libgit2

## 23.6 Conclusion



# See Also
* CN 
  * https://github.com/MeouSker77/ProgrammingRust
  * https://blog.fudenglong.site/Programming-Rust/
* [The Little Book of Rust Macros](https://danielkeep.github.io/tlborm/book/)


Crates
* [actix-web](https://crates.io/crates/actix-web): Actix Web is a powerful, pragmatic, and extremely fast web framework for Rust
	- [Home](https://actix.rs/)
* [serde](https://crates.io/crates/serde): Serde is a framework for serializing and deserializing Rust data structures efficiently and generically.
* `num`
* [image](https://crates.io/crates/image): Imaging library. Provides basic image processing and encoders/decoders for common image formats.
* [text-colorizer](https://crates.io/crates/text-colorizer): Transitionary package. - last update 2020-12-09
* [regex](https://crates.io/crates/regex): An implementation of regular expressions for Rust. This implementation uses finite automata and guarantees linear time matching on all inputs.
* [async-std](https://crates.io/crates/async-std): Async version of the Rust standard library
* async-trait
* argonautica
* [tokio](https://crates.io/crates/tokio): An event-driven, non-blocking I/O platform for writing asynchronous I/O backed applications.


* [diesel](https://crates.io/crates/diesel): A safe, extensible ORM and Query Builder for PostgreSQL, SQLite, and MySQL.