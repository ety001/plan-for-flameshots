# Flameshot 鸿蒙迁移方案 — OpenHarmony 官方文档对照审计 + v6 修正

> 审计日期：2026-01-28
> 数据来源：`/home/ety001/workspace/oh-docs` (OpenHarmony master, API Level 20)
> 审计文件：PixelMap API、AVScreenCaptureRecorder API、权限列表、Pasteboard 指南
> 版本：合并审计 + v6 修正方案

---

## 一、逐 API 核实结果

### 1.1 截图权限 — 🔴 v5 判断错误，✅ 第三方可用

| 项目 | v5 假设 | OpenHarmony 文档 | 判定 |
|------|---------|-----------------|:--:|
| 权限名称 | `ohos.permission.CAPTURE_SCREEN` | `ohos.permission.CUSTOM_SCREEN_CAPTURE` | v5 名称偏差 |
| 权限级别 | 系统级 (system_grant) | **normal** (从 API 12 起) | **v5 错误** |
| 授权方式 | 第三方不可申请 | **user_grant**（用户弹窗授权） | **v5 错误** |
| 支持设备 | — | PC/2in1 \| Tablet \| Phone | ✅ |

**结论**：v5 的"修正 7 三路径应对"过度悲观。第三方应用**可以**申请截图权限。删除路径 A/B/C 的复杂策略，回归简单权限流程。

```typescript
// v6 权限申请
import { abilityAccessCtrl } from '@kit.AbilityKit'

const atManager = abilityAccessCtrl.createAtManager()
atManager.requestPermissionsFromUser(context, ['ohos.permission.CUSTOM_SCREEN_CAPTURE'])
  .then((data) => { /* 用户授权后截图 */ })
```

---

### 1.2 截图 API — 🔴 v5 假设模块不存在

| 项目 | v5 假设 | OpenHarmony 文档 | 判定 |
|------|---------|-----------------|:--:|
| 模块 | `@ohos.screenshot` | **未找到此模块** | v5 模块不存在 |
| 替代 | — | `@kit.MediaKit` → `AVScreenCaptureRecorder` (API 12+) | 需切换 |

**`AVScreenCaptureRecorder`** 是 OpenHarmony 的屏幕捕获方案：

```typescript
import { media } from '@kit.MediaKit'
import fileIo from '@ohos.file.fs'

const recorder = await media.createAVScreenCaptureRecorder()

// 初始化：输出到文件 (fd)
const file = fileIo.openSync('/data/storage/el2/base/haps/capture.jpg', 
  fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE)
await recorder.init({
  fd: file.fd,
  frameWidth: 1920,
  frameHeight: 1080
})

// 开始/停止录制
await recorder.startRecording()
// ... 录制 1 帧 ...
await recorder.stopRecording()
await recorder.release()
```

⚠️ **待验证**：`AVScreenCaptureRecorder` 输出的是视频流（MP4）。对于截取单帧图像，可能需要：
- 录制最短时长（1帧）→ 用 `AVImageGenerator` 提取帧
- 或者寻找 OpenHarmony 中尚未被索引的独立截图 API

**v6 建议**：POC 阶段首先验证 AVScreenCaptureRecorder 能否用于单帧截图。如不行，备选为系统截图后分享编辑（v5 路径 B）。

---

### 1.3 PixelMap API — 🟡 多处理正，crop 不存在

| API | v5 假设 | OpenHarmony 文档 | 判定 |
|-----|---------|-----------------|:--:|
| 像素格式 | RGBA 或 BGRA | **BGRA_8888**（`readPixels()` 明确标注） | ✅ 明确 |
| `readPixelsSync()` | — | **存在** (API 12+) | ✅ |
| `writePixelsSync()` | — | **存在** (API 12+) | ✅ |
| `readPixelsToBuffer()` | — | **存在** (API 7+) | ✅ |
| `writeBufferToPixels()` | — | **存在** (API 7+) | ✅ |
| `getImageInfoSync()` | — | **存在** (API 12+) | ✅ |
| `scale()` / `scaleSync()` | — | **存在** (API 9+/12+) | ✅ |
| `opacitySync()` | — | **存在** (API 12+) | ✅ |
| `crop()` / `cropSync()` | **假设存在** | **不存在**！ | 🔴 v5 错误 |
| Worker 支持 | v5 假设支持 | **明确支持**（API 11+，文档原文：PixelMap支持通过Worker跨线程调用） | ✅ 确认 |

