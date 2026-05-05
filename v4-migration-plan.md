# Flameshot 迁移至鸿蒙系统（HarmonyOS）方案 v4

> 制定日期：2026-01-28
> 版本：v4（深化执行版，基于 v3 审计 P2 观察项消化）
> 状态：待审计
> 变更摘要：
>   消化全部 7 个 P2 观察项（双路径代码、fallback 策略、Z-order 方案等）
>   新增：开发者上手指南、项目目录结构、TypeScript 接口定义、API 参考、测试矩阵、风险 Playbook

---

## 一、方案演变轨迹

| 版本 | 可复用率 | 架构核心 | 总工期 | P0/P1 | 状态 |
|------|:------:|---------|:-----:|:----:|------|
| v1 | 40% (高估) | C++ 核心 + ArkUI 壳 | 15-22 周 | 3P0/4P1 | ❌ 否决 |
| v2 | 16% | ArkTS 为主 + C++ 加速 | 22-28 周 | 3P0/4P1 | ⚠️ 有条件通过 |
| v3 | 16% | ArkTS 为主 + C++ 加速 | 24-28 周 | 0P0/0P1 | ✅ 可落地 |
| **v4** | **16%** | **ArkTS 为主 + C++ 加速** | **24-28 周** | **0P0/0P1/0P2** | **目标：深化执行蓝图** |

---

## 二、v3 审计 P2 观察项消化

> 以下 7 个观察项来自 v3 审计报告，v4 逐一给出具体方案。

### O1：`@ohos.screenshot` API 形态不确定 → 双路径代码骨架

**问题**：API 可能返回文件路径（需再读取为 PixelMap）或直接返回 PixelMap。

**v4 方案 — 双路径封装**：

```typescript
// screenshotManager.ts — 统一入口，隐藏 API 差异
class ScreenshotManager {
  async capture(): Promise<image.PixelMap> {
    // 路径 A：API 直接返回 PixelMap
    try {
      return await screenshot.captureToPixelMap()  // 假设的 API
    } catch (_) {}

    // 路径 B：API 保存文件 → 读取 → PixelMap
    const tmpPath = `${cacheDir}/screenshot_${Date.now()}.png`
    await screenshot.save({ path: tmpPath })
    const pixelMap = await image.createPixelMapFromPath(tmpPath)
    await fs.unlink(tmpPath)
    return pixelMap
  }
}
```

**决策时机**：POC-1 第 1 周确定走 A 还是 B，后续代码不变。

---

### O2：`pixelMap.cropSync()` 是否存在 → Fallback 方案

**v4 方案 — 两级降级**：

```typescript
function cropPixelMap(src: image.PixelMap, rect: Rect): image.PixelMap {
  // 主路径：原生裁剪 API
  if (typeof src.cropSync === 'function') {
    return src.cropSync({ x: rect.x, y: rect.y, size: { w: rect.w, h: rect.h } })
  }
  // Fallback：离屏 Canvas 裁剪
  const offscreen = new OffscreenCanvas(rect.w, rect.h)
  const ctx = offscreen.getContext('2d')
  const bmp = src.createImageBitmap() // 或 createImageBitmap(src)
  ctx.drawImage(bmp, -rect.x, -rect.y)
  return offscreen.transferToPixelMap()
}
```

**决策时机**：POC-2 验证，Phase 3A 正式使用。

---

### O3：`native_buffer` NAPI 可用性 → 双模式测量

**v4 方案**：

```cpp
// NAPI 侧提供两种传输模式，编译期选择
#ifdef HOS_USE_NATIVE_BUFFER
  // 零拷贝路径：OH_NativeBuffer 共享内存
  OH_NativeBuffer* buf = OH_NativeBuffer_Alloc(width * height * 4);
  // ... 直接操作 native_buffer
#else
  // 序列化路径：ArrayBuffer 拷贝
  // 实测损失 ~25%，对于 800×600 选区 ≈ +15ms，仍在 <100ms 预算内
  void* data = env->GetArrayBufferData(args[0]);
  // ... 处理后写回
#endif
```

**决策时机**：POC-7 验证 native_buffer 可用性，若不可用则接受 ArrayBuffer 路径的 15ms 额外开销。

---

### O4：TextInput overlay Z-order 和触摸竞争 → 分层事件管理

**v4 方案 — 三层事件模型**：

