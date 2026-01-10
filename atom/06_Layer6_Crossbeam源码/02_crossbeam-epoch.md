# crossbeam-epoch

> Crossbeam 源码学习 · Layer 6 · Crossbeam 源码

---

## 1. 【30字核心】

**crossbeam-epoch 是基于时代的内存回收（EBR）实现，通过 Atomic<T>/Owned<T>/Shared<T> 类型系统和 Guard 生命周期绑定，在无锁数据结构中安全延迟释放内存，是 Crossbeam 高性能并发的核心基础。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### crossbeam-epoch 的第一性原理 🎯

#### 1. 最基础的定义

**crossbeam-epoch = 延迟内存回收的运行时**

它解决的核心问题是：**无锁数据结构中，何时可以安全释放被删除的节点？**

#### 2. 为什么需要 crossbeam-epoch？

**核心困境：无锁 ≠ 无同步**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       无锁内存回收困境                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  场景：无锁栈的 pop 操作                                                │
│                                                                         │
│  线程 A:                     线程 B:                                    │
│  ┌──────────────────────┐   ┌──────────────────────────────────────┐   │
│  │ 1. 读取 head 指针     │   │                                      │   │
│  │ 2. 读取 head.next    │   │ 1. 同时读取 head 指针                 │   │
│  │ 3. CAS(head, next)   │   │ 2. 持有旧 head 的引用                 │   │
│  │ 4. 释放旧 head ???   │   │ 3. 正在访问旧 head 的数据             │   │
│  └──────────────────────┘   └──────────────────────────────────────┘   │
│                                                                         │
│  问题：线程 A 释放了 head，但线程 B 还在访问它！                        │
│                                                                         │
│  这就是 Use-After-Free，Rust 的所有权系统在这里帮不了你！               │
│  因为我们用了 unsafe + 原始指针。                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 3. EBR 的核心洞察

**洞察：如果所有线程都"前进"过了，旧数据就不会被访问**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         EBR 核心思想                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   全局 epoch:    0 ──────────→ 1 ──────────→ 2 ──────────→ 3           │
│                                                                         │
│   删除节点 X:    │                                                      │
│                  └→ 放入 epoch 0 的"垃圾袋"                             │
│                                                                         │
│   线程状态:                                                              │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │ 线程 A:  [活跃于 epoch 0] → [活跃于 epoch 1] → [活跃于 epoch 2] │   │
│   │ 线程 B:    [活跃于 epoch 0] → [活跃于 epoch 1] → [活跃于 epoch 2]│   │
│   │ 线程 C:      [活跃于 epoch 0] → [活跃于 epoch 1] → [活跃于 epoch2]│  │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   当全局 epoch 推进到 2 时:                                             │
│   - epoch 0 的"垃圾袋"可以安全清空                                     │
│   - 因为所有线程至少都经历过 epoch 1                                   │
│   - 不可能有线程还持有 epoch 0 删除的数据引用                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 4. 从第一性原理推导 crossbeam-epoch 设计

**推理链：**

```
1. 无锁数据结构需要延迟释放内存
   ↓
2. 需要知道"何时没有线程访问旧数据"
   ↓
3. 引入全局逻辑时钟（epoch）
   ↓
4. 线程进入临界区时"pin"到当前 epoch
   ↓
5. 删除的数据标记当前 epoch，放入垃圾袋
   ↓
6. 当所有线程都前进后，旧 epoch 的垃圾可回收
   ↓
7. 需要类型系统防止用户错误使用
   ↓
8. 设计 Atomic<T>/Owned<T>/Shared<'g, T>/Guard 类型
   ↓
9. 用 Rust 生命周期绑定 Shared 和 Guard
   ↓
10. 编译期保证内存安全
```

#### 5. 一句话总结第一性原理

**crossbeam-epoch 通过追踪全局逻辑时钟，延迟释放内存直到确保安全，并用 Rust 类型系统在编译期防止误用。**

---

## 3. 【核心概念】

### 核心概念1：Epoch 三值循环 🔄

**全局 epoch 在 0、1、2 三个值之间循环，每个值代表一个"时代"。**

```rust
// crossbeam-epoch 内部表示
// 实际上 epoch 是 AtomicUsize，低 2 位表示 epoch 值
const EPOCH_0: usize = 0;
const EPOCH_1: usize = 1;
const EPOCH_2: usize = 2;

// 三值循环
fn next_epoch(current: usize) -> usize {
    (current + 1) % 3
}
```

**三值循环的原因：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      为什么是三个 epoch？                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  两个 epoch 不够：                                                      │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ epoch 0: 删除节点 X                                            │     │
│  │ epoch 1: 线程 A 还在访问 X（pin 在 epoch 0）                   │     │
│  │ epoch 0: 回收 X ← 线程 A 还在访问！危险！                      │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  三个 epoch 足够：                                                      │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ epoch 0: 删除节点 X                                            │     │
│  │ epoch 1: 全局推进，但可能有线程还在 epoch 0                    │     │
│  │ epoch 2: 全局推进，此时没有线程在 epoch 0                      │     │
│  │ epoch 0: 现在可以安全回收 epoch 0 的垃圾                       │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  关键：当 epoch 推进两次后，旧 epoch 的垃圾才能回收                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**在源码中的应用：**

