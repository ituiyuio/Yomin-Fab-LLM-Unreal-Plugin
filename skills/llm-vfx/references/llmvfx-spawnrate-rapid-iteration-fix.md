---
name: llmvfx-spawnrate-rapid-iteration-fix
description: "LLMVFX SpawnRate/SpawnCount application bug — old code searched wrong script graph, called nonexistent SpawnRate pin, and wrote to wrong parameter store. Fix = replicate Niagara's SetRapidIterationParameter pattern: target EmitterUpdateScript.RapidIterationParameters with aliased handle"
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

# LLMVFX SpawnRate/SpawnCount Bug (2026-06-02)

> **[tool-fix-118 2026-06-28] v2 fossil**: `ApplyPendingParameterMapPropertiesToNodes` / `SetModuleNodePropertyDirectly` / `EmData->UpdateScriptProps.Script` 全套 v2 RIP-based path 已被 v3 refactor 整体替换 — commits 32915d1 `delete v2 fossil paths` + 3fb8a7c `remove obsolete SpawnRate InputMap backup` + 5d3da4f `strip InputMap injection from StandardModuleBuilder`。v3 inline-first 路径: `FModulePropertyWriter::SetProperty` (`Private/ModulePropertyWriter.cpp` — 行号随重构漂移,按函数名 grep 定位) 在 module build-time inline 写入,根本不再用 `RapidIterationParameters` / `EditorOnlyAddedParameters` / `InputMap` 任何一套 v2 中间机制。本文为历史 forensic record (originSessionId e1ddc657),保留作为 v2 RIP-based path 的根因分析参考,LLM grep `ApplyPendingParameterMapPropertiesToNodes` / `SetModuleNodePropertyDirectly` 在 Plugins/LLMVFX/Source/ 会得到 0 hits (silent fail)。

## Symptom
Generated VFX always shows ~1 particle regardless of `SpawnRate` value in `.llmvfx`. Particle visibility is fine (the 2026-06-01 preview fix works), but spawn count is wrong.

## Root cause — 3 stacked bugs in `LLMVFXGenerator.cpp:ApplyPendingParameterMapPropertiesToNodes` [v2-fossil, deleted by 32915d1] SpawnRate/SpawnCount branch

1. **Wrong graph** — `EmData->UpdateScriptProps.Script` is the **ParticleUpdateScript**, but SpawnRate module lives in the **EmitterUpdateScript** (`EmData->EmitterUpdateScriptProps.Script`).
2. **Broken pin redundancy** — `SetModuleNodePropertyDirectly(SpawnRateNode, "SpawnRate", ...)` [v2-fossil, deleted by 32915d1] searches for a "SpawnRate" input pin. Niagara 5.7's SpawnRate module has **no direct rate pin** — only `InputMap` and `Use Spawn Probability`. The call always logs a warning and returns a no-op.
3. **Wrong parameter store** — `System->EditorOnlyAddedParameters.SetParameterValue` writes to the System-level store, but SpawnRate is **emitter-scoped** and must live on the emitter script's `RapidIterationParameters`.

## Correct path (mirrors Niagara's own `SetRapidIterationParameter` in `NiagaraEmitterFactoryNew.cpp:150-161`) — v2 narrative, v3 已架构性消除

```cpp
// v2 RIP-based code, v3 NO LONGER USES this path.
// v3 replacement: FModulePropertyWriter::SetProperty at Private/ModulePropertyWriter.cpp
// (called from StandardModuleBuilder inline-write at Private/Builders/StandardModuleBuilder.cpp — 按函数名定位)
// — [tool-fix-148 2026-06-29] path+line 双修正: 原 doc `ModulePropertyWriter.cpp:69` + `StandardModuleBuilder.cpp:180` 是 09421a9 refactor 之前的 fossil
//
// 1. Get the emitter's EmitterUpdateScript (NOT UpdateScript)
UNiagaraScript* EmitterUpdateScript = EmData->EmitterUpdateScriptProps.Script;
UNiagaraGraph* Graph = ScriptSrc->NodeGraph; // from EmitterUpdateScript->GetLatestSource()

// 2. Find the SpawnRate node in that graph
UNiagaraNodeFunctionCall* SpawnRateNode = FindModuleNodeByName(Graph, TEXT("SpawnRate"));

// 3. Build aliased handle (uses the node's FunctionDisplayName, e.g. "SpawnRate")
FNiagaraParameterHandle InputHandle = FNiagaraParameterHandle::CreateModuleParameterHandle(InputName);
FNiagaraParameterHandle AliasedHandle = FNiagaraParameterHandle::CreateAliasedModuleParameterHandle(InputHandle, SpawnRateNode);

// 4. Convert to rapid-iteration constant name. For EmitterUpdateScript this
// bakes the emitter's UniqueName into the variable name.
FNiagaraVariable RapidIterationVar = FNiagaraUtilities::ConvertVariableToRapidIterationConstantName(
 FNiagaraVariable(GetFloatDef(), AliasedHandle.GetParameterHandleString()),
 *Emitter->GetUniqueEmitterName(),
 EmitterUpdateScript->GetUsage());

// 5. Set on the *script's* RapidIterationParameters (NOT the System's)
EmitterUpdateScript->RapidIterationParameters.SetParameterData(
 RapidIterationVar.GetData(), RapidIterationVar, /*bAdd=*/true);
```

Final variable name format: `Emitter.<UniqueEmitterName>.<FunctionDisplayName>.<InputName>` — e.g. `Emitter.TestEmitter.SpawnRate.SpawnRate`.

## API gotchas

- `FNiagaraStackGraphUtilities` is a **namespace** with most functions **unexported** (no `NIAGARAEDITOR_API` on individual free functions). Don't try to call `FNiagaraStackGraphUtilities::CreateRapidIterationParameter` from another module — LNK2019. Inline the body using `FNiagaraUtilities::ConvertVariableToRapidIterationConstantName` (which IS `NIAGARA_API` exported from NiagaraCommon.h).
- `FNiagaraParameterHandle` lives in `ViewModels/Stack/NiagaraParameterHandle.h` (NiagaraEditor module, `NIAGARAEDITOR_API`).
- `FNiagaraUtilities::ConvertVariableToRapidIterationConstantName` requires `EmitterName=nullptr` for System scripts, and the unique emitter name for emitter/particle scripts.

## Verification

Log on success:
```
[TestEmitter] Set SpawnRate = 200.000000 via EmitterUpdateScript.RapidIterationParameters (aliased to node 'SpawnRate')
```

## See also

- [[llmvfx-preview-invisible-fix]] — separate fix for particles-invisible-in-preview bug
- [[llmvfx-module-category-fix]] — separate parser bug (also affects SpawnRate placement)
