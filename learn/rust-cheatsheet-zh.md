# Rust 速查表 (Java 开发者指南)

## 目录
- [基本语法对比](#基本语法对比)
  - [变量声明](#变量声明)
  - [类型标注](#类型标注)
- [所有权与借用 (Rust 核心概念)](#所有权与借用-rust-核心概念)
- [数据类型](#数据类型)
  - [基本类型](#基本类型)
  - [字符串类型 (关键区别)](#字符串类型-关键区别)
  - [数组与向量](#数组与向量)
  - [元组](#元组)
  - [Option 类型 (空值替代)](#option-类型-空值替代)
- [控制流](#控制流)
  - [条件](#条件)
  - [循环](#循环)
- [函数](#函数)
- [结构体 (类似 Java 类)](#结构体-类似-java-类)
  - [方法](#方法)
- [枚举 (比 Java 更强大)](#枚举-比-java-更强大)
  - [Option 枚举（标准库）](#option-枚举标准库)
  - [Result 枚举（错误处理）](#result-枚举错误处理)
- [模式匹配](#模式匹配)
- [Trait (类似 Java 接口)](#trait-类似-java-接口)
  - [常用 Trait](#常用-trait)
- [错误处理](#错误处理)
- [常用模式](#常用模式)
  - [迭代器](#迭代器)
  - [闭包](#闭包)
  - [智能指针](#智能指针)
- [并发](#并发)
- [常用宏](#常用宏)
- [模块系统](#模块系统)
- [生命周期（高级）](#生命周期高级)
- [Rust 代码阅读最佳实践 (20 条)](#rust-代码阅读最佳实践-20-条)
- [Java vs Rust 快速参考](#java-vs-rust-快速参考)
- [阅读建议](#阅读建议)
- [练习建议](#练习建议)

## 基本语法对比

### 变量声明
```rust
// Rust - 默认不可变
let x = 5;
let mut y = 10;  // 可变

// Java
int x = 5;
Gfinal int z = 5;  // final = Rust的默认行为
```

### 类型标注
```rust
let x: i32 = 5;
let s: &str = "hello";
let v: Vec<i32> = vec![1, 2, 3];
```

## 所有权与借用 (Rust 核心概念)

```rust
// 所有权转移
let s1 = String::from("hello");
let s2 = s1;  // s1的所有权转移给s2，s1不再可用

// 借用
let s1 = String::from("hello");
let len = calculate_length(&s1);  // 不可变借用

// 可变借用
let mut s = String::from("hello");
let r = &mut s;  // 同一时刻只能有一个可变借用
```

### 基本原则
- 每个值有且只有一个所有者
- 当所有者超出作用域，值被释放
- 可以有多个不可变借用 或 一个可变借用

## 数据类型

### 基本类型
```rust
let bool_val: bool = true;
let i: i32 = -42;        // 有符号整数
let u: u32 = 42;         // 无符号整数
let f: f64 = 3.14;       // 浮点数
let c: char = '中';      // Unicode 字符
```

### 字符串类型 (关键区别)
```rust
// &str - 字符串切片，不可变，类似Java的String引用
let s: &str = "hello";

// String - 堆分配的可增长字符串
let mut s: String = String::from("hello");
s.push_str(" world");
```

### 数组与向量
```rust
// 数组 - 固定大小，栈分配
let arr: [i32; 3] = [1, 2, 3];

// 向量 - 可增长，堆分配
let mut v: Vec<i32> = vec![1, 2, 3];
v.push(4);
```

### 元组
```rust
let tup: (i32, f64, &str) = (500, 6.4, "hello");
let (x, y, z) = tup;  // 解构
let first = tup.0;    // 索引访问
```

### Option 类型 (空值替代)
```rust
// Rust 没有 null，使用 Option
enum Option<T> {
    Some(T),
    None,
}

let some_number: Option<i32> = Some(5);
let absent_number: Option<i32> = None;

// 使用
match some_number {
    Some(n) => println!("数字是 {}", n),
    None => println!("没有值"),
}

// 或使用 unwrap() - 为 None 时会 panic
let x = some_number.unwrap();

// 或使用安全的方法
let x = some_number.unwrap_or(0);
```

## 控制流

### 条件
```rust
let number = 6;

if number < 5 {
    println!("小于5");
} else if number < 10 {
    println!("小于10");
} else {
    println!("其他");
}

// if 作为表达式
let condition = true;
let number = if condition { 5 } else { 6 };
```

### 循环
```rust
// loop - 无限循环
loop {
    println!("再次!");
    break;  // 跳出循环
}

// while
let mut number = 3;
while number != 0 {
    println!("{}!", number);
    number -= 1;
}

// for - 最常用
let a = [10, 20, 30, 40, 50];
for element in a.iter() {
    println!("值是: {}", element);
}

// 范围
for number in 1..4 {  // 1,2,3
    println!("{}!", number);
}

for number in 1..=4 {  // 1,2,3,4
    println!("{}!", number);
}
```

## 函数

```rust
// 函数定义
fn add(x: i32, y: i32) -> i32 {
    x + y  // 最后一个表达式无需分号，作为返回值
}

// 早期返回
fn divide(x: i32, y: i32) -> Option<i32> {
    if y == 0 {
        return None;  // 早期返回需要分号
    }
    Some(x / y)
}

// 调用
let result = add(1, 2);
```

## 结构体 (类似 Java 类)

```rust
// 定义
struct User {
    username: String,
    email: String,
    active: bool,
}

// 创建实例
let user = User {
    email: String::from("someone@example.com"),
    username: String::from("someusername123"),
    active: true,
};

// 访问字段
println!("用户名: {}", user.username);

// 元组结构体
struct Color(i32, i32, i32);
let black = Color(0, 0, 0);

// 单元结构体（无字段）
struct AlwaysEqual;
```

### 方法
```rust
impl User {
    // 关联方法（类似静态方法）
    fn new(email: String, username: String) -> User {
        User {
            email,
            username,
            active: true,
        }
    }

    // 方法
    fn is_active(&self) -> bool {
        self.active
    }
}

let user = User::new(
    String::from("email@example.com"),
    String::from("username")
);
```

## 枚举 (比 Java 更强大)

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

let home = IpAddr::V4(127, 0, 0, 1);
let loopback = IpAddr::V6(String::from("::1"));

// 带数据的枚举
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

impl Message {
    fn call(&self) {
        // ...
    }
}
```

### Option 枚举（标准库）
```rust
let some_value = Some(5);
let none_value: Option<i32> = None;
```

### Result 枚举（错误处理）
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}

// 使用
fn divide(x: i32, y: i32) -> Result<i32, String> {
    if y == 0 {
        Err(String::from("不能除以零"))
    } else {
        Ok(x / y)
    }
}

let result = divide(10, 2);
match result {
    Ok(value) => println!("结果: {}", value),
    Err(e) => println!("错误: {}", e),
}

// 快速传播错误
fn read_file() -> Result<String, io::Error> {
    let content = fs::read_to_string("file.txt")?;
    Ok(content)
}
```

## 模式匹配

```rust
let number = 7;

match number {
    1 => println!("一"),
    2 | 3 | 4 => println!("二三四"),
    5..=10 => println!("5到10"),
    _ => println!("其他"),  // _ 是通配符，必须匹配所有情况
}

// 匹配 Option
fn plus_one(x: Option<i32>) -> Option<i32> {
    match x {
        None => None,
        Some(i) => Some(i + 1),
    }
}

// if let (只关心一种情况)
let some_value = Some(7);
if let Some(n) = some_value {
    println!("值是: {}", n);
}
```

## Trait (类似 Java 接口)

```rust
// 定义 trait
trait Summary {
    fn summarize(&self) -> String;
}

// 为类型实现 trait
struct Article {
    title: String,
    content: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{}: {}", self.title, self.content)
    }
}

// 默认实现
trait Summary {
    fn summarize(&self) -> String {
        String::from("(读取更多...)")
    }
}

// Trait 作为参数
fn notify(item: &impl Summary) {
    println!("新文章! {}", item.summarize());
}

// Trait bound
fn notify<T: Summary>(item: &T) {
    println!("新文章! {}", item.summarize());
}
```

### 常用 Trait
```rust
// Display - 可打印
// Debug - 可调试打印
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

// Clone - 克隆
#[derive(Clone)]
struct Point {
    x: i32,
    y: i32,
}

// Copy - 复制类型（值语义）
#[derive(Copy, Clone)]
struct Point {
    x: i32,
    y: i32,
}
```

## 错误处理

```rust
// 可恢复错误 - Result
use std::fs::File;

fn open_file() -> Result<File, std::io::Error> {
    let f = File::open("hello.txt")?;

    Ok(f)
}

// 不可恢复错误 - panic!
// panic!("出错了!");

// 安全地解包
let value = Some(10);
let unwrapped = value.expect("应该有值");
```

## 常用模式

### 迭代器
```rust
let v = vec![1, 2, 3, 4, 5];

let iter = v.iter();
let total: i32 = iter.sum();

// map, filter 等
let doubled: Vec<i32> = v.iter().map(|x| x * 2).collect();

let filtered: Vec<&i32> = v.iter().filter(|x| **x > 2).collect();
```

### 闭包
```rust
let add_one = |x| x + 1;
let result = add_one(5);

// 带类型标注
let add_one = |x: i32| -> i32 { x + 1 };

// 捕获环境
let x = 4;
let equal_to_x = |z| z == x;
```

### 智能指针
```rust
// Box<T> - 堆分配
let b = Box::new(5);

// Rc<T> - 引用计数（单线程）
use std::rc::Rc;
let a = Rc::new(5);
let b = Rc::clone(&a);

// Arc<T> - 原子引用计数（多线程）
use std::sync::Arc;
let a = Arc::new(5);
let b = Arc::clone(&a);
```

## 并发

```rust
// 创建线程
use std::thread;
use std::time::Duration;

thread::spawn(|| {
    for i in 1..10 {
        println!("子线程: {}", i);
        thread::sleep(Duration::from_millis(1));
    }
});

// 消息传递
use std::sync::mpsc;

let (tx, rx) = mpsc::channel();

thread::spawn(move || {
    let val = String::from("hi");
    tx.send(val).unwrap();
});

let received = rx.recv().unwrap();

// 共享状态
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let counter = Arc::clone(&counter);
    let handle = thread::spawn(move || {
        let mut num = counter.lock().unwrap();
        *num += 1;
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}
```

## 常用宏

```rust
// println! - 打印
println!("值: {}", x);
println!("调试输出: {:?}", y);

// vec! - 创建向量
let v = vec![1, 2, 3];

// assert! - 断言
assert!(x > 0);
assert_eq!(x, 10);

// panic! - 严重错误
panic!("出错了!");
```

## 模块系统

```rust
// lib.rs 或 main.rs
mod utils;  // 声明模块

// utils.rs
pub fn helper() {
    // 公开函数
}

fn private_helper() {
    // 私有函数
}

// 使用
use crate::utils::helper;
helper();

// 或
use crate::utils;
utils::helper();

// pub use - 将内部模块的项以当前模块路径对外暴露
mod internal {
    pub struct Config {
        pub name: String,
    }
}
// 外部用户可以直接 use my_crate::Config，
// 而不需要知道 internal 模块的存在
pub use internal::Config;

// 也常用于简化依赖库的类型路径
pub use std::io::Result as IoResult;
```

`pub use` 的核心用途：封装内部模块结构，对外提供简洁的 API 路径，避免暴露实现细节。

## 生命周期（高级）

```rust
// 函数中的生命周期
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

// 结构体中的生命周期
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("注意: {}", announcement);
        self.part
    }
}
```

## Rust 代码阅读最佳实践 (20 条)

### 类型系统相关
1. **优先使用 `&str` 而非 `String`**：函数参数优先使用 `&str`，只在需要修改或拥有字符串时使用 `String`
2. **理解 `Copy` vs `Clone`**：基本类型自动 Copy，需要手动 Clone 复杂数据结构
3. **使用 `#[derive(Debug)]`**：调试时打印结构体，快速查看数据结构
4. **避免 `unwrap()`**：生产代码中使用 `unwrap_or()`、`expect()` 或 `match` 处理错误

### 所有权和借用
5. **追踪所有权转移**：注意函数调用后变量是否仍可用（移动 vs 借用）
6. **优先使用引用**：函数参数优先传递 `&T` 或 `&mut T`，而非 `T`
7. **理解借用规则**：同一时刻要么多个不可变借用，要么一个可变借用
8. **使用 `Cow<str>`**：需要条件性所有权时考虑使用 `Cow<str>`（Copy on Write）

### 错误处理
9. **使用 `Result` 而非 panic**：可恢复错误返回 `Result<T, E>`，不可恢复错误才用 `panic!`
10. **使用 `?` 操作符**：简化错误传播，避免嵌套 `match` 表达式
11. **定义自定义错误类型**：复杂项目定义错误枚举并实现 `std::error::Error`
12. **提供上下文信息**：使用 `map_err()` 或 `.context()` 添加错误上下文

### 模式匹配
13. **穷举所有情况**：`match` 必须处理所有可能性，使用 `_` 通配剩余情况
14. **使用 `if let` 和 `while let`**：只关心单一模式时简化代码
15. **使用 `matches!` 宏**：快速检查值是否匹配模式

### 性能优化
16. **使用迭代器**：`iter().map().filter().collect()` 比手动循环更高效
17. **避免不必要的克隆**：借用而非克隆，使用 `&String` 或 `&str`
18. **使用 `Cow` 延迟分配**：不确定是否需要所有权时使用 `Cow`

### 代码组织
19. **合理使用 `pub`**：默认私有，只暴露必要的 API
20. **使用 `use` 简化路径**：导入常用类型和 trait，减少全限定路径

### 阅读代码技巧
- **查看 `impl` 块**：理解类型实现了哪些 trait
- **关注 `derive` 宏**：了解自动派生的 trait（Debug, Clone, Copy 等）
- **追踪 `?` 操作符**：理解错误传播链
- **注意 `'a` 生命周期**：理解引用的有效范围
- **查看 Cargo.toml**：了解项目依赖和特性

## Java vs Rust 快速参考

| Java | Rust |
|------|------|
| `class` | `struct` + `impl` |
| `interface` | `trait` |
| `null` | `Option<T>` |
| `Exception` | `Result<T, E>` |
| `final` | 默认行为 |
| `public/private` | `pub` / 默认私有 |
| `@Override` | 隐式实现 trait |
| `System.out.println` | `println!` |
| `new` | 无需关键字（除了 `Box::new`）|
| `this` | `self` |
| `super` | `super` |

## 阅读建议

1. **先看类型**：理解变量和函数的类型
2. **追踪所有权**：理解值如何移动和借用
3. **关注匹配**：`match` 是 Rust 的核心控制流
4. **理解错误处理**：使用 `Result` 而非异常
5. **看 impl 块**：了解类型实现了哪些行为

## 练习建议

1. 阅读简单的 Rust 项目代码
2. 关注 `match` 表达式和模式匹配
3. 理解 `Option` 和 `Result` 的使用
4. 注意所有权和借用模式
5. 查看 trait 定义和实现

祝学习愉快！ 🦀
