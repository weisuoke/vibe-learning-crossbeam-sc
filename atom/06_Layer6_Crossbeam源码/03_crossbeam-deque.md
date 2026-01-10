# crossbeam-deque

> Crossbeam 源码学习 · Layer 6 · Crossbeam 源码

---

## 1. 【30字核心】

**crossbeam-deque 是高性能工作窃取双端队列实现，通过 Worker（所有者端）和 Stealer（窃取端）分离设计，实现任务调度的负载均衡，是 Tokio、rayon 等异步运行时和并行计算框架的调度器基础。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### crossbeam-deque 的第一性原理 🎯

#### 1. 最基础的定义

**crossbeam-deque = 让忙碌的线程"借"任务给空闲线程的数据结构**

它解决的核心问题是：**多线程任务调度中，如何避免"忙的忙死，闲的闲死"？**

#### 2. 为什么需要工作窃取？

**核心问题：任务分配不均**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         任务分配问题                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  场景：4 个线程处理 100 个任务                                          │
│                                                                         │
│  静态分配（每人 25 个）：                                               │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ 线程 1: ████████████████████████████ 25个，耗时 10s           │     │
│  │ 线程 2: ████████ 25个，但任务简单，耗时 2s                    │     │
│  │ 线程 3: ████████████████████████████████████ 25个，耗时 15s   │     │
│  │ 线程 4: ████████████ 25个，耗时 5s                            │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  问题：                                                                 │
│  - 线程 2 完成后空闲 13s                                               │
│  - 线程 4 完成后空闲 10s                                               │
│  - 总耗时取决于最慢的线程 3（15s）                                     │
│  - 资源利用率低                                                         │
│                                                                         │
│  工作窃取的解决方案：                                                   │
│  - 空闲线程从忙碌线程"偷"任务                                          │
│  - 动态负载均衡                                                         │
│  - 总耗时接近：总工作量 / 线程数                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 3. 为什么用双端队列？

**核心洞察：所有者和窃取者的访问模式不同**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       双端队列设计原理                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  所有者（Owner）：                                                      │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ - 只有一个                                                      │     │
│  │ - 从队列"底部"操作（push/pop）                                  │     │
│  │ - LIFO：后进先出（像栈一样）                                    │     │
│  │ - 好处：热数据在缓存中，访问更快                                │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  窃取者（Stealer）：                                                    │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ - 可以有多个                                                    │     │
│  │ - 从队列"顶部"窃取（steal）                                     │     │
│  │ - FIFO：先进先出                                                │     │
│  │ - 好处：窃取的是"旧"任务，通常更大/更重要                       │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  双端分离的好处：                                                       │
│  - 所有者和窃取者操作不同端，减少竞争                                   │
│  - 只有队列几乎为空时才会有竞争                                        │
│  - 大部分操作是无等待的（wait-free）                                   │
│                                                                         │
│          ┌───────────────────────────────────────┐                     │
│          │  队列顶部（Stealer 窃取）              │                     │
│          │    ↓ steal                             │                     │
│          │  [任务1] [任务2] [任务3] [任务4]       │                     │
│          │                              ↑↓ push/pop                     │
│          │              队列底部（Owner 操作）    │                     │
│          └───────────────────────────────────────┘                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 4. 从第一性原理推导 crossbeam-deque 设计

**推理链：**

```
1. 多线程任务调度需要负载均衡
   ↓
2. 静态分配无法应对任务执行时间的不确定性
   ↓
3. 需要动态窃取机制
   ↓
4. 窃取需要高效的并发数据结构
   ↓
5. 所有者和窃取者访问模式不同（LIFO vs FIFO）
   ↓
6. 使用双端队列（deque）分离两端
   ↓
7. 底部（所有者）几乎无竞争，用简单操作
   ↓
8. 顶部（窃取者）需要 CAS 保证原子性
   ↓
9. 使用 crossbeam-epoch 管理内存
   ↓
10. 实现高性能工作窃取队列
```

#### 5. 一句话总结第一性原理

**crossbeam-deque 通过双端分离设计，让所有者和窃取者各自高效操作，实现动态负载均衡，是现代任务调度器的核心组件。**

---

## 3. 【核心概念】

### 核心概念1：Worker<T>（所有者端）🔧

**Worker 是队列的所有者，只能由一个线程使用，负责 push 和 pop 操作。**

```rust
use crossbeam_deque::{Worker, Steal};

fn main() {
    // 创建 FIFO 队列的 Worker
    let worker = Worker::<i32>::new_fifo();

    // 创建 LIFO 队列的 Worker
    let worker_lifo = Worker::<i32>::new_lifo();

    // Push：添加任务（只能所有者调用）
    worker.push(1);
    worker.push(2);
    worker.push(3);

    // Pop：获取任务（只能所有者调用）
    // FIFO: 返回 1（先进先出）
    // LIFO: 返回 3（后进先出）
    while let Some(task) = worker.pop() {
        println!("处理任务: {}", task);
    }
}
```

**Worker 的内部结构（简化）：**

