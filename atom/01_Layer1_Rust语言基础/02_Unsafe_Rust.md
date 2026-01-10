# Unsafe Rust

> Crossbeam 源码学习 · Layer 1 · Rust语言基础

---

## 1. 【30字核心】

**Unsafe Rust 是绕过编译器安全检查的机制，允许进行裸指针操作、调用 unsafe 函数等低级操作，是理解 crossbeam-epoch 底层原子操作和内存管理的关键。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### Unsafe Rust 的第一性原理 🎯

#### 1. 最基础的定义

**Unsafe = 告诉编译器"我保证这段代码是安全的，请相信我"**

仅此而已！Unsafe 不��"危险的代码"，而是"编译器无法验证但程序员保证安全的代码"。

#### 2. 为什么需要 Unsafe？

**核心问题：有些正确的代码模式，编译器无法证明其安全性**

```
┌─────────────────────────────────────────────────────────────┐
│                 编译器的能力边界                             │
├─────────────────────────────────────────────────────────────┤
│  编译器能验证的：                                            │
│    - 借用规则（共享 XOR 可变）                               │
│    - 生命周期（引用不悬垂）                                   │
│    - 类型安全（类型匹配）                                    │
├─────────────────────────────────────────────────────────────┤
│  编译器无法验证的：                                          │
│    - 裸指针是否有效                                          │
│    - FFI 调用是否正确                                        │
│    - 并发安全的自定义同步原语                                │
│    - 手动内存管理的正确性                                    │
└─────────────────────────────────────────────────────────────┘
```

#### 3. Unsafe 的三层价值

##### 价值1：底层系统编程能力

允许直接操作内存、调用系统 API，让 Rust 能用于操作系统、驱动程序开发。

```rust
// 直接访问硬件寄存器
unsafe {
    let mmio_register = 0xFFFF_0000 as *mut u32;
    mmio_register.write_volatile(0x1234);
}
```

##### 价值2：性能优化

某些场景下跳过运行时检查可以提升性能。

```rust
// 跳过数组边界检查（确定索引有效时）
let slice = &[1, 2, 3, 4, 5];
let value = unsafe { *slice.get_unchecked(2) };  // 比 slice[2] 快一点点
```

##### 价值3：构建安全抽象

在 unsafe 基础上封装出安全的 API，这是 Rust 标准库和 Crossbeam 的核心模式。

```rust
// Vec<T> 内部使用 unsafe，但提供安全接口
let mut v = Vec::new();
v.push(1);  // 安全 API，内部是 unsafe 的内存管理
```

#### 4. 从第一性原理推导 Crossbeam 应用

**推理链：**

```
1. 无锁数据结构需要原子操作
   ↓
2. 原子操作涉及裸指针和内存屏障
   ↓
3. 编译器无法验证这些操作的安全性
   ↓
4. 必须使用 unsafe 实现底层机制
   ↓
5. crossbeam-epoch 的 Atomic<T> 内部是 unsafe
   ↓
6. 但对外提供安全的 API（load/store/compare_exchange）
   ↓
7. 这就是"unsafe 实现，safe 接口"的模式
```

#### 5. 一句话总结第一性原理

**Unsafe Rust 是 Rust 的"逃生舱"，让程序员在编译器能力边界之外承担安全责任，这是构建高性能并发库（如 Crossbeam）的基础，关键在于用 unsafe 实现但提供 safe 接口。**

---

## 3. 【核心概念】

### 核心概念1：Unsafe 的五种超能力 🦸

**进入 unsafe 块后，可以做五件 safe Rust 不允许的事：**

```rust
// 超能力1：解引用裸指针
unsafe {
    let ptr: *const i32 = &10;
    println!("解引用: {}", *ptr);
}

// 超能力2：调用 unsafe 函数
unsafe fn dangerous() {}
unsafe { dangerous(); }

// 超能力3：访问或修改可变静态变量
static mut COUNTER: u32 = 0;
unsafe { COUNTER += 1; }

// 超能力4：实现 unsafe trait
unsafe trait UnsafeTrait {}
unsafe impl UnsafeTrait for i32 {}

// 超能力5：访问 union 的字段
union MyUnion { i: i32, f: f32 }
let u = MyUnion { i: 42 };
unsafe { println!("union i: {}", u.i); }
```

**五种超能力可视化：**

```
┌─────────────────────────────────────────────────────────────┐
│                   Unsafe 的五种超能力                        │
├─────────────────────────────────────────────────────────────┤
│  1. 解引用裸指针      *const T, *mut T → 访问任意内存        │
│  2. 调用 unsafe 函数  unsafe fn → 需要调用者保证前置条件     │
│  3. 可变静态变量      static mut → 全局可变状态              │
│  4. 实现 unsafe trait  unsafe impl → 需要满足 trait 的约定  │
│  5. 访问 union 字段   union → 需要知道实际存储的类型         │
└─────────────────────────────────────────────────────────────┘
```