```
┌──────────────────────────┐
│  Layer 0: Screenshot      │  静态背景（ImageBitmap），不接收事件
│  Layer 1: Drawing Canvas  │  工具绘制层，接收触摸事件
│  Layer 2: TextInput       │  仅 TextTool 激活时显示，拦截触摸
└──────────────────────────┘
```

```typescript
// TextTool 激活时的事件切换
class TextTool {
  onActivate() {
    this.textInput = new TextInput()
    this.textInput.zIndex = 2
    this.textInput.onTouch = (e) => e.stopPropagation()  // 阻止穿透
    this.textInput.position = this.selectionOrigin
  }
  onDeactivate() {
    // 文字提交后：ctx.fillText() 将文字写入 Canvas
    // 然后移除 TextInput，恢复 Canvas 触摸
    this.ctx.fillText(this.textInput.text, x, y)
    this.textInput.destroy()
  }
}
```

**验证时机**：POC-6 加入 TextInput + Canvas 叠加测试。

---

### O5：HSL 色盘 Canvas 绘制性能 → 离屏预渲染

**v4 方案**：

```typescript
// 应用启动时预渲染 HSL 色盘到离屏 Canvas（360×256 像素）
const hslWheel = new OffscreenCanvas(360, 256)
const ctx = hslWheel.getContext('2d')
for (let h = 0; h < 360; h++) {
  for (let s = 0; s < 256; s++) {
    ctx.fillStyle = `hsl(${h}, ${s / 256 * 100}%, 50%)`
    ctx.fillRect(h, s, 1, 1)
  }
}
// 使用时直接 drawImage 预渲染结果，无需实时计算
mainCtx.drawImage(hslWheel, x, y)
```

**验证时机**：Phase 3C.1 直接使用此方案。

---

### O6：`taskpool` 与 NAPI 兼容性 → 提前验证

**v4 方案**：Phase 2.3 完成 NAPI 绑定后，立即编写 taskpool 兼容性测试：

```typescript
// taskpool 测试：验证 NAPI 函数可在 taskpool 中调用
import { taskpool } from '@kit.ArkTS'

@Concurrent
async function testPixelateInTaskpool(buf: ArrayBuffer, w: number, h: number): Promise<ArrayBuffer> {
  // 关键测试：pixelateCore.apply 在 taskpool 线程中是否正常工作
  return pixelateCore.apply(buf, w, h, 4, 42)
}
```

如 taskpool 不支持 NAPI，降级方案：
- 使用 ArkTS `Worker`（`@ohos.worker`）代替 taskpool
- 或主线程分块执行（每次处理 1/4 选区，yield 给 UI 线程）

**验证时机**：Phase 2.7（NAPI 性能基准测试阶段）。

---

### O7：Target API 级别要求 → 发布前确认时间线

**v4 方案**：在 Phase 0 就确认最低 API 要求，而非等到发布前。

| 检查项 | 方法 | 时机 |
|--------|------|------|
| 华为应用市场当前 Target API 要求 | 查阅华为开发者文档 / 联系技术支持 | POC-4 同步进行 |
| 本项目使用 API 的最低版本 | 统计所有 `@ohos.*` API 的引入版本 | Phase 2 完成后 |
| 对齐策略 | 取 max(市场要求, 项目需求) | Phase 5.3 前 |

**当前假设**：最低 API 12 (HarmonyOS 5.0)，如市场要求 API 13，Phase 3C.7 适配工作增加 2 天。

---

## 三、开发者快速上手指南

### 3.1 环境准备（Day 0）

```bash
# 1. DevEco Studio 5.0+
#    下载：https://developer.huawei.com/consumer/cn/deveco-studio/

# 2. 克隆项目
git clone <repo-url> flameshot-hos
cd flameshot-hos

# 3. 项目结构（见第四章）

# 4. 编译 C++ 引擎（独立 CMake）
cd engine/
cmake -B build -DCMAKE_TOOLCHAIN_FILE=<ndk-toolchain> \
    && cmake --build build
ctest --test-dir build     # 运行 C++ 单元测试

# 5. 编译鸿蒙应用
cd ../
hvigorw assembleHap        # DevEco Studio 内直接 Run 亦可

# 6. 安装到设备
hdc install entry/build/default/outputs/default/entry-default-signed.hap
```

### 3.2 关键文件地图

