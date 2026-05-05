# Flameshot 鸿蒙迁移方案 — 审计报告 v2

> 审计日期：2026-01-28
> 被审计版本：v2-migration-plan.md
> 审计方法：深层源码验证 + 依赖链追踪 + 可落地性审查

---

## 审计结论：通过（有条件），可进入执行准备

v2 方案纠正了 v1 的核心问题：可复用率修正为 16%、架构调整（平台层→ArkTS）、新增 POC 阶段、MVP 范围定义。方案已具备基本可落地性。以下为需要修正的残留问题（P0/P1）和下一版细化建议。

---

## 一、v2 残留问题

### P0：阻塞性问题（必须在 v3 修正）

#### P0-1：FontMetrics 提取不可行

**问题**：v2 Phase 1.7 计划从 C++ 代码中提取 "FontMetrics Calculator"，但：

- 原 Flameshot 的文字工具（texttool.cpp）使用 `QFont` 和 `QFontMetrics` 进行文字排版
- `QFontMetrics` 依赖完整的 Qt 字体引擎（FreeType + HarfBuzz + 平台字体后端）
- 提取这部分意味着在 C++ 层引入 FreeType + HarfBuzz（约 2MB 额外依赖），代价远超收益
- 且最终渲染在 ArkUI Canvas 上进行，Canvas 使用鸿蒙系统字体，与 FreeType 渲染结果可能有差异

**建议 v3**：
- 删除 Phase 1.7 (FontMetrics Calculator)
- 在 Phase 3 的文字工具中完全使用 ArkUI Canvas 的 `measureText()` API 进行排版
- 文字工具逻辑 100% 放在 ArkTS 侧

#### P0-2：数据流路径不清晰

**问题**：v2 描述了三层架构（ArkTS UI → NAPI → C++），但未明确关键数据流：

```
@ohos.screenshot → ??? → Canvas 显示 → ??? → C++ pixelate → ??? → Canvas 重绘 → ??? → save
```

每个 `???` 都涉及数据格式转换（PixelMap ↔ ImageBitmap ↔ ArrayBuffer ↔ raw RGBA），任何一个转换点都可能是性能瓶颈或内存热点。

**建议 v3**：增加一个 "核心数据流" 章节，用精确的类型描述每个转换步骤：

| 步骤 | 输入类型 | 输出类型 | 转换方法 | 预估开销 |
|------|---------|---------|---------|:------:|
| 截图获取 | — | `image.PixelMap` | `screenshot.save()` | <50ms |
| 显示到 Canvas | `image.PixelMap` | Canvas `ImageBitmap` | `createImageBitmap()` | <5ms |
| 选区裁剪 | Canvas 状态 | Canvas `ImageData` | `getImageData()` | <20ms |
| 马赛克处理 | `ImageData` RGBA | Uint8Array | NAPI → C++ pixelate | <50ms (4K) |
| 结果回写 | Uint8Array | Canvas `ImageData` | `putImageData()` | <20ms |
| 保存 | Canvas `ImageBitmap` | 文件 | `image.Packer` | <200ms (PNG) |

#### P0-3：Phase 1 工作量仍偏乐观

**问题**：v2 Phase 1 (C++ 引擎提取 5-6 周)，基于对实际代码的审查：

| 模块 | v2 估算 | 审计修正 | 理由 |
|------|:------:|:------:|------|
| ColorUtils | 3 天 | **1 天** | 仅 2 个函数，非常规整 |
| Pixelate 核心 | 4 天 | **6 天** | 需要从 QImage/QPainter/QPixmap 重上下文中分离纯算法；170 行核心逻辑需要仔细重构 |
| Geometry 工具 | 5 天 | **5 天** | 合理 |
| ImageCodec | 3 天 | **5 天** | 原实现靠 QPixmap::save() 一行搞定；需要集成 stb_image_write 并处理 RGBA→PNG 管道 |
| ConfigSchema | 5 天 | **8 天** | ConfigHandler 定义约 60+ 配置项，每项有类型/默认值/校验器；提取 schema 本身就是反向工程 |
| ~~FontMetrics~~ | 4 天 | **删除** | P0-1 |
| 单元测试 | 4 天 | **5 天** | 需要建立独立测试框架（GoogleTest）+ 每个模块的测试用例 |
| **合计** | 28 天 (5.6 周) | **30 天 (6 周)** | 删除 FontMetrics 抵消了部分修正 |

