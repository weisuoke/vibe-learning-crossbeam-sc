# CAS 操作原理

> Crossbeam 源码学习 · Layer 4 · 无锁编程

---

## 1. 【30字核心】

**CAS (Compare-And-Swap) 是原子的"比较并交换"操作，是无锁编程的核心原语，通过乐观重试实现线程安全的数据更新。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### CAS 的第一性原理 🎯

#### 1. 最基础的定义

**CAS = "如果当前值是 A，就把它改成 B，否则什么都不做"**

```
CAS(地址, 期望值, 新值) → 成功/失败
```

仅此而已！CAS 是一个**原子的条件更新**操作。

#### 2. 为什么需要 CAS？

**核心问题：如何在不加锁的情况下安全更新共享数据？**

```
┌─────────────────────────────────────────────────────────────┐
│                 锁 vs CAS 的本质区别                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  锁（悲观）：                                                │
│  "我要独占这块数据，其他人等着"                              │
│  ┌─────┐                                                    │
│  │加锁  │ → 读取 → 修改 → 写入 → 解锁                        │
│  └─────┘                                                    │
│  问题：阻塞等待、死锁风险、优先级反转                        │
│                                                              │
│  CAS（乐观）：                                               │
│  "我先假设没人改，改完再验证"                                │
│  ┌─────┐                                                    │
│  │读取  │ → 计算新值 → CAS 尝试写入 → 失败则重试             │
│  └─────┘                                                    │
│  优点：无阻塞、无死锁、高并发性能好                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

#### 3. CAS 的三层价值

##### 价值1：实现无锁数据结构

**CAS 是构建无锁栈、队列、链表等数据结构的基础。**

```rust
// 无锁栈的 push 操作核心
loop {
    let head = stack.head.load(Ordering::Acquire);
    new_node.next = head;

    // CAS：如果 head 没变，就把 new_node 设为新 head
    if stack.head.compare_exchange(head, new_node, ...).is_ok() {
        break; // 成功
    }
    // 失败说明有人修改了 head，重试
}
```

##### 价值2：避免锁的问题

**CAS 天然避免死锁、活锁、优先级反转。**

```
锁的问题：
┌─────────────────────────────────────────────────────────────┐
│  线程A 持有锁1，等待锁2                                      │
│  线程B 持有锁2，等待锁1                                      │
│  → 死锁！两个线程都无法继续                                  │
└─────────────────────────────────────────────────────────────┘

CAS 不会死锁：
┌─────────────────────────────────────────────────────────────┐
│  线程A CAS 失败 → 重试                                       │
│  线程B CAS 成功 → 继续                                       │
│  → 至少有一个线程在前进（Lock-Free 保证）                    │
└─────────────────────────────────────────────────────────────┘
```

##### 价值3：硬件级原子性

**CAS 由 CPU 指令直接支持，是原子操作中最核心的 RMW（Read-Modify-Write）操作。**

```
x86/x64: CMPXCHG 指令
ARM: LDREX/STREX 指令对
RISC-V: LR/SC 指令对

这些指令保证：整个"比较并交换"过程是原子的，不会被中断
```

#### 4. 从第一性原理推导 CAS 的应用

**推理链：**

```
1. 多线程需要共享数据
   ↓
2. 共享数据需要同步（避免数据竞争）
   ↓
3. 同步的传统方式是加锁（阻塞）
   ↓
4. 锁有死锁、阻塞等问题
   ↓
5. 能否不加锁也实现同步？
   ↓
6. CAS 提供"乐观并发"思路
   ↓
7. 读取 → 计算 → CAS 尝试写入 → 失败重试
   ↓
8. 这就是 CAS 循环模式（无锁编程的核心范式）
   ↓
9. Crossbeam 的 Atomic<T>::compare_exchange 就是这个模式
```

#### 5. 一句话总结第一性原理

**CAS 是硬件支持的原子条件更新操作，通过"乐观尝试+失败重试"实现无锁并发，是 Crossbeam 无锁数据结构的基石。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：compare_exchange - CAS 的 Rust 实现 🔄

**compare_exchange 是 Rust 标准库提供的 CAS 原语。**

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

fn main() {
    let atomic = AtomicUsize::new(5);

    // compare_exchange(当前期望值, 新值, 成功时内存序, 失败时内存序)
    let result = atomic.compare_exchange(
        5,                    // 期望当前值是 5
        10,                   // 如果是 5，就改成 10
        Ordering::AcqRel,     // 成功时的内存序
        Ordering::Acquire,    // 失败时的内存序
    );

    match result {
        Ok(old) => println!("CAS 成功: {} -> 10", old),
        Err(current) => println!("CAS 失败: 当前值是 {}", current),
    }
}
```

**函数签名解析：**

```rust
pub fn compare_exchange(
    &self,
    current: T,         // 期望的当前值
    new: T,             // 要写入的新值
    success: Ordering,  // CAS 成功时使用的内存序
    failure: Ordering,  // CAS 失败时使用的内存序
) -> Result<T, T>       // Ok(旧值) 或 Err(实际当前值)
```

**返回值语义：**
- `Ok(old)`: CAS 成功，返回旧值（等于 `current`）
- `Err(actual)`: CAS 失败，返回实际的当前值（不等于 `current`）

**在 Crossbeam 源码中的应用：**

```rust
// crossbeam-epoch/src/atomic.rs
impl<T> Atomic<T> {
    pub fn compare_exchange<'g>(
        &self,
        current: Shared<'g, T>,
        new: Shared<'g, T>,
        success: Ordering,
        failure: Ordering,
        _: &'g Guard,
    ) -> Result<Shared<'g, T>, CompareExchangeError<'g, T>> {
        // 底层调用 AtomicUsize::compare_exchange
    }
}
```

