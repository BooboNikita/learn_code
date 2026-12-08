# Swift 语言核心与内存管理

> 对应指南第 2 章。这一篇是 iOS 面试的基础盘：值语义与引用语义、Copy-on-Write、ARC、闭包捕获、协议派发。面试官不会只问“是什么”，更常问“这个场景为什么会出问题”。

## 1. 值类型与引用类型

### 1.1 语义差异

| 维度 | struct / enum（值类型） | class（引用类型） |
|---|---|---|
| 赋值/传参 | 复制值，彼此独立 | 复制引用，共享同一实例 |
| 内存位置 | 常见在栈或内联存储，也可能在堆上（如被捕获、装箱） | 堆上分配，变量持有指针 |
| 继承 | 不支持继承，用协议组合 | 支持继承 |
| 身份比较 | 无身份概念，比较内容 | `===` 比较是否同一实例 |
| 线程安全 | 值传递天然减少共享 | 共享可变状态需同步 |
| 典型用途 | 模型、状态、配置、枚举状态机 | 有生命周期和身份的对象、UI、服务 |

```swift
struct PointS { var x: Int }
class PointC { var x: Int; init(x: Int) { self.x = x } }

var a = PointS(x: 1)
var b = a
b.x = 99
print(a.x)   // 1，值复制

let c1 = PointC(x: 1)
let c2 = c1
c2.x = 99
print(c1.x)  // 99，共享同一实例
```

### 1.2 什么时候该用 struct

- 数据模型、DTO、UI 状态、配置项：优先 struct，便于推理与并发传递。
- 需要继承、需要身份（同一对象被多处引用并观察变化）、需要引用语义共享：用 class。
- 不要为了“省内存”把大对象改成 class 再到处传引用——共享可变状态带来的并发与生命周期成本通常更高。

## 2. Copy-on-Write

### 2.1 原理

Swift 的 `Array`、`Dictionary`、`Set`、`String` 用 CoW：赋值时只增加引用，真正写入时才复制底层缓冲区。

```swift
var arr1 = Array(repeating: 0, count: 1000)
var arr2 = arr1      // 未复制缓冲区
arr2[0] = 1          // 此时才复制，O(n)
```

### 2.2 自定义 CoW

```swift
// 把真实数据放在 class 缓冲区里，用引用唯一性判断是否需要复制
private final class Buffer<T> {
    var items: [T]
    init(_ items: [T]) { self.items = items }
}

struct Box<T> {
    private var buffer: Buffer<T>

    init(_ value: T) { buffer = Buffer([value]) }

    var value: T {
        get { buffer.items[0] }
        set {
            // 引用不唯一时先复制一份，避免影响其他持有者
            if !isKnownUniquelyReferenced(&buffer) {
                buffer = Buffer(buffer.items)
            }
            buffer.items[0] = newValue
        }
    }
}
```

关键点：`isKnownUniquelyReferenced` 判断的是**类引用**是否唯一，所以缓冲区必须是 class；如果直接对 `Array` 判断，拿到的是数组变量自身的地址，无法反映底层存储的共享情况。

### 2.3 常见误区

- CoW 不是“永不复制”：写入时仍可能 O(n)，在循环里对大数组逐元素改要留意。
- 跨线程共享同一个 CoW 容器并写入，仍需要同步；CoW 解决的是复制成本，不是数据竞争。
- 结构体里含 class 属性时，复制结构体只复制引用，内部对象仍是共享的。

## 3. ARC 与对象生命周期

### 3.1 基本规则

- ARC 在编译期插入 `retain` / `release`，类实例引用计数归零即释放。
- 结构体、枚举不参与 ARC 计数（其内部若含类引用，则由该引用维持）。
- 强引用形成持有关系；`weak` 不持有且置 nil；`unowned` 不持有但假定对象存活。

```swift
class Service {
    var onDone: (() -> Void)?
    deinit { print("Service deinit") }
}

class Page {
    let service = Service()
    func load() {
        service.onDone = { [weak self] in
            self?.render()      // 避免 Page -> Service -> closure -> Page 的环
        }
    }
    func render() {}
}
```