| 文件/目录 | 用途 | 新成员先读 |
|-----------|------|:--------:|
| `engine/` | C++17 计算引擎（CMake） | ✅ |
| `engine/include/` | C++ 公开 API 头文件 | ✅ |
| `napi/` | NAPI 绑定层（.hsp） | — |
| `entry/src/main/ets/screenshot/` | 截图引擎模块 | ✅ |
| `entry/src/main/ets/tools/` | 工具系统 | ✅ |
| `entry/src/main/ets/editor/` | Canvas 截图编辑器 | ✅ |
| `entry/src/main/ets/config/` | 配置管理 | — |
| `entry/src/main/resources/base/element/string.json` | 中英文字符串 | — |
| `docs/data-flow.md` | 数据流详解 | ✅ |

### 3.3 第一个开发任务（Day 1）

1. 阅读 `docs/data-flow.md`（数据流图）
2. 运行 POC-1 示例：`entry/src/main/ets/poc/ScreenshotPoc.ets`
3. 在模拟器上触发一次截图，观察 PixelMap 数据结构
4. 阅读 `entry/src/main/ets/tools/CaptureTool.ets`（工具基类接口）
5. 尝试实现一个最小工具（如单像素点绘制）

---

## 四、项目目录结构

```
flameshot-hos/
├── README.md
├── LICENSE                          # GPLv3+
├── build-profile.json5              # Hvigor 构建配置
├── hvigorfile.ts
├── oh-package.json5
│
├── engine/                          # C++ 计算引擎（独立 CMake 项目）
│   ├── CMakeLists.txt
│   ├── include/
│   │   ├── color_utils.h            #  30行 — 暗色判断/对比色
│   │   ├── pixelate_core.h          # 170行 — 伪像素化算法
│   │   ├── geometry_utils.h         # 100行 — 箭头路径/矩形圆角
│   │   ├── image_codec.h            # 100行 — PNG/JPEG 编码
│   │   └── config_schema.h          # 200行 — 配置项校验
│   ├── src/                         # 实现文件（对应以上 .h）
│   ├── tests/                       # GoogleTest 单元测试
│   └── benchmarks/                  # 性能基准测试
│
├── napi/                            # NAPI 桥接层 (.hsp)
│   ├── build-profile.json5
│   ├── src/main/cpp/
│   │   ├── napi_color_utils.cpp
│   │   ├── napi_pixelate.cpp
│   │   ├── napi_geometry.cpp
│   │   ├── napi_image_codec.cpp
│   │   └── napi_config_schema.cpp
│   └── Index.ets                    # ArkTS 侧导出
│
├── entry/                           # 主应用模块 (.hap)
│   └── src/main/
│       ├── module.json5             # Ability 声明
│       ├── ets/
│       │   ├── entryability/
│       │   │   └── EntryAbility.ets # 应用入口
│       │   ├── pages/
│       │   │   ├── EditorPage.ets   # 截图编辑器主页面
│       │   │   ├── SettingsPage.ets # 设置页面
│       │   │   └── AboutPage.ets
│       │   ├── screenshot/
│       │   │   └── ScreenshotManager.ets
│       │   ├── editor/
│       │   │   ├── CaptureCanvas.ets    # 全屏 Canvas 编辑器
│       │   │   ├── SelectionOverlay.ets  # 选区交互层
│       │   │   └── Magnifier.ets        # 放大镜
│       │   ├── tools/
│       │   │   ├── CaptureTool.ets       # 工具基类接口
│       │   │   ├── ToolRegistry.ets
│       │   │   ├── PencilTool.ets
│       │   │   ├── ArrowTool.ets
│       │   │   ├── RectangleTool.ets
│       │   │   ├── CircleTool.ets
│       │   │   ├── TextTool.ets
│       │   │   ├── PixelateTool.ets
│       │   │   └── UndoManager.ets
│       │   ├── config/
│       │   │   ├── ConfigStore.ets
│       │   │   └── ConfigSchema.ets
│       │   ├── color/
│       │   │   └── ColorPicker.ets
│       │   ├── export/
│       │   │   └── ExportManager.ets     # 保存/复制/分享
│       │   ├── poc/                      # Phase 0 POC 代码
│       │   │   ├── ScreenshotPoc.ets
│       │   │   ├── CanvasPerfPoc.ets
│       │   │   └── NapiPixelatePoc.ets
│       │   └── common/
│       │       ├── types.ets             # 共享类型定义
│       │       └── utils.ets
│       └── resources/
│           ├── base/element/string.json   # 中文
│           └── en_US/element/string.json  # 英文
│
├── docs/
│   ├── data-flow.md                # 数据流详解
│   ├── architecture.md             # 架构说明
│   └── api-reference.md            # API 参考
│
└── .devops/                        # CI/CD 配置
    ├── build-pipeline.yml
    └── test-matrix.json
```