```rust
// crossbeam-deque/src/deque.rs（简化）
pub struct Worker<T> {
    /// 共享内部状态
    inner: Arc<CachePadded<Inner<T>>>,
    /// 标记：不是 Sync（不能跨线程共享）
    _marker: PhantomData<*mut ()>,
}

struct Inner<T> {
    /// 队列底部索引（所有者操作）
    bottom: AtomicIsize,
    /// 队列顶部索引（窃取者操作）
    top: AtomicIsize,
    /// 环形缓冲区
    buffer: Atomic<Buffer<T>>,
}
```

**Worker 的关键特性：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Worker 特性                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. 单所有者（!Sync）                                                   │
│     - Worker 不实现 Sync，不能跨线程共享                                │
│     - 一个 Worker 只能由一个线程使用                                    │
│                                                                         │
│  2. Push 操作（O(1)）                                                   │
│     - 只操作 bottom 索引                                                │
│     - 不需要 CAS，直接写入                                              │
│     - 几乎无开销                                                        │
│                                                                         │
│  3. Pop 操作（通常 O(1)）                                               │
│     - 先尝试非竞争路径（fast path）                                     │
│     - 只有队列接近空时才可能与 Stealer 竞争                             │
│     - 使用 CAS 解决竞争                                                 │
│                                                                         │
│  4. 两种模式                                                            │
│     - FIFO: pop 从底部拿，和 push 同端（像队列）                        │
│     - LIFO: pop 从底部拿，最新的任务先处理（像栈）                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 核心概念2：Stealer<T>（窃取端）🦊

**Stealer 是窃取者端，可以克隆给多个线程，从队列顶部窃取任务。**

```rust
use crossbeam_deque::{Worker, Stealer, Steal};
use std::thread;

fn main() {
    let worker = Worker::<i32>::new_fifo();

    // 获取 Stealer（可以克隆给多个线程）
    let stealer = worker.stealer();

    // 填充任务
    for i in 0..10 {
        worker.push(i);
    }

    // 创建多个窃取线程
    let stealer1 = stealer.clone();
    let stealer2 = stealer.clone();

    let handle1 = thread::spawn(move || {
        loop {
            match stealer1.steal() {
                Steal::Success(task) => println!("线程1窃取: {}", task),
                Steal::Empty => break,
                Steal::Retry => continue,
            }
        }
    });

    let handle2 = thread::spawn(move || {
        loop {
            match stealer2.steal() {
                Steal::Success(task) => println!("线程2窃取: {}", task),
                Steal::Empty => break,
                Steal::Retry => continue,
            }
        }
    });

    handle1.join().unwrap();
    handle2.join().unwrap();
}
```

**Stealer 的返回值类型：**

```rust
pub enum Steal<T> {
    /// 成功窃取到任务
    Success(T),
    /// 队列为空
    Empty,
    /// 需要重试（CAS 失败）
    Retry,
}
```

**窃取操作的流程：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Steal 操作流程                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. 读取 top 和 bottom                                                  │
│     let top = self.top.load(Ordering::Acquire);                        │
│     let bottom = self.bottom.load(Ordering::Acquire);                  │
│                                                                         │
│  2. 检查是否为空                                                        │
│     if top >= bottom { return Steal::Empty; }                          │
│                                                                         │
│  3. 读取任务                                                            │
│     let task = buffer[top % capacity].read();                          │
│                                                                         │
│  4. CAS 更新 top                                                        │
│     match self.top.compare_exchange(top, top + 1, ...) {               │
│         Ok(_) => Steal::Success(task),                                 │
│         Err(_) => Steal::Retry,  // 有人抢先了                         │
│     }                                                                   │
│                                                                         │
│  关键点：                                                               │
│  - 窃取者之间可能竞争（同时窃取同一个任务）                             │
│  - 使用 CAS 保证只有一个成功                                            │
│  - 失败者收到 Retry，需要重新尝试                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 核心概念3：Injector<T>（全局注入器）💉

**Injector 是全局任务队列，多个生产者可以向其中添加任务，多个消费者可以窃取。**

```rust
use crossbeam_deque::{Injector, Worker, Steal};
use std::thread;
use std::sync::Arc;

fn main() {
    // 创建全局 Injector
    let injector = Arc::new(Injector::<i32>::new());

    // 多个生产者可以 push
    let injector1 = injector.clone();
    let producer = thread::spawn(move || {
        for i in 0..100 {
            injector1.push(i);
        }
    });

    // 创建多个 Worker，从 Injector 窃取
    let workers: Vec<_> = (0..4).map(|id| {
        let injector = injector.clone();
        thread::spawn(move || {
            let local = Worker::<i32>::new_fifo();
            let mut count = 0;

            loop {
                // 先从本地队列获取
                if let Some(task) = local.pop() {
                    count += 1;
                    continue;
                }

                // 本地为空，从 Injector 窃取
                match injector.steal() {
                    Steal::Success(task) => {
                        count += 1;
                    }
                    Steal::Empty => break,
                    Steal::Retry => continue,
                }
            }

            println!("Worker {} 处理了 {} 个任务", id, count);
        })
    }).collect();

    producer.join().unwrap();
    for w in workers {
        w.join().unwrap();
    }
}
```

