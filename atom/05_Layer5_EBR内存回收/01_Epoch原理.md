# Epoch 原理

> Crossbeam 源码学习 · Layer 5 · EBR 内存回收

---

## 1. 【30字核心】

**Epoch (时代) 是 EBR 的核心抽象，通过追踪全局逻辑时钟和线程本地状态，确定何时可以安全回收被删除的内存，是 crossbeam-epoch 实现无锁内存安全的基石。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### Epoch 的第一性原理 🎯

#### 1. 最基础的定义

**Epoch = 全局逻辑时钟，用于追踪"哪些线程可能正在访问哪些数据"**

```
Epoch 是一个单调递增的计数器（通常只有 3 个值循环使用：0, 1, 2）
每个线程在访问共享数据时，会"注册"自己当前所在的 epoch
被删除的数据会标记为"在某个 epoch 删除"
当所有线程都离开了某个 epoch，该 epoch 的垃圾就可以安全回收
```

仅此而已！Epoch 的本质就是一个**协调机制**，让删除操作知道何时真正释放内存。

#### 2. 为什么需要 Epoch？

**核心问题：无锁数据结构中，删除节点后何时可以安全释放内存？**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     无锁删除的困境                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   时刻 T1: 线程 A 读取节点 X 的指针                                      │
│            ptr = head.load();  // ptr 指向节点 X                        │
│                                                                         │
│   时刻 T2: 线程 B 删除节点 X                                            │
│            head.compare_exchange(X, X.next);                            │
│            free(X);  // ❌ 危险！线程 A 还持有 ptr                       │
│                                                                         │
│   时刻 T3: 线程 A 访问节点 X                                            │
│            data = (*ptr).value;  // 💥 Use-After-Free!                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**传统解决方案的问题：**

| 方案 | 问题 |
|------|------|
| 互斥锁 | 违背"无锁"的初衷，性能差 |
| 引用计数 | 每次访问都要原子操作，开销大 |
| 不释放 | 内存泄漏 |

**Epoch 的解决方案：**

```
不是立即释放，而是延迟到"安全时机"再释放
"安全时机" = 所有可能访问该数据的线程都已经"前进"过了
```

#### 3. Epoch 的三层价值

##### 价值1：解决 Use-After-Free

**通过延迟释放，确保没有线程在访问时释放内存。**

```rust
// 删除节点时，不立即释放
let old = atomic.swap(new_node, Ordering::AcqRel, &guard);
unsafe {
    // 而是延迟到安全时机
    guard.defer_destroy(old);
}
// 当所有线程都"前进"过了，old 才会被真正释放
```

##### 价值2：批量回收，降低开销

**垃圾被收集到"垃圾袋"中，统一回收，摊薄单次回收成本。**

```
单次回收 vs 批量回收：
┌─────────────────────────────────────────────────────────────────────────┐
│  单次回收（引用计数）:                                                   │
│  删除1 → free() → 删除2 → free() → 删除3 → free()                       │
│  每次删除都有内存分配器开销                                              │
│                                                                         │
│  批量回收（EBR）:                                                        │
│  删除1 → 入袋 → 删除2 → 入袋 → 删除3 → 入袋 → ... → 统一 free()         │
│  内存分配器调用次数大大减少                                              │
└─────────────────────────────────────────────────────────────────────────┘
```

##### 价值3：无额外原子操作开销

**访问数据时不需要额外的原子操作（不像引用计数）。**

```rust
// 引用计数：每次访问都要增减计数（原子操作）
let rc = Arc::clone(&data);  // 原子 fetch_add
// 使用 data
drop(rc);  // 原子 fetch_sub

// EBR：只需要 pin 一次
let guard = epoch::pin();  // 一次原子操作
let data = atomic.load(Ordering::Acquire, &guard);
// 可以多次访问 data，无额外开销
// guard drop 时一次原子操作
```

#### 4. 从第一性原理推导三 Epoch 设计

**推理链：**

```
1. 问题：何时可以安全释放被删除的数据？
   ↓
2. 答案：当没有线程可能访问它时
   ↓
3. 如何判断？追踪每个线程是否可能持有旧数据的引用
   ↓
4. 方法：使用 epoch（时代）划分时间
   ↓
5. 规则：线程在 epoch N 开始访问，只可能持有 epoch N 或之前的数据引用
   ↓
6. 推论：当所有线程都进入了 epoch N+1，epoch N-1 的数据就安全了
   ↓
7. 问题：如果用 2 个 epoch？
   │
   │  epoch 0: 线程 A 开始访问（pin）
   │  epoch 0: 删除数据 X，放入 epoch 0 垃圾袋
   │  epoch 0→1: 全局 epoch 推进
   │  epoch 1: 线程 A 还在访问！还持有 epoch 0 的引用
   │  epoch 1: 尝试回收 epoch 0 垃圾 → 💥 危险！
   │
   ↓
8. 解决：需要 3 个 epoch
   │
   │  epoch 0: 线程 A 开始访问（pin）
   │  epoch 0: 删除数据 X，放入 epoch 0 垃圾袋
   │  epoch 0→1: 全局 epoch 推进
   │  epoch 1: 线程 A 还在访问（仍标记为 epoch 0）
   │  epoch 1: 线程 B 开始访问（标记为 epoch 1）
   │  epoch 1→2: 全局 epoch 推进（此时线程 A 必须已经离开或更新到 epoch 1+）
   │  epoch 2: 回收 epoch 0 垃圾 → ✅ 安全！
   │
   ↓
9. 结论：三 epoch 设计保证在任意时刻：
   - 当前 epoch 的线程可能持有当前或上一个 epoch 的引用
   - 两个 epoch 前的垃圾可以安全回收
```

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     三 Epoch 设计原理                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   为什么是 3 个而不是 2 个？                                             │
│                                                                         │
│   假设只有 2 个 epoch (0 和 1):                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  epoch 0: 线程 A pin                                            │   │
│   │  epoch 0: 删除节点 X                                            │   │
│   │  epoch 0→1: 推进（线程 A 可能还没更新本地 epoch）               │   │
│   │  epoch 1: 回收 epoch 0 垃圾？                                   │   │
│   │           ❌ 不行！线程 A 可能还在访问 X                         │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   使用 3 个 epoch (0, 1, 2):                                             │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  epoch 0: 线程 A pin，删除节点 X                                │   │
│   │  epoch 0→1: 推进                                                │   │
│   │  epoch 1: 线程 A 必须已更新到 epoch 1（否则阻止推进）           │   │
│   │  epoch 1→2: 推进                                                │   │
│   │  epoch 2: 回收 epoch 0 垃圾                                     │   │
│   │           ✅ 安全！线程 A 至少在 epoch 1，不会访问 epoch 0 数据  │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 5. 一句话总结第一性原理

