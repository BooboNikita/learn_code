# iOS 启动、生命周期与 RunLoop

> 对应指南第 3.1、3.2 节。启动优化和卡顿排查是 iOS 岗位的必考题，回答时要把“阶段划分 + 测量手段 + 优化手段 + 验证方式”讲完整。

## 1. 启动类型与阶段

| 类型 | 触发条件 | 特点 |
|---|---|---|
| 冷启动 Cold Launch | 进程不存在，需从零创建 | 耗时最长，优化重点 |
| 热启动 Warm Launch | 进程仍在，从后台回到前台 | 主要受状态恢复与首屏刷新影响 |
| 恢复 Resume | 有保存的界面状态 | 需处理数据过期与刷新 |

冷启动阶段划分（面试按这个讲）：

1. **pre-main**：加载可执行文件、动态链接库、符号绑定、Objective-C 运行时初始化（类/分类注册、`+load`、静态初始化器）。
2. **main 之后到首帧**：`UIApplicationMain`、AppDelegate/SceneDelegate 回调、根视图控制器构建、首屏布局与绘制。
3. **首帧之后到可交互**：首屏数据加载、图片解码、列表填充、用户可操作。

### 1.1 启动耗时测量

- Xcode 环境变量 `DYLD_PRINT_STATISTICS`（或 `DYLD_PRINT_STATISTICS_DETAILS`）看 pre-main 耗时构成。
- Instruments 的 App Launch 模板、Time Profiler、System Trace 定位主线程阻塞。
- 代码埋点：在 `main`、`application(_:didFinishLaunchingWithOptions:)`、首帧回调（如 `CATransaction` completion 或首屏 `viewDidAppear`）打时间戳。

```swift
enum LaunchMetrics {
    static var t0 = CFAbsoluteTimeGetCurrent()

    static func mark(_ name: String) {
        let now = CFAbsoluteTimeGetCurrent()
        print("[launch] \(name): \(String(format: "%.1f", (now - t0) * 1000)) ms")
    }
}

// 在 main.swift 或 @main 入口最前
// LaunchMetrics.t0 = CFAbsoluteTimeGetCurrent()

// 首帧渲染完成
// CATransaction.setCompletionBlock { LaunchMetrics.mark("first-frame") }
```

> 指标口径必须先定义清楚：是“进程创建到首帧”，还是“点击图标到可交互”。两者差异很大，面试时说明口径比报数字更重要。

## 2. 生命周期

### 2.1 App 与 Scene 生命周期

| 回调 | 触发时机 | 常见职责 |
|---|---|---|
| `application(_:didFinishLaunchingWithOptions:)` | 进程启动完成 | 轻量初始化、注册、日志 |
| `scene(_:willConnectTo:options:)` | 场景建立 | 构建窗口与根控制器 |
| `sceneWillEnterForeground` | 进入前台前 | 恢复刷新、重连 |
| `sceneDidBecomeActive` | 已活跃 | 恢复动画、传感器 |
| `sceneWillResignActive` | 即将失活 | 暂停动画、保存草稿 |
| `sceneDidEnterBackground` | 已进后台 | 释放资源、保存状态 |
| `sceneDidDisconnect` | 场景销毁 | 清理该场景资源 |

要点：
- 多窗口场景下不要假设只有一个 UIWindow。
- 后台前必须尽快释放大内存（模型、图片缓存），否则可能被系统终止。
- `didFinishLaunching` 里不要做重活，这是启动优化第一刀。

### 2.2 视图控制器生命周期

```swift
final class DetailViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        setupUI()          // 只做一次：视图层级、约束
    }

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        refreshIfNeeded()  // 每次出现：刷新可见数据
    }

    override func viewDidLayoutSubviews() {
        super.viewDidLayoutSubviews()
        // 布局后调整，注意会多次调用，避免重复重活
    }

    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        cancelPendingWork()  // 离开时取消任务
    }

    private func setupUI() {}
    private func refreshIfNeeded() {}
    private func cancelPendingWork() {}
}
```

常见错误：在 `viewDidLoad` 里读 `view.bounds`（此时约束未生效）、在 `viewDidLayoutSubviews` 里触发新的布局导致循环、在 `viewWillAppear` 里重复注册通知。

## 3. RunLoop

### 3.1 作用与结构

RunLoop 是事件循环：有事件时唤醒处理，无事件时休眠以省电。核心要素：

- **Source**：输入源（端口、自定义源），分 source0（需手动唤醒）与 source1（内核唤醒）。
- **Timer**：定时源，受 RunLoop 模式影响。
- **Observer**：监听进入/退出/休眠/唤醒等阶段。
- **Mode**：`default`、`tracking`（滚动时）、`common`（被标记为 common 的模式集合）。

关键结论：**滚动时主线程 RunLoop 处于 `UITrackingRunLoopMode`，默认模式下注册的 Timer 不会触发**。解决方式是把 Timer 加入 `.common`：

