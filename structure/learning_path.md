# Crossbeam 源码学习路线图

## 1. 前置知识检查清单

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        前置知识自检表                                    │
├──────────────────┬──────────────────────────────────────┬───────────────┤
│ 知识领域          │ 核心检查点                            │ 你的水平 (1-5)│
├──────────────────┼──────────────────────────────────────┼───────────────┤
│ Rust 基础        │ 所有权/生命周期/trait 完全理解         │ [ ]           │
│ Unsafe Rust      │ 能安全使用原始指针，理解 unsafe 约束   │ [ ]           │
│ 计算机体系结构    │ 理解 CPU 缓存、缓存一致性协议          │ [ ]           │
│ 并发编程基础      │ 理解线程、锁、死锁、竞态条件           │ [ ]           │
│ 原子操作         │ 理解内存序(Memory Ordering)           │ [ ]           │
│ 无锁编程         │ 理解 CAS、ABA 问题                    │ [ ]           │
│ 内存回收理论      │ 了解 GC 基本原理、引用计数局限性       │ [ ]           │
└──────────────────┴──────────────────────────────────────┴───────────────┘

评分标准: 1=听说过 2=看过教程 3=写过代码 4=能解释原理 5=能教别人
建议: 所有项 ≥3 再开始深入 crossbeam 源码
```

## 2. 学习路径依赖图

```mermaid
flowchart TB
    subgraph L1["🏗️ Layer 1: 计算机基础"]
        A1["CPU 架构基础<br/>寄存器/流水线/分支预测"]
        A2["内存层次结构<br/>L1/L2/L3/主存"]
        A3["缓存一致性协议<br/>MESI/MOESI"]
    end

    subgraph L2["⚙️ Layer 2: Rust 语言基础"]
        B1["所有权系统<br/>Move/Borrow/Lifetime"]
        B2["类型系统<br/>泛型/Trait/关联类型"]
        B3["Unsafe Rust<br/>原始指针/unsafe约束"]
    end

    subgraph L3["🔄 Layer 3: 并发编程基础"]
        C1["线程模型<br/>创建/同步/通信"]
        C2["同步原语<br/>Mutex/RwLock/Condvar"]
        C3["原子类型<br/>AtomicUsize/AtomicPtr"]
    end

    subgraph L4["⚡ Layer 4: 内存序与原子操作"]
        D1["内存序语义<br/>Relaxed→Acquire→Release→SeqCst"]
        D2["Happens-Before 关系<br/>同步点/因果关系"]
        D3["编译器与CPU重排<br/>屏障指令"]
    end

    subgraph L5["🔓 Layer 5: 无锁编程"]
        E1["CAS 操作原理<br/>compare_exchange"]
        E2["ABA 问题<br/>版本号/指针标记"]
        E3["无锁数据结构<br/>Stack/Queue/List"]
    end

    subgraph L6["♻️ Layer 6: 内存回收机制"]
        F1["引用计数局限<br/>循环引用/性能开销"]
        F2["Hazard Pointer<br/>保护指针机制"]
        F3["Epoch-Based Reclamation<br/>基于时代的回收"]
    end

    subgraph L7["🎯 Layer 7: Crossbeam 源码"]
        G1["crossbeam-utils<br/>CachePadded/Backoff"]
        G2["crossbeam-epoch<br/>EBR 核心实现"]
        G3["crossbeam-deque<br/>工作窃取队列"]
        G4["crossbeam-channel<br/>高性能通道"]
    end

    A1 --> A2 --> A3
    A2 --> B1
    B1 --> B2 --> B3
    A3 --> C1
    B3 --> C1
    C1 --> C2 --> C3
    C3 --> D1
    D1 --> D2 --> D3
    D3 --> E1
    E1 --> E2 --> E3
    E3 --> F1
    F1 --> F2 --> F3
    F3 --> G1
    G1 --> G2
    G2 --> G3
    G2 --> G4

    style L1 fill:#e1f5fe
    style L2 fill:#fff3e0
    style L3 fill:#f3e5f5
    style L4 fill:#ffebee
    style L5 fill:#e8f5e9
    style L6 fill:#fff8e1
    style L7 fill:#fce4ec