```rust
// crossbeam-epoch/src/internal.rs (简化)
pub struct Global {
    /// 全局 epoch
    epoch: CachePadded<AtomicEpoch>,
    /// 三个垃圾袋，每个 epoch 一个
    garbage: [CachePadded<Bag>; 3],
}
```

---

### 核心概念2：Guard 临界区保护 🛡️

**Guard 表示"我正在访问共享数据"，创建时 pin 到当前 epoch，销毁时 unpin。**

```rust
use crossbeam_epoch::{self as epoch, Guard};

fn main() {
    // 进入临界区：告诉系统"我正在访问共享数据"
    let guard: Guard = epoch::pin();

    // 在这个作用域内，被 defer 的内存不会被回收
    // 因为系统知道有线程在访问

    // 离开临界区：guard 被 drop
    // 系统知道"这个线程不再访问共享数据了"
}
```

**Guard 的内部结构：**

```rust
// crossbeam-epoch/src/guard.rs (简化)
pub struct Guard {
    /// 指向线程本地数据
    local: *const Local,
}

impl Drop for Guard {
    fn drop(&mut self) {
        // unpin：告诉系统这个线程不再访问共享数据
        unsafe {
            (*self.local).unpin();
        }
    }
}
```

**Guard 的生命周期作用：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Guard 生命周期                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  let guard = epoch::pin();  // pin 到当前 epoch                         │
│  │                                                                      │
│  │ Guard 存在期间：                                                     │
│  │ ┌─────────────────────────────────────────────────────────────┐     │
│  │ │ - 当前 epoch 的垃圾不会被回收                                │     │
│  │ │ - Shared<'g, T> 的 'g 绑定到 Guard 的生命周期                │     │
│  │ │ - 编译器保证 Shared 不能活过 Guard                          │     │
│  │ └─────────────────────────────────────────────────────────────┘     │
│  │                                                                      │
│  drop(guard);  // unpin                                                │
│  │                                                                      │
│  │ Guard 销毁后：                                                       │
│  │ - 系统知道这个线程"前进"了                                          │
│  │ - 可能触发 epoch 推进和垃圾回收                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 核心概念3：Atomic<T> / Owned<T> / Shared<'g, T> 类型三兄弟 🔧

**三种类型构成 EBR 的类型系统，分别表示存储位置、独占所有权、共享引用。**

```rust
use crossbeam_epoch::{Atomic, Owned, Shared};
use std::sync::atomic::Ordering;

struct Node {
    data: i32,
    next: Atomic<Node>,
}

fn main() {
    // Atomic<T>：原子指针，存储在数据结构中
    let head: Atomic<Node> = Atomic::null();

    // Owned<T>：独占所有权，类似 Box<T>
    let node = Owned::new(Node {
        data: 42,
        next: Atomic::null(),
    });

    // 存储 Owned 到 Atomic
    head.store(node, Ordering::Release);

    // 进入临界区
    let guard = crossbeam_epoch::pin();

    // Shared<'g, T>：共享引用，生命周期绑定到 Guard
    let shared: Shared<'_, Node> = head.load(Ordering::Acquire, &guard);

    // 安全访问（生命周期保证在 guard 存活期间有效）
    if !shared.is_null() {
        unsafe {
            println!("Data: {}", (*shared.as_raw()).data);
        }
    }
}
```

**三种类型对比：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     三种指针类型对比                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  类型           │ 用途              │ 类比              │ 安全性        │
│  ───────────────┼───────────────────┼───────────────────┼───────────────│
│  Atomic<T>      │ 存储位置          │ AtomicPtr<T>      │ 可以是 null   │
│  Owned<T>       │ 独占所有权        │ Box<T>            │ 永不为 null   │
│  Shared<'g, T>  │ 共享引用          │ &'g T             │ 可以是 null   │
│                                                                         │
│  转换关系：                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Owned<T> ──store──→ Atomic<T> ──load──→ Shared<'g, T>          │   │
│  │                                                                  │   │
│  │  Shared<'g, T> ──into_owned──→ Owned<T>（转移所有权）           │   │
│  │                                                                  │   │
│  │  Atomic<T> ──swap──→ Shared<'g, T>（原子交换）                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**源码中的定义（简化）：**

```rust
// crossbeam-epoch/src/atomic.rs

/// 原子指针，存储在数据结构中
pub struct Atomic<T> {
    data: AtomicUsize,  // 实际存储指针
    _marker: PhantomData<*mut T>,
}

/// 独占所有权
pub struct Owned<T> {
    data: NonNull<T>,
    _marker: PhantomData<T>,
}

/// 共享引用，生命周期绑定到 Guard
pub struct Shared<'g, T> {
    data: usize,  // 带 tag 的指针
    _marker: PhantomData<(&'g (), *const T)>,
}
```

---

### 核心概念4：defer_destroy 延迟销毁 ⏰

**不立即释放内存，而是注册到当前 epoch 的垃圾袋，等待安全时机回收。**

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};
use std::sync::atomic::Ordering;