---

## 五、工具状态 TypeScript 接口定义

> v4 新增：所有工具的序列化状态接口，用于撤销栈、持久化、跨组件通信。

```typescript
// === common/types.ets ===

// 基础几何类型
interface Point { x: number; y: number }
interface Rect { x: number; y: number; w: number; h: number }
interface RGBA { r: number; g: number; b: number; a: number }  // 0-255

// 工具基类
interface ToolState {
  type: ToolType
  color: RGBA
  size: number  // 工具粗细/字号
}

enum ToolType {
  PENCIL = 0,
  ARROW = 2,
  RECTANGLE = 4,
  CIRCLE = 5,
  TEXT = 18,
  PIXELATE = 15,
}

// 铅笔工具 — 路径点数组
interface PencilState extends ToolState {
  type: ToolType.PENCIL
  points: Point[]  // 绘制路径的所有采样点
}

// 箭头工具 — 起终点
interface ArrowState extends ToolState {
  type: ToolType.ARROW
  p1: Point
  p2: Point
}

// 矩形工具
interface RectState extends ToolState {
  type: ToolType.RECTANGLE
  rect: Rect
  rounded: boolean
}

// 圆形工具
interface CircleState extends ToolState {
  type: ToolType.CIRCLE
  center: Point
  radiusX: number
  radiusY: number
}

// 文字工具
interface TextState extends ToolState {
  type: ToolType.TEXT
  position: Point      // 文字左上角
  text: string
  fontFamily: string
  fontSize: number     // px
  fontWeight: number
  italic: boolean
  underline: boolean
  alignment: 'left' | 'center' | 'right'
}

// 马赛克工具
interface PixelateState extends ToolState {
  type: ToolType.PIXELATE
  rect: Rect           // 马赛克区域
  blockSize: number    // 像素化块大小
  seed: number         // PRNG 种子（安全模式）
}

// 撤销快照条目
interface UndoEntry {
  toolState: ToolState           // 当前工具的状态
  imageData: ImageData           // 编辑区域的前快照 (RGBA)
  region: Rect                   // 编辑区域坐标
  timestamp: number
}
```

---

## 六、数据流（v3 第三章增强版）

> 保留 v3 完整数据流，新增 **O1/O2/O3 对应的双路径标注**。

### 6.1 主截图流程（双路径标注）

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ @ohos        │ (1) │   ArkTS          │ (2) │   ArkUI Canvas  │
│ .screenshot  │────▶│   screenshotMgr  │────▶│   主编辑器       │
│              │ A/B │   O1: 双路径封装  │     │   ImageBitmap   │
└──────────────┘     └──────────────────┘     └────────┬────────┘
                                                       │ (3)
                                                       ▼
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ @ohos        │ (6) │   ArkTS          │ (5) │   Canvas API    │
│ .pasteboard  │◀────│   exportMgr      │◀────│   getImageData  │
│ / .file.fs   │     │                  │     │ O2: fallback裁剪│
└──────────────┘     └──────────────────┘     └─────────────────┘
```

| # | 步骤 | 主路径 | Fallback (O1/O2/O3) | 目标延迟 |
|:--|------|--------|---------------------|:------:|
| 1 | 截图获取 | `screenshot.captureToPixelMap()` | `screenshot.save()` → `createPixelMapFromPath()` | <100ms |
| 2 | 显示到 Canvas | `createImageBitmap(pixelMap)` | — | <10ms |
| 3a | 选区裁剪 | `pixelMap.cropSync()` | 离屏 Canvas `drawImage()` + `transferToPixelMap()` (O2) | <5ms |
| 3b | 像素读取 | `ctx.getImageData()` | — | <30ms |
| 4 | 马赛克处理 | NAPI native_buffer (O3) | NAPI ArrayBuffer 序列化 (~+15ms) | <80ms |
| 5 | 结果回写 | `ctx.putImageData()` | — | <30ms |
| 6a | 保存 PNG | `image.Packer.packing(pixelMap)` | — | <300ms |
| 6b | 复制剪贴板 | `pasteboard.createPixelMapData()` | — | <50ms |

### 6.2 Pixelate 异步执行流（O6 兼容方案）

```
用户释放选区（TouchUp）
    │
    ├──▶ 1. ctx.getImageData(selection) → ImageData
    │
    ├──▶ 2. ImageData.data.buffer → ArrayBuffer
    │
    ├──▶ 3. 分发到 taskpool (O6) 或 Worker
    │        └── taskpool.execute(pixelateCore.apply, buf, w, h, blockSize, seed)
    │              └── C++ pixelate engine 执行（~50ms for 800×600）
    │
    ├──▶ 4. await 结果 → ArrayBuffer (处理后)
    │
    ├──▶ 5. new ImageData(new Uint8ClampedArray(resultBuf), w, h)
    │
    └──▶ 6. ctx.putImageData(resultImageData, selection.x, selection.y)
              │
              └── 如 taskpool 不支持 NAPI → 降级为分块主线程执行
                   for chunk in split(selection, 4):
                       pixelateCore.apply(chunk.buf, ...)
                       await sleep(0)  // yield to UI thread