**Epoch 是 EBR 的时间基准，通过追踪全局逻辑时钟和线程状态，让删除操作知道何时可以安全释放内存，三 epoch 设计确保即使在并发推进时也不会过早回收。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：全局 Epoch (Global Epoch) 🌍

**全局 Epoch 是整个系统共享的逻辑时钟，所有线程都能看到。**

```rust
// crossbeam-epoch 内部实现（简化）
pub struct Global {
    /// 全局 epoch 值，只有 0, 1, 2 三个值循环
    epoch: AtomicUsize,

    /// 三个垃圾袋，对应三个 epoch
    garbage: [Garbage; 3],
}

impl Global {
    /// 尝试推进全局 epoch
    fn try_advance(&self) -> bool {
        let current = self.epoch.load(Ordering::Relaxed);
        let new = (current + 1) % 3;

        // 只有当所有活跃线程都已经"跟上"当前 epoch 时才能推进
        if self.all_threads_caught_up(current) {
            self.epoch.store(new, Ordering::Release);
            true
        } else {
            false
        }
    }
}
```

**全局 Epoch 的状态转换：**

```
        ┌───────┐
        │       │
        ▼       │
    ┌───────┐   │
    │ Epoch │   │
    │   0   │───┤
    └───┬───┘   │
        │       │
        ▼       │
    ┌───────┐   │
    │ Epoch │   │
    │   1   │───┤
    └───┬───┘   │
        │       │
        ▼       │
    ┌───────┐   │
    │ Epoch │   │
    │   2   │───┘
    └───────┘

    循环: 0 → 1 → 2 → 0 → 1 → 2 → ...
```

**在 Crossbeam 源码中的位置：** `crossbeam-epoch/src/internal.rs`

---

### 核心概念2：本地 Epoch (Local Epoch) 📍

**每个线程都有自己的本地状态，记录该线程当前所在的 epoch。**

```rust
// crossbeam-epoch 内部实现（简化）
pub struct Local {
    /// 本线程的 epoch 状态
    /// 低 2 位: epoch 值 (0, 1, 2)
    /// 第 3 位: 是否处于 pin 状态
    epoch: AtomicUsize,

    /// 本线程的垃圾袋（defer 的对象先放这里）
    bag: Bag,

    /// 指向全局状态
    global: *const Global,
}

impl Local {
    /// pin 操作：进入临界区
    fn pin(&self) -> Guard {
        let global_epoch = self.global().epoch.load(Ordering::Relaxed);

        // 更新本地 epoch 并标记为 pinned
        self.epoch.store(global_epoch | PINNED_BIT, Ordering::Release);

        Guard { local: self }
    }

    /// unpin 操作：离开临界区
    fn unpin(&self) {
        // 清除 pinned 标记
        self.epoch.fetch_and(!PINNED_BIT, Ordering::Release);
    }
}
```

**本地 Epoch 的状态：**

| 状态 | 含义 | epoch 值 |
|------|------|----------|
| Unpinned | 线程不在临界区，不访问共享数据 | 任意 |
| Pinned at epoch N | 线程在临界区，可能持有 epoch N 的引用 | N + PINNED_BIT |

**在 Crossbeam 源码中的位置：** `crossbeam-epoch/src/internal.rs`

---

### 核心概念3：Epoch 推进机制 🔄

**全局 Epoch 只有在所有 pinned 线程都"跟上"时才能推进。**

```rust
// 推进条件检查（简化）
fn can_advance(global_epoch: usize, locals: &[Local]) -> bool {
    for local in locals {
        let local_epoch = local.epoch.load(Ordering::Acquire);

        // 如果线程是 pinned 的
        if local_epoch & PINNED_BIT != 0 {
            let thread_epoch = local_epoch & EPOCH_MASK;

            // 检查该线程是否已经"跟上"当前 epoch
            // 即本地 epoch == 全局 epoch
            if thread_epoch != global_epoch {
                return false;  // 还有线程落后，不能推进
            }
        }
        // unpinned 的线程不阻止推进
    }
    true
}
```

**推进时机：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Epoch 推进流程                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   1. 某个线程调用 pin() 时，可能触发推进尝试                            │
│                                                                         │
│   2. 检查所有 pinned 线程的本地 epoch                                    │
│      ┌─────────────────────────────────────────────────────────────┐    │
│      │  Thread A: pinned @ epoch 1  ✓                              │    │
│      │  Thread B: pinned @ epoch 1  ✓                              │    │
│      │  Thread C: unpinned          ✓ (不阻止)                     │    │
│      │  Thread D: pinned @ epoch 0  ✗ (落后！)                     │    │
│      └─────────────────────────────────────────────────────────────┘    │
│      结果: 不能推进到 epoch 2                                            │
│                                                                         │
│   3. 当 Thread D 更新到 epoch 1 或 unpin 后，可以推进                   │
│                                                                         │
│   4. 推进后，旧 epoch 的垃圾可以被回收                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 扩展概念4：垃圾袋 (Garbage Bag) 🗑️

**每个 epoch 都有对应的垃圾袋，存放在该 epoch 被删除的对象。**

