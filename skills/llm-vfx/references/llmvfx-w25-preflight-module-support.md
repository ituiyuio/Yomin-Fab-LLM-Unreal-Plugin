---
name: llmvfx-w25-preflight-module-support
description: LLMVFX W25 preflight 增强 + L1 cache 填真实pin names + 4 个 Niagara 5.7 编译审查规则 + 修L3 spec错误keys. `<Reference>.uasset` (Niagara 内置 Fountain 模板) 作对照
metadata: 
 node_type: memory
 type: project
 originSessionId: 98e4cd69-1f68-4f2e-a574-a89cb3b694ce
---

# LLMVFX W25 (2026-06-04) — module support + Niagara 5.7 compile-time preflight

## 问题根因
对比 `<Reference>.uasset` (Niagara 内置 Fountain 模板) 导出 vs LLMVFX 生成的测试 .llmvfx, 发现:

1. **L3 spec (`ModuleSpecs.llmvfxspec`) 用错误的 pin names**:
 - `Emitter.Spawn Count` (空格) vs Niagara 5.7 真实 `Emitter.SpawnCount` (无空格)
 - `Emitter.Spawn Time` / `Emitter.Color Scale` / `Emitter.Min Speed` / `Emitter.Max Speed` / `Emitter.Min Scale` / `Emitter.Max Scale` / `Emitter.Life Cycle Mode` 全部有空格错
2. **L1 cache 之前没填真实 pin names** — 只 ModuleName / ScriptPhase / PreDeps, 没有 `Spec.InputDefaults` 从 `FNiagaraParameters::Parameters` 反射
3. **module_unknown_property 只查 L3 spec** — 错的 L3 key 自验证为 "valid", 任何 LLM 写的符合错 L3 的 typo 都逃过
4. **缺 Niagara 5.7 编译时报但 preflight 没覆盖的检查**: emitter_no_spawn / emitter_missing_solver / spawn_count_zero / property_format_mismatch (空格)

## 修复
- `LLMVFXModuleRegistry::DiscoverEngineModules` 加 30 行读 `Script->GetLatestScriptData()->Parameters.Parameters` (InputMap) 到 `Spec.InputDefaults` (W25.1)
- 加 `static const FLLMVFXModuleSpec* ResolveL1SpecOnly(name)` (W25.2) — 绕过 L3>L1 merge, 让 preflight 读 L1 真实 keys
- `PreflightCheckVFX` 改用 L1 ∪ L3 union 计算 `ModuleValidKeys` (W25.2)
- 新增 4 个规则 (W25.3):
 - `emitter_no_spawn_module` (Error, 结构)
 - `emitter_missing_solver` (Warning, 结构)
 - `spawn_count_zero` (Warning, 结构, 扫 SpawnBurst/SpawnRate 的 SpawnCount property)
 - `module_property_format_mismatch` (Warning, 引擎, strip-space-match L1)
- 修 `ModuleSpecs.llmvfxspec` L3 entries (W25.4): 所有带空格的 pin names 改无空格

## 验证状态
- ✅ 语法 review + 手读所有改动
- ❌ **完整 PIE 验证无法跑** — 插件目录重命名触发的 engine 三方库 include 找不到 build 错 (`MiMalloc.c: fatal error C1083: 无法打开包括文件: "static.c"`, `sse_mathfun_extension.h` 等), 与 LLMVFX 改动无关, 是 pre-existing (见 [[llmvfx-build-broken-pre-existing-2026-06-03]])
- 验证路径: build 修复后, 用测试 .llmvfx generate + vfx export 验证 vs 参考 .llmvfx, 看 preflight 报错是否符合预期

## Why
用户目标"彻底修复llmvfx生成的niagara功能支持不畅": 一是不能每个模块手写适配 (L1 自动反射), 二是模块本身工作正常 (L3 spec 修正), 三是更多调试抓手 (新 preflight 规则). 用户给的 Fountain 模板是对照清单.

## How to apply
LLMVFX 后续新加 module 时: L3 spec 只需写 Notes (人读), 不要再写 inputDefaults (L1 反射更准). preflight 自动从 L1 反射拿到所有 module 的真实 pin names 做检查. build 修复后, 跑 `vfx generate --from <Test>.llmvfx` + `vfx export` 对比 `<Reference>.llmvfx` 验证 W25 修复.