---

### 核心概念2：compare_exchange_weak - 允许伪失败的 CAS 📐

**compare_exchange_weak 允许"伪失败"（spurious failure），在循环中更高效。**

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

fn main() {
    let atomic = AtomicUsize::new(5);

    // weak 版本允许在值相等时也返回 Err（伪失败）
    let result = atomic.compare_exchange_weak(
        5, 10,
        Ordering::AcqRel,
        Ordering::Acquire,
    );

    // weak 版本通常在循环中使用
    loop {
        let current = atomic.load(Ordering::Acquire);
        match atomic.compare_exchange_weak(
            current,
            current + 1,
            Ordering::AcqRel,
            Ordering::Acquire,
        ) {
            Ok(_) => break,
            Err(_) => continue, // 包括伪失败，继续重试
        }
    }
}
```

**compare_exchange vs compare_exchange_weak：**

| 特性 | compare_exchange | compare_exchange_weak |
|------|-----------------|----------------------|
| 伪失败 | 不允许 | 允许 |
| 循环中使用 | 可以，但可能更慢 | 推荐 |
| 单次使用 | 推荐 | 不推荐 |
| 性能 | 某些架构上更慢 | 某些架构上更快 |

**为什么 weak 版本更快？**

```
在 ARM、RISC-V 等弱内存模型架构上：

strong (compare_exchange):
  需要额外的同步来保证"不会伪失败"
  ┌─────────────────────────────────┐
  │  LL/SC 循环 + 重试直到真正失败   │
  └─────────────────────────────────┘

weak (compare_exchange_weak):
  直接返回 LL/SC 的结果
  ┌─────────────────────────────────┐
  │  单次 LL/SC，伪失败也返回 Err   │
  └─────────────────────────────────┘

在 x86 上两者性能相同（CMPXCHG 本身不会伪失败）
```

**选择建议：**
- 在循环中使用 `compare_exchange_weak`
- 单次使用（不重试）用 `compare_exchange`

---

### 核心概念3：CAS 循环模式 - 无锁编程的标准范式 🔁

**CAS 循环是无锁编程最核心的代码模式。**

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

fn atomic_add(atomic: &AtomicUsize, value: usize) -> usize {
    loop {
        // 1. 读取当前值
        let current = atomic.load(Ordering::Acquire);

        // 2. 计算新值
        let new = current + value;

        // 3. 尝试 CAS
        match atomic.compare_exchange_weak(
            current,
            new,
            Ordering::AcqRel,   // 成功：需要 Acquire（读）+ Release（写）
            Ordering::Acquire,  // 失败：只读了，用 Acquire
        ) {
            Ok(_) => return current, // 成功，返回旧值
            Err(_) => continue,      // 失败，重试
        }
    }
}
```

**CAS 循环的四个步骤：**

```
┌─────────────────────────────────────────────────────────────┐
│                     CAS 循环模式                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   loop {                                                     │
│       ┌───────────────────────────────────────────────┐     │
│       │ 1. LOAD: 读取当前值                            │     │
│       │    let current = atomic.load(Acquire);        │     │
│       └───────────────────────────────────────────────┘     │
│                          ↓                                   │
│       ┌───────────────────────────────────────────────┐     │
│       │ 2. COMPUTE: 基于当前值计算新值                 │     │
│       │    let new = transform(current);              │     │
│       └───────────────────────────────────────────────┘     │
│                          ↓                                   │
│       ┌───────────────────────────────────────────────┐     │
│       │ 3. CAS: 尝试原子更新                           │     │
│       │    compare_exchange_weak(current, new, ...)   │     │
│       └───────────────────────────────────────────────┘     │
│                          ↓                                   │
│       ┌───────────────────────────────────────────────┐     │
│       │ 4. RETRY/SUCCESS                               │     │
│       │    Ok(_) => break (成功)                       │     │
│       │    Err(_) => continue (失败重试)              │     │
│       └───────────────────────────────────────────────┘     │
│   }                                                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**在 Crossbeam 源码中的应用：**

```rust
// crossbeam-epoch: 无锁栈的 push 操作
loop {
    let head = self.head.load(Ordering::Acquire, guard);
    unsafe { (*new_node).next.store(head, Ordering::Relaxed); }

    match self.head.compare_exchange_weak(
        head,
        Owned::from(new_node),
        Ordering::Release,
        Ordering::Relaxed,
        guard,
    ) {
        Ok(_) => break,
        Err(e) => { /* 失败，重试 */ }
    }
}
```

---

### 扩展概念4：内存序选择 - CAS 的正确性保证 📊

**CAS 操作需要正确选择内存序。**

```rust
// CAS 的两个内存序参数
atomic.compare_exchange(
    current,
    new,
    success_ordering,  // CAS 成功时
    failure_ordering,  // CAS 失败时
)
```

**内存序选择指南：**

| 场景 | success | failure | 原因 |
|------|---------|---------|------|
| 更新共享数据 | AcqRel | Acquire | 成功需要发布新数据，失败需要获取最新值 |
| 发布数据 | Release | Relaxed | 只需要发布，失败时不需要同步 |
| 获取数据 | Acquire | Acquire | 需要看到之前的写入 |
| 简单计数器 | Relaxed | Relaxed | 不与其他数据同步 |
| 全局同步点 | SeqCst | SeqCst | 需要全局顺序一致 |

**常见错误：**

```rust
// ❌ 错误：failure 的内存序不能比 success 强
atomic.compare_exchange(
    current, new,
    Ordering::Acquire,  // success
    Ordering::AcqRel,   // failure - 错误！比 Acquire 强
);