```rust
// 垃圾袋结构（简化）
pub struct Garbage {
    /// 待回收的对象列表
    deferred: Vec<Deferred>,
}

pub struct Deferred {
    /// 实际要执行的清理函数
    call: unsafe fn(*mut u8),
    /// 数据指针
    data: *mut u8,
}

// 三个垃圾袋对应三个 epoch
// 当 epoch 从 N 推进到 N+1 时，epoch (N+2)%3 的垃圾可以回收
//
// 例如:
// - 当前 epoch = 1
// - 推进到 epoch = 2
// - 此时可以回收 epoch 0 的垃圾（因为所有线程至少在 epoch 1）
```

**垃圾袋的生命周期：**

```
Epoch 0 垃圾袋:
  epoch=0 时收集垃圾
  epoch=1 时等待
  epoch=2 时被回收
  epoch=0 时重新收集...

Epoch 1 垃圾袋:
  epoch=1 时收集垃圾
  epoch=2 时等待
  epoch=0 时被回收
  epoch=1 时重新收集...

Epoch 2 垃圾袋:
  epoch=2 时收集垃圾
  epoch=0 时等待
  epoch=1 时被回收
  epoch=2 时重新收集...
```

---

### 扩展概念5：Pin/Unpin 操作 📌

**pin 是进入临界区，unpin 是离开临界区。**

```rust
use crossbeam_epoch as epoch;

fn demonstrate_pin_unpin() {
    // pin: 进入临界区
    // - 记录本线程当前 epoch
    // - 标记为 pinned 状态
    // - 返回 Guard
    let guard = epoch::pin();

    // 在 Guard 作用域内，可以安全访问共享数据
    // 因为 pinned 状态会阻止回收我们可能持有的引用

    // unpin: 离开临界区（Guard drop 时自动调用）
    // - 清除 pinned 标记
    // - 可能触发垃圾回收
    drop(guard);
}
```

**pin/unpin 的性能开销：**

```
pin() 操作:
1. 读取全局 epoch (原子 load)
2. 更新本地 epoch (原子 store)
3. 可能尝试推进 epoch
4. 可能触发垃圾回收

unpin() 操作:
1. 清除 pinned 标记 (原子 fetch_and)
2. 可能触发垃圾回收

开销来源:
- 原子操作本身有开销
- 可能触发的垃圾回收（遍历垃圾袋、调用析构函数）

优化:
- Crossbeam 使用线程本地缓存减少原子操作
- 批量回收摊薄单次开销
- repin 可以不完全 unpin（减少一次原子操作）
```

---

## 4. 【最小可用】

掌握以下内容，就能理解 crossbeam-epoch 的 Epoch 机制：

### 4.1 理解三 Epoch 循环

```
Epoch 只有三个值：0, 1, 2（循环使用）

为什么是 3 个？
- 当前 epoch N 的线程可能持有 epoch N 的引用
- 刚 pin 的线程可能持有 epoch N-1 的引用（pin 和 load 之间有窗口）
- 所以 epoch N-2 的数据才是安全的

垃圾回收规则:
- 在 epoch N 删除的数据，放入 epoch N 的垃圾袋
- 当 epoch 推进到 N+2 时，epoch N 的垃圾可以回收
```

### 4.2 理解 pin/unpin

```rust
use crossbeam_epoch as epoch;

// pin = "我要访问共享数据了"
let guard = epoch::pin();

// ... 在这个作用域内安全访问 ...
// Guard 保证：
// 1. 本线程被标记为 pinned
// 2. 我读取的数据在 Guard 存活期间不会被回收

// unpin = "我不再访问了"
drop(guard);  // 或者作用域结束自动 drop
```

### 4.3 理解 epoch 推进条件

```
Epoch 推进条件：所有 pinned 线程都已更新到当前 epoch

Thread A: pinned @ epoch 1
Thread B: pinned @ epoch 1
Thread C: unpinned
Thread D: pinned @ epoch 0  ← 阻止推进！

只有当 Thread D:
- unpin（离开临界区），或
- 重新 pin（更新到当前 epoch）
之后，全局 epoch 才能推进。
```

### 4.4 常见使用模式

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};
use std::sync::atomic::Ordering;

// 无锁栈的 pop 操作（简化）
fn pop<T>(head: &Atomic<Node<T>>) -> Option<T> {
    let guard = epoch::pin();  // 进入临界区

    loop {
        let head_shared = head.load(Ordering::Acquire, &guard);

        if head_shared.is_null() {
            return None;
        }

        let head_ref = unsafe { head_shared.deref() };
        let next = head_ref.next.load(Ordering::Relaxed, &guard);

        // CAS 尝试更新 head
        if head.compare_exchange(
            head_shared, next,
            Ordering::Release, Ordering::Relaxed, &guard
        ).is_ok() {
            // 成功！延迟销毁旧 head
            unsafe {
                guard.defer_destroy(head_shared);
            }

            // 返回数据
            return Some(unsafe { std::ptr::read(&head_ref.data) });
        }
        // CAS 失败，重试
    }

    // guard drop，自动 unpin
}
```

**这些知识足以：**
- 理解 crossbeam-epoch 的核心设计
- 阅读使用 epoch 的代码
- 理解为什么 EBR 是安全的

---

## 5. 【1个类比】

### 用前端开发理解 Epoch

#### 类比1：Epoch = React Concurrent Mode 的时间片 ⏱️

**相似性：** 都是通过"时间/版本"划分来管理资源的生命周期。

```javascript
// React Concurrent Mode: 时间片调度
// 每个时间片（类似 epoch）处理一部分工作
// 过时的工作可以被丢弃

function App() {
    const [data, setData] = useState(null);

    // startTransition 类似于 "pin"
    // React 知道这个更新可以被打断
    startTransition(() => {
        setData(expensiveComputation());
    });

    // 如果有更高优先级的更新
    // 旧的更新结果可以被"丢弃"（类似 epoch 推进后旧垃圾被回收）
}
```

```rust
// Crossbeam EBR: epoch 划分
// 每个 epoch 是一个"时间片"
// 旧 epoch 的垃圾可以被回收

