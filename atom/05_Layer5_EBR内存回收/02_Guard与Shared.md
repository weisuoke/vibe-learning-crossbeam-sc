# Guard 与 Shared

> Crossbeam 源码学习 · Layer 5 · EBR 内存回收

---

## 1. 【30字核心】

**Guard 是 EBR 临界区的保护器，Shared<'g, T> 是生命周期绑定到 Guard 的智能指针，Rust 编译器在编译期保证 Shared 不会活过 Guard，从而杜绝悬垂引用。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### Guard 与 Shared 的第一性原理 🎯

#### 1. 最基础的定义

**Guard = 临界区的"门票"，持有它才能安全访问共享数据**

**Shared<'g, T> = 绑定到 Guard 生命周期的指针，编译器保证它不会活过 Guard**

```rust
// Guard 类似于一个"访问许可证"
let guard: Guard = epoch::pin();  // 获得许可证

// Shared 的生命周期 'g 绑定到 guard
let shared: Shared<'g, T> = atomic.load(..., &guard);
//                    ^^--- 这个 'g 就是 guard 的生命周期

// 当 guard 失效时，shared 也必须失效
// 编译器会强制执行这个约束
```

#### 2. 为什么需要 Guard 和 Shared？

**核心问题：如何保证读取的指针在访问期间不被释放？**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     悬垂引用问题                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   无 Guard 的危险场景:                                                   │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  let ptr = atomic.load();    // 获得原始指针                    │   │
│   │  // ... 此时另一个线程删除了这个节点并释放内存 ...               │   │
│   │  let data = *ptr;            // 💥 Use-After-Free!              │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   有 Guard 的安全场景:                                                   │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  let guard = epoch::pin();   // 进入临界区                      │   │
│   │  let shared = atomic.load(..., &guard);  // 获得 Shared         │   │
│   │  // ... 另一个线程删除节点，但内存延迟释放 ...                  │   │
│   │  let data = shared.deref();  // ✅ 安全！内存还在               │   │
│   │  drop(guard);                // 离开临界区                      │   │
│   │  // 此时内存可能被回收，但我们已经不持有引用了                  │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 3. Guard 和 Shared 的三层价值

##### 价值1：运行时保护（Guard）

**Guard 标记线程正在访问共享数据，阻止 EBR 过早回收。**

```rust
// Guard 存在期间，EBR 知道"有人在访问"
let guard = epoch::pin();

// 做法：
// 1. 更新本地 epoch
// 2. 设置 pinned 标志
// 3. 返回 Guard

// Guard drop 时：
// 1. 清除 pinned 标志
// 2. 可能触发垃圾回收
```

##### 价值2：编译期安全（Shared<'g, T>）

**Shared 的生命周期参数强制指针不能活过 Guard。**

```rust
// ❌ 编译错误：shared 活过了 guard
let shared;
{
    let guard = epoch::pin();
    shared = atomic.load(Ordering::Acquire, &guard);
}
// guard 已 drop
process(shared);  // 编译错误！'g 已失效

// ✅ 正确：shared 在 guard 作用域内
let guard = epoch::pin();
let shared = atomic.load(Ordering::Acquire, &guard);
process(shared);  // OK
drop(guard);
```

##### 价值3：类型安全的原子操作

**Atomic<T> + Guard + Shared 提供类型安全的无锁操作。**

```rust
// 标准库的 AtomicPtr：类型不安全
let ptr: AtomicPtr<Node> = ...;
let raw: *mut Node = ptr.load(Ordering::Acquire);
// raw 是原始指针，没有生命周期约束

// Crossbeam 的 Atomic：类型安全
let atomic: Atomic<Node> = ...;
let guard = epoch::pin();
let shared: Shared<'_, Node> = atomic.load(Ordering::Acquire, &guard);
// shared 有生命周期约束，编译器保证安全
```

#### 4. 从第一性原理推导 API 设计

**推理链：**

```
1. 问题：无锁场景下，如何安全访问可能被删除的数据？
   ↓
2. 方案：延迟释放（EBR）
   ↓
3. 需要：知道何时可以释放
   ↓
4. 方法：追踪谁在访问（epoch + pin）
   ↓
5. 实现：Guard 表示"我在访问"
   ↓
6. 问题：如何防止 Guard 失效后继续使用指针？
   ↓
7. 方法：将指针生命周期绑定到 Guard
   ↓
8. 实现：Shared<'g, T> 的 'g 是 Guard 的生命周期
   ↓
9. 结果：编译器自动检查，杜绝悬垂引用
```

#### 5. 一句话总结第一性原理

**Guard 提供运行时的临界区保护，Shared<'g, T> 通过 Rust 生命周期系统在编译期保证指针安全，两者配合实现了零运行时开销的悬垂引用检测。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：Guard - 临界区保护器 🛡️

**Guard 是 pin 操作返回的句柄，代表"我正在访问共享数据"。**

```rust
// crossbeam-epoch Guard 定义（简化）
pub struct Guard {
    /// 指向线程本地状态
    local: *const Local,
}

impl Guard {
    /// 延迟销毁对象
    pub unsafe fn defer_destroy<T>(&self, ptr: Shared<'_, T>) {
        self.defer(move || {
            drop(ptr.into_owned());
        });
    }

    /// 延迟执行任意闭包
    pub unsafe fn defer<F: FnOnce()>(&self, f: F) {
        // 将 f 放入当前 epoch 的垃圾袋
    }

    /// 刷新本地 epoch（不完全 unpin）
    pub fn repin(&mut self) {
        // 更新到最新的全局 epoch
        // 不清除 pinned 标志
    }

    /// 刷新后返回新的 Guard
    pub fn repin_after<F, R>(&mut self, f: F) -> R
    where
        F: FnOnce() -> R,
    {
        // 执行 f，然后 repin
    }
}

// Guard drop 时自动 unpin
impl Drop for Guard {
    fn drop(&mut self) {
        unsafe {
            (*self.local).unpin();
        }
    }
}
```