**Injector vs Worker 对比：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     Injector vs Worker 对比                             │
├──────────────────────┬────────────────────┬─────────────────────────────┤
│ 特性                 │ Worker              │ Injector                   │
├──────────────────────┼────────────────────┼─────────────────────────────┤
│ Push                 │ 单线程             │ 多线程安全                  │
│ Pop/Steal            │ 单线程 pop         │ 只能 steal                  │
│ 适用场景             │ 线程本地任务       │ 全局任务分发                │
│ 性能                 │ 更快（无竞争）     │ 稍慢（有竞争）              │
│ Sync                 │ !Sync              │ Sync                        │
└──────────────────────┴────────────────────┴─────────────────────────────┘
```

---

### 核心概念4：FIFO vs LIFO 模式 🔄

**Worker 支持两种出队模式，适用于不同场景。**

```rust
use crossbeam_deque::Worker;

fn main() {
    // FIFO 模式：先进先出
    let fifo = Worker::<i32>::new_fifo();
    fifo.push(1);
    fifo.push(2);
    fifo.push(3);
    // pop 顺序: 1, 2, 3（最先 push 的最先 pop）

    // LIFO 模式：后进先出
    let lifo = Worker::<i32>::new_lifo();
    lifo.push(1);
    lifo.push(2);
    lifo.push(3);
    // pop 顺序: 3, 2, 1（最后 push 的最先 pop）
}
```

**选择建议：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       FIFO vs LIFO 选择                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  FIFO（先进先出）：                                                     │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ 适用场景：                                                      │     │
│  │ - 任务之间有依赖关系                                            │     │
│  │ - 需要保持任务顺序                                              │     │
│  │ - 公平调度（先来先服务）                                        │     │
│  │                                                                  │     │
│  │ 典型应用：Tokio 的任务队列                                      │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  LIFO（后进先出）：                                                     │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ 适用场景：                                                      │     │
│  │ - 任务之间无依赖                                                │     │
│  │ - 利用缓存局部性（最近的任务更可能在缓存中）                    │     │
│  │ - 递归任务分解（如快速排序）                                    │     │
│  │                                                                  │     │
│  │ 典型应用：rayon 的并行迭代器                                    │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  窃取者始终从顶部窃取（FIFO），与 Worker 模式无关                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 核心概念5：steal_batch 批量窃取 📦

**一次窃取多个任务，减少窃取操作的开销。**

```rust
use crossbeam_deque::{Worker, Injector, Steal};

fn main() {
    let injector = Injector::<i32>::new();

    // 添加 100 个任务
    for i in 0..100 {
        injector.push(i);
    }

    let local = Worker::<i32>::new_fifo();

    // 批量窃取到本地队列
    loop {
        match injector.steal_batch(&local) {
            Steal::Success(()) => {
                println!("批量窃取成功，本地队列长度: {}", local.len());
            }
            Steal::Empty => {
                println!("Injector 为空");
                break;
            }
            Steal::Retry => continue,
        }
    }

    // 现在从本地队列处理
    while let Some(task) = local.pop() {
        // 处理任务
    }
}
```

**批量窃取的优势：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       批量窃取优势                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  单次窃取（steal）：                                                    │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ 窃取 1 个任务 → 处理 → 窃取 1 个任务 → 处理 → ...              │     │
│  │                                                                  │     │
│  │ 开销：每个任务都要一次 CAS                                      │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  批量窃取（steal_batch）：                                              │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ 窃取 N 个任务（一次 CAS）→ 本地处理 N 个 → 再批量窃取 → ...    │     │
│  │                                                                  │     │
│  │ 好处：                                                          │     │
│  │ - 减少 CAS 操作次数                                             │     │
│  │ - 减少跨线程通信                                                │     │
│  │ - 后续任务从本地队列获取（更快）                                │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  默认批量大小：min(队列长度 / 2, 32)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. 【最小可用】

掌握以下内容，就能在项目中使用 crossbeam-deque：

### 4.1 基本工作窃取模式

```rust
use crossbeam_deque::{Worker, Stealer, Steal};
use std::thread;

// 1. 创建 Worker（每个线程一个）
let worker = Worker::<Task>::new_fifo();

// 2. 获取 Stealer（共享给其他线程）
let stealer = worker.stealer();

// 3. 所有者线程：push 和 pop
worker.push(task);
if let Some(task) = worker.pop() {
    process(task);
}

// 4. 窃取线程：steal
match stealer.steal() {
    Steal::Success(task) => process(task),
    Steal::Empty => { /* 空闲 */ },
    Steal::Retry => { /* 重试 */ },
}
```

### 4.2 典型调度器结构

```rust
use crossbeam_deque::{Worker, Stealer, Injector, Steal};
use std::sync::Arc;

struct Scheduler {
    /// 全局任务队列
    injector: Injector<Task>,
    /// 所有 Worker 的 Stealer（用于跨线程窃取）
    stealers: Vec<Stealer<Task>>,
}