fn access_shared_data(atomic: &Atomic<Data>) {
    // pin 类似于 startTransition
    // 标记 "我在这个 epoch 访问数据"
    let guard = epoch::pin();

    let data = atomic.load(Ordering::Acquire, &guard);

    // 当 epoch 推进后
    // 旧 epoch 的垃圾被回收（类似旧的 transition 被丢弃）
}
```

---

#### 类比2：pin/unpin = useEffect 的 mount/unmount 🔌

**相似性：** 都是"注册/注销"对资源的访问。

```javascript
// React useEffect: 注册/注销副作用
function DataViewer({ id }) {
    const [data, setData] = useState(null);

    useEffect(() => {
        // "mount" = 我要访问数据了（类似 pin）
        let cancelled = false;

        fetchData(id).then(result => {
            if (!cancelled) {
                setData(result);
            }
        });

        // "unmount" cleanup = 我不再需要了（类似 unpin）
        return () => {
            cancelled = true;
            // 标记为不再需要，资源可以被清理
        };
    }, [id]);

    return <div>{data}</div>;
}
```

```rust
// Crossbeam epoch: pin/unpin
fn data_viewer<T>(atomic: &Atomic<T>) {
    // "pin" = 我要访问数据了
    let guard = epoch::pin();

    let data = atomic.load(Ordering::Acquire, &guard);
    // 在 guard 作用域内，data 保证有效

    process(data);

    // "unpin" (guard drop) = 我不再需要了
    // 此时，如果我访问过的数据被标记为删除
    // 且 epoch 已推进，它就可以被回收了
}
```

---

#### 类比3：三 Epoch = 三级缓存/版本控制 📦

**相似性：** 都用多个"版本"来保证新旧数据的安全过渡。

```javascript
// 前端三级版本控制（类比）
class VersionedCache {
    constructor() {
        // 三个版本槽，循环使用
        this.versions = [null, null, null];
        this.currentVersion = 0;
    }

    // 写入新数据
    update(data) {
        // 写入当前版本
        this.versions[this.currentVersion] = data;
    }

    // 推进版本
    advance() {
        // 只有当没有人在读旧版本时才能推进
        if (this.canAdvance()) {
            const oldVersion = (this.currentVersion + 1) % 3;
            this.versions[oldVersion] = null;  // 清理两个版本前的数据
            this.currentVersion = (this.currentVersion + 1) % 3;
        }
    }

    // 读取时注册
    read(callback) {
        const version = this.currentVersion;
        this.readers[version]++;

        try {
            callback(this.versions[version]);
        } finally {
            this.readers[version]--;
        }
    }
}
```

```rust
// Crossbeam 三 epoch 机制
// epoch 0, 1, 2 循环使用
// 删除的数据放入当前 epoch 的垃圾袋
// 当 epoch 推进两次后，旧垃圾可以回收

// 例如：
// 当前 epoch = 0
// 删除数据 X → 放入 epoch 0 垃圾袋
// epoch 推进: 0 → 1
// epoch 推进: 1 → 2
// 此时 epoch 0 垃圾袋可以清理（包括数据 X）
```

---

#### 类比4：Epoch 推进 = 事件循环的微任务清空 🔄

**相似性：** 都是"等待所有当前工作完成后才进入下一阶段"。

```javascript
// JavaScript 事件循环
// 微任务必须全部完成后才能执行下一个宏任务

async function eventLoopAnalogy() {
    console.log('宏任务 1 开始');

    // 添加微任务（类似线程 pin）
    Promise.resolve().then(() => {
        console.log('微任务 1');
    });

    Promise.resolve().then(() => {
        console.log('微任务 2');
    });

    console.log('宏任务 1 结束');

    // 事件循环等待所有微任务完成（类似等待所有线程 unpin 或更新 epoch）
    // 然后才执行下一个宏任务（类似 epoch 推进）
}

// 输出:
// 宏任务 1 开始
// 宏任务 1 结束
// 微任务 1
// 微任务 2
// --- 微任务队列清空，可以进入下一个宏任务 ---
```

```rust
// Crossbeam epoch 推进
// 必须等所有 pinned 线程都更新到当前 epoch 后才能推进

// 类似事件循环:
// epoch 0 (宏任务 1): 线程 A, B pin (添加微任务)
// 等待: 线程 A, B 必须 unpin 或更新到 epoch 0 (清空微任务)
// epoch 1 (宏任务 2): 可以开始了
```

---

#### 类比5：垃圾袋 = requestIdleCallback 的任务队列 🗑️

**相似性：** 都是"先收集，稍后在合适时机统一处理"。

```javascript
// requestIdleCallback: 空闲时处理任务
const pendingTasks = [];

function deferTask(task) {
    // 不立即执行，先收集
    pendingTasks.push(task);
}

function processPendingTasks(deadline) {
    // 在空闲时统一处理
    while (pendingTasks.length > 0 && deadline.timeRemaining() > 0) {
        const task = pendingTasks.shift();
        task();
    }

    // 还有剩余任务，下次空闲继续
    if (pendingTasks.length > 0) {
        requestIdleCallback(processPendingTasks);
    }
}

// 使用
deferTask(() => console.log('清理任务 1'));
deferTask(() => console.log('清理任务 2'));
requestIdleCallback(processPendingTasks);
```

```rust
// Crossbeam 垃圾袋: 收集后统一回收
let guard = epoch::pin();

// defer_destroy: 不立即释放，先放入垃圾袋
unsafe {
    guard.defer_destroy(old_node);
}

