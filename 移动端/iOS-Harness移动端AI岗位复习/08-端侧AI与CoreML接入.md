# 端侧 AI 与 Core ML 接入

> 对应指南第 6 章，这是本岗位的核心差异化模块。回答这类问题要能画出链路、拆出耗时、说明降级，而不是只说“用了 Core ML”。

## 1. 端侧、云端与混合

### 1.1 决策框架

| 判断维度 | 倾向端侧 | 倾向云端 |
|---|---|---|
| 数据敏感度 | 高，不便出端 | 低，可上传 |
| 实时性 | 要求低延迟、离线可用 | 可接受网络往返 |
| 模型规模 | 小到中等，可压缩 | 大模型、频繁更新 |
| 设备覆盖 | 目标设备能力可满足 | 需覆盖低端设备 |
| 成本 | 前期研发高、运行成本低 | 按调用付费、服务端成本 |
| 迭代速度 | 受发版约束 | 服务端可快速更新 |

### 1.2 混合方案

常见形态：端侧做预处理/轻量模型，云端做精排/大模型；或端侧优先，失败或低置信度时上云。

```swift
enum InferenceStrategy {
    case onDevice
    case cloud
    case hybrid
}

struct InferenceRouter {
    func decide(device: DeviceCapability, input: Input) -> InferenceStrategy {
        guard device.supportsModel else { return .cloud }
        if input.requiresHighAccuracy { return .hybrid }
        return .onDevice
    }
}

struct DeviceCapability { let supportsModel: Bool }
struct Input { let requiresHighAccuracy: Bool }
```

## 2. 推理链路拆解

```
采集/权限 → 预处理 → 模型准备(读盘/校验/加载) → 推理 → 后处理 → 渲染/持久化 → 监控
```

### 2.1 分阶段埋点

```swift
struct InferenceTrace {
    var stages: [(String, TimeInterval)] = []

    mutating func measure<T>(_ name: String, _ work: () throws -> T) rethrows -> T {
        let start = CFAbsoluteTimeGetCurrent()
        defer { stages.append((name, (CFAbsoluteTimeGetCurrent() - start) * 1000)) }
        return try work()
    }

    var summary: String {
        stages.map { "\($0.0)=\(String(format: "%.1f", $0.1))ms" }.joined(separator: ", ")
    }
}
```

面试时能说出“我的端到端 800ms 里，预处理 120ms、模型加载 300ms、推理 250ms、后处理 130ms”，比只说总耗时可信得多。

## 3. Core ML 基础

### 3.1 加载与预测

```swift
import CoreML
import Vision

final class ImageClassifier {
    private var model: VNCoreMLModel?

    func load() throws {
        let config = MLModelConfiguration()
        config.computeUnits = .all          // 允许使用 CPU/GPU/Neural Engine
        let coreModel = try MobileNetV2(configuration: config).model
        model = try VNCoreMLModel(for: coreModel)
    }

    func classify(_ pixelBuffer: CVPixelBuffer, completion: @escaping (String?) -> Void) {
        guard let model else { return completion(nil) }
        let request = VNCoreMLRequest(model: model) { request, _ in
            let top = (request.results as? [VNClassificationObservation])?.first
            completion(top?.identifier)
        }
        request.imageCropAndScaleOption = .centerCrop
        try? VNImageRequestHandler(cvPixelBuffer: pixelBuffer, options: [:]).perform([request])
    }
}
```

### 3.2 直接使用 MLModel

```swift
import CoreML

func predict(input: MLMultiArray) throws -> MLMultiArray? {
    let config = MLModelConfiguration()
    config.computeUnits = .cpuAndNeuralEngine
    let model = try MyModel(configuration: config)
    let output = try model.prediction(input: input)
    return output.featureValue(for: "output")?.multiArrayValue
}
```

