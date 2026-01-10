# Layer 1: Rust语言基础 - 知识点列表

## 概述

本层涵盖理解 Crossbeam 源码所必需的 Rust 语言核心特性。这些知识点是阅读 crossbeam-epoch、crossbeam-utils 等模块的语言基础。

## 知识点列表

| 编号 | 知识点 | 文件名 | 核心价值 |
|------|--------|--------|----------|
| 01 | 所有权系统 | 01_所有权系统.md | 理解 Crossbeam 中 Arc、Guard 的内存安全机制 |
| 02 | Unsafe Rust | 02_Unsafe_Rust.md | 理解 crossbeam-epoch 底层原子操作实现 |
| 03 | PhantomData与Variance | 03_PhantomData与Variance.md | 理解 Shared<'g, T>、Guard<'g> 的类型设计 |

## 学习顺序

```
01_所有权系统 → 02_Unsafe_Rust → 03_PhantomData与Variance
```

## 与 Crossbeam 的关联

- **所有权系统** → `Arc<T>` 共享所有权、`Guard<'g>` 生命周期绑定、`Owned<T>` 独占所有权
- **Unsafe Rust** → `crossbeam-epoch` 中的裸指针操作、原子操作、内存管理
- **PhantomData与Variance** → `Shared<'g, T>` 生命周期标记、`Guard<'g>` 协变性设计

## 预计学习时间

- 每个知识点：30-60 分钟
- 总计：2-3 小时

## 前置知识

- Layer 0: 计算机体系结构（缓存行、MESI协议、内存屏障）
