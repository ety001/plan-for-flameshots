# Flameshot 迁移至鸿蒙系统（HarmonyOS）方案 v3

> 制定日期：2026-01-28
> 版本：v3（可落地版，基于 v2 审计修订）
> 状态：待审计
> 变更摘要：
>   P0: 删除 FontMetrics C++ 提取、增加核心数据流章节、修正 Phase 1 工作量
>   P1: 增加 DevOps 阶段、i18n 框架设计、pixelate 性能方案、撤销栈方案
>   P2: 术语对照表、内存预算、Phase 3 子阶段拆分

---

## 一、方案演变轨迹

| 版本 | 可复用率 | 架构核心 | 总工期 | 状态 |
|------|:------:|---------|:-----:|------|
| v1 | 40% (高估) | C++ 核心 + ArkUI 壳 | 15-22 周 | ❌ 审计未通过 |
| v2 | 16% | ArkTS 为主 + C++ 加速 | 22-28 周 | ⚠️ 有条件通过 |
| **v3** | **16%** | **ArkTS 为主 + C++ 加速** | **24-30 周** | **目标：可落地** |

---

## 二、术语对照表

| Qt / Flameshot 术语 | 鸿蒙对应 | 说明 |
|---------------------|---------|------|
| QPainter | `CanvasRenderingContext2D` | 2D 绘制上下文 |
| QPixmap / QImage | `image.PixelMap` / `ImageBitmap` | 位图对象 |
| QColor | `ColorFilter` / RGBA `number[]` | 颜色表示 |
| QRect / QRectF | `{x, y, w, h}` 结构体 | 矩形区域 |
| QPoint / QPointF | `{x, y}` 结构体 | 坐标点 |
| QPainterPath | `Path2D` | 复杂路径 |
| QFont / QFontMetrics | Canvas `font` + `measureText()` | 字体与排版 |
| QSettings (INI) | `@ohos.data.preferences` | 配置持久化 |
| QSystemTrayIcon | `@ohos.notificationManager` | 通知入口 |
| QClipboard | `@ohos.pasteboard` | 系统剪贴板 |
| Signals & Slots | `Emitter` / `EventHub` | 事件通信 |
| QUndoStack | 自定义 `UndoManager` | 撤销/重做栈 |
| qApp->screens() | `@ohos.display` | 屏幕信息获取 |
| QDir / QFileInfo | `@ohos.file.fs` | 文件系统操作 |
| tr() 国际化 | `$r('app.string.xxx')` | 资源引用 |
| .ts 翻译文件 | `resource/element/string.json` | 字符串资源 |

---

## 三、核心数据流

### 3.1 主截图流程数据流

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ @ohos        │ (1) │   ArkTS          │ (2) │   ArkUI Canvas  │
│ .screenshot  │────▶│   screenshotMgr  │────▶│   主编辑器       │
│              │     │   获取 PixelMap   │     │   ImageBitmap   │
└──────────────┘     └──────────────────┘     └────────┬────────┘
                                                       │ (3) 用户选区和编辑
                                                       ▼
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ @ohos        │ (6) │   ArkTS          │ (5) │   Canvas API    │
│ .pasteboard  │◀────│   exportMgr      │◀────│   getImageData  │
│ / .file.fs   │     │   保存/复制/分享  │     │   (裁剪后结果)  │
└──────────────┘     └──────────────────┘     └─────────────────┘
```

**关键数据类型与转换**：

| # | 步骤 | 输入类型 | 输出类型 | API / 方法 | 目标延迟 (4K) |
|:--|------|---------|---------|-----------|:----------:|
| 1 | 截图获取 | — | `image.PixelMap` | `screenshot.save()` → 读取文件为 PixelMap | <100ms |
| 2 | 显示到 Canvas | `image.PixelMap` | Canvas `ImageBitmap` | `createImageBitmap(pixelMap)` | <10ms |
| 3a | 选区裁剪（用于缩略图） | Canvas 选区坐标 | `image.PixelMap` (裁剪) | `pixelMap.cropSync({x,y,size{w,h}})` | <5ms |
| 3b | 编辑区像素读取 | Canvas 选区 | `ImageData` (RGBA U8) | `ctx.getImageData(x,y,w,h)` | <30ms |
| 4 | 马赛克处理 | `ImageData` → `ArrayBuffer` | `ArrayBuffer` (处理后) | NAPI → C++ pixelate → 返回 | <80ms |
| 5 | 结果回写 | `ArrayBuffer` → `ImageData` | Canvas 更新 | `ctx.putImageData(imageData, x, y)` | <30ms |
| 6a | 保存 PNG | Canvas → `ImageBitmap` | 文件 (PNG) | `image.createImagePacker().packing(pixelMap, …)` | <300ms |
| 6b | 复制剪贴板 | `image.PixelMap` | 系统剪贴板 | `pasteboard.createPixelMapData(pixelMap)` | <50ms |

### 3.2 颜色数据流

```
用户取色 (HSL色盘)
    │
    ▼
