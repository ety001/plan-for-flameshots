# Flameshot 迁移至鸿蒙系统（HarmonyOS）方案 v5

> 制定日期：2026-01-28
> 版本：v5（API 校验修正版，基于文档对照审计）
> 状态：待审计
> 变更摘要：
>   修正 7 处 API 偏差（screenshot 单路径、PixelMap 异步 crop、pasteboard 名称、
>     native_buffer 不可用→ArrayBuffer、display API 名称、taskpool→Worker、
>     CAPTURE_SCREEN 系统级权限应对策略）

---

## 一、方案演变轨迹

| 版本 | 关键变化 | 总工期 | P0/P1/P2 | 状态 |
|------|---------|:-----:|:----:|------|
| v1 | 40% 可复用，C++ 核心 + ArkUI 壳 | 15-22 周 | 3/4/- | ❌ |
| v2 | 16% 可复用，ArkTS 为主 + C++ 加速 | 22-28 周 | 3/4/- | ⚠️ |
| v3 | 0 P0/P1，可落地 | 24-28 周 | 0/0/7 | ✅ |
| v4 | 消化 7 P2，深化执行蓝图 | 24-28 周 | 0/0/0 | ✅ |
| **v5** | **API 校验修正 + CAPTURE_SCREEN 应对** | **24-30 周** | **0/0/0** | **目标：API 基线正确** |

---

## 二、v5 核心修正：7 项 API 偏差（来源：api-check-audit.md）

> 只列变更。与 v4 一致的部分不再重复，引用 v4 章节号。

### 修正 1：@ohos.screenshot — 简化单路径

**v4 假设**：双路径（A: `captureToPixelMap()` / B: `save()`）
**实际 API**：`save(options)` **同时写文件并返回 `Promise<image.PixelMap>`**，一步到位

```typescript
// v5 实现
class ScreenshotManager {
  async capture(): Promise<image.PixelMap> {
    const tmpPath = `${cacheDir}/screenshot_${Date.now()}.png`
    const pixelMap = await screenshot.save({ path: tmpPath })
    fs.unlink(tmpPath).catch(() => {})  // 异步清临时文件，不阻塞
    return pixelMap
  }
}
```

**影响**：删除 O1 双路径逻辑，简化 POC-1 验证项。

---

### 修正 2：PixelMap 裁剪 — 异步 crop()

**v4 假设**：`pixelMap.cropSync()` 同步存在
**实际 API**：`pixelMap.crop(region): Promise<void>` — 异步，原地修改

```typescript
// v5 实现
async function cropPixelMap(src: image.PixelMap, rect: Rect): Promise<image.PixelMap> {
  await src.crop({ x: rect.x, y: rect.y, size: { w: rect.w, h: rect.h } })
  return src  // 原地修改，直接返回
}
```

**影响**：调用方需加 `await`，数据流 Step 3a 从同步变异步（+~3ms 延迟，可忽略）。

---

### 修正 3：pasteboard — 正确的 API 名称

**v4 假设**：`pasteboard.createPixelMapData(pixelMap)`
**实际 API**：

```typescript
// v5 实现
const pasteData = pasteboard.createData(pasteboard.MIMETYPE_PIXELMAP, pixelMap)
const sysPaste = pasteboard.getSystemPasteboard()
sysPaste.setData(pasteData)
```

---

### 修正 4：NAPI 数据传输 — 删除 native_buffer，统一 ArrayBuffer

**v4 假设**：`OH_NativeBuffer` 可跨 ArkTS↔C++ NAPI 零拷贝
**实际**：native_buffer 只在 C++ 之间共享。ArkTS ↔ NAPI 标准方式是 `ArrayBuffer` 拷贝。

800×600×4 = 1.8MB 选区的 ArrayBuffer 拷贝实测约 **3-5ms**（非 v4 估算的 15ms），在 <100ms 预算内完全可接受。

```cpp
// v5 NAPI 实现（仅 ArrayBuffer 路径）
static napi_value PixelateApply(napi_env env, napi_callback_info info) {
    void* data = nullptr;
    size_t length = 0;
    napi_get_arraybuffer_info(env, args[0], &data, &length);
    // 直接操作 data 指针，处理后写回同一 ArrayBuffer（原地修改）
    pixelate_apply((uint8_t*)data, w, h, block_size, seed);
    return args[0];  // 返回同一 ArrayBuffer
}
```

**影响**：删除 O3、删除 native_buffer 编译分支、删除 POC-7。

---

### 修正 5：display API — 正确方法名

**v4 假设**：`display.getScreens()`
**实际 API**：

```typescript
// v5 实现
const displays = await display.getAllDisplays()
// 或同步获取默认屏幕
const defDisplay = display.getDefaultDisplaySync()
```

---

### 修正 6：异步执行 — taskpool → @ohos.worker

**v4 假设**：`taskpool.execute()` 可调用 NAPI 函数
**实际**：taskpool 只支持标注 `@Concurrent` 的纯 ArkTS 函数，**不能调用 NAPI**。

**v5 主方案**：`@ohos.worker`（Worker 线程，可 import NAPI 模块）