### P1：重要建议（建议在 v3 纳入）

#### P1-1：缺少 CI/CD 设计

v2 完全没有提及开发和发布流水线。鸿蒙项目需要：
- DevEco Studio 构建流水线
- 自动化测试（ArkTS 单元测试 + C++ 单元测试 + UI 自动化测试）
- 签名管理（Debug/Release 证书）
- 多设备矩阵测试（手机/平板/折叠屏模拟器）

**建议 v3**：增加 Phase 6 — DevOps 基础设施（1 周）

#### P1-2：缺少国际化框架设计

v2 MVP 包含"中文本地化"，但未设计国际化框架。鸿蒙的资源系统（`resources/base/element/string.json`）天然支持多语言，但：
- 需要定义所有 UI 字符串的 key
- 需要设计工具名称、描述、错误消息的翻译结构

**建议 v3**：在 Phase 3 中加入 i18n 框架搭建（1-2 天），明确字符串资源组织结构。

#### P1-3：Pixelate 工具性能风险被低估

审查 pixelatetool.cpp 发现，"安全模式"伪像素化算法包含四重嵌套循环：
```
for x in width:
  for y in height:
    for i in 4 (fringe edges):
      pixel sampling + interpolation
```

4K 截图上选区 800×600 像素、像素化块 size=1 时：
- width ≈ 800 × 0.25 = 200
- height ≈ 600 × 0.25 = 150
- 循环总数 ≈ 200 × 150 × 4 = 120,000 次迭代
- 每次迭代：clamp + noise + 颜色采样 + 插值计算

在 ArkTS 中执行此算法可能造成 UI 卡顿（JS 线程阻塞 > 100ms）。

**建议 v3**：
- 将此算法放在 C++ 引擎中执行（Phase 1.3 已包含，但需确认性能目标）
- 增加后台线程处理（ArkTS `taskpool`）避免 UI 线程阻塞
- 在 POC 0.3 中明确测量此场景

#### P1-4：撤销/重做栈的数据存储

v2 MVP 提到 "撤销/重做（各 20 步）"，但未说明实现方式。两种方案：

| 方案 | 优点 | 缺点 |
|------|------|------|
| 全量快照 | 实现简单 | 内存占用大（20 × 32MB = 640MB for 4K） |
| 增量指令 | 内存友好 | 实现复杂（需要所有工具支持逆操作） |

**建议 v3**：明确采用混合方案——选区外不参与撤销（仅编辑区域使用全量快照），限制快照分辨率上限。

---

## 二、细化建议（P2，可在执行中处理）

| # | 建议 | 说明 |
|---|------|------|
| 2.1 | 增加技术术语对照表 | Qt 术语 → 鸿蒙术语：QPainter→CanvasRenderingContext2D, QPixmap→PixelMap, QColor→ColorFilter |
| 2.2 | 定义工具状态的序列化格式 | 如箭头工具状态 `{p1: {x,y}, p2: {x,y}, color: string, width: number}` |
| 2.3 | Phase 3 任务可进一步分组 | 建议分为 3A (核心截图流程)、3B (工具系统)、3C (辅助功能/设置/适配) |
| 2.4 | 增加应用启动流程说明 | UIAbility onCreate → 权限检查 → 主界面 vs 直接截图模式的决策树 |
| 2.5 | 补充内存预算 | 4K 截图内存占用分析 + OOM 保护策略 |
| 2.6 | 补充应用图标/品牌资源设计 | App Icon、启动页、截图编辑器的视觉设计规范 |

