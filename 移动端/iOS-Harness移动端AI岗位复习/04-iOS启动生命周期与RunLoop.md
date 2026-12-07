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

## 6. 高频问答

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