// 在适当时机（epoch 推进后），统一回收
// 类似 requestIdleCallback，在"安全"的时候处理
```

---

### 类比总结表

| Epoch 概念 | 前端类比 | 核心相似点 |
|-----------|---------|-----------|
| Epoch（时代） | React Concurrent 时间片 | 用版本/时间划分管理资源 |
| pin/unpin | useEffect mount/cleanup | 注册/注销对资源的访问 |
| 三 Epoch | 三级版本控制 | 多版本保证安全过渡 |
| Epoch 推进 | 事件循环微任务清空 | 等待当前工作完成后推进 |
| 垃圾袋 | requestIdleCallback | 收集后统一处理 |

---

## 6. 【反直觉点】

### 误区1："EBR 就是垃圾回收 (GC)" ❌

**为什么错？**
- EBR 不是自动的，需要手动调用 `defer_destroy`
- EBR 不追踪引用，只追踪 epoch
- EBR 回收时机是确定的（epoch 推进），不是 GC 的"空闲时"或"内存不足时"
- EBR 不会暂停所有线程（No STW）

**为什么人们容易这样错？**

"延迟回收"听起来很像 GC 的"延迟释放"。但 EBR 是一种**协作式**的内存管理，程序员需要显式标记何时数据可以被回收。

**正确理解：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      EBR vs GC 对比                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  GC（垃圾回收）:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  - 自动追踪引用                                                  │   │
│  │  - 自动判断何时回收                                              │   │
│  │  - 可能 STW（Stop-The-World）                                   │   │
│  │  - 程序员不需要关心内存释放                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EBR（基于时代的回收）:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  - 不追踪引用，追踪 epoch                                        │   │
│  │  - 手动标记待回收对象（defer_destroy）                           │   │
│  │  - 无 STW，回收是增量的                                          │   │
│  │  - 程序员需要正确使用 pin/defer                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```rust
// EBR 需要手动标记
unsafe {
    guard.defer_destroy(old_node);  // 程序员必须调用
}

// GC 是自动的
// 程序员只需要 delete/remove，GC 自动回收
```

---

### 误区2："Epoch 越多越安全" ❌

**为什么错？**
- 3 个 epoch 已经足够保证安全
- 更多 epoch 只会延迟回收，浪费内存
- Epoch 数量是权衡：太少不安全，太多浪费空间

**为什么人们容易这样错？**

直觉上，"多保留几个版本"似乎更安全。但 3 个 epoch 的设计是经过严格证明的最小安全数量。

**正确理解：**

```
3 epoch 的安全证明:

设当前全局 epoch 为 N

1. 线程在 epoch N pin 时，可能持有 epoch N 或 N-1 的数据引用
   （因为 pin 操作和 load 操作之间有窗口）

2. 要回收 epoch X 的垃圾，必须保证没有线程持有 epoch X 的引用

3. 当 epoch 推进到 N+2 时:
   - 所有 pinned 线程至少在 epoch N+1
   - 它们最多持有 epoch N 的引用
   - epoch N-1 (即 epoch (N+2-3) % 3) 的引用不可能存在

4. 因此 3 个 epoch 足够，4 个及以上只是浪费空间

数学证明:
- 需要 2 个 epoch 缓冲：当前 + 上一个
- 所以总共需要 3 个：N, N-1, N-2（被回收的）
```

---

### 误区3："pin 操作没有开销" ❌

**为什么错？**
- pin 需要原子操作（读全局 epoch，写本地 epoch）
- pin 可能触发 epoch 推进尝试
- pin 可能触发垃圾回收
- 频繁 pin/unpin 会有可观的性能影响

**为什么人们容易这样错？**

相比互斥锁的阻塞等待，pin 确实很快。但"很快"不等于"没有开销"。

**正确理解：**

```
pin() 的开销分析:

1. 读取全局 epoch: 1 次原子 load (Relaxed)
2. 更新本地 epoch: 1 次原子 store (Release)
3. 检查是否需要推进: 可能遍历所有线程
4. 可能触发垃圾回收: 遍历垃圾袋 + 调用析构函数

最佳情况: 2 次原子操作 (~10-50 纳秒)
最坏情况: 触发 GC，可能微秒级

优化建议:
- 避免频繁 pin/unpin（在同一个 Guard 内完成多次操作）
- 使用 repin() 而不是 unpin + pin
- 批量操作减少 Guard 创建次数
```

```rust
// ❌ 不好：频繁 pin/unpin
for _ in 0..1000 {
    let guard = epoch::pin();  // 创建 Guard
    let data = atomic.load(Ordering::Acquire, &guard);
    process(data);
    // guard drop
}