struct Node {
    data: i32,
}

fn main() {
    let atomic: Atomic<Node> = Atomic::new(Node { data: 42 });

    let guard = epoch::pin();

    // 读取当前值
    let old: Shared<'_, Node> = atomic.load(Ordering::Acquire, &guard);

    // 存储新值
    let new = Owned::new(Node { data: 100 });
    atomic.store(new, Ordering::Release);

    // 延迟销毁旧值
    // 不是立即释放，而是放入当前 epoch 的垃圾袋
    unsafe {
        guard.defer_destroy(old);
    }

    // old 指向的内存在两个 epoch 后才会被释放
    // 此时所有线程都不可能持有它的引用
}
```

**defer_destroy 的工作流程：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    defer_destroy 工作流程                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. guard.defer_destroy(shared)                                         │
│     │                                                                   │
│     ▼                                                                   │
│  2. 获取当前 epoch（假设是 epoch 1）                                    │
│     │                                                                   │
│     ▼                                                                   │
│  3. 将销毁函数放入 epoch 1 的垃圾袋                                     │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ Bag[1]: [defer_destroy(ptr1), defer_destroy(ptr2), ...]     │    │
│     └─────────────────────────────────────────────────────────────┘    │
│     │                                                                   │
│     ▼                                                                   │
│  4. 等待全局 epoch 推进到 epoch 0（循环经过 2 → 0）                     │
│     │                                                                   │
│     ▼                                                                   │
│  5. 此时 epoch 1 的垃圾袋可以安全清空                                   │
│     - 执行所有 defer_destroy 的销毁函数                                 │
│     - 内存被真正释放                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 核心概念5：Collector 全局协调器 🎛️

**Collector 是 EBR 的中央控制器，管理全局 epoch 和垃圾回收。**

```rust
use crossbeam_epoch::Collector;

fn main() {
    // 默认使用全局 Collector
    let guard = crossbeam_epoch::pin();

    // 也可以创建独立的 Collector
    let collector = Collector::new();
    let handle = collector.register();
    let guard = handle.pin();

    // guard 绑定到这个 Collector 的 epoch
}
```

**Collector 的结构（简化）：**

```rust
// crossbeam-epoch/src/collector.rs

pub struct Collector {
    global: Arc<Global>,
}

struct Global {
    /// 全局 epoch
    epoch: CachePadded<AtomicEpoch>,
    /// 三个垃圾袋
    garbage: [CachePadded<Bag>; 3],
    /// 注册的线程列表
    locals: List<Local>,
}

impl Collector {
    /// 注册一个参与者
    pub fn register(&self) -> LocalHandle {
        // 创建线程本地数据
    }

    /// 尝试推进全局 epoch
    fn try_advance(&self) {
        // 检查是否所有线程都前进了
        // 如果是，推进全局 epoch
        // 并回收旧 epoch 的垃圾
    }
}
```

---

## 4. 【最小可用】

掌握以下内容，就能在项目中使用 crossbeam-epoch：

### 4.1 基本模式：pin → load → defer

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};
use std::sync::atomic::Ordering;

// 1. pin：进入临界区
let guard = epoch::pin();

// 2. load：读取共享数据
let shared: Shared<'_, T> = atomic.load(Ordering::Acquire, &guard);

// 3. 处理数据...

// 4. 如果需要删除，使用 defer_destroy
unsafe {
    guard.defer_destroy(shared);
}

// 5. guard drop 时自动 unpin
```

### 4.2 无锁栈的典型用法

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};
use std::sync::atomic::Ordering;

struct Node<T> {
    data: T,
    next: Atomic<Node<T>>,
}

struct LockFreeStack<T> {
    head: Atomic<Node<T>>,
}

impl<T> LockFreeStack<T> {
    fn new() -> Self {
        LockFreeStack { head: Atomic::null() }
    }

    fn push(&self, data: T) {
        let mut node = Owned::new(Node {
            data,
            next: Atomic::null(),
        });

        let guard = epoch::pin();
        loop {
            let head = self.head.load(Ordering::Relaxed, &guard);
            node.next.store(head, Ordering::Relaxed);

            match self.head.compare_exchange(
                head, node,
                Ordering::Release,
                Ordering::Relaxed,
                &guard
            ) {
                Ok(_) => return,
                Err(e) => node = e.new,
            }
        }
    }