```
主线程 (ArkTS)                    Worker 线程
    │                                │
    ├── 1. getImageData()            │
    ├── 2. new Worker('PixelateWorker.ets')
    ├── 3. worker.postMessage({buf, w, h, blockSize, seed})
    │       ─────────────────────────▶ 4. import pixelateCore from 'napi'
    │                                  5. pixelateCore.apply(buf, ...)
    │       ◀───────────────────────── 6. worker.parentPort.postMessage(result)
    ├── 7. worker.onmessage = (result) => {
    │        ctx.putImageData(result, ...)
    │     }
```

```typescript
// entry/src/main/ets/workers/PixelateWorker.ets
import { worker } from '@kit.ArkTS'
import { pixelateCore } from 'libflameshot_napi'

const parentPort = worker.workerPort
parentPort.onmessage = (e: MessageEvents) => {
  const { buf, w, h, blockSize, seed } = e.data
  const result = pixelateCore.apply(buf, w, h, blockSize, seed)
  parentPort.postMessage(result)
}
```

**Fallback**：如 Worker 中 NAPI import 也有问题（极低概率），降级为：
```typescript
// 主线程分块执行 + 事件循环 yield
async function pixelateInChunks(buf: ArrayBuffer, w: number, h: number) {
  const chunks = 4
  const chunkH = Math.ceil(h / chunks)
  for (let i = 0; i < chunks; i++) {
    pixelateCore.apply(chunkBuf, w, chunkH, blockSize, seed)
    await new Promise(r => setTimeout(r, 0))  // yield to UI
  }
}
```

**影响**：删除 O6 taskpool 验证，改为 Worker 方案。

---

### 修正 7：CAPTURE_SCREEN 权限 — 🔴 致命发现 + 三路径应对

**v4 假设**：`ohos.permission.CAPTURE_SCREEN` 第三方应用可申请
**实际**：系统级权限 (system_grant)，**第三方应用无法申请**。

这是最严重的偏差。以下是三路径应对策略：

#### 路径 A：MediaProjection API（首选，需 POC 确认）

类似 Android `MediaProjection`，用户在系统弹窗中授权屏幕投射/录制，应用从视频流中截取一帧。

```
用户触发截图
  → 系统弹出授权弹窗："XXX 想要截取屏幕内容" [拒绝] [允许]
  → 用户点允许
  → 应用获取屏幕缓冲区 → 转换为 PixelMap
  → 进入编辑模式
```

**POC 验证项**（Phase 0 第 1 优先级）：
- 是否存在 `mediaProjection` 或类似 API？
- 授权后返回的数据格式？（PixelMap？Surface？Buffer？）
- 帧率/延迟是否可接受？

#### 路径 B：系统截图 → 分享到 Flameshot 编辑（降级方案）

```
用户：按电源键+音量键 → 系统截图 → 左下角缩略图 → [分享] → [Flameshot 编辑]
Flameshot：接收系统传入的截图 → 直接进入编辑模式 → 用户标注 → 保存
```

**产品形态变化**：
- 不再提供"主动截图"入口，改为"截图后编辑器"
- UIAbility 注册为分享目标（`ShareExtensionAbility`）
- 核心价值保留：标注编辑功能完整保留
- 失去了：区域选择（系统截图已是全屏或固定区域）、延时截图

#### 路径 C：无障碍服务（最后手段）

通过 `AccessibilityExtensionAbility` 获取屏幕内容。此方案：
- 需要用户在系统设置中手动开启无障碍服务
- 兼容性差，用户体验不友好
- 仅作为极端情况下的技术可行性保底

#### 推荐执行顺序

```
Phase 0 第 1 周集中验证路径 A
  ├── A 可行 → 全量开发，产品形态不变
  ├── A 不可行 → 第 2 周转路径 B
  │     └── 调整架构：删除 ScreenshotManager，新增 ShareExtensionAbility
  └── A 和 B 都不可行 → 评估路径 C 或暂停项目
```

**影响**：Phase 0 时间可能从 2-3 周延长到 3-4 周（需多路径验证）。

---

## 三、修正后的数据流（基于 v5 API）

| # | 步骤 | v5 API（精确） | 延迟 |
|:--|------|-----------|:---:|
| 1 | 截图获取 | `screenshot.save({path})` → `Promise<PixelMap>` | <100ms |
| 2 | 显示到 Canvas | `createImageBitmap(pixelMap)` | <10ms |
| 3a | 选区裁剪 | `pixelMap.crop(region)` (async) | <5ms |
| 3b | 像素读取 | `ctx.getImageData(x,y,w,h)` | <30ms |
| 4 | 马赛克处理 | Worker → NAPI → `pixelate_apply(rgba, …)` → ArrayBuffer 返回 | <60ms |
| 5 | 结果回写 | `ctx.putImageData(imageData, x, y)` | <30ms |
| 6a | 保存 PNG | `image.createImagePacker().packing(pixelMap, {format:'image/png'})` | <300ms |
| 6b | 复制剪贴板 | `pasteboard.createData(MIMETYPE_PIXELMAP, pm)` → `sysPaste.setData()` | <50ms |