**在 Crossbeam 源码中的应用：**

```rust
// crossbeam-epoch/src/atomic.rs
impl<T> Atomic<T> {
    pub fn load<'g>(&self, ord: Ordering, _: &'g Guard) -> Shared<'g, T> {
        unsafe {
            // 超能力1：解引用裸指针
            let data = self.data.load(ord);
            Shared::from_usize(data)
        }
    }
}
```

---

### 核心概念2：裸指针 (Raw Pointer) 📍

**`*const T` 和 `*mut T` 是可以绕过借用检查器的指针类型。**

```rust
fn main() {
    let mut num = 5;

    // 创建裸指针（这是安全的）
    let r1 = &num as *const i32;      // 不可变裸指针
    let r2 = &mut num as *mut i32;    // 可变裸指针

    // 解引用裸指针（这需要 unsafe）
    unsafe {
        println!("r1 = {}", *r1);
        *r2 = 10;
        println!("r2 = {}", *r2);
    }
}
```

**裸指针 vs 引用：**

```
┌─────────────────────────────────────────────────────────────┐
│  特性              │ 引用 (&T, &mut T)   │ 裸指针 (*const, *mut) │
├─────────────────────────────────────────────────────────────┤
│  借用检查          │ ✅ 编译期检查       │ ❌ 不检查            │
│  生命周期          │ ✅ 编译期追踪       │ ❌ 不追踪            │
│  可以为 null       │ ❌ 不允许          │ ✅ 可以              │
│  可以悬垂          │ ❌ 编译器阻止       │ ✅ 可能（需自己保证） │
│  解引用            │ ✅ 安全             │ ❌ 需要 unsafe       │
└─────────────────────────────────────────────────────────────┘
```

**在 Crossbeam 源码中的应用：**

```rust
// crossbeam-epoch/src/atomic.rs
pub struct Atomic<T> {
    data: AtomicUsize,
    _marker: PhantomData<*mut T>,  // 存储裸指针类型标记
}

impl<T> Atomic<T> {
    /// 将 Owned<T> 存储到 Atomic 中
    pub fn store(&self, new: Owned<T>, ord: Ordering) {
        let data = new.into_usize();  // Owned 转为 usize（裸指针）
        self.data.store(data, ord);
    }
}
```

---

### 核心概念3：Unsafe 函数与 Unsafe Trait 📜

**unsafe fn：调用者需要满足某些前置条件（编译器无法检查的）。**

```rust
/// # Safety
/// - `ptr` 必须是有效的指针
/// - `ptr` 必须指向已初始化的 T
/// - `ptr` 在调用期间不能被其他线程修改
unsafe fn read_ptr<T>(ptr: *const T) -> T {
    std::ptr::read(ptr)
}

fn main() {
    let value = 42;
    let ptr = &value as *const i32;

    // 调用者保证满足安全条件
    let result = unsafe { read_ptr(ptr) };
    println!("{}", result);
}
```

**unsafe trait：实现者需要满足某些不变量（编译器无法检查的）。**

```rust
/// # Safety
/// 实现此 trait 的类型必须可以安全地跨线程发送
pub unsafe trait Send {}

/// # Safety
/// 实现此 trait 的类型的引用必须可以安全地跨线程共享
pub unsafe trait Sync {}

// 大多数类型自动实现
// 但某些类型需要手动声明
struct MyType(*mut i32);

// 承诺 MyType 可以安全发送
unsafe impl Send for MyType {}
```

**在 Crossbeam 源码中的应用：**

```rust
// crossbeam-epoch/src/atomic.rs

/// # Safety
/// 调用者必须确保 guard 仍然有效（未 unpin）
pub unsafe fn as_ref(&self) -> Option<&T> {
    let ptr = self.as_raw();
    if ptr.is_null() {
        None
    } else {
        Some(&*ptr)
    }
}
```

---

### 核心概念4：Unsafe 块的作用域 🔒

**unsafe 只"开启"超能力，不会让所有代码变成 unsafe。**

```rust
fn main() {
    let mut num = 5;
    let ptr = &mut num as *mut i32;

    unsafe {
        // 这里可以做 unsafe 操作
        *ptr = 10;

        // 但普通代码仍然受借用检查
        let r1 = &num;  // 这仍然会被检查！
    }

    // unsafe 块外面仍然是安全的 Rust
    println!("{}", num);
}
```

**unsafe 块的最小化原则：**

```rust
// ❌ 不好：整个函数都是 unsafe
unsafe fn bad_function(ptr: *mut i32) {
    // 100 行代码...
    *ptr = 42;  // 只有这一行需要 unsafe
    // 另外 100 行代码...
}

// ✅ 好：只在必要处使用 unsafe
fn good_function(ptr: *mut i32) {
    // 100 行安全代码...

    unsafe {
        *ptr = 42;  // 只包裹真正需要 unsafe 的操作
    }

    // 另外 100 行安全代码...
}
```

---