    fn pop(&self) -> Option<T> {
        let guard = epoch::pin();
        loop {
            let head = self.head.load(Ordering::Acquire, &guard);
            if head.is_null() {
                return None;
            }

            let next = unsafe { head.deref() }.next.load(Ordering::Relaxed, &guard);

            if self.head.compare_exchange(
                head, next,
                Ordering::Release,
                Ordering::Relaxed,
                &guard
            ).is_ok() {
                unsafe {
                    guard.defer_destroy(head);  // 延迟销毁
                    return Some(std::ptr::read(&(*head.as_raw()).data));
                }
            }
        }
    }
}
```

### 4.3 记住的关键点

1. **必须 pin 才能访问**：没有 guard 就不能 load
2. **Shared 不能活过 Guard**：生命周期约束
3. **删除用 defer_destroy**：不能直接 drop
4. **defer_destroy 需要 unsafe**：因为你要确保只调用一次

**这些知识足以：**
- 理解 crossbeam-epoch 的核心 API
- 阅读使用 EBR 的代码
- 在无锁数据结构中正确使用 EBR

---

## 5. 【1个类比】

### 用前端开发理解 crossbeam-epoch

#### 类比1：Guard = React useEffect 的依赖数组 🎯

**相似性：** useEffect 的依赖数组决定副作用的生命周期。Guard 决定共享数据访问的生命周期。

```javascript
// React: useEffect 依赖数组
function Component({ data }) {
  const [processed, setProcessed] = useState(null);

  useEffect(() => {
    // 进入"临界区"：开始使用 data
    const result = processData(data);
    setProcessed(result);

    // 清理函数：离开"临界区"
    return () => {
      // 告诉 React："我不再使用这个 data 了"
    };
  }, [data]);  // 依赖数组绑定生命周期
}
```

```rust
// Rust: Guard 生命周期
fn process_shared_data(atomic: &Atomic<Data>) {
    // 进入临界区：开始使用共享数据
    let guard = epoch::pin();

    let shared = atomic.load(Ordering::Acquire, &guard);
    // 处理数据...

    // guard drop：离开临界区
    // 告诉 EBR："我不再使用这个数据了"
}
```

---

#### 类比2：Shared<'g, T> = React ref 绑定组件生命周期 📎

**相似性：** React ref 绑定到组件生命周期，组件卸载后 ref 失效。Shared 绑定到 Guard 生命周期。

```javascript
// React: ref 绑定组件生命周期
function Component() {
  const divRef = useRef(null);  // ref 绑定到组件

  useEffect(() => {
    // divRef.current 在组件存活期间有效
    console.log(divRef.current);

    return () => {
      // 组件卸载后，divRef.current 可能为 null
    };
  }, []);

  return <div ref={divRef}>Hello</div>;
}
```

```rust
// Rust: Shared 绑定 Guard 生命周期
fn access_shared(atomic: &Atomic<Data>) {
    let guard = epoch::pin();

    // shared 的生命周期 'g 绑定到 guard
    let shared: Shared<'_, Data> = atomic.load(Ordering::Acquire, &guard);

    // shared 在 guard 存活期间有效
    if !shared.is_null() {
        unsafe { println!("{:?}", shared.deref()); }
    }

    // guard drop 后，shared 失效（编译器保证不能再使用）
}
```

---

#### 类比3：defer_destroy = setTimeout 延迟清理 ⏰

**相似性：** setTimeout 延迟执行清理逻辑。defer_destroy 延迟释放内存。

```javascript
// JavaScript: setTimeout 延迟清理
function removeElement(element) {
  // 不立即删除，给其他代码一个"喘息"的机会
  element.style.opacity = '0';

  setTimeout(() => {
    // 确保没有其他代码还在使用这个元素
    element.remove();
  }, 300);  // 延迟 300ms
}
```

```rust
// Rust: defer_destroy 延迟释放
fn remove_node(head: &Atomic<Node>, guard: &Guard) {
    let old = head.swap(Shared::null(), Ordering::AcqRel, guard);

    // 不立即释放，等待其他线程"前进"
    unsafe {
        guard.defer_destroy(old);
    }
    // 两个 epoch 后，内存才会被真正释放
}
```

---

#### 类比4：三 epoch 循环 = 三次确认协议 ✅✅✅

**相似性：** 分布式系统中的三次确认保证消息可靠传递。三 epoch 循环保证内存安全释放。

```javascript
// 三次确认协议（简化）
async function reliableSend(message) {
  // 第一次：发送
  await send(message);

  // 第二次：等待确认
  await waitForAck();

  // 第三次：发送完成确认
  await sendComplete();

  // 现在可以安全清理
  cleanup(message);
}
```

```rust
// 三 epoch 循环
// Epoch 0: 删除节点（可能有线程还在访问）
// Epoch 1: 推进（可能有线程还在 epoch 0）
// Epoch 2: 再推进（现在没有线程在 epoch 0 了）
// 回到 Epoch 0: 安全回收 epoch 0 的垃圾
```

---

#### 类比5：Collector = 事件循环的垃圾回收 🔄

**相似性：** JavaScript 事件循环在合适时机触发 GC。Collector 在合适时机回收垃圾。

```javascript
// JavaScript: 事件循环 + GC（简化概念）
class EventLoop {
  tasks = [];
  garbageCollector = new GC();

