# Layer 6: Crossbeam 源码 - 知识点列表

## 概述

本层是整个 Crossbeam 源码学习体系的顶层，我们将深入分析 **Crossbeam 的四大核心模块**：crossbeam-utils、crossbeam-epoch、crossbeam-deque 和 crossbeam-channel。

经过 Layer 0-5 的系统学习，你已经掌握了：
- **硬件层面**：缓存行、MESI 协议、内存屏障
- **语言层面**：Unsafe Rust、生命周期、PhantomData
- **并发基础**：线程模型、同步原语、原子类型
- **内存序**：Happens-Before、编译器/CPU 重排
- **无锁编程**：CAS 操作、ABA 问题、无锁数据结构
- **内存回收**：Epoch 原理、Guard 与 Shared、延迟销毁

现在，是时候将这些知识整合，直接阅读和理解 Crossbeam 源码了！

## 知识点列表

| 编号 | 知识点 | 文件名 | 核心价值 |
|------|--------|--------|----------|
| 01 | crossbeam-utils | 01_crossbeam-utils.md | 并发工具箱：CachePadded、Backoff、AtomicCell、作用域线程等基础设施 |
| 02 | crossbeam-epoch | 02_crossbeam-epoch.md | EBR 内存回收实现：Atomic/Owned/Shared 类型、Guard、Collector、延迟销毁 |
| 03 | crossbeam-deque | 03_crossbeam-deque.md | 工作窃取队列：Worker/Stealer 模式、任务调度、Tokio 运行时基础 |
| 04 | crossbeam-channel | 04_crossbeam-channel.md | 高性能通道：bounded/unbounded、select! 宏、零拷贝传输 |

## 学习顺序

```
01_crossbeam-utils → 02_crossbeam-epoch → 03_crossbeam-deque → 04_crossbeam-channel
     (基础工具)          (内存回收)            (任务调度)           (线程通信)
```

**推荐学习路径：**

1. **先学 01_crossbeam-utils**：掌握 CachePadded、Backoff 等基础工具，这些在其他模块中被大量使用
2. **再学 02_crossbeam-epoch**：深入理解 EBR 实现细节，这是无锁数据结构的核心依赖
3. **接着学 03_crossbeam-deque**：理解工作窃取队列的实现，这是现代调度器的基础
4. **最后学 04_crossbeam-channel**：掌握高性能通道设计，对比 Go channel 和 std::sync::mpsc

## Crossbeam 项目结构

```
crossbeam/
├── crossbeam-utils/           # 基础工具
│   ├── src/
│   │   ├── cache_padded.rs    # CachePadded<T>
│   │   ├── backoff.rs         # Backoff 退避策略
│   │   ├── atomic/            # AtomicCell 等
│   │   └── sync/              # ShardedLock、WaitGroup
│   └── Cargo.toml
│
├── crossbeam-epoch/           # EBR 内存回收
│   ├── src/
│   │   ├── atomic.rs          # Atomic<T>, Owned<T>, Shared<T>
│   │   ├── guard.rs           # Guard 临界区
│   │   ├── collector.rs       # Collector 全局协调
│   │   ├── internal.rs        # Local/Global 实现
│   │   └── deferred.rs        # 延迟操作
│   └── Cargo.toml
│
├── crossbeam-deque/           # 工作窃取队列
│   ├── src/
│   │   ├── deque.rs           # Worker/Stealer
│   │   └── lib.rs
│   └── Cargo.toml
│
├── crossbeam-channel/         # 高性能通道
│   ├── src/
│   │   ├── flavors/           # bounded/unbounded/zero 实现
│   │   ├── select.rs          # select! 宏实现
│   │   └── channel.rs         # 通道 API
│   └── Cargo.toml
│
└── crossbeam/                 # 统一入口 crate
    └── src/lib.rs             # 重导出所有子模块
```

