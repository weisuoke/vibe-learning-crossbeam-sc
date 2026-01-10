# Layer 5: EBR 内存回收 - 知识点列表

## 概述

本层深入探讨 **Epoch-Based Reclamation (EBR)**，即基于时代的内存回收机制。这是 Crossbeam 实现高效无锁数据结构的核心技术。在 Layer 4 中我们学习了无锁编程和 CAS 操作，但遗留了一个关键问题：**无锁数据结构中，何时可以安全释放被删除的节点？**

EBR 通过追踪全局逻辑时钟（epoch），延迟释放被删除的内存，直到确保没有线程可能访问它为止。这种机制是 `crossbeam-epoch` 模块的核心，也是理解 Crossbeam 高性能并发数据结构的关键。

## 知识点列表

| 编号 | 知识点 | 文件名 | 核心价值 |
|------|--------|--------|----------|
| 01 | Epoch 原理 | 01_Epoch原理.md | 理解 EBR 的核心思想，掌握三 epoch 设计原理，了解全局/本地 epoch 协作机制 |
| 02 | Guard 与 Shared | 02_Guard与Shared.md | 掌握 Guard 临界区保护机制，理解 Shared<'g, T> 生命周期绑定，实现编译期内存安全 |
| 03 | 延迟销毁机制 | 03_延迟销毁机制.md | 掌握 defer_destroy 的使用，理解垃圾回收时机，避免 use-after-free 和内存泄漏 |

## 学习顺序

```
01_Epoch原理 → 02_Guard与Shared → 03_延迟销毁机制
   (基础)          (核心类型)         (实际应用)
```

**推荐学习路径：**

1. **先学 01_Epoch原理**：理解 EBR 为什么存在，三个 epoch 如何协作保证安全
2. **再学 02_Guard与Shared**：掌握 EBR 的核心 API，理解生命周期如何保证内存安全
3. **最后学 03_延迟销毁机制**：学习如何正确延迟释放内存，理解回收时机

这三个知识点层层递进，是理解 `crossbeam-epoch` 源码的必备基础。

## 与 Crossbeam 的关联

### crossbeam-epoch 模块结构

```
crossbeam-epoch/
├── atomic.rs       # Atomic<T>/Owned<T>/Shared<T> 类型定义
├── collector.rs    # Collector 全局协调器
├── guard.rs        # Guard 临界区保护
├── internal.rs     # Local/Global 内部实现
└── deferred.rs     # 延迟操作封装
```

### 核心 API 预览

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};
use std::sync::atomic::Ordering;

// 创建一个原子指针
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

### EBR 与无锁数据结构

| 场景 | EBR 的作用 | 关键 API |
|------|-----------|---------|
| 无锁栈 pop | 延迟释放弹出的节点 | defer_destroy |
| 无锁队列 dequeue | 延迟释放队首节点 | defer_destroy |
| 并发 HashMap | 延迟释放被替换的桶 | defer_destroy |
| 迭代器 | 保证遍历期间节点有效 | Guard 生命周期 |

## 预计学习时间

- 每个知识点：60-90 分钟
- 总计：3-5 小时
- 建议配合 crossbeam-epoch 源码阅读

## 前置知识

- **Layer 0**: 缓存行（理解 CachePadded 的作用）
- **Layer 1**: Unsafe Rust、生命周期（EBR 大量使用 unsafe 和生命周期标注）
- **Layer 2**: 原子类型基础（AtomicPtr、AtomicUsize）
- **Layer 3**: 内存序语义（正确使用 Acquire/Release）
- **Layer 4**: CAS 操作、ABA 问题（EBR 是 ABA 的解决方案之一）

## 学习目标

完成本层学习后，你应该能够：

- [ ] 解释 EBR 的核心思想和三 epoch 设计原理
- [ ] 正确使用 epoch::pin() 和 Guard
- [ ] 理解 Shared<'g, T> 的生命周期语义
- [ ] 正确使用 defer_destroy 延迟销毁内存
- [ ] 阅读和理解 crossbeam-epoch 源码
- [ ] 在自己的无锁数据结构中正确应用 EBR

## 核心概念预览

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

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Guard 与 Shared 关系                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   let guard = epoch::pin();                                             │
│   │                                                                     │
│   │  Guard 的生命周期 'g                                                │
│   │  ┌─────────────────────────────────────────────────────────────┐   │
│   │  │                                                              │   │
│   ▼  │  let shared: Shared<'g, T> = atomic.load(..., &guard);      │   │
│      │                      ▲                                       │   │
│      │                      │                                       │   │
│      │            生命周期绑定到 Guard                              │   │
│      │            编译器保证: shared 不能活过 guard                 │   │
│      │                                                              │   │
│      │  // 可以安全访问                                              │   │
│      │  let data = unsafe { shared.deref() };                       │   │
│      │                                                              │   │
│      └─────────────────────────────────────────────────────────────┘   │
│   // guard drop，shared 也失效                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## EBR vs 其他内存回收方案

| 方案 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| **EBR** | 基于时代延迟回收 | 低开销、批量回收 | 可能延迟回收 |
| Hazard Pointer | 标记正在访问的指针 | 即时回收 | 每次访问有开销 |
| Reference Counting | 引用计数 | 自动管理 | 原子操作开销大 |
| GC | 垃圾收集器 | 自动、安全 | STW、不确定延迟 |

Crossbeam 选择 EBR 是因为它在高并发场景下提供了最佳的性能/复杂度平衡。

---

**版本：** v1.0
**最后更新：** 2025-01
**Layer编号：** Layer5