**Guard 的关键特性：**

| 特性 | 说明 |
|------|------|
| 不可复制 | Guard 不实现 Clone，保证唯一性 |
| 自动 unpin | Drop 时自动离开临界区 |
| 生命周期标记 | 用于绑定 Shared 的生命周期 |

**在 Crossbeam 源码中的位置：** `crossbeam-epoch/src/guard.rs`

---

### 核心概念2：Shared<'g, T> - 生命周期绑定的共享指针 🔗

**Shared 是一个带生命周期的智能指针，确保不会活过 Guard。**

```rust
// crossbeam-epoch Shared 定义（简化）
pub struct Shared<'g, T: 'g> {
    /// 实际的指针值（可能包含 tag）
    data: usize,
    /// 幽灵数据，用于携带生命周期
    _marker: PhantomData<(&'g (), *const T)>,
}

impl<'g, T> Shared<'g, T> {
    /// 创建空指针
    pub fn null() -> Self {
        Shared {
            data: 0,
            _marker: PhantomData,
        }
    }

    /// 检查是否为空
    pub fn is_null(&self) -> bool {
        self.data == 0
    }

    /// 解引用（unsafe）
    pub unsafe fn deref(&self) -> &'g T {
        &*(self.data as *const T)
    }

    /// 解引用为可变引用（unsafe）
    pub unsafe fn deref_mut(&mut self) -> &'g mut T {
        &mut *(self.data as *mut T)
    }

    /// 转换为原始指针
    pub fn as_raw(&self) -> *const T {
        self.data as *const T
    }

    /// 转换为独占所有权
    pub unsafe fn into_owned(self) -> Owned<T> {
        Owned::from_raw(self.as_raw() as *mut T)
    }

    /// 获取 tag（用于标记指针状态）
    pub fn tag(&self) -> usize {
        self.data & TAG_MASK
    }

    /// 设置 tag
    pub fn with_tag(self, tag: usize) -> Self {
        Shared {
            data: (self.data & !TAG_MASK) | (tag & TAG_MASK),
            _marker: PhantomData,
        }
    }
}
```

**Shared 的生命周期魔法：**

```rust
// 'g 是 Guard 的生命周期
fn example<'g>(guard: &'g Guard) {
    let atomic: Atomic<Node> = Atomic::null();

    // load 返回的 Shared 生命周期是 'g
    let shared: Shared<'g, Node> = atomic.load(Ordering::Acquire, guard);

    // shared 不能活过 guard
    // 这是编译期保证的！
}
```

**在 Crossbeam 源码中的位置：** `crossbeam-epoch/src/atomic.rs`

---

### 核心概念3：Owned<T> - 独占所有权的指针 📦

**Owned 代表对数据的独占所有权，类似于 Box<T>。**

```rust
// crossbeam-epoch Owned 定义（简化）
pub struct Owned<T> {
    data: *mut T,
    _marker: PhantomData<T>,
}

impl<T> Owned<T> {
    /// 从值创建
    pub fn new(value: T) -> Self {
        Owned {
            data: Box::into_raw(Box::new(value)),
            _marker: PhantomData,
        }
    }

    /// 从原始指针创建
    pub unsafe fn from_raw(raw: *mut T) -> Self {
        Owned {
            data: raw,
            _marker: PhantomData,
        }
    }

    /// 转换为原始指针
    pub fn into_raw(self) -> *mut T {
        let raw = self.data;
        std::mem::forget(self);
        raw
    }

    /// 转换为 Shared
    pub fn into_shared<'g>(self, _: &'g Guard) -> Shared<'g, T> {
        let raw = self.into_raw();
        unsafe { Shared::from_usize(raw as usize) }
    }
}

impl<T> Drop for Owned<T> {
    fn drop(&mut self) {
        unsafe {
            drop(Box::from_raw(self.data));
        }
    }
}

impl<T> Deref for Owned<T> {
    type Target = T;
    fn deref(&self) -> &T {
        unsafe { &*self.data }
    }
}
```

**Owned 的使用场景：**

```rust
// 创建新节点
let owned = Owned::new(Node { value: 42, next: Atomic::null() });

// 存入 Atomic
atomic.store(owned, Ordering::Release);

// 或者 CAS
let guard = epoch::pin();
match atomic.compare_exchange(
    Shared::null(),
    owned,  // Owned 在这里被消费
    Ordering::Release,
    Ordering::Relaxed,
    &guard,
) {
    Ok(_) => println!("成功"),
    Err(e) => {
        // CAS 失败，owned 被返回
        drop(e.new);  // 需要手动处理
    }
}
```

---

### 核心概念4：Atomic<T> - 原子指针容器 ⚛️

**Atomic<T> 是 AtomicPtr 的类型安全封装，与 EBR 集成。**