## 模块依赖关系

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           crossbeam (主 crate)                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │ crossbeam-      │    │ crossbeam-      │    │ crossbeam-      │     │
│  │ channel         │    │ deque           │    │ epoch           │     │
│  │                 │    │                 │    │                 │     │
│  │ • bounded       │    │ • Worker        │    │ • Atomic<T>     │     │
│  │ • unbounded     │    │ • Stealer       │    │ • Guard         │     │
│  │ • select!       │    │ • Injector      │    │ • Collector     │     │
│  └────────┬────────┘    └────────┬────────┘    └────────┬────────┘     │
│           │                      │                      │               │
│           │                      │                      │               │
│           └──────────────────────┼──────────────────────┘               │
│                                  │                                       │
│                                  ▼                                       │
│                     ┌─────────────────────┐                             │
│                     │  crossbeam-utils    │                             │
│                     │                     │                             │
│                     │  • CachePadded<T>   │                             │
│                     │  • Backoff          │                             │
│                     │  • AtomicCell<T>    │                             │
│                     │  • scoped threads   │                             │
│                     └─────────────────────┘                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 核心 API 速查

### crossbeam-utils

```rust
use crossbeam_utils::CachePadded;  // 避免伪共享
use crossbeam_utils::Backoff;       // 自旋退避
use crossbeam_utils::atomic::AtomicCell;  // 任意类型原子操作
use crossbeam_utils::thread::scope;  // 作用域线程
```

### crossbeam-epoch

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};

let guard = epoch::pin();  // 进入临界区
let ptr: Shared<'_, T> = atomic.load(Ordering::Acquire, &guard);
unsafe { guard.defer_destroy(ptr); }  // 延迟销毁
```

### crossbeam-deque

```rust
use crossbeam_deque::{Worker, Stealer, Steal};

let worker = Worker::<i32>::new_fifo();  // 创建工作者队列
let stealer = worker.stealer();           // 获取窃取端
worker.push(task);                        // 所有者 push
stealer.steal();                          // 其他线程 steal
```

### crossbeam-channel

```rust
use crossbeam_channel::{bounded, unbounded, select};

let (s, r) = bounded::<i32>(10);  // 有界通道
let (s, r) = unbounded::<i32>();  // 无界通道

select! {
    recv(r) -> msg => println!("{:?}", msg),
    send(s, value) -> res => println!("{:?}", res),
    default(Duration::from_secs(1)) => println!("timeout"),
}
```

## 与其他生态的关系

| Crossbeam 模块 | 用于 | 典型场景 |
|---------------|------|---------|
| crossbeam-utils | 几乎所有 Rust 并发项目 | CachePadded 在 Tokio、rayon 中广泛使用 |
| crossbeam-epoch | 无锁数据结构 | concurrent HashMap、无锁队列 |
| crossbeam-deque | 任务调度 | Tokio、rayon 的工作窃取调度器 |
| crossbeam-channel | 线程通信 | 替代 std::sync::mpsc 的高性能方案 |

## 预计学习时间

- 每个知识点：90-120 分钟
- 总计：6-8 小时
- 建议配合 Crossbeam GitHub 源码阅读

## 前置知识

- **Layer 0**: 缓存行与伪共享、MESI 协议、内存屏障
- **Layer 1**: 所有权系统、Unsafe Rust、PhantomData
- **Layer 2**: 线程模型、同步原语、原子类型基础
- **Layer 3**: 内存序语义、Happens-Before、重排
- **Layer 4**: CAS 操作、ABA 问题、无锁数据结构
- **Layer 5**: Epoch 原理、Guard 与 Shared、延迟销毁

## 学习目标

完成本层学习后，你应该能够：

- [ ] 说明 crossbeam-utils 各工具的用途和实现原理
- [ ] 深入理解 crossbeam-epoch 的 EBR 实现细节
- [ ] 理解工作窃取队列的设计和实现
- [ ] 掌握 crossbeam-channel 的多种通道模式
- [ ] 独立阅读 Crossbeam 源码，理解设计决策
- [ ] 在自己的项目中正确使用 Crossbeam

## 扩展学习

完成 Layer 6 后，推荐的进阶方向：

1. **Tokio 源码**：理解 Tokio 如何使用 crossbeam-deque 实现调度器
2. **rayon 源码**：理解并行迭代器如何使用工作窃取
3. **dashmap 源码**：理解如何用 crossbeam-epoch 实现并发 HashMap
4. **自己实现无锁数据结构**：用学到的知识实现 lock-free stack/queue

---

**版本：** v1.0
**最后更新：** 2025-01
**Layer编号：** Layer6
