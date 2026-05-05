# Flameshot 迁移至鸿蒙系统（OpenHarmony）方案 v6

> 制定日期：2026-01-28
> 版本：v6（OpenHarmony 官方文档校验版）
> 数据来源：`/home/ety001/workspace/oh-docs` (master, API Level 20)
> 状态：待审计

---

## 一、方案演变轨迹

| 版本 | 关键变化 | API 基线 | P0/P1/P2 | 状态 |
|------|---------|:------:|:----:|------|
| v1 | 40% 可复用 | 未校验 | 3/4/- | ❌ |
| v2 | 16% 可复用，ArkTS 为主 | 未校验 | 3/4/- | ⚠️ |
| v3 | 可落地 | 未校验 | 0/0/7 | ✅ |
| v4 | 深化执行蓝图 | 未校验 | 0/0/0 | ✅ |
| v5 | 训练数据 API 校验 | 部分错误 | 0/0/0 | ✅ (API 有偏差) |
| **v6** | **OpenHarmony 官方文档校验** | **✅ 已验证** | **0/0/0** | **目标：API 完全正确** |

---

## 二、v6 核心修正（来源：oh-docs）

| # | v5 错误假设 | OpenHarmony 文档实际 | 影响 |
|:--|-----------|-------------------|------|
| 1 | `ohos.permission.CAPTURE_SCREEN` 系统级 | **`ohos.permission.CUSTOM_SCREEN_CAPTURE`** — normal 级 (API 12+), user_grant | 删除三路径策略 |
| 2 | `@ohos.screenshot.save()` | **模块不存在** → `@kit.MediaKit` 的 `AVScreenCaptureRecorder` | 重写截图引擎 |
| 3 | `pixelMap.crop(region)` | **不存在** → `readPixelsSync(area)` + `createPixelMap(buf, opts)` | 改裁剪方案 |
| 4 | 像素格式不确定 (RGBA/BGRA) | **BGRA_8888**（`PositionArea.pixels` 明确标注） | C++ 引擎需适配 |
| 5 | Worker + NAPI 待验证 | **Worker 明确支持**（API 11+, PixelMap 文档原文） | 确认可行 |
| 6 | `readPixelsSync`/`writePixelsSync` 待确认 | **存在** (API 12+) | 确认同步 API |
| 7 | Pasteboard API 名称 | **全部正确**（`createData(MIMETYPE_PIXELMAP)`, `getSystemPasteboard()` 等） | 无变更 |

---

## 三、权限与截图 — 全新正确方案

### 3.1 权限申请

```typescript
import { abilityAccessCtrl } from '@kit.AbilityKit'

// ohos.permission.CUSTOM_SCREEN_CAPTURE
// - 级别: normal (API 12+)
// - 授权: user_grant (用户弹窗)
// - 设备: Phone | Tablet | PC/2in1
const atManager = abilityAccessCtrl.createAtManager()
await atManager.requestPermissionsFromUser(context,
  ['ohos.permission.CUSTOM_SCREEN_CAPTURE'])
```

### 3.2 屏幕捕获

OpenHarmony 使用 `AVScreenCaptureRecorder`（API 12+），非 `@ohos.screenshot`。

```typescript
import { media } from '@kit.MediaKit'
import { image } from '@kit.ImageKit'
import fileIo from '@ohos.file.fs'

class ScreenshotManager {
  async capture(): Promise<image.PixelMap> {
    const recorder = await media.createAVScreenCaptureRecorder()

    // 1. 准备输出文件
    const path = `${cacheDir}/cap_${Date.now()}.jpg`
    const file = fileIo.openSync(path,
      fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE)

    // 2. 初始化（输出到文件 fd）
    await recorder.init({
      fd: file.fd,
      frameWidth: 1920,   // 按实际屏幕分辨率设置
      frameHeight: 1080
    })

    // 3. 开始录制 → 立即停止（仅 1 帧）
    await recorder.startRecording()
    await sleep(100)       // 等待至少 1 帧
    await recorder.stopRecording()
    await recorder.release()
    fileIo.closeSync(file)

    // 4. 从文件解码为 PixelMap
    const imageSource = image.createImageSource(path)
    const pixelMap = await imageSource.createPixelMap()
    imageSource.release()

    // 5. 清理临时文件
    fileIo.unlink(path)

    return pixelMap
  }
}
```