// ✅ 好：复用 Guard
let guard = epoch::pin();
for _ in 0..1000 {
    let data = atomic.load(Ordering::Acquire, &guard);
    process(data);
}
```

---

## 7. 【实战代码】

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::thread;
use std::time::Duration;

fn main() {
    println!("🚀 Epoch 原理实战演示\n");

    demo_basic_epoch_concept();
    demo_epoch_lifecycle();
    demo_manual_epoch_simulation();
    demo_epoch_safety();

    println!("✅ 所有演示完成！");
}

// ===== 1. 基本 Epoch 概念演示 =====
fn demo_basic_epoch_concept() {
    println!("===== 1. 基本 Epoch 概念 =====");

    // 模拟三 epoch 系统
    struct EpochSystem {
        global_epoch: AtomicUsize,
        garbage_bags: [Vec<String>; 3],
    }

    let mut system = EpochSystem {
        global_epoch: AtomicUsize::new(0),
        garbage_bags: [vec![], vec![], vec![]],
    };

    println!("初始 epoch: {}", system.global_epoch.load(Ordering::Relaxed));

    // 在 epoch 0 添加垃圾
    system.garbage_bags[0].push("数据A (epoch 0 删除)".to_string());
    println!("在 epoch 0 删除数据A");

    // 推进到 epoch 1
    system.global_epoch.store(1, Ordering::Release);
    println!("推进到 epoch 1");

    // 在 epoch 1 添加垃圾
    system.garbage_bags[1].push("数据B (epoch 1 删除)".to_string());
    println!("在 epoch 1 删除数据B");

    // 推进到 epoch 2
    system.global_epoch.store(2, Ordering::Release);
    println!("推进到 epoch 2");

    // 现在 epoch 0 的垃圾可以安全回收
    println!("回收 epoch 0 垃圾: {:?}", system.garbage_bags[0]);
    system.garbage_bags[0].clear();

    println!("当前 epoch: {}", system.global_epoch.load(Ordering::Relaxed));
    println!();
}

// ===== 2. Epoch 生命周期演示 =====
fn demo_epoch_lifecycle() {
    println!("===== 2. Epoch 生命周期 =====");

    // 模拟 Local 状态
    const PINNED_BIT: usize = 0b100;
    const EPOCH_MASK: usize = 0b011;

    struct LocalState {
        epoch: AtomicUsize,
        name: String,
    }

    impl LocalState {
        fn new(name: &str) -> Self {
            LocalState {
                epoch: AtomicUsize::new(0),
                name: name.to_string(),
            }
        }

        fn pin(&self, global_epoch: usize) {
            let new_state = global_epoch | PINNED_BIT;
            self.epoch.store(new_state, Ordering::Release);
            println!("{}: pin @ epoch {} (state: {:03b})",
                     self.name, global_epoch, new_state);
        }

        fn unpin(&self) {
            let old_state = self.epoch.load(Ordering::Relaxed);
            let new_state = old_state & !PINNED_BIT;
            self.epoch.store(new_state, Ordering::Release);
            println!("{}: unpin (state: {:03b})", self.name, new_state);
        }

        fn is_pinned(&self) -> bool {
            self.epoch.load(Ordering::Acquire) & PINNED_BIT != 0
        }

        fn current_epoch(&self) -> usize {
            self.epoch.load(Ordering::Acquire) & EPOCH_MASK
        }
    }

    let local = LocalState::new("Thread-1");

    // 演示 pin/unpin 生命周期
    println!("初始状态: pinned={}, epoch={}",
             local.is_pinned(), local.current_epoch());

    local.pin(0);
    println!("pin 后: pinned={}, epoch={}",
             local.is_pinned(), local.current_epoch());

    local.pin(1);  // 更新到新 epoch
    println!("更新后: pinned={}, epoch={}",
             local.is_pinned(), local.current_epoch());

    local.unpin();
    println!("unpin 后: pinned={}, epoch={}",
             local.is_pinned(), local.current_epoch());

    println!();
}

// ===== 3. 手动模拟 Epoch 推进 =====
fn demo_manual_epoch_simulation() {
    println!("===== 3. 手动模拟 Epoch 推进 =====");

    const PINNED_BIT: usize = 0b100;
    const EPOCH_MASK: usize = 0b011;

    struct EpochManager {
        global_epoch: AtomicUsize,
        thread_epochs: Vec<AtomicUsize>,
        garbage: [Vec<usize>; 3],
    }

    impl EpochManager {
        fn new(thread_count: usize) -> Self {
            EpochManager {
                global_epoch: AtomicUsize::new(0),
                thread_epochs: (0..thread_count)
                    .map(|_| AtomicUsize::new(0))
                    .collect(),
                garbage: [vec![], vec![], vec![]],
            }
        }

        fn pin(&self, thread_id: usize) {
            let global = self.global_epoch.load(Ordering::Acquire);
            self.thread_epochs[thread_id].store(global | PINNED_BIT, Ordering::Release);
        }

        fn unpin(&self, thread_id: usize) {
            let old = self.thread_epochs[thread_id].load(Ordering::Relaxed);
            self.thread_epochs[thread_id].store(old & !PINNED_BIT, Ordering::Release);
        }

        fn try_advance(&self) -> bool {
            let current = self.global_epoch.load(Ordering::Relaxed);

            // 检查所有 pinned 线程是否都跟上了
            for thread_epoch in &self.thread_epochs {
                let state = thread_epoch.load(Ordering::Acquire);
                if state & PINNED_BIT != 0 {
                    let epoch = state & EPOCH_MASK;
                    if epoch != current {
                        println!("  推进失败: 有线程还在 epoch {}", epoch);
                        return false;
                    }
                }
            }

            let new_epoch = (current + 1) % 3;
            self.global_epoch.store(new_epoch, Ordering::Release);
            println!("  推进成功: {} → {}", current, new_epoch);
            true
        }

        fn add_garbage(&mut self, data: usize) {
            let epoch = self.global_epoch.load(Ordering::Relaxed);
            self.garbage[epoch].push(data);
            println!("  垃圾 {} 放入 epoch {} 垃圾袋", data, epoch);
        }

        fn collect_garbage(&mut self) {
            let current = self.global_epoch.load(Ordering::Relaxed);
            let collectible = (current + 1) % 3;  // 两个 epoch 前

            if !self.garbage[collectible].is_empty() {
                println!("  回收 epoch {} 垃圾: {:?}", collectible, self.garbage[collectible]);
                self.garbage[collectible].clear();
            }
        }
    }

    let mut manager = EpochManager::new(3);

    println!("场景: 3 个线程，演示 epoch 推进");
    println!("初始 epoch: {}", manager.global_epoch.load(Ordering::Relaxed));

    // 线程 0 和 1 pin
    manager.pin(0);
    manager.pin(1);
    println!("线程 0, 1 pin @ epoch 0");

    // 添加垃圾
    manager.add_garbage(100);

    // 尝试推进 - 应该成功（所有 pinned 线程都在 epoch 0）
    println!("尝试推进:");
    manager.try_advance();

    // 线程 0 还在 epoch 0，重新 pin 更新到 epoch 1
    manager.pin(0);
    manager.pin(1);
    println!("线程 0, 1 更新到 epoch 1");

    // 再推进
    println!("尝试推进:");
    manager.try_advance();

    // 现在可以回收 epoch 0 的垃圾
    manager.collect_garbage();

    println!();
}

// ===== 4. 演示 Epoch 安全性 =====
fn demo_epoch_safety() {
    println!("===== 4. Epoch 安全性演示 =====");

    // 使用实际的 crossbeam-epoch（如果可用）
    // 这里用模拟来展示概念

    #[derive(Debug)]
    struct Node {
        value: i32,
        deleted: bool,
    }

    let nodes: Arc<Vec<Node>> = Arc::new(vec![
        Node { value: 1, deleted: false },
        Node { value: 2, deleted: false },
        Node { value: 3, deleted: false },
    ]);

    let epoch = Arc::new(AtomicUsize::new(0));
    let deleted_in_epoch: Arc<Vec<AtomicUsize>> = Arc::new(vec![
        AtomicUsize::new(usize::MAX),
        AtomicUsize::new(usize::MAX),
        AtomicUsize::new(usize::MAX),
    ]);

    println!("场景: 演示删除时机与访问安全");

    // 线程 1: 读取数据
    let nodes_clone = Arc::clone(&nodes);
    let epoch_clone = Arc::clone(&epoch);
    let reader = thread::spawn(move || {
        // pin at epoch 0
        let my_epoch = epoch_clone.load(Ordering::Acquire);
        println!("Reader: pin @ epoch {}", my_epoch);

        // 模拟长时间访问
        thread::sleep(Duration::from_millis(100));

        // 读取节点
        for node in nodes_clone.iter() {
            if !node.deleted {
                println!("Reader: 读取 value = {}", node.value);
            }
        }

        println!("Reader: unpin");
    });

    // 线程 2: 删除数据
    let deleted_clone = Arc::clone(&deleted_in_epoch);
    let epoch_clone2 = Arc::clone(&epoch);
    let deleter = thread::spawn(move || {
        thread::sleep(Duration::from_millis(50));

        let current_epoch = epoch_clone2.load(Ordering::Acquire);
        println!("Deleter: 在 epoch {} 删除节点 0", current_epoch);

        // 标记删除（实际代码会用 defer_destroy）
        deleted_clone[0].store(current_epoch, Ordering::Release);

        // 注意：不能立即释放！Reader 可能还在访问
        println!("Deleter: 节点 0 标记为待回收");
    });

    reader.join().unwrap();
    deleter.join().unwrap();

    // 模拟两次 epoch 推进后回收
    epoch.store(1, Ordering::Release);
    epoch.store(2, Ordering::Release);
    println!("Epoch 推进到 2，现在可以安全回收 epoch 0 的垃圾");

    println!();
}
```

