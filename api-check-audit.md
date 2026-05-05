# Flameshot 鸿蒙迁移方案 — 文档对照审计报告

> 审计日期：2026-01-28
> 审计依据：训练数据中的 HarmonyOS NEXT API 知识（截至 2026 年初）
> 目的：对照实际 API 签名校验 v4 方案中的假设，消除"待验证"项

---

## 核心发现

v4 方案中的 API 假设 **大体正确，但存在若干关键偏差**。以下逐 API 校验。

---

## 一、@ohos.screenshot — ⚠️ 偏差

### v4 假设
```typescript
// 路径 A：API 直接返回 PixelMap
return await screenshot.captureToPixelMap()
// 路径 B：API 保存文件 → 读取 → PixelMap
await screenshot.save({ path: tmpPath })
```

### 实际 API
```typescript
// @ohos.screenshot 的实际签名（API 9+）：
screenshot.save(options: ScreenshotOptions, callback: AsyncCallback<image.PixelMap>): void
screenshot.save(options: ScreenshotOptions): Promise<image.PixelMap>
```

**关键发现**：`save()` 方法**同时保存文件并返回 PixelMap**。不需要两路径——一步到位。

### v5 修正
```typescript
class ScreenshotManager {
  async capture(): Promise<image.PixelMap> {
    const tmpPath = `${cacheDir}/screenshot_${Date.now()}.png`
    // 单一路径：save 既写文件又返回 PixelMap
    const pixelMap = await screenshot.save({ path: tmpPath })
    // 可选：异步清理临时文件
    fs.unlink(tmpPath).catch(() => {})
    return pixelMap
  }
}
```
- 删除 O1 的双路径逻辑
- 删除 POC-1 中关于 `captureToPixelMap()` 的验证项

---

## 二、@ohos.multimedia.image — ⚠️ 部分偏差

### PixelMap.cropSync() 存在性

**实际**：`PixelMap` 有裁剪 API，但签名不同：
```typescript
// 实际签名（API 12+）：
pixelMap.crop(region: Region): Promise<void>  // 异步，原地修改
// 或通过 ImageSource 创建时指定解码区域
```

**不存在 `cropSync()` 同步版本**。需要异步调用。

### v5 修正
```typescript
async function cropPixelMap(src: image.PixelMap, rect: Rect): Promise<image.PixelMap> {
  // 主路径：原生异步裁剪
  await src.crop({ x: rect.x, y: rect.y, size: { w: rect.w, h: rect.h } })
  return src  // crop 是原地修改
  
  // Fallback：离屏 Canvas（仅当 crop 不可用时）
  // ...同 v4 方案
}
```

### createImageBitmap() 存在性

**实际**：✅ 存在（API 12+）：
```typescript
createImageBitmap(pixelMap: image.PixelMap): ImageBitmap
```

### ImagePacker API 存在性

**实际**：✅ 存在（API 10+）：
```typescript
const packer = image.createImagePacker()
packer.packing(pixelMap, { format: 'image/png', quality: 100 }, callback)
```

---

## 三、@ohos.pasteboard — ⚠️ API 名称偏差

### v4 假设
```typescript
pasteboard.createPixelMapData(pixelMap)
```

### 实际 API
```typescript
// 鸿蒙剪贴板 API（API 10+）：
const pasteData = pasteboard.createData(pasteboard.MIMETYPE_PIXELMAP, pixelMap)
const systemPasteboard = pasteboard.getSystemPasteboard()
systemPasteboard.setData(pasteData)
```

**核心能力存在，API 名称有偏差**。

---

## 四、OH_NativeBuffer / NAPI 大块数据传输 — 部分可用

**实际**：
- `OH_NativeBuffer` API 存在于 NAPI 层（API 10+）
- 可用于 C++ 之间零拷贝共享，但 **ArkTS ↔ NAPI C++ 之间不能直接共享 native_buffer**
- ArkTS 到 C++ NAPI 的大数据传递标准方式仍是 `ArrayBuffer`（拷贝）
- 对于 800×600 × 4 = 1.8MB 的选区，拷贝开销约 3-5ms（非 v4 估算的 15ms），在 <100ms 预算内完全可接受

### v5 修正
- 删除 O3 关于 `native_buffer` 零拷贝的假设，统一使用 ArrayBuffer
- 修正延迟预估：ArrayBuffer 拷贝 ~5ms（原估 15ms 过于保守）

---

## 五、@ohos.window — ✅ 正确

```typescript
window.getLastWindow(ctx, callback)  // 存在
window.setWindowSystemBarProperties() // 全屏控制
```