⚠️ **POC 待验证**：`AVScreenCaptureRecorder` 输出格式。若只能输出 MP4 视频，需改用 `AVImageGenerator` 提取帧，或寻找单帧截图替代路径。

### 3.3 备选：系统截图后编辑

若 AVScreenCaptureRecorder 不可用于单帧截图：
- 用户用系统按键截图 → 分享到 Flameshot → 编辑 → 保存
- 注册 `ShareExtensionAbility` 接收系统截图
- 编辑功能完整保留；失去主动截图入口和延时截图

---

## 四、核心数据流（v6 修正版）

| # | 步骤 | v6 API（基于 oh-docs 验证） | 延迟 |
|:--|------|---------------------------|:---:|
| 1 | 截图 | `AVScreenCaptureRecorder` → 录制1帧 → `ImageSource.createPixelMap()` | <200ms |
| 2 | 显示到 Canvas | `createImageBitmap(pixelMap)` | <10ms |
| 3a | 选区裁剪 | `pixelMap.readPixelsSync(area)` → `image.createPixelMap(buf, opts)` (async) | <15ms |
| 3b | 像素读取 (编辑) | `ctx.getImageData(x, y, w, h)` | <30ms |
| 4 | 马赛克处理 | Worker → NAPI `pixelate_apply_bgra(buf, w, h, …)` → 返回 ArrayBuffer | <60ms |
| 5 | 结果回写 | `ctx.putImageData(imageData, x, y)` | <30ms |
| 6a | 保存 PNG | `image.createImagePacker().packing(pixelMap, {format:'image/png'})` | <300ms |
| 6b | 复制剪贴板 | `pasteboard.createData(pasteboard.MIMETYPE_PIXELMAP, pm)` → `sysPaste.setData()` | <50ms |

### 4.1 裁剪实现（PixelMap 无 crop 方法的替代）

```typescript
async function cropPixelMap(src: image.PixelMap, region: image.Region): Promise<image.PixelMap> {
  // Step 1: 读取区域像素 (BGRA_8888, 同步)
  const bufSize = region.size.height * region.size.width * 4
  const area: image.PositionArea = {
    pixels: new ArrayBuffer(bufSize),
    offset: 0,
    stride: region.size.width * 4,
    region: region
  }
  src.readPixelsSync(area)

  // Step 2: 从 buffer 创建新 PixelMap (异步)
  const opts: image.InitializationOptions = {
    editable: true,
    srcPixelFormat: image.PixelMapFormat.BGRA_8888,
    pixelFormat: image.PixelMapFormat.RGBA_8888,   // 转换为 RGBA
    size: region.size
  }
  return await image.createPixelMap(area.pixels, opts)
}
```

### 4.2 C++ Pixelate 引擎 BGRA 适配

```c
// v6: 输入 buffer 格式为 BGRA_8888
// 两种处理方式：

// 方式 A（推荐）：直接按 BGRA 通道偏移处理
void pixelate_apply_bgra(uint8_t* bgra, int w, int h,
                          int block_size, uint32_t seed) {
    // bgra[0]=B, bgra[1]=G, bgra[2]=R, bgra[3]=A
    // 采样时使用 bgra[2](R), bgra[1](G), bgra[0](B)
    // 输出时保持 BGRA 顺序不变
}

// 方式 B：先交换为 RGBA，用原有算法，再交换回 BGRA
// （仅在不想改原始 C++ 代码时使用，有 ~5ms 额外开销）
```

---

## 五、已验证 API 参考

### 5.1 Image Kit (`@kit.ImageKit`)

| API | 签名 | 引入版本 | 用途 |
|-----|------|:------:|------|
| `image.createPixelMap` | `(buf: ArrayBuffer, opts: InitializationOptions): Promise<PixelMap>` | API 8 | 从 buffer 创建 PixelMap |
| `image.createImageSource` | `(path: string): ImageSource` | API 8 | 从文件创建图像源 |
| `image.createImagePacker` | `(): ImagePacker` | API 8 | 创建图像编码器 |
| `PixelMap.readPixelsSync` | `(area: PositionArea): void` | API 12 | 同步读取区域像素 (BGRA) |
| `PixelMap.writePixelsSync` | `(area: PositionArea): void` | API 12 | 同步写入区域像素 (BGRA) |
| `PixelMap.readPixelsToBuffer` | `(dst: ArrayBuffer): Promise<void>` | API 7 | 异步读全部像素 |
| `PixelMap.writeBufferToPixels` | `(src: ArrayBuffer): Promise<void>` | API 7 | 异步写全部像素 |
| `PixelMap.getImageInfoSync` | `(): ImageInfo` | API 12 | 同步获取图像信息 |
| `PixelMap.scaleSync` | `(x: number, y: number): void` | API 12 | 同步缩放 |
| `ImageSource.createPixelMap` | `(opts?: DecodingOptions): Promise<PixelMap>` | API 7 | 解码为 PixelMap |
| `ImagePacker.packing` | `(src: PixelMap, opts: PackingOption): Promise<ArrayBuffer>` | API 8 | 编码为 buffer |

