---
name: llmvfx-actual-struct-shape-2026-06-04
description: "LLMVFX 实际 struct 形状 vs 方案假设: FLLMVFXModuleSpec 字段是 Category/ScriptPhase/InputDefaults/Notes (不是假设的 DefaultModulesForDep/RequiredDependencies); 早期已有 ReadModuleScriptDeps 走 UNiagaraScript::GetLatestScriptData() 路径"
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

`FLLMVFXModuleSpec::MergeWith` 实施时发现方案假设与实际代码差很多 (2026-06-04)。

**Why:** 写方案时凭 spec 假设,没读 actual code。更早的 `FLLMVFXModuleSpecStore` 已经把 struct 形状锁住了,方案没反映。

**How to apply:** 任何涉及 `FLLMVFXModuleSpec` / `FLLMVFXModuleSpecStore` / `FLLMVFXModuleDepInspector` 的实现,**先 Read actual code** 确认字段/API,不要按方案假设写。

## 实际 struct 形状

### `FLLMVFXModuleSpec` (在 `Public/Core/LLMVFXModuleSpecStore.h:13-69`)
- `FString ModuleName`
- `ELLMVFXModuleCategory Category` (default: `Spawn`) — 5 值: Spawn/Update/Event/Simulation/EmitterUpdate
- `ELLMVFXScriptPhase ScriptPhase` (default: `Unknown`) — 5 值: EmitterUpdate/ParticleSpawn/ParticleUpdate/Event/Unknown
- `TMap<FString, FString> InputDefaults` — 按 full Niagara var name (e.g. "Emitter.SpawnRate")
- `FString Notes`
- 方法: `MergeWith(const FLLMVFXModuleSpec& Other)` (后续阶段加)

### `FLLMVFXModuleSpecFile` (在 `Public/Core/LLMVFXModuleSpecStore.h:72-90`)
- `TArray<FString> DiscoveryPathGlobs`
- `TMap<FString, FLLMVFXModuleSpec> ModuleOverrides`
- `TMap<FString, ELLMVFXModuleCategory> CategoryOverrides`
- `TMap<FString, FString> DefaultModulesForDep` — **这里是 L3 的 dep default**,按 dep id (e.g. "EmitterLifeCycle") 索引,不是按 module name

### `FLLMVFXModuleSpecStore` API (`Public/Core/LLMVFXModuleSpecStore.h:99-133`)
- `bool Initialize()` — 加载 JSON
- `const FLLMVFXModuleSpec* Resolve(const FString& ModuleName) const` — 注意返回 `const FLLMVFXModuleSpec*`,**不是 `bool FindSpec(name, outSpec)`**
- `const FLLMVFXModuleSpec* ResolveDefaultForDep(const FString& DepId) const` — 查 dep default
- `bool MatchesPath(const FString& AssetPath) const` — L1 glob 匹配

## Pre-dep / Post-dep 实际机制

**不在 `FLLMVFXModuleSpec` 上**,走 `UNiagaraScript`:

```cpp
// 早期 helper (FLLMVFXModuleDepInspector.cpp:92-123):
[[maybe_unused]] bool ReadModuleScriptDeps(
 UNiagaraScript* ModuleScript,
 TArray<FName>& OutPreDeps,
 TArray<FName>& OutProvidedDeps)
{
#if WITH_EDITORONLY_DATA
 const FVersionedNiagaraScriptData* ScriptData = ModuleScript->GetLatestScriptData();
 for (const FNiagaraModuleDependency& Dep : ScriptData->RequiredDependencies)
 {
 if (!Dep.Id.IsNone() && Dep.Type == ENiagaraModuleDependencyType::PreDependency)
 {
 OutPreDeps.AddUnique(Dep.Id);
 }
 }
 OutProvidedDeps.Append(ScriptData->ProvidedDependencies);
 return true;
#else
 return false;
#endif
}
```

`FNiagaraModuleDependency` (NiagaraScript.h line 618) 有 `FName Id` + `ENiagaraModuleDependencyType Type` (PreDependency/PostDependency)。

## Stage 2 Inspector 已有入口

`FLLMVFXModuleDepInspector` (早期阶段已有):
- `CheckAndAutoFix(ULLMVFXDefinition& Definition, int32 EmitterIndex)` — **生产 entry point 已存在** (line 19-32,当前是 stub,return [])
- `CheckAndAutoFix_ForTest(ModuleDeps, InjectedModules)` — test seam with real logic (line 34-71)
- `AddKnownDep(FName DepId, FName DefaultModuleName)` — 注册 dep → default module 映射 (line 14-17)
- 内部 `KnownDepToDefault` map: dep id (e.g. "EmitterLifeCycle") → default module name (e.g. "EmitterState")

后续阶段的工作 = 把 `CheckAndAutoFix_ForTest` 的逻辑搬到生产 `CheckAndAutoFix`,加上:
1. 走 `ModuleRegistry` 把 module name → `UNiagaraScript*`
2. 调 `ReadModuleScriptDeps` 拿 pre/post deps
3. pre-dep 缺 → 查 `KnownDepToDefault` (Generator 已经在 1477 段 seed 过) 或 `FLLMVFXModuleSpecStore::ResolveDefaultForDep`
4. 真正改 `Definition.Emitters[EmitterIndex]` 注入 module
5. 收集 `FLLMVFXAutoFixAction` + `FLLMVFXDiagnostic` (bAutoFixed=true)

## 与方案假设的差异

| 方案假设 | 实际 | 修正方法 |
|----------|------|---------|
| `FLLMVXModuleSpec` (6 char) | `FLLMVFXModuleSpec` (6 F) | 用实际名 |
| 字段 `DefaultTemplateName` / `DefaultModulesForDep` / `RequiredDependencies` / `SuggestedStage` | 字段 `Category` / `ScriptPhase` / `InputDefaults` / `Notes` | 改用实际字段名 |
| `FLLMVXModuleSpecStore::Get().FindSpec(name, outSpec)` | `FLLMVFXModuleSpecStore::Resolve(name) -> const FLLMVFXModuleSpec*` | 改 API 调用 |
| 后续阶段 pre-dep 从 `spec.DefaultModulesForDep` 读 | 走 `UNiagaraScript::GetLatestScriptData()->RequiredDependencies` | 改走 Niagara script metadata |
| 后续阶段 default 模块从 spec 字段取 | 走 `FLLMVFXModuleSpecFile::DefaultModulesForDep` (按 dep id) 或 `FLLMVFXModuleDepInspector::KnownDepToDefault` (Generator 已 seed) | 改走 store + inspector map |

**相关:** [[llmvfx-preflight-w10-w14-complete-2026-06-04]] — 早期阶段已铺好 helper 和 entry point,后续阶段补 prod 实现。
