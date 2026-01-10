# Layer 4: 无锁编程 - 知识点列表

## 概述

本层深入探讨无锁编程（Lock-Free Programming）的核心概念，这是理解 Crossbeam 高性能并发数据结构的关键。在 Layer 3 中我们学习了内存序与原子操作，现在要学习**如何利用原子操作**构建无锁数据结构，以及**如何避免**无锁编程中的经典陷阱。

无锁编程是一种不使用互斥锁的并发编程范式，通过 CAS（Compare-And-Swap）等原子操作实现线程安全。它能避免死锁、优先级反转等锁相关问题，在高竞争场景下提供更好的性能和可伸缩性。

## 知识点列表

| 编号 | 知识点 | 文件名 | 核心价值 |
|------|--------|--------|----------|
| 01 | CAS 操作原理 | 01_CAS操作原理.md | 掌握 compare_exchange 的语义、CAS 循环模式，理解无锁编程的基石 |
| 02 | ABA 问题 | 02_ABA问题.md | 理解 ABA 问题的成因与危害，掌握版本号、EBR 等解决方案 |
| 03 | 无锁数据结构 | 03_无锁数据结构.md | 实现无锁栈/队列，理解 Treiber Stack 和 Michael-Scott Queue |

## 学习顺序

```
01_CAS操作原理 → 02_ABA问题 → 03_无锁数据结构
    (基石)         (陷阱)        (应用)
```

**推荐学习路径：**

1. **先学 01_CAS操作原理**：理解 CAS 是无锁编程的核心原语，掌握 CAS 循环模式
2. **再学 02_ABA问题**：了解无锁编程最经典的陷阱，学习各种解决方案
3. **最后学 03_无锁数据结构**：将前两个知识点应用到实际数据结构中

这三个知识点层层递进，缺一不可。

## 与 Crossbeam 的关联

### crossbeam-epoch

```rust
// Atomic<T> 的 compare_exchange 是无锁操作的核心
impl<T> Atomic<T> {
    pub fn compare_exchange<'g>(
        &self,
        current: Shared<'g, T>,
        new: Shared<'g, T>,
        success: Ordering,
        failure: Ordering,
        _: &'g Guard,
    ) -> Result<Shared<'g, T>, CompareExchangeError<'g, T>>;
}

// EBR 是解决 ABA 问题的方案之一
// 延迟释放保证指针不会被过早重用
unsafe { guard.defer_destroy(old_node); }
```

### crossbeam-utils

```rust
// Backoff 用于 CAS 循环中的退避策略
use crossbeam_utils::Backoff;

let backoff = Backoff::new();
loop {
    match atomic.compare_exchange_weak(...) {
        Ok(_) => break,
        Err(_) => backoff.spin(), // 退避减少竞争
    }
}
```

### crossbeam-deque

```rust
// 工作窃取队列使用 CAS 实现无锁操作
impl<T> Stealer<T> {
    pub fn steal(&self) -> Steal<T> {
        // 使用 CAS 从队列前端窃取任务
        // 需要与 Worker 的 pop 协调
    }
}
```

### CAS 使用场景总结

| Crossbeam 模块 | CAS 使用场景 | 内存序选择 |
|---------------|-------------|-----------|
| epoch::Atomic | 无锁指针更新 | AcqRel/Acquire |
| epoch::Global | epoch 推进 | SeqCst |
| deque::Worker | back 指针更新 | Release |
| deque::Stealer | front 指针更新 | AcqRel |
| channel | 槽位状态更新 | AcqRel |

## 预计学习时间

- 每个知识点：60-120 分钟
- 总计：4-6 小时
- 建议配合 Crossbeam 源码阅读

## 前置知识

- **Layer 0**: 缓存行、MESI协议（理解 CAS 的硬件实现）
- **Layer 1**: Unsafe Rust、原始指针（无锁代码大量使用 unsafe）
- **Layer 2**: 原子类型基础（AtomicPtr、AtomicUsize）
- **Layer 3**: 内存序语义、Happens-Before关系（正确使用 CAS 的前提）

## 学习目标

完成本层学习后，你应该能够：

- [ ] 正确使用 compare_exchange/compare_exchange_weak
- [ ] 实现标准的 CAS 循环模式（含 Backoff）
- [ ] 解释 ABA 问题的成因和解决方案
- [ ] 实现简单的无锁栈（Treiber Stack）
- [ ] 理解 Crossbeam 源码中的无锁操作

## 核心概念预览

```
┌─────────────────────────────────────────────────────────────┐
│                     无锁编程知识体系                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  为什么要无锁？                                              │
│  ┌─────────────────┐     ┌─────────────────┐               │
│  │ 避免死锁        │     │ 避免优先级反转   │               │
│  └────────┬────────┘     └────────┬────────┘               │
│           │                       │                         │
│           └───────────┬───────────┘                         │
│                       ↓                                     │
│           ┌─────────────────────┐                          │
│           │   CAS 原子操作       │                          │
│           │ compare_exchange    │                          │
│           └────────┬────────────┘                          │
│                    │                                        │
│       ┌────────────┼────────────┐                          │
│       ↓            ↓            ↓                          │
│   ┌───────┐   ┌────────┐   ┌────────┐                     │
│   │CAS循环│   │ABA问题 │   │无锁结构│                     │
│   │ +重试 │   │+解决案 │   │Stack等│                     │
│   └───────┘   └────────┘   └────────┘                     │
│                    │                                        │
│       ┌────────────┼────────────┐                          │
│       ↓            ↓            ↓                          │
│   ┌───────┐   ┌────────┐   ┌────────┐                     │
│   │Backoff│   │版本号  │   │Hazard  │                     │
│   │退避   │   │标记    │   │Pointer │                     │
│   └───────┘   └────────┘   └────────┘                     │
│                    ↓                                        │
│           ┌─────────────────────┐                          │
│           │  Epoch-Based        │                          │
│           │  Reclamation (EBR)  │                          │
│           │  (Layer 5 详解)     │                          │
│           └─────────────────────┘                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## 进度保证（Progress Guarantees）

理解无锁编程，需要了解不同级别的进度保证：

| 级别 | 定义 | 特点 |
|------|------|------|
| **Wait-Free** | 每个操作都在有限步内完成 | 最强保证，实现复杂 |
| **Lock-Free** | 至少有一个线程能前进 | 允许个别线程饥饿 |
| **Obstruction-Free** | 无竞争时能完成 | 最弱保证 |
| **Blocking** | 可能无限等待 | 传统锁的方式 |

Crossbeam 的大部分实现是 **Lock-Free** 级别。

---

**版本：** v1.0
**最后更新：** 2025-01
**Layer编号：** Layer4