### 5.2 Media Kit (`@kit.MediaKit`)

| API | 签名 | 引入版本 | 用途 |
|-----|------|:------:|------|
| `media.createAVScreenCaptureRecorder` | `(): Promise<AVScreenCaptureRecorder>` | API 12 | 创建屏幕录制器 |
| `AVScreenCaptureRecorder.init` | `(config: AVScreenCaptureRecordConfig): Promise<void>` | API 12 | 初始化（fd, 分辨率） |
| `AVScreenCaptureRecorder.startRecording` | `(): Promise<void>` | API 12 | 开始录制 |
| `AVScreenCaptureRecorder.stopRecording` | `(): Promise<void>` | API 12 | 停止录制 |

### 5.3 Basic Services Kit (`@kit.BasicServicesKit`)

| API | 签名 | 引入版本 | 用途 |
|-----|------|:------:|------|
| `pasteboard.createData` | `(mimeType: string, data: PixelMap): PasteData` | API 10 | 创建剪贴板数据 |
| `pasteboard.getSystemPasteboard` | `(): SystemPasteboard` | API 9 | 获取系统剪贴板 |
| `SystemPasteboard.setData` | `(data: PasteData): Promise<void>` | API 9 | 写入剪贴板 |

### 5.4 Ability Kit (`@kit.AbilityKit`)

| API | 签名 | 引入版本 | 用途 |
|-----|------|:------:|------|
| `abilityAccessCtrl.createAtManager` | `(): AtManager` | API 9 | 权限管理器 |
| `AtManager.requestPermissionsFromUser` | `(ctx, permissions: string[]): Promise<PermissionRequestResult>` | API 9 | 请求用户权限 |

---

## 六、已验证的关键常量与类型

```typescript
// PixelMapFormat (from arkts-apis-image-e.md)
enum PixelMapFormat {
  UNKNOWN     = 0,
  RGBA_8888   = 3,   // 默认
  BGRA_8888   = 4,
  RGB_565     = 2,
  // ... 其他格式
}

// PositionArea (from arkts-apis-image-i.md)
interface PositionArea {
  pixels: ArrayBuffer      // 仅支持 BGRA_8888
  offset: number           // 字节偏移
  stride: number           // 每行字节数 >= region.size.width * 4
  region: Region
}

// Region
interface Region {
  size: Size               // { height: number, width: number }
  x: number
  y: number
}

// InitializationOptions
interface InitializationOptions {
  editable?: boolean        // 默认 false
  srcPixelFormat?: PixelMapFormat   // 默认 BGRA_8888 (API 12+)
  pixelFormat?: PixelMapFormat      // 默认 RGBA_8888
  size: Size                // 必填
  alphaType?: AlphaType
}

// PackingOption
interface PackingOption {
  format: string            // "image/png", "image/jpeg", "image/webp"
  quality: number           // 0-100
  bufferSize?: number       // 默认 25MB
}
```

---

## 七、架构（自 v2 稳定，不变）