### 3.2 weak 与 unowned 的选择

| 关键字 | 是否持有 | 访问已释放对象 | 适用场景 |
|---|---|---|---|
| `weak` | 否 | 自动变 nil，可选类型 | 生命周期不确定：delegate、回调、闭包 |
| `unowned` | 否 | 崩溃 | 生命周期确定不短于持有者：如父子对象强绑定 |
| `unowned(unsafe)` | 否 | 未定义行为 | 极少数性能敏感场景，一般不推荐 |

### 3.3 三类典型循环引用

```swift
// 1) 双向强引用
final class Parent { var child: Child? }
final class Child { var parent: Parent? }   // 改成 weak var parent

// 2) delegate
protocol PlayerDelegate: AnyObject { func didPlay() }
final class Player {
    weak var delegate: PlayerDelegate?      // 必须 weak，否则环
}

// 3) Timer 持有 target
final class Ticker {
    private var timer: Timer?
    func start() {
        timer = Timer.scheduledTimer(withTimeInterval: 1, repeats: true) { [weak self] _ in
            self?.tick()
        }
    }
    func stop() { timer?.invalidate(); timer = nil }
    func tick() {}
}
```

补充：`DispatchQueue.asyncAfter` 闭包持有 self 的时长等于延迟时间；`NotificationCenter` 的 block 观察者需要保存 token 并在合适时机移除。

### 3.4 泄漏定位流程

1. 明确复现路径：进入页面 → 操作 → 退出，重复 N 次。
2. 观察 deinit 是否触发、对象计数是否随次数线性增长。
3. 用 Xcode Memory Graph 找引用链，确认哪条边是强持有。
4. 用 Instruments Leaks / Allocations 看增长趋势与分配栈。
5. 修复后重复同一路径验证，并补充回归用例。

## 4. 闭包与捕获

### 4.1 捕获语义

```swift
var counter = 0
let increment = { counter += 1 }   // 捕获变量引用
increment()
print(counter)                      // 1

let snapshot = { [counter] in print(counter) }  // 捕获值快照
```

### 4.2 逃逸与非逃逸

- 参数默认非逃逸，编译器可优化生命周期；存入属性或异步回调需标记 `@escaping`。
- 逃逸闭包会延长被捕获对象的生命周期，是循环引用高发点。
- `[weak self]` 后建议 `guard let self else { return }`，避免多次解包与语义模糊。

```swift
func request(completion: @escaping (Result<Data, Error>) -> Void) {
    DispatchQueue.global().async {
        completion(.success(Data()))
    }
}
```

## 5. 协议、泛型与派发

### 5.1 静态派发与动态派发

```swift
protocol Greeter { func hello() }

extension Greeter {
    func hello() { print("default hello") }   // 协议扩展中的实现是静态派发
}

struct A: Greeter {}
struct B: Greeter { func hello() { print("B hello") } }

let list: [Greeter] = [A(), B()]
list.forEach { $0.hello() }   // default hello / B hello（存在类型走协议见证表）
```

关键点：协议扩展里的方法不会像协议要求那样参与动态派发。若子类型只在扩展里“覆盖”方法，通过协议类型调用时仍走默认实现——这是高频陷阱。

```swift
protocol P { func run() }
extension P { func run() { print("P.run") } }
struct S: P { func run() { print("S.run") } }   // 这是满足协议要求，动态派发

struct T: P {}
extension T { func run() { print("T.run") } }   // 只是重载，不参与动态派发

let p: P = T()
p.run()   // 输出 P.run
```

### 5.2 泛型与存在类型

```swift
// 泛型：编译期特化，性能好，可静态派发
func firstOf<T>(_ items: [T]) -> T? { items.first }

// 存在类型：运行时装箱，灵活但有开销
let anyGreeter: any Greeter = A()

// some：不透明类型，调用方只知道满足某协议
func makeGreeter() -> some Greeter { A() }
```