**crop 不存在的影响**：v5 中 `pixelMap.crop(region)` 无法使用。替代方案：

```typescript
// v6 裁剪替代方案：readPixels + createPixelMap
function cropPixelMapSync(src: image.PixelMap, region: image.Region): image.PixelMap {
  // 1. 读取区域像素 (BGRA)
  const bufSize = region.size.height * region.size.width * 4
  const area: image.PositionArea = {
    pixels: new ArrayBuffer(bufSize),
    offset: 0,
    stride: region.size.width * 4,
    region: region
  }
  src.readPixelsSync(area)  // API 12+ 同步接口
  
  // 2. 从 buffer 创建新 PixelMap
  const opts: image.InitializationOptions = {
    editable: true,
    pixelFormat: image.PixelMapFormat.BGRA_8888,
    size: region.size,
    alphaType: image.AlphaType.OPAQUE
  }
  const cropped = image.createPixelMapSync(area.pixels, opts)
  return cropped
}
```

数据流 Step 3a 修正：从 `crop()` → `readPixelsSync()` + `createPixelMapSync()`，延迟约 <10ms。

---

### 1.4 Pasteboard API — 🟢 v5 基本正确

| API | v5 假设 | OpenHarmony 文档 | 判定 |
|-----|---------|-----------------|:--:|
| 创建数据 | `pasteboard.createData(MIMETYPE_PIXELMAP, pm)` | `pasteboard.createData(pasteboard.MIMETYPE_PIXELMAP, pixelMap)` | ✅ |
| 获取系统剪贴板 | `pasteboard.getSystemPasteboard()` | `pasteboard.getSystemPasteboard()` | ✅ |
| 写入 | `sysPaste.setData(pasteData)` | `systemPasteboard.setData(pasteData)` | ✅ |
| 模块来源 | — | `@kit.BasicServicesKit` | ✅ |

---

### 1.5 Worker — 🟢 v5 正确

| 项目 | v5 | 文档 | 判定 |
|------|-----|------|:--:|
| Worker 可用 | ✅ | Worker 文档存在于 `arkts-utils/` | ✅ |
| PixelMap 跨线程 | ✅ | **明确支持**：API 11+，原线程接口不可再调用 | ✅ |
| NAPI 在 Worker 中 | 待验证 (U3) | 待实测 | 待 POC |

---

## 二、关键发现汇总

| # | 发现 | v5 状态 | 严重度 | 影响 |
|:--|------|:------|:----:|------|
| F1 | `CUSTOM_SCREEN_CAPTURE` 第三方可用（normal/user_grant） | v5 认为不可用 | **致命** | 删除三路径策略，简化权限流程 |
| F2 | `@ohos.screenshot` 模块不存在于 OpenHarmony | v5 使用此模块 | **致命** | 切换为 `AVScreenCaptureRecorder` |
| F3 | PixelMap 无 crop 方法 | v5 假设 `crop()` 存在 | **高** | 改用 `readPixelsSync` + `createPixelMapSync` |
| F4 | PixelMap 颜色格式为 BGRA（非 RGBA） | v5 不确定 | 中 | C++ pixelate 引擎处理前需做通道交换 |
| F5 | PixelMap Worker 支持已确认 | v5 U3 待验证 | 低 | U3 已解决 |
| F6 | Pasteboard API 确认 | v5 正确 | — | 无变更 |
| F7 | `readPixelsSync`/`writePixelsSync` 明确可用 (API 12+) | v5 未确认 | — | 确认同步 API 可用 |

---

## 三、v6 修正清单