  run() {
    while (true) {
      const task = this.tasks.shift();
      if (task) {
        task.run();
      }

      // 在合适时机（空闲时）触发 GC
      if (this.shouldGC()) {
        this.garbageCollector.collect();
      }
    }
  }
}
```

```rust
// Rust: Collector 协调垃圾回收
impl Collector {
    fn try_advance(&self) {
        // 检查是否所有线程都"前进"了
        if self.all_threads_advanced() {
            // 推进全局 epoch
            self.global.epoch.advance();

            // 回收旧 epoch 的垃圾
            self.collect_garbage();
        }
    }
}
```

---

### 类比总结表

| crossbeam-epoch | 前端类比 | 核心相似点 |
|-----------------|---------|-----------|
| Guard | useEffect 依赖数组 | 界定副作用生命周期 |
| Shared<'g, T> | React ref | 生命周期绑定到容器 |
| defer_destroy | setTimeout 延迟 | 延迟执行清理 |
| 三 epoch | 三次确认协议 | 多次确认保证安全 |
| Collector | 事件循环 GC | 协调垃圾回收时机 |

---

## 6. 【反直觉点】

### 误区1："EBR 就是垃圾回收，和 Java GC 差不多" ❌

**为什么错？**
- EBR 不扫描堆内存，不追踪引用关系
- EBR 需要程序员手动调用 defer_destroy
- EBR 不会 Stop-The-World
- EBR 的延迟是确定性的（两个 epoch）

**为什么人们容易这样错？**

"垃圾回收"这个词让人联想到自动内存管理。实际上 EBR 是一种协调机制，不是自动 GC。

**正确理解：**

```rust
// Java GC（自动）
Object obj = new Object();
obj = null;  // GC 会自动回收

// EBR（手动协调）
let owned = Owned::new(Node::new());
atomic.store(owned, Ordering::Release);
// ...
let old = atomic.swap(new_value, Ordering::AcqRel, &guard);
unsafe { guard.defer_destroy(old); }  // 必须手动调用！
```

---

### 误区2："Guard 持有的时间越长越安全" ❌

**为什么错？**
- 长时间持有 Guard 会阻止 epoch 推进
- 阻止 epoch 推进意味着垃圾不能回收
- 可能导致内存泄漏

**为什么人们容易这样错？**

直觉上，"保护"时间越长越安全。实际上，Guard 应该尽快释放，像 Mutex lock 一样。

**正确理解：**

```rust
// ❌ 错误：长时间持有 Guard
fn bad_pattern() {
    let guard = epoch::pin();
    // 做很多不需要访问共享数据的事情...
    expensive_computation();  // Guard 还在
    // 阻止了 epoch 推进！
}

// ✅ 正确：尽快释放 Guard
fn good_pattern() {
    {
        let guard = epoch::pin();
        // 只在需要时持有 Guard
        let shared = atomic.load(Ordering::Acquire, &guard);
        let data = unsafe { shared.deref().clone() };
    }  // Guard 立即释放

    // 用克隆的数据做后续处理
    expensive_computation_with(data);
}
```

---

### 误区3："defer_destroy 后指针立即失效" ❌

**为什么错？**
- defer_destroy 只是注册延迟操作
- 指针在两个 epoch 后才会被释放
- 在同一个 Guard 作用域内，指针仍然有效

**为什么人们容易这样错？**

"destroy"暗示立即销毁。实际上"defer"才是关键词——延迟。

**正确理解：**

```rust
let guard = epoch::pin();
let old = atomic.swap(new, Ordering::AcqRel, &guard);

unsafe {
    // defer_destroy 后，old 仍然有效！
    guard.defer_destroy(old);

    // 仍然可以访问（在同一个 Guard 作用域内）
    println!("{:?}", old.deref());  // OK
}

