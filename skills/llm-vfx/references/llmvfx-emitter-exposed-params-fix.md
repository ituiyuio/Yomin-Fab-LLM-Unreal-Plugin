---
name: llmvfx-emitter-exposed-params-fix
description: "LLMVFX AddVelocityInCone properties dropped: System->ExposedParameters write fails to reach module's RIP. Fix = also write to Emitter->GetEmitterData()->ExposedParameters"
metadata:
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

# LLMVFX AddVelocityInCone 散开失败：根因 + 修复方案 (2026-06-02)

> **历史记录 (v2 路径)**: `ApplyPendingParameterMapProperties` / `ApplyPendingParameterMapPropertiesToNodes` 及其全部 line ranges 已被后续重构整体替换 (v2 RIP-based path 删除 + L3 spec inlinePinOverrides 接线 + 移除废弃的 SpawnRate InputMap backup)。当前 inline-first 路径: `FModulePropertyWriter::SetProperty` (`Plugins/LLMVFX/Source/LLMVFXEditor/Private/ModulePropertyWriter.cpp` — 行号随重构漂移,按函数名 grep 定位) + StandardModuleBuilder inline-write (`Private/Builders/StandardModuleBuilder.cpp`,同样按函数名定位)。本文为历史 forensic record,保留作为 v2 RIP-based path 的根因分析参考,不要复制到当前代码 — LLM grep `ApplyPendingParameterMapProperties` 在 Plugins/LLMVFX/Source/ 会得到 0 hits (silent fail)。

## 用户反馈
"没有喷射啊，还是原地超大亮点" — 测试特效仍然像一根直上的柱子，不散开。

## 根因（已通过 export 对比确认 — v2 RIP-based path, v3 已不再适用）

**`ApplyPendingParameterMapProperties` [v2 路径,已整体删除] 只写 `System->GetExposedParameters()`，从不写 `Emitter->GetEmitterData()->ExposedParameters`。**

`AddVelocityInCone` 的 module-local RIP（`Module.Velocity`、`Module.ConeAngle`）**只在编译时**从 `Emitter.ExposedParameters` 读取。System 的 ExposedParameters 不会自动 forward 到 module 的 RIP。

## 关键证据 (v2 narrative, v3 不再适用)
1. `AddVelocityInCone` 模块只有 1 个 input pin: `InputMap`（不是直接 pin）
2. LLMVFX 检测到 `Velocity`/`ConeAngle` 不是直接 pin，加入 `PendingParameterMapProperties`
3. `ApplyPendingParameterMapProperties` [v2-fossil] 调用 `ParamStore.SetParameterValue(...)` 写到 `System->GetExposedParameters()` — **写错了 store**
4. 后续 `ApplyPendingParameterMapPropertiesToNodes` [v2-fossil] 只 special-case `SpawnRate/SpawnCount`，对其他属性无操作
5. 导出的 JSON（`vfx export`）显示 AddVelocityInCone 模块的 `properties` 块**完全缺失**（对比 AddVelocity 之前有 RandomnessMode 等）

## 修复方案（最小改动, v2 narrative — v3 已架构性消除此 bug）
在 `ApplyPendingParameterMapProperties` [v2-fossil] 的 for 循环里，对每个 pending property 找到对应 emitter 后，**同时**写：
1. `System->GetExposedParameters()`（现有逻辑，保持）
2. **`Emitter->GetEmitterData()->ExposedParameters`**（新加 — 这才是 module RIP 真正读取的地方）

## 修复代码要点 (v2 narrative)
- 解析 `Key` 拿到 `EmitterName` 和 `PropertyName`（参考 `ApplyPendingParameterMapPropertiesToNodes` [v2 路径]）
- 遍历 `System->GetEmitterHandles()`，按 `Handle.GetName().ToString()` 匹配
- 对匹配的 emitter，`FNiagaraParameterStore& EmitterStore = EmitterData->ExposedParameters;`
- 用同样的 Var + Value 调 `EmitterStore.SetParameterValue(Val, Var, true)`

## 为什么 SpawnRate 工作但 Velocity/ConeAngle 不工作 (v2 narrative)
- `ApplyPendingParameterMapPropertiesToNodes` [v2 路径] 有 special-case 写 `System->EditorOnlyAddedParameters`
- `SpawnRate` 模块从系统 store 读 `Emitter.SpawnRate` (UE 5.7 兼容)
- 其它模块（AddVelocity/AddVelocityInCone）从 emitter store 读 `Module.X`，没人写 emitter store → 读不到

## 当前实际状态
- `LLMVFXGenerator::ApplyModuleProperties` 是当前唯一的 property 应用入口
- `FModulePropertyWriter::SetProperty` 在 module 节点 build-time inline 写入,绕开 RIP/RapidIterationParameters 全套机制 (`Private/ModulePropertyWriter.cpp`,按函数名定位)
- 当前架构已从根本消除 v2 的"System vs Emitter store 错位"问题,本文描述的 bug 不再可能

## 排查过程中的踩坑
- Python 路径废：写新 .py 能力后 C++ side 的 `AbilityRegistry` 不同步（reload 只清 module cache），新增命令全部报 "Unknown command: python"。**结论：编辑器启动后**不能**通过 `python reload` 注册新能力，必须 restart。
- UE 5.7 EmitterHandles / Emitters 都是 protected，Python 不能 `get_editor_property` — 只能 C++ 侧走 `FNiagaraEmitterHandle::GetInstance()`
- LiveCoding 触发全量重编 → 卡在 MiMalloc.c 的 static.c 等引擎第三方头文件（插件路径改名副作用，已知问题）。**结论：C++ 改动前先评估是否需要 restart**。

## 相关记忆
- [[llmvfx-enum-pin-reflection]] — 枚举 pin 数据驱动
- [[llmvfx-velocity-rip-slot-mismatch]] — 之前类似的 RIP routing 问题（路由到 ParticleUpdateScript）
- [[llmvfx-module-category-fix]] — Parser bug: ParseModule 覆盖 user-specified category
- 相邻插件 skill 的 references 里有「插件路径改名导致 LiveCoding 失败」的详细记录