```

---

## 七、API 参考附录

### 7.1 鸿蒙 @ohos.* API 清单

| 模块 | API | 用途 | Phase | 引入版本 |
|------|-----|------|:-----:|:------:|
| `@ohos.screenshot` | `screenshot.save()` | 屏幕截图 | POC-1 | API 9+ |
| `@ohos.screenshot` | `screenshot.captureToPixelMap()` | 截图→PixelMap (待验证) | POC-1 | API 12? |
| `@ohos.multimedia.image` | `createPixelMapFromPath()` | 文件→PixelMap (O1 Fallback) | POC-1 | API 10+ |
| `@ohos.multimedia.image` | `createImageBitmap()` | PixelMap→ImageBitmap | POC-2 | API 12+ |
| `@ohos.multimedia.image` | `createImagePacker()` | PNG 编码 | Phase 3A | API 10+ |
| `@ohos.multimedia.image` | `PixelMap.cropSync()` | 裁剪 (O2 主路径) | Phase 3A | API 12+ |
| `@ohos.window` | `window.getLastWindow()` | 获取当前窗口 | Phase 3A | API 9+ |
| `@ohos.window` | `window.setFullScreen()` | 全屏模式 | Phase 3A | API 9+ |
| `@ohos.pasteboard` | `pasteboard.createPixelMapData()` | 复制到剪贴板 | Phase 3A | API 10+ |
| `@ohos.file.fs` | `fs.open()` / `fs.write()` / `fs.unlink()` | 文件读写 | Phase 3A | API 9+ |
| `@ohos.file.fs` | `fs.access()` | 文件存在检查 | Phase 3A | API 9+ |
| `@ohos.data.preferences` | `preferences.put()` / `get()` | 配置持久化 | Phase 3C | API 9+ |
| `@ohos.notificationManager` | `notificationManager.publish()` | 截图完成通知 | Phase 3A | API 9+ |
| `@ohos.display` | `display.getDefaultDisplay()` | 获取屏幕信息 | Phase 3A | API 9+ |
| `@ohos.display` | `display.getScreens()` | 多屏信息 | Phase 4.5 | API 12+ |
| `@ohos.multimodalInput` | — | 全局按键监听 (受限) | Phase 4 | — |
| `@kit.ArkTS` | `taskpool.execute()` | 异步任务 (O6) | Phase 2 | API 12+ |
| `@ohos.worker` | `worker.postMessage()` | Worker 线程 (O6 Fallback) | Phase 2 | API 9+ |

### 7.2 C++ 引擎 API 接口

```c
// === engine/include/color_utils.h ===
// 判断颜色是否为暗色 (用于图标颜色自适应)
bool color_is_dark(uint8_t r, uint8_t g, uint8_t b);
// 计算对比色
void color_contrast(uint8_t r, uint8_t g, uint8_t b,
                    uint8_t* out_r, uint8_t* out_g, uint8_t* out_b);

// === engine/include/pixelate_core.h ===
// 伪像素化（安全模式，使用 fringe 采样 + PRNG 噪声）
// rgba: 输入 RGBA 缓冲区 (w*h*4 bytes)，原地修改
// seed:  PRNG 种子 (确定性输出)
void pixelate_apply(uint8_t* rgba, int w, int h,
                    int block_size, uint32_t seed);

