---
name: llmvfx-addvelocity-inputmap-bug
description: "LLMVFX AddVelocity module 路由到错误的 stage：DetermineScriptPhase 把 'addvelocity' 误归 ParticleSpawn, 但 AddVelocity 实际是 ParticleUpdate 模块 (用 DeltaTime 累积 velocity). 同样 Serializer 也把 'particlestate' 误归 Spawn. Fix: 移除 addvelocity/particlestate 从 ParticleSpawn 列表, 落入 ParticleUpdate 的 'add' 规则."
metadata:
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

## Bug 位置（2026-06-02 已修复）

> **历史记录 (v2 路径)**: `DetermineScriptPhase` 位置从 ~841-850 漂移到当前 L995-1080 (`Private/Core/LLMVFXModuleRegistry.cpp`; 文件已重组到 `Private/Core/`,end-of-function 实际 L1080 因末尾 `// === Default: Unknown ===` 注释 + closing `}`,文件后续成长)。`LLMVFXSerializer.cpp:~268-272` 已被后续重构替换为 `DetermineCategoryFromStack(Node)` substring classifier (L287-293),不再有"addvelocity/particlestate"子串匹配。本文叙述的修复方向 (从 Spawn 移到 Update) 仍正确,但具体 API 路径已变。`ApplyPendingParameterMapPropertiesToNodes` v2 函数仍被引用,实际已删除。

### Bug 1: ModuleRegistry 路由错误

`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXModuleRegistry.cpp` `DetermineScriptPhase` (实际 L995-1080,v2 时期 ~841-850 已 drift; end-of-function 实际 L1080)：

```cpp
// 之前 (错误):
if (LowerName.StartsWith(TEXT("systemlocation")) ||
 LowerName.StartsWith(TEXT("initialposition")) ||
 LowerName.StartsWith(TEXT("initialvelocity")) ||
 LowerName.StartsWith(TEXT("addvelocity")) || // ← 错：AddVelocity 是 Update 模块
 LowerName.StartsWith(TEXT("initialize")) ||
 ...
{
 return ELLMVFXScriptPhase::ParticleSpawn;
}
```

**修复**: 移除 `addvelocity` from ParticleSpawn list，让它 fall through 到 line 862-863 的 `add` 规则 → ParticleUpdate。

### Bug 2: Serializer 同样错误

`Plugins/LLMVFX/Source/LLMVFXEditor/Private/LLMVFXSerializer.cpp` (line ~268-272)：

```cpp
// 之前 (错误):
else if (LowerName.Contains(TEXT("addvelocity")) || LowerName.Contains(TEXT("particlestate")) || ...)
{
 ModuleObj->SetStringField(TEXT("category"), TEXT("Spawn")); // ← 错
}
```

**修复**: 把 `addvelocity` 和 `particlestate` 移到 Update 分类 line 259-262。

## 用户视觉表现

AddVelocity module 写到 .llmvfx `simulationModules`：
- Generator 把 AddVelocity 路由到 ParticleSpawn 阶段
- ParticleSpawn 阶段没有 DeltaTime accumulator
- runtime 时 AddVelocity 静默无效
- 所有粒子 initial velocity = 0（没设 Particles.Velocity attribute）
- particles stuck at origin 形成"单点"

## 为什么之前 memory 写错了

之前 memory 写的"InputMap RIP bug" 是误判：
- `ApplyPendingParameterMapPropertiesToNodes` 实际**正确**为 AddVelocity 设了 RIP value 到 ParticleSpawnScript
- 实际问题是 AddVelocity 被路由到 ParticleSpawn 阶段（错误），导致 DeltaTime 不可用
- "设了 RIP 但没 bind pin" 也是错的假设

## 视觉验证

- 含 AddVelocity module 的 .llmvfx: vfx export 显示 AddVelocity 在 `spawnModules` 数组, category: "Spawn" → 错误
- 含 particleAttributes Particles.Velocity=25 的 .llmvfx: vfx export 显示 SetVariables 在 Spawn, SolveForcesAndVelocity 在 Update → 正确

## Fix 实施状态 (2026-06-02)

- [x] `LLMVFXModuleRegistry.cpp` 修复 addvelocity 路由
- [x] `LLMVFXSerializer.cpp` 修复 addvelocity + particlestate 路由
- [ ] LiveCoding 失败 (C1083 missing third-party includes in Engine source) — **需要 restart editor 测试**
- [ ] 重新生成验证 Particles.Velocity=25 真的飞起来

## Workaround (livecoding 失败前可用)

**用 `particleAttributes` 设 Particles.Velocity** 替代 AddVelocity module：
```json
{
 "particleAttributes": {
 "Particles.Lifetime": 4.0,
 "Particles.SpriteSize": [100.0, 100.0],
 "Particles.Color": [1.0, 0.0, 0.0, 1.0],
 "Particles.Velocity": [0.0, 0.0, 25.0]
 },
 "simulationModules": [{"type": "SpawnRate", "properties": {"SpawnRate": 50.0}}]
}
```

走 `FNiagaraStackGraphUtilities::AddParameterModuleToStack` → `UNiagaraNodeAssignment` (SetVariables) 路径，绕过 AddVelocity InputMap routing 问题。

## 关键教训 (2026-06-02)

1. **Stage routing 检查永远要看 export**：光看 generator log 不够；vfx export 才能确认节点实际在哪个 stage 数组
2. **Naive 字符串 startsWith 匹配是脆弱的**：`addvelocity` StartsWith("add") 实际是对的，但 startsWith 顺序导致 fall-through 失败
3. **加新 module type 时** 必须 verify 它在 Niagara 5.7 中是哪个 stage (Spawn / Update / EmitterUpdate)
4. **部分测试资产是 hand-edited uasset**，没有 .llmvfx 源 — 之前 memory 误以为是 .llmvfx 驱动