要点：
- `computeUnits` 的选择影响性能与兼容性，需在目标设备实测。
- 模型输入类型（`MLMultiArray`、`CVPixelBuffer`、`MLFeatureValue`）决定预处理成本。
- 首次预测包含额外初始化开销，性能测量要区分首次与后续。

### 3.3 模型转换与约束

- 通常由训练侧导出（如通过 coremltools 转换），客户端只负责集成。
- 关注：输入形状是否固定、是否支持动态尺寸、算子是否被支持、量化后的精度变化。
- 模型体积直接影响包体或下载量，需评估是否走按需下载。

## 4. 模型管理与生命周期

### 4.1 状态机

```swift
enum ModelState: Equatable {
    case absent
    case downloading(progress: Double)
    case verifying
    case ready(version: String)
    case failed(reason: String)
}

actor ModelManager {
    private(set) var state: ModelState = .absent
    private var loaded: AnyObject?

    func prepare(version: String) async throws {
        state = .downloading(progress: 0)
        let url = try await download(version: version)      // 下载
        state = .verifying
        try verify(url)                                      // 校验完整性
        loaded = try load(url)                               // 加载
        state = .ready(version: version)
    }

    func unload() {
        loaded = nil
        state = .absent
    }

    private func download(version: String) async throws -> URL { URL(fileURLWithPath: "/tmp/m") }
    private func verify(_ url: URL) throws {}
    private func load(_ url: URL) throws -> AnyObject { NSObject() }
}
```

设计要点：
- 模型应支持版本共存与回滚，升级失败可回退旧版本。
- 校验（哈希/签名）避免损坏或篡改的模型被加载。
- 加载放在后台，避免阻塞主线程。
- 内存警告或进入后台时可卸载，再次使用重新加载。

### 4.2 按需下载

```swift
final class ModelDownloader: NSObject, URLSessionDownloadDelegate {
    private var progressHandler: ((Double) -> Void)?

    func download(from url: URL, progress: @escaping (Double) -> Void) async throws -> URL {
        progressHandler = progress
        let session = URLSession(configuration: .default, delegate: self, delegateQueue: nil)
        let (tmp, _) = try await session.download(from: url)
        let dest = FileManager.default.temporaryDirectory.appendingPathComponent("model.mlmodelc")
        try? FileManager.default.removeItem(at: dest)
        try FileManager.default.moveItem(at: tmp, to: dest)
        return dest
    }

    func urlSession(_ session: URLSession, downloadTask: URLSessionDownloadTask,
                    didWriteData bytesWritten: Int64, totalBytesWritten: Int64,
                    totalBytesExpectedToWrite: Int64) {
        guard totalBytesExpectedToWrite > 0 else { return }
        progressHandler?(Double(totalBytesWritten) / Double(totalBytesExpectedToWrite))
    }
}
```

注意：大文件下载要处理断点续传、磁盘空间不足、后台下载与应用被杀后的恢复。

## 5. 性能优化

### 5.1 优化顺序

1. 建立基线：首次/后续加载、单次推理、端到端、内存峰值、发热。
2. 定位瓶颈阶段（用 2.1 的埋点）。
3. 低风险优化：模型复用、输入降采样、减少格式转换、合并后处理。
4. 中等风险：并发控制、执行设备调整、缓存中间结果。
5. 高风险：量化/剪枝/换模型，需验证精度。

### 5.2 常见优化点

| 问题 | 手段 |
|---|---|
| 首次加载慢 | 预加载、后台预热、按需下载 |
| 预处理耗时高 | 降低分辨率、避免多次像素格式转换、使用 vImage 加速 |
| 推理耗时高 | 调整 computeUnits、批处理、换轻量模型 |
| 内存峰值高 | 降采样输入、及时释放中间结果、限制并发 |
| 发热与耗电 | 限制连续推理、降低频率、后台暂停 |