### 扩展概念：未定义行为 (Undefined Behavior) ⚠️

**UB 是 unsafe 代码可能触发的最严重后果——程序行为完全不可预测。**

```rust
// 常见的 UB 来源：

// 1. 解引用空指针
let ptr: *const i32 = std::ptr::null();
unsafe { *ptr };  // UB!

// 2. 解引用悬垂指针
let ptr;
{
    let local = 42;
    ptr = &local as *const i32;
}  // local 已释放
unsafe { *ptr };  // UB!

// 3. 违反借用规则
let mut data = 42;
let r1 = &data as *const i32;
let r2 = &mut data as *mut i32;
unsafe {
    *r2 = 100;       // 修改
    println!("{}", *r1);  // 同时读取 - UB!
}

// 4. 数据竞争
static mut COUNTER: u32 = 0;
// 多线程同时访问 COUNTER 没有同步 - UB!

// 5. 创建无效值
let b: bool = unsafe { std::mem::transmute(2u8) };  // bool 只能是 0 或 1 - UB!
```

**Crossbeam 如何避免 UB：**

```rust
// crossbeam-epoch 使用 epoch 机制避免悬垂指针
let guard = epoch::pin();  // 进入临界区

// 在 guard 存活期间，Shared 指向的内存不会被回收
let shared = atomic.load(Ordering::Acquire, &guard);

// 延迟释放：guard drop 后，内存进入回收队列
// 直到所有 epoch 都推进后才真正释放
```

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 Crossbeam 源码阅读：

### 4.1 识别 unsafe 块

```rust
// 当你看到 unsafe { ... } 时：
// 1. 这里有编译器无法检查的操作
// 2. 程序员（代码作者）保证这是安全的
// 3. 如果有 bug，问题出在这里

unsafe {
    // 危险区域
}
```

### 4.2 理解裸指针操作

```rust
// *const T：不可变裸指针，对应 &T
// *mut T：可变裸指针，对应 &mut T

let value = 42;
let ptr: *const i32 = &value;  // 创建是安全的

unsafe {
    println!("{}", *ptr);  // 解引用需要 unsafe
}
```

### 4.3 理解 unsafe 函数签名

```rust
// 看到 unsafe fn 时，查看文档中的 # Safety 部分
/// # Safety
/// - ptr 必须有效
/// - ptr 必须对齐
unsafe fn read<T>(ptr: *const T) -> T {
    std::ptr::read(ptr)
}
```

### 4.4 Crossbeam 中的常见模式

```rust
// 模式1：unsafe 实现，safe 接口
impl<T> Atomic<T> {
    // 安全接口
    pub fn load(&self, ord: Ordering, guard: &Guard) -> Shared<T> {
        unsafe {
            // 内部 unsafe 操作
            Shared::from_usize(self.data.load(ord))
        }
    }
}

// 模式2：Guard 保证内存安全
let guard = epoch::pin();
let shared = atomic.load(Ordering::Acquire, &guard);
// shared 在 guard 存活期间有效
```

### 4.5 std::ptr 常用函数

```rust
use std::ptr;

let value = 42;
let ptr: *const i32 = &value;

unsafe {
    // 读取
    let v = ptr::read(ptr);

    // 偏移（需要对齐和边界有效）
    let next = ptr.add(1);

    // 检查 null
    if !ptr.is_null() {
        println!("{}", *ptr);
    }
}
```

**这些知识足以：**
- 阅读 Crossbeam 中的 unsafe 代码
- 理解 unsafe 块的作用和边界
- 识别潜在的 UB 风险
- 理解 "unsafe 实现，safe 接口" 的模式

---

## 5. 【1个类比】

### 用前端开发理解 Unsafe Rust

#### 类比1：Unsafe = JavaScript 的 eval() 🎭

**相似性：** eval() 可以执行任意代码，绕过静态分析，就像 unsafe 绕过编译器检查。

```javascript
// JavaScript: eval 绕过静态检查
const code = "console.log('Hello from eval')";
eval(code);  // 危险！但有时候需要（如动态代码加载）

// TypeScript 无法检查 eval 内部的类型
// 程序员需要自己保证正确性
```

```rust
// Rust: unsafe 绕过借用检查
let ptr: *const i32 = &42;
unsafe {
    println!("{}", *ptr);  // 编译器不检查，程序员保证
}
```

---

#### 类比2：裸指针 = document.getElementById 返回值 📍

**相似性：** getElementById 可能返回 null，需要检查。裸指针也可能无效，需要程序员保证。

```javascript
// JavaScript: 可能为 null 的 DOM 引用
const element = document.getElementById('my-div');
// element 可能是 null！

// 不检查就使用可能崩溃
element.innerHTML = 'Hello';  // 如果 element 是 null，报错

// 正确做法：先检查
if (element) {
    element.innerHTML = 'Hello';
}
```

