---
name: llmvfx-visual-investigation-2026-06-02
description: "2026-06-02 视觉根因调查终态：AddVelocity module 被 LLMVFX 错误路由到 ParticleSpawn 阶段（Niagara 5.7 实际是 Update 阶段）。同样 Serializer 把 'particlestate' 误归 Spawn。Fix 已在 ModuleRegistry + Serializer 中实施, 待 restart editor 验证."
metadata:
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

## 根因 (2026-06-02 最终结论)

**看不到喷射的真正原因**：
1. 某 hand-edited 的 .uasset 系统 (没有 .llmvfx 源文件)，原版 InitializeParticle 没设 Particles.Velocity
2. 即使在 .llmvfx 中用 AddVelocity module：LLMVFX `DetermineScriptPhase` 错误把 "addvelocity" 路由到 ParticleSpawn，导致 AddVelocity 静默无效
3. 即使在 .llmvfx 中用 `particleAttributes` + SetVariables (NiagaraNodeAssignment)：走 Spawn 阶段，SetVariables 正确写入 Particles.Velocity=25

## 修复 (2026-06-02 已实施)

> **[tool-fix-118 2026-06-28] v2 fossil note**: `DetermineScriptPhase` 位置从 L841-872 漂移到当前 L995-1080 (`Private/Core/LLMVFXModuleRegistry.cpp` — [tool-fix-148 2026-06-29] path+line 双修正: 原 doc `LLMVFXModuleRegistry.cpp:995-1079` 是 09421a9 refactor 之前的 fossil, 文件已重组到 `Private/Core/LLMVFXModuleRegistry.cpp`, end-of-function 实际 L1080)。`LLMVFXSerializer.cpp:248-277` 已被 v3 W24.5 替换为 `DetermineCategoryFromStack(Node)` substring classifier (L287-293),不再是 "addvelocity/particlestate" 子串匹配。本文叙述的修复方向 (从 Spawn 移到 Update) 仍正确,但具体 API 路径已变。

**`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXModuleRegistry.cpp` `DetermineScriptPhase` (实际 line 995-1080,v2 时期 841-872 已 drift — [tool-fix-148 2026-06-29] line end drift: 原 doc L1079 是 09421a9 refactor 之前的 fossil, end-of-function 实际 L1080)**:
- 移除 `addvelocity` from ParticleSpawn list
- 让它 fall through 到 `add` 规则 → ParticleUpdate

**`Plugins/LLMVFX/Source/LLMVFXEditor/Private/LLMVFXSerializer.cpp` (实际 line 287-293,v2 时期 248-277 已 drift, v3 W24.5 进一步替换为 `DetermineCategoryFromStack`)**:
- 把 `addvelocity` 和 `particlestate` 从 Spawn 条件移到 Update 条件
- Update 条件现在包含: update, force, gravity, drag, age, solve, constrain, collison, addvelocity, particlestate

## 用户验证步骤

1. **Restart UE editor** (livecoding 失败，第三方库 includes 缺失)
2. **Regenerate 测试 FX**：用一份在 `particleAttributes` 里带 `Particles.Velocity` 的 `.llmvfx` 重新生成（当时的测试定义用的是 `Particles.Velocity=25`；本技能不附带该文件，需自备等价定义）
3. **PIE 测试**：应看到粒子沿 Z 方向飞出
4. **Test `<VelocityTest>.llmvfx`** with AddVelocity module：现在应正确路由到 Update，runtime 速度正确

## 之前错误 memory 摘要（已纠正）

- ❌ "改 array `[0,0,50]` 立即好" — 错，user 试了也没用
- ❌ "AddVelocity InputMap pattern broken" — 错，RIP 实际正确设了
- ❌ "Committed code 只 handle SpawnRate/SpawnCount" — 错，AddVelocity 实际进 PendingParameterMapProperties 流程并设了 RIP
- ✅ 真正根因：Generator 错误把 AddVelocity 路由到 ParticleSpawn stage

## AddVelocity 路由测试结果 (2026-06-02)

- vfx generate: 成功 (1 emitter, 1 renderer, modules 已生成)
- vfx export: **AddVelocity 在 `spawnModules` 数组, category: "Spawn"** ← 错误（应在 updateModules）
- ApplyPendingParameterMapProperties: 设 Velocity 到 ParticleSpawnScript.RIP type=Vector3f (✓ 设了)
- runtime: 静默无效 (因为 ParticleSpawn 阶段无 DeltaTime accumulator)

## 周边踩坑 (今日更新)

- PIE 截图要拍 2-4s 看粒子流是否形成（不是单帧是否有点）
- actor 用 cp 复制后要重新 set Asset + Location，否则会继承源 actor 的所有属性
- `python` 顶级命令在当前 binary dispatch 有 bug: `python <debug_script>` 报 "Unknown command: python" — line 419 `Command = Args[0]` 应执行但实际未生效, 可能 livecoding 失败未编译进 binary
- `vfx inspect` 不返回结构到 output — 用 `vfx export` 看实际结构
- `mv /Actor/NiagaraActor0 /Actor/<TestActor>` 把斜杠也加进 name (显示为 "/Actor/<TestActor>")
- python dump 脚本有 JSON serialization error (TypeError: Object of type Array is not JSON serializable)
- python inspect 脚本报 "no live handles found" 即使 PIE 跑着 — PIE 期间 world API 限制