// Guard drop 后，old 才真正"逻辑失效"
// 但内存还是要等两个 epoch 后才释放
```

---

## 7. 【实战代码】

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};
use crossbeam_utils::thread::scope;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::thread;
use std::time::Duration;

// ===== 1. 基础 EBR 操作演示 =====

fn demo_basic_ebr() {
    println!("===== 基础 EBR 操作 =====");

    #[derive(Debug)]
    struct Data {
        value: i32,
    }

    impl Drop for Data {
        fn drop(&mut self) {
            println!("  [Drop] Data {{ value: {} }} 被释放", self.value);
        }
    }

    let atomic: Atomic<Data> = Atomic::new(Data { value: 1 });

    // 第一次更新
    {
        let guard = epoch::pin();
        let old = atomic.swap(Owned::new(Data { value: 2 }), Ordering::AcqRel, &guard);
        println!("  交换：旧值 = {:?}", unsafe { old.deref() });
        unsafe { guard.defer_destroy(old); }
        println!("  defer_destroy 已调用，但内存还未释放");
    }

    // 强制推进 epoch（实际代码中不需要手动调用）
    for _ in 0..3 {
        let guard = epoch::pin();
        epoch::pin().flush();
        drop(guard);
    }

    println!("  几个 epoch 后，旧数据被释放\n");
}

// ===== 2. 无锁栈实现 =====

struct Node<T> {
    data: T,
    next: Atomic<Node<T>>,
}

struct LockFreeStack<T> {
    head: Atomic<Node<T>>,
    size: AtomicUsize,
}

impl<T> LockFreeStack<T> {
    fn new() -> Self {
        LockFreeStack {
            head: Atomic::null(),
            size: AtomicUsize::new(0),
        }
    }

    fn push(&self, data: T) {
        let mut node = Owned::new(Node {
            data,
            next: Atomic::null(),
        });

        let guard = epoch::pin();
        loop {
            let head = self.head.load(Ordering::Relaxed, &guard);
            node.next.store(head, Ordering::Relaxed);

            match self.head.compare_exchange(
                head,
                node,
                Ordering::Release,
                Ordering::Relaxed,
                &guard,
            ) {
                Ok(_) => {
                    self.size.fetch_add(1, Ordering::Relaxed);
                    return;
                }
                Err(e) => node = e.new,
            }
        }
    }

    fn pop(&self) -> Option<T> {
        let guard = epoch::pin();
        loop {
            let head = self.head.load(Ordering::Acquire, &guard);

            if head.is_null() {
                return None;
            }

            let head_ref = unsafe { head.deref() };
            let next = head_ref.next.load(Ordering::Relaxed, &guard);

            if self.head
                .compare_exchange(head, next, Ordering::Release, Ordering::Relaxed, &guard)
                .is_ok()
            {
                self.size.fetch_sub(1, Ordering::Relaxed);
                unsafe {
                    let data = std::ptr::read(&head_ref.data);
                    guard.defer_destroy(head);
                    return Some(data);
                }
            }
        }
    }

    fn len(&self) -> usize {
        self.size.load(Ordering::Relaxed)
    }
}

impl<T> Drop for LockFreeStack<T> {
    fn drop(&mut self) {
        while self.pop().is_some() {}
    }
}

fn demo_lock_free_stack() {
    println!("===== 无锁栈演示 =====");

    let stack = LockFreeStack::new();

    // 单线程测试
    stack.push(1);
    stack.push(2);
    stack.push(3);
    println!("  Push 1, 2, 3，栈大小: {}", stack.len());

    println!("  Pop: {:?}", stack.pop());
    println!("  Pop: {:?}", stack.pop());
    println!("  Pop: {:?}", stack.pop());
    println!("  Pop: {:?}", stack.pop());

    // 多线程测试
    println!("\n  多线程压力测试...");
    let stack = std::sync::Arc::new(LockFreeStack::new());
    let push_count = AtomicUsize::new(0);
    let pop_count = AtomicUsize::new(0);

    scope(|s| {
        // 4 个 push 线程
        for _ in 0..4 {
            let stack = stack.clone();
            let push_count = &push_count;
            s.spawn(move |_| {
                for i in 0..1000 {
                    stack.push(i);
                    push_count.fetch_add(1, Ordering::Relaxed);
                }
            });
        }

        // 4 个 pop 线程
        for _ in 0..4 {
            let stack = stack.clone();
            let pop_count = &pop_count;
            s.spawn(move |_| {
                for _ in 0..1000 {
                    if stack.pop().is_some() {
                        pop_count.fetch_add(1, Ordering::Relaxed);
                    }
                }
            });
        }
    })
    .unwrap();

    println!("  Push 总数: {}", push_count.load(Ordering::Relaxed));
    println!("  Pop 总数: {}", pop_count.load(Ordering::Relaxed));
    println!("  最终栈大小: {}\n", stack.len());
}

// ===== 3. Guard 生命周期演示 =====

fn demo_guard_lifetime() {
    println!("===== Guard 生命周期演示 =====");

    let atomic: Atomic<i32> = Atomic::new(42);

    // 演示：Shared 不能活过 Guard
    {
        let guard = epoch::pin();
        let shared = atomic.load(Ordering::Acquire, &guard);

        // 在 guard 作用域内，shared 有效
        println!("  Guard 内: shared = {:?}", unsafe { shared.deref() });

        // 编译错误示例（取消注释会编译失败）：
        // let escaped_shared = shared;  // 尝试让 shared 逃逸
    }
    // shared 在这里不能使用，因为 guard 已经 drop

    println!("  生命周期约束保证了安全\n");
}

// ===== 4. 自定义 Collector 演示 =====

fn demo_custom_collector() {
    println!("===== 自定义 Collector =====");

    use crossbeam_epoch::Collector;

    // 创建独立的 Collector
    let collector = Collector::new();
    let handle = collector.register();

    let atomic: Atomic<String> = Atomic::new(String::from("Hello"));

    // 使用自定义 Collector 的 Guard
    {
        let guard = handle.pin();
        let shared = atomic.load(Ordering::Acquire, &guard);
        println!("  自定义 Collector: {:?}", unsafe { shared.deref() });
    }

    println!("  不同 Collector 的 epoch 独立管理\n");
}

// ===== 5. 实际应用：并发计数器 =====

struct ConcurrentCounter {
    // 使用 Atomic 包装计数器节点
    value: Atomic<CounterNode>,
}

struct CounterNode {
    count: usize,
}

impl ConcurrentCounter {
    fn new() -> Self {
        ConcurrentCounter {
            value: Atomic::new(CounterNode { count: 0 }),
        }
    }

    fn increment(&self) -> usize {
        let guard = epoch::pin();
        loop {
            let current = self.value.load(Ordering::Acquire, &guard);
            let current_count = unsafe { current.deref() }.count;
            let new_count = current_count + 1;

            let new_node = Owned::new(CounterNode { count: new_count });

            match self.value.compare_exchange(
                current,
                new_node,
                Ordering::Release,
                Ordering::Relaxed,
                &guard,
            ) {
                Ok(_) => {
                    unsafe { guard.defer_destroy(current); }
                    return new_count;
                }
                Err(_) => continue,
            }
        }
    }

    fn get(&self) -> usize {
        let guard = epoch::pin();
        let current = self.value.load(Ordering::Acquire, &guard);
        unsafe { current.deref() }.count
    }
}

impl Drop for ConcurrentCounter {
    fn drop(&mut self) {
        let guard = epoch::pin();
        let current = self.value.load(Ordering::Acquire, &guard);
        if !current.is_null() {
            unsafe {
                drop(current.into_owned());
            }
        }
    }
}

fn demo_concurrent_counter() {
    println!("===== 并发计数器 =====");

    let counter = std::sync::Arc::new(ConcurrentCounter::new());

    scope(|s| {
        for i in 0..4 {
            let counter = counter.clone();
            s.spawn(move |_| {
                for _ in 0..100 {
                    let new_value = counter.increment();
                    if new_value % 100 == 0 {
                        println!("  线程 {} 递增到 {}", i, new_value);
                    }
                }
            });
        }
    })
    .unwrap();

    println!("  最终计数: {}\n", counter.get());
}

// ===== 6. Crossbeam 源码风格：带版本号的 CAS =====

/// 使用 tag 实现版本号，解决 ABA 问题
fn demo_tagged_pointer() {
    println!("===== Tagged Pointer (版本号) =====");

    let atomic: Atomic<i32> = Atomic::new(100);

    let guard = epoch::pin();

    // 加载时获取 tag
    let shared = atomic.load(Ordering::Acquire, &guard);
    println!("  初始: value={:?}, tag={}", unsafe { shared.deref() }, shared.tag());

    // 带 tag 的存储
    let new_value = Owned::new(200).with_tag(1);
    atomic.store(new_value, Ordering::Release);

    let shared = atomic.load(Ordering::Acquire, &guard);
    println!("  更新后: value={:?}, tag={}", unsafe { shared.deref() }, shared.tag());

    // 使用 tag 进行版本检查
    let expected_tag = 1;
    let current_tag = shared.tag();
    if current_tag == expected_tag {
        println!("  版本匹配，可以进行 CAS");
    }

    println!();
}

fn main() {
    println!("🚀 crossbeam-epoch 实战演示\n");

    demo_basic_ebr();
    demo_lock_free_stack();
    demo_guard_lifetime();
    demo_custom_collector();
    demo_concurrent_counter();
    demo_tagged_pointer();

    println!("✅ 所有演示完成！");
}
```