```rust
// Rust: 裸指针可能无效
let ptr: *const i32 = some_function();

unsafe {
    // 不检查就使用可能 UB
    // println!("{}", *ptr);

    // 正确做法：先检查
    if !ptr.is_null() {
        println!("{}", *ptr);
    }
}
```

---

#### 类比3：dangerouslySetInnerHTML = unsafe 块 ⚠️

**相似性：** React 的 dangerouslySetInnerHTML 警告开发者"这里有风险"，unsafe 块也是同样的警示。

```javascript
// React: 明确标记危险操作
function RenderHTML({ html }) {
    return (
        <div dangerouslySetInnerHTML={{ __html: html }} />
        // 名字就在警告你：这很危险！
        // 如果 html 包含恶意脚本，会 XSS
        // 程序员需要保证 html 是安全的
    );
}
```

```rust
// Rust: 明确标记需要特殊处理的区域
fn process_data(ptr: *mut i32) {
    unsafe {
        // 名字就在警告你：这里需要特殊注意！
        // 编译器不检查，程序员需要保证正确性
        *ptr = 42;
    }
}
```

---

#### 类比4：类型断言 as = std::mem::transmute 🔄

**相似性：** TypeScript 的 as 强制类型转换，Rust 的 transmute 强制内存重解释。都是告诉编译器"相信我"。

```typescript
// TypeScript: 类型断言
const input = document.getElementById('my-input');
const inputElement = input as HTMLInputElement;
// 告诉编译器：我知道这是 input 元素

// 如果实际不是 HTMLInputElement，运行时可能出错
inputElement.value = 'Hello';
```

```rust
// Rust: 内存重解释
let num: u32 = 0x41424344;
let chars: [u8; 4] = unsafe {
    std::mem::transmute(num)
    // 告诉编译器：我知道这些字节可以解释为 [u8; 4]
};
// 如果类型大小不匹配，编译错误
// 如果解释不正确，UB
```

---

#### 类比5：WebAssembly 内存操作 = 裸指针操作 💾

**相似性：** WebAssembly 直接操作线性内存，需要手动管理，类似 Rust 的裸指针操作。

```javascript
// WebAssembly: 直接内存访问
const memory = new WebAssembly.Memory({ initial: 1 });
const view = new Uint8Array(memory.buffer);

// 直接读写内存
view[0] = 42;       // 写入
const value = view[0];  // 读取

// 需要程序员保证：
// - 不越界
// - 正确解释数据类型
// - 不和其他代码冲突
```

```rust
// Rust: 裸指针内存访问
let mut buffer = [0u8; 1024];
let ptr = buffer.as_mut_ptr();

unsafe {
    // 直接读写内存
    *ptr = 42;            // 写入
    let value = *ptr;     // 读取

    // 需要程序员保证：
    // - ptr 有效
    // - 不越界（add/offset）
    // - 正确处理对齐
}
```

---

### 类比总结表

| Rust 概念 | 前端类比 | 核心相似点 |
|-----------|---------|-----------|
| unsafe 块 | dangerouslySetInnerHTML | 明确标记危险区域 |
| 裸指针 | 可能为 null 的 DOM 引用 | 需要检查有效性 |
| 解引用 | element.innerHTML | 访问可能无效的引用 |
| transmute | TypeScript as 断言 | 强制类型转换 |
| UB | XSS 漏洞 | 安全漏洞的后果 |
| unsafe fn | eval() | 需要调用者保证正确性 |
| 内存操作 | WebAssembly Memory | 直接内存访问 |

---

## 6. 【反直觉点】

### 误区1："Unsafe 代码就是危险的/错误的代码" ❌

**为什么错？**
- Unsafe 代码如果正确实现，完全可以是安全的
- Rust 标准库大量使用 unsafe（Vec、String、HashMap...）
- Unsafe 是构建安全抽象的基础，不是错误

**为什么人们容易这样错？**

"unsafe" 这个名字暗示了危险。但它的真正含义是"编译器不检查，需要程序员保证"，不是"这段代码有 bug"。

**正确理解：**

```rust
// ✅ 这是正确使用 unsafe 的例子（来自标准库）
impl<T> Vec<T> {
    pub fn push(&mut self, value: T) {
        if self.len == self.cap {
            self.reserve(1);
        }

        unsafe {
            // 程序员（标准库作者）保证：
            // - self.len < self.cap（刚 reserve 过）
            // - ptr.add(self.len) 是有效的写入位置
            let end = self.as_mut_ptr().add(self.len);
            std::ptr::write(end, value);
        }

        self.len += 1;
    }
}
// 对外是安全的 push() API
```

---

### 误区2："Unsafe 块内的所有代码都不受检查" ❌

**为什么错？**
- Unsafe 只开启五种超能力
- 其他所有规则仍然有效（类型检查、借用检查等）
- Unsafe 是最小权限的扩展，不是完全放开

**为什么人们容易这样错？**

"unsafe"给人一种"规则全部失效"的印象。实际上只有特定的五种操作被允许，其他仍然严格检查。