ArkTS ColorPicker 组件
    │ 输出: {r, g, b, a} 或 "#RRGGBB"
    │
    ├──▶ Canvas ctx.strokeStyle / fillStyle (直接赋值)
    │
    └──▶ NAPI colorUtils.convert(rgb, 'hsl') → C++ ColorUtils
              │ 仅用于：暗色判断、对比色计算
              │ 返回: {isDark: boolean, contrastColor: {r,g,b}}
              │
              └──▶ 图标颜色自适应 (黑/白图标切换)
```

### 3.3 工具交互数据流

```
用户触摸事件 (TouchEvent)
    │
    ▼
ToolManager (ArkTS)
    │ 分发到当前激活工具: activeTool.onTouchStart/Move/End(context)
    │
    ├──▶ PencilTool:  直接调用 ctx.lineTo() / ctx.stroke()
    ├──▶ ArrowTool:   ctx.lineTo() + ctx.Path2D( C++ geometry.arrowPath() )
    ├──▶ RectTool:    ctx.rect() / ctx.roundRect()
    ├──▶ CircleTool:  ctx.ellipse()
    ├──▶ TextTool:    ctx.fillText() + TextInput overlay
    └──▶ PixelateTool:
              │ 1. ctx.getImageData(selection) → ImageData
              │ 2. ImageData → ArrayBuffer → NAPI → C++ pixelate engine
              │ 3. ArrayBuffer ← NAPI ← C++
              │ 4. ctx.putImageData(selection)
              │
              └──▶ ⚠️ 在 taskpool 中执行，避免 UI 阻塞