fn worker_loop(
    local: Worker<Task>,
    scheduler: Arc<Scheduler>,
    worker_id: usize,
) {
    loop {
        // 1. 先从本地队列获取
        if let Some(task) = local.pop() {
            task.run();
            continue;
        }

        // 2. 从全局队列窃取
        if let Steal::Success(task) = scheduler.injector.steal() {
            task.run();
            continue;
        }

        // 3. 从其他 Worker 窃取
        for (i, stealer) in scheduler.stealers.iter().enumerate() {
            if i != worker_id {
                if let Steal::Success(task) = stealer.steal() {
                    task.run();
                    break;
                }
            }
        }

        // 4. 全都没有，休眠或自旋
    }
}
```

### 4.3 记住的关键点

1. **Worker 不跨线程共享**：每个线程一个 Worker
2. **Stealer 可以克隆**：多个线程可以窃取
3. **处理 Steal::Retry**：CAS 失败需要重试
4. **优先本地队列**：减少跨线程通信

**这些知识足以：**
- 理解 crossbeam-deque 的核心 API
- 实现简单的工作窃取调度器
- 阅读 Tokio/rayon 的调度器源码

---

## 5. 【1个类比】

### 用前端开发理解 crossbeam-deque

#### 类比1：Worker = Web Worker 的任务队列 🧵

**相似性：** Web Worker 有自己的任务队列，主线程可以给它发任务。Worker 是线程本地的任务队列。

```javascript
// JavaScript: Web Worker
const worker = new Worker('worker.js');

// 主线程发送任务
worker.postMessage({ task: 'compute', data: [1, 2, 3] });

// Worker 内部处理队列
self.onmessage = (e) => {
  const result = process(e.data);
  self.postMessage(result);
};
```

```rust
// Rust: crossbeam Worker
let worker = Worker::<Task>::new_fifo();

// 添加任务
worker.push(Task { id: 1, data: vec![1, 2, 3] });

// 处理任务
while let Some(task) = worker.pop() {
    let result = process(task);
}
```

---

#### 类比2：Stealer = 窃取其他 Worker 的 MessageChannel 🦊

**相似性：** MessageChannel 可以在 Worker 之间传递任务。Stealer 让线程可以从其他队列"偷"任务。

```javascript
// JavaScript: Worker 之间通信
const channel = new MessageChannel();

// Worker A 可以通过 channel 给 Worker B 发任务
workerA.postMessage({ port: channel.port1 }, [channel.port1]);
workerB.postMessage({ port: channel.port2 }, [channel.port2]);

// Worker B 可以从 port 接收 Worker A 的任务
port.onmessage = (e) => {
  const stolenTask = e.data;
  process(stolenTask);
};
```

```rust
// Rust: Stealer 窃取
let worker_a = Worker::<Task>::new_fifo();
let stealer_a = worker_a.stealer();

// 线程 B 可以从线程 A 窃取
let task = stealer_a.steal();  // 类似从 MessageChannel 接收
```

---

#### 类比3：Injector = 全局任务队列 (类似 Redux store) 🗄️

**相似性：** Redux store 是全局状态，所有组件可以 dispatch action。Injector 是全局队列，所有线程可以 push/steal。

```javascript
// JavaScript: Redux store（全局）
import { createStore } from 'redux';

const store = createStore(taskReducer);

// 任何组件都可以 dispatch
store.dispatch({ type: 'ADD_TASK', payload: task });

// 任何组件都可以获取
const tasks = store.getState().tasks;
```

```rust
// Rust: Injector（全局）
let injector = Injector::<Task>::new();

// 任何线程都可以 push
injector.push(task);

// 任何线程都可以 steal
let task = injector.steal();
```

---

#### 类比4：批量窃取 = fetch 请求批处理 📦

**相似性：** 前端优化中，多个小请求合并成一个大请求。批量窃取把多次窃取合并成一次。

```javascript
// JavaScript: 请求批处理
// 不好：每个请求单独发送
async function fetchItems(ids) {
  for (const id of ids) {
    await fetch(`/api/item/${id}`);  // 多次网络往返
  }
}

// 好：批量请求
async function fetchItemsBatch(ids) {
  await fetch('/api/items', {
    method: 'POST',
    body: JSON.stringify({ ids })  // 一次网络往返
  });
}
```

```rust
// Rust: 批量窃取
// 不好：单次窃取
loop {
    match injector.steal() {  // 每次一个 CAS
        Steal::Success(task) => process(task),
        _ => break,
    }
}

// 好：批量窃取
loop {
    match injector.steal_batch(&local) {  // 一次 CAS，多个任务
        Steal::Success(()) => {
            while let Some(task) = local.pop() {
                process(task);  // 本地获取，无 CAS
            }
        }
        _ => break,
    }
}
```

---

#### 类比5：FIFO/LIFO = 事件循环 vs 调用栈 🔄

**相似性：** JavaScript 事件循环是 FIFO（先注册的回调先执行），调用栈是 LIFO（后调用的先返回）。

```javascript
// JavaScript: 事件循环（FIFO）
setTimeout(() => console.log(1), 0);
setTimeout(() => console.log(2), 0);
setTimeout(() => console.log(3), 0);
// 输出: 1, 2, 3（先注册的先执行）

// JavaScript: 调用栈（LIFO）
function a() { b(); console.log('a'); }
function b() { c(); console.log('b'); }
function c() { console.log('c'); }
a();  // 输出: c, b, a（后调用的先返回）
```

```rust
// Rust: FIFO Worker
let fifo = Worker::new_fifo();
fifo.push(1); fifo.push(2); fifo.push(3);
// pop: 1, 2, 3（像事件循环）