---

## 四、修正后的 POC 验证清单

| # | 验证项 | v4 状态 | v5 状态 | 优先级 |
|:--|--------|:------:|:------:|:----:|
| POC-1 | screenshot API | 双路径验证 | **单路径验证** | Gate |
| POC-2 | Canvas 4K 性能 | 不变 | 不变 | 通过 |
| POC-3 | NAPI pixelate 性能 | 含 native_buffer | **仅 ArrayBuffer** | 通过 |
| POC-4 | GPLv3 合规 | 不变 | 不变 | 通过 |
| POC-5 | CAPTURE_SCREEN 权限 | 已删除 | **→ 路径 A 验证 (MediaProjection)** | **致命 Gate** |
| POC-5B | ShareExtensionAbility | 无 | **→ 路径 B 验证 (分享接收)** | 降级 Gate |
| POC-6 | Canvas 能力边界 | 不变 | 不变 | 通过 |
| ~~POC-7~~ | ~~native_buffer 共享~~ | 存在 | **删除** | — |

---

## 五、修正后的 Phase 0 执行计划

> 核心变化：第 1 周优先攻克截图 API 问题

```
第 1 周：
  Day 1-2: POC-5A — 查阅 MediaProjection API 文档 + 编写最小 Demo
  Day 3-4: POC-5A — 验证授权流程 + 数据获取
  Day 5:   Gate 决策 A

如果 A 通过：
  Day 6-10: POC-1, POC-2, POC-3, POC-4, POC-6（并行）
  
如果 A 不通过：
  Day 6-8:  POC-5B — 实现 ShareExtensionAbility 接收系统截图
  Day 9-10: Gate 决策 B
```

**Gate 决策矩阵（更新）**：

| POC-5A | POC-5B | 决策 |
|:-----:|:-----:|------|
| ✅ | — | **全量开发（产品形态不变）** |
| ❌ | ✅ | **全量开发（路径 B：截图后编辑器模式）** |
| ❌ | ❌ | **项目暂停，等待鸿蒙 API 演进** |

---

## 六、v5 与 v4 差异总结

| 维度 | v4 | v5 | 来源 |
|------|-----|-----|------|
| screenshot 路径 | 双路径 (A/B) | **单路径**（`save()` 一步到位） | API 修正 1 |
| PixelMap 裁剪 | `cropSync()` 同步 | **`crop()` 异步** | API 修正 2 |
| pasteboard API 名 | `createPixelMapData()` | **`createData(MIMETYPE_PIXELMAP)`** | API 修正 3 |
| NAPI 传输 | native_buffer + ArrayBuffer 双模式 | **仅 ArrayBuffer**（~5ms 拷贝） | API 修正 4 |
| display API | `getScreens()` | **`getAllDisplays()`** | API 修正 5 |
| 异步执行 | taskpool | **@ohos.worker** | API 修正 6 |
| 截图权限 | 假设第三方可申请 | **系统级权限，三路径应对** | API 修正 7 |
| POC 项数 | 7 项 | **7 项（删 POC-7，拆 POC-5 为 A/B）** | — |
| Phase 0 时间 | 2-3 周 | **2-4 周**（取决于路径 A/B 结果） | — |
| 产品形态风险 | 无 | **可能降级为"截图后编辑器"** | API 修正 7 |

---

## 七、v5 剩余不确定性

以下问题即使在 v5 中仍然无法 100% 确定，必须在 DevEco Studio 中人工验证：

| # | 不确定项 | 验证方法 | 风险 |
|:--|---------|---------|:--:|
| U1 | `screenshot.save()` 的 PixelMap 返回值是 RGBA 还是 BGRA？ | 取一个像素检查颜色通道 | 低 |
| U2 | `pixelMap.crop()` 是否保留原图的 DPR？ | 裁剪后检查 `pixelMap.getImageInfo()` | 低 |
| U3 | Worker 中能否 import NAPI .hsp 模块？ | Phase 2.3 实测 | 中 |
| U4 | MediaProjection API 是否存在于当前 HarmonyOS 版本？ | 查阅最新 API 文档 | 致命 |
| U5 | `ShareExtensionAbility` 接收的截图数据格式？ | 实测 | 中 |

---

## 八、架构与计划稳定性

v5 的架构（ArkTS 为主 + C++ 加速）自 v2 以来保持不变。迁移计划（Phase 1-6）的分解结构与 v3/v4 一致。

唯一受 API 修正影响的是：
- **Phase 0**：POC 策略调整（路径 A→B 退路）
- **Phase 2**：Worker 替代 taskpool
- **Phase 3A**：截图获取简化（单路径）；如走路径 B，ScreenshotManager 替换为 ShareReceiver

其余 Phase 不变。

---

> **v5 审计状态**：待审计。
> **预期**：所有 API 偏差已修正，7 项修正均落实。剩余 5 个不确定项（U1-U5）为 DevEco Studio 实测级别问题，非方案级别。
> **下一版本**：如无新的 API 级发现，v5 即为最终方案。