**正确理解：**

```rust
fn main() {
    let mut x = 5;

    unsafe {
        // ❌ 借用检查仍然有效
        let r1 = &x;
        let r2 = &mut x;  // 编译错误！
        // println!("{} {}", r1, r2);

        // ❌ 类型检查仍然有效
        let y: i32 = "hello";  // 编译错误！

        // ✅ 只有这五种操作被解锁：
        // 1. 解引用裸指针
        // 2. 调用 unsafe 函数
        // 3. 访问可变静态变量
        // 4. 实现 unsafe trait
        // 5. 访问 union 字段
    }
}
```

---

### 误区3："只要代码编译通过，unsafe 就是安全的" ❌

**为什么错？**
- 编译通过只说明满足了编译期检查
- Unsafe 代码的正确性由程序员保证
- 错误的 unsafe 代码可能导致 UB，编译器不会警告

**为什么人们容易这样错？**

Rust 的核心承诺是"编译通过就安全"，但这只对 safe Rust 成立。在 unsafe 块中，责任转移给程序员。

**正确理解：**

```rust
// 这段代码编译通过，但是 UB！
fn wrong_unsafe() {
    let ptr: *const i32 = std::ptr::null();

    unsafe {
        // 编译通过 ✓
        // 但运行时是 UB！
        let _value = *ptr;  // 解引用空指针
    }
}

// 正确做法：自己检查前置条件
fn correct_unsafe() {
    let ptr: *const i32 = std::ptr::null();

    unsafe {
        if !ptr.is_null() {
            let _value = *ptr;  // 只有确认非空才解引用
        }
    }
}
```

---

## 7. 【实战代码】