选择建议：对外 API 需要隐藏具体类型时用 `some`；需要异构集合时用 `any`；内部高频调用优先泛型。

## 6. Optional 与错误处理

```swift
// 可选链 + 默认值
let name = user?.profile?.nickname ?? "匿名"

// guard 提前返回，降低嵌套
func load(_ id: String?) throws -> Data {
    guard let id, !id.isEmpty else { throw LoadError.invalidID }
    return try fetch(id)
}

// Result 适合异步回调
func fetchAsync(_ id: String, completion: @escaping (Result<Data, Error>) -> Void) {}
```

要点：`try?` 会吞掉错误类型，排查线上问题时优先保留错误分支；`as!`、`try!`、强制解包只应在不变量已被证明时使用。

## 7. 属性包装器与访问控制（速览）

```swift
@propertyWrapper
struct Clamped {
    private var value: Int
    private let range: ClosedRange<Int>
    init(wrappedValue: Int, _ range: ClosedRange<Int>) {
        self.range = range
        self.value = min(max(wrappedValue, range.lowerBound), range.upperBound)
    }
    var wrappedValue: Int {
        get { value }
        set { value = min(max(newValue, range.lowerBound), range.upperBound) }
    }
}

struct Progress { @Clamped(0...100) var percent: Int = 0 }
```

访问控制从宽到严：`open`（可跨模块继承/重写）> `public` > `internal`（默认）> `fileprivate` > `private`。模块化设计中，跨模块暴露面应尽量小。

## 8. 概念精讲

### 8.1 Swift 为什么把值语义放在中心位置

多数面向对象语言默认「对象即引用」，Swift 反过来：标准库的集合、字符串、日期、错误类型几乎都是结构体，只有需要身份和继承时才用类。这不是风格偏好，而是为了降低两类长期成本。

第一类是**共享可变状态的推理成本**。一个类实例被传进五个模块后，任何一处修改都可能影响其他调用方，排查问题必须追溯全部持有者。值类型在语义上「传出去就是独立的」，调用方只需要看自己手里的副本，心智负担显著降低。第二类是**并发安全成本**。跨线程共享可变引用必须加锁或做隔离；值类型天然不共享，只要内部成员也是值类型，就可以安全地跨并发边界传递——这正是 `Sendable` 约束能被广泛满足的基础。

代价是复制。所以 Swift 用 Copy-on-Write 把「语义上的复制」和「物理上的复制」拆开：赋值时只增加缓冲区的引用计数，写入前才判断是否需要真正拷贝。理解这一点，才能解释为什么「struct 传参很便宜」在多数场合成立，以及为什么某些写法会让它突然变贵。

判断用法的实用标准：**这个类型需要「身份」吗？** 需要被多处引用并观察同一份状态变化（如一个共享的下载器、一个会话），用类；只是承载数据、比较内容相等即可，用结构体。

### 8.2 ARC 实际做了什么

ARC 不是运行时垃圾回收，而是编译器在编译期插入引用计数指令。理解它的工作方式，能解释很多「看起来奇怪」的现象。

- **计数存在对象内部**：对象的引用计数与类型信息一起存放在对象头部；当计数归零，运行时调用析构并释放内存。
- **弱引用靠侧表维护**：`weak` 不能直接存指针，否则对象释放后无法安全置空。运行时维护一张弱引用表，对象析构时遍历表把所有弱引用置为 nil。这就是为什么大量 weak 引用有额外成本，也是为什么 weak 变量的读取需要保证原子性。
- **释放是同步发生的**：最后一个强引用释放时，`deinit` 立即执行、内存立即归还。这与 GC 语言不同——不存在「等回收」的不确定期，但也意味着析构里做重活会直接卡住当前线程。
- **autoreleasepool 处理临时对象峰值**：循环里产生大量临时对象时，它们要等到当前 runloop 迭代结束才释放，峰值会堆高；显式加 `autoreleasepool` 可让每轮及时释放。