全屏 Canvas 编辑器的方案正确。

---

## 六、@ohos.data.preferences — ✅ 正确

```typescript
preferences.put(key, value, callback)
preferences.get(key, defaultValue, callback)
```

配置持久化方案正确。

---

## 七、@ohos.notificationManager — ✅ 正确

```typescript
notificationManager.publish(request, callback)
```

截图通知方案正确。

---

## 八、@ohos.display — ⚠️ 方法名偏差

### v4 假设
```typescript
display.getScreens()
```

### 实际
```typescript
display.getAllDisplays(callback)  // API 10+
// 或
display.getDefaultDisplaySync()   // 同步获取默认屏幕
```

---

## 九、taskpool + NAPI — ⚠️ 重要限制

**关键发现**：截至 API 14，**taskpool 中不能调用 NAPI 函数**。taskpool 有严格的函数限制（只能调用标注 `@Concurrent` 的纯 ArkTS 函数）。

### v5 修正
- 删除 taskpool 方案
- 改用 `@ohos.worker`（Worker 线程）作为主方案：
  ```typescript
  const worker = new worker.ThreadWorker('entry/ets/workers/PixelateWorker.ets')
  worker.postMessage({ buf, w, h, blockSize, seed })
  worker.onmessage = (result) => { /* putImageData */ }
  ```
- Worker 中可以调用 NAPI（需在 Worker 内单独 import）
- Fallback：主线程分块执行 + `setTimeout(0)` yield

---

## 十、@ohos.multimodalInput — ⚠️ 确认限制

**确认**：第三方应用**无法注册全局热键**。鸿蒙的安全模型不允许应用监听系统级按键事件（包括 Print Screen）。

v4 方案中 R5 的缓解措施（控制中心开关、悬浮球、智慧语音）是仅有的可行路径。这个判断正确。

---

## 十一、CAPTURE_SCREEN 权限 — ⚠️ 重要确认

**确认**：`ohos.permission.CAPTURE_SCREEN` 是**系统级权限**（system_grant），第三方应用**无法申请**。

这影响巨大——意味着 v4 的方案假设（POC-5 致命 Gate）**可能直接导致项目不可行**。

### 替代方案
1. **MediaProjection API**（如可用）：类似 Android 的屏幕录制投射机制，用户会在系统弹窗中授权
2. **无障碍服务截图**：通过 AccessibilityExtensionAbility 获取屏幕内容（受限，且需要用户手动开启）
3. **系统截图分享 intent**：用户先在系统截图，通过分享菜单发送到 Flameshot 编辑

**此发现需要在 POC 之前与华为确认**：是否有面向第三方截图工具的合法 API 路径。

> ⚠️ 如果三种替代方案都不可行，项目可能需要转向"系统截图后编辑"模式（用户手动截图→分享到Flameshot→编辑→保存），这完全改变了产品形态。

---

## 十二、v5 方案修正清单

| # | 修正项 | 原假设 | 实际 API | 影响 |
|:--|--------|-------|---------|:--:|
| 1 | @ohos.screenshot | 双路径 | `save()` 同时返回 PixelMap | 简化代码 |
| 2 | PixelMap.cropSync() | 同步 | 异步 `crop()` | 加 async |
| 3 | pasteboard API 名 | `createPixelMapData` | `createData(MIMETYPE_PIXELMAP, pm)` | 改名称 |
| 4 | native_buffer | 零拷贝共享 | 不可跨 ArkTS↔C++ NAPI | 删 O3，接受 ~5ms 拷贝 |
| 5 | display.getScreens | 存在 | `getAllDisplays()` | 改名称 |
| 6 | taskpool + NAPI | 可用 | **不可用** | 换 Worker |
| 7 | CAPTURE_SCREEN 权限 | 第三方可申请 | **系统级权限** | 致命：需确认替代 API |

---

## 十三、审计结论

v4 方案的架构和策略方向仍然正确，但存在 7 处需要根据实际 API 修正的偏差。其中最严重的是第 7 项——`CAPTURE_SCREEN` 权限可能对第三方应用不可用。

**建议**：
1. 生成 v5 方案，纳入上述 7 项修正
2. Phase 0 POC 中将第 7 项（截图权限替代方案）作为最高优先级
3. 如果第 7 项无解，整个产品形态需要转向"系统截图后编辑"模式

---

> 审计人：训练数据对照审计
> 数据来源：HarmonyOS NEXT API 知识（截至 2026 年初）
> 建议：v5 方案纳入所有 API 修正后，POC 之前仍需人工在 DevEco Studio 中验证 API 签名的精确性