```rust
use std::ptr;
use std::sync::atomic::{AtomicUsize, Ordering};

// ===== 1. 裸指针基础操作 =====

fn demonstrate_raw_pointers() {
    println!("===== 1. 裸指针基础操作 =====");

    let mut value = 42;

    // 创建裸指针（安全的）
    let const_ptr: *const i32 = &value;
    let mut_ptr: *mut i32 = &mut value;

    println!("value 地址: {:p}", const_ptr);

    // 解引用裸指针（需要 unsafe）
    unsafe {
        println!("通过 *const 读取: {}", *const_ptr);

        *mut_ptr = 100;
        println!("通过 *mut 修改后: {}", *mut_ptr);
    }
}

// ===== 2. 指针算术 =====

fn demonstrate_pointer_arithmetic() {
    println!("\n===== 2. 指针算术 =====");

    let array = [10, 20, 30, 40, 50];
    let ptr = array.as_ptr();

    unsafe {
        for i in 0..5 {
            // ptr.add(i) 向后偏移 i 个元素
            let element_ptr = ptr.add(i);
            println!("array[{}] = {} (地址: {:p})", i, *element_ptr, element_ptr);
        }
    }
}

// ===== 3. 从裸指针创建引用 =====

fn demonstrate_ptr_to_ref() {
    println!("\n===== 3. 从裸指针创建引用 =====");

    let mut data = vec![1, 2, 3, 4, 5];

    // 获取裸指针
    let ptr = data.as_mut_ptr();

    unsafe {
        // 从裸指针创建引用（需要保证有效性）
        let slice: &mut [i32] = std::slice::from_raw_parts_mut(ptr, 5);
        slice[0] = 100;

        println!("修改后: {:?}", slice);
    }

    println!("原 data: {:?}", data);
}

// ===== 4. Unsafe 函数 =====

/// 交换两个指针指向的值
///
/// # Safety
/// - `a` 和 `b` 必须是有效的、对齐的指针
/// - `a` 和 `b` 不能重叠
/// - `a` 和 `b` 在调用期间必须可写
unsafe fn swap_ptr<T>(a: *mut T, b: *mut T) {
    // 使用 std::ptr::swap 实现（它也是 unsafe 的）
    ptr::swap(a, b);
}

fn demonstrate_unsafe_function() {
    println!("\n===== 4. Unsafe 函数 =====");

    let mut x = 10;
    let mut y = 20;

    println!("交换前: x = {}, y = {}", x, y);

    // 调用 unsafe 函数需要在 unsafe 块中
    unsafe {
        swap_ptr(&mut x, &mut y);
    }

    println!("交换后: x = {}, y = {}", x, y);
}

// ===== 5. 模拟 crossbeam-epoch 的 Atomic<T> =====

/// 简化版的 Atomic<T>，展示 unsafe 在并发原语中的应用
struct SimpleAtomic<T> {
    data: AtomicUsize,
    _marker: std::marker::PhantomData<*mut T>,
}

impl<T> SimpleAtomic<T> {
    fn new(value: T) -> Self {
        let boxed = Box::new(value);
        let ptr = Box::into_raw(boxed);  // 转为裸指针

        SimpleAtomic {
            data: AtomicUsize::new(ptr as usize),
            _marker: std::marker::PhantomData,
        }
    }

    /// 加载当前值的引用
    ///
    /// # Safety
    /// 调用者必须保证返回的引用在使用期���数据不会被释放
    unsafe fn load(&self, ordering: Ordering) -> *const T {
        self.data.load(ordering) as *const T
    }

    /// 存储新值，返回旧值
    ///
    /// # Safety
    /// 调用者必须确保旧值被正确释放
    unsafe fn swap(&self, new_value: T, ordering: Ordering) -> *mut T {
        let new_ptr = Box::into_raw(Box::new(new_value));
        let old_ptr = self.data.swap(new_ptr as usize, ordering);
        old_ptr as *mut T
    }
}

impl<T> Drop for SimpleAtomic<T> {
    fn drop(&mut self) {
        let ptr = *self.data.get_mut() as *mut T;
        if !ptr.is_null() {
            unsafe {
                let _ = Box::from_raw(ptr);  // 释放内存
            }
        }
    }
}

fn demonstrate_atomic_unsafe() {
    println!("\n===== 5. 模拟 Atomic<T> =====");

    let atomic = SimpleAtomic::new(42);

    unsafe {
        // 读取当前值
        let ptr = atomic.load(Ordering::Acquire);
        if !ptr.is_null() {
            println!("当前值: {}", *ptr);
        }

        // 交换新值
        let old_ptr = atomic.swap(100, Ordering::AcqRel);
        if !old_ptr.is_null() {
            println!("旧值: {}", *old_ptr);
            // 释放旧值
            let _ = Box::from_raw(old_ptr);
        }

        // 读取新值
        let new_ptr = atomic.load(Ordering::Acquire);
        if !new_ptr.is_null() {
            println!("新值: {}", *new_ptr);
        }
    }
}

// ===== 6. Union 访问 =====

#[repr(C)]
union FloatInt {
    f: f32,
    i: u32,
}

fn demonstrate_union() {
    println!("\n===== 6. Union 访问 =====");

    let fi = FloatInt { f: 1.0 };

    unsafe {
        println!("作为 f32: {}", fi.f);
        println!("作为 u32: {:#010x}", fi.i);  // 查看 1.0f32 的内存表示
    }

    // IEEE 754: 1.0f32 = 0x3F800000
}

// ===== 7. 可变静态变量（不推荐，但需要了解）=====

static mut REQUEST_COUNT: u32 = 0;

fn demonstrate_static_mut() {
    println!("\n===== 7. 可变静态变量 =====");

    unsafe {
        REQUEST_COUNT += 1;
        println!("请求计数: {}", REQUEST_COUNT);

        REQUEST_COUNT += 1;
        println!("请求计数: {}", REQUEST_COUNT);
    }

    // 警告：多线程访问 static mut 是 UB！
    // 应该使用 AtomicU32 或 Mutex<u32>
}

// ===== 8. crossbeam-epoch 风格的安全封装 =====

mod safe_atomic {
    use std::sync::atomic::{AtomicPtr, Ordering};
    use std::ptr;

    /// Guard 保证在其存活期间，Shared 指向的数据有效
    pub struct Guard {
        _private: (),
    }

    impl Guard {
        pub fn new() -> Self {
            Guard { _private: () }
        }
    }

    /// 安全的原子指针封装
    pub struct Atomic<T> {
        ptr: AtomicPtr<T>,
    }

    /// 受 Guard 保护的共享引用
    pub struct Shared<'g, T> {
        ptr: *const T,
        _guard: std::marker::PhantomData<&'g Guard>,
    }

    impl<T> Atomic<T> {
        pub fn null() -> Self {
            Atomic {
                ptr: AtomicPtr::new(ptr::null_mut()),
            }
        }

        pub fn new(value: T) -> Self {
            Atomic {
                ptr: AtomicPtr::new(Box::into_raw(Box::new(value))),
            }
        }

        /// 安全接口：加载需要 Guard
        pub fn load<'g>(&self, ordering: Ordering, _guard: &'g Guard) -> Shared<'g, T> {
            let ptr = self.ptr.load(ordering);
            Shared {
                ptr,
                _guard: std::marker::PhantomData,
            }
        }

        /// 安全接口：存储新值
        pub fn store(&self, value: T, ordering: Ordering) {
            let new_ptr = Box::into_raw(Box::new(value));
            let old_ptr = self.ptr.swap(new_ptr, ordering);

            // 简化处理：直接释放旧值
            // 实际 crossbeam 会延迟释放
            if !old_ptr.is_null() {
                unsafe {
                    let _ = Box::from_raw(old_ptr);
                }
            }
        }
    }

    impl<T> Drop for Atomic<T> {
        fn drop(&mut self) {
            let ptr = *self.ptr.get_mut();
            if !ptr.is_null() {
                unsafe {
                    let _ = Box::from_raw(ptr);
                }
            }
        }
    }

    impl<'g, T> Shared<'g, T> {
        pub fn is_null(&self) -> bool {
            self.ptr.is_null()
        }

        /// 安全地获取引用（生命周期绑定到 Guard）
        pub fn as_ref(&self) -> Option<&'g T> {
            if self.ptr.is_null() {
                None
            } else {
                // 这个 unsafe 是安全的，因为：
                // 1. Guard 存活期间数据不会被释放（假设）
                // 2. 返回的引用生命周期绑定到 Guard
                unsafe { Some(&*self.ptr) }
            }
        }
    }
}

fn demonstrate_safe_abstraction() {
    use safe_atomic::{Atomic, Guard};
    use std::sync::atomic::Ordering;

    println!("\n===== 8. 安全封装示例 =====");

    let atomic = Atomic::new(42);
    let guard = Guard::new();

    // 安全接口：不需要 unsafe
    let shared = atomic.load(Ordering::Acquire, &guard);

    if let Some(value) = shared.as_ref() {
        println!("读取值: {}", value);
    }

    atomic.store(100, Ordering::Release);

    let shared2 = atomic.load(Ordering::Acquire, &guard);
    if let Some(value) = shared2.as_ref() {
        println!("新值: {}", value);
    }
}

fn main() {
    println!("🦀 Unsafe Rust 实战演示\n");

    demonstrate_raw_pointers();
    demonstrate_pointer_arithmetic();
    demonstrate_ptr_to_ref();
    demonstrate_unsafe_function();
    demonstrate_atomic_unsafe();
    demonstrate_union();
    demonstrate_static_mut();
    demonstrate_safe_abstraction();

    println!("\n✅ 所有演示完成！");
}
```