// ✅ 正确：failure ≤ success
atomic.compare_exchange(
    current, new,
    Ordering::AcqRel,   // success
    Ordering::Acquire,  // failure - OK
);
```

---

### 扩展概念5：Backoff 退避策略 - 减少 CAS 竞争 ⏱️

**高竞争时，连续 CAS 失败会浪费 CPU，退避策略让线程"休息"一下。**

```rust
use crossbeam_utils::Backoff;
use std::sync::atomic::{AtomicUsize, Ordering};

fn atomic_add_with_backoff(atomic: &AtomicUsize, value: usize) -> usize {
    let backoff = Backoff::new();

    loop {
        let current = atomic.load(Ordering::Acquire);
        let new = current + value;

        match atomic.compare_exchange_weak(
            current, new,
            Ordering::AcqRel,
            Ordering::Acquire,
        ) {
            Ok(_) => return current,
            Err(_) => {
                backoff.spin();  // 退避！
            }
        }
    }
}
```

**Crossbeam Backoff 的工作原理：**

```
┌─────────────────────────────────────────────────────────────┐
│                   Backoff 退避策略                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   step 0-6: spin_loop() 自旋                                │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  for _ in 0..2^step {                               │   │
│   │      std::hint::spin_loop(); // CPU 暂停指令        │   │
│   │  }                                                  │   │
│   └─────────────────────────────────────────────────────┘   │
│   自旋次数: 1 → 2 → 4 → 8 → 16 → 32 → 64 (指数增长)         │
│                                                              │
│   step 7+: yield_now() 让出 CPU                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  std::thread::yield_now(); // 让调度器调度其他线程   │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**为什么需要退避？**

```
高竞争场景：
┌─────────────────────────────────────────────────────────────┐
│  线程1: CAS失败 → 重试 → CAS失败 → 重试 → CAS失败 → ...    │
│  线程2: CAS失败 → 重试 → CAS失败 → 重试 → CAS失败 → ...    │
│  线程3: CAS失败 → 重试 → CAS失败 → 重试 → CAS失败 → ...    │
│                                                              │
│  结果：大量 CPU 时间浪费在失败的 CAS 上                     │
└─────────────────────────────────────────────────────────────┘

使用退避后：
┌─────────────────────────────────────────────────────────────┐
│  线程1: CAS失败 → 退避(1) → CAS成功!                        │
│  线程2: CAS失败 → 退避(2) → 等待 → CAS成功!                 │
│  线程3: CAS失败 → 退避(4) → 等待 → 等待 → CAS成功!          │
│                                                              │
│  结果：竞争减少，吞吐量提升                                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. 【最小可用】

掌握以下内容，就能开始阅读 Crossbeam 源码中的 CAS 操作：

### 4.1 标准 CAS 循环模板

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

/// CAS 循环的标准模板
fn cas_loop_template(atomic: &AtomicUsize) {
    loop {
        let current = atomic.load(Ordering::Acquire);
        let new = current + 1; // 你的计算逻辑

        match atomic.compare_exchange_weak(
            current,
            new,
            Ordering::AcqRel,
            Ordering::Acquire,
        ) {
            Ok(_) => break,
            Err(_) => continue,
        }
    }
}
```

### 4.2 带 Backoff 的 CAS 循环

```rust
use crossbeam_utils::Backoff;
use std::sync::atomic::{AtomicUsize, Ordering};

/// 带退避的 CAS 循环（高竞争场景推荐）
fn cas_loop_with_backoff(atomic: &AtomicUsize) {
    let backoff = Backoff::new();

    loop {
        let current = atomic.load(Ordering::Acquire);
        let new = current + 1;

        match atomic.compare_exchange_weak(
            current, new,
            Ordering::AcqRel, Ordering::Acquire,
        ) {
            Ok(_) => break,
            Err(_) => backoff.spin(),
        }
    }
}
```

### 4.3 CAS 操作的返回值处理

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

fn cas_return_value_demo(atomic: &AtomicUsize) {
    // 场景1：获取旧值
    loop {
        let old = atomic.load(Ordering::Acquire);
        if atomic.compare_exchange_weak(old, old + 1, Ordering::AcqRel, Ordering::Acquire).is_ok() {
            println!("旧值是: {}", old);
            break;
        }
    }

    // 场景2：失败时获取实际值
    let result = atomic.compare_exchange(10, 20, Ordering::AcqRel, Ordering::Acquire);
    match result {
        Ok(old) => println!("成功，旧值: {}", old),
        Err(actual) => println!("失败，当前值: {}", actual),
    }
}
```

### 4.4 内存序速记

```
CAS 成功时内存序选择：
- 更新共享数据 → AcqRel
- 只发布数据 → Release
- 只获取数据 → Acquire
- 独立操作 → Relaxed