**运行输出示例：**

```
🚀 Epoch 原理实战演示

===== 1. 基本 Epoch 概念 =====
初始 epoch: 0
在 epoch 0 删除数据A
推进到 epoch 1
在 epoch 1 删除数据B
推进到 epoch 2
回收 epoch 0 垃圾: ["数据A (epoch 0 删除)"]
当前 epoch: 2

===== 2. Epoch 生命周期 =====
初始状态: pinned=false, epoch=0
Thread-1: pin @ epoch 0 (state: 100)
pin 后: pinned=true, epoch=0
Thread-1: pin @ epoch 1 (state: 101)
更新后: pinned=true, epoch=1
Thread-1: unpin (state: 001)
unpin 后: pinned=false, epoch=1

===== 3. 手动模拟 Epoch 推进 =====
场景: 3 个线程，演示 epoch 推进
初始 epoch: 0
线程 0, 1 pin @ epoch 0
  垃圾 100 放入 epoch 0 垃圾袋
尝试推进:
  推进成功: 0 → 1
线程 0, 1 更新到 epoch 1
尝试推进:
  推进成功: 1 → 2
  回收 epoch 0 垃圾: [100]

===== 4. Epoch 安全性演示 =====
场景: 演示删除时机与访问安全
Reader: pin @ epoch 0
Deleter: 在 epoch 0 删除节点 0
Deleter: 节点 0 标记为待回收
Reader: 读取 value = 1
Reader: 读取 value = 2
Reader: 读取 value = 3
Reader: unpin
Epoch 推进到 2，现在可以安全回收 epoch 0 的垃圾

✅ 所有演示完成！
```

---

## 8. 【面试必问】

### 问题："为什么 EBR 使用 3 个 epoch 而不是 2 个？"

**普通回答（❌ 不出彩）：**

"3 个 epoch 比 2 个更安全，可以保证数据不会被过早回收。"

**出彩回答（✅ 推荐）：**

> **3 个 epoch 是经过严格证明的最小安全数量，理由如下：**
>
> **1. 问题场景：**
>
> 假设只有 2 个 epoch (0 和 1):
> ```
> 时刻 T1: 全局 epoch = 0
>          线程 A pin (记录 epoch = 0)
>
> 时刻 T2: 线程 B 删除节点 X，放入 epoch 0 垃圾袋
>
> 时刻 T3: 全局 epoch 推进到 1
>          （此时线程 A 可能还没有更新本地 epoch）
>
> 时刻 T4: 尝试回收 epoch 0 垃圾
>          💥 危险！线程 A 可能还持有节点 X 的引用
> ```
>
> **2. 3 个 epoch 的解决方案：**
>
> ```
> 时刻 T1: 全局 epoch = 0
>          线程 A pin (记录 epoch = 0)
>
> 时刻 T2: 线程 B 删除节点 X，放入 epoch 0 垃圾袋
>
> 时刻 T3: 全局 epoch 推进到 1
>          （要求所有 pinned 线程已更新到 epoch 0）
>          线程 A 必须已经更新到 epoch 0 或 unpin
>
> 时刻 T4: 全局 epoch 推进到 2
>          （要求所有 pinned 线程已更新到 epoch 1）
>
> 时刻 T5: 回收 epoch 0 垃圾
>          ✅ 安全！所有线程至少在 epoch 1，不可能持有 epoch 0 的引用
> ```
>
> **3. 核心洞察：**
>
> - 线程 pin 时可能持有**当前 epoch 或上一个 epoch** 的数据引用
> - 因为 pin 操作（更新本地 epoch）和 load 操作（获取数据指针）之间有时间窗口
> - 所以需要等待**两次** epoch 推进，才能确保没有线程持有特定 epoch 的引用
> - 两次推进 = 需要 3 个 epoch 值循环
>
> **4. 在 Crossbeam 中的实现：**
>
> ```rust
> // crossbeam-epoch 使用 2 位存储 epoch (0, 1, 2)
> // 第 3 位表示 pinned 状态
> //
> // 垃圾回收条件:
> // - 当前 epoch = N
> // - 可以回收 epoch (N + 1) % 3 的垃圾
> // - 即两个 epoch 前的垃圾
> ```