**运行输出示例：**

```
🦀 Unsafe Rust 实战演示

===== 1. 裸指针基础操作 =====
value 地址: 0x7ffeeb8c0abc
通过 *const 读取: 42
通过 *mut 修改后: 100

===== 2. 指针算术 =====
array[0] = 10 (地址: 0x7ffeeb8c0aa0)
array[1] = 20 (地址: 0x7ffeeb8c0aa4)
array[2] = 30 (地址: 0x7ffeeb8c0aa8)
array[3] = 40 (地址: 0x7ffeeb8c0aac)
array[4] = 50 (地址: 0x7ffeeb8c0ab0)

===== 3. 从裸指针创建引用 =====
修改后: [100, 2, 3, 4, 5]
原 data: [100, 2, 3, 4, 5]

===== 4. Unsafe 函数 =====
交换前: x = 10, y = 20
交换后: x = 20, y = 10

===== 5. 模拟 Atomic<T> =====
当前值: 42
旧值: 42
新值: 100

===== 6. Union 访问 =====
作为 f32: 1
作为 u32: 0x3f800000

===== 7. 可变静态变量 =====
请求计数: 1
请求计数: 2

===== 8. 安全封装示例 =====
读取值: 42
新值: 100

✅ 所有演示完成！
```

---

## 8. 【面试必问】

### 问题："什么时候需要使用 unsafe？如何正确使用？"

**普通回答（❌ 不出彩）：**

"当需要调用 C 代码或者操作裸指针时需要 unsafe。使用时要小心，确保代码正确。"

**出彩回答（✅ 推荐）：**

> **Unsafe 有三个使用场景：**
>
> 1. **底层系统编程**：
>    - 直接操作硬件（MMIO 寄存器）
>    - 实现操作系统原语（分配器、同步原语）
>    - FFI 调用（C 库绑定）
>
> 2. **性能优化**：
>    - 跳过边界检查（`get_unchecked`）
>    - 避免不必要的初始化（`MaybeUninit`）
>    - 自定义内存布局
>
> 3. **构建安全抽象**：
>    - 这是最重要的用途
>    - 标准库的 `Vec`、`String` 都是这样实现的
>    - Crossbeam 的 `Atomic<T>` 也是
>
> **正确使用 unsafe 的原则：**
>
> ```rust
> // 1. 最小化 unsafe 块
> fn good(ptr: *mut i32) {
>     // 安全的代码...
>     unsafe { *ptr = 42; }  // 只包裹必要的操作
>     // 安全的代码...
> }
>
> // 2. 文档化安全约定
> /// # Safety
> /// - ptr 必须是有效的、对齐的指针
> unsafe fn read_ptr(ptr: *const i32) -> i32 { ... }
>
> // 3. unsafe 实现，safe 接口
> impl<T> Vec<T> {
>     pub fn push(&mut self, value: T) {
>         // 对外安全的 API
>         unsafe { /* 内部 unsafe 操作 */ }
>     }
> }
> ```
>
> **在 Crossbeam 中的实际应用**：crossbeam-epoch 的 `Atomic<T>` 内部使用裸指针和原子操作（unsafe），但对外提供安全的 `load`、`store` 接口。关键是用 `Guard` 生命周期绑定来保证内存安全——只要 Guard 存活，Shared 指向的数据就不会被回收。
>
> **最重要的一点**：unsafe 的目标不是"写危险代码"，而是"构建安全抽象"。好的 unsafe 代码应该像冰山——底层的 unsafe 支撑着上层的安全接口，使用者永远不需要写 unsafe。