```rust
// crossbeam-epoch Atomic 定义（简化）
pub struct Atomic<T> {
    /// 底层使用 AtomicUsize（存储指针）
    data: AtomicUsize,
    _marker: PhantomData<*mut T>,
}

impl<T> Atomic<T> {
    /// 创建空指针
    pub fn null() -> Self {
        Atomic {
            data: AtomicUsize::new(0),
            _marker: PhantomData,
        }
    }

    /// 从值创建
    pub fn new(value: T) -> Self {
        let owned = Owned::new(value);
        let raw = owned.into_raw();
        Atomic {
            data: AtomicUsize::new(raw as usize),
            _marker: PhantomData,
        }
    }

    /// 原子加载
    pub fn load<'g>(&self, ord: Ordering, _: &'g Guard) -> Shared<'g, T> {
        unsafe { Shared::from_usize(self.data.load(ord)) }
    }

    /// 原子存储
    pub fn store(&self, new: Shared<'_, T>, ord: Ordering) {
        self.data.store(new.into_usize(), ord);
    }

    /// 原子存储（消费 Owned）
    pub fn store(&self, new: Owned<T>, ord: Ordering) {
        let raw = new.into_raw();
        self.data.store(raw as usize, ord);
    }

    /// CAS 操作
    pub fn compare_exchange<'g>(
        &self,
        current: Shared<'g, T>,
        new: Shared<'g, T>,
        success: Ordering,
        failure: Ordering,
        _: &'g Guard,
    ) -> Result<Shared<'g, T>, CompareExchangeError<'g, T>> {
        match self.data.compare_exchange(
            current.into_usize(),
            new.into_usize(),
            success,
            failure,
        ) {
            Ok(old) => Ok(unsafe { Shared::from_usize(old) }),
            Err(current) => Err(CompareExchangeError {
                current: unsafe { Shared::from_usize(current) },
                new,
            }),
        }
    }

    /// swap 操作
    pub fn swap<'g>(
        &self,
        new: Shared<'g, T>,
        ord: Ordering,
        _: &'g Guard,
    ) -> Shared<'g, T> {
        unsafe { Shared::from_usize(self.data.swap(new.into_usize(), ord)) }
    }
}
```

**Atomic vs AtomicPtr 对比：**

| 特性 | AtomicPtr<T> | Atomic<T> (crossbeam) |
|------|-------------|----------------------|
| 类型安全 | 弱 | 强 |
| 生命周期 | 无 | 通过 Guard 绑定 |
| EBR 集成 | 无 | 内置 |
| 返回类型 | *mut T | Shared<'g, T> |

---

### 核心概念5：pin() 操作详解 📌

**pin() 是进入临界区的入口，返回 Guard。**

```rust
// epoch::pin() 的实现（简化）
pub fn pin() -> Guard {
    // 获取或创建线程本地状态
    LOCAL.with(|local| {
        // 执行 pin 操作
        local.pin()
    })
}

impl Local {
    fn pin(&self) -> Guard {
        // 1. 读取全局 epoch
        let global_epoch = self.global().epoch.load(Ordering::Relaxed);

        // 2. 更新本地 epoch 并标记为 pinned
        self.epoch.store(global_epoch | PINNED_BIT, Ordering::SeqCst);

        // 3. 内存屏障，确保后续 load 能看到最新数据
        fence(Ordering::SeqCst);

        // 4. 返回 Guard
        Guard { local: self as *const _ }
    }
}
```

**pin 的内存序选择：**

```
pin() 使用 SeqCst 的原因:

1. 必须在 load 之前完成 pin
   - 否则: pin 前 load → 数据被回收 → 访问回收的内存

2. 必须被其他线程看到
   - 否则: epoch 推进时以为没人在访问

SeqCst 保证:
- 全局一致的顺序
- 所有线程看到相同的操作顺序
```

---

## 4. 【最小可用】

掌握以下内容，就能在 Crossbeam 中正确使用 Guard 和 Shared：

### 4.1 基本使用模式

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};
use std::sync::atomic::Ordering;

// 1. 创建 Atomic
let atomic: Atomic<i32> = Atomic::new(42);

// 2. pin 获取 Guard
let guard = epoch::pin();

// 3. 使用 Guard 加载 Shared
let shared: Shared<'_, i32> = atomic.load(Ordering::Acquire, &guard);

// 4. 安全访问数据
if !shared.is_null() {
    let value = unsafe { shared.deref() };
    println!("Value: {}", value);
}

// 5. guard drop 时自动 unpin
```

### 4.2 CAS 操作模式

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};
use std::sync::atomic::Ordering;

fn cas_insert(atomic: &Atomic<Node>, value: i32) {
    let guard = epoch::pin();
    let new = Owned::new(Node { value, next: Atomic::null() });

    loop {
        let head = atomic.load(Ordering::Acquire, &guard);

        // 设置新节点的 next
        new.next.store(head, Ordering::Relaxed);

        // CAS 尝试插入
        match atomic.compare_exchange(
            head,
            new,  // Owned 被消费
            Ordering::Release,
            Ordering::Relaxed,
            &guard,
        ) {
            Ok(_) => break,  // 成功
            Err(err) => {
                // 失败，err.new 是被拒绝的 Owned
                new = err.new;  // 重新获取所有权
                // 继续重试
            }
        }
    }
}
```

### 4.3 生命周期规则

```rust
// 规则1: Shared 不能活过 Guard
let shared;
{
    let guard = epoch::pin();
    shared = atomic.load(Ordering::Acquire, &guard);
}
// ❌ 编译错误: shared 的生命周期 'g 已结束
// process(shared);

// 规则2: 不同 Guard 的 Shared 不能混用
let guard1 = epoch::pin();
let guard2 = epoch::pin();
let shared1 = atomic1.load(Ordering::Acquire, &guard1);
let shared2 = atomic2.load(Ordering::Acquire, &guard2);
// shared1 和 shared2 的生命周期不同
// 但只要各自的 Guard 存活，它们就是安全的

// 规则3: deref 是 unsafe 的
let shared = atomic.load(Ordering::Acquire, &guard);
// unsafe { shared.deref() }  // 需要手动确保指针有效
```

### 4.4 常见错误