CAS 失败时内存序：
- 通常用 Acquire（获取最新值）
- 不需要同步时用 Relaxed
- 不能比成功时的内存序更强
```

**这些知识足以：**
- 阅读 Crossbeam 源码中的 CAS 操作
- 理解无锁数据结构的实现
- 编写正确的 CAS 循环

---

## 5. 【1个类比】

### 用前端开发理解 CAS

#### 类比1：CAS 循环 = 乐观锁 API 更新 🔄

**相似性：** 先假设没有冲突，提交时检测版本号，冲突就重试。

```javascript
// 前端：乐观锁更新 API
async function optimisticUpdate(id, transform) {
    while (true) {
        // 1. 获取当前数据和版本号
        const { data, version } = await fetch(`/api/item/${id}`);

        // 2. 计算新数据
        const newData = transform(data);

        // 3. 尝试更新（带版本号）
        const response = await fetch(`/api/item/${id}`, {
            method: 'PUT',
            body: JSON.stringify({ data: newData, version })
        });

        if (response.ok) {
            return newData;  // 成功
        } else if (response.status === 409) {
            continue;  // 版本冲突，重试
        } else {
            throw new Error('更新失败');
        }
    }
}
```

```rust
// Rust CAS 循环
fn cas_update(atomic: &AtomicUsize, transform: impl Fn(usize) -> usize) -> usize {
    loop {
        // 1. 获取当前值
        let current = atomic.load(Ordering::Acquire);

        // 2. 计算新值
        let new = transform(current);

        // 3. 尝试更新
        match atomic.compare_exchange_weak(
            current, new,
            Ordering::AcqRel, Ordering::Acquire,
        ) {
            Ok(_) => return new,  // 成功
            Err(_) => continue,   // 冲突，重试
        }
    }
}
```

---

#### 类比2：compare_exchange_weak = 非阻塞 I/O 🌐

**相似性：** 可能失败需要重试，但不会阻塞。

```javascript
// 前端：非阻塞轮询
async function pollWithRetry(url, maxRetries = 10) {
    let retries = 0;
    while (retries < maxRetries) {
        try {
            const response = await fetch(url);
            if (response.ok) {
                return await response.json();  // 成功
            }
            // 非 ok 但也不是网络错误，可能需要重试
        } catch (e) {
            // 网络错误，重试
        }
        retries++;
        await new Promise(r => setTimeout(r, 100 * retries)); // 退避
    }
    throw new Error('Max retries exceeded');
}
```

```rust
// Rust: compare_exchange_weak 允许伪失败
fn weak_cas_with_retry(atomic: &AtomicUsize, new_val: usize) {
    let backoff = Backoff::new();
    let mut retries = 0;

    while retries < 10 {
        let current = atomic.load(Ordering::Acquire);
        match atomic.compare_exchange_weak(
            current, new_val,
            Ordering::AcqRel, Ordering::Acquire,
        ) {
            Ok(_) => return,       // 成功
            Err(_) => {
                backoff.spin();    // 退避
                retries += 1;
            }
        }
    }
}
```

---

#### 类比3：Backoff 退避 = 指数退避重试 ⏱️

**相似性：** 失败后等待时间逐渐增加，减少竞争。

```javascript
// 前端：指数退避
async function fetchWithExponentialBackoff(url, maxRetries = 5) {
    let delay = 100; // 初始 100ms

    for (let i = 0; i < maxRetries; i++) {
        try {
            const response = await fetch(url);
            if (response.ok) return response;
        } catch (e) {
            // 错误
        }

        await new Promise(r => setTimeout(r, delay));
        delay *= 2;  // 指数增长: 100 → 200 → 400 → 800 → 1600
    }
    throw new Error('Failed after retries');
}
```

```rust
// Crossbeam Backoff
use crossbeam_utils::Backoff;

fn with_backoff() {
    let backoff = Backoff::new();

    loop {
        if try_operation() {
            break;
        }
        // step: 0→1→2→3→4→5→6 (spin)，7+ (yield)
        // spin 次数: 1→2→4→8→16→32→64
        backoff.spin();
    }
}
```

---

#### 类比4：CAS 成功/失败 = Promise resolve/reject 📦

**相似性：** 操作要么成功返回结果，要么失败返回原因。

```javascript
// JavaScript Promise
const result = await someOperation()
    .then(value => {
        console.log('成功:', value);
        return value;
    })
    .catch(error => {
        console.log('失败:', error);
        throw error;
    });
```

```rust
// Rust CAS Result
let result = atomic.compare_exchange(
    expected, new,
    Ordering::AcqRel, Ordering::Acquire,
);

match result {
    Ok(old_value) => {
        println!("成功: 旧值 {}", old_value);
    }
    Err(actual_value) => {
        println!("失败: 当前值 {}", actual_value);
    }
}
```

---

#### 类比5：CAS 循环 = Redux dispatch 重试 🔄

**相似性：** 状态更新可能因并发而失败，需要获取最新状态重试。

```javascript
// Redux 乐观更新模式
function optimisticIncrement() {
    return async (dispatch, getState) => {
        let success = false;
        while (!success) {
            const currentCount = getState().count;  // 读取当前状态
            const newCount = currentCount + 1;      // 计算新状态

            try {
                // 尝试提交到服务器
                await api.updateCount({
                    expected: currentCount,
                    new: newCount
                });
                dispatch({ type: 'SET_COUNT', payload: newCount });
                success = true;
            } catch (e) {
                if (e.code === 'CONFLICT') {
                    // 服务器状态已变，重新获取并重试
                    await dispatch(fetchCount());
                    continue;
                }
                throw e;
            }
        }
    };
}
```

```rust
// Rust 无锁计数器
fn increment(counter: &AtomicUsize) {
    loop {
        let current = counter.load(Ordering::Acquire);  // 读
        let new = current + 1;                          // 算

        if counter.compare_exchange_weak(              // 写
            current, new,
            Ordering::AcqRel, Ordering::Acquire,
        ).is_ok() {
            break;  // 成功
        }
        // 失败：有其他线程修改了，自动重试
    }
}
```

---

### 类比总结表

| CAS 概念 | 前端类比 | 核心相似点 |
|---------|---------|-----------|
| CAS 循环 | 乐观锁 API 更新 | 读取-计算-提交-冲突重试 |
| compare_exchange_weak | 非阻塞 I/O | 可能伪失败，需要重试 |
| Backoff 退避 | 指数退避重试 | 失败后等待时间增加 |
| Result<T, T> | Promise resolve/reject | 成功/失败都携带信息 |
| CAS 更新状态 | Redux dispatch | 并发状态更新，冲突重试 |

---

## 6. 【反直觉点】

### 误区1："CAS 总是比锁快" ❌

**为什么错？**
- 高竞争时，大量 CAS 失败导致 CPU 空转
- 每次失败都要重新计算，浪费计算资源
- 某些场景下锁的性能更好（如长临界区）

**为什么人们容易这样错？**

"无锁"听起来就比"有锁"高级。但"无锁"的意思是"不使用操作系统提供的锁原语"，不代表"更快"。

**正确理解：**

```
┌─────────────────────────────────────────────────────────────┐
│                 CAS vs 锁 的性能对比                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  低竞争场景：                                                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  CAS: 几乎无失败，性能优秀                              │ │
│  │  锁: 上锁/解锁有固定开销                                │ │
│  │  结论: CAS 更快                                         │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  高竞争场景：                                                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  CAS: 大量失败，CPU 空转                                │ │
│  │  锁: 排队等待，有序执行                                 │ │
│  │  结论: 锁可能更快（取决于临界区大小）                   │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  长临界区：                                                  │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  CAS: 每次失败都要重新计算                              │ │
│  │  锁: 计算只做一次                                       │ │
│  │  结论: 锁更合适                                         │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