**为什么这个回答出彩？**

1. ✅ 分类说明使用场景，展示全面理解
2. ✅ 强调"构建安全抽象"这个核心用途
3. ✅ 提供具体的代码示例
4. ✅ 关联 Crossbeam 实际应用
5. ✅ 用冰山比喻总结设计哲学

---

## 9. 【化骨绵掌】

### 卡片1：Unsafe 的本质 🎯

**一句话：** Unsafe 是告诉编译器"我保证这段代码安全，请相信我"。

**关键点：** 不是"危险的代码"，而是"编译器无法验证的代码"。

**应用：** Crossbeam 用 unsafe 实现底层，提供安全接口。

---

### 卡片2：五种超能力 🦸

**一句话：** Unsafe 块解锁五种能力。

1. 解引用裸指针
2. 调用 unsafe 函数
3. 访问可变静态变量
4. 实现 unsafe trait
5. 访问 union 字段

**应用：** crossbeam-epoch 主要用 1 和 2。

---

### 卡片3：裸指针 *const T 和 *mut T 📍

**一句话：** 裸指针不受借用检查，可以为 null，可以悬垂。

```rust
let ptr: *const i32 = &42;  // 创建是安全的
unsafe { *ptr }             // 解引用需要 unsafe
```

**应用：** `Atomic<T>` 内部存储裸指针。

---

### 卡片4：Unsafe 函数 📜

**一句话：** unsafe fn 需要调用者保证满足前置条件。

```rust
/// # Safety
/// ptr 必须有效
unsafe fn read<T>(ptr: *const T) -> T
```

**应用：** `Shared::as_ref()` 需要 Guard 存活。

---

### 卡片5：Unsafe Trait 🔐

**一句话：** 实现 unsafe trait 需要保证满足 trait 的约定。

```rust
// Send：可以安全跨线程发送
// Sync：可以安全跨线程共享引用
unsafe impl Send for MyType {}
```

**应用：** 确保并发原语的线程安全。

---

### 卡片6：未定义行为 (UB) ⚠️

**一句话：** UB 是 unsafe 代码的最严重后果，程序行为完全不可预测。

**常见 UB：**
- 解引用 null/悬垂指针
- 数据竞争
- 违反借用规则

**应用：** crossbeam-epoch 用 Guard 避免悬垂指针。

---

### 卡片7：最小化原则 🔒

**一句话：** Unsafe 块应该尽可能小，只包裹真正需要的操作。

```rust
// ✅ 好
fn good() {
    // 安全代码
    unsafe { *ptr = 42; }
    // 安全代码
}
```

**应用：** 方便代码审查和 bug 定位。

---

### 卡片8：安全抽象模式 🏗️

**一句话：** Unsafe 实现 + Safe 接口 = 最佳实践。

```rust
impl<T> Vec<T> {
    pub fn push(&mut self, value: T) {  // 安全接口
        unsafe { /* 内部操作 */ }
    }
}
```

**应用：** Crossbeam 所有 API 都遵循此模式。

---

### 卡片9：Crossbeam 中的 Unsafe 🔧

**一句话：** Atomic<T> 内部是 unsafe，Guard 保证安全。

```rust
// 内部 unsafe
let ptr = self.data.load(ord);

// 但有 Guard 保护
fn load(&self, _: &'g Guard) -> Shared<'g, T>
```

**应用：** 生命周期绑定是安全的关键。

---

### 卡片10：总结与延伸 🎓

**一句话：** Unsafe 是构建安全抽象的工具，不是危险的标志。

**核心理念：**
- 编译器能力有边界
- Unsafe 是必要的逃生舱
- 目标是构建安全抽象

**延伸学习：**
- PhantomData（下一个知识点）
- crossbeam-epoch 源码

---

## 10. 【一句话总结】

**Unsafe Rust 是绕过编译器检查的机制，赋予程序员解引用裸指针、调用 unsafe 函数等五种超能力，核心用途是构建"unsafe 实现 + safe 接口"的安全抽象，是理解 crossbeam-epoch 中 Atomic<T>、Guard 等底层实现的关键。**

---

## 📚 学习检查清单

- [ ] 理解 unsafe 的五种超能力
- [ ] 能正确使用裸指针（创建、解引用、算术）
- [ ] 理解 unsafe 块的作用域边界
- [ ] 知道常见的 UB 来源
- [ ] 理解"unsafe 实现，safe 接口"模式
- [ ] 能阅读 Crossbeam 中的 unsafe 代码

## 🔗 下一步学习

→ [03_PhantomData与Variance.md](./03_PhantomData与Variance.md)

---

**版本：** v1.0
**最后更新：** 2025-01
**知识点编号：** Layer1-02