```rust
// ❌ 错误1: Guard 失效后使用 Shared
fn bad_example() -> Shared<'static, Node> {
    let guard = epoch::pin();
    let shared = atomic.load(Ordering::Acquire, &guard);
    shared  // 编译错误：不能返回绑定到局部 Guard 的 Shared
}

// ❌ 错误2: 忘记 pin
fn bad_example2(atomic: &Atomic<Node>) {
    // 没有 Guard，无法 load
    // let shared = atomic.load(Ordering::Acquire, ???);
}

// ❌ 错误3: 混淆 Shared 和 Owned
fn bad_example3() {
    let owned = Owned::new(42);
    let atomic: Atomic<i32> = Atomic::null();

    // Owned 存入 Atomic 后就被消费了
    atomic.store(owned, Ordering::Release);
    // owned 已经无效，不能再使用
    // let x = *owned;  // 编译错误
}
```

**这些知识足以：**
- 正确使用 crossbeam-epoch 的核心 API
- 理解生命周期如何保证安全
- 避免常见的使用错误

---

## 5. 【1个类比】

### 用前端开发理解 Guard 和 Shared

#### 类比1：Guard = React useRef 的当前值绑定 🎯

**相似性：** 都是将数据访问绑定到特定的"上下文"。

```javascript
// React: useRef 绑定到组件生命周期
function Component() {
    const ref = useRef(null);  // 类似 Guard

    useEffect(() => {
        // ref.current 只在组件存活时有效
        // 类似 Shared 只在 Guard 存活时有效
        const element = ref.current;
        if (element) {
            element.focus();
        }

        return () => {
            // cleanup 时 ref.current 可能已变化
            // 类似 Guard drop 后 Shared 失效
        };
    }, []);

    return <input ref={ref} />;
}
```

```rust
// Crossbeam: Shared 绑定到 Guard 生命周期
fn example(atomic: &Atomic<Node>) {
    let guard = epoch::pin();  // 类似 useRef

    // shared 只在 guard 存活时有效
    let shared = atomic.load(Ordering::Acquire, &guard);

    if !shared.is_null() {
        let node = unsafe { shared.deref() };
        process(node);
    }

    // guard drop 后 shared 失效
}
```

---

#### 类比2：Shared<'g, T> = TypeScript 的条件类型约束 📐

**相似性：** 都是在类型层面约束数据的有效范围。

```typescript
// TypeScript: 类型约束
interface Guard {
    id: number;
}

// Shared 类型依赖于 Guard 类型
type Shared<G extends Guard, T> = {
    value: T;
    _guard: G;  // 依赖关系
};

// 只有 Guard 存在时才能创建 Shared
function load<G extends Guard, T>(
    atomic: Atomic<T>,
    guard: G
): Shared<G, T> {
    return {
        value: atomic.get(),
        _guard: guard,
    };
}

// 使用示例
function example() {
    const guard: Guard = { id: 1 };
    const shared = load(atomic, guard);
    // shared 的类型包含对 guard 的引用
    // 但 TypeScript 无法像 Rust 那样强制生命周期
}
```

```rust
// Rust: 生命周期约束（比 TypeScript 更强）
fn example<'g>(guard: &'g Guard) {
    // Shared<'g, T> 的 'g 就是 guard 的生命周期
    let shared: Shared<'g, Node> = atomic.load(Ordering::Acquire, guard);

    // 编译器保证 shared 不能活过 guard
    // 这是编译期检查，不是运行时！
}
```

---

#### 类比3：pin/Guard = AbortController 📡

**相似性：** 都是用来标记"操作正在进行"，控制资源的生命周期。

```javascript
// JavaScript: AbortController 管理异步操作
async function fetchWithAbort(url) {
    const controller = new AbortController();  // 类似 Guard
    const signal = controller.signal;  // 类似从 Guard 获取能力

    try {
        // signal 在 controller 存活期间有效
        const response = await fetch(url, { signal });
        return response.json();
    } finally {
        // 操作完成，可以 abort（虽然已经完成了）
        controller.abort();  // 类似 Guard drop
    }
}

// 使用
const data = await fetchWithAbort('/api/data');
// controller 已经不存在，signal 也失效了
```

```rust
// Crossbeam: Guard 管理临界区
fn access_shared_data(atomic: &Atomic<Node>) -> Option<i32> {
    let guard = epoch::pin();  // 类似 AbortController

    // shared 在 guard 存活期间有效
    let shared = atomic.load(Ordering::Acquire, &guard);

    let result = if !shared.is_null() {
        Some(unsafe { shared.deref().value })
    } else {
        None
    };

    // guard drop，类似 controller.abort()
    // shared 也失效了
    result
}
```

---

#### 类比4：Owned vs Shared = 独占 vs 共享访问 🔒

**相似性：** 类似于 JavaScript 中的对象所有权。

```javascript
// JavaScript: 所有权概念（非强制）
class Owned {
    constructor(value) {
        this._value = value;
        this._consumed = false;
    }

    // 消费（转移所有权）
    consume() {
        if (this._consumed) throw new Error('Already consumed');
        this._consumed = true;
        return this._value;
    }

    // 借用（共享访问）
    borrow() {
        if (this._consumed) throw new Error('Already consumed');
        return this._value;  // 返回引用，不消费
    }
}

// 使用
const owned = new Owned({ data: 42 });
const borrowed = owned.borrow();  // 共享访问，owned 还有效
console.log(borrowed.data);

const consumed = owned.consume();  // 转移所有权
// owned.borrow();  // 错误：已被消费
```