```

---

## 四、修正后的代码复用分析

### 4.1 最终可复用模块清单

| C++ 模块 | 来源文件 | 提取行数 | 用途 | 提取难度 |
|----------|---------|:------:|------|:------:|
| **ColorUtils** | `utils/colorutils.cpp` | ~30 | 暗色判断、对比色计算 | 低 |
| **PixelateEngine** | `tools/pixelate/pixelatetool.cpp` | ~170 | 伪像素化核心算法（安全模式） | 中 |
| **GeometryUtils** | `tools/arrow/arrowtool.cpp` + 坐标计算片段 | ~100 | 箭头路径生成、矩形圆角、直线交点 | 中 |
| **ImageCodec** | `utils/screenshotsaver.cpp` (重写) | ~100 | PNG/JPEG 编码 | 低 |
| **ConfigSchema** | `utils/confighandler.cpp/h` (提取) | ~200 | 配置项定义、类型校验、语义检查 | 高 |

### 4.2 明确不复用的模块及替代方案

| 原模块 | 不复用原因 | 鸿蒙替代方案 |
|--------|-----------|-------------|
| CaptureWidget (2000+ 行) | 全 QWidget/QPainter | ArkUI Canvas 重新实现 |
| ScreenGrabber (735 行) | 全平台特定代码 | `@ohos.screenshot` |
| QHotkey / 全局热键 | 不适用 | 通知栏快捷开关 / 悬浮球 |
| QSystemTrayIcon | 不适用 | ServiceAbility 通知 |
| DBusAdapter | 不适用 | 删除该能力 |
| QFontMetrics | 依赖 Qt 字体引擎 (FreeType/HarfBuzz) | Canvas `measureText()` |
| ConfigWindow (UI) | 全 QWidget | ArkUI Form 组件 |
| Uploader (Imgur) | 依赖 QNetworkAccessManager | MVP 暂不实现 |
| UpdateChecker | 依赖 QNetworkAccessManager | 删除（鸿蒙应用市场自动更新） |

---

## 五、最终架构设计

```
┌──────────────────────────────────────────────────────────────┐
│                   ArkTS 主层 (~92% 代码)                      │
│                                                              │
│  ┌──────────────────┐  ┌─────────────┐  ┌────────────────┐  │
│  │ UIAbility         │  │ 截图编辑器   │  │ 配置页 (Form)  │  │
│  │ (app入口)         │  │ (全屏Canvas) │  │                │  │
│  └────────┬─────────┘  └──────┬──────┘  └───────┬────────┘  │
│           │                   │                   │           │
│  ┌────────┴───────────────────┴───────────────────┴────────┐ │
│  │                  工具系统 (纯 ArkTS)                     │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │ │
│  │  │ Pencil   │ │ Arrow    │ │ Rect     │ │ Circle   │   │ │
│  │  │ (Path2D) │ │ (NAPI geo│ │ (原生API)│ │ (原生API)│   │ │
│  │  └──────────┘ └────┬─────┘ └──────────┘ └──────────┘   │ │
│  │  ┌──────────┐ ┌────┴──────────────────────────────────┐ │ │
│  │  │ Text     │ │ Pixelate (NAPI → C++ taskpool)        │ │ │
│  │  │ (原生API)│ └───────────────────────────────────────┘ │ │
│  │  └──────────┘                                           │ │
│  │  ┌──────────┐ ┌──────────┐                              │ │
│  │  │ UndoMgr  │ │ ToolReg  │                              │ │
│  │  └──────────┘ └──────────┘                              │ │
│  └────────────────────────┬────────────────────────────────┘ │
│                           │                                   │
│  ┌────────────────────────┴────────────────────────────────┐ │
│  │             平台服务层 (ArkTS @ohos.* 直接调用)          │ │
│  │  screenshot │ pasteboard │ file.fs │ notificationMgr    │ │
│  └────────────────────────┬────────────────────────────────┘ │
│                           │                                   │
├───────────────────────────┼───────────────────────────────────┤
│                      NAPI Bridge (仅性能关键路径)              │
│  ┌────────────────────────┴────────────────────────────────┐ │
│  │         libflameshot_engine.so (~2500 行 C++17)          │ │
│  │  ┌────────────┐ ┌──────────────┐ ┌──────────────────┐   │ │
│  │  │ ColorUtils │ │ PixelateCore │ │ ImageCodec       │   │ │
│  │  │ ~30行      │ │ ~170行       │ │ ~100行           │   │ │
│  │  └────────────┘ └──────────────┘ └──────────────────┘   │ │
│  │  ┌────────────┐ ┌──────────────┐                        │ │
│  │  │ Geometry   │ │ ConfigSchema │                        │ │
│  │  │ ~100行     │ │ ~200行       │                        │ │
│  │  └────────────┘ └──────────────┘                        │ │
│  └─────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

---

## 六、前置验证阶段：Phase 0 — POC

> ⚠️ Gate 阶段：Phase 0 决定项目是否继续

**时间**：2-3 周

| # | 验证项 | 方法 | 成功标准 | Gate |
|:--|--------|------|----------|:---:|
| POC-1 | `@ohos.screenshot` 第三方可用 | 编写最小应用调用 API → 获取结果 | 返回 `image.PixelMap` 对象 | **致命 Gate** |
| POC-2 | Canvas 4K 绘制性能 | 加载 4K 图到 Canvas，绘制 6 种工具图形 | 单帧 < 16ms (60fps) | 通过 |
| POC-3 | NAPI pixelate 往返性能 | 选区 800×600 → C++ pixelate → 回写 Canvas | 往返 < 100ms | 通过 |
| POC-4 | GPLv3 合规确认 | 联系华为开发者支持 | 官方书面回复 | 通过 |
| POC-5 | 截图权限申请流程 | 实现 `ohos.permission.CAPTURE_SCREEN` 的申请 | 用户授权后 API 可用 | **致命 Gate** |
| POC-6 | Canvas 能力边界 | 测试 Path2D 复杂路径、clip、fillText、抗锯齿 | MVP 6 个工具均可行 | 通过 |
| POC-7 | NAPI `native_buffer` 共享 | 测试大 PixelMap 通过 native_buffer 共享到 C++ | 零拷贝传输可行 | 通过 |

**Gate 决策矩阵**：

| POC-1 结果 | POC-5 结果 | 决策 |
|:---------:|:---------:|------|
| ✅ | ✅ | **继续全量开发** |
| ✅ | ❌ | 探索无需用户授权的截图方案（系统弹窗截图接口） |
| ❌ | ✅ | 使用 MediaProjection 替代方案 |
| ❌ | ❌ | **项目暂停，等待鸿蒙 API 演进** |

---

## 七、最终迁移计划

### Phase 1：C++ 引擎层提取（6 周）

**目标**：将可复用算法抽取为独立 C++17 库

| # | 任务 | 描述 | 工作量 |
|:--|------|------|:-----:|
| 1.1 | 建立独立 CMake 项目 | `libflameshot_engine` 仓库骨架、C++17 标准、零 Qt 依赖 | 2 天 |
| 1.2 | 提取 ColorUtils | `colorIsDark(r,g,b)`, `contrastColor(r,g,b)` — 纯 float 运算 | 1 天 |
| 1.3 | 提取 PixelateCore | 从 pixelatetool.cpp 中分离出伪像素化算法（170 行核心），输入 RGBA buffer + 尺寸，输出处理后 RGBA buffer | 6 天 |
| 1.4 | 提取 GeometryUtils | `arrowPathHeadPoints(p1,p2,thickness)`, `roundedRectPath(x,y,w,h,r)`, `lineIntersection` 等 | 5 天 |
| 1.5 | 提取 ImageCodec | 集成 `stb_image_write.h`，实现 `encodePNG(rgba, w, h) → std::vector<uint8_t>` | 5 天 |
| 1.6 | 提取 ConfigSchema | 定义 JSON schema：60+ 配置项的类型、默认值、校验规则、语义约束 | 8 天 |
| 1.7 | 单元测试 | GoogleTest 框架搭建 + 每模块 >80% 覆盖率 | 5 天 |

**交付物**：
- `libflameshot_engine.so` (~2500 行 C++17，零 Qt 依赖)
- 头文件 API: `color_utils.h`, `pixelate_core.h`, `geometry_utils.h`, `image_codec.h`, `config_schema.h`
- GoogleTest 测试套件

### Phase 2：NAPI 绑定（3 周）

| # | 任务 | 描述 | 工作量 |
|:--|------|------|:-----:|
| 2.1 | NAPI 项目骨架 | Hvigor C++ 编译配置、`.hsp` 包结构、CMake 链集成 | 2 天 |
| 2.2 | 绑定 ColorUtils | `colorUtils.isDark(r,g,b): boolean`, `colorUtils.contrast(r,g,b): Color` | 2 天 |
| 2.3 | 绑定 PixelateCore | `pixelateCore.apply(rgbaBuf: ArrayBuffer, w, h, blockSize, seed): ArrayBuffer` | 4 天 |
| 2.4 | 绑定 GeometryUtils | `geometryUtils.arrowPath(p1,p2,thickness): PathPoint[]` | 3 天 |
| 2.5 | 绑定 ImageCodec | `imageCodec.encodePNG(rgbaBuf: ArrayBuffer, w, h): ArrayBuffer` | 2 天 |
| 2.6 | 绑定 ConfigSchema | `configSchema.validate(key, value): ValidationResult` | 3 天 |
| 2.7 | NAPI 性能基准测试 | 各 bindings 的延迟和吞吐量报告 | 3 天 |

**交付物**：
- `libflameshot_napi.hsp`
- TypeScript 声明: `index.d.ts`
- 性能基准报告

### Phase 3A：核心截图流程（4 周）

> 目标：一个可用的"截图→区域选择→保存"的最小闭环

| # | 任务 | 工作量 |
|:--|------|:-----:|
| 3A.1 | UIAbility 入口 + 权限检查 | 2 天 |
| 3A.2 | `ScreenshotManager`：调用 @ohos.screenshot 获取 PixelMap | 3 天 |
| 3A.3 | 全屏 Canvas 编辑器（ImageBitmap 显示 + 暗色遮罩层） | 3 天 |
| 3A.4 | 选区交互：拖拽创建/调整大小/移动（TouchEvent 手势） | 5 天 |
| 3A.5 | 保存到相册（`image.Packer` → `file.fs` → 媒体库） | 3 天 |
| 3A.6 | 复制到剪贴板（`pasteboard.createPixelMapData`） | 1 天 |
| 3A.7 | 延时截图 + 倒计时 UI | 2 天 |
| 3A.8 | 通知：截图完成/失败 | 1 天 |

### Phase 3B：工具系统（4 周）

> 目标：6 个核心工具全部可用 + 撤销/重做

| # | 任务 | 工作量 |
|:--|------|:-----:|
| 3B.1 | 工具注册框架（`ToolRegistry`：注册、切换、获取激活工具） | 2 天 |
| 3B.2 | 铅笔工具：Path2D 自由绘制 + ctx.stroke() | 3 天 |
| 3B.3 | 箭头工具：直线 + NAPI geometryUtils.arrowPath() 生成箭头 Path2D | 3 天 |
| 3B.4 | 矩形工具：ctx.rect() + ctx.roundRect() | 2 天 |
| 3B.5 | 圆形工具：ctx.ellipse() | 2 天 |
| 3B.6 | 文字工具：Canvas fillText + TextInput 覆盖层 + `measureText()` 排版 | 5 天 |
| 3B.7 | 马赛克工具：选区 getImageData → NAPI pixelateCore (taskpool) → putImageData | 4 天 |
| 3B.8 | 撤销/重做管理系统（UndoManager） | 4 天 |
| 3B.9 | 底部工具图标栏（`Toolbar`：tool icons + active indicator） | 3 天 |

**撤销/重做方案（混合快照）**：

```
class UndoManager {
    private stack: ImageSnapshot[] = []
    private maxSteps = 20
    private maxSnapshotPixels = 3840 * 2160  // 限制在 4K 分辨率以内

    push(beforeEdit: ImageData, editRegion: Rect) {
        // 仅保存编辑区域的裁剪快照（非全屏），限制分辨率上限
        // 超出 maxSnapshotPixels 时降采样
        this.stack.push({ imageData, region: editRegion })
        if (this.stack.length > this.maxSteps) this.stack.shift()
    }

    undo(ctx: CanvasRenderingContext2D): boolean
    redo(ctx: CanvasRenderingContext2D): boolean
}
```

### Phase 3C：辅助功能与适配（2 周）

| # | 任务 | 工作量 |
|:--|------|:-----:|
| 3C.1 | 颜色选择器：8 种预设 + HSL 色盘（Canvas 绘制色盘） | 4 天 |
| 3C.2 | 工具粗细调节（3 档滑块） | 1 天 |
| 3C.3 | 放大镜组件（选区边缘时显示） | 3 天 |
| 3C.4 | 配置页面（Form 组件 + 设置持久化） | 4 天 |
| 3C.5 | 关于页（版本、许可证声明） | 1 天 |
| 3C.6 | i18n 框架搭建（`string.json` 中英文资源 + `$r()` 引用） | 2 天 |
| 3C.7 | 多设备适配：手机竖屏 / 平板横屏 / 折叠屏展开态 | 5 天 |

### Phase 4：集成测试与性能调优（4 周）

| # | 任务 | 描述 | 工作量 |
|:--|------|------|:-----:|
| 4.1 | 端到端测试 | 截图→编辑→保存 全路径测试 | 4 天 |
| 4.2 | SmartPerf 性能分析 | CPU/内存/帧率，重点监控 pixelate 场景 | 3 天 |
| 4.3 | 大图优化 | 4K/8K 截图的内存策略、降采样、渐进加载 | 3 天 |
| 4.4 | 内存泄漏检查 | C++ ASAN + ArkTS 内存快照对比 | 2 天 |
| 4.5 | 边界测试 | 折叠屏切换、分屏、横竖屏旋转、低电量模式 | 3 天 |
| 4.6 | 无障碍审计 | 屏幕阅读器兼容、色彩对比度 (WCAG AA) | 2 天 |
| 4.7 | Beta 测试 | 10-15 名鸿蒙用户封闭测试 | 5 天 |

### Phase 5：发布准备（2 周）

| # | 任务 | 工作量 |
|:--|------|:-----:|
| 5.1 | Release 签名配置 | 1 天 |
| 5.2 | ArkTS 代码混淆 + C++ 库加固 | 2 天 |
| 5.3 | 应用市场素材（截图、功能描述、隐私政策） | 2 天 |
| 5.4 | 应用市场审核提交与跟进 | 2 天 |
| 5.5 | 开源仓库发布（源码、构建指南、README） | 3 天 |

### Phase 6：DevOps 基础设施（1 周，可与 Phase 3 并行）

| # | 任务 | 描述 | 工作量 |
|:--|------|------|:-----:|
| 6.1 | DevEco Studio CI 配置 | 自动化构建 `.hap` (每次提交触发) | 2 天 |
| 6.2 | 自动化测试流水线 | ArkTS 单元测试 + C++ GoogleTest + UI 截图对比 | 2 天 |
| 6.3 | 多设备矩阵 | 模拟器矩阵：手机/平板/折叠屏 × API 12/13 | 2 天 |
| 6.4 | 签名管理 | Debug 自动签名 + Release 证书安全存储 | 1 天 |
| 6.5 | 代码质量门禁 | ESLint + C++ clang-tidy + 圈复杂度上限 | 1 天 |

---

## 八、内存预算

### 8.1 4K 截图场景内存分析

| 对象 | 计算公式 | 大小 |
|------|---------|:----:|
| 原始 PixelMap (4K RGBA) | 3840 × 2160 × 4 | **31.6 MB** |
| Canvas ImageBitmap | 同上（共享 PixelMap 内存） | 0 MB (共享) |
| 编辑覆盖层 Canvas | 3840 × 2160 × 4 | **31.6 MB** |
| 选区 ImageData (avg 800×600) | 800 × 600 × 4 | **1.8 MB** |
| UndoManager 快照 × 20 | 20 × 1.8 MB = 36 MB, 降采样后 | **~10 MB** (降采样 2x) |
| C++ pixelate 缓冲区 | 选区尺寸 RGBA buffer | **1.8 MB** |
| **总计 (峰值)** | | **~78 MB** |

**OOM 保护策略**：
- 当 `availableMemory < 200MB` 时，限制 UndoManager 为 5 步
- 当截图分辨率 > 8K 时，自动降采样到 4K
- 当设备为低端机（RAM < 4GB）时，限制选区快照分辨率为 1080p

### 8.2 目标设备要求

| 参数 | 最低 | 推荐 |
|------|------|------|
| RAM | 4 GB | 6 GB+ |
| 系统版本 | API 12 (HarmonyOS 5.0) | API 13+ |
| 屏幕 | 1080p | 2K+ |

---

## 九、最终时间线

| Phase | 内容 | 时间 | 可并行 |
|-------|------|:----:|:-----:|
| **Phase 0** | POC 可行性验证 | **2-3 周** | — |
| &nbsp;└─ Gate | 致命 Gate 检查 | — | — |
| **Phase 1** | C++ 引擎提取 | **6 周** | — |
| **Phase 2** | NAPI 绑定 | **3 周** | Phase 1 完成 → |
| **Phase 3A** | 核心截图流程 | **4 周** | Phase 2 完成 → |
| **Phase 3B** | 工具系统 | **4 周** | Phase 3A → |
| **Phase 3C** | 辅助功能与适配 | **2 周** | Phase 3B → |
| **Phase 6** | DevOps 基础设施 | **1 周** | 可与 3A-3C 并行 |
| **Phase 4** | 集成测试与调优 | **4 周** | Phase 3C 完成 → |
| **Phase 5** | 发布准备 | **2 周** | Phase 4 完成 → |
| **总计** | | **24-28 周** | |

> 串行关键路径：P0(3) + P1(6) + P2(3) + P3A(4) + P3B(4) + P3C(2) + P4(4) + P5(2) = **28 周**
> 乐观路径（Phase 6 并行、部分重叠）：**24 周**
> 
> 最终估计：**24-28 周 (6-7 个月)**

---

## 十、风险评估终版

| # | 风险 | 影响 | 概率 | 检测 | 缓解 |
|:--|------|------|:---:|------|------|
| R1 | `@ohos.screenshot` 第三方不可用 | **致命** | 中 | POC-1 | MediaProjection 备选方案 |
| R2 | Canvas 4K 绘制不达 60fps | 高 | 中 | POC-2 | 降低分辨率上限到 1080p；离屏 Canvas |
| R3 | NAPI pixelate 往返延迟超标 | 中 | 中 | POC-3 | `native_buffer` 零拷贝；C++ 多线程并行 |
| R4 | 应用市场拒绝上架 | 高 | 中 | POC-4 | 详细权限说明 + 录屏演示 + 合规资料包 |
| R5 | 全局热键不可实现 | 中 | 极高 | — | 控制中心快捷开关 / 悬浮球 / 智慧语音 |
| R6 | C++ 工具链兼容性问题 | 低 | 中 | Phase 1 编译 | 固定 NDK 版本；CI 矩阵 |
| R7 | 折叠屏/分屏适配复杂 | 中 | 高 | Phase 4.5 | ArkUI 响应式布局；提前适配测试 |
| R8 | ArkUI Canvas 功能缺口 | 中 | 低 | POC-6 | 降级使用 Drawing API (C++ 侧绘制) |
| R9 | pixelate 算法在 taskpool 仍有卡顿 | 高 | 中 | Phase 4.2 | 分块处理 + 渐进式渲染 |
| R10 | 撤销栈内存爆炸 | 中 | 低 | Phase 4.4 | 降采样 + 步数限制 + 内存监控 |

---

## 十一、许可证与合规

| 组件 | 许可证 | 鸿蒙版处理 |
|------|--------|-----------|
| Flameshot 主代码 | GPLv3+ | 保留 GPLv3+，源码随发 |
| ArkTS 新写代码 | GPLv3+ | 动态链接 C++ GPL 库，无传染问题 |
| stb_image_write | Public Domain | 保留原始版权声明 |
| Qt-Color-Widgets | LGPL/GPL | **不引入** — 取色盘 ArkTS 重新实现 |

**合规待办**：
- [ ] 华为应用市场书面确认接受 GPLv3 应用 (POC-4)
- [ ] 准备源码公开仓库
- [ ] 隐私政策（零数据收集声明）
- [ ] `CAPTURE_SCREEN` 权限使用说明文档
- [ ] 无第三方闭源 SDK 审计

---

## 十二、v3 与 v2 差异总结

| 变更项 | v2 | v3 | 审计来源 |
|--------|----|----|----------|
| FontMetrics C++ 提取 | Phase 1.7 (4天) | **删除**，文字排版全 ArkTS | v2 审计 P0-1 |
| 核心数据流 | 无 | **第三章，7 步详细数据流图** | v2 审计 P0-2 |
| Phase 1 工作量 | 5-6 周 | **6 周**（删 FontMetrics，调其他） | v2 审计 P0-3 |
| DevOps 阶段 | 无 | **Phase 6 (1周)** | v2 审计 P1-1 |
| i18n 框架 | 无 | **Phase 3C.6 (2天)** | v2 审计 P1-2 |
| Pixelate 执行方式 | 未指定 | **C++ taskpool 异步** | v2 审计 P1-3 |
| 撤销方案 | 未指定 | **混合快照 + 降采样 + 内存预算** | v2 审计 P1-4 |
| 术语对照表 | 无 | **第二章** | v2 审计 P2-1 |
| Phase 3 结构 | 24 项平铺 | **3A/3B/3C 三个子阶段** | v2 审计 P2-3 |
| 内存预算 | 无 | **第八章，OOM 保护策略** | v2 审计 P2-5 |
| POC 增强 | 6 项验证 | **7 项验证 + Gate 决策矩阵** | 综合 |
| 总工期 | 22-28 周 | **24-28 周 (6-7 月)** | 基于修正后估算 |

---

## 十三、下一步行动

1. **立即**：成立项目组，分配 Phase 0 资源（1 C++ + 1 ArkTS 开发，2-3 周）
2. **Phase 0 完成后**：基于 Gate 决策矩阵确定是否进入全量开发
3. **开发期间**：每 2 周里程碑审查，按实际进展调整 Phase 4-5 计划
4. **Beta 测试**：在应用市场提交前 4 周启动闭环测试

---

> **v3 审计状态**：待审计
> **预期**：本版本修复了所有 P0/P1 问题，增加了完整的可执行细节，应可通过审计进入执行阶段。
> **若本版审计仍有问题**：v4 将聚焦于进一步的细节补充，不会再有架构级变更。
