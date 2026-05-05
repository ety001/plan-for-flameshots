# Flameshot 迁移至鸿蒙系统（HarmonyOS）方案 v1

> 制定日期：2026-01-28
> 版本：v1（初始版）
> 状态：待审计

---

## 一、项目概述

### 1.1 源项目分析

Flameshot 是一个功能强大的跨平台截图工具，当前支持 Linux、Windows、macOS。

| 维度 | 数据 |
|------|------|
| 语言 | C++20 |
| 框架 | Qt 6 (Core, Gui, Widgets, Network, Svg, DBus) |
| 构建系统 | CMake 3.22+ |
| 源码规模 | 225 文件, ~25,000 行 C++ |
| 许可证 | GPLv3+ |
| 当前版本 | v14.0.0 |

### 1.2 核心技术栈分析

```
src/
├── core/        # 应用核心：Flameshot 单例、截图请求、D-Bus 适配器
├── cli/         # 命令行接口：CommandLineParser
├── config/      # 配置管理：ConfigHandler (QSettings 持久化)
├── tools/       # 工具系统：CaptureTool 抽象基类 + 24 种工具子类
├── widgets/     # UI 组件：CaptureWidget (主编辑器)、面板、托盘图标
└── utils/       # 工具类：ScreenGrabber (屏幕抓取)、Confighandler
```

### 1.3 平台耦合点分析

| 耦合点 | Linux | Windows | macOS | 鸿蒙影响度 |
|--------|-------|---------|-------|-----------|
| 屏幕抓取 | X11/xdg-portal/DBus | GDI/QScreen | CoreGraphics | **极高** |
| 全局热键 | 手动配置 | QHotkey | QHotkey | **极高** |
| IPC | D-Bus | KDSingleApp | KDSingleApp | **极高** |
| 系统托盘 | QSystemTrayIcon | QSystemTrayIcon | 无 | **极高** |
| 剪贴板 | QClipboard | QClipboard | QClipboard | **高** |
| 文件系统 | QDir/QFileInfo | QDir/QFileInfo | QDir/QFileInfo | **中** |
| 配置存储 | QSettings (INI) | QSettings (INI) | QSettings (plist) | **中** |
| UI 渲染 | QPainter/QWidget | QPainter/QWidget | QPainter/QWidget | **极高** |
| 翻译 | Qt Linguist (.ts) | Qt Linguist (.ts) | Qt Linguist (.ts) | **中** |

---

## 二、鸿蒙系统平台分析

### 2.1 HarmonyOS 技术特性

| 特性 | 说明 |
|------|------|
| 开发语言 | ArkTS (主推)、C/C++ (NAPI)、JavaScript |
| UI 框架 | ArkUI（声明式 UI，类 SwiftUI/Flutter） |
| 应用模型 | Stage 模型（Ability、UIAbility、ServiceExtensionAbility） |
| 图形渲染 | ArkGraphics 2D (基于 Skia) |
| 构建系统 | Hvigor + hpm (HarmonyOS Package Manager) |
| 包格式 | .hap / .hsp / .app |
| IDE | DevEco Studio |

### 2.2 HarmonyOS 关键 API 对应关系

| Flameshot 需求 | HarmonyOS API |
|---------------|---------------|
| 屏幕截图 | `@ohos.screenshot` (系统级, 需 ohos.permission.CAPTURE_SCREEN) |
| 窗口管理 | `@ohos.window` |
| 剪贴板 | `@ohos.pasteboard` |
| 文件系统 | `@ohos.file.fs` |
| 全局快捷键 | `@ohos.multimodalInput.inputConsumer` (受限) |
| 通知 | `@ohos.notificationManager` |
| 后台服务 | ServiceExtensionAbility |
| 图片处理 | `@ohos.multimedia.image` (PixelMap) |
| Canvas 绘制 | ArkUI Canvas 组件 / `@ohos.graphics.drawing` |
| 数据持久化 | `@ohos.data.preferences` |

### 2.3 Qt 6 在鸿蒙的现状

- **无官方支持**：Qt 官方未发布 HarmonyOS 版本
- **社区尝试**：存在 Qt for OpenHarmony 的社区移植项目（qt-ohos），但处于早期阶段
- **技术障碍**：鸿蒙不使用 X11/Wayland，QPA (Qt Platform Abstraction) 需要全新实现
- **结论**：直接使用 Qt 6 迁移不可行

---

## 三、迁移策略（推荐方案）

### 3.1 策略选择：C++ 核心复用 + ArkUI 壳层 + NAPI 桥接