---

## 三、风险矩阵更新

| # | 风险 | v2 概率 | 审计修正 | 理由 |
|---|------|:------:|:------:|------|
| R1 | @ohos.screenshot 不可用 | 中 | 中 (不变) | 需 POC 验证 |
| R3 | NAPI 大图传输瓶颈 | 中 | **低** | v2 已将平台层移出 C++，大图传输仅限 pixelate 场景 |
| R8 | ArkUI Canvas 功能缺失 | 低 | **低** | MVP 6 个工具中仅箭头需要 Path2D（Canvas 原生支持） |
| **R9 (新增)** | ArkTS 中执行 pixelate 算法卡顿 | — | **高** | 见 P1-3，必须在 C++ 端执行 |
| **R10 (新增)** | 撤销/重做内存爆炸 | — | **中** | 见 P1-4 |
| **R11 (新增)** | 华为应用商店要求 Target API 版本 | — | 低 | 需在发布前确认最低 API 要求 |

---

## 四、v2 可落地性总评

| 维度 | 评分 (1-5) | 说明 |
|------|:---------:|------|
| 战略方向 | ★★★★★ | C++ 纯计算引擎 + ArkUI 主层，方向无可挑剔 |
| 架构合理性 | ★★★★☆ | 需修正 FontMetrics、补充数据流 |
| 工作量估算 | ★★★★☆ | 总体 22-28 周合理，个别模块需微调 |
| 风险缓解 | ★★★★☆ | POC 阶段 + 风险矩阵完善，缺 pixelate 性能专项 |
| 可执行细节 | ★★★☆☆ | 缺少数据流图、CI/CD、撤销栈实现方案 |
| 合规 | ★★★★☆ | 许可证分析到位，缺应用商店 Target API 确认 |
| **综合** | **★★★★☆** | 通过 v3 修正 P0 问题后可落地 |

---

## 五、v3 修正清单

| 优先级 | 修正项 | 来源 |
|:------:|--------|------|
| **P0** | 删除 Phase 1.7 (FontMetrics C++ 提取)，文字排版全放 ArkTS | P0-1 |
| **P0** | 增加"核心数据流"章节，精确描述每一步的类型转换 | P0-2 |
| **P0** | 修正 Phase 1 工作量（-FontMetrics，+ConfigSchema/ImageCodec/Pixelate 微调） | P0-3 |
| **P1** | 增加 Phase 6 — DevOps 基础设施（CI/CD/签名） | P1-1 |
| **P1** | 在 Phase 3 加入 i18n 框架搭建 | P1-2 |
| **P1** | 明确 pixelate 在 C++ taskpool 中执行（避免 ArkTS UI 线程阻塞） | P1-3 |
| **P1** | 明确撤销/重做的混合快照方案及内存预算 | P1-4 |
| **P2** | 补充技术术语对照表 | 2.1-2.6 |
| **P2** | Phase 3 任务重组为 3A/3B/3C 三个子阶段 | 2.3 |
| **P2** | 补充内存预算与 OOM 保护策略 | 2.5 |

---

## 六、总结

v2 是一次大幅改进：可复用率从虚假的 40% 修正为实际的 16%，架构从"C++ 为主"调整为更务实的"ArkTS 为主 + C++ 加速"。方案已具备基本可落地性。

v3 需要聚焦于 **消除最后的阻塞性问题**（FontMetrics 误判、数据流不清晰）和 **补充可执行细节**（CI/CD、撤销方案、性能专项），即可达到"可落地"状态。

预计 v3 通过后，方案可交付给开发团队执行。

---

> 审计人：自动化架构审计
> 审计方法：源码函数级依赖追踪 + 数据流分析 + 可落地性矩阵
> 下一版本：v3 — 最终落地版（预计）