**运行输出示例：**

```
🚀 crossbeam-epoch 实战演示

===== 基础 EBR 操作 =====
  交换：旧值 = Data { value: 1 }
  defer_destroy 已调用，但内存还未释放
  [Drop] Data { value: 1 } 被释放
  几个 epoch 后，旧数据被释放

===== 无锁栈演示 =====
  Push 1, 2, 3，栈大小: 3
  Pop: Some(3)
  Pop: Some(2)
  Pop: Some(1)
  Pop: None

  多线程压力测试...
  Push 总数: 4000
  Pop 总数: 3847
  最终栈大小: 153

===== Guard 生命周期演示 =====
  Guard 内: shared = 42
  生命周期约束保证了安全

===== 自定义 Collector =====
  自定义 Collector: "Hello"
  不同 Collector 的 epoch 独立管理

===== 并发计数器 =====
  线程 0 递增到 100
  线程 2 递增到 200
  线程 1 递增到 300
  线程 3 递增到 400
  最终计数: 400

===== Tagged Pointer (版本号) =====
  初始: value=100, tag=0
  更新后: value=200, tag=1
  版本匹配，可以进行 CAS

✅ 所有演示完成！
```

---

## 8. 【面试必问】

### 问题："crossbeam-epoch 是如何保证内存安全的？"

**普通回答（❌ 不出彩）：**

"crossbeam-epoch 用 epoch 追踪时间，等所有线程都不访问时才释放内存。"

**出彩回答（✅ 推荐）：**

> **crossbeam-epoch 通过三层机制保证内存安全：**
>
> 1. **运行时机制：三 epoch 循环**
>    - 全局 epoch 在 0、1、2 之间循环
>    - 删除的数据标记当前 epoch，放入垃圾袋
>    - 只有经过两次 epoch 推进后才回收
>    - 保证：回收时没有线程持有旧数据引用
>
> 2. **类型系统机制：Shared<'g, T> 生命周期绑定**
>    - Shared 的生命周期 'g 绑定到 Guard
>    - 编译器保证 Shared 不能活过 Guard
>    - 防止悬垂指针在编译期被发现
>
> 3. **协调机制：Guard 的 pin/unpin**
>    - pin 时线程声明"正在访问共享数据"
>    - unpin 时线程声明"访问完毕"
>    - 只有所有线程都 unpin 后，epoch 才能推进
>
> **实际应用示例：**
> ```rust
> let guard = epoch::pin();  // pin
> let shared = atomic.load(Ordering::Acquire, &guard);
> // shared 的生命周期绑定到 guard
> unsafe { guard.defer_destroy(old); }  // 延迟销毁
> // guard drop 时 unpin
> ```
>
> **与其他方案对比：**
> - Hazard Pointer：每次访问都要注册，开销大
> - Reference Counting：原子操作开销大
> - EBR：批量回收，开销分摊