```swift
let timer = Timer(timeInterval: 1, repeats: true) { _ in
    print("tick")
}
RunLoop.main.add(timer, forMode: .common)   // 滚动时也能触发
```

### 3.2 卡顿检测原理

思路：在主线程 RunLoop 注册 observer，监控“开始处理任务”到“任务结束”的间隔；超过阈值则采样调用栈。

```swift
final class LagMonitor {
    private var observer: CFRunLoopObserver?
    private var start: CFAbsoluteTime = 0
    private let threshold: CFTimeInterval = 0.1   // 100ms

    func start() {
        let observer = CFRunLoopObserverCreateWithHandler(
            kCFAllocatorDefault,
            CFRunLoopActivity.beforeSources.rawValue | CFRunLoopActivity.afterWaiting.rawValue,
            true, 0
        ) { [weak self] _, activity in
            guard let self else { return }
            if activity == .afterWaiting {
                self.start = CFAbsoluteTimeGetCurrent()
            } else if activity == .beforeSources {
                let cost = CFAbsoluteTimeGetCurrent() - self.start
                if cost > self.threshold {
                    print("[lag] \(Int(cost * 1000)) ms")
                    // 此处可采集主线程调用栈（需第三方或信号量方案）
                }
            }
        }
        self.observer = observer
        CFRunLoopAddObserver(CFRunLoopGetMain(), observer, .commonModes)
    }

    func stop() {
        if let observer { CFRunLoopRemoveObserver(CFRunLoopGetMain(), observer, .commonModes) }
        observer = nil
    }
}
```

要点：
- 阈值要结合业务（一般 100–200ms 视为明显卡顿）。
- 线上采集调用栈需要符号化与聚合，避免上报量爆炸。
- 监控本身要轻量，否则自己成为卡顿源。

### 3.3 RunLoop 与定时器精度

- Timer 不保证精确，受 RunLoop 忙碌程度与模式影响。
- 需要高精度计时用 `DispatchSourceTimer`（`DispatchSource.makeTimerSource`）。
- 后台或锁屏后定时器可能被挂起，不能用于关键业务计时。

```swift
let source = DispatchSource.makeTimerSource(queue: .global())
source.schedule(deadline: .now(), repeating: .milliseconds(100), leeway: .milliseconds(10))
source.setEventHandler { /* work */ }
source.resume()
```

## 4. 前后台与状态恢复

- 进入后台前保存必要状态（草稿、滚动位置、待提交操作）。
- 恢复时校验数据时效，避免展示过期内容。
- 后台任务使用 `beginBackgroundTask` 争取有限时间完成收尾，超时前必须调用 `endBackgroundTask`。

```swift
final class BackgroundTask {
    private var id: UIBackgroundTaskIdentifier = .invalid

    func run(_ work: @escaping () -> Void) {
        id = UIApplication.shared.beginBackgroundTask { [weak self] in
            self?.end()          // 系统即将回收，必须尽快结束
        }
        DispatchQueue.global().async {
            work()
            self.end()
        }
    }

    private func end() {
        guard id != .invalid else { return }
        UIApplication.shared.endBackgroundTask(id)
        id = .invalid
    }
}
```

## 5. 启动优化清单

| 方向 | 具体做法 | 验证方式 |
|---|---|---|
| 减少动态库 | 合并/移除无用 framework，优先静态链接 | pre-main 耗时对比 |
| 延迟初始化 | 非首屏 SDK、数据库迁移延后 | 首帧时间对比 |
| 合并 +load | 用 `+initialize` 或显式注册替代 | 符号加载耗时 |
| 减少主线程 I/O | 配置、缓存读取移到后台 | Time Profiler 主线程占用 |
| 首屏轻量化 | 骨架屏、懒加载非首屏视图 | 首帧到可交互时间 |
| 资源优化 | 压缩图片、按需加载 | 包体与解码耗时 |

反例提醒：把所有初始化改成异步但未处理依赖顺序，导致首屏空数据或偶现崩溃——优化必须保证功能正确。

## 6. 概念精讲

### 6.1 pre-main 阶段具体在做什么

从进程创建到 `main` 函数被调用，系统要完成一连串准备工作，这些工作构成启动中最难优化的一段，因为它发生在你的代码运行之前。

- **加载可执行文件与依赖库**：内核创建进程、建立地址空间，动态链接器（dyld）把主二进制与依赖的动态库映射进内存。动态库越多，这一步越久——这是「减少动态库」能优化启动的原因。
- **符号绑定与重定位**：把外部符号引用解析到实际地址。符号越多、依赖越复杂，绑定成本越高。
- **Objective-C 运行时初始化**：注册所有类与分类，构建方法列表与协议表。类数量庞大时，这部分开销不可忽略。
- **调用 `+load` 与静态初始化器**：`+load` 在每个类加载时执行，顺序敏感且无法控制；C/C++ 的全局对象构造也在此阶段。它们的共同问题是「你无法延迟，也无法并行」。
- **执行 `main`**：进入 `UIApplicationMain`，开始应用生命周期。