| # | 修正项 | v5 | v6 | 来源 |
|:--|--------|-----|-----|------|
| 1 | 截图权限 | 系统级，三路径应对 | **`CUSTOM_SCREEN_CAPTURE`，normal/user_grant** | F1 |
| 2 | 截图模块 | `@ohos.screenshot.save()` | **`media.createAVScreenCaptureRecorder()`** | F2 |
| 3 | 裁剪方法 | `pixelMap.crop(region)` | **`readPixelsSync(area)` + `createPixelMapSync(buf, opts)`** | F3 |
| 4 | 像素格式 | 不确定 | **BGRA_8888**，C++ 引擎需注意 B↔R 通道 | F4 |
| 5 | POC-5 | 三路径验证 | **单路径：CUSTOM_SCREEN_CAPTURE 权限申请** | F1 |
| 6 | POC-1 | 截图 API 验证 | **改为 AVScreenCaptureRecorder 单帧截取验证** | F2 |
| 7 | U1 (RGBA/BGRA) | 待验证 | **已确认 BGRA** | F4 |
| 8 | U2 (crop DPR) | 待验证 | **不需要了**（无 crop） | F3 |
| 9 | U3 (Worker+NAPI) | 待验证 | **部分解决**（Worker 可用，NAPI import 仍需实测） | F5 |
| 10 | U4 (MediaProjection) | 致命 Gate | **删除**（CUSTOM_SCREEN_CAPTURE 直接可用） | F1 |
| 11 | U5 (ShareExtension) | 降级 Gate | **删除**（不再需要） | F1 |

---

## 四、v6 数据流修正

| # | 步骤 | v5 | v6 | 延迟 |
|:--|------|-----|-----|:---:|
| 1 | 截图 | `screenshot.save({path})` | `AVScreenCaptureRecorder.startRecording()` → 1帧 → `stopRecording()` → 读文件为 PixelMap | <200ms* |
| 2 | 显示 | `createImageBitmap(pixelMap)` | 不变 | <10ms |
| 3a | 裁剪 | `pixelMap.crop(region)` | `readPixelsSync(area)` + `createPixelMapSync(buf, opts)` | <10ms |
| 3b | 像素读取 | `ctx.getImageData()` | 不变 | <30ms |
| 4 | 马赛克 | Worker → NAPI pixelate | **不变**（注意 BGRA→处理→BGRA） | <60ms |
| 5 | 回写 | `ctx.putImageData()` | 不变 | <30ms |
| 6a | 保存 | `ImagePacker.packing()` | 不变 | <300ms |
| 6b | 剪贴板 | `pasteboard.createData(MIMETYPE_PIXELMAP)` | 不变 | <50ms |

> *Step 1 延迟从 <100ms 调整为 <200ms，因为需要文件 I/O。

---

## 五、v6 C++ Pixelate 引擎修正

```c
// v6: 输入为 BGRA 格式（非 RGBA）!
// pixelate_apply 需要调整通道顺序或在处理前交换 B↔R
void pixelate_apply_bgra(uint8_t* bgra, int w, int h,
                          int block_size, uint32_t seed) {
    // 方案 A：原地交换 B↔R 通道后调用原 RGBA 算法，处理完再交换回来
    // 方案 B：直接编写 BGRA 版本（推荐，避免两次交换开销）
    
    // 方案 B 示例：采样时注意 BGRA 通道偏移
    // bgra[0]=B, bgra[1]=G, bgra[2]=R, bgra[3]=A
    // 计算亮度时使用 bgra[2]*0.299 + bgra[1]*0.587 + bgra[0]*0.114 (实际 RGB)
}
```

---

## 六、v6 剩余不确定性

| # | 不确定项 | 风险 | 验证方法 |
|:--|---------|:--:|------|
| U1 | `AVScreenCaptureRecorder` 能否截取单帧？能否输出 PNG/JPG（非 MP4）？ | **高** | POC 第1周实测 |
| U2 | Worker 中能否 `import` NAPI `.hsp` 模块？ | 中 | Phase 2 实测（已有 fallback） |
| U3 | `createPixelMapSync` 的性能（从 ArrayBuffer 创建 4K PixelMap） | 低 | POC 实测 |

---

## 七、审计结论

**oh-docs 文档具有极高使用价值**。7 个关键发现中：
- 2 个修正了 v5 的错误假设（权限、截图模块）
- 1 个填补了 API 空白（crop 替代方案）
- 2 个确认了 v5 的正确项（pasteboard、Worker）
- 2 个消除了不确定性（BGRA 格式、readPixelsSync 存在）

**方案迭代建议**：生成 v6 方案纳入上述修正。v6 后剩余 3 个不确定项全部为实测级别，不再需要方案级迭代。

---

> 数据来源：OpenHarmony master 分支文档（API Level 20）
> 审计文件：PixelMap API、AVScreenCaptureRecorder API、permissions-for-all-user.md、pasteboard 指南