```swift
// 像素缓冲区复用，避免频繁分配
final class PixelBufferPool {
    private var pool: CVPixelBufferPool?

    func make(width: Int, height: Int) -> CVPixelBuffer? {
        if pool == nil {
            let attrs: [String: Any] = [
                kCVPixelBufferPixelFormatTypeKey as String: kCVPixelFormatType_32BGRA,
                kCVPixelBufferWidthKey as String: width,
                kCVPixelBufferHeightKey as String: height
            ]
            CVPixelBufferPoolCreate(nil, nil, attrs as CFDictionary, &pool)
        }
        guard let pool else { return nil }
        var buffer: CVPixelBuffer?
        CVPixelBufferPoolCreatePixelBuffer(nil, pool, &buffer)
        return buffer
    }
}
```

### 5.3 量化与精度

- FP16/INT8 量化可显著减小体积、提升速度，但可能损失精度。
- 必须用业务验证集评估：准确率、召回、误判分布，而不只看整体指标。
- 端侧模型还要看最坏输入下的表现（长文本、超大图、极端光照）。

## 6. 任务管理与体验

### 6.1 可取消的推理任务

```swift
@MainActor
final class AISession {
    private var currentTask: Task<Void, Never>?
    private(set) var state: State = .idle

    enum State { case idle, preparing, running(progress: Double), done(String), failed(String) }

    func run(_ input: Input) {
        currentTask?.cancel()
        state = .preparing
        currentTask = Task { [weak self] in
            guard let self else { return }
            do {
                try Task.checkCancellation()
                let result = try await self.infer(input)
                guard !Task.isCancelled else { return }
                self.state = .done(result)
            } catch is CancellationError {
                self.state = .idle
            } catch {
                self.state = .failed("处理失败")
            }
        }
    }

    func cancel() { currentTask?.cancel(); currentTask = nil; state = .idle }

    private func infer(_ input: Input) async throws -> String { "" }
}

struct Input {}
```

### 6.2 流式与渐进反馈

- 文本生成类任务分段返回，先显示已生成内容，降低感知延迟。
- 图像类任务可先给低分辨率预览，再替换高清结果。
- 进度要基于真实阶段，不要用假进度条。

### 6.3 失败与降级

| 失败类型 | 处理 |
|---|---|
| 模型缺失/损坏 | 重新下载或回退内置模型 |
| 设备不支持 | 切换云端或功能不可用提示 |
| 内存不足 | 卸载缓存、降低输入规格、提示重试 |
| 超时 | 取消并提供重试 |
| 结果置信度低 | 兜底规则或请求云端精算 |

## 7. 隐私与合规

- 端侧处理是隐私优势，但模型输入仍可能被缓存或写日志，需明确生命周期。
- 不上传原始图像/音频，除非业务明确需要并获授权。
- 模型文件本身也可能泄露训练信息，敏感场景需评估。
- 结果展示需标注 AI 生成，避免误导。

## 8. 高频问答

**Q1：如何证明端侧推理比云端更适合？**
从隐私、离线可用、延迟、成本四方面给依据，并用实测数据对比端到端时延与成功率；同时说明设备覆盖与降级方案。

**Q2：模型加载 300ms 影响首屏，怎么优化？**
预加载/预热、延迟到首屏后再加载、模型常驻复用、减少模型体积、按需下载并在下载完成后启用。

**Q3：推理时内存飙高怎么定位？**
用 Instruments Allocations 看峰值来源（输入缓冲区、中间张量、模型权重），检查是否重复分配、是否未释放中间结果、是否并发多任务。

**Q4：量化后效果变差怎么办？**
先定位是哪类输入退化，评估是否可用混合精度、部分层保留高精度、或增加后处理校正；必要时回退未量化模型并优化其他环节。

**Q5：如何设计 AI 功能的线上监控？**
监控各阶段耗时分布（P50/P95）、失败率与失败类型、内存与崩溃、结果采纳率/用户反馈，按模型版本与设备型号分维度观察。