// Rust: LIFO Worker
let lifo = Worker::new_lifo();
lifo.push(1); lifo.push(2); lifo.push(3);
// pop: 3, 2, 1（像调用栈）
```

---

### 类比总结表

| crossbeam-deque | 前端类比 | 核心相似点 |
|-----------------|---------|-----------|
| Worker | Web Worker 队列 | 线程本地任务队列 |
| Stealer | MessageChannel | 跨线程任务传递 |
| Injector | Redux store | 全局共享队列 |
| steal_batch | 请求批处理 | 合并多次操作 |
| FIFO/LIFO | 事件循环/调用栈 | 任务执行顺序 |

---

## 6. 【反直觉点】

### 误区1："工作窃取比简单队列复杂，一定更慢" ❌

**为什么错？**
- 工作窃取减少了全局竞争
- 大部分操作在本地队列完成（无竞争）
- 只有空闲时才窃取（竞争很少）

**为什么人们容易这样错？**

直觉上，复杂的数据结构更慢。但工作窃取的"复杂"是为了减少竞争，总体上更快。

**正确理解：**

```
简单全局队列：
所有线程 → [全局队列] → 高竞争 → 性能下降

工作窃取：
线程1 → [本地队列1] ←─窃取─→ [本地队列2] ← 线程2
                  ↑
              低竞争
```

---

### 误区2："Stealer 返回 Retry 说明出错了" ❌

**为什么错？**
- Retry 是正常的并发行为
- 表示 CAS 失败，有其他线程抢先了
- 只需要简单重试

**为什么人们容易这样错？**

"Retry"听起来像错误。实际上它是设计好的乐观并发策略的一部分。

**正确理解：**

```rust
// ✅ 正确处理 Retry
loop {
    match stealer.steal() {
        Steal::Success(task) => {
            process(task);
            break;
        }
        Steal::Empty => break,
        Steal::Retry => continue,  // 正常，重试即可
    }
}
```

---

### 误区3："LIFO 模式没有意义，FIFO 更公平" ❌

**为什么错？**
- LIFO 利用了缓存局部性
- 最近的任务更可能在 CPU 缓存中
- 递归任务分解时，LIFO 更自然

**为什么人们容易这样错？**

"先来先服务"是公平的直觉。但在并行计算中，性能比公平更重要。

**正确理解：**

```rust
// 递归任务分解（如快速排序）
fn parallel_sort(data: &mut [i32], worker: &Worker<Task>) {
    if data.len() < THRESHOLD {
        data.sort();
        return;
    }

    let mid = partition(data);

    // 用 LIFO：最新分解的子任务最先处理
    // 子任务的数据刚刚访问过，在缓存中
    worker.push(Task::Sort(&mut data[..mid]));

    parallel_sort(&mut data[mid..], worker);
}
```

---

## 7. 【实战代码】

```rust
use crossbeam_deque::{Injector, Stealer, Worker, Steal};
use crossbeam_utils::thread::scope;
use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
use std::sync::Arc;
use std::time::{Duration, Instant};

// ===== 1. 基础工作窃取演示 =====

fn demo_basic_work_stealing() {
    println!("===== 基础工作窃取 =====");

    let worker = Worker::<i32>::new_fifo();
    let stealer = worker.stealer();

    // 添加任务
    for i in 0..10 {
        worker.push(i);
    }

    println!("Worker 添加了 10 个任务");

    // 模拟窃取
    let mut stolen_count = 0;
    loop {
        match stealer.steal() {
            Steal::Success(task) => {
                println!("  窃取到任务: {}", task);
                stolen_count += 1;
            }
            Steal::Empty => break,
            Steal::Retry => continue,
        }
    }

    println!("总共窃取 {} 个任务\n", stolen_count);
}

// ===== 2. 多线程调度器 =====

struct Task {
    id: usize,
    work: Box<dyn FnOnce() + Send>,
}

impl Task {
    fn new<F: FnOnce() + Send + 'static>(id: usize, work: F) -> Self {
        Task { id, work: Box::new(work) }
    }

    fn run(self) {
        (self.work)();
    }
}

struct Scheduler {
    injector: Injector<Task>,
    stealers: Vec<Stealer<Task>>,
    running: AtomicBool,
}

impl Scheduler {
    fn new(num_workers: usize) -> (Self, Vec<Worker<Task>>) {
        let injector = Injector::new();
        let mut workers = Vec::with_capacity(num_workers);
        let mut stealers = Vec::with_capacity(num_workers);

        for _ in 0..num_workers {
            let worker = Worker::new_fifo();
            stealers.push(worker.stealer());
            workers.push(worker);
        }

        let scheduler = Scheduler {
            injector,
            stealers,
            running: AtomicBool::new(true),
        };

        (scheduler, workers)
    }

    fn submit(&self, task: Task) {
        self.injector.push(task);
    }

    fn shutdown(&self) {
        self.running.store(false, Ordering::Release);
    }
}

fn worker_loop(
    worker_id: usize,
    local: Worker<Task>,
    scheduler: &Scheduler,
    processed: &AtomicUsize,
) {
    while scheduler.running.load(Ordering::Acquire) {
        // 1. 先从本地队列获取
        if let Some(task) = local.pop() {
            task.run();
            processed.fetch_add(1, Ordering::Relaxed);
            continue;
        }

        // 2. 从全局队列窃取
        match scheduler.injector.steal() {
            Steal::Success(task) => {
                task.run();
                processed.fetch_add(1, Ordering::Relaxed);
                continue;
            }
            Steal::Empty => {}
            Steal::Retry => continue,
        }

        // 3. 从其他 Worker 窃取
        let mut found = false;
        for (i, stealer) in scheduler.stealers.iter().enumerate() {
            if i != worker_id {
                match stealer.steal() {
                    Steal::Success(task) => {
                        task.run();
                        processed.fetch_add(1, Ordering::Relaxed);
                        found = true;
                        break;
                    }
                    _ => continue,
                }
            }
        }

        if !found {
            // 没有任务，短暂休眠
            std::thread::yield_now();
        }
    }
}