**为什么这个回答出彩？**

1. ✅ 三层机制（运行时/类型/协调）展示系统理解
2. ✅ 解释了为什么是"三"个 epoch
3. ✅ 关联 Rust 类型系统（生命周期）
4. ✅ 提供代码示例
5. ✅ 与其他方案对比，展示广度

---

## 9. 【化骨绵掌】

### 卡片1：EBR 的核心问题 🎯

**一句话：** 无锁数据结构中，何时可以安全释放被删除的节点？

**困境：**
- 线程 A 删除节点
- 线程 B 可能还在访问
- 释放 → Use-After-Free

**解决：** 延迟释放，等所有线程"前进"。

---

### 卡片2：三 epoch 的数字 3️⃣

**一句话：** 两个不够，三个刚好。

**原因：**
```
epoch 0: 删除
epoch 1: 推进（可能有线程还在 0）
epoch 2: 推进（没有线程在 0 了）
回到 epoch 0: 安全回收
```

**记忆：** "三步确认，两次推进"。

---

### 卡片3：Guard 的职责 🛡️

**一句话：** Guard = "我正在访问共享数据"的声明。

**操作：**
- 创建时：pin（声明开始访问）
- 销毁时：unpin（声明结束访问）

**原则：** 尽快释放，像 Mutex lock。

---

### 卡片4：三兄弟类型 👥

**一句话：** Atomic 存储，Owned 独占，Shared 借用。

| 类型 | 用途 | 类比 |
|------|------|------|
| Atomic<T> | 数据结构中的存储 | AtomicPtr |
| Owned<T> | 独占所有权 | Box<T> |
| Shared<'g, T> | 借用引用 | &'g T |

**转换：** Owned → store → Atomic → load → Shared

---

### 卡片5：Shared 的生命周期魔法 ✨

**一句话：** Shared<'g, T> 的 'g 绑定到 Guard，编译器保证安全。

**效果：**
```rust
let guard = epoch::pin();
let shared = atomic.load(..., &guard);
// shared 不能活过 guard！
```

**意义：** 把运行时问题转化为编译期检查。

---

### 卡片6：defer_destroy 的"defer" ⏰

**一句话：** 不是立即销毁，是延迟销毁。

**时机：**
- 调用时：放入当前 epoch 垃圾袋
- 两个 epoch 后：真正释放

**陷阱：** 调用后指针仍有效（在同一 Guard 内）。

---

### 卡片7：Collector 的角色 🎛️

**一句话：** 全局协调器，管理 epoch 和垃圾回收。

**职责：**
- 管理全局 epoch
- 维护三个垃圾袋
- 协调所有线程的 pin/unpin
- 触发垃圾回收

**默认：** 全局单例，也可自定义。

---

### 卡片8：pin/unpin 的实际实现 📍

**一句话：** pin 增加本地计数，unpin 减少并可能触发回收。

**简化代码：**
```rust
fn pin(&self) {
    self.pin_count += 1;
    if self.pin_count == 1 {
        self.epoch = global_epoch;  // 记录当前 epoch
    }
}

fn unpin(&self) {
    self.pin_count -= 1;
    if self.pin_count == 0 {
        try_advance_epoch();  // 可能推进
    }
}
```

---

### 卡片9：Tagged Pointer 🏷️

**一句话：** 指针低位存版本号，解决 ABA 问题。

**原理：**
- 指针通常对齐（低 2-3 位为 0）
- 用低位存 tag（版本号）
- CAS 时同时检查指针和 tag

**API：** `Owned::new(v).with_tag(1)`

---

### 卡片10：EBR vs 其他方案 📊

**一句话：** EBR 是高性能无锁的最佳选择。

| 方案 | 优点 | 缺点 |
|------|------|------|
| EBR | 低开销、批量回收 | 延迟回收 |
| Hazard Pointer | 即时回收 | 每次访问有开销 |
| Reference Counting | 自动管理 | 原子操作开销大 |
| GC | 全自动 | STW、不确定延迟 |

**Crossbeam 选择 EBR 的原因：** 高并发下性能最佳。

---

## 10. 【一句话总结】

**crossbeam-epoch 是基于时代的内存回收实现，通过三 epoch 循环延迟释放、Shared<'g, T> 生命周期绑定、Guard 的 pin/unpin 协调三层机制，在无锁数据结构中保证内存安全，是 Crossbeam 高性能并发的核心基础。**

---

## 📚 学习检查清单

- [ ] 理解 EBR 的核心问题和解决思路
- [ ] 能解释三 epoch 循环的原因
- [ ] 理解 Atomic/Owned/Shared 三种类型的用途
- [ ] 掌握 Guard 的生命周期语义
- [ ] 能正确使用 defer_destroy
- [ ] 能实现简单的无锁数据结构

## 🔗 下一步学习

→ [03_crossbeam-deque.md](./03_crossbeam-deque.md)

---

**版本：** v1.0
**最后更新：** 2025-01
**知识点编号：** Layer6-02