循环引用的本质是**引用计数无法归零**：A 持有 B、B 持有 A，两者的计数都至少为 1，即使外部已无人使用。所以 ARC 无法自动打破环，必须由开发者把某一条边改成弱引用或无主引用，或者显式断开。

### 8.3 Copy-on-Write 的成本模型

CoW 的收益来自「读多写少」：复制只增加计数，成本接近常数；只有当多个持有者存在且有人写入时才复制。

因此它的成本模型可以概括为三点：

1. **赋值便宜，写时昂贵**。把大数组传进函数通常不复制，但函数内部一改就可能触发一次 O(n) 拷贝。
2. **唯一持有者写入是免费的**。如果缓冲区只被一个变量持有，写入直接原地进行。
3. **共享广度决定复制次数**。同一份数据被 N 处持有后，第一次写入触发一次复制，之后各自独立，不会反复复制。

实践中容易踩的坑是「在循环里反复修改一个被共享的大集合」：每次写入都可能判断出「引用不唯一」，于是复制。正确做法是先做一次独立拷贝或构造新集合，让后续写入落在唯一缓冲区上。

### 8.4 派发机制决定了什么

Swift 有三种派发方式，它们的性能与语义差别，直接解释了「协议扩展默认实现」的陷阱。

- **静态派发**：编译期确定调用目标，可直接内联，最快。泛型在特化后、`final` 方法、结构体方法都属于这类。
- **表派发**：通过类型元数据中的函数表查找实现，类的方法、满足协议要求的实现走这条路。多一层间接寻址，但支持多态。
- **消息派发**：Objective-C 运行时的方法查找，支持动态替换与 `respondsToSelector`，最灵活也最慢。

关键差异在于「什么进入了表」。只有**协议要求**的方法会被写进协议的见证表；仅仅写在协议扩展里的方法不在表中，编译器在调用点直接绑定到扩展实现。于是子类型即使在扩展里「定义同名方法」，也不会被协议类型调用命中——它只是恰好同名的一个新方法。

理解这一点，就能回答「为什么协议扩展里的默认实现有时像被忽略」：不是被忽略，而是从未参与动态派发。

### 8.5 闭包捕获的内存语义

闭包捕获的不是「值的一份拷贝」这么简单，而是取决于被捕获变量的种类：

- 捕获**局部变量**时，闭包把变量装箱到堆上并持有，因此闭包存活期间变量不会销毁。
- 捕获**对象引用**时，闭包强持有该对象，这是循环引用的主要来源。
- 使用**捕获列表**（`[weak self]`、`[x]`）可以改变捕获方式：`weak` 不持有，`x` 捕获当时的快照。

逃逸与非逃逸的区别也在此：非逃逸闭包的生命周期不超过函数调用，编译器可以避免装箱；标记 `@escaping` 后闭包可能被存储或异步执行，捕获关系被延长，泄漏风险随之上升。

因此「要不要加 `[weak self]`」不该背口诀，而要回答：闭包会被谁持有、持有多久、对象是否应该在这个时间段内存活。定时器、长生命周期回调、异步网络回调通常需要 weak；同步执行的 `map`、`forEach` 不需要。

## 9. 高频问答

**Q1：struct 一定在栈上吗？**
不一定。是否在栈上取决于编译器优化与逃逸分析；被闭包捕获、装箱为 `any`、作为 class 属性时都可能位于堆。回答重点是语义而非内存位置。

**Q2：`weak` 引用为什么必须是 `var` 且可选？**
因为对象释放后需要被置为 nil，`let` 无法修改，非可选无法表达“已释放”。

**Q3：`[weak self]` 和 `[unowned self]` 在异步回调里怎么选？**
回调可能在对象释放后触发，选 `weak`；只有在确定持有者生命周期覆盖回调时才用 `unowned`。

**Q4：协议扩展默认实现为什么会导致 bug？**
它不参与动态派发，子类型在扩展中“重写”不会被协议类型调用命中，容易造成行为与预期不符。

**Q5：如何证明一次内存优化有效？**
固定复现路径，对比 deinit 次数、内存峰值、Allocations 增长曲线，并在目标机型上回归。