**为什么这个回答出彩？**

1. ✅ 用具体时序说明 2 个 epoch 的问题
2. ✅ 解释了"时间窗口"这个关键概念
3. ✅ 给出了数学推导（需要 2 个缓冲）
4. ✅ 联系了 Crossbeam 的实际实现

---

## 9. 【化骨绵掌】

### 卡片1：什么是 Epoch 🎯

**一句话：** Epoch = 全局逻辑时钟，用于判断何时可以安全回收内存。

**核心：** 追踪"哪些线程可能正在访问哪些数据"。

```
Epoch 是一个计数器: 0 → 1 → 2 → 0 → ...
删除的数据标记为"在 epoch N 删除"
当所有线程都离开 epoch N，垃圾就可以回收
```

---

### 卡片2：为什么需要 Epoch 📐

**一句话：** 解决无锁数据结构的 Use-After-Free 问题。

**问题：**
```
线程 A: 读取指针 ptr = &节点X
线程 B: 删除节点 X，free(X)
线程 A: 访问 *ptr → 💥 崩溃！
```

**解决：** 延迟释放，等线程 A 离开后再回收。

---

### 卡片3：三 Epoch 设计 🔢

**一句话：** 3 个 epoch 是保证安全的最小数量。

**原因：**
- 线程可能持有当前或上一个 epoch 的引用
- 需要两次推进才能安全回收
- 两次推进 = 3 个值循环

```
epoch 0 删除 → epoch 1 等待 → epoch 2 回收
```

---

### 卡片4：pin 操作 📌

**一句话：** pin = "我正在访问共享数据"。

```rust
let guard = epoch::pin();
// 现在标记为 pinned
// guard 存活期间，我访问的数据不会被回收
```

**作用：**
- 记录本线程当前 epoch
- 阻止过早回收

---

### 卡片5：unpin 操作 📤

**一句话：** unpin = "我不再访问了"。

```rust
drop(guard);  // 自动 unpin
// 清除 pinned 标记
// 不再阻止 epoch 推进
```

**注意：** unpin 后不能再访问之前 load 的数据。

---

### 卡片6：全局 vs 本地 Epoch 🌍📍

**一句话：** 全局是系统时钟，本地是线程快照。

| 类型 | 含义 | 谁维护 |
|------|------|-------|
| 全局 | 当前系统 epoch | 协调器 |
| 本地 | 线程上次 pin 的 epoch | 各线程 |

**推进条件：** 所有 pinned 线程的本地 epoch == 全局 epoch。

---

### 卡片7：垃圾袋 🗑️

**一句话：** 每个 epoch 都有一个垃圾袋，存放待回收对象。

```
epoch 0 垃圾袋: [节点A, 节点B]
epoch 1 垃圾袋: [节点C]
epoch 2 垃圾袋: []

当 epoch = 2 时，回收 epoch 0 垃圾袋
```

**优点：** 批量回收，摊薄开销。

---

### 卡片8：Epoch 推进时机 ⏰

**一句话：** 只有所有 pinned 线程都"跟上"时才推进。

```
Thread A: pinned @ epoch 1 ✓
Thread B: pinned @ epoch 1 ✓
Thread C: unpinned         ✓
Thread D: pinned @ epoch 0 ✗ 阻止推进！
```

**解决：** Thread D 必须 unpin 或更新到 epoch 1。

---

### 卡片9：pin 的性能开销 ⚡

**一句话：** pin 有开销，避免频繁创建 Guard。

**开销：**
- 2 次原子操作（读全局，写本地）
- 可能触发 GC
- 每次 ~10-100 纳秒

**优化：**
```rust
// ❌ 频繁 pin
for _ in 0..1000 {
    let guard = epoch::pin();
}

// ✅ 复用 Guard
let guard = epoch::pin();
for _ in 0..1000 {
    // 使用同一个 guard
}
```

---

### 卡片10：在 Crossbeam 中的应用 🔧

**一句话：** crossbeam-epoch 是 EBR 的工业级实现。

```rust
use crossbeam_epoch::{self as epoch, Atomic, Shared};

let guard = epoch::pin();  // 进入临界区
let shared = atomic.load(Ordering::Acquire, &guard);

// 删除时延迟销毁
unsafe { guard.defer_destroy(old); }

// guard drop 时自动 unpin
```

**核心模块：** `atomic.rs`, `guard.rs`, `collector.rs`

---

## 10. 【一句话总结】

**Epoch 是 EBR (Epoch-Based Reclamation) 的核心时间基准，通过三个循环使用的全局逻辑时钟和线程本地状态追踪，确保在无锁数据结构中被删除的内存只有在没有任何线程可能访问时才被回收，是 crossbeam-epoch 实现高性能内存安全的基石。**

---

## 📚 学习检查清单

- [ ] 能解释 Epoch 的基本概念和作用
- [ ] 理解为什么需要 3 个 epoch 而不是 2 个
- [ ] 知道 pin/unpin 的语义和开销
- [ ] 理解全局 epoch 和本地 epoch 的关系
- [ ] 能解释 epoch 推进的条件
- [ ] 理解垃圾袋的工作原理
- [ ] 能在 Crossbeam 源码中识别 epoch 相关代码

## 🔗 下一步学习

→ [02_Guard与Shared.md](./02_Guard与Shared.md)

---

**版本：** v1.0
**最后更新：** 2025-01
**知识点编号：** Layer5-01