```rust
// 演示：高竞争下 CAS 的问题
fn high_contention_cas(counter: &AtomicUsize) {
    // 如果 100 个线程同时执行这个函数
    // 只有 1 个会成功，其他 99 个失败重试
    // 然后又只有 1 个成功，98 个重试
    // ... 大量 CPU 时间浪费在失败上
    loop {
        let current = counter.load(Ordering::Acquire);
        if counter.compare_exchange_weak(
            current, current + 1,
            Ordering::AcqRel, Ordering::Acquire,
        ).is_ok() {
            break;
        }
        // 这里应该加 backoff！
    }
}
```

---

### 误区2："CAS 失败就是有其他线程修改了值" ❌

**为什么错？**
- `compare_exchange_weak` 可能"伪失败"（spurious failure）
- 即使值没变，也可能返回 Err

**为什么人们容易这样错？**

直觉上，"比较并交换"失败应该意味着"比较"失败了。但 weak 版本在某些架构上的实现允许假阳性。

**正确理解：**

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

fn main() {
    let atomic = AtomicUsize::new(5);

    // compare_exchange_weak 可能在值相等时也返回 Err
    let result = atomic.compare_exchange_weak(
        5, 10,
        Ordering::AcqRel, Ordering::Acquire,
    );

    match result {
        Ok(_) => println!("成功"),
        Err(actual) => {
            // 注意：actual 可能等于 5！（伪失败）
            println!("失败，当前值: {}", actual);
            // 不能假设 actual != 5
        }
    }

    // 正确做法：在循环中使用，伪失败会被下一次迭代处理
    loop {
        let current = atomic.load(Ordering::Acquire);
        match atomic.compare_exchange_weak(
            current, current + 1,
            Ordering::AcqRel, Ordering::Acquire,
        ) {
            Ok(_) => break,
            Err(_) => continue, // 不管是真失败还是伪失败，都重试
        }
    }
}
```

---

### 误区3："CAS 循环不需要考虑活锁" ❌

**为什么错？**
- 理论上 CAS 循环可能永远不成功（虽然概率很低）
- 高竞争 + 不公平调度可能导致某些线程"饥饿"
- CAS 只保证 Lock-Free（至少有一个线程前进），不保证 Wait-Free（每个线程都前进）

**为什么人们容易这样错？**

实践中 CAS 循环几乎总是能成功，所以容易忽略理论上的边界情况。

**正确理解：**

```
Lock-Free 保证：
┌─────────────────────────────────────────────────────────────┐
│  全局进度：总是有线程在前进                                  │
│  单线程：可能被其他线程"抢占"而饥饿                         │
└─────────────────────────────────────────────────────────────┘

极端情况：
┌─────────────────────────────────────────────────────────────┐
│  线程1: CAS → 失败 → 重试 → 失败 → 重试 → ... (一直被抢)   │
│  线程2: CAS → 成功                                          │
│  线程3: CAS → 成功                                          │
│  线程4: CAS → 成功                                          │
│                                                              │
│  线程1 可能"饥饿"很长时间（但不是死锁）                     │
└─────────────────────────────────────────────────────────────┘
```

```rust
// 带有限重试次数的 CAS
fn cas_with_limit(atomic: &AtomicUsize, max_retries: usize) -> Result<usize, ()> {
    let backoff = Backoff::new();

    for _ in 0..max_retries {
        let current = atomic.load(Ordering::Acquire);
        match atomic.compare_exchange_weak(
            current, current + 1,
            Ordering::AcqRel, Ordering::Acquire,
        ) {
            Ok(old) => return Ok(old),
            Err(_) => backoff.spin(),
        }
    }

    Err(()) // 达到最大重试次数
}
```

---

## 7. 【实战代码】

```rust
use std::sync::atomic::{AtomicUsize, AtomicPtr, Ordering};
use std::sync::Arc;
use std::thread;
use std::ptr;
use std::time::Instant;

fn main() {
    println!("🚀 CAS 操作原理实战演示\n");

    demo_basic_cas();
    demo_cas_loop();
    demo_weak_vs_strong();
    demo_backoff();
    demo_lock_free_counter();
    demo_lock_free_stack();

    println!("✅ 所有演示完成！");
}