```

## 3. 各层核心知识点 (20/80 法则)

---

### 📦 Layer 1: 计算机体系结构

#### 核心 20% 知识

```
┌────────────────────────────────────────────────────────────────────┐
│  关键概念                                                          │
├────────────────────────────────────────────────────────────────────┤
│  1. 缓存行 (Cache Line) - 通常 64 字节                              │
│  2. 伪共享 (False Sharing) - 不同核心修改同一缓存行                  │
│  3. MESI 协议 - Modified/Exclusive/Shared/Invalid                  │
│  4. 内存屏障 - 阻止 CPU/编译器重排                                  │
└────────────────────────────────────────────────────────────────────┘
```

#### 3.1 原子化问题

```
Q1: 什么是缓存行？为什么 crossbeam 中有 CachePadded<T> 结构？
    → 预期答案: 缓存行是 CPU 缓存的最小单位(64B)，CachePadded 通过填充
      避免多个变量落在同一缓存行，防止伪共享

Q2: 伪共享是如何降低并发性能的？请画出两个线程修改相邻变量的时序图
    → 预期答案: 核心A修改x → 缓存行失效 → 核心B需重新加载整行 → 
      即使x和y逻辑独立也产生缓存同步开销

Q3: MESI 协议的四个状态分别在什么场景下触发转换？
    → 重点掌握: Modified→Shared (写回), Invalid→Exclusive (独占读)

Q4: 为什么原子操作比普通操作慢？从 MESI 角度解释
    → 预期答案: 需要等待缓存一致性协议完成，确保所有核心看到一致视图
```

#### 3.2 可跳过的 80%

```
可跳过/延后学习:
- [ ] CPU 流水线详细阶段 (IF/ID/EX/MEM/WB)
- [ ] 分支预测算法细节 (BTB/PHT)
- [ ] NUMA 架构深入 (初学阶段)
- [ ] 不同厂商缓存一致性变体 (AMD vs Intel)
- [ ] TLB 工作原理细节
- [ ] 超标量/乱序执行微架构
```

---

### 📦 Layer 2: Unsafe Rust

#### 核心 20% 知识

```rust
// 必须深刻理解的四个概念
┌──────────────────────────────────────────────────────────────────────┐
│ 1. 原始指针 *const T / *mut T                                        │
│    - 可为空、可悬垂、可不对齐                                         │
│    - 解引用是 unsafe 的                                              │
├──────────────────────────────────────────────────────────────────────┤
│ 2. 指针与引用转换                                                    │
│    &T → *const T  (安全)                                             │
│    *const T → &T  (unsafe，需保证有效性)                             │
├──────────────────────────────────────────────────────────────────────┤
│ 3. Unsafe Trait                                                      │
│    Send: 可跨线程移动所有权                                          │
│    Sync: 可跨线程共享引用 (&T 是 Send 当且仅当 T 是 Sync)            │
├──────────────────────────────────────────────────────────────────────┤
│ 4. 内部可变性                                                        │
│    UnsafeCell<T>: 所有内部可变性的基础                               │
└──────────────────────────────────────────────────────────────────────┘
```

#### 3.1 原子化问题

```
Q1: 以下代码为何是 UB？如何修复？
    let mut x = 42;
    let p1 = &mut x as *mut i32;
    let p2 = &mut x as *mut i32;  // ← 问题在哪？
    unsafe { *p1 = 1; *p2 = 2; }
  
    → 答案: 同时存在两个可变引用违反借用规则，即使转为裸指针原规则仍适用

Q2: 为什么 AtomicUsize 内部使用 UnsafeCell？不用会怎样？
    → 答案: Rust 默认 &T 不可变，UnsafeCell 是唯一合法的内部可变性来源

Q3: 实现一个类型 MyBox<T>，什么条件下它是 Send/Sync？
    → 答案: unsafe impl<T: Send> Send for MyBox<T> {}
            unsafe impl<T: Send + Sync> Sync for MyBox<T> {}

Q4: NonNull<T> 相比 *mut T 有什么优势？crossbeam 为何大量使用？
    → 答案: 非空保证 + 协变 + Option<NonNull<T>> 零成本

Q5: PhantomData<T> 在 crossbeam 中的典型用途是什么？
    → 答案: 表达所有权/生命周期关系而不实际存储数据 (如 Owned<T>)