```rust
// Rust: Owned 和 Shared（编译器强制）
fn example() {
    // Owned: 独占所有权
    let owned: Owned<Node> = Owned::new(Node { value: 42 });

    // 可以解引用访问
    println!("Value: {}", owned.value);

    // 存入 Atomic 会消费 Owned
    atomic.store(owned, Ordering::Release);
    // owned 已被消费，不能再使用

    // Shared: 共享访问
    let guard = epoch::pin();
    let shared = atomic.load(Ordering::Acquire, &guard);
    // shared 是共享引用，不拥有数据
}
```

---

#### 类比5：生命周期 = React Hooks 依赖数组 📋

**相似性：** 都是声明"这个值依赖于那个值的存在"。

```javascript
// React: useEffect 依赖声明
function Component({ userId }) {
    const [user, setUser] = useState(null);

    // user 的有效性依赖于 userId
    useEffect(() => {
        fetchUser(userId).then(setUser);
    }, [userId]);  // 声明依赖

    // 当 userId 变化时，旧的 user 应该被认为是"过时的"
    // 类似于 Guard 变化时，旧的 Shared 失效
}
```

```rust
// Rust: 生命周期声明依赖
fn example<'g>(guard: &'g Guard, atomic: &Atomic<Node>) {
    // shared 的有效性依赖于 guard
    let shared: Shared<'g, Node> = atomic.load(Ordering::Acquire, guard);

    // 'g 声明了依赖关系
    // 当 guard 失效时，shared 也必须失效
    // 这是编译器强制的，不是运行时检查
}
```

---

### 类比总结表

| Guard/Shared 概念 | 前端类比 | 核心相似点 |
|------------------|---------|-----------|
| Guard | React useRef | 绑定数据访问到上下文 |
| Shared<'g, T> | TypeScript 条件类型 | 类型层面的约束 |
| pin/Guard | AbortController | 标记操作进行中 |
| Owned vs Shared | 对象所有权 | 独占 vs 共享访问 |
| 生命周期 'g | Hooks 依赖数组 | 声明依赖关系 |

---

## 6. 【反直觉点】

### 误区1："Shared 类似于 Arc（共享所有权）" ❌

**为什么错？**
- Shared 不持有所有权，只是一个"借用"
- Shared 没有引用计数
- Shared 的安全性来自生命周期，不是运行时计数
- Shared 失效后，底层数据可能被回收

**为什么人们容易这样错？**

名字中的 "Shared" 容易让人联想到 `Arc`（Atomic Reference Counted）的共享所有权。但 Shared<'g, T> 更像是带生命周期的 `&T`。

**正确理解：**

```rust
// Arc: 共享所有权，引用计数
let arc1 = Arc::new(42);
let arc2 = Arc::clone(&arc1);  // 引用计数 +1
drop(arc1);
println!("{}", arc2);  // OK，arc2 还持有所有权

// Shared: 借用，生命周期绑定
let guard = epoch::pin();
let shared1 = atomic.load(Ordering::Acquire, &guard);
let shared2 = shared1;  // 复制指针，不增加计数
drop(guard);
// shared1 和 shared2 都失效了！
// 不能再访问它们

// 类比:
// Arc<T> ≈ 引用计数的共享所有权
// Shared<'g, T> ≈ &'g T（带生命周期的借用）
```

---

### 误区2："Guard drop 后数据就被释放了" ❌

**为什么错？**
- Guard drop 只是 unpin（离开临界区）
- 数据不一定立即被释放
- 只有调用了 defer_destroy 的数据才会被回收
- 回收时机取决于 epoch 推进

**为什么人们容易这样错？**

Guard 的 RAII 模式让人联想到析构时释放资源。但 Guard 只负责"标记离开临界区"，不负责释放数据。

**正确理解：**

```rust
let guard = epoch::pin();
let shared = atomic.load(Ordering::Acquire, &guard);

drop(guard);  // unpin，但数据没有被释放

// 数据什么时候释放？
// 1. 必须调用 defer_destroy 标记待回收
// 2. 等待 epoch 推进两次
// 3. 在某次 pin 时触发 GC

// 正确的删除流程:
let guard = epoch::pin();
let old = atomic.swap(Shared::null(), Ordering::AcqRel, &guard);
unsafe {
    guard.defer_destroy(old);  // 标记待回收
}
drop(guard);  // unpin，但 old 还没被释放

// 之后某个时刻（epoch 推进后），old 才会被真正释放
```

---

### 误区3："不同 Guard 的 Shared 不能一起使用" ❌

**为什么错？**
- 不同 Guard 的 Shared 可以在各自的 Guard 存活期间一起使用
- 只要保证所有相关的 Guard 都存活
- 生命周期系统会正确处理这种情况

**为什么人们容易这样错？**

Shared<'g, T> 的 'g 似乎绑定到特定的 Guard，让人以为不同 Guard 的 Shared 互不兼容。

**正确理解：**

```rust
// 两个 Guard 可以同时存在
let guard1 = epoch::pin();
let guard2 = epoch::pin();

let shared1 = atomic1.load(Ordering::Acquire, &guard1);
let shared2 = atomic2.load(Ordering::Acquire, &guard2);

// 可以一起使用，只要两个 guard 都存活
if !shared1.is_null() && !shared2.is_null() {
    let val1 = unsafe { shared1.deref() };
    let val2 = unsafe { shared2.deref() };
    compare(val1, val2);  // OK
}

// 但不能让 shared1 活过 guard1
// drop(guard1);
// let _ = shared1.deref();  // 错误！
```

---

## 7. 【实战代码】

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::thread;
use std::marker::PhantomData;

fn main() {
    println!("🚀 Guard 与 Shared 实战演示\n");

    demo_basic_guard_usage();
    demo_shared_lifetime();
    demo_owned_vs_shared();
    demo_atomic_operations();
    demo_lock_free_stack();

    println!("✅ 所有演示完成！");
}

