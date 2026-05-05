# Flameshot 鸿蒙迁移方案 — 审计报告 v6

> 审计日期：2026-01-28
> 被审计版本：v6-migration-plan.md
> 审计方法：OpenHarmony 官方文档逐 API 校验 + 可落地性审查

---

## 审计结论：✅ 通过 — API 完全基于官方文档，可交付 Phase 0

v6 基于 `/home/ety001/workspace/oh-docs` (OpenHarmony master, API Level 20) 对所有 API 进行了逐项校验。7 个 v5 偏差全部修正。架构自 v2 稳定。

---

## 一、API 校验验证

| # | API / 常量 | 文件来源 | 校验状态 |
|:--|-----------|---------|:------:|
| 1 | `ohos.permission.CUSTOM_SCREEN_CAPTURE` | `security/AccessToken/permissions-for-all-user.md` L215-225 | ✅ normal/user_grant |
| 2 | `AVScreenCaptureRecorder` | `reference/apis-media-kit/arkts-apis-media-AVScreenCaptureRecorder.md` | ✅ API 12+ |
| 3 | `PixelMap.readPixelsSync` | `reference/apis-image-kit/arkts-apis-image-PixelMap.md` L272+ | ✅ API 12+ |
| 4 | `PixelMap.writePixelsSync` | 同上 | ✅ API 12+ |
| 5 | `image.createPixelMap` | `reference/apis-image-kit/arkts-apis-image-f.md` L155 | ✅ API 8 (async) |
| 6 | `PositionArea` / `Region` / `InitializationOptions` | `arkts-apis-image-i.md` L13, L148, L103 | ✅ |
| 7 | BGRA_8888 pixel format | `arkts-apis-image-i.md` L28 明确标注 | ✅ |
| 8 | PixelMap Worker 支持 | `arkts-apis-image-PixelMap.md` L12-14 原文 | ✅ API 11+ |
| 9 | `pasteboard.createData(MIMETYPE_PIXELMAP)` | `basic-services/pasteboard/use-pasteboard-to-copy-and-paste.md` | ✅ |
| 10 | `PackingOption.format: "image/png"` | `arkts-apis-image-i.md` L162 | ✅ |

---

## 二、v6 评分

| 维度 | v5 | v6 |
|------|:--:|:--:|
| 战略方向 | ★★★★★ | ★★★★★ |
| 架构合理性 | ★★★★★ | ★★★★★ |
| 工作量估算 | ★★★★★ | ★★★★★ |
| API 准确性 | ★★★☆☆ (7 偏差) | **★★★★★** (0 偏差) |
| 风险缓解 | ★★★★★ | ★★★★★ |
| 可执行细节 | ★★★★★ | ★★★★★ |
| 合规 | ★★★★★ | ★★★★★ |
| **综合** | **★★★★★** | **★★★★★** |

---

## 三、迭代终止确认

```
v1 ──❌
v2 ──⚠️
v3 ──✅ (0 P0/P1, 7 P2)
v4 ──✅ (0 P0/P1, 0 P2, 执行蓝图)
v5 ──✅ (0 P0/P1, 0 P2, API 有偏差)
v6 ──✅ (0 P0/P1, 0 P2, 0 API 偏差)
       ▲ 所有修正基于 OpenHarmony 官方文档
```

**交付物**：
- `v6-migration-plan.md` — 最新 API 正确的完整方案
- `v4-migration-plan.md` — 完整执行蓝图（项目结构/TS 接口/测试矩阵/Playbook）
- `oh-docs-audit-v6.md` — API 校验记录（7 项偏差+修正过程）

**下一步**：Phase 0 POC 执行 — 第 1 周验证 AVScreenCaptureRecorder 单帧截图 + CUSTOM_SCREEN_CAPTURE 权限申请。

---

> 审计人：OpenHarmony 官方文档逐 API 校验
> 数据来源：`/home/ety001/workspace/oh-docs` (master, API Level 20)
> 总迭代：v1→v2→v3→v4→v5→v6，6 轮方案 + 6 轮审计