优化的核心思路不是「让这些变快」，而是**减少进入这段流程的东西**：合并动态库、移除无用依赖、把 `+load` 里的注册改为按需注册、避免重量级全局单例在此时构造。

### 6.2 RunLoop 为什么需要休眠

主线程不能空转。如果它一直循环检查「有没有事件」，会持续占用 CPU 并耗电；如果它阻塞在某个等待点，又无法响应新事件。RunLoop 的设计正是为了同时满足这两点。

它的结构可以理解为：维护一组事件源（输入源、定时器、观察者），当没有待处理事件时，通过内核的 mach port 进入**休眠**——线程被真正挂起，不消耗 CPU；当有事件到达（触摸、网络回调、定时器到期、其他线程唤醒），内核唤醒该端口，RunLoop 重新运行，分发事件给对应处理者，处理完再次判断是否休眠。

这解释了若干现象：界面静止时 CPU 占用应当很低；后台线程若不启动 RunLoop，其定时器不会触发；主线程被长任务占用时，事件堆积在队列里无法分发，直到任务结束——用户感知就是「点了没反应」。

### 6.3 模式切换为什么会让定时器「消失」

RunLoop 一次只运行在一个模式下。模式是一组被监听的事件源的集合，切换模式等于换了一套监听清单。

系统为滚动专门定义了 tracking 模式：用户手指拖动列表时，主线程切到该模式，优先保证滚动的帧率与响应。此时 `default` 模式下的定时器不在当前监听清单里，自然不会触发——它不是被取消，只是暂时不被观察。

把定时器加入 `common` 模式可以解决，因为 `common` 是一组被标记为「公共」的模式集合，tracking 与 default 都在其中。这也提示了一个更普遍的设计原则：**任何依赖主线程定时触发的逻辑，都要考虑模式切换的影响**（动画、轮播、倒计时都可能受影响）。

### 6.4 卡顿的物理含义

屏幕以固定频率刷新（60Hz 约每 16.7ms 一帧，120Hz 约 8.3ms）。每一帧内，应用要完成布局、绘制、提交，渲染服务要完成合成与显示。如果某一环超出预算，这一帧就错过显示时机，用户看到的是同一画面多停留一帧——连续发生就是「卡顿」。

因此卡顿有两个层面的原因：

- **主线程超时**：布局、绘制、业务逻辑、同步 I/O、锁等待占满预算。这是最常见的原因，也是 RunLoop 监控能捕捉的部分。
- **渲染服务超时**：图层过于复杂、离屏渲染过多、纹理过大，导致合成阶段跟不上。这类问题在主线程看起来「很快」，但依然掉帧。

区分这两者的意义在于：前者优化代码，后者优化图层结构。用 Core Animation 工具看帧耗时与离屏，用 Time Profiler 看主线程热点，是两个不同的入口。

### 6.5 生命周期为什么被拆成这么多回调

初看这些回调冗余：`viewDidLoad`、`viewWillAppear`、`viewDidAppear`、`viewWillDisappear`、`viewDidDisappear`，加上 `viewWillLayoutSubviews`、`viewDidLayoutSubviews`。它们的存在是为了把「一次性准备」「每次出现」「布局完成」这三类语义分开。

- 一次性准备（构建视图、绑定依赖）放在 `viewDidLoad`，避免重复执行。
- 每次可见时的刷新（拉取最新数据、启动动画）放在 `viewWillAppear`/`viewDidAppear`，因为页面可能被多次展示。
- 依赖最终尺寸的操作（圆角、渐变、路径）放在布局回调之后，因为此时约束才求解完成。

混用的后果很具体：在 `viewDidLoad` 读 frame 得到旧值；在 `viewWillAppear` 里注册通知导致重复注册；在 `viewDidLayoutSubviews` 里触发新布局导致循环。理解每个回调的「保证」与「时机」，比记住调用顺序更有用。

## 7. 高频问答

**Q1：冷启动 pre-main 时间过长，你会怎么查？**
开 `DYLD_PRINT_STATISTICS` 看动态库加载、重定位、初始化耗时；排查无用动态库、大量 `+load`、全局 C++ 静态对象、巨型二进制。

**Q2：为什么滚动时 Timer 不触发？**
主线程 RunLoop 切到 tracking 模式，默认模式下的 Timer 不参与调度；加入 `.common` 模式可解决。

**Q3：卡顿监控为什么常用 RunLoop 而不是 FPS？**
FPS 只能反映渲染帧率，无法定位主线程阻塞原因；RunLoop 监控能捕捉主线程被占用的区间，配合调用栈采样可定位具体代码。

**Q4：`viewDidLoad` 里拿到的 frame 为什么不准？**
此时视图尚未完成布局，约束未求解；应在 `viewDidLayoutSubviews` 或之后获取，且注意该方法会多次调用。

**Q5：如何在后台安全释放内存？**
在 `sceneDidEnterBackground` 释放可重建缓存与模型实例，保留恢复所需最小状态；回到前台按需重新加载。
