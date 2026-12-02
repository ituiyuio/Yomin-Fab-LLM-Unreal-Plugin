# LLMVFX Coverage Missing-InputDefaults Section (2026-06-03)

## Status: Not Yet Implemented (Documented Gap)

## Background

LLMVFX has 3-layer module coverage: L1 (AssetRegistry scan) / L2 (C++ fallback)
/ L3 (JSON `Plugins/LLMVFX/Content/Schemas/ModuleSpecs.llmvfxspec`).

The L3 layer now (as of 2026-06-03) supports `inputDefaults` per module
(`FLLMVFXModuleSpec::InputDefaults` in
`Plugins/LLMVFX/Source/LLMVFXEditor/Public/Core/LLMVFXModuleSpecStore.h:24`).
The data IS stored when JSON is parsed
(`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXModuleSpecStore.cpp:362-371` — `ParseJson()` 内 `TryGetObjectField(TEXT("inputDefaults"), InputDefaultsObj)` + 循环 `Spec.InputDefaults.Add(FString(Pair.Key), DefaultStr)`),
but the consumer side that actually USES these defaults has not been written
yet. This means today, the `inputDefaults` block in `ModuleSpecs.llmvfxspec` is
a no-op data layer; future work will wire it into the generator/serializer
path to pre-populate RIP/parameter handles when a user references a module
without specifying all its inputs.

## What `vfx coverage` Should Report (But Doesn't)

The `vfx coverage` command (`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Commands/VfxCoverageCommand.cpp`)
should show, in addition to its current `missing`/`unused`/`fallbackOnly`:
- **`missingInputDefaults`**: modules used in recent `Content/Features/VFX/*.llmvfx`
 files — 这是 `vfx coverage` 的**扫描根**，由实现硬编码
 (`ULLMVFXSubsystem::GetCoverageReport` 用 `FPaths::ProjectContentDir() / TEXT("Features/VFX")`
 递归找 `*.llmvfx`,见 `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXSubsystem.cpp:132-136`),
 是公开实现事实而非项目命名约定 (already collected in `ULLMVFXSubsystem::GetCoverageReport`
 `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXSubsystem.cpp:103-349` — 整个 GetCoverageReport 函数 247 行,实际 L108-127 只是函数开头 mid-L103-127)
 that have NO entry in the L3 `moduleOverrides` array, OR have an entry
 without an `inputDefaults` block.

This would be a hint to the user: "this module works (it's registered) but
the user has to hand-write its inputs every time; consider adding an
L3 override with inputDefaults to give it good defaults."

## Why It's Not Implemented Yet

The `FLLMVFXModuleSpecStore` instance is private to
`ULLMVFXModuleRegistry` (created in `Initialize()` at
`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXModuleRegistry.cpp:180-205` — `int32 ULLMVFXModuleRegistry::Initialize()` 整个函数 span,旧 ref L88 实际是该函数 L75-87 `CreateEngineModuleCache()` 注释 + `Initialize` 起点之前,L88 是中间注释不是函数定义)
and stored in a `TUniquePtr` field). The subsystem's
`GetCoverageReport` doesn't currently have access to it.

Implementing C3 requires:
1. **Public getter** on `ULLMVFXModuleRegistry`:
 `const FLLMVFXModuleSpec* FindModuleSpec(const FString& ModuleName) const;`
 that wraps `ModuleSpecStore->Resolve(ModuleName)`.
2. **New USTRUCT field** on `FCoverageReport`
 (`Plugins/LLMVFX/Source/LLMVFXEditor/Public/Core/LLMVFXSubsystem.h:21`):
 `TArray<FString> MissingInputDefaults;`
3. **Populate** in `ULLMVFXSubsystem::GetCoverageReport` by iterating the
 already-collected `Referenced` set and checking
 `Reg->FindModuleSpec(Ref) != nullptr && Spec->InputDefaults.Num() == 0`.
4. **Serialize** the new field in
 `VfxCoverageCommand::ExecuteInternal` (the JSON builder at
 `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Commands/VfxCoverageCommand.cpp:32-89` — 整个 `FVfxCommandResult UVfxCoverageCommand::ExecuteInternal(...)` 函数 span,L60-72 是 mid-function 注释段不是 JSON builder 起点).

All four changes are mechanical but they touch a USTRUCT (header
regen required) and force a non-trivial rebuild. Given the LLMVFX build
is currently pre-existing-broken (per
[llmvfx-build-broken-pre-existing-2026-06-03.md](llmvfx-build-broken-pre-existing-2026-06-03.md)),
it was deferred.

## When To Implement

After the LLMVFX build is fixed AND a consumer for `InputDefaults` is
written (the data needs to actually do something for the report to be
useful — otherwise the user adds L3 entries to a "black hole" data layer).

## Related Files

- `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXModuleSpecStore.cpp:301-437` — `ParseJson()` 整个 JSON parser 函数 (旧 ref L281-383 漂移,实际 ParseJson 函数起点 L301 + 终点 L437,4 段 JSON 解析:moduleOverrides 块含 inputDefaults/preDeps/notes 字段 + moduleCategoryOverrides 块 + defaultModulesForDep 块 + return true)
- `Plugins/LLMVFX/Source/LLMVFXEditor/Public/Core/LLMVFXModuleSpecStore.h:24` — InputDefaults TMap field
- `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXSubsystem.cpp:103-349` — `GetCoverageReport()` 整个函数 247 行 (旧 ref L85-149 漂移,L85-149 是 GetCoverageReport 起点 L103 之前的 `GetRendererRegistryStatic()` 函数尾段)
- `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Commands/VfxCoverageCommand.cpp` — Report serializer
- `Plugins/LLMVFX/Content/Schemas/ModuleSpecs.llmvfxspec` — L3 spec file