fn demo_scheduler() {
    println!("===== 多线程调度器 =====");

    let num_workers = 4;
    let (scheduler, workers) = Scheduler::new(num_workers);
    let scheduler = Arc::new(scheduler);
    let processed = Arc::new(AtomicUsize::new(0));

    // 提交 100 个任务
    for i in 0..100 {
        scheduler.submit(Task::new(i, move || {
            // 模拟工作
            std::thread::sleep(Duration::from_millis(1));
        }));
    }

    let start = Instant::now();

    scope(|s| {
        for (id, worker) in workers.into_iter().enumerate() {
            let scheduler = scheduler.clone();
            let processed = processed.clone();
            s.spawn(move |_| {
                worker_loop(id, worker, &scheduler, &processed);
            });
        }

        // 等待所有任务完成
        while processed.load(Ordering::Relaxed) < 100 {
            std::thread::sleep(Duration::from_millis(10));
        }

        scheduler.shutdown();
    }).unwrap();

    println!("处理 100 个任务耗时: {:?}", start.elapsed());
    println!("总处理数: {}\n", processed.load(Ordering::Relaxed));
}

// ===== 3. 批量窃取演示 =====

fn demo_batch_steal() {
    println!("===== 批量窃取 =====");

    let injector = Injector::<i32>::new();
    let local = Worker::<i32>::new_fifo();

    // 添加 100 个任务
    for i in 0..100 {
        injector.push(i);
    }

    println!("Injector 有 100 个任务");

    let mut batch_count = 0;
    let mut total_stolen = 0;

    loop {
        let before = local.len();
        match injector.steal_batch(&local) {
            Steal::Success(()) => {
                let stolen = local.len() - before;
                batch_count += 1;
                total_stolen += stolen;
                println!("  第 {} 次批量窃取: {} 个任务", batch_count, stolen);
            }
            Steal::Empty => break,
            Steal::Retry => continue,
        }
    }

    println!("总共 {} 次批量窃取，共 {} 个任务", batch_count, total_stolen);

    // 处理本地任务
    let mut processed = 0;
    while local.pop().is_some() {
        processed += 1;
    }
    println!("本地处理 {} 个任务\n", processed);
}

// ===== 4. FIFO vs LIFO 对比 =====

fn demo_fifo_vs_lifo() {
    println!("===== FIFO vs LIFO =====");

    // FIFO
    let fifo = Worker::<i32>::new_fifo();
    fifo.push(1);
    fifo.push(2);
    fifo.push(3);

    print!("FIFO pop 顺序: ");
    while let Some(v) = fifo.pop() {
        print!("{} ", v);
    }
    println!();

    // LIFO
    let lifo = Worker::<i32>::new_lifo();
    lifo.push(1);
    lifo.push(2);
    lifo.push(3);

    print!("LIFO pop 顺序: ");
    while let Some(v) = lifo.pop() {
        print!("{} ", v);
    }
    println!();

    // Stealer 始终从顶部窃取（FIFO）
    let fifo = Worker::<i32>::new_fifo();
    let stealer = fifo.stealer();
    fifo.push(1);
    fifo.push(2);
    fifo.push(3);

    print!("Stealer 窃取顺序（始终 FIFO）: ");
    loop {
        match stealer.steal() {
            Steal::Success(v) => print!("{} ", v),
            Steal::Empty => break,
            Steal::Retry => continue,
        }
    }
    println!("\n");
}

// ===== 5. 性能对比：全局队列 vs 工作窃取 =====

fn demo_performance_comparison() {
    println!("===== 性能对比 =====");

    const NUM_TASKS: usize = 10000;
    const NUM_WORKERS: usize = 4;

    // 测试工作窃取
    let start = Instant::now();
    {
        let (scheduler, workers) = Scheduler::new(NUM_WORKERS);
        let scheduler = Arc::new(scheduler);
        let processed = Arc::new(AtomicUsize::new(0));

        for i in 0..NUM_TASKS {
            scheduler.submit(Task::new(i, || {}));
        }

        scope(|s| {
            for (id, worker) in workers.into_iter().enumerate() {
                let scheduler = scheduler.clone();
                let processed = processed.clone();
                s.spawn(move |_| {
                    worker_loop(id, worker, &scheduler, &processed);
                });
            }

            while processed.load(Ordering::Relaxed) < NUM_TASKS {
                std::thread::yield_now();
            }
            scheduler.shutdown();
        }).unwrap();
    }
    let work_stealing_time = start.elapsed();

    // 测试简单全局队列（使用 Injector 模拟）
    let start = Instant::now();
    {
        let injector = Arc::new(Injector::<Task>::new());
        let processed = Arc::new(AtomicUsize::new(0));
        let running = Arc::new(AtomicBool::new(true));

        for i in 0..NUM_TASKS {
            injector.push(Task::new(i, || {}));
        }

        scope(|s| {
            for _ in 0..NUM_WORKERS {
                let injector = injector.clone();
                let processed = processed.clone();
                let running = running.clone();

                s.spawn(move |_| {
                    while running.load(Ordering::Acquire) {
                        match injector.steal() {
                            Steal::Success(task) => {
                                task.run();
                                processed.fetch_add(1, Ordering::Relaxed);
                            }
                            Steal::Empty => break,
                            Steal::Retry => continue,
                        }
                    }
                });
            }

            while processed.load(Ordering::Relaxed) < NUM_TASKS {
                std::thread::yield_now();
            }
            running.store(false, Ordering::Release);
        }).unwrap();
    }
    let global_queue_time = start.elapsed();

    println!("工作窃取: {:?}", work_stealing_time);
    println!("全局队列: {:?}", global_queue_time);
    println!("工作窃取更快: {}\n", work_stealing_time < global_queue_time);
}