```
┌─────────────────────────────────────────────────────┐
│                   ArkUI 壳层                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ 截图编辑器 │  │ 配置面板  │  │ 工具选择/属性面板 │  │
│  │ (Canvas)  │  │ (Form)   │  │ (List/Tab)       │  │
│  └─────┬─────┘  └────┬─────┘  └────────┬─────────┘  │
│        │              │                 │             │
├────────┼──────────────┼─────────────────┼─────────────┤
│        │         NAPI Bridge            │             │
│  ┌─────┴──────────────┴─────────────────┴──────────┐  │
│  │          C++ 核心层 (libflameshot_core.so)       │  │
│  │  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │  │
│  │  │ 工具引擎  │  │ 图像处理  │  │ 配置管理器     │  │  │
│  │  │ (ToolSys)│  │ (ImgProc)│  │ (ConfigMgr)   │  │  │
│  │  └──────────┘  └──────────┘  └───────────────┘  │  │
│  └─────────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────────┤
│              鸿蒙平台抽象层 (HOS Platform)            │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │ 屏幕抓取  │  │ 剪贴板   │  │ 文件系统/持久化   │   │
│  │ Screenshot│  │ Clipboard│  │ File/Preferences  │   │
│  └──────────┘  └──────────┘  └──────────────────┘   │
└─────────────────────────────────────────────────────┘
```

### 3.2 策略理由

1. **工具系统可复用**：CaptureTool 体系（24 种工具）的核心逻辑是纯数学运算 + 状态管理，与 Qt 的耦合主要在绘制 API，可通过抽象接口解耦
2. **图像处理可复用**：颜色处理、像素操作等算法与平台无关
3. **配置管理可复用**：ConfigHandler 的逻辑（key-value 存储、值校验）可抽象后对接 `@ohos.data.preferences`
4. **UI 必须重写**：QWidget/QPainter 在鸿蒙无替代方案，ArkUI 是唯一官方 UI 方案
5. **平台层必须重写**：屏幕抓取、剪贴板、热键等完全依赖 OS API

### 3.3 不可行策略

- ❌ **直接移植 Qt**：需要实现 QPA 鸿蒙后端（量级相当于重写半个 Qt）
- ❌ **Linux 兼容层**：HarmonyOS Next 去除 AOSP 兼容层，无 Linux 二进制兼容
- ❌ **Flutter/React Native**：引入额外框架，且屏幕截图能力同样受限

---

## 四、详细迁移计划

### Phase 1：核心解耦与抽象层设计（预计 3-4 周）

**目标**：将 C++ 代码中与平台无关的核心逻辑抽取为独立库

| 任务 | 描述 | 工作量 |
|------|------|--------|
| 1.1 | 创建 `libflameshot_core` CMake 目标，剥离 Qt 依赖 | 5 天 |
| 1.2 | 定义平台抽象接口 `IPlatformScreenshot`、`IPlatformClipboard`、`IPlatformConfig` | 3 天 |
| 1.3 | 重构 CaptureTool 体系，将 QPainter 调用替换为抽象 `IRenderContext` | 7 天 |
| 1.4 | 重构 ConfigHandler，将 QSettings 替换为 `IConfigBackend` | 3 天 |
| 1.5 | 编写单元测试验证核心逻辑正确性 | 5 天 |

**交付物**：
- `libflameshot_core.a`（静态库，零 Qt 依赖）
- 平台抽象头文件集合 `include/platform/`
- 核心逻辑单元测试

### Phase 2：鸿蒙平台层实现（预计 3-4 周）

**目标**：在鸿蒙上实现所有平台抽象接口

| 任务 | 描述 | 工作量 |
|------|------|--------|
| 2.1 | 实现 `HOSScreenshot`：封装 `@ohos.screenshot` API | 4 天 |
| 2.2 | 实现 `HOSClipboard`：封装 `@ohos.pasteboard` API | 2 天 |
| 2.3 | 实现 `HOSConfig`：封装 `@ohos.data.preferences` | 2 天 |
| 2.4 | 实现 `HOSFileSystem`：封装 `@ohos.file.fs` | 2 天 |
| 2.5 | 实现图像编解码适配（PixelMap ↔ 内部格式） | 4 天 |
| 2.6 | 处理屏幕截图权限申请流程（`ohos.permission.CAPTURE_SCREEN`） | 3 天 |
| 2.7 | 编写平台层集成测试 | 3 天 |

**交付物**：
- `libflameshot_platform_hos.so` 鸿蒙平台实现库
- 权限申请 UI 流程
- 集成测试用例

### Phase 3：NAPI 桥接层（预计 2-3 周）

**目标**：建立 ArkTS 与 C++ 核心的通信通道

| 任务 | 描述 | 工作量 |
|------|------|--------|
| 3.1 | 定义 NAPI 接口协议（TypeScript 类型声明 + C++ 实现） | 3 天 |
| 3.2 | 实现工具系统 NAPI 绑定（工具列表、选择、参数传递） | 5 天 |
| 3.3 | 实现图像数据 NAPI 绑定（PixelMap 传递、格式转换） | 4 天 |
| 3.4 | 实现配置管理 NAPI 绑定 | 2 天 |
| 3.5 | 编写 NAPI 层单元测试 | 3 天 |

**交付物**：
- `libflameshot_napi.so` NAPI 桥接库
- TypeScript 类型声明文件
- NAPI 层测试用例

### Phase 4：ArkUI 界面层重写（预计 4-6 周）

**目标**：用 ArkUI 重新实现所有 UI