// ===== 1. 基础 CAS 操作 =====
fn demo_basic_cas() {
    println!("===== 1. 基础 CAS 操作 =====");

    let atomic = AtomicUsize::new(5);

    // 成功的 CAS
    let result = atomic.compare_exchange(
        5,                    // 期望值
        10,                   // 新值
        Ordering::AcqRel,     // 成功内存序
        Ordering::Acquire,    // 失败内存序
    );
    println!("CAS(5 -> 10): {:?}", result);  // Ok(5)

    // 失败的 CAS（当前值是 10，不是 5）
    let result = atomic.compare_exchange(
        5,                    // 期望值（错误）
        20,
        Ordering::AcqRel,
        Ordering::Acquire,
    );
    println!("CAS(5 -> 20): {:?}", result);  // Err(10)

    println!("最终值: {}\n", atomic.load(Ordering::Relaxed));
}

// ===== 2. CAS 循环模式 =====
fn demo_cas_loop() {
    println!("===== 2. CAS 循环模式 =====");

    let counter = Arc::new(AtomicUsize::new(0));
    let mut handles = vec![];

    for i in 0..4 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                // 标准 CAS 循环
                loop {
                    let current = counter.load(Ordering::Acquire);
                    let new = current + 1;

                    match counter.compare_exchange_weak(
                        current,
                        new,
                        Ordering::AcqRel,
                        Ordering::Acquire,
                    ) {
                        Ok(_) => break,
                        Err(_) => continue,
                    }
                }
            }
            println!("线程 {} 完成", i);
        }));
    }

    for h in handles {
        h.join().unwrap();
    }

    println!("最终计数: {} (期望: 4000)\n", counter.load(Ordering::Relaxed));
}

// ===== 3. weak vs strong 对比 =====
fn demo_weak_vs_strong() {
    println!("===== 3. weak vs strong 对比 =====");

    let iterations = 100_000;

    // 测试 strong 版本
    let counter = AtomicUsize::new(0);
    let start = Instant::now();
    for _ in 0..iterations {
        loop {
            let current = counter.load(Ordering::Acquire);
            match counter.compare_exchange(
                current, current + 1,
                Ordering::AcqRel, Ordering::Acquire,
            ) {
                Ok(_) => break,
                Err(_) => continue,
            }
        }
    }
    let strong_time = start.elapsed();

    // 测试 weak 版本
    let counter = AtomicUsize::new(0);
    let start = Instant::now();
    for _ in 0..iterations {
        loop {
            let current = counter.load(Ordering::Acquire);
            match counter.compare_exchange_weak(
                current, current + 1,
                Ordering::AcqRel, Ordering::Acquire,
            ) {
                Ok(_) => break,
                Err(_) => continue,
            }
        }
    }
    let weak_time = start.elapsed();

    println!("strong: {:?}", strong_time);
    println!("weak: {:?}", weak_time);
    println!("(差异在 ARM 架构上更明显)\n");
}

// ===== 4. Backoff 退避演示 =====
fn demo_backoff() {
    println!("===== 4. Backoff 退避演示 =====");

    // 手动实现简单的 backoff
    struct SimpleBackoff {
        step: u32,
    }

    impl SimpleBackoff {
        fn new() -> Self {
            SimpleBackoff { step: 0 }
        }

        fn spin(&mut self) {
            let spins = 1 << self.step.min(6);
            for _ in 0..spins {
                std::hint::spin_loop();
            }
            self.step += 1;

            if self.step > 6 {
                std::thread::yield_now();
            }
        }

        fn reset(&mut self) {
            self.step = 0;
        }
    }

    let counter = Arc::new(AtomicUsize::new(0));
    let mut handles = vec![];

    for i in 0..4 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            let mut backoff = SimpleBackoff::new();

            for _ in 0..1000 {
                loop {
                    let current = counter.load(Ordering::Acquire);
                    match counter.compare_exchange_weak(
                        current, current + 1,
                        Ordering::AcqRel, Ordering::Acquire,
                    ) {
                        Ok(_) => {
                            backoff.reset();
                            break;
                        }
                        Err(_) => backoff.spin(),
                    }
                }
            }
            println!("线程 {} 完成 (带 backoff)", i);
        }));
    }

    for h in handles {
        h.join().unwrap();
    }

    println!("最终计数: {}\n", counter.load(Ordering::Relaxed));
}

// ===== 5. 无锁计数器 =====
fn demo_lock_free_counter() {
    println!("===== 5. 无锁计数器对比 fetch_add =====");

    // CAS 实现的计数器
    fn increment_cas(counter: &AtomicUsize) -> usize {
        loop {
            let current = counter.load(Ordering::Acquire);
            match counter.compare_exchange_weak(
                current, current + 1,
                Ordering::AcqRel, Ordering::Acquire,
            ) {
                Ok(old) => return old,
                Err(_) => continue,
            }
        }
    }

    // fetch_add（硬件指令，本质也是 CAS）
    fn increment_fetch(counter: &AtomicUsize) -> usize {
        counter.fetch_add(1, Ordering::AcqRel)
    }

    let counter1 = Arc::new(AtomicUsize::new(0));
    let counter2 = Arc::new(AtomicUsize::new(0));

    let iterations = 100_000;

    // CAS 版本
    let c1 = Arc::clone(&counter1);
    let start = Instant::now();
    for _ in 0..iterations {
        increment_cas(&c1);
    }
    let cas_time = start.elapsed();

    // fetch_add 版本
    let c2 = Arc::clone(&counter2);
    let start = Instant::now();
    for _ in 0..iterations {
        increment_fetch(&c2);
    }
    let fetch_time = start.elapsed();

    println!("CAS 版本: {:?}, 结果: {}", cas_time, counter1.load(Ordering::Relaxed));
    println!("fetch_add: {:?}, 结果: {}", fetch_time, counter2.load(Ordering::Relaxed));
    println!("(fetch_add 是专用指令，通常更快)\n");
}