```
┌──────────────────────────────────────────────────────────────┐
│                   ArkTS 主层 (~92% 代码)                      │
│                                                              │
│  UIAbility → 权限申请 → AVScreenCaptureRecorder → 截图        │
│                                                              │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ 截图编辑器 │  │ 工具系统(6种) │  │ 平台服务层(@ohos.*)  │   │
│  │ (Canvas)  │  │ (纯 ArkTS)   │  │ 截图/剪贴板/文件/通知│   │
│  └─────┬─────┘  └──────┬───────┘  └──────────┬───────────┘   │
│        │               │                      │               │
├────────┼───────────────┼──────────────────────┼───────────────┤
│        │       NAPI Bridge (仅性能关键)        │               │
│  ┌─────┴───────────────┴──────────────────────┴───────────┐   │
│  │    libflameshot_engine.so (~2500 行 C++17, 零 Qt)       │   │
│  │    ColorUtils | PixelateCore(BGRA) | Geometry | Codec  │   │
│  └────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

---

## 八、迁移计划

### Phase 0: POC 验证（2-3 周）

| # | 验证项 | 方法 | Gate |
|:--|--------|------|:--:|
| POC-1 | AVScreenCaptureRecorder 单帧截图 | 录制1帧→ImageSource→PixelMap→Canvas显示 | **致命** |
| POC-2 | Canvas 4K 绘制性能 | 6 种工具绘制，测量帧率 | 通过 |
| POC-3 | NAPI pixelate 性能 (BGRA) | 800×600 选区 → Worker → C++ → 回写 | 通过 |
| POC-4 | GPLv3 合规确认 | 联系华为开发者支持 | 通过 |
| POC-5 | CUSTOM_SCREEN_CAPTURE 权限申请 | 实现权限弹窗 → 用户授权 | **致命** |
| POC-6 | Canvas 能力边界 | Path2D/clip/fillText/抗锯齿 | 通过 |
| POC-7 | readPixelsSync + createPixelMap 裁剪性能 | 4K → 裁 800×600，测延迟 | 通过 |

### Phase 1-6：与 v4 一致（详见 v4 方案）

- Phase 1: C++ 引擎提取（6 周，含 BGRA 适配）
- Phase 2: NAPI 绑定（3 周）
- Phase 3A: 核心截图流程（4 周，使用 AVScreenCaptureRecorder）
- Phase 3B: 工具系统（4 周，含 Worker pixelate）
- Phase 3C: 辅助功能（2 周）
- Phase 4: 集成测试（4 周）
- Phase 5: 发布准备（2 周）
- Phase 6: DevOps（1 周，可并行）

**总工期**：24-28 周

---

## 九、风险评估

| # | 风险 | 影响 | 概率 | 缓解 |
|:--|------|------|:--:|------|
| R1 | AVScreenCaptureRecorder 无法单帧截图 | 高 | 中 | 备选：系统截图后编辑模式 |
| R2 | Canvas 4K < 60fps | 高 | 中 | 限制 1080p；离屏 Canvas |
| R3 | Worker + NAPI import 失败 | 中 | 低 | 分块主线程执行 |
| R4 | 应用市场拒绝 GPLv3 应用 | 高 | 中 | 详细权限说明 + 录屏 |
| R5 | 全局热键不可实现 | 中 | 极高 | 控制中心/悬浮球/智慧语音 |
| R6 | 折叠屏适配异常 | 中 | 高 | 响应式布局 + 提前测试 |

---

## 十、剩余不确定性（全部为实测级别）

| # | 不确定项 | 验证阶段 | 风险 |
|:--|---------|:------:|:--:|
| U1 | `AVScreenCaptureRecorder` 输出格式是否为可解码的图像？ | POC-1 | 中 |
| U2 | Worker 中能否 `import` NAPI `.hsp` 模块？ | Phase 2 | 低（有 fallback） |
| U3 | `createPixelMap` 4K buffer → PixelMap 性能 | POC-7 | 低 |

---

## 十一、v6 与 v5 差异

| 维度 | v5 | v6 | 根因 |
|------|-----|-----|------|
| 截图权限 | 系统级，三路径 | **`CUSTOM_SCREEN_CAPTURE`** normal/user_grant | oh-docs F1 |
| 截图模块 | `@ohos.screenshot` | **`AVScreenCaptureRecorder`** | oh-docs F2 |
| 裁剪方法 | `pixelMap.crop()` | **`readPixelsSync` + `createPixelMap`** | oh-docs F3 |
| 像素格式 | 不确定 | **BGRA_8888** | oh-docs F4 |
| POC 项数 | 7 项 | **7 项**（内容重定义） | — |
| 产品形态 | 可能降级 | **主动截图工具**（确认可行） | oh-docs F1 |

---

> **v6 审计状态**：待审计。
> **预期**：所有 API 基于 OpenHarmony 官方文档验证，仅剩 3 个实测级不确定项。通过审计后即可交付 Phase 0 执行。
> **配套文档**：v4（完整执行蓝图）、oh-docs-audit-v6.md（API 校验记录）