// ===== 6. Crossbeam 源码风格：带优先级的调度 =====

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum Priority {
    High,
    Normal,
    Low,
}

struct PriorityTask {
    priority: Priority,
    id: usize,
}

fn demo_priority_scheduling() {
    println!("===== 优先级调度 =====");

    // 三个优先级队列
    let high_queue = Injector::<PriorityTask>::new();
    let normal_queue = Injector::<PriorityTask>::new();
    let low_queue = Injector::<PriorityTask>::new();

    // 添加任务
    for i in 0..5 {
        high_queue.push(PriorityTask { priority: Priority::High, id: i });
    }
    for i in 0..10 {
        normal_queue.push(PriorityTask { priority: Priority::Normal, id: i });
    }
    for i in 0..15 {
        low_queue.push(PriorityTask { priority: Priority::Low, id: i });
    }

    let local = Worker::<PriorityTask>::new_fifo();

    // 按优先级窃取
    let mut processed = Vec::new();

    // 先处理高优先级
    loop {
        match high_queue.steal() {
            Steal::Success(task) => processed.push(task),
            Steal::Empty => break,
            Steal::Retry => continue,
        }
    }

    // 再处理普通优先级
    loop {
        match normal_queue.steal() {
            Steal::Success(task) => processed.push(task),
            Steal::Empty => break,
            Steal::Retry => continue,
        }
    }

    // 最后处理低优先级
    loop {
        match low_queue.steal() {
            Steal::Success(task) => processed.push(task),
            Steal::Empty => break,
            Steal::Retry => continue,
        }
    }

    println!("处理顺序:");
    for task in &processed {
        println!("  {:?} - 任务 {}", task.priority, task.id);
    }
    println!();
}

fn main() {
    println!("🚀 crossbeam-deque 实战演示\n");

    demo_basic_work_stealing();
    demo_scheduler();
    demo_batch_steal();
    demo_fifo_vs_lifo();
    demo_performance_comparison();
    demo_priority_scheduling();

    println!("✅ 所有演示完成！");
}
```

**运行输出示例：**

```
🚀 crossbeam-deque 实战演示

===== 基础工作窃取 =====
Worker 添加了 10 个任务
  窃取到任务: 0
  窃取到任务: 1
  ...
  窃取到任务: 9
总共窃取 10 个任务

===== 多线程调度器 =====
处理 100 个任务耗时: 28.123ms
总处理数: 100

===== 批量窃取 =====
Injector 有 100 个任务
  第 1 次批量窃取: 32 个任务
  第 2 次批量窃取: 32 个任务
  第 3 次批量窃取: 32 个任务
  第 4 次批量窃取: 4 个任务
总共 4 次批量窃取，共 100 个任务
本地处理 100 个任务

===== FIFO vs LIFO =====
FIFO pop 顺序: 1 2 3
LIFO pop 顺序: 3 2 1
Stealer 窃取顺序（始终 FIFO）: 1 2 3

===== 性能对比 =====
工作窃取: 1.234ms
全局队列: 2.567ms
工作窃取更快: true

===== 优先级调度 =====
处理顺序:
  High - 任务 0
  High - 任务 1
  ...
  Normal - 任务 0
  ...
  Low - 任务 0
  ...