// ===== 6. 无锁栈示例 =====
fn demo_lock_free_stack() {
    println!("===== 6. 无锁栈 (简化版 Treiber Stack) =====");

    struct Node {
        data: i32,
        next: *mut Node,
    }

    struct LockFreeStack {
        head: AtomicPtr<Node>,
    }

    impl LockFreeStack {
        fn new() -> Self {
            LockFreeStack {
                head: AtomicPtr::new(ptr::null_mut()),
            }
        }

        fn push(&self, data: i32) {
            let new_node = Box::into_raw(Box::new(Node {
                data,
                next: ptr::null_mut(),
            }));

            loop {
                // 1. 读取当前 head
                let head = self.head.load(Ordering::Acquire);

                // 2. 新节点的 next 指向当前 head
                unsafe { (*new_node).next = head; }

                // 3. CAS 尝试将 head 更新为新节点
                match self.head.compare_exchange_weak(
                    head,
                    new_node,
                    Ordering::Release,  // 发布新节点
                    Ordering::Relaxed,
                ) {
                    Ok(_) => break,  // 成功
                    Err(_) => continue,  // 重试
                }
            }
        }

        fn pop(&self) -> Option<i32> {
            loop {
                // 1. 读取当前 head
                let head = self.head.load(Ordering::Acquire);

                if head.is_null() {
                    return None;  // 栈空
                }

                // 2. 读取 next 节点
                let next = unsafe { (*head).next };

                // 3. CAS 尝试将 head 更新为 next
                match self.head.compare_exchange_weak(
                    head,
                    next,
                    Ordering::AcqRel,
                    Ordering::Acquire,
                ) {
                    Ok(_) => {
                        // 成功，返回数据
                        let data = unsafe { (*head).data };
                        // 注意：这里简化了，实际需要安全回收内存（见 ABA 问题）
                        unsafe { drop(Box::from_raw(head)); }
                        return Some(data);
                    }
                    Err(_) => continue,  // 重试
                }
            }
        }
    }

    let stack = Arc::new(LockFreeStack::new());

    // 多线程 push
    let mut handles = vec![];
    for i in 0..4 {
        let stack = Arc::clone(&stack);
        handles.push(thread::spawn(move || {
            for j in 0..5 {
                stack.push(i * 10 + j);
            }
        }));
    }

    for h in handles {
        h.join().unwrap();
    }

    // Pop 所有元素
    let mut popped = vec![];
    while let Some(val) = stack.pop() {
        popped.push(val);
    }

    println!("推入 20 个元素，弹出 {} 个", popped.len());
    println!("弹出顺序（LIFO）: {:?}", popped);
    println!("\n⚠️ 注意: 这个实现有 ABA 问题，生产环境需使用 crossbeam-epoch\n");
}
```

**运行输出示例：**

```
🚀 CAS 操作原理实战演示

===== 1. 基础 CAS 操作 =====
CAS(5 -> 10): Ok(5)
CAS(5 -> 20): Err(10)
最终值: 10

===== 2. CAS 循环模式 =====
线程 0 完成
线程 2 完成
线程 1 完成
线程 3 完成
最终计数: 4000 (期望: 4000)

===== 3. weak vs strong 对比 =====
strong: 3.456ms
weak: 3.123ms
(差异在 ARM 架构上更明显)

===== 4. Backoff 退避演示 =====
线程 0 完成 (带 backoff)
线程 1 完成 (带 backoff)
线程 2 完成 (带 backoff)
线程 3 完成 (带 backoff)
最终计数: 4000

===== 5. 无锁计数器对比 fetch_add =====
CAS 版本: 2.345ms, 结果: 100000
fetch_add: 1.234ms, 结果: 100000
(fetch_add 是专用指令，通常更快)

===== 6. 无锁栈 (简化版 Treiber Stack) =====
推入 20 个元素，弹出 20 个
弹出顺序（LIFO）: [34, 33, 32, 31, 30, 24, 23, 22, 21, 20, 14, 13, 12, 11, 10, 4, 3, 2, 1, 0]

⚠️ 注意: 这个实现有 ABA 问题，生产环境需使用 crossbeam-epoch