```

#### 3.2 可跳过的 80%

```
可跳过/延后学习:
- [ ] 裸指针算术运算细节 (offset/wrapping_offset)
- [ ] 内联汇编 (asm!) 
- [ ] FFI 类型布局 (#[repr(C)])
- [ ] 自定义分配器 API
- [ ] Pin/Unpin 完整机制 (除非学习异步相关)
- [ ] 复杂的 variance 推导
```

---

### 📦 Layer 3: 原子操作与内存序

#### 核心 20% 知识

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         内存序核心理解                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│     Relaxed      只保证原子性，不保证顺序                               │
│         ↓                                                               │
│     Acquire      load 之后的操作不会重排到 load 之前                    │
│         ↓        "获取"其他线程 Release 之前的写入                      │
│     Release      store 之前的操作不会重排到 store 之后                  │
│         ↓        "发布"本线程之前的所有写入                             │
│     AcqRel       同时具有 Acquire 和 Release 语义 (用于 RMW 操作)       │
│         ↓                                                               │
│     SeqCst       全局顺序一致，最强保证，最大开销                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```rust
// 经典模式：生产者-消费者
static DATA: AtomicUsize = AtomicUsize::new(0);
static FLAG: AtomicBool = AtomicBool::new(false);

// 生产者
fn producer() {
    DATA.store(42, Ordering::Relaxed);     // ① 写数据
    FLAG.store(true, Ordering::Release);   // ② 发布标志
    //                    ↑ Release 保证 ① 在 ② 之前可见
}

// 消费者
fn consumer() {
    while !FLAG.load(Ordering::Acquire) {} // ③ 获取标志
    //                      ↑ Acquire 保证 ④ 在 ③ 之后执行
    let data = DATA.load(Ordering::Relaxed); // ④ 读数据
    assert_eq!(data, 42); // 保证成功！
}
```

#### 3.1 原子化问题

```
Q1: 为什么两边都用 Relaxed 会导致数据竞争？画出可能的执行时序
    → 答案: CPU/编译器可能重排，消费者可能在 FLAG=true 时看到 DATA=0

Q2: compare_exchange 的两个 Ordering 参数分别在什么时候生效？
    fn compare_exchange(&self, current: T, new: T, 
                        success: Ordering,   // ← 什么时候？
                        failure: Ordering)   // ← 什么时候？
    → 答案: success 在 CAS 成功时生效，failure 在 CAS 失败时生效

Q3: 自旋锁实现中，lock() 用什么内存序？unlock() 呢？为什么？
    → 答案: lock 用 Acquire (获取之前的写), unlock 用 Release (发布临界区的写)

Q4: SeqCst 在什么场景下是必需的？给出一个用 Acquire/Release 无法正确实现的例子
    → 答案: 多个独立原子变量需要全局顺序一致时 (如 Dekker 算法)

Q5: fetch_add 返回的是旧值还是新值？这个设计有什么用？
    → 答案: 返回旧值，可用于实现引用计数（旧值为1时释放）
```

#### 3.2 可跳过的 80%

```
可跳过/延后学习:
- [ ] C++11 内存模型完整规范
- [ ] 各 CPU 架构的内存模型差异 (TSO vs Weak)
- [ ] memory_order_consume (已废弃)
- [ ] fence() 的所有使用场景
- [ ] volatile 与原子操作的完整对比
- [ ] 形式化验证工具 (SPIN/TLA+)
```

---

### 📦 Layer 4: 无锁编程

#### 核心 20% 知识

```
┌────────────────────────────────────────────────────────────────────────┐
│                          CAS 循环模式                                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   loop {                                                               │
│       let old = value.load(Ordering::Acquire);                         │
│       let new = transform(old);                                        │
│       match value.compare_exchange_weak(                               │
│           old, new,                                                    │
│           Ordering::AcqRel,    // 成功时                               │
│           Ordering::Acquire    // 失败时                               │
│       ) {                                                              │
│           Ok(_) => break,      // 成功，退出                           │
│           Err(_) => continue,  // 失败，重试                           │
│       }                                                                │
│   }                                                                    │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────┐
│                          ABA 问题图解                                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   时间 →                                                               │
│                                                                        │
│   线程1:  读取 head=A ──────────────────────────> CAS(A→C) 成功!       │
│                      ↑                     ↑     (但 A 已是新节点)      │
│   线程2:        pop A ─> push B ─> push A' ┘                           │
│                          (A被释放后重新分配为A')                        │
│                                                                        │
│   结果: 线程1 认为没有变化，但实际链表结构已完全改变                    │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

#### 3.1 原子化问题

```
Q1: compare_exchange 和 compare_exchange_weak 的区别？何时用 weak？
    → 答案: weak 允许伪失败(spurious failure)，在循环中更高效

Q2: 实现无锁栈的 push 操作，写出完整代码并标注内存序
    → 关键点: 新节点的 next 设置必须在 CAS 之前完成

Q3: 无锁队列为什么比无锁栈难实现？
    → 答案: 需要同时修改 head 和 tail，单次 CAS 无法原子更新两个位置

Q4: 解决 ABA 问题的三种方法各自的优缺点？
    → (1) 版本号/标记: 简单但浪费空间
    → (2) Hazard Pointer: 精确但开销大
    → (3) EBR: 批量回收效率高但有延迟

Q5: Backoff 策略如何减少 CAS 竞争？crossbeam 的实现有什么特点？
    → 答案: 指数退避 + spin_loop 提示 CPU 释放资源
```

#### 3.2 可跳过的 80%

```
可跳过/延后学习:
- [ ] Wait-free 算法设计
- [ ] 无锁 HashMap 完整实现
- [ ] 双端队列的无锁实现
- [ ] 性能分析工具的完整使用
- [ ] 无锁算法的形式化证明
- [ ] 各种无锁算法论文细节
```

---

### 📦 Layer 5: Epoch-Based Reclamation (EBR)

#### 核心 20% 知识

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         EBR 核心思想                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   问题: 无锁数据结构中，何时可以安全释放被删除的节点？                  │
│                                                                         │
│   核心洞察: 如果所有线程都"前进"过了，旧节点就不会被访问                │
│                                                                         │
│                    Epoch 0        Epoch 1        Epoch 2                │
│                   ─────────────────────────────────────────             │
│   全局 epoch:         │              │              │                   │
│                       ▼              ▼              ▼                   │
│   线程 A:        ●────────●     ●────────●     ●────────●               │
│   线程 B:           ●────────●     ●────────●     ●────────●            │
│   线程 C:              ●────────●     ●────────●     ●────────●         │
│                                                                         │
│   删除节点X ──┐                                                         │
│              └→ 放入 epoch 0 的垃圾袋                                   │
│                                                                         │
│   当全局 epoch 推进到 2 时，epoch 0 的垃圾可以安全回收                  │
│   (因为所有线程至少经历过 epoch 1)                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```rust
// crossbeam-epoch 核心 API
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};

let a: Atomic<Node> = Atomic::new(Node::new(1));

// 进入临界区 - "我正在访问共享数据"
let guard = epoch::pin();

// 安全读取 - guard 保证数据在作用域内有效
let shared: Shared<Node> = a.load(Ordering::Acquire, &guard);

// 删除节点 - 不立即释放，延迟到安全时机
unsafe {
    guard.defer_destroy(shared);  // ← 核心：延迟销毁
}

// 离开临界区 - guard drop 时自动 unpin
```

#### 3.1 原子化问题

```
Q1: 为什么 EBR 使用 3 个 epoch 而不是 2 个？
    → 答案: 需要保证正在运行的线程和刚进入的线程都能安全访问
    → 删除在 epoch N → 推进到 N+1 → 再推进到 N+2 时回收

Q2: Guard 的生命周期如何保证 Shared<T> 的有效性？
    → 答案: Shared<'g, T> 与 Guard 生命周期绑定，编译期防止悬垂

Q3: pin() 操作做了哪些事情？为什么频繁 pin/unpin 有性能开销？
    → 答案: 
      (1) 记录当前 epoch
      (2) 增加活跃计数
      (3) 可能触发垃圾回收
      开销来自原子操作和可能的内存同步

Q4: crossbeam 的 Collector 和 Local 的关系是什么？
    → 答案: Collector 是全局的，Local 是线程本地的
    → Local 缓存 pin 状态减少原子操作

Q5: defer_destroy vs defer_unchecked 的区别？何时用哪个？
    → 答案: defer_destroy 要求 T: Send，defer_unchecked 不要求
    → 只有确定回收线程安全时才用 unchecked

Q6: 如何理解 Atomic<T> 与标准库 AtomicPtr<T> 的关系？
    → 答案: Atomic<T> = AtomicPtr<T> + EBR 集成 + 类型安全的加载/存储
```

#### 3.2 可跳过的 80%

```
可跳过/延后学习:
- [ ] Hazard Pointer 完整实现对比
- [ ] QSBR (Quiescent State Based Reclamation)
- [ ] 内存回收的形式化正确性证明
- [ ] 跨进程的 EBR 变体
- [ ] 与 GC 语言实现的详细对比
- [ ] 论文中的数学证明细节
```

---

### 📦 Layer 6: Crossbeam 源码结构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    crossbeam 仓库结构                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   crossbeam/                                                            │
│   ├── crossbeam-utils/          ← 🥇 第一个阅读                         │
│   │   ├── atomic/                                                       │
│   │   │   └── consume.rs        # AtomicConsume trait                   │
│   │   ├── cache_padded.rs       # CachePadded<T> ⭐                     │
│   │   ├── backoff.rs            # Backoff 退避策略 ⭐                   │
│   │   └── sync/                                                         │
│   │       ├── parker.rs         # 线程 park/unpark                      │
│   │       └── wait_group.rs     # WaitGroup 实现                        │
│   │                                                                     │
│   ├── crossbeam-epoch/          ← 🥈 第二个阅读 (核心!)                 │
│   │   ├── atomic.rs             # Atomic<T>/Owned<T>/Shared<T> ⭐       │
│   │   ├── collector.rs          # Collector 全局协调器 ⭐               │
│   │   ├── guard.rs              # Guard 临界区保护 ⭐                   │
│   │   ├── internal.rs           # Local/Global 内部实现                 │
│   │   └── deferred.rs           # 延迟操作封装                          │
│   │                                                                     │
│   ├── crossbeam-deque/          ← 🥉 第三个阅读                         │
│   │   ├── deque.rs              # Worker/Stealer ⭐                     │
│   │   └── buffer.rs             # 环形缓冲区                            │
│   │                                                                     │
│   └── crossbeam-channel/        ← 进阶阅读                              │
│       ├── flavors/                                                      │
│       │   ├── array.rs          # 有界通道                              │
│       │   ├── list.rs           # 无界通道                              │
│       │   └── zero.rs           # 零容量通道                            │
│       └── select.rs             # select! 宏实现                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. 源码阅读实战路线

### 阶段一：crossbeam-utils (2-3天)

```rust
// ========== 目标文件: cache_padded.rs ==========
// 核心理解: 为什么要填充？填充多少？

#[repr(align(64))]  // ← 为什么是 64？
pub struct CachePadded<T> {
    value: T,
}

// 🔍 阅读问题:
// 1. 不同架构的缓存行大小相同吗？crossbeam 如何处理？
// 2. 这个结构的内存布局是什么？sizeof 是多少？


// ========== 目标文件: backoff.rs ==========
// 核心理解: 退避策略如何减少竞争

pub struct Backoff {
    step: Cell<u32>,
}

impl Backoff {
    pub fn spin(&self) {
        for _ in 0..1 << self.step.get().min(6) {
            std::hint::spin_loop();  // ← 这个 hint 做什么？
        }
        // ...
    }
  
    pub fn snooze(&self) {
        if self.step.get() <= 6 {
            self.spin();
        } else {
            std::thread::yield_now();  // ← 何时切换到 yield？
        }
    }
}

// 🔍 阅读问题:
// 1. 为什么上限是 6？(2^6 = 64 次自旋)
// 2. spin 和 snooze 的使用场景分别是什么？
```

### 阶段二：crossbeam-epoch (1-2周)

```rust
// ========== 核心文件阅读顺序 ==========

// 第1步: atomic.rs - 理解智能指针三件套
// ┌─────────────────────────────────────────────────────────────────┐
// │  Owned<T>  - 独占所有权，类似 Box<T>                            │
// │  Shared<'g, T> - 共享引用，生命周期绑定 Guard                    │
// │  Atomic<T> - 原子容器，类似 AtomicPtr<T> + 类型安全             │
// └─────────────────────────────────────────────────────────────────┘

pub struct Atomic<T> {
    data: AtomicUsize,  // ← 为什么不用 AtomicPtr<T>？
    _marker: PhantomData<*mut T>,
}

impl<T> Atomic<T> {
    // 关键方法
    pub fn load<'g>(&self, ord: Ordering, _: &'g Guard) -> Shared<'g, T>;
    pub fn store(&self, new: Shared<T>, ord: Ordering);
    pub fn compare_exchange<'g>(...) -> Result<Shared<'g, T>, ...>;
}

// 🔍 关键问题:
// 1. Shared 如何编码 tag bits？用来做什么？
// 2. 为什么 load 需要传入 Guard 引用？


// 第2步: guard.rs - 理解保护机制
pub struct Guard {
    local: *const Local,  // ← 指向线程本地状态
}

impl Guard {
    pub unsafe fn defer_destroy<T>(&self, ptr: Shared<T>) {
        // 将销毁操作加入延迟队列
    }
  
    pub fn flush(&self) {
        // 尝试推进 epoch 并回收垃圾
    }
}

// 🔍 关键问题:
// 1. Guard 的生命周期如何保证安全？
// 2. defer_destroy 的实现中，销毁闭包存储在哪里？


// 第3步: internal.rs - 核心状态管理
pub struct Global {
    epoch: AtomicEpoch,           // 全局 epoch
    garbage: [Bag; 3],            // 三个垃圾袋
    registries: Mutex<Vec<Arc<...>>>,  // 注册的线程
}

pub struct Local {
    epoch: AtomicEpoch,           // 本地 epoch 视图
    guard_count: Cell<usize>,     // 嵌套 pin 计数
    bag: UnsafeCell<Bag>,         // 本地垃圾袋
}

// 🔍 关键问题:
// 1. Local 如何与 Global 同步 epoch？
// 2. 垃圾何时从 Local.bag 转移到 Global.garbage？
// 3. 什么条件触发全局 epoch 推进？
```

### 阶段三：crossbeam-deque (3-5天)

```rust
// ========== 工作窃取队列 ==========
// 核心论文: "Dynamic Circular Work-Stealing Deque"

pub struct Worker<T> {
    inner: Arc<CachePadded<Inner<T>>>,
}

pub struct Stealer<T> {
    inner: Arc<CachePadded<Inner<T>>>,
}

struct Inner<T> {
    front: AtomicIsize,   // 窃取者从这里取
    back: AtomicIsize,    // 所有者从这里存/取
    buffer: Atomic<Buffer<T>>,
}

// 🔍 关键问题:
// 1. 为什么 Worker 的 push/pop 可以不用 CAS？(单线程操作 back)
// 2. Stealer 的 steal 如何与 Worker 的 pop 协调？
// 3. 缓冲区如何动态扩容？扩容时如何保证正确性？
```

---

## 5. 调试与验证技巧

```rust
// 1. 使用 loom 进行并发测试
#[cfg(loom)]
use loom::sync::atomic::AtomicUsize;
#[cfg(not(loom))]
use std::sync::atomic::AtomicUsize;

#[test]
fn test_concurrent_access() {
    loom::model(|| {
        // loom 会探索所有可能的线程交错
    });
}

// 2. 使用 miri 检测 UB
// cargo +nightly miri test

// 3. 添加调试输出
#[cfg(debug_assertions)]
macro_rules! debug_epoch {
    ($($arg:tt)*) => {
        eprintln!("[EPOCH] {}", format_args!($($arg)*));
    }
}
```

---

## 6. 学习资源推荐

| 资源 | 类型 | 用途 |
|------|------|------|
| [The crossbeam RFC](https://github.com/crossbeam-rs/rfcs) | 文档 | 理解设计决策 |
| [Jon Gjengset - Crust of Rust: Atomics](https://www.youtube.com/watch?v=rMGWeSjctlY) | 视频 | 原子操作入门 |
| [Epoch-based Memory Reclamation 论文](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-579.pdf) | 论文 | EBR 理论基础 |
| [Rust Atomics and Locks (Mara Bos)](https://marabos.nl/atomics/) | 书籍 | 系统学习并发 |
| [crossbeam 官方示例](https://github.com/crossbeam-rs/crossbeam/tree/master/crossbeam-epoch/examples) | 代码 | 实践参考 |

---

## 7. 学习检查点

```
Week 1: □ 完成体系结构基础 □ 完成 Unsafe Rust 练习
Week 2: □ 理解内存序 □ 实现简单自旋锁
Week 3: □ 实现无锁栈 □ 理解 ABA 问题
Week 4: □ 阅读完 crossbeam-utils □ 写出 CachePadded 的测试
Week 5: □ 理解 EBR 原理 □ 阅读 atomic.rs
Week 6: □ 阅读完 epoch 核心 □ 能解释 pin/defer 机制
Week 7: □ 阅读 crossbeam-deque □ 理解工作窃取
Week 8: □ 综合项目：实现简化版 epoch-based 无锁队列
```

准备好开始哪个层级的深入学习？我可以为你展开任意一个部分的详细讲解或练习题。