✅ 所有演示完成！
```

---

## 8. 【面试必问】

### 问题："什么是工作窃取？crossbeam-deque 是如何实现的？"

**普通回答（❌ 不出彩）：**

"工作窃取是空闲线程从忙碌线程拿任务。crossbeam-deque 用双端队列实现。"

**出彩回答（✅ 推荐）：**

> **工作窃取有三层含义：**
>
> 1. **调度策略**
>    - 每个线程有自己的本地任务队列
>    - 空闲线程从忙碌线程"窃取"任务
>    - 实现动态负载均衡
>
> 2. **数据结构设计（双端队列）**
>    - Worker（所有者）从底部 push/pop
>    - Stealer（窃取者）从顶部 steal
>    - 两端分离减少竞争
>
> 3. **crossbeam-deque 的实现细节**
>    ```rust
>    struct Inner<T> {
>        bottom: CachePadded<AtomicIsize>,  // 所有者操作
>        top: CachePadded<AtomicIsize>,     // 窃取者操作
>        buffer: Atomic<Buffer<T>>,          // 环形缓冲区
>    }
>    ```
>    - 用 `CachePadded` 避免 top/bottom 伪共享
>    - 用 `crossbeam-epoch` 管理缓冲区内存
>    - 支持 FIFO/LIFO 两种模式
>
> **实际应用：**
> - Tokio 的任务调度器
> - rayon 的并行迭代器
> - 任何需要负载均衡的多线程场景
>
> **与全局队列对比：**
> - 全局队列：所有线程竞争一个队列，成为瓶颈
> - 工作窃取：大部分操作在本地完成，只有空闲时才窃取

**为什么这个回答出彩？**

1. ✅ 三层含义（策略/结构/实现）展示完整理解
2. ✅ 解释了为什么用双端队列
3. ✅ 提到关键实现细节（CachePadded、epoch）
4. ✅ 关联实际应用（Tokio、rayon）
5. ✅ 与全局队列对比，展示设计权衡理解

---

## 9. 【化骨绵掌】

### 卡片1：工作窃取的核心问题 🎯

**一句话：** 如何避免"忙的忙死，闲的闲死"？

**方案：**
- 每个线程有本地队列
- 空闲线程从忙碌线程窃取
- 动态负载均衡

**应用：** Tokio、rayon 的调度器。

---

### 卡片2：双端队列的设计 📐

**一句话：** 所有者和窃取者操作不同端，减少竞争。

**结构：**
```
顶部 ← Stealer steal
[任务1] [任务2] [任务3] [任务4]
                        ↑↓ Worker push/pop
                      底部
```

**好处：** 大部分操作无竞争。

---

### 卡片3：Worker 的特性 🔧

**一句话：** 单所有者，不跨线程共享。

**特点：**
- `!Sync`：不能跨线程共享
- push/pop：通常无竞争
- 两种模式：FIFO/LIFO

**用法：** 每个线程一个 Worker。

---

### 卡片4：Stealer 的特性 🦊

**一句话：** 可克隆，多线程可窃取。

**返回值：**
```rust
enum Steal<T> {
    Success(T),  // 窃取成功
    Empty,       // 队列空
    Retry,       // CAS 失败，重试
}
```

**关键：** 处理 Retry 很重要。

---

### 卡片5：Injector 的角色 💉

**一句话：** 全局任务队列，多线程安全。

**用途：**
- 接收外部任务
- 作为任务分发中心
- Worker 空闲时从这里窃取

**特点：** Sync，可跨线程共享。

---

### 卡片6：FIFO vs LIFO 🔄

**一句话：** FIFO 保顺序，LIFO 利用缓存。

| 模式 | pop 顺序 | 适用场景 |
|------|----------|----------|
| FIFO | 先进先出 | 有依赖的任务 |
| LIFO | 后进先出 | 递归分解、缓存优化 |

**窃取：** 始终从顶部（FIFO）。

---

### 卡片7：批量窃取 📦

**一句话：** 一次窃取多个，减少 CAS 开销。

**API：**
```rust
injector.steal_batch(&local);
```

**好处：**
- 一次 CAS，多个任务
- 后续从本地获取更快

---

### 卡片8：CachePadded 在 deque 中的应用 🛡️

**一句话：** top 和 bottom 用 CachePadded 隔离。

**原因：**
```rust
struct Inner<T> {
    top: CachePadded<AtomicIsize>,    // Stealer 操作
    bottom: CachePadded<AtomicIsize>, // Worker 操作
}
```

**效果：** 避免伪共享，提升性能。

---

### 卡片9：典型调度器结构 🏗️

**一句话：** 本地 → 全局 → 窃取其他。

```rust
loop {
    // 1. 本地队列
    if let Some(task) = local.pop() { ... }

    // 2. 全局队列
    if let Steal::Success(task) = injector.steal() { ... }

    // 3. 其他 Worker
    for stealer in &stealers {
        if let Steal::Success(task) = stealer.steal() { ... }
    }
}
```

---

### 卡片10：crossbeam-deque 速查 📚

**一句话：** Worker 本地操作，Stealer 跨线程窃取。

| 类型 | 特性 | 操作 |
|------|------|------|
| Worker | 单线程 | push, pop |
| Stealer | 多线程 | steal |
| Injector | 多线程 | push, steal |

**记忆：** "本地 Worker，共享 Stealer"。

---

## 10. 【一句话总结】

**crossbeam-deque 是高性能工作窃取双端队列，通过 Worker/Stealer 分离设计实现低竞争的任务调度，支持 FIFO/LIFO 模式和批量窃取，配合 CachePadded 和 crossbeam-epoch 实现内存安全和高性能，是 Tokio、rayon 等框架的调度器基础。**

---

## 📚 学习检查清单

- [ ] 理解工作窃取的核心思想
- [ ] 掌握 Worker/Stealer/Injector 的用法
- [ ] 能正确处理 Steal 返回值
- [ ] 理解 FIFO/LIFO 的选择
- [ ] 能实现简单的工作窃取调度器
- [ ] 理解双端队列减少竞争的原理

## 🔗 下一步学习

→ [04_crossbeam-channel.md](./04_crossbeam-channel.md)

---

**版本：** v1.0
**最后更新：** 2025-01
**知识点编号：** Layer6-03