✅ 所有演示完成！
```

---

## 8. 【面试必问】

### 问题："解释一下 CAS 操作，以及什么时候用 compare_exchange_weak？"

**普通回答（❌ 不出彩）：**

"CAS 是 Compare-And-Swap，比较当前值和期望值，相等就更新。weak 版本允许伪失败，在循环中用。"

**出彩回答（✅ 推荐）：**

> **CAS 是无锁编程的核心原语，有三层含义：**
>
> 1. **原子性**：整个"比较并交换"是一个不可分割的操作，由硬件指令（如 x86 的 CMPXCHG）保证
>
> 2. **乐观并发**：先假设没有冲突，尝试更新，失败就重试。与锁的"悲观并发"（先获取独占权）相对
>
> 3. **Lock-Free 基础**：保证至少有一个线程能前进，避免死锁
>
> **compare_exchange vs compare_exchange_weak：**
>
> | 特性 | strong | weak |
> |------|--------|------|
> | 伪失败 | 不允许 | 允许 |
> | 适用场景 | 单次检查 | 循环重试 |
> | 性能 | ARM 上稍慢 | ARM 上更快 |
>
> weak 允许"伪失败"是因为 ARM/RISC-V 使用 LL/SC 指令对实现 CAS，LL/SC 可能因缓存行被逐出等原因失败，而不是真的值不匹配。在循环中，伪失败会被下一次迭代处理，所以用 weak 更高效。
>
> **在 Crossbeam 中的应用：**
>
> ```rust
> // crossbeam-epoch 的无锁操作
> loop {
>     let current = atomic.load(Ordering::Acquire, &guard);
>     match atomic.compare_exchange_weak(
>         current, new,
>         Ordering::AcqRel, Ordering::Acquire, &guard
>     ) {
>         Ok(_) => break,
>         Err(_) => continue, // 包含伪失败
>     }
> }
> ```
>
> **高竞争场景的优化：**
> - 使用 `crossbeam_utils::Backoff` 退避策略
> - 或者考虑 `fetch_*` 系列函数（如 `fetch_add`），它们是专用指令，避免了显式循环

**为什么这个回答出彩？**

1. ✅ 从三个层面解释 CAS（原子性、并发模型、进度保证）
2. ✅ 清晰对比 strong 和 weak
3. ✅ 解释了 weak 存在的底层原因（LL/SC）
4. ✅ 联系 Crossbeam 实际应用
5. ✅ 提到高竞争场景的优化

---

## 9. 【化骨绵掌】

### 卡片1：什么是 CAS 🎯

**一句话：** CAS = "如果当前值是 A，就改成 B"

**核心：** 原子的条件更新操作，是无锁编程的基石。

```rust
atomic.compare_exchange(A, B, ...)
// 如果是 A → 改成 B，返回 Ok(A)
// 如果不是 A → 不改，返回 Err(当前值)
```

---

### 卡片2：CAS vs 锁 🔐

**一句话：** CAS 是乐观的，锁是悲观的。

| 方式 | 思路 | 特点 |
|------|------|------|
| 锁 | "我要独占" | 阻塞、可能死锁 |
| CAS | "试着改改" | 不阻塞、失败重试 |

**应用：** Crossbeam 使用 CAS 实现无锁数据结构。

---

### 卡片3：CAS 循环模式 🔄

**一句话：** 读取 → 计算 → CAS → 失败重试。

```rust
loop {
    let current = atomic.load(Acquire);
    let new = compute(current);
    if atomic.compare_exchange_weak(current, new, AcqRel, Acquire).is_ok() {
        break;
    }
}
```

**应用：** 所有无锁操作的核心模式。

---

### 卡片4：strong vs weak 📐

**一句话：** weak 允许伪失败，循环中用 weak。

| 版本 | 伪失败 | 用途 |
|------|--------|------|
| strong | 不允许 | 单次检查 |
| weak | 允许 | 循环重试 |

**原因：** ARM 的 LL/SC 指令可能因缓存原因失败。

---

### 卡片5：内存序选择 📊

**一句话：** 成功用 AcqRel，失败用 Acquire。

```rust
atomic.compare_exchange_weak(
    current, new,
    Ordering::AcqRel,   // 成功：读+写
    Ordering::Acquire,  // 失败：只读了
)
```

**注意：** failure 不能比 success 更强。

---

### 卡片6：Backoff 退避 ⏱️

**一句话：** 失败后稍等再试，减少竞争。

```rust
let backoff = Backoff::new();
loop {
    if cas_succeeds() { break; }
    backoff.spin(); // 指数退避
}
```

**应用：** Crossbeam 的 `crossbeam_utils::Backoff`。

---

### 卡片7：CAS 的硬件支持 💻

**一句话：** CAS 由 CPU 指令直接实现。

| 架构 | 指令 |
|------|------|
| x86/x64 | CMPXCHG |
| ARM | LDREX/STREX |
| RISC-V | LR/SC |

**意义：** 硬件保证原子性，无需软件锁。

---

### 卡片8：返回值语义 📦

**一句话：** 成功返回旧值，失败返回当前值。

```rust
match atomic.compare_exchange(5, 10, ...) {
    Ok(old) => /* old == 5 */,
    Err(actual) => /* actual 是当前值，!= 5 */,
}
```

**应用：** 失败时的返回值可用于下次重试。

---

### 卡片9：Crossbeam 中的 CAS 🔧

**一句话：** Atomic<T> 提供类型安全的 CAS。

```rust
// crossbeam-epoch
impl<T> Atomic<T> {
    pub fn compare_exchange<'g>(
        &self, current: Shared<'g, T>, new: Shared<'g, T>,
        success: Ordering, failure: Ordering,
        _: &'g Guard,
    ) -> Result<...>;
}
```

**特点：** 与 EBR 集成，解决 ABA 问题。

---

### 卡片10：CAS 的局限 ⚠️

**一句话：** 高竞争时可能不如锁，且有 ABA 问题。

| 问题 | 解决方案 |
|------|---------|
| 高竞争效率低 | Backoff 退避 |
| ABA 问题 | 版本号/EBR |
| 可能饥饿 | 公平调度（不常用） |

**学习：** ABA 问题详见下一章。

---

## 10. 【一句话总结】

**CAS (Compare-And-Swap) 是硬件支持的原子条件更新操作，通过"读取-计算-CAS-重试"循环模式实现无锁并发，是 Crossbeam 无锁数据结构的核心基石，配合 Backoff 退避策略可优化高竞争场景的性能。**

---

## 📚 学习检查清单

- [ ] 能解释 CAS 的三层含义（原子性、乐观并发、Lock-Free）
- [ ] 知道 compare_exchange 的四个参数含义
- [ ] 理解 weak 和 strong 的区别及使用场景
- [ ] 能写出标准的 CAS 循环代码
- [ ] 知道如何选择 CAS 的内存序
- [ ] 理解 Backoff 退避的作用和原理
- [ ] 能在 Crossbeam 源码中识别 CAS 操作

## 🔗 下一步学习

→ [02_ABA问题.md](./02_ABA问题.md)

---

**版本：** v1.0
**最后更新：** 2025-01
**知识点编号：** Layer4-01