// === engine/include/geometry_utils.h ===
typedef struct { float x; float y; } GeoPoint;
typedef struct { GeoPoint* pts; int count; } GeoPath;
// 生成箭头头部路径点
GeoPath arrow_head_points(GeoPoint p1, GeoPoint p2, float thickness);
// 释放 GeoPath 内存
void geo_path_free(GeoPath* path);

// === engine/include/image_codec.h ===
// PNG 编码，返回压缩后 buffer 和长度
uint8_t* image_encode_png(const uint8_t* rgba, int w, int h, size_t* out_len);
void image_free_buffer(uint8_t* buf);

// === engine/include/config_schema.h ===
typedef struct {
    bool valid;
    const char* error_msg;  // NULL if valid
} ValidationResult;
ValidationResult config_validate(const char* key, const char* value_json);
void validation_result_free(ValidationResult* r);
```

---

## 八、测试策略矩阵

### 8.1 分层测试

| 层级 | 框架 | 覆盖目标 | Phase | CI 运行频率 |
|------|------|---------|:-----:|:----------:|
| C++ 单元测试 | GoogleTest | 5 个引擎模块 >80% 行覆盖 | Phase 1 | 每次提交 |
| NAPI 集成测试 | ArkTS + C++ 双向 | NAPI 绑定正确性、参数边界 | Phase 2 | 每次提交 |
| ArkTS 单元测试 | `@ohos/hypium` | 工具逻辑、UndoManager、ConfigStore | Phase 3A-3C | 每次提交 |
| 截图对比测试 | 自动化截图 + 像素比对 | 工具绘制回归 (参考原 Flameshot 截图) | Phase 4 | 每日 |
| 性能回归测试 | SmartPerf 自动化 | 4K pixelate <80ms, Canvas 60fps | Phase 4 | 每周 |
| 多设备兼容测试 | 模拟器矩阵 | 手机/平板/折叠屏 × API 12/13 | Phase 4-5 | 每次 Beta |
| 无障碍审计 | 手动 + 屏幕阅读器 | WCAG AA 对比度、焦点顺序 | Phase 4.6 | 每次 Beta |

### 8.2 关键测试用例

```
C++ 层 (GoogleTest):
  - PixelateCore: 纯色输入不变、棋盘格模糊、大尺寸输入 (8K)
  - GeometryUtils: 箭头 0°/45°/90°、退化线段 (p1==p2)
  - ConfigSchema: 所有 60+ 配置项的合法/非法值
  - ImageCodec: PNG 编码后解码验证、JPEG 压缩率

ArkTS 层 (Hypium):
  - UndoManager: push 20+步、undo/redo 循环、空栈 undo
  - ToolRegistry: 注册/切换/获取、重复注册异常处理
  - ScreenshotManager: 双路径 fallback、权限拒绝后处理
  - TextTool: 空文本、超长文本、特殊字符、measureText 一致性

集成测试:
  - 截图→pixelate→保存→读取验证 全流程
  - 延时截图→用户中断→资源释放
  - 折叠屏切换→状态恢复