// ===== 1. Guard 基本使用 =====
fn demo_basic_guard_usage() {
    println!("===== 1. Guard 基本使用 =====");

    // 模拟 Guard 的核心功能
    struct SimpleGuard<'a> {
        epoch: &'a AtomicUsize,
        _pinned: bool,
    }

    impl<'a> SimpleGuard<'a> {
        fn new(epoch: &'a AtomicUsize) -> Self {
            // 模拟 pin 操作
            println!("  Guard 创建: 标记为 pinned");
            SimpleGuard {
                epoch,
                _pinned: true,
            }
        }
    }

    impl<'a> Drop for SimpleGuard<'a> {
        fn drop(&mut self) {
            // 模拟 unpin 操作
            println!("  Guard 销毁: 取消 pinned 标记");
        }
    }

    let epoch = AtomicUsize::new(0);

    {
        let _guard = SimpleGuard::new(&epoch);
        println!("  在临界区内执行操作...");
        // guard 存活期间，线程被标记为 pinned
    }
    // guard drop，自动 unpin

    println!();
}

// ===== 2. Shared 生命周期演示 =====
fn demo_shared_lifetime() {
    println!("===== 2. Shared 生命周期 =====");

    // 模拟 Shared 的生命周期绑定
    struct Shared<'g, T> {
        ptr: *const T,
        _marker: PhantomData<&'g T>,
    }

    impl<'g, T> Shared<'g, T> {
        fn new(ptr: *const T) -> Self {
            Shared {
                ptr,
                _marker: PhantomData,
            }
        }

        unsafe fn deref(&self) -> &'g T {
            &*self.ptr
        }

        fn is_null(&self) -> bool {
            self.ptr.is_null()
        }
    }

    // 模拟 Guard
    struct Guard {
        id: usize,
    }

    impl Guard {
        fn new(id: usize) -> Self {
            println!("  Guard {} 创建", id);
            Guard { id }
        }
    }

    impl Drop for Guard {
        fn drop(&mut self) {
            println!("  Guard {} 销毁", self.id);
        }
    }

    // 模拟 load 操作
    fn load<'g, T>(_guard: &'g Guard, data: &T) -> Shared<'g, T> {
        Shared::new(data as *const T)
    }

    let data = 42i32;

    {
        let guard = Guard::new(1);
        let shared = load(&guard, &data);

        println!("  Shared 指向的值: {}", unsafe { shared.deref() });
        // shared 和 guard 同时存活，安全

        // guard drop 时，shared 的生命周期也结束
    }

    // 这里无法使用 shared，因为它绑定到已 drop 的 guard
    // let _ = shared.deref();  // 编译错误

    println!();
}

// ===== 3. Owned vs Shared 对比 =====
fn demo_owned_vs_shared() {
    println!("===== 3. Owned vs Shared 对比 =====");

    // 模拟 Owned
    struct Owned<T> {
        data: Box<T>,
    }

    impl<T> Owned<T> {
        fn new(value: T) -> Self {
            println!("  Owned 创建，分配堆内存");
            Owned {
                data: Box::new(value),
            }
        }

        fn into_raw(self) -> *mut T {
            println!("  Owned 转换为原始指针（放弃所有权）");
            Box::into_raw(self.data)
        }
    }

    impl<T> Drop for Owned<T> {
        fn drop(&mut self) {
            println!("  Owned drop，释放堆内存");
        }
    }

    impl<T> std::ops::Deref for Owned<T> {
        type Target = T;
        fn deref(&self) -> &T {
            &self.data
        }
    }

    // 演示 Owned 的所有权语义
    println!("演示 Owned:");
    {
        let owned = Owned::new(100);
        println!("  Owned 值: {}", *owned);

        // 转换为原始指针（消费 Owned）
        let raw = owned.into_raw();
        println!("  原始指针: {:p}", raw);

        // 清理（在实际代码中由 defer_destroy 处理）
        unsafe {
            drop(Box::from_raw(raw));
        }
    }

    println!("\n演示 Shared:");
    {
        let data = 200;
        let shared: *const i32 = &data;
        println!("  Shared 指向栈数据: {}", unsafe { *shared });
        // shared 不拥有数据，data 离开作用域时自然清理
    }

    println!();
}

// ===== 4. Atomic 操作演示 =====
fn demo_atomic_operations() {
    println!("===== 4. Atomic 操作演示 =====");

    // 简化的 Atomic 实现
    struct Atomic<T> {
        data: AtomicUsize,
        _marker: PhantomData<*mut T>,
    }

    struct Guard;
    struct Shared<'g, T> {
        ptr: *const T,
        _marker: PhantomData<&'g T>,
    }

    impl<T> Atomic<T> {
        fn null() -> Self {
            Atomic {
                data: AtomicUsize::new(0),
                _marker: PhantomData,
            }
        }

        fn new(value: T) -> Self {
            let boxed = Box::new(value);
            let ptr = Box::into_raw(boxed);
            Atomic {
                data: AtomicUsize::new(ptr as usize),
                _marker: PhantomData,
            }
        }

        fn load<'g>(&self, _guard: &'g Guard) -> Shared<'g, T> {
            let ptr = self.data.load(Ordering::Acquire) as *const T;
            Shared {
                ptr,
                _marker: PhantomData,
            }
        }

        fn store_ptr(&self, ptr: *const T) {
            self.data.store(ptr as usize, Ordering::Release);
        }
    }

    impl<'g, T> Shared<'g, T> {
        fn is_null(&self) -> bool {
            self.ptr.is_null()
        }

        unsafe fn deref(&self) -> &'g T {
            &*self.ptr
        }
    }

    // 演示
    let atomic: Atomic<String> = Atomic::new("Hello".to_string());
    let guard = Guard;

    let shared = atomic.load(&guard);
    if !shared.is_null() {
        println!("  加载的值: {}", unsafe { shared.deref() });
    }

    // 清理（模拟）
    let ptr = atomic.data.load(Ordering::Acquire) as *mut String;
    if !ptr.is_null() {
        unsafe { drop(Box::from_raw(ptr)); }
    }

    println!();
}