| 任务 | 描述 | 工作量 |
|------|------|--------|
| 4.1 | 实现截图主界面（全屏 Canvas + 选区高亮） | 8 天 |
| 4.2 | 实现工具选择栏（底部面板，参考原 SidePanelWidget） | 4 天 |
| 4.3 | 实现颜色选择器（取色盘 + 预设颜色） | 4 天 |
| 4.4 | 实现工具属性面板（粗细/字号/颜色等调节） | 3 天 |
| 4.5 | 实现放大镜组件 | 3 天 |
| 4.6 | 实现配置界面（设置页） | 5 天 |
| 4.7 | 实现截图历史/Imgur 上传界面 | 3 天 |
| 4.8 | 实现托盘/通知集成 | 3 天 |
| 4.9 | 实现启动器界面（CaptureLauncher） | 2 天 |
| 4.10 | 界面适配：手机竖屏 + 平板横屏 + 折叠屏 | 5 天 |

**交付物**：
- 完整 ArkUI 界面
- 多设备适配

### Phase 5：功能集成与调优（预计 2-3 周）

| 任务 | 描述 | 工作量 |
|------|------|--------|
| 5.1 | 全流程联调：截图 → 编辑 → 保存/分享 | 5 天 |
| 5.2 | 性能优化：大分辨率截图处理、Canvas 渲染帧率 | 4 天 |
| 5.3 | 内存优化：PixelMap 生命周期管理 | 3 天 |
| 5.4 | 全局快捷键集成（如鸿蒙系统支持） | 2 天 |
| 5.5 | 端到端测试 | 4 天 |

### Phase 6：打包与发布（预计 1-2 周）

| 任务 | 描述 | 工作量 |
|------|------|--------|
| 6.1 | 编写 Hvigor 构建脚本 | 2 天 |
| 6.2 | 生成 .hap/.app 包 | 1 天 |
| 6.3 | 签名与安全审查 | 2 天 |
| 6.4 | 上架华为应用市场准备（截图、描述、隐私政策） | 2 天 |

---

## 五、关键技术风险与缓解措施

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|----------|
| 鸿蒙截图 API 功能不足（无法区域截图） | 高 | 中 | 方案 2.1 实现全屏截图后在 Canvas 上裁剪 |
| 全局热键在鸿蒙受限 | 中 | 高 | 使用悬浮窗/SysPulldown 快捷开关替代 |
| NAPI 性能瓶颈（大图传输） | 中 | 中 | 共享内存（native_buffer）传输 PixelMap |
| ArkUI Canvas 表现力不足 | 高 | 低 | ArkUI Canvas 基于 Skia，功能足够；复杂效果用 native Drawing API |
| 应用审核不通过（截图权限敏感） | 高 | 中 | 详细说明使用场景，申请受限权限时提供录屏说明 |
| C++ 工具类到 TS 的类型映射复杂 | 中 | 中 | 使用代码生成器自动生成 NAPI 绑定 |
| 鸿蒙版本碎片化 | 低 | 中 | 最低支持 API 12 (HarmonyOS 5.0) |

---

## 六、功能取舍建议

### 保留功能
- ✅ GUI 区域截图（核心功能）
- ✅ 全屏截图
- ✅ 截图编辑（画笔、箭头、矩形、圆形、文字、马赛克、标记）
- ✅ 撤销/重做
- ✅ 保存到本地
- ✅ 复制到剪贴板
- ✅ 延时截图
- ✅ 命令行接口（简化版，via AA 命令）

### 暂缓/裁剪功能
- ⚠️ Imgur 上传（v1 不实现，后续迭代）
- ⚠️ Pin 钉图功能（鸿蒙窗口管理限制）
- ⚠️ D-Bus 远程调用（无对应机制，用 ServiceAbility 替代）
- ⚠️ 自定义截图文件名模式（简化实现）
- ⚠️ 多语言翻译（v1 仅中英文）

---

## 七、团队与时间预估

| 角色 | 人数 | 投入周期 |
|------|------|----------|
| C++ 架构师 | 1 | 全周期 (15-22 周) |
| ArkTS/ArkUI 开发 | 2 | Phase 3-6 (10-14 周) |
| 鸿蒙平台开发 | 1 | Phase 2,5 (7 周) |
| QA 测试 | 1 | Phase 5,6 (5 周) |

**总工时预估**：15-22 周（4-6 个月），3-5 人团队。

---

## 八、总结

本方案采用 **"保留 C++ 核心 + 重写 UI/平台层"** 的混合策略，将 Flameshot 约 25,000 行 C++ 代码中约 40% 的平台无关逻辑（工具系统、图像处理算法、配置管理）抽取为独立库，通过 NAPI 桥接到 ArkUI。剩余 60%（UI 组件、平台 API 调用）在鸿蒙上全新实现。

此策略在保持核心功能完整性的同时，控制了迁移范围，预计 4-6 个月可完成可发布版本。

---

> 审计状态：待审计
> 下一版本预计变更：根据审计反馈调整策略选择、补充细节、修正估算