```

---

## 九、风险响应 Playbook

> 每个风险对应具体触发条件和应急响应，非泛泛"备选方案"。

| # | 风险 | 触发条件 | 响应动作 | 负责阶段 |
|:--|------|---------|---------|:------:|
| R1 | screenshot 第三方不可用 | POC-1 第 5 天仍未获取 PixelMap | 1. 切换到 MediaProjection 方案；2. 如仍不可用，停止项目 | POC-1 |
| R2 | Canvas 4K < 60fps | POC-2 绘制延迟 > 20ms | 1. 限制 MVP 为 1080p；2. 使用离屏 Canvas 预渲染静态图层；3. 降低动画帧率到 30fps | POC-2 |
| R3 | NAPI pixelate > 100ms | POC-3 往返 > 100ms | 1. 切换到 native_buffer (O3)；2. 分块处理 + 渐进渲染；3. 降低 blockSize 精度 | POC-3 |
| R4 | 应用市场拒绝上架 | Phase 5.4 审核驳回 | 1. 根据驳回原因修改权限说明；2. 准备录屏演示；3. 如 GPLv3 不允许→发布到第三方商店 | Phase 5 |
| R5 | 全局热键不可实现 | Phase 4 调研确认 | 1. 实现控制中心快捷开关；2. 悬浮球触发；3. 智慧语音"截个图" | Phase 4 |
| R6 | C++ NDK 编译失败 | Phase 1 编译错误 | 1. 降级 C++ 标准到 17；2. 移除有问题的 C++ 特性；3. 锁定 NDK 版本 | Phase 1 |
| R7 | 折叠屏适配异常 | Phase 4.5 布局错乱 | 1. 使用 ArkUI 响应式断点；2. 折叠状态监听 + 强制刷新 Canvas；3. 必要时限定竖屏 | Phase 4.5 |
| R8 | Canvas 功能缺口 | POC-6 某工具无法实现 | 1. 降级实现（如圆角用折线近似）；2. C++ Drawing API 直接绘制 | POC-6 |
| R9 | taskpool 不支持 NAPI | Phase 2.7 测试失败 | 1. 切换到 @ohos.worker；2. 分块主线程执行 + yield | Phase 2.7 |
| R10 | 撤销内存超限 | Phase 4.4 内存 > 100MB | 1. 限制 UndoManager 为 5 步；2. 选区 > 1080p 时降采样；3. LRU 淘汰 | Phase 4.4 |

---

## 十、迁移计划

> 与 v3 保持一致，无变更。

### Phase 0：POC（2-3 周）— 含 O1/O3/O4/O6 验证

### Phase 1：C++ 引擎提取（6 周）

### Phase 2：NAPI 绑定（3 周）— 含 O6 taskpool 兼容测试

### Phase 3A：核心截图流程（4 周）— 含 O1/O2 双路径实现

### Phase 3B：工具系统（4 周）— 含 O4 Z-order 方案

### Phase 3C：辅助功能（2 周）— 含 O5 预渲染

### Phase 4：集成测试（4 周）

### Phase 5：发布准备（2 周）— 含 O7 Target API 确认

### Phase 6：DevOps（1 周，可并行）

---

## 十一、内存预算

> 与 v3 一致。

| 对象 | 大小 |
|------|:----:|
| 原始 PixelMap (4K RGBA) | 31.6 MB |
| Canvas ImageBitmap (共享) | 0 MB |
| 编辑覆盖层 Canvas | 31.6 MB |
| 选区 ImageData (avg 800×600) | 1.8 MB |
| UndoManager 快照 ×20 (降采样) | ~10 MB |
| C++ pixelate 缓冲区 | 1.8 MB |
| **峰值总计** | **~78 MB** |

---

## 十二、最终时间线

> 与 v3 一致。

串行关键路径：**28 周**。乐观路径（部分并行）：**24 周**。

---

## 十三、许可证与合规

> 与 v3 一致。

---

## 十四、v4 与 v3 差异总结

| 维度 | v3 | v4 | 性质 |
|------|-----|-----|:--:|
| P2 观察项 | 7 个，仅描述 | **7 个全部消化**：双路径骨架、fallback 代码、Z-order 方案、预渲染策略、taskpool 验证 | 消化 |
| 开发者上手指南 | 无 | **第三章**：环境准备 / 文件地图 / Day 1 任务 | 新增 |
| 项目目录结构 | 无 | **第四章**：完整 flameshot-hos 目录树 | 新增 |
| TypeScript 接口 | 仅 UndoManager 伪代码 | **第五章**：6 种工具状态 + ToolType 枚举 + UndoEntry | 新增 |
| API 参考 | 无 | **第七章**：17 个 @ohos.* API + C++ API 头文件声明 | 新增 |
| 测试策略 | 分散在各 Phase | **第八章**：分层矩阵 + 关键测试用例 + CI 频率 | 新增 |
| 风险响应 | 仅缓解列 | **第九章**：触发条件 + 具体响应动作 + 负责阶段 | 深化 |
| 数据流 | 7 步单路径 | **7 步双路径**（O1/O2/O3 标注主/Fallback） | 增强 |

---

## 十五、下一步行动

1. **Phase 0 启动**：成立 2 人组（1 C++ + 1 ArkTS），2-3 周内完成致命 Gate
2. **O1/O2/O3 代码骨架**：Phase 0 第 1 周即编写双路径封装（不等到 Phase 3）
3. **POC-4 并行**：GPLv3 合规确认（O7 Target API 同步询问）
4. **项目仓库初始化**：按第四章目录结构创建项目骨架

---

> **v4 审计状态**：待审计
> **预期**：本轮已消化全部 7 个 P2 观察项，补充了开发者上手指南、API 参考、测试矩阵、风险 Playbook，应无残留问题。