// ===== 5. 无锁栈演示 =====
fn demo_lock_free_stack() {
    println!("===== 5. 无锁栈演示（使用 Guard 和 Shared 概念）=====");

    use std::ptr;

    struct Node<T> {
        data: T,
        next: AtomicUsize,
    }

    struct LockFreeStack<T> {
        head: AtomicUsize,
        _marker: PhantomData<T>,
    }

    // 简化的 Guard
    struct StackGuard;

    impl<T> LockFreeStack<T> {
        fn new() -> Self {
            LockFreeStack {
                head: AtomicUsize::new(0),
                _marker: PhantomData,
            }
        }

        fn push(&self, _guard: &StackGuard, data: T) {
            let new_node = Box::into_raw(Box::new(Node {
                data,
                next: AtomicUsize::new(0),
            }));

            loop {
                let head = self.head.load(Ordering::Acquire);
                unsafe {
                    (*new_node).next.store(head, Ordering::Relaxed);
                }

                match self.head.compare_exchange_weak(
                    head,
                    new_node as usize,
                    Ordering::Release,
                    Ordering::Relaxed,
                ) {
                    Ok(_) => break,
                    Err(_) => continue,
                }
            }
        }

        fn pop(&self, _guard: &StackGuard) -> Option<T> {
            loop {
                let head = self.head.load(Ordering::Acquire);
                if head == 0 {
                    return None;
                }

                let head_ptr = head as *mut Node<T>;
                let next = unsafe { (*head_ptr).next.load(Ordering::Relaxed) };

                match self.head.compare_exchange_weak(
                    head,
                    next,
                    Ordering::AcqRel,
                    Ordering::Acquire,
                ) {
                    Ok(_) => {
                        let data = unsafe {
                            let node = Box::from_raw(head_ptr);
                            node.data
                        };
                        return Some(data);
                    }
                    Err(_) => continue,
                }
            }
        }
    }

    let stack = Arc::new(LockFreeStack::<i32>::new());

    // 多线程 push
    let mut handles = vec![];
    for i in 0..4 {
        let stack = Arc::clone(&stack);
        handles.push(thread::spawn(move || {
            let guard = StackGuard;
            for j in 0..5 {
                stack.push(&guard, i * 10 + j);
            }
        }));
    }

    for h in handles {
        h.join().unwrap();
    }

    // Pop 并显示
    let guard = StackGuard;
    let mut values = vec![];
    while let Some(v) = stack.pop(&guard) {
        values.push(v);
    }

    println!("  推入 20 个元素，弹出 {} 个", values.len());
    println!("  弹出顺序（LIFO）: {:?}", values);
    println!();
}
```

**运行输出示例：**

```
🚀 Guard 与 Shared 实战演示

===== 1. Guard 基本使用 =====
  Guard 创建: 标记为 pinned
  在临界区内执行操作...
  Guard 销毁: 取消 pinned 标记

===== 2. Shared 生命周期 =====
  Guard 1 创建
  Shared 指向的值: 42
  Guard 1 销毁

===== 3. Owned vs Shared 对比 =====
演示 Owned:
  Owned 创建，分配堆内存
  Owned 值: 100
  Owned 转换为原始指针（放弃所有权）
  原始指针: 0x...

演示 Shared:
  Shared 指向栈数据: 200

===== 4. Atomic 操作演示 =====
  加载的值: Hello

===== 5. 无锁栈演示（使用 Guard 和 Shared 概念）=====
  推入 20 个元素，弹出 20 个
  弹出顺序（LIFO）: [34, 33, 32, 31, 30, 24, ...]

✅ 所有演示完成！
```

---

## 8. 【面试必问】

### 问题："Shared<'g, T> 的生命周期参数 'g 有什么作用？"

**普通回答（❌ 不出彩）：**

"'g 是生命周期参数，表示 Shared 不能活过 Guard。"

**出彩回答（✅ 推荐）：**

> **Shared<'g, T> 的 'g 是 Rust 类型系统实现"编译期内存安全"的关键：**
>
> **1. 绑定到 Guard 的生命周期：**
>
> ```rust
> fn example<'g>(guard: &'g Guard) {
>     let shared: Shared<'g, Node> = atomic.load(..., guard);
>     //                ^^--- 'g 来自 guard 的生命周期
> }
> ```
>
> 这意味着 shared 不能活过 guard，编译器会强制执行这个约束。
>
> **2. 防止悬垂引用：**
>
> ```rust
> // 这段代码无法编译
> let shared;
> {
>     let guard = epoch::pin();
>     shared = atomic.load(Ordering::Acquire, &guard);
> }
> process(shared);  // 编译错误！'g 已失效
> ```
>
> 如果没有 'g，这段代码可能编译通过，但运行时会 Use-After-Free。
>
> **3. 零运行时开销：**
>
> 与引用计数不同，'g 是纯粹的编译期概念：
> - 不需要运行时的引用计数
> - 不需要原子操作增减计数
> - 检查完全在编译期完成
>
> **4. 与 EBR 的配合：**
>
> ```rust
> let guard = epoch::pin();  // 进入临界区
> let shared = atomic.load(..., &guard);
>
> // EBR 保证：只要 guard 存活，shared 指向的数据不会被回收
> // 'g 保证：shared 不会活过 guard
>
> // 双重保证 = 没有悬垂引用
> ```
>
> **5. PhantomData 的使用：**
>
> ```rust
> pub struct Shared<'g, T: 'g> {
>     data: usize,  // 实际只是一个整数
>     _marker: PhantomData<(&'g (), *const T)>,
>     //                     ^^--- 幽灵数据携带生命周期
> }
> ```
>
> 实际的 Shared 结构体不存储 Guard 的引用，而是用 PhantomData 在类型层面携带生命周期信息。

**为什么这个回答出彩？**

1. ✅ 解释了 'g 的来源（Guard 的生命周期）
2. ✅ 用代码展示了编译期检查
3. ✅ 强调了零运行时开销的优势
4. ✅ 说明了与 EBR 的配合
5. ✅ 提到了 PhantomData 的实现细节

---

## 9. 【化骨绵掌】

### 卡片1：Guard 是什么 🛡️

**一句话：** Guard = 临界区的"门票"，持有它才能安全访问共享数据。

```rust
let guard = epoch::pin();  // 获得门票
// 做事...
drop(guard);  // 交还门票
```

**作用：** 标记线程正在访问，阻止 EBR 回收数据。

---

### 卡片2：Shared 是什么 🔗

**一句话：** Shared<'g, T> = 绑定到 Guard 的智能指针。

```rust
let shared: Shared<'g, Node> = atomic.load(..., &guard);
//                ^^--- 生命周期绑定到 guard
```

**特点：** 编译器保证 shared 不能活过 guard。

---

### 卡片3：生命周期绑定 ⏳

**一句话：** 'g 是编译期约束，不是运行时检查。

```rust
// ❌ 编译错误
let shared;
{
    let guard = epoch::pin();
    shared = atomic.load(..., &guard);
}
use(shared);  // 'g 已失效
```

**优点：** 零运行时开销，编译期发现错误。

---

### 卡片4：Guard 的创建与销毁 📌

**一句话：** pin() 创建 Guard，drop 销毁。

```rust
let guard = epoch::pin();  // pin
// guard 存活期间，线程被标记为 pinned
drop(guard);  // unpin
```

**注意：** Guard 不可复制（!Clone），保证唯一性。

---

### 卡片5：Owned vs Shared 📦

**一句话：** Owned 拥有数据，Shared 只是借用。

| 类型 | 所有权 | 使用场景 |
|------|--------|---------|
| Owned<T> | 独占 | 新建节点 |
| Shared<'g, T> | 借用 | 读取节点 |

```rust
let owned = Owned::new(Node::new());  // 拥有
let shared = atomic.load(...);  // 借用
```

---

### 卡片6：Atomic<T> 操作 ⚛️

**一句话：** Atomic<T> 是类型安全的 AtomicPtr。

```rust
// 加载
let shared = atomic.load(Ordering::Acquire, &guard);

// 存储
atomic.store(owned, Ordering::Release);

// CAS
atomic.compare_exchange(old, new, ...);
```

**特点：** 与 EBR 集成，返回 Shared<'g, T>。

---

### 卡片7：deref 为什么是 unsafe ⚠️

**一句话：** 编译器不能验证指针非空。

```rust
let shared = atomic.load(...);
// shared 可能是 null
unsafe { shared.deref() }  // 需要手动检查
```

**正确做法：**
```rust
if !shared.is_null() {
    unsafe { shared.deref() }
}
```

---

### 卡片8：CAS 失败处理 🔄

**一句话：** CAS 失败时，new 参数会被返回。

```rust
match atomic.compare_exchange(old, new, ...) {
    Ok(_) => { /* 成功 */ }
    Err(e) => {
        // e.current: 实际的当前值
        // e.new: 被拒绝的 new
        let rejected = e.new;  // 重新获取所有权
    }
}
```

---

### 卡片9：Shared 复制语义 📋

**一句话：** Shared 可以复制，但都绑定到同一个 Guard。

```rust
let shared1 = atomic.load(..., &guard);
let shared2 = shared1;  // 复制指针

// shared1 和 shared2 都绑定到 guard
// 都必须在 guard 存活期间使用
```

**注意：** 复制的是指针值，不是数据。

---

### 卡片10：在 Crossbeam 中的应用 🔧

**一句话：** Guard 和 Shared 是 crossbeam-epoch 的核心 API。

```rust
use crossbeam_epoch::{self as epoch, Atomic, Shared};

let atomic: Atomic<Node> = Atomic::new(node);
let guard = epoch::pin();
let shared = atomic.load(Ordering::Acquire, &guard);

// 删除时延迟销毁
unsafe { guard.defer_destroy(old); }
```

**源码位置：** `guard.rs`, `atomic.rs`

---

## 10. 【一句话总结】

**Guard 是 EBR 临界区的运行时保护器，标记线程正在访问共享数据；Shared<'g, T> 通过 Rust 的生命周期参数 'g 在编译期绑定到 Guard，确保指针不会活过 Guard，从而以零运行时开销实现悬垂引用检测，是 crossbeam-epoch 实现内存安全的类型系统基石。**

---

## 📚 学习检查清单

- [ ] 理解 Guard 的作用（临界区保护）
- [ ] 理解 Shared<'g, T> 的生命周期绑定
- [ ] 知道 Owned 和 Shared 的区别
- [ ] 能正确使用 Atomic 的 load/store/CAS
- [ ] 理解为什么 deref 是 unsafe
- [ ] 能处理 CAS 失败的情况
- [ ] 理解生命周期如何实现零开销安全

## 🔗 下一步学习

→ [03_延迟销毁机制.md](./03_延迟销毁机制.md)

---

**版本：** v1.0
**最后更新：** 2025-01
**知识点编号：** Layer5-02
